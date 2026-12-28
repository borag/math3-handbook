---
title: KKK kuralı
source: content/S16-euclidean-geometry/02-congruent-triangles/05-cgr-sss.md
source_hash: "8adffde5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi çubuklar sorusuna geliyoruz. Üç çubuk bir üçgenin üç kenarını belirler. Üç kenar açıları da belirler mi?

::: theorem thm:cgr-sss (KKK)
$ABC$ ve $DEF$ üçgenlerinde şu eşitlikler olsun:
$$ AB = DE, \qquad BC = EF, \qquad CA = FD. $$
O zaman $\triangle ABC \cong \triangle DEF$ olur.
:::

Bu kez hiçbir açı verilmediği için KAK ya da AKA kuralını hemen kullanamayız. Fikir şudur: @fig:cgr-sss içindeki gibi $AB$ kenarı üzerine, $AB$ doğrusunun $C$'nin bulunmadığı tarafında, $DEF$ üçgeninin bir kopyasını kurarız. O zaman kopya ile $ABC$ iki ikizkenar üçgen oluşturur ve taban açıları teoremi, KAK kuralının ihtiyaç duyduğu açıyı verir.

::: figure fig:cgr-sss {fig=s16-cgr-sss width=1.0}
KKK kuralının ispatı. $ABG$ üçgeni, $DEF$ üçgeninin $AB$ doğrusunun öbür tarafındaki bir kopyasıdır, bu yüzden $AG = AC$ ve $BG = BC$ olur. $CG$ doğru parçası $AB$ doğrusunu $H$ noktasında keser. (a) $H$, $A$ ile $B$ arasındadır. (b) $H$, $A$'dır. (c) $H$, $A$'nın ötesindedir.
:::

::: proof
**1. adım: kopya.** $AB$ doğrusunun $C$'yi içermeyen tarafını alın. Açıölçer aksiyomu (@def:prf-axiom-protractor) gereği, $A$'dan çıkan, bu tarafta kalan ve $AB$ ışınıyla $\angle EDF$ açısını yapan bir ışın vardır. Cetvel aksiyomu (@def:prf-axiom-ruler) gereği bu ışın üzerinde $AG = DF$ olan bir $G$ noktası vardır. Şimdi $AB = DE$, $\angle BAG = \angle EDF$ ve $AG = DF$ olduğundan KAK kuralı $\triangle ABG \cong \triangle DEF$ sonucunu verir. Özellikle $BG = EF$ olur. Verilenlerle birlikte bu şunu verir:
$$ AG = DF = AC \qquad \text{ve} \qquad BG = EF = BC. $$

**2. adım: $H$ noktası.** $C$ ve $G$ noktaları $AB$ doğrusunun farklı taraflarında olduğundan, düzlemin ayrılması aksiyomu (@def:prf-axiom-plane) gereği $CG$ doğru parçası bu doğruyu bir $H$ noktasında keser. $\angle ACB = \angle AGB$ olduğunu ispatlarız. Beş durum vardır: $H$, $A$ ile $B$ arasındadır; $H$, $A$'dır; $H$, $A$'nın ötesindedir; $H$, $B$'dir; $H$, $B$'nin ötesindedir. Son ikisi, $A$ ile $B$ harflerinin yerleri değiştirilmiş ikinci ve üçüncü durumdur. @fig:cgr-sss ilk üçünü gösteriyor.

**Durum (a): $H$, $A$ ile $B$ arasında.** $ACG$ üçgeninde $AC = AG$ olduğundan taban açıları eşittir: @thm:cgr-base-angles gereği $\angle ACG = \angle AGC$. Aynı biçimde $BCG$ üçgeni $\angle BCG = \angle BGC$ sonucunu verir. $H$ noktası $\angle ACB$ açısının içindedir ve $\angle AGB$ açısının da içindedir. O hâlde açıölçer aksiyomundaki açıların toplanması kuralıyla şunu buluruz:
$$ \angle ACB = \angle ACG + \angle GCB = \angle AGC + \angle CGB = \angle AGB. $$

**Durum (b): $H$, $A$'dır.** O zaman $C$, $A$ ve $G$ bir doğru üzerindedir ve $A$, $CG$ doğru parçasının üzerindedir. $BCG$ üçgeninde $BC = BG$ olduğundan taban açıları eşittir. $\angle BCG$ açısı $\angle BCA$ açısıdır ve $\angle BGC$ açısı $\angle BGA$ açısıdır, bu yüzden $\angle ACB = \angle AGB$.

**Durum (c): $H$, $A$'nın ötesinde.** Şimdi $A$, $H$ ile $B$ arasındadır ve $A$, $\angle BCG$ açısının içinde ve $\angle BGC$ açısının içindedir. İki ikizkenar üçgen, (a) durumundaki gibi $\angle BCG = \angle BGC$ ve $\angle ACG = \angle AGC$ sonucunu verir. Bu kez çıkarma yaparız:
$$ \angle ACB = \angle BCG - \angle ACG = \angle BGC - \angle AGC = \angle AGB. $$

**3. adım: sonuç.** Her durumda $CA = GA$, $\angle ACB = \angle AGB$ ve $CB = GB$ olur. O hâlde KAK kuralı $\triangle CAB \cong \triangle GAB$ sonucunu verir, yani $\triangle ABC \cong \triangle ABG$. Bunu 1. adımdaki $\triangle ABG \cong \triangle DEF$ ile ve @rem:cgr-rules içindeki Kural 3 ile birleştirerek $\triangle ABC \cong \triangle DEF$ elde ederiz.
:::

Bu, bölümün açılış sorusunu cevaplar. Üç çubuğun uzunlukları üçgenin altı elemanının hepsini, açılarını da belirler. Bu yüzden çubuklardan yapılmış bir üçgen, bir çubuğun uzunluğu değişmeden biçimini değiştiremez. Dört çubuk ise bir dörtgeni belirlemez: @fig:cgr-opening içindeki gibi bir kare ile bir eşkenar dörtgenin dört kenarı aynı olabilir.

KKK kuralı, ikizkenar üçgene ikinci bir gözle bakmamızı sağlar. Tepeden tabanın orta noktasına çizilen doğru parçası üçgeni eş iki yarıya ayırır.

::: corollary cor:cgr-isosceles-half (Tepeden tabanın orta noktasına çizilen doğru)
$ABC$ üçgeninde $AB = AC$ olsun ve $M$, $BC$'nin orta noktası olsun. O zaman $AM$, $\angle BAC$ açısının açıortayıdır ve $AM$, $BC$'ye diktir.
:::

::: proof
| İfade | Gerekçe |
| --- | --- |
| 1. $AB = AC$ | verilen |
| 2. $BM = CM$ | $M$, $BC$'nin orta noktasıdır |
| 3. $AM = AM$ | aynı doğru parçası |
| 4. $\triangle ABM \cong \triangle ACM$ | KKK, @thm:cgr-sss, 1, 2 ve 3 ile |
| 5. $\angle BAM = \angle CAM$ | 4'ün karşılıklı elemanları |
| 6. $\angle AMB = \angle AMC$ | 4'ün karşılıklı elemanları |
| 7. $\angle AMB + \angle AMC = 180^\circ$ | $B$, $M$, $C$ bir doğru üzerinde: komşu bütünler açılar, @def:prf-axiom-protractor |
| 8. $\angle AMB = \angle AMC = 90^\circ$ | 6 ve 7 |

5\. satır $AM$'nin $\angle BAC$ açısını iki eş açıya ayırdığını, 8. satır $AM$'nin $BC$'ye dik olduğunu söyler.
:::

::: check chk:cgr-sss
1. $ABC$ ve $XYZ$ üçgenlerinde $AB = YZ$, $BC = ZX$ ve $CA = XY$ olsun. KKK kuralının verdiği eşliği yazın.
2. KKK kuralının ispatında kopyayı neden $AB$ doğrusunun $C$'nin bulunmadığı tarafında kurarız?
3. Dört çubuktan oluşan bir dörtgen çerçevenin bir köşegeni boyunca beşinci bir çubuk var. Çerçeve biçimini korur mu? KKK kuralını kullanın.
:::
