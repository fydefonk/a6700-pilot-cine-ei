# a6700-pilot-cine-ei

English · [中文](README.zh-CN.md)

**Pilot 模块：在 Sony ILCE-6700（固件 2.00）上解锁 FX30 的 Cine EI / Cine EI Quick。**

这是一个 [Pilot](https://github.com/Himpq/Pilot) 模块，在 a6700 上解锁 `Log Shooting`
里的 FX30 **Cine EI** 与 **Cine EI Quick** 选项，以及它们背后的 Base ISO /
Exposure Index 菜单组。

> ### ⚠️ 启用前务必读完
>
> **这个功能会写入 flash。** 索尼的 `set_log_shooting()` 会把 Log 模式
> `2`（Cine EI Quick）/ `3`（Cine EI）持久化到非易失存储。**和大多数 Pilot 模块不同，
> 拔电池并不能完全撤销它** —— 机身可能停留在 Cine EI 状态、EI 面板被锁死。
>
> 模块**默认禁用**，并且内置了自动修复路径（下次开机时纠正这个状态），
> 但启用前请先读
> [关闭前必读](modules/cine_ei/README.zh-CN.md#关闭前必读)。

## 状态

| | |
| --- | --- |
| 机身 | Sony ILCE-6700（a6700） |
| 固件 | 2.00 |
| Pilot 模块 ABI | 2 |
| 依赖 | `pilot_menu_ui.so`（必须**先加载**） |
| 补丁类型 | 运行时仅 RAM —— **但功能本身会持久化到 flash** |
| 默认 | **禁用** |
| 主机测试 | 91 passed, 0 failed |
| 实机验证 | ✅ ILCE-6700 FW 2.00 |

## 为什么是独立仓库

上游 [Pilot](https://github.com/Himpq/Pilot) 还没公开完整的 Cine EI RAM 补丁 ——
现有公开研究并不完整，并且已知存在两个未解决的问题：Auto ISO 下曝光不对、
Cine EI 不出现在主菜单。上游正在搭建 NVRAM 调查框架（防止无效选项状态导致相机崩溃），
等这些问题解决后**计划把 Cine EI 整合进 Pilot Utils**。

在那之前，本仓库作为**临时社区模块**存在，并已登记在上游的 `community.json` 里。
如果上游之后推出官方 Cine EI，请优先用官方的。

完整讨论见 [issue #64](https://github.com/Himpq/Pilot/pull/64)。

## 安装

1. 从[最新 Release](https://github.com/fydefonk/a6700-pilot-cine-ei/releases) 下载 `pilot_cine_ei.so`。
2. 拷到 SD 卡上其他 Pilot 模块旁边。
3. 在 `/pilot/modules.json` 里加到 `pilot_menu_ui.so` **之后**，且开关保持**关闭**：

```json
{
  "modules": {
    "pilot_menu_ui.so": true,
    "pilot_cine_ei.so": false
  }
}
```

4. 从 Pilot 菜单启用，或在模块的 `config.txt` 里设 `enabled=1`。

## 仓库结构

```
modules/cine_ei/
├── README.md / README.zh-CN.md   完整文档（三层补丁表、状态机、故障现象）
├── pilot_cine_ei_offsets.h       偏移表、stock/补丁字节、守卫值
├── pilot_cine_ei_tool.c          补丁引擎：解析、校验、写入、验证、回滚
├── pilot_cine_ei.c               模块入口、MenuUI 注册、配置、工作线程
├── pilot_cine_ei.h               共享声明
├── localization.h                中英文字符串
├── module.json                   Pilot 模块元数据
├── modules.example.json          modules.json 片段示例
├── build.sh                      交叉编译（Linux 工具链）
└── tests/test_cine_ei.c          主机单元测试，91 项
```

## 编译

需要 aarch64 交叉编译器 + 含相机 libc 2.25 的 sysroot：

```bash
bash modules/cine_ei/build.sh
```

在 Windows 上，本模块用 **zig cc**（自带 clang）编译：

```bash
zig cc -target aarch64-linux-gnu.2.25 -std=c11 -O2 -mcpu=generic \
  -fno-stack-protector -fPIC -fvisibility=hidden -Wall -Wextra -Werror \
  -DPILOT_MODEL_A6700 -I patch -I sdk -I modules/menu_ui -I modules/cine_ei \
  -c modules/cine_ei/pilot_cine_ei_tool.c -o pilot_cine_ei_tool.o
```

构建**可复现**：发布的 `.so` 由提交进仓库的源码重新编译得到，SHA-256 与公布值完全一致。

### 主机测试（不需要相机）

```bash
cc -std=c11 -O1 -Wall -Wextra -UNDEBUG -DCINE_EI_HOST_TEST \
   -I patch -I sdk -I modules/cine_ei \
   modules/cine_ei/tests/test_cine_ei.c -o test_cine_ei && ./test_cine_ei
# 91 passed, 0 failed
```

⚠️ **`-UNDEBUG` 是必须的**：不加的话 `assert()` 会被编译掉，测试会在什么都没检查的情况下「通过」。

## 已知的上游问题（与本模块无关）

`menu_ui` 的横幅用索尼原生的录制时间字体（RID `0x0207A018`）渲染，
该字体只有数字和拉丁字符，所以在中文机身上任何 CJK 字符都会显示成豆腐块。
**这影响所有弹中文横幅的模块**，不只是这一个。

本模块的做法是 `toast_*` 字符串**在中英文两种语言下都保持 ASCII**，
而菜单标签与 `desc_*` 照常翻译（SigmaUI 会自己预栅格化雅黑字形）。
已在上游提 [issue #65](https://github.com/Himpq/Pilot/issues/65)。

## 许可

**GPL-3.0-only。** 偏移源自三个 GPL-3.0 项目 —— 完整署名见 [NOTICE.md](NOTICE.md)。

## 免责声明

非索尼官方出品，索尼不提供支持或测试。改装相机可能使保修失效，风险自负。
