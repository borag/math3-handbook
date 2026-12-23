---
title: "Keskin kesimler"
source: content/N13-harmonic-analysis/05-littlewood-paley/04-hlp-sharp.md
source_hash: "6f583f36"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğru üzerinde frekansları örtüşme olmadan da ayırabiliriz. Bir $I \subset \mathbb{R}$ aralığı için $S_I$, sembolü $1_I$ olan operatör olsun. Uç noktaları $a < b$ olan $I$ için $M_a f(x) = e^{2\pi i a x} f(x)$ modülasyonu ve Hilbert dönüşümü, @eq:hht-modulation eşitliğindeki gibi, şunu verir:
$$ S_I = \frac i2 \big( M_a H M_{-a} - M_b H M_{-b} \big) . $$ {#eq:hlp-interval}
@thm:hht-riesz gereğince sağ taraf $1 < p < \infty$ için $L^p(\mathbb{R})$ üzerinde sınırlı bir operatördür ve $S_I$'yı orada tanımlar. Bir aralık listesi için, listenin tümünde geçerli tek bir sınır gerekir. $M_a$ çarpanları ne $|f|$'yi ne de $|Hf|$'yi değiştirir, dolayısıyla bütün aralıklar aynı $H$ operatörüne götürür.

::: lemma lem:hlp-intervals (Bir aralık listesi) {lean="none: new; Mathlib has no bound for the Hilbert transform on Lp"}
$1 < p < \infty$ olsun. Öyle bir $C_p$ vardır ki bütün sınırlı $I_1, \dots, I_N$ aralıkları ve bütün $f_1, \dots, f_N \in L^p(\mathbb{R})$ için
$$ \Big\lVert \Big( \sum_{j=1}^N |S_{I_j} f_j|^2 \Big)^{1/2} \Big\rVert_p \le C_p \Big\lVert \Big( \sum_{j=1}^N |f_j|^2 \Big)^{1/2} \Big\rVert_p . $$ {#eq:hlp-intervals}
:::

::: proof
$a_j < b_j$, $I_j$'nin uç noktaları olsun. @eq:hlp-interval gereğince $|S_{I_j} f_j| \le \frac12 |H M_{-a_j} f_j| + \frac12 |H M_{-b_j} f_j|$'dir. $T = H$ ile @prop:hlp-marcinkiewicz-zygmund önermesini $(M_{-a_j} f_j)_j$ listesine, sonra $(M_{-b_j} f_j)_j$ listesine uygularız. İki durumda da @eq:hlp-marcinkiewicz-zygmund eşitsizliğinin sağ tarafı @eq:hlp-intervals eşitsizliğininkidir. Demek ki $H$'nin $N_p$ normuyla $C_p = \frac{B_p}{A_p} N_p$ yeter.
:::

::: theorem thm:hlp-sharp (Keskin parçalar) {lean="none: new; Mathlib has no bound for the Hilbert transform on Lp"}
$1 < p < \infty$ olsun ve $j \in \mathbb{Z}$ için $D_j$, $L^p(\mathbb{R})$ üzerinde sembolü $1_{\{2^j \le |\xi| < 2^{j+1}\}}$ olan operatör olsun. Şunu sağlayan $c_p, C_p > 0$ vardır:
$$ c_p \lVert f \rVert_p \le \Big\lVert \Big( \sum_{j \in \mathbb{Z}} |D_j f|^2 \Big)^{1/2} \Big\rVert_p \le C_p \lVert f \rVert_p \qquad (f \in L^p(\mathbb{R})) . $$ {#eq:hlp-sharp}
:::

$D_j$ operatörü yalnızca $\Delta_j f$'yi ve $\Delta_{j+1} f$'yi görür, dolayısıyla keskin kesimler, büyüklüğünü bildiğimiz bir listeye etki eder.

::: proof
*Üst sınır.* $2^j \le |\xi| < 2^{j+1}$ için $\Delta_j$ ve $\Delta_{j+1}$'in sembollerinin toplamı @eq:hlp-telescope gereğince $1$'dir. Demek ki $f \in L^2 \cap L^p$ için $D_j f = D_j (\Delta_j f + \Delta_{j+1} f)$'dir ve bütün bu operatörler $L^p$ üzerinde sınırlı olduğundan bu $f \in L^p$ için de geçerlidir. $D_j$ operatörü iki aralık için $S_I$'ların bir toplamıdır. $|j| \le J$ için @lem:hlp-intervals lemmasından şunu elde ederiz:
$$ \Big\lVert \Big( \sum_{|j| \le J} |D_j f|^2 \Big)^{1/2} \Big\rVert_p \le 2 C_p \Big\lVert \Big( \sum_{|j| \le J} |\Delta_j f + \Delta_{j+1} f|^2 \Big)^{1/2} \Big\rVert_p \le 4 C_p \lVert Sf \rVert_p , $$
ve @thm:hlp-littlewood-paley sağ tarafı sınırlar. $J \to \infty$ alın.

*Alt sınır.* $D f$, @eq:hlp-sharp içindeki karekök olsun. $f \in L^2 \cap L^p$ olsun ve $h$, ölçüsü sonlu bir kümenin dışında $0$ olan bir basit fonksiyon olsun. Sembollerin destekleri ayrıktır ve bütün $\xi \ne 0$'ları örter, dolayısıyla Plancherel teoremi şunu verir:
$$ \int f \, \overline{h} \, dx = \sum_j \int D_j f \, \overline{D_j h} \, dx , \qquad \Big| \int f \, \overline{h} \, dx \Big| \le \int Df \, Dh \, dx \le \lVert Df \rVert_p \, C_{p'} \lVert h \rVert_{p'} . $$
@lem:hip-converse gereğince $\lVert f \rVert_p \le C_{p'} \lVert Df \rVert_p$'dir. $f \in L^p$ için, $L^p$'de $f_i \to f$ olan $f_i \in L^2 \cap L^p$ alın. O zaman
$$ \lVert f_i \rVert_p \le C_{p'} \lVert Df_i \rVert_p \le C_{p'} \lVert Df \rVert_p + C_{p'} C_p \lVert f_i - f \rVert_p , $$
çünkü $Df_i \le Df + D(f_i - f)$'dir. $i \to \infty$ için iddia çıkar.
:::

$p = 1$ için üst sınır geçersizdir ve tek bir $D_0 f$ parçasının bile normu sonsuz olabilir (@exr:hlp-sharp-endpoint). $n \ge 2$ olmak üzere $\mathbb{R}^n$'de sembolü $1_{\{1 \le |\xi| < 2\}}$ olan operatör yalnızca $p = 2$ için $L^p$ üzerinde sınırlıdır (Bölüm 12).

::: remark rem:hlp-rubio (Keyfî aralıklar)
$I_1, I_2, \dots$, $\mathbb{R}$'nin herhangi ayrık aralıkları ve $2 \le p < \infty$ olsun. Rubio de Francia'nın teoremi,
$$ \Big\lVert \Big( \sum_j |S_{I_j} f|^2 \Big)^{1/2} \Big\rVert_p \le C_p \lVert f \rVert_p \qquad (f \in L^p(\mathbb{R})) $$ {#eq:hlp-rubio}
eşitsizliğinin aralıklara bağlı olmayan bir sabitle geçerli olduğunu söyler [@rubiodefrancia1985]. $p = 2$ için bu, Plancherel teoremidir. @exr:hlp-arbitrary-intervals bunu $[j, j + 1)$ aralıkları için ispatlar ve $1 < p < 2$ için yanlış olduğunu gösterir.
:::

::: check chk:hlp-sharp
1. $I = [a, \infty)$ için $S_I$'yı $H$ ile yazın ve formülü semboller üzerinde kontrol edin.
2. @eq:hlp-rubio eşitsizliğinin $p = 2$ için genel olarak neden bir alt sınırı yoktur? Ne zaman vardır?
3. @thm:hlp-sharp teoreminin ispatının hangi adımı, sembolleri $1_{[j, j+1)}$ olan parçalar için bozulur?
:::
