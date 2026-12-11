# LG200 / loonggpu driver stack audit

LG200 图形驱动栈的只读审计与验证证据仓库。覆盖四个 phorcys 仓库：

- `phorcys/unofficial-loongarch-intrinsics-guide` (lg200_wip)
- `phorcys/loonggpu-kernel-dkms` (lg200_oss_v2_packed)
- `phorcys/libdrm-loonggpu` (lg200_oss_dev)
- `phorcys/mesa-loonggpu` (lg200_oss_v2_packed)

## 内容

- `AUDIT-REPORT.md` — 完整审计报告：仓库状态、intrinsics 使用审计、
  guide 结构/交叉校验、溯源链验证、未覆盖项。
- `verification/` — 原始验证输出（check_gpu.py 带/不带 --mesa、汇总数据）。

## 核心结论

1. 内核 v2（207 个 .c/.h）零直接使用 LoongArch intrinsics；主体为标准内核 API
   + drm_gpuvm/drm_exec（v2 主流模型）。mesa 仅 xxhash.h 用 8 个标准 LSX
   intrinsic，guide 均有条目。LG200 GPU 指令由编译器经 lg200.xml 生成。
2. `check_gpu.py --mesa` 全部 10 项校验通过：768 行 / 12 格式 / 7 族 / 33 状态块。
3. 溯源链完整：mesa pinned 记录的 guide tsv sha256 与 guide lg200_wip 当前版本
   完全一致（`2d285998...`）；pinned 表是 guide tsv 的 20 列投影（guide 26 列）。

## 复跑

见 AUDIT-REPORT.md 各节给出的命令。全部只读，未修改上游仓库。
