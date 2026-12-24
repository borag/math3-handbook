---
title: Lie türevi
source: content/G4-manifolds/07-tensors-lie-derivative/05-tlie-lie-derivative.md
source_hash: "82bbee19"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X$ vektör alanı, $M$ üzerindeki noktaları kendi akışı $\theta$ boyunca hareket ettirir ve onlarla birlikte $M$ üzerindeki her nesneyi de hareket ettirir: fonksiyonları, vektör alanlarını ve tensör alanlarını. Lie türevi, nesnenin bu hareket altındaki değişim hızıdır. Nesnenin $\theta_t(p)$ noktasındaki hâlini $p$ noktasındaki hâliyle karşılaştırmak için, onu akışla $p$ noktasına geri taşırız.

## Bir akışla geri çekme

$X$, $M$ üzerinde akışı $\theta \colon \mathcal{D} \to M$ olan pürüzsüz bir vektör alanı olsun (@def:vff-flow). Akış bölgesi $\mathcal{D}$ açıktır ve $\{0\} \times M$ kümesini içerir. Bu yüzden her $p$ için, $(-\varepsilon, \varepsilon) \times V \subseteq \mathcal{D}$ olacak biçimde bir açık küme $V \ni p$ ve bir $\varepsilon > 0$ vardır. @thm:vff-fundamental-flows gereğince, $\lvert t \rvert < \varepsilon$ için $\theta_t$, $V$'yi içeren bir açık kümenin kendi görüntüsü üzerine bir difeomorfizmasıdır. Böylece $V$'nin noktalarında şu geri çekmeler tanımlıdır.

- Bir $f$ fonksiyonu için: $(\theta_t^* f)(p) = f(\theta_t(p))$.
- Bir $Y$ vektör alanı için: $(\theta_t^* Y)_p = d(\theta_{-t})_{\theta_t(p)}\big( Y_{\theta_t(p)} \big)$, yani $\theta_t(p)$ noktasındaki vektörün $p$ noktasına geri taşınmış hâli.
- Bir kovaryant $k$-tensör alanı $A$ için: $(\theta_t^* A)_p(v_1, \dots, v_k) = A_{\theta_t(p)}\big( d(\theta_t)_p v_1, \dots, d(\theta_t)_p v_k \big)$, @eq:tlie-pullback-tensor içindeki gibi.

Her durumda $(\theta_t^* \cdot)_p$, bütün $t$ değerleri için tek bir vektör uzayında yer alır: $\mathbb{R}$, $T_pM$ ya da $T^k(T_p^*M)$. Bu yüzden onun $t$'ye göre türevini alabiliriz.

::: definition def:tlie-lie-derivative (Lie türevi) {lean="none: Mathlib has the Lie bracket of vector fields, but not the Lie derivative of tensor fields"}
$X$, $M$ üzerinde akışı $\theta$ olan pürüzsüz bir vektör alanı olsun. Pürüzsüz bir $f$ fonksiyonunun, pürüzsüz bir $Y$ vektör alanının ya da pürüzsüz bir kovaryant $A$ tensör alanının $X$ boyunca **Lie türevi** (Lie derivative) şudur:
$$ (\mathcal{L}_X f)(p) = \frac{d}{dt}\Big|_{t = 0} f(\theta_t(p)) , \qquad (\mathcal{L}_X Y)_p = \frac{d}{dt}\Big|_{t = 0} (\theta_t^* Y)_p , \qquad (\mathcal{L}_X A)_p = \frac{d}{dt}\Big|_{t = 0} (\theta_t^* A)_p . $$ {#eq:tlie-lie-derivative}
:::

Türevler vardır ve sonuçlar pürüzsüzdür. $p$ etrafındaki bir haritada $(\theta_t^* A)_{\mathbf{x}}$ bileşenleri şunlardır:
$$ (\theta_t^* A)_{i_1 \dots i_k}(\mathbf{x}) = \sum_{j_1, \dots, j_k} A_{j_1 \dots j_k}(\theta_t(\mathbf{x})) \, \frac{\partial \theta_t^{j_1}}{\partial x^{i_1}}(\mathbf{x}) \cdots \frac{\partial \theta_t^{j_k}}{\partial x^{i_k}}(\mathbf{x}) , $$
bu, @prop:tlie-change-of-components önermesinin $\theta_t$'ye uygulanmasından çıkar. Akış $(t, \mathbf{x})$'te pürüzsüzdür, bu yüzden bu bileşenler de $(t, \mathbf{x})$'te pürüzsüzdür. Bunların $t = 0$ anındaki $t$'ye göre türevleri $\mathbf{x}$'te pürüzsüzdür. Aynısı, $\theta_t^* Y$ alanının $D\theta_{-t}(\theta_t(\mathbf{x})) \, Y(\theta_t(\mathbf{x}))$ bileşenleri için de geçerlidir. Böylece $\mathcal{L}_X A$, $A$ ile aynı mertebeden pürüzsüz bir tensör alanıdır ve $\mathcal{L}_X Y$ pürüzsüz bir vektör alanıdır.

Bir fonksiyon için $t \mapsto \theta_t(p)$, $p$'den geçen integral eğrisidir ve bu eğrinin $0$ anındaki hız vektörü $X_p$'dir. Bu yüzden $(\mathcal{L}_X f)(p) = X_p f$ olur; dolayısıyla şu eşitlik geçerlidir:
$$ \mathcal{L}_X f = Xf . $$ {#eq:tlie-lie-function}

## Vektör alanları

Bir vektör alanı üzerinde Lie türevi, Bölüm 5'teki parantezdir. @prop:vff-lie-derivative bunu koordinatlarla ispatlamıştı. Burada, iki tarafı fonksiyonlar üzerinde test eden, koordinatsız bir ispat veriyoruz.

::: theorem thm:tlie-lie-bracket (Bir vektör alanının Lie türevi) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
$M$ üzerindeki pürüzsüz $X$ ve $Y$ vektör alanları için $\mathcal{L}_X Y = [X, Y]$.
:::

::: proof
$p$ noktasını ve $M$ üzerinde pürüzsüz bir $f$ fonksiyonunu sabitleyelim. $p$ noktasında iki taraf da $T_pM$ içinde birer vektördür. Bu yüzden ikisinin $f$ üzerinde aynı değeri verdiğini göstermek yeter. $(\theta_t^* Y)_p$ vektörü $f$ üzerine şöyle etki eder:
$$ (\theta_t^* Y)_p f = d(\theta_{-t})\big( Y_{\theta_t(p)} \big) f = Y_{\theta_t(p)}(f \circ \theta_{-t}) . $$
Bir vektörü $f$'ye uygulamak doğrusal bir $T_pM \to \mathbb{R}$ dönüşümüdür. Bu yüzden $t$'ye göre türev almayla sırası değiştirilebilir ve $(\mathcal{L}_X Y)_p f$, $t$'nin bu fonksiyonunun $t = 0$ anındaki türevidir. $(t, s)$, $(0, 0)$ yakınında olmak üzere şunu tanımlayalım:
$$ H(t, s) = Y_{\theta_t(p)}(f \circ \theta_{-s}) = \big( Y (f \circ \theta_{-s}) \big)(\theta_t(p)) $$
$(s, q) \mapsto f(\theta_{-s}(q))$ dönüşümü pürüzsüzdür. Bu yüzden bir haritada $Y(f \circ \theta_{-s})(q) = \sum_i Y^i(q) \, \partial_i (f \circ \theta_{-s})(q)$ ifadesi $(s, q)$'da pürüzsüzdür ve $H$ pürüzsüzdür. Zincir kuralı gereğince, $t \mapsto H(t, t)$ fonksiyonunun $0$ noktasındaki türevi $\partial_t H(0, 0) + \partial_s H(0, 0)$'dır. Şimdi $H(t, 0) = (Yf)(\theta_t(p))$ olduğundan, @eq:tlie-lie-function eşitliğinden $\partial_t H(0, 0) = X_p(Yf)$ bulunur. Diğer terim için, $s$'ye göre ve haritadaki kısmi türevlerin sırası değiştirilebilir, dolayısıyla şu eşitlik geçerlidir:
$$ \partial_s H(0, s) \big|_{s = 0} = Y_p\Big( \frac{\partial}{\partial s}\Big|_{s = 0} f \circ \theta_{-s} \Big) = Y_p(-Xf) . $$
Böylece $(\mathcal{L}_X Y)_p f = X_p(Yf) - Y_p(Xf) = [X, Y]_p f$ olur.
:::

Böylece $\mathcal{L}_X Y = -\mathcal{L}_Y X$ olur ve bu, tanımdan açık değildir. $\mathbb{R}^n$ üzerinde $X = \partial/\partial x$ için akış bir ötelemedir, $\theta_t^* Y$, $Y$ alanının $t$ kadar kaydırılmış hâlidir ve @exr:tlie-bracket-translation alıştırmasının gösterdiği gibi $\mathcal{L}_X Y = \partial Y/\partial x$ olur. @fig:tlie-lie-derivative içindeki resim, akışın vektörleri döndürdüğü bir durumu gösterir.

::: figure fig:tlie-lie-derivative {fig=g4-tlie-lie-derivative width=1.0}
Sabit $Y = \partial_x$ alanının, düzlemin $X = -y \, \partial_x + x \, \partial_y$ dönme alanı boyunca $p = (1, 0)$ noktasındaki Lie türevi. (a) $X$'in $p$'den geçen akış çizgisi, $t = 0$, $0.5$ ve $1$ için $\theta_t(p)$ noktalarındaki $Y$ vektörleri ve aynı vektörlerin $d\theta_{-t}$ ile, yani $-t$ kadar dönmeyle, $p$'ye geri taşınmış hâlleri. (b) $p$ noktasında, geri taşınan $(\cos t, -\sin t)$ vektörlerinin uçları birim çember üzerinde hareket eder. Bunların $t = 0$ anındaki hızı $(\mathcal{L}_X Y)_p = (0, -1) = [X, Y]_p$'dir.
:::

## Koordinatlarda tensör alanları

$\mathbb{R}^n$'nin bir açık kümesi üzerindeki bir $2$-tensör alanı $A$ için Lie türevinin, $A$ ve $X$'in bileşenleri cinsinden bir formülü vardır. $A$ ile $(A_{ij})$ matrisini de gösterelim. Akış $\theta_t(\mathbf{x}) = \mathbf{x} + tX(\mathbf{x}) + O(t^2)$ eşitliğini sağlar. Türevi $\partial_t D\theta_t(\mathbf{x}) = DX(\theta_t(\mathbf{x})) \, D\theta_t(\mathbf{x})$ eşitliğini sağlar, bu yüzden $D\theta_t(\mathbf{x}) = I + t \, DX(\mathbf{x}) + O(t^2)$ olur. $\theta_t^* A$ alanının $\mathbf{x}$ noktasındaki matrisi $D\theta_t(\mathbf{x})^{\mathsf T} \, A(\theta_t(\mathbf{x})) \, D\theta_t(\mathbf{x})$'tir ve bunun $t = 0$ anındaki türevi $DX^{\mathsf T} A + \sum_k X^k \, \partial_k A + A \, DX$'tir. Bileşenlerle şu formül bulunur:
$$ (\mathcal{L}_X A)_{ij} = \sum_k \Big( X^k \, \frac{\partial A_{ij}}{\partial x^k} + A_{kj} \, \frac{\partial X^k}{\partial x^i} + A_{ik} \, \frac{\partial X^k}{\partial x^j} \Big) . $$ {#eq:tlie-lie-2-tensor}
İlk terim, bileşenlerin $X$ boyunca değişimidir. Diğer ikisi, akışın koordinat vektörlerini nasıl uzattığını ve döndürdüğünü kaydeder. Bir manifoldun haritasında da aynı formül geçerlidir, çünkü $X$'in yerel temsilcisinin akışı, akışın yerel temsilcisidir.

::: example ex:tlie-round-rotation (Bir dönme boyunca yuvarlak metrik)
$Z = (-y, x, 0)$, $S^2$'nin $z$ ekseni etrafındaki dönme alanı olsun (@ex:vff-sphere-rotation). Akışı $\theta_t$, $t$ kadar bir dönmedir ve @ex:tlie-sphere-isometries gereğince yuvarlak $g$ metriğinin bir izometrisidir. Bu yüzden bütün $t$ için $\theta_t^* g = g$ olur ve $\mathcal{L}_Z g = 0$'dır.

Formül aynı sonucu verir. Stereografik haritada $Z$, $-v \, \partial_u + u \, \partial_v$ alanıdır (@eq:vff-stereographic-rotation) ve $g = \lambda \, (du^2 + dv^2)$, $\lambda = 4/(1 + u^2 + v^2)^2$ biçimindedir. $\lambda$ fonksiyonu yalnızca $u^2 + v^2$'ye bağlıdır, bu yüzden $Z\lambda = -v\lambda_u + u\lambda_v = 0$ olur. $DZ$ matrisinin satırları $(0, -1)$ ve $(1, 0)$'dır, bu yüzden $DZ^{\mathsf T} + DZ = 0$'dır. @eq:tlie-lie-2-tensor eşitliğinden $\mathcal{L}_Z g = (Z\lambda) I + \lambda (DZ^{\mathsf T} + DZ) = 0$ bulunur.
:::

Aynı haritadaki $S = u \, \partial_u + v \, \partial_v$ ölçekleme alanı için $DS = I$ ve $D = 1 + u^2 + v^2$ olmak üzere $S\lambda = -16(u^2 + v^2)/D^3$'tür. Böylece $\mathcal{L}_S g = 8(1 - u^2 - v^2) D^{-3} (du^2 + dv^2)$ olur ve bu $0$ değildir. Bu alanın akışı $S^2$'nin noktalarını güney kutbundan uzaklaştırır ve uzunlukları değiştirir.

::: check chk:tlie-lie-derivative
1. $\mathbb{R}$ üzerinde $X = x \, \partial_x$ olsun, akışı $\theta_t(x) = e^t x$'tir. $f(x) = x^2$ için $\mathcal{L}_X f$ değerini akıştan hesaplayın ve $Xf$ ile karşılaştırın.
2. $\mathbb{R}^2$ üzerinde $X = x \, \partial_y$ olsun, akışı $\theta_t(x, y) = (x, y + tx)$'tir. $\theta_t^* dx$ ve $\theta_t^* dy$ değerlerini, sonra $\mathcal{L}_X dx$ ve $\mathcal{L}_X dy$ değerlerini hesaplayın.
3. $\mathbb{R}^2$ üzerinde $S = x \, \partial_x + y \, \partial_y$ olsun. $\theta_t^* (dx^2 + dy^2)$ ve $\mathcal{L}_S (dx^2 + dy^2)$ ifadelerini bulun.
:::
