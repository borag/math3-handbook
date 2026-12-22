---
title: "Üç eğri"
source: content/G6-riemann-surfaces/08-algebraic-curves/01-acrv-examples.md
source_hash: "ea5dcabc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu cilt üç kompakt yüzeyle tekrar tekrar karşılaştı: bir simit, $y^2 = x^5 - 1$ yüzeyi ve Klein kuartiği. Bunların her biri polinomlarla verilen bir eğridir. Bunlar hakkında bilinenleri topluyor ve ne kadar özel olduklarını soruyoruz.

::: example ex:acrv-torus (Bir kübik olarak simit)
$X = \mathbb{C}/\Lambda$ olsun. @prop:divl-torus-cubic gereğince $(\wp : \wp' : 1)$ dönüşümü $X$'i, görüntüsü $Y^2 Z = 4 X^3 - g_2 X Z^2 - g_3 Z^3$ olacak biçimde $\mathbb{P}^2$'ye gömer. @thm:ell-rational-in-wp gereğince $X$ üzerindeki her meromorf fonksiyon $\wp$ ve $\wp'$'nün rasyonel bir ifadesidir. Denklemin kendisi bir sayımdan gelir. Yedi
$$ 1, \ \wp, \ \wp', \ \wp^2, \ \wp \wp', \ \wp^3, \ \wp'^2 $$ {#eq:acrv-seven}
fonksiyonunun $0$'da mertebesi en çok $6$ olan kutupları vardır ve başka kutupları yoktur. Bunlar, @prop:divl-torus-spaces gereğince boyutu $6$ olan $L(6 [0])$'dadır. Demek ki bir doğrusal bağıntıyı sağlarlar ve bu bağıntı kübik denklemdir.
:::

::: example ex:acrv-genus-two (Cinsi 2 olan bir yüzey)
$X$, $u = 1/x$ ve $v = y/x^3$ olmak üzere, @eq:rsurf-second-chart içindeki ikinci $v^2 = u - u^6$ haritasıyla, $y^2 = x^5 - 1$'in kompakt yüzeyi olsun. $\infty$'da $x$ ve $y$ fonksiyonlarının, mertebeleri $2$ ve $5$ olan kutupları vardır. On
$$ 1, \ x, \ x^2, \ y, \ x^3, \ xy, \ x^4, \ x^2 y, \ x^5, \ y^2 $$ {#eq:acrv-ten}
fonksiyonu, @prop:divl-hyperelliptic-basis gereğince boyutu $9$ olan $L(10 \infty)$'dadır. Yine bir doğrusal bağıntı vardır: $y^2 - x^5 + 1 = 0$. Eğrinin $\mathbb{P}^2$'deki projektif kapanışı, sonsuzdaki noktasında tekildir. Ama $(1 : x : x^2 : y)$, $X$'i $\mathbb{P}^3$'e gömer (@ex:divl-genus-two-map).
:::

::: example ex:acrv-klein (Klein kuartiği)
$\mathbb{P}^2$'deki $x^3 y + y^3 z + z^3 x = 0$ eğrisi pürüzsüzdür (@prop:rsurf-fermat-klein-smooth), bağlantılıdır ve cinsi $3$'tür (@prop:brc-plane-curve-genus). Burada yüzey baştan bir projektif eğri olarak verilmiştir. $z = 1$ ile $y^3 + x^3 y + x = 0$ denkleminin $y$'ye göre derecesi $3$'tür, dolayısıyla $x$ fonksiyonunun derecesi $3$'tür.
:::

Üç durumda da fonksiyonlarla ya da bir denklemle başladık. Soyut bir kompakt $X$ Riemann yüzeyinin yalnızca haritaları vardır. Bu bölüm, onun yine de bir $\mathbb{P}^n$'de bir eğri, yani polinomların ortak sıfırlarının kümesi olduğunu ispatlar. İlk araç Kısım 8.2'nin cebiridir: $X$ üzerindeki herhangi iki meromorf fonksiyon bir polinom denklemini sağlar.

::: check chk:acrv-examples
1. @eq:acrv-seven içindeki her fonksiyonun kutup mertebesini bulun ve $0, 2, 3, 4, 5, 6$ mertebelerinin hepsinin ortaya çıktığını kontrol edin.
2. @eq:acrv-ten içindeki hangi iki fonksiyonun kutup mertebesi aynıdır?
3. $z = 1$ ile Klein kuartiği için $y$ fonksiyonunun derecesini bulun.
:::
