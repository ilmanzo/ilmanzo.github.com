---
layout: post
title: "Monitoring openQA on KDE Plasma 6: MVC, Observer, and Zero-JS C++20"
description: "Building a lightweight, native KDE Plasma 6 system tray applet in modern C++20 to monitor openQA test suites and job progress."
categories: [programming, desktop, testing]
tags: [kde, plasma, cpp, qt, openqa, linux, architecture, hackweek]
author: Andrea Manzini
date: 2026-09-30
---

A few years ago, I wrote about [getting notifications for openQA jobs](https://ilmanzo.github.io/post/openqa-jobs-notifier/) and praised [openqa-mon](https://github.com/os-autoinst/openqa-mon) for monitoring test suites directly from the terminal. But while working across multiple openSUSE and SUSE test pipelines, I wanted something even more ambient: a discreet system tray widget in KDE Plasma that gives me at-a-glance status, progress bars for running tests, and instant alerts when a job fails—without keeping a dedicated terminal open.

With openSUSE Hackweek around the corner, I set out to build **`plasma-openqa-monitor`**.

Here is the breakdown of how to design a native Plasma 6 widget using **Model-View-Controller (MVC)**, the **Observer pattern**, and **idiomatic C++20**—completely bypassing JavaScript.

<!--more-->

---

## 🧩 What Is a Plasmoid, and How Does It Differ From an App?

Before diving into code, it helps to clarify what a **Plasmoid** (formally a **Plasma Applet**) actually is and why writing one differs fundamentally from building a traditional desktop application (such as [Transistor](https://build.opensuse.org/package/show/home:amanzini/transistor), Kate, or Dolphin):

| Dimension | Standalone Application (e.g. Transistor) | Plasmoid / Plasma Applet (`plasma-openqa-monitor`) |
|---|---|---|
| **Process Model** | Dedicated OS process with its own PID, independent memory space, and Qt event loop. | **In-process**: runs directly inside the `plasmashell` desktop process. |
| **Window Management** | Full Wayland/X11 window managed by KWin (titlebar, min/max/close buttons, Alt-Tab switcher). | **No window decorations**: anchored directly to a panel, system tray, or desktop canvas. |
| **Visual Representations** | Single primary window / responsive layout. | **Dual representation**: `CompactRepresentation` (micro tray icon + badge) and `FullRepresentation` (popup overlay dialog). |
| **Form Factor Adaptability** | Manages its own window geometry and resizes. | Must morph dynamically: horizontal panel (top/bottom), vertical panel (left/right), floating bar, or free-floating desktop widget. |
| **Configuration Storage** | Dedicated config file (e.g. `~/.config/appname.conf`). | Centralized via `KConfigXT` schema (`main.xml`), managed and persisted directly by Plasma inside `plasma-org.kde.plasma.desktop-appletsrc`. |
| **Failure Blast Radius** | If the app crashes or segfaults, only its own window dies. | If a native C++ plugin crashes or leaks memory, it directly impacts `plasmashell`. **Reliability and zero leaks are critical.** |

Because an applet lives *inside* `plasmashell`, keeping its footprint minimal and avoiding CPU or garbage collection spikes isn't just nice to have—it's essential for desktop smoothness.

---

## 🎯 The Architectural Decision: Why Kill JavaScript in Plasmoids?

By default, KDE Plasma widgets are written in QML with embedded JavaScript. While JavaScript is convenient for rapid UI scripting, inside a desktop shell like `plasmashell` it carries hidden costs:

1. **Memory & Garbage Collection Churn**: Each JSON response parsed into JavaScript objects allocates dynamic memory on the QJSEngine heap, requiring GC passes.
2. **Runtime Fragility**: No compile-time checks for API schema changes.
3. **IPC Overhead**: Marshaling data between QML and background services introduces unnecessary serialization.

Instead, Plasma 6 provides first-class support for **C++ QML Extension Plugins** (`QQmlEngineExtensionPlugin`). 

The architecture strictly follows classical **MVC** and the **Observer pattern**:

```
[ openQA Server (REST API) ]
              │
              │  HTTP GET (JSON via QNetworkAccessManager)
              ▼
[ Controller / Observer: OpenQAController ]  <─── (Periodic QTimer & Quick-Add)
              │
              │  Updates internal job structs & emits Qt signals
              ▼
[ Model: OpenQAJobModel (QAbstractListModel) ]
              │
              │  Direct integer roles (zero JS marshaling)
              ▼
[ View: QML / Kirigami ]
  ├── CompactRepresentation.qml  (Tray icon + badge counter)
  └── FullRepresentation.qml     (Popup dashboard + progress bars + cards)
```

In this design:
- **Model (`OpenQAJobModel`)**: Implements `QAbstractListModel`. Exposes job properties (`jobId`, `jobName`, `progressPercent`, `currentStep`, `webUrl`) through fast integer roles directly into Qt Quick's SceneGraph.
- **Controller / Observer (`OpenQAController`)**: Owns the network event loop (`QNetworkAccessManager`), polls the REST API, coordinates pinned jobs, and notifies observers when jobs transition states (e.g. emitting `jobFailedNotification`).
- **View (QML)**: **100% declarative markup**. Zero JavaScript logic or procedural code.

---

## 🔍 Replicating openQA Progress Calculation

If you look at the openQA REST API (`/api/v1/jobs`), there is no single `"progress"` percentage field. How does `openqa-mon` display a real-time progress bar?

Inspecting the upstream [`gopenqa`](https://github.com/os-autoinst/gopenqa) Go client reveals the secret: openQA jobs return an array of `modules` (test steps like `disk_boot`, `host_config`, `transactional_update`, `shutdown`).

Each module has a `result` state:
- Completed modules: `passed`, `softfailed`, `failed`, or `skipped`.
- Currently executing module: `running`.
- Pending modules: `none`.

The progress formula is:

$$\text{Progress} = \frac{\text{completed\_modules}}{\text{total\_modules}} \times 100$$

Here is how we implement this in modern C++20:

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

By extracting `currentStep`, the UI doesn't just show `67%`—it displays `⚡ running 67% (10/15) • step: transactional_update`.

---

## ⚡ Idiomatic Modern C++20 Features in Qt 6

Modern C++ with Qt 6 feels radically different from legacy Qt 4/5 code. We leverage several C++20 and Qt 6 features:

### 1. `std::ranges` for Clean Data Manipulation
No raw loops or manual iterators. Filtering and status counts are expressive and safe:

```cpp
int OpenQAJobModel::failedCount() const noexcept {
    return static_cast<int>(std::ranges::count_if(m_jobs, &OpenQAJob::isFailed));
}

int OpenQAJobModel::runningCount() const noexcept {
    return static_cast<int>(std::ranges::count_if(m_jobs, &OpenQAJob::isRunning));
}
```

Removing a watched job uses `std::erase_if`:

```cpp
void OpenQAController::removeWatchedJob(qint64 jobId) {
    if (m_watchedSet.remove(jobId)) {
        // ... update config string ...
        std::erase_if(m_watchedJobs, [jobId](const auto &j) {
            return j.id == jobId;
        });
        mergeAndCommit();
    }
}
```

### 2. Zero-Allocation String Views
Instead of allocating temporary `QString` objects when parsing and comparing strings, we use `QStringView` and `QLatin1StringView`:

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

### 3. Chrono Literals with `QTimer`
```cpp
using namespace std::chrono_literals;

connect(m_timer, &QTimer::timeout, this, &OpenQAController::onRefreshTimeout);
m_timer->setInterval(std::chrono::seconds(m_refreshInterval));
m_timer->start();
```

---

## 🎨 The Declarative View: Pure QML

Because all data logic and state reside in C++, the QML layer is purely structural.

### 1. Colored Status Badges
Instead of plain text, each job card displays a color-coded icon badge:
- 🔵 **Blue (`system-run`)**: Test currently executing
- 🔴 **Red (`dialog-error`)**: Test failed
- 🟡 **Yellow (`dialog-warning`)**: Softfailure
- 🟢 **Green (`dialog-ok`)**: Passed

```qml
Rectangle {
    Layout.preferredWidth: 28
    Layout.preferredHeight: 28
    radius: 14
    color: {
        if (model.jobState === "running") return Qt.rgba(0.2, 0.6, 1.0, 0.18);
        if (model.jobResult === "failed") return Qt.rgba(0.9, 0.2, 0.2, 0.18);
        if (model.jobResult === "softfailed") return Qt.rgba(0.95, 0.65, 0.1, 0.18);
        if (model.jobResult === "passed") return Qt.rgba(0.18, 0.8, 0.44, 0.18);
        return Qt.rgba(0.5, 0.5, 0.5, 0.15);
    }

    Kirigami.Icon {
        anchors.centerIn: parent
        width: 16
        height: 16
        source: {
            if (model.jobState === "running") return "system-run";
            if (model.jobResult === "failed") return "dialog-error";
            if (model.jobResult === "softfailed") return "dialog-warning";
            if (model.jobResult === "passed") return "dialog-ok";
            return "alarm-symbolic";
        }
        color: {
            if (model.jobState === "running") return "#2980b9";
            if (model.jobResult === "failed") return Kirigami.Theme.negativeTextColor;
            if (model.jobResult === "softfailed") return "#e67e22";
            if (model.jobResult === "passed") return Kirigami.Theme.positiveTextColor;
            return Kirigami.Theme.disabledTextColor;
        }
    }
}
```

### 2. Clickable Cards Directly Linking to openQA Web UI
Clicking anywhere on the job card opens the browser directly to `https://openqa.opensuse.org/tests/<id>`:

```qml
MouseArea {
    id: cardClickArea
    anchors.fill: parent
    cursorShape: Qt.PointingHandCursor
    hoverEnabled: true
    onClicked: Qt.openUrlExternally(model.webUrl)
}
```

### 3. Progress Bar Binding
```qml
QQC2.ProgressBar {
    Layout.fillWidth: true
    Layout.preferredHeight: 6
    visible: model.jobState === "running" && model.hasProgress
    from: 0
    to: 100
    value: model.progressPercent
}
```

---

## 🔒 Security: Keeping It Read-Only

We deliberately designed this monitor as **read-only**:
- **Zero API Keys**: Public instances (`openqa.opensuse.org`) serve test data without authentication.
- **Zero Secret Storage**: No API secrets stored in plain text or requiring KWallet unlocks.
- **Zero Attack Surface**: The widget cannot trigger job restarts or cancellations. It is a pure, unprivileged observer.

---

## 🚀 Wrapping Up

Building a KDE Plasma 6 widget with a native C++20 plugin strikes the ideal balance between desktop ergonomics and system resource efficiency:
- Instant UI responsiveness with `QAbstractListModel`.
- Direct hardware integration via KDE system tray.
- Zero JavaScript overhead.

The code and build scripts are organized ready for packaging into openSUSE Factory / Tumbleweed. Happy hacking!
