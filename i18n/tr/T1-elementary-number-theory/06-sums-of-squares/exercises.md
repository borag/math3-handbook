---
title: Alıştırmalar
source: content/T1-elementary-number-theory/06-sums-of-squares/exercises.md
source_hash: "3a6b12b6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sqs-write {level=1}
97, 221 ve 1000 sayılarını, $x \geq y \geq 0$ olacak biçimde mümkün olan her yolla iki karenin toplamı olarak yazın. Sonra 31 ve 60 sayılarını dört karenin toplamı olarak yazın.
:::

::: exercise exr:sqs-criterion {level=1}
@thm:sqs-two-squares ile 98, 99, 125, 147 ve 1001 sayılarından hangilerinin iki karenin toplamı olduğuna karar verin. İki karenin toplamı olan her sayı için bir gösterim bulun.
:::

::: exercise exr:sqs-factor {level=1}
2, 5, 13 ve 65 sayılarını Gauss asallarının çarpımı olarak yazın. 65'in bu çarpanlara ayrılışını kullanarak, $x \geq y \geq 0$ olacak biçimde $x^2 + y^2$ biçimindeki bütün gösterimlerini bulun.
:::

::: exercise exr:sqs-r2-325 {level=2}
@prop:sqs-r2 ile $r_2(325)$ değerini hesaplayın. Sonra $x \geq y \geq 0$ olacak biçimde $325 = x^2 + y^2$ gösterimlerini listeleyin ve sayıyı kontrol edin.
:::

::: exercise exr:sqs-gcd {level=2}
@alg:sqs-gaussian-gcd ile $5 + 12i$ ve $3 + 4i$ sayılarının bir en büyük ortak bölenini hesaplayın. Sonucu $5 + 12i = (3 + 2i)^2$ ve $3 + 4i = (2 + i)^2$ çarpanlara ayrılışlarıyla açıklayın.
:::

::: exercise exr:sqs-rational {level=2}
$n$, iki rasyonel sayının karelerinin toplamı olan pozitif bir tam sayı olsun. $n$'nin iki tam sayının karelerinin toplamı olduğunu ispatlayın.
:::

::: exercise exr:sqs-hypotenuse {level=2}
$p \equiv 1 \pmod 4$ bir asal olsun. $p$'nin kenarları tam sayı olan bir dik üçgenin hipotenüsü olduğunu ispatlayın. $p = 13$ ve $p = 29$ için üçgeni bulun. 7, böyle bir üçgenin hipotenüsü müdür?
:::

::: exercise exr:sqs-uniqueness {level=3}
$p$, $p = a^2 + b^2 = c^2 + d^2$ eşitliğini sağlayan bir asal olsun. $\{a^2, b^2\} = \{c^2, d^2\}$ olduğunu ispatlayın. Böylece $p \equiv 1 \pmod 4$ için $r_2(p) = 8$ olur. İki ispat verin: biri @thm:sqs-gaussian-primes ile, öteki $(ac + bd)(ac - bd)$ çarpımını $p$ modülünde hesaplayarak.
:::

::: exercise exr:sqs-x2-2y2 {level=3}
Tek sayı olan bir $p$ asalının, ancak ve ancak $p \equiv 1$ ya da $3 \pmod 8$ ise $x^2 + 2y^2$ biçiminde olduğunu ispatlayın. $\left(\frac{-2}{p}\right)$ için @thm:qres-supplements teoremini kullanın ve @thm:sqs-two-squares-prime teoreminin Thue lemmasıyla yapılan ispatını izleyin.
:::

::: exercise exr:sqs-sqrt-minus-5 {level=3}
$\mathbb{Z}[\sqrt{-5}]$, $a, b \in \mathbb{Z}$ olmak üzere $a + b\sqrt{-5}$ sayılarının kümesi olsun ve normu $N(a + b\sqrt{-5}) = a^2 + 5b^2$ olsun. $2$, $3$, $1 + \sqrt{-5}$ ve $1 - \sqrt{-5}$ sayılarının, $\pm 1$ ve $\pm$ kendileri dışında böleni olmadığını gösterin. Buradan $6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$ eşitliğinin iki farklı çarpanlara ayırma verdiğini, yani çarpanlara ayırmanın tekliğinin bozulduğunu çıkarın. @prop:sqs-gaussian-division önermesinin hangi adımı burada bozulur?
:::

::: exercise exr:sqs-descent {level=3}
$x^2 + y^2 + z^2 = 2xyz$ denkleminin, $x = y = z = 0$ dışında tam sayılarda çözümü olmadığını ispatlayın. Denkleme 4 modülünde bakın ve @thm:sqs-four-squares ispatındaki gibi iniş yöntemini kullanın.
:::

::: exercise exr:sqs-zagier {level=4 source=zagier1990}
@prop:sqs-zagier-involution önermesindeki Zagier'in $\iota$ dönüşümünün birinci durumu üçüncüye, üçüncü durumu birinciye, ikinci durumu ise kendisine gönderdiğini ve her $s \in S$ için $\iota(\iota(s)) = s$ olduğunu ispatlayın. Sonra $p = 29$ için $S$ kümesinin yel değirmenlerini çizin ve yer değiştirmenin sabit noktasını bulun.
:::

::: exercise exr:sqs-liouville {level=4 source=hardy2008}
Liouville özdeşliğini kontrol edin:
$$
6 (a_1^2 + a_2^2 + a_3^2 + a_4^2)^2 = \sum_{1 \leq i < j \leq 4} \bigl( (a_i + a_j)^4 + (a_i - a_j)^4 \bigr) .
$$
Bu özdeşlikten ve @thm:sqs-four-squares teoreminden, her pozitif tam sayının en çok 53 dördüncü kuvvetin toplamı olduğunu, yani $g(4) \leq 53$ olduğunu çıkarın. $0 \leq r \leq 5$ olmak üzere $n = 6N + r$ yazın.
:::

::: exercise exr:sqs-count {level=2 compute=true}
İki karenin toplamı olan $n \leq 10^6$ sayılarını iki yolla sayın: bütün $x^2 + y^2 \leq 10^6$ değerlerini işaretleyerek ve @thm:sqs-two-squares ölçütü ile en küçük asal çarpan için bir kalbur kullanarak. Bulduğunuz sayıyı $x = 10^6$ için $x / \sqrt{\log x}$ ile karşılaştırın.
:::
