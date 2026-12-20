---
title: "Uzay eğrileri: burulma ve temel teorem"
source: content/G3-curves-and-surfaces/01-space-curves/index.md
source_hash: "4bc91631"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:scv-opening içindeki eğri, yarıçapı 2 olan bir küre üzerinde yer alır ve kendisini bir kez, $(2, 0, 0)$ noktasında keser. Dört noktanın her birinde Frenet çatısını taşır: teğet $\mathbf{T}$, asal normal $\mathbf{N}$ ve binormal $\mathbf{B}$. Yanındaki grafik, parametrenin iki fonksiyonunu verir. Bunlar, eğrinin ne kadar hızlı büküldüğünü söyleyen eğrilik $\kappa$ ile eğrinin büküldüğü düzlemden ne kadar hızlı ayrıldığını söyleyen burulma $\tau$'dur. Bu bölüm, bu iki fonksiyonun eğri hakkındaki bütün bilgi olduğunu ispatlar. $\kappa > 0$ olan bir eğri, bir dönme ve bir öteleme farkıyla $\kappa$ ve $\tau$ ile belirlenir ve $\kappa > 0$ olan her fonksiyon çifti bir eğriden gelir.

::: figure fig:scv-opening {fig=g3-scv-opening width=1.0}
Yarıçapı 2 olan küre üzerindeki $(1 + \cos t, \sin t, 2\sin(t/2))$ Viviani eğrisi, dört noktadaki Frenet çatısı ve $t$'nin fonksiyonları olarak eğrilik $\kappa$ (sürekli çizgi) ile burulma $\tau$ (kesikli çizgi). Noktalı çizgiler çatıların dört parametresini gösterir.
:::

N2'de bir eğrinin çatısı, eğriliği ve burulması yay uzunluğuyla tanıtıldı ve bunları birbirine bağlayan Frenet denklemleri verildi. Burada bunları her parametre için hesaplıyoruz, bir eğrinin bir noktanın yakınındaki biçimine bakıyoruz ve sonra eğrilerin temel teoremini ispatlıyoruz. İspat, doğrusal diferansiyel denklemlerle ilgili bir teorem gerektirir ve onu da ispatlıyoruz. Son kısımlar teoremi kullanır: küre üzerindeki eğrilerde, helislerde ve ortak normalleri olan eğri çiftlerinde, ayrıca bir eğriyi eğriliğinden ve burulmasından çizen bir programda.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir eğrinin $\mathbf{T}$, $\mathbf{N}$, $\mathbf{B}$, $\kappa$ ve $\tau$ değerlerini herhangi bir regüler parametrede hesaplamak;
- bir eğrinin Taylor açılımını Frenet çatısında yazmak ve üç izdüşümünün biçimlerini okumak;
- $\kappa$'nın rijit hareketler altında değişmez olduğunu ve $\tau$'nun bir yansımada işaret değiştirdiğini ispatlamak;
- doğrusal bir diferansiyel denklem sistemi için varlığı ve tekliği Picard yinelemesiyle ispatlamak;
- eğrilerin temel teoremini ispatlamak ve sabit $\kappa$ ile $\tau$ değerlerinden bir helisi tanımak;
- bir eğrinin bir küre üzerinde olup olmadığını ya da genel helis olup olmadığını test etmek, involütleri ve evolütleri hesaplamak;
- bir eğriyi eğriliğinden ve burulmasından Runge-Kutta yöntemiyle yeniden kurmak ve çatısını ortonormal tutmak.

## Ön koşullar

N2'den [[regular-curve|regüler eğrileri]], [[arc-length|yay uzunluğunu]] ve yay uzunluğuyla [[reparametrization|yeniden parametrizasyonu]] (@thm:arc-length-parametrization), ayrıca bir uzay eğrisinin [[curvature|eğriliğini]], [[frenet-frame|Frenet çatısını]] ve [[torsion|burulmasını]] Frenet denklemleriyle birlikte (@thm:frenet-equations) bilmeniz gerekir. Bunların hepsi Bölüm 3'tedir. A1'den [[cross-product|vektörel çarpımı]] (@prop:cross-rules ve @prop:cross-orthogonal), [[determinant|determinantı]] ve [[orthogonal-matrix|ortogonal matrisleri]] (@prop:orth-matrix-group) bilmeniz gerekir. N1'den [[uniform-convergence|düzgün yakınsaklığı]], Weierstrass M-testini (@thm:weierstrass-m-test) ve tek bir denklem için [[picard-iteration|Picard yinelemesini]] (@thm:picard-lindelof) bilmeniz gerekir.
