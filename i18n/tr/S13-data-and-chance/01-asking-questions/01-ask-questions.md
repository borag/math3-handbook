---
title: Birçok cevabı olan sorular
source: content/S13-data-and-chance/01-asking-questions/01-ask-questions.md
source_hash: "4b435049"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Leo, sınıfındaki 20 öğrencinin her birine iki soru soruyor. İlk soru “Bir haftada kaç gün var?” sorusu. İkinci soru “Dün kaç dakika kitap okudunuz?” sorusu. @fig:ask-vary cevapları gösteriyor. Her öğrenci ilk soruya aynı cevabı veriyor, bu yüzden Leo diğer 19 cevaptan yeni bir şey öğrenmiyor. İkinci sorunun cevapları ise ölçeğin her yerine dağılıyor: 0 ile 90 dakika arasında. Bunları anlatmak için Leo'nun tek bir sayıdan fazlasına ihtiyacı var.

::: figure fig:ask-vary {fig=s13-ask-vary width=1}
Aynı 20 öğrencinin iki soruya verdiği cevaplar, her öğrenci için bir nokta. (a) “Bir haftada kaç gün var?” Her cevap 7. (b) “Dün kaç dakika kitap okudunuz?” Cevaplar 0 ile 90 arasında.
:::

## İstatistiksel sorular

Leo'nun ikinci sorusunun cevapları değişir: bir öğrenciden ötekine farklı olur. Bu türden sorular, bu kitabın ilk yarısının konusudur.

::: definition def:ask-statistical (İstatistiksel soru) {lean="none: the school name for a question that is answered by collecting many answers that are expected to differ"}
Veri adı verilen birçok cevabı toplayarak cevapladığımız ve cevapların değişmesini beklediğimiz soruya **istatistiksel soru** denir. Her cevap bir veri değeridir.
:::

“Sınıfımdaki öğrencilerin boyu ne kadar?” bir istatistiksel sorudur. Boylar değişir ve soruyu bütün öğrencilerin boylarıyla cevaplarız. “Mai'nin boyu ne kadar?” bir istatistiksel soru değildir. Tek bir cevabı vardır ve bir ölçüm onu verir.

Bir istatistiksel soru bir grup hakkında sorar: bir sınıfın öğrencileri, bir parkın ağaçları ya da bir ayın günleri. Cevabı tek bir sayı değil, grubun bir betimlemesidir. Okuma dakikaları için Leo şunu söyleyebilir: “Öğrencilerin çoğu 10 ile 30 dakika arasında okudu. İki öğrenci hiç okumadı, bir öğrenci de bir buçuk saat okudu.” Bölüm 3 ve 4'te bunu birkaç sayıyla söylemeyi öğreniriz.

::: example ex:ask-sort (Soruları ayırmak)
Bu sorulardan hangileri istatistiksel sorudur?

1. Sokağımdaki ailelerin kaç evcil hayvanı var?
2. Bir örümceğin kaç bacağı vardır?
3. Bu markanın pilleri ne kadar dayanır?
4. Okul servisi sabah saat kaçta kalkar?

1\. ve 3. sorular istatistiksel sorudur. Ailelerin evcil hayvan sayıları farklıdır ve aynı markanın iki pili farklı sürelerde dayanır. 2. sorunun tek bir cevabı var: 8. 4. sorunun da tek bir cevabı var: tarifedeki saat.
:::

::: example ex:ask-one-answer (Örnek olmayan bir durum: bir kişi, birçok kez)
“Leo dün gece kaç saat uyudu?” sorusunun tek bir cevabı var, bu yüzden istatistiksel soru değildir. Ama “Leo her gece kaç saat uyur?” sorusu istatistiksel bir sorudur. Leo farklı gecelerde farklı sürelerde uyur, bu yüzden soruyu birçok geceden topladığımız verilerle cevaplarız. Bir istatistiksel soru, birçok kez olan bir şeyi soruyorsa tek bir kişi hakkında da olabilir.
:::

## Bir soruyu istatistiksel yapmak

Cevaplamak istediğimiz soru çoğu zaman fazla belirsizdir. “Okulumdaki öğrenciler sporu sever mi?” sorusunda net bir veri değeri yok. “Sevmek”, “haftada bir kez spor yapmak” mı demektir, yoksa “televizyonda izlemek” mi? Böyle bir soruyu, grubu ve grubun her üyesinin veri değerini belirten bir istatistiksel soruya dönüştürürüz.

::: example ex:ask-make (Uyku hakkında bir soru)
Kim şunu merak ediyor: “Okulumdaki öğrenciler yeterince uyuyor mu?” Bunu istatistiksel bir soruya dönüştürün.

Adım 1. Grubu belirleyin: Kim'in okulundaki öğrenciler.

Adım 2. Her üyenin veri değerini belirleyin: öğrencinin dün gece uyuduğu saat sayısı, en yakın yarım saate yuvarlanmış olarak.

Adım 3. Soruyu yazın: “Okulumdaki öğrenciler dün gece kaç saat uyudu?”

Adım 4. Cevapların değişeceğini kontrol edin. Değişecek: bazı öğrenciler erken yatar, bazıları geç. Demek ki bu bir istatistiksel sorudur. Cevabı Kim'e kaç öğrencinin 9 saatten az uyuduğunu söyleyebilir.
:::

İyi bir istatistiksel soru ayrıca ne zaman ve nasıl ölçtüğümüzü de söyler. “Dün gece”, “genellikle”den daha iyidir, çünkü bir öğrenci dün geceyi hatırlayabilir. “En yakın yarım saate yuvarlanmış olarak” ise her öğrenciye cevabın ne kadar kesin olması gerektiğini söyler.

::: pitfall pit:ask-one (Tek cevabı olan bir soru)
Eren sınıfı hakkında veri toplamak istiyor. Her öğrenciye şunu soruyor: “Sınıfımızda kaç öğrenci var?” Öğrencilerin hepsi 28 diyor, yalnızca kendini saymayı unutan biri 27 diyor. Eren'in elinde 28 cevap var ama sorunun doğru cevabı tektir ve Eren onu kendisi sayabilirdi. İstatistiksel bir soru, hepsi doğru olan farklı cevaplar bekler.
:::

::: check chk:ask-questions
1. “Parktaki en yaşlı ağaç kaç yaşında?” bir istatistiksel soru mudur? “Parktaki ağaçlar kaç yaşında?” bir istatistiksel soru mudur?
2. Leo şunu soruyor: “Fransa'nın başkenti neresidir?” Bu neden bir istatistiksel soru değildir?
3. “Muz pahalı mı?” sorusunu, şehrinizdeki dükkânlar hakkında bir istatistiksel soruya dönüştürün.
4. Tek bir kişi hakkında bir istatistiksel soru yazın.
:::
