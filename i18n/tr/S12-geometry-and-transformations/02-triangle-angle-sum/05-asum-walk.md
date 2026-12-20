---
title: Bir çokgenin çevresinde yürümek
source: content/S12-geometry-and-transformations/02-triangle-angle-sum/05-asum-walk.md
source_hash: "18b69020"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai, dışbükey bir beşgen biçimindeki bir parkın çevresinde bir tur yürüyor. Her köşede sola dönüyor ve bir sonraki kenar boyunca yürüyor. Başlangıç noktasına döndüğünde, başladığı yöne bakıyor. Toplam ne kadar dönmüştür?

## Bir çokgenin dış açıları

Dışbükey bir çokgenin her köşesinde bir kenarı köşenin ötesine uzatın. Uzantı ile bir sonraki kenar arasındaki açı, çokgenin o köşedeki dış açısıdır. Bir üçgen için @def:asum-exterior içinde de böyledir. Çokgenin çevresinde yürürken bir köşedeki dış açı, orada döndüğünüz açıdır.

Her köşede iç açı ile dış açı bir doğru üzerinde yan yana durur, bu yüzden bütünler açılardır.

::: theorem thm:asum-exterior-sum (Bir çokgenin dış açıları)
Dışbükey bir çokgenin her köşesinden bir dış açı alın. Bu dış açıların toplamı $360^\circ$ olur.
:::

::: proof
Çokgenin $n$ kenarı olsun. $n$ köşenin her birinde iç açı ile dış açının toplamı $180^\circ$ eder. Bu yüzden bütün iç ve dış açıların toplamı $n \times 180^\circ$ olur. @thm:asum-polygon-sum gereği iç açıların toplamı $(n - 2) \times 180^\circ$ eder. Bu yüzden dış açıların toplamı
$$n \times 180^\circ - (n - 2) \times 180^\circ = 2 \times 180^\circ = 360^\circ.$$
:::

Cevap $n$'ye bağlı değildir. Bu, @fig:asum-walk içinde gösterildiği gibi Mai'nin yürüyüşündeki dönüştür. Her köşede dış açı kadar döner. Sonunda bir tam dönüşten sonra yeniden ilk yöne bakar. (b)'de beş dış açı tek bir noktaya taşınmıştır ve tam dönüşü doldururlar.

::: figure fig:asum-walk {fig=s12-asum-walk width=0.9}
(a) Bir beşgenin çevresinde yürüyüş. Her köşede dış açı kadar sola dönülür. (b) Tek bir noktaya taşınan beş dönüş, $360^\circ$'lik bir tam dönüş oluşturur.
:::

## Yine düzgün çokgenler

Düzgün bir çokgenin $n$ dış açısı eşittir, çünkü iç açıları eşittir. Bu yüzden her dış açı $360^\circ \div n$, her iç açı $180^\circ - 360^\circ \div n$ olur. İç açıya giden en hızlı yol çoğu zaman budur.

::: example ex:asum-twenty (20 kenarlı düzgün çokgen)
Her dış açı $360^\circ \div 20 = 18^\circ$ olur. Bu yüzden her iç açı $180^\circ - 18^\circ = 162^\circ$ eder. @cor:asum-regular-angle ile aynı açı $18 \times 180^\circ \div 20 = 162^\circ$ bulunur.
:::

::: example ex:asum-robot (Bir robot altıgen çiziyor)
Kalemli küçük bir robot ileri gider ve sola döner. Kenarları $10$ cm olan düzgün bir altıgen çizmek için altı kez şunu tekrarlar: “$10$ cm ileri git, $60^\circ$ sola dön”. Dönüş, dış açı olan $360^\circ \div 6 = 60^\circ$ kadardır; $120^\circ$'lik iç açı kadar değildir. $120^\circ$'lik dönüşlerle robot bir eşkenar üçgen çizer ve üçgenin çevresinde iki kez dolaşır.
:::

## Zemindeki karolar

Bir zemin, tek bir düzgün çokgenden yapılmış karolarla, boşluk ve çakışma olmadan kaplanıyor. Karoların köşeleri bir noktada buluştuğunda açıları tam dönüşü doldurur. Yani eşit $k$ tane $\alpha$ açısı için $k\alpha = 360^\circ$ olur.

::: proposition prop:asum-three-tilings (Üç düzgün karo)
Tek bir düzgün çokgenin kopyaları, bir noktanın çevresindeki yeri boşluk ve çakışma olmadan yalnızca eşkenar üçgen, kare ve düzgün altıgen için doldurabilir.
:::

::: proof
$n$ kenarlı düzgün bir çokgenin $k$ kopyası bir noktada buluşsun ve her birinin iç açısı $\alpha$ olsun. O zaman $k\alpha = 360^\circ$ olur. Düzgün bir çokgenin her iç açısı en az $60^\circ$ ve $180^\circ$'den küçüktür. Bu yüzden $k$ en çok 6, en az 3 olur. Dört sayıyı da deneriz.

- $k = 3$: $\alpha = 120^\circ$. Dış açı $60^\circ = 360^\circ \div 6$ olduğundan $n = 6$ olur, yani altıgen.
- $k = 4$: $\alpha = 90^\circ$, dış açı $90^\circ$ ve $n = 4$ olur, yani kare.
- $k = 5$: $\alpha = 72^\circ$. Dış açı $108^\circ$ olur ve $360 \div 108$ bir doğal sayı değildir. Hiçbir düzgün çokgenin bu açısı yoktur.
- $k = 6$: $\alpha = 60^\circ$, dış açı $120^\circ$ ve $n = 3$ olur, yani üçgen.
:::

@fig:asum-tiles üç zemini gösteriyor. Arılar peteklerini altıgen biçimli gözlerle yapar.

::: figure fig:asum-tiles {fig=s12-asum-tiles width=0.95}
Tek düzgün karoyla yapılan üç zemin: her noktada 6 üçgen, 4 kare ya da 3 altıgen.
:::

Bir noktada üç düzgün beşgen $3 \times 108^\circ = 324^\circ$ eder ve $36^\circ$'lik bir boşluk bırakır. Dördüncü bir beşgen bu boşluğa sığmaz, çünkü $4 \times 108^\circ = 432^\circ$ bir tam dönüşten fazladır. @fig:asum-pentagons boşluğu gösteriyor.

::: figure fig:asum-pentagons {fig=s12-asum-pentagons width=0.85}
(a) Bir noktada üç düzgün beşgen $36^\circ$'lik bir boşluk bırakır. (b) İki düzgün sekizgen ve bir kare bir noktanın çevresini doldurur: $135^\circ + 135^\circ + 90^\circ = 360^\circ$.
:::

İki çeşit karoyla daha fazla zemin mümkündür. İki düzgün sekizgen ve bir kare, @fig:asum-pentagons (b)'deki gibi bir noktayı doldurur. Mutfaklardaki ve salonlardaki birçok eski zemin bu desendedir.

::: check chk:asum-walk
1. 12 kenarlı düzgün bir çokgenin her dış açısını ve her iç açısını bulun.
2. Düzgün bir çokgenin her dış açısı $24^\circ$'dir. Kaç kenarı vardır?
3. Bir robot “$5$ cm ileri git, $45^\circ$ sola dön” adımlarını tekrarlıyor. Hangi şekli çizer?
4. Düzgün bir altıgen, iki kare ve bir eşkenar üçgen bir noktanın çevresindeki yeri doldurur mu?
:::
