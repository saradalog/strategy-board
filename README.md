# 手法ボード

仮想売買の成績・これまでの検証・判定の予定をスマホで見るWebアプリ（PWA）。GitHub Pages で https://saradalog.github.io/strategy-board/ に配信し、ホーム画面に追加して使う。

- このリポジトリ（公開）には画面だけを置く。成績・検証の中身・合言葉・Apps Script のURLは入れない。
- データはスプレッドシート「手法ボード」に付けた Apps Script から受け取る：`action=data`（GET）、`save`・`delete`・`writeLive`（POST、本文JSON）。URLと合言葉は localStorage の `sb-cfg`。
- 画面を直したら `sw.js` の `CACHE`（`board-shell-vN`）を+1する。
- 仮想売買の一覧は `index.html` の `FAM` で「分類 → 戦略 → 派生形」にまとめる。画面に出す名前もここで決める（スプレッドシートやPCの記録の名前は変えない）。id の頭が `pm`・`gap`・`fade`・`m_` の新しい手法は自動でまとまりに入り、ほかは「そのほか」に出る。
- 「今のベスト5」は `score()` で決める。長く持つものは市場（TOPIXなど）との差、日計りは累計、1件ずつのものは市場との差の平均。プラスのものだけを最大5つ。円の成績・まだ売買がないもの・1回で終わるもの・止まっているものは入れない。
