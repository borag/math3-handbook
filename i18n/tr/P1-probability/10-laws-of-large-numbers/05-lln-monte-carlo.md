---
title: Monte Carlo integrali
source: content/P1-probability/10-laws-of-large-numbers/05-lln-monte-carlo.md
source_hash: "ddcc92f4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\int_0^2 e^{-x^2} \, dx$ nasıl hesaplanır? Bu fonksiyonun temel fonksiyonlarla yazılabilen bir ters türevi yoktur. Analiz dersindeki sayısal kurallar (N1, Bölüm 13) fonksiyonu bir nokta ızgarasında hesaplar ve tek boyutta iyi çalışır. Şimdi 10 boyutlu bir küp üzerinde bir integral düşünün. Her kenarında yalnızca 10 nokta olan bir ızgarada $10^{10}$ nokta vardır. Bu, hiçbir bilgisayarın başa çıkamayacağı kadar çoktur. Büyük sayılar yasaları, boyuta aldırmayan bir yöntem verir: fonksiyonu rastgele noktalarda hesaplayın ve aritmetik ortalamayı alın.

## Yöntem

$U$, $[a, b]$ üzerinde düzgün dağılsın. Yoğunluğu $[a, b]$ üzerinde $\frac{1}{b-a}$'dır. Bu yüzden $[a, b]$ üzerinde integrallenebilir bir $g$ fonksiyonu için şu eşitlik vardır:
$$ \mathbb{E}\big[(b - a) \, g(U)\big] = \int_a^b (b - a) \, g(x) \, \frac{1}{b - a} \, dx = \int_a^b g(x) \, dx . $$
Demek ki integral, $Y = (b - a) \, g(U)$ rastgele değişkeninin ortalamasıdır. Bağımsız ve aynı dağılımlı $U_1, \ldots, U_n$ kopyalarını çekin ve $Y_i = (b-a) \, g(U_i)$ değerlerinin aritmetik ortalamasını alın. Güçlü yasaya (@thm:strong-law) göre bu ortalama hemen hemen kesin olarak integrale yakınsar. Hoeffding eşitsizliğine (@thm:hoeffding) göre, $[a, b]$ üzerinde $m \le g \le M$ ise $Y_i$ değerleri uzunluğu $(b - a)(M - m)$ olan bir aralıkta kalır ve en az $1 - \delta$ olasılıkla hata en çok şu değer olur:
$$ \varepsilon_n = (b - a)(M - m) \sqrt{\frac{\ln(2/\delta)}{2n}} $$
Bu yönteme **Monte Carlo integrali** (Monte Carlo integration) denir. Nicholas Metropolis ve Stanisław Ulam ona 1949'da kumarhanenin adını verdi. Yöntem ilk olarak, nükleer fizik problemleri için erken elektronik bilgisayarlarda kullanıldı [@metropolis1949].

::: algorithm alg:monte-carlo (Hata çubuğuyla Monte Carlo integrali)
1. girdi: $[a, b]$ üzerinde $m \le g \le M$ olan bir $g$, bir $n$ sayısı ve bir $\delta$ riski
2. $\overline{y} = 0$ olsun
3. $i = 1, 2, \ldots, n$ için:
4. | $[a, b]$ içinde düzgün bir $u$ çekin ve $y = (b - a) \, g(u)$ olsun
5. | $\overline{y} = \overline{y} + (y - \overline{y}) / i$ olsun
6. $\varepsilon = (b - a)(M - m) \sqrt{\ln(2/\delta) / (2n)}$ olsun
7. $\overline{y}$ kestirimini ve $\varepsilon$ hata çubuğunu döndürün
:::

::: lean alg:monte-carlo
:::

Algoritmanın 5. adımı, ilk $i$ değerin ortalamasını büyük bir toplam tutmadan günceller. `examples/P1/montecarlo` içindeki Go fonksiyonu `Mean`, bir örnek döndüren `draw` fonksiyonuyla verilen her sınırlı rastgele değişken için bu döngüyü çalıştırır. Ayrıca, Bölüm 11'deki standart hata için sapmaların kareler toplamını da tutar.

```go file=examples/P1/montecarlo/montecarlo.go region=mean
mean, m2 := 0.0, 0.0
for i := 1; i <= n; i++ {
    y := draw(rng)
    d := y - mean
    mean += d / float64(i) // the mean of the first i samples
    m2 += d * (y - mean)   // the sum of squared deviations from it
}
half := HoeffdingHalfWidth(lo, hi, n, delta)
```

İntegral almak için `draw`, $(b - a) \, g(U)$ değerini döndürür:

```go file=examples/P1/montecarlo/montecarlo.go region=integrate
w := b - a
draw := func(r *rand.Rand) float64 {
    return w * g(a+w*r.Float64()) // (b - a) g(U) with U uniform on [a, b]
}
return Mean(rng, n, draw, w*glo, w*ghi, delta)
```

$0 \le g \le 1$, $10^5$ nokta ve $\delta = 0.001$ ile $\int_0^2 e^{-x^2} \, dx$ için program $0.8853 \pm 0.0123$ verir. Kesin değer $\frac{\sqrt\pi}{2} \operatorname{erf}(2) \approx 0.8821$'dir ve aralığın içindedir.

## $\pi$'yi kestirmek

Birim karede düzgün dağılan bir $(U, V)$ noktası, $x^2 + y^2 \le 1$ çeyrek diskinin içine $\frac\pi4$ olasılıkla düşer. Bu, çeyrek diskin alanıdır. Böylece $Y = 4 \cdot \mathbf{1}\{U^2 + V^2 \le 1\}$ değişkeninin ortalaması $\pi$'dir ve değerleri $[0, 4]$ içinde kalır. Bu, iki boyutta bir Monte Carlo integralidir. @fig:lln-monte-carlo-pi noktaları ve kestirimleri gösteriyor.

```go file=examples/P1/montecarlo/montecarlo.go region=pi
draw := func(r *rand.Rand) float64 {
    x, y := r.Float64(), r.Float64()
    if x*x+y*y <= 1 {
        return 4
    }
    return 0
}
return Mean(rng, n, draw, 0, 4, delta)
```

::: figure fig:lln-monte-carlo-pi {fig=p1-monte-carlo-pi width=1}
Monte Carlo ile $\pi$'nin kestirimi. (a) Birim karede 1000 düzgün nokta. Çeyrek diskin içindeki noktalar vurgu renginde gösterilmiştir ve oranlarının 4 katı $\pi$'yi kestirir. (b) Nokta sayısı $n$'ye karşı kestirim, logaritmik ölçekte. $\delta = 0.05$ için Hoeffding aralığı renkli bir bant olarak çizilmiştir. Bant $\frac{1}{\sqrt n}$ gibi daralır ve bu çalıştırmada $\pi$'yi (yatay doğru) her zaman içerir.
:::

Sabit bir tohum ve $\delta = 0.05$ ile program şu kestirimleri yazdırdı. Son sütun, örneklem standart sapmasının $\sqrt n$'ye bölümü olan standart hatadır. Bunu Bölüm 11 açıklar.

| nokta sayısı $n$ | kestirim | hata | Hoeffding $\pm \varepsilon_n$ | standart hata |
|---:|---:|---:|---:|---:|
| 100 | 3.44000 | 0.29841 | 0.54324 | 0.13949 |
| 1000 | 3.15600 | 0.01441 | 0.17179 | 0.05164 |
| 10000 | 3.13000 | $-0.01159$ | 0.05432 | 0.01650 |
| 100000 | 3.14016 | $-0.00143$ | 0.01718 | 0.00520 |
| 1000000 | 3.14061 | $-0.00098$ | 0.00543 | 0.00164 |
| 10000000 | 3.14126 | $-0.00033$ | 0.00172 | 0.00052 |

$n$ her 100 katına çıktığında bir doğru basamak daha kazanılır, çünkü hata $\frac{1}{\sqrt n}$ gibi küçülür. Bu yavaştır. Tek değişkenli pürüzsüz bir fonksiyon için $n$ noktalı yamuk kuralının hatası $\frac{1}{n^2}$ mertebesindedir ve çok daha iyidir. Ama Monte Carlo'nun $\frac{1}{\sqrt n}$ hızı her boyutta aynıdır, çünkü Hoeffding eşitsizliği boyutu görmez. $d$ boyutta $n$ noktalı yamuk kuralının hatası $n^{-2/d}$ mertebesindedir ve bu, $d > 4$ için $\frac{1}{\sqrt n}$'den kötüdür. Monte Carlo'nun fizikte, finansta ve istatistikte çok boyutlu integraller için tercih edilen yöntem olmasının nedeni budur.

Hata çubuklarını kontrol etmek için testler, her biri 1000 noktalı 2000 çalıştırma yaptı. $\delta = 0.05$ için Hoeffding aralığı $\pi$'yi 1998 çalıştırmada içerdi. Garanti “en az $\%95$”tir. Gerçek kapsama oranı daha yüksektir, çünkü Hoeffding eşitsizliği $[0, 4]$ üzerindeki bütün dağılımlar için geçerlidir ve bu dağılım için sıkı değildir. Bölüm 11, kapsama oranı anma değere yakın, daha kısa aralıklar verir. Bölüm 13 ise varyansın kendisini azaltır.

::: pitfall pit:lln-mc-unbounded (Hata çubuğu için sınırlar gerekir)
Hoeffding hata çubuğu $m \le g \le M$ sınırlarını ister. $(0, 1]$ üzerinde $g(x) = x^{-3/4}$ gibi sınırsız bir fonksiyon için güçlü yasa yine de $\int_0^1 g = 4$ değerine yakınsamayı verir, ama bu türden bir hata çubuğu yoktur. Burada $\int_0^1 g^2 = \infty$ olduğundan $Y$'nin varyansı yoktur: kestirimler seyrek ve büyük sıçramalarla hareket eder ve standart hata bile yanıltır.
:::

::: check chk:lln-monte-carlo
1. $\int_0^1 \sqrt{1 - x^2} \, dx$ integralini bir ortalama olarak yazın ve $n = 10^4$ ile $\delta = 0.05$ için Hoeffding hata çubuğunu verin.
2. Hoeffding eşitsizliğine göre, @alg:monte-carlo ile $\pi$'yi $0.05$ riskle $\pm 0.001$ doğrulukla kestirmek için kaç nokta gerekir?
3. Monte Carlo'nun hata çubuğu neden boyuta bağlı değildir, ızgara kuralının hatası ise bağlıdır?
:::
