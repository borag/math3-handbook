---
title: Notlar
source: content/S15-polynomials-and-quadratic-equations/02-square-roots/notes.md
source_hash: "e8836950"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Karekökler, Pisagor bağıntısı kadar eskidir. Bir karenin köşegenini bulmak için $\sqrt{2}$ gerekir. Eski Babil dönemine ait YBC 7289 numaralı kil tablet, bu sayıyı 60 tabanında $1;24,51,10$ olarak verir. Bu, ondalık gösterimle $1.4142129\ldots$ eder ve $\sqrt{2} = 1.4142135\ldots$ değeriyle beş ondalık basamağa kadar uyuşur [@oconnor2000py]. Pisagor okulunun Yunanlıları, sayı anlayışlarını sarsan bir keşif yaptı: bir karenin köşegeni ile kenarının ortak bir ölçüsü yoktur. Bizim dilimizle, $\sqrt{2}$ bir kesir değildir [@heath1921v1].

Platon, Theaetetus adlı diyaloğunda öğretmeni Kyrene'li Theodoros'un aynı şeyi $\sqrt{3}, \sqrt{5}, \ldots, \sqrt{17}$ için, her kökü tek tek ele alarak ispatladığını ve 17'de durduğunu anlatır [@heath1921v1]. Bunu nasıl yaptığını kimse bilmez. Bir tahmine göre @fig:surd-spiral içindeki sarmal gibi bir şekil kullandı. Bu sarmal $\sqrt{17}$ civarında durur, çünkü bir sonraki üçgen ilk üçgenin üzerine biner. Öğrencisi Theaetetus daha sonra @exr:surd-whole-or-surd ile verilen genel kuralı ispatladı: bir doğal sayının kökü ya bir doğal sayıdır ya da 1 ile ortak ölçüsü yoktur. Öklid, ortak ölçüsü olmayan uzunluklara ilişkin bu kuramı Elemanlar adlı yapıtının en uzun kitabı olan X. kitabına koydu [@oconnor1999c].

“Surd” sözcüğünün tuhaf bir tarihi vardır. Harezmî rasyonel sayılara “işitilir”, irrasyonel sayılara “işitilmez” demiştir. Dokuzuncu yüzyılın Arapça çevirmenleri irrasyonel için kullanılan Yunanca sözcüğü “sağır” anlamına gelen bir Arapça sözcükle karşıladı. “Sağır” ya da “dilsiz” anlamındaki Latince surdus da buradan geldi. Yaklaşık 1150'de Cremonalı Gherardo, bu terimi kullandığı bilinen ilk Avrupalı yazardır [@miller2026s]. Yani İngilizcedeki “surd” (kareköklü ifade), “sağır” bir sayıdır.

$\sqrt{\phantom{a}}$ işareti basılı olarak ilk kez 1525'te Christoff Rudolff'un Almanca bir cebir kitabında göründü. Bu işaret, Latince kök anlamına gelen radix sözcüğünün küçük r harfinden gelmiş olabilir. René Descartes 1637'de kök içindeki ifadenin üzerine çizgiyi ekledi. Böylece $\sqrt{a + b}$ yazılışı, kökün nereye kadar uzandığını gösterir [@cajori1928]. Çizgiden önce yazarlar aynı amaç için nokta ya da parantez kullanıyordu.

## Buradan nereye

Bölüm 6'da $x^2 = c$ denklemi $\left(x - \sqrt{c}\right)\left(x + \sqrt{c}\right) = 0$ çarpımına dönüşür. Bölüm 7'de her ikinci dereceden denklem, @ex:surd-shifted örneğindeki $(x - h)^2 = k$ biçimine getirilir. Bölüm 8'de bu, kalbinde bir $\pm\sqrt{\phantom{a}}$ bulunan kök formülünü verir. Bu kökün var olup olmadığı ve kareköklü ifade olup olmadığı, kaç çözüm bulunduğunu ve çözümlerin nasıl göründüğünü belirler.

$p - q\sqrt{r}$ eşleniği S23'te yeniden karşımıza çıkar. Orada $a + bi$ karmaşık sayısının $a - bi$ eşleniği aynı rolü oynar: çarpımları olan $a^2 + b^2$ bir gerçek sayıdır. S18'de karekök, üssü $\frac{1}{2}$ olan kuvvet olur, böylece bu bölümün kuralları üs kuralları hâline gelir. Sayılar kuramına ilişkin sonraki kitaplarda $p + q\sqrt{r}$ sayıları kendi asal sayıları ve kendi çarpanlarına ayırma kuralları olan ayrı bir sayı sistemi oluşturur.

## Başka kitaplar

Gelfand ve Shen [@gelfand1993], köklere ilişkin kısa bir kısımda @ex:surd-compare-conjugate gibi eşlenikle ilgili problemlere yer verir. Rusczyk [@rusczyk2007] köklü ifadelere uzun bir bölüm ayırır ve bu bölümde yarışmalardan birçok problem vardır. Bunların arasında $\sqrt{3 + 2\sqrt{2}}$ gibi iç içe kökler de vardır (bkz. @exr:surd-nested). Jacobs [@jacobs1979], karekökleri geometriden birçok örnekle ele alır. Japonya'nın 9. sınıf kitabı [@kodaira1992b], karekökler için burada izlenen sırayla tam bir bölüm içerir: anlam, çarpımlar ve bölümler, en sade biçim, paydayı rasyonel yapma.
