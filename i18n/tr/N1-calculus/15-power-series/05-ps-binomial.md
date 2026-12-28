---
title: Binom serisi
source: content/N1-calculus/15-power-series/05-ps-binomial.md
source_hash: "f4d5ac81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$m$ bir doğal sayı olduğunda binom teoremi $(1 + x)^m = \sum_{n=0}^m \binom{m}{n} x^n$ eşitliğini verir. Burada
$$ \binom{m}{n} = \frac{m(m - 1) \cdots (m - n + 1)}{n!} . $$
Payın anlamı her gerçek $m$ için vardır. $m = -1$ için bu kesir $(-1)^n$'dir ve $|x| < 1$ için $\sum (-1)^n x^n = (1 + x)^{-1}$ olur. Demek ki formül, $-1$ üssü için sonsuz bir seri olarak işe yarar. Bu kısım formülü her rasyonel üs için ispatlar.

::: definition def:ps-binomial-series (Binom serisi)
$\alpha$ bir gerçek sayı ve $n \ge 0$ bir tam sayı olsun. Binom katsayısı şudur:
$$ \binom{\alpha}{n} = \frac{\alpha(\alpha - 1) \cdots (\alpha - n + 1)}{n!} , \qquad \binom{\alpha}{0} = 1 . $$
$\alpha$ üslü **binom serisi** (binomial series), $\sum_{n=0}^\infty \binom{\alpha}{n} x^n$ kuvvet serisidir.
:::

::: lean def:ps-binomial-series
:::

$\alpha = \frac12$ için katsayılar $1, \frac12, -\frac18, \frac{1}{16}, -\frac{5}{128}, \frac{7}{256}, \dots$ olur. $\alpha = -\frac12$ için katsayılar $\binom{-1/2}{n} = (-1)^n \binom{2n}{n}/4^n$ olur, yani $1, -\frac12, \frac38, -\frac{5}{16}, \dots$. $\alpha = m$ bir doğal sayı ise $m - m$ çarpanı, $n > m$ olan bütün katsayıları sıfır yapar ve seri, binom teoreminin polinomu olur.

::: lemma lem:ps-binomial-radius (Binom serisinin yarıçapı)
$\alpha$ bir doğal sayı değilse binom serisinin yarıçapı 1'dir.
:::

::: proof
Hiçbir $\alpha - k$ çarpanı sıfır değildir, bu yüzden bütün katsayılar $\ne 0$'dır ve
$$ \frac{\bigl|\binom{\alpha}{n+1}\bigr|}{\bigl|\binom{\alpha}{n}\bigr|} = \frac{|\alpha - n|}{n + 1} \to 1 . $$
@prop:ps-ratio-radius ile $R = 1$ bulunur.
:::

::: lean lem:ps-binomial-radius
:::

$\alpha = p/q$ rasyonel olsun, $p$ ve $q \ge 1$ tam sayı olsun ve $x > -1$ alalım. @sec:int-inverse içindeki gibi, $(1 + x)^p$ sayısının pozitif $q$. dereceden kökünü $(1 + x)^{p/q}$ ile gösteririz.

::: theorem thm:binomial-series (Binom serisi)
$\alpha = p/q$ rasyonel olsun; $p$ ve $q \ge 1$ tam sayı olsun. O zaman
$$ (1 + x)^{\alpha} = \sum_{n=0}^\infty \binom{\alpha}{n} x^n \qquad\text{şu değerler için: } |x| < 1 . $$ {#eq:ps-binomial}
:::

::: proof
$\alpha$ bir doğal sayı ise bu, binom teoremidir. Değilse $B(x)$, serinin $(-1, 1)$ üzerindeki toplamı olsun. Bu toplam @lem:ps-binomial-radius ile vardır.

Adım 1: $(1 + x) B'(x) = \alpha B(x)$. @thm:power-series-differentiable ile $B'(x) = \sum_{n \ge 0} (n + 1) \binom{\alpha}{n+1} x^n$ ve $x B'(x) = \sum_{n \ge 0} n \binom{\alpha}{n} x^n$ olur. İki seriyi toplayın. $x^n$ katsayısı şudur:
$$ (n + 1) \binom{\alpha}{n+1} + n \binom{\alpha}{n} = (\alpha - n) \binom{\alpha}{n} + n \binom{\alpha}{n} = \alpha \binom{\alpha}{n} , $$
burada tanımdan gelen $(n + 1)\binom{\alpha}{n+1} = (\alpha - n)\binom{\alpha}{n}$ eşitliğini kullandık.

Adım 2: $B(x)^q = (1 + x)^p$. $(-1, 1)$ üzerinde $u(x) = B(x)^q (1 + x)^{-p}$ olsun. Tam sayı üslü $(1 + x)^{-p}$ kuvvetinin türevi $-p(1 + x)^{-p-1}$'dir; bu, @thm:derivative-rules ve $-p < 0$ olduğunda bölüm kuralıyla bulunur. Çarpım kuralı, zincir kuralı (@thm:chain-rule) ve Adım 1 ile şunu buluruz:
$$ u'(x) = B(x)^{q-1} (1 + x)^{-p-1} \bigl( q (1 + x) B'(x) - p B(x) \bigr) = B(x)^{q-1} (1 + x)^{-p-1} (q\alpha - p) B(x) = 0 , $$
burada $q\alpha = p$ olduğunu kullandık. @prop:zero-derivative-constant ile $u$, $(-1, 1)$ üzerinde sabittir ve $u(0) = B(0)^q = 1$'dir. Demek ki $B(x)^q = (1 + x)^p$ olur.

Adım 3: $B(x) > 0$. $(1 + x)^p > 0$ olduğundan Adım 2, $(-1, 1)$ üzerinde $B(x) \ne 0$ olduğunu verir. $B$ fonksiyonu @thm:ps-uniform ile süreklidir ve $B(0) = 1 > 0$'dır. Bir $x$ için $B(x) < 0$ olsaydı @thm:intermediate-value, 0 ile $x$ arasında $B$'nin bir sıfırını verirdi. Bu yüzden $B(x) > 0$'dır ve $B(x)$, $(1 + x)^p$ sayısının pozitif $q$. dereceden köküdür.
:::

::: lean thm:binomial-series
:::

Teorem her gerçek $\alpha$ için geçerlidir; burada $(1 + x)^\alpha$, Bölüm 16'daki gerçek üslü kuvvettir ve aynı ispat $u(x) = B(x)(1 + x)^{-\alpha}$ ile orada da işler. @fig:ps-binomial, $\alpha = \frac12$ için kısmi toplamları çizer.

::: figure fig:ps-binomial {fig=n1-binomial-series width=1}
$\sqrt{1 + x}$ için binom serisi. 1, 2, 5 ve 10. dereceden kısmi toplamlar $(-1, 1)$ üzerinde $\sqrt{1 + x}$'e yaklaşır; grafiğin düşey teğetli olduğu $x = -1$ yakınında yavaş yaklaşır. $x > 1$ için fonksiyondan uzaklaşıp salınırlar, oysa fonksiyon orada pürüzsüzdür.
:::

::: example ex:ps-sqrt2 (2'nin karekökü)
$x = 1$ noktasında $\sqrt 2$ için seri yavaş yakınsar. Daha iyi bir başlangıç $2 = \frac{49}{25} \cdot \frac{50}{49}$ yazmaktır. Bu şunu verir:
$$ \sqrt 2 = \frac75 \sqrt{1 + \tfrac{1}{49}} = \frac75 \Bigl(1 + \frac{1}{2 \cdot 49} - \frac{1}{8 \cdot 49^2} + \frac{1}{16 \cdot 49^3} - \cdots\Bigr) . $$
$n = 1$'den itibaren terimlerin işareti sırayla değişir ve mutlak değerleri azalır, çünkü iki terimin oranı $\frac{|1/2 - n|}{n + 1} \cdot \frac{1}{49} < 1$'dir. Bu yüzden @thm:alternating-series-test ile $n$. dereceden terimden sonraki hata, en çok bir sonraki terimin mutlak değerinin $\frac75$ katıdır.

| $n$ | $\frac75 S_n$ | hata | sınır |
| --- | --- | --- | --- |
| 1 | $1.414285714\dots$ | $7.2 \times 10^{-5}$ | $7.3 \times 10^{-5}$ |
| 2 | $1.414212827\dots$ | $7.3 \times 10^{-7}$ | $7.4 \times 10^{-7}$ |
| 3 | $1.414213571\dots$ | $9.4 \times 10^{-9}$ | $9.5 \times 10^{-9}$ |
| 4 | $1.414213562\dots$ | $1.3 \times 10^{-10}$ | $1.4 \times 10^{-10}$ |

Her terim yaklaşık iki basamak kazandırır, çünkü her terimde bir $\frac{1}{49}$ çarpanı daha vardır.
:::

$\alpha$ bir doğal sayı değilse seri, @lem:ps-binomial-radius ile $[-1, 1]$ dışında ıraksar; oysa $(1 + x)^\alpha$ bütün $x > -1$ için pürüzsüzdür. Büyük bir sayının kökünü bulmak için önce sayıyı 1'e yakın olacak biçimde ölçekleyin, @ex:ps-sqrt2 içindeki gibi.

::: pitfall pit:ps-binomial-coefficient
$\alpha$ bir doğal sayı değilse $\binom{\alpha}{n}$ bir alt küme sayısı değildir ve negatif olabilir. Bunu faktöriyellerle değil, $\binom{\alpha}{n+1} = \binom{\alpha}{n} \frac{\alpha - n}{n + 1}$ kuralıyla hesaplayın.
:::

::: check chk:ps-binomial
1. $(1 + x)^{1/3}$ için binom serisinin ilk dört terimini yazın.
2. $(1 + x)^{-1/2}$ serisini kullanarak $1/\sqrt{1 - x^2}$ için bir kuvvet serisinin ilk üç terimini verin.
3. $\sqrt{1 + x}$ serisi neden $x = 9$ noktasında $\sqrt{10}$'u vermez? $\sqrt{10}$'u nasıl yeniden yazarsanız seri onu verir?
:::
