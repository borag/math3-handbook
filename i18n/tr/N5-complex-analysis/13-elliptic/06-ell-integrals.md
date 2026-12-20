---
title: Eliptik integraller ve aritmetik-geometrik ortalama
source: content/N5-complex-analysis/13-elliptic/06-ell-integrals.md
source_hash: "3a1fccac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tarihsel olarak ters problem önce geldi. Eliptik integraller bir elipsin uzunluğunda ve bir sarkacın hareketinde ortaya çıktı, eliptik fonksiyonlar da onların tersleri olarak bulundu. Bu kısım, $\wp$ fonksiyonunun bir eliptik integrali nasıl tersine çevirdiğini ve Gauss'un aritmetik-geometrik ortalamasının periyotları nasıl hesapladığını gösterir.

## Bir integrali tersine çevirmek

::: definition def:ell-elliptic-integral (Eliptik integral)
$R$ iki değişkenli bir rasyonel fonksiyon ve $p$, kökleri farklı olan, derecesi $3$ ya da $4$ olan bir polinom olmak üzere, $\int R(t, \sqrt{p(t)}) \, dt$ biçimindeki bir integrale **eliptik integral** (elliptic integral) denir.
:::

@eq:conf-k içindeki $K$ integrali, $p(t) = (1 - t^2)(1 - k^2 t^2)$ ile bir örnektir. $t = \sin \varphi$ ile şu biçime gelir:
$$ K(k) = \int_0^{\pi/2} \frac{d\varphi}{\sqrt{1 - k^2 \sin^2 \varphi}} , \qquad E(k) = \int_0^{\pi/2} \sqrt{1 - k^2 \sin^2 \varphi} \, d\varphi , $$ {#eq:ell-legendre-k}
bunlar Legendre'ın gösteriminde birinci ve ikinci türden tam integrallerdir. $a \ge b$ olmak üzere $x = a \sin \varphi$, $y = b \cos \varphi$ elipsinin dış merkezliği $e = \sqrt{1 - b^2/a^2}$ ise uzunluğu $4 \int_0^{\pi/2} \sqrt{a^2 \cos^2 \varphi + b^2 \sin^2 \varphi} \, d\varphi = 4 a E(e)$ olur. Bu, ilk eliptik integraldi ve adını ona verdi.

$\wp$ fonksiyonu, $p(t) = 4t^3 - g_2 t - g_3$ olan integrali tersine çevirir. $\omega_1 > 0$ ve $\omega_2 \in i \mathbb{R}$ olan dikdörtgen bir kafes alın. @fig:ell-wp-real içindeki resimde görüldüğü gibi, $\wp$ fonksiyonu $(0, \frac{\omega_1}{2}]$ üzerinde gerçektir ve $+\infty$'dan $e_1$'e düşer, dolayısıyla orada $\wp' < 0$ olur. @eq:ell-differential-equation gereğince bu aralıkta $\wp' = -\sqrt{4 \wp^3 - g_2 \wp - g_3}$ olur. $0 < z \le \frac{\omega_1}{2}$ için $t = \wp(s)$ yerine koyma şunu verir:
$$ z = \int_{\wp(z)}^{\infty} \frac{dt}{\sqrt{4t^3 - g_2 t - g_3}} , \qquad \frac{\omega_1}{2} = \int_{e_1}^{\infty} \frac{dt}{\sqrt{4t^3 - g_2 t - g_3}} . $$ {#eq:ell-inversion}
Yani $z \mapsto \wp(z)$ integralin ters fonksiyonudur ve yarım periyot bir tam eliptik integraldir. Abel ve Jacobi ters fonksiyonları bu yolla incelediler ve ters fonksiyonların integrallerden daha basit olduğunu gördüler [@abel1827b; @jacobi1829].

## Sarkaç

Uzunluğu $L$ olan bir sarkaç $\theta'' = -\frac{g}{L} \sin \theta$ denklemini sağlar. Burada $\theta$ düşeyle yapılan açıdır ve $g$ yerçekimi ivmesidir. Küçük açılar için $\sin \theta \approx \theta$ olur ve periyot genlikten bağımsız olarak $T_0 = 2\pi \sqrt{L/g}$ olur. Büyük açılar için bu yanlıştır.

Sarkaç $-\theta_0$ ile $\theta_0$ arasında salınsın. Denklemi $\theta'$ ile çarpın ve integral alın. $\theta = \theta_0$ iken $\theta' = 0$ olduğundan şu eşitlik elde edilir:
$$ \theta'^2 = \frac{2g}{L} (\cos \theta - \cos \theta_0) = \frac{4g}{L} \left( k^2 - \sin^2 \frac{\theta}{2} \right) , \qquad k = \sin \frac{\theta_0}{2} . $$
Periyodun dörtte biri, $\theta = 0$ ile $\theta = \theta_0$ arasında geçen süredir ve bu $\int_0^{\theta_0} d\theta / \theta'$ olur. $\sin \frac{\theta}{2} = k \sin \varphi$ yerine koyun. O zaman $\frac12 \cos \frac{\theta}{2} \, d\theta = k \cos \varphi \, d\varphi$ ve $k^2 - \sin^2 \frac{\theta}{2} = k^2 \cos^2 \varphi$ olur, dolayısıyla şu eşitlikler geçerlidir:
$$ \frac{d\theta}{\theta'} = \sqrt{\frac{L}{g}} \, \frac{d\varphi}{\sqrt{1 - k^2 \sin^2 \varphi}} , \qquad T = 4 \sqrt{\frac{L}{g}} \, K \left( \sin \frac{\theta_0}{2} \right) . $$ {#eq:ell-pendulum}
@fig:ell-pendulum içindeki resim, $T$ ile $T_0$'ı karşılaştırıyor.

::: figure fig:ell-pendulum {fig=n5-ell-pendulum width=0.65}
$\theta_0$ açısına kadar salınan bir sarkacın $T$ periyodunun, küçük salınımların $T_0$ periyoduna oranı. Oran $\frac{2}{\pi} K(\sin \frac{\theta_0}{2})$ değerindedir. $30^\circ$ için $1.0174$, $90^\circ$ için $1.1803$ olur ve $\theta_0$, $180^\circ$'ye yakınsarken sınırsız büyür.
:::

## Aritmetik-geometrik ortalama

Gauss bu integralleri hesaplamak için hızlı bir yol buldu.

::: definition def:ell-agm (Aritmetik-geometrik ortalama)
$a \ge b > 0$ için $a_0 = a$, $b_0 = b$ olsun ve diziler şöyle tanımlansın:
$$ a_{n+1} = \frac{a_n + b_n}{2} , \qquad b_{n+1} = \sqrt{a_n b_n} . $$ {#eq:ell-agm}
İki dizinin ortak limiti $M(a, b)$, $a$ ile $b$'nin **aritmetik-geometrik ortalama**sıdır (arithmetic-geometric mean).
:::

Limit vardır. Aritmetik ve geometrik ortalama arasındaki eşitsizlik gereğince $b_n \le b_{n+1} \le a_{n+1} \le a_n$ olur. Yani $(a_n)$ azalır, $(b_n)$ artar ve ikisi de yakınsar. Ayrıca şu eşitsizlik geçerlidir:
$$ a_{n+1} - b_{n+1} = \frac{(\sqrt{a_n} - \sqrt{b_n})^2}{2} = \frac{(a_n - b_n)^2}{2 (\sqrt{a_n} + \sqrt{b_n})^2} \le \frac{(a_n - b_n)^2}{8 b} , $$ {#eq:ell-agm-quadratic}
dolayısıyla iki limit eşittir ve doğru basamak sayısı her adımda yaklaşık iki katına çıkar. @fig:ell-agm içindeki resim, $a = \sqrt 2$ ve $b = 1$ için ilk adımları gösteriyor.

::: figure fig:ell-agm {fig=n5-ell-agm width=0.7}
$\sqrt2$ ile $1$'in aritmetik-geometrik ortalaması. $n$ numaralı satır $[b_n, a_n]$ aralığını gösterir. Aralıkların uzunlukları $0.414$, $0.018$, $3.3 \cdot 10^{-5}$ ve $1.2 \cdot 10^{-10}$'dur ve son satır $M(\sqrt 2, 1) = 1.19814023$ noktasıdır.
:::

::: theorem thm:ell-agm-period (Gauss)
$a \ge b > 0$ için şu eşitlik geçerlidir:
$$ \int_0^{\pi/2} \frac{d\varphi}{\sqrt{a^2 \cos^2 \varphi + b^2 \sin^2 \varphi}} = \int_0^{\infty} \frac{dt}{\sqrt{(t^2 + a^2)(t^2 + b^2)}} = \frac{\pi}{2 M(a, b)} . $$ {#eq:ell-agm-period}
:::

::: proof
$t = b \tan \varphi$ yerine koyma birinci integrali ikinciye çevirir. İkinciye $J(a, b)$ diyelim. $J(a, b) = J(a_1, b_1)$ olduğunu gösteririz.

$J(a_1, b_1)$ içinde $t = \frac12 (s - \frac{ab}{s})$ yerine koyun. $s$, $(0, \infty)$ üzerinde dolaşırken $t$, $\mathbb{R}$ üzerinde bir kez dolaşır ve $dt = \frac{1}{2s} (s + \frac{ab}{s}) \, ds$ olur. Kısa bir hesap şunu verir:
$$ t^2 + a_1^2 = \frac{(s^2 + a^2)(s^2 + b^2)}{4 s^2} , \qquad t^2 + b_1^2 = \frac14 \left( s + \frac{ab}{s} \right)^2 . $$
Böylece şu eşitlik elde edilir:
$$ \frac{dt}{\sqrt{(t^2 + a_1^2)(t^2 + b_1^2)}} = \frac{2 \, ds}{\sqrt{(s^2 + a^2)(s^2 + b^2)}} . $$
$J$'nin integrandı $t$'ye göre çifttir, bu yüzden $2 J(a_1, b_1) = \int_{-\infty}^{\infty} = 2 J(a, b)$ olur.

Tümevarımla her $n$ için $J(a, b) = J(a_n, b_n)$ olur. $b_n \le a_n$ olduğundan $J(a_n, b_n)$'nin integrandı $(t^2 + a_n^2)^{-1}$ ile $(t^2 + b_n^2)^{-1}$ arasındadır. $\int_0^\infty \frac{dt}{t^2 + c^2} = \frac{\pi}{2c}$ eşitliğini kullanarak $\frac{\pi}{2 a_n} \le J(a, b) \le \frac{\pi}{2 b_n}$ elde ederiz. $n \to \infty$ iken iki sınır da $\frac{\pi}{2 M(a, b)}$ değerine yakınsar.
:::

$a = 1$ ve $b = k' = \sqrt{1 - k^2}$ ile @eq:ell-agm-period içindeki birinci integral, @eq:ell-legendre-k içindeki $K(k)$ olur, çünkü $\cos^2 \varphi + k'^2 \sin^2 \varphi = 1 - k^2 \sin^2 \varphi$. Böylece şu eşitlik elde edilir:
$$ K(k) = \frac{\pi}{2 M(1, \sqrt{1 - k^2})} . $$ {#eq:ell-k-agm}
@alg:conf-schwarz-christoffel algoritması bu değeri bir kontrol olarak kullanır. @exr:conf-lemniscate içindeki lemniskat sabiti $\varpi$ için $\varpi = \sqrt2 \, K(\frac{1}{\sqrt 2}) = \pi / M(\sqrt 2, 1)$ olur. Gauss bu bağıntıyı 30 Mayıs 1799'da sayısal olarak buldu ve günlüğüne bunun analizde yeni bir alan açtığını yazdı [@cox1984].

Teorem $\wp$ fonksiyonunun periyotlarını da verir. @eq:ell-inversion içinde $t = e_1 + s^2$ yerine koyun. @eq:ell-roots gereğince $4t^3 - g_2 t - g_3 = 4 s^2 (s^2 + e_1 - e_2)(s^2 + e_1 - e_3)$ olur ve böylece şu eşitlik elde edilir:
$$ \frac{\omega_1}{2} = \int_0^\infty \frac{ds}{\sqrt{(s^2 + e_1 - e_2)(s^2 + e_1 - e_3)}} = \frac{\pi}{2 M(\sqrt{e_1 - e_3}, \sqrt{e_1 - e_2})} . $$ {#eq:ell-half-period}
Kare kafes için $e_2 = 0$ ve $e_3 = -e_1$ olur, dolayısıyla $\frac12 = \frac{\pi}{2 \sqrt{e_1} M(\sqrt2, 1)}$. Bu, @fig:ell-wp-real içindeki değer olan $e_1 = \varpi^2 \approx 6.875186$ sonucunu verir.

## Hesaplama

@eq:ell-wp kafes toplamı yavaş yakınsar ama bir hata sınırı vardır. @eq:ell-wp-term, $|\omega| \ge 2|z|$ olan terimleri sınırlar ve @prop:ell-lattice-sum ispatındaki akıl yürütme kuyruğu sınırlar.

::: algorithm alg:ell-wp (Kafes toplamıyla ℘ fonksiyonu)
1. girdi: $\omega_1, \omega_2$, $z \notin \Lambda$ olan bir nokta ve $2|z| \le n h$ olacak şekilde bir $n$ kesme sayısı
2. @eq:ell-wp ve @eq:ell-wp-prime içindeki terimleri, $\max(|m|, |k|) \le n$ olan $\omega = m \omega_1 + k \omega_2$ üzerinden toplayın
3. kalanı, $\max(|m|, |k|) > n$ olan terimlerle sınırlayın: $j$ numaralı halkada $4j$ tane $\pm \omega$ çifti vardır ve her birinde $|\omega| \ge j h$ olur
4. iki toplamı ve iki sınırı döndürün
:::

Hata $n^{-2}$ mertebesindedir, yani her ek basamak on kat iş ister. Aşağıdaki program algoritmayı izler.

```go file=examples/N5/elliptic/elliptic.go region=wp
// Wp returns the values of the Weierstrass function and of its derivative at
// z, summed over the lattice points m W1 + k W2 with max(|m|, |k|) <= n, and
// a bound for the error of each sum. The point z must not be a lattice point.
func (L Lattice) Wp(z complex128, n int) (p, dp complex128, errP, errD float64, err error) {
    h := L.height()
    if h == 0 {
        return 0, 0, 0, 0, ErrDegenerate
    }
    if 2*cmplx.Abs(z) > float64(n)*h {
        return 0, 0, 0, 0, ErrTooLarge
    }
    p = 1 / (z * z)
    dp = -2 / (z * z * z)
    for m := -n; m <= n; m++ {
        for k := -n; k <= n; k++ {
            if m == 0 && k == 0 {
                continue
            }
            w := complex(float64(m), 0)*L.W1 + complex(float64(k), 0)*L.W2
            d := z - w
            p += 1/(d*d) - 1/(w*w)
            dp += -2 / (d * d * d)
        }
    }
    // The terms for w and -w together are at most 104/9 |z|^2/|w|^4 and
    // 832/27 |z|/|w|^4 when |w| >= 2|z|; ring j has 4j pairs, |w| >= j h.
    a := cmplx.Abs(z)
    tail := 1 / (2 * math.Pow(float64(n), 2) * math.Pow(h, 4))
    errP = 4 * 104.0 / 9 * a * a * tail
    errD = 4 * 832.0 / 27 * a * tail
    return p, dp, errP, errD, nil
}
```

Aritmetik-geometrik ortalama çok daha hızlıdır. @eq:ell-half-period için $e_j$ köklerine, sonra @eq:ell-agm adımlarından birkaçına ihtiyaç vardır.

::: algorithm alg:ell-agm (Aritmetik-geometrik ortalamayla periyotlar)
1. girdi: $4x^3 - g_2 x - g_3$ polinomunun $e_1 > e_2 > e_3$ gerçek kökleri
2. $a = \sqrt{e_1 - e_3}$ ve $b = \sqrt{e_1 - e_2}$ olsun
3. $a$ ile $b$ çalışma duyarlığında eşit olana kadar $(a, b) \leftarrow (\frac{a + b}{2}, \sqrt{ab})$ işlemini yineleyin
4. $\frac{\omega_1}{2} = \frac{\pi}{2a}$ değerini döndürün
:::

```go file=examples/N5/elliptic/elliptic.go region=agm
// AGM returns the arithmetic-geometric mean of a > 0 and b > 0 and the
// number of steps until the two means agree to the precision of float64.
func AGM(a, b float64) (m float64, steps int) {
    for steps = 0; steps < 64; steps++ {
        if math.Abs(a-b) <= 4e-16*a {
            break
        }
        a, b = (a+b)/2, math.Sqrt(a*b)
    }
    return a, steps
}

// RealHalfPeriod returns the integral of 1/sqrt(4(x-e1)(x-e2)(x-e3)) over
// [e1, infinity), for real roots e1 > e2 > e3. It is the real half period
// of the lattice whose cubic has these roots.
func RealHalfPeriod(e1, e2, e3 float64) float64 {
    m, _ := AGM(math.Sqrt(e1-e3), math.Sqrt(e1-e2))
    return math.Pi / (2 * m)
}
```

$M(\sqrt2, 1)$ için döngü $4$ adımdan sonra $1.1981402347355923$ ile durur. Kare kafes ve $n = 200$ için kafes toplamı $e_1 = 6.875180$ değerini $1.5 \cdot 10^{-4}$ hata sınırıyla verir; gerçek değer $\varpi^2 = 6.875186$'dır. Bu $e_1$ ile program yarım periyodu $0.5000002$ bulur.

::: check chk:ell-integrals
(a) $a = 2$, $b = 1$ için $a_1, b_1, a_2, b_2$ değerlerini hesaplayın ve $M(2, 1)$ değerini üç basamak olarak verin. (b) $K(\frac12) = 1.68575$ ise $\theta_0 = 60^\circ$ için @eq:ell-pendulum eşitliği $T/T_0$ için ne verir? (c) @eq:ell-agm-period eşitliğini kullanarak $c > 0$ için $M(ca, cb) = c M(a, b)$ olduğunu gösterin.
:::
