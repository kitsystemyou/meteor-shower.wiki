## パッケージ公開

### 前提条件

`go install` でインストール可能にするには、以下の構造が必要です:

```
リポジトリルート/
├── go.mod
├── cmd/
│   └── meteor-shower/
│       └── main.go
└── internal/
```

### GitHub へのプッシュ

1. 変更をコミット:
```bash
git add -A
git commit -m "Release v1.0.0"
```

2. メインブランチにプッシュ:
```bash
git push origin main
```

3. タグを作成してプッシュ:
```bash
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

**重要**: タグをプッシュする前に、必ず最新のコードを `main` ブランチにプッシュしてください。

### トラブルシューティング

`go install` 実行時に以下のエラーが出る場合:
```
module github.com/kitsystemyou/meteor-shower@latest found (v1.0.1), but does not contain package github.com/kitsystemyou/meteor-shower/cmd/meteor-shower
```

**原因**: タグが古いコミットを指しているか、最新のコードがプッシュされていません。

**解決方法**:
1. 最新のコードをプッシュ:
   ```bash
   git push origin main
   ```

2. 既存のタグを削除して再作成:
   ```bash
   # ローカルのタグを削除
   git tag -d v1.0.1
   
   # リモートのタグを削除
   git push origin :refs/tags/v1.0.1
   
   # 新しいタグを作成
   git tag -a v1.0.1 -m "Release v1.0.1"
   
   # タグをプッシュ
   git push origin v1.0.1
   ```

3. Go のモジュールキャッシュをクリア:
   ```bash
   go clean -modcache
   ```

4. 再度インストール:
   ```bash
   go install github.com/kitsystemyou/meteor-shower/cmd/meteor-shower@latest
   ```

#### GitHub Actions ビルドエラー

**エラー**: `stat /home/runner/work/meteor-shower/meteor-shower/cmd/meteor-shower: directory not found`

**原因**: `cmd/meteor-shower` ディレクトリがリポジトリにコミットされていません。

**解決方法**:

1. `.gitignore` を確認:
   ```bash
   git check-ignore -v cmd/meteor-shower/
   ```

2. `.gitignore` が `cmd/meteor-shower/` を除外している場合、修正:
   ```gitignore
   # ❌ 間違い: ディレクトリも除外される
   meteor-shower
   
   # ✅ 正しい: ルートのバイナリのみ除外
   /meteor-shower
   ```

3. ファイルを追加してコミット:
   ```bash
   git add cmd/meteor-shower/
   git commit -m "Add cmd/meteor-shower to repository"
   git push origin main
   ```

4. タグを再作成:
   ```bash
   git tag -d v1.0.0
   git push origin :refs/tags/v1.0.0
   git tag -a v1.0.0 -m "Release v1.0.0"
   git push origin v1.0.0
   ```

### GitHub Releases でバイナリを公開

#### 1. クロスコンパイルでバイナリをビルド

**簡単な方法: ビルドスクリプトを使用**

```bash
# バージョンを指定してビルド
./scripts/build-release.sh v1.0.0

# または開発版としてビルド
./scripts/build-release.sh
```

**手動でビルドする場合:**

複数のプラットフォーム向けにバイナリをビルドします:

```bash
# バージョン情報を設定
VERSION="1.0.0"
GIT_COMMIT=$(git rev-parse HEAD)
BUILD_DATE=$(date -u +%Y-%m-%dT%H:%M:%SZ)

# ビルド用のディレクトリを作成
mkdir -p dist

# Linux (amd64)
GOOS=linux GOARCH=amd64 go build \
  -ldflags="-X 'github.com/kitsystemyou/meteor-shower/internal/cli.Version=${VERSION}' \
            -X 'github.com/kitsystemyou/meteor-shower/internal/cli.GitCommit=${GIT_COMMIT}' \
            -X 'github.com/kitsystemyou/meteor-shower/internal/cli.BuildDate=${BUILD_DATE}'" \
  -o dist/meteor-shower-linux-amd64 ./cmd/meteor-shower

# Linux (arm64)
GOOS=linux GOARCH=arm64 go build \
  -ldflags="-X 'github.com/kitsystemyou/meteor-shower/internal/cli.Version=${VERSION}' \
            -X 'github.com/kitsystemyou/meteor-shower/internal/cli.GitCommit=${GIT_COMMIT}' \
            -X 'github.com/kitsystemyou/meteor-shower/internal/cli.BuildDate=${BUILD_DATE}'" \
  -o dist/meteor-shower-linux-arm64 ./cmd/meteor-shower

# macOS (amd64)
GOOS=darwin GOARCH=amd64 go build \
  -ldflags="-X 'github.com/kitsystemyou/meteor-shower/internal/cli.Version=${VERSION}' \
            -X 'github.com/kitsystemyou/meteor-shower/internal/cli.GitCommit=${GIT_COMMIT}' \
            -X 'github.com/kitsystemyou/meteor-shower/internal/cli.BuildDate=${BUILD_DATE}'" \
  -o dist/meteor-shower-darwin-amd64 ./cmd/meteor-shower

# macOS (arm64 / Apple Silicon)
GOOS=darwin GOARCH=arm64 go build \
  -ldflags="-X 'github.com/kitsystemyou/meteor-shower/internal/cli.Version=${VERSION}' \
            -X 'github.com/kitsystemyou/meteor-shower/internal/cli.GitCommit=${GIT_COMMIT}' \
            -X 'github.com/kitsystemyou/meteor-shower/internal/cli.BuildDate=${BUILD_DATE}'" \
  -o dist/meteor-shower-darwin-arm64 ./cmd/meteor-shower

# Windows (amd64)
GOOS=windows GOARCH=amd64 go build \
  -ldflags="-X 'github.com/kitsystemyou/meteor-shower/internal/cli.Version=${VERSION}' \
            -X 'github.com/kitsystemyou/meteor-shower/internal/cli.GitCommit=${GIT_COMMIT}' \
            -X 'github.com/kitsystemyou/meteor-shower/internal/cli.BuildDate=${BUILD_DATE}'" \
  -o dist/meteor-shower-windows-amd64.exe ./cmd/meteor-shower
```

#### 2. チェックサムファイルを生成

```bash
cd dist
sha256sum meteor-shower-* > checksums.txt
cd ..
```

#### 3. アーカイブを作成（オプション）

```bash
cd dist

# tar.gz 形式（Linux/macOS）
tar -czf meteor-shower-linux-amd64.tar.gz meteor-shower-linux-amd64
tar -czf meteor-shower-linux-arm64.tar.gz meteor-shower-linux-arm64
tar -czf meteor-shower-darwin-amd64.tar.gz meteor-shower-darwin-amd64
tar -czf meteor-shower-darwin-arm64.tar.gz meteor-shower-darwin-arm64

# zip 形式（Windows）
zip meteor-shower-windows-amd64.zip meteor-shower-windows-amd64.exe

cd ..
```

#### 4. GitHub Release を作成

**方法1: GitHub Web UI を使用**

1. GitHub リポジトリページにアクセス
2. 右側の「Releases」をクリック
3. 「Create a new release」をクリック
4. タグを選択または新規作成（例: `v1.0.0`）
5. リリースタイトルを入力（例: `v1.0.0`）
6. リリースノートを記載:

```markdown
## 新機能
- 複数エンドポイントへの負荷試験対応
- 重み付けによるリクエスト分散
- HTML/JSON形式のレポート出力

## インストール方法

### Go install
```bash
go install github.com/kitsystemyou/meteor-shower/cmd/meteor-shower@v1.0.0
```

### バイナリダウンロード

お使いのプラットフォームに応じたバイナリをダウンロードしてください:

- **Linux (amd64)**: `meteor-shower-linux-amd64.tar.gz`
- **Linux (arm64)**: `meteor-shower-linux-arm64.tar.gz`
- **macOS (Intel)**: `meteor-shower-darwin-amd64.tar.gz`
- **macOS (Apple Silicon)**: `meteor-shower-darwin-arm64.tar.gz`
- **Windows**: `meteor-shower-windows-amd64.zip`

ダウンロード後、展開して実行権限を付与してください:

```bash
# Linux/macOS
tar -xzf meteor-shower-*.tar.gz
chmod +x meteor-shower-*
sudo mv meteor-shower-* /usr/local/bin/meteor-shower

# Windows
# ZIPを展開してPATHに追加
```

### チェックサム検証

```bash
sha256sum -c checksums.txt
```
```

7. 「Attach binaries」セクションにファイルをドラッグ&ドロップ:
   - `meteor-shower-linux-amd64.tar.gz`
   - `meteor-shower-linux-arm64.tar.gz`
   - `meteor-shower-darwin-amd64.tar.gz`
   - `meteor-shower-darwin-arm64.tar.gz`
   - `meteor-shower-windows-amd64.zip`
   - `checksums.txt`

8. 「Publish release」をクリック

**方法2: GitHub CLI を使用**

```bash
# GitHub CLI をインストール（未インストールの場合）
# macOS: brew install gh
# Linux: https://github.com/cli/cli/blob/trunk/docs/install_linux.md

# 認証
gh auth login

# リリースを作成
gh release create v1.0.0 \
  --title "v1.0.0" \
  --notes "Release v1.0.0" \
  dist/meteor-shower-linux-amd64.tar.gz \
  dist/meteor-shower-linux-arm64.tar.gz \
  dist/meteor-shower-darwin-amd64.tar.gz \
  dist/meteor-shower-darwin-arm64.tar.gz \
  dist/meteor-shower-windows-amd64.zip \
  dist/checksums.txt
```

#### 5. リリースの確認

1. GitHub リポジトリの Releases ページで確認
2. バイナリがダウンロード可能か確認
3. インストール手順をテスト:

```bash
# バイナリダウンロードのテスト
wget https://github.com/kitsystemyou/meteor-shower/releases/download/v1.0.0/meteor-shower-linux-amd64.tar.gz
tar -xzf meteor-shower-linux-amd64.tar.gz
./meteor-shower-linux-amd64 version
```

### 自動化（GitHub Actions）

このリポジトリには `.github/workflows/release.yml` が含まれており、タグをプッシュすると自動的にリリースが作成されます。

**使い方:**

1. タグを作成してプッシュ:
```bash
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

2. GitHub Actions が自動的に:
   - 全プラットフォーム向けにビルド
   - アーカイブとチェックサムを生成
   - GitHub Release を作成
   - バイナリをアップロード

3. リリースページで確認:
   https://github.com/kitsystemyou/meteor-shower/releases

**ワークフローの内容:**

```yaml
name: Release

on:
  push:
    tags:
      - 'v*'

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Go
        uses: actions/setup-go@v4
        with:
          go-version: '1.21'
      
      - name: Build binaries
        run: |
          VERSION=${GITHUB_REF#refs/tags/}
          GIT_COMMIT=$(git rev-parse HEAD)
          BUILD_DATE=$(date -u +%Y-%m-%dT%H:%M:%SZ)
          
          mkdir -p dist
          
          # Linux amd64
          GOOS=linux GOARCH=amd64 go build \
            -ldflags="-X 'github.com/kitsystemyou/meteor-shower/internal/cli.Version=${VERSION}' \
                      -X 'github.com/kitsystemyou/meteor-shower/internal/cli.GitCommit=${GIT_COMMIT}' \
                      -X 'github.com/kitsystemyou/meteor-shower/internal/cli.BuildDate=${BUILD_DATE}'" \
            -o dist/meteor-shower-linux-amd64 ./cmd/meteor-shower
          
          # その他のプラットフォームも同様にビルド...
      
      - name: Create Release
        uses: softprops/action-gh-release@v1
        with:
          files: dist/*
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### Go Modules

Go modulesとして公開する場合、ユーザーは以下のコマンドでインストールできます:

```bash
go install github.com/kitsystemyou/meteor-shower/cmd/meteor-shower@latest
```
