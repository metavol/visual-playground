# Visual Playground

ブラウザで動く、ちょっと気持ちいいビジュアル実験の詰め合わせ。すべて単一HTMLファイルで動作します。

**▶ ライブデモ:** https://metavol.github.io/visual-playground/

## 収録作品

| 作品 | 説明 |
|---|---|
| [Boids](boids.html) | 数百匹の粒子が整列・結合・分離の3ルールで群れを作って泳ぐ。虹色の尾、花火、色の伝染 |
| [Rube Goldberg](rube-goldberg.html) | ボール、箱、坂、ドミノ、風車を配置して連鎖反応を組み立てる。Matter.js物理エンジン |
| [Fractal Tree](fractal-tree.html) | フラクタル再帰で生えた樹が風に揺れ、季節と時刻が移ろう。春桜→夏緑→秋紅葉→冬雪 |
| [Reaction-Diffusion](reaction-diffusion.html) | Gray-Scottモデルで化学物質が拡散・反応し、ゼブラや豹柄が自然に育つ。WebGL2で高速 |
| [Game of Life](life-game.html) | 古典のコンウェイのライフゲーム。有名パターン多数内蔵、グライダー銃も搭載 |

## 使い方

[index.html](index.html) を開けばハブページから各作品に飛べます。

ローカルで動かすなら、リポジトリをクローンして `index.html` をブラウザで開くだけ：

```
git clone https://github.com/metavol/visual-playground.git
cd visual-playground
# index.html をブラウザで開く
```

## 技術

- Boids / Fractal Tree / Life: 素のCanvas 2D
- Rube Goldberg: [Matter.js](https://brm.io/matter-js/)
- Reaction-Diffusion: WebGL2フラグメントシェーダ（GPU計算）

外部依存はCDN経由のみ、ビルド不要です。
