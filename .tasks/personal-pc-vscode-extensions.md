# 個人PCでやること: VS Code 拡張機能の一覧を dotfiles に載せる

このファイルは個人PCで Claude Code に渡すためのプロンプトです。
個人PCで dotfiles リポジトリを開き、「`.tasks/personal-pc-vscode-extensions.md` の内容を実行して」と依頼してください。

---

## 背景

- この dotfiles は chezmoi で管理していて、個人PCと会社PCの両方に適用している。
- VS Code は `settings.json` だけが dotfiles 管理下にあり、拡張機能は管理していない。
  - そのため会社PCでは `"workbench.iconTheme": "material-icon-theme"` を指定しているのに、拡張機能が入っておらず反映されていない。
- 個人PCを正として拡張機能の一覧を dotfiles に載せ、会社PCでは `git pull` → `chezmoi apply` で取り込めるようにしたい。

## やること

1. **git の作者設定を確認する**
   - このリポジトリで `git config user.name` と `git config user.email` を実行し、`frkawa` / `k.f.kntn@gmail.com` になっていることを確認する。
   - 違っていたら作業を止めてユーザーに確認する。

2. **拡張機能の一覧を書き出す**
   - `code --list-extensions > vscode-extensions.txt`（リポジトリ直下）
   - `code` コマンドが使えない場合は、ユーザーに伝えて止める。
   - 書き出した一覧をユーザーに見せ、会社PCに入れたくない拡張機能がないか確認する。会社PCで不要なものは、あとで会社PC側で見直してもよい。

3. **chezmoi の run_onchange スクリプトを追加する**
   - ファイル名: `run_onchange_install-vscode-extensions.sh.tmpl`（リポジトリ直下）
   - 要件:
     - 一覧ファイルのハッシュをコメントに埋め込み、一覧が変わったときだけ `chezmoi apply` で再実行されるようにする（`{{ include "vscode-extensions.txt" | sha256sum }}`）。
     - `code` コマンドがなければ、メッセージを出して正常終了する（apply を失敗させない）。
     - 一覧の各行について `code --install-extension <id>` を実行する。空行は無視する。
   - 参考の実装:
     ```sh
     #!/bin/sh
     # vscode-extensions.txt hash: {{ include "vscode-extensions.txt" | sha256sum }}
     set -eu
     if ! command -v code >/dev/null 2>&1; then
       echo "code コマンドが見つからないため VS Code 拡張機能のインストールをスキップします"
       exit 0
     fi
     {{ range (include "vscode-extensions.txt" | splitList "\n") -}}
     {{ if trim . -}}
     code --install-extension {{ trim . | quote }}
     {{ end -}}
     {{ end -}}
     ```
   - `chezmoi execute-template < run_onchange_install-vscode-extensions.sh.tmpl` で展開結果を確認する。

4. **`vscode-extensions.txt` を展開対象から外す**
   - `.chezmoiignore` に `vscode-extensions.txt` を追加する。`~` にコピーする必要はないため。

5. **動作確認**
   - `chezmoi diff` で、スクリプトの実行以外に余計な差分が出ないことを確認する。
   - `chezmoi apply` を実行する。個人PCでは入っている拡張機能を入れ直すだけなので問題ない。

6. **CLAUDE.md を更新する**
   - 「管理しているファイル」の一覧に、拡張機能の一覧と run_onchange スクリプトを追記する（展開先はないので、何をするファイルかを書く）。

7. **このファイル（`.tasks/personal-pc-vscode-extensions.md`）を削除する**
   - `.tasks/` が空になったらフォルダごと消える。

8. **commit スキルでコミットし、push する**（push の前にユーザーに確認する）

## 会社PC側でやること（参考）

- `git pull` → `chezmoi apply` を実行すれば、拡張機能がまとめて入る。
