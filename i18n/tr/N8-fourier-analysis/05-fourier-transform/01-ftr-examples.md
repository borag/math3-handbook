---
title: "Serilerden integrallere"
source: content/N8-fourier-analysis/05-fourier-transform/01-ftr-examples.md
source_hash: "28151866"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f$, $\mathbb{R}$ üzerinde integrallenebilir ve $L > 0$ olsun. $[-\frac{L}{2}, \frac{L}{2}]$ üzerinde $f$'nin $L$ periyotlu serisinin katsayıları şunlardır:
$$ c_n = \frac{1}{L} \int_{-L/2}^{L/2} f(x) \, e^{-2\pi i n x / L} \, dx , \qquad n \in \mathbb{Z} . $$
$L = 2\pi$ için bunlar @def:fser-fourier-coefficient tanımındaki $\hat f(n)$ katsayılarıdır. Gerçek $\xi$ için $F_L(\xi) = \int_{-L/2}^{L/2} f(x) e^{-2\pi i x \xi} \, dx$ yazın. O zaman $L c_n = F_L(\frac{n}{L})$ olur ve biçimsel olarak, $|x| < \frac{L}{2}$ için seri şöyledir:
$$ f(x) = \sum_{n \in \mathbb{Z}} F_L\Big(\frac{n}{L}\Big) \, e^{2\pi i (n/L) x} \, \frac{1}{L} . $$ {#eq:ftr-riemann-sum}

Sağ taraf, adımı $\frac{1}{L}$ olan bir Riemann toplamıdır. $L \to \infty$ iken $F_L$, $f(x) e^{-2\pi i x \xi}$ fonksiyonunun bütün doğru üzerindeki integraline yakınsar ve toplam, bu fonksiyon ile $e^{2\pi i x \xi}$ çarpımının bütün $\xi$'ler üzerinden integralini akla getirir. $f(x) = e^{-|x|}$ için ikisi de açık biçimde bellidir. @ex:ftr-four örneğinin 2. maddesindeki hesap, $[0, \infty)$ yerine $[0, \frac{L}{2}]$ üzerinde yapılınca şunu verir:
$$ L c_n = \big( 1 - (-1)^n e^{-L/2} \big) \, \frac{2}{1 + 4\pi^2 \xi^2} , \qquad \xi = \frac{n}{L} , $$
bu, $1 - (-1)^n e^{-L/2}$ çarpanı farkıyla @fig:ftr-opening içindeki eğridir. Fourier integrale, toplamlar ile integraller arasında benzer bir geçişle ulaştı. Kısım 5.6, @eq:ftr-riemann-sum eşitliğindeki limiti bir teoreme dönüştürür.

::: definition def:ftr-fourier-transform (Fourier dönüşümü)
$f \in L^1(\mathbb{R}^n)$ olsun. $\mathbb{R}^n$ üzerindeki şu fonksiyona $f$'nin **Fourier dönüşümü** (Fourier transform) denir:
$$ \hat f(\xi) = \int_{\mathbb{R}^n} f(x) \, e^{-2\pi i x \cdot \xi} \, dx , \qquad \xi \in \mathbb{R}^n , $$ {#eq:ftr-transform}
burada $x \cdot \xi = x_1 \xi_1 + \dots + x_n \xi_n$'dir.
:::

::: lean def:ftr-fourier-transform
:::

$|e^{-2\pi i x \cdot \xi}| = 1$ olduğundan integral her $\xi$ için mutlak yakınsar. $\xi$ değişkeni frekanstır ve $\hat f(\xi)$, $f$ fonksiyonunun $e^{2\pi i x \cdot \xi}$ dalgasından ne kadar içerdiğini ölçer. Hemen her yerde eşit olan fonksiyonların dönüşümleri aynıdır. Bir $A$ kümesinin gösterge fonksiyonunu $\mathbf{1}_A$ ile gösteririz.

::: example ex:ftr-four (Dört dönüşüm)
1. $f = \mathbf{1}_{[-1/2, 1/2]}$ olsun. O zaman $\hat f(0) = 1$'dir ve $\xi \ne 0$ için şu geçerlidir:
$$ \hat f(\xi) = \int_{-1/2}^{1/2} e^{-2\pi i x \xi} \, dx = \frac{e^{\pi i \xi} - e^{-\pi i \xi}}{2\pi i \xi} = \frac{\sin \pi \xi}{\pi \xi} . $$
2. $f(x) = e^{-|x|}$ olsun. Doğrunun iki yarısı birbirinin eşleniği olan integraller verir, dolayısıyla şu geçerlidir:
$$ \hat f(\xi) = 2 \operatorname{Re} \int_0^\infty e^{-(1 + 2\pi i \xi) x} \, dx = 2 \operatorname{Re} \frac{1}{1 + 2\pi i \xi} = \frac{2}{1 + 4\pi^2 \xi^2} . $$
3. $f(x) = e^{-\pi x^2}$ olsun. O zaman $\hat f(\xi) = e^{-\pi \xi^2}$ olur, dolayısıyla $f$ kendi dönüşümüdür. Bunu Kısım 5.4 ispatlar.
4. $f(x) = \frac{1}{\pi (1 + x^2)}$, yani Cauchy yoğunluğu olsun. $a = -2\pi \xi$ ile @ex:res-cauchy-fourier gereğince şu geçerlidir:
$$ \hat f(\xi) = \frac{1}{\pi} \int_{-\infty}^{\infty} \frac{e^{-2\pi i x \xi}}{1 + x^2} \, dx = e^{-2\pi |\xi|} . $$
:::

@fig:ftr-pairs içindeki resim dört çifti gösteriyor. Her dönüşümün $0$'daki değeri fonksiyonun integralidir: $1$, $2$, $1$ ve $1$. 2 ve 4. maddelerin dönüşümleri, ölçekleme farkıyla, 4 ve 2. maddelerin fonksiyonlarıdır; bu, Kısım 5.6'nın ispatladığı simetrinin ilk belirtisidir.

::: figure fig:ftr-pairs {fig=n8-ftr-pairs width=0.95}
$[-3, 3]$ üzerinde dört $f$ fonksiyonu (düz çizgi) ve $\hat f$ dönüşümleri (kesikli çizgi). (a) $[-\frac12, \frac12]$'nin gösterge fonksiyonu ve $\frac{\sin \pi \xi}{\pi \xi}$. (b) $e^{-|x|}$ ve $\frac{2}{1 + 4\pi^2 \xi^2}$. (c) $e^{-\pi x^2}$; kendi dönüşümü olduğundan iki eğri çakışır. (d) $\frac{1}{\pi (1 + x^2)}$ Cauchy yoğunluğu ve $e^{-2\pi |\xi|}$.
:::

Gösterge fonksiyonunun sıçraması, dönüşümünün $\frac{1}{|\xi|}$ gibi yavaş azalmasında görülür. $e^{-|x|}$ fonksiyonunun köşesi $\frac{1}{\xi^2}$ azalmasını, pürüzsüz Gauss fonksiyonu ise her kuvvetten hızlı azalan bir dönüşüm verir. Çember üzerinde bu, Kısım 1.4'ün kuralıdır; Kısım 5.3 onu $\mathbb{R}^n$ üzerinde ispatlar.

Üsteki $2\pi$ sabiti bir seçimdir. N5, $\int f(x) e^{-i \xi x} \, dx$ biçimindeki integralleri hesapladı; bu, @eq:ftr-transform gösterimiyle $\hat f(\frac{\xi}{2\pi})$'dir. Örneğin @prop:res-gaussian-fourier, $\int e^{-x^2} e^{-i \xi x} \, dx = \sqrt{\pi} \, e^{-\xi^2/4}$ verir. $g(x) = e^{-x^2}$ ile bu, $\eta = \frac{\xi}{2\pi}$ olmak üzere $\hat g(\eta) = \sqrt{\pi} \, e^{-\pi^2 \eta^2}$ demektir. Olasılık $\int e^{itx} f(x) \, dx = \hat f(-\frac{t}{2\pi})$ integralini kullanır ve Kısım 5.8 ikisi arasında bağ kurar. @eq:ftr-transform seçimi, Stein ile Shakarchi'nin ve Mathlib'in seçimidir. Ters çevirme formülünün önüne hiçbir sabit koymaz ve $e^{-\pi x^2}$ fonksiyonunu kendi dönüşümü yapar.

N5, Bölüm 6'nın notları, oradaki Fourier integrallerinin, dönüşümün genel olarak incelendiği N8'de geri döneceğini söylemişti. @ex:ftr-four örneğinin 3 ve 4. maddeleri bunların ikisidir ve Kısım 5.7, kutuyu ters çevirmek için Dirichlet integralini kullanır.

::: check chk:ftr-examples
1. $\mathbf{1}_{[0, 1]}$'in dönüşümünü hesaplayın ve $0$'daki değerini kontrol edin.
2. @prop:res-gaussian-fourier önermesini kullanarak $e^{-x^2}$ fonksiyonunun dönüşümünü @eq:ftr-transform gösterimiyle yazın ve $0$'daki değerini @thm:gaussian-integral ile karşılaştırarak kontrol edin.
3. $L = 4$ iken $1 - (-1)^n e^{-L/2}$ çarpanı, $n$ çift sayıysa $0.8647$'dir. $n$ tek sayıysa kaçtır ve @fig:ftr-opening içindeki noktalar neden sırayla eğrinin altında ve üstünde yer alır?
:::
