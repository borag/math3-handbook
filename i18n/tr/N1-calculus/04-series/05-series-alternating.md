---
title: Alterne seriler
source: content/N1-calculus/04-series/05-series-alternating.md
source_hash: "04d404f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Harmonik seri ıraksar. Her ikinci terimin işaretini değiştirin ve şu serinin kısmi toplamlarına bakın:
$$ 1 - \frac12 + \frac13 - \frac14 + \frac15 - \cdots . $$
Bunlar $s_1 = 1$, $s_2 = 0.5$, $s_3 = 0.833$, $s_4 = 0.583$, $s_5 = 0.783$, $s_6 = 0.617$'dir. Her adım öbür yöne gider ve her adım öncekinden kısadır, çünkü $1/n$ terimleri azalır. Böylece toplamlar, @fig:ser-alternating-zigzag içindeki gibi daralan bir bant içinde ileri geri salınır. Tek numaralı toplamlar iner, çift numaralı toplamlar çıkar ve her çift numaralı toplam her tek numaralı toplamın altında kalır. Toplamlar bir sayıya gitgide yaklaşır. Bu sayının $\ln 2 \approx 0.6931$ olduğu ortaya çıkar (Bölüm 16 bunu ispatlar).

::: figure fig:ser-alternating-zigzag {fig=n1-alternating-zigzag width=1}
$n \le 16$ için $1 - \tfrac12 + \tfrac13 - \cdots$ serisinin $s_n$ kısmi toplamları. Tek numaralı toplamlar (dolu noktalar) azalır, çift numaralı toplamlar (boş noktalar) artar ve $L = \ln 2$ toplamı (kesikli çizgi; Bölüm 16) herhangi iki komşu toplamın arasında yer alır. Küme parantezi $|L - s_6| \le a_7 = \tfrac17$ olduğunu gösterir.
:::

Her $n$ için $a_n \ge 0$ olmak üzere $\sum_{n=1}^\infty (-1)^{n+1} a_n = a_1 - a_2 + a_3 - \cdots$ biçimindeki seriye **alterne seri** (alternating series) denir. Terimlerinin işareti her adımda değişir.

::: theorem thm:alternating-series-test (Alterne seri testi)
$(a_n)$ azalan bir dizi olsun ve $a_n \to 0$ olsun. O zaman $\sum_{n=1}^\infty (-1)^{n+1} a_n$ alterne serisi yakınsar. Serinin $L$ toplamı, ardışık herhangi iki kısmi toplamın arasında yer alır ve şu sağlanır:
$$ |L - s_n| \le a_{n+1} \quad\text{şu değerlerin her biri için: } n \ge 1 . $$ {#eq:ser-alternating-bound}
:::

::: proof
Çift numaralı kısmi toplamlara bakın. $s_{2k+2} = s_{2k} + (a_{2k+1} - a_{2k+2})$ ve $a_{2k+1} \ge a_{2k+2}$ olduğundan bunlar artar. Tek numaralı toplamlar $s_{2k+1} = s_{2k-1} - (a_{2k} - a_{2k+1})$ eşitliğini sağlar, bu yüzden azalır. Ayrıca $s_{2k} = s_{2k-1} - a_{2k} \le s_{2k-1}$ olur. Böylece her $k$ için şu geçerlidir:
$$ s_2 \le s_4 \le \dots \le s_{2k} \le s_{2k+1} \le \dots \le s_3 \le s_1 . $$
Çift numaralı toplamlar artar ve $s_1$ ile üstten sınırlıdır, bu yüzden @thm:monotone-convergence gereğince bir $L_e$ limiti vardır. Tek numaralı toplamlar azalır ve $s_2$ ile alttan sınırlıdır, bu yüzden bir $L_o$ limiti vardır. $s_{2k+1} - s_{2k} = a_{2k+1} \to 0$ olduğundan $L_o = L_e$ bulunur; bu limit $L$ olsun. Çift ve tek indisli terimleri aynı $L$ limitine yakınsayan bir dizi $L$'ye yakınsar, çünkü verilen bir $\varepsilon$ için iki $N$ indisinden büyük olanı alabiliriz. Böylece seri $L$'ye yakınsar.

Çift numaralı toplamlar $L$'ye artarak, tek numaralı toplamlar $L$'ye azalarak yakınsar, bu yüzden her $k$ için $s_{2k} \le L \le s_{2k+1}$ ve $s_{2k+2} \le L \le s_{2k+1}$ olur. Böylece her $n$ için $L$, $s_n$ ile $s_{n+1}$ arasında yer alır ve $|L - s_n| \le |s_{n+1} - s_n| = a_{n+1}$ olur.
:::

::: lean thm:alternating-series-test
:::

@eq:ser-alternating-bound ile verilen sınır, teoremin uygulamada işe yarayan kısmıdır: $n$ terimden sonraki hata en çok atlanan ilk terim kadardır. Ayrıca $L - s_n$ farkının işareti, atlanan ilk terimin, yani $(-1)^{n} a_{n+1}$ teriminin işaretiyle aynıdır.

::: example ex:ser-alternating (Alterne seriler ve hataları)
1. $1 - \frac12 + \frac13 - \cdots$ serisi teste göre yakınsar. Toplamı $10^{-3}$ hata payıyla bildiğimizden emin olmak için $a_{n+1} = \frac{1}{n + 1} \le 10^{-3}$ gerekir, yani $n = 999$ terim gerekir.
2. $1 - \frac14 + \frac19 - \frac1{16} + \cdots$ serisi teste göre yakınsar; burada terimlerin büyüklüklerinden oluşan $\sum 1/n^2$ serisi bile yakınsar. En çok $10^{-6}$ hata için $\frac{1}{(n+1)^2} \le 10^{-6}$ gerekir, yani $n = 999$ olur. Toplamı $\pi^2/12$'dir.
3. $\sum (-1)^{n+1} \frac{1}{\sqrt n}$ serisi yakınsar, oysa $\sum \frac{1}{\sqrt n}$ ıraksar.
4. $1 - \frac{1}{3!} + \frac{1}{5!} - \cdots$ serisi hızlı yakınsar: dört terim en çok $\frac{1}{9!} < 3 \times 10^{-6}$ hata verir. Bölüm 16'da bu toplamın $\sin 1 \approx 0.841471$ olduğu görülür.
:::

## Durdurma kuralı olan bir program

Sınır bir durdurma kuralı verir. İşaretleri sırayla değişen terimleri, sıradaki terim toleransı aşmayana kadar toplayın; o zaman kısmi toplamın toplamdan uzaklığı toleransı aşmaz. Go dilindeki `AlternatingSum` fonksiyonu bunu yapar.

```go file=examples/N1/series/series.go region=alternating
sign := 1.0
for n = 1; ; n++ {
    s += sign * a(n)
    sign = -sign
    if bound = a(n + 1); bound <= tol {
        return s, bound, n
    }
}
```

Fonksiyon, alterne harmonik seri için şu değerleri döndürür. Gerçek hata sınırın yaklaşık yarısıdır, çünkü $L$ son adımın ortasına yakındır.

| tolerans | $n$ | kısmi toplam $s_n$ | sınır $a_{n+1}$ | gerçek hata $\lvert \ln 2 - s_n \rvert$ |
|---|---|---|---|---|
| $10^{-1}$ | 9 | 0.745635 | $1.0 \times 10^{-1}$ | $5.2 \times 10^{-2}$ |
| $10^{-2}$ | 99 | 0.698172 | $1.0 \times 10^{-2}$ | $5.0 \times 10^{-3}$ |
| $10^{-3}$ | 999 | 0.693647 | $1.0 \times 10^{-3}$ | $5.0 \times 10^{-4}$ |
| $10^{-4}$ | 9999 | 0.693197 | $1.0 \times 10^{-4}$ | $5.0 \times 10^{-5}$ |

Her yeni ondalık basamak on katı kadar terime mal olur. Bunu @ex:ser-e-digits içinde $e$ sayısının on ondalık basamağı için gereken 14 terimle karşılaştırın: terimleri $1/n$ gibi küçülen bir seri yavaş yakınsar, terimleri $1/n!$ gibi küçülen bir seri hızlı yakınsar.

::: example ex:ser-alternating-not-decreasing (İşareti değişen ama azalmayan terimler)
Terimler $1, -1, \tfrac12, -\tfrac14, \tfrac13, -\tfrac19, \tfrac14, -\tfrac1{16}, \dots$ olsun; yani pozitif terimler $\tfrac1k$, negatif terimler $-\tfrac1{k^2}$ olsun. İşaretler sırayla değişir ve terimler 0'a yakınsar, ama büyüklükleri azalmaz. $2k$ terimden sonraki kısmi toplam için şu geçerlidir:
$$ \Bigl(1 + \frac12 + \dots + \frac1k\Bigr) - \Bigl(1 + \frac14 + \dots + \frac1{k^2}\Bigr) \ge \Bigl(1 + \frac12 + \dots + \frac1k\Bigr) - 2 , $$
ve bu ifade sonsuza ıraksar. Yani seri ıraksar. Test, terimlerin azalmasını ister.
:::

::: pitfall pit:ser-alternating-check-decrease
@thm:alternating-series-test ile verilen testi kullanmadan önce iki koşulu da kontrol edin: $a_n \to 0$ ve $a_n \ge a_{n+1}$. @prop:ser-tail gereğince terimlerin bir indisten itibaren azalması yeterlidir, ama o zaman hata sınırı yalnızca o indisten itibaren geçerlidir. $|L - s_n| \le a_{n+1}$ sınırı da azalmayı ister; azalma yoksa sınır yanlış olabilir.
:::

::: check chk:ser-alternating
1. $\sum (-1)^{n+1} \frac{n}{n^2 + 1}$ serisi yakınsar mı? Terimler azalır mı?
2. $1 - \frac12 + \frac13 - \cdots$ serisinin hatasının en çok $5 \times 10^{-3}$ olması için sınır kaç terim ister? O zaman $s_n$, $\ln 2$'nin üstünde midir, altında mı?
3. $\sum (-1)^n \frac{n + 1}{n}$ bir alterne seri midir? Yakınsar mı?
:::
