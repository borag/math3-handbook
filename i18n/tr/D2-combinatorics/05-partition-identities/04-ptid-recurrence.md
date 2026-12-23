---
title: Euler'in p(n) için indirgeme bağıntısı
source: content/D2-combinatorics/05-partition-identities/04-ptid-recurrence.md
source_hash: "666d6f05"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Beşgen sayı teoremi, $p(n)$ için üreteç fonksiyonunun tersini seyrek bir seri olarak verir. İkisini çarparsanız $p(n)$ için yaklaşık $\sqrt{n}$ terimli bir indirgeme bağıntısı elde edersiniz. Bu kısım bunu ispatlar, bir algoritmaya dönüştürür ve aynı teoremi $n$'nin bölenlerinin toplamı için ikinci bir indirgeme bağıntısında kullanır.

## İndirgeme bağıntısı

::: theorem thm:ptid-euler-recurrence (Euler'in indirgeme bağıntısı)
$m < 0$ için $p(m) = 0$ alın. Her $n \ge 1$ için
$$ p(n) = \sum_{k \ge 1} (-1)^{k+1} \Bigl( p\bigl(n - \tfrac{k(3k-1)}{2}\bigr) + p\bigl(n - \tfrac{k(3k+1)}{2}\bigr) \Bigr) , $$ {#eq:ptid-euler-recurrence}
yani $p(n) = p(n - 1) + p(n - 2) - p(n - 5) - p(n - 7) + p(n - 12) + p(n - 15) - \dots$.
:::

::: proof
@eq:ptid-euler-product gereğince $(q; q)_\infty \cdot \sum_{m \ge 0} p(m) q^m = 1$ olur. Birinci çarpanı @eq:ptid-pentagonal ile yazın ve $n \ge 1$ için $q^n$ katsayılarını karşılaştırın:
$$ \sum_{k = -\infty}^{\infty} (-1)^k \, p\bigl(n - k(3k - 1)/2\bigr) = 0 . $$
$k = 0$ terimi $p(n)$'dir. Diğer terimleri sağ tarafa geçirin ve $k$ ile $-k$'yi bir arada toplayın.
:::

::: lean thm:ptid-euler-recurrence
:::

Toplam, beşgen sayılar $n$'yi geçince durur. $n = 30$ için 30'a kadar olan genelleştirilmiş beşgen sayılar $1, 2, 5, 7, 12, 15, 22, 26$'dır ve
$$ p(30) = p(29) + p(28) - p(25) - p(23) + p(18) + p(15) - p(8) - p(4) . $$
$4565, 3718, 1958, 1255, 385, 176, 22, 5$ değerleriyle bu $5604$ eder. @fig:ptid-recurrence bu sekiz terimi $p(n)$ grafiği üzerinde işaretler.

::: figure fig:ptid-recurrence {fig=d2-ptid-recurrence width=0.95}
$n \le 60$ için $p(n)$ bölüntü sayıları, logaritmik ölçekte. $p(30) = 5604$ için @eq:ptid-euler-recurrence içindeki sekiz terim renklidir: $+$ işaretli terimler dolu, $-$ işaretli terimler boştur. En büyük terimler en küçük beşgen sayılardan gelir.
:::

$p$ değeri büyük olan terimler başta gelir ve ilk iki terimin toplamı şimdiden $p(n)$'yi aşar. İşaretlerin ikili gruplar hâlinde, $+ + - - + + \dots$ biçiminde olması, kısmi toplamların $p(n)$'nin bir üstünde bir altında, her seferinde daha küçük sapmalarla salınmasına yol açar. Bu hiçbir şeyi ispatlamaz ama terimlerin nasıl götürüldüğünü gösterir.

## Bir algoritma

İndirgeme bağıntısı $p(0), p(1), \dots, p(n)$ değerlerini sırayla hesaplar. $p(m)$ değeri, $m$'ye kadar olan genelleştirilmiş beşgen sayılara ihtiyaç duyar. Bunlardan yaklaşık $2\sqrt{2m/3}$ tane vardır, çünkü $k(3k - 1)/2 \le m$ koşulu $k \lesssim \sqrt{2m/3}$ demektir.

::: algorithm alg:ptid-euler-recurrence (Euler'in indirgeme bağıntısıyla bölüntü sayıları)
1. girdi: $n \ge 0$
2. $p_0 \leftarrow 1$
3. $m = 1, 2, \dots, n$ için:
4. | $s \leftarrow 0$
5. | $k(3k - 1)/2 \le m$ olduğu sürece $k = 1, 2, \dots$ için:
6. | | $k(3k - 1)/2$ ve $k(3k + 1)/2$ sayılarından $g \le m$ olan her $g$ için:
7. | | | $k$ tek ise $s \leftarrow s + p_{m-g}$, değilse $s \leftarrow s - p_{m-g}$
8. | $p_m \leftarrow s$
9. $p_0, \dots, p_n$ değerlerini döndürün
:::

Algoritma yaklaşık $\frac{4}{3}\sqrt{2/3} \, n^{3/2}$ toplama ve çıkarma yapar. @alg:partition-numbers yöntemi $n$ tane $1/(1 - q^j)$ çarpanıyla çarpar ve yaklaşık $n^2/2$ toplama yapar, dolayısıyla indirgeme bağıntısı $\sqrt{n}$ mertebesinde bir çarpanla daha hızlıdır. İkisi de büyük tam sayılarla çalışır, çünkü $p(n)$ yaklaşık $1.1 \sqrt{n}$ ondalık basamaklıdır. `examples/D2/partitions` içindeki `Numbers` fonksiyonu algoritmayı `big.Int` tipiyle izler:

```go file=examples/D2/partitions/partitions.go region=recurrence
p[0] = big.NewInt(1)
for m := 1; m <= n; m++ {
    s := new(big.Int)
    for k := 1; Pentagonal(k) <= m; k++ {
        for _, g := range []int{Pentagonal(k), Pentagonal(-k)} {
            if g > m {
                continue
            }
            if k%2 == 1 {
                s.Add(s, p[m-g])
            } else {
                s.Sub(s, p[m-g])
            }
        }
    }
    p[m] = s
}
```

Testler `Numbers` fonksiyonunu, $n \le 1000$ için $1/(1 - q^j)$ serilerinin çarpımıyla, $n \le 30$ için de tek tek listelenmiş bölüntülerin sayısıyla karşılaştırır. Ayrıca şu değerleri kontrol eder:
$$ \begin{gathered} p(100) = 190569292 , \quad p(200) = 3972999029388 , \\ p(1000) = 24061467864032622473692149727991 . \end{gathered} $$
D1, `examples/D1/partitions` içinde $p(n)$ değerini çarpımla hesapladı. O program ile bu program aynı sonucu verir ve önceki kısmın teoremi bunun nedenini açıklar.

## MacMahon'un tablosu

1918'de G. H. Hardy ve S. Ramanujan, $p(n)$ değerini $\exp(\pi\sqrt{2n/3})$ gibi büyüyen terimlerin toplamı olarak veren bir formül buldu [@hardyramanujan1918]. Formülü test etmek için kesin değerlere ihtiyaçları vardı. P. A. MacMahon, tüm $n \le 200$ için $p(n)$ değerini Euler'in indirgeme bağıntısıyla elle hesapladı ve makale onun tablosunu basar. $p(200) = 3\,972\,999\,029\,388$ değeri formülden yaklaşık 0.004 hatayla çıktı, yani formülün ilk sekiz terimi ile indirgeme bağıntısı aynı tam sayıyı verdi. Bir makine aynı tabloyu @alg:ptid-euler-recurrence ile birkaç milisaniyede kontrol eder. Bölüm 11, $p(n)$'nin büyümesine ve Hardy ile Ramanujan'ın formülüne geri döner.

## Bölenlerin toplamı

$\sigma(n)$, $n$'nin pozitif bölenlerinin toplamı olsun; örneğin $\sigma(6) = 1 + 2 + 3 + 6 = 12$. Bu fonksiyon çarpmadan, $p(n)$ ise toplamadan gelir. Ama Euler, $\sigma(n)$'nin $p(n)$'nin indirgeme bağıntısını tek bir değişiklikle sağladığını buldu.

::: theorem thm:ptid-sigma-recurrence (Bölenlerin toplamı için Euler'in indirgeme bağıntısı) {lean="none: needs the logarithmic derivative of the Euler product"}
$m < 0$ için $\sigma(m) = 0$ alın. Her $n \ge 1$ için
$$ \sigma(n) = \sum_{k \ge 1} (-1)^{k+1} \Bigl( \sigma\bigl(n - \tfrac{k(3k-1)}{2}\bigr) + \sigma\bigl(n - \tfrac{k(3k+1)}{2}\bigr) \Bigr) , $$ {#eq:ptid-sigma-recurrence}
burada $\sigma(0)$ terimi $n$ olarak okunur.
:::

::: proof
$N \ge n$ seçin ve $P(q) = (q; q)_N$ olsun; bu bir polinomdur. Türevin çarpım kuralıyla
$$ q P'(q) = P(q) \sum_{j=1}^{N} \frac{-j q^j}{1 - q^j} = -P(q) \sum_{j=1}^{N} \sum_{i \ge 1} j q^{ij} . $$
Çift toplamda $q^m$'nin katsayısı, $m$'nin $j \le N$ olan bölenlerinin toplamıdır ve bu $m \le N$ için $\sigma(m)$'dir. $P(q) = \sum_i e_i q^i$ yazın. $j > N$ olan çarpanlar $q^N$'ye kadar olan katsayıları etkilemez, bu yüzden @eq:ptid-pentagonal gereğince $i = k(3k - 1)/2 \le N$ olduğunda $e_i = (-1)^k$, $i \le N$ olan diğer $i$ değerleri için $e_i = 0$ olur. $q^n$ katsayısı şunu verir:
$$ n e_n = -\sum_{i=0}^{n-1} e_i \, \sigma(n - i) , \qquad \text{yani} \qquad \sigma(n) = -\sum_{i=1}^{n-1} e_i \, \sigma(n - i) - n e_n , $$
çünkü $e_0 = 1$. $-n e_n$ terimi yalnızca $n = k(3k \mp 1)/2$ olduğunda sıfırdan farklıdır ve o zaman $(-1)^{k+1} n$ olur. Bu, $n$ olarak okunan $\sigma(0)$ terimidir ve işareti @eq:ptid-sigma-recurrence içindeki gibidir.
:::

$n = 12$ için indirgeme bağıntısı şunu verir:
$$ \sigma(12) = \sigma(11) + \sigma(10) - \sigma(7) - \sigma(5) + 12 = 12 + 18 - 8 - 6 + 12 = 28 , $$
Gerçekten de $1 + 2 + 3 + 4 + 6 + 12 = 28$'dir. Euler bu sonuca sayıların son derece olağanüstü bir yasası dedi. İspat bunun neden geçerli olduğunu gösterir: $\sigma(n)$, $(q; q)_\infty$ çarpımının logaritmik türevi yoluyla işin içine girer ve beşgen sayı teoremi bu çarpımı seyrek yapar. T1, $\sigma(n)$ fonksiyonunu sayı teorisinin araçlarıyla inceler.

::: check chk:ptid-recurrence
1. D1 Bölüm 7'deki $p(0), \dots, p(12)$ değerlerinden $p(13)$ değerini hesaplayın.
2. $n = 100$ için @eq:ptid-euler-recurrence kaç terimden oluşur?
3. $\sigma(13)$ değerini @eq:ptid-sigma-recurrence ile hesaplayın.
:::
