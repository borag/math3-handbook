---
title: Eyer noktası sınırı
source: content/D2-combinatorics/11-coefficient-asymptotics/04-acf-saddle-bound.md
source_hash: "43088ec2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$e^z$ serisinin hiçbir tekilliği yoktur ve @sec:acf-poles içindeki yöntemler $1/n!$ hakkında hiçbir şey söylemez. Yine de basit bir eşitsizlik, negatif olmayan katsayılı bütün seriler ve bütün $n$ değerleri için iyi sınırlar verir.

::: theorem thm:acf-saddle-bound (Eyer noktası sınırı)
Bütün $n$ için $a_n \ge 0$ olsun ve $A(r) = \sum a_k r^k$ serisi $0 < r < R$ için yakınsasın. O zaman her $n$ için ve $0 < r < R$ koşulunu sağlayan her $r$ için şu eşitsizlik geçerlidir:
$$ a_n \le \frac{A(r)}{r^n} . $$ {#eq:acf-saddle-bound}
:::

::: proof
$A(r)$ serisinin bütün terimleri negatif değildir, bu yüzden terimlerden biri toplamdan büyük olamaz: $a_n r^n \le A(r)$.
:::

::: lean thm:acf-saddle-bound
:::

Sınır her $r$ için geçerlidir. En iyi sınır, $A(r)/r^n$ ifadesini ya da onun logaritması olan $\log A(r) - n \log r$ ifadesini en küçük yapar. Minimumda türev 0'dır ve bu şu denklemi verir:
$$ a(r) = n , \qquad\text{burada}\quad a(r) = \frac{r A'(r)}{A(r)} . $$ {#eq:acf-saddle-equation}

::: definition def:acf-saddle-point (Eyer noktası)
$a_n \ge 0$ olsun ve $A$ serisinin sıfırdan farklı en az iki katsayısı olsun. $A(r)/r^n$ ifadesinin [eyer noktası]{.idx}, varsa, @eq:acf-saddle-equation denkleminin $(0, R)$ aralığındaki $r = r_n$ çözümüdür. $a_n \le A(r_n)/r_n^n$ sınırına **eyer noktası sınırı** (saddle point bound) denir.
:::

::: lean def:acf-saddle-point
:::

Bu ad karmaşık düzlemden gelir: orada $r_n$, $\lvert A(z) / z^n \rvert$ yüzeyinin bir eyer noktasıdır. Bu yüzey @sec:acf-saddle-point kısmında gösterilir. Çözüm varsa tektir. $p_k = a_k r^k / A(r)$ yazın: bu sayılar negatif değildir ve toplamları 1'dir. $a(r) = \sum k \, p_k$ ise bu ağırlıklarla $k$'nin ortalamasıdır. Türevi şunu sağlar:
$$ b(r) = r \, a'(r) = \sum_k k^2 p_k - \Bigl( \sum_k k \, p_k \Bigr)^2 , $$ {#eq:acf-saddle-variance}
Bu, $k$'nin varyansıdır ve $a_k$ katsayılarından ikisi sıfırdan farklıysa pozitiftir. Demek ki $a(r)$ artandır ve $a(r) = n$ denkleminin en çok bir çözümü vardır. $b(r)$ fonksiyonu @sec:acf-saddle-point kısmında yeniden karşımıza çıkar.

::: example ex:acf-factorial-bound (Faktöriyel)
$A(r) = e^r$ için sınır, bütün $r > 0$ değerlerinde $1/n! \le e^r / r^n$ olduğunu söyler. Burada $a(r) = r$ olur, eyer noktası $r = n$'dir ve en iyi sınır $n! \ge (n/e)^n$ olur. @fig:acf-saddle-bound içindeki resim, $e^r / r^5$ fonksiyonunu ve $r = 5$ noktasındaki $e^5/5^5 \approx 0.0475$ minimumunu, $1/5! \approx 0.0083$ ile karşılaştırarak gösterir. Sınır gerçek değerin $5.70$ katıdır. Genel olarak Stirling formülüne göre bu kat, $\sqrt{2\pi n}$'ye yakındır. Minimum alınmazsa sınır çok daha kötü olur: $r = 1$ için $1/n! \le e$ elde edilir.
:::

::: figure fig:acf-saddle-bound {fig=d2-acf-saddle-bound width=0.9}
$1/5! = 1/120$ için $e^r / r^5$ sınırının $r$'ye göre grafiği, logaritmik ölçekte. Her $r > 0$ bir üst sınır verir ve en iyisi renkli gösterilen $r = 5$ eyer noktasındadır. Kesikli çizgi gerçek değer olan $1/120$'dir.
:::

Eyer noktası sınırı bir tekillik gerektirmez, bu yüzden hızlı büyüyen sayımların üstel üreteç fonksiyonlarına uygulanabilir.

::: proposition prop:acf-bell-bound (Bell sayıları için bir sınır) {lean="none: needs the Bell series `exp(e^x - 1)`, not in Mathlib"}
$r_n$, $r e^r = n$ denkleminin pozitif çözümü olsun. O zaman şu eşitsizlik geçerlidir:
$$ B_n \le n! \, \frac{e^{e^{r_n} - 1}}{r_n^n} = n! \, \frac{e^{n/r_n - 1}}{r_n^n} . $$
Özel olarak $B_n / n!$ dizisinin büyüme hızı 0'dır.
:::

::: proof
@eq:lbl-bell-egf gereğince $\sum B_n r^n / n! = e^{e^r - 1}$ olur ve katsayılar negatif değildir. Burada $a(r) = r e^r$ olduğundan eyer noktası $r e^r = n$ denklemini çözer ve o zaman $e^r = n/r$ olur. @thm:acf-saddle-bound sınırı verir. $B_n/n! \le e^{e^r - 1} r^{-n}$ sınırı her sabit $r > 0$ için geçerli olduğundan, $B_n / n!$ dizisinin büyüme hızı her $r$ için en çok $1/r$'dir, yani 0'dır.
:::

$n = 10$ için $r_{10} \approx 1.7455$ olur ve sınır, $B_{10} = 115\,975$ değerinin yaklaşık $13.5$ katıdır. $n = 100$ için sınır, $B_{100}$ değerinin yaklaşık $52.7$ katıdır. Oran $\sqrt{2\pi n (1 + r_n)}$'ye yakındır ve bu, $\sqrt{n \log n}$ gibi büyür. @sec:acf-saddle-point bu oranı ortadan kaldırır.

## Bölüntü sayıları

Bölüntülerin üreteç fonksiyonu olan $P(x) = \prod_{m \ge 1} 1/(1 - x^m)$ (@eq:ptid-euler-product), $0 \le r < 1$ için yakınsar ve katsayıları negatif değildir. Logaritması basit terimlerin toplamıdır:
$$ \log P(r) = \sum_{m \ge 1} \log \frac{1}{1 - r^m} = \sum_{m \ge 1} \sum_{k \ge 1} \frac{r^{mk}}{k} = \sum_{k \ge 1} \frac{1}{k} \, \frac{r^k}{1 - r^k} . $$ {#eq:acf-log-partitions}
Çift toplamın terimleri negatif değildir, bu yüzden toplama sırasının önemi yoktur.

::: proposition prop:acf-partition-bound (Bölüntüler için bir üst sınır) {lean="none: needs the bound of `log` of the Euler product by `ζ(2)`, long"}
Bütün $n \ge 1$ için,
$$ p(n) \le e^{\pi \sqrt{2n/3}} . $$
:::

::: proof
$0 < r < 1$ ve $k \ge 1$ için $1 - r^k = (1 - r)(1 + r + \dots + r^{k-1}) \ge (1 - r) \, k \, r^{k-1}$ olur, çünkü $k$ teriminin her biri en az $r^{k-1}$'dir. Böylece $r^k / (1 - r^k) \le r / \bigl(k (1 - r)\bigr)$ olur ve @eq:acf-log-partitions şunu verir:
$$ \log P(r) \le \frac{r}{1 - r} \sum_{k \ge 1} \frac{1}{k^2} = \frac{\pi^2}{6} \, \frac{r}{1 - r} , $$
burada Euler toplamı $\sum 1/k^2 = \pi^2/6$ kullanıldı. $t > 0$ için $r = e^{-t}$ alın. O zaman $r/(1 - r) = 1/(e^t - 1) \le 1/t$ olur, yani $\log P(e^{-t}) \le \pi^2 / (6t)$. @thm:acf-saddle-bound gereğince şu eşitsizlik geçerlidir:
$$ \log p(n) \le \log P(e^{-t}) + n t \le \frac{\pi^2}{6t} + n t . $$
Sağ taraf $t = \pi / \sqrt{6n}$ değerinde en küçüktür. Orada iki terim de $\pi \sqrt{n/6}$'ye eşittir ve toplamları $2\pi\sqrt{n/6} = \pi \sqrt{2n/3}$ olur.
:::

İspat, $P(r)/r^n$ ifadesinin kesin eyer noktasını kullanmaz, daha basit olan $e^{\pi^2/(6t) + nt}$ sınırının eyer noktasını kullanır. $n = 100$ için sınır $e^{25.65} \approx 1.4 \cdot 10^{11}$ olur, oysa $p(100) = 190\,569\,292$'dir. Üs doğrudur: @sec:acf-partitions, $\log p(n) \sim \pi \sqrt{2n/3}$ olduğunu gösterir, yani sınırın gerçek değere oranı, $\varepsilon > 0$ ne olursa olsun $e^{\varepsilon \sqrt n}$'den daha yavaş büyür.

::: check chk:acf-saddle-bound
1. $(1 + x)^{2n}$ ifadesinde $x^n$ katsayısı için eyer noktası sınırını bulun ve $n = 5$ için $\binom{2n}{n}$ ile karşılaştırın.
2. $A(r) = 1/(1 - r)$ için $a(r)$ ve eyer noktası nedir? Sınır ne verir?
3. Bell sayıları için $n = 3$ iken $r_n$ değerini iki basamak doğrulukla bulun ve $B_3 = 5$ için sınırı bulun.
:::
