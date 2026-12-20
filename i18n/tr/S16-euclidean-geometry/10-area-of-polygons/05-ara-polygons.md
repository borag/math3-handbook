---
title: Herhangi bir çokgenin alanı
source: content/S16-euclidean-geometry/10-area-of-polygons/05-ara-polygons.md
source_hash: "6ee15a0d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her çokgen üçgenlere ayrılabilir ve çokgenin alanı bu üçgenlerin alanlarının toplamıdır. Dışbükey bir çokgen için bu ayırma kolaydır. Girintili bir çokgen için bir akıl yürütme gerekir.

## Dışbükey çokgenler

::: proposition prop:ara-convex (Dışbükey bir çokgenin alanı)
$A_1 A_2 \dots A_n$ dışbükey bir çokgen olsun. $A_1$ köşesinden çizilen köşegenler çokgeni $A_1 A_2 A_3$, $A_1 A_3 A_4$, $\dots$, $A_1 A_{n-1} A_n$ üçgenlerine ayırır. Bu üçgenler çakışmaz (@fig:ara-polygon (a)) ve çokgenin alanı onların alanlarının toplamıdır.
:::

::: proof
@sec:pll-polygons, $3 \le k \le n - 1$ olan her $A_k$ köşesinin $\angle A_2 A_1 A_n$ açısının içinde kaldığını ve $A_1 A_3, \dots, A_1 A_{n-1}$ ışınlarının sırayla birbirini izlediğini göstermişti. Bu yüzden üçgenler ardışık ışınlar arasındaki açılarda yer alır. Bu açıların ortak bir iç noktası yoktur ve üçgenler çokgeni tamamen doldurur. Aksiyom 7 (c) onların alanlarını toplar.
:::

::: figure fig:ara-polygon {fig=s16-ara-polygon width=0.8}
(a) Bir köşeden çizilen köşegenler dışbükey bir altıgeni 4 üçgene ayırır. (b) Girintili bir çokgen, içinde kalan köşegenlerle üçgenlere ayrılmıştır.
:::

İkinci bir yol daha var. Dışbükey çokgenin içindeki bir $O$ noktası bütün köşelere birleştirilirse çokgen, her kenarda bir tane olmak üzere $n$ üçgene ayrılır: $O A_1 A_2$, $O A_2 A_3$, $\dots$, $O A_n A_1$. $O$ noktası bütün kenarlara eşit uzaklıktaysa bu ayırma kısa bir formül verir.

::: proposition prop:ara-inradius (Bütün kenarlara eşit uzaklıktaki bir nokta)
Dışbükey bir çokgenin içindeki bir $O$ noktasının bütün kenarların doğrularına uzaklığı aynı $r$ ise ve çokgenin çevre uzunluğu $p$ ise çokgenin alanı $\tfrac12 p r$ olur.
:::

::: proof
Her $O A_k A_{k+1}$ üçgeninin tabanı $A_k A_{k+1}$, yüksekliği $r$'dir. $\tfrac12 \cdot A_k A_{k+1} \cdot r$ alanlarını bütün kenarlar üzerinden toplayın. Tabanların toplamı $p$'dir.
:::

Bölüm 9, her üçgenin böyle bir noktası olduğunu gösterir: iç teğet çemberin merkezi (@thm:ctr-incentre). Üçgen için formül, yarı çevre $s$ ile $\operatorname{area}(ABC) = rs$ biçimindedir (@sec:ctr-incentre). Her düzgün çokgenin de böyle bir noktası vardır: merkezi. Kenarı $a$ olan bir karede merkez için $r = \tfrac12 a$ olur ve formül $\tfrac12 \cdot 4a \cdot \tfrac12 a = a^2$ verir.

## İçe göçük yeri olan çokgenler

::: remark rem:ara-diagonal (Her çokgen üçgenlere ayrılabilir)
Kenarları birbirini kesmeyen her çokgenin, içinde kalan köşegenlerle üçgenlere ayrılabileceğinin ispatının bir taslağı şöyledir. İçinde kalan böyle bir köşegeni bulmak yeter. Çünkü çokgenin içindeki bir köşegen onu daha az köşeli iki çokgene ayırır ve bu işlemi tekrarlayabiliriz. İç açısı $180^\circ$'den küçük olan bir $V$ köşesi alın. Bir çizimdeki en alçak köşe bu iş için uygundur. $U$ ve $W$ onun komşuları olsun. $UVW$ üçgeninin içinde başka köşe yoksa $UW$, çokgenin içinde kalan bir köşegendir. Varsa, $UW$ doğrusuna en uzak olanı alın, ona $X$ deyin. O zaman $VX$ çokgenin içinde kalan bir köşegendir. $n$ köşeli bir çokgen bu yolla @fig:ara-polygon (b) içindeki gibi $n - 2$ üçgene ayrılır. 1975'te Gary Meisters ilgili bir ispat verdi: en az dört köşeli her çokgenin bir “kulağı” vardır. Bu, iki komşusu çokgenin içindeki bir köşegenle birleştirilebilen bir köşedir [@meisters1975].
:::

Demek ki her çokgenin bir alanı vardır ve bu alanı üçgenlere yapılan herhangi bir ayırmadan hesaplayabiliriz. Uygulamada çoğu zaman başka bir yol daha hızlıdır: çokgeni bir dikdörtgenin içine yerleştirin ve dışarıda kalan parçaları çıkarın.

::: example ex:ara-coordinates (Kareli zeminde bir çokgen)
Köşeleri santimetre cinsinden $(1, 0)$, $(5, 1)$, $(6, 4)$, $(3, 6)$ ve $(0, 3)$ olan beşgen, köşeleri $(0, 0)$ ve $(6, 6)$ olan, alanı 36 olan karenin içinde yer alır (@fig:ara-coordinates). Karenin beşgenin dışında kalan kısmı, kareli zeminin doğrultularında altı parçaya ayrılır. $(0, 0)$ köşesinde dik kenarları $1$ ve $3$ olan bir dik üçgen vardır. $(5, 1)$ köşesinin yanında dik kenarları $4$ ve $1$ olan ve dik kenarları $1$ ve $3$ olan dik üçgenler ile bunların arasındaki birim kare vardır. $(6, 6)$ köşesinde dik kenarları $2$ ve $3$ olan bir dik üçgen, $(0, 6)$ köşesinde ise dik kenarları $3$ ve $3$ olan bir dik üçgen vardır. Alanları toplamı $1.5 + 2 + 1.5 + 1 + 3 + 4.5 = 13.5$ eder. @prop:ara-parts uyarınca beşgenin alanı $36 - 13.5 = 22.5$ cm²'dir.
:::

::: figure fig:ara-coordinates {fig=s16-ara-coordinates width=0.42}
Kenarı 6 olan karenin içindeki beşgen. Beşgenin dışında kalan altı boyalı parçanın alanı 13.5'tir, bu yüzden beşgenin alanı $36 - 13.5 = 22.5$'tir.
:::

::: remark rem:ara-safe (Aksiyom 7 güvenli mi?)
@sec:ara-axioms, bir bölgenin iki farklı ayrımının iki farklı toplam verip veremeyeceğini sormuştu. Verebilselerdi hiçbir alan fonksiyonu olamazdı ve Aksiyom 7, Aksiyom 1 ile 6 arasındakilerle çelişirdi. Çelişmez. David Hilbert, *Geometrinin Temelleri* adlı kitabında, bir çokgenin üçgenlere her ayrılışında üçgenler üzerinden alınan $\tfrac12 \cdot \text{taban} \cdot \text{yükseklik}$ toplamının aynı olduğunu ispatladı [@hilbert1902]. Koordinatlarla, alanı doğrudan köşelerden veren bir formül vardır ve @exr:ara-shoelace bunu bir üçgen için ispatlar. Bu yüzden aksiyoma güvenebiliriz: aksiyom, var olan bir sayıyı anlatır.
:::

::: check chk:ara-polygons
1. Bir köşeden çizilen köşegenler dışbükey bir sekizgeni kaç üçgene ayırır?
2. Dışbükey bir çokgenin çevre uzunluğu 30 cm'dir ve içindeki bir noktanın her kenara uzaklığı 4 cm'dir. Çokgenin alanı kaçtır?
3. Köşeleri $(0, 0)$, $(4, 0)$, $(4, 3)$ ve $(1, 4)$ olan dörtgenin alanını bulun.
:::
