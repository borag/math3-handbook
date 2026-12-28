---
title: Alıştırmalar
source: content/S22-statistics/01-studies-experiments/exercises.md
source_hash: "7c2bd9b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sty-name {level=1}
Her çalışma için evreni, parametreyi, örneklemi ve istatistiği belirtin.

(a) Bir çiftçi hasadındaki 2000 elmanın 40 tanesini tartıyor ve kütlelerinin ortalaması 182 g çıkıyor.

(b) Bir internet mağazası 60 000 müşterisinden 300'üne bir soru gönderiyor ve cevap verenlerin %57'si teslimattan memnun.

(c) Bir şehir, 400 otobüs durağından 25'inde bir pazartesi sabahı saat 8'de gürültü düzeyini ölçüyor ve ortanca 71 dB çıkıyor.
:::

::: exercise exr:sty-param-stat {level=1}
İtalik yazılan sayı bir parametre mi, yoksa bir istatistik mi?

(a) Bir sınıftaki 28 öğrencinin *%75*'inin kardeşi var. Soru bu sınıfla ilgili.

(b) 1500 seçmenlik bir örneklem, partiye oyların *%31*'ini veriyor.

(c) Bir parlamentonun bütün üyelerinin yaş ortalaması 52'dir.

(d) Bir madenî paranın 200 atışında *104* tanesi tura geliyor. Soru, bu paranın tura gelme olasılığıyla ilgili.
:::

::: exercise exr:sty-srs-chance {level=1}
Bir okulun 500 öğrencisinden 25 öğrencilik bir basit rastgele örneklem seçiliyor.

(a) Kaç farklı örneklem vardır? Cevabı bir binom katsayısı olarak yazın.

(b) Bunların kaç tanesi belirli bir öğrenciyi içerir?

(c) Bu öğrencinin seçilme olasılığını hem (a) ve (b) maddelerinden hem de @prop:sty-srs-chance önermesinden bulun.
:::

::: exercise exr:sty-alloc {level=1}
Bir kasabada 1500, 2500 ve 6000 haneli üç mahalle var. Bir anket, orantılı dağıtımla 800 haneli tabakalı bir örneklem alıyor. Her mahalleden kaç hane alınır? Belirli bir hanenin seçilme olasılığı nedir?
:::

::: exercise exr:sty-wording {level=1}
Her sorunun neresinin yanlış olduğunu söyleyin ve tarafsız bir sürümünü yazın.

(a) “Mükemmel belediye başkanımızın ikinci bir dönemi hak ettiğine katılıyor musunuz?”

(b) “Günde kaç saatinizi telefonda boşa harcıyorsunuz?”

(c) “Okulun öğle arası daha uzun, sınavları daha az olmalı mı?”
:::

::: exercise exr:sty-obs-exp {level=1}
Her çalışma bir gözlemsel çalışma mı, yoksa bir deney mi? Deney ise rastgele mi?

(a) Bir doktor, her gün yürüyüş yapmayı seçen 200 hastanın kan basıncını, yürüyüş yapmayan 200 hastanınkiyle karşılaştırıyor.

(b) Bir öğretmen, 50 öğrenciden hangisinin sınavdan önce deneme sınavı alacağını belirlemek için her öğrenci için bir madenî para atıyor.

(c) Bir şehir, en çok kaza olan on caddeye hız kameraları koyuyor ve bir yıl sonra kaza sayılarını karşılaştırıyor.

(d) Bir araştırmacı, bir parkın yakınında yaşayan insanların sağlıklarının, yaşamayanlara göre daha iyi olduğunu bildirdiğini görüyor.
:::

::: exercise exr:sty-nonresp {level=2}
Bir anket rastgele 1000 kişi seçiyor ve bunlardan 400'ü yanıt veriyor. Yanıt verenlerin %55'i yeni bir yolu destekliyor.

(a) Bütün 1000 kişi içindeki destekçilerin $p$ oranı hangi iki değer arasında olabilir?

(b) Yanıt vermeyenlerin %35'inin yolu desteklediğini varsayın. $p$'yi ve $p_R - p$ hatasını bulun.

(c) 10 000 kişilik ikinci bir anketin yanıt oranı ve katılımcı türleri aynıdır. Yanlılığı daha küçük müdür? @eq:sty-nonresponse eşitliğini kullanın.
:::

::: exercise exr:sty-mix {level=2}
İki hastane aynı hastalığı tedavi ediyor (örnek veri). Her iki hastanede de yaşlı hastaların %15'i, genç hastaların %3'ü ölüyor. A hastanesinde hastaların %70'i yaşlı, B hastanesinde %30'u yaşlı.

(a) Her hastanenin ölüm oranını bulun.

(b) Farkı @prop:sty-rate-mix formülüyle kontrol edin.

(c) Bir gazete A hastanesinin daha kötü olduğunu yazıyor. Bunun yerine neyi karşılaştırmalıdır?
:::

::: exercise exr:sty-strata-mean {level=2}
@exr:sty-alloc alıştırmasındaki kasabada televizyonun günde kaç saat açık olduğu soruluyor. Örneklemin üç parçasındaki ortalamalar 6.5, 5.0 ve 3.2 saattir. Bütün kasaba için ortalamayı tahmin edin. Üç sayının aritmetik ortalaması $\frac{6.5 + 5.0 + 3.2}{3}$ neden yanlış olurdu?
:::

::: exercise exr:sty-rows {level=2}
30 kişilik bir sınıf 5'erli 6 sırada oturuyor. Bir öğretmen zar atıyor ve gelen sayıya karşılık gelen sıradaki 5 öğrenciye soruyor.

(a) Her öğrenciye $\frac16$ olasılıkla soru sorulduğunu ispatlayın.

(b) Bu yöntem 5 kişilik kaç farklı grup seçebilir? 5 kişilik bir basit rastgele örneklem kaç farklı grup seçebilir?

(c) Yöntemin neden bir basit rastgele örneklem olmadığını açıklayın.
:::

::: exercise exr:sty-plots {level=2}
Bir bahçıvan, yeni bir gübreyi bir tarlanın 20 parselinde test etmek istiyor. Güney taraftaki parseller daha çok güneş alıyor.

(a) Rastgele kontrollü bir deney anlatın.

(b) Bahçıvan gübreyi en iyi görünen 10 parsele koyarsa ne ters gidebilir?

(c) Burada plasebo rolünü ne oynar ve deneyin kör olması gerekir mi?
:::

::: exercise exr:sty-salk-rates {level=2}
Çocuk felci denemesinin gözlenen kontrollü bölgelerinde çocuk felci, aşılanan 221 998 çocuğun 56'sına ve 1. ile 3. sınıftaki 725 173 çocuğun 391'ine bulaştı. 2. sınıfta ailesi onay vermeyen 123 605 çocuğun 54'üne de bulaştı [@meier1972]. Üç oranı 100 000 çocuk başına, bir ondalık basamağa kadar hesaplayın. Aşılanan çocukların oranını hangi oranla karşılaştırmak doğru olurdu? Bu tasarım onu veriyor mu?
:::

::: exercise exr:sty-balance-small {level=2}
A, B, C ve D adlı dört denek bir deneye katılıyor ve A ile B sigara içiyor. 2 kişilik bir basit rastgele örneklem deney grubunu oluşturuyor.

(a) 6 olası deney grubunu listeleyin ve her birindeki sigara içen sayısını yazın.

(b) Deney grubundaki sigara içenlerin beklenen sayısını bulun ve @prop:sty-balance ile karşılaştırın.

(c) İki sigara içenin aynı grupta olma olasılığı nedir?
:::

::: exercise exr:sty-one-side {level=3}
$2m$ denek var ve bunlardan $k \le m$ tanesinde bir özellik var. $m$ kişilik bir basit rastgele örneklem deney grubunu oluşturuyor.

(a) Özelliği taşıyan $k$ deneğin hepsinin deney grubunda olma olasılığının $\binom{2m-k}{m-k} \Big/ \binom{2m}{m}$ olduğunu ispatlayın.

(b) Bunu $m = 10$, $k = 4$ için ve $m = 100$, $k = 10$ için hesaplayın.

(c) Bu sayılar büyük deneyler hakkında ne söylüyor?
:::

::: exercise exr:sty-reverse-mix {level=3}
Hafif ve ağır vakaları olan bir hastalığın tedavisini inceleyen bir çalışma için örnek sayılar bulmak üzere @prop:sty-rate-mix kullanın. Her vaka türünde, tedavi görenlerin ölüm oranı görmeyenlerinkinden düşük olmalı. Ama bütün grupta tedavi görenlerin ölüm oranı daha yüksek olmalı. Ağır vakaların oranları için ne doğru olmalıdır?
:::

::: exercise exr:sty-random-response {level=3}
Bir anket, bir sınavda kopya çekmiş öğrencilerin $p$ oranını bulmak istiyor. Bu, birçok öğrencinin dürüst cevap vermediği bir sorudur. Her öğrenci gizlice bir madenî para atıyor. Tura gelirse öğrenci soruya dürüstçe cevap veriyor. Yazı gelirse öğrenci gerçek ne olursa olsun “evet” diyor.

(a) “Evet” cevabının olasılığının $y = \frac12 p + \frac12$ olduğunu ispatlayın.

(b) Bir örneklemde cevapların %62'si “evet”. $p$'yi tahmin edin.

(c) Öğrenciler bu yöntemle neden daha dürüst cevap verebilir?
:::

::: exercise exr:sty-salk-consent {level=4 source=meier1972}
@exr:sty-salk-rates alıştırmasındaki sayıları kullanın. 1. ve 3. sınıflarda onaylı çocukların payının 2. sınıftakiyle aynı olduğunu varsayın. Onaysız çocuklarının oranının da 2. sınıfın onaysız çocuklarının oranına eşit olduğunu varsayın. @prop:sty-rate-mix önermesini kullanarak 1. ve 3. sınıfların onaylı çocuklarının oranını tahmin edin. Bunu rastgele bölgelerin plasebo oranı olan 71 ile karşılaştırın ve iki sayının yine de farklı olabilmesi için bir neden gösterin.
:::

## Konuşalım

1. İstatistik öğrenmemiş bir arkadaşınıza, 2.4 milyon cevaplı 1936 anketinin neden birkaç bin kişilik özenli bir anketten daha kötü sonuç verdiğini açıklayın.
2. Bir gazete şöyle yazıyor: “Bir müzik aleti çalan öğrencilerin matematik notları daha iyi.” Bu çalışmanın neyi gösterebileceğini ve neyi gösteremeyeceğini konuşun. Neden-sonuç sorusunu hangi deney cevaplar ve bu yapılabilir mi?
3. Bir tedavi bazı hastalara yardımcı olabilecekken onlara plasebo vermek etik midir? Çocuk felci denemesinin neden plasebo kullandığını ve böyle bir denemeye ne zaman izin verilmediğini konuşun.
4. Proje. Bir anket şirketinden ya da bir istatistik kurumundan yakın zamanda yapılmış bir kamuoyu yoklamasının raporunu bulun. Evreni, örnekleme çerçevesini, yöntemi, örneklem büyüklüğünü, yanıt oranını ve bir sorunun sözlerini yazın. Hangi yanlılık türleri onu etkileyebilir? Değerlendirmenizi sınıfa sunun.
