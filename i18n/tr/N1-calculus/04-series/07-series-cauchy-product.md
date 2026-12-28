---
title: Serilerin çarpımı
source: content/N1-calculus/04-series/07-series-cauchy-product.md
source_hash: "44bb1e58"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu iki toplam “her terim her terimle” kuralıyla çarpılır. İki seri için ayrıca sonsuz sayıda çarpımı hangi sırayla toplayacağımıza karar vermemiz gerekir. Polinomlar bir sıra önerir. $1 + x + x^2 + \cdots$ serisini kendisiyle çarpın ve $x$'in aynı kuvvetlerini bir araya toplayın:
$$ (1 + x + x^2 + \cdots)(1 + x + x^2 + \cdots) = 1 + 2x + 3x^2 + 4x^3 + \cdots , $$
çünkü $x^n$, $k = 0, 1, \dots, n$ için $x^k \cdot x^{n-k}$ olarak, yani $n + 1$ yolla ortaya çıkar. $|x| < 1$ için sol taraf, @prop:ser-geometric gereğince $1/(1 - x)^2$'dir. Serilerin çarpımı, bir araya toplanmış çarpımların serisiyse şu sonuç çıkar:
$$ \sum_{n=0}^\infty (n + 1) x^n = \frac{1}{(1 - x)^2} \quad\text{şu değerler için: } |x| < 1 . $$
$x = \tfrac12$ için bu eşitlik $1 + \tfrac22 + \tfrac34 + \tfrac48 + \cdots = 4$ demektir ve $1, 2, 2.75, 3.25, 3.5625, \dots$ kısmi toplamları gerçekten 4'e yaklaşır. Bu kısım, iki seri de mutlak yakınsak olduğunda kuralın doğru olduğunu ispatlar.

::: definition def:cauchy-product (Cauchy çarpımı)
$\sum_{n=0}^\infty a_n$ ve $\sum_{n=0}^\infty b_n$ serilerinin **Cauchy çarpımı** (Cauchy product), terimleri şöyle olan $\sum_{n=0}^\infty c_n$ serisidir:
$$ c_n = \sum_{k=0}^{n} a_k b_{n-k} = a_0 b_n + a_1 b_{n-1} + \dots + a_n b_0 . $$
:::

::: lean def:cauchy-product
:::

Seriler burada, kuvvet serilerinde olduğu gibi $n = 0$'dan başlar. @fig:ser-cauchy-grid içindeki resim, $a_i b_j$ çarpımlarını bir ızgaranın noktaları olarak gösteriyor. $c_n$ terimi $i + j = n$ köşegenindeki noktaları toplar, $c_0 + \dots + c_N$ kısmi toplamı ise $i + j \le N$ üçgenindeki noktaları toplar.

::: figure fig:ser-cauchy-grid {fig=n1-cauchy-product-grid width=0.5}
$(i, j)$ noktası $a_i b_j$ çarpımını gösterir. Cauchy çarpımının $c_n$ terimi, $n + 1$ nokta içeren $i + j = n$ köşegeni boyunca alınan toplamdır. $c_0, \dots, c_4$ köşegenleri çizilmiştir.
:::

::: theorem thm:cauchy-product (Mutlak yakınsak serilerin Cauchy çarpımı)
$\sum_{n=0}^\infty a_n = A$ ve $\sum_{n=0}^\infty b_n = B$ mutlak yakınsak olsun. O zaman bu serilerin $\sum c_n$ Cauchy çarpımı mutlak yakınsar ve $\sum_{n=0}^\infty c_n = AB$ olur.
:::

::: proof
$A_N$, $B_N$ ve $C_N$, $N$ indisine kadar alınan kısmi toplamlar olsun; $\bar A = \sum |a_n|$ ve $\bar B = \sum |b_n|$ olsun. $A_N B_N$ çarpımı, $0 \le i, j \le N$ karesi üzerindeki $a_i b_j$ terimlerinin toplamıdır, $C_N$ ise $i + j \le N$ üçgeni üzerindeki toplamdır. Böylece $A_N B_N - C_N$, karenin $i + j > N$ olan noktaları üzerindeki toplamdır. Böyle her noktada $i > N/2$ ya da $j > N/2$ olur. Bu yüzden şu sağlanır:
$$ |A_N B_N - C_N| \le \Bigl(\sum_{i > N/2} |a_i|\Bigr) \bar B + \bar A \Bigl(\sum_{j > N/2} |b_j|\Bigr) . $$
İki kuyruk, @prop:ser-tail gereğince $N \to \infty$ iken 0'a yakınsar. @thm:limit-algebra gereğince $A_N B_N \to AB$ olduğundan $C_N \to AB$ de olur.

Mutlak yakınsaklık için, $|c_n| \le \sum_{k=0}^n |a_k| |b_{n-k}|$ olduğundan $\sum_{n=0}^N |c_n|$ en çok üçgen üzerindeki $|a_i||b_j|$ terimlerinin toplamı kadardır. Bu toplam da en çok $\bar A \bar B$'dir. @prop:ser-nonneg-bounded gereğince $\sum |c_n|$ serisi yakınsar.
:::

::: lean thm:cauchy-product
:::

::: example ex:ser-cauchy-geometric (İki geometrik seri)
$|x| < 1$ ve $|y| < 1$ için $\sum x^n$ ve $\sum y^n$ serilerinin Cauchy çarpımının terimleri $c_n = \sum_{k=0}^n x^k y^{n-k}$'dir. İki seri de mutlak yakınsaktır, bu yüzden $\sum c_n = \frac{1}{(1 - x)(1 - y)}$ olur. $y = x$ alınırsa bu, başlangıçtaki $\sum (n + 1)x^n$ serisidir ve artık ispatlanmıştır.
:::

::: example ex:ser-cauchy-exp (Üstel seri)
$E(x) = \sum_{n=0}^\infty \frac{x^n}{n!}$ olsun. Oran testi gereğince bu seri her gerçek $x$ için mutlak yakınsar. Binom teoremi gereğince $E(x)$ ve $E(y)$ serilerinin Cauchy çarpımının terimleri şöyledir:
$$ c_n = \sum_{k=0}^n \frac{x^k}{k!} \frac{y^{n-k}}{(n - k)!} = \frac{1}{n!} \sum_{k=0}^n \binom{n}{k} x^k y^{n-k} = \frac{(x + y)^n}{n!} $$
Yani $E(x)E(y) = E(x + y)$ olur. Bölüm 16'da $E$ fonksiyonu üstel fonksiyondur, yani $E(x) = e^x$ olur; bu özdeşlik de $e^x e^y = e^{x+y}$ kuralıdır.
:::

::: example ex:ser-cauchy-fails (Iraksayan bir çarpım)
$a_n = b_n = \frac{(-1)^n}{\sqrt{n + 1}}$ olsun. $\sum a_n$ serisi @thm:alternating-series-test gereğince yakınsar, ama yalnızca koşullu yakınsar. Serinin kendisiyle Cauchy çarpımının terimleri şöyledir:
$$ c_n = (-1)^n \sum_{k=0}^n \frac{1}{\sqrt{(k + 1)(n - k + 1)}} . $$
$k + 1$ ve $n - k + 1$ çarpanlarının toplamı $n + 2$'dir, bu yüzden çarpımları en çok $\bigl(\frac{n + 2}{2}\bigr)^2$'dir. Böylece $n + 1$ kesrin her biri en az $\frac{2}{n + 2}$'dir ve $|c_n| \ge \frac{2(n + 1)}{n + 2} \ge 1$ olur. Terimler 0'a yakınsamaz ve çarpım ıraksar. Mutlak yakınsaklık koşulu iki seriden birden kaldırılamaz.
:::

::: remark rem:ser-mertens
Franz Mertens 1875'te, iki seriden birinin mutlak yakınsak, ötekinin yakınsak olmasının yeterli olduğunu ispatladı: o zaman Cauchy çarpımı $AB$'ye yakınsar [@mertens1875]. Bu durumda çarpım yalnızca koşullu yakınsak olabilir. @exr:ser-mertens-check alıştırmasında bir durumu kontrol etmeniz isteniyor.
:::

::: pitfall pit:ser-product-termwise
İki serinin çarpımı, $a_n b_n$ çarpımlarının serisi değildir. $\sum \frac{1}{2^n} = 2$ için ($n = 0$'dan), $\sum \frac{1}{2^n}\cdot\frac{1}{2^n} = \sum \frac{1}{4^n}$ serisinin toplamı $\tfrac43$'tür, $4$ değil. İki toplamın çarpımı, yalnızca $i = j$ olanları değil, bütün $a_i b_j$ çarpımlarını içermelidir.
:::

::: check chk:ser-cauchy-product
1. $\sum a_n$ ve $\sum b_n$ serilerinin Cauchy çarpımı için $c_0, c_1, c_2, c_3$ terimlerini yazın.
2. $|x| < 1$ için $\sum_{n=0}^\infty x^n$ ve $\sum_{n=0}^\infty (-x)^n$ serilerinin Cauchy çarpımını bulun ve $\frac{1}{1 - x^2}$ ile kontrol edin.
3. Hangi $a_i b_j$ çarpımları $i, j \le 4$ karesinde olup $i + j \le 4$ üçgeninde değildir? Kaç tanedir?
:::
