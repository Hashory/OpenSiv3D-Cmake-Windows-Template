# OpenSiv3D CMake Windows Template

このリポジトリは、OpenSiv3D を使った Windows 向け CMake プロジェクトのテンプレートです。

## 必要なもの
- OpenSiv3D 0.6.16 (https://siv3d.github.io/ja-jp/download/windows/)
- CMake
- Visual Studio 2022 などの C++ 開発環境
- 環境変数 `SIV3D_0_6_16` に OpenSiv3D のインストールパスを設定してください（インストーラーで自動的に設定されます）

例: `C:\Siv3D\Siv3D_0.6.16`

## ビルドと実行方法

1. コマンドプロンプトまたは PowerShell を開き、プロジェクトのルートディレクトリに移動します。

2. CMake でプロジェクトを構成しビルドします。

```powershell
cmake -B build
cmake --build build --config Debug
```

3. `game.exe` は `build/Debug/` フォルダに出力されます。

4. 実行:

```powershell
.\build\Debug\game.exe
```

## ディレクトリ構成

- `src/` : C++ ソースコード
- `App/` : アセット・リソース（ビルド時に自動コピー）
- `CMakeLists.txt` : CMake 設定ファイル

## リンク

- OpenSiv3D 公式サイト: https://siv3d.github.io/ja-jp/
