---
title: Eş üçgenleri kullanmak
source: content/S16-euclidean-geometry/02-congruent-triangles/06-cgr-using.md
source_hash: "4e322443"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık üç kuralımız var: KAK, AKA ve KKK. Sonraki bölümlerdeki ispatların çoğu bunları aynı biçimde kullanır. İki doğru parçasının ya da iki açının eşit olduğunu ispatlamak için bunları içeren iki üçgen bulun, üçgenlerin eş olduğunu gösterin ve istediğiniz elemanları okuyun.

::: remark rem:cgr-method (Eş üçgenlerle ispat için bir yöntem)
1. Eşit olduğunu ispatlamak istediğiniz iki elemanı içeren iki üçgen bulun. Bunları şekil üzerinde işaretleyin.
2. Köşelerin eşlemesini yazın. İstediğiniz iki eleman karşılıklı elemanlar olmalıdır.
3. KAK, AKA ya da KKK oluşturan üç eşit eleman çifti bulun. Her çift için bir gerekçe verin: verilen, ortak kenar, ters açılar, daha önce ispatlanmış bir teorem.
4. Eşliği köşeleri eşleme sırasıyla yazın ve kuralı belirtin.
5. İstediğiniz elemanları okuyun.
:::

İki üçgenin ortak kenarı kendisine eşittir. Bu basit bilgi, @cor:cgr-isosceles-half içinde olduğu gibi, birçok ispatta üç çiftten birini verir. Sonraki iki örnek @fig:cgr-examples içindeki şekilleri kullanır.

::: figure fig:cgr-examples {fig=s16-cgr-examples width=0.83}
(a) $AB = AD$ ve $CB = CD$ olan bir $ABCD$ deltoidi ve köşegeni $AC$. (b) $AB = AC$ olan bir $ABC$ üçgeni, $AB$ üzerinde $D$ ve $AC$ üzerinde $E$ noktaları ($AD = AE$) ve $BE$ ile $CD$ doğru parçaları.
:::

::: example ex:cgr-kite
@fig:cgr-examples (a) içinde $AB = AD$ ve $CB = CD$'dir. $\angle ABC = \angle ADC$ olduğunu ve $AC$ köşegeninin $\angle BAD$ açısını iki eş açıya ayırdığını ispatlayın.

$\angle ABC$ ve $\angle ADC$ açıları $ABC$ ve $ADC$ üçgenlerinde bulunur. Eşleme $A \to A$, $B \to D$, $C \to C$ olur; böylece $B$ ile $D$ karşılıklıdır.

| İfade | Gerekçe |
| --- | --- |
| 1. $AB = AD$ | verilen |
| 2. $BC = DC$ | verilen |
| 3. $CA = CA$ | aynı doğru parçası |
| 4. $\triangle ABC \cong \triangle ADC$ | KKK, @thm:cgr-sss, 1, 2 ve 3 ile |
| 5. $\angle ABC = \angle ADC$ | 4'ün karşılıklı elemanları |
| 6. $\angle BAC = \angle DAC$ | 4'ün karşılıklı elemanları |

6\. satır, $AC$'nin $\angle BAD$ açısını iki eş açıya ayırdığını söyler. Aynı biçimde $\angle BCA = \angle DCA$ olur, yani $AC$, $\angle BCD$ açısını da iki eş açıya ayırır.
:::

Bir ispat cümlelerle de yazılabilir. Aynı gerekçeleri vermelidir ama adımları birleştirebilir ve numaraları atlayabilir. Sonraki örnek bu biçimi kullanır. Örnekteki üçgenler üst üste biner, bu yüzden onları görmek daha zordur.

::: example ex:cgr-overlap
@fig:cgr-examples (b) içinde $AB = AC$ ve $AD = AE$'dir. $BE = CD$ olduğunu ispatlayın.

$BE$ doğru parçası $ABE$ üçgeninin bir kenarıdır, $CD$ ise $ACD$ üçgeninin bir kenarıdır. Bu iki üçgen üst üste biner ve $A$ köşesindeki açı ikisinde de ortaktır. Eşleme $A \to A$, $B \to C$, $E \to D$ olur; böylece $BE$ kenarı $CD$ kenarına karşılık gelir.

İspat. $ABE$ ve $ACD$ üçgenlerinde, verilenlerden $AB = AC$ ve $AE = AD$ olur. $E$ noktası $AC$ ışını üzerinde, $D$ noktası da $AB$ ışını üzerinde olduğu için $\angle BAE$ açısı $\angle CAD$ açısıdır. Bu açı, iki kenar çiftinin arasında kalır. Bu yüzden KAK kuralı gereği $\triangle ABE \cong \triangle ACD$ olur ve karşılıklı kenarlar olan $BE$ ile $CD$ eşittir.
:::

## İşe yaramayan iki üçlü

Akla iki üçlü daha gelir: iki kenar ile aralarında olmayan bir açı (KKA) ve üç açı (AAA). İkisi de bir eşlik kuralı değildir.

::: pitfall pit:cgr-ssa (KKA bir kural değildir)
İki kenar ve bu kenarların arasında olmayan bir açı, bir üçgeni belirlemez. @fig:cgr-ssa içindeki $ABC$ ve $ABC'$ üçgenlerinde $AB$ kenarı ortak, $A$ köşesindeki açı ortak ve $BC = BC'$ olur. Ama bu üçgenler eş değildir: $AC$ kenarı $AC'$ kenarından daha uzundur. Merkezi $B$, yarıçapı $BC$ olan çember, $A$ noktasından çıkan ışını iki noktada keser ve her nokta bir üçgen verir. Bu yüzden bir ispatta “KKA” kullanamazsınız. KAK kuralını kullanmadan önce açının iki kenarın arasında olduğunu kontrol edin.
:::

::: figure fig:cgr-ssa {fig=s16-cgr-ssa width=0.57}
$ABC$ ve $ABC'$ üçgenlerinin iki kenarı ve bu kenarların arasında olmayan bir açısı aynıdır ama üçgenler eş değildir.
:::

Üç açı da yetmez. S12, Bölüm 6'daki gibi bir üçgeni 2 ölçek çarpanıyla büyütün. Açılar aynı kalır, kenarlar iki katına çıkar; böylece iki üçgenin açıları eşit olur ama üçgenler eş olmaz. Eşit açılar aynı biçimi verir ve Bölüm 6 bu şekillerin benzer olduğunu ispatlar. Bölüm 3, AAK kuralını ispatlar: iki açı ve bu açıların arasında olmayan bir kenar. Bölüm 4, dik üçgenler için DHK kuralını ispatlar: hipotenüs ve bir dik kenar. DHK, işe yarayan bir KKA durumudur, çünkü verilen açı bir dik açıdır.

## Bir resme dayanan ispat

Kurallar doğrudur ve sonraki ispatın her adımı doğru bir kural kullanır. Yine de yanlış bir ifadeyi ispatlar. Uyarının sonunu okumadan önce hatayı bulun.

::: pitfall pit:cgr-all-isosceles (Her üçgen ikizkenardır)
İşte her $ABC$ üçgeninde $AB = AC$ olduğunu söyleyen bir “ispat”. @fig:cgr-all-isosceles (a) içindeki resme bakın. $\angle A$ açısının açıortayı, $BC$'nin orta dikmesini $P$ noktasında kessin. Burada $D$, $BC$'nin orta noktasıdır; $E$ ve $F$ ise $P$ noktasından $AB$ ve $AC$ doğrularına indirilen dikmelerin ayaklarıdır.

1. $AEP$ ve $AFP$ üçgenlerinde $\angle EAP = \angle FAP$ olur, $E$ ve $F$ köşelerinde dik açılar vardır ve $AP$ kenarı ortaktır. AAK ile (Bölüm 3) eştirler, yani $AE = AF$ ve $PE = PF$.
2. $PDB$ ve $PDC$ üçgenlerinde $DB = DC$ olur, $D$ köşesinde dik açılar vardır ve $PD$ kenarı ortaktır. KAK ile eştirler, yani $PB = PC$.
3. $PEB$ ve $PFC$ üçgenlerinde $E$ ve $F$ köşelerinde dik açılar vardır, $PB = PC$ ve $PE = PF$ olur. DHK ile (Bölüm 4) eştirler, yani $EB = FC$.
4. Demek ki $AB = AE + EB = AF + FC = AC$.

Hata resimdedir. Çizim @fig:cgr-all-isosceles (b) içindeki gibi tam doğru yapıldığında $P$ noktası üçgenin dışında kalır. Ayaklardan biri kenarın üzerinde, öbürü kenarın uzantısı üzerinde bulunur. Burada $F$, $A$ ile $C$ arasındadır ama $E$, $B$'nin ötesindedir. Bu yüzden $AC = AF + FC$ olur, fakat $AB = AE - EB$ olur. 1'den 3'e kadar olan adımlar doğrudur, 4. adım yanlıştır. $AB \ne AC$ ise bu her zaman olur. Nedeni çemberlerle ilgilidir: $P$ noktası $A$, $B$ ve $C$ noktalarından geçen çember üzerindedir ve Bölüm 8 bunun araçlarını verir. Bir ispat, hangi noktanın hangi noktalar arasında olduğunu bir şekilden almamalıdır. Her “arasında” iddiası için aksiyomlardan bir gerekçe gerekir.
:::

::: figure fig:cgr-all-isosceles {fig=s16-cgr-all-isosceles width=0.9}
Her üçgenin ikizkenar olduğunu söyleyen yanlış ispat. (a) Şekil, genelde çizildiği gibi, $P$ üçgenin içinde. (b) Aynı çizim tam doğru yapıldığında: $P$ üçgenin dışında, $BC$'nin altındadır; $F$, $AC$ kenarı üzerindedir ve $E$, $AB$ doğrusu üzerinde $B$'nin ötesindedir.
:::

::: check chk:cgr-using
1. @fig:cgr-examples (a) içinde $\triangle ABC \cong \triangle ADC$ olduğunu hangi kural gösterir ve hangi kenar ortaktır?
2. İki üçgende $PQ = XY$, $QR = YZ$ ve $\angle P = \angle X$ olsun. Üçgenlerin eş olduğu sonucuna varabilir misiniz?
3. @pit:cgr-all-isosceles içindeki yanlış ispatta hangi adım yanlıştır ve neden?
:::
