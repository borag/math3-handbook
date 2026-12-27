---
title: "Koniler ve küreler"
source: content/S12-geometry-and-transformations/12-cones-and-spheres/index.md
source_hash: "b994ada9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir panayırda Minh, meyve suyunu iki çeşit kâğıt bardakla satıyor. Biri düz tabanlı yuvarlak bir bardak. Öbürü, bir tutucu içinde ucunun üzerinde duran bir koni. @fig:cone-opening içindeki gibi, iki bardağın da üst genişliği 6 cm, yüksekliği 9 cm'dir.

::: figure fig:cone-opening {fig=s12-cone-opening width=0.6}
Genişlikleri aynı (6 cm) ve yükseklikleri aynı (9 cm) olan iki kâğıt bardak. Koni ucunun üzerinde durur. Yuvarlak bardağın tabanı düzdür.
:::

Minh bir yuvarlak bardağın meyve suyunu koni bardaklara boşaltıyor. Kaç koni dolduruyor? Koni yandan bakınca bardak kadar büyük görünür, bu yüzden bazıları “bir” diye tahmin eder. Başkaları, koni altta dar olduğu için “iki” der. Bu bölümde tam cevabı bulacaksınız ve bunun neden bir doğal sayı olduğunu göreceksiniz.

Bölüm 11'de bir prizmanın ve bir silindirin hacmini bulmuştunuz: taban alanı çarpı yükseklik. Piramidin ve koninin de bir tabanı vardır ama bir uca doğru daralırlar. Kürenin ise hiç tabanı yoktur. Bu bölümde bu üç geometrik cismin hacmini Cavalieri ilkesiyle bulacaksınız. Sonra bir koninin yanal alanını ve bir kürenin yüzey alanını bulacaksınız. Yol boyunca Arşimet'in iki eski buluşuyla karşılaşacaksınız. Arşimet bunlardan birinden öyle gurur duymuştu ki onun mezarında yer almasını istemişti.

::: note {for=teachers}
Bu bölüm, Bölüm 11'i prizmalardan ve silindirlerden piramitlere, konilere ve kürelere genişletir. Piramit için $V = \frac{1}{3}Bh$ kuralı, kumla ve bir küp oluşturan üç piramitle akla yatkın hâle getirilir. Sonra Öklid'deki gibi ispatlanır: üçgen bir prizma, hacimleri eşit üç piramide bölünür ve Cavalieri ilkesi sonucu bütün piramitlere ve koniye taşır. Tabana paralel bir kesitin tabanın küçültülmüş bir kopyası olduğu, S9'daki ölçek çarpanıyla açıklanır; tam bir ispat Bölüm 6'daki benzer şekilleri kullanır. Kürenin hacmi Arşimet'in fikrini izler: bir yarım kürenin ve içinden bir koni çıkarılmış bir silindirin kesitlerinin alanları eşittir. Bu adım, Bölüm 9'daki Pisagor bağıntısını (@thm:pyth-theorem) kullanır. Kürenin $4\pi r^2$ alanı, hacminden ince piramitlerle bulunur; bu akla yatkın bir akıl yürütmedir, ispat değildir. Sık görülen üç hataya dikkat edin. Öğrenciler $\frac{1}{3}$ çarpanını unutur, koninin yüksekliğini ana doğrusuyla karıştırır ve küpünü almaları gereken yerde kürenin yarıçapının karesini alır. Jacobs [@jacobs2003] ve Japonya'nın 7. sınıf kitabı [@kodaira1992] aynı geometrik cisimleri işler.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir piramidin ve bir koninin tabanını, tepesini ve yüksekliğini adlandırmak;
- bir piramidin hacminin neden $V = \frac{1}{3}Bh$ olduğunu açıklamak ve bu kuralı kullanmak;
- bir koninin $V = \frac{1}{3}\pi r^2 h$ hacmini ve eksik bir yüksekliği ya da yarıçapı bulmak;
- bir koninin ana doğrusunu bulmak, açınımını çizmek ve yüzey alanını bulmak;
- Arşimet'in bir kürenin $V = \frac{4}{3}\pi r^3$ hacmini nasıl bulduğunu açıklamak, kürelerin ve yarım kürelerin hacmini bulmak;
- bir kürenin $4\pi r^2$ yüzey alanını bulmak ve bir kürenin yarıçapını hacminden küpkök alarak bulmak.

## Başlamadan önce

Bölüm 11'den bir geometrik cismin [[cross-section|kesitlerini]], [[volume-of-prism|prizmanın hacmini]], [[cavalieri-principle|Cavalieri ilkesini]] ve [[volume-of-cylinder|silindirin hacmi]] olan $\pi r^2 h$ formülünü bilmeniz gerekir. S1 ve S7'den [[pyramid]], [[cone]] ve [[sphere]] cisimlerini, bir cismin [[net|açınımını]] ve [[surface-area-of-solid|yüzey alanını]] bilmeniz gerekir. S7, Bölüm 8 ve 9'dan [[circumference|çemberin uzunluğu]] olan $2\pi r$'yi, bir dairenin $\pi r^2$ alanını ve bir [[sector|daire diliminin]] alanını bilmeniz gerekir. S9'dan [[scale-factor|ölçek çarpanını]] bilmeniz gerekir: ölçek çarpanı $k$ olan bir kopyanın alanı $k \times k$ katıdır. Bölüm 7'den [[square-root|karekökü]] ve [[cube-root|küpkökü]] bilmeniz gerekir. Ayrıca Pisagor bağıntısını bilmeniz gerekir: dik kenarları $a$ ve $b$, uzun kenarı $c$ olan bir dik üçgen için $a^2 + b^2 = c^2$. Bölüm 9 bunu ispatlar (@thm:pyth-theorem).
