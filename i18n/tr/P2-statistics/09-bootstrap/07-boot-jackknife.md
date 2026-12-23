---
title: Jackknife
source: content/P2-statistics/09-bootstrap/07-boot-jackknife.md
source_hash: "f2ac792a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bilgisayarlar binlerce yeniden örneklem çekebilmeden önce istatistikçiler daha küçük bir alt örneklem kümesi kullanıyordu: her biri bir gözlemi dışarıda bırakan $n$ örneklem. Bu yönteme jackknife denir. İstatistiğin yalnızca $n$ kez hesaplanmasını gerektirir, bir yanlılığın $\frac1n$ terimini tam olarak ortadan kaldırır ve pürüzsüz istatistikler için bootstrap'inkine yakın bir standart hata verir. Ortanca için başarısız olur.

## Birini dışarıda bırakan kestirimler

::: definition def:boot-jackknife (Jackknife)
$\hat\theta = s(x_1, \dots, x_n)$ olsun. Birini dışarıda bırakan kestirim $\hat\theta_{(i)}$, $x_i$ olmadan kalan $n - 1$ değerin istatistiğidir ve $\hat\theta_{(\cdot)} = \frac1n \sum_i \hat\theta_{(i)}$ bunların ortalamasıdır. $\hat\theta$'nın yanlılığının ve varyansının **jackknife** kestirimleri şunlardır:
$$ \hat b_J = (n - 1)\big( \hat\theta_{(\cdot)} - \hat\theta \big) , \qquad v_J = \frac{n - 1}{n} \sum_{i=1}^n \big( \hat\theta_{(i)} - \hat\theta_{(\cdot)} \big)^2 . $$
Yanlılığı düzeltilmiş kestirim $\hat\theta_J = \hat\theta - \hat b_J = n\hat\theta - (n - 1)\hat\theta_{(\cdot)}$'dir ve $\sqrt{v_J}$ jackknife standart hatasıdır.
:::

::: lean def:boot-jackknife
:::

$n - 1$ çarpanları garip görünür. Birini dışarıda bırakan kestirimler birbirine, $\hat\theta$'nın bağımsız kopyalarının olacağından çok daha yakındır, çünkü herhangi ikisi $n - 2$ değeri paylaşır. Çarpanlar bunu telafi eder; sonraki iki sonuç bunu gösteriyor.

::: algorithm alg:boot-jackknife (Jackknife)
Girdi: $x_1, \dots, x_n$ verisi ve bir $s$ istatistiği. Çıktı: birini dışarıda bırakan kestirimler, $\hat b_J$ ve $\sqrt{v_J}$.

1. $i = 1, \dots, n$ için $\hat\theta_{(i)}$ değerini, $x_i$ olmadan kalan verinin $s$ değerine eşitleyin.
2. Bunların ortalaması $\hat\theta_{(\cdot)}$'yı ve örneklem varyansı $w$'yu hesaplayın.
3. $\hat b_J = (n - 1)(\hat\theta_{(\cdot)} - s(x))$ ve $\sqrt{v_J} = \sqrt{\frac{(n-1)^2}{n} w}$ değerlerini döndürün.
:::

```go file=examples/P2/bootstrap/bootstrap.go region=jackknife
n := len(x)
loo = make([]float64, n)
rest := make([]float64, n-1)
for i := range x {
    copy(rest, x[:i])
    copy(rest[i:], x[i+1:])
    loo[i] = stat(rest)
}
m, v := MeanVar(loo)
nf := float64(n)
bias = (nf - 1) * (m - stat(x))
se = math.Sqrt((nf - 1) * (nf - 1) / nf * v) // (n-1)/n times the sum of squares
return loo, bias, se
```

## Yanlılık

Quenouille, yanlılığın jackknife kestirimini ortaya koydu [@quenouille1956; @efron2016, Kısım 10.6]. Birçok kestiricinin yanlılığı $\frac1n$'nin kuvvetleriyle bir açılıma sahiptir. Jackknife ilk terimi ortadan kaldırır.

::: theorem thm:boot-jackknife-bias (Jackknife 1/n yanlılığını ortadan kaldırır)
Her $k$ örneklem büyüklüğü için, $k$ tane b.a.d. değerin $\hat\theta$ istatistiğinin ortalaması $E\, \hat\theta = \theta + \frac ak + \frac{b}{k^2}$ olsun; burada $a$ ve $b$ sabitlerdir. O zaman $n \ge 2$ için
$$ E\, \hat\theta_J = \theta - \frac{b}{n(n-1)} . $$
Özel olarak $b = 0$ olduğunda $\hat\theta_J$ yansızdır.
:::

::: proof
Her $\hat\theta_{(i)}$, $n - 1$ tane b.a.d. değerin istatistiğidir, bu yüzden $E\, \hat\theta_{(i)} = \theta + \frac{a}{n-1} + \frac{b}{(n-1)^2}$ olur ve $E\, \hat\theta_{(\cdot)}$ de aynı değere sahiptir. O zaman
$$ E\, \hat\theta_J = n\theta + a + \frac bn - (n - 1)\theta - a - \frac{b}{n-1} = \theta + b\Big( \frac1n - \frac{1}{n-1} \Big) = \theta - \frac{b}{n(n-1)} . $$
:::

::: lean thm:boot-jackknife-bias
:::

Yerine koyma ilkesiyle bulunan varyans için @prop:boot-plug-in-variance gereğince $E\, \hat\sigma_n^2 = \sigma^2 - \frac{\sigma^2}{n}$ olur, dolayısıyla $a = -\sigma^2$ ve $b = 0$'dır ve onun jackknife düzeltmesi yansızdır. @exr:boot-jackknife-variance bunun tam olarak $S_n^2$ olduğunu gösteriyor.

## Varyans

Tukey, aynı birini dışarıda bırakan değerlerin bir varyansı da kestirdiğini fark etti ve yönteme, kaba ama işe yarar bir araç anlamında jackknife adını verdi [@efron2016, Kısım 10.6]. Ortalama için olağan cevabı tam olarak verir.

::: proposition prop:boot-jackknife-mean (Ortalamanın jackknife'ı)
$\hat\theta = \bar x$ için jackknife yanlılık kestirimi 0'dır ve $v_J = \frac{s^2}{n}$'dir; burada $s^2$ örneklem varyansıdır.
:::

::: proof
$x_i$ olmadan ortalama $\hat\theta_{(i)} = \frac{n\bar x - x_i}{n - 1}$'dir. Bu değerlerin ortalaması $\frac{n\bar x - \bar x}{n-1} = \bar x$'dir, dolayısıyla $\hat b_J = 0$ olur. Ayrıca $\hat\theta_{(i)} - \bar x = \frac{\bar x - x_i}{n - 1}$ olduğundan
$$ v_J = \frac{n-1}{n} \sum_{i=1}^n \frac{(x_i - \bar x)^2}{(n-1)^2} = \frac1n \cdot \frac{1}{n-1} \sum_{i=1}^n (x_i - \bar x)^2 = \frac{s^2}{n} . $$
:::

::: lean prop:boot-jackknife-mean
:::

Uyku verisi için birini dışarıda bırakan ortalamalar 1.24 ile 1.76 arasında değişen $\frac{15.8 - x_i}{9}$ değerleridir ve jackknife standart hatası $\frac{s}{\sqrt{10}} = 0.389$'dur. Ortalamaların oranı ya da korelasyon gibi pürüzsüz istatistikler için jackknife ve bootstrap standart hataları birbirine yakındır. Efron, jackknife'ı bootstrap'e doğrusal bir yaklaşım olarak tanımladı [@efron1979, s. 1]. @fig:boot-jackknife uyku verisinin birini dışarıda bırakan ortalamalarını ve ortancalarını gösteriyor.

::: figure fig:boot-jackknife {fig=p2-boot-jackknife width=0.68}
Uyku verisinin birini dışarıda bırakan kestirimleri. Üstte: $\bar x = 1.58$ noktasındaki kesikli doğrunun çevresinde on ortalama; ikisi çakışıyor. Altta: hepsi 1.3'e eşit olan on ortanca.
:::

## Ortanca

@fig:boot-jackknife sorunu gösteriyor. Uyku verisinde birini dışarıda bırakan her ortanca 1.3'tür, dolayısıyla $v_J = 0$ olur; bootstrap standart hatası ise 0.229'dur. Nedeni geneldir.

::: proposition prop:boot-jackknife-median (Ortancanın jackknife'ı) {lean="none: needs the law of the difference of two order statistics of a uniform sample; Mathlib does not have it"}
$n = 2m$ olsun, $\hat\theta$ ortanca olsun ve $D = X_{(m+1)} - X_{(m)}$ olsun. O zaman $v_J = \frac{n-1}{4} D^2$'dir. $X_i$ değerleri $(0, 1)$ üzerinde düzgün ise $0 \le d \le 1$ için $P(D > d) = (1 - d)^n$ olur ve $n v_J$, ortalaması 1 olan üstel bir $E$ için $\frac{E^2}{4}$'e dağılımda yakınsar. Doğru değer, $\sqrt n (\hat\theta - \frac12)$'nin limit dağılımının varyansı olan $\frac14$ sabitidir.
:::

::: proof
En küçük $m$ değerden birini dışarıda bırakın. Kalan $2m - 1$ değerin ortadaki değeri $X_{(m+1)}$'dir. En büyük $m$ değerden birini dışarıda bırakın; ortadaki değer $X_{(m)}$ olur. Yani $\hat\theta_{(i)}$ değerlerinin yarısı $X_{(m)}$'e, yarısı $X_{(m+1)}$'e eşittir, ortalamaları orta noktadır ve her biri ona $\frac D2$ uzaklıktadır. Böylece $v_J = \frac{n-1}{n} \cdot n \cdot \frac{D^2}{4}$ olur.

Düzgün değerler için $(X_{(m)}, X_{(m+1)})$ ikilisinin $0 < u < v < 1$ üzerindeki yoğunluğu $c\, u^{m-1} (1 - v)^{m-1}$'dir; burada $c = \frac{n!}{(m-1)!\,(m-1)!}$: bir değer $u$ civarına, bir değer $v$ civarına, $m - 1$ değer $u$'nun altına ve $m - 1$ değer $v$'nin üstüne düşer. Böylece
$$ P(D > d) = \int_0^{1-d} c\, u^{m-1} \int_{u+d}^1 (1 - v)^{m-1} \, dv \, du = \frac cm \int_0^{1-d} u^{m-1} (1 - d - u)^m \, du . $$
$u = (1 - d) w$ koyun. İntegral, beta integrali sayesinde $(1 - d)^{2m} \int_0^1 w^{m-1} (1 - w)^m \, dw = (1-d)^n \frac{(m-1)!\, m!}{n!}$ olur ve $\frac cm \cdot \frac{(m-1)!\,m!}{n!} = 1$'dir.

O zaman @lem:clt-exp-limit ile $P(nD > y) = (1 - \frac yn)^n \to e^{-y}$ olur, yani $nD$ dağılımda $E$'ye yakınsar. $n v_J = \frac{n-1}{4n} (nD)^2$ olduğundan Slutsky teoremi (@thm:sdist-slutsky) ve $y \mapsto y^2$ sürekli dönüşümü $\frac{E^2}{4}$ limitini verir. Son iddia, @prop:sdist-quantile-asymptotic önermesinin $p = \frac12$ ve yoğunluk 1 için hâlidir.
:::

Böylece $\frac{n v_J}{1/4}$, 1'e değil, ortalaması 2 ve varyansı 20 olan $E^2$ rastgele değişkenine dağılımda yakınsar. Efron bu limiti verir ve onu ortancanın varyansını doğru kestiren bootstrap ile karşılaştırır [@efron1979, Kısım 3]. Ortanca komşu sıra istatistikleri arasında sıçrar ve jackknife'ın $n$ küçük değişikliği sıçramanın büyüklüğünü görmez.

::: pitfall pit:boot-jackknife-unsmooth (Jackknife pürüzsüz bir istatistik ister)
Jackknife standart hatasını yalnızca veriyle pürüzsüz biçimde değişen istatistikler için kullanın: ortalamalar, ortalamaların oranları, korelasyonlar, momentlerin pürüzsüz fonksiyonları. Ortancalar, kantiller ve maksimumlar için bootstrap kullanın. Efron ve Hastie, pürüzsüz olmayan istatistikler için bootstrap'i jackknife'tan daha güvenilir bulur [@efron2016, Kısım 10.2].
:::

::: check chk:boot-jackknife
1. 1, 2, 6 verisi için birini dışarıda bırakan ortalamaları ve $v_J$ değerini bulun. $\frac{s^2}{3}$ ile karşılaştırın.
2. 1, 2, 6 verisi için yerine koyma ilkesiyle bulunan varyansın jackknife yanlılık kestirimini bulun.
3. $n = 2m$ ve $X_{(m)} < X_{(m+1)}$ olan veri için birini dışarıda bırakan ortancalar kaç farklı değer alır?
:::
