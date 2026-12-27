---
title: Düşey ve yatay değişim
source: content/S14-linear-functions/02-how-steep/01-slp-rise-run.md
source_hash: "4bc44b01"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir karınca bir ızgara üzerinde $P = (1, 2)$ noktasından $Q = (5, 4)$ noktasına yürüyor. Yolculuğunu iki parçada anlatabiliriz. Önce sağa doğru 4 birim gider: birinci koordinat 1'den 5'e çıkar. Sonra yukarı doğru 2 birim gider: ikinci koordinat 2'den 4'e çıkar. @fig:slp-rise-run bu iki parçayı, $PQ$ doğru parçasının altındaki bir dik üçgenin dik kenarları olarak gösteriyor.

::: figure fig:slp-rise-run {fig=s14-slp-rise-run width=0.6}
$P = (1, 2)$ noktasından $Q = (5, 4)$ noktasına. Renkli üçgenin yatay dik kenarı yatay değişimdir: 4. Düşey dik kenarı düşey değişimdir: 2. $P$'den $Q$'ya eğim $2 \div 4 = \tfrac{1}{2}$'dir.
:::

Karınca 4 birim ilerlerken 2 birim yükseliyor, yani her birim ilerleyişte $\tfrac{1}{2}$ birim yükseliyor. Bölümün başındaki rampalarda olduğu gibi, bu [[unit-rate|birim oran]] yolun ne kadar dik olduğunu ölçer. Bu kısımda üç sayıya ad vereceğiz.

## Düşey değişim, yatay değişim ve eğim

Yatay ve düşey değişimler, koordinatların farklarıdır. Bunların negatif olmasına izin veririz, böylece yönü de söylerler.

::: definition def:slp-rise-run (Düşey ve yatay değişim) {lean="none: the school names for the differences of the coordinates of two points; Mathlib writes them as q.1 - p.1 and q.2 - p.2"}
$P = (x_1, y_1)$ ve $Q = (x_2, y_2)$ koordinat düzleminin iki noktası olsun. $P$'den $Q$'ya **yatay değişim**, birinci koordinatın değişimidir: $x_2 - x_1$. $P$'den $Q$'ya **düşey değişim**, ikinci koordinatın değişimidir: $y_2 - y_1$. Düşey değişime dikey değişim de denir.
:::

Harflerin altındaki küçük sayılar etikettir. $P$ noktasının koordinatları $x_1$ ve $y_1$, $Q$ noktasının koordinatları $x_2$ ve $y_2$'dir. $x_1$'i “x bir”, $x_2$'yi “x iki” diye okuruz.

Pozitif yatay değişim sağa gittiğimiz, negatif yatay değişim sola gittiğimiz anlamına gelir. Pozitif düşey değişim yukarı gittiğimiz, negatif düşey değişim aşağı gittiğimiz anlamına gelir. 0 olan düşey değişim, iki noktanın aynı yükseklikte olduğunu söyler.

::: definition def:slp-slope (İki nokta arasında eğim) {lean="none: the quotient of the rise by the run; Mathlib has slope f a b for a function f, and the school form for two points is the same quotient"}
$P = (x_1, y_1)$ ve $Q = (x_2, y_2)$, $x_1 \neq x_2$ olan iki nokta olsun. $P$'den $Q$'ya **eğim**, düşey değişimin yatay değişime bölümüdür:
$$\text{eğim} = \frac{\text{düşey değişim}}{\text{yatay değişim}} = \frac{y_2 - y_1}{x_2 - x_1}.$$
:::

Eğim, yatay değişimin her birimi için düşey değişimdir. Eğim $\tfrac{1}{2}$ olduğunda yol, her birim ilerleyişte $\tfrac{1}{2}$ birim yükselir. Eğim $-3$ olduğunda yol, her birim ilerleyişte 3 birim alçalır.

$x_1 \neq x_2$ olması gerekir, çünkü 0'a bölemeyiz. İki noktanın birinci koordinatı aynıysa biri diğerinin tam yukarısındadır. Yatay değişim 0'dır ve birinden diğerine eğim tanımsızdır.

::: example ex:slp-first (Koordinatlardan eğimler)
1. $(1, 2)$ noktasından $(5, 4)$ noktasına: yatay değişim $5 - 1 = 4$, düşey değişim $4 - 2 = 2$'dir. Eğim $\tfrac{2}{4} = \tfrac{1}{2}$'dir.
2. $(0, 3)$ noktasından $(2, -1)$ noktasına: yatay değişim $2 - 0 = 2$, düşey değişim $(-1) - 3 = -4$'tür. Eğim $\tfrac{-4}{2} = -2$'dir. Yol sağa doğru aşağı iner.
3. $(-2, 5)$ noktasından $(4, 5)$ noktasına: yatay değişim $4 - (-2) = 6$, düşey değişim $5 - 5 = 0$'dır. Eğim $\tfrac{0}{6} = 0$'dır. Yol düzdür.
4. $(3, -1)$ noktasından $(3, 6)$ noktasına: yatay değişim $3 - 3 = 0$'dır. Eğim tanımsızdır, çünkü yol dosdoğru yukarı gider.
:::

Son durum, tanıma uymayan bir örnektir. Dosdoğru yukarı giden bir yol, bir yolun olabileceği en dik yoldur ama 0'a bölüm bir sayı vermez. Bu yüzden onun eğimi tanımsızdır deriz. Eğiminin 0 olduğunu söylemek yanlıştır. 0 eğimi, 3. durumdaki düz yola aittir.

## İki noktanın sırası

$P$'den $Q$'ya ya da $Q$'dan $P$'ye yürüyebiliriz. Yatay ve düşey değişimlerin işaretleri değişir. Eğim değişir mi?

::: proposition prop:slp-order (Sıra önemli değildir)
$P$ ve $Q$, birinci koordinatları farklı iki nokta olsun. $P$'den $Q$'ya eğim, $Q$'dan $P$'ye eğime eşittir.
:::

::: proof
$P = (x_1, y_1)$ ve $Q = (x_2, y_2)$ olsun. $Q$'dan $P$'ye yatay değişim $x_1 - x_2 = -(x_2 - x_1)$, düşey değişim $y_1 - y_2 = -(y_2 - y_1)$'dir. Yani hem yatay hem düşey değişim, $P$'den $Q$'ya olanların ters işaretlisidir. Bir sayıyı bir sayıya böler ve ikisinin de işaretini değiştirirsek bölüm değişmez: $\frac{-a}{-c} = \frac{a}{c}$. Dolayısıyla iki eğim eşittir.
:::

Böylece $P$ ile $Q$ arasındaki eğimden, hangi sırayla olursa olsun söz edebiliriz. @fig:slp-rise-run içinde karınca $Q$'dan $P$'ye geri yürürse yatay değişim $-4$, düşey değişim $-2$ olur ve eğim yine $\frac{-2}{-4} = \tfrac{1}{2}$'dir. İki işaret bize karıncanın sola ve aşağı gittiğini söyler. Eğim yolun ne kadar dik olduğunu söyler ve bu, yürüyüşün yönüne bağlı değildir.

Yapmamamız gereken şey, noktaları kesrin payında bir sırayla, paydasında öbür sırayla almaktır. $\frac{y_2 - y_1}{x_1 - x_2}$ bölümünün işareti yanlıştır. İki farkı da aynı başlangıç noktasından alın.

::: example ex:slp-method (Bir eğimi adım adım bulmak)
$A = (-3, 4)$ ve $B = (5, -2)$ arasındaki eğimi bulun.

Adım 1. Başlangıç noktasını seçin. $A$'dan başlıyoruz, yani $x_1 = -3$, $y_1 = 4$, $x_2 = 5$ ve $y_2 = -2$.

Adım 2. Yatay değişimi bulun: $x_2 - x_1 = 5 - (-3) = 8$.

Adım 3. Düşey değişimi bulun: $y_2 - y_1 = (-2) - 4 = -6$.

Adım 4. Bölün ve sadeleştirin: $\frac{-6}{8} = -\tfrac{3}{4}$.

Adım 5. Öbür sırayla kontrol edin. $B$'den $A$'ya yatay değişim $(-3) - 5 = -8$, düşey değişim $4 - (-2) = 6$'dır. Eğim $\frac{6}{-8} = -\tfrac{3}{4}$'tür. İki cevap aynıdır. $A$'dan $B$'ye giden yol, her birim ilerleyişte $\tfrac{3}{4}$ birim alçalır.
:::

## Rampalara dönüş

Şimdi başlangıçtaki iki rampayı yeni sözcüklerle karşılaştırabiliriz. Her rampanın ayağını orijine koyun. A rampası $(0, 0)$ noktasından $(5, 2)$ noktasına gider, yani yatay değişimi 5, düşey değişimi 2, eğimi $\tfrac{2}{5}$'dir. B rampası $(0, 0)$ noktasından $(8, 3)$ noktasına gider, yani eğimi $\tfrac{3}{8}$'tür.

İki kesri karşılaştırmak için onları ortak payda 40 ile yazın: $\tfrac{2}{5} = \tfrac{16}{40}$ ve $\tfrac{3}{8} = \tfrac{15}{40}$. Demek ki A rampasının eğimi daha büyüktür. Az farkla daha diktir. Birçok ülkede tekerlekli sandalye rampasının eğimi en çok $\tfrac{1}{12}$ olmalıdır. İki rampa da bu kurala göre fazlasıyla diktir. 2 m yükselen ve eğimi $\tfrac{1}{12}$ olan bir rampanın yatay değişimi 24 m olmalıdır.

Günlük hayatta bir yolun eğimi çoğu zaman yüzde olarak verilir. $\%8$ yazan bir tabela, yolun yatayda her 100 m için 8 m yükseldiğini söyler: eğim $\tfrac{8}{100} = 0.08$ olur. Eğimi $\tfrac{1}{12}$ olan bir rampanın yüzde eğimi yaklaşık $\%8$'dir.

::: pitfall pit:slp-swap (Yatay değişim bölü düşey değişim)
Mai, $(1, 2)$ noktasından $(5, 4)$ noktasına eğimi $\frac{5 - 1}{4 - 2} = 2$ diye buluyor. Yatay değişimi düşey değişime bölmüş. Onun sayısı, yolun yukarı doğru her birim için yatayda 2 birim gittiğini söyler. Bu, eğim değildir. Eğimde ikinci koordinatın değişimi her zaman kesrin payına yazılır: yukarı ve aşağı hareket paya, yatay hareket paydaya. Hızlı bir kontrol, eğimi 1 ile karşılaştırmaktır. @fig:slp-rise-run içindeki yol, eğimi 1 olan bir yoldan daha az diktir, bu yüzden eğimi 1'den küçük olmalıdır.
:::

::: check chk:slp-rise-run
1. $(2, 1)$ noktasından $(6, 9)$ noktasına yatay değişimi, düşey değişimi ve eğimi bulun.
2. $(-1, 3)$ ile $(3, -5)$ arasındaki eğimi bulun. Sonra noktaları öbür sırayla alarak yeniden bulun.
3. Şu noktalardan hangi ikisi arasında eğim tanımsızdır: $(4, 2)$, $(4, -7)$, $(0, 2)$? Hangi ikisi arasında eğim 0'dır?
4. Bir yol 400 m ilerleyişte 30 m yükseliyor. Eğimini kesir olarak ve yüzde olarak bulun.
:::
