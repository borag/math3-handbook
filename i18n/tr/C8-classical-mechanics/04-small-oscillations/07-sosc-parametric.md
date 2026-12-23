---
title: "Parametrik rezonans"
source: content/C8-classical-mechanics/04-small-oscillations/07-sosc-parametric.md
source_hash: "bc6cbfeb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Salıncaktaki bir çocuğun dışarıdan itilmesi gerekmez. Her salınımda iki kez ayağa kalkıp çömelmek yeter. Bu, denklemin bir katsayısını değiştirir.

## Askı noktası hareket eden bir sarkaç

Aynı etkiyi gösteren basit bir model alıyoruz: uzunluğu $\ell$ olan ve askı noktası $z(t)$ yüksekliğiyle aşağı yukarı hareket eden bir sarkaç. En alçak konumdan ölçülen $q$ açısıyla,
$$ L = \tfrac12m\bigl( \ell^2q'^2 + 2\ell z'q'\sin q + z'^2 \bigr) - mg(z - \ell\cos q) , \qquad q'' = -\frac{g + z''}{\ell}\sin q . $$ {#eq:sosc-pivot}
Küçük açılar için Hill denklemini elde ederiz:
$$ q'' = -c(t)\,q , \qquad c(t) = \frac{g + z''(t)}{\ell} . $$ {#eq:sosc-hill}
$z$ periyodikse $c$'nin periyodu da aynıdır; ona $\tau$ diyoruz.

$M$, @eq:sosc-hill denkleminin [[monodromy-matrix|monodromi matrisi]] (@def:lvar-monodromy) olsun: $0$ anındaki $(q, q')$'yü $\tau$ anındaki $(q, q')$'ye götürür.

::: proposition prop:sosc-trace (İz testi)
$c \colon \mathbb{R} \to \mathbb{R}$, periyodu $\tau$ olan sürekli bir fonksiyon ve $M$, $q'' = -c(t)q$'nun monodromi matrisi olsun. O zaman $\det M = 1$'dir.

1. $\lvert\operatorname{tr}M\rvert < 2$ ise her çözüm, türeviyle birlikte, bütün $t \in \mathbb{R}$ için sınırlıdır.
2. $\lvert\operatorname{tr}M\rvert > 2$ ise $q(t + \tau) = \rho\,q(t)$ ve $\lvert\rho\rvert > 1$ olan bir $q \ne 0$ çözümü vardır, dolayısıyla bu çözüm sınırsızdır.
3. $\nu > 0$ ve periyodu $\tau$ olan sürekli bir $p$ fonksiyonuyla $c(t) = \nu^2(1 + \varepsilon p(t))$ olsun. $\nu$, $\pi/\tau$'nun bir katı değilse, bütün küçük $\varepsilon$'lar için $\lvert\operatorname{tr}M\rvert < 2$'dir.
:::

::: proof
$(q, q')$ sisteminin matrisinin izi $0$'dır, dolayısıyla Abel formülü (@thm:lvar-abel) gereğince $\det M = 1$'dir. Çarpanlar $\rho^2 - (\operatorname{tr}M)\rho + 1 = 0$ denkleminin kökleridir ve çarpımları $1$'dir.

1. Kökler, $0 < \alpha < \pi$ olmak üzere $e^{\pm i\alpha}$'dır. Farklıdırlar ve mutlak değerleri $1$'dir. Demek ki @prop:lvar-multiplier-stability önermesinin 2. maddesi gereğince çözümler $[0, \infty)$ üzerinde sınırlıdır. Aynısı, monodromi matrisi $M^{-1}$'e benzer olan ve izi aynı olan $q(-t)$ için de geçerlidir.

2. Kökler gerçek ve farklıdır ve çarpımları $1$'dir, dolayısıyla biri için $\lvert\rho\rvert > 1$'dir. $M$'nin $\rho$ için bir özvektöründen başlayın. $q(t + \tau)$ ve $\rho\,q(t)$ çözümlerinin $t = 0$'daki başlangıçları aynıdır, dolayısıyla eşittirler.

3. $\varepsilon = 0$ için $\cos\nu t$ ve $\sin(\nu t)/\nu$ çözümleri $\operatorname{tr}M = 2\cos\nu\tau$ verir. $\nu\tau$, $\pi$'nin bir katı olmadığından bu, kesin olarak $-2$ ile $2$ arasındadır. İz $\varepsilon$'a sürekli bağlıdır (@thm:dep-continuous).
:::

::: lean prop:sosc-trace
:::

Bu, N4'ün @thm:lvar-hill testidir. $\lvert\operatorname{tr}M\rvert = 2$ durumunda karar verilmez. $c = 0$ için iz $2$'dir ve $q = t$ sınırsızdır. $c = 1$ ve $\tau = 2\pi$ için iz yine $2$'dir ve her çözüm sınırlıdır.

::: definition def:sosc-parametric-resonance (Parametrik rezonans)
$\nu > 0$ ve periyodik bir $p$ fonksiyonuyla $q'' = -\nu^2(1 + \varepsilon p(t))q$ osilatörünün sınırsız bir çözümü varsa osilatör **parametrik rezonans** (parametric resonance) durumundadır.
:::

::: lean def:sosc-parametric-resonance
:::

3\. madde gereğince, katsayının zayıf bir değişimi bunu ancak $\nu$, bir $j = 1, 2, \dots$ için $j\pi/\tau$'ya yakınsa yapabilir. $\Omega = 2\pi/\tau$ frekansıyla bu, $\Omega \approx 2\nu/j$'dir. $p = \cos\Omega t$ ve küçük $\varepsilon$ için en güçlü durum $j = 1$'dir: katsayıyı salınım frekansının iki katıyla değiştirin. Bir kuvvet $\Omega = \nu$'de rezonansa girer ve hareket $t$ gibi büyür. Burada ise hareketin $0$'dan farklı bir başlangıcı olması gerekir ve o zaman her periyotta $\lvert\rho\rvert$ katına çıkar.

## Mathieu haritası

$\cos\Omega t$ ile orantılı $z''$ için zaman birimini $\Omega = 1$ olacak biçimde seçer ve şunu elde ederiz:
$$ x'' + (a + b\cos t)\,x = 0 , \qquad \tau = 2\pi . $$ {#eq:sosc-mathieu}
Bu, N4'ün [[mathieu-equation|Mathieu denklemi]]dir; $2t$'nin yerinde $t$ vardır: $x$, @eq:sosc-mathieu denklemini çözerse $y(t) = x(2t)$, $y'' + (4a + 4b\cos 2t)y = 0$'ı çözer. $b = 0$ için iz $2\cos(2\pi\sqrt{a})$'dır ve mutlak değeri $a = j^2/4$'te $2$'dir. @fig:sosc-mathieu içindeki kararsız diller eksene oralarda değer.

::: figure fig:sosc-mathieu {fig=c8-sosc-mathieu width=0.85}
$x'' + (a + b\cos t)x = 0$'ın kararlılık haritası. Boyalı bölgelerde $\lvert\operatorname{tr}M\rvert > 2$'dir ve sınırsız çözümler vardır. Diller $b = 0$ eksenine $a = \frac14$, $1$ ve $\frac94$'te değer (noktalar). Kararlı bölgenin ince bir parçası $a < 0$'a uzanır; orada sarkaç baş aşağı durur.
:::

::: example ex:sosc-swing (Frekansının iki katıyla hızlandırılan bir salıncak)
$a = \frac14$ ve $b = 0.05$ olsun. Salıncağın frekansı $\frac12$'dir ve katsayı $1$ frekansıyla, yukarı ve aşağı $\%20$ değişir. İz $-2.02467$'dir. Büyük çarpan için $\lvert\rho\rvert = 1.17$'dir, dolayısıyla hareket her yarım salınımda $\%17$ büyür. $15$ yarım salınımdan sonra on katından daha büyüktür. $a = 0.3$ ve aynı $b$ ile iz $-1.932$'dir ve hareket sınırlı kalır.
:::

::: algorithm alg:sosc-floquet-trace (Floquet izi)
1. girdi: periyodu $\tau > 0$ olan sürekli bir $c$ fonksiyonu ve bir $N \ge 1$ adım sayısı
2. $h = \tau/N$ olsun ve $(x, v) = (1, 0)$ ve $(0, 1)$ sütunlarıyla başlayın
3. $i = 0, \dots, N - 1$ için: $x' = v$, $v' = -c(t)x$ için, $t = ih$'den başlayarak, her iki sütun için de @alg:foe-rk4 algoritmasının bir adımını atın
4. $M$ iki sütunun matrisi olsun
5. $\operatorname{tr}M$ ve $\det M$'yi döndürün
:::

Determinantın tam değeri $1$'dir, dolayısıyla $\lvert\det M - 1\rvert$, $N$ için bir kontroldür. Döngünün bir adımı şudur.

```go file=examples/C8/modes/modes.go region=trace
t := float64(i) * h
a0, a1, a2 := a(t), a(t+h/2), a(t+h)
for j := range x { // the two columns of the matrix
    x1, v1 := v[j], -a0*x[j]
    x2, v2 := v[j]+h/2*v1, -a1*(x[j]+h/2*x1)
    x3, v3 := v[j]+h/2*v2, -a1*(x[j]+h/2*x2)
    x4, v4 := v[j]+h*v3, -a2*(x[j]+h*x3)
    x[j] += h / 6 * (x1 + 2*x2 + 2*x3 + x4)
    v[j] += h / 6 * (v1 + 2*v2 + 2*v3 + v4)
}
```

## Ters sarkaç

Dik duran bir sarkaç düşer. Ama askı noktası yeterince hızlı aşağı yukarı hareket ederse yukarıda kalabilir. O zaman ona **Kapitza sarkacı** (Kapitza pendulum) denir. $\phi$ dik konumdan ölçülen açı ve $d > 0$ genliğiyle $z = d\cos\Omega t$ olsun. @eq:sosc-pivot içinde $q = \pi + \phi$ koyarız ve küçük $\phi$ için şunu elde ederiz:
$$ \phi'' = \frac{g - d\,\Omega^2\cos\Omega t}{\ell}\,\phi . $$ {#eq:sosc-inverted}

::: proposition prop:sosc-kapitza (Ters sarkaç)
$\alpha = d/\ell$ ve $\kappa = g\ell/(d^2\Omega^2)$ olsun ve $M$, @eq:sosc-inverted denkleminin $\tau = 2\pi/\Omega$ için monodromi matrisi olsun. Sabit tutulan $\kappa > 0$ için
$$ \operatorname{tr}M = 2 - 4\pi^2\bigl( \tfrac12 - \kappa \bigr)\alpha^2 + O(\alpha^3) \qquad (\alpha \to 0) . $$ {#eq:sosc-kapitza-trace}
Demek ki $d^2\Omega^2 > 2g\ell$, yani $\kappa < \frac12$ ise ve $\alpha$ bu $\kappa$ için yeterince küçükse, @eq:sosc-inverted denkleminin bütün çözümleri sınırlıdır. $d^2\Omega^2 < 2g\ell$ ise ve $\alpha$ yeterince küçükse sınırsız bir çözüm vardır.
:::

::: proof
$s = \Omega t$ ile denklem, $f = \beta - \alpha\cos s$ ve $\beta = g/(\ell\Omega^2) = \kappa\alpha^2$ olmak üzere, $d^2\phi/ds^2 = f(s)\phi$'dir. Zaman değişkeninin değişimi izi değiştirmez. İki kez integral alın: bir çözüm $\phi(s) = \phi(0) + \phi'(0)s + \int_0^s(s - r)f(r)\phi(r)\,dr$ eşitliğini sağlar. Bu formülü, $M$'nin iki sütunu için, tekrar tekrar kendi içine koyun. Bu, yakınsak bir $\operatorname{tr}M = 2 + I_1 + I_2 + \cdots$ serisi verir; burada
$$ I_n = \int_{0 < s_1 < \dots < s_n < 2\pi}(2\pi - s_n + s_1)(s_2 - s_1)\cdots(s_n - s_{n-1})\,f(s_1)\cdots f(s_n)\,ds_1\cdots ds_n . $$
Sabit $f = F$ için iz $2\cosh(2\pi\sqrt{F})$'dir, dolayısıyla $I_n$ o zaman, $J_n = 2(2\pi)^{2n}/(2n)!$ olmak üzere, $J_nF^n$'dir. Öbür çarpanlar pozitiftir, dolayısıyla genel olarak $\lvert I_n\rvert \le J_n(\alpha + \beta)^n$'dir. $n \ge 3$ üzerinden toplam $O(\alpha^3)$'tür.

Birinci terim $I_1 = 2\pi\int_0^{2\pi}f\,ds = 4\pi^2\beta$'dır. $I_2$'de, $h(x) = x(2\pi - x)$ ile $h(s_2 - s_1)$ çarpanı, $h$'yi $2\pi$ periyoduyla sürdürdüğümüzde $s_2 - s_1$'e göre çift fonksiyondur. Demek ki $I_2$, karenin tamamı üzerindeki integralin yarısıdır. $\beta^2$'li kısım $O(\alpha^4)$'tür, $\alpha\beta$'lı kısım ise $0$'dır, çünkü $\cos$'un bir periyot üzerindeki integrali $0$'dır. $\alpha^2$'li kısım şudur:
$$ \frac{\alpha^2}{2}\int_0^{2\pi}h(x)\int_0^{2\pi}\cos s\cos(s + x)\,ds\,dx = \frac{\pi\alpha^2}{2}\int_0^{2\pi}x(2\pi - x)\cos x\,dx = -2\pi^2\alpha^2 . $$
Toplam @eq:sosc-kapitza-trace formülüdür. $\kappa < \frac12$ ve küçük $\alpha$ için iz $2$'nin biraz altında, $\kappa > \frac12$ için biraz üstündedir. Şimdi @prop:sosc-trace önermesini kullanın.
:::

::: lean prop:sosc-kapitza
:::

::: example ex:sosc-kapitza (Uzunluğun onda biri kadar hareket eden bir askı noktası)
$g/\ell = 1$ ve $\alpha = d/\ell = 0.1$ olsun. Limit koşulu $\Omega > \sqrt{2g\ell}/d = 14.142$'dir. $N = 2000$ ile @alg:sosc-floquet-trace şunları verir:

| $\Omega$ | $10$ | $14$ | $14.5$ | $15$ | $20$ |
| --- | --- | --- | --- | --- | --- |
| $\operatorname{tr}M$ | $2.206$ | $2.005$ | $1.991$ | $1.979$ | $1.901$ |

$\Omega = 10$'da dik konum kararsızdır: bir çözüm, askı noktasının her periyodunda $1.568$ katına çıkar. İz, $2$'yi $\Omega = 14.173$'te, $14.142$'nin biraz üstünde geçer. $\alpha = 0.05$ için iki sayı $28.300$ ve $28.284$'tür. @fig:sosc-kapitza izi bütün frekanslar için gösterir.
:::

::: figure fig:sosc-kapitza {fig=c8-sosc-kapitza width=0.85}
$d/\ell = 0.1$ ve $g/\ell = 1$ olan ters sarkacın izi, askı noktasının $\Omega$ frekansına karşı. Boyalı kısımda $\operatorname{tr}M < 2$'dir. Noktalar $\Omega = 10$, $14$, $15$ ve $20$'yi işaretler. Kesikli çizgi $\sqrt{2g\ell}/d = 14.142$'dir ve izin $2$'yi geçtiği yerin yakınındadır.
:::

Önerme yalnızca doğrusal denklem için ve küçük $d/\ell$ limitinde ispatlanmıştır. $d/\ell = 0.1$ için olan sayılar hesaplanmıştır. İkisi de doğrusal olmayan sarkacın kararlı olduğunu ispatlamaz; nedeni @prop:lzn-center-fails önermesindekiyle aynıdır. Askı noktasının sarkacı neden yukarıda tuttuğunu, hızlı hareketin ortalamasını alan @prop:kam-kapitza, büyük açılar için de açıklar.

::: check chk:sosc-parametric
1. Sabit $c(t) = \nu^2$ ve herhangi bir $\tau > 0$ için $M$'yi hesaplayın ve $\det M = 1$'i kontrol edin.
2. Bir salıncağın periyodu $3$ s'dir. En güçlü parametrik rezonans için askı noktası hangi periyotla hareket etmelidir?
3. Matematiksel sarkaç sayılan bir çubuğun uzunluğu $\ell = 0.2$ m'dir ve askı noktası $d = 3$ mm genlikle hareket eder. $g = 9.81$ m/s$^2$ ile, onu dik tutan motorun dakikadaki en az devir sayısını tahmin edin.
:::
