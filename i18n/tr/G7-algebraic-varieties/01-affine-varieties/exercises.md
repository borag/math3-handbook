---
title: "Alıştırmalar"
source: content/G7-algebraic-varieties/01-affine-varieties/exercises.md
source_hash: "9b6cdfeb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Alıştırma başka bir şey söylemedikçe $k$ cismi, karakteristiği ne olursa olsun, cebirsel kapalıdır.

::: exercise exr:avar-plane-line {level=1}
$V(xy, xz) \subseteq \mathbb{A}^3$'ün bileşenlerini, bunların ideallerini ve iki bileşenin üzerinde olan noktaları bulun. $(xy, xz)$ idealinin, bileşenlerin ideallerinin kesişimi olduğunu gösterin.
:::

::: exercise exr:avar-two-points {level=1}
$X = \{(0, 0), (1, 1)\} \subseteq \mathbb{A}^2$ olsun. $I(X) = (x - y, x^2 - x)$ olduğunu gösterin ve $k[X]$'e izomorf olan tanıdık bir halka bulun.
:::

::: exercise exr:avar-integers-closure {level=1}
$k = \mathbb{C}$ olsun. Şu kümelerin kapanışlarını bulun: $\mathbb{A}^1$'de $\mathbb{Z}$, $\mathbb{A}^2$'de $\{(n, n^2) : n \in \mathbb{Z}\}$ ve $\mathbb{A}^2$'de $\{(n, 2^n) : n \in \mathbb{N}\}$.
:::

::: exercise exr:avar-pullback-sum {level=1}
$\varphi : \mathbb{A}^1 \to \mathbb{A}^2$, $t \mapsto (t^2, t^3)$ dönüşümü olsun.

1. $\varphi^*(x + y)$ ve $\varphi^*(xy - x)$'i hesaplayın.
2. $x + y = 0$ doğrusunun $y^2 = x^3$ sivri noktalı kübiğini kestiği noktaları bulmak için 1. maddeyi kullanın.
3. $\varphi^*g = t^7$ olan bir $g$ polinomu bulun.
:::

::: exercise exr:avar-square-irreducible {level=2}
$K$ herhangi bir cisim ve $g \in K[x]$ olsun.

1. $y^2 - g(x)$'in $K[x, y]$'de ancak ve ancak $g$, $K[x]$'teki bir polinomun karesi değilse indirgenemez olduğunu gösterin.
2. $y^2 - x^3 - x^2$, $y^2 - x^3$ ve $y^2 - x^3 + x^2$'nin her cisim üzerinde indirgenemez olduğunu çıkarın.
3. $V(y^2 - (x^2 - 1)^2) \subseteq \mathbb{A}^2$'nin bileşenlerini bulun. Karakteristik $2$'yi ayrıca ele alın.
:::

::: exercise exr:avar-graph {level=2}
$\varphi : X \to Y$, afin varyetelerin bir polinom dönüşümü ve $\Gamma = \{(p, \varphi(p)) : p \in X\} \subseteq X \times Y$ onun grafiği olsun.

1. $\Gamma$'nın $X \times Y$'de kapalı ve $X$'e izomorf olduğunu gösterin.
2. $k$'nin karakteristiği $p > 0$ olsun ve $h : \mathbb{A}^1 \to \mathbb{A}^1$, $h(a)^p = a$ olan dönüşüm olsun. $h$'nin grafiğinin $\mathbb{A}^2$'de kapalı olduğunu ve $h$'nin bir polinom dönüşümü olmadığını gösterin.
:::

::: exercise exr:avar-pullback-onto {level=2}
@prop:avar-pullback-properties önermesinin 2. maddesini ispatlayın. Sonra $t \mapsto (t^2, t^3, t^4)$ ve $t \mapsto (t^2, t^3, t^4 + t)$ dönüşümlerinin, $\mathbb{A}^1$'den $\mathbb{A}^3$'ün kapalı alt varyeteleri üzerine izomorfizmalar olup olmadığına karar verin.
:::

::: exercise exr:avar-hyperbola-line {level=2}
$H = V(xy - 1) \subseteq \mathbb{A}^2$ olsun.

1. $k[H]$'nin bütün tersinir elemanlarını bulun.
2. Her $\mathbb{A}^1 \to H$ polinom dönüşümünün sabit olduğunu gösterin. $H$ ile $\mathbb{A}^1$'in izomorf olmadığını çıkarın.
3. $H$'den $H$'ye bütün izomorfizmaları bulun.
:::

::: exercise exr:avar-sl2 {level=2}
1. $xw - yz - 1$'in $k[x, y, z, w]$'de indirgenemez olduğunu gösterin. $\mathrm{SL}_2(k)$'nin $\mathbb{A}^4$'te indirgenemez bir hiperyüzey olduğunu çıkarın ve idealini bulun.
2. $\mathrm{SL}_n(k)$'nin her $n \geq 1$ için indirgenemez olduğunu gösterin. (İpucu: tersinir bir matrisin birinci satırını determinanta bölün.)
:::

::: exercise exr:avar-diagonal {level=3}
$\mathbb{A}^2 = \mathbb{A}^1 \times \mathbb{A}^1$ üzerine, iki doğrudaki Zariski topolojilerinin çarpım topolojisini koyun.

1. $V(x - y)$ köşegeninin bu topolojide kapalı olmadığını gösterin.
2. Bu topolojinin kapalı kümelerinin, düzlemin kendisi ve düşey doğruların, yatay doğruların ve noktaların sonlu birleşimleri olduğunu gösterin.
3. Hangi $f \in k[x, y]$ polinomları için $V(f)$ bu topolojide kapalıdır?
:::

::: exercise exr:avar-product-ring {level=3}
1. @prop:avar-product-ring önermesindeki $\tau$ dönüşümünün birebir olduğunu gösterin. (İpucu: çekirdeğin bir elemanını, $g_1, \dots, g_r$, $k$ üzerinde doğrusal bağımsız olacak biçimde, $\sum_i f_i \otimes g_i$ olarak yazın.)
2. $I(X \times Y)$'nin $I(X)$ ve $I(Y)$ tarafından üretildiğini çıkarın.
3. $K = \mathbb{F}_p(s)$ ve $L = K[z]/(z^p - s)$ olsun. $L$'nin bir cisim olduğunu ve $L \otimes_K L$'nin $0$'dan farklı bir nilpotent elemanı olduğunu gösterin. Bu, 1. maddeyle neden çelişmez?
:::

::: exercise exr:avar-connected {level=3}
$X$ boş olmayan bir afin varyete olsun.

1. $X$'in ancak ve ancak $k[X]$'in idempotentleri yalnızca $0$ ve $1$ ise bağlantılı olduğunu gösterin.
2. $X$, ayrık $Y$ ve $Z$ kapalı alt kümelerinin birleşimi olduğunda $k[X] \cong k[Y] \times k[Z]$ olduğunu gösterin.
3. $X = V(xy, x^2 - x) \subseteq \mathbb{A}^2$ için $k[X]$'te $0$ ve $1$'den farklı bir idempotent bulun.
:::

::: exercise exr:avar-real-one-equation {level=3}
Bir $K$ cismi ve bir $S \subseteq K[x_1, \dots, x_n]$ kümesi için $V_K(S)$, $S$'nin $K^n$'deki ortak sıfırlarının kümesi olsun.

1. Her $S \subseteq \mathbb{R}[x_1, \dots, x_n]$ için, tek bir $f$ polinomuyla $V_{\mathbb{R}}(S) = V_{\mathbb{R}}(f)$ yazılabildiğini gösterin.
2. $K$, cebirsel kapalı olmayan bir cisim olsun. $K^2$'deki tek sıfırı $(0, 0)$ olan bir $h \in K[u, v]$ polinomu bulun. 1\. maddenin $\mathbb{R}$'nin yerinde $K$ için de geçerli olduğunu çıkarın.
3. $n \geq 2$ olduğunda 1. maddenin cebirsel kapalı hiçbir cisim için geçerli olmadığını gösterin.
:::

::: exercise exr:avar-space-curve {level=3}
1. $X$, $t \mapsto (t, t^2, t^3)$ dönüşümünün $\mathbb{A}^3$'teki görüntüsü olsun. $X$'in kapalı olduğunu ve $I(X) = (y - x^2, z - x^3)$ olduğunu gösterin.
2. $Y$, $t \mapsto (t^3, t^4, t^5)$ dönüşümünün görüntüsü olsun. $Y = V(xz - y^2, \, x^3 - yz, \, z^2 - x^2y)$ olduğunu gösterin.
3. $I(Y)$'nin iki eleman tarafından üretilemeyeceğini gösterin. (İpucu: $x$, $y$, $z$'ye $3$, $4$, $5$ ağırlıklarını verin. $I(Y)$'nin en küçük ağırlıklı elemanlarını bulun ve $\mathfrak{m} = (x, y, z)$ için $I(Y)$'yi $\mathfrak{m}I(Y)$ ile karşılaştırın.)
:::

::: exercise exr:avar-commuting {level=4 source=motzkintaussky1955}
$C_n \subseteq \mathbb{A}^{2n^2}$, $k$ üzerindeki $n \times n$ matrislerin $AB = BA$ olan $(A, B)$ çiftlerinin varyetesi olsun. $C_n$'nin indirgenemez olduğunu gösterin.

$v, Bv, \dots, B^{n-1}v$, $k^n$'nin bir tabanı olacak biçimde bir $v$ vektörü varsa bir $B$ matrisine devirli denir.

1. $B$ devirli ve $AB = BA$ olsun. $A$'nın $B$'nin bir polinomu olduğunu gösterin.
2. $B$'si devirli olan $(A, B) \in C_n$ çiftlerinin kümesinin kapanışının indirgenemez olduğunu gösterin.
3. Her $A$ matrisi için $AR = RA$ olan devirli bir $R$ matrisi olduğunu gösterin.
4. $(A, B) \in C_n$ olsun. $s \in k$ için $(A, (1 - s)B + sR)$ çiftlerine bakın ve ispatı bitirin.
:::

::: exercise exr:avar-ax {level=4 source=ax1969}
$X \subseteq \mathbb{A}^n$ bir afin varyete ve $\varphi : X \to X$ birebir bir polinom dönüşümü olsun. $\varphi$'nin örten olduğunu gösterin. (İpucu: sonlu bir kümeden kendisine bir dönüşümün bu özelliği vardır. $c \in X$ görüntüde değilse, bu olguyu ve birebirliği polinomlar arasında özdeşlikler olarak yazmak için Nullstellensatz'ı kullanın. Bir halka olarak sonlu üreteçli olan bir cisim, A7, @prop:nlst-z-residue gereğince sonludur.) Her örten $\mathbb{A}^1 \to \mathbb{A}^1$ polinom dönüşümü birebir midir?
:::

::: exercise exr:avar-node-points {level=2 compute=true}
1. $p \leq 31$ asalları için $y^2 = x^3 + x^2$'nin $\mathbb{F}_p$ üzerindeki noktalarını saymak üzere @alg:avar-points algoritmasını kullanın. Sayıları açıklayın.
2. $p = 7$ ve $p = 11$ için, her $c \neq 0$ için $y^2 = x^3 + cx^2$'nin $\mathbb{F}_p$ üzerindeki noktalarını sayın. Nokta sayısı için bir kural bulun ve onu $2$'den farklı her asal için ispatlayın.
:::

::: exercise exr:avar-lean {level=2 lean=true}
Mathlib'de `MvPolynomial.zeroLocus k J`, bir `J` idealinin $k^n$'deki sıfırlarının kümesidir; `X 0`, `X 1` ise `MvPolynomial (Fin 2) k`'nin değişkenleridir. $V(xy) = V(x) \cup V(y)$ olduğunu ispatlayın. `MvPolynomial.zeroLocus_span` lemması, üreteçlerle verilen bir idealin sıfırlarını betimler.

```lean
import Mathlib

open MvPolynomial

example (k : Type*) [Field k] :
    zeroLocus k (Ideal.span {(X 0 * X 1 : MvPolynomial (Fin 2) k)}) =
      zeroLocus k (Ideal.span {(X 0 : MvPolynomial (Fin 2) k)}) ∪
      zeroLocus k (Ideal.span {(X 1 : MvPolynomial (Fin 2) k)}) := by
  sorry
```
:::

## Konuşalım

- Bir eğrinin gerçek resminin neden noktalar gizleyebildiğini bir arkadaşınıza açıklayın.
- Tartışın: bir doğrunun boş olmayan iki açık alt kümesi her zaman kesişir. $\mathbb{R}^n$'den gelen hangi alışkanlıklar burada işe yaramaz?
- Ana fikri öğretin: bir fonksiyonlar halkası bir varyetenin biçimini nasıl bilebilir?
- Proje: parametreli bir düzlem eğrisi seçin. $\mathbb{F}_7$ üzerindeki noktalarını denklemden ve parametreden sayın ve her farkı açıklayın.
