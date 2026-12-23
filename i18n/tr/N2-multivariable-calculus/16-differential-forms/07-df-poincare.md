---
title: Poincaré lemması
source: content/N2-multivariable-calculus/16-differential-forms/07-df-poincare.md
source_hash: "43d33c31"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her tam form kapalıdır. Bu kısım karşıtını soruyor. Cevap, Bölüm 12'de kapalı alanlarda olduğu gibi, $U$ kümesinin biçimine bağlıdır.

## Tam olmayan bir kapalı form

$U = \mathbb{R}^2 \setminus \{\mathbf{0}\}$ üzerinde, $d\theta$, @def:angle-field içindeki açı alanının 1-formu olsun:
$$ d\theta = \frac{-y \, dx + x \, dy}{x^2 + y^2} . $$ {#eq:df-angle-form}
Bu ad, her noktanın yakınında formun bir kutupsal $\theta$ açısının diferansiyeli olduğunu söyler. Form kapalıdır: $d(d\theta) = \big( \partial_x \frac{x}{x^2 + y^2} + \partial_y \frac{y}{x^2 + y^2} \big) \, dx \wedge dy = 0$. Ama tam değildir. $c(t) = (\cos 2\pi t, \sin 2\pi t)$ birim çemberi tekil bir 1-küp olarak alalım. O zaman $\int_c d\theta = \int_0^1 2\pi \, dt = 2\pi$ olur. $U$ üzerinde bir $f$ fonksiyonu için $d\theta = df$ olsaydı, @thm:stokes-cube bize $\int_c df = f(c(1)) - f(c(0)) = 0$ verirdi, çünkü $c(1) = c(0)$. Bu, @prop:angle-form-not-exact önermesinin formlar diliyle söylenişidir. @fig:df-closed-not-exact, $d\theta$ formunu, @fig:df-one-form-levels içindeki gibi, üst üste dizilmiş düzey doğruları olarak çiziyor. Düzey doğruları orijinden çıkan ışınlardır ve $U$ üzerindeki tek bir fonksiyonun düzey eğrileri olarak birleşmezler.

::: figure fig:df-closed-not-exact {fig=n2-closed-not-exact width=0.55}
Orijini çıkarılmış düzlemde açı formu $d\theta$, $\theta = 2\pi j / 16$ ışınları olarak çizilmiştir. Her noktanın yakınında ışınlar bir kutupsal açının düzey doğrularıdır. Birim çember 16 ışının hepsini keser ve çemberin çevresinde $\int d\theta = 2\pi$ olur. Diferansiyeli $d\theta$ olan bir $\theta$ fonksiyonu çember boyunca $2\pi$ artardı, yani bir yerde, örneğin kesikli ışın boyunca, sıçrardı.
:::

## Yıldız biçimli kümeler

@def:star-shaped tanımını hatırlayın: $\mathbf{c}$ noktasından $U$'nun her noktasına giden doğru parçası $U$ içinde kalıyorsa $U$, $\mathbf{c}$'ye göre yıldız biçimlidir. $\mathbf{c}$ noktasını orijine taşıyın. $k \ge 1$ olmak üzere $U$ üzerinde bir $k$-form $\omega$ için $(k - 1)$-form $K\omega$ şöyle tanımlanır:
$$ (K\omega)(\mathbf{x})(\mathbf{v}_1, \dots, \mathbf{v}_{k-1}) = \int_0^1 t^{k-1} \, \omega(t\mathbf{x})(\mathbf{x}, \mathbf{v}_1, \dots, \mathbf{v}_{k-1}) \, dt . $$ {#eq:df-cone}
$k = 1$ için $K\omega(\mathbf{x}) = \int_0^1 \omega(t\mathbf{x})(\mathbf{x}) \, dt$, $\omega$ formunun $\mathbf{0}$'dan $\mathbf{x}$'e giden doğru parçası boyunca integralidir; bu, @eq:li-poincare içindeki potansiyeldir. Daha büyük $k$ için bir resim vardır: @fig:df-star-shaped-homotopy içindeki koni yapısı. $s$, $U$ içinde tekil bir $(k - 1)$-küp olsun ve $C(t, \mathbf{u}) = t \, s(\mathbf{u})$, tepesi orijinde olan, $s$ üzerindeki koni, yani tekil bir $k$-küp olsun. $C$'nin türevi $\mathbf{e}_1$'i $s(\mathbf{u})$'ya, diğer taban vektörlerini ise $s$'nin kısmi türevlerinin $t$ katına götürür. @eq:df-pullback-value gereğince bu, $\int_s K\omega = \int_C \omega$ verir. Yani $K\omega$, $k - 1$ boyutlu bir parçayı, o parça üzerindeki koni üzerinde $\omega$'nın integraliyle ölçer.

::: figure fig:df-star-shaped-homotopy {fig=n2-star-shaped-homotopy width=0.6}
Orijine göre yıldız biçimli bir küme, içindeki bir $s$ eğrisi ve $s$ üzerindeki, orijinden $s$'nin noktalarına giden doğru parçalarıyla dolu $C(t, u) = t \, s(u)$ konisi. @eq:df-cone içindeki $K$ operatörü, bir 2-form $\omega$'yı, $s$ boyunca integrali $\omega$'nın koni üzerindeki integrali olan 1-forma dönüştürür.
:::

::: theorem thm:poincare-lemma-forms (Poincaré lemması) {lean="none: the proof needs differentiation under the integral sign for the operator K, and it is long"}
$U \subseteq \mathbb{R}^n$ açık ve $\mathbf{0}$'a göre yıldız biçimli olsun ve $k \ge 1$ olmak üzere $\omega$, $U$ üzerinde bir $k$-form olsun. O zaman
$$ \omega = d(K\omega) + K(d\omega) . $$ {#eq:df-homotopy-formula}
Özel olarak, $U$ üzerindeki her kapalı $k$-form tamdır: $\omega = d(K\omega)$.
:::

Formülü burada ispatlamıyoruz. $k = 1$ için bu, Bölüm 12'deki @thm:poincare-lemma teoremidir ve @exr:df-poincare-one o ispatı formlarla yeniden yazar. Genel $k$ durumu @exr:df-poincare-k alıştırmasıdır. İspat, Bölüm 12'de olduğu gibi @eq:df-cone içinde integral işareti altında türev alır ve tek yeni iş işaretlerin hesabını tutmaktır.

$\mathbb{R}^3$ içinde, @fig:df-forms-table içindeki sözlükle, lemma yıldız biçimli bir açık küme üzerinde üç önerme verir. Rotasyoneli $\mathbf{0}$ olan bir alan bir gradyandır. Diverjansı 0 olan bir alan, bir alanın rotasyonelidir; bu alana vektör potansiyeli denir ve bu, @prop:sg-vector-potential önermesini kutulardan yıldız biçimli kümelere genişletir. Her fonksiyon bir alanın diverjansıdır, çünkü $\mathbb{R}^3$ üzerindeki her 3-form kapalıdır.

## Deliklerin olduğu yerler

Yıldız biçimli olmayan bir kümede kapalı bir form tam olmak zorunda değildir. Açı formu bunu bir noktası çıkarılmış düzlem için gösterir. $\mathbb{R}^3 \setminus \{\mathbf{0}\}$ içinde, $\mathbf{x} / \lVert \mathbf{x} \rVert^3$ ters kare alanının akı formu kapalıdır, çünkü alanın diverjansı 0'dır. Ama birim küreden geçen akısı $4\pi$'dir (@ex:surf-inverse-square) ve @exr:df-sphere-not-exact bunun tam olmadığını gösterir. Bir küme üzerindeki kapalı $k$-formlar, tam $k$-formlar modülünde, o kümenin $k$ boyutlu deliklerini ölçer. G4 Manifoldlar cildi bu fikir üzerine kurulur: eğri uzaylarda formları tanımlar, sınırı olan manifoldlar için Stokes teoremini ispatlar ve küreler ile simitler için bu form uzaylarını hesaplar.

::: check chk:df-poincare
1. $\mathbb{R}^2$ üzerinde $\omega = dx \wedge dy$ olsun. @eq:df-cone ile $K\omega$ değerini hesaplayın ve $d(K\omega) = \omega$ olduğunu kontrol edin.
2. $U$, kapalı yarı doğru $\{(x, 0) : x \le 0\}$ çıkarılmış düzlem olsun. $d\theta$, $U$ üzerinde tam mıdır? $U$ üzerinde $df = d\theta$ olan bir $f$ fonksiyonu verin ya da bir gerekçe gösterin.
:::
