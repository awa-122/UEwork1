# UEwork1

Unreal Engine 5.6 第三人称 C++ 课程作业工程（模块名 `uework1`）。

## 环境要求

| 项目 | 版本 |
| --- | --- |
| Unreal Engine | 5.6 |
| Visual Studio | 2022，勾选「使用 C++ 的游戏开发」工作负载 + Windows 10/11 SDK |
| 平台 | Windows x64 |

## 克隆后怎么跑起来

```powershell
git clone https://github.com/awa-122/UEwork1.git
cd UEwork1
```

1. 右键 `uework1.uproject` → **Generate Visual Studio project files**（生成 `uework1.sln`）。
2. 打开 `uework1.sln`，配置选 **Development Editor / Win64**，生成解决方案。
3. 双击 `uework1.uproject` 打开编辑器。

> 如果打开时提示 *modules are missing or built with a different engine version*，选 **Yes** 让它重新编译即可。

## 目录结构

```
UEwork1/
├─ uework1.uproject      工程入口
├─ Config/               工程配置（DefaultEngine.ini 等）
├─ Content/              美术与关卡资产（.uasset / .umap）
├─ Source/               C++ 模块
│  └─ uework1/
│     ├─ Public/         WarriorBaseCharacter、WarriorHeroCharacter、WarriorHeroController…
│     └─ Private/
└─ .github/
```

## 提交约定

**只提交** `Content/`、`Config/`、`Source/`、`*.uproject` 和本 README。

下面这些是可再生的本地产物，已被 `.gitignore` 排除，**不要**提交：

- `Binaries/`、`Intermediate/`（编译产物，会随每次编译变化）
- `Saved/`（日志、自动保存、崩溃记录）
- `DerivedDataCache/`、`.vs/`、`*.sln`、`*.VC.db`

克隆体积说明：`Content/` 约 680 MB，首次 `clone` 会比较慢，属正常现象。

## 修改 Content 后的注意事项

UE 的 `.uasset` 是二进制文件，无法像代码那样合并。多人协作时：

- 尽量不要两个人同时改同一个资产；
- 提交前先在编辑器里保存，退出编辑器再提交，避免提交到半写入的文件；
- 发生冲突时不要强行 merge，直接找对方确认保留哪一版。
