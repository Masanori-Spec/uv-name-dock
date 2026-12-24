# UVNameDock｜UVマップ名を揃えて、材質を共有する

[配布ZIPをダウンロード](./UVNameDock-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 実レンダー比較カード（配布ZIP内: `examples/card.pdf`） · 主例レビュー（配布ZIP内: `examples/harbor/review.html`） · Blender見本（配布ZIP内: `examples/harbor/proof.blend`） · 方法（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

複数の手作り模型に同じ模様・質感用の材質を使いたい。でも各模型のUVマップ名が異なる。BlenderのUV Mapノードは具体的な名前で座標を探すため、材質を無理に共有すると、別用途のUVを読んだり、見た目が崩れる場合があります。

UVNameDockは、2つの役割を持つ同じシェーダーを対象に、制作者が明示した**UVマップの実体ID・現在名・許可する名前・変更費用・予約名**から、共有材質数、変更費用、変更するUV名の数を順に最少化します。座標は操作せず、マップを複製・消去しません。active編集用、active renderのマップIDは維持する前提です。入力は手動転記したJSON、出力は計画表。既存のBLENDや他の材質を自動編集しません。

## 試す

1. ZIPを展開し、card.pdf（配布ZIP内: `examples/card.pdf`） と 主例（配布ZIP内: `examples/harbor/review.html`） を開きます。
2. 5模型・4材質 → 2材質。5つのUV名変更で費用7。Asterの他用途UVがUVMotifを使用しているためSpareへ移動します。より安い候補Archiveは実際に別の頂点属性が占有しており不可です。Aster、Cedar、DawnがUVMotif/UVWeaveを共用し、Birch、EmberがDecal/Macroを共用します。
3. 固定例（配布ZIP内: `examples/pinned/review.html`） ではAsterの他用途UV名を固定。共通名が変わり同じ2材質でも費用12。名前交換例（配布ZIP内: `examples/swap/review.html`） はLightとColorを一時名を介して交換して2→1、費用2。両方の名前が元から存在するため、単に材質を共有しても間違いに気づきにくいケースです。
4. 1材質制限（配布ZIP内: `examples/hold/review.html`） と 別属性と衝突する固定候補（配布ZIP内: `examples/collision/review.html`） はHOLD。架空の解を出しません。
5. Blender 4.3.2で例の proof.blend を開き、Scene選択でBefore・After・Forced。BeforeとAfterのオブジェクトでObject Data PropertiesのUV MapsやShader EditorのRole0/Role1ノードを確認。Forcedは名前を整理せず先頭の材質を押し付けた負例。native/以下にCycles CPUで実際にレンダーしたPNG、メッシュ・材質の実測JSONがあります。Afterは生成した新しい検証用メッシュを一時名経由でリネームしたものです。

## 自分の素材を計算する

Python 3.10以降、標準ライブラリのみ。新しい出力フォルダを指定。
```sh
python3 uvnamedock.py examples/harbor.json my-plan
```
plan.jsonとreview.htmlを生成します。成功0、不可3、入力/出力エラー1。BLENDの生成は別の検証用スクリプト（下記）。原本は書き換えません。

入力仕様:
- title、roles（順序付き2種類）、meshes（1〜8件）、max_materials（1〜メッシュ数）。
- mesh: id、maps（2〜6件の独立UV）、mapping（各役割→異なるマップID）、active、render（それぞれマップID）、reserved（同一メッシュ内の別属性など。0〜8名）。
- map: id（変化しない識別子）、current（現在名）、allowed（候補1〜8件、各name/cost）。費用は整数0〜10000、現在名候補の費用は0。固定は現在名1件、強制変更は現在名なし。別マップと同名、予約済み属性名との衝突を禁止。
- 大文字で始まるASCII英数字・アンダースコア、最大40文字の名前/ID。候補積は検証前200万以下。役割名が同じでも各メッシュの対応マップIDは異なってよい。
- 2役割を表す順序付きUV名の組が一致すれば共有材質1種類と数える。材質数→変更費用→変更個数→入力順の名前列で最小化。費用は作者が決めた作業負担、時間の実測ではありません。

**適用前の注意:** 本モデルは2つの明示的UVMapノード以外の全材質構造が同じことを仮定しています。マップIDの役割一致は制作者による確認が必要。他のノード、モディファイア、Geometry Nodes、ベイク、スクリプト、書出し設定等の名前参照や別データの衝突は自動調査しません。実素材では予約名・固定名・参照を確認し、他用途への影響を別途検証してください。リンク済みmesh datablockは独立メッシュとして扱いません。任意メッシュの名前修復を自動実行するアドオンではありません。

## 実アプリ検証再現
見本生成・検証: Blender 4.3.2、Python 3.10+、Pillow 13、ReportLab（PDF生成）。展開直後のフォルダで新しい出力先を指定:
```sh
bash tests/verify_release.sh /absolute/path/to/new-proof
```
525独立ケース、保存済みのBLEND再開・再レンダー、生成し直したBLENDの再開・再レンダー、UV属性・名前・材質IDの照合、PDFバイト一致を再現します。インターネット・有料API・音声生成なし。
