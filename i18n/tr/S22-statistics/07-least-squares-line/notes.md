---
title: "Notlar"
source: content/S22-statistics/07-least-squares-line/notes.md
source_hash: "2058c07d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

En küçük kareler yöntemi astronomiden doğdu. Astronomların bir kuyruklu yıldız ya da bir gezegen için bilinmeyenlerden daha fazla gözlemi vardı ve gözlemler tam olarak birbirini tutmuyordu. 1805 yılında Adrien-Marie Legendre, kuyruklu yıldızların yörüngeleri üzerine bir kitaba bir ek ekledi [@legendre1805]. Bu ekte bilinmeyenleri, hataların karelerinin toplamı en küçük olacak biçimde seçmeyi önerdi ve yönteme adını verdi. Yöntemi, Paris'ten geçen meridyenin ölçümünden elde edilen verilere uyguladı.

1809 yılında Carl Friedrich Gauss yöntemi gezegenlerin hareketi üzerine yazdığı kitapta yayımladı [@gauss1809]. Yöntemi 1795'ten beri kullandığını yazdı. Legendre öfkelendi ve iki adam yıllarca önceliği tartıştı. Stigler, Gauss'un mektuplarını ve defterlerini inceledi. Gauss'un yöntemi 1805'ten önce kullandığına inanmak için nedenler buldu. Ama Gauss yöntemi yayımlamamıştı ve ilk yayım Legendre'ındı [@stigler1981]. Gauss ayrıca yöntemi Bölüm 4'teki normal eğriyle ilişkilendirdi ve bu bağlantı en küçük kareler yöntemine istatistikte yerini kazandırdı.

Regresyon sözcüğü Francis Galton'dan gelir. 1886 yılında yetişkin çocukların boylarını anne babalarının ortalama boylarıyla karşılaştırdı [@galton1886]. Uzun anne babaların çocuklarının da uzun olduğunu, ama çocukların ortalamada anne babalarından daha az uzun olduğunu gördü. Buna “regression towards mediocrity” (vasatlığa doğru gerileme) adını verdi ve grupların ortalamalarının doğrusunu çizdi. Stigler, bu doğrunun Edgeworth, Pearson ve Yule'un çalışmalarıyla nasıl Legendre ve Gauss'un en küçük kareler doğrusu olduğunu anlatır [@stigler1986]. Regresyon doğrusu adı kaldı, oysa doğrunun geriye gitmekle bir ilgisi yoktur.

1973 yılında Frank Anscombe, aynı doğrunun farklı biçimlerdeki verilere uyabileceğini göstermek için dört veri kümesini kullandı [@anscombe1973]. Artıkların grafiğini çizme önerisi bugün standarttır.

## Buradan nereye

A1'de en küçük kareler doğrusu bir izdüşümdür: $y$ değerlerinin vektörü, birler vektörü ile $x$ değerlerinin vektörünün gerdiği düzleme izdüşürülür. O bölümdeki normal denklemler, @thm:lsl-residuals teoremindeki iki koşuldur. Aynı yöntemle bir parabol ya da çok değişkenli bir düzlem de uydurulabilir. P1'de çiftler rastgele değişkenlerden gelir ve doğru, bir değişkenin bir başkasından en iyi doğrusal tahmini olur. Bölüm 10'daki testler, bir örneklemdeki bir örüntünün gerçek bir etkiyi mi yoksa yalnızca şansı mı gösterdiğini sorar.

## Başka kitaplar

Freedman, Pisani ve Purves [@freedman2007] regresyona üç bölüm ayırır. Ortalamalar grafiğini çizerler, regresyon yanılgısını birçok gerçek örnekle tartışırlar ve artıkların standart sapmasına “r.m.s. error” (karesel ortalama hata) adını verirler. Diez, Çetinkaya-Rundel ve Barr [@diez2019] doğruyu, artık grafiklerini ve $r^2$'yi Bölüm 8'de gerçek veriler ve yazılımla işler. Stigler [@stigler1986] en küçük karelerin ve regresyonun bütün hikâyesini anlatır.
