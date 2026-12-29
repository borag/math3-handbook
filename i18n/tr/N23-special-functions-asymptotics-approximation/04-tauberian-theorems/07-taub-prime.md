---
title: "Asal sayı teoremi"
source: content/N23-special-functions-asymptotics-approximation/04-tauberian-theorems/07-taub-prime.md
source_hash: "6ddbd17d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Chebyshev'in toplamı ve faktöriyeller

$n \ge 1$ için, bir $p$ asal sayısı ve $j \ge 1$ ile $n = p^j$ ise $\Lambda(n) = \ln p$, aksi hâlde $\Lambda(n) = 0$ olsun. $x > 0$ için $\psi(x) = \sum_{n \le x} \Lambda(n)$ olsun ve $\pi(x)$, $x$'e kadar olan asalların sayısı olsun. İki fonksiyon da $x < 2$ için 0'dır. $m$, $p^a$ asal kuvvetlerinin çarpımıysa $m$'nin $\Lambda(d) \ne 0$ olan $d$ bölenleri, her $p$ için $p, p^2, \dots, p^a$'dır. Demek ki $\ln m = \sum_{d \mid m} \Lambda(d)$'dir. $m \le x$ üzerinden toplar ve $m = nd$ yazarız:
$$ T(x) = \ln \lfloor x \rfloor ! = \sum_{nd \le x} \Lambda(d) = \sum_{n \le x} \psi \Big( \frac xn \Big) , \qquad x \ge 1 . $$ {#eq:taub-factorial-identity}
Öte yandan $T(x) = \sum_{m \le x} \ln m$ bir integrale yakındır. $N = \lfloor x \rfloor$ için toplam, $\int_1^N \ln y \, dy$ ile $\int_1^N \ln y \, dy + \ln N$ arasındadır. $\int_1^x \ln y \, dy = x \ln x - x + 1$ ile şunu elde ederiz:
$$ |T(x) - (x \ln x - x + 1)| \le \ln x , \qquad x \ge 1 . $$ {#eq:taub-factorial-size}
Bu iki formül @eq:taub-factorial-mean eşitliğini ispatlar. @eq:taub-factorial-identity ilk olarak $\psi$'nin bir sınırı için kullanılır.

::: lemma lem:taub-chebyshev (Chebyshev sınırı) {lean="none: Mathlib has the lemma as Chebyshev.psi_le_const_mul_self; the tie comes with the Lean file of the volume"}
Bütün $x > 0$'lar için $\psi(x) \le 3x$'tir.
:::

::: proof
$x \ge 2$ olsun. $T(x) - 2 T(\frac x2)$'de ikinci toplamın her $\psi(\frac{x}{2n})$ terimi iki kez çıkarılır, dolayısıyla
$$ T(x) - 2 T \Big( \frac x2 \Big) = \psi(x) - \psi \Big( \frac x2 \Big) + \psi \Big( \frac x3 \Big) - \cdots \ge \psi(x) - \psi \Big( \frac x2 \Big) . $$
Burada $\psi$'nin azalmayan olmasını, dolayısıyla ikinciden sonraki terimlerin toplamı $\ge 0$ olan çiftlere ayrılabilmesini kullandık. $\lfloor x \rfloor = 2m$ ise sol taraf $\ln \binom{2m}{m} \le 2m \ln 2$'dir. $\lfloor x \rfloor = 2m + 1$ ise $\frac{(2m + 1)!}{m! \, m!} = (m + 1) \binom{2m+1}{m} \le (m + 1) 4^m$'nin logaritmasıdır, çünkü binom katsayısı $2^{2m+1}$ toplamında iki kez bulunur. İki durumda da
$$ \psi(x) - \psi \Big( \frac x2 \Big) \le x \ln 2 + \ln x . $$
Bunu, sayı en az 2 olduğu sürece $x, \frac x2, \frac x4, \dots$'e uygularız. Bunlar en çok $\frac{\ln x}{\ln 2}$ sayıdır ve bir sonrakinde $\psi$, 0'dır. Demek ki $\psi(x) \le 2x \ln 2 + \frac{(\ln x)^2}{\ln 2}$'dir. $\frac{(\ln x)^2}{x}$ fonksiyonunun maksimumu $x = e^2$'de $\frac{4}{e^2}$'dir. Bu, $\psi(x) \le (1.387 + 0.782) \, x < 3x$ verir.
:::

3 sabiti gerçek değerden uzaktır ve bizim için herhangi bir sabit yeterdi. Bir programa göre $n \le 10^6$ için $\psi(n)/n$'nin en büyük değeri, $n = 113$'te $1.0388$'dir.

## Limiti bilinen bir evrişim

Wiener teoremini kullanmak için çekirdek olarak bir toplama değil, bir fonksiyona ihtiyacımız vardır. Bu yüzden $T$'nin $\frac{dt}{t}$ ağırlığıyla bir ortalamasını daha alırız. Bu, Ingham'ın fikridir [@ingham1945]. Şöyle tanımlayalım:
$$ h(u) = \begin{cases} e^{-u} \psi(e^u) & (u \ge 0) , \\ 0 & (u < 0) , \end{cases} \qquad k(v) = \begin{cases} e^{-v} \lfloor e^v \rfloor & (v \ge 0) , \\ 0 & (v < 0) . \end{cases} $$ {#eq:taub-prime-functions}
İki fonksiyon da sınırlıdır ve ikisi de negatif eksen üzerinde 0'dır. Demek ki $(h * k)(u) = \int_0^u h(u - v) k(v) \, dv$, $u \ge 0$ için sonlu bir integraldir ve $u < 0$ için 0'dır.

::: lemma lem:taub-ingham (ψ'nin ortalaması) {lean="none: Mathlib has the bound of Chebyshev and no convolution of this kind"}
$u \ge 0$ için şu geçerlidir:
$$ | (h * k)(u) - (u - 2) | \le e^{-u} \Big( 2 + u + \frac{u^2}{2} \Big) . $$
:::

::: proof
$x = e^u$ olsun. $\int_1^x T(t) \frac{dt}{t}$'de @eq:taub-factorial-identity eşitliğini kullanır ve sonlu toplam ile integralin sırasını değiştiririz. $n$'li terim $t < n$ için 0'dır. $t = ny$ ile
$$ \int_1^x T(t) \, \frac{dt}{t} = \sum_{n \le x} \int_n^x \psi \Big( \frac tn \Big) \, \frac{dt}{t} = \sum_{n \le x} \int_1^{x/n} \psi(y) \, \frac{dy}{y} = \int_1^x \Big\lfloor \frac xy \Big\rfloor \psi(y) \, \frac{dy}{y} . $$
Son integralde $y = x e^{-v}$ koyarız. İntegral $\int_0^u \lfloor e^v \rfloor \, \psi(e^{u - v}) \, dv = e^u (h * k)(u)$'ya dönüşür. Bu yüzden
$$ (h * k)(u) = \frac1x \int_1^x T(t) \, \frac{dt}{t} . $$
@eq:taub-factorial-size gereğince $\frac{T(t)}{t}$'nin $\ln t - 1 + \frac1t$'den farkı en çok $\frac{\ln t}{t}$'dir. $\ln t - 1 + \frac1t$'nin $[1, x]$ üzerindeki integrali $x \ln x - 2x + 2 + \ln x$, $\frac{\ln t}{t}$'nin integrali $\frac12 (\ln x)^2$'dir. $x = e^u$'ya böler ve iddiayı elde ederiz.
:::

$k$ fonksiyonu integrallenebilir değildir, çünkü $k(v) \to 1$'dir. Bu, $h * k$'nin büyümesiyle uyumludur. Büyümeyi, ötelenmiş kopyaların bir birleşimiyle yok ederiz. Şöyle tanımlayalım:
$$ K(v) = 2 k(v) - k(v - 1) - k(v - \sqrt2) . $$ {#eq:taub-prime-kernel}
O zaman $(h * K)(u) = 2 (h * k)(u) - (h * k)(u - 1) - (h * k)(u - \sqrt2)$'dir ve @lem:taub-ingham şunu verir:
$$ (h * K)(u) \to 2 (u - 2) - (u - 3) - (u - \sqrt2 - 2) = 1 + \sqrt2 \qquad (u \to \infty) . $$ {#eq:taub-prime-limit}
$K$ fonksiyonu sınırlıdır ve $v < 0$ için 0'dır. $v \ge \sqrt2$ için $e^{-v} \lfloor e^v \rfloor = 1 - e^{-v} (e^v - \lfloor e^v \rfloor)$ yazarız. Sabitler birbirini götürür ve şu elde edilir:
$$ |K(v)| \le (e + e^{\sqrt2}) \, e^{-v} < 7 e^{-v} \qquad (v \ge \sqrt2) . $$ {#eq:taub-kernel-decay}
Demek ki $K \in L^1(\mathbb{R})$'dir. @fig:taub-kernel grafiğini gösterir.

::: figure fig:taub-kernel {fig=n23-taub-kernel width=0.85}
$[0, 6]$ üzerinde $K$ çekirdeği. $n = 1, 2, 3, \dots$ için $v = \ln n$'de yukarıya doğru $\frac2n$, $v = 1 + \ln n$'de ve $v = \sqrt2 + \ln n$'de aşağıya doğru $\frac1n$ sıçrar. Kesikli eğriler $v \ge \sqrt2$ için $\pm (e + e^{\sqrt2}) e^{-v}$'dir.
:::

## Çekirdeğin dönüşümü

::: lemma lem:taub-kernel-transform (K'nin dönüşümü) {lean="none: Mathlib has no transform of this kernel, but it has riemannZeta_ne_zero_of_one_le_re"}
$\xi \in \mathbb{R}$ ve $z = 2\pi i \xi$ olsun. O zaman $\hat K(0) = 1 + \sqrt2$'dir ve $\xi \ne 0$ için
$$ \hat K(\xi) = \big( 2 - e^{-z} - e^{-\sqrt2 \, z} \big) \, \frac{\zeta(1 + z)}{1 + z} . $$ {#eq:taub-kernel-transform}
Ayrıca bütün $\xi \in \mathbb{R}$ için $\hat K(\xi) \ne 0$'dır.
:::

::: proof
*$\operatorname{Re} z > 0$ için formül.* $t = e^v$ ve $\lfloor t \rfloor = \sum_{n \le t} 1$ ile şu geçerlidir:
$$ \int_0^\infty k(v) e^{-zv} \, dv = \int_1^\infty \lfloor t \rfloor \, t^{-2-z} \, dt = \sum_{n=1}^{\infty} \int_n^\infty t^{-2-z} \, dt = \frac{1}{1 + z} \sum_{n=1}^{\infty} \frac{1}{n^{1+z}} = \frac{\zeta(1 + z)}{1 + z} . $$
Yer değiştirmeye @thm:fub-fubini gereğince izin vardır, çünkü $z$'nin yerinde $\operatorname{Re} z$ ile aynı hesap sonlu bir sayı verir. $a > 0$ ile ötelenmiş $k(v - a)$ fonksiyonu $e^{-az}$ çarpanını verir. Demek ki $\operatorname{Re} z > 0$ olan her $z$ için $\int_0^\infty K(v) e^{-zv} \, dv$, @eq:taub-kernel-transform eşitliğinin sağ tarafıdır.

*Limit.* $z = \sigma + 2\pi i \xi$ ve $\sigma \to 0+$ olsun. Solda $|K(v) e^{-zv}| \le |K(v)|$'dir, dolayısıyla baskın yakınsaklık (@thm:mct-dominated) $\hat K(\xi)$ verir. Sağda önce $\xi \ne 0$ olsun. O zaman $\zeta$, @thm:gz-zeta-continuation gereğince $1 + 2\pi i \xi$'de süreklidir ve formülü elde ederiz. $\xi = 0$ için aynı teorem $z \to 0$ iken $z \, \zeta(1 + z) \to 1$ olduğunu söyler. Ayrıca $\frac1z (2 - e^{-z} - e^{-\sqrt2 z}) \to 1 + \sqrt2$ olur. Demek ki $\hat K(0) = 1 + \sqrt2$'dir.

*Sıfır yoktur.* $\xi \ne 0$ olsun. @thm:gz-no-zeros-line gereğince $\zeta(1 + 2\pi i \xi) \ne 0$'dır. $y = 2\pi \xi$ ile $e^{-iy} + e^{-i \sqrt2 y} = 2$ olduğunu varsayın. Mutlak değeri 1 olan iki sayının toplamı ancak ikisi de 1 ise 2'dir. Demek ki $m, n$ tam sayılarıyla $y = 2\pi m$ ve $\sqrt2 \, y = 2\pi n$'dir ve $m \ne 0$'dır. O zaman $\sqrt2 = \frac nm$'dir ve bu yanlıştır.
:::

$K$'de neden iki farklı öteleme olduğunu şimdi görüyoruz. $2k(v) - 2k(v - 1)$ ile çarpan $2 (1 - e^{-z})$ olurdu ve bu, her $\xi$ tam sayısında 0'dır. Birincinin rasyonel bir katı olmayan ikinci bir öteleme, $\zeta$'nın kutbunun götürdüğü $\xi = 0$'daki dışında bu sıfırların hepsini yok eder. Ama $e^{-z}$ ve $e^{-\sqrt2 z}$ sayılarının ikisinin de 1'e yakın olduğu bir noktanın yakınında çarpan küçüktür.

::: example ex:taub-factor (Çarpan ne kadar küçüktür?)
$1 \le y \le 200$ için $q(y) = |2 - e^{-iy} - e^{-i \sqrt2 \, y}|$ olsun. Bir program $q$'yu, adımı $0.1$ olan bir ızgarada hesaplar. Izgaradaki en küçük değer $y = 106.7$'de $0.0181$'dir. Bu yanlıştır. Fonksiyonun dar minimumları vardır ve ızgara noktaları bunlardan birini kaçırabilir. Bu yüzden program ızgaradaki her yerel minimuma gider ve iki komşu arasında yeniden arar.

| Minimumun yeri $y$ | $q(y)$ değeri | $\frac{y}{2\pi}$ | $\frac{\sqrt2 \, y}{2\pi}$ |
| --- | --- | --- | --- |
| $182.1806$ | $0.00101$ | $28.995$ | $41.005$ |
| $75.4749$ | $0.00587$ | $12.012$ | $16.988$ |
| $106.7057$ | $0.01173$ | $16.983$ | $24.017$ |

En küçük değer $y = 182.18$ yakınında $0.00101$'dir. En yakın ızgara noktası $182.2$, $0.0467$ verir. Son iki sütun küçük bir değerin nedenini gösterir: $\frac{41}{29}$, $\frac{17}{12}$ ve $\frac{24}{17}$, $\sqrt2$'nin iyi rasyonel yaklaşımlarıdır.

@eq:taub-kernel-transform eşitliğinde değişken $\xi = \frac{y}{2\pi}$'dir. $|\xi| \le 20$ üzerinde, yani $|y| \le 125.7$ için, $|\hat K|$'nin en küçük değeri $\xi = \pm 12.0122$'de $5.0 \cdot 10^{-5}$'tir (@fig:taub-factor). Bu, ikinci satıra aittir. Birinci satır, bu aralığın dışındaki $\xi = 28.995$'e aittir.
:::

::: figure fig:taub-factor {fig=n23-taub-factor width=0.85}
$|\xi| \le 20$ için $|\hat K(\xi)|$ mutlak değeri, logaritmik ölçekte. $\xi = 0$'da $1 + \sqrt2$'dir ve hiçbir zaman 0 değildir. En derin noktalar $\xi = \pm 12.012$'dedir ve değeri $5.0 \cdot 10^{-5}$'tir.
:::

Minimumları bulan program budur. Adım, iki adımlık her aralıkta en çok bir minimum olacak kadar küçük olmalıdır.

```go file=examples/N23/tauber/kernel.go region=minima
n := int(math.Round((b - a) / step))
at := func(i int) float64 { return a + float64(i)*step }
for i := 1; i < n; i++ {
    if f(at(i)) > f(at(i-1)) || f(at(i)) > f(at(i+1)) {
        continue
    }
    lo, hi := at(i-1), at(i+1)
    for hi-lo > 1e-9 {
        p, q := lo+(hi-lo)/3, hi-(hi-lo)/3
        if f(p) < f(q) {
            hi = q
        } else {
            lo = p
        }
    }
    points = append(points, (lo+hi)/2)
}
```

## Teorem

::: theorem thm:taub-prime-number (Asal sayı teoremi) {lean="none: Mathlib has the theorem as Chebyshev.tendsto_psi_div_atTop; the tie comes with the Lean file of the volume"}
$x \to \infty$ iken
$$ \frac{\psi(x)}{x} \to 1 \qquad \text{ve} \qquad \frac{\pi(x) \ln x}{x} \to 1 . $$
:::

::: proof
Planın dört satırı vardır.

- $h(u) = e^{-u} \psi(e^u)$ fonksiyonu sınırlı ve yavaş azalandır, çünkü $\psi$ azalmayandır.
- $h * K$ ortalaması, $\ln \lfloor x \rfloor !$'in büyüklüğünden dolayı $1 + \sqrt2 = \hat K(0)$'a yakınsar.
- $\zeta(1 + it) \ne 0$ olduğundan $\hat K$ dönüşümünün sıfırı yoktur. Demek ki Pitt teoremi $h(u) \to 1$ verir.
- $x$'e kadar olan asalların çoğunun logaritması $\ln x$'e yakındır ve bu, $\pi(x)$'i verir.

*Adım 1. $h$ fonksiyonu.* Ölçülebilirdir ve @lem:taub-chebyshev gereğince $0 \le h \le 3$'tür. $0 \le x \le y$ için
$$ h(y) - h(x) \ge \big( e^{-y} - e^{-x} \big) \psi(e^x) = - \big( 1 - e^{-(y - x)} \big) h(x) \ge -3 (y - x) . $$
Demek ki $h$, $\delta = \frac\varepsilon3$ ve $X = 0$ ile yavaş azalandır.

*Adım 2. $\psi(x)/x$'in limiti.* @eq:taub-prime-limit gereğince $(K * h)(u) \to 1 + \sqrt2$'dir. @lem:taub-kernel-transform gereğince bu $\hat K(0)$'dır ve $\hat K$'nin $\mathbb{R}$ üzerinde sıfırı yoktur. $c = 1$ ile @thm:taub-pitt, $h(u) \to 1$ verir ve $x \ge 1$ için $h(\ln x) = \psi(x)/x$'tir.

*Adım 3. $\psi$'den $\pi$'ye.* Bir $p \le x$ asalı, $\psi(x)$'e her $p^j \le x$ kuvveti için $\ln p$ katar. Bu, her $p$ için en çok $\ln x$'tir. Demek ki $\psi(x) \le \pi(x) \ln x$'tir ve $\pi(x) \ln x/x$'in alt limiti en az 1'dir. Öteki yön için $0 < \alpha < 1$ ve $x > 1$ olsun. O zaman
$$ \psi(x) \ge \sum_{x^\alpha < p \le x} \ln p \ge \alpha \ln x \, \big( \pi(x) - x^\alpha \big) , \qquad \text{dolayısıyla} \qquad \frac{\pi(x) \ln x}{x} \le \frac{\psi(x)}{\alpha x} + \frac{\ln x}{x^{1 - \alpha}} . $$ {#eq:taub-pi-from-psi}
Sol tarafın üst limiti her $\alpha < 1$ için en çok $\frac1\alpha$'dır, dolayısıyla en çok 1'dir.
:::

N5 bu teoremi ispatsız olarak ifade eder (@thm:gz-prime-number). T3 onu Newman'ın kontur integraliyle ispatlar ve bu bölümün Bağlantı kısmı iki ispatı karşılaştırır. İkisi de $\zeta$ hakkında aynı bilgiyi kullanır: $\zeta$, $\operatorname{Re} s = 1$ doğrusunun yakınında 1'deki basit kutup dışında holomorftur ve bu doğru üzerinde sıfırı yoktur. İspatımızda birinci olgu $\hat K$'nin formülüne girer, ikincisi ise $\hat K$'ye bölebileceğimizi söyler. $\zeta$'nın büyüklüğü için bir sınır gerekmedi. Ortalamadan $\psi$'ye giden adım @thm:taub-wiener teoremidir ve ispatı bu bölümde eksiksizdir.

::: example ex:taub-prime-table (Sayılar)
Bir elek, bütün $n \le 10^6$'lar için $\pi(n)$ ve $\psi(n)$'yi hesaplar.

| $x$ | $\pi(x)$ | $\pi(x) \ln x/x$ | $\psi(x)/x$ |
| --- | --- | --- | --- |
| $10^2$ | $25$ | $1.151$ | $0.9405$ |
| $10^3$ | $168$ | $1.161$ | $0.9967$ |
| $10^4$ | $1229$ | $1.132$ | $1.0013$ |
| $10^5$ | $9592$ | $1.104$ | $1.0005$ |
| $10^6$ | $78\,498$ | $1.084$ | $0.9996$ |

Son sütun 1'e yakındır. Limiti aynı olduğu hâlde üçüncü sütun öyle değildir. Nedeni ispatın 3. adımındadır: $x^\alpha$ yakınındaki asallar $\psi$'de $\ln p$ ağırlığıyla, $\pi(x) \ln x$'te $\ln x$ ağırlığıyla sayılır. İki sütunun farkı büyük $x$ için $\frac{1}{\ln x}$'e yakındır. $x = 10^6$ için bu $0.072$'dir, fark ise $0.085$'tir.

```go file=examples/N23/tauber/primes.go region=counts
lambda := make([]float64, N+1)
composite := make([]bool, N+1)
pi, psi = make([]int, N+1), make([]float64, N+1)
for n := 2; n <= N; n++ {
    pi[n] = pi[n-1]
    if !composite[n] {
        pi[n]++
        for m := n * n; m <= N; m += n {
            composite[m] = true
        }
        for q := n; q <= N; q *= n {
            lambda[q] = math.Log(float64(n))
        }
    }
    psi[n] = psi[n-1] + lambda[n]
}
```

Aynı paket @eq:taub-kernel-transform eşitliğini, $K(v) e^{-2\pi i v \xi}$'nin $0 \le v \le \ln 10^8$ üzerindeki sayısal integraliyle test eder. @eq:taub-kernel-decay gereğince integralin geri kalanı en çok $6.9 \cdot 10^{-8}$'dir. $\xi = 0$ için program $2.4142136$ verir.
:::

::: check chk:taub-prime
1. $a, b > 0$ ve $K_{a,b}(v) = 2k(v) - k(v - a) - k(v - b)$ olsun. Asal sayı teoremi kullanılmadan, @lem:taub-ingham gereğince $h * K_{a,b}$'nin limiti nedir?
2. Hangi $a, b > 0$ için $K_{a,b}$'nin dönüşümünün sıfırı yoktur?
3. Teoremden, $x \to \infty$ iken $\pi(2x) - \pi(x) \sim \frac{x}{\ln x}$ olduğunu çıkarın.
:::
