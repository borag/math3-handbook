---
title: Salınımlı integralleri hesaplamak
source: content/N23-special-functions-asymptotics-approximation/06-steepest-descent/09-sdpt-computing.md
source_hash: "f49b9b2e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İyi bir yol üzerinde yamuk kuralı

$\int_0^\infty \cos \big( \frac{t^3}3 + xt \big) \, dt$ gibi bir integral sayısal bir kural için zordur: integrand azalmaz ve dalgaları gittikçe kısalır. Bir en dik iniş yolu üzerinde integrand, yavaş değişen çarpanlar farkıyla, pozitiftir ve hızlı azalır. Üstelik holomorftur. @thm:eums-trapezoid-line gereğince bu, yamuk kuralının hatasının üstel olarak küçük olduğu durumdur. Demek ki plan kısadır: yolu bulun, üzerinde bir değişken seçin ve eşit adımlardaki değerleri toplayın.

$x > 0$ ile $\mathrm{Ai}(x)$ için yol tek formülle yazılabilir. $t = a + ib$ için $\operatorname{Im} (\frac{t^3}3 - xt) = 0$ koşulu, $b = 0$ ya da bir hiperbol olan $a^2 - \frac{b^2}3 = x$'tir. Onun sağ kolunu şu biçimde alırız:
$$ t = \sqrt x \, \big( \cosh\theta + i \sqrt3 \sinh\theta \big) = 2 \sqrt x \cosh \Big( \theta + \frac{i\pi}3 \Big) , \qquad \theta \in \mathbb{R} . $$ {#eq:sdpt-airy-path}
Uçlarının yönleri $e^{\pm i\pi/3}$'tür. $4\cosh^3 y - 3\cosh y = \cosh 3y$ ile üs $\frac{t^3}3 - xt = \zeta \cosh(3\theta + i\pi) = -\zeta \cosh 3\theta$ olur. $\frac{dt}{d\theta} = \sqrt x \, (\sinh\theta + i\sqrt3 \cosh\theta)$ çarpanının tek fonksiyon olan parçasının integrale katkısı yoktur. Demek ki
$$ \mathrm{Ai}(x) = \frac{\sqrt{3x}}{2\pi} \int_{-\infty}^\infty e^{-\zeta \cosh 3\theta} \cosh\theta \, d\theta , \qquad \zeta = \tfrac23 x^{3/2} . $$ {#eq:sdpt-airy-cosh}
İki taraf da $\operatorname{Re} \zeta > 0$ olan $|\operatorname{Arg} x| < \frac\pi3$ için holomorftur (@lem:gmfn-parameter). Demek ki @eq:sdpt-airy-cosh orada da geçerlidir.

*Şerit.* $F(\theta) = e^{-\zeta \cosh 3\theta} \cosh\theta$ ve $\beta = |\operatorname{Arg} \zeta| < \frac\pi2$ olsun. $\beta + 3|v| < \frac\pi2$ olan $\theta = u + iv$ için $\cosh 3\theta = \cosh 3u \cos 3v + i \sinh 3u \sin 3v$ ve
$$ \operatorname{Re} (\zeta \cosh 3\theta) \ge |\zeta| \cosh 3u \, \big( \cos\beta \cos 3v - \sin\beta \, |\sin 3v| \big) = |\zeta| \cosh 3u \cos(\beta + 3|v|) . $$
Demek ki her $a < \frac13 (\frac\pi2 - \beta)$ için $F$ fonksiyonu, $M = \int_{-\infty}^\infty \cosh u \, e^{-|\zeta| \cosh 3u \cos(\beta + 3a)} \, du$ ile, $|\operatorname{Im} \theta| < a$ şeridinde @thm:eums-trapezoid-line teoreminin varsayımlarını sağlar. Gerçek $x$ için her $a < \frac\pi6$'ya izin vardır. Demek ki adımı $h$ olan kuralın hatası $O(e^{-2\pi a/h})$'dir.

$\theta = 0, h, \dots, (N-1)h$'deki değerleri kullanırız. $F$ çift olduğundan
$$ \mathrm{Ai}(x) \approx \frac{\sqrt{3x}}{\pi} \, h \, \Big( \frac{F(0)}2 + \sum_{k=1}^{N-1} F(kh) \Big) . $$ {#eq:sdpt-airy-rule}
Adım, kuralın hatası için küçük olmalıdır ve $Nh$ o kadar büyük olmalıdır ki $e^{-\zeta \cosh 3Nh}$, $e^{-\zeta}$'ya göre küçük olsun.

| $N$ | $x = 1$ için $h$ | Bağıl hata | $x = 5$ için $h$ | Bağıl hata |
| --- | --- | --- | --- | --- |
| $5$ | $0.25$ | $4.6 \cdot 10^{-6}$ | $0.15$ | $3.6 \cdot 10^{-7}$ |
| $10$ | $0.15$ | $9.7 \cdot 10^{-10}$ | $0.1$ | $2.2 \cdot 10^{-11}$ |
| $20$ | $0.08$ | $1.8 \cdot 10^{-18}$ | $0.05$ | $9.3 \cdot 10^{-26}$ |

Tablo 40 basamakla hesaplandı. Alışılmış bir bilgisayar sayısının 16 basamağıyla, yuvarlama son hatalardan büyüktür. @fig:sdpt-nodes düğümleri gösteriyor. Karşılaştırma için: @thm:sdpt-airy içindeki açılım, iki düzeltmeyle, $\mathrm{Ai}(5)$ için $7.8 \cdot 10^{-5}$ bağıl hatası verir ve sabit bir $x$'te her doğruluğa ulaşamaz.

::: figure fig:sdpt-nodes {fig=n23-sdpt-nodes width=1}
Solda: $x = 5$ için @eq:sdpt-airy-path yolu ve $|k| \le 9$ ve $h = 0.1$ ile 19 düğüm $\theta = kh$. Sağda: toplamın bütün terimleriyle, $\mathrm{Ai}(5)$ ve $\mathrm{Ai}(1)$ için kuralın bağıl hatası, $\frac1h$'nin fonksiyonu olarak, logaritmik ölçekte.
:::

## Yolu bulmak

Başka fonksiyonlar için yolun bir formülü bilinmez. O zaman yolu bir program bulabilir.

*Eyer noktaları.* $f'(z) = 0$'ı, birkaç başlangıç noktasından Newton yöntemiyle çözün. [[argument-principle]] verilen bir bölgede kaç sıfır olduğunu söyler, böylece birinin eksik olup olmadığını görebiliriz.

*Yol.* Basit bir $z_0$ eyer noktasından, $f''(z_0) \, \omega^2 < 0$ olan bir $\omega$ yönünde kısa bir adım gidin. Sonra $\operatorname{Re} f$'nin en hızlı azaldığı $-\overline{f'(z)}$ yönünde adımlar atın. Her adımdan sonra Newton yönteminin birkaç adımıyla $\operatorname{Im} f = \operatorname{Im} f(z_0)$ eğrisine dönün. Aşağıdaki program bunu yapar. `f` argümanı $f$, $f'$ ve $f''$'nün değerlerini döndürür.

```go file=examples/N23/steepest/path.go region=trace
// Trace follows the path of steepest descent of Re f from the simple saddle
// point z0 to the side of the direction dir. It returns z0 and n more points
// with the distance of about h. The function argument returns the value and
// the first two derivatives.
func Trace(f func(complex128) (w, d1, d2 complex128),
    z0, dir complex128, h float64, n int) []complex128 {
    w0, _, d2 := f(z0)
    u := cmplx.Sqrt(-1 / d2) // now d2 u^2 = -1
    if real(u*cmplx.Conj(dir)) < 0 {
        u = -u
    }
    z := z0 + u*complex(h/cmplx.Abs(u), 0)
    path := []complex128{z0}
    for {
        for i := 0; i < 3; i++ { // Newton steps back to Im f = Im w0
            w, d1, _ := f(z)
            z -= complex(0, imag(w-w0)) / d1
        }
        path = append(path, z)
        if len(path) > n {
            return path
        }
        _, d1, _ := f(z)
        z -= complex(h/cmplx.Abs(d1), 0) * cmplx.Conj(d1)
    }
}
```

*Test.* Bir yolu kullanmadan önce, onun aynı integrali verdiğini bilmeliyiz. Kontrol edilecek üç nokta vardır.

1. Eski ve yeni yol arasında $f$'nin ya da $g$'nin bir tekilliği yoktur ve hiçbir dal kesimi geçilmez.
2. Yeni yol eskisiyle aynı vadilerde biter. Bir uç sonsuzdaysa, @thm:sdpt-airy teoreminin ispatındaki gibi, iki yol arasındaki yayların limitte katkısının olmadığını gösterin.
3. Yeni yolun en yüksek eyer noktası zorunludur. Yol onun altından geçebiliyorsa, bu noktanın terimi integrale ait değildir.

Sayısal bir kontrol olarak integrali, orta büyüklükte bir $x$ ile iki farklı yol üzerinde, örneğin bir çokgen ve programın yolu üzerinde hesaplayın.

::: pitfall pit:sdpt-not-crossed (Terim vermeyen bir eyer noktası)
$x > 0$ ile $\mathrm{Ai}(x)$ için üssün eyer noktaları $\sqrt x$ ve $-\sqrt x$'tir, değerleri $-\zeta$ ve $+\zeta$'dır. İkincisi daha yüksektir. $f'(z) = 0$'ın her çözümü için bir terim ekleseydik $e^\zeta$ büyüklüğünde bir fonksiyon elde ederdik, oysa $\mathrm{Ai}(x)$, $e^{-\zeta}$ büyüklüğündedir. $\infty e^{-i\pi/3}$'ten $\infty e^{i\pi/3}$'e giden yol $-\sqrt x$'ten geçmez, dolayısıyla bu nokta terim vermez. Bir eyer noktası yalnızca kaydırılan yol ondan geçerse sayılır. $\mathrm{Bi}(x)$'in iki yolu $-\sqrt x$'ten geçer ve orada onun terimi baş terimdir.
:::

::: check chk:sdpt-computing
1. Tabloya göre, $\mathrm{Ai}(5)$ için $10^{-10}$'un altında bir bağıl hatayla @eq:sdpt-airy-rule kaç $F$ değeri gerektirir?
2. Sabit bir $h$ için hata, $N$ büyürken neden 0'a gitmez?
3. $\operatorname{Arg} x$, $\frac\pi3$'e yaklaşırken @eq:sdpt-airy-cosh içinde ne olur?
:::
