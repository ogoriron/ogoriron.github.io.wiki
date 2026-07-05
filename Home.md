## GitHub Pages Q&A

Settings > Pages
- Source : Deploy from a branch
- Branch : main（や master など）に変更し、フォルダ root にし Save
- 何かファイルを編集すると公開

gzip 圧縮: 自動で行われている

### FAQ

Google AIモード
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
  - 年度であれば: 昇順に並び替え。
  - 男女であれば: 男が先、女が末尾。中間に「割り勘」「交互」「ある方が」
~~~

~~~
{{ "now"|date:"%Y"|minus: 2016 | plus: 35 }}
~~~

~~~
// すべてのグラフのインスタンスを破棄
if (typeof Chart !== 'undefined')
  Object.keys(Chart.instances).forEach(id => Chart.instances[id].destroy());

// 元のHTMLテーブルをすべて再表示
document.querySelectorAll(".chart-MF, .chart-cost, .chart-vstacked").forEach(div => {
  div.style.display = '';
  const next = div.nextElementSibling;
  if (next && next.querySelector('canvas'))
    next.remove();
});
~~~

~~~
最初: とりあえずコードを張るから記憶。返答不要。
方針: コメント行を勝手に消さない。本番コードを改定した部分にコメントを書く。
以降: 質問時などに、長大な本番コードを指示するまで出さない。連発するとブラウザが重くなる。まずは返答に努めて。
~~~

~~~
GitHub Pagesで使えるジキル用のプラグインを列挙して。ホワイトリストのものを先に。次にホワイトリストでない有用なもの。
- minimaなのでフィード系の紹介は不要
列挙用の番号: プラグイン名（太字）: 説明。
~~~

<!--ES6 2015年以降のモダンブラウザ (ES5 IE11 2022年にサポート終了/)-->

### jekyll

- [Posts - jelyll](https://jekyllrb-ja.github.io/docs/posts/)

#### プラグイン

~~~
plugins:
  - jekyll-seo-tag
~~~

共通するファイルで宣言が必要。

~~~
{% seo %}
~~~


~~~
plugins:
  - jekyll-sitemap
~~~

sitemap.xml を作り robots.txt もある。

#### テーマ

- minima: https://github.com/jekyll/minima/releases
    2023-02-20: [401a0a9](https://github.com/jekyll/minima/commit/401a0a9fd77f99937cfba582abac8f9a75cc420e) : default.html から base.html に改名
  - 2020-09-06: version 2.5.2
    - 02-17 : [8b8177e](https://github.com/jekyll/minima/commit/8b8177e5c8fe52d756f533ad23c1bf4db98e905c): favicons.html から custom-head.html に改名
    - 01-16 : [88ef462](https://github.com/jekyll/minima/commits/88ef462a3725500e6e5bdb27abb258c8c8b1670f/_includes/favicons.html): favicons.html 追加
  - 2019-08-16: version 2.5.1

defalut.html (2023: base.hmtl)
  - head.html
  - &lt;body>
    - header.html : [2.51](https://github.com/jekyll/minima/blob/70aaede1c076e1ce847083a54585031e103f9dc7/_includes/head.html) - [現行](https://github.com/jekyll/minima/blob/master/_includes/head.html)
    - content
    - footer.html
    - (2025) sub-footer.html

### グラフ描画

#### Chart.js

Markdownの表を読み込んでチャートにしてくれるが、Javascriptのプログラムコードが必須なので少し読めないと使えない。

#### Mermaid.js

簡単ではあるが、Chart.jsより綺麗ではない

## Object for Excel

PowerShell
```
Write-Host "=== Object for Excel ==="
$targets = @(
    @("Excel", "Excel.Application"), # Need Excel
    @("ADO (Connection)", "ADODB.Connection"), # Windows 2000 later
    @("MSXML (XML解析)", "MSXML2.DOMDocument.6.0") # Windows 7 later
)
foreach ($item in $targets) {
    $name, $progId = $item[0], $item[1]
    
    if ([Type]::GetTypeFromProgID($progId)) { Write-Host "[ Installed ] $name" }
    else { Write-Host "[ Not Found ] $name" }
}
```
