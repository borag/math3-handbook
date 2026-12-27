---
title: "Alıştırmalar"
source: content/T5-local-fields/08-different-discriminant/exercises.md
source_hash: "4367ba56"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ldif-quartic-five {level=1}
$\mathbb{Q}_5(\sqrt[4]5)$'in $\mathbb{Q}_5$ üzerindeki diferentini ve diskriminantını bir kez bir türevden, bir kez de @thm:ldif-exponent teoreminden bulun. Aynısını $p \nmid n$ olmak üzere $\mathbb{Q}_p(\sqrt[n]p)$ için yapın.
:::

::: exercise exr:ldif-quadratic {level=1}
$m \neq 1$ karesiz bir tam sayı olsun. $\mathbb{Q}(\sqrt m)$'nin diskriminantını yerel parçalarından bulun ve T2'nin sonucuyla karşılaştırın.
:::

::: exercise exr:ldif-zeta-sixteen {level=1}
$L = \mathbb{Q}_2(\zeta_{16})$ için $d(L/\mathbb{Q}_2)$'yi iki yoldan hesaplayın: $x^8 + 1$ polinomundan ve Hilbert formülüyle.
:::

::: exercise exr:ldif-cbrt-twelve {level=1}
$\mathbb{Q}(\sqrt[3]{12})$'nin diskriminantını tamlamalarından bulun. $\mathbb{Z}[\sqrt[3]{12}]$'nin tam sayılar halkasındaki indeksi nedir?
:::

::: exercise exr:ldif-quadratic-eisenstein {level=2}
$x^2 + ax + b$, $\mathbb{Z}_2$ üzerinde bir Eisenstein polinomu olsun. Bir kökün cismi için $v_2(a) = 1$ ise $d = 2$ ve $v_2(a) \geq 2$ ise $d = 3$ olduğunu gösterin. $\mathbb{Q}_2$'nin dallanan altı kuadratik genişlemesinden hangileri birinci duruma aittir?
:::

::: exercise exr:ldif-trace {level=2}
$L/K$'nin kalan sınıfı cismi genişlemesi ayrılabilir olsun. $\operatorname{Tr}_{L/K}(\mathcal{O}_L) = \mathcal{O}_K$'nin ancak ve ancak $L/K$ uysal ise geçerli olduğunu gösterin.
:::

::: exercise exr:ldif-composite {level=2}
$E_1$ ve $E_2$, diskriminantları $d_1$ ve $d_2$'nin ortak asal çarpanı olmayan, $\mathbb{C}$ içindeki sayı cisimleri ve $E = E_1E_2$ olsun.

1. $\mathfrak{D}_{E/\mathbb{Q}} = \mathfrak{D}_{E_1/\mathbb{Q}}\,\mathfrak{D}_{E_2/\mathbb{Q}}\,\mathcal{O}_E$ olduğunu gösterin. İpucu: $E$'nin $p$'nin üstündeki bir $\mathfrak{P}$ asalının üssünü hesaplayın. $E_\mathfrak{P}$ tamlaması, $E_1$ ve $E_2$'nin tamlamalarının bileşik cismidir.
2. Buradan $\lvert d_E \rvert = \lvert d_1 \rvert^{[E : E_1]}\,\lvert d_2 \rvert^{[E : E_2]}$ olduğu sonucunu çıkarın.
3. $\mathbb{Q}(\zeta_{15})$'in diskriminantını bulun.
:::

::: exercise exr:ldif-fifth-roots {level=2}
$2 \leq m \leq 10$ için $\mathbb{Q}(\sqrt[5]m)$'nin diskriminantını hesaplayın. Bu cisimlerin hangileri eşittir?
:::

::: exercise exr:ldif-outside-two {level=2}
1. Hiçbir $E \neq \mathbb{Q}$ sayı cisminin neden bütün asallarda dallanmamış olamayacağını hatırlayın.
2. $2$'nin dışında dallanmayan bütün kuadratik cisimleri bulun.
3. $2$'nin dışında dallanmayan hiçbir kübik cisim olmadığını, bir cisimler listesi kullanmadan gösterin. @thm:ldif-exponent ve @eq:geon-lower kullanın.
:::

::: exercise exr:ldif-upper-cyclotomic {level=2}
$L = \mathbb{Q}_p(\zeta_{p^n})$ olsun. $v_{\mathbb{Q}_p}(\mathfrak{D}_{L/\mathbb{Q}_p})$'yi, @prop:lrmg-cyclotomic önermesindeki $G^v$ gruplarının mertebelerinden @eq:ldif-upper ile hesaplayın. Buradan şu sonucu çıkarın:
$$ d(L/\mathbb{Q}_p) = p^{n - 1}\bigl( n(p - 1) - 1 \bigr) . $$
:::

::: exercise exr:ldif-bound-reached {level=3}
1. $K$, $\mathbb{Q}_p$'nin sonlu bir genişlemesi ve $e \geq 1$ olsun. Derecesi $e$ olan ve $d(L/K) = e - 1 + v_L(e)$ olan, tam dallanan bir $L/K$ genişlemesi bulun.
2. $n$, $p$'nin bir kuvveti ise $S = \{p\}$ için @eq:ldif-finite içindeki sınıra ulaşıldığını gösterin.
3. Hangi $n$'ler için, derecesi $n$ olan ve $d(L/\mathbb{Q}_p) = n(1 + \lfloor \log_p n \rfloor) - 1$ olan, tam dallanan bir $L/\mathbb{Q}_p$ genişlemesi vardır?
:::

::: exercise exr:ldif-degree-p {level=3}
1. Hangi sayılar, derecesi $p$ olan tam dallanan bir genişlemenin $d(L/\mathbb{Q}_p)$ üssüdür? Her biri için bir polinom verin.
2. Bunların hangileri Galois genişlemelerine aittir?
:::

::: exercise exr:ldif-s3 {level=3}
$m > 1$ küpsüz olsun ve $E$, $x^3 - m$'nin $\mathbb{Q}$ üzerindeki parçalanma cismi olsun. Şunu gösterin:
$$ d_E = -3^a\prod_{q \mid m,\ q \neq 3} q^4 , \qquad a = \begin{cases} 11 & \text{eğer } 3 \mid m , \\ 3 & \text{eğer } m \equiv \pm1 \pmod 9 , \\ 7 & \text{öteki durumlarda.} \end{cases} $$
@ex:ldif-sextic örneğini kontrol edin.
:::

::: exercise exr:ldif-noether {level=3}
$L/K$, derecesi $e$ ve grubu $G$ olan, tam dallanan devirli bir genişleme olsun.

1. $L/K$ uysal olsun ve $K$, mertebesi $e$ olan bir birim kök içersin. $\sigma(y)$, $\sigma \in G$, eşlenikleri $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerinde bir tabanı olan bir $y \in \mathcal{O}_L$ bulun. İpucu: $\Pi^e \in K$ olan bir yerel üreteç kullanın ve kuvvetlerini toplayın.
2. Böyle bir $y$'nin var olduğunu varsayın. $L/K$'nin uysal olduğunu gösterin.
:::

::: exercise exr:ldif-index {level=3}
$L = K(x)$ olmak üzere $x \in \mathcal{O}_L$'nin minimal polinomu $g(X)$ olsun; $M$, $1, x, \dots, x^{n - 1}$'i $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerindeki bir tabanında ifade eden matris olmak üzere $j = v_K(\det M)$ olsun.

1. $v_K(\operatorname{disc}g) = v_K(\mathfrak{d}_{L/K}) + 2j$ olduğunu gösterin.
2. $\mathbb{Q}_2$ üzerinde $x^2 - 5$ ve $x^3 - 12$ polinomları için $j$'yi bulun.
:::

::: exercise exr:ldif-conductors {level=4 source=serre1979}
$L/K$, yerel cisimlerin, grubu değişmeli bir $G$ olan bir Galois genişlemesi ve $\hat G$, $\chi : G \to \mathbb{C}^\times$ homomorfizmalarının grubu olsun. $\chi \neq 1$ için $v(\chi)$, $\chi$'nin $G^v$ üzerinde aşikâr olmadığı en büyük $v$ sayısı ve $c(\chi) = v(\chi) + 1$ olsun. $c(1) = 0$ olsun.

1. $c(\chi)$'nin bir tam sayı olduğunu gösterin.
2. $L/K$ devirli, derecesi $p^2$ ve üst sıçramaları $v_1 < v_2$ olmak üzere tam dallanan bir genişleme olsun. $d(L/K)$'yi @eq:ldif-upper ile hesaplayın ve bunun $\sum_\chi c(\chi)$ olduğunu gösterin.
3. Bütün değişmeli $G$'ler için $v_K(\mathfrak{d}_{L/K}) = \sum_{\chi \in \hat G} c(\chi)$ olduğunu gösterin.
4. Bunu $\mathbb{Q}_3(\zeta_9)$ için kontrol edin.
:::

::: exercise exr:ldif-compute-cubic {level=2 compute=true}
$-1 \leq b \leq 1$, $-5 \leq c \leq 5$ ve $1 \leq d \leq 6$ olan $x^3 + bx^2 + cx + d$ polinomlarını alın. İndirgenemez olanları tutun ve her cismin diskriminantını @alg:ldif-discriminant ile hesaplayın. Kaç polinom için $\mathbb{Z}[x]/(h)$ tam sayılar halkasıdır? $\lvert d_E \rvert \leq 100$ olan hangi diskriminantlar ortaya çıkar?
:::

::: exercise exr:ldif-lean-gaussian {level=1 lean=true}
Mathlib'de `differentIdeal A B`, `B`'nin `A` üzerindeki diferentidir. `aeval_derivative_mem_differentIdeal` teoremi @prop:ldif-derivative önermesinin 1. maddesidir. $L$, minimal polinomu $X^2 + 1$ olan bir $x$ tam sayısının ürettiği bir sayı cismi olsun. $2$'nin diferentte olduğunu ispatlayın.

```lean
import Mathlib.RingTheory.DedekindDomain.Different
import Mathlib.NumberTheory.NumberField.Basic

open Polynomial NumberField

example (L : Type*) [Field L] [NumberField L] (x : 𝓞 L)
    (hx : Algebra.adjoin ℚ {(x : L)} = ⊤) (hm : minpoly ℤ x = X ^ 2 + 1) :
    (2 : 𝓞 L) ∈ differentIdeal ℤ (𝓞 L) := by
  sorry
```
:::

::: lean exr:ldif-lean-gaussian
:::

## Konuşalım

- İki öğrenci aynı kübik cismin diskriminantını hesapladı. Biri bir tam taban, öteki tamlamaları kullandı. Sonunda her biri, ötekinin bilmediği neyi bilir?
- Diferent büyük halkanın bir idealidir, diskriminant ise küçük halkanın bir idealidir. Yalnızca birini tutabilseydiniz hangisini tutardınız? Karar vermeden önce @pit:ldif-global uyarısına bakın.
- @fig:ldif-hilbert ile @fig:ldif-upper resimlerini karşılaştırın. $L$'nin yerine daha büyük bir genişleme konursa ne aynı kalır ve ne değişir?
- Hermite teoremi sınırlı bir diskriminant için, @thm:ldif-finite ise verilen dallanan asallar için sonlu sayıda cisim verir. İkinci teorem, $\mathbb{F}_p(t)$'nin derecesi $p$ olan ayrılabilir genişlemeleri için neden yanlıştır?
- *Öğretin.* $\mathbb{Q}(\sqrt[3]{10})$ için $-2700$'ün neden $-300$'e dönüştüğünü beş dakikada açıklayın. @fig:ldif-opening kullanın ve dinleyicinize $\mathbb{Q}(\sqrt[3]{17})$'yi inceletin.
- Proje: iki asaldan oluşan bir küme seçin, örneğin $\{2, 5\}$ ya da $\{3, 7\}$. Bu bölümün programıyla, kümenizin dışında dallanmayan kübik cisimler arayın. Bir polinom, diskriminant ve iki asalın üstündeki yerlerle bir tablo yapın. Teoremin hangi üsleri ortaya çıkar, hangileri çıkmaz?
