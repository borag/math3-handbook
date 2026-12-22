---
title: "En hızlı iniş"
source: content/C8-classical-mechanics/03-variational-principles/01-varp-opening.md
source_hash: "6791f4db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Haziran 1696'da Johann Bernoulli, Avrupa'nın matematikçilerinden iki nokta arasındaki en hızlı iniş eğrisini istedi [@bernoulli1696]. Bu eğriye, Yunancada en kısa ve zaman anlamına gelen sözcüklerden, **brakistokron** (brachistochrone) denir. Problemini bir integral olarak yazıyor ve bu integrali @fig:varp-opening içindeki teller için hesaplıyoruz.

## Bir tel boyunca geçen süre

Boncuğun kütlesi $m$ olsun ve $y$ derinliğini başlangıçtan aşağıya doğru ölçelim. Telin kuvveti tele diktir ve iş yapmaz. Demek ki $\frac12 m v^2 - mgy$ enerjisi başlangıçtaki değerini, yani $0$'ı korur ve $y$ derinliğindeki hız $v = \sqrt{2gy}$'dir.

Tel, $0 \le s \le 1$ için $\sigma(s) = (x(s), y(s))$ olsun; bu, $\sigma(0) = (0, 0)$ ve $s > 0$ için $y(s) > 0$ olan bir $C^1$ eğrisidir. Uzunluğu $\lvert\sigma'(s)\rvert \, ds$ olan bir parça $\lvert\sigma'(s)\rvert \, ds/v$ sürede geçilir. İniş süresi şudur:
$$ T(\sigma) = \int_0^1 \frac{\lvert\sigma'(s)\rvert}{\sqrt{2g\,y(s)}} \, ds . $$ {#eq:varp-descent-time}
$s = 0$'da integrand sınırlı olmayabilir, çünkü boncuk durgun hâlden başlar. $y'(0) > 0$ ise bir $c > 0$ ve bütün $s \in [0, 1]$ için $y(s) \ge cs$'dir. O zaman integrand, bir $C$ sabitiyle, en çok $C/\sqrt s$'dir ve has olmayan integral yakınsar.

$a \ge 0$ ve $b > 0$ olmak üzere, $(a, b)$ noktasına giden $\sigma(s) = (as, bs)$ doğru parçasının süresi şudur:
$$ T = \sqrt{\frac{a^2 + b^2}{2gb}} \int_0^1 \frac{ds}{\sqrt s} = \sqrt{\frac{2(a^2 + b^2)}{gb}} . $$ {#eq:varp-line-time}
$x = r(\theta - \sin\theta)$, $y = r(1 - \cos\theta)$ sikloidi (@def:pmc-cycloid) için uzunluk elemanı $r\sqrt{2 - 2\cos\theta} \, d\theta$, hız ise $\sqrt{2gr(1 - \cos\theta)}$'dır. Oran sabittir: $\sqrt{r/g} \, d\theta$. Demek ki boncuk, parametresi $\theta_1$ olan noktaya şu anda ulaşır:
$$ T = \theta_1 \sqrt{r/g} . $$ {#eq:varp-cycloid-time}

## Sürenin hesaplanması

::: algorithm alg:varp-descent-time (Bir eğri boyunca iniş süresi)
1. girdi: $[0, 1]$ üzerinde $y(0) = 0$, $y'(0) > 0$ ve $(0, 1]$ üzerinde $y > 0$ olan bir $(x(s), y(s))$ $C^1$ eğrisi; $g > 0$; $n \ge 1$ düğüm sayısı
2. $\Sigma = 0$ olsun
3. $i = 0, \dots, n - 1$ için: $u = (i + \frac12)/n$ ve $s = u^2$ olsun ve $\Sigma$'ya $2u\lvert\sigma'(s)\rvert/\sqrt{2g\,y(s)}$ ekleyin
4. $\Sigma/n$ döndürün
:::

$s = u^2$ değişken değiştirmesi, @eq:varp-descent-time integralini $f(u) = 2u\lvert\sigma'(u^2)\rvert/\sqrt{2g\,y(u^2)}$ fonksiyonunun $[0, 1]$ üzerindeki integraline çevirir. $y(u^2)/u^2 \to y'(0) > 0$ olduğundan $f$ fonksiyonunun $u = 0$'da sonlu bir limiti vardır. Demek ki $f$ sürekli bir fonksiyona genişler ve orta nokta toplamları integraline yakınsar. Düğümler hiçbir zaman $0$ değildir, dolayısıyla 3. adım pozitif bir sayıya böler. `variational` paketinin `DescentTime` fonksiyonu bu adımları uygular.

```go file=examples/C8/variational/variational.go region=descent
sum := 0.0
for i := 0; i < n; i++ {
    u := (float64(i) + 0.5) / float64(n)
    s := u * u
    speed := math.Sqrt(2 * g * y(s))
    sum += 2 * u * math.Hypot(dx(s), dy(s)) / speed
}
return sum / float64(n)
```

::: example ex:varp-descent-times (Bir noktaya dört tel)
$(a, b) = (\pi, 2)$ ve $g = 9.81$ olsun. $r = 1$ olan sikloit bu noktaya $\theta_1 = \pi$'de, kendi en alçak noktasında ulaşır. Algoritmayı kullanmak için $\theta = \pi\sqrt s$ koyun. O zaman $y'(0) = \pi^2/2 > 0$'dır ve $f$ sabittir.

| Tel | s cinsinden süre |
| --- | --- |
| doğru parçası, @eq:varp-line-time | $1.18904$ |
| merkezi $(R, 0)$ olan çemberin yayı, $R = (\pi^2 + 4)/(2\pi) = 2.20742$ | $1.02848$ |
| $y = 2\sqrt{x/\pi}$ parabolü | $1.01287$ |
| sikloit, $\pi/\sqrt g$ | $1.00303$ |

Doğru parçası, sikloitten yaklaşık $\%19$ daha uzun sürer. Dik bir başlangıç hızı erken verir ve bu kazanç, daha uzun yoldan gelen kayıptan büyüktür. Galileo, çember yaylarının kirişlerinden daha hızlı olduğunu biliyordu ve buradan, çember yayının en hızlı yol olduğu sonucunu çıkardı [@galilei1914, Üçüncü Gün]. Tablo bunun böyle olmadığını gösterir.
:::

Bir örnek tablosu, sikloidin bütün eğriler arasında en iyisi olduğunu gösteremez. Bunun için, en iyi eğrinin sağlaması gereken bir koşula ihtiyacımız vardır.

::: check chk:varp-opening
1. $a = 0$ olduğunda @eq:varp-line-time eşitliğinin $b$ yüksekliğinden serbest düşme süresini verdiğini kontrol edin.
2. Düz bir telin ucu, $a > 0$ olmak üzere, $x = a$ düşey doğrusu üzerinde bulunmalıdır. Hangi uç en kısa süreyi verir ve bu süre nedir?
3. Bir tel, $\sigma(s) = (s, s^2)$ olarak, yatay başlar. @eq:varp-descent-time ne verir ve boncuk ne yapar?
:::
