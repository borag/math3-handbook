---
title: Limitlerin cebiri
source: content/N1-calculus/02-sequences/04-seq-limit-algebra.md
source_hash: "e940d572"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her limiti tanımdan ispatlamak zaman alır. Bu kısımdaki kurallar bilinen limitlerden yeni limitler kurar. Böylece $\varepsilon$ ve $N$ yalnızca bir kez, kuralların ispatlarında görünür.

::: theorem thm:limit-algebra (Limitlerin cebiri)
$a_n \to a$, $b_n \to b$ ve $c \in \mathbb{R}$ olsun. O zaman şunlar sağlanır:

1. $a_n + b_n \to a + b$;
2. $c\, a_n \to c\, a$;
3. $a_n b_n \to a b$;
4. $b \neq 0$ ve her $n$ için $b_n \neq 0$ ise $a_n / b_n \to a / b$.
:::

::: proof
1. $\varepsilon > 0$ olsun. $n \ge N_1$ için $\lvert a_n - a \rvert < \varepsilon/2$ olmasını sağlayan bir $N_1$ seçin. $n \ge N_2$ için $\lvert b_n - b \rvert < \varepsilon/2$ olmasını sağlayan bir $N_2$ seçin. $n \ge \max(N_1, N_2)$ için şu sağlanır:
$$ \lvert (a_n + b_n) - (a + b) \rvert \le \lvert a_n - a \rvert + \lvert b_n - b \rvert < \varepsilon . $$

2. $c = 0$ ise dizi sabit 0'dır. Değilse $n \ge N$ için $\lvert a_n - a \rvert < \varepsilon / \lvert c \rvert$ olmasını sağlayan bir $N$ seçin. O zaman $\lvert c a_n - c a \rvert = \lvert c \rvert \lvert a_n - a \rvert < \varepsilon$ olur.

3. Şöyle yazın:
$$ a_n b_n - a b = a_n (b_n - b) + b (a_n - a) . $$ {#eq:seq-product-split}
@prop:convergent-bounded gereğince her $n$ için $\lvert a_n \rvert \le M$ olmasını sağlayan bir $M > 0$ vardır. $\varepsilon > 0$ olsun. $n \ge N_1$ için $\lvert b_n - b \rvert < \varepsilon / (2M)$ olmasını sağlayan bir $N_1$ seçin. $n \ge N_2$ için $\lvert a_n - a \rvert < \varepsilon / (2 \lvert b \rvert + 1)$ olmasını sağlayan bir $N_2$ seçin. $n \ge \max(N_1, N_2)$ için şu sağlanır:
$$ \lvert a_n b_n - a b \rvert \le M \lvert b_n - b \rvert + \lvert b \rvert \lvert a_n - a \rvert < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon . $$

4. Madde 3 gereğince $1/b_n \to 1/b$ olduğunu göstermek yeter. Tanımda $\varepsilon = \lvert b \rvert / 2$ alın: bir $N_1$ için $n \ge N_1$ iken $\lvert b_n - b \rvert < \lvert b \rvert / 2$ olur. O zaman $\lvert b_n \rvert \ge \lvert b \rvert - \lvert b - b_n \rvert > \lvert b \rvert / 2$ bulunur. Bu $n$ değerleri için şu sağlanır:
$$ \left\lvert \frac{1}{b_n} - \frac{1}{b} \right\rvert = \frac{\lvert b - b_n \rvert}{\lvert b_n \rvert \lvert b \rvert} < \frac{2}{\lvert b \rvert^2} \lvert b_n - b \rvert . $$
$\varepsilon > 0$ verilsin. $n \ge N_2$ için $\lvert b_n - b \rvert < \varepsilon \lvert b \rvert^2 / 2$ olmasını sağlayan bir $N_2$ seçin. $n \ge \max(N_1, N_2)$ için sol taraf $\varepsilon$'dan küçüktür.
:::

::: lean thm:limit-algebra
:::

Madde 3'ün ispatı, çarpımın hatasını iki parçaya ayırır; her parça sınırlı bir çarpanla küçük bir çarpanın çarpımıdır. @fig:seq-limit-product içindeki resim @eq:seq-product-split ayrışımını alanlar olarak çiziyor.

::: figure fig:seq-limit-product {fig=n1-limit-product width=0.62}
$a = 2$, $b = 1.5$, $a_n = 2.3$, $b_n = 1.7$ için @eq:seq-product-split ayrışımı, alanlar olarak. $a_n b_n - a b = 0.91$ farkı, üstteki $a_n (b_n - b) = 0.46$ şeridi ile sağdaki $b (a_n - a) = 0.45$ şeridinin toplamıdır. $a_n$, $a$'ya ve $b_n$, $b$'ye yakın olduğunda iki şerit de incedir.
:::

$k$ üzerinden tümevarımla madde 3, her $k \ge 1$ için $a_n^k \to a^k$ verir. Madde 1 ve 2 ile birlikte her $p$ polinomu için $p(a_n) \to p(a)$ olur; madde 4 ile aynısı, paydası $a$'da 0 olmayan polinom oranları için de geçerlidir.

::: example ex:seq-rational-limit ($n$'ye göre iki polinomun oranı)
$a_n = (3n^2 + n)/(n^2 + 5)$ olsun. Ne pay ne de payda yakınsar, bu yüzden madde 4 doğrudan uygulanamaz. İkisini de $n^2$'ye bölün:
$$ a_n = \frac{3 + 1/n}{1 + 5/n^2} . $$
Şimdi $1/n \to 0$ olduğundan madde 3 ile $1/n^2 = (1/n)(1/n) \to 0$ olur, pay 3'e, payda da $1 \neq 0$ değerine yakınsar. Madde 4 ile $a_n \to 3$ bulunur. Terimler bunu gösterir: $a_{10} = 310/105 \approx 2.952$ ve $a_{100} = 30100/10005 \approx 3.0085$.
:::

Aynı yol, $n$'ye göre iki polinomun her oranı için işe yarar: paydadaki $n$'nin en büyük kuvvetine bölün. Dereceler eşitse limit baş katsayıların oranı, payın derecesi daha küçükse 0'dır.

::: pitfall pit:seq-algebra-needs-limits
Kurallar limitlerin var olmasını ister. $a_n = (-1)^n$ ve $b_n = -(-1)^n$ dizilerinin ikisi de ıraksar, ama $a_n + b_n = 0$ yakınsar; bu yüzden bir toplamın yakınsaklığından $a_n$'nin yakınsaklığını geri çıkaramazsınız. Bir dizi sınırsızsa kurallar hiçbir şey söylemez: $n \cdot (1/n) = 1$, $n \cdot (1/n^2) \to 0$ ve $n^2 \cdot (1/n) = n$ ıraksar, yani “$\infty$ ile 0'ın çarpımı”nın sabit bir değeri yoktur. Madde 4, $b \neq 0$ olmasını ister: $a_n = 1/n$ ve $b_n = 1/n^2$ için iki limit de 0'dır ve $a_n/b_n = n$ ıraksar.
:::

::: check chk:seq-limit-algebra
1. $\lim (2n^3 - n)/(5n^3 + 4n^2 + 1)$ ve $\lim (n + 7)/(n^2 - 3)$ değerlerini bulun.
2. Her $n$ için $a_n > 0$ ve $a_n \to 2$ olsun. $(a_n^2 + 1)/(a_n + 1)$ dizisinin limitini bulun ve @thm:limit-algebra içinden kullandığınız maddeleri belirtin.
3. Kendileri ıraksadığı hâlde $a_n b_n \to 1$ olan $a_n$ ve $b_n$ dizileri bulun.
:::
