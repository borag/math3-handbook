---
title: Çözümler
source: content/D7-extremal-combinatorics/06-set-systems/solutions.md
source_hash: "e338f0d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sset-opening
1. 32 alt küme vardır ve düzeylerin üye sayıları $1, 5, 10, 10, 5, 1$'dir.
2. Sayı $j! \, (5-j)!$'dir; $j = 0, \dots, 5$ için bu $120, 24, 12, 12, 24, 120$ eder. En küçük değerini $j = 2$ ve $j = 3$ için alır. Bu yüzden kapsama içermeyen bir ailenin en çok $120/12 = 10$ üyesi vardır.
3. Evet. 3 ikiliden oluşan bir aile, üç tümleyen çiftinin her birinden bir ikili alır, bu yüzden 8 aile vardır. Bunların dördü yıldızdır, her eleman için bir tane; dördü de üçgendir, üç elemanın her seçimi için bir tane.
:::

::: answer chk:sset-sperner
1. $\emptyset$ dışında hiçbiri, çünkü $\emptyset$ her kümenin alt kümesidir. LYM eşitsizliğinde $\emptyset$'nin terimi $1/\binom{n}{0} = 1$'dir, bu yüzden başka bir terime yer kalmaz.
2. En büyük büyüklük $\binom{7}{3} = 35$'tir. Böyle iki aile vardır: 3-kümelerin düzeyi ve 4-kümelerin düzeyi.
3. Beş ikili $\frac{5}{15} = \frac{1}{3}$ verir. Bu yüzden $x$ üçlü için $\frac{x}{20} \le \frac{2}{3}$ gerekir ve $x \le 13$ olur.
:::

::: answer chk:sset-symmetric-chains
1. $\binom{6}{3} = 20$ zincir vardır. @eq:sset-chain-lengths gereğince 7, 5, 3, 1 üyeli zincirlerin sayıları sırasıyla 1, 5, 9, 5'tir. Toplam $7 + 25 + 27 + 5 = 64$'tür.
2. $A_{n-r} \cup \{x\}$ kümesinin $n - r + 1$ elemanı vardır. $n + 1$ için bu büyüklükte biten bir simetrik zincir $r$ büyüklüğünde başlamalıdır. Birinci dizi orada başlar, ikincisi ise $r + 1$ büyüklüğünde başlar.
3. En çok $\binom{n}{\lfloor n/2 \rfloor}$ seçim için. $S$, artı işaretli indislerin kümesi ise toplam $2 v_S - v_{[n]}$'dir. Bu toplam, ancak ve ancak $v_S$ uzunluğu 1 olan belli bir açık aralıkta ise uzunluğu 2 olan bir açık aralıkta bulunur. Şimdi @thm:sset-littlewood-offord teoremini $d = 1$ için kullanın.
:::

::: answer chk:sset-intersecting
1. Beş: yıldızlar. Bu, @thm:sset-ekr teoreminin $n = 5 > 4 = 2k$ için eşitlik durumudur; burada sınır $\binom{4}{1} = 4$'tür.
2. $7! = 5040$ devirli sıralamanın $3! \cdot 5! = 720$ tanesinde bir yaydır. Bu yüzden $\lvert \mathcal{F} \rvert \le 3 \cdot 5040 / 720 = 21$.
3. $\{2\}$ kümesi $\{1\}$ olur. $\{1, 3\}$ kümesi 2'yi içermediği için aynı kalır. $\{2, 3\}$ kümesi aynı kalır, çünkü $\{1, 3\}$ zaten ailededir.
:::

::: answer chk:sset-hilton-milner
1. Sınır, bütün $n > 4$ için $(n - 1) - (n - 3) + 1 = 3$'tür. Bu, üçgendir.
2. Durum 2'de. Orada $x$ ile $y$'yi içeren bütün $k$-kümeleri eklemek isteriz. Bunlardan biri eksik olsaydı, aile en büyük büyüklükte olmazdı.
3. $\lvert \mathcal{F}_0 \rvert = \binom{7}{2} = 21$ ve $\lvert \mathcal{F}_1 \rvert = 1 + 4 \cdot 5 = 21$. Burada $n = (t+1)(k-t+1) = 9$'dur ve bu, $\mathcal{F}_0$'ın en iyi olduğu en küçük $n$'dir.
:::

::: answer chk:sset-shadows
1. Farklı oldukları en büyük eleman 5'tir ve bu eleman $\{2, 5, 7\}$ içindedir. Bu yüzden $\{3, 4, 7\}$ önce gelir.
2. $23 = \binom{6}{3} + \binom{3}{2} = 20 + 3$, bu yüzden $\partial_3(23) = \binom{6}{2} + \binom{3}{1} = 18$.
3. Ondan önce 23 üçlü vardır, bu yüzden $b_3 = 7$, $b_2 = 4$ ve $b_1 = 1$. Üçlü $\{1, 4, 7\}$'dir.
:::

::: answer chk:sset-kruskal-katona
1. $12 = \binom{5}{3} + \binom{2}{2} + \binom{1}{1}$, bu yüzden çizgenin en az $10 + 2 + 1 = 13$ ayrıtı vardır.
2. İlk 6 üçlü $123, 124, 134, 234, 125, 135$'tir. $124, 134, 234, 125, 135, 235$ üçlülerini alın. Her iki ailenin gölgesinde de $[5]$ içindeki ikililerin $45$ dışında hepsi vardır. Birinci ailede 1 elemanı 5 üçlüde bulunur. İkincisinde hiçbir eleman 4'ten fazla üçlüde bulunmaz.
3. Durum 2'de. $m$ üzerinden tümevarım, $\mathcal{F}_0$'ın $m$'den az üyesi olmasını gerektirir.
:::

::: answer chk:sset-traces
1. $\emptyset$, $\{1\}$, $\{2\}$ ve $\{3\}$ kümelerini parçalar. $x < y$ olmak üzere iki elemanlı bir küme parçalanmaz, çünkü hiçbir üye $y$'yi içerip $x$'i dışarıda bırakmaz. Bu yüzden 4 parçalanan küme vardır, yani üye sayısı kadar.
2. $1 + 10 + 45 + 1 = 57$.
3. Sınır $3 \log_2 6 \approx 7.75$'tir, bu yüzden en çok 7 ayrıt vardır. 3-küpten iki komşu köşeyi çıkarın. Bu, 12 ayrıtın $3 + 3 - 1 = 5$ tanesini çıkarır ve geriye 7 ayrıt kalır.
:::

::: answer chk:sset-computing
1. Blok $1, 2$'dir. Onu çıkarırız, 3'ü ekleriz ve en küçük pozitif tam sayıyı ekleriz. Sonuç $\{1, 3, 5, 6\}$ olur.
2. Sonraki küme yalnızca kümenin kendisine bağlıdır. Ama 64 bitlik bir sözcük yalnızca sonlu sayıda eleman tutar (paket 63'e kadar olan elemanlara izin verir), bu yüzden liste bir eleman fazla büyümeden önce durmalıdır.
3. Biri dışında bütün üyelerin ortak elemanı için 7 seçim, öbür elemanlar arasından $K$ için $\binom{6}{3} = 20$ seçim vardır. Aile bunların her ikisini de belirler.
:::

## Alıştırmalar

::: solution exr:sset-two-sizes
0 ve 4 büyüklükleri olanaksızdır, çünkü $\emptyset$ ve $[4]$ bütün kümelerle karşılaştırılabilir.

1 ve 2 büyüklükleri: $i \ge 1$ tane tek elemanlı küme varsa ikililer öbür $4 - i$ elemanın içinde bulunmalıdır. $i = 1$ ve $i = 2$ için en çok $1 + 3$ ve $2 + 1$ üye elde ederiz, $i \ge 3$ için ise hiçbir ikili olanaklı değildir. Bu yüzden maksimum 4'tür, örneğin $\{1\}, 23, 24, 34$. 2 ve 3 büyüklükleri: $[4]$ içinde tümleyenleri alın. Bu, özelliği korur ve 1 ile 3 büyüklüklerini değiş tokuş eder. Bu yüzden maksimum yine 4'tür, örneğin $234, 12, 13, 14$. 1 ve 3 büyüklükleri: her tek elemanlı $\{x\}$ kümesi yalnızca $x$'i içermeyen üçlüye izin verir. Bu yüzden bir tek elemanlı küme ve bir üçlü vardır ve maksimum 2'dir.

Demek ki 4'e, 1, 2 büyüklükleri için ve 2, 3 büyüklükleri için ulaşılır.
:::

::: solution exr:sset-chains-by-hand
1. 6 tane vardır. Üç tek elemanlı küme ile üç ikili, kapsamalardan oluşan bir $1, 12, 2, 23, 3, 13$ döngüsü oluşturur. Bir ayrışım her tek elemanlı kümeyi bir ikiliyle eşler ve eşlenen üç çiftten biri $\emptyset$ ve $[3]$ ile genişletilir. Döngünün iki eşlemesi vardır: $1 \subset 12, \; 2 \subset 23, \; 3 \subset 13$ ve $1 \subset 13, \; 2 \subset 12, \; 3 \subset 23$. Bunların her biri için uzun zincirin 3 seçimi vardır. Böylece $2 \cdot 3 = 6$ elde ederiz.
2. @eq:sset-chain-lengths gereğince 6 üyeli 1 zincir, 4 üyeli $5 - 1 = 4$ zincir ve 2 üyeli $10 - 5 = 5$ zincir vardır. Toplam $6 + 16 + 10 = 32$'dir.
3. $\{5\}$ kümesi $\emptyset \cup \{5\}$'tir. Bu yüzden $\emptyset \subset 1 \subset 12 \subset 123 \subset 1234$ zinciri için ikinci diziye ihtiyacımız vardır. Bu dizi $5 \subset 15 \subset 125 \subset 1235$'tir.
:::

::: solution exr:sset-ten-triples
1. Liste $123, 124, 134, 234, 125, 135, 235, 145, 245, 345$'tir. Sayılar 7, 11, 13, 14, 19, 21, 22, 25, 26, 28'dir.
2. @eq:sset-place gereğince ondan önce $\binom{6}{3} + \binom{3}{2} + \binom{1}{1} = 20 + 3 + 1 = 24$ üçlü vardır. Bu yüzden 25 numaralı yerdedir.
3. Ondan önce 49 üçlü vardır ve $49 = \binom{7}{3} + \binom{5}{2} + \binom{4}{1} = 35 + 10 + 4$. Bu yüzden üçlü $\{5, 6, 8\}$'dir.
:::

::: solution exr:sset-cascade-hundred
$\binom{8}{4} = 70$ ve $\binom{9}{4} = 126$, bu yüzden $a_4 = 8$ olur ve geriye 30 kalır. $\binom{6}{3} = 20$ ve $\binom{7}{3} = 35$, bu yüzden $a_3 = 6$ olur ve geriye 10 kalır. $\binom{5}{2} = 10$, bu yüzden $a_2 = 5$ olur ve geriye bir şey kalmaz. Böylece
$$ 100 = \binom{8}{4} + \binom{6}{3} + \binom{5}{2} , \qquad \partial_4(100) = \binom{8}{3} + \binom{6}{2} + \binom{5}{1} = 56 + 15 + 5 = 76 . $$
En küçük gölgenin 76 üçlüsü vardır. 101 numaralı yerdeki küme için $b_4 = 9$, $b_3 = 7$, $b_2 = 6$ ve $b_1 = 1$'dir, bu yüzden küme $\{1, 6, 7, 9\}$'dur.
:::

::: solution exr:sset-lym-equality
@thm:sset-lym gereğince her maksimal zincir bir üye içerir. Özel olarak $\mathcal{F}$ boş değildir. $k$ bir üyenin en büyük büyüklüğü olsun.

Bir $k$-kümenin $\mathcal{F}$ içinde olmadığını varsayalım. @thm:sset-sperner ispatındaki gibi, bir değiştirmeyle birbirinden ayrılan $A \in \mathcal{F}$ ve $B \notin \mathcal{F}$ $k$-kümeleri vardır. O hâlde $D = A \cap B$ kümesinin $k - 1$ elemanı vardır. $D$ ve $B$'den geçen bir maksimal zincir alın. Bu zincir bir $F$ üyesi içerir. $F$'nin büyüklüğü en çok $k$'dir ve $F \ne B$'dir. Bu yüzden $F \subseteq D \subset A$ olur. Bu, iki üye arasında bir kapsamadır; çelişki.

Demek ki bütün $k$-kümeler $\mathcal{F}$ içindedir. $k$'den az elemanı olan bir küme bir $k$-kümenin alt kümesidir, bu yüzden $\mathcal{F}$ içinde değildir.
:::

::: solution exr:sset-divisors
1. $N$'nin bir bölenini asal çarpanlarının kümesine götürün. Bu, bölenlerden $n$ elemanlı bir kümenin alt kümelerine birebir örten bir fonksiyondur ve ancak ve ancak $c$'nin kümesi $d$'nin kümesinin alt kümesi ise $c$, $d$'yi böler. @thm:sset-sperner gereğince en büyük büyüklük $\binom{n}{\lfloor n/2 \rfloor}$'dir.
2. Altı zincir şunlardır:
$$ \begin{aligned} & 1, 2, 4, 8, 24, 72, 360; & & 5, 10, 20, 40, 120; & & 3, 6, 12, 36, 180; \\ & 15, 30, 60; & & 9, 18, 90; & & 45 . \end{aligned} $$
Bunların $7 + 5 + 5 + 3 + 3 + 1 = 24$ üyesi vardır, bu yüzden her böleni bir kez içerirler. Serbest bir kümenin her zincirde en çok bir üyesi vardır, dolayısıyla en çok 6 üyesi vardır. Katlılıklarıyla sayıldığında tam üç asal çarpanı olan bölenler $8, 12, 18, 20, 30, 45$'tir. İki farklı sayıdan biri öbürünü bölüyorsa, bölen sayının daha az asal çarpanı vardır. Bu yüzden bu 6 sayı serbest bir küme oluşturur ve en büyük büyüklük 6'dır.
:::

::: solution exr:sset-half
$[2k]$ içindeki iki $k$-küme, ancak ve ancak birbirinin tümleyeni ise ayrıktır. Bu yüzden $\binom{2k}{k}$ küme $\frac{1}{2} \binom{2k}{k} = \binom{2k-1}{k-1}$ tümleyen çifti oluşturur ve $k$-kümelerden oluşan bir aile, ancak ve ancak her çiftten en çok bir küme içeriyorsa kesişendir. En büyük büyüklükteki bir aile her çiftten tek bir küme içerir. Her çift için bağımsız iki seçim vardır, bu yüzden $2^{\binom{2k-1}{k-1}}$ aile vardır.

$2k$ elemanın yıldızları birbirinden farklıdır, bu yüzden ailelerin $2k$ tanesi yıldızdır. Tablodaki gibi, $k = 2$ için 4'ü yıldız olan $2^3 = 8$ aile, $k = 3$ için 6'sı yıldız olan $2^{10} = 1024$ aile elde ederiz.
:::

::: solution exr:sset-any-size
1. $2^n$ alt küme $2^{n-1}$ tümleyen çifti oluşturur. Tümleyenler ayrıktır, bu yüzden $\mathcal{F}$ her çiftten en çok bir küme içerir.
2. Ne $A$'nın ne de $B = [n] \setminus A$'nın $\mathcal{F}$ içinde olduğunu varsayalım. Önce her ikisi de boştan farklı olsun. $A$ eklenemediği için $C \cap A = \emptyset$ olan bir $C$ üyesi vardır, bu yüzden $C \subseteq B$ olur. Aynı biçimde bir $D \subseteq A$ üyesi vardır. O zaman $C \cap D = \emptyset$ olur; çelişki. Şimdi $A = \emptyset$ ve $B = [n]$ olsun. $[n]$ kümesi boştan farklı her kümeyle kesişir, bu yüzden eklenebilirdi; çelişki. Demek ki $\mathcal{F}$ her çiftten bir küme içerir.
3. $12, 13, 23$ üçgeninin 3 üyesi vardır. Üçgende olmayan bir $\{x, y\}$ ikilisinin $\{1, 2, 3\}$ içinde en çok bir elemanı vardır. Bu yüzden üçgenin üç ikilisinden birinden ayrıktır ve eklenemez. Ama yıldızın 4 üyesi vardır. Madde 2'nin ispatı burada geçmez, çünkü $[5]$ içindeki bir 2-kümenin tümleyeni bir 2-küme değildir.
:::

::: solution exr:sset-two-families
1. $A \in \mathcal{A}$ ise $[n] \setminus A \notin \mathcal{B}$ olur, çünkü bu kümeler ayrıktır. Bu yüzden $\mathcal{A}$'nın üyelerinin $\lvert \mathcal{A} \rvert$ tümleyeni $\mathcal{B}$ içinde değildir. Bu, $\lvert \mathcal{A} \rvert + \lvert \mathcal{B} \rvert \le 2^n$ verir. Negatif olmayan iki sayının çarpımı en çok toplamlarının yarısının karesi kadardır, bu yüzden en çok $(2^{n-1})^2 = 4^{n-1}$'dir.
2. $\lvert \mathcal{A} \rvert \ge \binom{n-1}{k-1}$ olduğunu varsayalım. $\lvert \mathcal{B} \rvert \le \binom{n-1}{k-1}$ olduğunu gösteririz ve bu yeterlidir. $\mathcal{A}$'nın üyelerinin tümleyenleri, büyüklüğü $n - k$ olan en az $\binom{n-1}{n-k}$ kümedir. $n - 2k$ kez gölge alırız. $x = n - 1$ ile @cor:sset-lovasz-form gereğince, $\mathcal{A}$'nın bir üyesinin tümleyeni içinde bulunan, büyüklüğü $k$ olan en az $\binom{n-1}{k}$ küme vardır. Bunların hiçbiri $\mathcal{B}$ içinde değildir. Bu yüzden $\lvert \mathcal{B} \rvert \le \binom{n}{k} - \binom{n-1}{k} = \binom{n-1}{k-1}$.
:::

::: solution exr:sset-seven-pairs
1. 4 köşeli bir çizgenin en çok 6 ayrıtı vardır, bu yüzden 7 ayrıt 5 köşe gerektirir ve 5 köşe yeterlidir. Kaskat $7 = \binom{4}{2} + \binom{1}{1}$'dir, bu yüzden $\partial_2(7) = 4 + 1 = 5$.
2. Bunlar 5 köşe üzerinde 7 ayrıtlı çizgelerdir. Hiçbir köşe yalıtılmış olamaz, çünkü 7 ayrıt 4 köşeye sığmaz. $K_5$ içindeki tümleyenin 3 ayrıtı vardır. 5 köşe üzerinde 3 ayrıtlı bir çizge ya bir üçgen, ya 3 ayrıtlı bir yıldız, ya 3 ayrıtlı bir yol ya da 2 ayrıtlı bir yol ile ayrı bir ayrıttır. Bu yüzden 4 çizge vardır.
3. Üçgenler bir üçlüler ailesi oluşturur ve bu ailenin gölgesi bir ayrıt kümesidir. $\partial_3(5) = 8 > 7$ olduğu için en çok 4 üçgen vardır. Bir ayrıt daha eklenmiş $K_4$ çizgesinin 4 üçgeni ve 7 ayrıtı vardır.
:::

::: solution exr:sset-cube-equality
Bir $x \in [n]$ yönü alın. $a \ge b$, $\mathcal{A}$'nın iki taraftaki üyelerinin sayıları olsun; taraflar $x$'i içermeyenler ve içerenlerdir ya da tersi. @thm:sset-edge-isoperimetry ispatı her yön için geçerlidir, bu yüzden eşitlik $g(b) = 0$ verir. $g$ fonksiyonu 0 ile $a$ arasında kesin içbükeydir, bu yüzden bu iki nokta arasında pozitiftir. Demek ki $b = 0$ ya da $b = a$'dır.

$b = a$ ise eşitlik ayrıca $x$ yönünde $b$ ayrıt olduğunu söyler. Bu yüzden $\mathcal{A}$'nın her köşesi için $x$ yönündeki komşu da $\mathcal{A}$ içindedir.

$Z$, $b = a$ olan yönlerin kümesi olsun. $x \notin Z$ için ya bütün üyeler $x$'i içerir ya da hiçbir üye $x$'i içermez. $x \in Z$ için her üyeye $x$'i ekleyebilir ya da her üyeden $x$'i çıkarabilir ve $\mathcal{A}$ içinde kalabiliriz. $B$, bütün üyelerde bulunan $x \notin Z$ elemanlarının kümesi olsun ve $C = B \cup Z$ olsun. Her $A$ üyesi $B \subseteq A \subseteq C$ koşulunu sağlar. Bir üyeden başlayıp $Z$'nin elemanlarında değişiklikler yaparak $B$ ile $C$ arasındaki bütün kümelere ulaşırız.
:::

::: solution exr:sset-shatters-nothing
1. Bir aile, ancak ve ancak bir üyesi $x$'i içeriyor ve bir üyesi içermiyorsa $\{x\}$'i parçalar. İki üye farklıysa bir $x$'te ayrılırlar ve $\{x\}$ parçalanır. Bu yüzden aileler, boş aile ve bir üyeli ailelerdir. Bu, $d = 1$ için @eq:sset-sauer ile uyuşur.
2. Bir aralığın kesip aldığı boştan farklı bir alt küme, art arda gelen noktalardan oluşur. İlk ve son noktasıyla belirlenir, bu yüzden bunlardan $n + \binom{n}{2}$ tane vardır. Boş kümeyle birlikte sayı $1 + n + \binom{n}{2}$ olur. Üç nokta için, dıştaki iki noktayı içeren bir aralık ortadakini de içerir, bu yüzden 3 noktalı hiçbir küme parçalanmaz. Sayı, $d = 3$ için @eq:sset-sauer içindeki toplama eşittir. Demek ki aralıkların ailesi olanaklı en büyük büyüklüktedir.
:::

::: solution exr:sset-no-long-chain
1. Bir maksimal zincir üzerindeki üyeler kapsamaya göre sıralıdır, bu yüzden bunlardan en çok $k$ tane vardır. Bir maksimal zincir ile onun üzerindeki bir üyeden oluşan ikilileri sayarız: $\sum_{F} \lvert F \rvert! \, (n - \lvert F \rvert)! \le k \cdot n!$. $n!$'e böleriz.
2. $M_1 \ge M_2 \ge \dots \ge M_{n+1}$, azalan sırada $\binom{n}{i}$ binom katsayıları olsun ve $x_i$, büyüklüğü $M_i$ olan düzeydeki üye sayısı olsun. Böylece $0 \le x_i \le M_i$ ve $\sum_i x_i / M_i \le k$ olur. O zaman
$$ \sum_{i} x_i - \sum_{i \le k} M_i = \sum_{i > k} x_i - \sum_{i \le k} (M_i - x_i) \le M_k \left( \sum_{i > k} \frac{x_i}{M_i} - \sum_{i \le k} \frac{M_i - x_i}{M_i} \right) = M_k \left( \sum_i \frac{x_i}{M_i} - k \right) \le 0 . $$
Burada $i > k$ için $M_i \le M_k$ ve $i \le k$ için $M_i \ge M_k$ olmasını kullandık. En büyük $k$ düzeyin birleşimi bu büyüklüktedir ve farklı kümelerden oluşan bir zincirin her düzeyde en çok bir üyesi vardır.
3. $\mathcal{F}$, toplamı $[a, a + k)$ içinde olan $S$ kümelerinin ailesi olsun. $F_0 \subset F_1 \subset \dots \subset F_k$ farklı üyelerse her adım toplama en az 1 ekler. Bu yüzden $F_0$ ile $F_k$'nin toplamları arasındaki fark en az $k$'dir ve bu toplamlar aynı anda aralıkta bulunamaz. Şimdi Madde 2'yi kullanın.
:::

::: solution exr:sset-lovasz-steps
1. $j$ üzerinden tümevarım kullanırız. $j = 1$ için bu, @cor:sset-lovasz-form sonucudur. $j \ge 2$ ve $r = k - j + 1 \ge 1$ olsun. Tümevarım gereğince $\lvert \partial^{j-1} \mathcal{F} \rvert \ge \binom{x}{r}$ olur ve bu ailenin en az bir $y \ge x \ge r$ için $\binom{y}{r}$ üyesi vardır. Gölgesi $\partial^j \mathcal{F}$'dir ve en az $\binom{y}{r-1} \ge \binom{x}{r-1} = \binom{x}{k-j}$ üyesi vardır.
2. $r = 2$ için gösterilecek bir şey yoktur. $r \ge 3$ olsun ve $r$ köşeli tam alt çizgelerin sayısının $\binom{x}{r}$'den fazla olduğunu varsayalım. $x \ge r$ olduğu için bunların sayısı, $y > x$ olmak üzere $\binom{y}{r}$'dir. $j = r - 2$ ile Madde 1 gereğince en az $\binom{y}{2} > \binom{x}{2}$ ikili bunlardan birinin içinde bulunur. Bütün bu ikililer ayrıttır; çelişki.
3. $\binom{x}{2} = 100$ eşitliği $x = \frac{1}{2}(1 + \sqrt{801}) \approx 14.651$ verir ve $\binom{x}{3} \approx 421.7$ olur. Bu yüzden en çok 421 üçgen vardır. Kesin sınır için, 100 ayrıt $\binom{14}{2} + \binom{9}{1}$'dir. $m = \binom{14}{3} + \binom{9}{2} = 364 + 36 = 400$ sayısı için $\partial_3(m) = 91 + 9 = 100$'dür. Sonraki sayı $401 = \binom{14}{3} + \binom{9}{2} + \binom{1}{1}$'dir ve $\partial_3(401) = 101$'dir. Bu yüzden 100 ayrıtlı bir çizgenin en çok 400 üçgeni vardır.
:::

::: solution exr:sset-ekr-ratio
1. $c_j = \binom{n-k-j}{k-j}$ olsun. Pascal kuralı gereğince $j < k$ için $c_j = \binom{n-k-j-1}{k-j} + c_{j+1} \ge c_{j+1}$ olur. Negatif özdeğerler, $j$ tek olmak üzere $-c_j$ sayılarıdır, bu yüzden en küçüğü $-c_1 = -\binom{n-k-1}{k-1}$'dir.
2. Kesişen bir aile, Kneser çizgesinin bir [[independent-set|bağımsız küme]]sidir. Çizgenin $N = \binom{n}{k}$ köşesi vardır ve her birinin $c_0 = \binom{n-k}{k} = \frac{n-k}{k} c_1$ komşusu vardır. Oran sınırı şunu verir:
$$ \lvert \mathcal{F} \rvert \le N \cdot \frac{c_1}{c_0 + c_1} = \binom{n}{k} \cdot \frac{1}{\frac{n-k}{k} + 1} = \frac{k}{n} \binom{n}{k} = \binom{n-1}{k-1} . $$
3. $f$'nin $S$'nin komşuları üzerindeki toplamı, $f(T)$'nin $S$'nin tümleyeni içindeki $T$ $k$-kümeleri üzerindeki toplamıdır. Her $x \notin S$ bunların $\binom{n-k-1}{k-1}$ tanesinde bulunur. Bu yüzden toplam şudur:
$$ \binom{n-k-1}{k-1} \sum_{x \notin S} a_x = - \binom{n-k-1}{k-1} f(S) , $$
çünkü bütün $a_x$ sayılarının toplamı 0'dır. Geriye $f \ne 0$ olduğunu göstermek kalır. $f = 0$ ise $x \in S$ ile $y \notin S$'nin değiştirilmesi bütün $x \neq y$ için $a_x = a_y$ olduğunu gösterir. O zaman bütün $a_x$ sayıları eşittir ve toplamın 0 olması onları 0 yapar.
:::

::: solution exr:sset-complexes
1. $\mathcal{K}$ böyle bir kompleks olsun ve $\mathcal{K}_i$, onun $i$ elemanlı üyelerinin ailesi olsun. $\mathcal{K}$ bir aşağı küme olduğu için $\partial \mathcal{K}_{i+1} \subseteq \mathcal{K}_i$ olur. Bu yüzden @thm:sset-kruskal-katona gereğince $\partial_{i+1}(f_{i+1}) \le f_i$ olur. Şimdi eşitsizlikler sağlansın. $\mathcal{K}$, $\emptyset$'den ve her $i \le r$ için kolleks sıralamada büyüklüğü $i$ olan ilk $f_i$ kümeden oluşsun. @prop:sset-first-sets gereğince ilk $f_{i+1}$ kümenin gölgesi, büyüklüğü $i$ olan ilk $\partial_{i+1}(f_{i+1})$ kümeden oluşur. Bunlar $\mathcal{K}$ içindedir. Bu yüzden $\mathcal{K}$ bir aşağı kümedir ve büyük bir $n$ için $\mathcal{P}([n])$ içinde bulunur.
2. Birincisi vardır. $\partial_4(2) = \binom{4}{3} + \binom{3}{2} = 7$ olur, @ex:sset-seven-triples gereğince $\partial_3(7) = 9$ olur ve $9 = \binom{4}{2} + \binom{3}{1}$ eşitliği $\partial_2(9) = 4 + 1 = 5$ verir. İkincisi yoktur: $8 = \binom{4}{3} + \binom{3}{2} + \binom{1}{1}$ eşitliği $\partial_3(8) = 6 + 3 + 1 = 10 > 9$ verir.
:::

::: solution exr:sset-kk-equality
Bir $A$ kümesindeki bütün $k$-kümelerin ailesi için $\binom{A}{k}$ yazarız. $\mathcal{F}$ ekstremal ise $S_{ij}(\mathcal{F})$ de ekstremaldir, çünkü gölgesi daha büyük değildir. Sık sık *değiştirme yolları* kullanırız: $A$ içindeki herhangi iki $r$-küme, komşuları bir değiştirmeyle birbirinden ayrılan, $A$ içindeki $r$-kümelerden oluşan bir diziyle birleştirilir.

*Madde 1 ve 2.* $e \in \{0, 1\}$ olmak üzere $m = \binom{a}{k} - e$ olsun; burada $e = 0$ için $a \ge k$, $e = 1$ için $a > k$'dir. Her ekstremal $\mathcal{F}$ ailesinin, $a$ elemanlı bir $A$ kümesi için, $e$ üyesi çıkarılmış $\binom{A}{k}$ olduğunu gösteririz. Bu, her iki maddeyi de ispatlar, çünkü böyle ailelerin hepsi adlandırma farkıyla eşittir. $\partial_k(m) = \binom{a}{k-1}$ olur. $e = 1$ için bu doğrudur, çünkü ilk $m$ küme, son kümesi çıkarılmış $\binom{[a]}{k}$'dir ve $[a]$ içindeki her $(k-1)$-küme $[a]$ içindeki en az iki $k$-kümede bulunur. $k$ üzerinden tümevarım kullanırız. $k = 1$ ve $e = 0$ için önerme açıktır ve başlangıç için yalnızca bu duruma ihtiyacımız vardır.

*Kararlı aileler.* $\mathcal{F}$ ekstremal ve bütün $S_{1j}$'ler altında kararlı olsun. İlk $m$ küme için $\lvert \mathcal{I}_1 \rvert = \binom{a-1}{k-1}$ olur, çünkü $e = 1$ için eksik olan küme 1'i içermez. @thm:sset-kruskal-katona ispatı gereğince Durum 1'deyiz ve oradaki bütün eşitsizlikler eşitliktir. Bu yüzden $\lvert \mathcal{F}_1 \rvert = \binom{a-1}{k-1}$ ve $\lvert \partial \mathcal{F}_1 \rvert = \binom{a-1}{k-2}$ olur. Tümevarım gereğince $a - 1$ elemanlı bir $B$ kümesi için $\mathcal{F}_1 = \binom{B}{k-1}$ olur. $\partial \mathcal{F}_0 \subseteq \mathcal{F}_1$ olduğu için $\mathcal{F}_0$'ın bütün üyeleri $B$ içinde bulunur. Bunların sayısı $\binom{a-1}{k} - e$'dir. Demek ki $\mathcal{F}$, $e$ üyesi çıkarılmış $\binom{B \cup \{1\}}{k}$'dir.

*Bir kaydırma geri.* $S_{1j}$ kaydırmaları her ekstremal aileden kararlı bir aileye götürür. Bu yüzden şunu göstermek yeterlidir: $\mathcal{F}$ ekstremal ise ve $\mathcal{G} = S_{ij}(\mathcal{F})$, $e$ üyesi çıkarılmış $\binom{A}{k}$ ise, $\mathcal{F}$ de bu biçimdedir. @eq:sset-shift-rule kuralını kullanırız.

$A$, $i, j$ elemanlarının hiçbirini içermiyorsa $\mathcal{F} = \mathcal{G}$ olur. $j \in A$ ve $i \notin A$ olduğunu varsayalım. $\mathcal{G}$'nin bir üyesi $j$'yi içerir: $e = 1$ için $\binom{A}{k}$ içinde $j$'yi içeren $\binom{a-1}{k-1} \ge 2$ küme vardır. O zaman $j$ yerine $i$ konan küme de $\mathcal{G}$ içindedir, ama $A$ içinde bulunmaz; çelişki. $i, j \in A$ ise $\mathcal{F}$ ile $\mathcal{G}$'nin her $\{X, X^*\}$ ikilisinde aynı sayıda kümesi vardır. $X \in \mathcal{G}$ olmak üzere bütün $X$ ve $X^*$ kümeleri $A$ içinde bulunur. Bu yüzden $\mathcal{F} \subseteq \binom{A}{k}$ olur ve $e$ küme eksiktir.

Şimdi $i \in A$, $j \notin A$ ve $A' = A \setminus \{i\}$ olsun. $\mathcal{G}$'nin hiçbir üyesi $j$'yi içermez. Bu yüzden $R \cup \{i\} \in \mathcal{G}$ olan her $R$ için, $R \cup \{i\}$ ve $R \cup \{j\}$ kümelerinden yalnız biri $\mathcal{F}$ içindedir. $\mathcal{P}_i$ ve $\mathcal{P}_j$, sırasıyla birinci ve ikinci türden $R$ kümelerinin aileleri olsun. O zaman $\mathcal{P}_i \cup \mathcal{P}_j$, en çok $e$ kümesi çıkarılmış $\binom{A'}{k-1}$'dir. $\partial \mathcal{F}$'yi sayarız.

- $i$ ve $j$'yi içermeyen kümeler $\binom{A'}{k-1}$'in tamamıdır. Bir $R \in \mathcal{P}_i \cup \mathcal{P}_j$ kümesi gölgededir. $R$ eksik küme ise $e = 1$'dir ve $\binom{A'}{k}$ içindeki bütün kümeler $\mathcal{F}$'nin üyesidir. $a - 1 \ge k$ olduğu için bunlardan biri $R$'yi içerir.
- $i$'yi içeren kümeler $\partial \mathcal{P}_i$'den, $j$'yi içeren kümeler $\partial \mathcal{P}_j$'den gelir.

Bu yüzden $\binom{a}{k-1} = \binom{a-1}{k-1} + \lvert \partial \mathcal{P}_i \rvert + \lvert \partial \mathcal{P}_j \rvert$ ve $\lvert \partial \mathcal{P}_i \rvert + \lvert \partial \mathcal{P}_j \rvert = \binom{a-1}{k-2}$ olur. Ama $A'$ içindeki her $(k-2)$-küme $\partial \mathcal{P}_i \cup \partial \mathcal{P}_j$ içindedir. $e = 1$ için bu doğrudur, çünkü böyle bir küme $A'$ içindeki en az iki $(k-1)$-kümede bulunur. Bu yüzden $\partial \mathcal{P}_i$ ve $\partial \mathcal{P}_j$ ayrıktır.

$\mathcal{P}_i$ ve $\mathcal{P}_j$'nin her ikisinin de boştan farklı olduğunu varsayalım. $\binom{A'}{k-1}$ içinde, $\mathcal{P}_i$'deki bir kümeden $\mathcal{P}_j$'deki bir kümeye giden, tekrarsız bir değiştirme yolu alın. Eksik $R_0$ kümesinden kaçınabiliriz: $R_0$, $(R_0 \setminus \{x\}) \cup \{y\}$ ile $(R_0 \setminus \{x'\}) \cup \{y'\}$ arasında duruyorsa, onun yerine $(R_0 \setminus \{x\}) \cup \{y'\}$ kümesini koyarız. Bu küme ikisinden birine eşittir ya da her birinden bir değiştirmeyle ayrılır. Bu yüzden yol üzerinde komşu $R \in \mathcal{P}_i$ ve $R' \in \mathcal{P}_j$ kümeleri vardır. $R \cap R'$ kümesinin $k - 2$ elemanı vardır ve bu küme her iki gölgede de bulunur; çelişki.

Demek ki ailelerden biri boştur ve $\mathcal{F}$, $e$ üyesi çıkarılmış $\binom{A}{k}$ ya da $\binom{A' \cup \{j\}}{k}$'dir.

*Madde 3.* $\binom{a_2}{2} + a_1 + q = \binom{a_2}{2} + a_2 = \binom{a_2 + 1}{2}$ olur. Bu yüzden $m$'nin kaskatının son iki terimi bir $\binom{a_2+1}{2}$ terimine dönüşür. Bu terim gölgenin $a_2 + 1$ kümesini verir ve eski iki terim $\binom{a_2}{1} + \binom{a_1}{0} = a_2 + 1$ küme veriyordu. $a_2 + 1 = a_3$ ise aynı biçimde $\binom{a_3}{3} + \binom{a_3}{2} = \binom{a_3 + 1}{3}$ birleştirmesini yaparız ve Pascal kuralı gereğince gölge için toplam değişmez. Bir kaskat elde edene kadar devam ederiz. Bu yüzden $\partial_k(m + q) = \partial_k(m)$ olur.

*Madde 4.* $\mathcal{U}$, ilk $m + q$ kümenin ailesi olsun. $\mathcal{U}$'nun $m$ üyesinden oluşan her ailenin gölgesinde en çok $\partial_k(m)$ küme vardır, bu yüzden bu aile ekstremaldir. $m$'nin katı olduğunu varsayalım. Bir $\mathcal{W}$ ailesi için $d_{\mathcal{W}}(x)$, $x$'i içeren üyelerin sayısı olsun. $\mathcal{W}$ ailesi olarak $\mathcal{U}$'nun herhangi $m + 1$ üyesini alın. $F \in \mathcal{W}$ için $\mathcal{W} \setminus \{F\}$ aileleri adlandırma farkıyla eşittir. Bu yüzden derecelerinin kareleri toplamı her $F$ için aynıdır. Bu toplam şudur:
$$ \sum_x d_{\mathcal{W}}(x)^2 - 2 \sum_{x \in F} d_{\mathcal{W}}(x) + k . $$
Bu yüzden $\sum_{x \in F} d_{\mathcal{W}}(x)$ bütün $F \in \mathcal{W}$ için aynıdır.

*$q \ge 2$ durumu.* Burada $a_2 \ge a_1 + 2 \ge 3$ olur ve o zaman $2 \le i \le k$ için $a_i \ge i + 1$ olur. $w = a_k + 1 \ge k + 2$ olsun. O zaman $\mathcal{U}$, $[k+1]$ içindeki bütün $k$-kümeleri ve $F' = [k-1] \cup \{w\}$ kümesini içerir. $F = [k]$, $E_1 = [k+1] \setminus \{1\}$ ve $E_2 = [k+1] \setminus \{k\}$ olsun. $\mathcal{W}$'yi $F$, $F'$ ve $E_2$'yi içerecek ama $E_1$'i içermeyecek biçimde seçeriz. Bu olanaklıdır, çünkü $m + 1 \ge 3$'tür ve $q - 1 \ge 1$ küme dışarıda bırakılır. $\mathcal{W}'$, $E_2$ yerine $E_1$ konmuş aynı aile olsun. Şu fark
$$ \sum_{x \in F} d_{\mathcal{W}}(x) - \sum_{x \in F'} d_{\mathcal{W}}(x) = d_{\mathcal{W}}(k) - d_{\mathcal{W}}(w) $$
0'dır ve $\mathcal{W}'$ için de 0'dır. Ama $E_1$, $k$'yi içerir ve $w$'yi içermez, $E_2$ ise bunların hiçbirini içermez. Bu yüzden iki fark eşit değildir; çelişki.

*$q = 1$ durumu.* Burada $\mathcal{W} = \mathcal{U}$'dur ve onun dereceleri için $d$ yazarız. $x < y$, $y \in F \in \mathcal{U}$ ve $x \notin F$ olsun. O zaman $(F \setminus \{y\}) \cup \{x\}$ kolleks sıralamada daha önce gelir, bu yüzden $\mathcal{U}$ içindedir ve toplamın sabit olması $d(x) = d(y)$ verir. $v = a_k + 1$, görünen en büyük eleman olsun.

$v = k + 1$ ise bütün $i$'ler için $a_i = i$ ve $m = k = \binom{k+1}{k} - 1$ olur. Bu, Madde 2'deki biçimdir. Bu yüzden $v \ge k + 2$'dir ve $[k+1]$ içindeki bütün $k$-kümeler $\mathcal{U}$ içindedir. $[k-1] \cup \{v\}$ kümesi $\mathcal{U}$ içindedir, bu yüzden $k \le x < v$ için $d(x) = d(v)$ olur. $x < k$ için $[k+1] \setminus \{x\}$ kümesi $d(x) = d(k+1) = d(v)$ verir. Demek ki $[v]$ üzerindeki bütün dereceler eşittir.

$F \mapsto (F \setminus \{v\}) \cup \{1\}$ dönüşümü, $v$'yi içeren ve 1'i içermeyen üyeleri, 1'i içeren ve $v$'yi içermeyen üyelere götürür ve birebirdir. $d(1) = d(v)$ olduğu için her iki türden eşit sayıda üye vardır, bu yüzden dönüşüm birebir örtendir. $\{1\} \cup \{v-k+1, \dots, v-1\}$ kümesi $[v-1]$ içinde bulunur, bu yüzden $\mathcal{U}$ içindedir. Ters görüntüsü $\{v-k+1, \dots, v\}$, yani $[v]$ içindeki son $k$-kümedir. Bu yüzden $\mathcal{U} = \binom{[v]}{k}$ ve $m = \binom{v}{k} - 1$ olur. Bu, Madde 2'deki biçimdir; çelişki.

Demek ki $s = 1$ olan bir sayı yalnızca Madde 2'deki biçimdeyse katı olabilir. $s \ge 2$ olan sayılar, Madde 1'dekiler dışında, burada ele alınmaz. Mörs'ün makalesinde bütün $m$'ler için gerekli ve yeterli bir koşul vardır. $1 \le m \le 20$ için $[6]$ içindeki üçlülerin bütün ekstremal ailelerini bilgisayarla listeledik. Bu aralıkta, $s \ge 2$ olduğu her durumda aynı büyüklükteki bütün aileler adlandırma farkıyla eşittir.
:::

::: solution exr:sset-count-families
1. `MaximalIntersecting(6, 3, 10, visit)` fonksiyonu 1024 aileyi ziyaret eder. Bu, @exr:sset-half alıştırmasının söylediği gibi $2^{10}$'dur.
2. 13 tip vardır. Bir aile alırız, ona $[6]$'nın 720 permütasyonunun hepsini uygularız, sonuçları listeden çıkarırız ve bunu yineleriz. Tiplerin aile sayıları şunlardır:
$$ 6, \; 6, \; 12, \; 20, \; 20, \; 60, \; 60, \; 90, \; 90, \; 120, \; 180, \; 180, \; 180 , $$
ve toplamları 1024'tür. 6 aileli iki tip, yıldızlar ve 5 elemanlı bir kümedeki bütün üçlülerin aileleridir. Bunların her birinde bir elemanın özel bir rolü vardır ve öbür beş elemanın bütün permütasyonları aileyi korur.
3. Her elemanın tam 5 üçlüde bulunduğu 12 aile vardır. Böyle bir aile $720/12 = 60$ permütasyon tarafından korunur. Bir örnek $123, 125, 134, 146, 156, 236, 245, 246, 345, 356$'dır.
:::

::: solution exr:sset-lean-sperner
Mathlib'deki teorem, büyüklüğün en çok $\binom{c}{\lfloor c/2 \rfloor}$ olduğunu söyler; burada $c$ tipin büyüklüğüdür. `Fin 4` tipi için bu $\binom{4}{2} = 6$'dır. Madde 2 için iki elemanlı bütün kümeleri alırız. $A \subseteq B$ ise ve her ikisinin de iki elemanı varsa $A = B$ olur.

```lean
import Mathlib.Combinatorics.SetFamily.LYM

open Finset

theorem four_le (F : Finset (Finset (Fin 4)))
    (hF : IsAntichain (· ⊆ ·) (F : Set (Finset (Fin 4)))) : #F ≤ 6 := by
  have h := hF.sperner
  simp only [Fintype.card_fin] at h
  exact h.trans (by decide)

theorem four_sharp : ∃ F : Finset (Finset (Fin 4)),
    IsAntichain (· ⊆ ·) (F : Set (Finset (Fin 4))) ∧ #F = 6 := by
  refine ⟨powersetCard 2 univ, ?_, by decide⟩
  intro A hA B hB hne hsub
  simp only [mem_coe, mem_powersetCard] at hA hB
  exact hne (eq_of_subset_of_card_le hsub (by rw [hA.2, hB.2]))
```

Kod, Lean 4.36.0 ve Mathlib ile denetlenmiştir.
:::
