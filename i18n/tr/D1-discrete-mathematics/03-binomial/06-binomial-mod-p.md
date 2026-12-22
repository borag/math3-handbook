---
title: Bir asala göre binom katsayıları
source: content/D1-discrete-mathematics/03-binomial/06-binomial-mod-p.md
source_hash: "f33e279d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pascal üçgeninde tek sayı olan elemanları koyu, çift sayı olan elemanları açık renge boyayın. Sonuç, @fig:sierpinski-pascal içindeki resim, üçgenlerin içinde üçgenlerden oluşan bir örüntüdür. 0 ile 3 arasındaki satırlar küçük bir üçgen oluşturur, 0 ile 7 arasındaki satırlar boş bir ortanın çevresinde bu üçgenin üç kopyasını içerir, 0 ile 15 arasındaki satırlar bunun üç kopyasını içerir ve bu böyle sürer. Bu kısım örüntüyü açıklar ve her elemanı herhangi bir asal modülünde veren E. Lucas kuralını ifade eder.

::: figure fig:sierpinski-pascal {fig=d1-sierpinski-pascal width=0.8}
Pascal üçgeninin 0 ile 63 arasındaki satırları, 2 modülünde. Tek sayı olan bir eleman koyu bir hücredir, çift sayı olan eleman boş bırakılır. $2^j$ ile $2^{j+1} - 1$ arasındaki satırlar, 0 ile $2^j - 1$ arasındaki satırların her yanda bir tane olmak üzere iki kopyasını içerir; aralarında çift elemanlar vardır. 63. satırın bütün elemanları tek sayıdır, 64. satır ise yalnızca iki ucunda tek sayı olurdu.
:::

## Bir asalın satırı

F1 Bölüm 9'daki, bir $p$ asalı modülünde denklikleri kullanıyoruz. Tam sayı katsayılı iki polinomun $x^k$ katsayıları her $k$ için $p$ modülünde denkse bu polinomlar $p$ modülünde denktir; bu, $f(x) \equiv g(x) \pmod{p}$ ile yazılır. Toplamlar ve çarpımlar bu bağıntıyı korur, çünkü $f g$ polinomunun her katsayısı, $f$ ile $g$ katsayılarının çarpımlarının bir toplamıdır.

::: proposition prop:bin-prime-row (Bir asalın satırı)
$p$ bir asal olsun. O zaman $0 < k < p$ için $p$, $\binom{p}{k}$ sayısını böler ve dolayısıyla
$$ (1 + x)^p \equiv 1 + x^p \pmod{p} . $$
Daha genel olarak her $j \ge 0$ için $(1 + x)^{p^j} \equiv 1 + x^{p^j} \pmod{p}$ olur.
:::

::: proof
$0 < k < p$ olsun. @eq:bin-factorial-formula gereğince $\binom{p}{k}\,k!\,(p-k)! = p!$ olur ve $p$, $p!$ sayısını böler. $k!$ ve $(p-k)!$ içindeki bütün çarpanlar $p$'den küçüktür, bu yüzden Öklid lemması gereğince $p$ bunların hiçbirini bölmez ve dolayısıyla $p$, $k!\,(p-k)!$ sayısını bölmez. Yine Öklid lemması gereğince $p$, $\binom{p}{k}$ sayısını böler. Şimdi @prop:bin-expansion, $(1 + x)^p \equiv 1 + x^p$ sonucunu verir, çünkü ortadaki bütün katsayılar $p$ modülünde $0$'dır.

Genel durum için $j$ üzerinden tümevarım kullanın; $j = 0$ durumu $1 + x \equiv 1 + x$ olur. $(1 + x)^{p^j} \equiv 1 + x^{p^j}$ ise iki tarafın $p$. kuvvetini almak denkliği korur ve yukarıda ispatlanan $j = 1$ durumu, $x$ yerine $x^{p^j}$ konarak şunu verir:
$$ (1 + x)^{p^{j+1}} = \bigl((1 + x)^{p^j}\bigr)^p \equiv \bigl(1 + x^{p^j}\bigr)^p \equiv 1 + x^{p^{j+1}} \pmod{p} . $$
:::

::: lean prop:bin-prime-row
:::

7\. satır $1, 7, 21, 35, 35, 21, 7, 1$ olur ve bütün iç elemanları 7'nin katıdır. $n$ asal değilse $n$. satır böyle davranmak zorunda değildir: 4. satırda 4'ün bölmediği 6 elemanı vardır.

## 2 modülünde üçgen

::: proposition prop:pascal-mod-2 (2 modülünde Pascal üçgeni)
$j \ge 0$ olsun.

1. $0 < k < 2^j$ olan $\binom{2^j}{k}$ elemanları çifttir.
2. $0 \le k \le 2^j - 1$ olan bütün $\binom{2^j - 1}{k}$ elemanları tek sayıdır.
3. $0 \le r < 2^j$ ve bütün $k$ için $\binom{2^j + r}{k} \equiv \binom{r}{k} + \binom{r}{k - 2^j} \pmod{2}$ olur.
:::

::: proof
Madde 1, $p = 2$ ile @prop:bin-prime-row önermesidir: $(1 + x)^{2^j}$ polinomu $1 + x^{2^j}$ polinomuna denktir, bu yüzden ortadaki katsayıları çifttir.

Madde 2 için Pascal kuralı $\binom{2^j}{k} = \binom{2^j - 1}{k - 1} + \binom{2^j - 1}{k}$ eşitliğini verir. $0 < k < 2^j$ için sol taraf madde 1 gereğince çifttir, bu yüzden $\binom{2^j - 1}{k-1}$ ve $\binom{2^j - 1}{k}$ elemanlarının ikisi de tektir ya da ikisi de çifttir. Dolayısıyla $2^j - 1$. satırın bütün elemanlarının paritesi, 1 olan ilk elemanınkiyle aynıdır.

Madde 3 için $(1 + x)^{2^j + r} = (1 + x)^{2^j}(1 + x)^r$ yazın. Madde 1 gereğince bu, 2 modülünde şuna denktir:
$$ (1 + x^{2^j})(1 + x)^r = \sum_k \binom{r}{k} x^k + \sum_k \binom{r}{k} x^{k + 2^j} . $$
Sağ tarafta $x^k$'nin katsayısı $\binom{r}{k} + \binom{r}{k - 2^j}$, sol tarafta ise $\binom{2^j + r}{k}$ olur.
:::

::: lean prop:pascal-mod-2
:::

Madde 3, @fig:sierpinski-pascal içindeki resmin örüntüsüdür. $r < 2^j$ olduğundan $\binom{r}{k}$ terimi $k > r$ için 0'dır ve $\binom{r}{k - 2^j}$ terimi $k < 2^j$ için 0'dır. Böylece $2^j + r$. satırın sol ucunda $r$. satır, sağ ucunda $r$. satırın bir kopyası, aralarında da çift elemanlar vardır. Yani $2^j$ ile $2^{j+1} - 1$ arasındaki satırlar, en üstteki $2^j$ satırı, çift elemanlardan oluşan bir üçgenin iki yanında, yan yana iki kez tekrarlar.

::: corollary cor:bin-odd-entries (Bir satırın tek sayı olan elemanları)
$s(n)$, $n$ sayısının ikili yazılışındaki 1 basamaklarının sayısı olsun. Pascal üçgeninin $n$. satırında tek sayı olan tam olarak $2^{s(n)}$ eleman vardır.
:::

::: proof
$n$ üzerinden güçlü tümevarımla. 0. satırın tek bir elemanı vardır, 1, ve $s(0) = 0$ olur. $n \ge 1$ için $2^j$, $2^j \le n$ olan en büyük 2 kuvveti olsun ve $0 \le r < 2^j$ ile $n = 2^j + r$ yazın. $n$ sayısının ikili yazılışı, bir 1 basamağını $r$ sayısının ikili yazılışının izlemesidir, bu yüzden $s(n) = s(r) + 1$ olur. @prop:pascal-mod-2 içindeki madde 3 ve ondan sonraki açıklama gereğince, $n$. satırın tek sayı olan elemanları, $r$. satırın tek sayı olan elemanları ile bunların $2^j$ kadar kaydırılmış kopyalarıdır ve bu iki küme kesişmez. Böylece $n$. satırdaki tek sayı olan elemanların sayısı $r$. satırdakilerin iki katıdır, yani $2 \cdot 2^{s(r)} = 2^{s(n)}$ olur.
:::

::: lean cor:bin-odd-entries
:::

Örneğin ikili yazılışta $10 = 1010$ olur, bu yüzden 10. satırda tek sayı olan $2^2 = 4$ eleman vardır: $\binom{10}{0} = 1$, $\binom{10}{2} = 45$, $\binom{10}{8} = 45$ ve $\binom{10}{10} = 1$.

## Lucas teoremi

Aynı fikir her asal için işe yarar ve her elemanı $p$ modülünde, $n$ ile $k$ sayılarının $p$ tabanındaki basamaklarından verir.

::: theorem thm:lucas (Lucas teoremi)
$p$ bir asal olsun ve $n$ ile $k$ sayılarını $p$ tabanında yazın:
$$ n = n_0 + n_1 p + \dots + n_r p^r , \qquad k = k_0 + k_1 p + \dots + k_r p^r , $$
burada bütün $n_i, k_i$ basamakları $\{0, 1, \dots, p - 1\}$ kümesindedir. O zaman
$$ \binom{n}{k} \equiv \binom{n_0}{k_0} \binom{n_1}{k_1} \cdots \binom{n_r}{k_r} \pmod{p} . $$
:::

::: lean thm:lucas
:::

Teoremi @exr:bin-lucas alıştırmasında, @prop:pascal-mod-2 içindeki madde 3'ü ispatladığımız gibi, @prop:bin-prime-row önermesinden ispatlıyoruz. $k_i > n_i$ olduğunda $\binom{n_i}{k_i}$ çarpanı 0'dır. Yani $p$, ancak ve ancak $k$ sayısının bir basamağı $n$ sayısının aynı konumdaki basamağından büyükse $\binom{n}{k}$ sayısını böler. $p = 2$ için basamaklar 0 ve 1'dir ve $k_i = 1$ ile $n_i = 0$ olmadıkça her çarpan 1'dir. Dolayısıyla $\binom{n}{k}$, ancak ve ancak $k$ sayısının 1'leri $n$ sayısının 1 bulunan basamaklarında duruyorsa tek sayıdır ve böyle $2^{s(n)}$ tane $k$ vardır; bu, yine @cor:bin-odd-entries sonucudur.

::: example ex:bin-lucas (3 ve 5 modülünde iki eleman)
3 tabanında $10 = 101_3$ ve $4 = 011_3$ olur. 4'ün ortadaki basamağı 1, 10'unki 0'dır, bu yüzden 3, $\binom{10}{4}$ sayısını böler; gerçekten de $\binom{10}{4} = 210 = 3 \cdot 70$ olur. 5 tabanında $47 = 142_5$ ve $12 = 022_5$ olur, bu yüzden
$$ \binom{47}{12} \equiv \binom{1}{0}\binom{4}{2}\binom{2}{2} = 6 \equiv 1 \pmod{5} , $$
ve $\binom{47}{12} = 52\,251\,400\,851$ sayısını hesaplamaya gerek kalmaz.
:::

Bir program teoremi basamak basamak uygular. $a, b < p$ için küçük $\binom{a}{b}$ katsayılarına $p$ modülünde ihtiyaç duyar ve bunları $p$ modülündeki üçgenin ilk $p$ satırından alır:

```go file=examples/D1/binomial/binomial.go region=lucas
small := PascalMod(p-1, p) // C(a, b) mod p for digits a, b < p
r := 1
for n > 0 || k > 0 {
    a, b := n%p, k%p
    if b > a {
        return 0 // a digit of k exceeds the digit of n
    }
    r = r * small[a][b] % p
    n, k = n/p, k/p
}
return r
```

Döngü, $n$ sayısının $p$ tabanındaki her basamağı için bir kez çalışır, bu yüzden yaklaşık $\log_p n$ adım atar; üçgen ise $n$. satıra ulaşmak için yaklaşık $n^2/2$ toplama ister. Testler, $p = 2, 3, 5, 7$ ve 80'e kadar bütün satırlar için ikisini karşılaştırır ve 255'e kadar bütün satırlar için @cor:bin-odd-entries sonucunu kontrol eder. Paket ayrıca $p$ modülündeki üçgeni metin olarak çizer; bu, @exr:bin-pascal-image alıştırmasının programıdır.

::: check chk:bin-mod-p
1. $\binom{100}{37}$ tek midir, çift midir? ($100 = 1100100$ ve $37 = 100101$ ikili yazılışlardır.)
2. 31\. satırda tek sayı olan kaç eleman vardır? 32. satırda?
3. Lucas teoremini kullanarak $\binom{14}{5}$ sayısını 3 modülünde bulun.
:::
