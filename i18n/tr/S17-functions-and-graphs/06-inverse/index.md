---
title: "Ters fonksiyonlar: geriye doğru çalışan bir makine"
source: content/S17-functions-and-graphs/06-inverse/index.md
source_hash: "cb3bb81b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir depoda 200 litre su var ve bir pompa her dakika 15 litre su ekliyor. $t$ dakika sonra depoda $V = 200 + 15t$ litre su olur. Bu bir makinedir: bir zaman girer, bir hacim çıkar. Çoğu zaman öbür yönü de isteriz. Depoda 500 litre su ne zaman olur? $200 + 15t = 500$ denklemini çözeriz ve $t = 20$ buluruz. Genel olarak $t = \frac{V - 200}{15}$ olur. Bu, aynı makinenin geriye doğru çalıştırılmış hâlidir: bir hacim girer, bir zaman çıkar. @fig:finv-opening makineyi ve onun geriye doğru çalışan makinesini gösteriyor.

::: figure fig:finv-opening {fig=s17-finv-opening width=1}
$f$ makinesi dakika cinsinden bir $t$ zamanını litre cinsinden $200 + 15t$ hacmine götürür. Geriye doğru çalışan $f^{-1}$ makinesi bir $V$ hacmini $\frac{V - 200}{15}$ zamanına götürür. 20 zamanı 500'e gider, 500 de geri 20'ye gider.
:::

Her makine geriye doğru çalışamaz. “Girdinin karesini al” makinesi hem 3'ü hem $-3$'ü 9'a götürür. 9 çıktısına bakarak hangi girdinin girdiğini söyleyemeyiz. Bu bölümde hangi fonksiyonların geriye doğru çalışan bir makinesi olduğunu, yani ters fonksiyonu olduğunu tam olarak buluruz. Ters fonksiyonun formülünü buluruz ve grafiğinin, özgün grafiğin $y = x$ doğrusuna göre ayna görüntüsü olduğunu görürüz. Bir fonksiyonun tersi yoksa çoğu zaman tanım kümesini, geriye kalan parçanın tersi olacak biçimde kesebiliriz. Karekök, kareden bu yolla doğar.

::: note {for=teachers}
Kısım 1 bire bir fonksiyonları tanımlar, yatay doğru testini ispatlar ve artan ile azalan fonksiyonların bire bir olduğunu gösterir. Kısım 2 tersi tanım kümesi ve görüntü kümesiyle birlikte tanımlar, iki sadeleştirme kuralını ispatlar ve $y = f(x)$ denklemini $x$ için çözerek formüller bulur. Kısım 3 $f$ ile $f^{-1}$ grafiklerinin $y = x$ doğrusuna göre birbirinin ayna görüntüsü olduğunu ispatlar; iki grafiğin nerede kesiştiğine dair yanılgı bir sınıf tartışmasına değer. Kısım 4 ikinci dereceden fonksiyonları tepe noktasının bir yanına kısıtlar; bu, karekökü ve benzerlerini verir. Kısım 5 bir tersin tersi ile bir bileşkenin tersi için kuralları ispatlar ve kendi tersi olan fonksiyonları inceler. $f^{-1}$ gösterimi hiçbir zaman $\frac1f$ anlamına gelmez; bunu sık sık tekrarlayın.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir fonksiyonun bire bir olup olmadığına cebirle ve yatay doğru testiyle karar vermek;
2. bir fonksiyonun tersini tanım kümesi ve görüntü kümesiyle birlikte bulmak ve bileşkeyle kontrol etmek;
3. $f$ fonksiyonunun grafiğinden $f^{-1}$ fonksiyonunun grafiğini $y = x$ doğrusuna göre yansıtarak çizmek;
4. ikinci dereceden bir fonksiyon gibi bire bir olmayan bir fonksiyonu kısıtlamak ve kısıtlamanın tersini bulmak;
5. $(f^{-1})^{-1} = f$ ve $(g \circ f)^{-1} = f^{-1} \circ g^{-1}$ kurallarını kullanmak.

## Başlamadan önce

Bölüm 1'den tanım kümelerini ve görüntü kümelerini (@def:dom-function, @def:dom-range) ve düşey doğru testini (@thm:dom-vertical-line) bilmeniz gerekir. Bölüm 5'ten bileşkeyi ve birim fonksiyonu (@def:fcomp-composition, @thm:fcomp-assoc) bilmeniz gerekir. S15'ten ikinci dereceden bir fonksiyonun tepe noktası biçimini (@def:par-vertex-form) ve bir karenin kökünü (@prop:surd-sqrt-square) bilmeniz gerekir. S14'ün Bölüm 5'inden eğimleri $m_1$ ve $m_2$ olan iki doğrunun $m_1 m_2 = -1$ olduğunda dik olduğunu bilmeniz gerekir.
