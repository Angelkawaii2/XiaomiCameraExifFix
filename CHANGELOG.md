# 更新日志

本日志根据提交历史整理。修改源码的发布使用 `0.X.YYMMDD` 格式；仅更新 README、许可证或持续集成配置的提交不单独分配版本号。

## 0.17.261213 — 2026-12-13

- 新增经过样张验证的 `Xiaomi 18` 配置，补充 17 mm 超广角、23 mm 广角和 75 mm 长焦的镜头映射。

## 0.16.261202 — 2026-12-02

- 新增经过样张验证的 10 款新机型配置及镜头映射：`Xiaomi 18 Pro`、`Xiaomi 18 Pro Max`、`Xiaomi 17 Max`、`Xiaomi 17T`、`Xiaomi 17T Pro`、`Xiaomi MIX Flip 2`、`Xiaomi Civi 5 Pro`、`REDMI K100`、`REDMI K100 Pro`、`REDMI K100 Pro Max`。

## 0.15.260831 — 2026-08-31

- 新增经过样张验证的 Xiaomi 17 配置：机型名称为 `Xiaomi 17`，补充 17 mm 超广角、23 mm 广角和 60 mm 长焦的镜头映射。
- 修复 DNG 文件名带 Android 冲突后缀（例如 ` (1)`）时无法匹配伴生 JPG 的问题；现在会自动尝试不带后缀的同名 JPG。
- 修复 DNG 的 `EXIF:ExifVersion` 不再固定写为 `0220`：优先复制伴生 JPG 的字段值，字段缺失时才回退到 `0220`。已验证 Xiaomi 17 伴生 JPG 的值为 `0230`。
- 将 `--delete-trash-jpg` 的默认值改为关闭，避免未显式指定参数时删除伴生 JPG。
- 清理写入参数中的多余引号，避免 EXIF 文本字段被写入引号字符。

## 0.14.260707 — 2026-07-07

- 新增 Xiaomi 17 Ultra 的四摄镜头映射。
- 增强元数据读取回退逻辑：可从 IFD1 或 DNG 读取机型和厂商信息，并在 JPG 缺少焦距时使用 DNG 焦距。
- 写入 DNG 时补充 `EXIF:Make`，改善元数据完整性。

## 0.13.250403 — 2025-04-03

- 新增 Xiaomi 15 Ultra 的超广角、广角、长焦和超级长焦镜头映射。

## 0.12.241129 — 2024-11-29

- 新增 Xiaomi 15 与 Xiaomi 15 Pro 的镜头映射。

## 0.11.240726 — 2024-07-26

- 新增 Xiaomi Mix Flip、Xiaomi MIX Fold 4 和 Redmi K70 Ultra 的镜头映射。

## 0.10.240406 — 2024-04-06

- 为 Xiaomi 14 Ultra 补充 12 mm 超广角镜头映射。

## 0.9.240323 — 2024-03-23

- 新增 Xiaomi Civi 4 Pro 与 Xiaomi Mix Fold 3 的镜头映射。
- 将路径、演示模式和元数据选项改为命令行参数，并同步更新 Windows 批处理启动脚本。
- 改进 Windows 镜头属性和错误统计的输出信息。

## 0.8.240306 — 2024-03-06

- 初步支持 Xiaomi 14 Ultra 的广角、长焦和超级长焦镜头映射。

## 0.7.240129 — 2024-01-29

- 从 Xiaomi 13 Ultra、Xiaomi 14 和 Xiaomi 14 Pro 的镜头名称中移除 35 mm 等效焦距文字，保持 `LensModel` 名称简洁一致。

## 0.6.240102 — 2024-01-02

- 新增使用 DNG 原始焦距、ISO、光圈和快门数据的选项。
- 新增 Windows 高级照片属性所需的 XMP 镜头元数据。
- 增加 Windows `run.bat` 启动脚本，并完善缺失伴生 JPG 时的处理逻辑。

## 0.5.231230 — 2023-12-30

- 新增 Xiaomi 14 与 Xiaomi 14 Pro 的超广角、广角和长焦镜头映射。

## 0.4.231216 — 2023-12-16

- 优化运行日志，新增彩色日志和处理统计信息。
- 改进缺失标签、缺失 JPG 和待清理 JPG 的提示与计数。
- 补充 Xiaomi 13 Ultra 的额外镜头焦距映射。

## 0.3.231209 — 2023-12-09

- 补充 Xiaomi 13 Ultra 的超广角与长焦焦距映射。
- 调整默认日志级别，并改善删除伴生 JPG 时的消息输出。

## 0.2.231122 — 2023-11-22

- 修复未知焦距错误信息中的字符串引号语法问题。

## 0.1.231122 — 2023-11-22

- 首次发布：从伴生 JPG 读取 EXIF，写入小米专业模式 Raw／UltraRaw DNG 中缺失的 GPS、镜头、焦距和机型信息。
- 初始支持 Xiaomi 13 Ultra，并提供机型名称重写、演示模式和 Raw 伴生 JPG 清理功能。

## 未单独发布的文档与工程更新

- 2023-11-22：新增许可证、GitHub Actions 工作流并更新 README。
- 2024-01-02、2024-03-15：更新 README、持续集成配置和使用说明。
- 2025-04-03、2025-08-06：更新 README 排版和支持机型说明。
- 2026-08-31：更新 GitHub Actions 工作流和依赖文件编码，加入可复现的安装、语法、静态检查、命令行和 ExifTool 可用性验证。

# Changelog

This changelog is reconstructed from the commit history. Releases that modify source code use the `0.X.YYMMDD` format. README, license, and continuous-integration-only changes do not receive standalone version numbers.

## 0.17.261213 — 2026-12-13

- Added a sample-verified `Xiaomi 18` profile with lens mappings for the 17 mm ultra-wide, 23 mm wide, and 75 mm telephoto cameras.

## 0.16.261202 — 2026-12-02

- Added sample-verified lens mappings for 10 new devices: `Xiaomi 18 Pro`, `Xiaomi 18 Pro Max`, `Xiaomi 17 Max`, `Xiaomi 17T`, `Xiaomi 17T Pro`, `Xiaomi MIX Flip 2`, `Xiaomi Civi 5 Pro`, `REDMI K100`, `REDMI K100 Pro`, and `REDMI K100 Pro Max`.

## 0.15.260831 — 2026-08-31

- Added a sample-verified Xiaomi 17 profile with lens mappings for the 17 mm ultra-wide, 23 mm wide, and 60 mm telephoto cameras. The model name is `Xiaomi 17`.
- Fixed companion-JPG matching for DNG filenames with Android conflict suffixes such as ` (1)` by trying the basename without the suffix.
- Replaced the hard-coded DNG `EXIF:ExifVersion` value of `0220` with the value from the companion JPG, falling back to `0220` only when the tag is missing. Xiaomi 17 companion JPGs were verified as `0230`.
- Changed `--delete-trash-jpg` to default to off, preventing companion JPG deletion unless the option is explicitly supplied.
- Removed unnecessary quoting from metadata write arguments so EXIF text values are not written with literal quote characters.

## 0.14.260707 — 2026-07-07

- Added four-camera lens mappings for Xiaomi 17 Ultra.
- Improved metadata fallback: model and make can be read from IFD1 or DNG data, and DNG focal length is used when the JPG lacks it.
- Added `EXIF:Make` when writing DNG metadata for more complete output.

## 0.13.250403 — 2025-04-03

- Added ultra-wide, wide, telephoto, and super-telephoto lens mappings for Xiaomi 15 Ultra.

## 0.12.241129 — 2024-11-29

- Added lens mappings for Xiaomi 15 and Xiaomi 15 Pro.

## 0.11.240726 — 2024-07-26

- Added lens mappings for Xiaomi Mix Flip, Xiaomi MIX Fold 4, and Redmi K70 Ultra.

## 0.10.240406 — 2024-04-06

- Added the 12 mm ultra-wide lens mapping for Xiaomi 14 Ultra.

## 0.9.240323 — 2024-03-23

- Added lens mappings for Xiaomi Civi 4 Pro and Xiaomi Mix Fold 3.
- Moved paths, dry-run mode, and metadata options to command-line arguments, and updated the Windows batch launcher accordingly.
- Improved Windows lens-property metadata and processing-status messages.

## 0.8.240306 — 2024-03-06

- Added initial Xiaomi 14 Ultra mappings for the wide, telephoto, and super-telephoto cameras.

## 0.7.240129 — 2024-01-29

- Removed 35 mm-equivalent focal-length text from Xiaomi 13 Ultra, Xiaomi 14, and Xiaomi 14 Pro lens names to keep `LensModel` values concise and consistent.

## 0.6.240102 — 2024-01-02

- Added an option to use original DNG focal length, ISO, aperture, and shutter data.
- Added XMP lens metadata for Windows Advanced Photo properties.
- Added the Windows `run.bat` launcher and improved handling when companion JPG files are missing.

## 0.5.231230 — 2023-12-30

- Added ultra-wide, wide, and telephoto lens mappings for Xiaomi 14 and Xiaomi 14 Pro.

## 0.4.231216 — 2023-12-16

- Improved runtime logging with colors and processing statistics.
- Improved notices and counters for missing tags, missing JPG files, and JPG files selected for cleanup.
- Added extra Xiaomi 13 Ultra focal-length mappings.

## 0.3.231209 — 2023-12-09

- Added Xiaomi 13 Ultra ultra-wide and telephoto focal-length mappings.
- Adjusted the default log level and improved the companion-JPG deletion message.

## 0.2.231122 — 2023-11-22

- Fixed quoting syntax in the unknown-focal-length error message.

## 0.1.231122 — 2023-11-22

- Initial release: read EXIF from companion JPG files and write missing GPS, lens, focal-length, and model metadata to Xiaomi Pro-mode Raw and UltraRaw DNGs.
- Initially supported Xiaomi 13 Ultra, model-name rewriting, dry-run mode, and cleanup of Raw companion JPG files.

## Documentation and engineering updates without standalone releases

- 2023-11-22: Added the license, GitHub Actions workflow, and README updates.
- 2024-01-02 and 2024-03-15: Updated the README, continuous-integration configuration, and usage documentation.
- 2025-04-03 and 2025-08-06: Updated README formatting and supported-device documentation.
- 2026-08-31: Updated the GitHub Actions workflow and dependency-file encoding with reproducible installation, syntax, static-analysis, command-line, and ExifTool-availability checks.
