---
title: Küp kompleksleri
source: content/G17-geometric-group-theory/11-cube-complexes/02-spcc-cubes.md
source_hash: "b3723514"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:spcc-cube-complex (Küp kompleksi)
Aşağıdaki özellikleri olan bağlantılı bir $X$ hücre kompleksine **küp kompleksi** (cube complex) denir. Her $n$-hücre, $[0, 1]^n$ küpünün bir kopyasıdır. $n$-hücrenin yapıştırma dönüşümü, hücrenin $2n$ yüzünün her birini bir izometriyle bir $[0, 1]^{n-1}$ küpünün üzerine gönderir, ardından bir $(n-1)$-hücrenin $X$'e giden dönüşümünü uygular. Hücrelerin boyutları sınırlıdır.
:::

Hücrelerin boyutlarının en büyüğü $X$'in boyutudur. İki noktanın uzaklığı, Kısım 9.4'teki gibi, sonlu sayıda doğru parçasından oluşan yolların uzunluklarının infimumudur. O zaman $X$ bir tam jeodezik uzaydır [@bridsonhaefliger1999, Teorem I.7.50]. Boyutu en çok $2$ olan ve bütün ayrıtları karelerde bulunan bir küp kompleksi, Bölüm 9'daki gibi bir çokgenler kompleksidir ve ona *kare kompleksi* deriz.

Aynı küpün iki yüzü birbirine yapıştırılabilir. Örneğin bir simit, karşılıklı kenarları yapıştırılmış bir karedir. Bir çizge, boyutu $1$ olan bir küp kompleksidir.

## Linkler ve bayraklar

$x$, $X$'in bir köşesi olsun. $n \geq 1$ olmak üzere, bir $n$-küpün $x$'teki her köşesi $n$ köşeli bir simpleks verir. Küpün bu köşedeki her ayrıtı için simpleksin bir köşesi vardır. $X$ küplerden nasıl yapıştırılıyorsa, $\operatorname{lk}(x)$ *linki* de bu simplekslerden öyle yapıştırılır. Linkin köşeleri, $X$'in $x$'te başlayan yönlü ayrıtlarıdır. $x$'teki bir ilmek bunlardan iki tane verir. Boyut $2$ iken bu, @def:catz-link içindeki çizgedir ve çizgenin her ayrıtının uzunluğu $\frac\pi2$'dir.

Bir linkte, köşelerinin hepsi farklı olmayan bir simpleks ya da köşeleri aynı olan iki simpleks bulunabilir. Sonraki tanım ikisini de dışlar.

::: definition def:spcc-flag (Bayrak kompleksi)
Bir simpleksel komplekste, ikişer ikişer ayrıtlarla birleştirilmiş köşelerden oluşan her sonlu küme bir simpleksin köşelerinin kümesi ise bu komplekse **bayrak kompleksi** (flag complex) denir. Bir link simpleksel kompleks ve bayrak kompleksi ise bu linkin *bayrak olduğunu* söyleriz.
:::

Bir bayrak kompleksinde köşelerin ve ayrıtların çizgesi bütün diğer simpleksleri belirler. Yani link, bir köşedeki kareleri bildiği anda küpü de bilir (@fig:spcc-flag).

::: figure fig:spcc-flag {fig=g17-spcc-flag width=1.0}
Bir köşedeki üç kare ve bu köşenin linki. (a) Küp olmadan üç kare. Link, içi olmayan bir üçgendir, bu yüzden bayrak değildir. Köşenin çevresinde yalnızca $\frac{3\pi}{2}$ açısı vardır. (b) Dolu küple birlikte üçgen doldurulur ve link bayraktır. (c) Bir köşedeki dört kare. Linkin dört köşesi vardır ve bunların hiçbir üçü ikişer ikişer birleştirilmiş değildir.
:::

::: theorem thm:spcc-gromov (Gromov'un link koşulu)
Bir küp kompleksi ancak ve ancak her köşesinin linki bayrak ise pozitif olmayan eğriliklidir.
:::

Bunu kare kompleksleri için ispatlıyoruz. Daha yüksek boyutlar için yalnızca ifade ediyoruz: kaynak [@gromov1987], ispatlar ise [@bridsonhaefliger1999, Teorem II.5.20] içindedir. Bir küp kendisine yapıştırılmışsa, önce her $n$-küpü $2^n$ eşit küpe bölün ve bunu iki kez yapın. O zaman küpler gömülüdür ve linkler üzerindeki koşul aynı şeyi söyler.

::: proof
$X$'in boyutu en çok $2$ olsun. $X$'in bir ayrıtı hiçbir karede bulunmuyorsa, bu ayrıt boyunca bir kareyi bir kenarından yapıştırın. Bu, $X$'in pozitif olmayan eğrilikli olup olmadığını ya da bir linkin bayrak olup olmadığını değiştirmez, çünkü karenin bu kenara izdüşümü hiçbir yolu uzatmaz. Bu yüzden @thm:catz-link-condition teoremini kullanabiliriz. Bir köşenin linkinde $k$ ayrıtlı birebir bir ilmeğin uzunluğu $\frac{k\pi}{2}$'dir. O hâlde $X$ ancak ve ancak hiçbir linkte $1$, $2$ ya da $3$ ayrıtlı birebir bir ilmek yoksa pozitif olmayan eğriliklidir.

Bir ayrıtlı bir ilmek, bir köşeden kendisine giden bir ayrıttır. İki ayrıtlı bir ilmek, uçları aynı olan bir ayrıt çiftidir. Bir çizge ancak ve ancak bunların hiçbirini içermiyorsa bir simpleksel komplekstir. Böyle bir çizgede üç ayrıtlı bir ilmek, ikişer ikişer birleştirilmiş üç köşeden oluşur. Bir kare kompleksinin linki hiçbir $2$-simpleks içermez, bu yüzden ancak ve ancak böyle bir üçlü yoksa bir bayrak kompleksidir.
:::

::: corollary cor:spcc-cover (Evrensel örtüler)
$X$, her linkin bayrak olduğu bir küp kompleksi olsun. O zaman evrensel örtüsü bir CAT(0) uzayıdır, dolayısıyla büzülebilirdir.
:::

::: proof
@thm:spcc-gromov gereğince $X$ pozitif olmayan eğriliklidir ve tamdır. Bu yüzden @thm:catz-cartan-hadamard uygulanır. Bir CAT(0) uzayı, @prop:catz-geodesics gereğince, jeodezikleri boyunca büzülebilirdir.

Bu, @thm:catz-cartan-hadamard teoremine, boyut en az $3$ iken de @thm:spcc-gromov teoremine dayanır. Her ikisini de ispatsız ifade ettik. @prop:spcc-salvetti önermesinin 2 ve 3 numaralı maddeleri de bunlara dayanır.
:::

::: example ex:spcc-cubes (Dört kompleks)
1. Bir küpün yüzeyinin her köşesindeki link, @fig:spcc-flag (a) içindeki linktir. Yüzey pozitif olmayan eğrilikli değildir, dolu küp ise öyledir.
2. $[a, b]$ kelimesiyle bir kareden elde edilen simidin tek bir köşesi vardır. $a^+$ ve $a^-$, burada başlayan $a$ ve $\bar a$ yönlü ayrıtları olsun (Kısım 9.4'te işaretler tersinedir). Link, dört ayrıtlı $a^+, b^+, a^-, b^-$ ilmeğidir.
3. $a\,a\,b\,b$ kelimesiyle bir kareden elde edilen *Klein şişesinin* tek bir köşesi vardır. Kelimenin $s, t$ kenarları arasındaki bir köşede $\bar s$ ve $t$ yönlü ayrıtları birleştirilir. Bu yüzden linkin ayrıtları $a^-a^+$, $a^-b^+$, $b^-b^+$ ve $b^-a^+$'dır. Bunlar dört ayrıtlı bir $a^+, a^-, b^+, b^-$ ilmeği oluşturur ve link bayraktır.
4. $T_1$ ve $T_2$ ağaç olsun. Bunların çarpımı, her ayrıt çifti için bir karesi olan bir kare kompleksidir. $(x, y)$'nin linkinde $T_1$'in $x$'teki her ayrıtı $T_2$'nin $y$'deki her ayrıtıyla birleştirilir ve başka ayrıt yoktur. Bu yüzden bütün ilmeklerin uzunluğu çifttir ve $2$ uzunluğu ortaya çıkmaz. Link bayraktır.
:::

::: check chk:spcc-cubes
1. İki kareyi bütün sınırları boyunca yapıştırın. Bir köşenin linki nedir ve hangi koşul sağlanmaz?
2. Köşeleri $\mathbb{Z}^3$ içinde olan $\mathbb{R}^3$ küp kompleksinde bir köşenin linkinin kaç köşesi, kaç ayrıtı ve kaç üçgeni vardır?
:::
