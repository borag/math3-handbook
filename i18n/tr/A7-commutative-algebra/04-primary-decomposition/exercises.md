---
title: "Alıştırmalar"
source: content/A7-commutative-algebra/04-primary-decomposition/exercises.md
source_hash: "ff12cb03"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pdec-integers {level=1}
$\mathbb{Z}$ içinde $(12)$'nin ve $k[x]$ içinde $(x^3 - x^2)$'nin bir minimal primer ayrışımını bulun. Her durumda radikalleri listeleyin ve hangilerinin gömülü olduğunu söyleyin.
:::

::: exercise exr:pdec-ass-z12 {level=1}
$\mathbb{Z}/12$'nin on iki sınıfının her birinin sıfırlayanını bulun ve $\operatorname{Ass} \mathbb{Z}/12 = \{(2), (3)\}$ olduğunu kontrol edin. Sonra her $n \ge 2$ için $\operatorname{Ass} \mathbb{Z}/n$'nin, $p$, $n$'nin bir asal çarpanı olmak üzere $(p)$'lerin kümesi olduğunu gösterin.
:::

::: exercise exr:pdec-not-power {level=1}
$(x^2, y)$'nin $k[x, y]$ içinde primer olduğunu ve bir asal idealin bir kuvveti olmadığını gösterin.
:::

::: exercise exr:pdec-maximal-radical {level=2}
@prop:pdec-maximal-radical önermesini ayrıntılı olarak ispatlayın.

1. Tam olarak bir asal ideali olan bir halkanın her elemanının tersinir ya da nilpotent olduğunu gösterin.
2. Önermeyi çıkarın ve bir $p$ asalı ve $n \ge 1$ için $(p^n, x)$'in $\mathbb{Z}[x]$ içinde $(p, x)$-primer olduğunu gösterin.
3. $(x^2)$'nin $k[x, y]$ içinde primer olduğunu, radikalinin ise maksimal olmadığını gösterin. Demek ki önermenin karşıtı geçersizdir.
:::

::: exercise exr:pdec-power-not-primary {level=2}
$A = k[x, y, z]/(xy - z^2)$ ile @prop:pdec-power-not-primary ispatının adımlarını tamamlayın.

1. $x^a y^b$ ve $x^a y^b z$ tek terimlilerinin sınıflarının, $A$'nın $k$ üzerinde bir tabanını oluşturduğunu gösterin. $A$'nın dereceli olduğunu ve $x \notin \mathfrak{p}^2$ olduğunu çıkarın.
2. $A/\mathfrak{p} \cong k[y]$ ve $A/(x) \cong k[y, z]/(z^2)$ olduğunu gösterin.
3. $k[y, z]/(z^2)$'nin her sıfır böleninin $(z)$ içinde olduğunu ve $(x)$'in $\mathfrak{p}$-primer olduğunu gösterin.
:::

::: exercise exr:pdec-staircase {level=2}
$A = k[x, y]$ içinde $I = (x^2, xy, y^3)$ olsun.

1. $I = (x^2, y) \cap (x, y^3)$ olduğunu ve $(x^2, y)$ ile $(x, y^3)$'ün indirgenemez idealler olduğunu gösterin.
2. $I = (x^2, y) \cap (x + y^2, y^3)$ olduğunu ve $(x + y^2, y^3)$'ün indirgenemez olduğunu gösterin.
3. $I$'nın primer ve indirgenemez ayrışımlarında biricik olan nedir?
:::

::: exercise exr:pdec-ass-axes {level=2}
$k[x, y]$ üzerinde modüller olarak $k[x, y]/(xy)$'nin ve $k[x, y]/(x^2, xy)$'nin $\operatorname{Ass}$'ını bulun. Her asal için, sıfırlayanı o asal olan bir sınıf verin. Her halkanın sıfır bölenlerini betimleyin.
:::

::: exercise exr:pdec-symbolic-square {level=2}
$A = k[x, y, z]/(xy - z^2)$ ve $\mathfrak{p} = (x, z)$ olsun. $x \in \mathfrak{p}^{(2)}$ ve $x \notin \mathfrak{p}^2$ olduğunu gösterin. $\mathfrak{p}^{(2)} = (x)$ olduğunu çıkarın. Ayrıca $z \notin \mathfrak{p}^{(2)}$ olduğunu gösterin.
:::

::: exercise exr:pdec-variables {level=2}
$1 \le r \le n$ olmak üzere $A = k[x_1, \dots, x_n]$ ve $\mathfrak{p} = (x_1, \dots, x_r)$ olsun. Her $m \ge 1$ için $\mathfrak{p}^m$'nin $\mathfrak{p}$-primer olduğunu gösterin ve $\mathfrak{p}^{(m)} = \mathfrak{p}^m$ olduğunu çıkarın. @lem:pdec-monomial-pieces lemmasının 1. maddesinin ispatını izleyin.
:::

::: exercise exr:pdec-first-uniqueness {level=3}
@thm:pdec-first-uniqueness ispatını ayrıntılı yazın.

1. $(I : x) = \bigcap_i (\mathfrak{q}_i : x)$ olduğunu ve ideallerin sonlu bir kesişiminin radikalinin radikallerin kesişimi olduğunu gösterin.
2. İdeallerin sonlu bir kesişimini içeren bir asalın bunlardan birini içerdiğini gösterin.
3. $k[x, y]$ içinde $(x) = (x) \cap (x, y)$ olduğunu ve $(x, y)$'nin hiçbir $((x) : a)$'nın radikali olmadığını gösterin. @def:pdec-minimal-decomposition tanımının hangi koşulu sağlanmaz?
:::

::: exercise exr:pdec-zero-divisors {level=3}
1. @thm:pdec-zero-divisors teoremini ispatlayın ve $A$ Noether halkası olduğunda $M \neq 0$ için $\operatorname{Ass} M$'nin boş olmadığını gösterin.
2. $A = k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ olsun. $A$'nın tam olarak bir asalı, $\mathfrak{m} = (x_1, x_2, \dots)$ olduğunu ve $A$'nın hiçbir elemanının sıfırlayanının $\mathfrak{m}$ olmadığını gösterin.
3. $\operatorname{Ass}_A A$'nın boş olduğunu ve 1. maddenin iki sonucunun da $M = A$ için geçersiz olduğunu çıkarın.
:::

::: exercise exr:pdec-second-uniqueness {level=3}
$I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$, radikalleri $\mathfrak{p}_i$ olan bir minimal primer ayrışım olsun. Bu radikallerin bir $\Sigma$ kümesine, $\mathfrak{p}_j \subseteq \mathfrak{p}_i$ ve $\mathfrak{p}_i \in \Sigma$ olması $\mathfrak{p}_j \in \Sigma$ olmasını gerektiriyorsa yalıtılmış deyin.

1. Asaldan kaçınma: asalların sonlu bir birleşiminin içindeki bir idealin bunlardan birinin içinde olduğunu gösterin.
2. $S = A \setminus \bigcup_{\mathfrak{p}_i \in \Sigma} \mathfrak{p}_i$ olsun. $S$'nin çarpımsal olduğunu ve ancak ve ancak $\mathfrak{p}_j \in \Sigma$ ise $\mathfrak{p}_j \cap S = \emptyset$ olduğunu gösterin.
3. $\bigcap_{\mathfrak{p}_i \in \Sigma} \mathfrak{q}_i = \{a \in A : sa \in I \text{, şu elemanlardan biri için: } s \in S\}$ olduğunu gösterin. @thm:pdec-second-uniqueness teoremini çıkarın ve $(x^2, xy)$ için yalıtılmış kümeleri bulun.
:::

::: exercise exr:pdec-monomial {level=3}
1. @prop:pdec-monomial önermesini ispatlayın ve $u$ ile $v$'nin ortak bir değişkeni olduğunda geçersiz olduğunu bir örnekle gösterin.
2. $k[x, y, z]$ içinde $(xy, xz, yz)$'yi elle ayrıştırın ve üç asalın kesişimini alarak @eq:pdec-three-lines eşitliğini kontrol edin.
3. Ayrışımın minimal olduğunu ve her asalının yalıtılmış olduğunu gösterin.
:::

::: exercise exr:pdec-monomial-witness {level=3}
$I$, $A = k[x_1, \dots, x_n]$'nin tek terimli bir ideali ve $L$, minimal üreteçlerinin en küçük ortak katı olsun.

1. $A/I$'nın her ilişkili asalının, bir $m$ tek terimlisi için $(I : m)$ biçiminde olduğunu gösterin. @eq:pdec-split eşitliğini, @lem:pdec-monomial-pieces lemmasını ve @prop:pdec-ass-decomposition ispatını kullanın.
2. $m$'nin, $L$'yi bölecek biçimde seçilebileceğini gösterin. $(I : m)$'yi $(I : m')$ ile karşılaştırın; burada $m'$, $m$'nin her üssünü $L$'nin üssüyle sınırlar.
3. $\operatorname{Ass}(A/I)$'nın, $L$'yi bölen sonlu sayıdaki $m$ tek terimlisi için $(I : m)$'ler arasındaki asalların kümesi olduğunu çıkarın.
:::

::: exercise exr:pdec-lasker {level=4 source=lasker1905}
Lasker, katsayıları karmaşık sayılar ya da tam sayılar olan bir polinom halkasının her idealinin primer ideallerin sonlu bir kesişimi olduğunu ispatladı. Aynısı her cisim üzerinde geçerlidir.

1. Bunu A4, Bölüm 11'deki Hilbert taban teoreminden ve A4, @thm:noeth-lasker-noether teoreminden türetin.
2. Daha eski bir tanım, bir $\mathfrak{q} \neq A$ idealine, bütün $J$ ve $K$ idealleri için $JK \subseteq \mathfrak{q}$ ve $J \not\subseteq \mathfrak{q}$ olması $K \subseteq \operatorname{rad}(\mathfrak{q})$ olmasını gerektiriyorsa primer der. Bunun A4, @def:noeth-primary ile uyuştuğunu gösterin.
3. $\mathbb{Z}[x]$ içinde $(4, 2x) = (2) \cap (4, x)$'in bir minimal primer ayrışım olduğunu gösterin ve gömülü asalını bulun.
:::

::: exercise exr:pdec-macaulay {level=4 source=macaulay1916}
Macaulay, bir ideale, primer bileşenlerinin hepsinin boyutu aynı olduğunda karışmamış dedi. Özel olarak karışmamış bir idealin gömülü asalı yoktur.

1. $k[x, y]$ içinde $(x^2, xy)$'nin gömülü bir asalı olduğunu, dolayısıyla karışmamış olmadığını gösterin.
2. $f \in k[x_1, \dots, x_n]$ ne $0$ ne de tersinir olsun ve farklı indirgenemez çarpanlara ayrılışı $f = c f_1^{e_1} \cdots f_r^{e_r}$ olsun. $(f) = (f_1^{e_1}) \cap \dots \cap (f_r^{e_r})$'nin, gömülü asalı olmayan bir minimal primer ayrışım olduğunu gösterin.
3. $k[x, y, z]$ içinde $(xy, xz) = (x) \cap (y, z)$ olduğunu gösterin. Bunun gömülü asalı yoktur. Neden Macaulay'nin anlamında karışmamış değildir?
:::

::: exercise exr:pdec-compute {level=2 compute=true}
@alg:pdec-monomial ve @alg:pdec-associated algoritmalarını $k[x, y, z]$ içinde $I = (x^3, x^2 y, x y^2 z, z^2)$ üzerinde çalıştırın. $I = (x, z)^2 \cap (x^3, x^2 y, y^2, z^2)$ olduğunu ve $(x, y, z)$ gömülü olmak üzere $\operatorname{Ass}(A/I) = \{(x, z), (x, y, z)\}$ olduğunu kontrol edin. $(I : m) = (x, y, z)$ olan bir $m$ tek terimlisi bulun.
:::

::: exercise exr:pdec-lean {level=2 lean=true}
Mathlib'de primer bir ideal `Ideal.IsPrimary`'dir. Radikalinin asal olduğunu ispatlayın.

```lean
import Mathlib

example (R : Type*) [CommRing R] {I : Ideal R} (hI : I.IsPrimary) :
    I.radical.IsPrime := by
  sorry
```
:::

::: lean exr:pdec-lean
:::
