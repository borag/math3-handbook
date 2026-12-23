---
title: "Alıştırmalar"
source: content/G7-algebraic-varieties/04-dimension-of-varieties/exercises.md
source_hash: "b75237a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitapta her zaman olduğu gibi, $k$ cebirsel kapalı bir cisimdir.

::: exercise exr:vdim-axes {level=1}
$X = V(xy, yz, zx) \subseteq \mathbb{A}^3$ olsun. $X$'in bileşenlerini ve boyutunu bulun. Sonra sıfır kümesi $X$ olan iki polinom bulun.
:::

::: exercise exr:vdim-sl {level=1}
$\mathbb{A}^{n^2}$'nin kapalı bir alt kümesi olarak $\mathrm{SL}_n(k)$ grubunun boyutunu bulun.
:::

::: exercise exr:vdim-conics {level=1}
$F \ne 0$ derecesi $2$ olan ve bir sabit çarpan farkıyla alınan bir form olmak üzere, $V(F) \subseteq \mathbb{P}^2$ konikleri bir $\mathbb{P}^5$ oluşturur. Verilen iki noktadan geçen koniklerin bu $\mathbb{P}^5$'in bir doğrusal alt uzayını oluşturduğunu gösterin ve bunun boyutunu bulun.
:::

::: exercise exr:vdim-cusp {level=1}
$C = V(y^2 - x^3) \subseteq \mathbb{A}^2$ olsun. $x$ ile ve $y$ ile verilen iki $C \to \mathbb{A}^1$ dönüşümünün sonlu morfizmalar olduğunu gösterin. Her karakteristikte, $0$ üzerindeki lifin kaç noktası, $1$ üzerindeki lifin kaç noktası vardır?
:::

::: exercise exr:vdim-proper-subset {level=2}
1. $X$ indirgenemez bir kuazi projektif varyete ve $Y \subsetneq X$ kapalı bir alt küme olsun. $\dim Y < \dim X$ olduğunu ispatlayın.
2. Bunun yanlış olduğu, indirgenebilir bir $X$ örneği verin.
:::

::: exercise exr:vdim-product {level=2}
@prop:vdim-product önermesindeki $\dim(X \times Y) = \dim X + \dim Y$ formülünü boş olmayan kuazi projektif $X$ ve $Y$ varyeteleri için ispatlayın.
:::

::: exercise exr:vdim-curve-finite {level=2}
$X$ indirgenemez bir projektif eğri ve $\varphi : X \to Y$, kuazi projektif bir varyeteye giden, sabit olmayan bir morfizma olsun. $\varphi$'nin sonlu bir morfizma olduğunu ve $\varphi(X)$'in $Y$ içinde indirgenemez kapalı bir eğri olduğunu ispatlayın.
:::

::: exercise exr:vdim-plane-to-line {level=2}
$n \ge 2$ olsun. Her $\mathbb{P}^n \to \mathbb{P}^1$ morfizmasının sabit olduğunu ispatlayın.
:::

::: exercise exr:vdim-two-surfaces {level=2}
1. $\mathbb{A}^4$ içinde yalnız bir ortak noktası olan iki indirgenemez yüzey bulun. @thm:vdim-intersection ile karşılaştırın.
2. $Q = V(xw - yz) \subseteq \mathbb{A}^4$ varyetesinin boyutu $3$'tür. $x = y = 0$ ve $z = w = 0$ düzlemlerini içerdiğini gösterin. $\mathbb{A}^4$'ün yerine $Q$ konursa @thm:vdim-intersection teoreminin 1. maddesinin yanlış olduğu sonucunu çıkarın.
:::

::: exercise exr:vdim-codimension-one {level=3}
$n \ge 1$ ve $X \subseteq \mathbb{P}^n$, saf boyutu $n - 1$ olan bir projektif varyete olsun. $X$'in bir hiperyüzey olduğunu ve $I(X)$ idealinin tek bir formla üretildiğini ispatlayın.
:::

::: exercise exr:vdim-semicontinuous {level=3}
@cor:vdim-semicontinuous sonucunu ispatlayın. *İpucu:* 1. madde için indirgenemez $X$'e ve baskın $\varphi$'ye indirgeyin ve $\dim X$ üzerinde tümevarım kullanın.
:::

::: exercise exr:vdim-nilpotent {level=3}
$N \subseteq \mathbb{A}^{n^2}$ nilpotent $n \times n$ matrislerin kümesi olsun. $N$'nin, boyutu $n^2 - n$ olan indirgenemez bir varyete olduğunu ispatlayın. *İpucu:* $N$ için $n$ denklem bulun. Sonra her nilpotent matrisin, $g$ tersinir ve $u$ kesin üst üçgensel olmak üzere $gug^{-1}$ biçiminde olduğunu kullanın.
:::

::: exercise exr:vdim-linear-subspace {level=3}
$X \subseteq \mathbb{P}^n$, boyutu $r$ olan, boş olmayan bir projektif varyete olsun.

1. $X$ ile kesişmeyen, boyutu $n - r - 1$ olan bir doğrusal alt uzay bulunduğunu, @thm:vdim-projection olmadan, hiperdüzlemlerle ispatlayın. (Boş kümenin boyutu $-1$'dir.)
2. Boyutu en az $n - r$ olan her doğrusal alt uzayın $X$ ile kesiştiğini ispatlayın.
3. $r + 1$ doğrusal formdan oluşan $(L_0, \dots, L_r)$ listelerini $\mathbb{A}^{(r + 1)(n + 1)}$'in noktaları olarak ele alın. $X$ içinde ortak sıfırı olmayan listelerin boş olmayan bir açık küme oluşturduğunu ispatlayın.
:::

::: exercise exr:vdim-two-quadrics {level=3}
$C \subseteq \mathbb{P}^3$ burulmuş kübiğinin iki kuadratik formun ortak sıfır kümesi olmadığını ispatlayın. *İpucu:* $C$ üzerinde sıfır olan bütün kuadratik formları bulun. Bunları, $c_i$'ler sabit olmak üzere, satırları $(c_1, c_2, c_3)$, $(x, y, z)$ ve $(y, z, w)$ olan $3 \times 3$ determinantlar olarak yazın.
:::

::: exercise exr:vdim-lang-weil {level=4 source=langweil1954}
$k$, $\mathbb{F}_q$'nun bir cebirsel kapanışı ve $X \subseteq \mathbb{A}^n$, katsayıları $\mathbb{F}_q$ içinde olan polinomların, boş olmayan ve boyutu $r$ olan bir sıfır kümesi olsun.

1. $\lvert X(\mathbb{F}_{q^m}) \rvert \le c\, q^{mr}$ eşitsizliğini bütün $m \ge 1$ için sağlayan bir $c$ sabitinin bulunduğunu ispatlayın.
2. $X$'in her bileşeninin, katsayıları $\mathbb{F}_q$ içinde olan polinomların sıfır kümesi olduğunu ve tam olarak $l$ bileşenin boyutunun $r$ olduğunu varsayın. Lang ve Weil'in @eq:vdim-lang-weil teoremini, ispatlamadan, kullanarak bir $c'$ sabiti için $\lvert R_m \rvert \le c'\, q^{m(r - 1/2)}$ olmak üzere $\lvert X(\mathbb{F}_{q^m}) \rvert = l\,q^{mr} + R_m$ olduğunu gösterin.
3. $q = 3$ ve $X = V(x^2 + y^2) \subseteq \mathbb{A}^2$ olsun. Her $m$ için $\lvert X(\mathbb{F}_{3^m}) \rvert$'yi bulun. $x^2 + y^2$, $\mathbb{F}_3$ üzerinde indirgenemez olduğu hâlde, @eq:vdim-lang-weil eşitsizliğinin hangi varsayımı sağlanmaz?
:::

::: exercise exr:vdim-n-hypersurfaces {level=4 source=eisenbudevans1973}
$n \ge 1$ olsun. Eisenbud ve Evans'ın teoremini projektif uzay için ispatlayın: boş olmayan her $X \subseteq \mathbb{P}^n$ projektif varyetesi $n$ formun ortak sıfır kümesidir. ($0$ formuna izin vardır.) Şu adımları kullanabilirsiniz.

1. $p = [0 : \dots : 0 : 1] \in X$ ve $\pi$, $p$'den izdüşüm olsun. Kapalı bir $B \subseteq \mathbb{P}^{n - 1}$ kümesi için $C_B = \{ p \} \cup \pi^{-1}(B)$ olsun. Şu iddiayı ispatlamanın yettiğini gösterin: *$I(X)$ içinde, $C_B$ içindeki ortak sıfırları $X \cap C_B$'nin noktaları olan $\dim B + 1$ form vardır.*
2. $B$ indirgenemez olsun. $I(X)$'in formlarını, katsayıları $I(B)$ modunda alınan, $x_n$ değişkenli polinomlar olarak ele alın. Kapalı bir $B' \subsetneq B$ kümesi için, $C_{B'}$'nün dışında bir tek $g \in I(X)$ formunun yettiğini gösterin.
3. Adım 2'yi indirgenebilir $B$'ye genişletin ve iddiayı $\dim B$ üzerinde tümevarımla ispatlayın.
:::

::: exercise exr:vdim-monomials {level=2 compute=true}
$n \ge 2$ için $P_n \subseteq \mathbb{A}^n$, $x_1x_2, x_2x_3, \dots, x_{n - 1}x_n$ tek terimlilerinin sıfır kümesi olsun.

1. $n = 2, \dots, 6$ için $\dim P_n$'yi @alg:vdim-monomial ile bulun ve $P_n$'nin $\mathbb{F}_2$, $\mathbb{F}_3$ ve $\mathbb{F}_5$ üzerindeki noktalarını, bütün noktaları listeleyerek sayın.
2. $N_n(q)$, $P_n$'nin $\mathbb{F}_q$ üzerindeki nokta sayısı olsun. $N_n(q)$ için bir indirgeme bağıntısı bulun ve ispatlayın. $n \le 6$ için $N_n(q)$'yu $q$'nun bir polinomu olarak hesaplayın ve derecesini ve başkatsayısını $P_n$ ile karşılaştırın.
:::

::: exercise exr:vdim-lean {level=2 lean=true}
Mathlib'de `topologicalKrullDim X`, bir `X` topolojik uzayının indirgenemez kapalı alt kümelerinin zincirlerinin uzunluklarının supremumudur. Bir alt uzayın boyutunun hiçbir zaman uzayınkinden büyük olmadığını ispatlayın. `Topology.IsInducing.topologicalKrullDim_le` lemması, topolojiyi indükleyen dönüşümleri ele alır.

```lean
import Mathlib.Topology.KrullDimension

example {X : Type*} [TopologicalSpace X] (Y : Set X) :
    topologicalKrullDim Y ≤ topologicalKrullDim X := by
  sorry
```
:::

## Konuşalım

- Bir arkadaşınıza, uzayda iki denklemin her biri tek başına bir yüzeyi betimlediği hâlde, ortak sıfırlarının neden bir düzlem içerebildiğini açıklayın.
- Grubunuzla tartışın: $(x, y) \mapsto (x, xy)$ dönüşümü bir doğruyu tek bir noktaya büzer. Yüzeyler arasında, bir lifi gereğinden büyük olan başka hangi dönüşümleri biliyorsunuz ve böyle noktalar hedefin neresinde bulunabilir?
- Ana fikri kendi sözlerinizle anlatın: bir matris kümesinin boyutunu, elemanları için bir denklem çözmeden nasıl bulabiliriz?
- Proje: seçtiğiniz üç denklem sisteminin $\mathbb{F}_2$, $\mathbb{F}_3$, $\mathbb{F}_5$ ve $\mathbb{F}_7$ üzerindeki sıfırlarını bir programla sayın. Sıfır sayısının logaritmasını $\log q$'ya karşı çizin, her eğimden bir boyut okuyun ve onu bir ispatla karşılaştırın.
