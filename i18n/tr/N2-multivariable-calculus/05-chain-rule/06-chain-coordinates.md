---
title: Kutupsal, silindirik ve küresel koordinatlar
source: content/N2-multivariable-calculus/05-chain-rule/06-chain-coordinates.md
source_hash: "32ef2620"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir radar ekranı bir uçağın konumunu $x$ ve $y$ ile değil, $r$ uzaklığı ve $\theta$ yön açısı ile verir. İki betimleme bir dönüşümle birbirine bağlanır ve zincir kuralı, bir betimlemedeki türevleri öbür betimlemedeki türevlere çevirir.

::: definition def:polar-map (Kutupsal koordinatlar)
Kutupsal dönüşüm, şöyle tanımlanan $\mathbf{P} \colon (0, \infty) \times \mathbb{R} \to \mathbb{R}^2$ dönüşümüdür:
$$ \mathbf{P}(r, \theta) = (r \cos\theta, \ r \sin\theta) . $$
$(x, y) = \mathbf{P}(r, \theta)$ olacak biçimdeki $r$ ve $\theta$ sayılarına $(x, y)$ noktasının **kutupsal koordinatlar**ı (polar coordinates) denir.
:::

::: lean def:polar-map
:::

Orijinden farklı her noktanın kutupsal koordinatları $r = \sqrt{x^2 + y^2}$ ve $2\pi$'nin bir katı farkıyla tek olan bir $\theta$ açısıdır. $(0, \infty) \times (-\pi, \pi)$ şeridi üzerinde $\mathbf{P}$ dönüşümü birebirdir ve $\{(x, 0) : x \le 0\}$ yarı doğrusu çıkarılmış düzlemin üzerine örtendir. Jacobi matrisi ve determinantı şunlardır:
$$ J_{\mathbf{P}}(r, \theta) = \begin{bmatrix} \cos\theta & -r \sin\theta \\ \sin\theta & r \cos\theta \end{bmatrix}, \qquad \det J_{\mathbf{P}}(r, \theta) = r \cos^2\theta + r \sin^2\theta = r . $$ {#eq:chain-polar-jacobian}
Sütunlar koordinat eğrilerinin hız vektörleridir: ilk sütun $(\cos\theta, \sin\theta)$ ışın boyunca birim vektördür, ikinci sütun $r(-\sin\theta, \cos\theta)$ ise $r$ yarıçaplı çember boyunca hız vektörüdür. İki sütun ortogonaldir ve uzunlukları 1 ile $r$'dir. Böylece $\mathbf{P}$, kenarları $\Delta r$ ve $\Delta\theta$ olan küçük bir dikdörtgeni, kenarları $\Delta r$ ve $r \, \Delta\theta$ olan bir dikdörtgene yakın, eğri kenarlı bir halka parçasına götürür. @fig:chain-polar-grid içindeki resmin gösterdiği gibi, bu parçanın alanı yaklaşık $r \, \Delta r \, \Delta\theta$'dır. Bölüm 11, çift katlı integrallerde değişken değiştirmeyi bu $r$ çarpanı üzerine kurar.

::: figure fig:chain-polar-grid {fig=n2-polar-grid width=0.95}
Kutupsal dönüşüm. (a) $(r, \theta)$ düzleminde $0.5 \le r \le 2$, $0 \le \theta \le \pi/2$ dikdörtgeninin bir ızgarası; küçük bir hücre boyalıdır. (b) Bunun $\mathbf{P}$ altındaki görüntüsü: ışınlar ve çeyrek çemberler. Boyalı hücre, kenarları $\Delta r$ ve yaklaşık $r \, \Delta\theta$ olan bir halka parçasına gider, bu yüzden orijinden uzak hücrelerin görüntüleri daha büyüktür. Çarpan $\det J_{\mathbf{P}} = r$'dir.
:::

## Kutupsal koordinatlarda türevler

$u(x, y)$ türevlenebilir olsun ve $v(r, \theta) = u(r\cos\theta, r\sin\theta)$ aynı fonksiyonun kutupsal koordinatlardaki hâli olsun. @eq:chain-classical gereğince şu eşitlikler geçerlidir:
$$ \frac{\partial v}{\partial r} = \cos\theta \, \frac{\partial u}{\partial x} + \sin\theta \, \frac{\partial u}{\partial y}, \qquad \frac{\partial v}{\partial \theta} = -r\sin\theta \, \frac{\partial u}{\partial x} + r\cos\theta \, \frac{\partial u}{\partial y} . $$ {#eq:chain-polar-partials}
Matrislerle bu, $\begin{bmatrix} v_r & v_\theta \end{bmatrix} = \begin{bmatrix} u_x & u_y \end{bmatrix} J_{\mathbf{P}}$ olur. İlk formül, $\partial v / \partial r$ türevinin $u$'nun ışın boyunca $(\cos\theta, \sin\theta)$ birim yönündeki türevi olduğunu söyler. İkincisi, $\frac{1}{r} \partial v / \partial \theta$ ifadesinin $u$'nun ona ortogonal olan $(-\sin\theta, \cos\theta)$ birim yönündeki türevi olduğunu söyler. Bu iki birim vektör ortonormal bir taban oluşturur, bu yüzden $\nabla u$'nun iki bileşeninin kareleri toplamı, uzunluğunun karesine eşittir:
$$ \lVert \nabla u \rVert^2 = \Big( \frac{\partial v}{\partial r} \Big)^2 + \frac{1}{r^2} \Big( \frac{\partial v}{\partial \theta} \Big)^2 . $$ {#eq:chain-polar-gradient}
$u = x^2 + y^2$ için $v = r^2$, $v_r = 2r$, $v_\theta = 0$ ve $\lVert \nabla u \rVert^2 = 4r^2 = 4(x^2 + y^2)$ bulunur; doğrudan hesap da bunu doğrular. $x > 0$ yarı düzleminde $u = y/x$ için yalnızca $\theta$'ya bağlı olan $v = \tan\theta$ fonksiyonu bulunur ve $\lVert \nabla u \rVert^2 = \sec^4\theta / r^2$ olur.

## Silindirik koordinatlar

Uzayda $z$'yi koruyun ve $(x, y)$ düzleminde kutupsal koordinatları kullanın. Silindirik dönüşüm şudur:
$$ \mathbf{C}(r, \theta, z) = (r\cos\theta, \ r\sin\theta, \ z), \qquad J_{\mathbf{C}} = \begin{bmatrix} \cos\theta & -r\sin\theta & 0 \\ \sin\theta & r\cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad \det J_{\mathbf{C}} = r . $$ {#eq:chain-cylindrical}
$(r, \theta, z)$ sayılarına noktanın **silindirik koordinatlar**ı (cylindrical coordinates) denir. $r = \text{sabit}$ kümeleri $z$ ekseni etrafındaki silindirlerdir ve ad buradan gelir; @fig:chain-cylindrical-coordinates içindeki resme bakın.

::: figure fig:chain-cylindrical-coordinates {fig=n2-cylindrical-coordinates width=0.6}
Uzayda bir $\mathbf{p}$ noktasının silindirik koordinatları. Nokta, $z$ ekseni etrafındaki $r$ yarıçaplı silindir üzerinde, $z$ yüksekliğindedir ve $(x, y)$ düzlemindeki gölgesinin kutupsal açısı $\theta$'dır.
:::

## Küresel koordinatlar

Dünya üzerindeki bir nokta enlemi ve boylamıyla verilir. Matematikte açıyı ekvatordan değil, kuzey kutbundan ölçeriz.

::: definition def:spherical-map (Küresel koordinatlar)
Küresel dönüşüm, şöyle tanımlanan $\mathbf{S} \colon (0, \infty) \times (0, \pi) \times \mathbb{R} \to \mathbb{R}^3$ dönüşümüdür:
$$ \mathbf{S}(\rho, \varphi, \theta) = (\rho \sin\varphi \cos\theta, \ \rho \sin\varphi \sin\theta, \ \rho \cos\varphi) . $$
$(\rho, \varphi, \theta)$ sayılarına $\mathbf{S}(\rho, \varphi, \theta)$ noktasının **küresel koordinatlar**ı (spherical coordinates) denir: $\rho$ noktanın orijine uzaklığı, $\varphi$ ise noktanın pozitif $z$ ekseniyle yaptığı açıdır. $\theta$ açısı, noktanın $(x, y)$ düzlemindeki gölgesinin kutupsal açısıdır.
:::

::: lean def:spherical-map
:::

@fig:chain-spherical-coordinates içindeki resim üç koordinatı gösteriyor. Fizik kitapları $\varphi$ ve $\theta$ adlarının yerini çoğu zaman değiştirir, bu yüzden her kitabın kullandığı gösterimi kontrol edin. $\mathbf{S}$'nin Jacobi matrisi şudur:
$$ J_{\mathbf{S}} = \begin{bmatrix} \sin\varphi\cos\theta & \rho\cos\varphi\cos\theta & -\rho\sin\varphi\sin\theta \\ \sin\varphi\sin\theta & \rho\cos\varphi\sin\theta & \rho\sin\varphi\cos\theta \\ \cos\varphi & -\rho\sin\varphi & 0 \end{bmatrix} . $$

::: figure fig:chain-spherical-coordinates {fig=n2-spherical-coordinates width=0.6}
Bir $\mathbf{p}$ noktasının küresel koordinatları. Orijinden $\mathbf{p}$'ye giden doğru parçasının uzunluğu $\rho$'dur ve bu doğru parçası $z$ ekseniyle $\varphi$ açısı yapar. Bu doğru parçasının $(x, y)$ düzlemindeki gölgesinin uzunluğu $\rho\sin\varphi$, kutupsal açısı $\theta$'dır ve $\mathbf{p}$'nin yüksekliği $\rho\cos\varphi$'dir.
:::

$J_{\mathbf{S}}$'nin determinantını son satırına göre açabilirdik. Zincir kuralı daha kısa bir yol verir. $\mathbf{S}(\rho, \varphi, \theta)$ noktasının silindirik koordinatları $r = \rho\sin\varphi$, aynı $\theta$ ve $z = \rho\cos\varphi$'dir. Böylece $\mathbf{S} = \mathbf{C} \circ \mathbf{Q}$ olur; burada $\mathbf{Q}(\rho, \varphi, \theta) = (\rho\sin\varphi, \ \theta, \ \rho\cos\varphi)$ olup sıra $(r, \theta, z)$'dir.

::: proposition prop:chain-spherical-determinant (Küresel dönüşümün determinantı)
$\det J_{\mathbf{S}}(\rho, \varphi, \theta) = \rho^2 \sin\varphi$.
:::

::: proof
$\mathbf{Q}$'nun Jacobi matrisi şudur:
$$ J_{\mathbf{Q}} = \begin{bmatrix} \sin\varphi & \rho\cos\varphi & 0 \\ 0 & 0 & 1 \\ \cos\varphi & -\rho\sin\varphi & 0 \end{bmatrix} . $$
Determinantı ikinci satıra göre açalım: 0 olmayan tek eleman 2. satır ve 3. sütundaki 1'dir ve işareti $(-1)^{2+3} = -1$'dir, bu yüzden şunu buluruz:
$$ \det J_{\mathbf{Q}} = -\det \begin{bmatrix} \sin\varphi & \rho\cos\varphi \\ \cos\varphi & -\rho\sin\varphi \end{bmatrix} = -(-\rho\sin^2\varphi - \rho\cos^2\varphi) = \rho . $$
@eq:chain-det ve @eq:chain-cylindrical gereğince $\det J_{\mathbf{S}} = \det J_{\mathbf{C}}(\mathbf{Q}) \cdot \det J_{\mathbf{Q}} = \rho\sin\varphi \cdot \rho$ bulunur.
:::

::: lean prop:chain-spherical-determinant
:::

$\rho^2\sin\varphi$ çarpanının bir resmi vardır. Kenarları $\Delta\rho$, $\Delta\varphi$ ve $\Delta\theta$ olan küçük bir kutu, kenarları yaklaşık $\Delta\rho$, bir meridyen boyunca $\rho\,\Delta\varphi$ ve bir enlem çemberi boyunca $\rho\sin\varphi\,\Delta\theta$ olan bir küresel kabuk parçasına gider; bu çemberin yarıçapı $\rho\sin\varphi$'dir. Üç kenarın çarpımı $\rho^2\sin\varphi \, \Delta\rho \, \Delta\varphi \, \Delta\theta$ olur.

::: check chk:chain-coordinates
1. $(-1, \sqrt 3)$ noktasının kutupsal koordinatlarını ve $(0, 1, 1)$ noktasının küresel koordinatlarını bulun.
2. $u(x, y) = x$ olsun. $v(r, \theta)$ fonksiyonunu bulun ve @eq:chain-polar-gradient eşitliğini kontrol edin.
:::
