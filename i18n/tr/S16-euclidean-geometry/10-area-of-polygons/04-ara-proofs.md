---
title: Alanlarla ispatlar
source: content/S16-euclidean-geometry/10-area-of-polygons/04-ara-proofs.md
source_hash: "45a33908"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Alan, ispatlar için bir araçtır; alandan söz etmeyen teoremler için de. @cor:ara-heights içindeki fikir tipiktir: bir alanı iki yolla hesaplayın ve karşılaştırın. Bu kısım daha fazla örnek veriyor.

## Kenarortaylar ve ortak yükseklikler

::: proposition prop:ara-median (Kenarortay alanı ikiye böler)
$M$, $ABC$ üçgeninin $BC$ kenarının orta noktası olsun. O zaman $AM$ kenarortayı üçgeni alanları eşit iki üçgene ayırır.
:::

::: proof
$ABM$ ve $AMC$ üçgenlerinin tabanları $BC$ doğrusu üzerindeki $BM$ ve $MC$'dir ve ortak bir tepeleri vardır: $A$. Bu yüzden yükseklikleri aynıdır; bu yükseklik $h$, $A$'dan $BC$ doğrusuna olan uzaklıktır. $BM = MC$ olduğundan @thm:ara-triangle şunu verir: $\operatorname{area}(ABM) = \tfrac12 \cdot BM \cdot h = \tfrac12 \cdot MC \cdot h = \operatorname{area}(AMC)$.
:::

@fig:ara-median (a) içinde görüldüğü gibi, iki yarı genel olarak eş değildir. Alanların eşit olması için eşlik gerekmez. Aynı biçimde üç kenarortay bir üçgeni alanları eşit altı üçgene ayırır (@exr:ctr-six-triangles).

::: figure fig:ara-median {fig=s16-ara-median width=0.95}
(a) $AM$ kenarortayı üçgeni, alanları eşit ama eş olmayan iki yarıya ayırır. (b) $ADE$ ve $ABC$ üçgenleri $A$ köşesindeki açıyı paylaşır. (c) Bir eşkenar üçgenin içindeki $P$ noktası ve üç kenara olan uzaklıkları.
:::

@prop:ara-median ispatı, Bölüm 6'daki @lem:smr-same-height lemmasının özel bir hâlidir: ortak tepesi olan ve tabanları bir doğru üzerinde bulunan üçgenlerin alanları, tabanlarının oranındadır. Bu lemma üçgen formülünü kullandı ve formül artık Aksiyom 7'ye dayanıyor. Onunla iki adım, ortak açısı olan üçgenler için bir kural verir.

::: proposition prop:ara-common-angle (Ortak açılı üçgenler)
$D$, $AB$ ışınının; $E$ de $AC$ ışınının $A$'dan farklı birer noktası olsun. O zaman
$$ \frac{\operatorname{area}(ADE)}{\operatorname{area}(ABC)} = \frac{AD \cdot AE}{AB \cdot AC} . $$
:::

::: proof
@fig:ara-median (b) içindeki resme bakın. $ADE$ ve $ABE$ üçgenlerinin ortak tepesi $E$'dir ve tabanları $AB$ doğrusu üzerindeki $AD$ ve $AB$'dir. $ABE$ ve $ABC$ üçgenlerinin ortak tepesi $B$'dir ve tabanları $AC$ doğrusu üzerindeki $AE$ ve $AC$'dir. @lem:smr-same-height gereği,
$$ \frac{\operatorname{area}(ADE)}{\operatorname{area}(ABE)} = \frac{AD}{AB} , \qquad \frac{\operatorname{area}(ABE)}{\operatorname{area}(ABC)} = \frac{AE}{AC} . $$
İki eşitliği çarpın. $ABE$ alanı sadeleşir.
:::

::: example ex:ara-parallelogram-four (Dört eşit üçgen)
$ABCD$ paralelkenarının köşegenleri, her birinin orta noktası olan $O$ noktasında kesişir (@thm:pgm-properties). $ABC$ üçgeninde $BO$ doğru parçası bir kenarortaydır, bu yüzden $\operatorname{area}(ABO) = \operatorname{area}(CBO)$. Aynı biçimde $BCD$ üçgeninin $CO$ kenarortayı ve $CDA$ üçgeninin $DO$ kenarortayı $\operatorname{area}(BCO) = \operatorname{area}(DCO)$ ve $\operatorname{area}(CDO) = \operatorname{area}(ADO)$ eşitliklerini verir. Böylece köşegenler paralelkenarı alanları eşit dört üçgene ayırır ve her biri bütünün dörtte biridir.
:::

## Uzaklıkların toplamı

::: proposition prop:ara-viviani (Viviani teoremi)
Bir eşkenar üçgenin içindeki her $P$ noktası için, $P$'nin üç kenara olan uzaklıklarının toplamı üçgenin yüksekliğine eşittir.
:::

::: proof
$ABC$ üçgeninin kenarı $s$, yüksekliği $h$ olsun; $x$, $y$ ve $z$ de $P$'nin $BC$, $CA$ ve $AB$ doğrularına olan uzaklıkları olsun (@fig:ara-median (c)). $PA$, $PB$ ve $PC$ doğru parçaları üçgeni, çakışmayan $PBC$, $PCA$ ve $PAB$ üçgenlerine ayırır. Her birinin tabanı $ABC$'nin bir kenarıdır ve uzunluğu $s$'dir. Aksiyom 7 (c) ve @thm:ara-triangle gereği,
$$ \tfrac12 sh = \operatorname{area}(ABC) = \tfrac12 sx + \tfrac12 sy + \tfrac12 sz = \tfrac12 s (x + y + z) . $$
$\tfrac12 s$ ile bölün.
:::

Vincenzo Viviani, Galileo'nun öğrencisiydi. İspat, teoremin söylediğinden fazlasını gösterir. Üçgen eşkenar değilse ama nokta içindeyse, aynı hesap kenarları $a$, $b$, $c$ olmak üzere $a x + b y + c z = 2 \operatorname{area}(ABC)$ eşitliğini verir.

## Yine benzer üçgenler

@sec:ara-formulas kısmından sonra Bölüm 6 ve 7'nin sonuçları yeniden kullanılabilir. Onlarla alanlar uzunluk verir.

::: example ex:ara-half-area (Üçgeni ikiye bölen bir kesim)
$ABC$ üçgeninin $BC$ kenarına paralel bir doğru, $AB$'yi $D$'de, $AC$'yi $E$'de keser. $ADE$ üçgeninin alanının $ABC$'nin alanının yarısı olması için $D$ nerede olmalıdır? $ADE$ ve $ABC$ üçgenleri @lem:smr-parallel-similar gereği $k = AD / AB$ oranıyla benzerdir. @thm:smr-area-ratio gereği alan oranı $k^2$'dir. Böylece $k^2 = \tfrac12$ ve $AD = AB / \sqrt2 \approx 0.707 \cdot AB$ bulunur. Orta noktada değildir: orta taban alanın yalnızca dörtte birini keser. @prop:ara-common-angle, $AE / AC = AD / AB = k$ ile aynı cevabı verir.
:::

::: remark rem:ara-pythagoras (Alanlarla Pisagor bağıntısı, bir kez daha)
Dik kenarları $a$ ve $b$, hipotenüsü $c$ olan bir dik üçgenin dört kopyasını, @fig:pyt-garfield (b) içindeki gibi kenarı $a + b$ olan bir kareye yerleştirin. Üçgenin iki dar açısının toplamı $90^\circ$'dir (@thm:pll-angle-sum), bu yüzden dört hipotenüs, dört dik açılı ve dört kenarı $c$ olan bir dörtgen oluşturur: bir kare. Aksiyom 7 (c) ve (d) ile @thm:ara-triangle şunu verir: $(a + b)^2 = 4 \cdot \tfrac12 ab + c^2$, dolayısıyla $a^2 + b^2 = c^2$. S12'de bu ispat, resimlerden alınan alan bilgilerine dayanıyordu. Şimdi her adım aksiyomlara dayanıyor ve Öklid'in @thm:pyt-euclid ispatı da aynı biçimde onlara dayanıyor.
:::

::: check chk:ara-proofs
1. Bir üçgenin alanı 30 cm²'dir. Bir kenarortayın ayırdığı iki üçgenin alanları kaçtır?
2. $ABC$ üçgeninde $D$ noktası $AB$ üzerindedir ve $AD = \tfrac13 AB$'dir; $E$ ise $AC$'nin orta noktasıdır. $\operatorname{area}(ADE)$, $\operatorname{area}(ABC)$'nin kaçta kaçıdır?
3. Bir eşkenar üçgenin yüksekliği 9 cm'dir. İçindeki bir noktanın iki kenara uzaklıkları 2 cm ve 3 cm'dir. Üçüncü kenara uzaklığı kaçtır?
:::
