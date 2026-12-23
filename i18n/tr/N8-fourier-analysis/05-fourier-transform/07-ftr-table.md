---
title: "Bir dönüşüm tablosu"
source: content/N8-fourier-analysis/05-fourier-transform/07-ftr-table.md
source_hash: "9096e914"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 5.1 dört dönüşümü doğrudan hesapladı. Ters çevirme teoremi şimdi onları kontrol eder, bir satırı başka bir satıra dönüştürür ve doğru üzerinde ve $\mathbb{R}^n$'de yeni satırlar ekler.

## Dört örneğin ters çevrilmesi

Gauss fonksiyonu kendi dönüşümüdür, dolayısıyla @thm:ftr-inversion yalnızca $(e^{-\pi \xi^2})^\vee = e^{-\pi x^2}$ olduğunu doğrular. $e^{-|x|}$ fonksiyonu süreklidir ve $\frac{2}{1 + 4\pi^2 \xi^2}$ dönüşümü integrallenebilirdir. @thm:ftr-inversion teoreminin 2. maddesi her $x$ için şunu verir:
$$ e^{-|x|} = \int_{-\infty}^{\infty} \frac{2}{1 + 4\pi^2 \xi^2} \, e^{2\pi i x \xi} \, d\xi . $$ {#eq:ftr-exp-inverted}
$\xi = \frac{t}{2\pi}$ ve $x = -2\pi s$ koyun. Sonuç $\int \frac{1}{\pi(1 + t^2)} e^{-2\pi i s t} \, dt = e^{-2\pi |s|}$, yani @ex:ftr-four örneğinin Cauchy satırıdır. Kısım 5.1 bu satırı rezidü teoreminden aldı (@ex:res-cauchy-fourier); burada ise hiç kontur kullanmadan $e^{-|x|}$ satırından çıkar. Genel olarak, $f$ ve $\hat f$ integrallenebilirse $\hat f$'nin dönüşümü hemen her yerde $f(-x)$'tir, dolayısıyla tablonun her satırı ikinci bir satır verir.

$\chi = \mathbf{1}_{[-1/2, 1/2]}$ kutusu farklıdır. $\frac{\sin \pi \xi}{\pi \xi}$ dönüşümü integrallenebilir değildir ve olamaz da: @thm:ftr-inversion teoreminin 2. maddesi gereğince $\chi$ o zaman sürekli bir fonksiyonla hemen her yerde çakışırdı. Ters çevirme integrali yine de has olmayan bir integral olarak yakınsar. $\chi$'ye $\pm \frac12$ noktalarında $\frac12$ değerini veririz.

::: proposition prop:ftr-dirichlet-integral (Kutu için ters çevirme) {lean="none: an improper integral of the sinc function against a wave; Mathlib has no such limit"}
Her gerçek $x$ için şu geçerlidir:
$$ \lim_{R \to \infty} \int_{-R}^{R} \frac{\sin \pi \xi}{\pi \xi} \, e^{2\pi i x \xi} \, d\xi = \begin{cases} 1 , & |x| < \frac12 , \\ \frac12 , & |x| = \frac12 , \\ 0 , & |x| > \frac12 . \end{cases} $$
:::

::: proof
İntegrandın sanal kısmı $\xi$'nin tek fonksiyonudur, dolayısıyla $[-R, R]$ üzerindeki integrali $0$'dır. Gerçek kısımda $\sin \pi \xi \cos 2\pi x \xi = \frac12 \big( \sin \pi(1 + 2x)\xi + \sin \pi(1 - 2x)\xi \big)$'dir. Gerçek $a \ne 0$ için $u = \pi |a| \xi$ değişken değişikliği şunu verir:
$$ \int_{-R}^{R} \frac{\sin \pi a \xi}{\pi \xi} \, d\xi = \frac{2}{\pi} \operatorname{sgn}(a) \int_0^{\pi |a| R} \frac{\sin u}{u} \, du \longrightarrow \operatorname{sgn}(a) $$
buradaki limit @prop:res-dirichlet-integral önermesinden gelir; $a = 0$ için integral $0$'dır. Demek ki limit $\frac12 \big( \operatorname{sgn}(1 + 2x) + \operatorname{sgn}(1 - 2x) \big)$'tir ve bu, ifadedeki üç değeri alır.
:::

Demek ki kutu her noktada, her sıçramada iki tek yönlü limitin ortalamasıyla, geri elde edilir. Bu, Dirichlet-Jordan testinin (@thm:fejr-jordan) doğru üzerindeki biçimidir. Dirichlet integrali yalnızca koşullu yakınsar. N5'teki ispatı, büyük yarım çember üzerindeki sınırdan $R$ çarpanını kaldırmak için Jordan lemmasını (@thm:res-jordan-lemma) gerektirdi. $R = 100$ ile @alg:ftr-inverse algoritmasının yamuk kuralı $x = 0$, $\frac12$ ve $1$ noktalarında $0.9980$, $0.4995$ ve $0.00068$ döndürür. Sıçramaların yakınında kesilmiş integraller, @thm:fejr-gibbs içindeki Gibbs olayında olduğu gibi, fonksiyonu aşar.

## Üçgen

$\Lambda(x) = \max(1 - |x|, 0)$ olsun. $(\chi * \chi)(x)$ integrali, $[-\frac12, \frac12] \cap [x - \frac12, x + \frac12]$ kümesinin uzunluğu, yani $\Lambda(x)$'tir. @thm:ftr-convolution gereğince şu geçerlidir:
$$ \hat \Lambda(\xi) = \Big( \frac{\sin \pi \xi}{\pi \xi} \Big)^2 . $$
Bu dönüşüm en çok $\min(1, \frac{1}{\pi^2 \xi^2})$ olduğundan integrallenebilirdir ve $\Lambda$ süreklidir. $x = 0$'da @thm:ftr-inversion teoreminin 2. maddesi şunu verir:
$$ \int_{-\infty}^{\infty} \Big( \frac{\sin \pi \xi}{\pi \xi} \Big)^2 d\xi = \Lambda(0) = 1 . $$ {#eq:ftr-sinc-square}
$[-1000, 1000]$ üzerinde @alg:ftr-inverse $1 - 1.0 \cdot 10^{-4}$ döndürür. $\sin^2$'nin ortalaması $\frac12$ olduğundan, eksik kalan kuyruklar $\frac{1}{1000 \pi^2} = 1.0 \cdot 10^{-4}$'e yakındır. Bölüm 6, @eq:ftr-sinc-square eşitliğini $\lVert \hat \chi \rVert_2^2 = \lVert \chi \rVert_2^2$ olarak okur.

## Tablo

Aşağıdaki algoritma, @alg:ftr-quadrature algoritmasının sayısal integralini her çift için çalıştırır ve en büyük hatayı kaydeder.

::: algorithm alg:ftr-table (Bir dönüşüm tablosunun kontrolü)
1. girdi: her biri bir $A$ yarı genişliği ve bir $M$ adım sayısıyla verilen $(f, \hat f)$ çiftleri
2. her çift ve her $\xi = 0, 0.25, \dots, 2.25$ için $T(\xi)$'yi @alg:ftr-quadrature ile hesaplayın
3. her çift için $|T(\xi) - \hat f(\xi)|$'nin en büyük değerini döndürün
:::

```go file=examples/N8/ftrans/ftrans.go region=table
errs := make([]float64, len(Pairs))
for i, p := range Pairs {
    for k := 0; k < 10; k++ {
        xi := 0.25 * float64(k)
        e := cmplx.Abs(Transform(p.F, xi, p.A, p.M) - complex(p.Hat(xi), 0))
        errs[i] = math.Max(errs[i], e)
    }
}
return errs
```

| $f(x)$ | $\hat f(\xi)$ | $A$ | $M$ | en büyük hata |
|:--|:--|--:|--:|--:|
| $\chi(x)$ | $\frac{\sin \pi \xi}{\pi \xi}$ | $1$ | $2000$ | $1.7 \cdot 10^{-6}$ |
| $e^{-\lvert x \rvert}$ | $\frac{2}{1 + 4\pi^2 \xi^2}$ | $40$ | $80\,000$ | $1.7 \cdot 10^{-7}$ |
| $e^{-\pi x^2}$ | $e^{-\pi \xi^2}$ | $40$ | $80\,000$ | $10^{-14}$'ten küçük |
| $\frac{1}{\pi(1 + x^2)}$ | $e^{-2\pi \lvert \xi \rvert}$ | $10^4$ | $2 \cdot 10^6$ | $6.4 \cdot 10^{-5}$ |
| $\Lambda(x)$ | $\big( \frac{\sin \pi \xi}{\pi \xi} \big)^2$ | $1$ | $2000$ | $3.3 \cdot 10^{-7}$ |

Adım dört satırda $h = 0.001$, Cauchy satırında $0.01$'dir. $\chi$, $e^{-|x|}$ ve $\Lambda$'nın köşeleri ve sıçramaları $h^2$ mertebesinde hatalar verir. Cauchy hatası, $\xi = 0$'da kesilen $\frac{2}{\pi A} = 6.4 \cdot 10^{-5}$ kuyruğudur. Gauss fonksiyonu pürüzsüzdür ve hızla azalır, hata da yuvarlama düzeyindedir; nedenini Bölüm 7 açıklar. N5, Bölüm 6'nın Fourier integralleri, yani Gauss fonksiyonu, Cauchy çifti ve Dirichlet integrali, artık tek bir tablonun satırlarıdır.

## $\mathbb{R}^n$'de iki dönüşüm

::: example ex:ftr-exp-rn ($\mathbb{R}^n$ üzerinde $e^{-|x|}$ fonksiyonu)
$2\pi \xi = \beta \ge 0$ ile Cauchy satırı $e^{-\beta} = \int \frac{e^{-i\beta t}}{\pi(1 + t^2)} \, dt$ verir. $\frac{1}{1 + t^2} = \int_0^\infty e^{-u(1 + t^2)} \, du$ yazın. @thm:fub-fubini ve Gauss fonksiyonunun $\int e^{-ut^2} e^{-i\beta t} \, dt = \sqrt{\pi / u} \, e^{-\beta^2/(4u)}$ dönüşümü gereğince şu geçerlidir:
$$ e^{-\beta} = \frac{1}{\sqrt \pi} \int_0^\infty \frac{e^{-u}}{\sqrt u} \, e^{-\beta^2/(4u)} \, du . $$ {#eq:ftr-subordination}
$\beta = |x|$ ile bu, $\mathbb{R}^n$ üzerindeki $e^{-|x|}$ fonksiyonunu Gauss fonksiyonlarının pozitif bir karışımı olarak yazar. $\delta = \frac{1}{4\pi u}$ ile @thm:ftr-gaussian teoreminin 2. maddesi gereğince $e^{-|x|^2/(4u)}$'nun dönüşümü $(4\pi u)^{n/2} e^{-4\pi^2 u |\xi|^2}$'dir. Tonelli teoremi (@thm:fub-tonelli), iki katlı integralin mutlak yakınsadığını gösterir. Demek ki Fubini teoremi (@thm:fub-fubini) dönüşümü $u$ integralinin içine taşır ve gama integrali şunu verir:
$$ \widehat{e^{-|x|}}(\xi) = \frac{2^n \pi^{(n-1)/2} \, \Gamma\big(\frac{n+1}{2}\big)}{(1 + 4\pi^2 |\xi|^2)^{(n+1)/2}} . $$ {#eq:ftr-exp-rn}
$n = 1$ için bu, $\frac{2}{1 + 4\pi^2 \xi^2}$'dir. $\xi = 0$'da değeri $n = 1, 2, 3$ için $2$, $2\pi$ ve $8\pi$, yani $e^{-|x|}$'in integralleridir; $n = 3$ için integral $4\pi \int_0^\infty r^2 e^{-r} \, dr = 8\pi$'dir.
:::

İkinci dönüşüm, $B$ birim yuvarınınkidir. Bunun için $\nu > -1$ ve $z > 0$ olmak üzere $J_\nu(z) = \sum_{k \ge 0} \frac{(-1)^k (z/2)^{2k + \nu}}{k! \, \Gamma(k + \nu + 1)}$ Bessel fonksiyonları gerekir. $B$'nin gösterge fonksiyonu radyaldir, dolayısıyla dönüşümü de radyaldir (@prop:ftr-radial). $\xi \ne 0$ için şu geçerlidir:
$$ \widehat{\mathbf{1}_B}(\xi) = |\xi|^{-n/2} J_{n/2}(2\pi |\xi|) . $$ {#eq:ftr-ball}
Bunu ispatsız ifade ediyoruz. Stein ve Weiss onu genel bir radyal fonksiyonun dönüşümünden türetir [@steinweiss1971, Bölüm IV]; burada kullanılan $J_\nu$ olguları [@watson1922] ve [@olver2026, Bölüm 10] kaynaklarındadır.

İki kontrol kolaydır. $n = 1$ için $J_{1/2}(z) = \sqrt{2/(\pi z)} \sin z$'dir ve @eq:ftr-ball $\frac{\sin 2\pi \xi}{\pi \xi}$ verir; bu, @prop:ftr-rules önermesinin 3. maddesi gereğince $\mathbf{1}_{[-1, 1]}$'in dönüşümüdür. $\xi \to 0$ iken serinin ilk terimi $\frac{\pi^{n/2}}{\Gamma(n/2 + 1)}$, yani $B$'nin hacmini verir.

Disk ($n = 2$) için, önce $x_1 = x$ kirişleri boyunca integral alınınca, dönüşümün $(\rho, 0)$'daki değeri $\int_{-1}^{1} 2\sqrt{1 - x^2} \cos(2\pi \rho x) \, dx$ olur. $J_1$ için Poisson integrali [@olver2026, Kısım 10.9] bunu $\frac{J_1(2\pi\rho)}{\rho}$'ya dönüştürür ve Go paketi uyuşmayı $25$ noktada kontrol eder. @fig:ftr-ball içindeki resim bu dönüşümü gösteriyor. $J_1$'in ilk pozitif sıfırı $j_{1,1} = 3.8317060$ olmak üzere dönüşümün ilk sıfırı $\rho = \frac{j_{1,1}}{2\pi} = 0.6098$'dedir. En küçük değeri $\rho = 0.817$ yakınında $-0.4156$'dır.

Büyük argümanlar için $J_\nu(z) \approx \sqrt{2/(\pi z)} \cos(z - \frac{\nu\pi}{2} - \frac{\pi}{4})$ biçimi [@olver2026, Kısım 10.17], $\frac{1}{\pi} |\xi|^{-(n+1)/2}$ zarfını verir. Yuvarın dönüşümü, @thm:ftr-inversion teoreminin 2. maddesinin süreksiz bir fonksiyon için gerektirdiği gibi, hiçbir boyutta integrallenebilir değildir.

::: figure fig:ftr-ball {fig=n8-ftr-ball width=0.95}
(a) Birim diskin $\frac{J_1(2\pi\rho)}{\rho}$ dönüşümü (düz çizgi); $0$'daki değeri $\pi$'dir, sıfırları $0.6098$ ve $1.1166$'dadır ve zarfı $\pm \frac{1}{\pi} \rho^{-3/2}$'dir (kesikli çizgi). (b) $e^{-|x|}$'in @eq:ftr-exp-rn dönüşümlerinin $0$'daki değerlerine bölünmüş hâlleri olan $(1 + 4\pi^2 \rho^2)^{-(n+1)/2}$; $n = 1$ (düz çizgi), $2$ (kesikli) ve $3$ (noktalı) için.
:::

::: check chk:ftr-table
1. Cauchy satırını ve @prop:ftr-rules önermesinin 3. maddesini kullanarak $a > 0$ için $\frac{1}{a^2 + x^2}$'nin dönüşümünü bulun.
2. $\int_{-\infty}^{\infty} \big( \frac{\sin \pi \xi}{\pi \xi} \big)^2 \cos \pi \xi \, d\xi$ integralini üçgenden hesaplayın.
3. $\mathbb{R}^3$'ün birim yuvarının hacmini @eq:ftr-ball eşitliğinden ve $J_{3/2}$ serisinden bulun.
:::
