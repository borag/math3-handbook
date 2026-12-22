---
title: Alıştırmalar
source: content/C1-numerical-analysis/04-best-approximation/exercises.md
source_hash: "a5d134e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:bap-t4-t5 {level=1}
1. @eq:bap-chebyshev-rec ile $T_4$ ve $T_5$'i hesaplayın.
2. $T_4(\cos \theta) = \cos 4\theta$ eşitliğini $\theta = \frac{\pi}{3}$ için kontrol edin.
3. $x^4$'ü $T_0$, $T_2$ ve $T_4$'ün bir birleşimi olarak yazın.
:::

::: exercise exr:bap-zeros-t3 {level=1}
1. @eq:bap-chebyshev-zeros ile $T_3$'ün $[-1, 1]$ üzerindeki sıfırlarını ve ekstrem noktalarını bulun.
2. $\frac{1}{4} T_3$'ün monik olduğunu ve maksimum normunun $\frac{1}{4}$ olduğunu kontrol edin.
3. Sıfırları eşit aralıklı olan $x (x^2 - 1)$ monik üçüncü derece polinomunun maksimum normuyla karşılaştırın.
:::

::: exercise exr:bap-ls-line {level=1}
$[0, 1]$ üzerinde $f(x) = e^{x}$ olsun.

1. 2-normunda en iyi doğruyu bulmak için @eq:bap-normal denklemlerini çözün. $0.8731 + 1.6903 x$ bulmalısınız.
2. Bu doğrunun $[0, 1]$ üzerindeki en büyük hatasını bulun.
3. Minimax doğrusunun eğimi $e - 1$'dir. Bunu @thm:bap-equioscillation ile bulun ve iki maksimum hatayı karşılaştırın.
:::

::: exercise exr:bap-check-alternation {level=1}
Her iddianın doğru olup olmadığına @thm:bap-equioscillation ile karar verin.

1. $[-1, 1]$ üzerinde $x^2$ için en iyi doğru, $\frac{1}{2}$ sabitidir.
2. $[-1, 1]$ üzerinde $x^3$ için en iyi ikinci derece polinom $\frac{3}{4} x$'tir.
3. $[0, 1]$ üzerinde $x^2$ için en iyi doğru $x$'tir.
:::

::: exercise exr:bap-strict-convex {level=2}
$\lVert u \rVert = \lVert v \rVert = 1$ ve $u \ne v$ olduğunda $\lVert \frac{1}{2}(u + v) \rVert < 1$ oluyorsa norma kesin dışbükey denir.

1. Kesin dışbükey bir normda, sonlu boyutlu bir alt uzaydan en iyi yaklaşımın tek olduğunu ispatlayın.
2. 2-normunun kesin dışbükey olduğunu gösterin.
3. $C[0, 1]$ üzerindeki maksimum normunun kesin dışbükey olmadığını, $u = 1$ ve $v = x$ ile gösterin.
:::

::: exercise exr:bap-nonhaar {level=2}
$[-1, 1]$ üzerinde $f(x) = 1 - \lvert x \rvert$ ve $W = \operatorname{span}\{x\}$ olsun.

1. $\lvert c \rvert \le 1$ olan her $c$ için $\lVert f - c x \rVert_\infty = 1$ olduğunu ve $\lvert c \rvert > 1$ için bu değerin daha büyük olduğunu gösterin.
2. $W$'den en iyi düzgün yaklaşımın tek olmadığı sonucuna varın.
3. $W$'nin sıfırdan farklı her elemanı $0$'da sıfır olur. Bunun, @thm:bap-equioscillation içindeki teklik argümanını neden bozduğunu açıklayın.
:::

::: exercise exr:bap-legendre-rec {level=2}
$[-1, 1]$ üzerinde $w = 1$ için @thm:bap-three-term indirgeme bağıntısını kullanın.

1. Simetri ile bütün $\alpha_k$ değerlerinin $0$ olduğunu gösterin.
2. $\beta_1 = \frac{1}{3}$ ve $\beta_2 = \frac{4}{15}$ değerlerini hesaplayın ve $p_2 = x^2 - \frac{1}{3}$ ile $p_3 = x^3 - \frac{3}{5} x$ monik polinomlarını bulun.
3. $p_2$ ve $p_3$'ün, @eq:bap-legendre içindeki $P_2$ ve $P_3$'ün katları olduğunu kontrol edin.
:::

::: exercise exr:bap-best-constant {level=2}
1. $[-1, 1]$ üzerinde $e^{x}$ için en iyi sabit yaklaşımı 1-normunda, 2-normunda ve maksimum normunda bulun.
2. 1-normunda $f$ için en iyi sabitin bir ortanca değer olduğunu gösterin: $f > c$ olan kümenin uzunluğu ile $f < c$ olan kümenin uzunluğu eşittir.
3. Üç sabiti sıralayın ve sıralamayı $e^{x}$'in şeklinden açıklayın.
:::

::: exercise exr:bap-sqrt-line {level=2}
1. $[0, 1]$ üzerinde $\sqrt{x}$ için minimax doğrusunu bulun ve bunun $E_1 = \frac{1}{8}$ ile $x + \frac{1}{8}$ olduğunu gösterin.
2. $[0, 1]$ üzerinde $\sqrt{x}$ için 2-normunda en iyi doğruyu ve onun maksimum hatasını bulun.
3. $x = t^2$ yerine koymasının 1. maddeyi, $[0, 1]$ üzerinde $t$'nin $a + b t^2$ ile en iyi yaklaşımına dönüştürdüğünü gösterin ve cevabınızı bu biçimde kontrol edin.
:::

::: exercise exr:bap-abs-coeffs {level=2}
1. @eq:bap-cheb-coeff ile $\lvert x \rvert$'in Chebyshev katsayılarının $a_0 = \frac{2}{\pi}$, $m \ge 1$ için $a_{2m} = \frac{4}{\pi} \cdot \frac{(-1)^{m + 1}}{4m^2 - 1}$ ve tek $k$ için $0$ olduğunu gösterin.
2. $\lVert \lvert x \rvert - f_n \rVert_\infty$ değerini atlanan katsayıların toplamıyla sınırlayın ve bunun $O(1/n)$ olduğunu gösterin.
3. @fig:bap-equioscillation içindeki $E_n(\lvert x \rvert)$ ile karşılaştırın.
:::

::: exercise exr:bap-remez-exp {level=2 compute=true}
$n = 1, \dots, 10$ için $[-1, 1]$ üzerinde $E_n(e^{x})$ değerini hesaplamak üzere `approx` paketinin Go fonksiyonu `Remez`'i kullanın.

1. $E_n \cdot 2^{n} (n + 1)!$ değerini yazdırın ve $1$'e yakınsadığını kontrol edin; $n = 4$ için yaklaşık $1.0496$, $n = 8$ için $1.0278$ bulmalısınız.
2. Limiti, @sec:bap-series içindeki $a_k = 2 I_k(1)$ katsayıları ve @prop:bap-de-la-vallee-poussin ile açıklayın.
3. $E_n$'i aynı dereceden Chebyshev interpolasyon polinomunun hatasıyla karşılaştırın.
:::

::: exercise exr:bap-weak-alternation {level=3}
$x_0 < x_1 < \dots < x_n$ olsun ve $q \in \mathcal{P}_{n - 1}$ polinomu her $j$ için $(-1)^{j} q(x_j) \ge 0$ koşulunu sağlasın.

1. @def:itp-node-polynomial içindeki $\ell$ düğüm polinomu ile $\sum_j q(x_j)/\ell'(x_j) = 0$ olduğunu gösterin.
2. $\ell'(x_j)$'nin işaretini bulun ve $q = 0$ sonucuna varın.
3. Bunu kullanarak, $2^{1 - n} T_n$'in $[-1, 1]$ üzerinde maksimum normu $2^{1 - n}$ olan $n$. dereceden tek monik polinom olduğunu ispatlayın.
4. @thm:bap-equioscillation içindeki teklik kısmı için ikinci bir ispat verin.
:::

::: exercise exr:bap-gauss-nodes {level=3}
$p_n$, $[a, b]$ üzerinde bir $w$ ağırlığı için $n$. dereceden ortogonal polinom olsun ve sıfırları $x_1, \dots, x_n$ olsun (@prop:bap-zeros-real).

1. Her $q \in \mathcal{P}_{n - 1}$ için $\sum_j w_j q(x_j) = \int_a^b q \, w \, dx$ olacak şekilde $w_1, \dots, w_n$ ağırlıklarının var olduğunu gösterin.
2. $q \in \mathcal{P}_{2n - 1}$ polinomunu $p_n$'e bölün ve aynı formülün $q$ için de geçerli olduğunu gösterin.
3. Formülü, $\ell_j$ Lagrange tabanı polinomu için $\ell_j^2$'ye uygulayarak $w_j > 0$ olduğunu gösterin.
:::

::: exercise exr:bap-hilbert-cond {level=3}
1. $\lambda_{\max}(H_n) \ge 1$ olduğunu ve her $c \ne 0$ için $\lambda_{\min}(H_n) \le c^{\mathsf T} H_n c / c^{\mathsf T} c$ olduğunu gösterin.
2. $c$ olarak, $[0, 1]$ üzerinde maksimum normu en küçük olan $n - 1$. dereceden monik polinomun katsayılarını alın. Bu normun $2 \cdot 4^{1 - n}$ olduğunu gösterin.
3. $\kappa_2(H_n) \ge 16^{n}/64$ sonucuna varın ve @fig:bap-hilbert ile karşılaştırın.
:::

::: exercise exr:bap-bv-one {level=3}
$f$, $[-1, 1]$ üzerinde sürekli olsun ve Chebyshev katsayıları $a_k$ olsun. $f'$ ise @prop:bap-bv-decay içindeki türden olsun, katsayıları $b_k$ ve toplam değişimi $V$ olsun.

1. $T_{k + 1}'/(k + 1) - T_{k - 1}'/(k - 1) = 2T_k$ eşitliğini kullanarak $k \ge 2$ için $a_k = (b_{k - 1} - b_{k + 1})/(2k)$ olduğunu gösterin.
2. $\nu = 0$ durumundan $\lvert a_k \rvert \le 2V/(\pi (k^2 - 1))$ sonucunu çıkarın.
3. Sınırın $\lvert x \rvert$ için keskin olduğunu gösterin.
:::

::: exercise exr:bap-remez-convergence {level=4 source=remez1934}
Remez'in makalesini izleyin. Remez algoritmasının seviyelenmiş hatalarının $\lvert E \rvert$ arttığını ve $E_n(f)$'e yakınsadığını, pürüzsüz $f$ için yakınsamanın karesel olduğunu gösterin.
:::

::: exercise exr:bap-cheb-lebesgue {level=4 source=trefethen2019}
$n + 1$ Chebyshev noktasının Lebesgue sabitinin $\Lambda_n \le \frac{2}{\pi} \log(n + 1) + 1$ eşitsizliğini sağladığını ve $\frac{2}{\pi}$ sabitinin daha küçük yapılamayacağını ispatlayın.
:::

## Konuşalım

- 2-normu, en iyi yaklaşımı bir doğrusal denklem sistemini çözerek verir. Maksimum normu ise bir yineleme ister. İnsanlar $e^{x}$ ve $\sin x$ gibi kütüphane fonksiyonları için neden yine de maksimum normunu tercih eder?
- Chebyshev interpolasyon polinomunun hatası, hiçbir zaman en iyi yaklaşımın hatasının birkaç katından fazla değildir. Bu çarpan, Remez algoritmasının maliyetine ne zaman değer?
- Chebyshev katsayılarının azalma hızı, $f$'nin ne kadar pürüzsüz olduğunu söyler. Bir program bunu nerede duracağına karar vermek için nasıl kullanabilir?
- Küçük proje: bir fonksiyon alan, büyüyen $n$ için Chebyshev katsayılarını hesaplayan ve son katsayılar $10^{-15}$'in altına düşünce duran bir Go programı yazın. Program sonra dereceyi, integrali ve ince bir ızgara üzerindeki en büyük hatayı bildirsin.
