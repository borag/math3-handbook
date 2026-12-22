---
title: "Alıştırmalar"
source: content/A9-lie-algebras/03-nilpotent-solvable/exercises.md
source_hash: "7b45b5cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:nsol-derived-b3 {level=1}
$\mathfrak{b}_3$'ün türetilmiş serisinin her teriminin bir tabanını bulun. Boyutların, @ex:nsol-b3-derived örneğindeki gibi, $6, 3, 1, 0$ olduğunu kontrol edin. Hangi terimler değişmelidir?
:::

::: exercise exr:nsol-lower-central-n4 {level=1}
$\mathfrak{n}_4$'ün alt merkezî serisinin her teriminin bir tabanını bulun ve boyutların $6, 3, 1, 0$ olduğunu kontrol edin. Sonra $\mathfrak{n}_4$'ün türetilmiş serisini bulun ve karşılaştırın.
:::

::: exercise exr:nsol-b2 {level=1}
$L = \mathfrak{b}_2$ olsun, tabanı $E_{11}, E_{12}, E_{22}$ olsun.

1. $L$'nin türetilmiş serisini ve alt merkezî serisini bulun. $L$'nin çözülebilir olduğu ve nilpotent olmadığı sonucunu çıkarın.
2. $\operatorname{ad} E_{11}$'in bu tabandaki matrisini bulun. $E_{11}$ ad-nilpotent midir? Bunun @thm:nsol-engel ile nasıl uyuştuğunu açıklayın.
:::

::: exercise exr:nsol-ad-h {level=1}
$e, h, f$ tabanıyla $\mathfrak{sl}_2$'de $\operatorname{ad} e$, $\operatorname{ad} h$ ve $\operatorname{ad} f$'nin matrislerini yazın. $e$, $h$ ve $f$'den hangileri ad-nilpotenttir? @thm:nsol-engel teoremini kullanarak, $k$'nin karakteristiği $0$ iken $\mathfrak{sl}_2$'nin nilpotent olmadığını yeniden gösterin.
:::

::: exercise exr:nsol-solvable-closed {level=2}
Bu alıştırma, @prop:nsol-solvable-closed önermesinin nilpotent cebirler için benzeridir. $L$ bir Lie cebiri olsun.

1. Bir $K$ alt cebiri için $K^i \subseteq L^i$ olduğunu ve bir $\pi$ homomorfizması için $\pi(L^i) = \pi(L)^i$ olduğunu gösterin. Nilpotent bir cebirin alt cebirlerinin ve bölüm cebirlerinin nilpotent olduğu sonucunu çıkarın.
2. @prop:nsol-solvable-closed önermesinin 3. maddesinin nilpotent cebirler için geçerli olmadığını gösterin: $\mathfrak{b}_2$'de $J = kE_{12}$ ideali ve $\mathfrak{b}_2/J$ bölüm cebiri nilpotenttir.
3. $L = \mathfrak{b}_2$ olsun. $L$'nin, $J \subseteq Z(L)$ olan bütün $J$ ideallerini bulun. @prop:nsol-center önermesinin gerektirdiği gibi, bunların her biri için $L/J$'nin nilpotent olmadığını kontrol edin.
:::

::: exercise exr:nsol-center {level=2}
1. $n \ge 2$ için $Z(\mathfrak{n}_n) = kE_{1n}$ olduğunu gösterin.
2. $n \ge 2$ için $Z(\mathfrak{b}_n) = kI$ olduğunu gösterin.
3. @prop:nsol-center önermesinin 1. maddesinin karşıtının doğru olmadığını gösterin: $Z(L) \ne 0$ olan ve nilpotent olmayan bir $L$ Lie cebiri bulun.
4. $\mathfrak{n}_n$'nin alt merkezî serisinin sıfırdan farklı son teriminin $Z(\mathfrak{n}_n)$ olduğunu gösterin. Bunun, $\mathfrak{n}_3$ ile merkezî bir doğrunun toplamı olan $\mathfrak{n}_3 \oplus k$ için geçerli olmadığını gösterin.
:::

::: exercise exr:nsol-ad-of-nilpotent {level=2}
@lem:nsol-ad-of-nilpotent, $x$, $x^n = 0$ olan bir $n \times n$ matris iken $(\operatorname{ad} x)^{2n-1} = 0$ olduğunu gösterir. Bu alıştırma, $2n - 1$ üssünün küçültülemeyeceğini gösterir.

1. $\mathbb{Q}$ üzerinde $\mathfrak{gl}_3$'te $x = E_{12} + E_{23}$ olsun. $(\operatorname{ad} x)^4 E_{31} = 6E_{13}$ olduğunu gösterin. $(\operatorname{ad} x)^k = 0$ olan en küçük $k$'nin $5$ olduğu sonucunu çıkarın.
2. $x$, $(i, i+1)$ yerlerinde $1$, başka her yerde $0$ olan $n \times n$ matris olsun. $(\operatorname{ad} x)^{2n-2} E_{n1} = (-1)^{n-1} \binom{2n-2}{n-1} E_{1n}$ olduğunu gösterin.
:::

::: exercise exr:nsol-sl2-nilpotent-basis {level=2}
$k$'nin karakteristiği $0$ olsun. $1 \le i \le n - 1$ için $\mathfrak{sl}_n$'de $h_i = E_{ii} - E_{i+1,i+1}$ olsun.

1. $i \ne j$ olan $E_{ij}$ matrislerinin, $h_i + E_{i,i+1} - E_{i+1,i}$ matrisleriyle birlikte, $\mathfrak{sl}_n$'nin nilpotent matrislerden oluşan bir tabanını oluşturduğunu gösterin. $n = 2$ için bu, @ex:nsol-sl2-nilpotent-basis örneğindeki $e, f, h + e - f$ tabanıdır.
2. $n \ge 2$ için $\mathfrak{sl}_n$'nin nilpotent olmadığını gösterin ve onun ad-nilpotent olmayan bir elemanını bulun.
3. $\mathfrak{gl}_n$'nin nilpotent matrislerden oluşan hiçbir tabanı olmadığını gösterin.
:::

::: exercise exr:nsol-irreducible-one {level=2}
$k = \mathbb{C}$ ve $L = \mathfrak{b}_2$ olsun.

1. $V$, $L$ üzerinde $1$ boyutlu bir modül olsun. $E_{12}$'nin $V$ üzerinde $0$ olarak etki ettiğini gösterin. Her $(a, b)$ sayı çiftinin, $E_{11}$'in $a$ olarak ve $E_{22}$'nin $b$ olarak etki ettiği böyle bir modül verdiğini gösterin.
2. @cor:nsol-irreducible-one sonucunu kullanarak, sonlu boyutlu her indirgenemez modülün bunlardan biri olduğunu gösterin.
3. $\mathbb{C}^2$ doğal modülünün indirgenemez olmadığını ve $1$ boyutlu iki alt modülün direkt toplamı olmadığını gösterin.
:::

::: exercise exr:nsol-dim-three-series {level=2}
@prop:nsol-dim-three önermesinin listesindeki her cebir için türetilmiş serinin, alt merkezî serinin ve merkezin boyutlarını bulun. Cebirlerin hangileri çözülebilirdir, hangileri nilpotenttir?
:::

::: exercise exr:nsol-compute-series {level=2 compute=true}
@alg:nsol-derived-series ve @alg:nsol-lower-central algoritmalarının `DerivedSeries`, `LowerCentralSeries`, `Borel` ve `StrictUpper` Go fonksiyonlarını kullanın. $n = 3, 4, 5, 6$ için $\mathfrak{b}_n$'nin ve $\mathfrak{n}_n$'nin iki serisinin boyutlarını bulun. @fig:nsol-series-table içindeki tabloyu kontrol edin. Burada $L$'nin türetilmiş uzunluğu, $L^{(d)} = 0$ olan en küçük $d$'dir; alt merkezî uzunluğu ise $L^c = 0$ olan en küçük $c$'dir. Hangi $n$'ler için $\mathfrak{n}_n$'nin türetilmiş uzunluğu alt merkezî uzunluğundan küçüktür?
:::

::: exercise exr:nsol-lean {level=2 lean=true}
Mathlib'de `LieAlgebra.ad K L x`, $\operatorname{ad} x$ dönüşümüdür ve `LieRing.IsNilpotent L`, $L$'nin nilpotent olduğunu söyler. @thm:nsol-engel teoreminin zor yönünü bu biçimde `LieAlgebra.isNilpotent_iff_forall` ile ispatlayın.

```lean
import Mathlib

example (K L : Type*) [Field K] [LieRing L] [LieAlgebra K L] [FiniteDimensional K L]
    (h : ∀ x : L, IsNilpotent (LieAlgebra.ad K L x)) : LieRing.IsNilpotent L := by
  sorry
```
:::

::: exercise exr:nsol-engel-common {level=3}
Bu alıştırma, @thm:nsol-engel-common teoreminin, bir alt cebirler zinciriyle ikinci bir ispatını verir. $V \ne 0$ olmak üzere $L \subseteq \mathfrak{gl}(V)$ nilpotent dönüşümlerden oluşan bir Lie cebiri olsun ve $\dim L$ üzerinden tümevarım yapın.

1. $K$, $K \ne L$ olan bir alt cebir olsun. $y \notin K$ olan ve $[y, K] \subseteq K$ koşulunu sağlayan bir $y \in L$ bulunduğunu gösterin. İpucu: teoremi $K$'nin $\mathfrak{gl}(L/K)$'deki görüntüsüne uygulayın.
2. $\dim K_i = i$ olan ve her $K_i$'nin $K_{i+1}$'in bir ideali olduğu $0 = K_0 \subset K_1 \subset \dots \subset K_m = L$ alt cebirlerini kurun.
3. $W_i$, bütün $a \in K_i$ için $av = 0$ olan $v \in V$'lerin kümesi olsun. Her $i$ için $W_i \ne 0$ olduğunu gösterin.
:::

::: exercise exr:nsol-invariance {level=3}
$k$, karakteristiği $p > 0$ olan cebirsel kapalı bir cisim olsun ve $V$'nin boyutu $n < p$ olsun.

1. @lem:nsol-invariance lemmasının $\mathfrak{gl}(V)$'nin her $L$ alt cebiri için geçerli olduğunu gösterin.
2. $\mathfrak{gl}(V)$'nin her çözülebilir alt cebirinin, @thm:nsol-lie teoremindeki gibi, bir ortak özvektörü olduğunu gösterin.
3. @prop:nsol-char-p önermesini kullanarak, $n < p$ varsayımının yerine $n \le p$ konamayacağını gösterin.
:::

::: exercise exr:nsol-char-p {level=3}
$k$'nin karakteristiği $p > 0$ olsun ve $x$ ile $y$, $k^p$'nin @prop:nsol-char-p önermesindeki dönüşümleri olsun.

1. $p = 5$ için $\mathbb{F}_5$ üzerinde $x$'in bütün özvektörlerini ve $y$'nin bütün özvektörlerini bulun. Hiçbirinin ortak olmadığını kontrol edin.
2. $k^p$'nin, $x$ ve $y$'nin gerdiği $L$ üzerinde indirgenemez bir modül olduğunu gösterin. Demek ki @cor:nsol-irreducible-one sonucunun vardığı sonuç karakteristik $p$'de geçerli değildir.
3. Şimdi $[y, x] = x$ olmak üzere $x, y \in \mathfrak{gl}_n(\mathbb{C})$ olsun. $[y, x^j] = jx^j$ olduğunu ve bütün $j \ge 1$ için $\operatorname{tr}(x^j) = 0$ olduğunu gösterin. $x$'in nilpotent olduğunu çıkarın. Bu akıl yürütme, 2. maddedeki $x$ dönüşümü için neden geçerli değildir?
:::

::: exercise exr:nsol-no-abelian {level=3}
$L \ne 0$ sonlu boyutlu bir Lie cebiri olsun.

1. $L$'nin ancak ve ancak sıfırdan farklı hiçbir nilpotent ideali yoksa yarı basit olduğunu gösterin.
2. $\mathfrak{b}_2$'de $N = kE_{12} + kI$'nın nilpotent bir ideal olduğunu ve $\mathfrak{b}_2$'nin her nilpotent idealinin $N$'nin içinde olduğunu gösterin. $N$'yi $\operatorname{Rad} \mathfrak{b}_2$ ile karşılaştırın.
:::

::: exercise exr:nsol-weakly-closed {level=4 source=jacobson1962}
$V$, $k$ üzerinde sonlu boyutlu bir vektör uzayı olsun. $V$'nin doğrusal dönüşümlerinden oluşan bir $W$ kümesine, her $a, b \in W$ ikilisi için $ab + \gamma ba \in W$ olan bir $\gamma \in k$ bulunabiliyorsa zayıf kapalı denir. Dönüşümlerden oluşan bir $S$ kümesi için $S^*$, $r \ge 1$ ve her $s_i \in S$ olmak üzere $s_1 s_2 \cdots s_r$ çarpımlarının bütün toplamlarının kümesi olsun. Jacobson teoremini ispatlayın: $W$ zayıf kapalıysa ve $W$'nin her elemanı nilpotentse, bir $N$ için $(W^*)^N = 0$'dır. Yani $W^*$'ın $N$ elemanının her çarpımı $0$'dır. @thm:nsol-engel-common ve @thm:nsol-engel teoremlerini çıkarın.
:::

::: exercise exr:nsol-vector-fields {level=4 source=hawkins2000}
Doğru üzerinde bir polinom vektör alanı, $p \in \mathbb{C}[x]$ ve $\partial = d/dx$ olmak üzere, $p\,\partial$'dır. Parantez $[p\,\partial, q\,\partial] = (pq' - p'q)\,\partial$'dır.

1. Bu parantezin, vektör alanlarını sonsuz boyutlu bir Lie cebiri yaptığını gösterin.
2. $e = \partial$, $h = -2x\,\partial$ ve $f = -x^2\,\partial$'nın $\mathfrak{sl}_2$'nin bir kopyasını gerdiğini gösterin.
3. Lie'nin sonucunu ispatlayın: sonlu boyutlu her alt cebirin boyutu en çok $3$'tür. İpucu: bir alt cebirdeki $p$ polinomlarının derecelerine bakın.
:::
