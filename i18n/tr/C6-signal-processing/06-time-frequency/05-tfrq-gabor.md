---
title: "Taşınmış pencerelerin çatıları"
source: content/C6-signal-processing/06-time-frequency/05-tfrq-gabor.md
source_hash: "dd2860f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sürekli dönüşüm $g_{x, \xi}$ atomunu düzlemin her noktasında kullanır. Biz yalnızca bir kafesin noktalarını tutuyoruz.

::: definition def:tfrq-gabor (Gabor sistemi)
$g \in L^2(\mathbb{R})$ ve $a, b > 0$ olsun. Şu aileye, $g$'nin $a$ ve $b$ adımlı **Gabor sistemi** (Gabor system) denir:
$$ g_{na, mb}(t) = e^{2\pi i m b t} \, g(t - na) , \qquad n, m \in \mathbb{Z} . $$ {#eq:tfrq-gabor}
Bu aile $L^2(\mathbb{R})$'nin bir çatısıysa ona bir **Gabor çatısı** (Gabor frame) denir.
:::

::: lean def:tfrq-gabor
:::

Zaman ve frekans düzleminde alanı $ab$ olan her hücre için bir atom vardır (@fig:tfrq-lattice). $ab < 1$ için atomlar sıktır ve bir fazlalık bekleriz. Gabor'un kendi seçimi $ab = 1$ idi.

::: figure fig:tfrq-lattice {fig=c6-tfrq-lattice width=0.95}
$\sigma = \frac{1}{2\sqrt\pi}$ olan $g_\sigma$ Gauss pencereli bir Gabor sisteminin kafesi ve her atomun kutusu. Solda: örtüşen kutularla $ab = \frac12$. Ortada: $ab = 1$. Sağda: $ab = 2$. Burada atomlar bir çatı oluşturmaz.
:::

Desteği sınırlı olan pencereler için çatı operatörünü tam olarak hesaplayabiliriz.

::: theorem thm:tfrq-painless (Desteği kısa olan pencereler) {lean="none: the painless Gabor expansion needs the Fourier series of a function on an interval of length 1/b and Parseval on L^2 of the line, which Mathlib does not combine"}
$a, b > 0$ olsun, $g$ sınırlı ve ölçülebilir olsun ve uzunluğu $\frac1b$ olan bir aralığın dışında $g = 0$ olsun. $G(t) = \sum_{n \in \mathbb{Z}} |g(t - na)|^2$ alın. O zaman her $f \in L^2(\mathbb{R})$ için şu geçerlidir:
$$ \sum_{n, m \in \mathbb{Z}} |\langle g_{na, mb}, f \rangle|^2 = \frac1b \int_{\mathbb{R}} G(t) \, |f(t)|^2 \, dt . $$ {#eq:tfrq-painless}
Demek ki Gabor sistemi, ancak ve ancak hemen her yerde $bA \le G \le bB$ ise sınırları $A$, $B$ olan bir çatıdır. Bu durumda $\Phi^* \Phi$, $\frac1b G$ ile çarpmadır ve dual çatı, $\tilde g = b \, \frac gG$'nin aynı adımlı Gabor sistemidir.
:::

::: proof
$g$, uzunluğu $\frac1b$ olan $J$ aralığının dışında $0$ olsun ve $n$'yi sabit tutalım. $k_n(t) = \overline{g(t - na)} f(t)$ fonksiyonu $L^2(\mathbb{R})$'dedir ve $J + na$ dışında $0$'dır. @thm:hilb-trig-complete gereğince, bir değişken değişikliğinden sonra, $m \in \mathbb{Z}$ olmak üzere $\sqrt b \, e^{2\pi i m b t}$ fonksiyonları $L^2(J + na)$'nın bir tam ortonormal sistemini oluşturur. $\langle g_{na, mb}, f \rangle = \int e^{-2\pi i m b t} k_n(t) \, dt$ olduğundan Parseval özdeşliği (@thm:hilb-parseval) şunu verir:
$$ \sum_{m \in \mathbb{Z}} |\langle g_{na, mb}, f \rangle|^2 = \frac1b \int_{\mathbb{R}} |g(t - na)|^2 \, |f(t)|^2 \, dt . $$
$n$ üzerinden toplam @eq:tfrq-painless eşitliğidir.

Hemen her yerde $bA \le G \le bB$ ise çatı eşitsizliği çıkar. Tersine, sistem bir çatı olsun ve $E$, üzerinde $G < bA$ olan sınırlı bir küme olsun. $f = \mathbf{1}_E$ için çatı eşitsizliği $\int_E (G - bA) \, dt \ge 0$ verir, dolayısıyla $E$'nin ölçüsü $0$'dır. Üst sınır da aynıdır.

@eq:tfrq-painless gereğince her $f$ için $\langle f, \Phi^* \Phi f \rangle = \langle f, \frac1b G f \rangle$'dir. Karmaşık bir Hilbert uzayı üzerinde bu özelliği olan iki sınırlı operatör, polarizasyon özdeşliği gereğince eşittir. Demek ki $(\Phi^* \Phi)^{-1}$, $\frac bG$ ile çarpmadır. $G$'nin periyodu $a$ olduğundan bu, $g_{na, mb}$'yi $e^{2\pi i m b t} \, b \, \frac{g(t - na)}{G(t - na)} = \tilde g_{na, mb}(t)$'ye gönderir.
:::

Demek ki bu türden bir çatı ancak ve ancak $G$ sabitse sıkıdır. Bu, @sec:tfrq-discrete kısmındaki @eq:tfrq-cola örtüşme toplamı koşulunun $v = w$ durumudur. $\inf G > 0$ ise bunu zorlayabiliriz: $g_0 = \sqrt{\frac bG} \, g$ penceresi için $\sum_n |g_0(t - na)|^2 = b$'dir, dolayısıyla Gabor sistemi $A = 1$ olan bir sıkı çatıdır.

::: example ex:tfrq-cosine-bump (Bir kosinüs tümseğinden bir sıkı çatı)
$|t| \le \frac12$ için $g(t) = \cos \pi t$, öbür durumlarda $g(t) = 0$ olsun. Desteğin uzunluğu $1$'dir, dolayısıyla $b = 1$ alırız. $a = \frac12$ ile hemen her yerde iki taşınmış pencere örtüşür ve şu geçerlidir:
$$ G(t) = \cos^2 \pi t + \cos^2 \pi \big( t - \tfrac12 \big) = \cos^2 \pi t + \sin^2 \pi t = 1 \quad \text{şu değerler için: } 0 \le t \le \tfrac12 . $$
Demek ki $e^{2\pi i m t} g(t - \frac n2)$ fonksiyonları $A = 1$ olan bir sıkı çatı oluşturur. Her birinin normunun karesi $\int \cos^2 \pi t \, dt = \frac12$'dir. Pencere süreklidir, $\hat g(\xi) = \frac{2 \cos \pi \xi}{\pi (1 - 4\xi^2)}$'dir ve iki yayılım da sonludur: $\Delta(g) = 0.1808$ ve $\Delta(\hat g) = \frac12$. Çarpımları olan $0.0904$, $\frac{1}{4\pi} = 0.0796$ sınırına yakındır. Bedeli bir fazlalıktır: $ab = \frac12$'dir, dolayısıyla alanı $1$ olan her hücre için iki atom vardır.
:::

::: proposition prop:tfrq-smooth-tight (Pürüzsüz sıkı çatılar) {lean="none: the existence of a smooth window with compact support and a tight Gabor frame needs smooth partitions of unity for the sum of squares, which has no short proof from Mathlib"}
$a, b > 0$ ve $ab < 1$ olsun. $a$, $b$ adımlı Gabor sistemi bir sıkı çatı olan, sonsuz kez türevlenebilen ve kompakt destekli bir $g$ penceresi vardır.
:::

::: proof
Tam olarak $(0, \frac1b)$ açık aralığında pozitif olan, sonsuz kez türevlenebilen bir $h \ge 0$ fonksiyonu alın (@exr:tay-bump). $\frac1b > a$ olduğundan her $t$ bir $(na, na + \frac1b)$ aralığındadır. Demek ki $G(t) = \sum_n h(t - na)^2$ pozitiftir ve her noktanın yakınında pürüzsüz fonksiyonların sonlu bir toplamıdır. Süreklidir ve periyodu $a$'dır, dolayısıyla $\inf G > 0$'dır. $g = h/\sqrt G$ penceresi pürüzsüzdür ve $\sum_n g(t - na)^2 = 1$'dir. @thm:tfrq-painless gereğince Gabor sistemi $A = \frac1b$ olan bir sıkı çatıdır.
:::

Böyle bir pencere $\mathcal{S}(\mathbb{R})$'dedir, dolayısıyla iki yayılımı da sonludur. $ab > 1$ için hiçbir pencere işe yaramaz: $ab > 1$ olan hiçbir Gabor sistemi $L^2(\mathbb{R})$'nin bir çatısı değildir. @thm:tfrq-painless teoreminin pencereleri için bunu hemen görebiliriz, çünkü uzunluğu $\frac1b < a$ olan taşınmış destekler, $G = 0$ olan boşluklar bırakır. Genel bir pencere için bunu ispatsız ifade ederiz; bkz. [@grochenig2001, Bölüm 7]. Sınır durumu $ab = 1$'dir.

::: check chk:tfrq-gabor
1. @thm:tfrq-painless teoreminde $g = \mathbf{1}_{[0, 1/b)}$ ve $a = \frac{1}{3b}$ olsun. $G$'yi ve çatı sınırlarını bulun.
2. $a = 0.01$ s ve $b = 50$ Hz için kaç $g_{na, mb}$ atomunun merkezi, $2$ s çarpı $100$ Hz'lik bir kutudadır? $ab$ ne kadardır?
3. @thm:tfrq-painless neden bir Gauss penceresine uygulanamaz?
:::
