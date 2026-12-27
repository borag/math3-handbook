---
title: "Alıştırmalar"
source: content/N13-harmonic-analysis/01-maximal-function/exercises.md
source_hash: "73ee3dc4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hmx-two-blocks {level=1}
$f$, doğru üzerinde $[0, 1] \cup [2, 3]$'ün gösterge fonksiyonu olsun. $Mf(\frac74) = \frac35$ ve $\widetilde{M}f(\frac74) = \frac45$ olduğunu gösterin.
:::

::: exercise exr:hmx-root {level=1}
$\mathbb{R}$ üzerinde $f(x) = |x|^{-1/2}$ olsun. $d_f$'yi ve $\lVert f \rVert_{2,\infty}$'u bulun. Hangi $p$'ler için $f \in L^p(\mathbb{R})$'dir?
:::

::: exercise exr:hmx-dyadic-block {level=1}
Doğru üzerinde $f = 1_{[0, 1/8)}$ olsun. $M_d f$'yi, $\{M_d f > \frac14\}$ kümesini ve $\frac14$ yüksekliğindeki durma küplerini bulun. Kümenin uzunluğunu zayıf sınırla karşılaştırın.
:::

::: exercise exr:hmx-half-line {level=1}
$f \in L^1(\mathbb{R})$, $(-\infty, 0)$ üzerinde $0$ olsun. $(-\infty, 0)$ üzerinde $M_d f = 0$ olduğunu gösterin. $\mathbb{R}^n$'nin hangi dyadik küpleri, verilen bir $x$ noktasını içerir ve bütün koordinatların $\ge 0$ olduğu kümeyle kesişir?
:::

::: exercise exr:hmx-holder {level=2}
$0 < \gamma \le 1$ olsun ve $f$, $\mathbb{R}^n$ üzerinde, bütün $x, y$ için $|f(x) - f(y)| \le L |x - y|^\gamma$ olan sınırlı bir fonksiyon olsun. $Mf$'nin aynı eşitsizliği aynı $L$ ile sağladığını gösterin.
:::

::: exercise exr:hmx-kolmogorov {level=2}
Kolmogorov eşitsizliğini, @prop:hmx-kolmogorov, ispatlayın.
:::

::: exercise exr:hmx-weak-complete {level=2}
$1 < p < \infty$ ve $\mu$ σ-sonlu olsun. $f \in L^{p,\infty}(\mu)$ için $N(f)$, $0 < \mu(E) < \infty$ olan bütün ölçülebilir $E$'ler üzerinden $\mu(E)^{-1/p'} \int_E |f| \, d\mu$'nün supremumu olsun. $\lVert f \rVert_{p,\infty} \le N(f) \le p' \lVert f \rVert_{p,\infty}$ olduğunu, $N$'nin bir norm olduğunu ve $L^{p,\infty}(\mu)$'nün $N$ altında tam olduğunu gösterin.
:::

::: exercise exr:hmx-log {level=2}
$\mathbb{R}$ üzerinde $f(x) = \log |x|$ ve $g = f \, 1_{[-1, 1]}$ olsun. Her $x$ için $Mf(x) = \infty$ olduğunu gösterin. Her $x \ne 0$ için $Mg(x) < \infty$ ve $Mg(0) = \infty$ olduğunu gösterin.
:::

::: exercise exr:hmx-two-shifts {level=2}
$n = 1$ olsun ve $\mathcal{D}^{1/3}$, Kısım 1.4'ün, maksimal fonksiyonu $M^{1/3}$ olan kaydırılmış ızgarası olsun.

1. $f \in L^1_{\mathrm{loc}}(\mathbb{R})$ için her noktada $\widetilde{M}f \le 6 \max(M_d f, M^{1/3} f)$ olduğunu gösterin.
2. Tek bir ızgaranın yetmediğini gösterin. $\mathcal{D}$ için, her sınırlı $I$ aralığı ızgaranın, uzunluğu en çok $C|I|$ olan bir aralığının içinde olacak biçimde bir $C$ sabiti yoktur. Aynısı $\mathcal{D}^{1/3}$ için de doğrudur.
:::

::: exercise exr:hmx-dyadic-constant {level=3}
Doğru üzerinde $f = 1_{[0, 1)}$ ve $1 < p \le 2$ olsun. $\lVert M_d f \rVert_p^p$'yi hesaplayın. $\lVert M_d f \rVert_p \le C \lVert f \rVert_p$ içindeki en iyi $C$ sabitinin $C \ge \frac{1}{3(p - 1)}$'i sağladığı sonucunu çıkarın.
:::

::: exercise exr:hmx-rising-sun {level=3}
Doğan güneş lemmasını, @lem:hmx-rising-sun, ispatlayın.
:::

::: exercise exr:hmx-line-constant {level=3}
1. $I_1, \dots, I_m$ sınırlı açık aralıklar olsun. Bunların bazılarının birleşiminin hepsininkiyle aynı olduğunu ve hiçbir noktanın bunların üçünün içinde olmadığını gösterin.
2. $\widetilde{M}_\mu f(x)$, $|f|$'nin, $\mu(I) > 0$ olan sınırlı $I \ni x$ açık aralıkları üzerinde $\mu$ için ortalamalarının supremumu olmak üzere, doğru üzerindeki her $\mu$ Radon ölçüsü için $\mu\{\widetilde{M}_\mu f > \alpha\} \le \frac2\alpha \lVert f \rVert_{L^1(\mu)}$ olduğu sonucunu çıkarın.
:::

::: exercise exr:hmx-plane-measure {level=3}
Düzlem üzerinde, diskler üzerindeki merkezsiz maksimal fonksiyonun zayıf bir sınırının olmadığı sonlu bir $\mu$ ölçüsü bulun: bütün $f$ ve $\alpha$'lar için $\mu\{\widetilde{M}_\mu f > \alpha\} \le \frac{C}{\alpha} \lVert f \rVert_{L^1(\mu)}$ olan bir $C$ sabiti yoktur. Sonra $\sup_\alpha \alpha \, \mu\{\widetilde{M}_\mu f > \alpha\} = \infty$ olan tek bir $f \in L^1(\mu)$ fonksiyonu bulun.
:::

::: exercise exr:hmx-llogl-converse {level=3}
1. @eq:hmx-reverse ters eşitsizliğini $f$'nin $\alpha$ yüksekliğindeki durma küpleriyle ispatlayın.
2. $Q$, $|Q| = 1$ olan bir dyadik küp olsun ve $f$, $Q$'nun dışında $0$ ve $\lVert f \rVert_1 \le 1$ olsun. $\int_Q |f| \log^+ |f| \, dx \le 2^n \int_Q M_d f \, dx$ olduğunu gösterin.
:::

::: exercise exr:hmx-melas {level=4 source=melas2003}
$C$, doğru üzerinde merkezli maksimal fonksiyon için $|\{Mf > \alpha\}| \le \frac{C}{\alpha} \lVert f \rVert_1$ içindeki en iyi sabit olsun. $\frac32 \le C \le 2$ olduğunu gösterin. Melas, dört ondalık basamağa kadar, $C = \frac{11 + \sqrt{61}}{12} = 1.5675$ olduğunu ispatladı.
:::

::: exercise exr:hmx-dimension {level=4 source=stein1982}
$1 < p \le \infty$ olsun. $n$'ye değil $p$'ye bağlı bir $C$ sabiti bulunduğunu, bununla her $n$ ve her $f \in L^p(\mathbb{R}^n)$ için $\lVert Mf \rVert_p \le C \lVert f \rVert_p$ olduğunu gösterin. Küresel maksimal fonksiyon üzerine Stein teoremini ispatsız kullanın: $m \ge 3$ ve $p > \frac{m}{m-1}$ için, $|f|$'nin $\{y : |y - x| = s\}$ küreleri üzerindeki ortalamalarının $s > 0$ üzerinden supremumu, $L^p(\mathbb{R}^m)$ üzerinde sınırlı bir operatör tanımlar.
:::

::: exercise exr:hmx-compute {level=2 compute=true}
Doğru üzerindeki bir $f$ basamak fonksiyonu için $c(f) = \sup_\alpha \alpha \, |\{Mf > \alpha\}| / \lVert f \rVert_1$ olsun ve $\tilde{c}(f)$, $\widetilde{M}f$ için aynı sayı olsun. Desteği sınırlı olan her $f \ne 0$ için $c(f) \ge 1$ ve $\tilde{c}(f) = 2$ olduğunu gösterin. $c(f)$'yi rastgele tablolar için ve aralarındaki uzaklık $100$ olan $m$ hücrede değeri $1$ olan tablolar için hesaplayın, $m = 2, 5, 10, 20, 40$. @exr:hmx-melas alıştırmasının sabitine ne kadar yaklaşıyorsunuz?
:::

::: exercise exr:hmx-lean {level=2 lean=true}
$i, j, k, l$ tam sayılarıyla iki $[k 2^{-i}, (k+1) 2^{-i})$ ve $[l 2^{-j}, (l+1) 2^{-j})$ dyadik aralığının iç içe ya da ayrık olduğunu Lean'de ifade edin ve ispatlayın.
:::

::: lean exr:hmx-lean
:::

## Konuşalım

- Bir bloğun en büyük ortalamasının neden yalnızca $\frac1x$ gibi düştüğünü ve bunun $Mf$'nin integralini neden sonsuz yaptığını bir arkadaşınıza açıklayın.
- Bir grupta tartışın: bu bölümün ispatlarından hangileri bir küpün eşit ölçülü $2^n$ alt küpü olmasını kullanır, hangileri her ölçü için işler?
- Doğan güneş lemmasını bir çizimle öğretin. Gölgeleri ötekilere buldurun, sonra onları ölçün.
- Proje: $64$ çarpı $64$ hücreli bir tablonun güçlü maksimal fonksiyonu için, @eq:hmx-iterate ile ve tanımla, bir program yazın. İki sonucun oranı ne kadar büyüktür?
