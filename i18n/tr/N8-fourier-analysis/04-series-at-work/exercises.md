---
title: "Alıştırmalar"
source: content/N8-fourier-analysis/04-series-at-work/exercises.md
source_hash: "265c6ee2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fwrk-ellipse {level=1}
$z(\theta) = 2 \cos\theta + i \sin\theta$, yarı eksenleri $2$ ve $1$ olan elips olsun.

1. $z$'nin $c_n$ katsayılarını ve @eq:fwrk-area ile $A$ alanını bulun.
2. $\frac{1}{2\pi} \int_{-\pi}^{\pi} |z'|^2$'yi @eq:fwrk-area ile bulun ve Cauchy-Schwarz eşitsizliğiyle $L \le 2\pi \sqrt{5/2} = 9.93459$ olduğunu çıkarın. Bu neden bir eşitlik değildir?
3. Uzunluk $L = 9.68845$'tir. $4\pi A/L^2$'yi hesaplayın ve @thm:fwrk-isoperimetric teoremini kontrol edin.
:::

::: exercise exr:fwrk-third {level=1}
$\alpha = \frac13$ olsun. $N = 3, 6, 9, \dots$ ve her $k$ tam sayısı için $\frac1N \sum_{n=1}^{N} e^{2\pi i k n \alpha}$ ortalamalarını hesaplayın. @thm:fwrk-weyl-criterion teoreminin (3) koşulu hangi $k$'ler için bozulur? $n/3$'ün hiçbir kesir kısmını içermeyen, uzunluğu $\frac15$ olan bir aralık bulun.
:::

::: exercise exr:fwrk-cos3 {level=1}
Çember üzerinde ısı denkleminin $f(\theta) = \cos 3\theta$ olarak başlayan çözümünü bulun. En büyük değeri ne kadar süre sonra $0.01$'in altındadır? $\cos\theta$ başlangıcıyla karşılaştırın.
:::

::: exercise exr:fwrk-digit-seven {level=1}
$2^n$'nin $7$ rakamıyla başladığı $n \le N$ sayılarının oranının limitini bulun. $2^n$'nin ilk iki basamağının $12$ olduğu sayıların oranının limitini bulun.
:::

::: exercise exr:fwrk-deltoid {level=2}
$z(\theta) = 2 e^{i\theta} + e^{-2i\theta}$, üç sivri uçlu bir eğri olsun.

1. İşaretli alanını @eq:fwrk-area ile bulun.
2. $|z'(\theta)| = 4 |\sin \frac{3\theta}{2}|$ olduğunu gösterin ve $L$ uzunluğunu bulun.
3. $4\pi A/L^2$'yi hesaplayın. Hız vektörü sivri uçlarda sıfır olur. @thm:fwrk-isoperimetric teoreminin ispatının hangi adımı, sıfır olmayan bir hız vektörü gerektirir ve eşitsizlik burada neden yine de geçerlidir?
:::

::: exercise exr:fwrk-wirtinger-neumann {level=2}
$f$, $[0, \pi]$ üzerinde $C^1$ sınıfından ve $\int_0^\pi f = 0$ olsun. $f$'yi $2\pi$ periyotlu bir çift fonksiyona genişletin ve $\int_0^\pi f^2 \le \int_0^\pi (f')^2$ olduğunu gösterin. Eşitlik durumlarını bulun ve bunun yerine uçların $0$ olduğu @prop:fwrk-wirtinger-interval ile karşılaştırın.
:::

::: exercise exr:fwrk-squares {level=2}
Van der Corput'un fark teoremi şunu söyler: her $h \ge 1$ tam sayısı için $x_{n+h} - x_n$ dizisi $1$ modülünde düzgün dağılımlı ise $x_n$ de öyledir [@kuipers1974, Bölüm 1]. Bunu kabul edin.

1. İrrasyonel $\alpha$ için $n^2 \alpha$'nın $1$ modülünde düzgün dağılımlı olduğunu gösterin. @chk:fwrk-weyl sonucunu kullanın.
2. $p$, başkatsayısı irrasyonel olan $d$ dereceli bir gerçek polinom ise $p(n)$'nin $1$ modülünde düzgün dağılımlı olduğunu $d \ge 1$ üzerinden tümevarımla gösterin. Başlangıç durumunu ve tümevarım adımını ifade edin.
:::

::: exercise exr:fwrk-log {level=2}
$x_n = \log n$ doğal logaritma olsun. $c(N)$, $\log n - \lfloor \log n \rfloor$ kesir kısmı $[0, \frac12)$ içinde olan $n \le N$ sayılarının sayısı olsun.

1. $N = \lfloor e^M \rfloor$, $M = 1, 2, \dots$ boyunca $c(N)/N \to \frac{1}{1 + \sqrt e} = 0.37754$ olduğunu gösterin.
2. $N = \lfloor e^{M + 1/2} \rfloor$ boyunca $c(N)/N \to \frac{\sqrt e}{1 + \sqrt e} = 0.62246$ olduğunu gösterin. $\log n$'nin $1$ modülünde düzgün dağılımlı olmadığı sonucuna varın.
:::

::: exercise exr:fwrk-energy {level=2}
$f \in L^2(\mathbb{T})$ ve $u(\cdot, t) = H_t * f$ olsun.

1. Parseval özdeşliğiyle $\lVert u(\cdot, t) - \hat f(0) \rVert_2 \le e^{-t} \lVert f - \hat f(0) \rVert_2$ olduğunu gösterin.
2. $t > 0$ için $\frac{d}{dt} \lVert u(\cdot, t) \rVert_2^2 = -2 \lVert u_\theta(\cdot, t) \rVert_2^2$ olduğunu gösterin ve @thm:fwrk-wirtinger ile 1. maddenin ikinci bir ispatını verin.
:::

::: exercise exr:fwrk-block {level=2}
$0 < a < 1$ ve bir $b \ge 2$ tam sayısı ile $g(\theta) = \sum_{k \ge 0} a^k \cos(b^k \theta)$ olsun. $n \ge 1$ için $(T_{b^n - 1} - T_{b^{n-1} - 1}) * g = a^n \cos(b^n \theta)$ olduğunu gösterin. $T_N * g$'nin, ancak ve ancak $(N + 1, 2N + 2)$ aralığı $b$'nin hiçbir kuvvetini içermiyorsa $g$'nin serisinin bir kısmi toplamı olduğunu gösterin.
:::

::: exercise exr:fwrk-discrete-wirtinger {level=3}
$n \ge 3$ olsun ve $x_0, \dots, x_{n-1}$, $\sum_k x_k = 0$ olan gerçek sayılar olsun. $x_n = x_0$ koyun.

1. $\sum_{k=0}^{n-1} (x_{k+1} - x_k)^2 \ge 4 \sin^2 \frac{\pi}{n} \sum_{k=0}^{n-1} x_k^2$ olduğunu ayrık Fourier dönüşümüyle ispatlayın. Eşitlik durumlarını bulun.
2. $2\pi$ periyotlu, ortalaması $0$ olan, $C^1$ sınıfından bir $f$ fonksiyonu için $x_k = f(2\pi k/n)$ alın. $n \to \infty$ alın ve toplamların integrallere yakınsadığını kabul ederek @thm:fwrk-wirtinger teoremini yeniden elde edin.
:::

::: exercise exr:fwrk-stability {level=3}
$C$, $L$, $A$ ve $z$, @thm:fwrk-isoperimetric teoreminin ispatındaki gibi olsun.

1. Her $n \ne 0, 1$ tam sayısı için $n^2 - n \ge 2$ olduğunu gösterin ve $\sum_{n \ne 0, 1} |c_n|^2 \le (L^2 - 4\pi A)/(8\pi^2)$ olduğunu çıkarın.
2. $\sum_{n \ne 0, 1} \frac{1}{n^2 - n} = 2$ olduğunu gösterin.
3. Bütün $\theta$'lar için $|z(\theta) - c_0 - c_1 e^{i\theta}| \le \frac{1}{2\pi} \sqrt{2 (L^2 - 4\pi A)}$ olduğunu ispatlayın. Demek ki açığı küçük olan bir eğri bir çembere düzgün olarak yakındır.
:::

::: exercise exr:fwrk-two-dimensions {level=3}
Düzlemin noktalarından oluşan bir $(x_n, y_n)$ dizisi, her $[a, b) \times [c, d) \subset [0, 1)^2$ kutusu için, kesir kısımları kutunun içinde olan $n \le N$ sayılarının oranı $(b - a)(d - c)$'ye yakınsıyorsa $1$ modülünde düzgün dağılımlıdır.

1. @thm:fwrk-weyl-criterion teoreminin benzerini, $(k, l) \ne (0, 0)$ olmak üzere $e^{2\pi i (k x_n + l y_n)}$'lerin ortalamalarıyla ispatlayın. İki değişkenli trigonometrik polinomların yoğunluğu için $F_N(2\pi x) F_N(2\pi y)$ çarpımlarını iyi çekirdekler olarak kullanın.
2. $1$, $\alpha$ ve $\beta$, $\mathbb{Q}$ üzerinde doğrusal bağımsız olsun. $(n\alpha, n\beta)$'nın $1$ modülünde düzgün dağılımlı olduğunu ispatlayın.
3. $(n\sqrt2, n(\sqrt2 + 1))$'in böyle olmadığını gösterin.
:::

::: exercise exr:fwrk-backward {level=3}
$u_t = -u_{\theta\theta}$ geri yönlü ısı denklemi geçmişteki sıcaklıkları sorar.

1. @eq:fwrk-heat-series biçimindeki bir çözümün $e^{n^2 t} \hat f(n)$ katsayılarını gerektireceğini gösterin.
2. $f_N(\theta) = \frac1N \cos N\theta$ olsun. $f_N \to 0$ yakınsamasının düzgün olduğunu, oysa geri yönlü çözümlerin $t = 1$'deki en büyük değerlerinin $\frac1N e^{N^2}$ olduğunu gösterin.
3. Bir $T > 0$ için $u(\cdot, T) \in L^2(\mathbb{T})$ olan bir çözüm bulunduğunu varsayın. $\hat f(n) = O(e^{-n^2 T})$ olduğunu, dolayısıyla $f$'nin her mertebeden türevi olduğunu gösterin. $[-\pi, \pi]$ üzerinde $f(\theta) = |\theta|$ için geri yönlü çözüm olmadığı sonucuna varın.
:::

::: exercise exr:fwrk-weyl-differencing {level=4 source=weyl1916}
Weyl'in 1916 tarihli makalesi, mutlak değeri $1$ olan sayıların bir toplamını, bunların kaydırılmışlarıyla çarpımlarının toplamlarıyla sınırlar.

1. $|u_n| \le 1$ olsun. $\big| \sum_{n=1}^{N} u_n \big|^2 \le N + 2 \sum_{h=1}^{N-1} \big| \sum_{n=1}^{N - h} u_{n+h} \overline{u_n} \big|$ olduğunu ispatlayın.
2. $\alpha$ irrasyonel, $k \ne 0$ ve $u_n = e^{2\pi i k n^2 \alpha}$ olsun. İç toplamların geometrik olduğunu ve mutlak değerlerinin en çok $\min\big( N, 1/|\sin 2\pi k h \alpha| \big)$ olduğunu gösterin.
3. $\delta > 0$ verilsin. @thm:fwrk-equidistribution ile, $|\sin 2\pi k h \alpha| < \delta$ olan $h \le N$ sayılarının oranının, $\delta$ ile birlikte $0$'a yakınsayan bir limite yakınsadığını gösterin. $n^2 \alpha$'nın $1$ modülünde düzgün dağılımlı olduğunu, van der Corput teoremi olmadan çıkarın.
:::

::: exercise exr:fwrk-hurwitz {level=4 source=hurwitz1902}
Hurwitz ispatını gerçek serilerle yazdı. Uzunluğu $L$ olan, $A$ alanını çevreleyen basit kapalı bir eğri, $2\pi$ sürede sabit hızla saat yönünün tersine dolaşılsın ve $x = \frac{a_0}{2} + \sum_{n \ge 1} (a_n \cos n\theta + b_n \sin n\theta)$ ve $y = \frac{c_0}{2} + \sum_{n \ge 1} (c_n \cos n\theta + d_n \sin n\theta)$ olsun.

1. $L^2 = 2\pi^2 \sum_{n \ge 1} n^2 (a_n^2 + b_n^2 + c_n^2 + d_n^2)$ ve $A = \pi \sum_{n \ge 1} n (a_n d_n - b_n c_n)$ olduğunu ispatlayın.
2. Hurwitz'in $L^2 - 4\pi A = 2\pi^2 \sum_{n \ge 1} \big( (n a_n - d_n)^2 + (n b_n + c_n)^2 + (n^2 - 1)(c_n^2 + d_n^2) \big)$ özdeşliğini çıkarın.
3. Eşitlik durumunu özdeşlikten bulun ve @eq:fwrk-deficit ile karşılaştırın.
:::

::: exercise exr:fwrk-counts-compute {level=2 compute=true}
@alg:fwrk-equidistribution programını $\alpha = \sqrt2$ ile kullanın.

1. $N = 1000$ ve $N = 10^6$ için, $n \le N$ olmak üzere $n\sqrt2$'nin kesir kısımlarından $[0, \frac12)$ içinde olanları sayın. $501$ ve $500\,002$ sayılarını tam sayılarla kontrol edin: $n\sqrt2$'nin kesir kısmı, ancak ve ancak $\lfloor 2n\sqrt2 \rfloor = \lfloor \sqrt{8n^2} \rfloor$ çift sayı ise $[0, \frac12)$ içindedir.
2. Kesir kısımlarını $x_{(1)} \le \dots \le x_{(N)}$ olarak sıralayın ve $N = 10^2, 10^3, \dots, 10^6$ için $D_N = \max_i \max\big( \frac iN - x_{(i)}, x_{(i)} - \frac{i - 1}{N} \big)$'yi hesaplayın. Bu, $[0, t)$ aralıkları üzerindeki sayımların en büyük hatasıdır. $N D_N / \log N$ için bir tablo yapın.
:::

::: exercise exr:fwrk-lean {level=2 lean=true}
Mathlib ile Lean'de `fourierCoeffOn hab f n`, $f$'nin bir $[a, b]$ aralığı üzerindeki katsayısıdır ve `fourierCoeffOn_of_hasDerivAt`, $f$'nin katsayıları ile $f'$ türevinin katsayılarını birbirine bağlar. $f$'nin $[a, b]$'nin her noktasında $f'$ türevi olsun, $f'$ integrallenebilir olsun ve $f(b) = f(a)$ olsun. $n \ne 0$ için `fourierCoeffOn hab f n = (b - a) / (2 * π * I * n) * fourierCoeffOn hab f' n` olduğunu ispatlayın. $b - a = 2\pi$ için bu, @prop:fser-derivative önermesindeki, Kısım 4.2 ve 4.3'te kullanılan $\widehat{f'}(n) = in \hat f(n)$ kuralıdır.
:::

## Konuşalım

- Hurwitz'in ispatı $n^2 \ge n$ eşitsizliğine dayanır. Bir sınıf arkadaşınıza, bu basit eşitsizliğin izoperimetrik teoremin tamamını neden taşıdığını açıklayın.
- Weyl ölçütü aralıkların yerine dalgaları koyar. Dalgaları test etmenin neden aralıkları test etmekten daha kolay olduğunu tartışın.
- Isı denklemi bir anda yumuşatır ve geriye doğru çalıştırılamaz. İki olguyu da $e^{-n^2 t}$ çarpanlarıyla açıklayın.
- Proje: $a = \frac12$ ve $b = 2$, $3$ ve $5$ için Weierstrass fonksiyonunu çizin ve seçtiğiniz bir noktada yakınlaştırın. Genişliği $h$ olan bir aralık üzerinde grafiğin yüksekliğinin $h$'ye nasıl bağlı olduğunu ölçün ve üssü $\log a/\log b$ ile ilişkilendirin.
