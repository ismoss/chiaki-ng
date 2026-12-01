# AGENTS.md — zh-cn 维护分支

本仓库是 [chiaki-ng](https://github.com/chiaki-ng/chiaki-ng) 的**简体中文界面分支**，基于上游 `v1.10.1` tag。
上游：`https://github.com/chiaki-ng/chiaki-ng`（GPLv3，`LICENSES/` 与 `COPYING` 不得改动）。

## 分支纪律

| 分支 | 用途 |
|---|---|
| `zh-cn` | **唯一工作分支**。只允许 i18n 相关改动（翻译文件、翻译管线、语言设置/选择器、QML 里的 `qsTr()` 包裹） |
| `main` | 跟随上游，不在此提交功能改动 |

`zh-cn` 不掺入任何功能提交（DualSense、陀螺仪、渲染后端、HDR 等），否则以后无法干净地跟上上游。

克隆后默认在 `main`，必须切过来：

```sh
git clone https://github.com/ismoss/chiaki-ng.git
cd chiaki-ng
git checkout zh-cn
git remote add upstream https://github.com/chiaki-ng/chiaki-ng.git
```

**同步上游新版本**：`git fetch upstream --tags`，然后 `git rebase v1.10.x`。`.ts` 冲突不必手解——冲突时以任一版本为准，重跑一次 `lupdate` 即可重新生成。

## 翻译维护

界面文案能翻译的前提是 `qsTr("...")` 包裹。上游仍有裸字面量，**新加或改动的可见文案必须包 `qsTr()`**，否则 `lupdate` 收不到、永远显示英文。

改完源码后刷新词条（两个 `.ts` 必须同时更新，`chiaki_en.ts` 也参与编译）：

```sh
lupdate gui/src gui/include \
  -ts gui/translations/chiaki_en.ts gui/translations/chiaki_zh_CN.ts \
  -locations relative -no-obsolete
```

- 未译条目标为 `type="unfinished"`，运行时回落英文源串，属正常状态，不必硬翻。
- `qt_add_lrelease` 在构建时把 `.ts` 编译成 `.qm` 并以 `:/i18n` 前缀嵌入二进制，改完 `.ts` 重新构建即生效，无需分发语言文件。
- 术语沿用现有译文：Host=主机、Controller=手柄、Register=注册、Settings=设置、Stream=串流。

## 构建（Windows）

上游 `doc/platform-build.md` 指向的 `appveyor-win.sh` 是 Qt5/MSVC 旧脚本，**现役路径是 MSYS2**，参照 `.github/workflows/build-msys2.yml`。以下为实测可用的顺序（MSYS2 mingw64 shell 内执行）：

```sh
# 0. 包（含 qt6-tools 提供 lupdate/lrelease；python-protobuf 供 nanopb 生成器）
pacman -S --needed mingw-w64-x86_64-{gcc,cmake,curl,fast_float,fftw,json-c,libevent,lcms2,libdovi,meson,miniupnpc,nasm,ninja,openssl,opus,pkgconf,protobuf,python,python-psutil,python-glad,python-jinja,python-pip,python-protobuf,qt6-base,qt6-declarative,qt6-svg,qt6-tools,shaderc,speexdsp,spirv-cross,vulkan,vulkan-headers}
pacman -S --needed git make unzip zip ca-certificates

# 1. libplacebo（版本必须与 CI 一致，装在 /mingw64）
LIBPLACEBO_VERSION=3be579e6c7f6b421d9ac3ab4860edc437c50b3eb scripts/build-libplacebo-windows.sh .
#    网络中断导致子模块克隆失败时：进入 libplacebo/ 补 git submodule update --init --recursive，
#    再 git checkout <上面的 commit>，然后 meson setup --prefix /mingw64 -Dxxhash=disabled build
#    && ninja -Cbuild install

# 2. ffmpeg：CI 用 streetpea/FFmpeg-Builds 的 n9.0 win64-gpl-shared，解压后 bin/include/lib 覆盖进 /mingw64
# 3. sdl2-compat + hidapi（装进 /mingw64，并把 sdl2-compat.pc 复制成 sdl2.pc）
INSTALL_PREFIX=/mingw64 scripts/build-sdl2-compat.sh .
INSTALL_PREFIX=/mingw64 scripts/build-hidapi.sh .
cp /mingw64/lib/pkgconfig/sdl2-compat.pc /mingw64/lib/pkgconfig/sdl2.pc

# 4. 配置与编译
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCHIAKI_ENABLE_CLI=OFF
cmake --build build --config Release --target chiaki
```

产物：`build/gui/chiaki.exe`（约 6.3 MiB）。

**直接双击跑不起来**，缺 Qt 与 `libcpp-steam-tools.dll`。运行前把 `/mingw64/bin` 和 `build/third-party/cpp-steam-tools` 加进 `PATH`；要分发给别人用 `scripts/deploy-windows-msys2.sh` 打包。

## 当前状态（2026-12-01 核实）

- 基线 `v1.10.1`；上游最新正式 release 同为 `v1.10.1`（上游 `main` 已多 5 个非发布提交）。
- 词条 **712** 条，已译 **644**，未译 **68**（回落英文）。
- 界面语言在设置里切换，改完需重启生效；`system` 会按系统语言选择。
- `RegistDialog` 只在向真实主机注册时出现，验证它需要局域网内有 PS4/PS5；否则只能核对词条覆盖。
