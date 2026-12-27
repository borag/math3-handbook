---
title: Paydaları çarpın
source: content/S5-fractions/06-different-denominators/03-multiply-denominators.md
source_hash: "78b06248"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi Canan ile Kim'in kurdelelerine dönelim: $\frac{1}{2} + \frac{1}{3}$. Burada 3, 2'nin katı değildir, bu yüzden yarımları üçte birlere bölemeyiz. Üçte birleri de yarımlara bölemeyiz. İkisine de sığan üçüncü bir parça büyüklüğüne ihtiyacımız var. Alan modeli bunu bizim için bulur.

## Bir kareyi iki yolla kesin

Bir kare çizin, bu bütündür. Onu yukarıdan aşağıya bir çizgiyle 2 eşit sütuna kesin. Sol sütunu boyayın: bu $\frac{1}{2}$'dir. Şimdi aynı kareyi yatay çizgilerle 3 eşit satıra kesin. Kesikler $2 \times 3 = 6$ eşit hücre oluşturur, bu yüzden her hücre karenin $\frac{1}{6}$'idir. @fig:common-area-halves-thirds içindeki resme bakın.

::: figure fig:common-area-halves-thirds {fig=s5-common-area-halves-thirds width=0.95}
(a) Yarım, sol sütundur: 6 hücrenin 3'ü. (b) Üçte bir, üst satırdır: 6 hücrenin 2'si. (c) Birlikte: 3 tane altıda bir ile 2 tane altıda bir, 5 tane altıda bir eder.
:::

Boyalı yarım 3 hücreyi kaplar, bu yüzden $\frac{1}{2} = \frac{3}{6}$. Üst satır karenin üçte biridir ve 2 hücreyi kaplar, bu yüzden $\frac{1}{3} = \frac{2}{6}$. Artık iki kesir de altıda birlerle yazıldı ve sayabiliriz:

$$\frac{1}{2} + \frac{1}{3} = \frac{3}{6} + \frac{2}{6} = \frac{5}{6}$$

Canan ile Kim'in kurdelesi $\frac{5}{6}$ m uzunluğundadır. Bu, olması gerektiği gibi $\frac{1}{2}$ m'den fazladır. Altıda birler, yarımların ve üçte birlerin bir [[common-denominator|ortak paydasıdır]]: hem yarımlar hem üçte birler altıda birlere bölünebilir.

## Çarpım neden her zaman işe yarar

Bölüm 4'te iki kesri karşılaştırmak için aynı kareyi kullandınız. Bu, herhangi iki payda için işe yarar. Kareyi birinci payda için sütunlara, ikinci payda için satırlara kesin. Hücreler yeni büyüklükteki parçalardır. Sayıları iki paydanın çarpımıdır. Her sütunda satır sayısı kadar hücre vardır, bu yüzden birinci kesir tam hücrelerden oluşur. Her satırda sütun sayısı kadar hücre vardır, bu yüzden ikinci kesir de tam hücrelerden oluşur.

::: example ex:common-two-thirds-quarter (Üçte iki ve dörtte bir)
$\frac{2}{3} + \frac{1}{4}$ toplamını bulun. Bir kareyi 3 sütuna ve 4 satıra kesin. $3 \times 4 = 12$ hücre vardır, bu yüzden her hücre on ikide birdir. @fig:common-area-proof (a) içinde 3 sütunun 2'si boyalıdır. Her sütunda 4 hücre vardır, bu yüzden $\frac{2}{3} = \frac{2 \times 4}{3 \times 4} = \frac{8}{12}$. (b) resminde 4 satırın 1'i taralıdır. Her satırda 3 hücre vardır, bu yüzden $\frac{1}{4} = \frac{1 \times 3}{4 \times 3} = \frac{3}{12}$. Sonra $\frac{8}{12} + \frac{3}{12} = \frac{11}{12}$.
:::

::: figure fig:common-area-proof {fig=s5-common-area-proof width=0.95}
(a) 3 sütun ve 4 satıra bölünmüş bir kare, 2 sütun boyalı: $\frac{2}{3} = \frac{8}{12}$. (b) Aynı kare, 1 satır taralı: $\frac{1}{4} = \frac{3}{12}$. (c) Birlikte: 8 tane on ikide bir ile 3 tane on ikide bir, 11 tane on ikide bir eder.
:::

::: proposition prop:common-add-unlike (Paydaların çarpımıyla toplayın)
$\frac{a}{b}$ ve $\frac{c}{d}$ iki kesir olsun. O zaman
$$\frac{a}{b} + \frac{c}{d} = \frac{a \times d + c \times b}{b \times d}$$
Örneğin $\frac{2}{3} + \frac{1}{4} = \frac{2 \times 4 + 1 \times 3}{3 \times 4} = \frac{11}{12}$.
:::

::: proof (Neden işe yarar)
Bir kareyi, @fig:common-area-proof içindeki gibi, $b$ sütuna ve $d$ satıra kesin. $b \times d$ eşit hücre vardır, bu yüzden her hücre karenin $\frac{1}{b \times d}$'idir. $\frac{a}{b}$ kesri $a$ sütundur. Her sütunda $d$ hücre vardır, bu yüzden $\frac{a}{b}$, $a \times d$ hücredir. $\frac{c}{d}$ kesri $c$ satırdır. Her satırda $b$ hücre vardır, bu yüzden $\frac{c}{d}$, $c \times b$ hücredir. Şimdi iki kesir de aynı büyüklükteki hücrelerle sayıldı. Birlikte $a \times d + c \times b$ hücre ederler ve her hücre $\frac{1}{b \times d}$'dir. Kuraldaki kesir budur.
:::

Formülü ezberlemeniz gerekmez. Kareyi hatırlayın: bir kesir için sütunlar, öbürü için satırlar ve hücreleri sayın.

::: example ex:common-half-fifth (Yarım ve beşte bir)
$\frac{1}{2} + \frac{1}{5}$ toplamını bulun. Paydaların çarpımı $2 \times 5 = 10$'dur. Bu yüzden onda birlerle sayarız: $\frac{1}{2} = \frac{5}{10}$ ve $\frac{1}{5} = \frac{2}{10}$. Toplam $\frac{7}{10}$'dir. Formülle: $\frac{1 \times 5 + 1 \times 2}{2 \times 5} = \frac{7}{10}$.
:::

::: example ex:common-more-than-one (Birden büyük bir toplam)
$\frac{1}{2} + \frac{2}{3}$ toplamını bulun. Altıda birlerle sayarız: $\frac{1}{2} = \frac{3}{6}$ ve $\frac{2}{3} = \frac{4}{6}$. Toplam $\frac{7}{6}$'dir. Bu, bir bütün olan $\frac{6}{6}$ ve bir altıda bir fazlasıdır. İlk kısımda bu toplamın 1'den büyük olması gerektiğini görmüştük ve öyledir. Bölüm 7'de $\frac{7}{6}$ kesrini $1\frac{1}{6}$ diye yazmayı öğreneceksiniz.
:::

::: pitfall pit:common-cells-not-columns (Sütunları değil, hücreleri sayın)
$\frac{1}{2} + \frac{1}{3}$ işleminde yarım 1 sütun, üçte bir 1 satırdır. Toplamın “2 şerit” olduğunu söylemeyin. Sütunlar ve satırlar aynı büyüklükte değildir. Hücreleri sayın: 3 hücre ve 2 hücre, yani 6 hücrenin 5'i.
:::

::: check chk:multiply-denominators
1. $\frac{1}{3} + \frac{1}{5}$ toplamını bulmak için bir kare çizin. Kaç hücresi var? Toplam kaçtır?
2. Formülü kullanarak $\frac{3}{4} + \frac{1}{5}$ toplamını bulun.
3. $\frac{2}{5} + \frac{1}{3}$ toplamını bulun. Toplam 1'den küçük mü?
:::
