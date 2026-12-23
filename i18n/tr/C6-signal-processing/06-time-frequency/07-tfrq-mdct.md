---
title: "Ses kodlamanın çıkış yolu"
source: content/C6-signal-processing/06-time-frequency/07-tfrq-mdct.md
source_hash: "ed3f759d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ses kodlayıcısı örnek sayısı kadar katsayı, pürüzsüzce örtüşen bloklar ve tam geri kurma ister. Balian ve Low'un teoremi üstel fonksiyonlar için bunu yasaklar. Kosinüsler hakkında hiçbir şey söylemez ve kosinüslerle bu olanaklıdır.

$\mathbb{Z}$ üzerindeki dizilerle çalışıyoruz. $N \ge 1$ olsun. Blokların uzunluğu $2N$, atlaması $N$'dir, dolayısıyla her örnek iki bloktadır. $w[0], \dots, w[2N - 1]$ penceresi gerçek olsun ve şu koşulları sağlasın:
$$ w[2N - 1 - n] = w[n] , \qquad w[n]^2 + w[n + N]^2 = 1 \quad (0 \le n < N) . $$ {#eq:tfrq-pb}
Birinci koşul bir simetridir. İkincisi, $v = w$ ile örtüşme toplamı koşuludur. $w[n] = \sin \frac{\pi (n + 1/2)}{2N}$ *sinüs penceresi* ikisini de sağlar (@exr:tfrq-sine-window). Vektörler şunlardır:
$$ \varphi_{m, k}[mN + n] = w[n] \, c_k[n] , \qquad c_k[n] = \sqrt{\frac2N} \, \cos \Big( \frac\pi N \Big( n + \frac12 + \frac N2 \Big) \Big( k + \frac12 \Big) \Big) , $$ {#eq:tfrq-mdct}
burada $0 \le n < 2N$'dir ve öbür bütün yerlerde değer $0$'dır. Burada $m \in \mathbb{Z}$ bloğun numarasıdır ve $0 \le k < N$'dir. $2N$ örneklik bir bloğun yalnızca $N$ frekansı vardır.

::: theorem thm:tfrq-mdct (Pencerelenmiş kosinüsler) {lean="none: the orthonormal basis of windowed cosines needs the Princen-Bradley condition and the time domain aliasing cancellation, which has no short proof from Mathlib"}
$w$, @eq:tfrq-pb koşullarını sağlıyorsa, $m \in \mathbb{Z}$, $0 \le k < N$ olmak üzere $\varphi_{m, k}$ vektörleri $\ell^2(\mathbb{Z})$'nin bir ortonormal tabanıdır.
:::

::: proof
Her bloğun, örneklerini bir ayna görüntüsüyle birlikte geri verdiğini ve komşu blokların ayna görüntülerinin birbirini götürdüğünü gösteriyoruz.

*Adım 1: çekirdek.* $2N$'nin katı olmayan bir $r$ tam sayısı için $\sum_{k=0}^{N-1} \cos \frac{\pi r (k + 1/2)}{N}$ toplamı $\frac{\sin \pi r}{2 \sin(\pi r/2N)} = 0$'dır. $r = 0$ ve $r = 4N$ için $N$, $r = 2N$ için $-N$'dir. İki kosinüsün çarpımı, iki kosinüsün toplamının yarısıdır, dolayısıyla $r = n - n'$ ve $r = n + n' + 1 + N$ ile şunu elde ederiz:
$$ \sum_{k=0}^{N-1} c_k[n] \, c_k[n'] = \delta_{n', n} - \delta_{n', N - 1 - n} + \delta_{n', 3N - 1 - n} , \qquad 0 \le n, n' < 2N . $$ {#eq:tfrq-mdct-kernel}
Burada $\delta_{a, b}$, $a = b$ için $1$, aksi durumda $0$'dır. İkinci terim $n < N$, üçüncüsü $n \ge N$ gerektirir, dolayısıyla bunlardan en çok biri $0$'dan farklıdır. Tek sayı olan bir $N$ için bu terim birinci terimle $n' = n$'de karşılaşabilir ve o zaman iki değer toplanır.

*Adım 2: bir blok.* $x$'in sonlu sayıda sıfırdan farklı değeri olsun ve $z_m = \sum_k \langle \varphi_{m, k}, x \rangle \, \varphi_{m, k}$ olsun. $0 \le j < N$ için @eq:tfrq-mdct-kernel, $m$ bloğunun ilk yarısında ve $m - 1$ bloğunun ikinci yarısında şunu verir:
$$ \begin{aligned} z_m[mN + j] &= w[j]^2 \, x[mN + j] - w[j] \, w[N - 1 - j] \, x[mN + N - 1 - j] , \\ z_{m-1}[mN + j] &= w[N + j]^2 \, x[mN + j] + w[N + j] \, w[2N - 1 - j] \, x[mN + N - 1 - j] . \end{aligned} $$ {#eq:tfrq-mirror}

*Adım 3: birbirini götürme.* $w$'nin simetrisi gereğince $w[N + j] = w[N - 1 - j]$ ve $w[2N - 1 - j] = w[j]$'dir. Demek ki iki ayna terimi toplamda birbirini götürür. @eq:tfrq-pb içindeki ikinci koşul gereğince geriye kalan $x[mN + j]$'dir. Öbür bloklar bu yerde $0$'dır, dolayısıyla şu geçerlidir:
$$ x = \sum_{m, k} \langle \varphi_{m, k}, x \rangle \, \varphi_{m, k} , \qquad \lVert x \rVert^2 = \sum_{m, k} |\langle \varphi_{m, k}, x \rangle|^2 . $$ {#eq:tfrq-mdct-parseval}
İkinci formül, birincinin $x$ ile iç çarpımıdır. Sonlu diziler $\ell^2(\mathbb{Z})$'de yoğundur, dolayısıyla formül her $x \in \ell^2(\mathbb{Z})$ için geçerlidir ve vektörler $A = 1$ olan bir sıkı çatıdır.

*Adım 4: normlar.* $\cos^2 \alpha = \frac12 (1 + \cos 2\alpha)$ ile şu geçerlidir:
$$ \lVert \varphi_{m, k} \rVert^2 = \frac1N \sum_{n=0}^{2N-1} w[n]^2 + \frac1N \sum_{n=0}^{2N-1} w[n]^2 \cos \Big( \frac{2\pi}{N} \Big( n + \frac12 + \frac N2 \Big) \Big( k + \frac12 \Big) \Big) . $$
Birinci toplam @eq:tfrq-pb gereğince $N$'dir. $n$ ve $2N - 1 - n$'deki açıların toplamı $6\pi (k + \frac12) = 6\pi k + 3\pi$'dir, dolayısıyla kosinüsleri birbirinin zıt işaretlisidir ve ikinci toplam $0$'dır. Demek ki bütün normlar $1$'dir. Şimdi @eq:tfrq-mdct-parseval, $x = \varphi_{m, k}$ için, toplam öbür bütün çiftler üzerinden alınmak üzere, $1 = 1 + \sum |\langle \varphi_{m', k'}, \varphi_{m, k} \rangle|^2$ olur. Demek ki vektörler ortonormaldir ve @eq:tfrq-mdct-parseval gereğince tamdır.
:::

$x$'ten $y_m[k] = \langle \varphi_{m, k}, x \rangle$ sayılarına giden dönüşüme **değiştirilmiş ayrık kosinüs dönüşümü** (modified discrete cosine transform) denir. @fig:tfrq-mdct vektörlerden üçünü gösterir.

::: figure fig:tfrq-mdct {fig=c6-tfrq-mdct width=0.9}
Sinüs penceresinin $N = 16$ için, komşu üç bloktan $\varphi_{0, 2}$, $\varphi_{1, 3}$ ve $\varphi_{2, 1}$ vektörleri (yukarıdan aşağıya). İnce çizgiler pencerelerdir. Vektörler örtüşür, ama herhangi ikisi ortogonaldir.
:::

::: algorithm alg:tfrq-mdct (Örtüşmeli kosinüs dönüşümü)
1. girdi: sıfırlarla devam ettirilen, $MN$ uzunluğunda bir $x$ kaydı ve @eq:tfrq-pb koşullarını sağlayan, $2N$ uzunluğunda bir $w$ penceresi
2. her $m = -1, \dots, M - 1$ bloğu ve her $k = 0, \dots, N - 1$ için
3. $y_m[k] = \sum_{n=0}^{2N-1} w[n] \, c_k[n] \, x[mN + n]$ alın
4. dönüş yolu: $x = 0$ alın ve her blok için, $0 \le n < 2N$ olmak üzere $w[n] \sum_k y_m[k] \, c_k[n]$'yi $x[mN + n]$'ye ekleyin
:::

```go file=examples/C6/timefreq/timefreq.go region=mdct
M := len(x) / N
y := make([][]float64, M+1)
for m := range y {
    y[m] = make([]float64, N)
    for n := range 2 * N {
        p := (m-1)*N + n
        if p < 0 || p >= len(x) {
            continue
        }
        for k := range N {
            y[m][k] += w[n] * cosine(N, n, k) * x[p]
        }
    }
}
return y
```

Program bu hâliyle her blok için $2N^2$ çarpma gerektirir. Hızlı bir kosinüs dönüşümü bunu $N \log_2 N$'nin bir katına indirir.

::: example ex:tfrq-mdct (Kosinüslerle blok sinyali)
Sinüs penceresiyle $x = (3, 5, 4, 8, 13, 11, 7, 5)$ ve $N = 4$ olsun. $w$'nin ilk yarısı $0.1951, 0.5556, 0.8315, 0.9808$'dir. Üç blok vardır, çünkü ilk ve son yarının birer eşe ihtiyacı vardır:

| $m$ | $y_m[0], \ y_m[1], \ y_m[2], \ y_m[3]$ | enerji |
| --- | --- | --- |
| $-1$ | $-7.072, \ -3.130, \ 0.617, \ 0.889$ | $60.98$ |
| $0$ | $-20.038, \ -0.519, \ 3.074, \ -0.295$ | $411.33$ |
| $1$ | $-0.890, \ 1.528, \ -0.156, \ -1.594$ | $5.69$ |

Enerjilerin toplamı $478 = \lVert x \rVert^2$'dir. En büyük katsayı bunun $\%84.0$'ını, en büyük iki katsayı ise $\%94.5$'ini içerir. @eq:tfrq-mirror gereğince $0$ numaralı blok $x[0], \dots, x[3]$ örneklerini ayna görüntüleriyle karışmış olarak geri verir, $-1$ numaralı blok ise ayna görüntüsünü giderir.

$w = \frac{1}{\sqrt2}$ kutu penceresi de @eq:tfrq-pb koşullarını sağlar. Onunla en büyük iki katsayı yalnızca $\%81.7$'sini içerir. Kutu, kaydı her bloğun uçlarında keser ve sıçramalar enerjiyi birçok frekansa yayar.
:::

Bir kodlayıcı büyük katsayıları tutar, onları yuvarlar ve küçükleri atar. Parseval özdeşliği gereğince hatanın enerjisi, katsayılardaki değişikliklerin enerjisidir. Aynı kuruluş doğru üzerinde de işler: pürüzsüz pencereler ve kosinüsler, $L^2(\mathbb{R})$'nin zamanda ve frekansta iyi pencereli ortonormal tabanlarını verir [@mallat2009, Bölüm 8]. Balian ve Low'un teoremi çiğnenmiş olmaz. Bir kosinüs iki üstel fonksiyonun toplamıdır, dolayısıyla her vektörün düzlemde, $\xi$ ve $-\xi$'de, iki kutusu vardır.

::: check chk:tfrq-mdct
1. $N = 1$ için $w[n]$ hangi değerleri alabilir?
2. Dönüşüm, $N$ örneklik $M$ bloktan oluşan bir kayıt için kaç katsayı verir?
3. Bir kodlayıcı @ex:tfrq-mdct örneğinin, en büyük ikisi dışındaki bütün katsayılarını atıyor. Kaydın hatasının normu nedir?
:::
