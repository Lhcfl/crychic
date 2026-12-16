# changes.md

本分支 `linca` 是个人 fork 分支，相对 `main` 的差异记录在此，不打算提交给主线。

## 基于的主线

- `fb4a52d` fix(voicemsg): return read errors from WAVWaveform

## 相对主线的变化

### fix(ui): hide composer translate button when draft is empty

- 来源：cherry-pick `40a6d28c1e788acf2fe32f09a46945df278060d7`
- 本地提交：`143cf84`
- 涉及文件：
  - `internal/ui/chat_composer.go`
  - `internal/ui/composer_translation.go`
  - `internal/ui/composer_translation_test.go`
- 说明：草稿为空时隐藏输入框的翻译按钮，并补充了对应测试。
