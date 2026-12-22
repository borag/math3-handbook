---
title: Çizgeler model olarak
source: content/D1-discrete-mathematics/09-graphs/01-graphs-as-models.md
source_hash: "21e81da4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çizge tek tür bilgiyi tutar: hangi şey çiftlerinin birbirine bağlı olduğunu. Birçok problem yalnızca bu bilgiye dayanır. Bu kısım bunlardan bazılarını ve her çözümün ilk adımını gösterir: köşelerin ve ayrıtların ne olduğuna karar vermek.

## Şeyler ve bağlantılar

İşte beş problem ve her birinin çizgesi.

1. Bir yol haritası. Köşeler kasabalardır ve iki kasaba, aralarında başka kasaba olmadan birinden diğerine bir yol gidiyorsa bir ayrıtla birleştirilir. Bir soru: yol sayısıyla ölçüldüğünde, bir kasabadan diğerine en kısa güzergâh hangisidir? Bölüm 10 bunu genişlik öncelikli aramayla yanıtlar.
2. Bir molekül. Köşeler atomlardır, ayrıtlar kimyasal bağlardır. $\mathrm{C_4H_{10}}$ bütan molekülünün 14 köşesi ve 13 ayrıtı vardır. Bir soru: formülü aynı ama biçimi farklı kaç molekül vardır? Cayley bunu 1874'te sordu ve yanıtlamak için ağaçları saydı. Bölüm 11 bunu kısmen yapar.
3. Bir arkadaş ağı. Köşeler insanlardır ve iki kişi arkadaşsa birleştirilir. Bir soru: 6 kişilik bir grupta, hepsi birbirinin arkadaşı olan 3 kişi ya da hepsi birbirine yabancı olan 3 kişi mutlaka var mıdır? @exr:graph-triangle-six alıştırması evet der ve Bölüm 14 daha da ileri gider.
4. Sınavlar. Köşeler bir okulun sınavlarıdır ve bir öğrenci ikisine de giriyorsa iki sınav birleştirilir. Birleştirilmiş iki sınav aynı zamanda yapılamaz. Bir soru: en az kaç zaman dilimi yeter? Bu, Bölüm 13'teki boyama problemidir.
5. İşler ve işçiler. Köşeler işçiler ve işlerdir ve bir işçi, yapabildiği her işe birleştirilir. Bir soru: her işçi farklı bir iş alabilir mi? Bu, Bölüm 12'deki eşleme problemidir.

Her durumda şeyleri ve bağlantıları tutarız, geri kalan her şeyi unuturuz: yolların uzunluğunu, bağların açılarını, bir arkadaşlığın ne kadar güçlü olduğunu. Euler'in @fig:konigsberg içindeki köprüler için attığı adım budur. Çizge bir modeldir ve iyi bir model, sorunun ihtiyaç duyduğu bilgiyi ne eksik ne fazla tutar. Soru en kısa yolu kilometre olarak soruyorsa her yolun uzunluğu önemlidir ve her ayrıta bir sayı veririz. Bölüm 11, ucuz ağları bulmak için böyle ağırlıklı çizgeler kullanır.

## Aynı kıyılar arasında iki köprü

Königsberg çizgesinin, bu ciltteki çizgelerde genellikle bulunmayan bir özelliği vardır: iki ayrıt $A$ ile $B$'yi, iki ayrıt da $A$ ile $C$'yi birleştirir. Aynı iki köşe arasında birden fazla ayrıta izin veren yapıya **çoklu çizge** (multigraph) denir; çoklu çizge bir [ilmek]{.idx}e, yani bir köşeden kendisine giden bir ayrıta da izin verebilir. Köprü problemi için $A$ ile $B$ arasındaki ikinci köprü önemlidir, çünkü yürüyüş ondan da geçmelidir.

Bu ciltteki çoğu soru çoklu ayrıtlara ihtiyaç duymaz. İki kişi ya arkadaştır ya değildir, iki sınavın ortak öğrencisi ya vardır ya yoktur. Bu yüzden bir sonraki kısımdan itibaren bir çizgede ilmek yoktur ve iki köşe arasında en çok bir ayrıt vardır. Bölüm 10, her ayrıtı bir kez kullanan yürüyüşler için Euler teoremini ispatlamak üzere çoklu çizgelere bir kez döner.

## Königsberg için yanıt

Girişteki argüman her çoklu çizge için işe yarar. Bir yürüyüşün $s$ köşesinde başladığını, $t \ne s$ köşesinde bittiğini ve her ayrıtı tam bir kez kullandığını varsayın. $s$ de $t$ de olmayan bir $v$ köşesi alın. Yürüyüş $v$'ye bir ayrıtla her geldiğinde, $v$'den başka bir ayrıtla ayrılır. Böylece $v$'deki ayrıtlar çiftler hâlinde gelir ve sayıları çifttir. $s$'de ilk ayrıtın eşi yoktur, $t$'de de son ayrıtın eşi yoktur, bu yüzden bu iki köşenin ayrıt sayısı tek sayıdır. Yürüyüş başladığı yerde bitiyorsa her köşenin ayrıt sayısı çifttir.

Demek ki Königsberg'in her köprüsünden bir kez geçen bir yürüyüşte, tek sayıda köprüsü olan en çok iki kara parçası vardır. Dördünün de sayısı tek sayıdır ve böyle bir yürüyüş yoktur. Euler bunu makalesinde ispatladı [@euler1741]. Karşıtını da ifade etti: bağlantılı bir çoklu çizgenin tek sayıda ayrıtı olan en çok iki köşesi varsa yürüyüş vardır. Euler karşıtın ispatını vermedi. Onu Hierholzer ispatladı ve ispatı, ölümünden sonra, 1873'te basıldı. Bölüm 10 onun ispatını bir algoritma olarak verir.

::: pitfall pit:graph-drawing-is-not-graph (Bir çizim çizge değildir)
Bir çizim bir çizgeyi gösterir ama çizge yalnızca köşeler ve ayrıtların listesidir. Noktaların nerede olduğu, çizgilerin ne kadar uzun olduğu ve iki çizginin kesişip kesişmediği önemli değildir. @fig:konigsberg içinde ada çizgenin solundadır ama her yer olabilirdi. Bir çizimde kesişen iki çizgi bir köşede buluşmaz.
:::

::: check chk:graph-models
1. Bir yol haritasının çizgesinde, bir kasabadaki ayrıt sayısı size ne söyler?
2. Beş kara parçası köprülerle birleştirilmiş ve beş parçadaki köprü sayıları 3, 4, 2, 5 ve 2'dir. Bir yürüyüş her köprüden tam bir kez geçebilir mi?
3. Birçok öğrenci ikisine de girse bile, bir okulun sınavlarının çizgesi neden iki sınav arasında en çok bir ayrıt olan bir çizgedir?
:::
