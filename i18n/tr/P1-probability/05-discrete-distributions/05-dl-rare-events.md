---
title: Zamanda seyrek olaylar
source: content/P1-probability/05-discrete-distributions/05-dl-rare-events.md
source_hash: "34431a18"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yardım hattına çağrılar rastgele anlarda gelir, dakikada ortalama 3 çağrı. Çağrıların ne zaman geleceğine kimse karar vermez ve her arayan diğerlerinden bağımsız davranır. İki dakikada kaç çağrı gelir ve bir sonraki çağrı için ne kadar bekleriz? Bu kısım, böyle rastgele anlar için binom dağılımından bir model kurar, sonra at tekmelerine döner.

## Küçük zaman dilimleriyle bir model

Zaman eksenini $1/n$ uzunluğunda dilimlere bölün; $n$ büyüktür. Her dilimde bir olay (bir çağrı) $\lambda / n$ olasılığıyla gelir ve bu, diğer dilimlerden bağımsızdır. Bir dilimde iki olay olma şansını göz ardı ederiz. Bu şans $n$ büyükken küçüktür. Böylece dilimlerin olayları, @thm:cp-coin-tossing teoremindeki gibi $\mathbb{P}(\text{tura}) = \lambda / n$ olan sonsuz yazı tura atışıdır ve $\lambda$ sayısı, birim zamandaki ortalama olay sayısıdır.

$N_n(t)$, ilk $\lfloor nt \rfloor$ dilimdeki olay sayısı olsun, yani $t$ anına kadarki olay sayısı. $T_n$ ilk olayın zamanı olsun: ilk olay $j$ numaralı dilimdeyse $T_n = j / n$ olur.

::: proposition prop:dl-slots-limit (Dilim modelinde sayımlar ve beklemeler)
$\lambda > 0$ ve $t > 0$ olsun.

1. $N_n(t) \sim \operatorname{Bin}(\lfloor nt \rfloor, \lambda / n)$ ve her $k$ için $n \to \infty$ iken $\mathbb{P}(N_n(t) = k) \to e^{-\lambda t} (\lambda t)^k / k!$ olur.
2. $n T_n \sim \operatorname{Geom}(\lambda / n)$ ve $n \to \infty$ iken $\mathbb{P}(T_n > t) \to e^{-\lambda t}$ olur.
3. Ayrık zaman aralıklarındaki olay sayıları bağımsızdır.
:::

::: proof
1. Sayım, her biri $\lambda / n$ olasılıklı $\lfloor nt \rfloor$ bağımsız denemedeki tura sayısıdır. $nt - 1 < \lfloor nt \rfloor \le nt$ olduğundan $\lfloor nt \rfloor \cdot \lambda / n$ çarpımı $\lambda t$'ye yakınsar. Şimdi @thm:poisson-limit teoremini $m = \lfloor nt \rfloor$ sayıları boyunca uygulayın.
2. İlk olayın dilimi, ilk turanın geldiği denemenin numarasıdır ve bu $\operatorname{Geom}(\lambda / n)$ dağılımına sahiptir. @eq:dl-geometric-tail denklemine göre $\mathbb{P}(T_n > t) = \mathbb{P}(n T_n > \lfloor nt \rfloor) = (1 - \lambda / n)^{\lfloor nt \rfloor}$ olur. @thm:poisson-limit teoreminin ispatındaki gibi $\lfloor nt \rfloor \log(1 - \lambda / n) \to -\lambda t$ olur, bu yüzden bu ifade $e^{-\lambda t}$'ye yakınsar.
3. Ayrık zaman aralıkları, uç noktalarındaki dilimler farkıyla, ayrık dilim kümeleri içerir. @exr:cp-blocks alıştırması gereğince bağımsız denemelerin ayrık bloklarıyla tanımlanan olaylar bağımsızdır.
:::

::: lean prop:dl-slots-limit
:::

Demek ki limitte $t$ uzunluğundaki bir aralıkta olay sayısı $\operatorname{Poisson}(\lambda t)$ dağılımına sahiptir, ayrık aralıklardaki sayımlar bağımsızdır ve ilk olayı bekleme süresinin kuyruğu $e^{-\lambda t}$'dir. Bu limit Poisson sürecidir. Bölüm 6, bekleme süresinin limitini alır ve geometrik dağılımın sürekli eşi olan üstel dağılımı bulur (@prop:exponential-geometric-limit). Geometrik dağılımın belleksizlik özelliği limitte de korunur.

Yardım hattı için $\lambda = 3$ çağrı/dakikadır. İki dakikadaki çağrı sayısı, ortalaması 6 olan $\operatorname{Poisson}(6)$ dağılımına sahiptir. 20 saniye boyunca hiç çağrı gelmemesi şansı $e^{-3/3} = e^{-1} \approx 0.37$'dir. Dakikada $n = 10$ dilimli dilim modelinde bu şans $(1 - 0.3)^{3} \approx 0.343$, $n = 100$ için ise $0.97^{33} \approx 0.366$'dır.

## At tekmeleri

Bölümün başındaki Bortkiewicz verilerine dönün [@bortkiewicz1898]. Bir kolorduda binlerce asker vardı ve her birinin bir yılda ölümcül bir tekme yeme şansı küçüktü. Askerler yaklaşık olarak bağımsız idiyse bir kolordu-yılındaki ölüm sayısı Poisson dağılımına yakın olması beklenir. Tablo, 200 kolordu-yılının sayımlarını veriyor.

| ölüm sayısı $k$ | 0 | 1 | 2 | 3 | 4 | toplam |
|---|---|---|---|---|---|---|
| kolordu-yılı | 109 | 65 | 22 | 3 | 1 | 200 |

Bir Poisson dağılımı uydurmak için parametresini örneklem ortalamasına eşit alırız, çünkü $\mathbb{E}[X] = \lambda$ olur (@thm:poisson-mean-variance). Aşağıdaki program, bir sayım tablosunun gözlem sayısını, örneklem ortalamasını ve örneklem varyansını hesaplar.

```go file=examples/P1/horsekick/horsekick.go region=fit
s, s2 := 0.0, 0.0
for k, c := range counts {
    n += c
    s += float64(k * c)      // the total number of events
    s2 += float64(k * k * c) // the sum of the squares
}
mean = s / float64(n)
variance = s2/float64(n) - mean*mean
```

Toplam ölüm sayısı $65 + 2 \cdot 22 + 3 \cdot 3 + 4 \cdot 1 = 122$ olduğundan ortalama $122 / 200 = 0.61$'dir. Kareler toplamı $65 + 4 \cdot 22 + 9 \cdot 3 + 16 \cdot 1 = 196$ olduğundan örneklem varyansı $196 / 200 - 0.61^2 = 0.6079$'dur. Ortalama ve varyans, Poisson dağılımının gerektirdiği gibi neredeyse eşittir.

Şimdi $\operatorname{Poisson}(0.61)$ dağılımının 200 kolordu-yılı için öngördüğü sayımları hesaplayalım. Son hücre $m - 1$ ve üstündeki bütün değerleri toplar, böylece öngörülen sayımların toplamı 200 olur.

```go file=examples/P1/horsekick/horsekick.go region=expected
rest := float64(n)
for k := 0; k < m-1; k++ {
    e[k] = float64(n) * Poisson(lambda, k) // n times P(X = k)
    rest -= e[k]
}
e[m-1] = rest // n times P(X >= m-1)
```

| ölüm sayısı $k$ | 0 | 1 | 2 | 3 | 4 ya da daha çok |
|---|---|---|---|---|---|
| gözlenen | 109 | 65 | 22 | 3 | 1 |
| öngörülen | 108.67 | 66.29 | 20.22 | 4.11 | 0.71 |

Uyum her hücrede yakındır. Bir istatistik dersi bunu, hücreler üzerinden $(\text{gözlenen} - \text{öngörülen})^2 / \text{öngörülen}$ toplamıyla ölçer. 3 ve daha çok ölüm hücreleri birleştirildiğinde, her öngörülen sayı 5'e yakın ya da daha büyük olur ve toplam yaklaşık 0.32 çıkar. Model doğru olduğunda bu kadar küçük bir toplam beklenir. @fig:dl-rare-events aynı karşılaştırmayı gösteriyor.

Bu uyum, tekmelerin bağımsız olduğunu ispatlamaz. Verilerin, çok sayıda bağımsız küçük şanstan oluşan bir modelle uyumlu olduğunu ve onları anlatmak için ortalamanın yeterli olduğunu gösterir. Bortkiewicz'in kitabının adı, “küçük sayılar yasası”, bunu anlatır.

::: pitfall pit:dl-fit-not-proof (İyi bir uyum bir mekanizma değildir)
Ortalaması 0.61 olan ve çok sayıda bağımsız küçük şansa dayanan birçok model neredeyse aynı dağılımı verir. Bu yüzden Poisson uyumu, her askerin aynı şansa sahip olup olmadığını ya da şansların kolordudan kolorduya değişip küçük kalıp kalmadığını söyleyemez. Uyumun dışladığı şey güçlü kümelenmedir: o durumda varyans ortalamayı aşardı.
:::

::: check chk:dl-rare-events
1. Uzun bir metindeki yanlışlar, dilim modelindeki gibi sayfa başına 0.5 hızıyla gelir. 4 sayfada hiç yanlış olmama olasılığını ve bu sayfalardaki ortalama yanlış sayısını bulun.
2. Dilim modelinde $[0, 1]$ ve $[1, 2]$ aralıklarındaki sayımların neden bağımsız olduğunu, $[0, 2]$ ve $[1, 3]$ aralıklarındaki sayımların ise neden bağımsız olmadığını açıklayın.
3. Uydurulan $\operatorname{Poisson}(0.61)$ dağılımını kullanarak en az 2 ölüm olan kolordu-yılı sayısını öngörün. Verilerle karşılaştırın.
:::
