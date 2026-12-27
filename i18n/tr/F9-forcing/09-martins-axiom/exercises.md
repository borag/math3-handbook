---
title: Alıştırmalar
source: content/F9-forcing/09-martins-axiom/exercises.md
source_hash: "a578a48f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu alıştırmalarda $M$, ZFC'nin sayılabilir geçişken bir modelidir. $2^{\aleph_0}$ yerine $\mathfrak{c}$ yazarız.

::: exercise exr:itma-smaller {level=1}
$\lambda < \kappa$ sonsuz kardinaller olsun.

1. $\mathrm{MA}(\kappa)$ neden $\mathrm{MA}(\lambda)$'yı gerektirir?
2. $\mathrm{MA}(\kappa)$'yı varsayın. $p$, ccc'yi sağlayan bir kısmi sıralı kümede bir koşul, $\mathcal{D}$ de en çok $\kappa$ yoğun kümeden oluşan bir küme olsun. $p$'yi içeren ve her $D \in \mathcal{D}$ ile kesişen bir filtrenin var olduğunu gösterin.
:::

::: exercise exr:itma-collapse {level=1}
$\operatorname{Fn}(\omega, \omega_1)$'in öyle $\aleph_1$ yoğun alt kümesini bulun ki hiçbir filtre bunların hepsiyle kesişmesin. @def:itma-ma içindeki hangi varsayım eksiktir?
:::

::: exercise exr:itma-four {level=1}
Doğal sayı kümelerinden oluşan dört elemanlı öyle bir hemen hemen ayrık aile bulun ki herhangi iki üyenin tek bir ortak elemanı olsun ve hiçbir üç üyenin ortak elemanı olmasın. Sonra üyelerin ikisiyle kesişimi sonlu, öbür ikisiyle kesişimi sonsuz olan bir küme bulun.
:::

::: exercise exr:itma-aleph-one {level=1}
$\mathrm{MA}$'yı ve $\mathfrak{c} = \aleph_2$ olduğunu varsayın. $X$, $\aleph_1$ gerçek sayıdan oluşan bir küme, $f: \mathbb{R} \to \mathbb{R}$ de herhangi bir fonksiyon olsun. $f[X]$'in sıfır ölçülü ve birinci kategoriden olduğunu gösterin.
:::

::: exercise exr:itma-closed {level=2}
Martin aksiyomundaki ccc'nin yerine, her azalan $p_0 \ge p_1 \ge \dots$ dizisinin bir alt sınırı olması koşulunu koyabilir miyiz?

1. ZFC'de şunu gösterin: $\mathbb{P}$ bu özelliğe sahipse ve $\mathcal{D}$, $\aleph_1$ yoğun kümeden oluşan bir kümeyse, her $D \in \mathcal{D}$ ile kesişen bir filtre vardır.
2. Bu özelliğe sahip bir kısmi sıralı küme ve böyle bir filtrenin var olmadığı $\aleph_2$ yoğun küme bulun.
:::

::: exercise exr:itma-boolean {level=2}
$\mathrm{MA}(\kappa)$'nın ifadesinin, $\mathbb{B}$ bir tam Boole cebiri olmak üzere, bütün $\mathbb{B} \setminus \{0\}$ kısmi sıralı kümeleri için doğru olduğunu varsayın. $\mathrm{MA}(\kappa)$'yı gösterin. (@lem:itma-small ve @thm:fpos-completion sonuçlarını kullanın.)
:::

::: exercise exr:itma-centered {level=2}
$\mathrm{MA}(\aleph_1)$'i varsayın.

1. $Y$, ccc'yi sağlayan bir kısmi sıralı kümenin sayılamaz bir alt kümesi olsun. $Y$'nin öyle bir sayılamaz $Z$ alt kümesi olduğunu gösterin ki $Z$'nin herhangi sonlu sayıda elemanının ortak bir genişlemesi olsun.
2. $(\mathbb{P}_i)_{i \in I}$, ccc'yi sağlayan kısmi sıralı kümelerin bir ailesi olsun. *Sonlu destekli çarpım*, sonlu $s \subseteq I$ kümeleri üzerinde tanımlı ve $p(i) \in \mathbb{P}_i$ olan $p$ fonksiyonlarından oluşur. $\operatorname{dom}(p) \subseteq \operatorname{dom}(p')$ ise ve bütün $i \in \operatorname{dom}(p)$ için $p'(i) \le p(i)$ ise $p' \le p$ olsun. Bu çarpımın ccc'yi sağladığını gösterin.
:::

::: exercise exr:itma-dominate {level=2}
$\mathrm{MA}(\kappa)$'yı varsayın ve $F \subseteq \omega^\omega$ kümesinin en çok $\kappa$ elemanı olsun. Koşulları, sonlu bir $s$ dizisi ve sonlu bir $E \subseteq F$ ile verilen $(s, E)$ ikilileri olan bir kısmi sıralı küme bulun ve bunu kullanarak bütün $f \in F$ için $f \le^* g$ olan bir $g$ elde edin. Kısım 9.8'i kullanmayın.
:::

::: exercise exr:itma-check-product {level=2}
$\mathbb{P}, \mathbb{Q} \in M$ kısmi sıralı kümeler olsun.

1. $(p, q) \mapsto (p, \check{q})$ dönüşümünün $\mathbb{P} \times \mathbb{Q}$'dan $\mathbb{P} * \check{\mathbb{Q}}$ üzerine bir izomorfizma olduğunu gösterin.
2. $\dot{\mathbb{Q}}$, $\mathbb{1} \Vdash \dot{\mathbb{Q}} = \check{\mathbb{Q}}$ koşulunu sağlayan ve sıralaması aynı olan başka bir ad olsun ve bütün $\check{q}$ adları onun tanım kümesinde bulunsun. Dönüşümün $\mathbb{P} * \dot{\mathbb{Q}}$ içine yoğun bir gömme olduğunu gösterin. Bu dönüşüm neden genel olarak örten değildir?
:::

::: exercise exr:itma-limit-cohen {level=2}
$\mathbb{P}_\omega$, $n \in \omega$ olmak üzere $\dot{\mathbb{Q}}_n$ adlarının sonlu destekli bir yinelemesi olsun. Her $\dot{\mathbb{Q}}_n$'nin bağdaşmayan iki elemanı olmasının zorlandığını varsayın. $\dot{a}_n, \dot{b}_n$ böyle elemanların adları olsun. $G$, $\mathbb{P}_\omega$ üzerinde jenerik olsun; $\dot{a}_n$'nin değeri $H_n$'de ise $c(n) = 1$, değilse $c(n) = 0$ olsun. $\{p \in \operatorname{Fn}(\omega, 2) : p \subseteq c\}$ kümesinin $M$ üzerinde jenerik bir filtre olduğunu gösterin. Demek ki $M[G]$'de $M$ üzerinde bir Cohen gerçek sayısı vardır.
:::

::: exercise exr:itma-not-maximal {level=2}
1. $\omega$ üzerinde sayılabilir sonsuz bir hemen hemen ayrık ailenin maksimal olmadığını gösterin: aileye bir sonsuz küme daha ekleyebiliriz.
2. $\mathrm{MA}$'yı varsayın. $\omega$ üzerindeki her sonsuz maksimal hemen hemen ayrık ailenin kardinalitesinin $\mathfrak{c}$ olduğunu gösterin.
:::

::: exercise exr:itma-weak-power {level=2}
1. $\mathrm{MA}$'nın $2^{<\mathfrak{c}} = \mathfrak{c}$ eşitliğini gerektirdiğini gösterin.
2. @thm:itma-solovay-tennenbaum içinde $\kappa$ üzerine konan her iki varsayımın da gerekli olduğunu gösterin: $M$'nin bir ccc genişlemesi $\mathrm{MA}$'yı ve $2^{\aleph_0} = \kappa$ eşitliğini sağlıyorsa, $\kappa$ $M$'de düzenlidir ve $M$'de $2^{<\kappa} = \kappa$ olur.
:::

::: exercise exr:itma-luzin {level=3}
$\mathrm{MA}$'yı varsayın. $|X| = \mathfrak{c}$ olan öyle bir $X \subseteq \mathbb{R}$ kümesinin var olduğunu gösterin ki birinci kategoriden her $N$ kümesi için $|X \cap N| < \mathfrak{c}$ olsun. (Sayılabilir sayıda kapalı kümenin birleşimi olan birinci kategoriden kümelerin sayısı $\mathfrak{c}$'dir.)
:::

::: exercise exr:itma-special {level=3}
$\mathrm{MA}(\aleph_1)$'i varsayın ve $T$ bir Aronszajn ağacı olsun. $T$'nin özel olduğunu, yani sayılabilir sayıda antizincirin birleşimi olduğunu gösteriyoruz. $\mathbb{S}$, $T$'den $\omega$'ya giden ve $\operatorname{dom}(p)$ içindeki bütün $s <_T t$ için $p(s) \ne p(t)$ olan sonlu kısmi $p$ fonksiyonlarının $\supseteq$ ile sıralanmış kısmi sıralı kümesi olsun.

1. $\mathbb{S}$ ccc'yi sağlıyorsa $T$'nin özel olduğunu gösterin.
2. $\mathbb{S}$'nin ccc'yi sağlamadığını varsayın. Öyle bir $n \ge 1$ ve $\alpha < \omega_1$ için ikişer ikişer ayrık öyle $\{x^\alpha_1, \dots, x^\alpha_n\} \subseteq T$ kümeleri bulun ki bütün $\alpha < \beta$ için $x^\alpha_i <_T x^\beta_j$ olan $i, j$ var olsun.
3. $\omega_1$ üzerinde, tümleyeni sayılabilir olan bütün kümeleri içeren bir $U$ ultrafiltresi alın. En az bir $i, j$ çifti ve sayılamaz sayıda $\alpha$ için $\{\beta : x^\alpha_i <_T x^\beta_j\} \in U$ olduğunu gösterin. $T$'de sayılamaz bir zincir bulun.
:::

::: exercise exr:itma-random {level=3}
$M$'de GCH doğru olsun. Önce $M$'de çalışın. $I = \omega_2 \times \omega$ olsun ve $\mu$, $2^I$ üzerinde her koordinatın $\frac{1}{2}$ olasılıkla $0$ ya da $1$ olduğu çarpım ölçüsü olsun. $\mathbb{B}$, koordinatların ürettiği σ-cebirdeki pozitif ölçülü kümelerin $\subseteq$ ile sıralanmış kısmi sıralı kümesi olsun.

1. $\mathbb{B}$'nin ccc'yi sağladığını ve $|\mathbb{B}| = \aleph_2$ olduğunu gösterin.
2. $p \Vdash \dot{f} \in \omega^\omega$ olsun. Öyle $q \le p$ ve $g \in M$ bulun ki bütün $n$ için $q \Vdash \dot{f}(n) \le \check{g}(n)$ olsun. (Her $n$ için sonlu sayıda olası değeri tutun ve az ölçü kaybedin.)
3. Genişlemede $\mathfrak{d} = \aleph_1$ ve $\mathfrak{c} = \aleph_2$ olduğunu gösterin.
:::

::: exercise exr:itma-tower {level=4 source=rothberger1948}
$\mathfrak{p} = \aleph_1$ eşitliğinin $\mathfrak{t} = \aleph_1$ eşitliğini gerektirdiğini gösterin. $\mathfrak{p} = \aleph_1 < \mathfrak{t}$ olduğunu varsayın ve $\mathcal{F} = \{B_\alpha : \alpha < \omega_1\}$ güçlü sonlu kesişim özelliğine sahip olsun ve sözde kesişimi olmasın.

1. $\mathcal{F}$'nin sonlu kesişimler altında kapalı olduğunu neden varsayabiliriz?
2. $C_0 \supseteq C_1 \supseteq \dots$ öyle kümeler olsun ki $B \in \mathcal{F}$ olmak üzere bütün $C_n \cap B$ kümeleri sonsuz olsun. $\aleph_1 < \mathfrak{b}$ eşitsizliğini kullanarak, bütün $n$ için $C \subseteq^* C_n$ olan öyle bir $C$ kümesi bulun ki $B \in \mathcal{F}$ olmak üzere bütün $C \cap B$ kümeleri sonsuz olsun.
3. $\alpha < \beta$ için $A_\beta \subseteq^* A_\alpha$ ve ayrıca $A_{\alpha + 1} \subseteq B_\alpha$ olan bir $(A_\alpha)_{\alpha < \omega_1}$ dizisi kurun. Bir çelişki bulun.
4. İspat $\mathfrak{p} = \aleph_2$ için nerede başarısız olur?
:::

::: exercise exr:itma-wait {level=2 compute=true}
Bir $(\beta, \gamma)$ görevi, $\beta$ adımından sırası gelene kadar *bekler*. $\beta, \gamma < 100$ olan görevlere bakın.

1. @alg:itma-bookkeeping için en uzun bekleyişi ve ortalama bekleyişi hesaplayın. Kenar $n$ için formüller tahmin edin ve bunları ispatlayın.
2. $\beta + \gamma = 0, 1, 2, \dots$ köşegenleri boyunca, $(0, d)$'den $(d, 0)$'a giden yürüyüş için en uzun bekleyişi bulun.
:::

::: exercise exr:itma-lean {level=2 lean=true}
@lem:itma-branches ile verilen lemmanın ana kısmını `x : ℕ → Bool` dizileri için Lean'de ispatlayın: her dal sonsuzdur ve farklı iki dizinin dallarının kesişimi sonludur. `x` dizisinin dalı, `(List.range n).map x` listelerinin kümesidir.
:::

## Konuşalım

- *Bir arkadaşınıza açıklayın.* Martin aksiyomu neden ccc'yi ister ve neden $2^{\aleph_0}$'dan az sayıda yoğun küme için?
- $\mathbf{V} = \mathbf{L}$ altında bir Suslin doğrusu vardır, MA altında ise hiç yoktur. İki aksiyomdan biri gerçeğe daha mı yakındır? Ne bir gerekçe sayılırdı?
- *Öğretin.* Yere beş düzeyli bir ikili ağaç çizin. İki kişi kökten başlayıp yazı tura atarak aşağı doğru yürüsün. Ne kadar süre birlikte kaldıklarını Kısım 9.9'daki sayılarla karşılaştırın.
