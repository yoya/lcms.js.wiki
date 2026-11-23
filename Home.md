# lcms.js

ICC プロファイルを使ったカラーマネジメントを、ブラウザの JavaScript から使えるようにするライブラリです。
C で書かれたカラーマネジメントエンジン [Little-CMS](https://www.littlecms.com/) (lcms2) を emscripten で JavaScript / WebAssembly にビルドし、C の API とほぼ同じ名前の関数で呼べる薄いラッパーを付けています。

- リポジトリ: https://github.com/yoya/lcms.js
- デモ: http://app.awm.jp/image.js/lcms.html (ソース: [image.js](https://github.com/yoya/image.js) の lcms.html, lcms.js)

# 概要

- ICC プロファイル (.icc / .icm) を読み込み、RGB・CMYK・Gray・Lab・XYZ などの間で色を変換できる。
- sRGB・XYZ・Lab・OkLab プロファイルは組み込みで作れる。
- ソフトプルーフ (印刷結果のシミュレーション) と色域外警告に対応。
- プロファイルの情報 (説明文・色空間・タグ・トーンカーブなど) を読める。
- 関数名・定数名は Little-CMS の C API (`lcms2.h`) と同じ。C の資料がそのまま参考になる。

| 項目 | 内容 |
|---|---|
| Little-CMS | 2.20 系 (master, lcms2.20-8-g914ab50) / `LCMS_VERSION = 2200` |
| ビルド | emscripten (emcc 6.0.13) |
| ライセンス | MIT (lcms.js, Little-CMS とも) |

## 配布ファイル

| ファイル | 中身 | 初期化 |
|---|---|---|
| `lcms-wrapper.js` | JS 向けラッパー。どのビルドとも組み合わせて使う | - |
| `bin/lcms.js` | JavaScript 版 (wasm2js, -O2)。通常はこれ | 同期 |
| `bin/lcms-O1.js` | 同上を -O1 でビルドしたもの | 同期 |
| `bin/lcms-all.js` | Little-CMS の全関数をエクスポートした版 | 同期 |
| `bin/lcms-wasm.js` + `bin/lcms-wasm.wasm` | WebAssembly 版 | 非同期 |

JavaScript 版は読み込んだ直後から使え、file:// でも動きます。
WebAssembly 版は .wasm を fetch するので HTTP サーバが必要で、初期化完了を待ってから使います。

# 使い方

## JavaScript 版

```html
<script src="lcms-wrapper.js"></script>
<script src="bin/lcms.js"></script>
<script>
var profile = cmsCreate_sRGBProfile();
var text = cmsGetProfileInfoASCII(profile, cmsInfoDescription, "en", "US");
var rXYZ = cmsReadTag_XYZ(profile, cmsSigRedColorantTag);
var rxyY = cmsXYZ2xyY(rXYZ);
console.log(text);        // "sRGB built-in"
console.log(rXYZ, rxyY);  // [0.4360, 0.2225, 0.0139] [0.6484, 0.3309, 0.2225]
cmsCloseProfile(profile);
</script>
```

## WebAssembly 版

`Module.onRuntimeInitialized` の中 (またはそれ以降) で使います。`Module` はスクリプトより前に定義します。

```html
<script>
var Module = {
    onRuntimeInitialized: function() {
        var profile = cmsCreate_sRGBProfile();
        console.log(cmsGetProfileInfoASCII(profile, cmsInfoDescription, "en", "US"));
    }
};
</script>
<script src="lcms-wrapper.js"></script>
<script src="bin/lcms-wasm.js"></script>
```

## ICC ファイルを読み込む

```js
async function loadProfile(url) {
    var buf = new Uint8Array(await (await fetch(url)).arrayBuffer());
    return cmsOpenProfileFromMem(buf, buf.length); // 失敗すると 0
}
var hP3 = await loadProfile("DisplayP3.icc");
```

`<input type="file">` やドロップで得た File も、`file.arrayBuffer()` から同じように渡せます。

## 色を変換する

```js
var hSRGB = cmsCreate_sRGBProfile();
var hLab  = cmsCreateLab4Profile(null);  // D50

var t = cmsCreateTransform(hSRGB, TYPE_RGB_8, hLab, TYPE_Lab_DBL,
                           INTENT_PERCEPTUAL, 0);
var lab = cmsDoTransform(t, [255, 255, 255,  255, 0, 0], 2); // 2 ピクセル
// Float64Array [100, 0, 0,  54.29, 80.81, 69.89]
cmsDeleteTransform(t);
```

## canvas の画像をプロファイル変換する

```js
var ctx = canvas.getContext("2d");
var imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
var nPixels = canvas.width * canvas.height;

var t = cmsCreateTransform(hSRGB, TYPE_RGBA_8, hP3, TYPE_RGBA_8,
                           INTENT_PERCEPTUAL, 0x04000000); // cmsFLAGS_COPY_ALPHA
var out = cmsDoTransform(t, imageData.data, nPixels);       // Uint16Array (値は 0-255)
imageData.data.set(out);
ctx.putImageData(imageData, 0, 0);
cmsDeleteTransform(t);
```

## ソフトプルーフ (印刷シミュレーション)

```js
var hCMYK = await loadProfile("JapanColor2011Coated.icc");
var t = cmsCreateProofingTransform(hSRGB, TYPE_RGB_8, hSRGB, TYPE_RGB_8, hCMYK,
                                   INTENT_PERCEPTUAL, INTENT_RELATIVE_COLORIMETRIC,
                                   cmsFLAGS_SOFTPROOFING);
cmsDoTransform(t, [0, 255, 0], 1); // [88, 176, 62] 印刷で出せる緑に寄る
```

`cmsFLAGS_SOFTPROOFING | cmsFLAGS_GAMUTCHECK` にすると、色域外の色が警告色 (灰色) で返ります。

# 機能詳細

関数は Little-CMS の同名関数を呼びます。引数・戻り値の意味は [Little-CMS の API ドキュメント](https://www.littlecms.com/) を参照してください。ここでは JS 側の扱いを中心に書きます。

## プロファイル

| 関数 | 説明 |
|---|---|
| `cmsOpenProfileFromMem(arr, size)` | Uint8Array (または配列) から開く。lcms が内部にコピーするので arr は使い回してよい |
| `cmsCreate_sRGBProfile()` | sRGB |
| `cmsCreateXYZProfile()` | XYZ (D50) |
| `cmsCreateLab4Profile(wp)` | Lab v4。`wp` は白色点の xyY 配列 `[x, y, Y]`、`null` で D50 |
| `cmsCreate_OkLabProfile()` | OkLab (`TYPE_OKLAB_DBL` と組み合わせる) |
| `cmsCreateDeviceLinkFromCubeFile(name)` | .cube (3D LUT) からデバイスリンクを作る。ファイルは emscripten の仮想 FS (`Module.FS`) に置く |
| `cmsCloseProfile(h)` | 閉じる |

## プロファイル情報

| 関数 | 説明 |
|---|---|
| `cmsGetProfileInfoASCII(h, info, lang, country)` | 説明文などを文字列で返す。`info` は `cmsInfoDescription` / `cmsInfoManufacturer` / `cmsInfoModel` / `cmsInfoCopyright` |
| `cmsGetProfileInfoUTF8(h, info, lang, country)` | 同 UTF-8 版。`"ja", "JP"` など。該当言語がなければ近いものを返す |
| `cmsGetColorSpace(h)` | 色空間シグネチャ。`cmsSigRgbData`, `cmsSigCmykData`, `cmsSigGrayData`, `cmsSigLabData` など |
| `cmsChannelsOfColorSpace(sig)` | 色空間のチャンネル数。不明なら -1 |
| `cmsGetHeaderCMM(h)` | ヘッダの CMM シグネチャ (例 `0x6c636d73` = 'lcms') |
| `cmsDetectRGBProfileGamma(h, threshold)` | RGB プロファイルのガンマ推定値。単純なガンマで表せないと -1 (sRGB も -1) |

## タグ

| 関数 | 説明 |
|---|---|
| `cmsGetTagCount(h)` / `cmsGetTagSignature(h, n)` | タグ一覧。シグネチャは 32bit 数値 (`'desc'` = `0x64657363`) |
| `cmsGetTagOffsetAndSize(h, n)` | n 番目のタグの `{offset, size}` |
| `cmsReadTag(h, sig)` | タグのポインタ (数値) を返す。中身は下の関数で読む |
| `cmsReadTag_XYZ(h, sig)` | XYZ タグを Float64Array で返す (`cmsSigRedColorantTag` など)。lcms.js 独自 |
| `cmsReadTag_cicp(h)` | cicp タグを `{ColourPrimaries, TransferCharacteristics, MatrixCoefficients, VideoFullRangeFlag}` で返す。lcms.js 独自 |
| `cmsReadTag_MHC2(h)` | MHC2 タグをカーブ・行列・輝度のオブジェクトで返す。lcms.js 独自 |
| `cmsMLUgetUTF8(mlu, lang, country)` | 多言語文字列タグ (desc, cprt など) を文字列で返す |
| `cmsGetToneCurveSegment(n, curve)` | トーンカーブ (`cmsReadTag(h, cmsSigRedTRCTag)` など) の n 番目のセグメントを `{x0, x1, Type, Params, nGridPoints, SampledPoints}` で返す |

定義済みのタグシグネチャ: `cmsSigRed/Green/BlueColorantTag`, `cmsSigRed/Green/Blue/GrayTRCTag`, `cmsSigcicpTag`, `cmsSigMHC2Tag`。ほかのタグは数値で指定します。

## 変換

| 関数 | 説明 |
|---|---|
| `cmsCreateTransform(hIn, fmtIn, hOut, fmtOut, intent, flags)` | 変換を作る |
| `cmsCreateProofingTransform(hIn, fmtIn, hOut, fmtOut, hProof, intent, proofIntent, flags)` | ソフトプルーフ用の変換を作る |
| `cmsDoTransform(t, arr, nPixels)` | 変換を実行して結果の配列を返す (下記) |
| `cmsDeleteTransform(t)` | 変換を破棄 |
| `cmsGetTransformInputFormat(t)` / `cmsGetTransformOutputFormat(t)` | 変換のフォーマット |
| `cmsFormatterForColorspaceOfProfile(h, nBytes, isFloat)` | プロファイルの色空間に合ったフォーマットを返す。`(h, 2, 0)` で 16bit 整数、`(h, 0, 1)` で double |

### cmsDoTransform の入出力

- 入力: 普通の配列・Uint8Array・Uint8ClampedArray・Uint16Array・Float32Array・Float64Array のどれでもよい。チャンネルを並べたもの (RGBRGB...)。
- `nPixels` はピクセル数。入力が短いと足りない分は 0 で埋め、長いと切り捨てる。
- 出力: 整数フォーマットなら **Uint16Array** (8bit でも Uint16Array で、値が 0-255)、浮動小数点フォーマットなら Float64Array。
- 値の範囲はフォーマットに従う。8bit は 0-255、16bit は 0-65535、`_FLT` の RGB は 0.0-1.0、`_DBL` の Lab は L 0-100、CMYK の `_DBL` は 0-100。

### フォーマット (TYPE_*)

Little-CMS の `TYPE_*` 定数をそのまま定義しています。主なもの:

- RGB: `TYPE_RGB_8`, `TYPE_RGB_16`, `TYPE_RGB_FLT`, `TYPE_RGB_DBL`, `TYPE_BGR_*`
- アルファ付き: `TYPE_RGBA_8`, `TYPE_RGBA_16`, `TYPE_ARGB_*`, `TYPE_BGRA_*`, `TYPE_ABGR_*`, 乗算済みアルファの `*_PREMUL`
- CMYK: `TYPE_CMYK_8`, `TYPE_CMYK_16`, `TYPE_CMYK_FLT`, `TYPE_CMYK_DBL`
- Gray: `TYPE_GRAY_8`, `TYPE_GRAY_16`, `TYPE_GRAYA_*`, `TYPE_GRAY_DBL`
- PCS: `TYPE_Lab_8/16/DBL/FLT`, `TYPE_XYZ_16/DBL/FLT`, `TYPE_OKLAB_DBL`

自分で組み立てる場合は `COLORSPACE_SH(PT_RGB) | CHANNELS_SH(3) | BYTES_SH(1)` のようにマクロ関数で作れます。分解用に `T_CHANNELS(fmt)`, `T_BYTES(fmt)`, `T_FLOAT(fmt)` なども使えます。

対応していないサンプル型 (例: 32bit 整数) を `cmsDoTransform` に渡すと `null` を返します。

### レンダリングインテント

`INTENT_PERCEPTUAL`, `INTENT_RELATIVE_COLORIMETRIC`, `INTENT_SATURATION`, `INTENT_ABSOLUTE_COLORIMETRIC`

### フラグ

| 定数 | 値 | 説明 |
|---|---|---|
| `cmsFLAGS_NOCACHE` | 0x0040 | 1 ピクセルキャッシュを使わない |
| `cmsFLAGS_NOOPTIMIZE` | 0x0100 | 最適化しない (精度優先) |
| `cmsFLAGS_NULLTRANSFORM` | 0x0200 | 変換しない |
| `cmsFLAGS_GAMUTCHECK` | 0x1000 | 色域外警告 |
| `cmsFLAGS_SOFTPROOFING` | 0x4000 | ソフトプルーフ |
| `cmsFLAGS_BLACKPOINTCOMPENSATION` | 0x2000 | 黒点補正 |
| `cmsFLAGS_NOWHITEONWHITEFIXUP` | 0x0004 | 白の補正をしない |
| `cmsFLAGS_HIGHRESPRECALC` / `cmsFLAGS_LOWRESPRECALC` | 0x0400 / 0x0800 | LUT の精度 |
| (未定義) cmsFLAGS_COPY_ALPHA | 0x04000000 | アルファなどの追加チャンネルをコピーする。数値で指定 |

## パイプライン (変換の中身を調べる)

| 関数 | 説明 |
|---|---|
| `cmsGetTransformPipeline(t)` | 変換のパイプライン (変換が所有。解放不要) |
| `cmsGetTransformGamutCheckPipeline(t)` | 色域チェック用パイプライン。なければ 0 |
| `cmsPipelineInputChannels(lut)` / `cmsPipelineOutputChannels(lut)` / `cmsPipelineStageCount(lut)` | チャンネル数・ステージ数 |
| `cmsPipelineEvalFloat(arr, lut)` | パイプラインを float (0.0-1.0 正規化) で評価し Float32Array を返す |
| `cmsPipelineGetPtrToFirstStage(lut)` / `cmsStageNext(stage)` / `cmsStageType(stage)` / `cmsGetStageContextID(stage)` | ステージをたどる |

## 名前付きカラー

| 関数 | 説明 |
|---|---|
| `cmsGetTransformInputColorants(t)` / `cmsGetTransformOutputColorants(t)` | 名前付きカラーリスト。なければ 0 |
| `cmsNamedColorCount(list)` | 色数 |
| `cmsNamedColorInfo(list, n)` | `{Name, Prefix, Suffix, PCS, Colorant}` を返す |

## その他

| 関数 | 説明 |
|---|---|
| `cmsXYZ2xyY(xyz)` | XYZ を xyY に変換 (Float64Array) |
| `cmsCreateContext()` / `cmsDeleteContext(ctx)` | コンテキスト (`cmsCreateDeviceLinkFromCubeFileTHR` などで使う) |
| `cmsMLUalloc(ctx, n)` / `cmsMLUfree(mlu)` / `cmsMLUsetUTF8(mlu, lang, country, text)` | 多言語文字列の作成 |

# 注意点

- **メモリは自分で解放する。** プロファイル・変換・コンテキストは emscripten のヒープ上にあり、GC されません。`cmsCloseProfile` / `cmsDeleteTransform` / `cmsDeleteContext` を呼んでください。変換を作った後ならプロファイルは閉じてかまいません。
- **アルファはそのままではコピーされない。** `TYPE_RGBA_8` 同士でも出力のアルファは 0 になります。flags に `0x04000000` (cmsFLAGS_COPY_ALPHA) を付けてください。
- **8bit の結果も Uint16Array。** ImageData に入れるときは `imageData.data.set(out)` で 8bit に入ります。
- **同じ変換を使い回す。** `cmsCreateTransform` は重いので、ピクセルごとに作らず、まとめて `cmsDoTransform` に渡してください。
- **関数はグローバル。** `lcms-wrapper.js` は `cms*` や `TYPE_*` をグローバル変数として定義します。emscripten のランタイムは `Module` 経由で使います (`Module.ccall`, `Module._malloc`, `Module.HEAPU8` など)。
- **WebAssembly 版は file:// で動かない。** HTTP サーバから配信してください。
- **ヒープは自動で拡張する** (初期 32MB, ALLOW_MEMORY_GROWTH)。大きな画像も一度に変換できますが、入力と出力の分だけ一時的にヒープを使います。
- ポインタを直接読む関数 (`cmsReadTag_MHC2`, `cmsGetToneCurveSegment`, `cmsNamedColorInfo`) は 32bit ポインタ前提の構造体オフセットで読んでいます。
- `cmsCreateProofingTransform` は呼ぶたびにインテントを console.log に出します。

# ビルド

emscripten (emcc) が必要です。

```sh
git clone --recursive https://github.com/yoya/lcms.js.git
cd lcms.js
./build.sh       # bin/lcms.js, bin/lcms-O1.js, bin/lcms-all.js
./build-wasm.sh  # bin/lcms-wasm.js, bin/lcms-wasm.wasm
```

- Little-CMS 本体は `mm2/Little-CMS` サブモジュールです。
- エクスポートする関数は `export.txt` に並べます。関数を足すときは `export.txt` と `lcms-wrapper.js` の両方に追加します。
- JavaScript 版は `-s WASM=0` で出力しています (emcc はこのオプションが非推奨だと警告します)。

# 参考

- Little-CMS: https://www.littlecms.com/ , https://github.com/mm2/Little-CMS
- ICC (International Color Consortium): https://www.color.org/
- 色空間の解説: [image.js wiki](https://github.com/yoya/image.js/wiki) ([sRGB](https://github.com/yoya/image.js/wiki/sRGB), [CIEXYZ](https://github.com/yoya/image.js/wiki/CIEXYZ), [CIELAB](https://github.com/yoya/image.js/wiki/CIELAB), [CIExy](https://github.com/yoya/image.js/wiki/CIExy))
