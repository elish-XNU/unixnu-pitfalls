# UniXNU / elish 坑点记录

记录已定位的移植和构建问题。未验证的现象或因果关系单独标注；历史修复不代表 GPU 渲染已经成功。本页证据中的设备仓均以 `elish-XNU/UniXNU-elish@fe2235f` 为基准。

## PM4 type-4 包头 count 字段取错

- **症状**：内核 IB 校验误判有效长度，曾将 173 dword 的提交截为 2 dword。
- **根因**：type-4 的 count 在 bits 6:0，误读了 bits 29:16。
- **正确做法**：统一三个 PM4 walker 的字段解析，按完整包边界核对有效长度。修后记录有 241/241 dword，GPU hang 仍存在。
- **证据位置**：设备仓 [`NOTES-night.md:144–150`](https://github.com/elish-XNU/UniXNU-elish/blob/fe2235f/NOTES-night.md#L144-L150)，`HANDOFF-2026-12-07.md:402`；Adreno650 历史提交 `5df39c9`、`a837839`、`25f8445`。

## Client VA 窗口与内核探针 IB 重叠

- **症状**：客户端 VA 从 `0x20000000` 开始，与探针 IB 的 `0x20004000` 重叠。
- **根因**：客户端分配窗口没有排除探针保留的地址范围。
- **正确做法**：统一更新设备公布的 VA 范围与实际分配窗口，保留探针地址；历史修复将窗口移到 `0x20006000`。该修复消除了别名，但未解决全部 hang。
- **证据位置**：设备仓 [`NOTES-night.md:60–70`](https://github.com/elish-XNU/UniXNU-elish/blob/fe2235f/NOTES-night.md#L60-L70)，提交 `16a195d048faed0037cadc3ad15a3ddc16c0fef1`。

## OwnedCoherent 广告和 device floor

- **症状**：缺少 `gpu-io-coherent=1` 时，device floor 拒绝设备，报缺少 HOST_VISIBLE、HOST_COHERENT、HOST_CACHED。
- **根因**：驱动的 OwnedCoherent 广告受该参数及驱动自身的 coherent 支持控制；仅添加参数而驱动不消费它也无效。
- **正确做法**：使用支持且正确维护 coherence 的驱动，并设置相应启动参数；用 runtime floor 和实际 GPU 完成证据分别判断，不把广告当作硬件一致性的证明。
- **证据位置**：设备仓 [`NOTES-night.md:16–17,264–265`](https://github.com/elish-XNU/UniXNU-elish/blob/fe2235f/NOTES-night.md#L261-L265)、[`HANDOFF-2026-12-07.md:131,142–146`](https://github.com/elish-XNU/UniXNU-elish/blob/fe2235f/HANDOFF-2026-12-07.md#L131-L146)。

## A650 SQE 固件同名不同内容

- **症状**：使用相同 GPU 型号或 `a650_sqe.fw` 文件名，仍可能得到不同固件。
- **根因**：linux-firmware 版本为 31964 B，alioth/K40 vendor 版本为 31632 B，不是同一份。
- **正确做法**：记录来源、长度和 SHA-256；linux-firmware 版本记录为 `c863ceac3a823af215205d7803776bfdc68098c2c2a5d2fd05b4aa77cd336b4b`。换固件能否修复 hang **未验证**。
- **证据位置**：设备仓 [`NOTES-night.md:242,307–310`](https://github.com/elish-XNU/UniXNU-elish/blob/fe2235f/NOTES-night.md#L307-L310)，提交 `77fee07`、`fe2235f`。

## metal_source_sha256 不含 mtime

- **症状**：仅修改源码时间戳时，插件 source hash 不变；不能据此判断是否重新编译。
- **根因**：按排序后的相对路径和文件字节计算 SHA-256，仅纳入 `.h/.mm/.cpp/.rs/.patch`，排除 `.git` 和顶层 `tools`，不读取 mtime。
- **正确做法**：按同一规则计算，再用产物本身的 hash 核对二进制身份；不要把 source hash 当作编译器、SDK 或签名的完整指纹。
- **证据位置**：内核仓 [`scripts/build-adreno-metal-plugin.py:45–52`](https://github.com/elish-XNU/UniXNU/blob/85e22509ce0e599d31fb60bfbe4af253dc0ca6b2/scripts/build-adreno-metal-plugin.py#L45-L52)，设备仓 [`tools/linux-plugin-build/build-plugin-linux.sh:80–89`](https://github.com/elish-XNU/UniXNU-elish/blob/fe2235f/tools/linux-plugin-build/build-plugin-linux.sh#L80-L89)。

## ldid 与 Mac codesign 签名 flags 不同

- **症状**：Linux ldid 产物 `flags=0x0(none)`，参考 Mac codesign 产物 `0x2(adhoc)`。
- **根因**：两种构建签名路径生成的 CodeDirectory flags 不同；是否造成设备拒绝该插件 **未验证**。
- **正确做法**：比较实际签名元数据与参考产物，并通过正常签名验证确认加载兼容性，不能仅凭 flags 推断启动失败。
- **证据位置**：设备仓 [`HANDOFF-2026-12-07.md:354–356,380–389`](https://github.com/elish-XNU/UniXNU-elish/blob/fe2235f/HANDOFF-2026-12-07.md#L374-L389)。

## 构建输入不能放 /tmp

- **症状**：tmpfs 被清空后，归档、Data seed、驱动输入和实机证据丢失。
- **根因**：下一轮仍需复用的文件存于临时文件系统；缩容是否为此次清空的直接触发原因 **未验证**。
- **正确做法**：源码入 git，不可重建输入放 `.cache/inputs/` 并登记 `inputs.json`，`/tmp` 仅用于一次性文件。
- **证据位置**：设备仓 [`HANDOFF-2026-12-07.md:19–27,54–56`](https://github.com/elish-XNU/UniXNU-elish/blob/fe2235f/HANDOFF-2026-12-07.md#L19-L27)，[`docs/RULES.md:6–9`](https://github.com/elish-XNU/UniXNU-elish/blob/fe2235f/docs/RULES.md#L6-L9)。

## 删除构建产物前必须出清单

- **症状**：历史记录中 build-132 镜像已删除而重建失败；另有曾删除 45 个 build 目录、包含 GPU 可用版本的报告，具体数量及版本 **未验证**。
- **根因**：删除前未充分确保产物可复现并保存对应证据。
- **正确做法**：先登记目录内容、SHA-256、重建命令；不可重建的产物保留。先验证可重建性，再做清理。
- **证据位置**：设备仓 [`HANDOFF-2026-12-07.md:169`](https://github.com/elish-XNU/UniXNU-elish/blob/fe2235f/HANDOFF-2026-12-07.md#L169)，[`docs/RULES.md:11–14`](https://github.com/elish-XNU/UniXNU-elish/blob/fe2235f/docs/RULES.md#L11-L14)，工作规则提交 `2d93d63`。

## tu_cs EXTERNAL 模式的越界写风险

- **症状**：历史实验添加了 `TU CS OVERFLOW` 容量检查；固定 slack 和整 BO 预留均未解决 hang。实际越界写 **未验证**。
- **根因**：外部缓冲区必须遵守容量边界，不能按可无限扩展的缓冲区处理；早期 IB 截断判断还受 PM4 解析错误影响。
- **正确做法**：保持边界检查及错误传播，记录真实写入长度；不要以固定 slack 代替边界校验。容量并非已证实的 hang 根因。
- **证据位置**：设备仓 [`NOTES-night.md:105–108,120–131`](https://github.com/elish-XNU/UniXNU-elish/blob/fe2235f/NOTES-night.md#L105-L131)，`HANDOFF-2026-12-07.md:409`。

## DefaultColorSpaceIsSRGB 与 CA 选择 10 位格式（假设，未验证）

- **症状**：CA 路径曾请求 550 格式，怀疑与显示属性有关。
- **根因**：**未验证**。`DefaultColorSpaceIsSRGB=false` 只在 macOS 后端条件编译块中；设备内核未编译该块，尚无证据证明该属性决定 CA 选择 10 位格式。
- **正确做法**：先确认设备实际发布的属性及 CA 消费路径，再进行单变量格式实验。不要把修改未编译的属性或未启动到 CA 的镜像当成验证结果。
- **证据位置**：设备仓 [`HANDOFF-2026-12-07.md:319–320,358–372,374–389`](https://github.com/elish-XNU/UniXNU-elish/blob/fe2235f/HANDOFF-2026-12-07.md#L358-L389)，GopFramebuffer `NativeLegacyDisplay.cpp:1040–1236`（历史版本）。
