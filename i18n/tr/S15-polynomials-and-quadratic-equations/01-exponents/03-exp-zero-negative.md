---
title: Sıfır ve negatif üsler
source: content/S15-polynomials-and-quadratic-equations/01-exponents/03-exp-zero-negative.md
source_hash: "bd9884c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

2'nin kuvvetlerine sağdan sola doğru arka arkaya bakın: $16, 8, 4, 2$. Sola doğru her adım 2'ye böler. Aynı kuralı sürdürürsek sonraki sayılar $1, \frac{1}{2}, \frac{1}{4}, \frac{1}{8}$ olur. Üsler her adımda 1 azalır: $4, 3, 2, 1$ ve sonra $0, -1, -2, -3$ (@fig:exp-ladder). Böylece örüntü $2^0 = 1$, $2^{-1} = \frac{1}{2}$, $2^{-2} = \frac{1}{4}$ ve $2^{-3} = \frac{1}{8}$ olduğunu düşündürür.

::: figure fig:exp-ladder {fig=s15-exp-ladder width=1}
$2^{-3}$ ile $2^4$ arasındaki 2'nin kuvvetleri. Sağa doğru her adım 2 ile çarpar ve üse 1 ekler. Sola doğru her adım 2'ye böler ve üsten 1 çıkarır. $2^1$'den $2^0$'a geçen adım $2 \div 2 = 1$ verir.
:::

Ama bir örüntü ispat değildir. @def:exp-power, $2^0$ ya da $2^{-3}$ için bir anlam vermez: 0 tane çarpanı ya da $-3$ tane çarpanı çarpamayız. Bu yüzden anlamı seçmekte özgürüz. Anlamı, [[laws-of-exponents|üs kuralları]] doğru kalacak biçimde seçeriz.

## $a^0$ neden 1 olmalıdır

$a \ne 0$ olsun ve $a^m a^n = a^{m+n}$ çarpım kuralı $n = 0$ için de geçerli olsun. O zaman $a^1 \cdot a^0 = a^{1+0} = a^1$ olur, yani $a \cdot a^0 = a$. Her iki tarafı $a$'ya bölün. $a \ne 0$ olduğu için bunu yapabiliriz. $a^0 = 1$ buluruz. Demek ki çarpım kuralını koruyan tek bir seçim vardır.

::: definition def:exp-zero (Sıfır üs)
$a \ne 0$ olan her sayı için **sıfır üs**lü kuvvet şudur:
$$ a^0 = 1. $$
:::

Böylece $5^0 = 1$, $(-3)^0 = 1$ ve $\left(\frac{2}{7}\right)^0 = 1$ olur. Taban 0'dan farklı olmalıdır. $0^0$ ifadesi @rem:exp-zero-zero içinde ele alınır.

## $a^{-n}$ neden $\frac{1}{a^n}$ olmalıdır

Yine $a \ne 0$ olsun ve $n \ge 1$ bir doğal sayı olsun. Çarpım kuralı $n$ ve $-n$ üsleri için geçerliyse $a^n \cdot a^{-n} = a^{n + (-n)} = a^0 = 1$ olur. 0 olmayan $a^n$'ye bölün. $a^{-n} = \frac{1}{a^n}$ buluruz. Yine tek bir seçim vardır.

::: definition def:exp-negative (Negatif üs)
$a \ne 0$ olsun ve $n \ge 1$ bir doğal sayı olsun. Üssü $-n$ olan, yani **negatif üs**lü kuvvet şudur:
$$ a^{-n} = \frac{1}{a^n}. $$
:::

Yani negatif bir üs, bir kuvvetin çarpmaya göre tersini gösterir. @fig:exp-halving içindeki iki satır aynı sayıları alan olarak gösterir: bir kez, iki kez ve üç kez ikiye bölünen bir birim kare.

::: figure fig:exp-halving {fig=s15-exp-halving width=0.95}
Tekrar tekrar ikiye bölünen bir birim kare. Boyalı parçaların alanları $2^{-1} = \frac{1}{2}$, $2^{-2} = \frac{1}{4}$ ve $2^{-3} = \frac{1}{8}$'dir. Aynı şey @fig:exp-opening içindeki katlanmış kâğıdın üst yüzüne de olur.
:::

::: example ex:exp-negative
(a) $2^{-3} = \frac{1}{2^3} = \frac{1}{8}$.

(b) $10^{-2} = \frac{1}{100} = 0.01$.

(c) $(-4)^{-1} = \frac{1}{-4} = -\frac{1}{4}$.

(d) $\left(\frac{2}{3}\right)^{-2} = \frac{1}{\left(\frac{2}{3}\right)^2} = \frac{1}{\frac{4}{9}} = \frac{9}{4}$.

(e) $x \ne 0$ için $\frac{1}{x^{-5}} = \frac{1}{\frac{1}{x^5}} = x^5$.
:::

\(d) şıkkı kısa bir yol gösterir: negatif üslü bir kesir, çarpmaya göre tersinin pozitif üslü hâlidir: $a, b \ne 0$ için $\left(\frac{a}{b}\right)^{-n} = \left(\frac{b}{a}\right)^n$. (e) şıkkı, negatif üslü bir çarpanın paydadan paya geçebildiğini ve üssün işaretinin değiştiğini gösterir.

::: pitfall pit:exp-negative-sign ($2^{-3}$ negatif bir sayı mıdır?)
Hayır. Eksi işareti üssün içindedir, sayının önünde değildir. $2^{-3} = \frac{1}{8}$ pozitiftir ve $-8$ ya da $-6$ değildir. Pozitif bir taban, her üs için pozitif bir kuvvet verir.
:::

::: remark rem:exp-zero-zero (0'ın kuvvetleri)
$n \ge 1$ için $0^n = 0$'dır. Ama $0^{-1}$, $\frac{1}{0}$ olurdu ve bunun anlamı yoktur, bu yüzden 0'ın negatif kuvvetleri yoktur. $0^0$ için yukarıdaki gerekçe işlemez: $0 \cdot 0^0 = 0$ eşitliğinden $0^0$'ı bulamayız, çünkü 0'a bölemeyiz. Bu kitapta $0^0$ kullanılmaz. Sonraki kitaplarda bazen $0^0 = 1$ kabul edilir, çünkü bazı formüller böylece daha kısa yazılır. Bu bir seçimdir, ispatladığımız bir sonuç değildir.
:::

## Bütün tam sayı üsler için kurallar

Tanımlar, çarpım kuralını iki özel durumda korumak için seçildi. Şimdi beş kuralın hepsinin bütün tam sayı üsler için geçerli olduğunu ispatlayacağız. Tam sayıların $\ldots, -2, -1, 0, 1, 2, \ldots$ sayıları olduğunu hatırlayın (S10, Bölüm 1).

Önce her durumda kullandığımız küçük bir sonuç.

::: lemma lem:exp-reciprocal (Bir kuvvetin çarpmaya göre tersi)
$a \ne 0$ olsun. O zaman her $k$ tam sayısı için $a^{-k} = \frac{1}{a^k}$ olur.
:::

::: proof
Üç durum vardır. $k \ge 1$ ise bu, @def:exp-negative ile verilen eşitliktir. $k = 0$ ise @def:exp-zero gereği iki taraf da 1'dir. $k \le -1$ ise $j = -k$ koyun, yani $j \ge 1$ olur. @def:exp-negative gereği $a^{k} = a^{-j} = \frac{1}{a^j}$ olur. Buradan $a^j = \frac{1}{a^k}$ ve $a^{-k} = a^{j} = \frac{1}{a^k}$ bulunur.
:::

::: theorem thm:exp-laws-integers (Tam sayı üsler için üs kuralları)
$a \ne 0$ ve $b \ne 0$ olsun, $m$ ve $n$ tam sayı olsun. O zaman
$$ a^m a^n = a^{m+n}, \qquad \frac{a^m}{a^n} = a^{m-n}, \qquad \left(a^m\right)^n = a^{mn}, \qquad (ab)^n = a^n b^n, \qquad \left(\frac{a}{b}\right)^n = \frac{a^n}{b^n}. $$
:::

::: proof
Kuralları tek tek ispatlayalım.

Çarpım kuralı. $m \ge 1$ ve $n \ge 1$ ise bu, @prop:exp-product ile verilen kuraldır. Üslerden biri 0 ise, örneğin $n = 0$ için $a^m a^0 = a^m \cdot 1 = a^m = a^{m+0}$ olur. İkisi de negatifse $p, q \ge 1$ olmak üzere $m = -p$ ve $n = -q$ koyun. O zaman
$$ a^m a^n = \frac{1}{a^p} \cdot \frac{1}{a^q} = \frac{1}{a^p a^q} = \frac{1}{a^{p+q}} = a^{-(p+q)} = a^{m+n}. $$
Son durumda üslerden biri pozitif, öbürü negatiftir: $q \ge 1$ olmak üzere $m = p \ge 1$ ve $n = -q$ olsun. O zaman $a^m a^n = \frac{a^p}{a^q}$ olur. $p > q$ ise bu, @prop:exp-quotient gereği $a^{p-q}$'dur. $p = q$ ise $1 = a^0$'dır. $p < q$ ise @prop:exp-quotient gereği $\frac{a^q}{a^p} = a^{q-p}$ olur, yani $\frac{a^p}{a^q} = \frac{1}{a^{q-p}}$ ve bu, @def:exp-negative gereği $a^{p-q}$'dur. Her durumda $a^{p-q} = a^{m+n}$ buluruz.

Bölüm kuralı. @lem:exp-reciprocal gereği $\frac{1}{a^n} = a^{-n}$ olur. Çarpım kuralı gereği $\frac{a^m}{a^n} = a^m a^{-n} = a^{m + (-n)} = a^{m-n}$ olur.

Kuvvetin kuvveti. $n \ge 1$ ise $\left(a^m\right)^n$, $a^m$ çarpanından $n$ tanesinin çarpımıdır. Çarpım kuralını $n - 1$ kez kullanınca $a^{m + m + \ldots + m} = a^{mn}$ olur. $n = 0$ ise iki taraf da 1'dir. $q \ge 1$ olmak üzere $n = -q$ ise @lem:exp-reciprocal gereği $\left(a^m\right)^{-q} = \frac{1}{\left(a^m\right)^q} = \frac{1}{a^{mq}} = a^{-mq} = a^{mn}$ olur.

Çarpımın kuvveti. $n \ge 1$ için bu, @prop:exp-product-base ile verilen kuraldır ve $n = 0$ için iki taraf da 1'dir. $q \ge 1$ olmak üzere $n = -q$ için $(ab)^{-q} = \frac{1}{(ab)^q} = \frac{1}{a^q b^q} = \frac{1}{a^q} \cdot \frac{1}{b^q} = a^{-q} b^{-q}$ olur.

Bölümün kuvveti. $\frac{a}{b} = a \cdot b^{-1}$ yazın. Çarpımın kuvveti ve kuvvetin kuvveti kuralları gereği $\left(a b^{-1}\right)^n = a^n \left(b^{-1}\right)^n = a^n b^{-n} = \frac{a^n}{b^n}$ olur.
:::

Teoremin yararlı bir sonucu vardır. @prop:exp-quotient içinde $m > n$ koşuluna ihtiyaç duymuştuk. Artık bu koşul yoktur: $\frac{a^3}{a^5} = a^{-2} = \frac{1}{a^2}$ ve $\frac{a^4}{a^4} = a^0 = 1$. İki sonuç da çarpanları sadeleştirdiğimizde bulduğumuzla uyuşur.

::: example ex:exp-integer-laws
$x, y \ne 0$ için sadeleştirin ve sonucu yalnızca pozitif üslerle yazın.

(a) $x^{-3} \cdot x^5 = x^{2}$.

(b) $\left(x^{-2}\right)^3 = x^{-6} = \frac{1}{x^6}$.

(c) $\frac{x^2 y^{-1}}{x^{-3} y^2} = x^{2 - (-3)} y^{-1 - 2} = x^5 y^{-3} = \frac{x^5}{y^3}$.

(d) $\left(\frac{2x^{-1}}{y^2}\right)^{-2} = \frac{2^{-2} x^{2}}{y^{-4}} = \frac{x^2 y^4}{4}$.
:::

::: example ex:exp-compute-integer
$\frac{6^{-2} \cdot 4^3}{2^5 \cdot 3^{-3}}$ ifadesini hesap makinesi kullanmadan hesaplayın. Her tabanı asal sayıların çarpımı olarak yazın: $6^{-2} = 2^{-2} 3^{-2}$ ve $4^3 = \left(2^2\right)^3 = 2^6$. O zaman ifade şöyle olur:
$$ \frac{2^{-2} \cdot 3^{-2} \cdot 2^6}{2^5 \cdot 3^{-3}} = 2^{-2 + 6 - 5} \cdot 3^{-2 - (-3)} = 2^{-1} \cdot 3^{1} = \frac{3}{2}. $$
:::

::: check chk:exp-zero-negative
1. $7^0$, $3^{-2}$, $(-2)^{-3}$ ve $\left(\frac{1}{5}\right)^{-2}$ değerlerini hesaplayın.
2. Yalnızca pozitif üslerle yazın: $a^{-4} b^{2}$ ve $\frac{1}{c^{-3}}$ ($a, b, c \ne 0$).
3. $x \ne 0$ için $\frac{x^{-2} \cdot x^{7}}{x^{3}}$ ifadesini sadeleştirin.
4. Bir öğrenci şöyle diyor: “$2^0 = 0$, çünkü 0 çarpan hiçbir şey vermez.” Ona ne cevap verirsiniz?
:::
