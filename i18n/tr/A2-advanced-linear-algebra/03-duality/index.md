---
title: Dualite
source: content/A2-advanced-linear-algebra/03-duality/index.md
source_hash: "14cd03d4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\varphi(x, y) = x + 2y$ ile verilen düzlemdeki doğrusal fonksiyon bir ölçü aletidir. Bir vektör alır ve bir sayı verir. @fig:dual-opening içindeki resim onu bir paralel doğrular yığını olarak gösteriyor: bunlar $\varphi$ fonksiyonunun $\dots, -1, 0, 1, 2, \dots$ değerlerini aldığı doğrulardır. $\varphi(v)$ değerini okumak için $v$ okunun kestiği doğruları sayın. Bu aletler toplanabilir ve skalerle çarpılabilir, bu yüzden kendi başlarına bir vektör uzayı oluştururlar: dual uzay $V^{*}$.

::: figure fig:dual-opening {fig=a2-dual-opening width=0.8}
$\varphi(x, y) = x + 2y$ fonksiyoneli, $k$ tam sayıları için $\varphi = k$ seviye doğrularıyla gösterilmiştir. $v = (1, 1)$ oku 3 doğrusunda biter, bu yüzden $\varphi(v) = 3$. $u = (2, -1)$ oku, $\varphi$ fonksiyonelinin çekirdeği olan 0 doğrusunun üzerindedir, bu yüzden $\varphi(u) = 0$.
:::

Dualite, vektörler hakkındaki soruları onları ölçen fonksiyonlar hakkındaki sorulara dönüştürür. Bir alt uzay, üzerinde sıfır olan ölçümlerin kümesi olur. Bir $T$ doğrusal dönüşümü, ters yöne giden bir $T'$ dönüşümü olur. A1 içinde satırlar ve sütunlar üzerinde biçimsel bir işlem olarak kullanılan matrisin devriği bir anlam kazanır: o, $T'$ dönüşümünün matrisidir. Bu bakışla satır rankı ile sütun rankının eşitliğinin kısa bir ispatı vardır.

Dualite aynı zamanda pratik bir araçtır. Bir noktada değerlendirme, bir aralık üzerinden integral ve bir matrisin izi birer fonksiyoneldir. Son kısım, Lagrange interpolasyonunun bir dual taban olduğunu ve Simpson kuralı gibi bir kuadratür kuralının bu tabanda yazılmış bir fonksiyonel olduğunu gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- doğrusal fonksiyonellere örnekler vermek ve onlarla satır olarak hesap yapmak;
- $F^n$ içindeki bir tabanın dual tabanını tek bir ters matristen bulmak;
- $V$ uzayından ikinci dualine giden dönüşümü betimlemek, onun neden taban gerektirmediğini ve sonsuz boyutta neden örten olmadığını açıklamak;
- sıfırlayanları hesaplamak ve $\dim W + \dim W^0 = \dim V$ formülünü kullanmak;
- dual dönüşümü tanımlamak, matrisini bulmak ve onunla satır rankının sütun rankına eşit olduğunu ispatlamak;
- Lagrange interpolasyonunu ve kuadratür kurallarını bir dual taban hakkındaki ifadeler olarak görmek.

## Ön koşullar

A1'den [[linear-map|doğrusal dönüşümleri]] ve onların [[matrix-of-map|matrislerini]] (Bölüm 6), [[transpose|devriği]] (Bölüm 3), [[row-space|satır uzayını]] ve satır rankının sütun rankına eşit olduğunu söyleyen teoremi (Bölüm 5) ve [[trace|izi]] (Bölüm 8) bilmeniz gerekir. Bölüm 1'den [[hom-space|doğrusal dönüşümler uzayını]], sonsuz boyutlu uzayların tabanlarını ve @thm:fld-free-on-basis teoremini bilmeniz gerekir. Bölüm 2'den [[quotient-space|bölüm uzaylarını]] ve birinci izomorfizma teoremini bilmeniz gerekir. Son kısım, fonksiyonlar ve kalkülüs ciltlerinden [[interpolating-polynomial>|interpolasyon polinomunu]] ve [[simpson-rule>|Simpson kuralını]] kullanır.
