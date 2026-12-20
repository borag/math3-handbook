---
title: Tamlık bölgeleri ve kesirler cisimleri
source: content/A4-rings/03-domains-fractions/index.md
source_hash: "f11f9f55"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tam sayılarda $6 = 2 \cdot 3$ olur ve $6$'yı, $\pm 1$ olmayan iki tam sayının çarpımı olarak yazmanın sıra ve işaret farkları dışında tek bir yolu vardır. Şimdi tam sayılara $-5$'in bir karekökünü ekleyin. $a$ ve $b$ tam sayıları için $a + b\sqrt{-5}$ biçimindeki sayıların oluşturduğu $\mathbb{Z}[\sqrt{-5}]$ halkasında ikinci bir çarpım vardır:
$$ 6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}) . $$
$a + b\sqrt{-5}$ sayısını, @fig:idom-opening içindeki gibi düzlemin $(a, b\sqrt 5)$ noktası olarak çizin. $0$'a olan uzaklığın karesi $a^2 + 5b^2$ olur ve bu değer çarpımsaldır: dört çarpan, yarıçapının karesi $4$, $9$, $6$ ve $6$ olan çemberler üzerindedir ve $4 \cdot 9 = 6 \cdot 6 = 36$ olur. Yarıçapının karesi $2$ ya da $3$ olan çemberlerin üzerinde hiçbir nokta yoktur. Bu yüzden dört çarpanın hiçbiri daha fazla çarpanlara ayrılmaz ve $6$'nın iki farklı çarpanlara ayrılışı vardır.

::: figure fig:idom-opening {fig=a4-idom-opening width=0.8}
$a + b\sqrt{-5}$ sayıları $(a, b\sqrt 5)$ noktaları olarak ve $0$ merkezli, yarıçapının karesi $N = 1, 4, 5, 6, 9$ olan çemberler. İşaretli $2$, $3$, $1 + \sqrt{-5}$ ve $1 - \sqrt{-5}$ noktaları sırasıyla $N = 4$, $9$, $6$ ve $6$ çemberleri üzerindedir. Uzaklığın karesi $2$, $3$, $7$ ya da $8$ olan hiçbir nokta yoktur.
:::

$\mathbb{Z}[\sqrt{-5}]$ halkasında, $\mathbb{Z}$'de olduğu gibi sıfır bölen yoktur. Bu türden halkalar tamlık bölgeleridir ve bu bölümün konusudur. Bunlar, sadeleştirmenin işlediği, çarpanlara ayırmanın anlam kazandığı ve bir cismin içinde yer alan halkalardır. Yukarıdaki uzaklığın karesi, kuadratik tam sayılar halkasının normudur ve bu halkalarda çarpanlara ayırmanın başlıca aracıdır.

Bu bölüm önce tamlık bölgelerini tanımlar ve ilk örnekleri verir; bunların arasında $\mathbb{Z}[\sqrt d]$ kuadratik tam sayılar halkaları da vardır. Sonra bir tamlık bölgesinin karakteristiğini inceler. Karakteristik $0$ ya da bir asaldır. Ardından $p$ karakteristiğinde $x \mapsto x^p$ Frobenius dönüşümü ele alınır. İkinci yarıda, rasyonel sayıların tam sayılardan kurulması gibi, bir tamlık bölgesinin kesirler cismi kurulur. Bir evrensel özellik, bu cismi tamlık bölgesini içeren en küçük cisim yapar. Son kısım elemanların yalnızca bir kısmını tersler ve $\mathbb{Z}_{(p)}$ gibi kesirler halkalarını verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir halkanın tamlık bölgesi olup olmadığına karar vermek ve bir tamlık bölgesinde sadeleştirme kullanmak;
- $\mathbb{Z}/n$ halkasının ancak ve ancak $n$ asal ise tamlık bölgesi olduğunu ve sonlu bir tamlık bölgesinin cisim olduğunu ispatlamak;
- $\mathbb{Z}[\sqrt d]$ içinde norm ile hesap yapmak, tersinir elemanlarını bulmak ve $d < 0$ için $\mathbb{Z}[\sqrt d]$ içindeki bir elemanın çarpanlara ayrılışlarını sıralamak;
- bir halkanın karakteristiğini bulmak ve bir tamlık bölgesinin karakteristiğinin $0$ ya da bir asal olduğunu ispatlamak;
- $p$ karakteristiğinde $(a + b)^p = a^p + b^p$ kuralını kullanmak ve sonlu bir cismin Frobenius dönüşümünü kullanmak;
- bir tamlık bölgesinin kesirler cismini kurmak ve $\mathbb{Q}(i)$ ile $F(x)$ içinde hesap yapmak;
- bir tamlık bölgesinden bir cisme giden bire bir bir homomorfizmayı evrensel özellikle genişletmek;
- çarpımsal bir $S$ kümesi için $S^{-1}R$ kesirler halkasını kurmak ve $\mathbb{Z}_{(p)}$ halkasının tersinir elemanlarını ve ideallerini bulmak.

## Ön koşullar

Bölüm 1'den [[commutative-ring|değişmeli halkalar]], [[zero-divisor|sıfır bölenler]] ve [[ring-unit|tersinir elemanlar]], [[subring|alt halkalar]], [[ring-homomorphism|halka homomorfizmaları]] ve [[ideal|idealler]] gerekir. Bölüm 2'den [[quotient-ring|bölüm halkaları]], [[prime-ideal|asal idealler]] ve [[maximal-ideal|maksimal idealler]] ile bir [[adjoined-root|eklenen kök]] yardımıyla kurulan $\mathbb{F}_9$ cismi gerekir. A2, Bölüm 1'den bir cismin [[characteristic|karakteristiği]] ve [[prime-field|asal cismi]] gerekir. İspatlar üzerine olan eş ciltten [[equivalence-relation|denklik bağıntıları]] ve [[equivalence-class|denklik sınıfları]] (Bölüm 6), [[binomial-coefficient|binom katsayıları]] (Bölüm 7), [[fermat-little-theorem|Fermat'nın küçük teoremi]] (Bölüm 9) ve tam sayı ikililerinin sınıfları olarak rasyonel sayılar (Bölüm 11) gerekir.
