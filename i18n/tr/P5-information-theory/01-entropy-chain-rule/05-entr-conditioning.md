---
title: Koşullama entropiyi artıramaz
source: content/P5-information-theory/01-entropy-chain-rule/05-entr-conditioning.md
source_hash: "cedd1ccf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Daha fazla bilgi sizi daha az emin yapamaz. Ortalama hakkında bir teorem olarak bu doğrudur. Bu kısım bunu ispatlar ve tek bir gözlemin neler yapabileceğini gösterir.

::: theorem thm:entr-conditioning (Koşullama entropiyi artıramaz) {lean="none: planned"}
$X$, $Y$ ve $Z$ sonlu alfabelerde değer alsın.

1. $H(X \mid Y) \le H(X)$ olur; eşitlik ancak ve ancak $X$ ile $Y$ bağımsız ise geçerlidir.
2. $H(X \mid Y, Z) \le H(X \mid Z)$ olur. Eşitlik ancak ve ancak $p(z) > 0$ olan her $z$ için $X$ ve $Y$ değişkenleri $Z = z$ verildiğindeki koşullu dağılım altında bağımsız ise, yani bütün $x$ ve $y$ için $p(x, y \mid z) = p(x \mid z) \, p(y \mid z)$ ise geçerlidir.
:::

::: proof
*Madde 1.* $p(y) > 0$ olsun. Gibbs eşitsizliğinde (@lem:entr-gibbs) $X$'in $Y = y$ verildiğindeki $p(\cdot \mid y)$ dağılımını ve $q = p_X$ dağılımını alın:
$$ H(X \mid Y = y) \le \sum_x p(x \mid y) \log \frac1{p(x)} . $$ {#eq:entr-column}
Sağ taraf sonludur: $p(x \mid y) > 0$ ise $p(x) \ge p(x, y) > 0$ olur. $p(y)$ ile çarpın ve $y$ üzerinden toplayın. Solda $H(X \mid Y)$ elde ederiz. Sağda $x$ harfi $\sum_y p(y) p(x \mid y) = p(x)$ ağırlığını alır ve toplam $H(X)$ olur.

Bütün sayılar sonludur, bu yüzden $H(X \mid Y) = H(X)$ ancak ve ancak @eq:entr-column bağıntısı $p(y) > 0$ olan her $y$ için bir eşitlik ise geçerlidir. Lemma gereğince bu, bütün $x$ ve böyle bütün $y$ için $p(x \mid y) = p(x)$, yani $p(x, y) = p(x) p(y)$ demektir. $p(y) = 0$ için son denklemin her iki tarafı 0'dır. Demek ki eşitlik bağımsızlık anlamına gelir.

*Madde 2.* $p(z) > 0$ olan bir $z$'yi sabit tutun ve $Z = z$ verildiğindeki koşullu dağılım altında $(X, Y)$ ikilisi için madde 1'i kullanın. Bu şunu verir:
$$ \sum_y p(y \mid z) \, H(X \mid Y = y, Z = z) \le H(X \mid Z = z) , $$
burada toplam $p(y \mid z) > 0$ olan $y$'ler üzerindendir. $p(z)$ ile çarpın ve $z$ üzerinden toplayın. $p(z) p(y \mid z) = p(y, z)$ olduğundan sol taraf $H(X \mid Y, Z)$ olur. Eşitlik ancak ve ancak böyle her $z$ için eşitlik varsa geçerlidir.
:::

@ex:entr-table içindeki tabloda üç sütunun hepsinin entropisi $H(X) = 1$ değerinden küçüktür. Bu her zaman böyle değildir.

::: pitfall pit:entr-one-value (Bir gözlem entropiyi artırabilir)
Bir makine on günün birinde arıza yapıyor. Bir uyarı lambası, arıza olan her gün ve on günde bir gün daha nedensiz yere yanıyor. Arıza için $X = 1$, lambanın yanması için $Y = 1$ olsun:

| | lamba sönük | lamba yanık | toplam |
| --- | --- | --- | --- |
| arıza yok | 0.8 | 0.1 | 0.9 |
| arıza var | 0 | 0.1 | 0.1 |

Lambaya bakmadan önce $H(X) = h(0.1) = 0.469$ olur. Lamba yanıyorsa arıza olasılığı $\frac12$'dir ve $H(X \mid Y = 1) = 1$ olur. Lamba sönükse arıza yoktur ve $H(X \mid Y = 0) = 0$ olur. Ortalama $H(X \mid Y) = 0.2 \cdot 1 + 0.8 \cdot 0 = 0.2$'dir ve 0.469'un altındadır. Teorem ortalamadan söz eder, $Y$'nin tek bir değerinden değil.
:::

## Entropilerin toplamları

::: corollary cor:entr-subadditivity (Alt toplamsallık) {lean="none: planned"}
$X_1, \ldots, X_n$ sonlu alfabelerde değer alsın. O zaman
$$ H(X_1, \ldots, X_n) \le H(X_1) + \cdots + H(X_n) , $$
ve eşitlik ancak ve ancak $X_1, \ldots, X_n$ bağımsız ise geçerlidir.
:::

::: proof
Zincir kuralı (@thm:entr-chain-rule) ve @thm:entr-conditioning içindeki madde 1 gereğince
$$ H(X^n) = \sum_{i=1}^n H(X_i \mid X^{i-1}) \le \sum_{i=1}^n H(X_i) . $$
Bütün sayılar sonludur, bu yüzden eşitlik ancak ve ancak her $i \ge 2$ için $X_i$, $X^{i-1}$ kelimesinden bağımsız ise geçerlidir. Bu durumda her kelime ve her $i$ için $p(x^i) = p(x^{i-1}) p(x_i)$ ve dolayısıyla $p(x^n) = p(x_1) \cdots p(x_n)$ olur. Tersine, bu çarpım formülü geçerliyse onu $x_{i+1}, \ldots, x_n$ üzerinden toplayın. Bu, her $i$ için $p(x^i) = p(x_1) \cdots p(x_i)$ verir, dolayısıyla $X_i$, $X^{i-1}$'den bağımsızdır.
:::

Eşitlik için ikililer yetmez. $X$ ve $Y$, değerleri 0 ve 1 olan bağımsız hilesiz para atışları olsun; $X \ne Y$ ise $Z = 1$, değilse $Z = 0$ olsun. Üç değişkenin herhangi ikisi bağımsızdır, bu yüzden her ikilinin entropisi 2'dir. Ama $Z$, $(X, Y)$'nin bir fonksiyonudur, bu yüzden $H(X, Y, Z) = 2$ de olur; üç entropinin toplamı ise 3'tür.

Koşullu biçim de doğrudur. Zincir kuralının 3. maddesi ve @thm:entr-conditioning içindeki madde 2 gereğince $H(X, Y \mid Z) \le H(X \mid Z) + H(Y \mid Z)$ olur. Eşitlik ancak ve ancak $p(z) > 0$ olan her $z$ için $X$ ve $Y$, $Z = z$ verildiğindeki koşullu dağılım altında bağımsız ise geçerlidir.

## Bir değişkenin fonksiyonları

Bir fonksiyon unutabilir ama uyduramaz.

::: proposition prop:entr-functions (Bir fonksiyonun entropisi) {lean="none: planned"}
$X$ sonlu bir alfabede değer alsın ve $f$ bu alfabe üzerinde bir fonksiyon olsun. O zaman $H(f(X)) \le H(X)$ olur; eşitlik ancak ve ancak $f$, $X$'in desteği üzerinde birebir ise geçerlidir. Daha kesin olarak,
$$ H(X) = H(f(X)) + H(X \mid f(X)) . $$
:::

::: proof
$X = x$ verildiğinde $f(X)$'in değeri kesindir, bu yüzden $H(f(X) \mid X) = 0$ olur. Zincir kuralı iki sırasıyla şunu verir:
$$ H(X) = H(X) + H(f(X) \mid X) = H(X, f(X)) = H(f(X)) + H(X \mid f(X)) . $$
Son terim en az 0'dır. Bu terim ancak ve ancak $\mathbb{P}(f(X) = z) > 0$ olan her $z$ için $X$'in $f(X) = z$ verildiğindeki koşullu dağılımı kesin bir dağılım ise 0'dır; bu, @thm:entr-bounds gereğincedir. Bu, desteğin yalnız bir harfinin $z$ değerini aldığı anlamına gelir. Demek ki $f$ destek üzerinde birebirdir.
:::

$Y$'nin yalnızca bir fonksiyonunu biliyorsanız $X$ hakkında daha az şey bilirsiniz. $(Y, f(Y))$ ikilisi $Y$ ile aynı bilgiyi taşır, bu yüzden @thm:entr-conditioning içindeki madde 2 şunu verir:
$$ H(X \mid Y) = H(X \mid Y, f(Y)) \le H(X \mid f(Y)) . $$ {#eq:entr-less-known}

::: check chk:entr-conditioning
1. $X$ hilesiz bir para atışı ve $Y = X$ olsun. @thm:entr-conditioning içindeki madde 1'in her iki tarafını hesaplayın.
2. $H(X \mid Y = y)$, $p(y) > 0$ olan her $y$ için $H(X)$'ten büyük olabilir mi?
3. $X$'in $\{-1, 0, 1\}$ üzerindeki hangi dağılımları için $H(X^2) = H(X)$ geçerlidir?
4. İki hilesiz para atışından oluşan ikilinin entropisi 1.5 bittir. Atışlar bağımsız mıdır?
:::
