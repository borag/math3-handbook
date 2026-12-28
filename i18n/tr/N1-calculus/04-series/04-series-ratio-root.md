---
title: Oran ve kök testleri
source: content/N1-calculus/04-series/04-series-ratio-root.md
source_hash: "9c7ad17a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Geometrik seri, yakınsak bir serinin modelidir: her terim, kendinden öncekinin sabit bir $r$ katıdır. Birçok seri ise ancak uzun vadede böyle davranır. $a_n = n/2^n$ alın. Terimleri $\tfrac12, \tfrac24, \tfrac38, \tfrac4{16}, \tfrac5{32}, \dots$ biçimindedir ve komşu terimlerin oranı şudur:
$$ \frac{a_{n+1}}{a_n} = \frac{n + 1}{2^{n+1}} \cdot \frac{2^n}{n} = \frac{n + 1}{2n} , $$
bu oran $n = 1, \dots, 5$ için $1$, $0.75$, $0.667$, $0.625$, $0.6$ olur ve $\tfrac12$'ye yakınsar. $n = 2$'den itibaren oran en çok $\tfrac34$'tür, yani her terim kendinden öncekinin en çok $\tfrac34$'üdür ve terimler oranı $\tfrac34$ olan bir geometrik serinin altında kalır. Böylece seri yakınsar. Oran testi bu akıl yürütmeyi bütün seriler için bir kerede yapar.

::: theorem thm:ratio-test (Oran testi)
Her $n$ için $a_n > 0$ olsun ve $\dfrac{a_{n+1}}{a_n} \to q$ olsun. Burada $q$ bir gerçek sayı ya da $\infty$'dur.

1. $q < 1$ ise $\sum a_n$ serisi yakınsar.
2. $q > 1$ ya da $q = \infty$ ise $\sum a_n$ serisi ıraksar.
3. $q = 1$ ise test karar vermez.
:::

::: proof
1. $q < r < 1$ olacak şekilde bir $r$ sayısı seçin, örneğin $r = (q + 1)/2$. Oranlar $q$'ya yakınsadığı için her $n \ge N$ için $a_{n+1}/a_n < r$ olacak şekilde bir $N$ vardır. O zaman $a_{N+1} < r a_N$, $a_{N+2} < r^2 a_N$ olur ve tümevarımla her $k \ge 1$ için $a_{N+k} < r^k a_N$ bulunur. $\sum_k a_N r^k$ serisi $0 < r < 1$ olan bir geometrik seridir, bu yüzden yakınsar. @thm:comparison-test ile @prop:ser-tail birlikte $\sum a_n$ serisinin yakınsadığını gösterir.
2. $q > 1$ ise her $n \ge N$ için $a_{n+1}/a_n > 1$ olacak şekilde bir $N$ vardır. O zaman her $n \ge N$ için $a_n \ge a_N > 0$ olur, yani terimler 0'a yakınsamaz ve seri @prop:ser-terms-to-zero gereğince ıraksar. $q = \infty$ durumu da aynıdır.
3. $a_n = 1/n$ ve $a_n = 1/n^2$ için $n/(n + 1)$ ve $n^2/(n + 1)^2$ oranlarının ikisi de 1'e yakınsar. Birinci seri ıraksar, ikinci seri yakınsar.
:::

::: lean thm:ratio-test
:::

@fig:ser-ratio-cases içindeki resim üç durumu gösteriyor. Test, terimlerde faktöriyeller ya da $c^n$ kuvvetleri olduğunda en iyi işler, çünkü o zaman oran ifadenin büyük kısmını sadeleştirir.

::: figure fig:ser-ratio-cases {fig=n1-ratio-test-cases width=1}
$a_{n+1}/a_n$ oranları ve 1 düzeyi (kesikli çizgi). (a) $a_n = n/2^n$: oranlar $\tfrac12$'ye yakınsar ve seri yakınsar. (b) $a_n = 1/n$ ve $a_n = 1/n^2$: iki oran da 1'e aşağıdan yakınsar, ama birinci seri ıraksar, ikinci seri yakınsar. (c) $a_n = 2^n/n^2$: oranlar 2'ye yakınsar ve terimler büyür.
:::

::: example ex:ser-ratio (Faktöriyeller ve kuvvetler)
1. $a_n = \frac{2^n}{n!}$ için $\frac{a_{n+1}}{a_n} = \frac{2}{n + 1} \to 0$ olur, bu yüzden $\sum \frac{2^n}{n!}$ yakınsar. Aynısı her $c > 0$ için $\sum \frac{c^n}{n!}$ serisinde de geçerlidir. Özel olarak @prop:ser-terms-to-zero gereğince $c^n/n! \to 0$ olur: faktöriyel, her $c^n$ kuvvetinden daha hızlı büyür.
2. $a_n = \frac{n!}{n^n}$ için
$$ \frac{a_{n+1}}{a_n} = \frac{(n + 1)!}{(n + 1)^{n+1}} \cdot \frac{n^n}{n!} = \frac{n^n}{(n + 1)^n} = \frac{1}{(1 + 1/n)^n} . $$
@prop:e-limit-exists gereğince payda $e \approx 2.718$ sayısına yakınsar, bu yüzden oran $1/e < 1$ değerine yakınsar ve $\sum \frac{n!}{n^n}$ yakınsar.
3. $a_n = \frac{n^{10}}{3^n}$ için oran $\tfrac13 (1 + \tfrac1n)^{10} \to \tfrac13$ olur. $n^{10}$ kuvveti önemli değildir: $\sum n^{10}/3^n$ yakınsar.
:::

::: example ex:ser-ratio-fails (Oran testinin sustuğu yer)
Her $p$-serisi için $\frac{a_{n+1}}{a_n} = \bigl(\frac{n}{n + 1}\bigr)^p \to 1$ olur. Bu yüzden oran testi $\sum 1/n$ ile $\sum 1/n^2$ serilerini birbirinden ayıramaz. $\frac{n + 1}{n^3 - 2}$ gibi, $n$'nin rasyonel fonksiyonu olan terimlerde oran her zaman 1'e yakınsar. Bu durumda kullanılacak araç, bir $p$-serisiyle yapılan limit karşılaştırmasıdır (@prop:ser-limit-comparison).
:::

## Kök testi

İkinci test, $a_n$'nin büyüklüğünü $n$. dereceden kök yoluyla doğrudan $r^n$ ile karşılaştırır.

::: proposition prop:ser-root-test (Kök testi)
Her $n$ için $a_n \ge 0$ olsun ve $\sqrt[n]{a_n} \to q$ olsun. $q < 1$ ise $\sum a_n$ serisi yakınsar. $q > 1$ ise ıraksar. $q = 1$ ise test karar vermez.
:::

::: proof
$q < 1$ ise $q < r < 1$ olacak şekilde bir $r$ seçin. Her $n \ge N$ için $\sqrt[n]{a_n} < r$ olur, yani $a_n < r^n$ olur ve seri, geometrik seriyle karşılaştırma yoluyla yakınsar. $q > 1$ ise her $n \ge N$ için $\sqrt[n]{a_n} > 1$ olur, dolayısıyla $a_n > 1$ olur ve terimler 0'a yakınsamaz. $q = 1$ için $p$-serileri yine iki cevabı da verir: $\sqrt[n]{n} \to 1$ olduğu için (@exr:ser-nth-root-n) $1/n$ ile $1/n^2$ terimlerinin köklerinin ikisi de 1'e yakınsar.
:::

::: lean prop:ser-root-test
:::

::: example ex:ser-root ($n$'inci kuvvetler)
$a_n = \bigl(\frac{n}{2n + 1}\bigr)^n$ için kök $\frac{n}{2n + 1} \to \tfrac12$ olur, bu yüzden seri yakınsar. $a_n = \bigl(1 - \frac1n\bigr)^{n^2}$ için kök $(1 - \frac1n)^n$ olur ve bu $1/e$'ye yakınsar (Bölüm 16), dolayısıyla bu seri de yakınsar.
:::

Kök testi, oran testinin karar verdiği her durumda ve bazı başka durumlarda da karar verir (@exr:ser-root-stronger). Oran testini hesaplamak çoğu zaman daha kolaydır.

## Hata sınırı garantili toplamlar

Bir test, serinin yakınsayıp yakınsamadığını söyler. Toplamı hesaplamak için ayrıca bir kısmi toplamın ondan en çok ne kadar uzak olabileceğini de bilmemiz gerekir. Oran testinin ispatı bunu verir. Her $k \ge m$ için $a_{k+1} \le q\,a_k$ olsun ve $0 < q < 1$ olsun. $n \ge m$ için $n$'den sonraki kuyruk şunu sağlar:
$$ 0 \le L - s_n = a_{n+1} + a_{n+2} + \dots \le a_{n+1}(1 + q + q^2 + \cdots) = \frac{a_{n+1}}{1 - q} . $$ {#eq:ser-ratio-tail}
Bu yüzden, $a_{n+1}/(1 - q)$ sınırı istediğimiz toleransın altına düşene kadar terim toplarız.

::: algorithm alg:series-sum (Oran sınırıyla toplam)
1. girdi: $a_k > 0$ terimleri, bir $q < 1$ sayısı, her $k \ge m$ için $a_{k+1} \le q\,a_k$ olacak şekilde bir $m$ indisi ve bir $\tau > 0$ toleransı
2. $s = 0$ olsun
3. $n = 1, 2, 3, \dots$ için:
4. | $a_n$'yi $s$'ye ekleyin
5. | $n \ge m$ ve $a_{n+1}/(1 - q) \le \tau$ ise $s$ değerini ve $a_{n+1}/(1 - q)$ sınırını döndürün
:::

Terimler 0'a yakınsadığı için döngü durur. @eq:ser-ratio-tail gereğince $L$ toplamı $s \le L \le s + \tau$ eşitsizliğini sağlar. Go dilindeki `RatioSum` fonksiyonu bu algoritmadır.

```go file=examples/N1/series/series.go region=ratio
for n = 1; ; n++ {
    s += a(n)
    if n < m {
        continue
    }
    if bound = a(n+1) / (1 - q); bound <= tol {
        return s, bound, n
    }
}
```

::: example ex:ser-e-digits ($e$'yi hesaplamak)
Bölüm 16'da $e = \sum_{k=0}^\infty \frac{1}{k!}$ olduğunu göstereceğiz. Terimleri $k \ge 1$ için $a_k = 1/(k - 1)!$ diye yazın. O zaman $k \ge 2$ için $a_{k+1}/a_k = 1/k \le \tfrac12$ olur, yani $q = \tfrac12$ ve $m = 2$'dir. Fonksiyon şu değerleri döndürür:

| tolerans | $n$ | kısmi toplam $s$ | sınır $a_{n+1}/(1 - q)$ | gerçek hata $e - s$ |
|---|---|---|---|---|
| $10^{-2}$ | 6 | 2.716666666667 | $2.8 \times 10^{-3}$ | $1.6 \times 10^{-3}$ |
| $10^{-4}$ | 8 | 2.718253968254 | $5.0 \times 10^{-5}$ | $2.8 \times 10^{-5}$ |
| $10^{-6}$ | 10 | 2.718281525573 | $5.5 \times 10^{-7}$ | $3.0 \times 10^{-7}$ |
| $10^{-10}$ | 14 | 2.718281828447 | $2.3 \times 10^{-11}$ | $1.2 \times 10^{-11}$ |

On dört terim on doğru ondalık basamak verir. Gerçek hata sınırın yaklaşık yarısıdır, çünkü büyük $k$ için $1/k$ oranları $q = \tfrac12$'den çok daha küçüktür. Daha büyük bir $m$'den itibaren geçerli olan daha küçük bir $q$, daha keskin bir sınır verir.
:::

::: pitfall pit:ser-ratio-below-one
Oran testi, yalnızca her oranın değil, $q$ limitinin de 1'den küçük olmasını ister. $a_n = 1/n$ için her $n/(n + 1)$ oranı 1'den küçüktür, ama oranlar 1'e istediğimiz kadar yaklaşır ve seri ıraksar. Akıl yürütme, bir indisten itibaren oranları sınırlayan sabit bir $r < 1$ ister.
:::

::: check chk:ser-ratio-root
1. Oran testini $\sum \frac{n^2}{2^n}$, $\sum \frac{3^n}{n!}$ ve $\sum \frac{n!}{2^n}$ serilerine uygulayın.
2. Kök testini $\sum \bigl(\frac{2n}{3n + 1}\bigr)^n$ serisine uygulayın.
3. $q = \tfrac12$ ve $m = 1$ olan $\sum \frac{1}{2^n}$ serisi için @alg:series-sum, $\tau = 10^{-3}$ ile kaç terimden sonra durur?
:::
