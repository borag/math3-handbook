---
title: Alıştırmalar
source: content/C3-numerical-linear-algebra/01-norms-conditioning/exercises.md
source_hash: "fc5ebe63"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cond-norms-by-hand {level=1}
$x = (2, -6, 3)$ olsun.

1. $\lVert x \rVert_1$, $\lVert x \rVert_2$ ve $\lVert x \rVert_\infty$ değerlerini hesaplayın.
2. Üç normun her biri için $x$'in bir dual vektörünü bulun ve her biri için $\lVert y \rVert_D = 1$ ve $y^* x = \lVert x \rVert$ olduğunu kontrol edin.
3. Bu $x$ için üç dual vektörün her birinin tek olduğunu gösterin. $x$'in bir elemanını, 1-norm için dual vektör tek olmayacak şekilde değiştirin. Bir elemanını da $\infty$-norm için dual vektör tek olmayacak şekilde değiştirin.
:::

::: exercise exr:cond-kappa-by-hand {level=1}
$A = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$ olsun.

1. $A^{-1}$ matrisini bulun ve $\kappa_1(A)$ ile $\kappa_\infty(A)$ değerlerini hesaplayın.
2. $A$ simetrik ve pozitif tanımlıdır. Özdeğerlerini bulun ve $\kappa_2(A) = (7 + 3\sqrt5)/2 \approx 6.854$ olduğunu gösterin.
3. $\kappa_2(A) \le \kappa_\infty(A)$ sıralamasını @eq:cond-two-norm-bound ile karşılaştırarak kontrol edin.
:::

::: exercise exr:cond-skeel-by-hand {level=1}
$A$, @exr:cond-kappa-by-hand alıştırmasındaki matris olsun.

1. $|A^{-1}| \, |A|$ ve $\operatorname{cond}(A)$ değerlerini hesaplayın ve $\kappa_\infty(A)$ ile karşılaştırın.
2. $x = (1, 0)$ ve $x = (1, -1)$ için $\operatorname{cond}(A, x)$ değerini hesaplayın.
3. @thm:cond-bauer-scaling teoreminin $D$ ölçeklemesini bulun ve $\kappa_\infty(DA) = \operatorname{cond}(A)$ olduğunu kontrol edin.
:::

::: exercise exr:cond-distance-by-hand {level=1}
$A$, @exr:cond-kappa-by-hand alıştırmasındaki matris olsun.

1. @thm:cond-gastinel-kahan teoremini kullanarak $\infty$-normunda $\operatorname{dist}(A)$ değerini hesaplayın.
2. Teoremin ispatını izleyerek $\lVert \Delta A \rVert_\infty = \operatorname{dist}(A)$ olan tekil bir $A + \Delta A$ matrisi bulun. Determinantının 0 olduğunu kontrol edin.
3. 2-normunda uzaklığı hesaplayın ve $\infty$-normundaki uzaklıkla karşılaştırın.
:::

::: exercise exr:cond-norm-equivalence {level=2}
1. $x \in F^n$ için $\lVert x \rVert_2 \le \lVert x \rVert_1 \le \sqrt n \, \lVert x \rVert_2$ olduğunu gösterin ve her eşitsizliğin eşitlik olduğu tüm $x$'leri bulun.
2. Her $n \times n$ $A$ matrisi için $\lVert A \rVert_2 / \sqrt n \le \lVert A \rVert_1 \le \sqrt n \, \lVert A \rVert_2$ olduğunu çıkarın.
3. $\kappa_1(A)$ ile $\kappa_2(A)$'dan birinin ötekinin en çok $n$ katı olduğunu, $\kappa_2(A)$ ile $\kappa_\infty(A)$ için de aynısının geçerli olduğunu gösterin. $\kappa_1(A)$ ve $\kappa_\infty(A)$ için hangi çarpanı elde edersiniz? Demek ki bu normlardan birinde kötü koşullu olan bir matris hepsinde kötü koşulludur.
:::

::: exercise exr:cond-weighted-dual {level=2}
$W$ tersinir bir $n \times n$ matris olsun ve $1 \le p \le \infty$ için $q$ eşlenik üs olsun.

1. $\lVert x \rVert_W = \lVert W x \rVert_p$ ifadesinin $F^n$ üzerinde bir norm olduğunu gösterin.
2. Bu normun dual normunun $\lVert y \rVert_{W, D} = \lVert W^{-*} y \rVert_q$ olduğunu gösterin. Burada $W^{-*}$, $W^*$'ın tersidir.
3. $\mathbb R^2$ üzerinde $\lVert x \rVert = \max(|x_1 + x_2|, |x_1 - x_2|)$ normunun dual normunu bulun. Bu norm için daha basit bir formülle cevabı açıklayın.
:::

::: exercise exr:cond-dual-one-inf {level=2}
@thm:cond-holder kullanmadan, doğrudan @def:cond-dual-norm tanımından 1-normunun dualinin $\infty$-normu, $\infty$-normunun dualinin de 1-normu olduğunu ispatlayın.

1. 1-normu için $|y^* x|$ ifadesini $\max_i |y_i| \sum_i |x_i|$ ile sınırlayın ve uygun bir $k$ için $x = e_k$ seçin.
2. $\infty$-normu için $y_i \ne 0$ olan yerlerde $x_i = y_i / |y_i|$ seçin.
3. 1\. maddeyi ve @lem:cond-rank-one lemmasını kullanarak $ab^*$ matrisi için $\lVert ab^* \rVert_1 = \lVert a \rVert_1 \lVert b \rVert_\infty$ olduğunu gösterin.
:::

::: exercise exr:cond-frobenius {level=2}
1. $\lVert I \rVert_F = \sqrt n$ olduğundan, $n \ge 2$ için Frobenius normunun bir operatör normu olmadığını gösterin.
2. Frobenius normunun tutarlı olduğunu ispatlayın. Cauchy-Schwarz eşitsizliğini $AB$'nin her elemanına uygulayın.
3. $\lVert AB \rVert_F \le \lVert A \rVert_2 \, \lVert B \rVert_F$ daha keskin sınırını ispatlayın. Sütun sütun çalışın.
:::

::: exercise exr:cond-kappa-two {level=2}
$A$, tekil değerleri $\sigma_1 \ge \dots \ge \sigma_n > 0$ olan tersinir bir $n \times n$ matris olsun.

1. $\kappa_2(A) = \sigma_1 / \sigma_n$ olduğunu ve üniter $U$ ile $V$ için $\kappa_2(UAV) = \kappa_2(A)$ olduğunu gösterin.
2. $\kappa_2(A^* A) = \kappa_2(A)^2$ olduğunu gösterin.
3. $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ için $\sigma_1^2 + \sigma_2^2 = \lVert A \rVert_F^2$ ve $\sigma_1 \sigma_2 = |\det A|$ eşitliklerinden $\sigma_1$ ile $\sigma_2$'yi bulun ve $\kappa_2(A)$ ile $\kappa_2(A^* A)$ değerlerini hesaplayın. Bölüm 4, koşul sayısının karesinin alınmasına en küçük kareler konusunda geri döner.
:::

::: exercise exr:cond-schatten-two {level=2}
1. Schatten 2-normunun Frobenius normu, Schatten $\infty$-normunun 2-normu ve Ky Fan $\nu$-normunun Schatten 1-normu olduğunu gösterin.
2. $2 \times 2$ bir $A$ matrisi için $\lVert A \rVert_{S_1}^2 = \lVert A \rVert_F^2 + 2 |\det A|$ olduğunu gösterin.
3. @exr:cond-kappa-two alıştırmasındaki matrisin üç Schatten normunu $p = 1, 2, \infty$ için hesaplayın ve $\lVert A \rVert_{S_\infty} \le \lVert A \rVert_{S_2} \le \lVert A \rVert_{S_1}$ sıralamasını kontrol edin.
:::

::: exercise exr:cond-column-scaling {level=2}
@eq:cond-row-scaling, satırların ölçeklenmesinin $\operatorname{cond}(A)$ değerini değiştirmediğini söyler. Sütunların ölçeklenmesi ise değiştirir. $A$, @exr:cond-kappa-by-hand alıştırmasındaki matris olsun ve $t > 0$ için $D_t = \operatorname{diag}(1, t)$ olsun.

1. $\operatorname{cond}(A D_t) = \max(3 + 2t, \, 3 + 4/t)$ olduğunu gösterin.
2. $\operatorname{cond}(A D_t)$ değerinin $t \to 0$ ve $t \to \infty$ için sonsuza ıraksadığını ve en küçük değerinin $t = \sqrt2$ noktasında $3 + 2\sqrt2 \approx 5.83$ olduğunu gösterin.
3. Sütunların ölçeklenmesi, $x$'in birimlerinin değiştirilmesidir. $\operatorname{cond}(A D_t)$ değerinin neden yeni birimlerdeki hatayı ölçtüğünü açıklayın.
:::

::: exercise exr:cond-residual {level=2}
$Ax = b$ ve $b \ne 0$ olsun, $\hat x$ yaklaşık bir çözüm olsun ve $r = b - A \hat x$ onun artığı olsun.

1. $\lVert \hat x - x \rVert / \lVert x \rVert \le \kappa(A) \, \lVert r \rVert / \lVert b \rVert$ olduğunu gösterin.
2. @eq:cond-opening-inverse içindeki matris, $b = (2, 2 + \delta)$ ve $\hat x = (2, 0)$ için artığı $\infty$-normunda hesaplayın. Hata küçük değilken artığın küçük olduğunu gösterin.
3. Küçük bir artığın tek başına $\hat x$'in doğru olduğunu neden göstermediğini açıklayın.
:::

::: exercise exr:cond-dual-operator {level=3}
$F^n$ üzerinde bir norm ve $F^m$ üzerinde bir norm verilsin, dual normlar $\lVert \cdot \rVert_D$ olsun. $A$, $m \times n$ bir matris olsun.

1. $x \in F^n$ ve $y \in F^m$ için $|y^* A x| \le \lVert A \rVert \, \lVert x \rVert \, \lVert y \rVert_D$ olduğunu gösterin.
2. @prop:cond-dual-dual önermesini kullanarak $\lVert A \rVert = \max \{ |y^* A x| : \lVert x \rVert = 1, \lVert y \rVert_D = 1 \}$ olduğunu gösterin.
3. $A^*$'ın, $F^m$ üzerindeki $\lVert \cdot \rVert_D$ normundan $F^n$ üzerindeki $\lVert \cdot \rVert_D$ normuna operatör normunun $\lVert A \rVert$ olduğunu çıkarın. Bu neden $\lVert A^* \rVert_1 = \lVert A \rVert_\infty$ sonucunu verir?
:::

::: exercise exr:cond-unitarily-bounds {level=3}
$\lVert \cdot \rVert$, $m \times n$ matrisler üzerinde üniter değişmez bir norm olsun ve $\lVert E_{11} \rVert = 1$ olacak şekilde ölçeklensin. Burada $E_{11}$, $(1, 1)$ konumundaki elemanı 1, öbür elemanları 0 olan matristir.

1. $\mathbb R^\nu$ üzerinde bir $g$ normu için $\lVert A \rVert = g(\sigma_1, \dots, \sigma_\nu)$ olduğunu ve $g$'nin mutlak olduğunu, argümanları permüte edildiğinde değişmediğini gösterin.
2. @prop:cond-absolute-monotone önermesini kullanarak $\lVert A \rVert \ge \sigma_1 = \lVert A \rVert_2$ olduğunu gösterin.
3. Üçgen eşitsizliğini kullanarak $\lVert A \rVert \le \sigma_1 + \dots + \sigma_\nu = \lVert A \rVert_{S_1}$ olduğunu gösterin.
:::

::: exercise exr:cond-p-monotone {level=3}
$x \in F^n$ ve $1 \le p \le r \le \infty$ olsun.

1. $\lVert x \rVert_r \le \lVert x \rVert_p$ olduğunu gösterin. $x$'i $\lVert x \rVert_p = 1$ olacak şekilde ölçekleyin ve $|x_i|^r$ ile $|x_i|^p$ değerlerini karşılaştırın.
2. @thm:cond-holder teoremini, elemanları $|x_i|^p$ ve $1$ olan vektörlere $r/p$ üssüyle uygulayın ve $\lVert x \rVert_p \le n^{1/p - 1/r} \lVert x \rVert_r$ olduğunu gösterin.
3. $p \to \infty$ iken $\lVert x \rVert_p \to \lVert x \rVert_\infty$ olduğunu çıkarın ve @fig:cond-unit-balls içindeki iç içe birim yuvarlarını açıklayın.
:::

::: exercise exr:cond-componentwise-sharp {level=3}
Bu alıştırma, @eq:cond-componentwise içindeki $\operatorname{cond}(A, x)$ değerine birinci mertebeden ulaşıldığını gösterir. $A$ gerçek olsun, $Ax = b$ ve $\Delta b = 0$ olsun. $A^{-1}$ matrisinin elemanları $\xi_{jk}$ olsun ve $|A^{-1}| \, |A| \, |x|$ vektörünün $i$ numaralı elemanı en büyük olsun.

1. $D_1 = \operatorname{diag}(\operatorname{sign} \xi_{i1}, \dots, \operatorname{sign} \xi_{in})$ ve $D_2 = \operatorname{diag}(\operatorname{sign} x_1, \dots, \operatorname{sign} x_n)$ için $\Delta A = -\varepsilon D_1 |A| D_2$ olsun. $|\Delta A| \le \varepsilon |A|$ olduğunu gösterin.
2. $\Delta x = -A^{-1} \Delta A \, x + O(\varepsilon^2)$ olduğunu ve $-A^{-1} \Delta A \, x$ vektörünün $i$ numaralı elemanının $\varepsilon \big( |A^{-1}| \, |A| \, |x| \big)_i$ olduğunu gösterin.
3. $\lVert \Delta x \rVert_\infty / \lVert x \rVert_\infty \ge \varepsilon \operatorname{cond}(A, x) - O(\varepsilon^2)$ sonucuna varın.
:::

::: exercise exr:cond-dual-unique {level=3}
1. $1 < p < \infty$ olsun. Young eşitsizliği @eq:cond-young ifadesinin yalnızca $a^p = b^q$ olduğunda eşitlik olduğunu gösterin.
2. $p$-normunda her $x \ne 0$ için tek bir dual vektör olduğunu, bunun @thm:cond-holder teoreminin ispatındaki vektörün $\lVert x \rVert_p^{p - 1}$'e bölünmüş hâli olduğunu çıkarın.
3. $x = (1, 1)$ için $\infty$-normundaki ve $x = (1, 0)$ için 1-normundaki tüm dual vektörleri bulun. Cevabı @fig:cond-unit-balls içindeki birim yuvarların köşeleri ve kenarlarıyla ilişkilendirin.
:::

::: exercise exr:cond-trace-inequality {level=4 source=hornjohnson2013}
von Neumann iz eşitsizliğini @eq:cond-trace-inequality ispatlayın. Bir yol, onu çift stokastik matrislere indirgemektir: $A = U \Sigma_A V^*$ ve $B = X \Sigma_B Y^*$ yazın ve $W = U^* X$ ile $Z = Y^* V$ üniter matrisleriyle $|\operatorname{tr}(A^* B)|$ ifadesini $\sum_{i,j} |w_{ij}| \, |z_{ji}| \, \sigma_i(A) \sigma_j(B)$ ile sınırlayın. Sonra Horn ve Johnson'ın yaptığı gibi çift stokastik matrisler için Birkhoff teoremini kullanın. Schatten normları için üçgen eşitsizliğini çıkarın.
:::

::: exercise exr:cond-turing {level=4 source=turing1948}
Turing, tersi $B = A^{-1}$ olan bir $n \times n$ matrisin iki koşul sayısını tanımladı: $N$-koşul sayısı $\lVert A \rVert_F \lVert B \rVert_F / n$ ve $M$-koşul sayısı $n \max_{ij} |a_{ij}| \max_{ij} |b_{ij}|$.

1. İkisinin de $\kappa_2(A)/n$ ile $n \kappa_2(A)$ arasında olduğunu ve $N$-koşul sayısının en çok $\kappa_2(A)$ olduğunu gösterin.
2. @eq:cond-hilbert-two içindeki $H_2$ için ikisini de hesaplayın ve $\kappa_2(H_2) \approx 19.3$ ile karşılaştırın.
3. İki sayının da en az 1 olduğunu ve $I$'nın $N$-koşul sayısının 1 olduğunu gösterin. Sonra Turing'in makalesinde bu sayıların ve “koşul sayısı” adının geçtiği kısmı okuyun.
:::

::: exercise exr:cond-hilbert-compute {level=2 compute=true}
`examples/C3/norms` paketinin `Hilbert`, `HilbertKappaInf` ve `KappaInf` fonksiyonlarını, `examples/C3/mat` paketinin `Factor` ve `Solve` fonksiyonlarını kullanın. $n = 2, \dots, 13$ için $e = (1, \dots, 1)$ olsun ve $b = H_n e$ değerini çift duyarlıkla hesaplayın.

1. $H_n \hat x = b$ sistemini kısmi pivotlamalı LU ile çözün ve $\lVert \hat x - e \rVert_\infty$, bağıl artık $\lVert b - H_n \hat x \rVert_\infty / \lVert b \rVert_\infty$ ve $u \kappa_\infty(H_n)$ değerlerini yazdırın.
2. $\kappa_\infty(H_n)$ değerini çift duyarlıkla hesaplayan `KappaInf` fonksiyonunun bağıl hatasını, kesin değere göre yazdırın.
3. Hata $\kappa_\infty(H_n)$ ile büyürken artığın neden $u$ civarında kaldığını açıklayın. Hangi $n$ değerinde $\hat x$'in hiçbir basamağı doğru değildir?
:::

::: exercise exr:cond-lean-hilbert {level=2 lean=true}
@eq:cond-hilbert-two ifadesini Lean ile $\mathbb Q$ üzerinde kontrol edin. Önce $K_2 H_2 = I$ eşitliğini eleman eleman gösterin, sonra `Matrix.inv_eq_left_inv` ile $H_2^{-1} = K_2$ sonucunu çıkarın. Son önerme, $|H_2|$ ve $|K_2|$ matrislerinin en büyük satır toplamlarının çarpımıdır.

```lean
import Mathlib

open Matrix

def H₂ : Matrix (Fin 2) (Fin 2) ℚ := !![1, 1/2; 1/2, 1/3]

def K₂ : Matrix (Fin 2) (Fin 2) ℚ := !![4, -6; -6, 12]

theorem K₂_mul_H₂ : K₂ * H₂ = 1 := by
  sorry

theorem inv_H₂ : H₂⁻¹ = K₂ := by
  sorry

theorem kappa_inf_H₂ :
    max (|(1 : ℚ)| + |1/2|) (|(1/2 : ℚ)| + |1/3|) * max (|(4 : ℚ)| + |-6|) (|(-6 : ℚ)| + |12|) = 27 := by
  sorry
```
:::

::: lean exr:cond-lean-hilbert
:::

## Konuşalım

- Bir meslektaşınız şöyle diyor: “Matrisimin determinantı $10^{-20}$, yani neredeyse tekil.” 20. mertebeden $A = 10^{-1} I$ matrisini, @thm:cond-gastinel-kahan ve @eq:cond-kappa yardımıyla tartışın.
- $\kappa(A)$ matrisin mi yoksa problemin mi bir özelliğidir? @prop:cond-matvec, @sec:cond-componentwise içindeki bileşen bazında sayılar ve @fig:cond-scaling içindeki ölçekleme ile tartışın.
- Pratik kural @eq:cond-rule-of-thumb, yaklaşık $\log_{10} \kappa(A)$ basamak kaybettiğimizi söyler. Bu ne zaman fazla kötümser, ne zaman fazla iyimserdir?
- Küçük proje: $A^{-1}$ matrisini oluşturmadan, tek bir LU ayrışımından $\kappa_1(A)$ değerini kestiren bir Go programı yazın. Birkaç iyi seçilmiş $c$ vektörü için $A z = y$ ve $A^{\mathsf T} y = c$ sistemlerini çözün ve kestiriminizi @sec:cond-pictures içindeki Hilbert ve Vandermonde matrisleri için kesin değerle karşılaştırın. Bölüm 3, Hager ve Higham yöntemini verir.
