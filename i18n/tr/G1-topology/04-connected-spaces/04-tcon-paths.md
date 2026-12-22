---
title: Yollar
source: content/G1-topology/04-connected-spaces/04-tcon-paths.md
source_hash: "e5d14367"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X$ topolojik uzayında bir yol, $\gamma \colon [0, 1] \to X$ biçiminde sürekli bir dönüşümdür. Yol, $\gamma(0)$ başlangıç noktasını $\gamma(1)$ bitiş noktasına bağlar. Bu, metrik uzay yerine bir topolojik uzayla @def:mcon-path-connected içindeki tanımdır.

::: definition def:tcon-path-connected (Yol bağlantılı uzay)
$X$ topolojik uzayının herhangi iki noktası $X$ içindeki bir yolla birleştiriliyorsa $X$ uzayına **yol bağlantılı** (path-connected) denir.
:::

::: lean def:tcon-path-connected
:::

$\mathbb{R}^n$ içindeki her dışbükey alt küme, doğru parçalarıyla yol bağlantılıdır. Açık kümeleri $\varnothing$, $\{ 1 \}$ ve $\{ 0, 1 \}$ olan $\{ 0, 1 \}$ Sierpiński uzayı yol bağlantılıdır. $\gamma(0) = 0$ ve $t > 0$ için $\gamma(t) = 1$ ile verilen $\gamma$ dönüşümü süreklidir, çünkü $\gamma^{-1}(\{ 1 \}) = (0, 1]$ kümesi $[0, 1]$ içinde açıktır.

::: definition def:tcon-path-component (Yol bileşeni)
$X$ bir topolojik uzay olsun. $x, y \in X$ için, $X$ içinde $x$ noktasını $y$ noktasına bağlayan bir yol varsa $x \simeq y$ yazın. Bu bağıntının her sınıfına $X$'in bir **yol bileşeni** (path component) denir.
:::

::: lean def:tcon-path-component
:::

Bu bağıntı bir denklik bağıntısıdır (@exr:tcon-path-relation). Sabit bir yol $x$ noktasını $x$ noktasına bağlar, $t \mapsto \gamma(1 - t)$ yolu $\gamma$ boyunca geri döner ve bir uç noktası ortak olan iki yol, yapıştırma lemmasıyla (@thm:tmap-pasting) birleşir.

::: theorem thm:tcon-paths (Yollar ve bağlantılılık)
1. Yol bağlantılı bir uzay bağlantılıdır.
2. $X$ uzayının her yol bileşeni, $X$ uzayının bir bileşeni içinde kalır.
3. Yol bağlantılı bir uzayın sürekli görüntüsü yol bağlantılıdır.
:::

::: proof
Madde 1 için $X$ yol bağlantılı ve boş olmayan bir uzay olsun ve $a \in X$ seçelim. Her $x \in X$ için $a$ noktasını $x$ noktasına bağlayan bir $\gamma_x$ yolu vardır. $[0, 1]$ bağlantılı olduğundan, @thm:tcon-image gereğince bu yolun görüntüsü bağlantılıdır. Bütün bu görüntüler $a$ noktasını içerir ve birleşimleri $X$ uzayıdır. Dolayısıyla @thm:tcon-union gereğince $X$ bağlantılıdır. Bir yol bileşeni yol bağlantılı olduğundan madde 2 buradan çıkar. Madde 3 için $\gamma$, $X$ içinde $x$ noktasını $y$ noktasına bağlıyorsa $f \circ \gamma$ yolu $f(x)$ noktasını $f(y)$ noktasına bağlar.
:::

::: lean thm:tcon-paths
:::

Madde 1'in karşıtı doğru değildir. @fig:tcon-opening içindeki topoloğun sinüs eğrisi bağlantılıdır ama yol bağlantılı değildir (@prop:mcon-sine-curve). Yol bileşenleri $G$ grafiği ve $J$ doğru parçasıdır; tek bileşeni ise bütün uzaydır. $G$ yol bileşeni kapalı değildir. Demek ki bileşenlerin aksine yol bileşenlerinin kapalı olması gerekmez.

Tarak uzayı, farklı bir ders veren ikinci bir örnektir. $B = [0, 1] \times \{ 0 \}$ taban olsun, $T_0 = \{ 0 \} \times [0, 1]$ ve $n \ge 1$ için $T_n = \{ 1/n \} \times [0, 1]$ de dişler olsun. Tarak uzayı $K = B \cup T_0 \cup \bigcup_{n \ge 1} T_n$ kümesidir.

::: proposition prop:tcon-comb (Tarak uzayı)
1. $K$ tarak uzayı yol bağlantılıdır.
2. $D = K \setminus (\{ 0 \} \times (0, 1))$ ile verilen delinmiş tarak uzayı bağlantılıdır ama yol bağlantılı değildir.
:::

::: proof
Madde 1 için $K$'nin her noktası bir dişin üzerindedir ve bu diş tabana kadar iner. Bu yüzden dişten aşağı inen, sonra taban boyunca giden bir yol o noktayı $(0, 0)$ noktasına bağlar. Madde 2 için $D = A \cup \{ (0, 1) \}$ ve $A = B \cup \bigcup_{n \ge 1} T_n$ olur. Bu, @exr:mcon-comb içindeki $C$ uzayıdır. O alıştırma $A$ uzayının yol bağlantılı olduğunu, $D$ uzayının bağlantılı olduğunu ve $D$ içinde $(0, 1)$ noktasını $A$ uzayının bir noktasına bağlayan hiçbir yol olmadığını gösterir.
:::

@fig:tcon-comb içindeki resim iki uzayı da gösterir. $D$ uzayının yol bileşenleri $\{ (0, 1) \}$ ve $A$ kümeleridir.

::: figure fig:tcon-comb {fig=g1-tcon-comb width=0.95}
(a) $K$ tarak uzayı: taban, $0$ noktasındaki $T_0$ dişi ve $1/n$ noktalarındaki $T_n$ dişleri. Bir yol dişten aşağı iner ve taban boyunca gider. (b) $D$ delinmiş tarak uzayı: $T_0$ dişinin iki ucu dışında kalan kısmı yoktur. Hiçbir yol $(0, 1)$ noktasından ayrılamaz.
:::

::: check chk:tcon-paths
1. $S^1$ çemberinin yol bağlantılı olduğunu gösterin.
2. Düzlemdeki iki eksenin birleşimi yol bağlantılı mıdır? $\{ (x, 0) : x > 0 \}$ ve $\{ (0, y) : y > 0 \}$ açık yarı doğrularının birleşimi yol bağlantılı mıdır?
3. İki ya da daha fazla noktası olan yol bağlantılı bir uzayın ayrık uzay olmadığını gösterin.
:::
