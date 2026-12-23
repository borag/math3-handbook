---
title: "Hangi semboller?"
source: content/N13-harmonic-analysis/06-multipliers/01-hml-opening.md
source_hash: "f30089ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ üzerinde sınırlı ve ölçülebilir bir $m$ ve $f \in L^2(\mathbb{R}^n)$ için $T_m f \in L^2(\mathbb{R}^n)$ fonksiyonu $\widehat{T_m f} = m \hat f$ ile verilir (@def:fpde-multiplier). $L^2$ üzerinde $T_m$'nin normu $\lVert m \rVert_\infty$'dur (@exr:fpde-multiplier-norm). $f \in L^2 \cap L^p$ fonksiyonları için bir $\lVert T_m f \rVert_p \le C \lVert f \rVert_p$ sınırı arıyoruz.

Hilbert dönüşümünün $-i \operatorname{sgn} \xi$ sembolü için $1 < p < \infty$ iken böyle bir sınır geçerlidir (@thm:hht-riesz). $e^{i\xi^2}$ sembolü başka türlü davranır ve tek bir fonksiyon ailesi bunu gösterir.

::: example ex:hml-chirp (Bir cıvıltı fonksiyonu ve bir Gauss fonksiyonu)
$\mathbb{R}$ üzerinde $m(\xi) = e^{i\xi^2}$ ve $a > 0$ ile $f(x) = e^{-\pi a x^2}$ olsun. @thm:ftr-gaussian gereğince $\hat f(\xi) = a^{-1/2} e^{-\pi \xi^2 / a}$'dır. $c = a / \pi$ ile şunu elde ederiz:
$$ m(\xi) \hat f(\xi) = a^{-1/2} e^{-\pi z \xi^2} , \qquad z = \frac1a - \frac i\pi = \frac{1 - ic}{a} . $$
Bir Gauss fonksiyonunun dönüşümü, gerçek kısmı pozitif olan karmaşık $z$ için de geçerlidir, çünkü iki taraf da $z$'ye göre analitiktir. Buradan
$$ T_m f(x) = (1 - ic)^{-1/2} e^{-\pi a x^2 / (1 - ic)} , \qquad |T_m f(x)| = (1 + c^2)^{-1/4} \, e^{-\pi a x^2 / (1 + c^2)} . $$ {#eq:hml-chirp-image}
Demek ki görüntünün yüksekliği $(1 + c^2)^{-1/4}$ ile, genişliği $(1 + c^2)^{1/2}$ ile çarpılmıştır. $\int e^{-p \pi b x^2} dx = (pb)^{-1/2}$ olduğundan normların oranı şudur:
$$ \frac{\lVert T_m f \rVert_p}{\lVert f \rVert_p} = (1 + c^2)^{\frac12 \left( \frac1p - \frac12 \right)} \qquad (1 \le p \le \infty) . $$ {#eq:hml-chirp}
$f$ daraldıkça $c$ sayısı büyür. $p < 2$ için üs pozitiftir, dolayısıyla oranın bir sınırı yoktur. $p = 4$ için oranlar $c = 1$, $3$ ve $10$ iken $0.917$, $0.750$ ve $0.562$'dir (@fig:hml-chirp).
:::

::: figure fig:hml-chirp {fig=n13-hml-chirp width=0.95}
$c = a / \pi = 1$, $3$ ve $10$ için $f = e^{-\pi a x^2}$ Gauss fonksiyonu ve $e^{i\xi^2}$ altındaki görüntüsünün modülü (kesikli). $L^2$'deki normlar eşittir. Görüntünün $L^4$'teki normu $f$'ninkinin $0.917$, $0.750$ ve $0.562$ katıdır.
:::

$p > 2$ için oran küçüktür, ama bu işe yaramaz. $g = T_m f$ görüntüsü $\overline m$ sembolü altında $f$'ye geri döner ve orada oran büyüktür. Bu, sıradaki önermeyi verir.

::: proposition prop:hml-chirp (Cıvıltı fonksiyonları çarpan değildir) {lean="none: new; Mathlib has no multipliers on Lp"}
$p \ne 2$ olmak üzere $1 \le p \le \infty$ olsun ve $q \ne 0$, $\mathbb{R}^n$ üzerinde gerçek bir kuadratik form olsun. $m = e^{iq(\xi)}$ sembolü için, bütün $f \in \mathcal{S}(\mathbb{R}^n)$'lerde $\lVert T_m f \rVert_p \le C \lVert f \rVert_p$ olan hiçbir $C$ sabiti yoktur.
:::

İspatı @exr:hml-chirp verir. Schrödinger denkleminin, sabit tutulan bir $t \ne 0$ anındaki çözümünün böyle bir sembolü vardır (@thm:fpde-schrodinger). Demek ki $L^p$'deki veriler, $p = 2$ dışında, normu için bir sınırla birlikte $L^p$'de bir çözüm vermez.

$e^{i\xi^2}$'nin kusuru nedir? Modülü $1$'dir ve pürüzsüzdür, ama türevi büyür. $2^j \le \xi < 2^{j+1}$ oktavında çemberin çevresini yaklaşık $4^j / 2$ kez dolanır. İşaret fonksiyonunun yalnızca bir sıçraması vardır. Bu bölümün teoremleri bu farkı kesinleştirir. Düzlemdeki bir diskin gösterge fonksiyonunun her doğru üzerinde en çok iki sıçraması vardır, dolayısıyla doğru üzerine hiçbir teorem onu dışlamaz. Kısım 12.7 onun $p \ne 2$ için bir çarpan olmadığını gösterir.

::: check chk:hml-opening
1. @ex:hml-chirp içindeki bütün $f$ Gauss fonksiyonları için $\lVert T_m f \rVert_p \le \lVert f \rVert_p$ olması hangi $p$'ler için doğrudur?
2. $e^{2\pi i a \xi}$ sembolü hangi operatörün sembolüdür? Bu operatörün $L^p$ üzerindeki normunu hesaplayın.
3. $e^{i\xi^2}$ ve $e^{i\xi^2 + i\xi}$ sembollerinin modülü aynıdır. İki operatör arasındaki ilişki nedir?
:::
