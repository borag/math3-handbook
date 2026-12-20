---
title: İntegral testi ve harmonik toplamlar
source: content/N1-calculus/12-techniques/05-tech-integral-test.md
source_hash: "27bbc2ae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $\sum f(k)$ serisi ile bir $\int f$ integrali, bir fonksiyonun değerlerini toplamanın iki yoludur. Bölüm 4, harmonik seriyi $1/x$ eğrisinin altındaki alanla karşılaştırmıştı (@fig:ser-harmonic-integral). Azalan bir fonksiyon için bu karşılaştırma genel olarak işe yarar. @fig:tech-integral-test fikri gösterir: genişliği 1 olan dikdörtgenler grafiğin üstünde ve altında durur.

::: figure fig:tech-integral-test {fig=n1-integral-test width=1}
$[1, 7]$ üzerinde azalan $f(x) = 1/x^{1.5}$ fonksiyonu. (a) $[k, k + 1]$ üzerinde yükseklikleri $f(1), \dots, f(6)$ olan dikdörtgenler grafiğin üstündedir, bu yüzden $\int_1^7 f \le f(1) + \dots + f(6)$. (b) $[k - 1, k]$ üzerinde yükseklikleri $f(2), \dots, f(7)$ olan dikdörtgenler grafiğin altındadır, bu yüzden $f(2) + \dots + f(7) \le \int_1^7 f$.
:::

::: theorem thm:integral-test (İntegral testi)
$f : [1, \infty) \to \mathbb{R}$ azalan olsun ve her $x$ için $f(x) \ge 0$ olsun. O zaman her $n \ge 1$ için
$$ \int_1^{n+1} f \le \sum_{k=1}^{n} f(k) \le f(1) + \int_1^n f . $$ {#eq:tech-integral-test}
$\sum_{k=1}^\infty f(k)$ serisi, ancak ve ancak $\int_1^\infty f$ has olmayan integrali yakınsaksa yakınsar. Ayrıca
$$ d_n = \sum_{k=1}^{n} f(k) - \int_1^n f $$
sayıları azalır ve $[0, f(1)]$ aralığındaki bir limite yakınsar.
:::

::: proof
$f$ fonksiyonu monotondur, bu yüzden her $[1, b]$ üzerinde integrallenebilirdir (@thm:monotone-integrable). $x \in [k, k + 1]$ için $f(k + 1) \le f(x) \le f(k)$ olur, bu yüzden @thm:integral-properties teoreminin sıralama özelliği şunu verir:
$$ f(k + 1) \le \int_k^{k+1} f \le f(k) . $$ {#eq:tech-strip}
Sağdaki eşitsizliği $k = 1, \dots, n$ için toplarız ve $\int_1^{n+1} f \le \sum_{k=1}^n f(k)$ elde ederiz. Soldaki eşitsizliği $k = 1, \dots, n - 1$ için toplarız ve $\sum_{k=2}^n f(k) \le \int_1^n f$ elde ederiz. Bu, @eq:tech-integral-test eşitsizliğidir.

$\int_1^\infty f$ yakınsaksa kısmi toplamlar en çok $f(1) + \int_1^\infty f$ olur, çünkü @prop:improper-comparison ispatındaki gibi $\int_1^n f \le \int_1^\infty f$ eşitsizliği geçerlidir. Terimleri negatif olmayan ve kısmi toplamları sınırlı olan bir seri yakınsar (@prop:ser-nonneg-bounded). Seri $s$ toplamıyla yakınsıyorsa her $n$ için $\int_1^{n+1} f \le s$ olur. Her $b \ge 1$ için $n \ge b$ alın. O zaman $\int_1^b f \le \int_1^{n+1} f \le s$ olur. Böylece integraller sınırlıdır ve @prop:improper-comparison sonrasındaki not gereğince $\int_1^\infty f$ yakınsar.

Son iddia için, @eq:tech-strip gereğince $d_n - d_{n+1} = \int_n^{n+1} f - f(n + 1) \ge 0$ olur, yani $(d_n)$ azalır ve $d_1 = f(1)$ olur. Ayrıca
$$ d_n = f(n) + \sum_{k=1}^{n-1} \Big( f(k) - \int_k^{k+1} f \Big) \ge f(n) \ge 0 . $$
Alttan sınırlı azalan bir dizi yakınsar (@thm:monotone-convergence) ve limiti $[0, f(1)]$ aralığındadır.
:::

::: lean thm:integral-test
:::

Teorem, her $m$ tam sayısı için $[m, \infty)$ üzerindeki $f$ ve $\sum_{k \ge m} f(k)$ serisi için aynı ispatla geçerlidir. Bölüm 4'teki $p$-serilerini gerçek üslere genişletir.

::: example ex:tech-p-series-real (Kuvvetlerin ve logaritmaların serileri)
1. $p > 0$ gerçek sayısı için $x^{-p}$ fonksiyonu $[1, \infty)$ üzerinde azalır. @ex:tech-power-integrals ve teorem gereğince $\sum_{k=1}^\infty k^{-p}$ ancak ve ancak $p > 1$ ise yakınsar. $p \le 0$ için terimler 0'a yakınsamaz. Bu, her gerçek $p$ için @prop:p-series sonucudur.
2. $f(x) = \frac{1}{x \ln x}$ fonksiyonu $[2, \infty)$ üzerinde azalır. $u = \ln x$ değişken değiştirmesi $\int_2^b \frac{dx}{x \ln x} = \ln \ln b - \ln \ln 2$ verir ve bu sonsuza ıraksar. Bu yüzden $\sum_{k \ge 2} \frac{1}{k \ln k}$ ıraksar, oysa terimleri harmonik serininkilerden büyüyen $\ln k$ çarpanı oranında küçüktür.
3. $f(x) = \frac{1}{x (\ln x)^2}$ için aynı değişken değiştirme $\int_2^b f = \frac{1}{\ln 2} - \frac{1}{\ln b} \to \frac{1}{\ln 2}$ verir. Bu yüzden $\sum_{k \ge 2} \frac{1}{k (\ln k)^2}$ yakınsar.
:::

Eşitsizlikler yakınsak bir serinin kuyruğunu da sınırlar. $\int_1^\infty f$ yakınsaksa, @eq:tech-strip eşitsizliğini $k \ge n + 1$ ve $k \ge n$ üzerinden toplamak şunu verir:
$$ \int_{n+1}^\infty f \le \sum_{k=n+1}^\infty f(k) \le \int_n^\infty f . $$ {#eq:tech-tail-bounds}
$f(x) = 1/x^2$ için bu, $n$ terimden sonraki kuyruğun $\frac{1}{n + 1}$ ile $\frac1n$ arasında olduğunu söyler. $n = 10$ için $\sum_{k=1}^{10} 1/k^2 \approx 1.54977$ kısmi toplamı şunu verir:
$$ 1.64067 < \sum_{k=1}^\infty \frac{1}{k^2} < 1.64977 . $$
Toplam, Euler'in 1730'larda bulduğu ve sonraki bir cildin ispatladığı gibi $\pi^2/6 \approx 1.64493$ değeridir. Kısmi toplam tek başına ilk ondalıkta yanlıştır, integral ise onu iki ondalığa kadar düzeltir.

## Harmonik toplamlar ve Euler sabiti

$H_n = 1 + \frac12 + \dots + \frac1n$ sayısı $n$-inci harmonik toplam olsun. $1/x$ fonksiyonu $[1, \infty)$ üzerinde azalır ve $\int_1^n dx/x = \ln n$ olur. @thm:integral-test şu sonucu hemen verir.

::: corollary cor:euler-constant (Euler sabiti)
Her $n \ge 1$ için $\ln(n + 1) \le H_n \le 1 + \ln n$ olur. $H_n - \ln n$ sayıları azalır ve $\gamma \in [0, 1]$ olan bir limite yakınsar.
:::

$\gamma$ limiti **Euler sabiti**dir (Euler's constant). Değeri $\gamma = 0.5772156649\dots$ olur. Yani $\varepsilon_n \to 0$ olmak üzere $H_n = \ln n + \gamma + \varepsilon_n$ yazılır ve @fig:tech-harmonic-log, $\varepsilon_n$ hatasının sıfıra ne kadar hızlı gittiğini gösterir. $\gamma$'nın rasyonel olup olmadığını kimse bilmiyor.

::: figure fig:tech-harmonic-log {fig=n1-harmonic-log width=1}
(a) $n = 1, \dots, 20$ için $H_n$ harmonik toplamları (noktalar), $\ln x$ eğrisi (açık renk) ve $\ln x + \gamma$ eğrisi (koyu renk). Noktalar koyu eğriye yaklaşır. (b) $H_n - \ln n$ farkları $n = 1$ için $1$ değerinden $\gamma \approx 0.5772$ yüksekliğindeki doğruya doğru azalır. $n = 20$ için fark yaklaşık $0.6020$'dir ve $\gamma$'ya olan uzaklık yaklaşık $0.0248 \approx \frac{1}{2 \cdot 20}$ olur.
:::

Bir program hatayı gösterir. Terimleri küçükten büyüğe doğru toplar, bu da kayan noktanın yuvarlama hatalarını küçük tutar.

```go file=examples/N1/harmonic/harmonic.go region=gap
h := 0.0
for k := n; k >= 1; k-- {
    h += 1 / float64(k)
}
return h - math.Log(float64(n))
```

| $n$ | $H_n - \ln n$ | $\varepsilon_n = H_n - \ln n - \gamma$ | $n \, \varepsilon_n$ |
| --- | --- | --- | --- |
| 10 | 0.6263831610 | $4.917 \times 10^{-2}$ | 0.49167 |
| 100 | 0.5822073317 | $4.992 \times 10^{-3}$ | 0.49917 |
| 1000 | 0.5777155816 | $4.999 \times 10^{-4}$ | 0.49992 |
| 10000 | 0.5772656641 | $5.000 \times 10^{-5}$ | 0.49999 |

Son sütun $\tfrac12$'ye yakınsar, bu yüzden $\varepsilon_n \approx \frac{1}{2n}$ olur. @exr:tech-euler-constant alıştırması $\frac{1}{2n} - \frac{1}{8n^2} \le \varepsilon_n \le \frac{1}{2n}$ eşitsizliğini dışbükeylikle ispatlar. Bu tahmin, doğrudan toplamın cevaplayamadığı soruları cevaplar. Örneğin $H_n \ge 10$ için $\ln n + \gamma \approx 10$ gerekir, yani $n \approx e^{10 - \gamma} \approx 12\,367$ olur. Program, 12 367'nin bu koşulu sağlayan en küçük $n$ olduğunu doğrular. $H_n \ge 100$ için yaklaşık $e^{99.42} \approx 1.5 \times 10^{43}$ terim gerekir ve hiçbir bilgisayar bunları toplayamaz.

::: check chk:tech-integral-test
1. $\sum_{k=1}^\infty \frac{k}{k^2 + 1}$ serisinin yakınsayıp yakınsamadığına karar vermek için @thm:integral-test teoremini kullanın.
2. 5 terimlik kısmi toplamı ve @eq:tech-tail-bounds eşitsizliğini kullanarak $\sum_{k=1}^\infty \frac{1}{k^3}$ toplamını iki sayı arasında sınırlayın.
3. $\ln 1000 \approx 6.9078$ ile $H_{1000}$ değerini üç ondalığa kadar tahmin edin.
:::
