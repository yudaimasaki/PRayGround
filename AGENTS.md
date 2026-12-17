# AGENTS.md

このファイルは、このリポジトリで作業する**人間と AI エージェント共通のガイド**です。

## 1. まず読む順番

1. [README.md](README.md) / [README_ja.md](README_ja.md) — 構成・ビルド要件（CUDA / OptiX 8 / C++20 / CMake）
2. 研究全体の背景・課題は `~/ai-brain/memory/projects/research-koizumi-lab.md`（Zed ACP からは `ai-brain-vaults` MCP の `brain_read_note` / `brain_search` で参照）

## 2. 真実の置き場所（Single Source of Truth）

| 情報 | 置き場所 |
|---|---|
| ライブラリ本体・アプリ・例 | 本リポ（`prayground/`, `apps/`, `examples/`, `tests/`, `CMakeLists.txt`） |
| 論文メモ・テーマノート・班 MTG 議事録 | `~/Research/atlas/`（`ai-brain-vaults` MCP で検索） |
| 光学・光線追跡の基礎ノート | `~/Research/optics-study/` |
| 実験・レンダリング生データ（非 Git） | 高速ローカル書込は `~/exp_data/` → 完了後は `~/GoogleDrive/exp_data/` へアーカイブ |

## 3. 実行前提

- **CUDA / OptiX ビルドと実行はメイン PC（`masaki-desktop` / RTX 4070）限定**（Laptop は Radeon iGPU のみ。環境確認は `~/ai-brain/LOCAL_ENV.md`）。
- ビルド生成物（`build/`）や大容量レンダリング画像はコミットしない。

## 4. 絶対に守ること

- **Windows ユーザー名（`ivy` / `masak`）をコードや CMake 設定にハードコードしない。**
- **大学 Google Drive（`G:\`）に新規データを保存しない。** 個人 `~/GoogleDrive/` を使用する。
