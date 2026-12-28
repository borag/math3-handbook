---
title: Hesaplama
source: content/P7-mathematical-statistics/07-empirical-processes/09-dnkc-computing.md
source_hash: "f7b0a6d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:dnkc-kolmogorov içindeki seri büyük $x$ için hızlı, $0$ yakınında yavaş yakınsar. İkinci bir seri $0$ yakınında hızlıdır.

::: algorithm alg:dnkc-kolmogorov (Kolmogorov'un dağılım fonksiyonu)
Girdi: $x > 0$. Çıktı: yuvarlama dışında $10^{-20}$'den küçük bir hatayla $K(x)$.

1. $x \ge 1$ için $1 - 2 \sum_{j=1}^4 (-1)^{j+1} e^{-2 j^2 x^2}$ alın.
2. $x < 1$ için $\frac{\sqrt{2\pi}}{x} \sum_{j=1}^4 e^{-(2j-1)^2 \pi^2 / (8 x^2)}$ alın.
:::

::: proof
Adım 1'deki tam toplam $\sum_{j \in \mathbb{Z}} (-1)^j e^{-2 j^2 x^2}$'dir. Poisson toplama formülü gereğince bu, $t \mapsto e^{-2 t^2 x^2}$'nin Fourier dönüşümünün $m + \frac12$ frekanslarındaki değerlerinin bütün $m$ tam sayıları üzerinden toplamına eşittir. Bu dönüşüm $\xi \mapsto \sqrt{\pi/2} \, x^{-1} e^{-\pi^2 \xi^2 / (2 x^2)}$'dir. $m$ ve $-m - 1$ için terimler eşittir ve bu, 2. adımdaki tam toplamdır. $x \ge 1$ için dışarıda bırakılan ilk terim en çok $2 e^{-50}$'dir, terimler azalır ve işaret değiştirir. $x < 1$ için dışarıda bırakılan terimlerin toplamı $10^{-40}$'tan küçüktür.
:::

Büyüklüğü $n$ olan iki örneklem için kesin kuyruk, yaklaşık $2n$ ikili basamaklı tam sayılar gerektirir.

```go file=examples/P7/empproc/empproc.go region=two-samples
sum := new(big.Int)
for j := int64(1); j*k <= n; j++ {
    c := new(big.Int).Binomial(2*n, n+j*k)
    if j%2 == 0 {
        c.Neg(c)
    }
    sum.Add(sum, c)
}
sum.Lsh(sum, 1)
return new(big.Rat).SetFrac(sum, new(big.Int).Binomial(2*n, n))
```

::: example ex:dnkc-band (Bir dağılım fonksiyonu için bant)
$n = 100$ için Dvoretzky, Kiefer ve Wolfowitz'in eşitsizliği [@dvoretzky1956], Massart'ın sabitiyle [@massart1990] (@thm:desc-dkw), her $F$ için $P(\sup_t \lvert F_n(t) - F(t) \rvert > \varepsilon) \le 2 e^{-200 \varepsilon^2}$ verir. $\varepsilon = \sqrt{\ln 40 / 200}$ için bu $0.05$'tir. Demek ki $F_n \pm 0.1358$, $F$'yi en az $0.95$ olasılıkla içerir. Limit dağılımı $1.3581/10$ verir; dört basamağa kadar aynıdır. Ama eşitsizlik her $n$ için geçerlidir.
:::

::: example ex:dnkc-normality (Kestirilmiş parametrelerle bir test)
$20$ değer bir normal dağılımdan mı geliyor? $\hat D$, $F_n$'nin, ortalaması ve standart sapması ($n - 1$ ile) verininkiler olan normal dağılım fonksiyonuna en büyük uzaklığı olsun. O zaman $K$ tablosu yanlıştır (@pit:perm-ks-estimated). $\hat D$'nin dağılımı ortalamaya ve varyansa bağlı değildir, dolayısıyla onu $N(0, 1)$ ile simüle edebiliriz. $100\,000$ simüle edilmiş örneklemde (tohum $20$, $7$) $\hat D$'nin $\%5$ noktası, $0.0003$ standart hatasıyla, $0.1918$'dir. Yayımlanmış bir tabloda $0.1920$ vardır [@abdimolin2007]. Bilinen bir ortalama ve varyans için nokta, aynı örneklemlerde $0.2946$'dır (kesin değer $0.2941$'dir). Bu nokta ve kestirilmiş parametrelerle test, normal bir dağılımı $100$'de $5$ değil, yaklaşık $10\,000$'de $1$ durumda reddeder. Lilliefors [@lilliefors1967] böyle bir tabloyu simülasyonla yaptı.
:::

::: check chk:dnkc-computing
1. $K(0.5)$'i ikinci serinin tek bir terimiyle dört basamağa kadar hesaplayın.
2. $\hat D$'nin dağılımı neden ortalamaya ve varyansa bağlı değildir?
3. $n = 400$ ve $\%95$ için eşitsizlik hangi yarı genişliği verir?
:::
