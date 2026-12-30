# Microduck HD-1910 図解組み立てガイド

Feetech HD-1910 サーボ 15 個を使うアヒル型ロボット Microduck の組み立てを、脚、胴体、首、頭の順に図で説明します。すべてのサーボに番号を付け、ケーブルとねじもすべて示しています。

言語: [English](README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **日本語** · [Русский](README.ru.md) · [简体中文](README.zh.md)

[回転できる 3D 版](https://makebriker.github.io/microduck-assembly-guide/#ja) · [印刷用 PDF](pdf/microduck-hd1910-ja.pdf)

> 機械翻訳です。母語話者による確認はまだ済んでいません。不明な点は英語版が正となります。

> **実機ではまだ組み立てていません：UNVERIFIED（未検証）。** 部品の位置は 3D ファイルから、順序は kissqy の HD-1910 実機写真と kryakva のガイドから取っています。ケーブル、基板、バッテリーの描き方はおおよそです。

![Microduck HD-1910](img/cover.webp)

**黄色の番号** = いま扱うサーボ。**白い番号** = 取り付け済みのサーボ。**破線の番号** = 他の部品に隠れたサーボ。**赤** = ねじ。**マゼンタ** = ケーブル。**◎** = ベアリング。**⎯** = サーボケーブル。**✓** = 完成した状態。左右はアヒル自身から見た向きです。

## 目次

- <a href="#S">**サーボの設定**</a>: <a href="#S1">S1</a> <a href="#S2">S2</a> <a href="#S3">S3</a> <a href="#S4">S4</a> <a href="#S5">S5</a> <a href="#S6">S6</a> <a href="#S7">S7</a> <a href="#S8">S8</a>
- <a href="#R">**右脚**</a>: <a href="#R1">R1</a> <a href="#R2">R2</a> <a href="#R3">R3</a> <a href="#R4">R4</a> <a href="#R5">R5</a> <a href="#R6">R6</a> <a href="#R7">R7</a>
- <a href="#L">**左脚**</a>: <a href="#L1">L1</a> <a href="#L2">L2</a> <a href="#L3">L3</a> <a href="#L4">L4</a> <a href="#L5">L5</a> <a href="#L6">L6</a> <a href="#L7">L7</a>
- <a href="#T">**胴体と股関節**</a>: <a href="#T1">T1</a> <a href="#T2">T2</a> <a href="#T3">T3</a> <a href="#T4">T4</a> <a href="#T5">T5</a> <a href="#T6">T6</a> <a href="#T7">T7</a> <a href="#T8">T8</a> <a href="#T9">T9</a> <a href="#T10">T10</a> <a href="#T11">T11</a>
- <a href="#H">**首と頭**</a>: <a href="#H1">H1</a> <a href="#H2">H2</a> <a href="#H3">H3</a> <a href="#H4">H4</a> <a href="#H5">H5</a> <a href="#H6">H6</a> <a href="#H7">H7</a> <a href="#H8">H8</a> <a href="#H9">H9</a> <a href="#H10">H10</a> <a href="#H11">H11</a> <a href="#H12">H12</a> <a href="#H13">H13</a>

## サーボ番号

![10–14, 20–24, 30–34](img/servo-map.webp)

番号は**必ず 1 個ずつ**書き込み、ラベルを貼り、組み立て前に中央の **2048** に合わせます。同じ番号のサーボが 2 個つながった状態では、絶対に番号を書き込まないでください。やり方は手順 S1–S8 にあります。

| サーボ | 関節 | ホーンの向き |
|---|---|---|
| **10** | 右股関節、旋回 | 下 |
| **11** | 右股関節、左右 | 前 |
| **12** | 右股関節、前後 | アヒルの中心側 |
| **13** | 右膝 | アヒルの中心側 |
| **14** | 右足首 | 外側 |
| **20** | 左股関節、旋回 | 下 |
| **21** | 左股関節、左右 | 前 |
| **22** | 左股関節、前後 | アヒルの中心側 |
| **23** | 左膝 | アヒルの中心側 |
| **24** | 左足首 | 外側 |
| **30** | 首、前後 | 左 |
| **31** | 頭、うなずき | 左 |
| **32** | 頭、左右の回転 | 下 |
| **33** | 頭、横への傾き | 前 |
| **34** | くちばし | 左 |


## 配線

![HUB → 10–14, 20–24, 30–34 → HAT](img/wiring.webp)

- HUB から 4 本の枝が出ます：**10 → 11 → 12 → 13 → 14**、**20 → 21 → 22 → 23 → 24**、**30 → 31 → 32 → 33 → 34 → HAT**、そして姿勢センサー **IMU（番号 200）**。どの枝を HUB のどのコネクターに挿してもかまいません。
- サーボの 2 つのコネクターは同じもので、どちらを「入力」にしてもかまいません。
- HD-1910 のピン：**1 信号、2 V、3 グランド**。XL330 は順序が逆なので、XL330 用のケーブルや変換アダプターはテスターで確かめずに使わないでください。
- **サーボ 34 → HAT にはクロスケーブルが必要です**（2.0 mm プラグから 2.5 mm プラグ、1 番ピンと 3 番ピンを入れ替え）。初めて通電する前にテスターで確認します。
- 脚の電流は HUB から脚へ直接流し、HAT には決して通しません（最大 3 A）。
- バッテリーと HUB の間に 5 A のヒューズとスイッチを入れます。
- 抜き挿しは必ず電源を**切って**行います。HD-1910 に **8.4 V** を超える電圧をかけてはいけません。満充電のバッテリーはちょうどこの上限です。作業台では電流制限付きの 7.4 V を使います。

## 始める前に

- 15 個のサーボすべてに番号とラベルが付き、2048 で止まっている。その後ホーンを動かしていない。
- 最後の手順まで電源は切り、バッテリーは外しておく。
- 背面ディスク：サーボ **30 と 31 は背面に従動ディスクが必要**です。そこにねじが入るためです。kryakva は他のサーボからこれを外しています。私たちの部品では **UNVERIFIED** です。
- サーボケーブルを 1 本ずつテスターで確認する：1–1、2–2、3–3 だけがつながっていること。線はすべて黒で、「リバース」品として売られているケーブルもあります。

**手順から集計.** ねじ: 11 × M2.5×6, 6 × M2×4, 102 × M2×5, 9 × M2×6, 4 × ⌀2.3–2.5 ?. ベアリング: 3 × 10×15×3, 11 × 16×22×4. M2×4 は BOM にないので、別に購入してください。

## ねじの長さは重要です

ホーンの厚さは **2.5 mm** しかなく、その 0.5 mm 奥にサーボのケースがあります。長すぎるねじはケースを押し、**サーボを固着または破損させます**。寸法は Feetech の 3D モデルと私たちの印刷部品から計算したもので、実物では一つも試していません（**UNVERIFIED**）。

| 場所 | 手順 | ねじ頭の下の樹脂 | 入る深さ / 余裕 | 使うねじ |
|---|---|---|---|---|
| ホーンへ | R2, R3, R6, T8, T10, H2, H5 | 2.6–3.0 mm | 2.0–2.4 / 2.5 mm | **M2×5** |
| 厚めの樹脂を通してホーンまたは背面ディスクへ | H3, H11 | 3.3–3.4 mm | 1.6–1.7 / 2.5 mm | **M2×5** |
| くちばしをホーンへ | H8 | 3.7–4.2 mm | 1.8–2.3 / 2.5 mm | **M2×6** |
| サーボのケースへ | R1, R4, T3, T7, H1, H4 | 1.8–2.0 mm | 3.0–3.2 / 3.5 mm | **M2×5** |
| 前面プレート | T9 | 1.5 mm | 3.5 / 3.5 mm | **M2×5** |
| 胴体プレートと股関節ブラケットの背面 | T1, T9 | 0.8–1.0 mm | 3.0–3.2 / 3.5 mm | **M2×4** |
| 胴体プレート + バッテリーホルダーのツメ | T3 | 3.4 mm | 2.6 / 3.5 mm | **M2×6** |
| 足首を足へ | R5 | 1.5 mm | 4.5 / 12 mm | **M2×6** |
| 樹脂から樹脂へ | T6 | – | – | **M2×5** |
| 樹脂から樹脂へ | T7 | – | – | **M2×6** |
| 樹脂から樹脂へ | H7, H9, H12 | 1.6–2.4 mm | – | **M2.5×6** |
| 太ももカバー、サーボ背面の中心 | T11 | 1.5 mm | – / 4.1 mm | **⌀2.3–2.5 ?** |


- **まず 1 本だけ手で試します。** 頭が着く前に固くなったら、抜いて短いものに替えます。ホーンを留めるたびに関節を手で回し、前と同じ感触であることを確かめます。
- 樹脂が厚い場所では M2×5 のかかりは 1.6 mm しかなく、M2×6 なら 2.6–2.7 mm 入ります。これはホーンを抜けますが、ケースの直前で止まります。M2×5 で固定できないときだけ、手で試してから使ってください。
- BOM にはタッピングねじしかありません。ホーンの穴は 1.6 mm で、M2 の**小ねじ**用ねじ山によくある寸法です。先に穴をのぞき、ねじ山が見えたら小ねじを使います。

<a id="S"></a>

# サーボの設定

組み立てを始める前に、15 個のサーボそれぞれに一度ずつ行います。必要なものは、FE-URT-2 基板、Windows パソコン、Feetech のソフト [FD](https://www.feetechrc.com/software.html) です（使用したのは 1.9.8.3）。図の青い数字は、下の行の番号に対応しています。この手順は、私たちのサーボで実際に行ったものです。

<a id="S1"></a>

## S1. サーボをつなぐ

![S1](img/S1.webp)

1. サーボを**一つだけ**、URT-2 の白い 3 ピンの `TTL-Bus` コネクターにつなぎます。プラグの大きさが違う（2.0 mm と 2.5 mm）ので、変換ケーブルが必要です。サーボ側のコネクターは、ラベル面の切り欠きの中にあります。
2. 先にケーブルをテスターで確認します：サーボのピン 1 が `S`、ピン 2 が `V1`、ピン 3 が `G`。私たちのケーブルは、白が `S`、赤が `V1`、黒が `G` です。色は違うことがあるので、テスターの結果を信じてください。
3. URT-2 を USB の**データ用**ケーブルでパソコンにつなぎます。サーボの電源は USB から来ます。

✓ **確認:** Windows のデバイスマネージャーの **Ports (COM & LPT)**（ポート）に **CH343** の行が現れる。その COM 番号を覚えておく。

⚠ **注意:** `3V3` / `5V` スイッチは信号レベルを決めるだけです。私たちの環境では `3V3` で動きます。

<a id="S2"></a>

## S2. バッテリーで給電する

![S2](img/S2.webp)

1. 負荷をかけて動かすときは、バッテリーか電源を追加し、**USB はつないだまま**にします。**+** を `V1` に、**−** を `G` につなぎます。`TTL-Bus` 側の組です。`V2` / `G` の組は空のままにします。
2. 7.4 V を使い、**8.4 V** を絶対に超えないでください。基板は 12 V まで使えますが、サーボは使えません。先にバッテリーの電圧を測り、**+** の線に 2 A のヒューズを入れます。
3. 入れる順番：先に USB、次にバッテリー。切る順番：先にバッテリー、次に USB。
4. サーボを見つけて番号を付けるだけなら、USB だけで足ります。基板が約 5 V をサーボへ送ります。何も取り付けていない状態なら、中央への移動もこの方法でできました。このとき青いねじ端子は空のままです。

✓ **確認:** `V1` と `G` の間をテスターで測ると、USB だけなら約 5 V、バッテリーをつないだときはバッテリーの電圧になる。

⚠ **注意:** 両方を同時につないでも大丈夫か。大丈夫です。これはメーカー自身の配線です。[Feetech の資料](https://akizukidenshi.com/goodsaffix/URT-2.pdf)には USB と外部電源を同時につないだ図があり、[ArmDojo のガイド](https://armdojo.com/blogs/guides/feetech-servo-setup-guide-fe-urt-2-wiring-voltage-ids)も HD-1910 について同じ説明をしています。電流がパソコンへ逆流するおそれがあると注意する製作ガイドもありますが、私たちの基板ではその兆候はありませんでした。配線は基板の文字に従ってください。Feetech の資料には、+ と − が逆になっている図が一つあります。

<a id="S3"></a>

## S3. FD を基板に接続する

![S3](img/S3.webp)

1. FD を起動します。**Com** で自分の COM 番号を選びます。
2. **BaudR** を **1000000** にします。FD は 115200 で起動しますが、新品のサーボはその速度では応答しません。
3. **Open** をクリックします。

✓ **確認:** ボタンの表示が **Close** に変わる。

⚠ **注意:** 一覧に COM 番号がない場合は、まず別の USB ケーブルを試してください。充電専用のケーブルもあります。次に WCH の `CH341SER` ドライバーを試してください。

<a id="S4"></a>

## S4. サーボを見つける

![S4](img/S4.webp)

1. **Search** をクリックします。
2. 新品のサーボが ID **1**、名前 HDS1910 で表示されます。
3. その行をクリックして選択します。

✓ **確認:** 一覧の上に **Select ID:1** と出る。右側の **Voltage** がUSB なら約 4.5 V、バッテリーならその電圧、**State** が **Normal** になる。

⚠ **注意:** 何も見つからない場合は、**BaudR** とケーブルを確認してください。つなぐサーボは一つだけにします。新品はすべて番号 1 なので、互いに邪魔をします。

<a id="S5"></a>

## S5. 番号を書き込む

![S5](img/S5.webp)

1. **Programming** タブを開きます。
2. **Main ID** の行をクリックします。
3. 右下に新しい番号を入力します。例：**10**。必要な番号は、上のサーボ番号の表にあります。
4. すぐ横の **Save** ボタンをクリックします。上にある方では**ありません**。

⚠ **注意:** この表のほかの項目は変更しないでください。

<a id="S6"></a>

## S6. 「Parameter save failed」が出ても正常

![S6](img/S6.webp)

1. FD に **Parameter save failed**（保存失敗）と出ることがあります。**OK** をクリックします。もう一度保存しないでください。
2. **Search** をクリックします。
3. サーボが新しい番号で表示されます。

✓ **確認:** 一覧にあるのは新しい番号だけ。

⚠ **注意:** サーボはすぐに新しい番号で応答します。FD はおそらく、まだ古い番号の応答を待っています。古い番号が一覧に残っている場合は、手順 S5 をやり直してください。

<a id="S7"></a>

## S7. 2048 に動かす

![S7](img/S7.webp)

1. サーボには何も取り付けず、軸が自由に回る状態にします。**Debug** タブを開き、サーボの行をクリックします。
2. **Acc 10**、**Speed 200**、**Goal 2048** と入力します。
3. **Set** をクリックします。動かない場合は **Torque Enable** にチェックを入れ、もう一度 **Set** をクリックします。
4. 止まるまで待ってから **Position** を読みます。

✓ **確認:** **Position** が 2048、または一つだけ前後した値になる。

⚠ **注意:** **Acc** を 0 のままにしないでください。最大加速の意味になり、サーボが急に動きます。**Offset** ボタンは使いません。

<a id="S8"></a>

## S8. ラベルを貼り、次のサーボへ

![S8](img/S8.webp)

1. バッテリーを使っている場合は先に外し、次に USB ケーブル、最後にサーボを抜きます。
2. サーボの白い **ID** 欄に番号を書くか、ラベルを貼ります。
3. この後は軸を回さないでください。動いてしまったら、手順 S7 をやり直します。
4. 次のサーボで手順 S1 から S7 を行います。終わったものは図にチェックを付けます。

✓ **確認:** 15 個のサーボに 15 通りの番号が付き、すべて 2048 で止まっている。

⚠ **注意:** ホーンがまだ付いていない場合は、ここで取り付けます。サーボは 2048 で、ケーブルは抜いた状態です。穴がケースの縁と最もよくそろう位置を選びます。私たちの部品では **UNVERIFIED** です。

<a id="R"></a>

# 右脚

胴体とは別に、作業台の上で組み立てます。

<a id="R1"></a>

## R1. サーボ 12 と 13 を太ももプレートへ

![R1](img/R1.webp)

1. サーボ **12** と **13** を、ホーンを同じ向きにして並べます。12 は横向き、13 は尾部を上にして立てます。
2. `upper_leg_rigidity_plate` を両方のホーンにかぶせます。各ホーンが輪の中央に来ます。
3. サーボごとにねじを 2 本。

✓ **確認:** 両方のホーンがプレートに触れずに回る。

実物の写真（kissqy）: [leg-01](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-01-studio.webp)

<a id="R2"></a>

## R2. 股関節ブラケットをサーボ 12 へ

![R2](img/R2.webp)

1. 16×22×4 ベアリングを `hip_l` の丸い段にはめます。
2. サーボ 12 は 2048：図のとおり `hip_l` をホーンに載せます。もう一つの丸い面がアヒルの前を向きます。
3. ねじ 4 本を対角の順に締めます。ベアリングはプレートの輪の中に収まります。

✓ **確認:** ブラケットがホーンに平らに密着し、軽く揺れる。

⚠ **注意:** ファイル名は両脚とも `hip_l` です。同じ部品で、左用ではありません。

実物の写真（kissqy）: [leg-02](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-02-studio.webp) · [leg-03](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-03-studio.webp)

<a id="R3"></a>

## R3. すねをサーボ 13 へ

![R3](img/R3.webp)

1. 16×22×4 ベアリングを `leg` の丸い段にはめます。
2. サーボ 13 は 2048：すねを**真下**に向けます。
3. 4 つの穴は + ではなく X の形に並びます。ホーンには穴が 8 個あるので、**ホーンを動かさなくても**合います。ねじ 4 本。

✓ **確認:** 2048 で膝がまっすぐになる。

⚠ **注意:** 穴が合わないときは止めてください。合わせるためにホーンやサーボを回してはいけません。

実物の写真（kissqy）: [leg-04](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-04-studio.webp) · [leg-05](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-05-studio.webp)

<a id="R4"></a>

## R4. サーボ 14 をすねへ

![R4](img/R4.webp)

1. サーボ **14** はすねの**内側**に付け、ホーンはすねと反対の**外向き**にします。
2. 背面の中心を、すねの下端にある丸い軸に合わせます。
3. すねを通してサーボにねじを 2 本。

✓ **確認:** サーボ 14 の両方のコネクターにまだ手が届く。

実物の写真（kissqy）: [leg-06](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-06-studio.webp)

<a id="R5"></a>

## R5. 足

![R5](img/R5.webp)

1. 小さい 10×15×3 ベアリングを、`ankle_right` の**内側**の壁に中から押し込みます。
2. `ankle_right` を `foot_right` に入れます。上から M2×6 ねじを 1 本。
3. 柔らかい `sole_right` を底にかぶせます。

⚠ **注意:** 私たちの `ankle_right` は U 字形の一体部品です。kissqy の版は 2 部品なので、写真では形が違います。

実物の写真（kissqy）: [leg-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-07-studio.webp) · [leg-08](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-08-studio.webp) · [leg-09](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-09-studio.webp)

<a id="R6"></a>

## R6. 足をサーボ 14 へ

![R6](img/R6.webp)

1. 足を下から近づけます。すねの軸を小さいベアリングに入れ、ホーンを 4 つ穴の壁の裏に合わせます。
2. サーボ 14 は 2048：足裏を水平に保ちます。
3. 外側からねじを 4 本。

✓ **確認:** 足が前後に軽く動き、2048 で足裏が水平になる。

実物の写真（kissqy）: [leg-10](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-10-studio.webp) · [leg-11](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-11-studio.webp) · [leg-12](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-12-studio.webp)

<a id="R7"></a>

## R7. ケーブル 12 → 13 → 14

![R7](img/R7.webp)

1. 1 本目を 12 の**下側**のコネクターから 13 の**前側**のコネクターへ。
2. もう 1 本を 13 の**後ろ側**のコネクターから 14 の**後ろ側**のコネクターへ。
3. 12 の**上側**のコネクターは手順 T10 のために空けておきます。14 の残りのコネクターは列の終わりなので空のままです。

✓ **確認:** 膝と足首を両方向に限界まで曲げる。ケーブルが張ったり挟まれたりしない。

実物の写真（kissqy）: [leg-13](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-13-studio.webp)

<a id="L"></a>

# 左脚

右脚の左右対称です。サーボは 10–14 の代わりに 20–24 を使います。

<a id="L1"></a>

## L1. サーボ 22 と 23 を太ももプレートへ

![L1](img/L1.webp)

1. サーボ **22** と **23** を、ホーンを同じ向きにして並べます。22 は横向き、23 は尾部を上にして立てます。
2. `upper_leg_rigidity_plate` を両方のホーンにかぶせます。各ホーンが輪の中央に来ます。
3. サーボごとにねじを 2 本。

✓ **確認:** 両方のホーンがプレートに触れずに回る。

実物の写真（kissqy）: [leg-01](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-01-studio.webp)

<a id="L2"></a>

## L2. 股関節ブラケットをサーボ 22 へ

![L2](img/L2.webp)

1. 16×22×4 ベアリングを `hip_l` の丸い段にはめます。
2. サーボ 22 は 2048：図のとおり `hip_l` をホーンに載せます。もう一つの丸い面がアヒルの前を向きます。
3. ねじ 4 本を対角の順に締めます。ベアリングはプレートの輪の中に収まります。

✓ **確認:** ブラケットがホーンに平らに密着し、軽く揺れる。

⚠ **注意:** ファイル名は両脚とも `hip_l` です。同じ部品で、左用ではありません。

実物の写真（kissqy）: [leg-02](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-02-studio.webp) · [leg-03](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-03-studio.webp)

<a id="L3"></a>

## L3. すねをサーボ 23 へ

![L3](img/L3.webp)

1. 16×22×4 ベアリングを `leg` の丸い段にはめます。
2. サーボ 23 は 2048：すねを**真下**に向けます。
3. 4 つの穴は + ではなく X の形に並びます。ホーンには穴が 8 個あるので、**ホーンを動かさなくても**合います。ねじ 4 本。

✓ **確認:** 2048 で膝がまっすぐになる。

⚠ **注意:** 穴が合わないときは止めてください。合わせるためにホーンやサーボを回してはいけません。

実物の写真（kissqy）: [leg-04](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-04-studio.webp) · [leg-05](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-05-studio.webp)

<a id="L4"></a>

## L4. サーボ 24 をすねへ

![L4](img/L4.webp)

1. サーボ **24** はすねの**内側**に付け、ホーンはすねと反対の**外向き**にします。
2. 背面の中心を、すねの下端にある丸い軸に合わせます。
3. すねを通してサーボにねじを 2 本。

✓ **確認:** サーボ 24 の両方のコネクターにまだ手が届く。

実物の写真（kissqy）: [leg-06](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-06-studio.webp)

<a id="L5"></a>

## L5. 足

![L5](img/L5.webp)

1. 小さい 10×15×3 ベアリングを、`ankle_left` の**内側**の壁に中から押し込みます。
2. `ankle_left` を `foot_left` に入れます。上から M2×6 ねじを 1 本。
3. 柔らかい `sole_left` を底にかぶせます。

⚠ **注意:** 私たちの `ankle_left` は U 字形の一体部品です。kissqy の版は 2 部品なので、写真では形が違います。

実物の写真（kissqy）: [leg-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-07-studio.webp) · [leg-08](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-08-studio.webp) · [leg-09](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-09-studio.webp)

<a id="L6"></a>

## L6. 足をサーボ 24 へ

![L6](img/L6.webp)

1. 足を下から近づけます。すねの軸を小さいベアリングに入れ、ホーンを 4 つ穴の壁の裏に合わせます。
2. サーボ 24 は 2048：足裏を水平に保ちます。
3. 外側からねじを 4 本。

✓ **確認:** 足が前後に軽く動き、2048 で足裏が水平になる。

実物の写真（kissqy）: [leg-10](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-10-studio.webp) · [leg-11](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-11-studio.webp) · [leg-12](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-12-studio.webp)

<a id="L7"></a>

## L7. ケーブル 22 → 23 → 24

![L7](img/L7.webp)

1. 1 本目を 22 の**下側**のコネクターから 23 の**前側**のコネクターへ。
2. もう 1 本を 23 の**後ろ側**のコネクターから 24 の**後ろ側**のコネクターへ。
3. 22 の**上側**のコネクターは手順 T10 のために空けておきます。24 の残りのコネクターは列の終わりなので空のままです。

✓ **確認:** 膝と足首を両方向に限界まで曲げる。ケーブルが張ったり挟まれたりしない。

実物の写真（kissqy）: [leg-13](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-13-studio.webp)

<a id="T"></a>

# 胴体と股関節

部品で隠れる前にサーボケーブルを挿します。脚はこの章の最後に取り付けます。

<a id="T1"></a>

## T1. サーボ 10 と 20 を胴体プレートへ

![T1](img/T1.webp)

1. サーボ **10** を `trunk_base` の右の開口に、サーボ **20** を左の開口に置き、**ホーンを下向き**に穴へ通します。前の縁は小さなピンで位置が決まります。
2. 各サーボの**外側**の後ろ穴に、下から M2×4 ねじを 1 本ずつ。
3. **内側**の後ろ穴 2 つは空けておきます。手順 T3 で使います。

✓ **確認:** 右はアヒル自身の右。サーボはプレートの上、ホーンは下にある。

実物の写真（kissqy）: [torso-01](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-01-studio.webp)

<a id="T2"></a>

## T2. 脚のケーブルを溝に通す

![T2](img/T2.webp)

1. サーボ 10 の**内側**のコネクターに 1 本、サーボ 20 の内側のコネクターに 1 本挿します。
2. 両方ともプレートの溝から下へ通します。**11** と **21** のラベルを付けます。

✓ **確認:** 両方のケーブルがプレートの下に垂れ、ホーンに触れない。

実物の写真（kissqy）: [torso-02](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-02-studio.webp) · [torso-03](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-03-studio.webp)

<a id="T3"></a>

## T3. バッテリーホルダー

![T3](img/T3.webp)

1. `power_support` を後ろから合わせます。下のツメはプレートの下、上のツメはサーボの上に来ます。
2. 下からプレートとツメを通して M2×6 ねじを 2 本。
3. 上からサーボに M2×5 ねじを 2 本。

✓ **確認:** ホルダーがまっすぐ立ち、脚のケーブルがツメに挟まれていない。

実物の写真（kissqy）: [torso-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-07-studio.webp)

<a id="T4"></a>

## T4. HUB とケーブル

![T4](img/T4.webp)

1. 私たちの HUB キットにはコネクターが 3 個しか付いていません。まず、空いている `CN7` に同じ型の 3 ピンコネクターをもう 1 個はんだ付けします。
2. HUB をサーボ 10 と 20 の上に渡して置きます。
3. HUB から 10 と 20 の**外側**のコネクターへ 1 本ずつ。
4. もう 1 本は首へ向けて上に出します。**30** のラベルを付けます。
5. さらにもう 1 本を IMU 用にホルダーの前へ垂らします。**200** のラベルを付けます。

✓ **確認:** 閉じる前に HUB をテスターで確認する：V と G の間に短絡がなく、4 つのコネクターすべてのピンの順序がサーボと同じ。

⚠ **注意:** 図の HUB は仮の形です。kissqy は自作のホルダーにねじ留めしています。私たちの HUB キットの固定方法は **UNVERIFIED** です。はんだ面を金属に触れさせないでください。`CN7` がバスにつながっているかも **UNVERIFIED** です。ほかのコネクターと同じようにテスターで確認します。はんだ付けしない場合は、IMU を HAT の 2 つ目のバスコネクターにつなぎ、長いクロスケーブルを首に通します。

実物の写真（kissqy）: [torso-04](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-04-studio.webp) · [torso-05](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-05-studio.webp)

<a id="T5"></a>

## T5. 姿勢センサー（IMU）

![T5](img/T5.webp)

1. **200** のラベルのケーブルを IMU2DXL 基板のコネクターに挿します。
2. 基板を、バッテリーホルダーの前面、胴体プレートのすぐ下に、コネクターを**上**に向けて平らに固定します。まったく動かないようにします。
3. 余ったケーブルはホルダーの横に沿わせ、バッテリーの通り道から離します。

✓ **確認:** 基板がしっかり、まっすぐ付いている。矢印の向きをメモする（ソフトウェアで必要）。

⚠ **注意:** この基板はサーボバス上で番号 **200** として応答します（2026-12-29 に机上で確認）。サーボではないので、サーボ番号を付けないでください。ホルダーには kissqy の基板用の小さな穴が 4 つ、21.2 × 25.7 mm 間隔であります。IMU2DXL が合うかは **UNVERIFIED** です。合わなければ薄い両面フォームテープを使います。kissqy と違う向きに付けた場合は、キャリブレーションをやり直します。

実物の写真（kissqy）: [torso-06](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-06-studio.webp) · [torso-08](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-08-studio.webp)

<a id="T6"></a>

## T6. バッテリー接点基板

![T6](img/T6.webp)

1. バナナ基板をホルダー上部の溝に入れ、金色のピン 2 本をバッテリー室の側へ向けます。
2. `banana_pcb_locker` と M2×5 ねじ 2 本で固定します。
3. 赤と黒の線を HUB へつなぎます：+ は V、− は G。ヒューズとスイッチはこの 2 本の間に入れます。

✓ **確認:** テスターで確認する：+ は V に、− は G に届き、互いにはつながっていない。

⚠ **注意:** 線の色ではなく、基板の表示とテスターを信じてください。バッテリーはまだ入れません。

実物の写真（kissqy）: [torso-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-07-studio.webp) · [torso-11](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-11-studio.webp) · [banana-battery-rear-white](https://kissqy.github.io/Microduck-kissqy/assets/boards/banana-battery-rear-white.jpg)

<a id="T7"></a>

## T7. 胴体の外装

![T7](img/T7.webp)

1. 先に `left_shell`、次に `right_shell` を閉じます。首のケーブルは上から出します。
2. 上から各外装を通して、サーボ 10 と 20 の後部に M2×5 を 1 本ずつ。
3. 背面の M2×6 を 1 本で左右の外装をつなぎます。

✓ **確認:** 金色のピンが 2 本とも外装に触れずにバッテリー室へ出ている。ケーブルの挟み込みがなく、バッテリーの通り道が空いている。

実物の写真（kissqy）: [torso-12](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-12-studio.webp) · [torso-13](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-13-studio.webp)

<a id="T8"></a>

## T8. 股関節ブラケット

![T8](img/T8.webp)

1. 各 `yaw2roll` の丸い段に 16×22×4 ベアリングをはめます。
2. サーボ 10 と 20 は 2048：開いた側を**前**に向けてブラケットをホーンに載せます。ケーブル 11 と 21 はブラケットの脇を通します。
3. それぞれ下からねじを 4 本。

✓ **確認:** 両方のブラケットが軽く回る。

⚠ **注意:** サーボ 11 と 21 より先に行います。後ではねじが隠れます。

実物の写真（kissqy）: [torso-14](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-14-studio.webp) · [torso-15](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-15-studio.webp)

<a id="T9"></a>

## T9. サーボ 11 と 21

![T9](img/T9.webp)

1. サーボ **11** を右のブラケットに、**21** を左のブラケットに滑り込ませます。**ホーンは前**、尾部は下。
2. それぞれ**後ろ**から M2×4 ねじを 2 本。
3. 前面プレート `bearing_roll`：上の M2×5 2 本はブラケットへ、下の 2 本はサーボへ。その後、輪に 16×22×4 ベアリングをはめます。
4. 待たせておいたケーブルを 11 と 21 の**外側**のコネクターに挿します。

✓ **確認:** 左右の股関節を横に振ってもケーブルが引っ張られない。

実物の写真（kissqy）: [torso-16](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-16-studio.webp) · [torso-17](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-17-studio.webp) · [torso-18](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-18-studio.webp) · [torso-19](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-19-studio.webp)

<a id="T10"></a>

## T10. 脚を取り付ける

![T10](img/T10.webp)

1. サーボ 11、12、21、22 は 2048：各脚を真下に向けます。
2. `hip_l` を 11（右脚）または 21（左脚）のホーンに載せます。それぞれ**前**からねじを 4 本。
3. 1 本のケーブルを 11 の**内側**のコネクターから脚の上を越えて 12 の**上側**のコネクターへ。21 から 22 も同様です。

✓ **確認:** 各脚を外、内、前、後ろに振る。ケーブルが一度も張らない。

実物の写真（kissqy）: [leg-14](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-14-studio.webp) · [leg-15](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-15-studio.webp)

<a id="T11"></a>

## T11. 太ももカバー

![T11](img/T11.webp)

1. 先に脚のケーブルをすべて確認します。カバーは 12 と 22 のコネクターをふさぎます。
2. `right_upper_leg` と `left_upper_leg` を外側から付けます。
3. サーボ 12、13、22、23 の背面中心にねじを 1 本ずつ。

✓ **確認:** もう一度、股関節と膝を限界まで曲げる。

⚠ **注意:** このねじの寸法は **UNVERIFIED** です。穴の深さは約 4.1 mm しかなく、M2.5×6 は 0.4 mm 長すぎるようです。kryakva は自作カバーに M2.3×4 を使っています。無理に締めないでください。

実物の写真（kissqy）: [leg-16](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-16-studio.webp)

<a id="H"></a>

# 首と頭

首と頭は作業台で組み立て、ひとまとまりで胴体に載せます。

<a id="H1"></a>

## H1. 首：サーボ 30 と 31

![H1](img/H1.webp)

1. サーボ **30** は下で尾部を上に、サーボ **31** は上で尾部を下にし、ホーンは両方とも**左**へ向けます。
2. 左右に `neck` プレートを 1 枚ずつ、それぞれ M2×5 ねじ 4 本。
3. 30 と 31 の間に短いケーブルを 1 本。

✓ **確認:** 両方のサーボに背面ディスクが残っている。両方のホーンとディスクが軽く回る。

<a id="H2"></a>

## H2. 首のフォークをサーボ 32 へ

![H2](img/H2.webp)

1. サーボ **32**：ホーンは**下**、尾部はアヒルの右側。
2. 16×22×4 ベアリングと `neck_pitch` を下から付けます。サーボ 32 は 2048：フォークは下に開き、腕が左右に来ます。
3. 腕の間に、下からねじを 4 本。

✓ **確認:** フォークが軽く回る。

⚠ **注意:** 元のロボットでは、サーボ 32 に付く追加プレート（`yaw_bearing_surface`）がこのベアリングを支えます。私たちの印刷部品にはこのプレートがなく、何がベアリングを支えるかは **UNVERIFIED** です。首を入れるとねじが隠れるので、先にこの手順を行います。

<a id="H3"></a>

## H3. 頭のブラケットをサーボ 33 へ

![H3](img/H3.webp)

1. サーボ **33**：ホーンは**前**、尾部はアヒルの右側。
2. 1 個目の 16×22×4 ベアリングをホーン側に通し、次に `yaw_roll_motion` をホーンに載せます。サーボ 33 は 2048：ブラケットは水平。
3. 前からねじを 4 本。その後、2 個目のベアリングを前の軸にはめます。

✓ **確認:** ブラケットが両方のベアリングの中で軽く回る。

⚠ **注意:** サーボ 32 を入れる前に行います。後ではねじが隠れます。

<a id="H4"></a>

## H4. サーボ 32 を頭のブラケットへ

![H4](img/H4.webp)

1. サーボ **32** をフォークごと下から `yaw_roll_motion` に押し込みます。
2. 上からねじを 4 本。
3. 32 と 33 の間にケーブルを 1 本。

✓ **確認:** 32 と 33 を手で回す。どちらの動きにもケーブルの余裕がある。

<a id="H5"></a>

## H5. 首をフォークへ

![H5](img/H5.webp)

1. 首の上端を `neck_pitch` の腕の間に下から押し込みます。サーボ 31 は 2048：首とフォークが一直線。
2. 左から 31 のホーンにねじ 4 本、右から背面ディスクに 4 本。
3. 31 と 32 の間にケーブルを 1 本。

✓ **確認:** 頭のブラケットをうなずかせ、回す。ケーブルがフォークに引っかからない。

<a id="H6"></a>

## H6. 頭の下側シェルへ

![H6](img/H6.webp)

1. 10×15×3 ベアリングを、`bottom_head_shell` のアヒルから見て**右**の側壁に押し込みます。
2. 首を開口から下ろします。前後の傾き用ベアリングが半円の受けに収まります。
3. サーボ **34** を左の受けに置き、ホーンを**左**へ向けます。
4. 33 と 34 の間にケーブルを 1 本。

✓ **確認:** 傾き用ベアリングが 2 個とも奥まで収まっている。頭が横に軽く傾く。

実物の写真（kissqy）: [head-lower-shell](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/head-lower-shell-studio.webp) · [beak-bearing](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/beak-bearing-studio.webp)

<a id="H7"></a>

## H7. サーボ押さえ

![H7](img/H7.webp)

1. `motor_support` をサーボ 33、34 とベアリングの上に載せます。
2. 上から M2.5×6 ねじを 4 本。

✓ **確認:** サーボ 34 が動かず、頭はまだ軽く傾く。引っかかる場合はねじを緩め、ベアリングを入れ直す。

<a id="H8"></a>

## H8. くちばし

![H8](img/H8.webp)

1. 柔らかい `jaw_soft` を両面テープで `jaw` に貼ります。
2. くちばしを下から近づけます。ピンは右の小さいベアリングへ、4 つの穴は左の 34 のホーンへ。
3. サーボ 34 は 2048：くちばしは閉じた状態。左から M2×6 ねじを 4 本。

✓ **確認:** くちばしがこすれずに開閉する。

実物の写真（kissqy）: [beak-installed](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/beak-installed-studio.webp)

<a id="H9"></a>

## H9. 顔：目、センサー、コンピューター

![H9](img/H9.webp)

1. 目の部品 `noenoeil` を `face_part` に接着剤かテープで付けます。
2. 先に ToF 距離センサー、次にカメラを付けます。
3. カメラのフラットケーブルを ZERO 3W に挿します。その後、ZERO を M2.5×6 ねじ 4 本で留めます。
4. HAT を ZERO のピンに挿します。ToF の線 4 本を HAT につなぎます。

✓ **確認:** フラットケーブルがまっすぐ入ってロックされ、ZERO の裏に金属が触れていない。

⚠ **注意:** HAT とセンサーの表示でコネクターの順序を確認してください。汎用の 4 芯ケーブルの色は統一されていません。

実物の写真（kissqy）: [01-tof-mount](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/01-tof-mount.jpg) · [02-camera-ribbon](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/02-camera-ribbon.jpg) · [03-zero-clearance](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/03-zero-clearance.jpg)

<a id="H10"></a>

## H10. 顔とスピーカーを頭へ

![H10](img/H10.webp)

1. 完成した顔を下側シェルの前部に置きます。ねじ留めはしません。上下のシェルが挟んで固定します。
2. スピーカーをサーボ押さえの後ろ、サーボ 33 の上に平らに固定し、HAT に挿します。
3. 34 の空いたコネクターから HAT へ**クロスケーブル**をつなぎます。

✓ **確認:** クロスケーブルをもう一度テスターで確認する：バッテリー電圧が出るのは中央のピンだけ。

⚠ **注意:** スピーカーの黒い線はグランドでは**ありません**。絶対に G につながないでください。

実物の写真（kissqy）: [04-hat-wiring](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/04-hat-wiring.jpg) · [05-head-overview](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/05-head-overview.jpg)

<a id="H11"></a>

## H11. 頭を胴体へ

![H11](img/H11.webp)

1. 首を胴体外装の 2 つの耳の間に下ろします。サーボ 30 は 2048：首は図の角度。
2. 左から 30 のホーンにねじ 4 本、右から背面ディスクに 4 本。
3. 待たせておいた HUB のケーブルを 30 の空いたコネクターに挿します。

✓ **確認:** 首と頭を可動範囲いっぱいに動かす。ケーブルが張らない。各関節にゆるい輪を残す。

実物の写真（kissqy）: [05-head-neck](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/05-head-neck.jpg)

<a id="H12"></a>

## H12. 頭を閉じる

![H12](img/H12.webp)

1. `soft_mouth_top` を前縁の下に両面テープで貼ります。
2. `top_head_shell` をかぶせます。これが顔を挟んで固定します。
3. 下から M2.5×6 ねじを 3 本。

✓ **確認:** ケーブルの挟み込みがない。くちばし、うなずき、回転、傾きがまだ軽く動く。

<a id="H13"></a>

## H13. バッテリーと最初の通電

![H13](img/H13.webp)

1. アヒルを**スタンド**に載せ、足を浮かせます。スイッチは切っておきます。
2. バッテリーの電圧を測ります：**8.4 V** を絶対に超えないこと。
3. 金色のピンが 2 本とも接点に入るまで、NP-F550 を下から上へ滑り込ませます。
4. スイッチを入れ、**最初に非常停止を試します**。調整と動作はその後です。

✓ **確認:** どこも熱くならず、Studio に 15 個のサーボがすべて表示される。

⚠ **注意:** 臭い、発熱、動かないサーボがあれば、すぐにスイッチを切ってバッテリーを外してください。

実物の写真（kissqy）: [banana-battery-front-white](https://kissqy.github.io/Microduck-kissqy/assets/boards/banana-battery-front-white.jpg)

# その他の既存ガイド

| ガイド | 内容 | 違いに注意 |
|---|---|---|
| [kissqy/Microduck-kissqy](https://github.com/kissqy/Microduck-kissqy) | HD-1910 実機組み立ての最良の写真集 | 独自の印刷部品で、一部が私たちのものと違う |
| [axsystemshq/kryakva](https://github.com/axsystemshq/kryakva) | HD-1910 用の対話型 3D ガイド、英語とロシア語 | 再設計された部品：ねじの長さは私たちのものと違う |
| [lsk0522/microduck](https://github.com/lsk0522/microduck) | ねじの表が付いた 35 ページの韓国語 PDF | 元の XL330 用部品が対象 |
| [fanhao375/microduck-replica-cad](https://github.com/fanhao375/microduck-replica-cad) | 私たちの印刷部品の出典、21 ページの説明書付き | 手順ではなく部品の図を示す |


# 出典とライセンス

**CC BY-NC-SA 4.0**：出典を示し、同じライセンスで配布する限り、共有と改変ができます。**商用利用は禁止**です。出典の一覧は [LICENSE.md](LICENSE.md) にあります。非公式であり、Pollen Robotics および Feetech とは関係ありません。
