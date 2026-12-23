---
name: flexsys
description: Use Flexsys (field-service business software for small Japanese companies) through its connector. Turn a LINE or email inquiry into a request card with photos, draft estimates, calendar events and cover letters, look up customers and items, and check unpaid invoices and sales. Use when the person mentions Flexsys, 依頼の札, 見積の下書き, 予定, 顧客, 未入金, or pastes a customer inquiry and asks to register it. Flexsys の依頼の札・見積・予定・顧客・未入金を扱う時に使う。
---

# Flexsys を Claude から使う

Flexsys は、便利屋・修理・リフォーム・井戸掘りなど、現場に出る小さな会社（1〜30名）の業務ソフトです。このスキルは、接続（コネクタ）「Flexsys」の道具を、現場の流れに沿って正しく使うための決まりです。

## 守ること（いちばん大事）

- **発行・入金・削除はしない。** この接続でできるのは、下書き（見積・予定・送付状）・顧客登録・依頼の札（受付・判子・写真）・顧客の住所の修正・予定の修正・AIナレッジの修正だけです。書類の発行、入金の記録、削除は、人が Flexsys の画面で行います。頼まれたら、画面での手順を案内してください。
- **お客様に出る前は、必ず人が確かめる。** 下書きを作ったら、画面のどこで確かめて確定するかを伝えます（「取引 → 依頼」「カレンダー」など）。
- **推測で埋めない。** 名前の漢字、住所、金額、日付が分からない時は、空けておくか、本人に聞きます。読み仮名や英字の名前から漢字を作らないでください。
- **金額は円・税抜、日付は YYYY-MM-DD。** 「今日」「明日」「今週の土曜」は、Asia/Tokyo の今日の日付から計算してから入れます。
- **権限は接続した本人の範囲だけ。** 断られた時は、その人の権限が無いことを伝え、管理者に頼むよう案内します。

## よくある流れ

### 1. LINE・メールの問い合わせを、依頼の札にする
1. `search_customers` で、同じお客様がいるか探す（会社名・電話・メールの一部で）。
2. `create_request` で札を作る。受付の経路（LINE・メール・電話など）、受付日、要約、本文を入れる。本文は届いた文の要点を、言い換えずに残す。
3. 写真があれば、同じ流れで付ける：`create_request` の `photos` に枚数を入れるか、後から `attach_request_photos`。返ってきた `photoDrop` の手順どおり、写真ごとに作業場から POST する（写真のデータは会話や道具の引数に入れない）。
4. 次に誰が動くかが決まっていれば `stamp_request` で判子（こちらの番＝要対応／先方の番＝先方待ち）を押し、メモに要点を残す。

### 2. 見積の下書きを作る
1. `search_customers` → `get_customer` でお客様を決める（いなければ、本人の確認を取ってから `create_customer`）。
2. `get_knowledge` で仕事の種類（例：井戸、草刈り）を探す。該当があれば、その指示・定番明細・条件に沿って件名・明細・備考を作る。`search_items` でいつもの品目と単価も探す。
   - 依頼の札から作る時は、`create_estimate_draft` の `requestId` に札のIDを入れる（札が「見積作成済」になる）。
3. `create_estimate_draft` で下書き。直す時は `update_estimate_draft`（AI が作った下書きだけ直せる）。
4. 「画面の 取引 → 見積 で確かめて、発行してください」と伝える。

### 3. 予定を入れる
- 仕事の種類のAIナレッジがあれば、先に `get_knowledge` で読む。
- `list_schedule` で、その日の空きと、ほかの現場（何日も続く工期を含む）を確かめてから、`create_event_draft` で下書き。現地確認の予定もこれで作る。下書きは画面のカレンダーで確定すると本当の予定になる、と伝える。
- 予定を直す（時刻・日付・件名・場所など）時は、`list_schedule` で id を確かめて `update_event`。渡した項目だけ変わります。繰り返しの予定（工期など）は全部の日が変わるので、先に本人に確かめます。予定の削除はできません。

### 4. AIナレッジを直す（オーナーの接続だけ）
- 直す前に `get_knowledge` で今の中身を確かめ、本人が言った所だけを `update_knowledge` で変える。直す前の中身は履歴に残る。

### 5. 確かめる
- 未入金：`list_unpaid_invoices`。売上：`get_sales_summary`（期間は YYYY-MM-DD）。
- 依頼の箱：`list_requests`。見積：`list_estimates` → `get_estimate`。

## 答え方

- 何をしたか（作った札・下書きの名前）と、人がどこで確かめるかを、短く伝える。
- 道具が断った時は、理由をそのまま伝え、別の道を勝手に試さない。
