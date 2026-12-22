---
title: Alıştırmalar
source: content/A2-advanced-linear-algebra/13-matrix-analysis/exercises.md
source_hash: "5168d0b5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:man-norms-compute {level=1}
$x = (1, -2, 2)$ ve $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ olsun.

1. $\lVert x \rVert_1$, $\lVert x \rVert_2$ ve $\lVert x \rVert_\infty$ değerlerini bulun ve @eq:man-norm-compare bağıntısını kontrol edin.
2. $\lVert A \rVert_1$, $\lVert A \rVert_2$, $\lVert A \rVert_\infty$ ve $\lVert A \rVert_F$ değerlerini bulun.
3. $\rho(A)$ değerini bulun ve dört normla karşılaştırın.
:::

::: exercise exr:man-gershgorin-compute {level=1}
$A = \begin{bmatrix} 4 & 2 & 0 \\ 0.1 & 1 & 0.1 \\ 0 & 0.2 & 0.5 \end{bmatrix}$ olsun.

1. Satır disklerini ve sütun disklerini çizin. Her satır diski kaç özdeğer içerir?
2. Bir özdeğer içeren her diskin neden gerçek bir özdeğer içerdiğini açıklayın.
3. $S = \operatorname{diag}(10, 1, 1)$ için $S^{-1} A S$ matrisinin disklerini bulun. Bu diskler en büyük özdeğer hakkında ne söylüyor?
:::

::: exercise exr:man-cond-compute {level=1}
$A = \begin{bmatrix} 7 & 10 \\ 5 & 7 \end{bmatrix}$ olsun.

1. $A^{-1}$ ve $\kappa_\infty(A)$ değerlerini bulun.
2. $Ax = b$ denklemini $b = (1, 0.7)$ ve $b = (1.01, 0.69)$ için çözün.
3. Çözümün maksimum normundaki bağıl değişimini $\kappa_\infty(A) \lVert e \rVert_\infty / \lVert b \rVert_\infty$ sınırıyla karşılaştırın.
:::

::: exercise exr:man-interlacing-check {level=1}
$A = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 2 & 1 \\ 0 & 1 & 2 \end{bmatrix}$ olsun.

1. $A$ matrisinin, baştaki $2 \times 2$ alt matrisinin ve baştaki $1 \times 1$ alt matrisinin özdeğerlerini bulun.
2. @cor:man-interlacing içindeki eşitsizlikleri kontrol edin.
3. Bunun yerine 2. satırı ve 2. sütunu silin. Eşitsizlikleri yeniden kontrol edin.
:::

::: exercise exr:man-irreducible-check {level=1}
Bu üç matrisin çizgelerini çizin. Hangileri indirgenemez, hangileri ilkeldir? İlkel olan matris için $A^m > 0$ koşulunu sağlayan en küçük $m$ değerini bulun ve Perron kökünü @cor:man-collatz-wielandt ile sınırlayın.
$$ \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{bmatrix}, \qquad \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix}, \qquad \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix} $$
:::

::: exercise exr:man-two-state-rate {level=1}
$0 < a, b \le 1$ olmak üzere $P = \begin{bmatrix} 1 - a & b \\ a & 1 - b \end{bmatrix}$ olsun.

1. $P$ matrisinin özdeğerlerini ve durağan durum $q$ vektörünü bulun.
2. Her olasılık vektörü $x$ için $P^k x - q = (1 - a - b)^k (x - q)$ olduğunu gösterin.
3. $P$, $a$ ve $b$'nin hangi değerleri için ilkeldir? $a = b = 1$ için ne olur?
:::

::: exercise exr:man-one-norm {level=2}
$\lVert A \rVert_1$ değerinin $|a_{ij}|$ terimlerinin en büyük sütun toplamı olduğunu ispatlayın. Sonra $\lVert A^* \rVert_1 = \lVert A \rVert_\infty$ olduğunu gösterin.
:::

::: exercise exr:man-frobenius {level=2}
$A$, rankı $r$ olan $m \times n$ bir matris olsun.

1. Tekil değerlerden yola çıkarak $\lVert A \rVert_2 \le \lVert A \rVert_F \le \sqrt{r} \, \lVert A \rVert_2$ eşitsizliğini ispatlayın.
2. $\lVert AB \rVert_F \le \lVert A \rVert_2 \lVert B \rVert_F$ eşitsizliğini ispatlayın.
3. $n \ge 2$ için $\lVert \cdot \rVert_F$ normunun bir operatör normu olmadığını gösterin.
:::

::: exercise exr:man-normal-powers {level=2}
$A$ normal bir matris olsun.

1. $\lVert A \rVert_2 = \rho(A)$ olduğunu, sonra da her $k \ge 1$ için $\lVert A^k \rVert_2 = \rho(A)^k$ olduğunu ispatlayın.
2. $A = \begin{bmatrix} 0.9 & 2 \\ 0 & 0.8 \end{bmatrix}$ için $k = 1$ ve $k = 2$ değerlerinde $\lVert A^k \rVert_2$ değerini bulun ve bu $A$ matrisinin neden madde 1'e uymadığını açıklayın.
:::

::: exercise exr:man-iteration {level=2}
$A = D + R$ olsun ve $D$, $A$ matrisinin köşegeni olsun. Jacobi yöntemi $Ax = b$ denklemini $x_{k+1} = D^{-1}(b - R x_k)$ ile çözer.

1. Yöntemin, @sec:man-spectral-radius içindeki $x_{k+1} = B x_k + c$ biçiminde olduğunu ve burada $B = -D^{-1} R$ olduğunu gösterin.
2. $A$ kesin olarak köşegen baskınsa $\lVert B \rVert_\infty < 1$ olduğunu ve bu yüzden yöntemin her başlangıçtan yakınsadığını gösterin.
3. $A = \begin{bmatrix} 4 & 1 \\ 1 & 3 \end{bmatrix}$ ve $b = (5, 4)$ için $x_0 = 0$ noktasından üç adım atın.
:::

::: exercise exr:man-diag-dominant {level=2}
$A$ Hermitsel ve kesin olarak köşegen baskın olsun, her $i$ için $a_{ii} > 0$ olsun. $A$ matrisinin pozitif tanımlı olduğunu ispatlamak için @thm:man-gershgorin teoremini kullanın. Karşıtı doğru mudur?
:::

::: exercise exr:man-row-sums {level=2}
$A \ge 0$ indirgenemez olsun.

1. $A$ matrisinin tüm satır toplamları $c$ ise Perron kökünün $c$ olduğunu gösterin ve Perron vektörünü bulun.
2. Madde 1'i $A^{\mathsf T}$ için kullanarak indirgenemez bir stokastik matris $P$ için $\rho(P)$ değerini bulun.
3. $\begin{bmatrix} 1 & 2 & 1 \\ 3 & 0 & 1 \\ 0 & 2 & 2 \end{bmatrix}$ matrisinin Perron kökünü karakteristik polinomu kullanmadan bulun.
:::

::: exercise exr:man-steady-exists {level=2}
$P$ indirgenemez bir stokastik matris olsun.

1. $P$ matrisinin tek bir durağan durumu olduğunu ve bunun pozitif olduğunu ispatlamak için @thm:man-perron-frobenius teoremini kullanın.
2. 4 durumlu bir döngü üzerindeki sade yürüyüşün durağan durumunu bulun ve $P^k e_1$ dizisinin yakınsamadığını gösterin.
:::

::: exercise exr:man-hilbert-digits {level=2 compute=true}
`examples/A2/cond` içindeki `Cond1Estimate` ve `Hilbert` fonksiyonlarını kullanın.

1. $n = 4$, $8$ ve $12$ için $\kappa_1(H_n)$ değerini tahmin edin.
2. $H_n y = H_n (1, \dots, 1)$ denklemini `Factor` ve `Solve` ile çözün ve en büyük hata $|y_i - 1|$ değerini bulun.
3. Hatayı, $u \approx 1.1 \times 10^{-16}$ olmak üzere $\kappa_1(H_n) u$ ile karşılaştırın. $y$ vektörünün kaç doğru basamağı vardır?
:::

::: exercise exr:man-weyl-general {level=3}
$A$ ve $B$, $n \times n$ Hermitsel matrisler olsun. $i + j - 1 \le n$ iken $\lambda_{i + j - 1}(A + B) \le \lambda_i(A) + \lambda_j(B)$ olduğunu ispatlayın. @cor:man-weyl sonucunun $j = 1$ durumu olduğunu gösterin.
:::

::: exercise exr:man-jordan-split {level=3}
$A = J_n(0) + \varepsilon E$ olsun. Burada, @prop:jor-perturbation içindeki gibi, $E$ matrisinin $(n, 1)$ konumundaki elemanı $1$, öbür bütün elemanları $0$'dır.

1. $A = V \Lambda V^{-1}$ olacak şekilde bir $V$ bulun ve $\varepsilon \to 0$ iken $\kappa_2(V)$ değerinin $|\varepsilon|^{-(n-1)/n}$ gibi büyüdüğünü gösterin.
2. @prop:man-bauer-fike önermesini $A$ matrisine ve $J_n(0)$ veren $-\varepsilon E$ değişimine uygulayın. Sınırı özdeğerlerin gerçek değişimiyle karşılaştırın.
:::

::: exercise exr:man-periodic {level=3}
$A \ge 0$ indirgenemez olsun, Perron kökü $r$ olsun ve $\lambda = r e^{i\theta}$ bir özdeğer olsun. $\mu$ bir özdeğer olduğunda $e^{i\theta} \mu$ değerinin de aynı katlılıkla bir özdeğer olduğunu ispatlayın. Büyüklüğü $r$ olan özdeğerlerin, bir $h$ mertebesinden birim köklerin $r$ katı olduğu sonucuna varın.
:::

::: exercise exr:man-huang {level=4 source=huang2019}
2019'da H. Huang, bilgisayar biliminin duyarlılık sanısını iç içe geçme ile ispatladı. $A_1 = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ ve $A_n = \begin{bmatrix} A_{n-1} & I \\ I & -A_{n-1} \end{bmatrix}$ olsun.

1. $A_n^2 = nI$ olduğunu ve $A_n$ matrisinin özdeğerlerinin, her biri $2^{n-1}$ kez olmak üzere, $\sqrt{n}$ ve $-\sqrt{n}$ olduğunu gösterin.
2. $A_n$ matrisinin sıfırdan farklı elemanlarının, yani $\pm 1$ değerlerinin, $\{0, 1\}^n$ üzerindeki küp çizgesinin ayrıtlarında durduğunu gösterin.
3. @cor:man-interlacing sonucunu kullanarak mertebesi $2^{n-1} + 1$ olan her esas alt matrisin $\lambda_1 \ge \sqrt{n}$ koşulunu sağladığını gösterin.
4. Küpün $2^{n-1} + 1$ köşeden oluşan her kümesinin, küme içinde en az $\sqrt{n}$ komşusu olan bir köşe içerdiği sonucuna varın.
:::

::: exercise exr:man-hoffman-wielandt {level=4 source=hoffman1953}
A. Hoffman ve H. Wielandt, $\lambda_i$ ve $\mu_i$ özdeğerlerine sahip normal $A$ ve $B$ matrisleri için $\mu_i$ değerlerinin şu eşitsizliği sağlayan bir sıralaması olduğunu ispatladı:
$$ \sum_i |\lambda_i - \mu_{\pi(i)}|^2 \le \lVert A - B \rVert_F^2 . $$
Çift stokastik matrisleri kullanan ispatlarını okuyun. Sonra Hermitsel $A$ ve $B$ için iki listeyi de en büyükten en küçüğe sıralamanın iyi bir seçim olduğunu gösterin ve sonucu @cor:man-weyl ile karşılaştırın.
:::

## Konuşalım

- Küçük bir artığın neden küçük bir hata anlamına gelmediğini, @fig:man-error-bound ve @exr:man-cond-compute içindeki sayıları kullanarak bir arkadaşınıza açıklayın.
- @thm:man-gelfand, $\rho(A) < 1$ koşulunun $A^k \to 0$ yaptığını söyler, ama @fig:man-gelfand önce büyüme gösterir. Bir yinelemeyi 20 adım çalıştıran bir mühendis için bu iki bilginin ne anlama geldiğini tartışın.
- Web'in bağlantı matrisinin Perron vektörü, bir arama motorunda sayfaları sıralar. Motorun vektörü hesaplamadan önce bağlantı matrisine küçük bir pozitif matris eklemesinin nedenini tartışın.
- Küçük proje: $3 \times 3$ bir matrisin Gershgorin disklerini kâğıda çizin, sonra `examples/A2/gershgorin` ile bir elemanı adım adım değiştirin ve iki diskin tek bir grupta birleşmesini izleyin.
