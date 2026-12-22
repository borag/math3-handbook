---
title: Geometrik seri ve akrabaları
source: content/D1-discrete-mathematics/07-generating-functions/02-series-inverses.md
source_hash: "94a32487"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümdeki üreteç fonksiyonların çoğu $\frac{1}{1 - 2x}$ ya da $\frac{x}{1 - x - x^2}$ gibi kesirlerdir. Bu kısım, formal kuvvet serilerinin bir kesrinin ne anlama geldiğini söyler ve en basit kesirlerin serilerini verir. Hepsi tek bir özdeşlikten gelir.

## Geometrik seri

::: theorem thm:geometric-series-formal (Formal geometrik seri)
Her $c$ sayısı için şu eşitlik geçerlidir:
$$ (1 - cx) \sum_{n \ge 0} c^n x^n = 1 . $$
Özel olarak $(1 - x)(1 + x + x^2 + \dots) = 1$.
:::

::: proof
@eq:gf-convolution içinde $a_0 = 1$, $a_1 = -c$ ve $k \ge 2$ için $a_k = 0$ alınırsa, çarpımda $x^n$ teriminin katsayısı $n \ge 1$ için $c^n - c \cdot c^{n-1} = 0$, $n = 0$ için $1$ olur.
:::

::: lean thm:geometric-series-formal
:::

Sonlu toplamlarla bu, okuldan bilinen $(1 - c)(1 + c + \dots + c^{n-1}) = 1 - c^n$ formülüdür. Formal dünyada $c^n x^n$ terimi $x$'in gittikçe daha yüksek kuvvetlerine kayar ve sabitlenmiş hiçbir katsayıda görünmez. Bu yüzden sağ taraf tam olarak 1'dir.

## Tersler

$A(x) B(x) = 1$ olan bir $B(x)$ serisi, $A(x)$'in bir tersidir. @thm:geometric-series-formal gereğince $\sum c^n x^n$, $1 - cx$'in bir tersidir. $x$ serisinin tersi yoktur, çünkü her $B(x)$ için $x B(x)$'in sabit terimi 0'dır.

::: proposition prop:gf-inverse (Hangi serilerin tersi vardır)
$A(x) = \sum a_n x^n$ formal kuvvet serisinin ancak ve ancak $a_0 \ne 0$ ise tersi vardır. Bu durumda ters tektir. Katsayıları $b_0 = 1/a_0$ ve $n \ge 1$ için şöyledir:
$$ b_n = -\frac{1}{a_0} \sum_{k=1}^{n} a_k b_{n-k} . $$ {#eq:gf-inverse}
:::

::: proof
$A(x) B(x)$'in sabit terimi $a_0 b_0$'dır. Bu yüzden bir ters için $a_0 b_0 = 1$ gerekir ve $a_0 \ne 0$ olmalıdır. Şimdi $a_0 \ne 0$ olsun. $A(x) B(x) = 1$ denklemi $a_0 b_0 = 1$ ve $n \ge 1$ için $\sum_{k=0}^{n} a_k b_{n-k} = 0$ demektir. İkinci denklem $a_0 b_n = -\sum_{k=1}^n a_k b_{n-k}$ biçimindedir. Böylece denklemler $b_0, b_1, b_2, \dots$ sayılarını @eq:gf-inverse içindeki gibi birbiri ardına belirler ve bu sayılardan oluşan seri bir terstir. $B$ ve $B^*$ iki ters ise @prop:convolution-product gereğince $B = B (A B^*) = (B A) B^* = B^*$ olur.
:::

::: lean prop:gf-inverse
:::

Tersi $\frac{1}{A(x)}$ diye yazarız ve $B(x) \cdot \frac{1}{A(x)}$ için $\frac{B(x)}{A(x)}$ yazarız. Bu gösterimle, her paydanın sabit terimi sıfırdan farklı olduğu sürece formal kuvvet serilerinin kesirleri sayıların kesirlerinin kurallarına uyar. Örneğin $\frac{1}{A(x) B(x)} = \frac{1}{A(x)} \cdot \frac{1}{B(x)}$ olur, çünkü sağ tarafın $A(x) B(x)$ ile çarpımı 1'dir. Geometrik seri artık şöyle yazılır:
$$ \frac{1}{1 - cx} = \sum_{n \ge 0} c^n x^n . $$ {#eq:gf-geometric}

## İki yerine koyma

$A(x) = \sum a_n x^n$ olsun. Bir $c$ sayısı için $A(cx) = \sum a_n c^n x^n$ serisi, $x^n$'nin katsayısını $c^n$ ile çarpar. Bir $m \ge 1$ tam sayısı için $A(x^m) = \sum a_n x^{mn}$ serisi, $x^n$'nin katsayısını $x^{mn}$'ye taşır ve arada sıfırlar bırakır. İki yerine koyma da toplamlara ve çarpımlara uyar: $x \mapsto cx$ için $A(cx) B(cx)$ içinde $x^n$'nin katsayısı $\sum_k a_k c^k b_{n-k} c^{n-k} = c^n \sum_k a_k b_{n-k}$ olur. $x \mapsto x^m$ için ise terimlerin çarpımlarında üsler uyumlu kalır. Bu yüzden terslere de uyarlar. $\frac{1}{1 - x} = \sum x^n$ özdeşliğinden şunları elde ederiz:
$$ \frac{1}{1 + x} = \sum_{n \ge 0} (-1)^n x^n , \qquad \frac{1}{1 - x^m} = \sum_{n \ge 0} x^{mn} = 1 + x^m + x^{2m} + \dots . $$

::: pitfall pit:gf-substitute
Her yerine koyma anlamlı olmaz. $\sum_{n \ge 0} (1 + x)^n$ ifadesi bir formal kuvvet serisi değildir: sabit terimi $1 + 1 + 1 + \dots$ olurdu, yani sonsuz sayıda terimin toplamı. $\sum a_n x^n$ içinde $x$ yerine bir $B(x)$ serisi ancak $B$'nin sabit terimi 0 ise konabilir. O zaman $B(x)^n$ içinde $x^n$'den küçük kuvvet yoktur ve $\sum a_n B(x)^n$ serisinin her katsayısı sonlu bir toplamdır.
:::

## Geometrik serinin kuvvetleri

$k$ geometrik serinin çarpımı, toplamı verilen $e_1, \dots, e_k \ge 0$ sayılarını seçme yollarını sayar.

::: proposition prop:gf-negative-powers ($1/(1 - x)$ ifadesinin kuvvetleri)
Her $k \ge 1$ tam sayısı ve her $c$ sayısı için şu eşitlik geçerlidir:
$$ \frac{1}{(1 - cx)^k} = \sum_{n \ge 0} \binom{n + k - 1}{k - 1} c^n x^n . $$ {#eq:gf-negative-powers}
:::

::: proof
Önce $c = 1$ alın. @prop:convolution-product gereğince $\sum_{e \ge 0} x^e$ serisinin $k$ kopyasının çarpımında $x^n$'nin katsayısı, $e_1 + \dots + e_k = n$ olan $e_i \ge 0$ tam sayılarından oluşan $(e_1, \dots, e_k)$ demetlerinin sayısıdır. Yıldızlar ve çubuklar (@thm:stars-and-bars) ile bu sayı $\binom{n + k - 1}{k - 1}$ olur. Genel bir $c$ için $x$ yerine $cx$ koyun.
:::

::: lean prop:gf-negative-powers
:::

$k = 2$ için formül $\frac{1}{(1 - x)^2} = \sum (n + 1) x^n$ olur. Türev de aynı sonucu verir: @prop:gf-derivative gereğince $(1 - x) \cdot \frac{1}{1 - x} = 1$ eşitliğinin türevi $-\frac{1}{1 - x} + (1 - x) \bigl( \frac{1}{1 - x} \bigr)' = 0$ olur. Buradan $\bigl( \frac{1}{1 - x} \bigr)' = \frac{1}{(1 - x)^2}$ çıkar ve $\sum x^n$ serisinin türevi $\sum (n + 1) x^n$ olur.

## Bir seri tablosu

Geometrik seri, yerine koymalar, $x^m$ ile kaydırma ve türev birçok kesrin serisini verir. Bazıları tekrar tekrar karşımıza çıkar.

| Dizi $a_n$ | Üreteç fonksiyon $\sum a_n x^n$ |
| --- | --- |
| $1$ | $\frac{1}{1 - x}$ |
| $c^n$ | $\frac{1}{1 - cx}$ |
| $m$, $n$'yi bölüyorsa $1$, değilse $0$ | $\frac{1}{1 - x^m}$ |
| $n + 1$ | $\frac{1}{(1 - x)^2}$ |
| $n$ | $\frac{x}{(1 - x)^2}$ |
| $\binom{n + k - 1}{k - 1}$ | $\frac{1}{(1 - x)^k}$ |
| $\binom{m}{n}$ | $(1 + x)^m$ |
| $a_0 + a_1 + \dots + a_n$ | $\frac{A(x)}{1 - x}$ |

Son satır geçerlidir, çünkü $A(x) \cdot \sum x^j$ içinde $x^n$'nin katsayısı $\sum_{k \le n} a_k \cdot 1$'dir. Bu satır, bir sonraki örnekte olduğu gibi, toplamları çarpımlara çevirir.

::: example ex:gf-sum-integers ($1 + 2 + \dots + n$ toplamı)
$a_n = n$ dizisinin üreteç fonksiyonu $\frac{x}{(1 - x)^2}$'dir. O hâlde $s_n = 0 + 1 + \dots + n$ kısmi toplamlarının üreteç fonksiyonu $\frac{x}{(1 - x)^3}$ olur. @eq:gf-negative-powers içinde $k = 3$ alınırsa, bunun $x^n$ katsayısı $\frac{1}{(1 - x)^3}$ içindeki $x^{n-1}$ katsayısıdır, yani $\binom{n + 1}{2} = \frac{n(n + 1)}{2}$. @fig:gf-convolution içindeki resim aynı toplamları, indis bir kaydırılmış olarak, bir kez daha gösterir.
:::

::: check chk:gf-inverses
1. @eq:gf-inverse ile $1 - x - x^2$ serisinin tersinin ilk dört katsayısını bulun.
2. $\frac{1}{(1 + 2x)^2}$ içinde $x^n$'nin katsayısını yazın.
3. $2 + x$, $x + x^2$ ve $-1$ serilerinden hangilerinin tersi vardır?
:::
