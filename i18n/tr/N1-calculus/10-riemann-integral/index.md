---
title: Riemann integrali
source: content/N1-calculus/10-riemann-integral/index.md
source_hash: "f93e9fe3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okulda $x^2$ fonksiyonunun 0'dan 1'e integrali $\tfrac13$'tür ve kural bunu tek satırda verir: $x^2$ için bir ters türev $x^3/3$'tür ve $\tfrac13 - 0 = \tfrac13$ olur. Kural, hiç sormadığı bir soruyu yanıtlar: “grafiğin altındaki alan” hangi sayıdır ve böyle bir sayı neden vardır? @fig:ri-area-problem bölgeyi gösteriyor. Kenarları düz değildir, bu yüzden dikdörtgenler ya da üçgenler için hiçbir formül onun alanını vermez.

::: figure fig:ri-area-problem {fig=n1-area-problem width=1}
(a) Pozitif bir $f$ fonksiyonunun grafiği ile $x$ ekseni arasında, $[a, b]$ üzerinde kalan bölge. Alanı $A$, bu bölümün tanımladığı sayıdır. (b) İşaret değiştiren bir fonksiyon için integral, eksenin üstündeki bölgeleri $+$ işaretiyle, altındaki bölgeyi $-$ işaretiyle sayar.
:::

Bu bölüm integrali türev kullanmadan tanımlar. Fikir eskidir: Arşimet, bir parabol parçasının alanını, onu üçgenlerden oluşan şekiller arasına alarak bulmuştur. Biz bölgeyi, dikdörtgenlerden oluşan ve biri içte biri dışta olan iki basamaklı şeklin arasına alırız. İki basamaklı şekil istediğimiz kadar birbirine yaklaştırılabildiğinde, bütün iç alanlarla bütün dış alanlar arasında tek bir sayı bulunur ve bu sayı integraldir. Bu, Darboux'nun tanımıdır ve ispatlar her adımda Bölüm 1'deki $\mathbb{R}$'nin tamlığını kullanır. Monoton fonksiyonların ve sürekli fonksiyonların integrallenebilir olduğunu ispatlarız, integralin kurallarını ispatlarız ve her parça için $f$'nin tek bir değerini kullanan Riemann toplamlarının aynı integrali verdiğini gösteririz. Bölüm, integrali olmayan bir fonksiyonla biter. Bölüm 11 daha sonra integrali Bölüm 7'deki türevle bağlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir bölüntü için bir fonksiyonun alt ve üst toplamlarını hesaplamak ve bunları $x$ ve $x^2$ örneklerindeki gibi tanımdan bir integral bulmak için kullanmak;
- sınırlı bir fonksiyonun integrallenebilir olduğunu, üst ve alt toplamları birbirinden $\varepsilon$'dan az farklı olan bir bölüntü ile Riemann ölçütünü kullanarak ispatlamak;
- $[a, b]$ üzerinde monoton fonksiyonların ve sürekli fonksiyonların integrallenebilir olduğunu ispatlamak;
- integralleri hesaplamak ve tahmin etmek için doğrusallığı, aralıklar üzerinde toplamsallığı, integrallerin sıralanışını ve integraller için ortalama değer teoremini kullanmak;
- toplamların bir limitini Riemann toplamlarıyla bir integral olarak hesaplamak ve Dirichlet fonksiyonunun integralinin olmadığını göstermek.

## Ön koşullar

Bölüm 1'deki supremumu ve infimumu (@def:reals-supremum) yaklaşım özelliğiyle (@prop:reals-sup-approx) birlikte, Arşimet özelliğini (@thm:reals-archimedean) ve rasyonel sayıların yoğunluğunu (@thm:reals-rationals-dense) bilmeniz gerekir. Bölüm 5'ten sürekliliği (@def:continuous-on), Bölüm 6'dan uç değer teoremini (@thm:extreme-value), ara değer teoremini (@thm:intermediate-value) ve Heine-Cantor teoremini (@thm:heine-cantor) bilmeniz gerekir. $\sum$ ile toplamlar ve tümevarımla ispatlar, F1, Bölüm 7'dekilerdir. Bu bölüm türev kullanmaz.
