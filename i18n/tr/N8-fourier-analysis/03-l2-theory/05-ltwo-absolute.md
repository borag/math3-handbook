---
title: "Mutlak yakınsak Fourier serileri"
source: content/N8-fourier-analysis/03-l2-theory/05-ltwo-absolute.md
source_hash: "87b1acbf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sum_n |\hat f(n)| < \infty$ iken Fourier serisi, hemen her yerde $f$'ye eşit olan sürekli bir fonksiyona düzgün yakınsar (@thm:fser-absolute-convergence). Böyle $f$'ler bir cebir oluşturur. $\sum |\hat f(n)|$ ve $\sum |\hat g(n)|$ sonlu ise $fg$'nin katsayıları
$$ \widehat{fg}(n) = \sum_{m \in \mathbb{Z}} \hat f(m) \, \hat g(n - m) , \qquad \sum_n |\widehat{fg}(n)| \le \sum_m |\hat f(m)| \sum_k |\hat g(k)| , $$
eşitliğini ve eşitsizliğini sağlar; bu, $f$ ve $g$ fonksiyonları $L^2(\mathbb{T})$ içinde olduğundan, @exr:ltwo-polarized alıştırmasının 2. maddesinden çıkar (@exr:ltwo-algebra). $\sum_n |\hat f(n)|$ normuyla bu, N7 Bölüm 11'in bir Banach cebiri olarak incelediği Wiener cebiridir.

@thm:ltwo-sobolev-embedding, $s > \frac12$ için $H^s(\mathbb{T})$'yi Wiener cebirinin içine yerleştirir. Süreklilik yetmez: Fourier serisi bir noktada ıraksayan sürekli fonksiyonlar vardır (@thm:fejr-divergent) ve bunlar için $\sum |\hat f(n)| < \infty$ olamaz. Türevler kullanılmadan ifade edilen bir pürüzsüzlük koşulu, Hölder sürekliliğidir (@def:mcont-holder). $f$, $2\pi$ periyotlu bir fonksiyon olarak okunmak üzere, bütün gerçek $x, y$ sayıları için $|f(x) - f(y)| \le C |x - y|^{\alpha}$ ise çember üzerindeki $f$ fonksiyonuna $\alpha$ mertebesinden Hölder sürekli deriz.

::: theorem thm:ltwo-bernstein (Mutlak yakınsaklık üzerine Bernstein teoremi) {lean="none: Mathlib has no Bernstein theorem on absolute convergence for Hölder functions"}
$\frac12 < \alpha \le 1$ olsun ve $f$, çember üzerinde $C$ sabitiyle $\alpha$ mertebesinden Hölder sürekli olsun. O zaman $\sum_{n \in \mathbb{Z}} |\hat f(n)| < \infty$ olur ve $f$'nin Fourier serisi $f$'ye mutlak ve düzgün yakınsar.
:::

Bu teoreme **mutlak yakınsaklık üzerine Bernstein teoremi** (Bernstein's theorem on absolute convergence) denir [@bernstein1914]. İspat, $2^j \le |n| < 2^{j+1}$ dyadik blokları üzerindeki katsayıların enerjisini Parseval özdeşliğiyle sınırlar, sonra Cauchy-Schwarz eşitsizliğiyle enerjiden mutlak değerlerin toplamına geçer.

::: proof
$h > 0$ için $g_h(\theta) = f(\theta + h) - f(\theta - h)$ olsun. O zaman her yerde $|g_h| \le C (2h)^{\alpha}$ ve $\hat g_h(n) = (e^{inh} - e^{-inh}) \hat f(n) = 2 i \sin(nh) \hat f(n)$ olur. Parseval özdeşliği şunu verir:
$$ \sum_{n \in \mathbb{Z}} 4 \sin^2(nh) \, |\hat f(n)|^2 = \lVert g_h \rVert_2^2 \le C^2 (2h)^{2\alpha} . $$

$j \ge 0$ sabit olsun ve $B_j$, $2^j \le |n| < 2^{j+1}$ olan $n$'lerin kümesi olsun. $h = \pi / 2^{j+2}$ alın. $n \in B_j$ için $|n| h$, $[\frac{\pi}{4}, \frac{\pi}{2})$ aralığındadır, dolayısıyla $\sin^2(nh) \ge \frac12$ olur. Yalnızca bu $n$'leri tutarsak
$$ \sum_{n \in B_j} |\hat f(n)|^2 \le \frac{C^2}{2} \Big( \frac{\pi}{2^{j+1}} \Big)^{2\alpha} . $$

$B_j$ bloğunun $2^{j+1}$ elemanı vardır, dolayısıyla Cauchy-Schwarz eşitsizliği şunu verir:
$$ \sum_{n \in B_j} |\hat f(n)| \le 2^{(j+1)/2} \Big( \sum_{n \in B_j} |\hat f(n)|^2 \Big)^{1/2} \le \frac{C \pi^{\alpha}}{\sqrt 2} \, 2^{(j+1)(1/2 - \alpha)} . $$
$\alpha > \frac12$ olduğundan sağ taraf $j$'ye göre, oranı $2^{1/2 - \alpha} < 1$ olan bir geometrik seridir. $j \ge 0$ üzerinden toplamak ve $|\hat f(0)|$'ı eklemek $\sum_n |\hat f(n)| < \infty$ verir. $f$ sürekli olduğundan, @thm:fser-absolute-convergence gereğince seri her yerde $f$'ye yakınsar.
:::

$\frac12$ üssü küçültülemez [@katznelson2004, Bölüm I]. $P_k$ Rudin-Shapiro polinomunun $0, \dots, 2^k - 1$ indislerinde $\pm 1$'e eşit $2^k$ katsayısı vardır ve supremumu en çok $2^{(k+1)/2}$'dir. Demek ki $e^{i 2^k \theta} P_k(\theta)$'nın $2^k$ katsayısı, $B_k$ bloğunun pozitif indislerindedir. $f = \sum_{k \ge 0} 2^{-k} e^{i 2^k \theta} P_k$ olsun. $m$ dereceli $p$ trigonometrik polinomları için $\lVert p' \rVert_\infty \le m \lVert p \rVert_\infty$ olan Bernstein eşitsizliği terimlerin türevlerini sınırlar. Bununla $f$, $\frac12$ mertebesinden Hölder sürekli olur, oysa $\sum |\hat f(n)| = \sum_k 1 = \infty$'dur.

$[-\pi, \pi]$ üzerindeki $f(\theta) = |\theta|^{0.6}$ fonksiyonu, $|x^{0.6} - y^{0.6}| \le |x - y|^{0.6}$ olduğundan (@ex:mcont-powers), $0.6$ mertebesinden Hölder süreklidir. $0$'da türevi yoktur. Katsayıları $|n|^{-1.6}$ mertebesindedir, dolayısıyla ancak ve ancak $s < 1.1$ ise $H^s(\mathbb{T})$ içindedir ve @thm:ltwo-sobolev-embedding de uygulanabilir. $n \ne 0$ için bir kısmi integrasyon
$$ \hat f(n) = -\frac{0.6}{\pi n} \int_0^{\pi} \theta^{-0.4} \sin(n\theta) \, d\theta < 0 , $$
verir, çünkü $\theta^{-0.4}$ azalır ve integral, işaretleri almaşık, büyüklükleri azalan lobların toplamıdır. $\theta = 0$'da seri $\sum_n \hat f(n) = f(0) = 0$ verir, dolayısıyla
$$ \sum_{n \in \mathbb{Z}} |\hat f(n)| = 2 \hat f(0) = \frac{2}{2\pi} \int_{-\pi}^{\pi} |\theta|^{0.6} \, d\theta = \frac{\pi^{0.6}}{0.8} \approx 2.4843 . $$
@fig:ltwo-holder içindeki resim bu kısmi toplamları kare dalganın $\frac{2}{\pi} \log N$ gibi büyüyen kısmi toplamlarıyla karşılaştırır.

::: figure fig:ltwo-holder {fig=n8-ltwo-holder width=0.95}
(a) $[-\pi, \pi]$ üzerinde, $0.6$ mertebesinden Hölder sürekli olan $|\theta|^{0.6}$ fonksiyonu. (b) $1000$'e kadar olan $N$'ler için, logaritmik bir $N$ ekseninde, $\sum_{|n| \le N} |\hat f(n)|$ kısmi toplamları. $|\theta|^{0.6}$ için bunlar artarak $\pi^{0.6}/0.8 \approx 2.4843$'e (kesikli çizgi) yakınsar. Kare dalga için sınırsız olarak, $\frac{2}{\pi} \log N$ gibi büyürler.
:::

Wiener cebirinin, Wiener'in Tauber türü teoremler üzerine çalışmasında ispatladığı bir terslik özelliği vardır [@wiener1932]. $\sum |\hat f(n)| < \infty$ ve her $\theta$ için $f(\theta) \ne 0$ ise $1/f$'nin de mutlak yakınsak bir Fourier serisi vardır. Buna Wiener lemması denir. $1/f$'nin katsayıları için $\hat f(n)$'ler cinsinden sonlu bir formül yoktur, dolayısıyla doğrudan bir kestirim elde edilemez. Gelfand'ın ispatı [@gelfand1941], Wiener cebirinin maksimal ideallerini bulur; bunlar noktalarda değer alma dönüşümleridir. İspat N7 Bölüm 11'de verilir. @exr:ltwo-wiener-inverse alıştırması lemmayı $2 + \cos \theta$ için kontrol eder.

::: check chk:ltwo-absolute
1. $e_1 \cdot (1 + e_{-1})$'in katsayılarını evrişim formülüyle hesaplayın ve çarpımı açarak kontrol edin.
2. Üçgen dalga $1$ mertebesinden Hölder süreklidir. @thm:ltwo-bernstein onun için ne verir, $|\hat f(n)| = \frac{2}{\pi n^2}$ formülü ne verir?
3. @thm:ltwo-bernstein teoreminin hangi varsayımı kare dalga için bozulur?
:::
