---
title: Değerler alanı ve geçici büyüme
source: content/C3-numerical-linear-algebra/06-eigenvalue-perturbation/07-ept-field.md
source_hash: "6cf625c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Özdeğerler, büyük $k$ ve $t$ için $A^k$ ve $e^{tA}$ hakkında belirleyicidir. Ancak normal olmayan bir matriste orta büyüklükteki $k$ ve $t$ için çok az şey söylerler. Değerler alanı küçük $t$ için $e^{tA}$'yı denetler. Kreiss teoremi ise kuvvetleri sözde spektrumlara bağlar.

## Değerler alanı

::: definition def:ept-field-of-values (Değerler alanı)
$A$ matrisinin **değerler alanı** (field of values) ya da sayısal değer kümesi şu kümedir:
$$ W(A) = \{ x^{*} A x : x \in \mathbb{C}^n, \ \lVert x \rVert = 1 \} . $$
:::

::: lean def:ept-field-of-values
:::

::: proposition prop:ept-spectrum-in-field (Temel özellikler)
$A$, $n \times n$ boyutlu bir matris olsun.

1. $A$'nın her özdeğeri $W(A)$ içindedir.
2. $W(A)$ kompakttır, üniter $U$ için $W(U^{*} A U) = W(A)$ olur ve karmaşık $\alpha$ ile $\beta$ için $W(\alpha A + \beta I) = \alpha W(A) + \beta$ olur.
3. $A$ normal ise $W(A)$, özdeğerlerin dışbükey örtüsüdür. $A$ Hermitsel ise $W(A) = [\lambda_n, \lambda_1]$ olur.
:::

::: proof
$A x = \lambda x$ eşitliğini sağlayan bir birim özvektör $x$ için $x^{*} A x = \lambda$ bulunur. Bu, birinci iddiayı ispatlar. Diğer iddialar @exr:ept-field-basic alıştırmasındadır.
:::

::: lean prop:ept-spectrum-in-field
:::

$2 \times 2$ boyutlu bir matris için $W(A)$'nın kesin bir betimlemesi vardır.

::: proposition prop:ept-elliptical-range (Eliptik değer kümesi teoremi) {lean="none: the description of the field of values of a 2 by 2 matrix as an elliptical disc needs a long computation in the plane, and Mathlib has no elliptical discs"}
$A$, özdeğerleri $\lambda_1$ ve $\lambda_2$ olan $2 \times 2$ boyutlu bir matris olsun. O zaman $W(A)$, odakları $\lambda_1$ ve $\lambda_2$ olan ve yedek ekseninin uzunluğu $\operatorname{dep}(A)$ olan kapalı elips bölgesidir. $\operatorname{dep}(A) = 0$ ise $W(A)$, $\lambda_1$'den $\lambda_2$'ye giden doğru parçasıdır.
:::

::: proof
Üniter bir Schur biçimi, $\lvert c \rvert = \operatorname{dep}(A)$ olmak üzere $A = Q \begin{pmatrix} \lambda_1 & c \\ 0 & \lambda_2 \end{pmatrix} Q^{*}$ verir. Kaydırma, döndürme ve köşegen üniter benzerlik odakları ve $W(A)$'yı aynı biçimde taşır (@prop:ept-spectrum-in-field). Bu yüzden $a, b \ge 0$ olmak üzere $A = \begin{pmatrix} a & b \\ 0 & -a \end{pmatrix}$ alabiliriz.

Modülü 1 olan bir çarpan farkıyla, her birim vektör $0 \le t \le \pi / 2$ için $x = (\cos t, e^{i \varphi} \sin t)$ biçimindedir. $s = 2 t$ ve $B = b / 2$ ile
$$ x^{*} A x = a \cos s + B \sin s \, e^{i \varphi} , \qquad 0 \le s \le \pi . $$ {#eq:ept-2x2-field}
$u + i v$ bu nokta olsun ve $R^{2} = a^{2} + B^{2}$ alalım. $W(A)$'nın, odakları $\pm a$ ve yedek ekseni $2 B = \operatorname{dep}(A)$ olan, $u^{2} / R^{2} + v^{2} / B^{2} \le 1$ ile verilen $\mathcal{E}$ kümesi olduğunu iddia ediyoruz.

$W(A) \subseteq \mathcal{E}$: Cauchy-Schwarz eşitsizliğinden $u^{2} = (a \cos s + B \sin s \cos \varphi)^{2} \le R^{2} (\cos^{2} s + \sin^{2} s \cos^{2} \varphi)$ olur. Dolayısıyla $u^{2} / R^{2} \le 1 - \sin^{2} s \sin^{2} \varphi = 1 - v^{2} / B^{2}$ bulunur.

$\mathcal{E} \subseteq W(A)$: sabit bir $s$ için @eq:ept-2x2-field noktaları, merkezi $a \cos s$ ve yarıçapı $B \sin s$ olan çemberi oluşturur. $\gamma = \cos s$ olmak üzere $h = u^{2} + v^{2} - B^{2} - 2 a u \gamma + R^{2} \gamma^{2}$ sıfır olduğunda $(u, v)$ noktası bu çemberin üzerindedir. $\gamma = \pm 1$ için $h = (u \mp a)^{2} + v^{2} \ge 0$ olur. $\gamma = a u / R^{2}$ için $\mathcal{E}$ üzerinde $h = B^{2} (u^{2} / R^{2} + v^{2} / B^{2} - 1) \le 0$ olur. Demek ki $h$'nin bir sıfırı vardır. $b = 0$ ise noktalar $[-a, a]$ doğru parçasını doldurur.
:::

::: theorem thm:ept-toeplitz-hausdorff (Toeplitz ve Hausdorff) {lean="none: the proof reduces to the elliptical range theorem for compressions of order 2, prop:ept-elliptical-range, which is also not stated"}
Her kare matrisin değerler alanı dışbükeydir.
:::

::: proof
$z_1 = x_1^{*} A x_1$ ve $z_2 = x_2^{*} A x_2$ olsun. Burada $x_1$, $x_2$ birim vektörlerdir ve biri diğerinin katı değildir. $n \times 2$ boyutlu $P$ matrisinin sütunları ortonormal olsun ve $x_1$ ile $x_2$'nin gerdiği uzayı gersin. Bu uzayın birim vektörleri $\lVert w \rVert = 1$ olmak üzere $P w$ biçimindedir ve $(P w)^{*} A (P w) = w^{*} P^{*} A P w$ olur. Böylece $W(P^{*} A P)$, $W(A)$'nın $z_1$ ve $z_2$'yi içeren bir alt kümesidir. @prop:ept-elliptical-range gereğince bu küme dışbükeydir, dolayısıyla $z_1$'den $z_2$'ye giden doğru parçasını içerir.
:::

## Sınırın hesaplanması

$H = (A + A^{*}) / 2$ olmak üzere $\operatorname{Re} x^{*} A x = x^{*} H x$ olduğundan, $W(A)$ üzerindeki en büyük gerçek kısım $\lambda_1(H)$'dir ve $H$'nin bir birim özvektörü $x$ ile elde edilir. $A$'yı $e^{-i \phi}$ ile döndürmek diğer yönleri verir (@exr:ept-support).

::: algorithm alg:ept-field-boundary (Değerler alanının sınırı)
1. $\phi = 2 \pi k / m$, $k = 0, \dots, m - 1$ için:
2. | $H \leftarrow (e^{-i \phi} A + e^{i \phi} A^{*}) / 2$ olsun
3. | $x \leftarrow$ $H$'nin en büyük özdeğerine karşılık gelen bir birim özvektör olsun
4. | $z_k \leftarrow x^{*} A x$ olsun
5. $z_0, \dots, z_{m - 1}$ noktalarını saat yönünün tersine sıralı olarak döndürün
:::

`examples/C3/pspec/` içindeki `FieldBoundary`, $H = P + i Q$ matrisini, blokları $P$, $-Q$, $Q$ ve $P$ olan gerçek simetrik matris olarak yazar. Bu matrisin özdeğerleri $H$'ninkilerle aynıdır, ama her biri iki kez görünür. Program bir Jacobi çözücüsü kullanır. @fig:ept-field içindeki resim iki değerler alanını gösterir.

::: figure fig:ept-field {fig=c3-ept-field width=0.9}
(a) Satırları $(1, 2)$ ve $(0, 3)$ olan matris için $W(A)$: odakları 1 ve 3 (siyah) olan $(u - 2)^{2} / 2 + v^{2} \le 1$ elips bölgesi (vurgulu). Gri noktalar, rastgele seçilen 400 birim $x$ için $x^{*} A x$ değerleridir. (b) 8 mertebeli rastgele bir gerçek $R$ matrisi: 180 yönden elde edilen $W(R)$ sınırı ve özdeğerler. Sayısal apsis $0.548$'dir (kesikli çizgi), özdeğerler için bu değer $0.427$'dir. Sayısal yarıçap $0.723$'tür ve $\lVert R \rVert = 0.954$'tür.
:::

## Sayısal apsis ve üstel fonksiyon

$\omega(A) = \max \operatorname{Re} W(A) = \lambda_1(H)$ sayısına **sayısal apsis** (numerical abscissa) denir. Bu sayı $e^{tA}$'nın başlangıç davranışını denetler:
$$ \lVert e^{tA} \rVert \le e^{t \omega(A)} \quad (t \ge 0) , \qquad \frac{d}{dt} \lVert e^{tA} \rVert \Big|_{t = 0^{+}} = \omega(A) . $$ {#eq:ept-omega}
Sınır için, $x(t) = e^{tA} x_0$ olsun. O zaman $\frac{d}{dt} \lVert x \rVert^{2} = 2 \operatorname{Re} x^{*} A x \le 2 \omega(A) \lVert x \rVert^{2}$ olur. Eğim için, $(I + t A)^{*} (I + t A) = I + 2 t H + t^{2} A^{*} A$ matrisinin en büyük özdeğeri $1 + 2 t \omega(A) + O(t^{2})$'dir.

Spektral apsis $\alpha(A) = \max \operatorname{Re} \lambda_i \le \omega(A)$, $t \to \infty$ iken $e^{tA}$'yı denetler. $\alpha(A) < 0 < \omega(A)$ ise norm önce büyür, sonra azalır. Buna **geçici büyüme** (transient growth) denir. Normal bir matriste geçici büyüme yoktur, çünkü $\lVert e^{tA} \rVert = e^{t \alpha(A)}$ ve $\lVert A^k \rVert = \rho(A)^k$ olur.

## Kuvvetler ve Kreiss matris teoremi

Kuvvetler için, [[spectral-radius|spektral yarıçap]] $\rho(A)$ 1'in altındaysa $\lVert A^k \rVert \to 0$ olur. $\lVert A^k \rVert$ değerinin önce ne kadar yükselebileceğini (@fig:ept-transient) Kreiss sabiti ölçer:
$$ K(A) = \sup_{\lvert z \rvert > 1} (\lvert z \rvert - 1) \, \lVert (z I - A)^{-1} \rVert . $$ {#eq:ept-kreiss}
Sözde spektrumlar cinsinden, $\Lambda_\varepsilon(A)$ içinde $\lvert z \rvert > 1 + \eta$ olan bir nokta varsa $K(A) > \eta / \varepsilon$ olur.

::: theorem thm:ept-kreiss (Kreiss matris teoremi) {lean="none: the upper bound needs a contour integral of the resolvent and a bound on the arc length of rational curves, and Mathlib has no such estimate"}
Her $n \times n$ boyutlu $A$ matrisi için şu eşitsizlikler geçerlidir:
$$ K(A) \le \sup_{k \ge 0} \lVert A^k \rVert \le e \, n \, K(A) . $$
:::

Alt sınır için $M = \sup_k \lVert A^k \rVert < \infty$ olsun. $\lvert z \rvert > 1$ için $(z I - A)^{-1} = \sum_{k \ge 0} A^k / z^{k + 1}$ Neumann serisinin normu en çok $M / (\lvert z \rvert - 1)$'dir. Üst sınır daha zordur (@exr:ept-kreiss).

::: figure fig:ept-transient {fig=c3-ept-transient width=0.9}
(a) Satırları $(0.9, 5)$ ve $(0, 0.8)$ olan $A$ için $\lVert A^k \rVert$. Değer $k = 6$'da $13.48$'e yükselir, sonra azalır. Kesikli eğri $0.9^{k}$'dır, yani spektral yarıçapın hızıdır. Kesikli doğru $K(A) = 8.61$'dir. (b) Spektral apsisi $-0.1$ olan $B = A - I$ için $\lVert e^{tB} \rVert$. Eğri $\omega(B) = 2.35$ eğimiyle başlar (siyah doğru parçası) ve $t = 6.9$ civarında $12.5$ ile tepe yapar.
:::

\(a) panelinde @thm:ept-kreiss sınırları $8.61 \le 13.48 \le 46.8$ olarak okunur. Özdeğerler 13 katlık bir büyümeyi düşündürmez. Değerler alanı $\lVert e^{tB} \rVert$ değerinin başlangıcını öngörür, sözde spektrumlar ise büyüklüğünü sınırlar.

::: check chk:ept-field
1. $A = \operatorname{diag}(1, i)$ için $W(A)$ ve $\omega(A)$ değerlerini bulun.
2. Satırları $(0, 2)$ ve $(0, 0)$ olan matris için $\omega(A)$ kaçtır ve bu değer küçük $t$ için $\lVert e^{tA} \rVert$ hakkında ne söyler?
3. $\lvert z \rvert > \lVert A \rVert$ iken $\lVert (z I - A)^{-1} \rVert \le 1 / (\lvert z \rvert - \lVert A \rVert)$ olduğunu Neumann serisinden gösterin. Bu, $\Lambda_\varepsilon(A)$ hakkında ne söyler?
:::
