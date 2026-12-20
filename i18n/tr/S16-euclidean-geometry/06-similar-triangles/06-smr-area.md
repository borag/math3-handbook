---
title: Uzunlukların ve alanların oranı
source: content/S16-euclidean-geometry/06-similar-triangles/06-smr-area.md
source_hash: "7fa376c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Genişliği ve yüksekliği iki katına çıkarılarak büyütülen bir fotoğraf için dört kat kâğıt gerekir. Bu kısım aynı kuralı benzer üçgenler için ispatlar: uzunluklar $k$ katına, alanlar ise $k^2$ katına çıkar.

## Yükseklikler ve çevreler

Benzer üçgenlerin kenarları $k$ oranındadır. Üçgenlere ait diğer uzunluklar da kenarları izler.

::: proposition prop:smr-lengths (Karşılıklı uzunluklar)
$\triangle ABC \sim \triangle DEF$ ve $DEF$'nin $ABC$'ye oranı $k$ ise:

(a) $DEF$'nin $D$'den inen yüksekliği, $ABC$'nin $A$'dan inen yüksekliğinin $k$ katıdır;

(b) $DEF$'nin çevresi, $ABC$'nin çevresinin $k$ katıdır.
:::

::: proof
(a) $H$, $A$'dan $BC$ doğrusuna inen yüksekliğin ayağı, $H'$ de $D$'den $EF$ doğrusuna inen yüksekliğin ayağı olsun. $H = B$ ise $B$ açısı dik açıdır, $E$ açısı da dik açıdır ve $H' = E$ olur. O zaman yükseklikler $AB$ ve $DE$'dir ve $DE = k \cdot AB$ olur. Değilse $ABH$ ve $DEH'$ üçgenlerinin $H$ ve $H'$ noktalarındaki açıları diktir. $B$ ve $E$ köşelerindeki açıları eşittir: $H$ ve $H'$, $BC$ ve $EF$ ışınları üzerindeyse bunlar üçgenlerin $B$ ve $E$ açılarıdır; $B$ ve $E$ açıları geniş açıysa bunlar o açıların bütünleridir. @thm:smr-aa gereği $\triangle ABH \sim \triangle DEH'$ olur, dolayısıyla $DH' / AH = DE / AB = k$ bulunur.

(b) $DEF$'nin çevresi $DE + EF + FD = k \cdot AB + k \cdot BC + k \cdot CA = k (AB + BC + CA)$'dır.
:::

Aynısı üçgenlerin kenarortayları ve açıortayları için de geçerlidir (@exr:smr-medians): üçgenin belirlediği her uzunluk $k$ çarpanıyla değişir.

## Alanlar

::: theorem thm:smr-area-ratio (Benzer üçgenlerin alanları)
$\triangle ABC \sim \triangle DEF$ ve $DEF$'nin $ABC$'ye oranı $k$ ise
$$ \frac{\operatorname{area}(DEF)}{\operatorname{area}(ABC)} = k^2 . $$
:::

::: proof
$h$, $ABC$'nin $A$'dan inen yüksekliği olsun. @prop:smr-lengths gereği $DEF$'nin $D$'den inen yüksekliği $kh$'dir ve $EF = k \cdot BC$'dir. Alan formülüyle,
$$ \operatorname{area}(DEF) = \tfrac{1}{2} \cdot EF \cdot kh = \tfrac{1}{2} \cdot k \cdot BC \cdot kh = k^2 \cdot \tfrac{1}{2} \cdot BC \cdot h = k^2 \operatorname{area}(ABC) . $$
:::

@fig:smr-area (a) içindeki resim, $k = 2$ durumunu formülsüz gösterir. Bir üçgenin üç orta tabanı, paralel oldukları kenarların yarısı kadar uzundur (orta nokta teoremi, @thm:pgm-midpoint). Bu yüzden üçgeni 4 üçgene bölerler ve her birinin kenarları bütünün kenarlarının yarısı kadardır. Bu 4 üçgen KKK eşlik kuralıyla eştir, dolayısıyla bütün üçgenin alanı her birinin alanının 4 katıdır.

::: figure fig:smr-area {fig=s16-smr-area width=0.75}
(a) Orta tabanlar bir üçgeni 4 üçgene böler. Her biri bütüne $\tfrac{1}{2}$ oranıyla benzerdir. (b) İki benzer üçgen: taban da yükseklik de $k$ çarpanıyla büyür.
:::

::: example ex:smr-map
$1 : 50\,000$ ölçekli bir haritada üçgen biçimli bir tarla $2\ \text{cm}^2$ alanla çizilmiştir. Gerçek tarlanın çizime oranı $k = 50\,000$'dir, bu yüzden gerçek alan $50\,000^2 \cdot 2\ \text{cm}^2 = 5 \cdot 10^9\ \text{cm}^2$'dir. Bir metrekare $10^4\ \text{cm}^2$ olduğundan bu $500\,000\ \text{m}^2$, yani 50 hektardır. Daha kısa bir yol: haritadaki 1 cm, 500 m'dir. O hâlde haritadaki $1\ \text{cm}^2$, $500 \cdot 500 = 250\,000\ \text{m}^2$ eder ve $2\ \text{cm}^2$, $500\,000\ \text{m}^2$ eder.
:::

::: example ex:smr-half-area
$BC$'ye paralel bir doğru, $ABC$ üçgenini bir $ADE$ üçgenine ve alanı bu üçgeninkine eşit bir yamuğa böler. $D$ nerededir? $ADE$ üçgeni $ABC$'ye benzerdir (@lem:smr-parallel-similar) ve alanı onun yarısıdır, bu yüzden $k^2 = \tfrac{1}{2}$ ve $k = AD / AB = 1/\sqrt{2} \approx 0.707$ olur. $AB = 10$ cm ise $AD \approx 7.07$ cm'dir. Burada $AD : AB$ oranı bir kesir değildir; bu, @rem:smr-not-fractions içindeki durumdur ve temel orantı teoremi yine geçerlidir.
:::

::: pitfall pit:smr-area-not-k (Alanlar k ile değişmez)
Kenarları iki kat uzun olan bir üçgenin alanı iki katı değildir. Taban da yükseklik de iki katına çıkar, bu yüzden alan $2 \cdot 2 = 4$ katına çıkar. Ters yönde, alanı iki katı olan bir üçgenin kenarları iki katı değil, $\sqrt{2} \approx 1.41$ katı uzunluktadır.
:::

::: remark rem:smr-polygons-area (Diğer benzer şekiller)
Her çokgen, bir köşeden çizilen köşegenlerle üçgenlere bölünebilir. İki çokgen $k$ oranıyla benzerse karşılıklı üçgenler de $k$ oranıyla benzerdir. Bu yüzden her alan $k^2$ ile değişir, toplam da öyle. Geometrik cisimler için aynı düşünce $k^3$ verir: ayrıtı iki katı olan bir küp, ilk boyuttaki $2^3 = 8$ küpten oluşur.
:::

::: check chk:smr-area
1. İki benzer üçgenin benzerlik oranı 3'tür. Küçüğünün çevresi 12 cm ve alanı $6\ \text{cm}^2$'dir. Büyüğünün çevresini ve alanını bulun.
2. İki benzer üçgenin alanları $8\ \text{cm}^2$ ve $50\ \text{cm}^2$'dir. Kenarlarının oranı kaçtır?
3. @fig:smr-intercept (a) içinde $AD : DB = 1 : 2$'dir. $ADE$ üçgeninin alanı, $ABC$'nin alanının kaçta kaçıdır? $DBCE$ yamuğununki kaçta kaçıdır?
4. @fig:smr-area (a) içindeki resim neden kuralı yalnızca $k = 2$ için ispatlar?
:::
