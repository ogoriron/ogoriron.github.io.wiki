## GitHub Pages Q&A

Settings > Pages
- Source : Deploy from a branch
- Branch : main（や master など）に変更し、フォルダ root にし Save
- 何かファイルを編集すると公開

### FAQ

Gemini系
~~~
Matplotlibで描画してみて
~~~

~~~
Matplotlibで色を見せて
~~~

GPT系
~~~
SVGで描画してみて
~~~

汎用
~~~
Markdownの表にして。
- 比率は最初の列に持ってきて。数字の末尾の%は残して。比率の列の文字は右揃え。
- 行の順序:
  - 年度であれば: 降順に並び替え。
  - 男女であれば: 男が先、女が末尾。中間に「割り勘」「交互」「ある方が」
~~~

### jekyll

- [Posts - jelyll](https://jekyllrb-ja.github.io/docs/posts/)

### グラフ描画

#### Chart.js

Markdownの表を読み込んでチャートにしてくれるが、Javascriptのプログラムコードが必須なので少し読めないと使えない。

#### Mermaid.js

簡単ではあるが、Chart.jsより綺麗ではない