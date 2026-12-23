---
title: "Asal çarpanların sayısı"
source: content/D4-probabilistic-method/03-second-moment/03-smm-hardy-ramanujan.md
source_hash: "af127487"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İkinci moment yöntemi sayı teorisinde de işler. $[N] = \{1, \dots, N\}$ içinden düzgün dağılımla bir $n$ tam sayısı seçin. Farklı $p$ [[prime|asalları]] için $p \mid n$ olayları bağımsız olmaya yakındır.

## Asal çarpanların iki sayımı

Bu kısımda $\omega(n)$, $n$'yi bölen farklı asalların sayısı, $\Omega(n)$ ise $n$'nin katlılıklarıyla sayılan asal çarpanlarının sayısıdır. $n = p_1^{a_1} \cdots p_r^{a_r}$, $n$'nin [[prime-factorization|asal çarpanlara ayrılışı]] ise $\omega(n) = r$ ve $\Omega(n) = a_1 + \dots + a_r$ olur. Örneğin $720 = 2^4 \cdot 3^2 \cdot 5$ için $\omega(720) = 3$ ve $\Omega(720) = 7$'dir; ayrıca $\omega(1) = \Omega(1) = 0$'dır. Bölümün başka yerlerinde $\omega(G)$, bir $G$ çizgesinin klik sayısıdır.

@fig:smm-prime-factors, $N = 10^6$ için bu sayıları gösteriyor. Sayılar $\ln \ln N \approx 2.63$ yakınında toplanır.

::: figure fig:smm-prime-factors {fig=d4-smm-prime-factors width=1}
$k = 0, \dots, 12$ için, $n \le 10^6$ tam sayılarından $\Omega(n) = k$ olanların oranı (sütunlar) ve $\omega(n) = k$ olanların oranı (noktalar). Kesikli çizgi $\ln \ln 10^6 = 2.63$'ü gösterir. $\Omega(n)$'nin ortalaması $3.627$, $\omega(n)$'nin ortalaması $2.854$'tür.
:::

Sayı teorisinden bir kestirime ihtiyacımız var. F. Mertens 1874'te [@mertens1874], $x \ge 2$ için şunu ispatladı:
$$ \sum_{p \le x} \frac{1}{p} = \ln \ln x + M + O\Bigl(\frac{1}{\ln x}\Bigr) , $$ {#eq:smm-mertens}
burada toplam $p \le x$ asalları üzerindendir ve $M \approx 0.2615$ bir sabittir [@hardy2008]. Bunu ispatsız olarak, $x \ge 3$ için $\sum_{p \le x} 1/p = \ln \ln x + O(1)$ biçimindeki daha zayıf hâliyle kullanırız.

## Turán'ın ispatı

::: theorem thm:smm-hardy-ramanujan (Hardy ve Ramanujan) {lean="none: needs Mertens' estimate that the sum of 1/p over the primes p ≤ N is ln ln N + O(1), which is not in Mathlib"}
$N \to \infty$ iken $g(N) \to \infty$ olsun ve $n$, $[N]$ içinde düzgün dağılımlı olsun. O zaman
$$ \mathbb{P}\Bigl( \lvert \omega(n) - \ln \ln N \rvert > g(N) \sqrt{\ln \ln N} \Bigr) \to 0 , $$
ve aynısı $\omega(n)$ yerine $\Omega(n)$ için de geçerlidir.
:::

::: proof
$L = \ln \ln N$ ve $K = N^{1/10}$ olsun. Bir $p$ asalı için $X_p$, $p \mid n$ olayının göstergesi olsun ve $X = \sum_{p \le K} X_p$, $n$'nin $K$'yi aşmayan asal çarpanlarını saysın.

Önce $X$'i $\omega(n)$ ile karşılaştırırız. $X$, $n$'nin farklı asal çarpanlarının bir kısmını sayar, dolayısıyla $X \le \omega(n)$. $K$'den büyük 10 asalın çarpımı $K^{10} = N \ge n$'den büyüktür. Bu yüzden $n$'nin $K$'den büyük en çok 9 farklı asal çarpanı vardır ve $\omega(n) - 9 \le X \le \omega(n)$ olur.

Sonra beklenen değer gelir. $[N]$ içindeki tam olarak $\lfloor N/p \rfloor$ tam sayı $p$'nin katıdır, dolayısıyla $1/p - 1/N \le \mathbb{E} X_p = \lfloor N/p \rfloor / N \le 1/p$. $K$'yi aşmayan en çok $K$ asal vardır ve $K/N \le 1$'dir. @eq:smm-mertens gereğince, $\ln \ln K = L - \ln 10$ ile, $\mathbb{E} X = \sum_{p \le K} 1/p + O(1) = L + O(1)$ elde ederiz.

Ardından varyans gelir. Her $p$ için $\operatorname{Var} X_p \le \mathbb{E} X_p \le 1/p$'dir. Farklı $p$ ve $q$ asallarının ikisi de $n$'yi ancak ve ancak $pq \mid n$ ise böler, dolayısıyla $\mathbb{E}[X_p X_q] = \lfloor N/(pq) \rfloor / N \le 1/(pq)$. Beklenen değerlerin alt sınırıyla
$$ \operatorname{Cov}(X_p, X_q) \le \frac{1}{pq} - \Bigl(\frac{1}{p} - \frac{1}{N}\Bigr)\Bigl(\frac{1}{q} - \frac{1}{N}\Bigr) \le \frac{1}{N} \Bigl(\frac{1}{p} + \frac{1}{q}\Bigr) \le \frac{2}{N} . $$
En çok $K^2$ tane $(p, q)$ sıralı ikilisi vardır, bu yüzden kovaryansların toplamı en çok $2K^2/N = 2N^{-4/5}$'tir. @thm:variance-of-sum gereğince $\operatorname{Var} X \le \sum_{p \le K} 1/p + 2 N^{-4/5} = L + O(1)$ olur.

$\lvert \mathbb{E} X - L \rvert \le C$ eşitsizliğini yeterince büyük her $N$ için sağlayan bir $C$ sabiti seçin. $g = g(N)$ olmak üzere $\lvert \omega(n) - L \rvert > g \sqrt{L}$ ise, yeterince büyük her $N$ için
$$ \lvert X - \mathbb{E} X \rvert \ge \lvert \omega(n) - L \rvert - 9 - C > g \sqrt{L} - 9 - C \ge \tfrac12 g \sqrt{L} $$
olur. Chebyshev eşitsizliği bu olayın olasılığını $4 \operatorname{Var} X / (g^2 L) \le 4 (L + O(1)) / (g^2 L) \to 0$ ile sınırlar.

$\Omega(n)$ için, $\Omega(n) - \omega(n) = \sum_p \sum_{a \ge 2} \mathbf{1}[p^a \mid n]$ ve $\mathbb{P}(p^a \mid n) \le p^{-a}$ olduğuna dikkat edin. Dolayısıyla $\mathbb{E}[\Omega(n) - \omega(n)] \le \sum_p \sum_{a \ge 2} p^{-a} = \sum_p 1/(p (p - 1)) \le \sum_{m \ge 2} 1/(m (m - 1)) = 1$. Markov eşitsizliği (@thm:markov-inequality) gereğince $\mathbb{P}(\Omega(n) - \omega(n) > \frac12 g \sqrt{L}) \le 2/(g \sqrt{L}) \to 0$ olur. Bu, $\omega(n)$ için olan iddiayla birlikte, $g$ yerine $g/2$ alınarak, $\Omega(n)$ için olan iddiayı ispatlar.
:::

G. H. Hardy ve S. Ramanujan bu teoremi 1917'de ispatladı [@hardyramanujan1917]; yukarıdaki ispatı P. Turán 1934'te verdi [@turan1934].

## Normal dağılım

$\omega(n)$'nin dağılımı, beklenen değeri ve varyansı $\ln \ln N$ olan [[normal-distribution|normal dağılımın]] biçimindedir.

::: proposition prop:smm-erdos-kac (Erdős ve Kac) {lean="none: a central limit theorem for `ω(n)`, far beyond Mathlib"}
$n$, $[N]$ içinde düzgün dağılımlı olsun. Her $x$ gerçek sayısı için
$$ \mathbb{P}\Bigl( \frac{\omega(n) - \ln \ln N}{\sqrt{\ln \ln N}} \le x \Bigr) \to \Phi(x) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{x} e^{-t^2/2} \, dt \quad \text{şu limitte: } N \to \infty . $$
Aynısı $\Omega(n)$ için de geçerlidir.
:::

Bunu P. Erdős ve M. Kac 1940'ta ispatladı [@erdoskac1940]; biz ispatlamıyoruz. $p \mid n$ olayları, olasılıkları $1/p$ olan bağımsız olaylar gibi davranır ve böyle göstergelerin toplamları için merkezî limit teoremi geçerlidir.

## Sayımlar için bir kalbur

Resim, bütün $n \le N$ sayılarının asal çarpanlarını aynı anda sayan bir kalburdan gelir.

::: algorithm alg:smm-prime-factors (Bir kalburla asal çarpanlar)
1. $m = 0, \dots, N$ için $\Omega(m) = \omega(m) = 0$ olsun
2. $p = 2, \dots, N$ için: $\omega(p) = 0$ ise $p$ asaldır; $p$'nin her $m \le N$ katı için $\omega(m)$'ye 1 ekleyin ve her $p^a \le N$ kuvvetinin her $m \le N$ katı için $\Omega(m)$'ye 1 ekleyin
3. $\Omega$ ve $\omega$ tablolarını döndürün
:::

Döngü kendisine ulaştığında $\omega(p) = 0$ olan bir $p \ge 2$ sayısının $p$'den küçük asal çarpanı yoktur, dolayısıyla $p$ asaldır. $m$ sayısı, $p^a \mid m$ olan her $a$ için $p^a$'dan 1 alır, dolayısıyla toplamda $\Omega(m)$ alır.

```go file=examples/D4/secondmoment/secondmoment.go region=prime-factors
for p := 2; p <= N; p++ {
    if small[p] != 0 {
        continue
    }
    for m := p; m <= N; m += p {
        small[m]++
    }
    for q := p; q <= N; q *= p {
        for m := q; m <= N; m += q {
            big[m]++
        }
        if q > N/p {
            break
        }
    }
}
```

`PrimeFactors` fonksiyonu iki tabloyu döndürür. Yapılan iş yaklaşık $N \sum_{p \le N} 1/p \approx N \ln \ln N$ adımdır. Test, $\Omega(720) = 7$ ve $\omega(720) = 3$ olduğunu ve $n \le 10^6$ için $\Omega(n)$'nin ortalamasının $\ln \ln 10^6 + 1.03$'ten farkının 0.1'i aşmadığını kontrol eder. $1.03$ sabiti $M + \sum_p 1/(p(p - 1)) \approx 1.035$'tir.

::: check chk:smm-hardy-ramanujan
1. $n = 360$ ve $n = 1024$ için $\omega(n)$ ve $\Omega(n)$'yi hesaplayın.
2. @thm:smm-hardy-ramanujan teoreminin ispatında toplam neden $N$'ye kadar değil de $N^{1/10}$'a kadar olan asallar üzerindendir?
3. $p \mid n$ ve $q \mid n$ olayları bağımsız göründüğü hâlde $X_p$ ile $X_q$'nun kovaryansı neden sıfır değildir?
:::
