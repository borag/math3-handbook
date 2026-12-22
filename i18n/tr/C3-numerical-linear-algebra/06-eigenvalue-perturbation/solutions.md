---
title: Çözümler
source: content/C3-numerical-linear-algebra/06-eigenvalue-perturbation/solutions.md
source_hash: "1cf2a429"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ept-opening
1. Karakteristik polinom $z^{8} - 10^{-16}$'dır, bu yüzden özdeğerler $10^{-2} e^{2 \pi i k / 8}$ olur ve modülleri $0.01$'dir.
2. $T$ simetriktir, bu yüzden özvektör matrisi ortogonaldir ve $\kappa(V) = 1$ olur.
3. Hayır. Yarıçapı yaklaşık $0.1$ olan dairenin her noktası, $J_{16}$'ya en çok $10^{-16}$ uzaklıktaki bir matrisin özdeğeridir.
:::

::: answer chk:ept-left-right
1. $y = e_2$ ve $x = (c, 1)$ olur, bu yüzden $\lvert y^{*} x \rvert = 1$ ve $\kappa(2) = \lVert x \rVert = \sqrt{1 + c^{2}}$ bulunur.
2. Gerçek $\lambda$ için $A x = \lambda x$ eşitliği $x^{*} A = \lambda x^{*}$ verir, bu yüzden $y = x$ olur.
3. Yaklaşık olarak $\lVert E \rVert$ bölü $0.001$ boşluğu kadardır, yani $10^{-3}$ radyan.
:::

::: answer chk:ept-normality
1. $A$ üçgensel bir matristir ve $N$ içinde iki tane bir vardır, bu yüzden $\operatorname{dep}(A) = \sqrt{2}$ olur.
2. O zaman $D$ köşegen olmak üzere $A = Q D Q^{*}$ yazılır ve $D$, $D^{*}$ ile değişir.
3. $\theta = 2 \cdot 10^{-8}$ olur ve sınır $\theta^{1/2} = 1.4 \cdot 10^{-4}$ değerindedir.
:::

::: answer chk:ept-hermitian
1. $A + E$ matrisinin özdeğerleri $1.6 \pm 0.51$'dir, yani $1.090$ ve $2.110$. $0.090$ ve $0.110$ kaymaları $\lVert E \rVert = 0.2$ değerinin altındadır ve kareleri toplamı $0.020 \le \lVert E \rVert_F^{2} = 0.04$ olur.
2. Elemanlar negatif değildir ve $W$ matrisinin her satırı ve her sütunu bir birim vektördür.
3. $\lvert \lambda - 2 \rvert \le 10^{-4} / 1 = 10^{-4}$.
:::

::: answer chk:ept-subspaces
1. $X^{\mathsf T} Y = \operatorname{diag}(1, 0)$ olur, bu yüzden açılar 0 ve $\pi / 2$ değerindedir.
2. Weyl eşitsizliği gereğince $A + E$ matrisinin 1 ve 2 civarındaki özdeğerleri $[0.9, 2.1]$ aralığındadır, bu yüzden $\delta = 7.9$ olur ve sinüs en çok $0.1 / 7.9 = 0.013$ değerindedir.
3. Pertürbe edilmiş özdeğer $[0.99, 1.01]$ aralığındadır, bu yüzden $1.001$ ile arasındaki $\delta$ boşluğu en çok $0.011$ olur. Böylece sınır en az yaklaşık 0.9 değerindedir ve hiçbir şey söylemez.
:::

::: answer chk:ept-pseudospectra
1. 0 ve 1 merkezli, yarıçapı $0.6$ olan açık dairelerin birleşimi (@prop:ept-normal-pseudospectra). Bu küme bağlantılıdır.
2. @eq:ept-corner gereğince $E = 10^{-16} e_{16} e_1^{\mathsf T}$.
3. $z I - U^{*} A U = U^{*} (z I - A) U$ matrisi, $z I - A$ ile aynı tekil değerlere sahiptir.
:::

::: answer chk:ept-field
1. 1'den $i$'ye giden doğru parçası ve $\omega(A) = 1$.
2. Hermitsel kısmın satırları $(0, 1)$ ve $(1, 0)$'dır, bu yüzden $\omega(A) = 1$ olur ve $\lVert e^{tA} \rVert = \lVert I + t A \rVert$ ifadesi eğim 1 ile büyümeye başlar.
3. $\lVert \sum_k A^k / z^{k + 1} \rVert \le \sum_k \lVert A \rVert^{k} / \lvert z \rvert^{k + 1} = 1 / (\lvert z \rvert - \lVert A \rVert)$. Böylece $\Lambda_\varepsilon(A)$ kümesi $\lvert z \rvert < \lVert A \rVert + \varepsilon$ dairesinin içinde kalır.
:::

## Alıştırmalar

::: solution exr:ept-kappa-2x2
1. 1 için: $x = e_1$ ve $y = (1, -c)$. 2 için: $x = (c, 1)$ ve $y = e_2$. Her iki durumda da $\lvert y^{*} x \rvert = 1$ ve $\kappa = \sqrt{1 + c^{2}}$ olur.
2. $J_2 x = 0$ eşitliği $x = e_1$ verir ve $y^{*} J_2 = 0$ eşitliği $y = e_2$ verir.
:::

::: solution exr:ept-field-diagonal
1. $\lvert x_1 \rvert^{2} + \lvert x_2 \rvert^{2} = 1$ iken $x^{*} A x = \lvert x_1 \rvert^{2} + 2 \lvert x_2 \rvert^{2}$ ifadesi $[1, 2]$ aralığındaki her değeri alır.
2. $\lvert x_1 \rvert^{2} + i \lvert x_2 \rvert^{2} - \lvert x_3 \rvert^{2}$ ifadesi, köşeleri 1, $i$ ve $-1$ olan kapalı üçgenin tamamını dolaşır.
:::

::: solution exr:ept-diagonal-pseudospectra
0 ve 1 merkezli, yarıçapı $\varepsilon$ olan açık dairelerin birleşimi (@prop:ept-normal-pseudospectra). Bu küme ancak ve ancak $\varepsilon > 1/2$ ise bağlantılıdır.
:::

::: solution exr:ept-dep-2x2
1. @eq:ept-dep gereğince $\operatorname{dep}(A)^{2} = 1 + c^{2} + 4 - 1 - 4 = c^{2}$. $J_n$ kendi Schur biçimidir ve $\lVert N \rVert_F^{2} = n - 1$ olur.
2. $A A^{\mathsf T} = A^{\mathsf T} A$ eşitliğinde $(1, 1)$ elemanları $q^{2} = r^{2}$ verir ve $(1, 2)$ elemanları $(p - s)(r - q) = 0$ verir. Tersine, iki tür matris de kendi devrikleriyle değişir.
:::

::: solution exr:ept-elliptical
1. Odaklar 1 ve 3'tür, yarı küçük eksen $\operatorname{dep}(A) / 2 = 1$ ve yarı büyük eksen $\sqrt{1 + 1}$ olur. Böylece $(u - 2)^{2} / 2 + v^{2} \le 1$ elde edilir.
2. İki odak da 0'dır ve küçük eksen 2'dir. Doğrudan bakılırsa, $x^{*} A x = 2 \bar{x}_1 x_2$ ifadesi modülü en çok 1 olan her değeri alır.
3. $r(A) \le \lVert A \rVert$ açıktır. $A = H + i K$ yazın; burada $H$, $K$ Hermitseldir. O zaman $x^{*} H x = \operatorname{Re} x^{*} A x$ olur, bu yüzden $\lVert H \rVert \le r(A)$ ve aynı şekilde $\lVert K \rVert \le r(A)$ bulunur; dolayısıyla $\lVert A \rVert \le 2 r(A)$ olur. 2. maddede $\lVert A \rVert = 2$ ve $r(A) = 1$.
:::

::: solution exr:ept-field-basic
$W(A)$, kompakt birim kürenin sürekli görüntüsüdür. $x \mapsto U x$ dönüşümü küreyi kendi üzerine taşır ve $x^{*} (\alpha A + \beta I) x = \alpha x^{*} A x + \beta$ olur. $A = U \Lambda U^{*}$ ise $c = U^{*} x$ için $x^{*} A x = \sum_i \lvert c_i \rvert^{2} \lambda_i$ olur ve $\lvert c_i \rvert^{2}$ ağırlıkları bütün dışbükey ağırlıkları dolaşır.
:::

::: solution exr:ept-nonnormal
1. $A + E$ matrisinin özdeğerleri $\pm \sqrt{t \delta}$'dır, bu yüzden kaymaların kareleri toplamı $2 t \delta$ olur. $2 t > \delta$ ise bu değer $\lVert E \rVert_F^{2} = \delta^{2}$ değerinin üstündedir.
2. $A x - \theta x = t \sin^{2} \varphi \, (\sin \varphi, -\cos \varphi)$. $\lvert \theta \rvert$'nın artığa oranı $\lvert \cot \varphi \rvert$ olur ve $\varphi \to 0$ iken sınırsızdır.
:::

::: solution exr:ept-canonical-svd
$X^{\mathsf T} Y$ matrisinin satırları $(1/2, 1/2)$ ve $(1/2, -1/2)$'dir; bu matris, bir ortogonal matrisin $1 / \sqrt{2}$ katıdır. İki açı da 45 derecedir. $\operatorname{span}(e_1, e_2)$ uzayının her birim vektörü bir asli vektördür; örneğin $e_1$, $(1, 0, 1, 0) / \sqrt{2}$ ile eşleşir.
:::

::: solution exr:ept-kato-temple-2x2
$s = \sin \varphi$ ve $c = \cos \varphi$ ile $\theta = 1 + 2 s^{2}$ ve $r = (-2 s^{2} c, 2 c^{2} s)$ olur, bu yüzden $\lVert r \rVert = 2 s c = \sin 2 \varphi$. O zaman $\beta - \theta = 2 c^{2}$ ve $\theta - \lVert r \rVert^{2} / (\beta - \theta) = 1 + 2 s^{2} - 2 s^{2} = 1$ bulunur.
:::

::: solution exr:ept-wilkinson
$z^{2} - 3 z + 2 - c e$ karakteristik polinomunun diskriminantı $1 + 4 c e$'dir ve bu değer $e = -1 / (4 c) = -0.0025$ için sıfır olur. @eq:ept-wilkinson sınırı yaklaşık $\lVert A \rVert / c \approx 1$ değerindedir, yani 400 kat daha büyüktür.
:::

::: solution exr:ept-henrici-2x2
1. $n = 2$ için ispat $\delta^{2} \le \lVert E \rVert \delta + \nu \lVert E \rVert$ verir. İkinci dereceden denklemin pozitif kökü en çok $\lVert E \rVert + (\nu \lVert E \rVert)^{1/2}$ olur.
2. $\theta = n \varepsilon$ olur, bu yüzden sınır $n^{1/n} \varepsilon^{1/n}$ değerindedir; yani gereğinden $n^{1/n} < 1.45$ çarpanı kadar büyüktür.
:::

::: solution exr:ept-davis-kahan-residual
$S = X_2^{*} \hat{X}$ için $X_2^{*} R = \Lambda_2 S - S M$ olur. @thm:ept-davis-kahan ispatındaki gibi, $c = (a + b) / 2$ ve $\rho = (b - a) / 2$ ile $\lVert (\Lambda_2 - c I) S \rVert \ge (\rho + \delta) \lVert S \rVert$ ve $\lVert S (M - c I) \rVert \le \rho \lVert S \rVert$ elde edilir; çünkü $M - c I$ Hermitseldir ve özdeğerleri $[-\rho, \rho]$ aralığındadır. Böylece $\delta \lVert S \rVert \le \lVert R \rVert$ olur.
:::

::: solution exr:ept-pseudospectra-components
1. $\sigma_{\min}(z I - A)$, $z$'ye göre süreklidir ve $\sigma_{\min}(z I - A) \ge \lvert z \rvert - \lVert A \rVert$ olur.
2. $\bar{z} I - A^{*} = (z I - A)^{*}$.
3. $\Omega$ özdeğer içermeyen bir bileşen olsun. Sınırında $\lVert (z I - A)^{-1} \rVert \le 1 / \varepsilon$ olur. Analitik $u^{*} (z I - A)^{-1} v$ fonksiyonunun modülü, maksimum ilkesi gereğince $\Omega$ üzerinde en çok $1 / \varepsilon$ olur. Birim $u$, $v$ üzerinden maksimum alınınca $\Omega$ üzerinde $\lVert (z I - A)^{-1} \rVert \le 1 / \varepsilon$ çıkar; bu bir çelişkidir.
:::

::: solution exr:ept-support
1. $\operatorname{Re}(e^{-i \phi} x^{*} A x) = x^{*} H_\phi x$ olur ve birim $x$ üzerindeki maksimumu $\lambda_1(H_\phi)$'dir.
2. 1\. madde gereğince $W(A)$ her yarı düzlemin içindedir. Kompakt ve dışbükey $W(A)$ kümesinin dışındaki bir nokta, bir doğru ile kesin olarak ayrılır, dolayısıyla yarı düzlemlerden birinin dışında kalır.
:::

::: solution exr:ept-kreiss
1. $r > 1$ için çemberin uzunluğu $2 \pi r$'dir ve çember üzerinde $\lVert (z I - A)^{-1} \rVert \le K(A) / (r - 1)$ olur. Böylece $\lVert A^k \rVert \le r^{k + 1} K(A) / (r - 1)$. $r = 1 + 1 / (k + 1)$ ile bu değer en çok $e (k + 1) K(A)$ olur.
2. Kısmi integral alınırsa $R(z) = (z I - A)^{-1}$ için $A^k = -\frac{1}{2 \pi i (k + 1)} \oint z^{k + 1} R'(z) \, dz$ bulunur. Birim $u$ ve $v$ için $f = u^{*} R v$ derecesi $n$ olan bir rasyonel fonksiyondur ve $\oint \lvert f' \rvert \lvert dz \rvert$, çemberin $f$ altındaki görüntüsünün yay uzunluğudur. Spijker lemması bunu, fonksiyonun çember üzerindeki en büyük modülünün $2 \pi n$ katıyla sınırlar [@spijker1991]; burada bu modül $K(A) / (r - 1)$ değerindedir. Böylece aynı $r$ için $\lvert u^{*} A^k v \rvert \le n r^{k + 1} K(A) / ((k + 1)(r - 1)) \le e n K(A)$ olur.
:::

::: solution exr:ept-gershgorin
$F = V^{-1} E V$ olsun. $\Lambda + F$ matrisinin $i$ numaralı dairesi, $\lambda_i$ merkezli ve yarıçapı $\lVert F \rVert_\infty$ olan dairenin içindedir. Bu daireler ayrıksa, @thm:man-gershgorin gereğince her biri tek bir özdeğer içerir. $D^{-1} (\Lambda + F) D$ matrisinde büyük bir $d_i$, $i$ numaralı satırın köşegen dışı elemanlarını $d_i$'ye böler ama $i$ numaralı sütunu $d_i$ ile çarpar, bu yüzden diğer daireler büyür.
:::

::: solution exr:ept-convection
1. Burada alt köşegen $a = -54.12$, üst köşegen $c = -13.12$ ve $d = 67.24$'tür. $a c > 0$ olduğundan $D = \operatorname{diag}((a / c)^{j / 2})$ matrisi $D^{-1} A D$ matrisini simetrik yapar. $d - 2 \sqrt{a c} \cos(k \pi / 41)$ özdeğerleri $14.10$ ile $120.38$ arasında yer alır.
2. $z = 67.24$ noktasında $\sigma_{\min}(z I - A) \approx 2.5 \cdot 10^{-11}$ olur ve $67.24 + 20 i$ noktasında yaklaşık $3 \cdot 10^{-5}$ olur. Böylece $\Lambda_{0.001}(A)$ kümesi eksenden 20 birim uzaklığa ulaşır. Bu kümeler, $d + a e^{i t} + c e^{-i t}$ eğrisinin çizdiği elipsin büyük bölümünü doldurur.
3. $\kappa(D) = 4.125^{19.5} \approx 10^{12}$. Matris normalden çok uzaktır ve gerçek özdeğerleri $A + E$ hakkında çok az şey söyler.
:::

::: solution exr:ept-lean
Köşegen dışı satır toplamları $1 < 4$ ve $2 < 5$'tir. Lemma, iddiayı bunlara indirger; `fin_cases` satırları ayırır ve `simp` ile `norm_num` toplamları hesaplar.

```lean
import Mathlib

theorem ept_nonsingular : (!![(4 : ℝ), 1; 2, 5]).det ≠ 0 := by
  apply det_ne_zero_of_sum_row_lt_diag
  intro k
  rw [Finset.sum_erase_eq_sub (Finset.mem_univ _)]
  fin_cases k <;> simp [Fin.sum_univ_two] <;> norm_num
```
:::
