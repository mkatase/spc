@note
- Edit Date: 2026-12-25 Update kernel version
- Edit Date: 2026-12-23 Update kernel version
- Edit Date: 2026-12-16 Update kernel version
- Edit Date: 2026-12-07 Update kernel version
- Edit Date: 2026-12-06 Update kernel version
- Edit Date: 2026-11-28 Update tool version
- Edit Date: 2026-11-17 Update kernel version
- Edit Date: 2026-11-13 Update tool version
- Edit Date: 2026-11-10 Update kernel version
- Edit Date: 2026-11-04 Update kernel version
- Edit Date: 2026-11-02 Update kernel version
- Edit Date: 2026-10-28 Update kernel version
- Edit Date: 2026-10-27 Update kernel version
- Edit Date: 2026-10-18 Update kernel version
- Edit Date: 2026-10-17 Update tool version
- Edit Date: 2026-10-14 Update kernel version
- Edit Date: 2026-10-09 Update kernel version
- Edit Date: 2026-10-02 Update tool version
- Edit Date: 2026-10-01 Update kernel version
- Edit Date: 2026-09-23 Update kernel version
- Edit Date: 2026-09-15 Update kernel version
- Edit Date: 2026-09-10 Update kernel version
- Edit Date: 2026-09-05 Update kernel version
- Edit Date: 2026-09-04 Update tool version
- Edit Date: 2026-09-04 Update kernel version
- Edit Date: 2026-08-26 Update kernel version
- Edit Date: 2026-08-22 Update kernel version
- Edit Date: 2026-08-12 Update kernel version
- Edit Date: 2026-08-08 Update kernel version
- Edit Date: 2026-08-06 Update kernel version
- Edit Date: 2026-07-30 Update kernel version
- Edit Date: 2026-07-24 Update kernel version
- Edit Date: 2026-07-22 Update kernel version
- Edit Date: 2026-07-20 Update kernel version
- Edit Date: 2026-07-18 Update tool version
- Edit Date: 2026-07-15 Update kernel version
- Edit Date: 2026-07-07 Update kernel version
- Edit Date: 2026-07-05 Update tool version
- Edit Date: 2026-07-03 Update crate version
- Edit Date: 2026-07-02 Update kernel version
- Edit Date: 2026-06-28 Update kernel version
- Edit Date: 2026-06-12 Update kernel version
- Edit Date: 2026-06-11 Update kernel version
- Edit Date: 2026-06-06 Update cargo version
- Edit Date: 2026-06-06 Update kernel version
- Edit Date: 2026-05-29 Update kernel version
- Edit Date: 2026-05-27 Update kernel version
- Edit Date: 2026-05-22 Update kernel version
- Edit Date: 2026-05-21 Update kernel version
- Edit Date: 2026-05-20 Update kernel version
- Edit Date: 2026-05-17 Update kernel version
- Edit Date: 2026-05-16 Update kernel version
- Edit Date: 2026-05-12 Update tool version
- Edit Date: 2026-04-09 First Edit
- mdivide -l en -i ./docs/README.txt -o README-en.md
@end
@common
# Survival Painter (One Liner Drawing Tool)

![GitHub release (latest by date)](https://img.shields.io/github/v/release/mkatase/spc)
![Rust](https://img.shields.io/badge/language-Rust-orange.svg)
![License](https://img.shields.io/github/license/mkatase/spc)

@end
#-----------------------------------------------------------------------
@en
## Overview
A lightweight, text-based drawing tool for empirical shape rendering using an intuitive coordinate system.

## About
Survival Painter (SPC) is designed to render shapes like circles and rectangles using minimal code and concise commands.
It is a drawing tool for developers who prefer staying in their text editor to construct quick diagrams or pixel-perfect logic without launching heavy GUI applications.

## Environment
@end
@jp
## 概要
テキストベースの直感的な座標系を用いて、図形を「実証的」に描画する軽量ツール

## About
Survival Painter (SPC) は、円や矩形といった図形を、限りなく少ない記述量と簡潔な命令のみで描画できるように設計されています。
GUIツールを立ち上げるまでもない「ちょっとした図案」を、テキストエディタだけで構築するための、エンジニア向けのドローイングツールです。

## 環境
@end
@common
- cargo 1.101.0 on Fedora 45 (7.3.11-300)

@end
#-----------------------------------------------------------------------
@en
## Build and Install

@end
@jp
## 構築とインストール

@end
@common
```bash
$ cargo install --git https://github.com/mkatase/spc.git
```

@end
#-----------------------------------------------------------------------
@en
## Features
- Origin is at bottom-left
- Concise and minimal syntax

## Careful Points
- Drawing procedure operations are processed sequentially from the top to the bottom of the file (Sequential Overwriting).

@end
@jp
## 特徴
− 原点は左下
- 簡潔で少ない記述量

## 注意すべき点
- 描画は、ファイルの上から下へ順に処理(上書き)されます。

@end
#-----------------------------------------------------------------------
@en
## Output Format
@end
@jp
## 出力形式
@end
@common
- png
- webp
- svg

@end
#-----------------------------------------------------------------------
@en
## Fonts (for TE)
@end
@jp
## 使用フォント(TE用)
@end
@common
- Noto Sans (by Google)

@end
#-----------------------------------------------------------------------
@en
## Execution Mode
| Mode  | Description                        |
|:------|:-----------------------------------| 
| check | Syntax check of input data         |
| view  | Instant preview display            |
| run   | Output image files (webp/png)      |
| image | Low-load output (Some limitations) |
| svg   | Vector output (SVG only)           |

@end
@jp
## 実行モード
| モード| 説明                            |
|:------|:--------------------------------|
| check | データの構文チェック            |
| view  | 画像のプレビュー表示            |
| run   | 画像の出力(webp/png)            |
| image | 画像の出力(低負荷/一部制限あり) |
| svg   | SVGファイルの出力               |

@end
#-----------------------------------------------------------------------
@en
## Examples
The following examples is excerpted from [Example List](./docs/book-en/Examples.md).

1. [Minimal Drawing (Circle)](#usage1)
2. [Easy to see (Circle)](#usage2)
3. [Overlay](#usage3)

@end
@jp
## 例題
以下の例は、[例題一覧](./docs/book-jp/Examples.md)から抜粋されたものです。

1. [少ない記述量（円）](#usage1)
2. [見易く（円）](#usage2)
3. [上書き](#usage3)

@end
#-------------------------------------------------------------------
@en
### <a id="usage1"></a>Minimal Drawing (Circle)
@end
@jp
### <a id="usage1"></a>少ない記述量（円）
@end
@common
```bash
$ cat data/minimal_circle.dat 
CI,200,200,40
```
![Minimal Circle](./output/minimal_circle.webp)
** It's hard to see... **
@end
#-------------------------------------------------------------------
@en
### <a id="usage2"></a>Easy to see
@end
@jp
### <a id="usage2"></a>見易く（円）
@end
@common
```bash
$ cat data/easy2see.dat 
CI,200,200,40,white,2.0
```
![Easy to see](./output/easy2see.webp)
@end
#-------------------------------------------------------------------
@en
### <a id="usage3"></a>Single File Check
@end
@jp
### <a id="usage3"></a>シングルファイル・チェック
@end
@common
```bash
$ cat data/overlay.dat 
...
#
RE,20,20,40,40,red,1.0,red
RE,10,10,60,60,blue,1.0,blue
# move x-axis
RE,80,10,60,60,blue,1.0,blue
RE,90,20,40,40,red,1.0,red
```
![Overlay](./output/overlay.webp)
@end
@en
- Left picture is overlaied with blue rectangle.
- Right picture is overlaied with red rectangle.
@end
@jp
- 左の図は、青い四角が上書きされています
- 右の図は、赤い四角が上書きされています
@end
#-------------------------------------------------------------------
@en
## Make Book
@end
@jp
## ブック作成
@end
@common
```bash
$ cd docs
$ mdivide -l en -f ./filelist.txt -d book-en
$ mdivide -l en -i ./orig/book.toml -o ./book-en/book.toml
$ mdivide -l jp -f ./filelist.txt -d book-jp
$ mdivide -l jp -i ./orig/book.toml -o ./book-jp/book.toml
```
@end
#-------------------------------------------------------------------
@en
## Appendix
- This file is generated by mdivide. Original is [Here](./docs/README.txt).
@end
@jp
## 備考
- 本ファイルは、mdivideにて生成。元ファイルは、[こちら](./docs/README.txt)。
@end
#-------------------------------------------------------------------
@common
## ChangeLog
- ChageLog is [Here](./CHANGELOG.md)
## License
- License is [MIT](./LICENSE)
## 🎧 B.G.M.
@end
@en
- [Hohoemi Gaeshi(1978)/CANDIES](https://www.youtube.com/watch?v=_xpctqiEH7g)
@end
@jp
- [微笑みがえし(1978)/キャンディーズ](https://www.youtube.com/watch?v=_xpctqiEH7g)
@end
