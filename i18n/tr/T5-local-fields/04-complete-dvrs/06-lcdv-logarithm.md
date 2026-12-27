---
title: "Logaritma ve üstel fonksiyon"
source: content/T5-local-fields/04-complete-dvrs/06-lcdv-logarithm.md
source_hash: "8d26846a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $K$'nin karakteristiği $0$, $k$'nin karakteristiği $p > 0$'dır. $v_K$ yerine $v$ ve $e_K$ yerine $e$ yazıyoruz. Logaritmanın ve üstel fonksiyonun serilerinin paydaları vardır ve önce onları ölçüyoruz.

::: lemma lem:lcdv-denominators ($n$'nin ve $n!$'in değerlemeleri) {lean="none: this library has only the valuation of the factorials, not the bounds for the terms"}
Her $n \geq 1$ tam sayısı için şu geçerlidir:
$$ v(n) \leq \frac{e(n - 1)}{p - 1} , \qquad v(n!) = \frac{e(n - s_p(n))}{p - 1} \leq \frac{e(n - 1)}{p - 1} , \qquad v(n) \leq e\log_p n . $$ {#eq:lcdv-denominators}
Burada $s_p(n) \geq 1$, $n$'nin $p$ tabanındaki basamaklarının toplamı ve $\log_p$, $p$ tabanındaki gerçek logaritmadır.
:::

::: proof
$n!$ için formül, $e = v(p)$ ile çarpılmış Legendre formülüdür (@thm:cheb-legendre-formula). $n$, $n!$'i böldüğünden birinci iddia çıkar. $p^a$, $n$'yi bölüyorsa $p^a \leq n$ ve $a \leq \log_p n$'dir.
:::

$x \in \mathfrak{m}_K$ için $v(x^n/n) \geq n - e\log_p n \to \infty$'dur. Demek ki şu seri
$$ \log u = \sum_{n \geq 1} \frac{(-1)^{n + 1}}n (u - 1)^n , \qquad u \in U_K^{(1)} , $$ {#eq:lcdv-log}
yakınsar. Bu $U_K^{(1)} \to K$ fonksiyonuna **p-adik logaritma** (p-adic logarithm) denir. $x^n/n!$ serisi için ikinci formül $v(x^n/n!) \geq v(x) + (n - 1)\bigl( v(x) - \frac e{p - 1} \bigr)$ verir. Demek ki şu seri
$$ \exp x = \sum_{n \geq 0} \frac{x^n}{n!} , \qquad v(x) > \frac e{p - 1} , $$ {#eq:lcdv-exp}
yakınsar ve tanımladığı fonksiyona **p-adik üstel fonksiyon** (p-adic exponential) denir. $\mathbb{Q}_p$ için bu fonksiyon, $p$ tek sayıysa $p\mathbb{Z}_p$ üzerinde, $p = 2$ ise $4\mathbb{Z}_2$ üzerinde tanımlıdır.

@fig:lcdv-logarithm logaritmanın terimlerinin değerlemelerini gösterir. $n$'ye bölmek $p$'nin katlarında basamak kaybettirir, ama $n\,v(x)$ doğrusu her kayıptan hızlı büyür.

::: figure fig:lcdv-logarithm {fig=t5-lcdv-logarithm width=0.95}
$x^n/n$ terimlerinin $n\,v(x) - v(n)$ değerlemeleri, $n$'ye karşı. Solda: $v(x) = 1$ ile $\mathbb{Q}_5$. Birinci terimin değerlemesi en küçüktür ve başka hiçbir terim ona ulaşmaz. Sağda: $v(x) = 1$ ile $\mathbb{Q}_2$. $n = 1$ ve $n = 2$ terimlerinin ikisinin de değerlemesi $1$'dir ve birbirlerini götürebilirler.
:::

::: theorem thm:lcdv-log-exp (Logaritma ve üstel fonksiyon) {lean="none: Mathlib has no p-adic logarithm and no p-adic exponential"}
1. $\log: U_K^{(1)} \to K$ sürekli bir homomorfizmadır: $\log(uw) = \log u + \log w$.
2. Her $n > \frac e{p - 1}$ tam sayısı için logaritma, topolojik grupların bir $U_K^{(n)} \to \mathfrak{m}_K^n$ izomorfizmasıdır ve tersi $\exp$'tir. $u \in U_K^{(n)}$ için $v(\log u) = v(u - 1)$'dir.
3. $\log$'un $U_K^{(1)}$ üzerindeki çekirdeği, $K$'deki, mertebesi $p$'nin bir kuvveti olan birim köklerin grubudur.
:::

::: proof
**Plan.** $\log$ ve $\exp$ için kurallar, $\mathbb{Q}$ üzerindeki formal kuvvet serileri arasındaki özdeşliklerdir. $K$'nin elemanlarını bunlara koyabileceğimizi gösteriyoruz, çünkü bütün terimler $0$'a yakınsar ve herhangi bir sırada toplanabilir.

**Madde 1, çarpım kuralı.** $\mathbb{Q}[[X, Y]]$ halkasında şu geçerlidir:
$$ \log(1 + X) + \log(1 + Y) = \log(1 + Z) , \qquad Z = X + Y + XY . $$ {#eq:lcdv-formal-log}
$X = 0$ için iki taraf da $\log(1 + Y)$'dir ve $X$'e göre türevler $\frac1{1 + X}$ ve $\frac{1 + Y}{(1 + X)(1 + Y)}$'dir. Demek ki iki taraf eşittir. Şimdi $x, y \in \mathfrak{m}_K$ ve $z = x + y + xy$ olsun. Şu geçerlidir:
$$ \frac{z^n}n = \sum_{i, j} \frac{c_{ij}^{(n)}}n\,x^iy^j , \qquad c_{ij}^{(n)} \in \mathbb{Z} , \qquad c_{ij}^{(n)} = 0 \text{, şunlar dışında: } n \leq i + j \leq 2n . $$
Bir terimin değerlemesi en az $i + j - e\log_p n \geq n - e\log_p n$'dir. Her sınır için, yalnızca sonlu sayıda $(n, i, j)$ üçlüsü değerlemesi o sınırın altında olan bir terim verir. @lem:lcmp-double-series gereğince önce $n$ üzerinden toplayabiliriz. $x^iy^j$'nin katsayısı @eq:lcdv-formal-log içindeki katsayı olur. Demek ki $\log((1 + x)(1 + y)) = \log(1 + x) + \log(1 + y)$'dir.

**Logaritmanın büyüklüğü.** $m = v(x) > \frac e{p - 1}$ olmak üzere $x \in K$ olsun. $j \geq 2$ için lemma şunu verir:
$$ v\Bigl( \frac{x^j}j \Bigr) \geq jm - \frac{e(j - 1)}{p - 1} = m + (j - 1)\Bigl( m - \frac e{p - 1} \Bigr) > m . $$ {#eq:lcdv-log-size}
Demek ki logaritmanın ilk terimi en büyüktür ve $v(\log(1 + x)) = m$ olur. Bu, 2. maddenin ikinci iddiasıdır. $\log$'un $U_K^{(n)}$ üzerinde birebir olduğunu ve onu $\mathfrak{m}_K^n$'nin içine götürdüğünü gösterir. $\log$'un $1$'de sürekli olduğunu gösterir ve $1$'de sürekli olan bir homomorfizma süreklidir.

**Madde 2, ters dönüşüm.** $m = v(x) \geq n$ ile $\delta = m - \frac e{p - 1} > 0$ olsun. $y = \exp x - 1$'in terimleri şunu sağlar:
$$ v\Bigl( \frac{x^j}{j!} \Bigr) \geq m + (j - 1)\delta \qquad (j \geq 1) , $$ {#eq:lcdv-exp-size}
dolayısıyla $\exp x \in U_K^{(n)}$ olur. $\mathbb{Q}[[X]]$'te $\log(\exp X) = X$'tir, çünkü iki tarafın da sabit terimi $0$ ve türevi $1$'dir. $x$'i bu özdeşliğe koymak için şu açılımı yapıyoruz:
$$ \frac{y^r}r = \sum_{j_1, \dots, j_r \geq 1} \frac1r \prod_{i = 1}^r \frac{x^{j_i}}{j_i!} . $$
$J = j_1 + \dots + j_r$ olsun. @eq:lcdv-exp-size ve lemmanın birinci sınırı gereğince böyle bir terimin değerlemesi en az şudur:
$$ rm + (J - r)\delta - \frac{e(r - 1)}{p - 1} = m + (J - 1)\delta . $$
Verilen bir $J$ için yalnızca sonlu sayıda çoklu vardır. Demek ki terimler $0$'a yakınsar ve herhangi bir sırada toplanabilir; $\log(\exp x) = x$ olur. Demek ki $\log$, $U_K^{(n)}$'yi $\mathfrak{m}_K^n$'nin üzerine götürür ve ters dönüşüm $\exp$'tir. $v(\exp x - 1) = v(x)$ olduğundan ters dönüşüm süreklidir.

**Madde 3.** $\zeta \in U_K^{(1)}$'in mertebesi sonlu bir $m$ ise $m\log\zeta = \log 1 = 0$'dır, dolayısıyla $\log\zeta = 0$ olur. Tersine, $u \in U_K^{(1)}$ ile $\log u = 0$ olsun. @lem:lcdv-p-power gereğince $p$-inci kuvvet düzeyi yükseltir, dolayısıyla bir $s$ ve 2. maddedeki gibi bir $n$ için $u^{p^s} \in U_K^{(n)}$ olur. $u^{p^s}$'nin logaritması $p^s\log u = 0$'dır ve $\log$, $U_K^{(n)}$ üzerinde birebirdir. Demek ki $u^{p^s} = 1$'dir. Mertebesi $p$'nin bir kuvveti olan bir birim kök $U_K^{(1)}$'dedir, çünkü $k^\times$'in mertebesi $p$ olan elemanı yoktur.
:::

$\exp$ bir homomorfizmanın tersi olduğundan tanım kümesi üzerinde $\exp(x + y) = \exp x\exp y$'dir.

::: example ex:lcdv-log-six ($\mathbb{Q}_5$'te 6'nın logaritması)
$x = 5$ ile terimler $5$, $-\frac{25}2$, $\frac{125}3$, $-\frac{625}4$, $\frac{5^5}5 = 5^4$ ve böyle devam eder. Değerlemeleri $1, 2, 3, 4, 4, 6, 7, \ldots$'dir. Demek ki $5^6$ modülünde beş terim yeterlidir. Toplam şudur:
$$ \log 6 = 0 + 1 \cdot 5 + 2 \cdot 5^2 + 4 \cdot 5^3 + 2 \cdot 5^4 + 0 \cdot 5^5 + \cdots $$
Özel olarak $\log 6 \equiv 55 \pmod{125}$'tir. $v(\log u) = v(u - 1)$ kuralı geçerlidir, çünkü ikisi de $1$'dir. $6^5$ için logaritma $5\log 6$'dır ve bu, @sec:lcdv-opening kısmındaki tabloyu açıklar: $v(6^{5^n} - 1) = v(5^n\log 6) = n + 1$.
:::

::: example ex:lcdv-log-minus-one (Toplamı 0 olan bir seri)
$\mathbb{Q}_2$'de $-1 = 1 - 2$ birimi bir birim köktür, dolayısıyla $\log(-1) = 0$'dır. Seri şudur:
$$ 0 = -\log(-1) = 2 + \frac{2^2}2 + \frac{2^3}3 + \frac{2^4}4 + \cdots $$ {#eq:lcdv-two-series}
Demek ki $\sum_{n \leq N} 2^n/n$ rasyonel sayıları $2$'nin yüksek kuvvetlerine bölünür. $N = 10$, $20$ ve $39$ için $2$'nin üsleri $10$, $21$ ve $37$'dir. Bütün terimler pozitif gerçek sayı olduğundan hiçbir sonlu toplam $0$ değildir. Bu, sıradan kesirler hakkında bir ifadedir ve onu $\mathbb{Q}_2$ olmadan görmek kolay değildir.
:::

::: pitfall pit:lcdv-domains (Tanım kümeleri farklıdır)
Logaritma $v(u - 1) > 0$ için, üstel fonksiyon ise yalnızca $v(x) > \frac e{p - 1}$ için tanımlıdır. $\mathbb{Q}_2$'de $\log 3$ sayısı tanımlıdır ve değerlemesi $2$'dir. Demek ki $\exp(\log 3)$ tanımlıdır, ama $3$ değil $-3$'tür: $\log(-3) = \log(-1) + \log 3 = \log 3$ ve $-3 \in 1 + 4\mathbb{Z}_2$'dir. $\exp(\log u) = u$ formülü yalnızca $n > \frac e{p - 1}$ olan $U_K^{(n)}$ üzerinde geçerlidir. $\exp 1$'in serisi $\mathbb{Q}_p$'de yakınsamaz (@exr:padl-exponential).
:::

::: check chk:lcdv-logarithm
1. Hangi $x \in \mathbb{Q}_3$ için $\exp x$, hangi $u$ için $\log u$ tanımlıdır?
2. Serinin kaç terimi $\mathbb{Q}_7$'de $\log 8$'i $7^4$ modülünde verir?
3. $\mathbb{Q}_5$'te $\log 11$'i $125$ modülünde hesaplayın. $25$ modülünde hangi $a$, $6^a \equiv 11 \pmod{125}$ denkliğini sağlar?
:::
