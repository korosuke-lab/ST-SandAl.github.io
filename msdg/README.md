# MSDG 0.9 — 公開サンプル
独立入口: /ST-SandAl.github.io/msdg/ 。既存ポータルとはリンクしない。
- index.html: 画面・CSS・表示ロジック（静的）。
- data/projects.json: 2桁の文字列ID、name、category（basic / genome / microbe）。分類は番号と独立。
- data/items.json: 01-02形式の文字列ID、name、memberId、progress (0–100)、due (YYYY-MM-DD)。状態は進捗から自動算出。全体は単純平均、表示は小数1桁まで。次の締切は未完了の最も近い将来・当日、なければ直近の超過。超過件数も表示。
- data/members.json: id、name。
- data/schedule.json: memberId、date、start、end、itemId、content、place。JST、同日内、開始＜終了、項目に紐付かない場合は itemId を空文字に。
JSONのみ交換して更新可能。IDは文字列、ゼロを保持すること。週は月曜始まり、週表は9時〜18時の共通時間軸上に勤務時間を横矢印で表示。サンプル日は2026-12-07。
ローカル確認: リポジトリルートで python -m http.server 8000 を実行し /msdg/ を開く。file:// では fetch が制限される場合がある。
重要: このGitHub Pagesは公開。noindexはアクセス制限ではない。実際の研究情報・個人の勤務予定を登録しないこと。実運用には所属機関が許可したアクセス制限付き環境が必要。ノート・ログイン・サーバー処理は実装しない。

勤務予定は全員表示が初期設定。漢字1文字の識別名を使用。日表示はメンバー別カード、週表示は日付ごとにメンバーの時間軸（9〜18時）を表示、月表示は日ごとにメンバー別時間帯。個人表示も維持。サンプル予定は架空。

週表示の各矢印に開始・終了時刻（HH:MM–HH:MM）を表示。短時間の予定でも文字を矢印幅で切らない。

プロジェクト一覧は基礎研究1件、ゲノム編集7件、微生物制御3件の架空例。01・02のみ項目サンプルあり。項目がないプロジェクトは0%ではなく進捗未登録と表示。

プロジェクト詳細: title（正式課題名）、fundingType、grantId、startDate、endDate、leader、researchMembers（name/role の配列）、officialUrl（HTTPS）。研究組織は日勤メンバーとは独立。空欄は未登録と表示。01・02に架空の基本情報を収録。プロジェクトカードから詳細へ遷移し一覧へ戻れる。

勤務予定の日・週表示から itemId に対応する研究項目へ移動できる。週は矢印または項目番号を選択し、詳細では対象行を強調。戻る操作で勤務画面の表示期間・メンバー・日付を保持。項目未指定の予定はリンクなし。

登録・変更タブ: 勤務予定・研究項目の追加、編集、削除。担当者の preferredCategory で候補を優先表示（全分野を選択可能、all は全件番号順）。更新はメモリ内のみ、JSON書き出し・取り込み。実データは禁止。項目番号は既存編集時固定。紐付く勤務予定がある項目の削除は拒否。ブラウザ再読み込みで一時変更は消える。

メソッド・テンプレート: data/documents.json の id/type/projectId/title/description/version/updated/file/format で資料を管理。projectId が空なら共通。documents/ に公開可能な実ファイルを置く。種類・対象・検索で絞り込み、プロジェクト詳細からもアクセス可能。MD/CSVの架空サンプルを収録。PDF/DOCX/XLSX等もカタログに追加可能。機密資料・記入済み文書は公開しない。
