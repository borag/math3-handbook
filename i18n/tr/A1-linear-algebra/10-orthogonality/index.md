---
title: İç çarpım ve ortogonallik
source: content/A1-linear-algebra/10-orthogonality/index.md
source_hash: "c55cfb62"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbf{b}$ noktası, orijinden geçen bir $W$ düzleminin üstünde duruyor. Düzlemin hangi noktası ona en yakındır? $\mathbf{b}$'den düzleme dik açıyla değen bir doğru indirin. Bu doğrunun ayağı $\mathbf{p}$ en yakın noktadır ve $\mathbf{e} = \mathbf{b} - \mathbf{p}$ hatası, düzlemin her vektörüne ortogonaldir. $(1, 1, 0)$ ve $(0, 1, 1)$ vektörlerinin gerdiği @fig:orthogonality-opening düzlemi ve $\mathbf{b} = (2, 2, 3)$ için ayak $\mathbf{p} = (1, 3, 2)$, hata ise $\mathbf{e} = (1, -1, 1)$ olur. Bir dik açı, “hangi nokta en yakın?” sorusunu bir doğrusal denklem sistemine dönüştürür.

::: figure fig:orthogonality-opening {fig=a1-orthogonality-opening width=0.6}
$\mathbf{b} = (2, 2, 3)$ vektörünün, $(1, 1, 0)$ ve $(0, 1, 1)$ vektörlerinin gerdiği $W$ düzlemi üzerindeki izdüşümü. $\mathbf{p} = (1, 3, 2)$ ayağı, $W$'nin $\mathbf{b}$'ye en yakın noktasıdır ve $\mathbf{e} = (1, -1, 1)$ hatası $W$'ye dik açıyla değer.
:::

Bölüm 1, $\mathbb{R}^n$ içinde uzunlukları ve açıları standart iç çarpımla ölçtü. Bu bölüm, standart iç çarpımın uyduğu dört kuralı alır ve onları bir iç çarpımın tanımı yapar. Böylece aynı teoremler fonksiyonlar, polinomlar ve ağırlıklı veriler için de geçerli olur. Ortogonallikle bir uzayı bir alt uzaya ve onun ortogonal tümleyenine ayırırız, alt uzaylara izdüşüm alırız ve en yakın noktayı buluruz. Gram-Schmidt yöntemi her tabanı ortonormal bir tabana çevirir ve matris biçiminde $A = QR$ ayrışımı olur. Sütunları ortonormal olan kare matrisler bütün uzunlukları korur. Bölüm, bilgisayarların $A = QR$ ayrışımını doğruluk kaybetmeden bulma yolu olan Householder yansımalarıyla biter. Bölüm 11 bütün bunları verilere doğru ve eğri uydurmak için kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir vektör uzayındaki bir çarpımın iç çarpım olup olmadığını kontrol etmek, onunla uzunlukları ve açıları hesaplamak, fonksiyonlar için de;
- çözülecek bir sistem olmadan, bir ortonormal tabandaki koordinatları iç çarpımlarla bulmak;
- bir alt uzayın ortogonal tümleyenini bulmak ve bir matrisin sıfır uzayı ile satır uzayının neden ortogonal tümleyen olduğunu açıklamak;
- bir vektörü normal denklemlerle ya da bir ortonormal tabanla bir alt uzaya izdüşürmek ve izdüşümün en yakın nokta olduğunu ispatlamak;
- Gram-Schmidt yöntemini uygulamak ve sonucu $A = QR$ olarak yazmak;
- ortogonal matrisleri tanımak ve uzunlukları korumalarını ve $Q^{-1} = Q^{\mathsf T}$ olmasını kullanmak;
- bir sütunu temizleyen bir Householder yansıması kurmak ve Householder QR'nin neden Gram-Schmidt'ten daha doğru olduğunu açıklamak.

## Ön koşullar

Bölüm 1'den [[dot-product|standart iç çarpım]], [[vector-length|uzunluk]], [[angle|açı]] ve [[orthogonal|ortogonal]] vektörleri, Cauchy-Schwarz eşitsizliğiyle birlikte bilmeniz gerekir. Bölüm 3'ten [[transpose|devrik]] ve [[inverse-matrix|ters]] ile $(A\mathbf{x}) \cdot \mathbf{y} = \mathbf{x} \cdot (A^{\mathsf T}\mathbf{y})$ özdeşliği gerekir. Bölüm 4 ve 5'ten [[subspace|alt uzaylar]], [[direct-sum|direkt toplamlar]], [[basis|tabanlar]] ve [[dimension|boyut]] ile bir matrisin dört alt uzayı, özellikle de [[row-space|satır uzayı]] ve [[null-space|sıfır uzayı]] gerekir. @sec:householder, Bölüm 7'deki [[determinant|determinantı]] ve Bölüm 2'deki yok etme maliyetini kullanır. Bu bölüm, bu cilde eşlik eden ispat cildinden tümevarımla ispatı kullanır.
