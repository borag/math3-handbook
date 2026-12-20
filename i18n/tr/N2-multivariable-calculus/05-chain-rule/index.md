---
title: Zincir kuralı
source: content/N2-multivariable-calculus/05-chain-rule/index.md
source_hash: "3ff0f1c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yürüyüşçü bir yamaçtaki patikada yürüyor. Zeminin yüksekliği konumun bir $f(x, y)$ fonksiyonu, konum da zamanın bir $\boldsymbol{\gamma}(t)$ fonksiyonudur. Yürüyüşçü ne kadar hızlı tırmanıyor? Tek değişkenli durumda N1'deki zincir kuralı bu tür soruları iki türevin çarpımıyla yanıtlar. Çok değişkenli durumda türevler doğrusal dönüşümlerdir ve çarpım bir bileşkeye dönüşür. @fig:chain-curve içindeki resim bir yol için yanıtı gösteriyor: tırmanma hızı, yüksekliğin gradyanı ile yürüyüşçünün hız vektörünün iç çarpımıdır.

::: figure fig:chain-curve {fig=n2-chain-curve width=0.95}
Bir eğri boyunca bir fonksiyon. (a) $x^2 + 2y^2 = c$ düzey eğrileri (elipsler), $\boldsymbol{\gamma}(t) = (\cos t, \sin t)$ birim çemberi ve $\boldsymbol{\gamma}(\pi/4)$ noktasında $\nabla f$ gradyanı ile $\boldsymbol{\gamma}'$ hız vektörü. Çember orada düzey eğrilerini dışa doğru keser, bu yüzden $f$ artar. (b) $\varphi(t) = f(\boldsymbol{\gamma}(t)) = 1 + \sin^2 t$ fonksiyonunun grafiği ve $t = \pi/4$ noktasındaki eğimi $\nabla f \cdot \boldsymbol{\gamma}' = 1$ olan teğeti.
:::

Bu bölüm tam türevler için zincir kuralını ispatlar. Kuralı üç biçimde yazar: doğrusal dönüşümlerin bir bileşkesi olarak, Jacobi matrislerinin bir çarpımı olarak ve aradaki değişkenler üzerinden toplamlar içeren klasik biçimde. Bu kuralla eğriler boyunca türevleri hesaplar ve gradyanın düzey kümelerine ortogonal olduğunu ispatlarız. N1'deki ortalama değer teoremi gerçek değerli fonksiyonlar için geçerliliğini korur, ama $\mathbb{R}^m$ içine giden dönüşümlerde yalnızca bir eşitsizlik kalır ve sonraki bölümlerin kullandığı araç bu eşitsizliktir. Homojen fonksiyonlar için Euler özdeşliği ilk uygulamadır. Bölüm, kutupsal, silindirik ve küresel koordinatlar ve bunların Jacobi matrisleriyle sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir bileşkenin türevini doğrusal dönüşümlerin bileşkesi olarak ve Jacobi matrislerinin çarpımı olarak hesaplamak;
- zincir kuralının klasik biçimini bir değişkenler ağacıyla kullanmak ve bir fonksiyonun bir eğri boyunca türevini almak;
- bir dönüşümün değişimini ortalama değer eşitsizliğiyle sınırlamak ve bu sınırın ne zaman geçersiz olduğunu bilmek;
- bir fonksiyonun homojen olup olmadığını Euler özdeşliğiyle test etmek;
- Kartezyen, kutupsal, silindirik ve küresel koordinatlar arasında geçiş yapmak ve kısmi türevleri dönüştürmek.

## Ön koşullar

Bölüm 4'ten tam türevi ve Jacobi matrisini (@def:total-derivative, @def:jacobian-matrix, @thm:jacobian-represents-derivative), gradyanı (@def:gradient) ve sürekli kısmi türevlerin bir türev verdiği bilgisini (@thm:c1-implies-differentiable) bilmeniz gerekir. Bölüm 1'den operatör normunu (@def:operator-norm) ve @eq:rn-operator-inequality eşitsizliğini, Bölüm 2'den dışbükey ve yol bağlantılı kümeleri (@def:path-connected) bilmeniz gerekir. A1'den matris çarpımını ve bileşkeyle bağlantısını (@def:matrix-product, @thm:composition-matrix) ve bir çarpımın determinantını (@thm:det-product) bilmeniz gerekir. N1'den zincir kuralını ve ortalama değer teoremini (@thm:chain-rule, @thm:mean-value, @prop:zero-derivative-constant) bilmeniz gerekir.
