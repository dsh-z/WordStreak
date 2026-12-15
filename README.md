# WordStreak

离线优先的英语单词学习 App：Kotlin + Jetpack Compose + Room，第一版无需登录。

> **分支现状**：`main` 当前包含 Stage 1（UI 框架）、Stage 2（数据库）、Stage 2.1（数据层稳定性与迁移）。Stage 3.1～3.4 与 Stage 5 的功能代码在各自特性分支 / Draft PR 上（#1～#6），合并链：`main → #1 → #2 → #4 → #5 → #6`（#3 为早期日历版本，未进入整合链）。详见 [`docs/PROJECT_HANDOFF.md`](docs/PROJECT_HANDOFF.md)。

## 功能路线

| 阶段 | 内容 |
| --- | --- |
| Stage 1 | UI 框架：首页 / 词库 / 学习 / 日历统计 / 设置五个主页面，底部导航，Material 3 主题 |
| Stage 2 | 数据库：8 个 Entity、DAO、Repository、迁移框架 |
| Stage 2.1 | 数据层稳定性：学习记录快照（`ON DELETE SET NULL`）、v1→v2 迁移、标准 Linux CI |
| Stage 3.1 | 词库管理：词库 / 单词增删改查、搜索、判重、删除确认 |
| Stage 3.2 | 学习流程：选词库学习、翻转卡片、评分原子事务、学习记录持久化 |
| Stage 5 | 学习日历与统计：月度日历、每日统计、连续打卡 |
| Stage 3.3 | 基础复习：待复习列表（新词 / 到期词）、AGAIN / HARD / GOOD / EASY 评分 |
| Stage 3.4 | 复习算法：基于历史间隔的 SM-2-lite 动态间隔，上限 365 天 |

## 技术栈

| 项 | 值 |
| --- | --- |
| 语言 | Kotlin 2.4.21 |
| UI | Jetpack Compose + Material 3 |
| 数据库 | Room 2.8.5（数据库版本 2，`MIGRATION_1_2`） |
| 偏好 | DataStore Preferences |
| 架构 | MVVM + Repository，单 Activity + Navigation Compose |
| 包名 | `com.wordstreak` |
| SDK | minSdk 24，compileSdk / targetSdk 37 |
| 版本 | 0.1.0（versionCode 1） |
| 构建 | AGP 9.5.1，Gradle 9.8.2（Wrapper） |

## 构建与测试

```bash
./gradlew :app:assembleDebug
./gradlew connectedAndroidTest   # 需要 API 34 x86_64 emulator
```

标准构建使用官方 Room 2.8.5。仅在无 glibc 的本地宿主（如 Termux / bionic）上使用兼容构建：

```bash
./gradlew -Pwordstreak.localBionic=true :app:assembleDebug
```

`localrepo/` 为本地打桩依赖，已被 git 忽略，不进入标准 / CI 构建。

CI：`.github/workflows/android-ci.yml`（ubuntu-latest、JDK 21、API 34 emulator），支持对任意分支 `workflow_dispatch` 手动触发。

## 目录结构

```text
app/src/main/java/com/wordstreak/
├── data/         # Room entity / dao / converter、repository、model
├── domain/       # model、usecase（如 ReviewScheduler）
├── ui/           # home、vocabulary、study、review、calendar、settings、components、theme
├── navigation/   # Navigation Compose
├── di/           # AppContainer 轻量服务定位器
├── MainActivity.kt
└── WordStreakApp.kt
docs/PROJECT_HANDOFF.md   # 项目交接文档：阶段、分支、CI、待办
```

## 数据模型

`WordBook`、`Word`、`StudySession`、`StudyRecord`、`ReviewState`、`DailyStat`、`CheckIn`、`UserSetting`。

## 复习间隔（Stage 3.4）

```text
AGAIN = 1 天
HARD  = max(2, ceil(prev × 1.2)) 天
GOOD  = max(4, prev × 2) 天
EASY  = max(7, prev × 3) 天
统一上限 365 天
```
