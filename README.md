# DeLOGO for AviSynth+（SIMD / マルチスレッド対応版）

[English](#english)

透過性ロゴを消す（または付ける）AviSynth プラグイン DeLOGO 0.05a を、64bit の AviSynth+ 向けに速くしたものです。
原作は MakKi 氏（[makiuchi-d/delogo-avisynth](https://github.com/makiuchi-d/delogo-avisynth)）、x64 への移植は yo4kazu 氏です。このリポジトリは、どちらの方による版でもありません。

## 使い方

[Releases](https://github.com/DeepRegular/delogo-avisynth/releases) の zip を展開し、`x64/delogo.dll` を AviSynth+ の `plugins64+` に入れます。
関数と引数は 0.05a と同じです。

```
EraseLOGO(clip, logofile, logoname, pos_x, pos_y, depth, yc_y, yc_u, yc_v,
          start, fadein, fadeout, end, interlaced)
AddLOGO(（引数は EraseLOGO と同じ）)
```

対応する色空間は YV12 と YUY2 です。`interlaced` は YV12 のときだけ使います。

## 0.05a からの変更点

- ロゴの計算を SSE4.1・AVX・AVX2 にしました。使う命令は CPU に合わせて自動で選びます。
- AviSynth+ のマルチスレッド（MT_NICE_FILTER）に対応しました。
- YUY2 で、画面の右端をはみ出すロゴを使うとクラッシュすることがある不具合を直しました。
- YV12 で、画面の上端をはみ出すロゴの色差がずれる不具合を直しました。

ロゴが画面内に収まっていれば、出力は 0.05a の DLL と 1 バイトも変わりません。

SSE4.1 もない CPU では、従来と同じ計算に切り替わります。どの処理でも結果は同じです。

## 速さ

1920x1080 の YV12 で、352x62 のロゴを消したときの 1 フレームあたりの時間です。

| ロゴの枚数 | 0.05a | この版 |
|---|---|---|
| 1 | 0.23〜0.32 ms | 0.11〜0.12 ms |
| 4 | 0.70〜0.79 ms | 0.18〜0.23 ms |

エンコードの時間に比べるとどちらもわずかなので、全体の時間はほとんど変わりません。

動作は Wine 上の AviSynth+ 3.7.6 で確認しました。実機の Windows では未確認です。

## ビルド

Linux で `./build-linux-cross.sh` を実行すると、`bin/x64/delogo.dll` ができます。
clang と、cargo-xwin が取得した MSVC SDK が必要です。
AviSynth の C++ インターフェースは MSVC の ABI が前提なので、MinGW ではビルドできません。

`delogo.sln` と `delogo/Makefile` にも新しいファイルを足してありますが、Visual Studio でのビルドは試していません。

ライセンスは GPL v2 以降です（`COPYING.txt`）。

## English

DeLOGO 0.05a, the AviSynth plugin that removes (or adds) translucent logos, made faster for 64-bit AviSynth+.
The original is by MakKi ([makiuchi-d/delogo-avisynth](https://github.com/makiuchi-d/delogo-avisynth)) and the x64 port by yo4kazu. This is not a release by either of them.

Unpack the zip from [Releases](https://github.com/DeepRegular/delogo-avisynth/releases) and put `x64/delogo.dll` in `plugins64+`. The functions and arguments are the same as in 0.05a (see above). YV12 and YUY2 are supported.

- The logo arithmetic uses SSE4.1, AVX or AVX2, whichever the CPU has. CPUs with none of them run the original arithmetic. The results are always the same.
- Multithreading is supported (MT_NICE_FILTER).
- YUY2: a logo reaching past the right edge of the frame no longer crashes.
- YV12: a logo reaching past the top edge no longer gets misplaced chroma.

As long as the logo lies inside the frame, the output is byte-identical to the 0.05a DLL.

Encoding takes far longer than either version of this filter, so expect little change in total time. Tested with AviSynth+ 3.7.6 under Wine, not yet on a real Windows machine.

To build it on Linux, run `./build-linux-cross.sh` (needs clang and the MSVC SDK that cargo-xwin downloads). The Visual Studio project lists the new files but has not been tried.

License: GPL v2 or later (`COPYING.txt`).
