---
title: Sıfırlar
source: content/N23-special-functions-asymptotics-approximation/08-orthogonal-polynomials/03-opol-zeros.md
source_hash: "047fd3ff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Gerçek, basit ve iç içe

@fig:opol-interlacing ilk sekiz Legendre polinomunun sıfırlarını gösteriyor. Hepsi gerçek ve farklıdır ve $(-1, 1)$'in içindedir. Bir satırdaki sıfırlar, sonraki satırdaki sıfırları birbirinden ayırır. Bu, bütün ölçüler için geçerlidir.

::: figure fig:opol-interlacing {fig=n23-opol-interlacing width=0.9}
Legendre ağırlığı için $p_1, \dots, p_8$'in sıfırları, her derece için bir satır. Bir satırın yan yana iki noktası arasında, önceki satırın tam olarak bir noktası vardır.
:::

$I$, $\mu$'nün desteğini içeren en küçük kapalı aralık olsun. Sınırlı, bir yarı doğru ya da $\mathbb{R}$ olabilir. Destek sonsuzdur, dolayısıyla $I$'nın iç noktaları vardır.

::: theorem thm:opol-zeros (Ortonormal polinomların sıfırları) {lean="none: Mathlib has no orthogonal polynomials of a measure"}
$n \ge 1$ olsun.

1. $p_n$ polinomunun $n$ farklı gerçek sıfırı vardır. Hepsi basittir ve $I$'nın iç bölgesindedir.
2. $p_{n+1}$'in yan yana iki sıfırı arasında $p_n$'nin tam olarak bir sıfırı vardır.
:::

::: proof
*Madde 1.* $y_1 < \dots < y_m$, $I$'nın iç bölgesinde $p_n$'nin işaret değiştirdiği noktalar olsun. $m < n$ olduğunu varsayalım. $q(x) = (x - y_1) \cdots (x - y_m)$ olsun; $m = 0$ için $q = 1$'dir. O zaman $p_n q$, $I$'nın iç bölgesinde ve süreklilik gereğince $I$ içinde işaret değiştirmez. $q$'nun derecesi $n$'den küçük olduğundan $\int p_n q \, d\mu = 0$'dır. Demek ki $\mu$'ye göre hemen her yerde $p_n q = 0$'dır (@prop:lint-zero-ae) ve @sec:opol-recurrence kısmındaki gibi $p_n q$ destek üzerinde 0'dır. Bu sonsuz bir kümedir, dolayısıyla $p_n q = 0$'dır ve bu yanlıştır. Demek ki $m \ge n$'dir. $n$. dereceden bir polinomun en çok $n$ sıfırı vardır, dolayısıyla $m = n$'dir ve bütün sıfırlar basittir.

*Madde 2.* @eq:opol-cd-diagonal ve $p_0^2 > 0$ gereğince bütün gerçek $x$'ler için
$$ p_{n+1}'(x) \, p_n(x) - p_n'(x) \, p_{n+1}(x) > 0 . $$ {#eq:opol-wronskian}
$p_{n+1}$'in bir sıfırında bu, $p_{n+1}' \, p_n > 0$ verir. $x < x'$, $p_{n+1}$'in yan yana iki sıfırı olsun. Sıfırlar basittir, dolayısıyla $p_{n+1}'(x)$ ile $p_{n+1}'(x')$'nün işaretleri farklıdır. Demek ki $p_n(x)$ ile $p_n(x')$'nün işaretleri de farklıdır ve $p_n$'nin $(x, x')$ içinde bir sıfırı vardır. Böyle $n$ aralık vardır ve $p_n$'nin $n$ sıfırı vardır. Demek ki her aralıkta tam olarak bir sıfır vardır.
:::

Desteğin bir boşluğu varsa sıfırlar neredeyse ondan kaçınır.

::: example ex:opol-gap (Boşluklu bir ölçü)
$\mu((c, d)) = 0$ olsun. O zaman $p_n$'nin $(c, d)$ içinde en çok bir sıfırı vardır. Çünkü $x_1 < x_2$, $(c, d)$ içinde iki sıfır ve $q = p_n/((x - x_1)(x - x_2))$ olsun. Bu, $n - 2$. dereceden bir polinomdur, dolayısıyla
$$ 0 = \int p_n \, q \, d\mu = \int (x - x_1)(x - x_2) \, q(x)^2 \, d\mu(x) . $$
Ama $(c, d)$'nin dışındaki bütün $x$'ler için $(x - x_1)(x - x_2) > 0$'dır, dolayısıyla integral pozitiftir. Bu bir çelişkidir.

Şimdi $\mu$, $[-2, -1] \cup [1, 2]$ üzerinde $dx$ olsun. Ölçü simetriktir. Demek ki $p_n$'nin sıfırları simetriktir (@exr:opol-symmetric); $n$ tek sayı ise $p_n$'nin 0 sıfırı vardır, $n$ çift sayı ise boşlukta hiç sıfırı yoktur. $p_4$'ün sıfırları $\pm 1.24815$ ve $\pm 1.81870$, $p_5$'in sıfırları $0$, $\pm 1.31058$ ve $\pm 1.84886$'dır. İndirgeme bağıntısının sayıları $b_n = 0$ ve şunlardır:
$$ a_1, \dots, a_6 = 1.52753, \; 0.56904, \; 1.48607, \; 0.51995, \; 1.49503, \; 0.50846 . $$
Legendre ağırlığındakinin tersine, bunlar tek bir limite yakınsamaz. İndisi $n$ tek sayı olanlar $\frac32$'ye, ötekiler $\frac12$'ye yaklaşır. 2 periyodu boşluğun izidir.
:::

## Üç köşegenli Jacobi matrisi

$n = 0, 1, 2, \dots$ için indirgeme bağıntısı bir doğrusal denklem sistemidir. Matrisi simetriktir ve üç köşegeni vardır. $n \ge 1$ için $n \times n$ boyutlu şu matrise, $\mu$'nün **üç köşegenli Jacobi matrisi** (Jacobi matrix) denir:
$$ J_n = \begin{pmatrix} b_0 & a_1 & & & \\ a_1 & b_1 & a_2 & & \\ & a_2 & b_2 & \ddots & \\ & & \ddots & \ddots & a_{n-1} \\ & & & a_{n-1} & b_{n-1} \end{pmatrix} . $$ {#eq:opol-jacobi-matrix}
Bu, aynı adı taşıyan kısmi türevler matrisi değildir. Sayı yazılmamış bütün yerler 0'dır. @fig:opol-matrix matrislerin birbirinin içinde nasıl durduğunu gösteriyor: $J_{n+1}$'in ilk $n$ satırı ve sütunu $J_n$'dir.

::: figure fig:opol-matrix {fig=n23-opol-matrix width=0.55}
$J_5$ üç köşegenli Jacobi matrisi. $J_2$, $J_3$ ve $J_4$ blokları sol üst köşesinde durur. Üç köşegenin dışındaki bütün yerler 0'dır.
:::

::: proposition prop:opol-jacobi-matrix (Sıfırlar özdeğerlerdir) {lean="none: Mathlib has no orthogonal polynomials of a measure"}
$n \ge 1$ ve $v(x) = (p_0(x), p_1(x), \dots, p_{n-1}(x))^T$ olsun. $e_n$, standart tabanın son vektörü olsun.

1. Bütün karmaşık $x$'ler için $J_n v(x) = x \, v(x) - a_n \, p_n(x) \, e_n$'dir.
2. $J_n$'nin özdeğerleri $p_n$'nin $n$ sıfırıdır. $x_k$ sıfırının özuzayının boyutu 1'dir ve onu $v(x_k)$ gerer. Bu vektörün uzunluğu $|v(x_k)|^2 = K_n(x_k, x_k) = 1/\lambda_n(x_k)$'yi sağlar.
3. $p_n(x) = \kappa_n \det(x I - J_n)$'dir.
:::

::: proof
$j < n - 1$ için $J_n v(x)$ vektörünün $j + 1$ numaralı satırı $a_j \, p_{j-1} + b_j \, p_j + a_{j+1} \, p_{j+1}$'dir ve bu, $x \, p_j$'dir. Son satırda $a_n \, p_n$ terimi eksiktir. Bu, 1. maddedir. $p_n(x_k) = 0$ ise $J_n v(x_k) = x_k \, v(x_k)$'dir ve ilk girdisi $p_0 > 0$ olduğundan $v(x_k) \ne 0$'dır. Demek ki $n$ farklı sıfır birer özdeğerdir. $n \times n$ boyutlu bir matrisin en çok $n$ özdeğeri vardır, dolayısıyla hepsi bunlardır ve her özuzayın boyutu 1'dir (@cor:distinct-eigenvalues). Uzunluk, $K_n$'nin tanımıdır. 3. maddede hem $p_n/\kappa_n$ hem $\det(x I - J_n)$, baş katsayısı 1 olan ve aynı $n$ sıfırı bulunan $n$. dereceden polinomlardır (@thm:eigenvalue-root).
:::

::: example ex:opol-three-nodes (Üç düğüm)
Legendre ağırlığı ve $n = 3$ için @eq:opol-legendre-ab şunu verir:
$$ J_3 = \begin{pmatrix} 0 & 0.5773502692 & 0 \\ 0.5773502692 & 0 & 0.5163977795 \\ 0 & 0.5163977795 & 0 \end{pmatrix} . $$
Karakteristik polinomu $x^3 - (a_1^2 + a_2^2) \, x = x^3 - \big( \frac13 + \frac{4}{15} \big) x = x^3 - \frac35 x$'tir. Bu, @sec:opol-opening kısmındaki $q$ polinomudur ve özdeğerler $0$ ve $\pm 0.7745966692$'dir. 0 özdeğeri için bir özvektör $(1, 0, -\frac{a_1}{a_2})^T$'dir ve uzunluğunun karesi $1 + \frac{5}{4} = \frac94$'tür. $\pm 0.7745966692$ için $(1, \pm\frac{3}{\sqrt5}, \frac{2}{\sqrt5})^T$'yi buluruz ve uzunluğunun karesi $1 + \frac95 + \frac45 = \frac{18}{5}$'tir. Uzunlukların bu karelerine geri döneceğiz: terslerinin iki katı $\frac89$ ve $\frac59$ ağırlıklarıdır.
:::

$a_n$ ve $b_n$ sayıları, polinomların söylüyor göründüğünden daha fazlasını söyler. $p_0, p_1, p_2, \dots$ vektörleri $L^2(\mu)$ içinde bir ortonormal sistemdir ve blokları $J_n$ olan sonsuz matris, $f \mapsto x f$ dönüşümünün matrisidir. @sec:opol-favard kısmında matristen ölçüye geri gideriz.

## Sıfırlar ne kadar sıktır

@fig:opol-interlacing resminde sıfırlar uçların yakınında sıkışır. $x = \cos\theta$ olan $\theta$ açısına göre ise neredeyse eşit aralıklıdır. Sturm karşılaştırma teoremi bunun yarısını ispatlar.

::: proposition prop:opol-legendre-spacing ($P_n$'nin sıfırlarının aralıkları) {lean="none: Mathlib has no comparison theorem of Sturm"}
$n \ge 2$ olsun ve $0 < \theta_1 < \dots < \theta_n < \pi$, $P_n(\cos\theta_k) = 0$ olan açılar olsun. O zaman
$$ \theta_{k+1} - \theta_k < \frac{\pi}{n + \frac12} \qquad (1 \le k \le n - 1) . $$ {#eq:opol-spacing}
:::

::: proof
$y(\theta) = P_n(\cos\theta)$ olsun. @eq:frob-legendre-selfadjoint içindeki $((1 - x^2) P_n')' + n(n+1) P_n = 0$ denklemi $y'' + \cot\theta \; y' + n(n+1) \, y = 0$ olur. Birinci türevi yok etmek için $u(\theta) = \sqrt{\sin\theta} \; y(\theta)$ koyarız. Bir hesap şunu verir:
$$ u'' + \Big( \big( n + \tfrac12 \big)^2 + \frac{1}{4 \sin^2\theta} \Big) u = 0 \qquad (0 < \theta < \pi) . $$ {#eq:opol-legendre-angle}
$u$'nun $(0, \pi)$ içindeki sıfırları $\theta_k$ açılarıdır. $N = n + \frac12$ olsun. $\sin(N(\theta - \theta_k))$ fonksiyonu $v'' + N^2 v = 0$'ı çözer ve $\theta_k$ ile $\theta_k + \frac\pi N$ onun ardışık sıfırlarıdır.

$\theta_{k+1} - \theta_k \ge \frac\pi N$ olduğunu varsayalım. O zaman iki sıfır da $(0, \pi)$ içindedir. @eq:opol-legendre-angle içindeki katsayı her yerde $N^2$'den büyüktür. @thm:strm-comparison gereğince $u$ fonksiyonunun $(\theta_k, \theta_k + \frac\pi N)$ açık aralığında bir sıfırı vardır. Bu aralık, $u$'nun hiç sıfırının olmadığı $(\theta_k, \theta_{k+1})$ aralığının içindedir. Bu bir çelişkidir.
:::

$n = 8$ için sınır $\frac{\pi}{8.5} = 0.369599$'dur. Açıların aralarındaki uzaklıklar, uçlardaki $0.366280$ ile ortadaki $0.368958$ arasındadır, dolayısıyla sınıra neredeyse ulaşılır. $x$'e göre uzaklıklar o zaman yaklaşık $\frac{\pi}{n} \sqrt{1 - x^2}$'dir. $\pi \sqrt{1 - x^2}$ fonksiyonu, @fig:opol-christoffel resmindeki $n \, \lambda_n(x)$'in de limitidir ve @sec:opol-quadrature bunun nedenini açıklar.

::: check chk:opol-zeros
1. $p_1$'in sıfırı hangi sayıdır? $b_0 = b_1 = 0$ ise $p_2$'nin sıfırları hangi sayılardır?
2. $p_n$ ile $p_{n+1}$'in ortak bir sıfırı olabilir mi?
3. $\mu$'nün desteği $\{1, \frac12, \frac13, \dots\} \cup \{0\}$ kümesi olsun. $p_n$'nin sıfırları nerededir? Bunların ikisi $\frac13$ ile $\frac12$ arasında bulunabilir mi?
:::
