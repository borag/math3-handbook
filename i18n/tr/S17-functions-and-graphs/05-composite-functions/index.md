---
title: "Bileşke fonksiyonlar: arka arkaya makineler"
source: content/S17-functions-and-graphs/05-composite-functions/index.md
source_hash: "a8988152"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'de fonksiyon bir makinedir: bir sayı girer, bir sayı çıkar. İki makine arka arkaya durabilir. Birinci makine 3 ekler, ikinci makine karesini alır. 2 sayısı birinci makineye girer ve 5 olarak çıkar. Sonra 5 ikinci makineye girer ve 25 olarak çıkar. @fig:fcomp-opening bu diziyi gösteriyor.

::: figure fig:fcomp-opening {fig=s17-fcomp-opening width=1}
Arka arkaya iki makine. $f$ makinesi 3 ekler, $g$ makinesi karesini alır. 2 girdisi önce $f(2) = 5$ olur, sonra $g(5) = 25$ olur. Bütün dizi, $x \mapsto (x + 3)^2$ kuralına sahip tek bir makinedir.
:::

Bütün dizi yine bir makinedir: 2'yi 25'e, $x$'i $(x + 3)^2$'ye götürür. Bu yeni fonksiyon, ikisinin bileşkesidir. Bileşke, eski fonksiyonlardan yeni fonksiyonlar kurmanın en yaygın yoludur. Bölüm 2'nin hareketleri bileşkedir, $\sqrt{x^2 - 4}$ formülü bir bileşkedir ve S15'teki $ax^4 + bx^2 + c = 0$ biçimindeki denklemde yapılan $u = x^2$ yerine koyması da öyledir.

Bu bölümde bileşkeyi tanımlıyor ve onunla hesap yapmayı öğreniyoruz. Makinelerin sırası önemlidir ve dizinin tanım kümesi dikkat ister. Fonksiyonları daha basit makinelere ayırıyoruz ve bunu denklem çözmek için kullanıyoruz. Sonunda tek bir makineyi tekrar tekrar çalıştırıyor ve çıktılarının nereye gittiğini izliyoruz.

::: note {for=teachers}
Kısım 1, $g \circ f$ bileşkesini tanım kümesiyle birlikte tanımlar, formüllerden, tablolardan ve grafiklerden hesaplar ve Bölüm 2'nin hareketlerini bileşke olarak açıklar. Kısım 2, sıranın önemli olduğunu gösterir, birleşme özelliğini ispatlar ve iki doğrusal fonksiyonun tam olarak hangi durumda yer değiştirdiğini bulur. Kısım 3, bileşke fonksiyonların tanım kümelerini ve görüntü kümelerini hesaplar; negatif $x$ için $(\sqrt x)^2 \ne x$ tuzağına zaman ayırmak gerekir. Kısım 4, fonksiyonları daha basit fonksiyonlara ayırır ve denklemleri yerine koyma ile çözer. Kısım 5, yinelemeleri ve sabit noktaları inceler, $ax + b$ fonksiyonunun yinelemeleri için formülü ispatlar ve örümcek ağı şemaları çizer. $g \circ f$ ifadesinde işlemin sağdan sola yapıldığını, yani önce $f$'nin uygulandığını sık sık hatırlatın.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $g \circ f$ bileşkesini formüllerden, tablolardan ve grafiklerden hesaplamak ve tanım kümesini bulmak;
2. $g \circ f$ ile $f \circ g$ fonksiyonlarının genelde neden farklı olduğunu açıklamak ve birleşme özelliğini kullanmak;
3. bir bileşke fonksiyonun görüntü kümesini iç fonksiyonun görüntü kümesinden bulmak;
4. bir fonksiyonu daha basit fonksiyonların bileşkesi olarak yazmak ve denklemleri yerine koyma ile çözmek;
5. yinelemeleri ve sabit noktaları hesaplamak ve doğrusal bir fonksiyon için örümcek ağı şeması çizmek.

## Başlamadan önce

Bölüm 1'den fonksiyonlar, tanım kümeleri ve görüntü kümeleri (@def:dom-function, @def:dom-natural, @prop:dom-quadratic-range) gerekir. Bölüm 2'den birleşik hareket (@thm:tr-combined) gerekir. Bölüm 4'ten mutlak değer (@prop:abs-cases) gerekir. S15'ten bir sayının karesinin kökü (@prop:surd-sqrt-square) ve $ax^4 + bx^2 + c = 0$ biçimindeki denklemler (@def:qf-biquadratic) gerekir.
