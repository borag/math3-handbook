---
title: "Birinci temel form: uzunluklar, açılar ve alan"
source: content/G3-curves-and-surfaces/04-first-fundamental-form/index.md
source_hash: "667a4d2b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yüzeyin üzerindeki bir karınca, yüzeyden ayrılmadan eğrilerin uzunluklarını, eğrilerin kesiştiği açıları ve bölgelerin alanlarını ölçebilir. Bütün bu ölçümler tek bir nesneden gelir: $\mathbb{R}^3$ uzayının iç çarpımının her teğet düzleme kısıtlanmasından. Bir haritada bu nesne, elemanları $E$, $F$, $G$ olan, fonksiyonlardan oluşan simetrik bir $2 \times 2$ matristir ve birinci temel form adını alır. @fig:ffm-opening küre üzerindeki meridyen ve paralel ağını ve bunun, açıları koruyan ama uzunlukları korumayan Mercator haritasındaki görüntüsünü gösteriyor.

::: figure fig:ffm-opening {fig=g3-ffm-opening width=1.0}
Solda: küre üzerinde $15^\circ$ arayla çizilmiş meridyenler ve paraleller ile sabit pusula yönlü bir yol olan bir loksodrom. Sağda: bunların Mercator haritasındaki görüntüleri. Burada loksodrom bir doğrudur ve ağın gözleri kutuplara doğru büyür.
:::

Bu bölümde düzlemin, silindirin, kürenin, dönel yüzeylerin, katenoidin ve helikoidin birinci temel formunu hesaplıyoruz. Onunla uzunlukları ve açıları ölçer, denizcilerin loksodromlarını izler ve haritaya bağlı olmayan alanları hesaplarız. Birinci temel formu koruyan dönüşümler izometrilerdir. Düzlem silindirin üzerine sarılır ve katenoit, birinci temel formu aynı olan bir yüzeyler ailesi boyunca bükülerek helikoide dönüşür. Açıları koruyan dönüşümler konformdur, alanları koruyan dönüşümler ise alan koruyandır. Stereografik izdüşüm ve Mercator haritası konformdur, Arşimet'in bir silindire yaptığı izdüşüm ise alanı korur. İki özelliği birden taşıyan bir dönüşüm uzunlukları korur. Bu yüzden Dünya'nın her haritası bir şeyden vazgeçer. Diferansiyelin, Tissot elipsleri olarak çizilen tekil değerleri, neyden vazgeçildiğini ölçer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir haritada birinci temel formun $E$, $F$, $G$ katsayılarını hesaplamak ve bunlarla eğrilerin uzunluklarını, eğriler arasındaki açıları ve bölgelerin alanlarını bulmak;
- bir bölgenin alanının haritaya bağlı olmadığını ispatlamak;
- haritalarda yerel izometriler için ölçütü ifade etmek ve kullanmak, düzlem ile silindirin, katenoit ile helikoidin yerel izometrik olduğunu göstermek;
- stereografik izdüşümün ve Mercator izdüşümünün konform olduğunu, Arşimet'in izdüşümünün alanı koruduğunu ve her iki özelliği taşıyan bir dönüşümün yerel izometri olduğunu ispatlamak;
- haritalarda bir dönüşümün diferansiyelinin tekil değerlerini bulmak ve bunlardan dönüşümün açıları, alanları ya da uzunlukları koruyup korumadığını okumak;
- katsayıları, uzunlukları ve alanları bilgisayarla hesaplamak ve orta nokta kuralını bir ağ ile karşılaştırmak.

## Ön koşullar

Bölüm 3'teki regüler yüzeylere ve haritalarına, teğet düzleme (@def:rsf-tangent-plane), diferansiyele ve yüzeylerde ters fonksiyon teoremine (@thm:rsf-inverse-function) ihtiyacınız var. N2'den bir eğrinin [[arc-length|yay uzunluğu]], [[jacobian-matrix|Jacobi matrisi]], değişken değiştirme teoremi (@thm:change-of-variables) ve bir yamanın [[surface-area|yüzey alanı]] (@def:surface-area) gerekiyor. A1'den [[inner-product|iç çarpım]], [[orthogonal-matrix|ortogonal matrisler]], [[positive-definite|pozitif tanımlı]] matrisler ve birim çemberin görüntüsüyle birlikte bir matrisin [[singular-value|tekil değerleri]] (@prop:ellipse) gerekir.
