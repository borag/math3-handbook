---
title: p-adik uzaklık
source: content/N3-real-analysis/01-metric-spaces/05-ms-p-adic.md
source_hash: "525c8818"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğru üzerinde iki tam sayı, farkları küçük olduğunda yakındır. Sayı teorisinde sıkça başka bir kavram kullanılır: iki tam sayı, farkları sabit bir $p$ asalının yüksek bir kuvvetine bölündüğünde yakındır. 10 tabanında 1984 ve 3984 sayıları son üç basamağında aynıdır, çünkü $10^3$ farklarını böler. 10'un yerine bir asal alınınca bu fikir, rasyonel sayılar üzerinde daha önceki hiçbirine benzemeyen bir metrik verir.

## p-adik değerleme ve mutlak değer

Bir $p$ asalı seçin (@def:prime). Aritmetiğin temel teoremine (@thm:fundamental-theorem-arithmetic) göre sıfırdan farklı her $n$ tam sayısı, $k \ge 0$ bir tam sayı ve $m$, $p$'ye bölünmeyen bir tam sayı olmak üzere $n = p^k m$ biçiminde yazılır. $v_p(n) = k$ yazarız; bu, $p$'nin $n$ içindeki üssüdür. Sıfırdan farklı bir $x = a/b$ rasyonel sayısı için ($a$ ve $b$ tam sayı) şunu tanımlarız:
$$ v_p(x) = v_p(a) - v_p(b) . $$
Bu, $a$ ve $b$ seçimine bağlı değildir. $a/b = c/d$ ise $ad = bc$ olur, dolayısıyla çarpanlara ayırmanın tekliği gereğince $v_p(a) + v_p(d) = v_p(b) + v_p(c)$ olur ve bu da $v_p(a) - v_p(b) = v_p(c) - v_p(d)$ demektir. $v_p(x)$ tam sayısı, $x$'in [p-adik değerleme]{.idx}sidir: $p$'nin $x$ içindeki üssüdür ve $p$ paydayı bölüyorsa negatiftir.

::: definition def:ms-p-adic (p-adik mutlak değer)
Bir $x$ rasyonel sayısının **p-adik mutlak değer**i (p-adic absolute value) şudur:
$$ |x|_p = p^{-v_p(x)} \quad \text{eğer } x \ne 0 , \qquad |0|_p = 0 . $$
İki $x$ ve $y$ rasyonel sayısı arasındaki **p-adik uzaklık** (p-adic distance) $|x - y|_p$ sayısıdır.
:::

::: lean def:ms-p-adic
:::

Yani bir rasyonel sayının payı $p$'nin yüksek bir kuvvetine bölünüyorsa, o sayı $p$-adik olarak küçüktür. $p, p^2, p^3, \dots$ kuvvetleri için $|p^n|_p = p^{-n}$ olur ve bu 0'a yakınsar; $1/p^n$ kesrinin mutlak değeri ise büyük bir sayı olan $p^n$'dir.

::: example ex:ms-p-adic-values (Bazı p-adik mutlak değerler)
1. $12 = 2^2 \cdot 3$ olduğundan $|12|_2 = \tfrac14$, $|12|_3 = \tfrac13$ ve $p \ge 5$ olan her asal için $|12|_p = 1$ olur.
2. $-\tfrac{63}{550} = -\tfrac{3^2 \cdot 7}{2 \cdot 5^2 \cdot 11}$ olduğundan bu sayının 3-adik mutlak değeri $\tfrac19$, 5-adik mutlak değeri $25$, 2-adik mutlak değeri $2$'dir.
3. 1984 ile 3984'ün 2-adik uzaklığı $|{-2000}|_2 = 2^{-4}$'tür, çünkü $2000 = 2^4 \cdot 5^3$. 5-adik uzaklıkları $5^{-3}$, 3-adik uzaklıkları 1'dir.
:::

$p$-adik mutlak değer, olağan mutlak değerin kurallarını paylaşır ve daha güçlü bir üçgen eşitsizliği sağlar.

::: proposition prop:ms-p-adic-rules (p-adik mutlak değerin kuralları)
Her $x$ ve $y$ rasyonel sayısı için:

1. $|x|_p \ge 0$ ve $|x|_p = 0$ yalnızca $x = 0$ için geçerlidir;
2. $|xy|_p = |x|_p \, |y|_p$;
3. $|x + y|_p \le \max(|x|_p, |y|_p)$ ve $|x|_p \ne |y|_p$ ise eşitlik geçerlidir.
:::

::: proof
Madde 1 tanımdan gelir. Madde 2 için $x$ ve $y$ sıfırdan farklı olsun. Kesirleri çarpmak $v_p(xy) = v_p(x) + v_p(y)$ olduğunu gösterir, buradan $p^{-v_p(xy)} = p^{-v_p(x)} p^{-v_p(y)}$ olur.

Madde 3 için $x$, $y$ ya da $x + y$'nin 0 olduğu durum kolaydır, o hâlde üçü de sıfırdan farklı olsun. $x = p^k a/b$ ve $y = p^l c/d$ yazalım; burada $a$, $b$, $c$ ve $d$, $p$'ye bölünmeyen tam sayılardır; $k \le l$ olsun. O zaman
$$ x + y = p^k \, \frac{ad + p^{l-k} bc}{bd} . $$
$ad + p^{l-k} bc$ payı bir tam sayıdır ve $p$, $bd$'yi bölmez, bu yüzden $v_p(x + y) \ge k = \min(v_p(x), v_p(y))$ olur. Eşitsizlik budur. $k < l$ ise $p$, $p^{l-k} bc$'yi böler ama $ad$'yi bölmez, dolayısıyla payı bölmez ve $v_p(x + y) = k$ olur. Eşitlik durumu budur.
:::

::: lean prop:ms-p-adic-rules
:::

Madde 3'te $x$ ve $y$ yerine $x - y$ ve $y - z$ alınırsa şu bulunur:
$$ |x - z|_p \le \max\big(|x - y|_p, |y - z|_p\big) \le |x - y|_p + |y - z|_p . $$
Demek ki $p$-adik uzaklık $\mathbb{Q}$ üzerinde bir metriktir ve üçgen eşitsizliği, maksimumlu daha güçlü biçimiyle geçerlidir.

::: example ex:ms-2-adic-series ($-1$'e yakınsayan bir seri)
$1 + 2 + 4 + 8 + \cdots$ serisinin kısmi toplamları $s_n = 1 + 2 + \dots + 2^{n-1} = 2^n - 1$'dir. Doğru üzerinde bunlar sınırsız büyür. 2-adik uzaklıkta ise şu olur:
$$ |s_n - (-1)|_2 = |2^n|_2 = 2^{-n} \to 0 . $$
Yani kısmi toplamlar 2-adik uzaklıkta $-1$'e istediğimiz kadar yaklaşır. Geometrik serinin $1 + r + r^2 + \dots = 1/(1 - r)$ formülü $r = 2$ için $-1$ verir ve bu metrikte formül geçerlidir. Hangi dizilerin yakınsadığı metriğe bağlıdır; burada bu bağlılık uç bir biçimde ortaya çıkar.
:::

## Ultrametrik uzaylar

::: definition def:ms-ultrametric (Ultrametrik)
Bir $X$ kümesi üzerindeki bir $d$ metriği **ultrametrik eşitsizlik** (ultrametric inequality) denen aşağıdaki eşitsizliği sağlıyorsa, $d$'ye bir **ultrametrik** (ultrametric) denir:
$$ d(x, z) \le \max\big( d(x, y), d(y, z) \big) \qquad \text{şu değerlerin her biri için: } x, y, z \in X . $$
Metriği bir ultrametrik olan metrik uzaya **ultrametrik uzay** (ultrametric space) denir.
:::

::: lean def:ms-ultrametric
:::

İki negatif olmayan sayının maksimumu toplamlarından büyük olamayacağı için ultrametrik eşitsizlik üçgen eşitsizliğini gerektirir. $\mathbb{Q}$ üzerindeki $p$-adik uzaklık bir ultrametriktir, ayrık metrik de öyledir: $x \ne z$ ise $y$, $x$'ten ya da $z$'den farklıdır ve sağdaki maksimum 1 olur. $\mathbb{R}$ üzerindeki olağan uzaklık ultrametrik değildir, çünkü $d(0, 2) = 2 > \max(d(0, 1), d(1, 2)) = 1$.

Ultrametrik bir uzayın geometrisi, düzleme alışmış göze tuhaf gelir. Bu uzayda her üçgen ikizkenardır ve eşit iki kenar üçüncüden kısa değildir. Gerçekten, $x$, $y$, $z$ üç nokta olsun ve $d(x, y) \ne d(y, z)$ olsun, diyelim $d(x, y) < d(y, z)$. Ultrametrik eşitsizlik $d(x, z) \le d(y, z)$ verir. Ayrıca $d(y, z) \le \max(d(y, x), d(x, z))$ verir ve maksimum, $d(y, z)$'den küçük olan $d(x, y)$ olamaz. Böylece $d(y, z) \le d(x, z)$ olur ve $d(x, z) = d(y, z)$ çıkar. Üç kenardan ikisi her zaman eşittir, üçüncüsü ise daha uzun değildir.

Ultrametrik bir uzayın yuvarları daha da tuhaftır. Bir metrik uzayın bir $a$ noktası ve $r > 0$ için, @sec:ms-balls kısmında $B(a, r) = \{x \in X : d(a, x) < r\}$ kümesine $a$ merkezli, $r$ yarıçaplı açık yuvar, $d(a, x) \le r$ koşulunu sağlayan noktaların $\overline{B}(a, r)$ kümesine de $a$ merkezli, $r$ yarıçaplı kapalı yuvar denir.

::: theorem thm:ms-ultrametric-balls (Ultrametrik uzayda yuvarlar)
$(X, d)$ ultrametrik bir uzay olsun.

1. Bir yuvarın her noktası onun merkezidir: $b \in B(a, r)$ ise $B(b, r) = B(a, r)$ olur. Aynısı kapalı yuvarlar için de geçerlidir.
2. İki açık yuvar ya ayrıktır ya da biri öbürünü içerir. Aynısı iki kapalı yuvar için de geçerlidir.
:::

::: proof
Madde 1 için $b \in B(a, r)$ ve $x \in B(a, r)$ olsun. O zaman $d(b, x) \le \max(d(b, a), d(a, x)) < r$ olur, yani $x \in B(b, r)$. Bu, $B(a, r) \subseteq B(b, r)$ olduğunu gösterir. Simetriden $a \in B(b, r)$ olduğu için, $a$ ile $b$'nin yerleri değiştirilerek aynı akıl yürütme öbür kapsamayı verir. Kapalı yuvarlar için $<$ yerine $\le$ yazın.

Madde 2 için $B(a, r)$ ve $B(b, s)$ yuvarlarının bir ortak noktası $c$ olsun ve $r \le s$ olsun. Madde 1'den $B(a, r) = B(c, r)$ ve $B(b, s) = B(c, s)$ olur. $r \le s$ olduğundan $B(c, r) \subseteq B(c, s)$ olur. Böylece $B(a, r) \subseteq B(b, s)$ bulunur. Kapalı yuvarlar için ispat aynıdır.
:::

::: lean thm:ms-ultrametric-balls
:::

2-adik uzaklıklı tam sayılarda, $a$ merkezli $2^{-k}$ yarıçaplı kapalı yuvar, $x - a$ farkını $2^k$'nin böldüğü $x$ tam sayılarının kümesidir, yani $a + 2^k\mathbb{Z}$ sınıfıdır. Böyle her yuvar, $a$ merkezli ve $a + 2^k$ merkezli, yarıçapı yarı yarıya küçük iki yuvara ayrılır. Yuvarlar @fig:ms-p-adic-tree içindeki gibi bir ikili ağaç oluşturur; iki yuvar, ağaçta biri öbürünün altındaysa iç içedir, değilse ayrıktır.

::: figure fig:ms-p-adic-tree {fig=n3-ms-p-adic-tree width=0.95}
$\mathbb{Z}$ içindeki kapalı 2-adik yuvarlar, bir ikili ağaç olarak. Kök $\mathbb{Z}$'dir, yani her tam sayı merkezli 1 yarıçaplı yuvardır. $2^{-k}$ yarıçaplı $a + 2^k\mathbb{Z}$ yuvarı, $2^{-k-1}$ yarıçaplı $a + 2^{k+1}\mathbb{Z}$ ve $a + 2^k + 2^{k+1}\mathbb{Z}$ yuvarlarına ayrılır. @thm:ms-ultrametric-balls gereğince iki yuvar ya iç içedir ya da ayrıktır.
:::

## p-adik mutlak değerleri hesaplamak

$x = a/b$ için $|x|_p$'yi hesaplamak üzere, kalan 0 olduğu sürece $a$'yı $p$'ye bölün, sonra aynısını $b$ için yapın.

::: algorithm alg:ms-p-adic-valuation (Bir rasyonel sayının p-adik değerlemesi)
1. girdi: bir $p$ asalı ve en sade biçimde, $b > 0$ olmak üzere $a/b$ olarak yazılmış, sıfırdan farklı bir $x$ rasyonel sayısı
2. $k = 0$ ve $m = |a|$ olsun; $p$, $m$'yi böldüğü sürece $m = m/p$ ve $k = k + 1$ olsun
3. $l = 0$ ve $m = b$ olsun; $p$, $m$'yi böldüğü sürece $m = m/p$ ve $l = l + 1$ olsun
4. $v_p(x) = k - l$ ve $|x|_p = p^{l - k}$ değerlerini döndürün
:::

En sade biçimde $p$, $a$ ile $b$'den en çok birini böler, bu yüzden iki döngüden biri hemen durur. Go paketi, sonucun kesin olması için `math/big` paketinin her büyüklükteki tam sayılarını ve kesirlerini kullanır. `count` fonksiyonu 2. ve 3. adımları yapar:

```go file=examples/N3/padic/padic.go region=count
k := 0
q, r := new(big.Int), new(big.Int)
m := new(big.Int).Set(n)
for {
    q.QuoRem(m, p, r)
    if r.Sign() != 0 {
        return k
    }
    m.Set(q) // p divides m: divide it out
    k++
}
```

Testler, @ex:ms-p-adic-values örneğindeki değerleri ve $n \le 40$ için @ex:ms-2-adic-series örneğindeki uzaklıkları hesaplar. Ayrıca ultrametrik eşitsizliği, eşitlik durumuyla birlikte, binlerce rastgele kesir üzerinde kontrol eder.

::: check chk:ms-p-adic
1. $|360|_2$, $|360|_3$, $|360|_5$ ve $|360|_7$ değerlerini hesaplayın.
2. $|\tfrac12 - 5|_3$ ve $|\tfrac12 - \tfrac{1}{11}|_3$ 3-adik uzaklıklarını hesaplayın.
3. $\mathbb{Z}$ üzerindeki 3-adik uzaklıkta, 4 merkezli $\tfrac19$ yarıçaplı kapalı yuvarın içinde kalan, $-10$ ile $10$ arasındaki tam sayıları sıralayın.
:::
