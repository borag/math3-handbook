---
title: Rasyonel fonksiyonlar
source: content/N23-special-functions-asymptotics-approximation/12-best-uniform-approximation/08-chba-rational.md
source_hash: "3abdcb0e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Rasyonel bir fonksiyonun tipi

İki polinomun oranının maliyeti, aynı sayıda katsayısı olan bir polinomunkine yakındır. Pürüzsüz fonksiyonlar için çoğu zaman yalnızca az şey kazandırır. Bir köşenin ya da bir kutbun yakınında çok daha fazlasını kazandırır.

::: definition def:chba-type (Tip) {lean="none: Mathlib has the field of rational functions as RatFunc, but no type in this sense; the definition comes with the Lean file of the volume"}
$m, n \ge 0$ olsun. Bir $r$ rasyonel fonksiyonu, derecesi en çok $m$ olan bir $p$ ve derecesi en çok $n$ olan bir $q \ne 0$ gerçek polinomuyla $r = \frac pq$ olarak yazılabiliyorsa, $r$'nin tipi $(m, n)$'dir deriz. Buna **rasyonel fonksiyonun tipi** (type of a rational function) denir. Önce pay gelir.
:::

Tipi $(m, n)$ olan bir fonksiyon, $m' \ge m$ ve $n' \ge n$ olan her $(m', n')$ tipindendir de. $r = \frac pq \ne 0$ en sade biçimde olsun, yani $p$ ile $q$'nun derecesi pozitif olan hiçbir ortak çarpanı olmasın. $r$'nin $(m, n)$ tipindeki *eksikliği* $\min(m - \deg p, \; n - \deg q)$'dur. $r = 0$'ın eksikliği $n$'dir.

$f \in C[a, b]$ için, tipi $(m, n)$ olan ve $[a, b]$ içinde kutbu olmayan fonksiyonlara bakarız. Bunlar bir doğrusal uzay oluşturmaz, çünkü ikisinin toplamının tipi genel olarak $(m + n, 2n)$'dir. Demek ki @sec:chba-haar ve @sec:chba-alternation kısımlarının hiçbir teoremi uygulanamaz. Ana sonuçlar değişmiş bir biçimde yine doğrudur ve onları ispatsız veriyoruz [@trefethen2019, Bölüm 24]. $f$'ye, tipi $(m, n)$ olan tam olarak bir $r$ en iyi yaklaşımı vardır. Bu tipten, eksikliği $\delta$ olan bir $r$ fonksiyonu ancak ve ancak $f - r$, $m + n + 2 - \delta$ noktada dönüşümlü işaretlerle $\pm \lVert f - r \rVert$ değerlerini alıyorsa en iyisidir. $n = 0$ için bu, polinomlar için olan teoremdir. @exr:chba-rational-alternation, alternasyonun yeterli olduğunu ispatlar.

::: example ex:chba-defect (Bir eksiklik)
$f = |x|$ fonksiyonunun 2. dereceden en iyi polinomu $x^2 + \frac18$'dir; hatası $\frac18$'dir ve beş alternasyon noktası vardır: $-1$, $-\frac12$, $0$, $\frac12$, $1$. $(3, 0)$ tipinde eksiklik $\min(3 - 2, 0 - 0) = 0$'dır ve $3 + 0 + 2 = 5$ nokta gerekir. Demek ki aynı polinom $(3, 0)$ tipi için de en iyisidir. $(3, 1)$ tipinde eksiklik 1'dir ve yine 5 nokta gerekir. Demek ki tipi $(3, 1)$ olan hiçbir rasyonel fonksiyon $|x|$'e $x^2 + \frac18$'den daha yakın değildir.
:::

## Newman teoremi

Polinomlar için $E_n(|x|)$ hatası $\frac1n$ gibi azalır, daha hızlı azalmaz; Kısım 13.9'a bakın. Newman 1964'te rasyonel fonksiyonların çok daha iyi olduğunu gösterdi [@newman1964]. Fikir, 0'da ve 0'da bir geometrik dizi gibi yığılan $\pm \xi^k$ noktalarında $|x|$'e eşit olan bir fonksiyon seçmektir.

::: theorem thm:chba-newman (Newman) {lean="none: Mathlib has no theorem on rational approximation; the proof comes with the Lean file of the volume"}
$n \ge 5$ ve $\xi = e^{-1/\sqrt n}$ olsun ve şunlar tanımlansın:
$$ p(x) = \prod_{k=1}^{n-1} (x + \xi^k) , \qquad r(x) = x \, \frac{p(x) - p(-x)}{p(x) + p(-x)} . $$ {#eq:chba-newman}
O zaman $r$, tipi $(n, n)$ olan ve $\mathbb{R}$ üzerinde kutbu olmayan bir rasyonel fonksiyondur ve
$$ \big| \, |x| - r(x) \, \big| \le 3 \, e^{-\sqrt n} \qquad (-1 \le x \le 1) . $$
:::

Buna **rasyonel yaklaşım üzerine Newman teoremi** (Newman's theorem on rational approximation) denir.

*İspatın planı.* $x > 0$ için hata, yaklaşık olarak $2x$ ile $\frac{p(-x)}{p(x)}$ oranının çarpımıdır. Bu oran, $\frac{\xi^k - x}{\xi^k + x}$ sayılarının bir çarpımıdır. Logaritmik bir ölçekte $\xi^k$ noktaları eşit aralıklıdır, dolayısıyla çok küçük olmayan her $x$ için birçok çarpan 1'in epeyce altındadır. En küçük $x$'ler için hata en çok $x$'tir.

::: proof
*$r$ fonksiyonu.* $p(x) + p(-x)$ toplamı $p$'nin çift kısmının iki katı, $p(x) - p(-x)$ ise tek kısmının iki katıdır. $p$'nin derecesi $n - 1$'dir. Demek ki $n$ tek sayı ise $r$'nin tipi $(n - 1, n - 1)$, $n$ çift sayı ise $(n, n - 2)$'dir. Gerçek $x > 0$ için her $k$'de $|\xi^k - x| < \xi^k + x$'tir, dolayısıyla $|p(-x)| < p(x)$'tir ve payda pozitiftir. Payda 0'da da pozitiftir ve çift fonksiyondur. Demek ki $r$'nin $\mathbb{R}$ üzerinde kutbu yoktur. $r$ çift fonksiyondur, dolayısıyla $0 \le x \le 1$'e bakmak yeter. $R(x) = \frac{p(-x)}{p(x)}$ olsun. O zaman
$$ x - r(x) = \frac{2x \, p(-x)}{p(x) + p(-x)} = \frac{2x \, R(x)}{1 + R(x)} . $$ {#eq:chba-newman-error}

*Küçük $x$.* $0 \le x \le \xi^n = e^{-\sqrt n}$ olsun. Bütün $\xi^k - x$ çarpanları pozitiftir, dolayısıyla $0 < R(x) \le 1$ ve $0 \le x - r(x) \le x \le e^{-\sqrt n}$'dir.

*Bütün öteki $x$'ler için bir çarpım.* $i \ge 1$ için $g(i) = \frac{1 - \xi^i}{1 + \xi^i}$ olsun. Bu sayılar 0 ile 1 arasındadır ve $i$ ile artar. $0 \le j \le n - 1$ olmak üzere $\xi^{j+1} \le x \le \xi^j$ olsun. $k \le j$ için $x \le \xi^k$'dir ve
$$ \frac{\xi^k - x}{\xi^k + x} \le \frac{\xi^k - \xi^{j+1}}{\xi^k + \xi^{j+1}} = g(j + 1 - k) . $$
$k \ge j + 1$ için $x \ge \xi^k$'dir ve
$$ \frac{x - \xi^k}{x + \xi^k} \le \frac{\xi^j - \xi^k}{\xi^j + \xi^k} = g(k - j) . $$
$1 \le k \le n - 1$ üzerinden çarparız. $g$ arttığından
$$ |R(x)| \le \prod_{i=1}^{j} g(i) \cdot \prod_{i=1}^{n-1-j} g(i) \le \prod_{i=1}^{j} g(i) \cdot \prod_{i=j+1}^{n-1} g(i) = \prod_{i=1}^{n-1} g(i) . $$

*Çarpımın büyüklüğü.* $0 \le t < 1$ için $\ln \frac{1 - t}{1 + t} = -2 \big( t + \frac{t^3}{3} + \cdots \big) \le -2t$'dir. Demek ki
$$ \prod_{i=1}^{n-1} g(i) \le \exp \Big( -2 \sum_{i=1}^{n-1} \xi^i \Big) , \qquad \sum_{i=1}^{n-1} \xi^i = \frac{1 - \xi^{n-1}}{\xi^{-1} - 1} . $$
$s = \sqrt n$ ile, bu toplamın iki katının en az $s$ olduğunu ileri sürüyoruz, yani
$$ 2 \big( 1 - e^{-s + 1/s} \big) \ge s \, \big( e^{1/s} - 1 \big) \qquad (s \ge \sqrt5) . $$
Sol taraf $s$ ile artar. Sağ taraf, $u = \frac1s$ ile $\frac{e^u - 1}{u}$'dur; bu $u$ ile artar, dolayısıyla $s$ ile azalır. $s = \sqrt5$ için sol taraf $1.6656\ldots$, sağ taraf $1.2610\ldots$'dur. Demek ki iddia doğrudur.

*Son.* $\xi^n \le x \le 1$ için artık $\rho = e^{-\sqrt n} \le e^{-\sqrt5} < 0.107$ ile $|R(x)| \le \rho$'dur. @eq:chba-newman-error gereğince
$$ |x - r(x)| \le \frac{2 \rho}{1 - \rho} \le \frac{2}{0.893} \, \rho < 3 \, e^{-\sqrt n} . $$
:::

İspat bolca boşluk bırakır ve gerçek hatalar sınırdan küçüktür.

| $n$ | $r$'nin en büyük hatası | $3 e^{-\sqrt n}$ | $8 e^{-\pi \sqrt n}$ |
| --- | --- | --- | --- |
| 5 | $0.0742591$ | $0.320634$ | $0.00711626$ |
| 9 | $0.0105868$ | $0.149361$ | $6.45596 \cdot 10^{-4}$ |
| 16 | $0.00147906$ | $0.0549469$ | $2.78987 \cdot 10^{-5}$ |
| 25 | $4.18090 \cdot 10^{-4}$ | $0.0202138$ | $1.20561 \cdot 10^{-6}$ |

Karşılaştırma için $E_{20}(|x|) = 0.0139866$'dır. $n = 9$ için bile Newman fonksiyonu 20. dereceden her polinomdan iyidir.

@fig:chba-newman hatayı iki derece için gösteriyor.

::: figure fig:chba-newman {fig=n23-chba-newman width=1}
Newman fonksiyonunun $|x| - r(x)$ hatasının $[10^{-4}, 1]$ üzerindeki mutlak değeri. İki eksen de 10 tabanında logaritma gösterir. Hata, bu ölçekte eşit aralıklı olan $\xi^k$ noktalarında (eksen üzerindeki noktalar) 0'dır. (a) $n = 9$ için en büyük hata $x = 1$'dedir ve $0.0106$'dır. (b) $n = 16$ için $0.00148$'dir ve ilk yayda, $x = 0.0034$'tedir.
:::

Program için bir döngü yeter. `quotient` değişkeni $R(|x|)$'tir.

```go file=examples/N23/bestapprox/newman.go region=newman
xi, node := math.Exp(-1/math.Sqrt(float64(n))), 1.0
quotient := 1.0 // p(-|x|)/p(|x|)
x = math.Abs(x)
for k := 1; k < n; k++ {
    node *= xi
    quotient *= (node - x) / (node + x)
}
return x * (1 - quotient) / (1 + quotient)
```

$r$'nin kutupları nerededir? $\operatorname{Re} x > 0$ ise her $k$ için $|x + \xi^k| > |x - \xi^k|$'dir, dolayısıyla $|p(x)| > |p(-x)|$'tir; sol yarı düzlemde durum tersinedir. Demek ki $p(x) + p(-x)$'in bütün sıfırları sanal eksendedir. $\xi^k$ noktaları gibi 0'da yığılırlar. Bir polinomun bu işi yapabilecek hiçbir kutbu yoktur.

## Kesin hız

$E_{n,n}(|x|)$, $(n, n)$ tipi için en iyi hata olsun. Newman teoremi $n \ge 5$ için $E_{n,n}(|x|) \le 3 e^{-\sqrt n}$ olduğunu söyler. Üsteki çarpan $\pi$'ye kadar iyileştirilebilir, daha fazla iyileştirilemez. Varga, Ruttan ve Carpenter bu sayıları $n \le 80$ olan çift sayılar için hesapladı ve bir limit sanısı ortaya attı; Stahl bunu ispatladı [@stahl1993a; @filip2018, Kısım 7]:
$$ \lim_{n \to \infty} \frac{E_{n,n}(|x|)}{8 \, e^{-\pi \sqrt n}} = 1 . $$ {#eq:chba-stahl}
Bunu ispatsız veriyoruz. Stahl daha sonra $[0, 1]$ üzerinde $x^\alpha$ için de sabitleri buldu [@stahl2003]. @fig:chba-rates üç büyüklüğü karşılaştırıyor.

::: figure fig:chba-rates {fig=n23-chba-rates width=0.9}
$[-1, 1]$ üzerinde $|x|$ için hatalar, logaritmik ölçekte, $n$'ye karşı. Noktalar: 2'den 50'ye kadar $n$ çift sayıları için $n$. dereceden en iyi polinomlar. Kareler: $n = 5, 9, 16, 25, 36, 49$ için Newman fonksiyonu. Çizgi: $(n, n)$ tipi için en iyi hatanın büyüklüğünü veren $8 e^{-\pi \sqrt n}$ fonksiyonu. Sağ uçta yükseklikler $n = 50$ için $0.0056$, $n = 49$ için $3.9 \cdot 10^{-5}$ ve $2.3 \cdot 10^{-9}$'dur.
:::

::: pitfall pit:chba-type-count (Aynı sayıda katsayıyı karşılaştırın)
Tipi $(n, n)$ olan bir fonksiyonun $2n + 1$, $n$. dereceden bir polinomun ise $n + 1$ serbest katsayısı vardır. Demek ki $(n, n)$ tipi için adil karşılaştırma $2n$ derecesiyledir. $|x|$ için bu pek bir şey değiştirmez: $E_{2n}$ yine $\frac1n$ gibi azalır. $e^x$ için ise değiştirir. En iyi doğrunun hatası $0.278802$, $(1, 1)$ tipinden en iyinin hatası $0.0210$, 2. dereceden en iyi polinomun hatası $0.0450$'dir. Demek ki üç katsayıyla kazanç yaklaşık 2 katlıktır.
:::

::: check chk:chba-rational
1. $\frac{x^2 - 1}{x^3 - x}$ ve $\frac{x}{x^2 + 1}$ fonksiyonlarının, $m$ ve $n$'nin en küçük olduğu $(m, n)$ tipleri nelerdir? İkincisinin $(3, 3)$ tipindeki eksikliği nedir?
2. @thm:chba-newman içindeki $r(x)$ neden $\pm \xi^k$ noktalarında $|x|$'e eşittir?
3. @thm:chba-newman hangi $n$'ler için en çok $10^{-6}$'lık bir hatayı garanti eder?
:::
