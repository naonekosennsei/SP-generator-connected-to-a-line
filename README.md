# Section Line Generator

**選択した線から、セクションライン・端点・ラベル・標高表示をまとめて作成するAdobe Illustrator用スクリプト**

**v1.2 · 日本語 / English 切り替え対応**

平面図上の基準線に合わせてSP線を作成し、必要に応じて、その下に**断面図用の水平なSP線**も追加できます。

点の大きさ、短線の長さ・太さ、ラベル、標高、文字サイズなどを設定でき、作成したデータは通常のパスとテキストとして編集できます。

**日本語と英語は1つのスクリプトに含まれています。右上のEN / JPボタンで表示言語を切り替えられます。**

[English instructions below](#english)

## 主な機能

- **基準線の長さ・角度に合わせて作図**
- **両端の点・短線・ラベル・標高表示を一括作成**
- **断面図用の水平なSP線を別グループで追加**
- **点・線・文字の大きさや配置を調整**
- **入力値を維持したままJP / ENを切り替え**
- **元の選択パスを残して結果を作成**

## 必要なもの

- Adobe Illustrator
- **`SectionLineGenerator_v1.2_JP_EN.jsx`**

**Node.jsやPythonなどの外部実行環境は不要です。**

JSXファイルをPC上の分かりやすい場所へ保存し、Illustratorから実行してください。

## 使い方

1. **元のIllustrator文書を保存します。**
2. 基準にする、**2つのアンカーポイントを持つ直線パスを1本だけ選択**します。
3. **「ファイル → スクリプト → その他のスクリプト」**から、`SectionLineGenerator_v1.2_JP_EN.jsx` を実行します。
4. 点・短線・ラベル・標高などの設定を入力します。
5. 断面図用の水平なSP線も必要な場合は、**「下にも水平のSP線を作成する」**をオンにし、上下の間隔を指定します。
6. **「作成」**を押します。
7. 作成された図形の配置・寸法・文字表示を確認します。

初期表示は日本語です。英語で使用する場合は、右上の **EN** ボタンを押してください。日本語へ戻す場合は **JP** を押します。

## 設定項目

| 項目 | 内容 | 初期値 |
|---|---|---|
| 点の大きさ | 両端の点の直径 | 0.25 mm |
| 線の長さ | 両端の外側に配置する短線の長さ | 2.60 mm |
| 線の太さ | 両端の短線の太さ | 0.09 mm |
| 開始位置（オフセット） | 端点の中心から短線の内側端までの距離 | 0.565 mm |
| A/A'の線からの高さ | ラベルの配置オフセット | 1.0 mm |
| 標高値の線からの高さ | 標高表示の配置オフセット | 1.5 mm |
| 第1ポイント名 | 始点側のラベル | A |
| 第2ポイント名 | 終点側のラベル | A' |
| 標高値 | 表示する標高。空欄なら表示しません | 99.00 |
| フォントサイズ | ラベル・標高の文字サイズ | 6 pt |
| 上下の間隔 | 平面図用と断面図用のSP線の間隔 | 15.0 mm |

**寸法はIllustrator文書上のmm、文字サイズはptです。図面縮尺から実寸へ自動換算する機能ではありません。**

通常の寸法項目と文字サイズには**0より大きい数値**を入力してください。水平SP線の上下間隔には**0以上**を指定できます。

### 線の太さについて

設定画面の「線の太さ」は、両端の外側に配置する短線に適用されます。

**2点を結ぶ中央のセクションラインは0.5 pt固定**です。

### 標高表示について

標高値は、入力した文字列に **`m`** を付けて表示します。

- 入力例：`99.00`
- 表示例：`99.00m`
- 空欄：標高を表示しない

**標高を計算・取得する機能ではありません。** 通常は単位を付けずに数値だけを入力してください。

## 作成されるデータ

### 平面図用SP線

元の線の長さと角度に合わせて作成します。

**線・点・ラベル・標高表示をグループ全体で回転**させるため、文字も元の線に合わせて回転します。

### 断面図用SP線

「下にも水平のSP線を作成する」をオンにすると、同じ長さ・ラベル・標高を持つSP線を、下側に別グループで作成します。

こちらは**線と文字を水平に保ちます。**

上下の間隔は、**文字や点を含む平面図用グループの下端から、断面図用グループの上端までの隙間**です。中央の線同士の距離ではありません。

### レイヤーと元データ

- **`【セクション】` レイヤー**に作成します。
- 同名レイヤーがある場合は使用し、**ロックを解除・表示状態に変更・最前面へ移動**します。
- 結果は通常のパスとテキストとして編集できます。
- **元の選択パスは削除・置換せず、そのまま残します。**

## 表示言語と設定

- **EN**：英語に切り替え
- **JP**：日本語に切り替え

言語を切り替えても、入力中の値やチェック状態は維持されます。

**設定と言語をファイルへ保存する機能はありません。次回起動時は初期値と日本語表示に戻ります。**

表示言語を切り替えても、生成先のレイヤー名やグループ名は切り替わりません。

## 注意事項

- 基準には、**長さが0ではない、2点の直線パス**を使用してください。
- 3点以上のパスを選択しても、使用するのは**先頭の2アンカーだけ**です。パス全体の長さは使用しません。
- 曲線のハンドルは参照しません。2アンカー間の直線距離と角度で作図します。
- A側・B側はパスのアンカー順で決まります。画面上の左右とは限りません。
- 描画色は**CMYKのK100**です。元の線の色や外観は引き継ぎません。
- フォントは **小塚ゴシック Pro R（`KozGoPro-Regular`）** を使用します。見つからない場合はフォントを明示指定せず作成するため、文字の見た目や幅が変わる場合があります。
- 初期値はすべての図面に共通する規格値ではありません。縮尺や作図基準に合わせて調整してください。

**実行前に元データを保存し、作成後の配置・寸法・文字表示を確認してください。**

---

# English

**An Adobe Illustrator script that creates section lines, endpoint dots, labels and an elevation annotation from a selected reference line**

**v1.2 · Japanese / English switchable UI**

Section Line Generator creates a plan-view SP line matching the reference line’s length and angle. It can also create a **horizontal section-view SP line below it**.

Dot size, marker-line dimensions, labels, elevation and text size are configurable. Results remain editable as ordinary Illustrator paths and text.

**One script includes both Japanese and English. Use the EN / JP button at the upper right to switch languages.**

## Features

- **Draw to match the reference line’s length and angle**
- **Create endpoint dots, marker lines, labels and elevation together**
- **Optionally add a separate horizontal section-view group**
- **Adjust sizes and annotation placement**
- **Switch languages without losing entered values**
- **Retain the original selected path**

## Requirements

- Adobe Illustrator
- **`SectionLineGenerator_v1.2_JP_EN.jsx`**

**No Node.js, Python or external runtime is required.**

Save the JSX file to your computer and run it from Illustrator.

## How to use

1. **Save your original Illustrator document.**
2. Select **one straight path with exactly two anchor points**.
3. Choose **File → Scripts → Other Script…** and run `SectionLineGenerator_v1.2_JP_EN.jsx`.
4. The initial interface is Japanese. Click **EN** at the upper right for English.
5. Enter the marker, label and elevation settings.
6. To add a horizontal section-view line, enable **Also create horizontal SP below** and specify the vertical gap.
7. Click **Create**.
8. Check the generated placement, dimensions and text.

## Settings

| Setting | Description | Default |
|---|---|---|
| Point size | Endpoint-dot diameter | 0.25 mm |
| Marker line length | Length of each outward marker line | 2.60 mm |
| Marker line weight | Stroke width of the outward marker lines | 0.09 mm |
| Start offset | Distance from the endpoint center to the inner end of the marker line | 0.565 mm |
| A/A' label offset | Label placement offset | 1.0 mm |
| Elevation offset | Elevation annotation placement offset | 1.5 mm |
| First point (A) | Label at the first anchor | A |
| Second point (B) | Label at the second anchor | A' |
| Elevation | Displayed elevation; leave blank to omit | 99.00 |
| Font size | Label and elevation text size | 6 pt |
| Vertical gap | Gap between the plan and section groups | 15.0 mm |

**Dimensions are document-space millimeters; font size is in points. Drawing scale is not automatically converted into real-world dimensions.**

Dimensions and font size must be **greater than zero**. The optional vertical gap may be **zero or greater**.

### Line weight

Marker line weight applies only to the outward marker lines.

**The central line connecting the two endpoints has a fixed stroke width of 0.5 pt.**

### Elevation

The script appends **`m`** to the entered text.

- Input: `99.00`
- Output: `99.00m`
- Blank input: no elevation annotation

**Elevation is not calculated or retrieved automatically.** Normally, enter the number without a unit.

## Generated artwork

### Plan-view SP line

The line, dots, labels and elevation annotation are grouped and rotated to match the reference line.

**Text rotates together with the group.**

### Section-view SP line

When enabled, a separate group is created below the plan-view group with the same length, labels and elevation.

**Its lines and text remain horizontal.**

The vertical gap is measured **from the bottom visible edge of the plan group to the top visible edge of the section group**, including text and dots. It is not the distance between the two central lines.

### Layer and source artwork

- Results are created on the **`【セクション】` layer**.
- If that layer already exists, it is reused, **unlocked, made visible and brought to the front**.
- Results remain editable as ordinary paths and text.
- **The original selected path is retained, not deleted or replaced.**

## Language and settings

- **EN** switches to English.
- **JP** switches to Japanese.

Switching languages preserves entered values and checkbox states.

**Settings and language are not saved to a file. Each new run starts with the defaults and Japanese UI.**

Changing the interface language does not change the generated layer or group names.

## Limitations and notes

- Use a **non-zero-length straight path with two anchors**.
- If a path contains more than two anchors, **only the first two are used**. The entire path length is not measured.
- Bézier handles are ignored. Drawing uses the straight-line distance and angle between the two anchors.
- A and B follow the path’s anchor order, not necessarily the left-to-right order on screen.
- Artwork uses **CMYK K100** rather than copying the source line’s color or appearance.
- The script uses **Kozuka Gothic Pro R (`KozGoPro-Regular`)** when available. Otherwise, it creates text without explicitly selecting that font, so appearance and text width may vary.
- Default values are not a universal drafting standard. Adjust them to your drawing scale and requirements.

**Save your original artwork before running the script, and check the generated placement, dimensions and text afterward.**
