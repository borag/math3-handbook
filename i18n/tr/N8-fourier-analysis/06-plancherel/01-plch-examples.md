---
title: "İki integral"
source: content/N8-fourier-analysis/06-plancherel/01-plch-examples.md
source_hash: "c955325e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 5, $\chi = \mathbf{1}_{[-1/2, 1/2]}$ kutusunun ve $e^{-|x|}$ fonksiyonunun dönüşümlerini hesapladı (@ex:ftr-four).

Kutu için $\hat \chi(\xi) = \frac{\sin \pi \xi}{\pi \xi}$'dir. @sec:ftr-table, $\max(1 - |x|, 0)$ üçgenini $\chi * \chi$ olarak yazdı ve Fourier ters çevirme teoremini $x = 0$'da uyguladı. Sonuç @eq:ftr-sinc-square eşitliğiydi, yani
$$ \int_{-\infty}^{\infty} \Big( \frac{\sin \pi \xi}{\pi \xi} \Big)^2 d\xi = 1 = \int_{-\infty}^{\infty} \chi(x)^2 \, dx . $$ {#eq:plch-box}

$e^{-|x|}$ fonksiyonunun dönüşümü $\frac{2}{1 + 4\pi^2 \xi^2}$'dir ve $\int e^{-2|x|} \, dx = 1$'dir. Önce $t = 2\pi \xi$, sonra $t = \tan u$ değişken değişikliği şunu verir:
$$ \int_{-\infty}^{\infty} \frac{4 \, d\xi}{(1 + 4\pi^2 \xi^2)^2} = \frac{2}{\pi} \int_{-\infty}^{\infty} \frac{dt}{(1 + t^2)^2} = \frac{2}{\pi} \int_{-\pi/2}^{\pi/2} \cos^2 u \, du = 1 . $$ {#eq:plch-exp}
Demek ki $\int \frac{d\xi}{(1 + 4\pi^2 \xi^2)^2} = \frac14$'tür. İki örnekte de $\lVert \hat f \rVert_2 = \lVert f \rVert_2$'dir. Fourier serileri için bu, Bölüm 3'ün Parseval özdeşliğidir (@thm:ltwo-parseval-fejer). Kısım 6.2 bunu doğru üzerinde her Schwartz fonksiyonu için ispatlar.

## $L^2$'de olup $L^1$'de olmayan bir fonksiyon

$s(0) = 1$ olmak üzere $s(x) = \frac{\sin \pi x}{\pi x}$ olsun. $s(x)^2 \le \min(1, \frac{1}{\pi^2 x^2})$ olduğundan $s$ fonksiyonu $L^2(\mathbb{R})$'dedir ve @eq:plch-box gereğince $\int s^2 = 1$'dir. Bu fonksiyon integrallenebilir değildir. $k \ge 1$ ve $x \in [k, k+1]$ için $|s(x)| \ge \frac{|\sin \pi x|}{\pi (k + 1)}$ ve $\int_k^{k+1} |\sin \pi x| \, dx = \frac{2}{\pi}$'dir. Demek ki şu geçerlidir:
$$ \int_0^N |s(x)| \, dx \ge \frac{2}{\pi^2} \sum_{k=1}^{N-1} \frac{1}{k + 1} , $$
ve harmonik seri ıraksar. Sayısal olarak $\int_{-R}^{R} |s|$, $R = 10$, $100$ ve $1000$ için $2.1057$, $3.0389$ ve $3.9721$'dir. $R$'nin $10$ katına her çıkışı integrale yaklaşık $\frac{4}{\pi^2} \ln 10 = 0.9332$ ekler.

Demek ki $\int s(x) e^{-2\pi i x \xi} \, dx$ integrali hiçbir $\xi$ için mutlak yakınsamaz ve @def:ftr-fourier-transform $s$'nin dönüşümünü tanımlamaz. Yine de @prop:ftr-dirichlet-integral kutuyu ters çevirdi: $s(x) e^{2\pi i x \xi}$'nin $[-R, R]$ üzerindeki integralleri, $|\xi| \ne \frac12$ için $\chi(\xi)$'ye yakınsar. $s$ çift fonksiyon olduğundan aynısı $e^{-2\pi i x \xi}$ için de geçerlidir. $s$'nin dönüşümünün $\chi$ olması beklenir.

$s_R = s \, \mathbf{1}_{[-R, R]}$ olsun; bu fonksiyon integrallenebilirdir. $s(x) e^{-2\pi i x \xi}$'nin tek kısmının integrali $0$'dır ve $\sin \pi x \cos 2\pi x \xi = \frac12 \big( \sin \pi (1 + 2\xi) x + \sin \pi (1 - 2\xi) x \big)$'tir. $\operatorname{Si}(y) = \int_0^y \frac{\sin t}{t} \, dt$ tek fonksiyon olmak üzere gerçek $a$ için $\int_{-R}^{R} \frac{\sin \pi a x}{\pi x} \, dx = \frac{2}{\pi} \operatorname{Si}(\pi a R)$'dir ve şu elde edilir:
$$ \hat s_R(\xi) = \frac{1}{\pi} \Big( \operatorname{Si}\big(\pi R (1 + 2\xi)\big) + \operatorname{Si}\big(\pi R (1 - 2\xi)\big) \Big) . $$ {#eq:plch-truncated}

$R \to \infty$ iken, Dirichlet integrali gereğince $\operatorname{Si}(\pi R (1 \pm 2\xi))$ ifadesi $\pm\frac{\pi}{2}$'ye ya da $0$'a yakınsar ve her $\xi \ne \pm\frac12$ noktasında $\hat s_R \to \chi$ olur. @fig:plch-truncation içindeki resmin gösterdiği gibi, yakınsaklık düzgün değildir: Bölüm 2'deki Fourier serilerinde olduğu gibi (@thm:fejr-gibbs), sıçramanın yakınındaki tepe $1$'e değil, $\frac12 + \frac{1}{\pi} \operatorname{Si}(\pi) = 1.0895$'e yakınsar. $L^2$'deki uzaklık daha iyi davranır. @eq:plch-truncated eşitliğinden hesaplanınca $R = 2$, $8$ ve $32$ için $\lVert \hat s_R - \chi \rVert_2 = 0.2237$, $0.1125$ ve $0.0563$ bulunur. Kısım 6.3, bu uzaklığın $\lVert s - s_R \rVert_2$'ye eşit olduğunu gösterir ve bu $0$'a yakınsar.

::: figure fig:plch-truncation {fig=n8-plch-truncation width=0.95}
$\frac{\sin \pi x}{\pi x}$'in $[-R, R]$'ye kesilmiş hâllerinin $R = 2$ ve $R = 8$ için $\hat s_R$ dönüşümleri ve kesikli çizgiyle $\chi$ kutusu. $\xi = \pm \frac12$ yakınında kutuyu aşarlar; $R = 8$ için tepe $1.0962$'dir ve $\xi = 0.4375$'tedir.
:::

## Bölümün planı

Kısım 6.2, Schwartz fonksiyonları için $\lVert \hat f \rVert_2 = \lVert f \rVert_2$ olduğunu ispatlar. Kısım 6.3, dönüşümü $L^2(\mathbb{R}^n)$'ye genişletir; orada $s$'nin dönüşümü $\chi$'dir. Kısım 6.4-6.7, Hermite fonksiyonlarını, çarpımları, Hilbert dönüşümünü ve $p \ne 2$ için $L^p$'yi ele alır.

::: check chk:plch-examples
1. $e^{-|x|}$, $L^1(\mathbb{R})$'de ve $L^2(\mathbb{R})$'de midir? $\frac{1}{1 + |x|}$ için ne söylenebilir?
2. @eq:plch-truncated eşitliğinden $\hat s_R(0)$'ı ve $R \to \infty$ iken limitini bulun.
3. $R = 32$ için $\lVert \hat s_R - \chi \rVert_2$ neden $R = 8$ için aldığı değerin yarısına yakındır?
:::
