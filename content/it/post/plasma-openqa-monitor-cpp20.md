---
layout: post
title: "Monitorare openQA su KDE Plasma 6: MVC, Observer e C++20 Zero-JS"
description: "Costruire una plasmoide nativa e leggera per KDE Plasma 6 in C++20 moderno per monitorare test suite e progressi dei job openQA."
categories: [programming, desktop, testing]
tags: [kde, plasma, cpp, qt, openqa, linux, architecture, hackweek]
author: Andrea Manzini
date: 2026-09-30
---

Qualche anno fa scrivevo di [come ricevere notifiche sullo stato dei job openQA](https://ilmanzo.github.io/it/post/openqa-jobs-notifier/) e parlavo dell'ottimo [openqa-mon](https://github.com/os-autoinst/openqa-mon) per seguire i test da terminale. Lavorando su pipeline openSUSE e SUSE, desideravo però qualcosa di ancora più immediato ed integrato: un widget nel vassoio di sistema (system tray) di KDE Plasma che mostrasse a colpo d'occhio lo stato generale, barre di avanzamento percentuali per i test in esecuzione e notifiche istantanee sui fallimenti, senza dover tenere aperta una finestra di terminale.

In occasione della openSUSE Hackweek ho quindi progettato **`plasma-openqa-monitor`**.

Ecco i dettagli su come realizzare un plasmoide nativo per Plasma 6 basato sui pattern **Model-View-Controller (MVC)** e **Observer**, sfruttando **C++20 moderno** ed eliminando del tutto JavaScript.

<!--more-->

---

## 🧩 Cos'è una Plasmoide e in Cosa Differisce da un'Applicazione?

Prima di addentrarci nel codice, vale la pena chiarire cosa sia una **Plasmoide** (tecnicamente una **Plasma Applet**) e per quali ragioni la sua progettazione differisce profondamente da quella di una classica applicazione desktop (come [Transistor](https://build.opensuse.org/package/show/home:amanzini/transistor), Kate o Dolphin):

| Aspetto | Applicazione Tradizionale (es. Transistor) | Plasmoide / Plasma Applet (`plasma-openqa-monitor`) |
|---|---|---|
| **Modello di Processo** | Processo di sistema autonomo con proprio PID, spazio di memoria e loop degli eventi Qt. | **In-process**: viene eseguita direttamente all'interno del processo desktop `plasmashell`. |
| **Gestione Finestra** | Finestra Wayland/X11 completa gestita da KWin (barra del titolo, pulsanti riduci/chiudi, selettore Alt-Tab). | **Nessuna decorazione**: ancorata al vassoio di sistema, al pannello o direttamente sul desktop. |
| **Rappresentazione Visiva** | Singola interfaccia o layout a finestre. | **Doppia rappresentazione**: `CompactRepresentation` (icona tray micro + badge) e `FullRepresentation` (dialogo overlay a comparsa). |
| **Adattabilità al Form Factor** | Gestisce la propria dimensione di finestra. | Deve adattarsi dinamicamente: pannello orizzontale (alto/basso), verticale (sinistra/destra), barra mobile o widget da scrivania. |
| **Salvataggio Configurazione** | File di configurazione dedicato (es. `~/.config/appname.conf`). | Centralizzato tramite schema `KConfigXT` (`main.xml`), gestito e persistito direttamente da Plasma in `plasma-org.kde.plasma.desktop-appletsrc`. |
| **Raggio di Impatto in Caso di Crash** | Se l'applicazione va in crash (segfault), muore solo la sua finestra. | Se un plugin C++ nativo va in crash, abbatte l'intero processo `plasmashell`. **Affidabilità e assenza di leak sono requisiti critici.** |

Poiché un'applet vive *all'interno* di `plasmashell`, mantenere il consumo di memoria ai minimi termini ed evitare picchi di garbage collection non è una scelta secondaria: è indispensabile per la reattività del desktop.

---

## 🎯 La Scelta Architetturale: Perché Eliminare JavaScript nei Plasmoidi?

Di norma, i widget per KDE Plasma vengono scritti in QML con logica applicativa in JavaScript. Sebbene JS sia pratico per prototipare rapidamente, all'interno del processo desktop (`plasmashell`) comporta compromessi:

1. **Allocazioni e Garbage Collection**: il parsing di risposte JSON in oggetti dinamici JS appesantisce lo heap del motore QJSEngine, innescando cicli periodici di garbage collection.
2. **Fragilità a Runtime**: assenza di controlli di tipo a tempo di compilazione.
3. **Overhead di serializzazione**: il passaggio di dati complessi tra QML e backend richiede continue conversioni.

In Plasma 6 è invece supportata in modo nativo la creazione di **C++ QML Extension Plugins** (`QQmlEngineExtensionPlugin`).

L'architettura adotta rigorosamente i pattern **MVC** e **Observer**:

```
[ Server openQA (REST API) ]
              │
              │  HTTP GET (JSON tramite QNetworkAccessManager)
              ▼
[ Controller / Observer: OpenQAController ]  <─── (QTimer & Quick-Add)
              │
              │  Aggiorna strutture C++ ed emette segnali Qt
              ▼
[ Model: OpenQAJobModel (QAbstractListModel) ]
              │
              │  Binding diretto con ruoli interi (zero overhead JS)
              ▼
[ View: QML / Kirigami ]
  ├── CompactRepresentation.qml  (Icona tray + contatore badge)
  └── FullRepresentation.qml     (Popup dashboard + progress bar + card)
```

In questa architettura:
- **Model (`OpenQAJobModel`)**: eredita da `QAbstractListModel`. Espone le proprietà dei job (`jobId`, `jobName`, `progressPercent`, `currentStep`, `webUrl`) tramite ruoli interi direttamente a SceneGraph di Qt Quick.
- **Controller / Observer (`OpenQAController`)**: gestisce le chiamate di rete asincrone (`QNetworkAccessManager`), interroga periodicamente le API REST, coordina i job fissati (pinned) ed emette segnali Qt (`countsChanged`, `jobFailedNotification`).
- **View (QML)**: **100% dichiarativa**. Zero script imperativi o logica di business.

---

## 🔍 Replicare il Calcolo del Progresso di openQA

Nelle API REST di openQA (`/api/v1/jobs`) non esiste un singolo campo `"progress"` in percentuale. Come fa `openqa-mon` a mostrare l'avanzamento in tempo reale?

Analizzando il codice sorgente del client Go [`gopenqa`](https://github.com/os-autoinst/gopenqa) si scopre il meccanismo: ogni job openQA include un array di `modules` (i singoli passi del test: `disk_boot`, `host_config`, `transactional_update`, `shutdown`).

Ogni modulo ha uno stato (`result`):
- Moduli completati: `passed`, `softfailed`, `failed` o `skipped`.
- Modulo in esecuzione: `running`.
- Moduli in attesa: `none`.

La formula di avanzamento è:

$$\text{Progresso} = \frac{\text{moduli\_completati}}{\text{totale\_moduli}} \times 100$$

Ecco l'implementazione in C++20 idiomatico:

```cpp
struct JobModule {
    QString name;
    QString result;

    [[nodiscard]] constexpr bool isFinished() const noexcept {
        return result == QLatin1StringView("passed")
            || result == QLatin1StringView("softfailed")
            || result == QLatin1StringView("failed")
            || result == QLatin1StringView("skipped");
    }

    [[nodiscard]] constexpr bool isRunning() const noexcept {
        return result == QLatin1StringView("running");
    }
};

struct JobProgress {
    int percent{0};
    int doneModules{0};
    int totalModules{0};
    QString currentStep;
    bool isValid{false};
};

[[nodiscard]] static JobProgress calculateProgress(QStringView stateView, const QList<JobModule> &modules) {
    if (stateView == QLatin1StringView("done")) {
        const auto total = static_cast<int>(modules.size());
        return {
            .percent = 100,
            .doneModules = total,
            .totalModules = total,
            .currentStep = {},
            .isValid = true
        };
    }

    if (modules.isEmpty()) {
        return {};
    }

    int done = 0;
    QString activeStep;

    for (const auto &m : modules) {
        if (m.isFinished()) {
            ++done;
        } else if (m.isRunning()) {
            activeStep = m.name;
        }
    }

    const auto total = static_cast<int>(modules.size());
    return {
        .percent = (done * 100) / total,
        .doneModules = done,
        .totalModules = total,
        .currentStep = std::move(activeStep),
        .isValid = true
    };
}
```

Estraendo anche il `currentStep`, l'interfaccia utente non si limita a visualizzare `67%`, ma mostra: `⚡ running 67% (10/15) • step: transactional_update`.

---

## ⚡ C++20 Idiomatico in Ambiente Qt 6

L'utilizzo di C++20 in sinergia con Qt 6 permette un codice molto più pulito e performante:

### 1. Algoritmi `std::ranges`
Niente loop manuali con iteratori grezzi:

```cpp
int OpenQAJobModel::failedCount() const noexcept {
    return static_cast<int>(std::ranges::count_if(m_jobs, &OpenQAJob::isFailed));
}

int OpenQAJobModel::runningCount() const noexcept {
    return static_cast<int>(std::ranges::count_if(m_jobs, &OpenQAJob::isRunning));
}
```

E per la rimozione da collezioni:

```cpp
void OpenQAController::removeWatchedJob(qint64 jobId) {
    if (m_watchedSet.remove(jobId)) {
        // ... aggiornamento configurazione ...
        std::erase_if(m_watchedJobs, [jobId](const auto &j) {
            return j.id == jobId;
        });
        mergeAndCommit();
    }
}
```

### 2. Zero-Allocation String Views
Con `QStringView` e `QLatin1StringView` evitiamo allocazioni temporanee di stringhe durante split e confronti:

```cpp
const auto parts = QStringView{ids}.split(QLatin1Char(','), Qt::SkipEmptyParts);
for (const auto part : parts) {
    bool ok = false;
    const auto id = part.trimmed().toLongLong(&ok);
    if (ok && id > 0) {
        m_watchedSet.insert(id);
    }
}
```

### 3. Chrono Literals
```cpp
using namespace std::chrono_literals;

connect(m_timer, &QTimer::timeout, this, &OpenQAController::onRefreshTimeout);
m_timer->setInterval(std::chrono::seconds(m_refreshInterval));
m_timer->start();
```

---

## 🎨 L'Interfaccia Grafica in QML

Grazie al backend C++, il livello QML si occupa esclusivamente del rendering grafico:

### 1. Icone di Stato Colorate
Ogni card mostra un'icona con codice colore immediato:
- 🔵 **Blu (`system-run`)**: Test in esecuzione
- 🔴 **Rosso (`dialog-error`)**: Test fallito
- 🟡 **Giallo (`dialog-warning`)**: Softfailure
- 🟢 **Verde (`dialog-ok`)**: Passato con successo

### 2. Scheda Cliccabile come Link Diretto
Facendo clic in qualunque punto della card, viene aperto il browser predefinito direttamente alla pagina del test (`Qt.openUrlExternally(model.webUrl)`).

### 3. Barra di Avanzamento
La progress bar standard (`QQC2.ProgressBar`) è collegata direttamente al ruolo C++ `model.progressPercent`.

---

## 🔒 Sicurezza e Semplicità

Il monitor è stato progettato rigorosamente in modalità **read-only**:
- **Nessuna API Key**: le istanze pubbliche (`openqa.opensuse.org`) servono i dati via `GET` senza autenticazione.
- **Nessun segreto su disco**: zero credenziali o accessi a KWallet.
- **Superficie di attacco azzerata**: il plasmoide è un osservatore trasparente privo di privilegi di scrittura.

Un ottimo progetto per openSUSE Hackweek: leggero, nativo e pronto per la distribuzione su openSUSE Tumbleweed e Leap!
