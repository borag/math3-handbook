---
title: Değişmez alt uzaylar ve açılar
source: content/C3-numerical-linear-algebra/06-eigenvalue-perturbation/05-ept-subspaces.md
source_hash: "933c934e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki özdeğer birbirine yakın olduğunda özvektörleri çok dönebilir (@eq:ept-eigenvector-condition), ama bu özvektörlerin gerdiği düzlem kararlı olabilir. Bunu söylemek için alt uzaylar arasındaki açılara ihtiyacımız var.

## Kanonik açılar

$\mathcal{X}$ ve $\mathcal{Y}$, $\mathbb{C}^n$ içinde boyutu $k$ olan alt uzaylar olsun. Ortonormal tabanları $X$ ve $Y$ matrislerinin sütunlarında olsun.

::: definition def:ept-canonical-angles (Kanonik açılar)
$\cos \theta_1 \ge \dots \ge \cos \theta_k$, $X^{*} Y$ matrisinin tekil değerleri olsun ve $0 \le \theta_1 \le \dots \le \theta_k \le \pi / 2$ olsun. $\theta_i$ sayılarına $\mathcal{X}$ ile $\mathcal{Y}$ arasındaki **kanonik açılar** (canonical angles) denir. $\Theta(\mathcal{X}, \mathcal{Y}) = \operatorname{diag}(\theta_1, \dots, \theta_k)$ yazarız.
:::

::: lean def:ept-canonical-angles
:::

Kanonik açılar tabanların seçimine bağlı değildir. $k = 1$ için $\cos \theta_1 = \lvert x^{*} y \rvert$ olur. $X^{*} Y = P \cos \Theta \, R^{*}$ bir tekil değer ayrışımı ise $X P$ ve $Y R$ matrislerinin sütunları asli vektörlerdir. Bunlar $\theta_i$ açılarını yapan çiftlerdir. @fig:ept-angles içindeki resim iki düzlemi gösterir.

::: figure fig:ept-angles {fig=c3-ept-angles width=0.75}
$\operatorname{span}(e_1, e_2)$ ve $\operatorname{span}(e_1, \cos 35^\circ e_2 + \sin 35^\circ e_3)$ düzlemleri. Tabanlar, birinin hiçbir taban vektörü ötekinin içinde kalmayacak biçimde döndürülmüştür. Kanonik açılar 0 ve 35 derecedir. Asli vektörler, $e_1$ ile $e_1$ ve $e_2$ ile eğik vektördür (vurgulu).
:::

En büyük açı, alt uzayların uzaklığını ölçer. $X_\perp$, $\mathcal{X}$ alt uzayının tümleyeninin bir ortonormal tabanı olsun. $[X, X_\perp]$ üniter olduğundan $Y^{*} Y = I$ eşitliği şunu verir:
$$ (X_\perp^{*} Y)^{*} (X_\perp^{*} Y) = I - (X^{*} Y)^{*} (X^{*} Y) , $$
Bu matrisin özdeğerleri $1 - \cos^{2} \theta_i = \sin^{2} \theta_i$ olur. Dolayısıyla şu eşitlik elde edilir:
$$ \lVert \sin \Theta(\mathcal{X}, \mathcal{Y}) \rVert = \sin \theta_k = \lVert X_\perp^{*} Y \rVert . $$ {#eq:ept-sin-theta}
Bu değer, ortogonal izdüşüm matrislerinin $\lVert X X^{*} - Y Y^{*} \rVert$ uzaklığına da eşittir.

## Sin teta teoremi

$A$ ve $A + E$ Hermitsel matrisler olsun. $n \times k$ boyutlu bir ortonormal $\hat{X}$ ve elemanları $[a, b]$ aralığında olan bir köşegen $\hat{\Lambda}_1$ için $(A + E) \hat{X} = \hat{X} \hat{\Lambda}_1$ olsun. $A = [X_1, X_2] \operatorname{diag}(\Lambda_1, \Lambda_2) [X_1, X_2]^{*}$ bir üniter köşegenleştirme olsun ve $X_1$ matrisinin boyutu $n \times k$ olsun.

::: theorem thm:ept-davis-kahan (Davis ve Kahan, sin teta teoremi) {lean="none: the statement uses the setting of the text, an exact and an approximate invariant subspace, and the proof solves a Sylvester equation with separated spectra, which Mathlib does not treat"}
Bu durumda $\delta > 0$ olsun ve $\Lambda_2$ içindeki her özdeğerin $(a - \delta, b + \delta)$ aralığının dışında kaldığını varsayalım. O zaman
$$ \lVert \sin \Theta(X_1, \hat{X}) \rVert \le \frac{\lVert E \hat{X} \rVert}{\delta} \le \frac{\lVert E \rVert}{\delta} . $$ {#eq:ept-davis-kahan}
:::

::: proof
$(A + E) \hat{X} = \hat{X} \hat{\Lambda}_1$ eşitliğini soldan $X_2^{*}$ ile çarpın ve $X_2^{*} A = \Lambda_2 X_2^{*}$ eşitliğini kullanın. $S = X_2^{*} \hat{X}$ ile bu şunu verir:
$$ \Lambda_2 S - S \hat{\Lambda}_1 = - X_2^{*} E \hat{X} . $$
$c = (a + b) / 2$ ve $\rho = (b - a) / 2$ olsun ve sol tarafı $(\Lambda_2 - c I) S - S (\hat{\Lambda}_1 - c I)$ biçiminde yazın. $\Lambda_2 - c I$ matrisinin köşegen elemanlarının modülü en az $\rho + \delta$, $\hat{\Lambda}_1 - c I$ matrisininkiler ise en çok $\rho$ olur. Böylece $(\rho + \delta) \lVert S \rVert - \rho \lVert S \rVert \le \lVert E \hat{X} \rVert$ elde edilir. $X_2$, $X_1$ alt uzayının tümleyenini gerdiği için @eq:ept-sin-theta eşitliğinden $\lVert S \rVert = \lVert \sin \Theta(X_1, \hat{X}) \rVert$ bulunur.
:::

Weyl teoremi gereğince $\delta$ boşluğu en az $A$ matrisinin boşluğu eksi $\lVert E \rVert$ kadardır. @eq:ept-davis-kahan eşitsizliğinin ortadaki terimi, $A \hat{X} - \hat{X} \hat{\Lambda}_1 = - E \hat{X}$ artığının normudur. Bu yüzden teorem, hesaplanmış bir alt uzayın açısını hesaplanabilir bir artıkla sınırlar (@exr:ept-davis-kahan-residual).

## Yakın özdeğerler

@fig:ept-davis-kahan içindeki resmin (a) panelinde ölçülen sinüs, sınırın $0.13$ ile $0.63$ katı arasındadır. (b) panelinde 1'e yakın özdeğerin özvektörü için boşluk $0.001$'dir. Bu özvektörün sinüsü, $\lVert E \rVert \le 10^{-2}$ olan bazı $E$ matrisleri için $0.3$'ün üstüne çıkar. 1'e yakın iki özvektörün düzlemi için ise boşluk $\delta \approx 2$'dir ve sinüsü $\lVert E \rVert / \delta$ değerinin altında kalır.

::: figure fig:ept-davis-kahan {fig=c3-ept-davis-kahan width=0.9}
Normu $\eta$ olan simetrik $E$ için $A$ ile $A + E$ matrislerinin değişmez alt uzayları arasındaki açının sinüsü. (a) $A = \operatorname{diag}(0, 1, 1.5, 2, 2.5, 3)$ ve 0 özdeğerinin özvektörü, 40 farklı $\eta$ büyüklüğü için $\eta / \delta$ sınırına karşı çizilmiştir. Bütün noktalar kesikli köşegenin altındadır. (b) $A = \operatorname{diag}(1, 1.001, 3, 4, 5, 6)$. 1'e yakın özdeğerin tek başına alınan özvektörü (vurgulu), $\eta$ değeri $10^{-3}$'ü geçince çok döner. 1'e yakın iki özvektörün düzlemi (siyah) sınıra $\delta \approx 2$ ile uyar.
:::

Demek ki bir kümenin özvektörleri kötü koşulludur; küme geri kalan özdeğerlerden uzaksa değişmez alt uzayı ise iyi koşulludur.

::: check chk:ept-subspaces
1. $\mathbb{R}^3$ içinde $\operatorname{span}(e_1, e_2)$ ile $\operatorname{span}(e_1, e_3)$ arasındaki kanonik açıları bulun.
2. $A = \operatorname{diag}(1, 2, 10)$ ve $\lVert E \rVert = 0.1$ olsun. $A$ ve $A + E$ matrislerinin ilk iki özvektörünün gerdiği düzlemler arasındaki açıyı sınırlayın.
3. $\lVert E \rVert = 10^{-2}$ iken @thm:ept-davis-kahan neden $\operatorname{diag}(1, 1.001, 3)$ matrisinin 1 özdeğerinin tek başına alınan özvektörü hakkında bir şey söylemez?
:::
