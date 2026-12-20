---
title: Notlar
source: content/N2-multivariable-calculus/04-total-derivative/notes.md
source_hash: "97c3b0da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Kısmi türevler on sekizinci yüzyılda, Euler, Clairaut ve d'Alembert'in mekanik üzerine ve titreşen tellerin denklemleri üzerine çalışmalarında kullanılmaya başladı. Uzun süre bunlar için ayrı bir sembol yoktu. $\partial f / \partial x$ örneğindeki gibi kısmi türev için yuvarlak $\partial$ işareti, Jacobi'nin $n$ değişkenli $n$ fonksiyonun kısmi türevlerinin determinantları üzerine 1841 tarihli makalesinde onu kullanmasından sonra standart oldu [@jacobi1841]. Bu determinantlara bugün Jacobi determinantı denir ve @def:jacobian-matrix tanımındaki matrisler onun adını taşır.

On dokuzuncu yüzyılda çok değişkenli türevlenebilirliğin tanımı henüz yerleşmemişti ve birçok kitap diferansiyeli kısmi türevlerden kuruyordu. Fréchet, 1912 tarihli bir makalede $\sqrt{|xy|}$ fonksiyonunu kullanarak bunun yeterli olmadığını gösterdi [@frechet1912]. Bu fonksiyon süreklidir ve orijindeki iki kısmi türevi 0'dır ama orada tam türevi yoktur. @def:total-derivative ile verilen tanım, yani bir doğrusal dönüşüm ve $\lVert \mathbf{h} \rVert$ ile karşılaştırıldığında küçük kalan bir kalan terim içeren tanım, Stolz'un [@stolz1893] ve Pierpont'un [@pierpont1905] ders kitaplarında vardır. Fréchet onu 1911 tarihli iki notta yeniden buldu ve önce bunun yeni olduğunu düşündü [@frechet1911]. 1912 tarihli makalesinde, bütün üstünlüklerini ilk olarak W. H. Young'ın 1910 tarihli kitabında ve bazı makalelerinde gösterdiğini yazdı [@young1910]. Fréchet sonra tanımı fonksiyon uzayları üzerindeki fonksiyonlara genişletti ve tam türevin sık sık Fréchet türevi diye anılmasının nedeni budur.

## Buradan nereye

Bölüm 5, tam türev için zincir kuralını, $D(\mathbf{g} \circ \mathbf{f})(\mathbf{a}) = D\mathbf{g}(\mathbf{f}(\mathbf{a})) \circ D\mathbf{f}(\mathbf{a})$ eşitliğini ve ortalama değer eşitsizliğini ispatlar. Bölüm 6, kısmi türevlerin türevlerini alır ve ikinci türevler çok değişkenli Taylor teoremini verir. Bölüm 7, fonksiyonların maksimumlarını ve minimumlarını bulmak için gradyanı kullanır. Bölüm 9'da Lagrange çarpanları, bir fonksiyonun gradyanını bir kısıtın gradyanıyla karşılaştırır. Bölüm 8, türevin tersinir bir doğrusal dönüşüm olduğu ters fonksiyon teoremini ve kapalı fonksiyon teoremini ispatlar. Bölüm 11, @fig:tot-jacobian-grid içindeki alanın da sezdirdiği gibi, integrallerde değişken değişimini Jacobi determinantıyla yapar.

## Başka kitaplar

[@spivak1965, Bölüm 2], türevi bir doğrusal dönüşüm olarak tanımlar, onun tekliğini ve @thm:c1-implies-differentiable teoremini ispatlar ve daha çok örnek verir. [@rudin1976, Bölüm 9], aynı konuyu normlu uzaylar arasındaki dönüşümler için işler. Mathlib'de tam türev `fderiv` ile, ilgili önerme `HasFDerivAt` ile, yönlü türev `lineDeriv` ile, gradyan `gradient` ile gösterilir ve $C^1$ sınıfından bir dönüşüm `ContDiff ℝ 1` koşulunu sağlar [@mathlib2026].
