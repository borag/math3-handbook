---
title: "Boşluklu kısmi toplamlar"
source: content/N13-harmonic-analysis/05-littlewood-paley/08-hlp-lacunary.md
source_hash: "6ad46fd2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 3, bir Fourier serisinin $S_N f$ kısmi toplamlarının $1 < p < \infty$ için $L^p(\mathbb{T})$'de $f$'ye yakınsadığını gösterdi. Hemen her yerde yakınsaklık Carleson ve Hunt'ın teoremidir (@rem:hht-carleson) ve burada ispatı yoktur. Mertebesi $2^j$ olan kısmi toplamlar için kare fonksiyonu kısa bir ispat verir.

Önce çember üzerindeki kare fonksiyonu gerekir. $f \in L^1(\mathbb{T})$'nin Fourier katsayıları $c_k$ olsun. $j \ge 0$ için şunlar tanımlansın:
$$ \Delta_j f = \sum_{k \in \mathbb{Z}} \hat\psi(2^{-j} k) \, c_k \, e_k , \qquad V_j f = \sum_{k \in \mathbb{Z}} \hat\Phi(2^{-j} k) \, c_k \, e_k . $$ {#eq:hlp-circle-pieces}
Bu toplamlar sonludur ve @eq:hlp-telescope gereğince $V_j f = c_0 + \sum_{0 \le i \le j} \Delta_i f$'dir. $f$'yi $\mathbb{R}$ üzerinde periyodu $1$ olan bir fonksiyon olarak görürüz. $\int_{\mathbb{R}} f(x - y) \, \psi_{2^{-j}}(y) \, dy$ integrali, $\psi$ hızla azaldığından mutlak yakınsar ve Fubini teoremi gereğince Fourier katsayıları $\hat\psi(2^{-j} k) c_k$'dir. Demek ki $\mathbb{R}$ üzerindeki evrişimlerle $\Delta_j f = f * \psi_{2^{-j}}$ ve $V_j f = f * \Phi_{2^{-j}}$'dir.

::: lemma lem:hlp-circle (Çember üzerinde kare fonksiyonu) {lean="none: new; Mathlib has no Littlewood-Paley decomposition"}
$1 < p < \infty$ olsun. Şunu sağlayan mutlak bir $C$ sabiti vardır:
$$ \Big\lVert \Big( \sum_{j \ge 0} |\Delta_j f|^2 \Big)^{1/2} \Big\rVert_p \le C \max(p, p') \lVert f \rVert_p \qquad (f \in L^p(\mathbb{T})) . $$ {#eq:hlp-circle}
$c_0 = 0$ ise ayrıca $\lVert f \rVert_p \le C \max(p, p') \, \big\lVert \big( \sum_{j \ge 0} |\Delta_j f|^2 \big)^{1/2} \big\rVert_p$'dir.
:::

Periyodu $1$ olan bir fonksiyon $L^p(\mathbb{R})$'de değildir. Onu uzakta keser ve doğru üzerindeki teoremi kullanırız. Kesimin uçlarından uzakta parçalar yalnızca biraz değişir.

::: proof
$R \ge 2$ bir çift tam sayı ve $\mathbb{R}$ üzerinde $F = f 1_{(-R, R)}$ olsun ve $J$'yi sabit tutun. $|x| \le \frac R2$ ve $0 \le j \le J$ için
$$ |\Delta_j f(x) - \Delta_j F(x)| \le \int_{|y| \ge R} |f(y)| \, |\psi_{2^{-j}}(x - y)| \, dy \le C_J \int_{|y| \ge R} \frac{|f(y)|}{y^2} \, dy \le \frac{C'_J}{R} \lVert f \rVert_1 , $$
çünkü orada $|x - y| \ge \frac12 |y|$'dir. $(-\frac R2, \frac R2)$ aralığında $R$ periyot, $(-R, R)$'de $2R$ periyot vardır. Demek ki @thm:hlp-littlewood-paley teoreminin 1. maddesi şunu verir:
$$ R^{1/p} \Big\lVert \Big( \sum_{j \le J} |\Delta_j f|^2 \Big)^{1/2} \Big\rVert_{L^p(\mathbb{T})} \le C \max(p, p') \, (2R)^{1/p} \lVert f \rVert_{L^p(\mathbb{T})} + R^{1/p} \, \frac{(J + 1) \, C'_J}{R} \lVert f \rVert_1 . $$
$R^{1/p}$'ye bölün ve $R \to \infty$, sonra $J \to \infty$ alın. Bu, @eq:hlp-circle eşitsizliğidir.

$c_0 = 0$ olsun ve $h$, $\mathbb{T}$ üzerinde $\lVert h \rVert_{p'} \le 1$ olan sınırlı bir fonksiyon olsun. $\Delta_{-1} = 0$ ile $\tilde\Delta_j = \Delta_{j-1} + \Delta_j + \Delta_{j+1}$ koyun. O zaman doğru üzerindeki gibi $\Delta_j f = \tilde\Delta_j \Delta_j f$'dir. Parseval formülü ve $p'$ için @eq:hlp-circle gereğince
$$ \Big| \int_{\mathbb{T}} (V_J f) \, \overline h \, dx \Big| = \Big| \sum_{j=0}^J \int_{\mathbb{T}} \Delta_j f \, \overline{\tilde\Delta_j h} \, dx \Big| \le 3 C \max(p, p') \, \Big\lVert \Big( \sum_{j \ge 0} |\Delta_j f|^2 \Big)^{1/2} \Big\rVert_p . $$
@lem:hip-converse gereğince $V_J f$'nin normunun sınırı aynıdır. @prop:hlp-decomposition önermesinin 2. maddesindeki akıl yürütme gereğince $L^p$'de $V_J f \to f$ olduğundan iddia çıkar.
:::

::: theorem thm:hlp-lacunary (Mertebesi $2^j$ olan kısmi toplamlar) {lean="none: new; Mathlib has convergence of Fourier series in L2 but not almost everywhere"}
$1 < p < \infty$ ve $f \in L^p(\mathbb{T})$ olsun. O zaman $j \to \infty$ için hemen her yerde $S_{2^j} f \to f$'dir ve
$$ \Big\lVert \sup_{j \ge 0} |S_{2^j} f| \Big\rVert_p \le C_p \lVert f \rVert_p . $$ {#eq:hlp-lacunary}
:::

$S_{2^j}$'yi, maksimal fonksiyonun denetlediği $V_j$ pürüzsüz toplamıyla karşılaştırırız. $V_j f - S_{2^j} f$ farkının frekansları tek bir oktavdadır. Demek ki bütün $j$'ler için farkların karelerinin toplamı sonludur. @fig:hlp-lacunary içinde kısmi toplamlar yalnız bir nokta dışında her noktada yakınsar.

::: proof
*Bir kısmi toplam listesi.* $N_j \ge 1$ ve $f_j \in L^p(\mathbb{T})$ için
$$ \Big\lVert \Big( \sum_j |S_{N_j} f_j|^2 \Big)^{1/2} \Big\rVert_p \le C_p \Big\lVert \Big( \sum_j |f_j|^2 \Big)^{1/2} \Big\rVert_p . $$ {#eq:hlp-circle-list}
@eq:hht-modulation-circle gereğince $|S_N f|$ en çok $\frac12 |(e_N f)^\sim| + \frac12 |(e_{-N} f)^\sim| + \frac12 |c_N(f)| + \frac12 |c_{-N}(f)|$'dir. İlk iki terim için @prop:hlp-marcinkiewicz-zygmund önermesini, @prop:hht-conjugate gereğince $L^p(\mathbb{T})$ üzerinde sınırlı olan eşlenik fonksiyonla kullanırız. Öteki ikisi için $\ell^2$'de Minkowski eşitsizliği şunu verir:
$$ \Big( \sum_j |c_{\pm N_j}(f_j)|^2 \Big)^{1/2} \le \int_{\mathbb{T}} \Big( \sum_j |f_j|^2 \Big)^{1/2} dx \le \Big\lVert \Big( \sum_j |f_j|^2 \Big)^{1/2} \Big\rVert_p . $$

*Farklar.* $V_j$'nin sembolü $|k| \le 2^j$ için $1$'dir. $2^j < |k| < 2^{j+1}$ için $\hat\Phi(2^{-j} k) = \hat\psi(2^{-j} k)$'dir, çünkü orada $\hat\Phi(2^{1-j} k) = 0$'dır. Demek ki
$$ V_j f - S_{2^j} f = \Delta_j f - S_{2^j} \Delta_j f \qquad (j \ge 0) . $$ {#eq:hlp-difference}
$G = \big( \sum_{j \ge 0} |V_j f - S_{2^j} f|^2 \big)^{1/2}$ olsun. $f_j = \Delta_j f$ ile @eq:hlp-circle-list ve @lem:hlp-circle gereğince $\lVert G \rVert_p \le C_p \lVert f \rVert_p$'dir.

*Pürüzsüz toplamlar.* @thm:hmx-majorant gereğince $|V_j f| \le C Mf$'dir, burada $Mf$, periyodu $1$ olan fonksiyonun $\mathbb{R}$ üzerindeki maksimal fonksiyonudur. $0 < x < 1$ için, merkezi $x$ ve yarıçapı $r \le 1$ olan bir aralık $(-1, 2)$'nin içindedir. $r > 1$ için en çok $2r + 2 \le 4r$ periyotla kesişir, dolayısıyla $|f|$'nin üzerindeki ortalaması en çok $2 \lVert f \rVert_1$'dir. Demek ki $(0, 1)$ üzerinde $Mf \le M(f 1_{(-1, 2)}) + 2 \lVert f \rVert_1$'dir ve maksimal teorem $\lVert Mf \rVert_{L^p(0,1)} \le C_p \lVert f \rVert_p$ verir. Buna göre
$$ \sup_{j \ge 0} |S_{2^j} f| \le \sup_{j \ge 0} |V_j f| + G \le C Mf + G , $$
ve bu, @eq:hlp-lacunary eşitsizliğini ispatlar. Trigonometrik polinomlar için büyük $j$'de $S_{2^j} h = h$'dir. Bunlar yoğundur, dolayısıyla @prop:hht-maximal-principle hemen her yerde yakınsaklığı verir.
:::

::: figure fig:hlp-lacunary {fig=n13-hlp-lacunary width=0.95}
$f(x) = -\log |2 \sin \pi x| = \sum_{k \ge 1} \frac{\cos 2\pi k x}{k}$ fonksiyonu, kesikli, ve $S_4 f$, $S_{16} f$ ve $S_{64} f$ kısmi toplamları. $0$ tekil noktasında değerleri $2.0833$, $3.3807$ ve $4.7439$'dur ve sınırsız büyürler. Başka her noktada $f$'ye yakınsarlar.
:::

## Boşluklu seriler

::: definition def:hlp-lacunary-sequence (Boşluklu dizi) {lean="none: Mathlib has no name for these sequences"}
Pozitif tam sayıların bir $k_1 < k_2 < \cdots$ dizisi, öyle bir $q > 1$ varsa ki bütün $j$ için $k_{j+1} \ge q \, k_j$ olsun, bir **boşluklu dizi**dir (lacunary sequence).
:::

$2$'nin kuvvetleri ve Fibonacci sayıları boşluklu bir dizi oluşturur, kareler oluşturmaz. Frekansları boşluklu olan toplamların bütün $L^p$'lerdeki normları, Rademacher fonksiyonlarının toplamlarınınki gibi, karşılaştırılabilirdir.

::: proposition prop:hlp-lacunary-series (Boşluklu seriler) {lean="none: new; Mathlib has no Littlewood-Paley decomposition"}
$q > 1$ ve $0 < p < \infty$ olsun. Yalnızca $p$ ve $q$'ya bağlı $c, C > 0$ vardır öyle ki $k_j$'leri pozitif tam sayılar olan ve bütün $j$ için $k_{j+1} \ge q \, k_j$ olan bütün $f = \sum_j a_j e_{k_j}$ sonlu toplamları için
$$ c \Big( \sum_j |a_j|^2 \Big)^{1/2} \le \lVert f \rVert_{L^p(\mathbb{T})} \le C \Big( \sum_j |a_j|^2 \Big)^{1/2} . $$ {#eq:hlp-lacunary-series}
:::

::: proof
$\sigma^2 = \sum |a_j|^2 = \lVert f \rVert_2^2$ olsun. $q^m \ge 4$ olan bir $m$ alın. $f$'yi $m$ toplama ayırın; burada $i$'inci toplam, $m$ modülüne göre $j \equiv i$ olan $j$'leri alır. $f^{(i)}$ bunlardan biri olsun. Frekansları en az $4$ çarpanıyla büyür, dolayısıyla $\Delta_l f^{(i)}$'nin en çok bir $\hat\psi(2^{-l} k_j) \, a_j e_{k_j}$ terimi vardır ve modülü sabittir. @eq:hlp-sum-of-squares gereğince
$$ \sum_{l \ge 0} |\Delta_l f^{(i)}(x)|^2 = \sum_{j \equiv i} |a_j|^2 \sum_{l \ge 0} \hat\psi(2^{-l} k_j)^2 \le \sigma^2 \qquad \text{şunların her biri için: } x . $$

*$p \ge 2$ durumu.* @lem:hlp-circle gereğince $\lVert f^{(i)} \rVert_p \le C p \, \sigma$'dır, dolayısıyla $\lVert f \rVert_p \le m C p \, \sigma$'dır. Ayrıca $\lVert f \rVert_p \ge \lVert f \rVert_2 = \sigma$'dır.

*$p < 2$ durumu.* Burada $\lVert f \rVert_p \le \lVert f \rVert_2 = \sigma$'dır. @thm:hlp-khinchin teoreminin ispatındaki gibi $\sigma^2 \le \lVert f \rVert_p^{p/2} \, \lVert f \rVert_{4-p}^{(4-p)/2}$'dir ve son norm ilk durum gereğince en çok $C \sigma$'dır. Demek ki $\lVert f \rVert_p \ge c \, \sigma$'dır.
:::

$\sum |a_j|^2 < \infty$ ise kısmi toplamlar $p < \infty$ olan her $L^p(\mathbb{T})$'de bir Cauchy dizisidir ve @eq:hlp-lacunary-series seri için geçerlidir. $p = \infty$ için bu yanlıştır: toplamı sınırlı olan boşluklu bir seri için $\sum |a_j| < \infty$'dur (@exr:hlp-riesz-products).

::: check chk:hlp-lacunary
1. @thm:hlp-lacunary teoreminin ispatı, mertebelerin $2$'nin kuvvetleri olduğunu nerede kullanır? $S_{3^j}$ için işler mi?
2. Karelerin boşluklu bir dizi olmadığını gösterin.
3. @thm:hlp-lacunary teoreminde $p = 1$ neden dışarıda bırakılır?
:::
