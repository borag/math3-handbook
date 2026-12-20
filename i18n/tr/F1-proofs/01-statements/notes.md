---
title: Notlar
source: content/F1-proofs/01-statements/notes.md
source_hash: "5f4bd6d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Simgelerle yapılan bir hesap olarak mantık, on dokuzuncu yüzyılda başlar. 1847'de Augustus De Morgan biçimsel mantık üzerine bir kitap yayımladı. Bu kitap, bileşik terimlerin değillemesi için bugün onun adını taşıyan kuralları verir [@demorgan1847]. 1854'te George Boole mantığı bir cebir olarak yazdı [@boole1854]. Simgeleri şeylerin sınıflarını gösteriyordu: $xy$ hem $x$'te hem $y$'de olan şeyleri, 1 her şeyi, 0 hiçbir şeyi gösterir. @prop:stmt-laws ile verilen yasalar onun cebirinin yasalarıdır. Programlamada doğru ve yanlış değerleri için kullanılan “Boolean” adı da ondan gelir.

Gottlob Frege 1879'da matematiğin bütün önermelerini yazabilen ilk biçimsel dili verdi [@frege1879]. Bu dilde “değil”, “eğer ... ise” ve “her” için simgeler ve bir ispatın hangi adımları atabileceğini söyleyen kurallar vardır. Gösterimi iki boyutluydu ve basması zordu, bugün kimse onu kullanmıyor. Ama ispatı, her biri bir kuralla kontrol edilen bir formül listesi olarak görme fikri, Lean'in arkasındaki fikirdir.

Yöntem olarak doğruluk tablosu daha sonra geldi. Emil Post 1921'de doğruluk değerleri tabloları kullandı [@post1921]. Her satırda doğru olan formüllerin, belli bir aksiyomlar sisteminin ispatladığı formüllerle tam olarak aynı olduğunu ispatladı. Ludwig Wittgenstein aynı tabloları 1922'de kullandı ve iki uç duruma totoloji ve çelişki adlarını verdi [@wittgenstein1922, 4.46]. Henry Sheffer 1913'te tek bir bağlacın diğerlerinin hepsini kurmaya yettiğini gösterdi [@sheffer1913]. @exr:stmt-nand bunu ispatlamanızı ister.

1938'de Claude Shannon, yüksek lisans tezinden çıkan bir makalede, anahtar devrelerinin mantık formüllerini hesapladığını gösterdi: seri bağlı anahtarlar “ve”yi, paralel bağlı anahtarlar “veya”yı verir [@shannon1938]. @fig:stmt-switches bu fikri gösterir ve her bilgisayar yongasının silisyum üzerinde büyük bir mantık formülü olmasının nedeni budur.

Açılıştaki kart bilmecesi Peter Wason'dan gelir [@wason1968]. 1982'de Richard Griggs ve James Cox, kural içki içme yaşı hakkında olduğunda çoğu kişinin bilmeceyi çözdüğünü buldu. @chk:stmt-tautologies içindeki dördüncü soru bunun gibidir [@griggs1982]. Mantık aynıdır.

## Buradan nereye

Bölüm 2, bu bölümün formüllerinin ifade edemediği “her” ve “vardır” sözcüklerini ekler. Bölüm 3, @sec:equivalence kısmındaki denklikleri ispat yöntemleri olarak kullanır. Karşıt ters, karşıt tersle ispata dönüşür. @prop:stmt-iff-two-implications, bir “ancak ve ancak” önermesinin iki yönde ispatına dönüşür. Üçüncü hâlin imkânsızlığı ilkesi de durumlara ayırarak ispata dönüşür. Kümeler üzerine Bölüm 4, mantık yasalarını birleşim ve kesişim yasaları biçiminde yeniden kullanır ve @fig:stmt-venn-connectives içindeki Venn şemaları ikisinin de resimleridir. Bir mantık dersi, her totolojinin modus ponens ile kısa bir aksiyom listesinden türetilebileceğini ispatlar. Bu, önermeler için tamlık teoremidir ve onu ilk olarak Post ispatlamıştır.

## Başka kitaplar

[@velleman2019, Bölüm 1], aynı bağlaçları ele alır ve İngilizce cümlelerin çevrilmesi üzerine çok sayıda alıştırma içerir. [@hammack2018, Bölüm 2], mantık üzerine kısa ve açık bir bölümü olan ücretsiz bir metindir. [@macbeth2023], ispatları ilk sayfadan itibaren Lean ile öğretir ve bu bölümün ispatlarını @sec:lean kısmındaki tarzda gösterir. Smullyan'ın bilmece kitapları, [@smullyan1978] ile başlayarak, her zaman doğru söyleyen şövalyelerle her zaman yalan söyleyen yalancılar aracılığıyla doğruluk tablolarının kullanımını çalıştırır.
