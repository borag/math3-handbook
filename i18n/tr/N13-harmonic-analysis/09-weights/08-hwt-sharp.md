---
title: "Sabit nasıl büyür"
source: content/N13-harmonic-analysis/09-weights/08-hwt-sharp.md
source_hash: "407040b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:hwt-muckenhoupt teoreminin sabiti ne kadar büyük olmalıdır? $M$ için $[w]_{A_p}$'nin kesin kuvvetini, sonra da tekil integralleri modelleyen seyrek operatörler için kuvveti buluruz.

## Maksimal fonksiyon

::: theorem thm:hwt-buckley (Buckley teoremi) {lean="none: new; Mathlib has no weighted bound of a maximal function"}
$1 < p < \infty$ ve $w \in A_p$ olsun. O zaman bütün $f \in L^p(w)$ için $\lVert Mf \rVert_{L^p(w)} \le C \, [w]_{A_p}^{1/(p-1)} \, \lVert f \rVert_{L^p(w)}$'dir; burada $C$ yalnızca $n$ ve $p$'ye bağlıdır.
:::

İspat Lerner'indir [@lerner2008]. $w \, dx$ ve $v \, dx$ ölçülerinin dyadik maksimal fonksiyonlarının $w$'ye bağlı olmayan sınırları vardır. Her noktada geçerli tek bir kestirim $M$'yi bu ikisine indirger.

::: proof
$f \ge 0$ olsun. @eq:hmx-balls-cubes ve @lem:hmx-shifted-grids gereğince $Mf \le \frac{2^n}{\omega_n} \, 6^n \max_\tau M^\tau f$'dir. Burada $M^\tau f(x)$, $\tau \in \{0, \frac13\}^n$ olmak üzere, $\mathcal{D}^\tau$ ızgarasının $Q \ni x$ küpleri üzerinden $f_Q$'nun supremumudur. Demek ki tek bir $M^\tau$'yu sınırlamak yeter. Bir $\mu$ Radon ölçüsü için $M_\mu^\tau$, $\mu$'nün $\mathcal{D}^\tau$'nun küpleri üzerindeki maksimal fonksiyonu olsun. Bu ızgara için @thm:hmx-dyadic gereğince bunun $L^q(\mu)$ üzerindeki normu en çok $q'$'dür.

*Tek bir küp.* $v = w^{1 - p'}$, $Q \in \mathcal{D}^\tau$ ve $x \in Q$ olsun. $G = M_v^\tau(f v^{-1})$ koyun. $f v^{-1}$'in $Q$ üzerindeki, $v \, dx$ ölçüsüne göre ortalaması her $y \in Q$ için en çok $G(y)$'dir. Demek ki
$$ (f_Q)^{p-1} = (v_Q)^{p-1} \Big( \frac{1}{v(Q)} \int_Q f v^{-1} \, v \, dy \Big)^{p-1} \le \frac{[w]_{A_p}}{w_Q} \cdot \frac{1}{|Q|} \int_Q G^{p-1} \, dy . $$
Sağ taraf, $G^{p-1} w^{-1}$'in $Q$ üzerindeki, $w \, dx$ ölçüsüne göre ortalamasının $[w]_{A_p}$ ile çarpımıdır. $Q$ üzerinden supremum şunu verir:
$$ (M^\tau f)^{p-1} \le [w]_{A_p} \, M_w^\tau \big( G^{p-1} w^{-1} \big) . $$ {#eq:hwt-lerner}

*Normlar.* @eq:hwt-lerner eşitsizliğinin $\frac{p}{p-1} = p'$ kuvvetini alır ve $w \, dx$ ile integral alırız. $M_w^\tau$'nun $L^{p'}(w)$ üzerindeki normu en çok $p$'dir ve $(G^{p-1} w^{-1})^{p'} w = G^p w^{1-p'} = G^p v$'dir. $M_v^\tau$'nun $L^p(v)$ üzerindeki normu en çok $p'$'dür ve $(f v^{-1})^p v = f^p v^{1-p} = f^p w$'dir. Buradan
$$ \int (M^\tau f)^p \, w \, dx \le [w]_{A_p}^{p'} \, p^{p'} \int G^p \, v \, dx \le [w]_{A_p}^{p'} \, p^{p'} \, (p')^p \int f^p \, w \, dx . $$
$p$'inci dereceden kök $\lVert M^\tau f \rVert_{L^p(w)} \le p' \, p^{1/(p-1)} \, [w]_{A_p}^{1/(p-1)} \lVert f \rVert_{L^p(w)}$'dir. $\tau$ üzerinden maksimumun $p$'inci kuvveti en çok böyle $2^n$ kuvvetin toplamıdır.
:::

$L^2(w)$ üzerindeki dyadik maksimal fonksiyon için sabit $4 [w]_{A_2}$'dir. $M$'nin $L^p(w)$ üzerinde sınırlı olduğunun bu ikinci ispatı Kısım 9.4'ü kullanmaz. $\frac{1}{p-1}$ üssü daha küçük olamaz (@exr:hwt-sharp-exponent). @fig:hwt-growth kuvvet ağırlıkları için büyümeyi gösterir.

::: figure fig:hwt-growth {fig=n13-hwt-growth width=0.8}
Doğru üzerindeki $w = |x|^a$ ağırlıkları için, $[2^{-j-1}, 2^{-j})$ aralıklarında sabit olan fonksiyonlara kısıtlanmış $M_d$'nin $L^2(w)$ üzerindeki normu, dyadik karakteristiğe göre. İki eksen de logaritmik ölçeklidir. Dolu noktalar $a > 0$'a aittir ve büyük karakteristikler için eğimi $1$ olan bir doğruyu izler. İçi boş noktalar $a < 0$'a aittir. Kesikli çizgi $4 [w]$ sınırıdır.
:::

## Seyrek operatörler

Tekil integraller için bugünkü ispatlar $T$'yi basit biçimli pozitif operatörlerle karşılaştırır. Dyadik ızgara, Bölüm 1'in $\mathcal{D}^\tau$ ızgaralarından biri ya da onun bir öteleme ve bir genleşme altındaki görüntüsüdür. @thm:hmx-dyadic bunun için de aynı ispatla geçerlidir.

::: definition def:hwt-sparse (Seyrek aile) {lean="none: new; the Carleson project works with other families of cubes"}
$0 < \eta \le 1$ olsun. Bir dyadik ızgaranın küplerinden oluşan bir $\mathcal{S}$ ailesi şunu sağlıyorsa ona $\eta$ sabitli bir **seyrek aile** (sparse family) denir. Her $Q \in \mathcal{S}$'nin $|E_Q| \ge \eta |Q|$ olan ölçülebilir bir $E_Q$ alt kümesi vardır ve $E_Q$ kümeleri ayrıktır. $\mathcal{S}$'nin seyrek operatörü şudur:
$$ \mathcal{A}_{\mathcal{S}} f = \sum_{Q \in \mathcal{S}} f_Q \, 1_Q . $$ {#eq:hwt-sparse-operator}
:::

Küpler birbirinin içinde bulunabilir, ama her biri kendine sabit bir pay ayırır (@fig:hwt-sparse). @thm:hwt-reverse-holder teoreminin ispatında bütün $U_k$'lerin küpleri, $E_{Q_j} = Q_j \setminus U_{k+1}$ ve $\frac12$ sabitiyle, bir seyrek aile oluşturur.

::: figure fig:hwt-sparse {fig=n13-hwt-sparse width=0.95}
$[0, 1)$'de dört kuşakta sekiz dyadik aralıktan oluşan bir seyrek aile. Her aralığın kalın parçası onun $E_Q$ kümesidir. $E_Q$ kümeleri ayrıktır ve her biri, aralığının uzunluğunun en az yarısına sahiptir.
:::

::: theorem thm:hwt-sparse ($L^2(w)$ üzerinde seyrek operatörler) {lean="none: new; Mathlib has no classes of weights"}
$\mathcal{S}$, bir dyadik ızgarada $\eta$ sabitli bir seyrek aile ve $w \in A_2$ olsun. O zaman $f \in L^2(w)$ için @eq:hwt-sparse-operator toplamı hemen her yerde mutlak yakınsar ve
$$ \lVert \mathcal{A}_{\mathcal{S}} f \rVert_{L^2(w)} \le \frac4\eta \, [w]_{A_2} \, \lVert f \rVert_{L^2(w)} . $$ {#eq:hwt-sparse}
:::

::: proof
$f \ge 0$ olduğunu varsayabiliriz. $h \ge 0$, $L^2(w)$'de ve $v = \frac1w$ olsun. $M_d^v$ ve $M_d^w$, $v \, dx$ ve $w \, dx$ ölçülerinin ızgaranın küpleri üzerindeki maksimal fonksiyonları olsun. $Q \in \mathcal{S}$ için
$$ f_Q \int_Q h \, w \, dx = \Big( \frac{1}{v(Q)} \int_Q \frac fv \, v \, dx \Big) \Big( \frac{1}{w(Q)} \int_Q h \, w \, dx \Big) \, \frac{v(Q) \, w(Q)}{|Q|} . $$
Son çarpan $v_Q w_Q |Q| \le [w]_{A_2} |Q| \le \frac1\eta [w]_{A_2} |E_Q|$'dur. İki ortalama, her $x \in E_Q$ için en çok $M_d^v(\frac fv)(x)$ ve $M_d^w h(x)$'tir. $E_Q$ kümeleri ayrık olduğundan $Q$ üzerinden toplam şunu verir:
$$ \int \mathcal{A}_{\mathcal{S}} f \cdot h \, w \, dx \le \frac{[w]_{A_2}}{\eta} \sum_{Q \in \mathcal{S}} \int_{E_Q} M_d^v \Big( \frac fv \Big) M_d^w h \, dx \le \frac{[w]_{A_2}}{\eta} \int M_d^v \Big( \frac fv \Big) v^{1/2} \cdot M_d^w h \, w^{1/2} \, dx , $$
çünkü $v w = 1$'dir. Cauchy-Schwarz eşitsizliği ve $p = 2$ ile @thm:hmx-dyadic gereğince son integral en çok $2 \, \lVert \frac fv \rVert_{L^2(v)} \cdot 2 \, \lVert h \rVert_{L^2(w)} = 4 \, \lVert f \rVert_{L^2(w)} \lVert h \rVert_{L^2(w)}$'dir. $h = 1_E$ ile bu, $\mathcal{A}_{\mathcal{S}} f$'nin $w(E) < \infty$ olan her $E$ kümesi üzerinde $w \, dx$ için integrallenebilir olduğunu gösterir. Demek ki hemen her yerde sonludur ve @lem:hip-converse, @eq:hwt-sparse eşitsizliğini verir.
:::

## $A_2$ teoremi {#sec:hwt-n37-link}

$T$ bir Calderón-Zygmund operatörü olsun. Lerner 2013'te [@lerner2013] şunu ispatladı:
$$ \lVert Tf \rVert_{L^2(w)} \le C \, \sup_{\mathcal{S}} \, \lVert \mathcal{A}_{\mathcal{S}} |f| \, \rVert_{L^2(w)} $$ {#eq:hwt-domination}
ve bu, her $w$ ağırlığı ve kompakt destekli her sınırlı $f$ için geçerlidir. Burada $\mathcal{S}$, bütün dyadik ızgaralarda sabit tutulan bir $\eta$ sabitiyle seyrek olan aileleri dolaşır ve $C$ yalnızca $T$ ve $n$'ye bağlıdır. Bu, @thm:hwt-sparse ile birlikte $A_2$ teoremini verir:
$$ \lVert Tf \rVert_{L^2(w)} \le C \, [w]_{A_2} \, \lVert f \rVert_{L^2(w)} \qquad (w \in A_2) . $$ {#eq:hwt-a2-theorem}
Bunu ilk olarak Hytönen 2012'de başka bir yöntemle ispatladı [@hytonen2012]. İki sonucu da ispatsız veriyoruz. N37 bunları, seyrek operatörlerle elde edilen, tek bir noktadaki sınırlarla birlikte ispatlar.

@thm:hwt-extrapolation teoreminin kesin sabitli bir biçimi, $L^p(w)$ üzerinde $[w]_{A_p}$'nin $\max(1, \frac{1}{p-1})$ kuvvetini verir ve bu, Hilbert dönüşümü için en iyi kuvvettir [@hytonen2012].

::: check chk:hwt-sharp
1. @thm:hwt-buckley, $p = 3$ için ve $p = \frac32$ için $[w]_{A_p}$'nin hangi kuvvetini verir?
2. $[0, 1)$'deki bütün dyadik aralıkların ailesi seyrek midir?
3. @thm:hwt-buckley teoreminin ispatı dyadik küpleri nerede kullanır?
:::
