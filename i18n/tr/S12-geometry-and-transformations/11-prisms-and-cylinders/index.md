---
title: "Prizmalar ve silindirler"
source: content/S12-geometry-and-transformations/11-prisms-and-cylinders/index.md
source_hash: "d6f6c721"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan'ın her biri 12 eş madenî paradan oluşan iki yığını var. Yığınlardan biri dik duruyor. Öbürünü itiyor, böylece her para altındaki paranın biraz sağında duruyor (@fig:cyl-opening içindeki resme bakın). Şimdi ikinci yığın eğik ve yanal yüzeyi birinci yığının yanal yüzeyinden daha uzun görünüyor.

::: figure fig:cyl-opening {fig=s12-cyl-opening width=0.6}
Yükseklikleri aynı olan, 12 eş madenî paradan oluşan iki yığın. Birinci yığın dik duruyor. İkinci yığında her para, altındaki paranın biraz sağına itilmiş.
:::

Hangi yığında daha çok metal var? Her para aynı olduğu için cevap “hiçbirinde” olmalı. Ama eğik yığın yeni türden bir cisimdir. Hacmini küplerden oluşan bir kutu gibi sayamayız ve yanal yüzeyi daha uzundur. Bu bölümde “hiçbirinde” cevabının neden doğru olduğunu ve bu fikrin başka cisimlerin hacimleri hakkında bize ne söylediğini öğreneceksiniz.

Madenî para yığını bir silindirdir, kare kâğıt yaprakları yığını ise bir prizmadır. İki cisimle de S7'de tanıştınız. S7, Bölüm 10'da bir kutunun hacmini katman katman bulmuştunuz. Burada katmanları yine kullanacaksınız, bu kez her prizma ve her silindir için. Bir prizmanın ve bir silindirin hacminin, eğik olduklarında da “taban alanı çarpı yükseklik” olduğunu öğreneceksiniz. Sonunda bir kutu ya da bir teneke yapmak için ne kadar karton ya da metal gerektiğini bulacaksınız.

::: note {for=teachers}
Bu bölüm, S7'deki “taban çarpı yükseklik” kuralını kutulardan bütün prizmalara ve silindirlere genişletir. Dik prizmalar için kural kesmeyle ispatlanır: bir kutuyu köşegen bir düzlemle kesince iki üçgen prizma elde edilir, her üçgen iki dik üçgene ayrılır ve her çokgen üçgenlere ayrılır. Eğik prizmalar ve silindirler için bölüm, temel bilgi olarak aldığı ve bir kâğıt destesiyle akla yatkın hâle getirdiği Cavalieri ilkesini kullanır. Silindir, tabanının alanı $\pi r^2$ olan bir kutuyla karşılaştırılır, bu yüzden $V = \pi r^2 h$ formülü S7, Bölüm 9'daki dairenin alanını kullanır. Sık görülen dört hataya dikkat edin. Öğrenciler eğik ayrıtı yükseklik, yerdeki yüzü de taban sanar. Yarıçap yerine çapı kullanırlar ya da kare birimleri küp birimlerle karıştırırlar. Jacobs [@jacobs2003] ve Japonya'nın 7. sınıf kitabı [@kodaira1992] aynı cisimleri ele alır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir prizmanın tabanını ve yüksekliğini, yan yatmış olduğunda da adlandırmak ve tabana paralel bir kesiti anlatmak;
- dik bir prizmanın hacminin $V = Bh$ olduğunu, onu üçgen prizmalara keserek ispatlamak;
- Cavalieri ilkesini söylemek ve eğik bir prizmanın hacmini bulmak için kullanmak;
- bir silindirin hacmini $V = \pi r^2 h$ ile küp birim ve litre cinsinden bulmak, eksik bir yarıçapı ya da yüksekliği bulmak;
- bir prizmanın ve bir silindirin yüzey alanını açınımdan bulmak.

## Başlamadan önce

S7, Bölüm 10'dan bir [[cuboid|kutunun]] [[volume|hacmini]] bilmeniz gerekir: uzunluk çarpı genişlik çarpı yükseklik, yani alt yüzün alanı çarpı yükseklik. [[litre|Litre]] cinsinden [[capacity|kapasiteyi]] bilmeniz gerekir: $1\ \text{L} = 1000\ \text{cm}^3$. S7, Bölüm 11'den [[prism|prizmayı]], onun [[net|açınımını]] ve [[surface-area-of-solid|yüzey alanını]] bilmeniz gerekir. S7, Bölüm 8 ve 9'dan bir çemberin [[radius|yarıçapını]] ve [[circumference|çemberin uzunluğu]] $2\pi r$'yi, [[pi-ratio|$\pi$]] sayısını ve dairenin alanı $\pi r^2$'yi bilmeniz gerekir. S11'den $12h = 300$ gibi bir [[equation|denklemi]] çözmeyi bilmeniz gerekir.
