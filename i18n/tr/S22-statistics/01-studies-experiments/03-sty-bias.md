---
title: "Örneklemlerde yanlılık"
source: content/S22-statistics/01-studies-experiments/03-sty-bias.md
source_hash: "45192941"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Literary Digest anketinin örneklemi çok büyüktü ve hatası da çok büyüktü. Daha büyük bir örneklem, S13'ün gösterdiği ve Bölüm 8'in ispatlayacağı gibi, bir istatistiğin şans hatasını azaltır. Ama örneklemin seçilme biçiminden ya da kimlerin cevap verdiğinden doğan bir hataya karşı hiçbir şey yapmaz. Böyle bir hata yanlılıktır. Bu kısımda üç tür yanlılığı adlandırıyoruz ve bunlardan birini tam olarak ölçüyoruz.

## Seçim yanlılığı

::: definition def:sty-selection-bias (Seçim yanlılığı)
Bir anketin örneklem seçme yöntemi ya da örnekleme çerçevesi evrenin bir kısmını sistematik biçimde dışarıda bırakıyorsa ya da kayırıyorsa, ankette **seçim yanlılığı** vardır.
:::

Ulaşması kolay bir örneklemde çoğu zaman seçim yanlılığı bulunur. Hafta içi öğle vakti tek bir pazarda alışveriş yapanlara soru soran bir muhabir, o saatte işte olan insanlara ulaşamaz. Okurlarından oy vermesini isteyen bir web sitesi, siteyi okuyan ve tıklayacak kadar ilgilenen kişilerin cevaplarını alır. Böyle bir örneklem kendi kendini seçer ve güçlü görüşleri olan insanlar cevap vermeyi daha sık seçer.

Literary Digest, 10 milyon kişilik listesini çoğunlukla telefon rehberlerinden ve araba sahiplerinin listelerinden oluşturdu [@lusinchi2012]. 1936'da yoksul seçmenlerin çoğunun ne telefonu ne de arabası vardı. Uzun süre bu çerçeve, başarısızlığın nedeni olarak gösterildi. Sonraki çalışmalar ikinci bir neden buldu ve bazıları onu asıl neden saydı [@squire1988; @lusinchi2012].

## Yanıtsızlık yanlılığı

Kart alan 10 milyon kişiden yalnızca yaklaşık %24'ü kartı geri gönderdi [@lusinchi2012]. Bir ankete cevap verenler, vermeyenlerden farklı olabilir.

::: definition def:sty-nonresponse (Yanıtsızlık yanlılığı)
Bir anketin **yanıt oranı**, seçilen kişiler içinde yanıt verenlerin oranıdır. Anket sorusu bakımından yanıt verenler, seçilip de yanıt vermeyenlerden farklıysa, ankette **yanıtsızlık yanlılığı** vardır.
:::

Bu yanlılığın büyüklüğü bir ağırlıklı ortalamadan çıkar. Bir grubun yanıt oranı $r$ olsun ve $0 < r < 1$ olsun. $p_R$, yanıt verenler arasında bir özelliği taşıyanların oranı, $p_N$ ise yanıt vermeyenler arasındaki oran olsun. $p$ de bütün gruptaki oran olsun.

::: proposition prop:sty-nonresponse (Yanıtsızlık özdeşliği)
Bu adlarla,
$$ p = r\, p_R + (1 - r)\, p_N \quad\text{ve}\quad p_R - p = (1 - r)(p_R - p_N) . $$ {#eq:sty-nonresponse}
:::

::: proof
Grupta $m$ üye olsun. Bunların $rm$ tanesi yanıt verir ve bunların $p_R \cdot rm$ tanesinde özellik vardır. Yanıt vermeyen $(1 - r)m$ kişiden $p_N (1 - r) m$ tanesinde özellik vardır. Böylece grupta özelliği taşıyan $r p_R m + (1 - r) p_N m$ üye vardır ve $m$'ye bölmek ilk denklemi verir. İkincisi için $p_R = r p_R + (1 - r) p_R$ yazın ve ilk denklemi çıkarın:
$$ p_R - p = (1 - r) p_R - (1 - r) p_N = (1 - r)(p_R - p_N) . $$
:::

Anketin bildirdiği istatistik $p_R$'dir, çünkü anket yalnızca yanıt verenleri görür. İkinci denklem, bu istatistiğin hatasının iki sayının çarpımı olduğunu söyler: yanıt vermeyenlerin oranı $1 - r$ ve iki tür insan arasındaki fark $p_R - p_N$. Örneklemin büyüklüğü bunda hiç yer almaz.

::: corollary cor:sty-bounds (Cevapların izin verdiği değerler)
Yalnızca $r$ ve $p_R$ biliniyorsa, bütün gruptaki $p$ oranı $r p_R$ ile $r p_R + 1 - r$ arasındaki herhangi bir sayı olabilir.
:::

::: proof
Bilinmeyen $p_N$, 0 ile 1 arasındaki herhangi bir oran olabilir. @eq:sty-nonresponse uyarınca $p = r p_R + (1 - r) p_N$ değeri $p_N = 0$ için en küçük, $p_N = 1$ için en büyüktür ve ikisi arasındaki her değeri alır.
:::

::: example ex:sty-digest (1936'nın yanıt oranı)
Kartı geri gönderenlerin %41'inin Roosevelt'i desteklediğini varsayalım ve $r = 0.24$ yanıt oranını kullanalım. O zaman sonuç, 10 milyonluk liste için $p$'nin $0.24 \cdot 0.41 \approx 0.10$ ile $0.10 + 0.76 = 0.86$ arasındaki her değeri almasına izin verir. @fig:sty-nonresponse bu bandı gösteriyor. Listedeki insanlar bütün ülke gibi oy verseydi, yani $p = 0.61$ olsaydı, @eq:sty-nonresponse uyarınca
$$ p_N = \frac{0.61 - 0.24 \cdot 0.41}{0.76} \approx 0.67 . $$
Yani cevap verenler ile vermeyenler arasında 26 yüzde puanlık bir fark, hatanın tamamını açıklardı. Bu, neyin mümkün olduğunu gösterir, neyin olduğunu değil.
:::

İki yüzde arasındaki fark **yüzde puan** olarak ölçülür. Yukarıda $\%67 - \%41 = 26$ yüzde puandır. Yüzde değişim olarak ölçülürse %41'den %67'ye yükseliş yaklaşık %63'tür. İki sayının nasıl karıştırıldığını @sec:mis-percent gösterir.

::: figure fig:sty-nonresponse {fig=s22-sty-nonresponse width=0.85}
Yanıt oranı $r$ olan ve yanıt verenlerin %41'inin evet dediği bir gruptaki $p$ oranının alabileceği değerler. $r = 0.24$ için bant yaklaşık 0.10 ile 0.86 arasında uzanır. Bant yalnızca $r = 1$ olduğunda kapanır.
:::

::: pitfall pit:sty-large-sample (Daha büyük bir örneklem yanlılığı gidermez)
Daha büyük bir yanlı örneklem yalnızca şans hatasını küçültür. Yanlılık kalır, çünkü yöntemden gelir. Yanıt oranı yüksek, küçük bir basit rastgele örneklem, gönüllülerden oluşan çok büyük bir örneklemden daha iyidir. Literary Digest'in 2.4 milyon cevabı vardı. İyi tasarlanmış, birkaç bin kişilik bir anket daha iyisini yapardı.
:::

## Sorunun ifadesi

Yanlılığın üçüncü kaynağı sorunun kendisidir. İnsanlar duydukları soruyu cevaplar ve sözcüklerdeki küçük değişiklikler cevapları değiştirir. Yönlendirici bir soru cevabı çağrıştırır. Örneğin bir geçidin trafik ışığına ihtiyacı olup olmadığını sormadan önce o geçide “tehlikeli” der. Bir soru, düşük vergiler ve daha iyi okullar gibi, aynı anda iki şey de sorabilir. Bazı insanlar doğru cevabı değil, iyi görünen cevabı verir.

::: example ex:sty-wording (İki ifade)
Bir belediye meclisi, örnekleminin rastgele seçilmiş iki yarısına tek bir sorunun iki sürümünü soruyor. Bu sayılar gerçek değildir, örnek için seçilmiştir. “Kasaba kütüphaneye daha fazla para harcamalı mı?” sorusuna %62 evet diyor. “Kasaba kütüphaneye daha fazla para harcamak için vergileri artırmalı mı?” sorusuna %38 evet diyor. İki soru da aynı plan hakkındadır ama ikincisi planın bedelini anar. Hiçbir sayı kasabanın “gerçek” görüşü değildir. Bir rapor, sayıyla birlikte sorunun tam sözcüklerini de vermelidir.
:::

İyi bir anket, sorularını önce küçük bir grupta dener, tarafsız sözcükler kullanır ve her seferinde tek bir şey sorar. Ayrıca okuyucu yanlılığı değerlendirebilsin diye örnekleme çerçevesini, seçme yöntemini, yanıt oranını ve sorularını bildirir.

::: check chk:sty-bias
1. Bir anket rastgele 2000 kişi seçiyor ve bunların 600'ü yanıt veriyor. Yanıt verenlerin %70'i bir planı destekliyor. Bütün 2000 kişi arasındaki destekçi oranı hangi iki sayı arasında olabilir?
2. Aynı ankette, yanıt vermeyenlerin %40'ının planı desteklediğini varsayın. Gerçek $p$ oranını ve $p_R - p$ hatasını bulun.
3. Bir radyo istasyonu dinleyicilerden arayıp hız sınırının düşürülüp düşürülmemesi gerektiğini söylemelerini istiyor. Bu ankette hangi tür yanlılıklar olabilir?
:::
