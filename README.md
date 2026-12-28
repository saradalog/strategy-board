# 手法ボード

仮想売買の成績・これまでの検証・判定の予定をスマホで見るWebアプリ（PWA）。GitHub Pages で https://saradalog.github.io/strategy-board/ に配信し、ホーム画面に追加して使う。

- このリポジトリ（公開）には画面だけを置く。成績・検証の中身・合言葉・Apps Script のURLは入れない。
- データはスプレッドシート「手法ボード」に付けた Apps Script から受け取る：`action=data`（GET）、`save`・`delete`・`writeLive`（POST、本文JSON）。URLと合言葉は localStorage の `sb-cfg`。
- 画面を直したら `sw.js` の `CACHE`（`board-shell-vN`）を+1する。
