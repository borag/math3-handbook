---
title: Daha iyi bir kontur üzerinde ters çevirme
source: content/N23-special-functions-asymptotics-approximation/10-laplace-transform/09-lopc-talbot.md
source_hash: "dfb84364"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Doğru neden yavaştır

$F(s)$ için bir programdan $f(t)$ sayılarını istiyoruz. Bromwich integrali kötü bir başlangıçtır. Doğru üzerinde $|e^{st}|$'nin büyüklüğü sabittir, $e^{ct}$'dir, dolayısıyla integrandı yalnızca $F$ küçültür. $F(s) = \frac{1}{s^2 + 1}$, $t = 1$ ve $c = 1$ için $1 - 100i$'den $1 + 100i$'ye integral $\sin 1$'den $4 \cdot 10^{-5}$ kadar farklıdır. Hiçbir sayısal integrasyon kuralı bu doğru parçası üzerinde daha iyisini yapamaz.

Cauchy teoremi gereğince doğruyu bükebiliriz. Uçları sola giderse, @sec:lopc-heat kısmındaki ilmek üzerinde olduğu gibi, $|e^{st}| = e^{t \operatorname{Re} s}$ yol boyunca üstel olarak azalır. Bükülmüş yol $F$'nin tekil bir noktasını geçmemelidir. Kontur negatif eksenin çevresinden dolanan pürüzsüz bir eğriyse ve integral yamuk kuralıyla hesaplanırsa bu fikir **Talbot yöntemi** (Talbot's method) adını taşır. @fig:lopc-talbot bu türden bir kontur gösteriyor.

::: figure fig:lopc-talbot {fig=n23-lopc-talbot width=0.9}
$N = 16$ ve $t = 1$ için 16 düğümüyle @eq:lopc-talbot-contour konturu. Renk tonları $e^{st}$'nin büyüklüğünü gösterir: sanal eksenin sağında 1'den büyük, solda $10^{-8}$'den küçüğe kadar. Sol uçlardaki düğümlerin katkısı neredeyse yoktur. Çarpı işaretleri $\frac{1}{s^2 + 1}$'in $\pm i$ kutuplarıdır.
:::

## Bir parabol ve yamuk kuralı

En basit kontur bir paraboldür. $\mu > 0$ için şöyle olsun:
$$ s(u) = \mu (1 + iu)^2 = \mu (1 - u^2) + 2i\mu u \qquad (u \in \mathbb{R}) . $$ {#eq:lopc-parabola}
$F$ yarıklı düzlemde holomorf olsun ve $|s| \ge s_1$ için $|F(s)| \le C$ olsun. @thm:lopc-large-time teoremindeki gibi $f(t)$'yi bükülmüş yol üzerindeki integral olarak alırız. $\mu > s_1$ ile
$$ f(t) = \int_{-\infty}^\infty g(u) \, du , \qquad g(u) = \frac{1}{2\pi i} \, e^{t s(u)} F(s(u)) \, s'(u) , \qquad f(t) \approx h \sum_{k=-N}^{N} g(kh) . $$ {#eq:lopc-parabola-rule}
Bu toplam neden iyidir? $|{\operatorname{Im} u}| < 1$ şeridinde $1 + iu$ sayısının gerçek kısmı pozitiftir. Demek ki $s(u)$ yarıklı düzlemde kalır ve $g$ orada holomorftur. Bu, @thm:eums-trapezoid-line teoreminin durumudur. $0 < a < 1$ ve $\mu (1 - a)^2 \ge s_1$ olsun. $|b| \le a$ olan $u = x + ib$ için $|s(u)| \ge \mu (1 - a)^2$ ve $\operatorname{Re} s(u) = \mu \big( (1 - b)^2 - x^2 \big)$'dir. Demek ki
$$ |g(x + ib)| \le \frac{C \mu}{\pi} \, (2 + |x|) \, e^{\mu t (1 + a)^2 - \mu t x^2} , $$
ve sonsuz toplamın hatası, $\mu t$ alttan sınırlıyken, en çok bir sabit çarpı $\mu \, e^{\mu t (1 + a)^2 - 2\pi a/h}$'dir. Dışarıda bıraktığımız terimlerin büyüklüğü $e^{\mu t (1 - (Nh)^2)}$'dir.

Şimdi $\mu$ ve $h$, $N$'ye bağlı olmalıdır.
$$ h = \frac3N , \qquad \mu = \frac{\pi N}{12 t} $$ {#eq:lopc-parabola-parameters}
ile birinci üs $-\frac{\pi N}{12} \big( 8a - (1 + a)^2 \big)$'dir ve $a \to 1$ için $-\frac{\pi N}{3}$'e yakınsar. İkincisi $-\frac{2\pi N}{3}$'tür. Demek ki sabit bir $t$ için hata, her $\beta < \frac\pi3$ için $O(e^{-\beta N})$'dir. Weideman ve Trefethen şeridin iki yanını ayrı ayrı ele alır. Şeridin üst yarısında $e^{ts}$ daha küçüktür ve alt yarısında $\operatorname{Im} u = -1$'in ötesine geçilebilir. Bu daha iyi incelemeyle, @eq:lopc-parabola-parameters parametrelerinin $e^{-2\pi N/3}$ büyüklüğünde üç hatayı dengelediğini bulurlar [@weidemantrefethen2007]. Demek ki her yanda bir düğüm daha, hatayı yaklaşık 8'e böler. $f(1) = \operatorname{erfc}(\frac12)$ ve $N = 8$, yani 17 düğüm, ile yaptığımız testte hata $1.1 \cdot 10^{-7}$ idi ve $e^{-2\pi N/3}$, $5.3 \cdot 10^{-8}$'dir.

## Talbot konturu

Talbot, $-\pi < \theta < \pi$ için $\theta \cot\theta + i\theta$ eğrisini bir kaydırma ve ölçek çarpanlarıyla kullandı. Sabitleri iyi olan bir biçimi şudur [@trefethenweideman2014, Kısım 16]:
$$ s(\theta) = \frac Nt \big( -0.6122 + 0.5017 \, \theta \cot(0.6407 \, \theta) + 0.2645 \, i\theta \big) , \qquad -\pi \le \theta \le \pi , $$ {#eq:lopc-talbot-contour}
burada düğümlerin $N$ sayısı bir çift sayıdır ve düğümler $[-\pi, \pi]$'nin $N$ eşit parçasının orta noktalarındadır:
$$ f(t) \approx \frac{1}{iN} \sum_{k=0}^{N-1} e^{s(\theta_k) t} F(s(\theta_k)) \, s'(\theta_k) , \qquad \theta_k = -\pi + \frac{(2k + 1)\pi}{N} . $$ {#eq:lopc-talbot-rule}
Kontur sonludur. Uçlarının gerçek kısmı $-1.358 \, \frac Nt$'dir, dolayısıyla eksik olan kısmın büyüklüğü $e^{-1.36 N}$'dir. Sabitler, bütün tekillikleri negatif gerçek eksen üzerinde olan bir $F$ için yamuk kuralının hatası da bu büyüklükte olacak biçimde seçilmiştir. Gerçek bir $f$ için düğümler eşlenik çiftler hâlinde gelir ve $F$'nin $\frac N2$ değeri yeter.

```go file=examples/N23/laplace/talbot.go region=talbot
sum := 0.0
for k := 0; k < n; k++ {
    th := -math.Pi + float64(2*k+1)*math.Pi/float64(n)
    sin, cos := math.Sincos(0.6407 * th)
    cot := cos / sin
    s := complex(r*(-0.6122+0.5017*th*cot), r*0.2645*th)
    ds := complex(r*0.5017*(cot-0.6407*th/(sin*sin)), r*0.2645)
    sum += imag(cmplx.Exp(s*complex(t, 0)) * F(s) * ds)
}
return sum / float64(n)
```

Burada `r`, $\frac Nt$'dir ve $f$ gerçektir, dolayısıyla @eq:lopc-talbot-rule toplamının yalnızca gerçek kısmı gerekir.

::: example ex:lopc-talbot ($t = 1$'de iki dönüşüm)
$f(1) = \sin 1 = 0.8414709848$ olan $\frac{1}{s^2 + 1}$'i ve $f(1) = \operatorname{erfc}(\frac12) = 0.4795001222$ olan $\frac1s e^{-\sqrt s}$'yi (@prop:lopc-heat) alırız. Tabloda, 40 basamaklı aritmetikte, @eq:lopc-talbot-rule kuralının hatası, yaklaşım eksi değer, vardır.

| $N$ | $\frac{1}{s^2 + 1}$ için hata | $\frac1s e^{-\sqrt s}$ için hata |
| --- | --- | --- |
| 8 | $-1.7 \cdot 10^{-2}$ | $-3.9 \cdot 10^{-5}$ |
| 16 | $5.4 \cdot 10^{-6}$ | $-7.9 \cdot 10^{-10}$ |
| 24 | $1.2 \cdot 10^{-10}$ | $-1.6 \cdot 10^{-14}$ |
| 32 | $-1.7 \cdot 10^{-13}$ | $-3.5 \cdot 10^{-19}$ |

İkinci hata sütununda 8 düğüm daha, hatayı $4 \cdot 10^4$ ile $5 \cdot 10^4$ arasında bir çarpana böler. Bu, $e^{1.36 \cdot 8} \approx 5 \cdot 10^4$ ile uyuşur. Birinci hata sütunu daha kötüdür, çünkü $\pm i$ kutupları negatif eksen üzerinde değildir. Konturun büyüklüğü $\frac Nt$'dir ve küçük $N$ için kutuplar, bu büyüklüğe göre, kontura yakındır.
:::

53 ikili basamaklı olağan aritmetikte ne olur? En büyük terimin büyüklüğü $e^{0.17 N}$'dir, çünkü kontur gerçek ekseni $0.1708 \, \frac Nt$'de keser. Demek ki yuvarlama hatası $N$ ile büyür. Programımızla $\frac{1}{s^2 + 1}$ için hata $N = 32$'de ve $N = 48$'de modülce $10^{-12}$'nin altındaydı ve $N = 128$'de $4 \cdot 10^{-9}$'du. Bunlar gözlemdir ve başka makineler başka basamaklar verebilir. Bu aritmetikte yaklaşık 24 ile 32 arasında düğüm iyi bir seçimdir ve daha çok düğüm zarar verir.

::: pitfall pit:lopc-talbot-poles (Bütün tekil noktalar sol yanda olmalıdır)
Kontur $t$'ye bağlıdır. $z = st$ değişkeninde sabittir ve sanal ekseni $\pm 0.3268 \, i N$'de keser. $\frac{1}{s^2 + 1}$'in $\pm i$ kutupları bu değişkende $\pm it$ noktalarıdır. Demek ki $t > 0.3268 \, N$ için yanlış yandadırlar ve kural integrali onlarsız hesaplar. $N = 24$ ile:

| $t$ | sonuç | $\sin t$ |
| --- | --- | --- |
| 1 | 0.841471 | 0.841471 |
| 5 | -0.957206 | -0.958924 |
| 10 | 0.021314 | -0.544021 |
| 30 | -0.000000 | -0.988032 |

Son sonuç küçüktür ve bir sönme gibi görünür, ama yanlıştır. $t = 30$'da kutupların sol yanda olması için $N \ge 92$ gerekir ve o zaman yuvarlama basamakları alıp götürür. Böyle bir $F$ için kutuplardaki rezidüleri ya da konturun bir kaydırılmasını kullanın.
:::

$N$'nin ikinci bir değeri iyi bir testtir, çünkü kontur $N$ ile değişir. $t = 10$ için 24 ve 32 düğümle değerler $0.0213$ ve $-0.2236$'dır, dolayısıyla sonuca güvenilemez. $t = 30$ için bu test yardım etmez: iki sonuç da 0'a yakındır. Demek ki $F$'nin nerede tekil olduğunu bilmek gerekir.

::: check chk:lopc-talbot
1. $\frac{1}{s^2 + 4}$'ün kutuplarının $t = 3$'te @eq:lopc-talbot-contour konturunun solunda kalması için hangi $N$ gerekir?
2. $F(s) = \frac{1}{s - 2}$ ve $t = 1$ için $s = 2$ noktası da konturun solunda olmalıdır. Hangi $N$'ler için böyledir? $F(s) = \frac{1}{s - 50}$ ise ne yapabilirsiniz?
3. $F(s) = \frac{1 - e^{-s}}{s}$ ve $t < 1$ için, bu $F$ bir tam fonksiyon olduğu hâlde, yöntem neden işlemez?
:::
