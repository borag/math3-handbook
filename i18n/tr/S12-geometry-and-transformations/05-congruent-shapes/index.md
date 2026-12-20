---
title: "Aynı biçim, aynı büyüklük: eşlik"
source: content/S12-geometry-and-transformations/05-congruent-shapes/index.md
source_hash: "64eb8a3f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir usta, çubuklardan ve cıvatalardan çerçeveler yapıyor. Üç çubuktan oluşan bir çerçeve esnemez: bir köşesinden itseniz de biçimini korur. Dört çubuktan oluşan bir çerçeve ise esner. Bir köşesine hafifçe bastığınızda kare, @fig:cng-opening içindeki gibi aynı dört kenarlı eğik bir biçime dönüşür.

::: figure fig:cng-opening {fig=s12-cng-opening width=0.85}
Her köşesinde bir cıvata olan çubuk çerçeveler. 4, 3 ve 3 uzunluğundaki çubuklardan oluşan üçgen biçimini korur. 3 uzunluğunda dört çubuktan oluşan kare, aynı dört kenarlı eğik bir biçime itilebilir.
:::

Üç çubuk neden biçimi sabitler, dört çubuk neden sabitlemez? Bir üçgenin üç kenarının uzunluğu, bütün açılarını belirler. Bu bir teoremdir ve bu bölüm onu ispatlar. Köprüler, çatılar ve vinçler bu nedenle çelikten üçgenler kullanır.

Bölüm 3'te üçgenleri üç kenardan, iki kenardan ve aralarındaki açıdan, bir kenardan ve iki açıdan çizdiniz. Her seferinde tek bir üçgen çıktı. Bu bölümde, böyle eşit elemanlara sahip iki üçgenin birbirinin kopyası olduğunu ispatlayacaksınız. Sonra bu kuralları, Bölüm 3'teki çizimleri ve S7'de ölçtüğünüz dörtgenlerle ilgili bilgileri ispatlamak için kullanacaksınız.

::: note {for=teachers}
Ötelemeler, yansımalar ve dönmeler bir şekli ötekinin üzerine taşıyorsa iki şekil eştir. Bölüm iki bilgiyi hazır alır: hareketler uzunlukları ve açıları korur (Bölüm 4) ve açıölçer bilgisi (Bölüm 1). Hareketlerle KAK ve AKA kurallarını, Öklid'in I. Kitabının 4. önermesindeki yolla ispatlar. Sonra ikizkenar üçgenin taban açılarını KAK ile, orta dikmenin özelliğini ve KKK kuralını ispatlar. Sık yapılan hatalar şunlardır: $ABC \cong DEF$ ifadesindeki harfleri yanlış sırayla okumak, AAA ya da KKA'yı bir kural olarak kullanmak ve birbirine benziyor diye iki üçgeni eş saymak. Kiselev [@kiselev2006] kuralları aynı sırayla verir, Jacobs [@jacobs2003] işaretli şekillerle birçok alıştırma sunar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki şeklin ne zaman eş olduğunu söylemek ve harflerin sırasından karşılıklı kenarları ve açıları adlandırmak;
- iki üçgenin eş olduğunu KAK, AKA ve KKK kurallarıyla ispatlamak, AAA ve KKA'nın neden kural olmadığını açıklamak;
- ikizkenar üçgenin taban açılarının eşit olduğunu ve bunun karşıtını ispatlamak;
- bir noktanın, ancak ve ancak $A$'ya ve $B$'ye eşit uzaklıktaysa $AB$ doğru parçasının orta dikmesi üzerinde olduğunu ispatlamak ve bunu Bölüm 3'teki çizimleri açıklamak için kullanmak;
- paralelkenarların, dikdörtgenlerin, eşkenar dörtgenlerin ve deltoitlerin kenarları, açıları ve köşegenleri hakkındaki bilgileri ispatlamak.

## Başlamadan önce

Bölüm 4'ten [[rigid-motion|izometrileri]] bilmeniz gerekir: [[translation|ötelemeyi]], [[reflection-in-a-line|yansımayı]] ve [[rotation-about-a-point|dönmeyi]]. Bunların uzunlukları ve açıları koruduğunu da bilmelisiniz (@prop:mov-basic). Bölüm 1'den paralel doğrular üzerindeki [[alternate-angles|iç ters açıları]] ve açıölçer bilgisini bilmeniz gerekir. Bölüm 3'ten [[perpendicular-bisector|orta dikmeyi]], [[midpoint|orta noktayı]] ve [[angle-bisector|açıortayı]] bilmeniz gerekir. S7, Bölüm 3'ten [[isosceles-triangle|ikizkenar üçgeni]], [[parallelogram|paralelkenarı]], [[rectangle|dikdörtgeni]], [[rhombus|eşkenar dörtgeni]] ve [[kite|deltoiti]] bilmeniz gerekir.
