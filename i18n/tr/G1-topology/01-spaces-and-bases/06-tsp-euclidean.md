---
title: "Bağlantı: $\\mathbb{R}^n$ uzayının açık kümeleri"
source: content/G1-topology/01-spaces-and-bases/06-tsp-euclidean.md
source_hash: "a4c1a49e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, bölümü N2'deki $\mathbb{R}^n$ açık kümelerine bağlar. Sonraki bölümler bu kısma dayanmaz.

## $\mathbb{R}^n$ uzayının açık kümeleri {#sec:tsp-link-n2 link=N2}

N2, bir $U \subseteq \mathbb{R}^n$ kümesinin her noktası $U$ içinde kalan bir yuvarın merkezi ise bu kümeye [[open-set|açık]] der (@def:open-set). @prop:top-unions-intersections gereğince bu kümelerin birleşimleri ve sonlu kesişimleri açıktır, $\emptyset$ ve $\mathbb{R}^n$ de açıktır. Böylece bu kümeler $\mathbb{R}^n$ üzerinde bir topoloji oluşturur. Bu topolojiye standart topoloji denir ve yuvarlar onun bir tabanıdır.

N2'nin öteki kavramları bu bölümle uyuşur. @def:closed-set ile verilen [[closed-set|kapalı kümeler]], açık kümelerin tümleyenleridir. @prop:top-interior-closure ile gösterildiği gibi, @def:interior ile verilen [[interior|iç]] bir kümenin içinde kalan açık kümelerin birleşimidir, @def:closure ile verilen [[closure|kapanış]] da kümeyi içeren kapalı kümelerin kesişimidir. Bu yüzden bu bölümün bir topolojik uzay hakkındaki bir teoremi, N2'deki anlamlarla $\mathbb{R}^n$ için de geçerlidir.

N2 maksimum normunun yuvarlarını da kullanır. Bunlar açık küplerdir. Bir noktayı merkez alan her Öklid yuvarı, aynı noktayı merkez alan bir küp içerir ve her küp bir yuvar içerir. @prop:tsp-finer-bases gereğince bu iki taban aynı topolojiyi üretir. $n = 2$ için küpler, açık aralıkların $(a, b) \times (c, d)$ çarpımlarıdır.

::: check chk:tsp-link-n2
1. $\{(x, y) : x > 0\}$ kümesi $\mathbb{R}^2$ uzayının standart topolojisinde açık mıdır? Bu kümenin içinde, $(1, 5)$ noktasını içeren bir taban kümesi bulun.
2. Yarıçapı $1$'den küçük olan yuvarlar da $\mathbb{R}^n$ uzayının standart topolojisinin bir tabanı mıdır?
:::
