---
title: Kuyruğu aynı olan iki sayı
source: content/T8-diophantine-approximation/02-continued-fractions-revisited/01-dcfr-opening.md
source_hash: "92a701fa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sqrt2$ ve $\frac{3+\sqrt2}{7}$ sayılarının kısmi bölümleri şunlardır:
$$ \sqrt2 = [1; 2, 2, 2, 2, \dots], \qquad \frac{3+\sqrt2}{7} = [0; 1, 1, 1, 2, 2, 2, \dots] . $$
Bir yerden sonra iki liste aynıdır (@fig:dcfr-tails). Bunu açılımlar olmadan nasıl görürüz? Cevap, iki sayı arasında tam sayı katsayılı bir bağıntıdır.

## Matris çarpımları

$\xi$ irrasyonel olsun; kısmi bölümleri $a_0, a_1, \dots$, yakınsayanları $p_n/q_n$ ve tam bölümleri $x_n = [a_n; a_{n+1}, \dots]$ olsun. O hâlde $x_0 = \xi$ olur (@sec:cfr-finite). T1'deki yineleme, determinantı $-1$ olan matrislerin bir çarpımıdır (@thm:cfr-recurrence):
$$ \begin{pmatrix} a_0 & 1 \\ 1 & 0 \end{pmatrix}\begin{pmatrix} a_1 & 1 \\ 1 & 0 \end{pmatrix}\cdots\begin{pmatrix} a_n & 1 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} p_n & p_{n-1} \\ q_n & q_{n-1} \end{pmatrix}, \qquad \xi = \frac{p_n x_{n+1} + p_{n-1}}{q_n x_{n+1} + q_{n-1}} . $$ {#eq:dcfr-matrix}
Satırları $(a, b)$ ve $(c, d)$ olan bir matris, bir irrasyonel $x$ sayısına $x \mapsto \frac{ax+b}{cx+d}$ ile etki eder. Payda $0$ değildir, çünkü $x$ irrasyoneldir ve $(c, d) \neq (0, 0)$ olur. Matrislerin bir çarpımı, bileşke olarak etki eder.

::: definition def:dcfr-equivalent (Denk sayılar)
$\xi$ ve $\eta$ iki irrasyonel gerçek sayı olsun. $\eta = \frac{a\xi + b}{c\xi + d}$ eşitliği, $a, b, c, d$ tam sayı ve $ad - bc = \pm1$ olmak üzere en az bir dörtlü için sağlanıyorsa bu iki sayıya denk denir.
:::

Determinantı $\pm1$ olan tam sayı matrisleri bir grup oluşturur, bu yüzden bu bir denklik bağıntısıdır. @eq:dcfr-matrix gereğince her $\xi$, bütün tam bölümlerine denktir.

::: example ex:dcfr-root-two (Birleştiren bir matris)
$\frac{3+\sqrt2}{7} = [0; 1, 1, \sqrt2]$ olur ve $0, 1, 1$ için yazılan matrislerin çarpımının satırları $(1, 1)$ ve $(2, 1)$'dir. Buna göre şu elde edilir:
$$ \frac{\sqrt2 + 1}{2\sqrt2 + 1} = \frac{(\sqrt2+1)(2\sqrt2-1)}{7} = \frac{3+\sqrt2}{7}, \qquad 1\cdot1 - 1\cdot2 = -1 . $$
İki sayı denktir.
:::

::: pitfall pit:dcfr-determinant
Katsayıların tam sayı olması yetmez. Satırları $(2, 0)$ ve $(0, 1)$ olan matris $\sqrt2$'yi $2\sqrt2 = [2; 1, 4, 1, 4, \dots]$ sayısına götürür, ama determinantı $2$'dir. Bir sonraki teorem gereğince bu iki sayı denk değildir.
:::

## Serret teoremi

::: theorem thm:dcfr-serret (Serret) {lean="none: Mathlib has no theorem about two numbers with the same tail"}
$\xi$ ve $\eta$, tam bölümleri $x_n$ ve $y_n$ olan irrasyonel gerçek sayılar olsun. Bu sayılar ancak ve ancak en az bir $m, k \geq 0$ ikilisi için $x_m = y_k$ ise denktir; yani kısmi bölümler, bir kaydırmadan sonra, bir yerden itibaren aynıdır.
:::

İspat için bir matriste bir sürekli kesri tanımamız gerekir. Bir sonraki lemma, birinci sütun ikinciden büyük olduğunda bunu yapar.

::: lemma lem:dcfr-tail (Bir matristen bir tam bölüm) {lean="none: a step of the theorem of Serret, not in Mathlib"}
$P, P', Q, Q'$ tam sayılar, $PQ' - P'Q = \pm1$ ve $Q > Q' > 0$ olsun. $x > 1$ irrasyonel ve $\eta = \frac{Px + P'}{Qx + Q'}$ olsun. O hâlde $x$, $\eta$'nın bir tam bölümüdür.
:::

::: proof
$P$ ve $Q$ sayılarının ortak böleni yoktur ve $Q \geq 2$ olur. Bu yüzden $P/Q$ bir tam sayı değildir. @prop:cfr-rational-finite gereğince bu sayının tam olarak iki sonlu açılımı vardır ve bunların uzunlukları arasındaki fark birdir. Dolayısıyla $P/Q = [b_0; b_1, \dots, b_m]$ açılımını $m \geq 1$ ve $(-1)^{m-1} = PQ' - P'Q$ olacak şekilde yazabiliriz. $b_0$ tam sayısı negatif olabilir; her $i \geq 1$ için de $b_i \geq 1$ olur.

Bu açılımın yakınsayanları $p_i/q_i$ olsun. O hâlde $p_m = P$ ve $q_m = Q$ olur, çünkü her iki kesir de en sade biçimdedir ve paydaları pozitiftir. @prop:cfr-determinant gereğince $Pq_{m-1} - p_{m-1}Q = (-1)^{m-1} = PQ' - P'Q$ olur. Bu nedenle $P(Q' - q_{m-1}) = Q(P' - p_{m-1})$ olur ve $Q$, $Q' - q_{m-1}$ farkını böler. Burada $0 < Q' < Q$ ve $0 < q_{m-1} \leq q_m = Q$ olduğundan $\lvert Q' - q_{m-1}\rvert < Q$ olur. Fark $0$'dır ve o zaman $P' = p_{m-1}$ de olur. @thm:cfr-recurrence gereğince $\eta = \frac{p_m x + p_{m-1}}{q_m x + q_{m-1}} = [b_0; b_1, \dots, b_m, x]$ olur. $x > 1$ sayısının yerine kendi sonsuz açılımını koyun; bu açılımın ilk kısmi bölümü en az $1$'dir. Bu, $\eta$'nın sonsuz bir açılımıdır ve bir irrasyonel sayının yalnız bir sonsuz açılımı vardır (@sec:cfr-infinite). Demek ki $x$, $\eta$'nın indisi $m + 1$ olan tam bölümüdür.
:::

Şimdi @thm:dcfr-serret için ispatı verelim. Plan şudur. $\eta$'yı $\xi$'nin bir $x_{n+1}$ tam bölümüyle yazarız, büyük $n$ için yeni matrise bakarız ve birinci sütununun ikinciden büyük olduğunu görürüz.

::: proof
Önce $x_m = y_k$ olduğunu varsayalım. @eq:dcfr-matrix gereğince $\xi$, $x_m$'ye denktir ve $\eta$, $y_k$'ye denktir. Bu yüzden $\xi$ ve $\eta$ denktir. ($m = 0$ için ispatlanacak bir şey yoktur, çünkü $x_0 = \xi$ olur.)

Şimdi $\eta = \frac{a\xi+b}{c\xi+d}$ ve $ad - bc = \pm1$ olsun. $c\xi + d < 0$ ise dört tam sayının hepsinin işaretini değiştiririz. Bu yüzden $c\xi + d > 0$ olduğunu varsayabiliriz. $n \geq 2$ için @eq:dcfr-matrix eşitliğini yerine koyalım:
$$ \eta = \frac{P x_{n+1} + P'}{Q x_{n+1} + Q'}, \qquad Q = cp_n + dq_n, \quad Q' = cp_{n-1} + dq_{n-1}, $$
burada $P = ap_n + bq_n$ ve $P' = ap_{n-1} + bq_{n-1}$ olur. $PQ' - P'Q$ determinantı, $\pm1$ olan iki determinantın çarpımıdır. $Q$ ile $Q'$'yü karşılaştıralım. Şu eşitlikler geçerlidir:
$$ Q = q_n(c\xi + d) + c\,(p_n - q_n\xi), \qquad Q' = q_{n-1}(c\xi+d) + c\,(p_{n-1} - q_{n-1}\xi) $$
ve $p_n - q_n\xi \to 0$ olur (@thm:cfr-error); bu yüzden $Q' \to \infty$ elde ederiz. $Q - Q'$ farkı, $(q_n - q_{n-1})(c\xi + d)$ ile $0$'a yakınsayan bir terimin toplamıdır. $q_n - q_{n-1} \geq q_{n-2}$ olduğundan $Q - Q' \to \infty$ da olur. Büyük $n$ için $Q > Q' > 0$ olur ve $x_{n+1} > 1$ irrasyoneldir. @lem:dcfr-tail gereğince $x_{n+1}$ sayısı $\eta$'nın bir tam bölümüdür.
:::

## Aynı resim başka bir tabanda

T1'de $\xi$'nin yakınsayanları, $y = \xi x$ doğrusunun iki tarafındaki iki çokgenin, yani yelkenlerin köşeleridir (@fig:cfr-lattice-sail). Determinantı $\pm1$ olan bir matris, $\mathbb{Z}^2$ kafesini kendisine, $\xi$'nin doğrusunu da $\eta$'nın doğrusuna götürür (@fig:dcfr-geodesic).

::: figure fig:dcfr-geodesic {fig=t8-dcfr-geodesic width=1.0}
Eğimleri $\sqrt2$ ve $\frac{3+\sqrt2}{7}$ olan doğrular, $(q_n, p_n)$ noktaları olarak yakınsayanlar ve bu noktalardan geçen iki yelken. @ex:dcfr-root-two içindeki matris, soldaki işaretli köşeleri sağdaki işaretli köşelere götürür. Sağdaki $(0, 1)$ ve $(1, 0)$ köşeleri, köşelerin görüntüsü değildir.
:::

Şekildeki dönüşüm $(q, p) \mapsto (2p + q, p + q)$ dönüşümüdür. Bu dönüşüm, $\sqrt2$'nin yelkenlerindeki $(1, 1)$, $(2, 3)$, $(5, 7)$ köşelerini $\frac{3+\sqrt2}{7}$ sayısının $(3, 2)$, $(8, 5)$, $(19, 12)$ köşelerine götürür. Bir yelkenin başlangıcı eksenlere bağlıdır ve dönüşüm eksenleri hareket ettirir. $0$'dan uzakta yelken yalnızca doğruya bağlıdır ve denk sayılar bu kısmı paylaşır.

::: check chk:dcfr-opening
1. $\sqrt2$ ile $1 + \sqrt2$'nin paylaştığı ilk tam bölümü ve bu sayıları birleştiren bir matris bulun.
2. Hangi matris $\xi$ ile $\xi + 5$'i birleştirir? Hangisi $\xi$ ile $1/\xi$'yi birleştirir?
3. @lem:dcfr-tail için verilen ispat, bir rasyonel sayının iki açılımı olduğunu nerede kullanır?
:::
