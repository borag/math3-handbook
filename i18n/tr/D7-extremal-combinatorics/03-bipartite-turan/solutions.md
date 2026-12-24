---
title: Çözümler
source: content/D7-extremal-combinatorics/03-bipartite-turan/solutions.md
source_hash: "11edf93e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:zara-opening
1. $\sum_j \binom{c_j}{2}$ toplamı en çok 21'dir. 21 tane bir içeren yedi sütun için bu toplamın en küçük değeri $7 \cdot 3 = 21$'dir ve bu değer yalnızca herhangi iki $c_j$ arasındaki fark en çok 1 ise ortaya çıkar. Ortalama 3 olduğundan bütün $c_j$ sayıları 3'tür.
2. @prop:zara-wide gereğince, $m = 3$ ile, $10 + 3 = 13$'tür.
3. Her sınıfında 5 köşe olan ve $K_{3,3}$ içermeyen iki parçalı bir çizgenin en büyük ayrıt sayısıdır.
:::

::: answer chk:zara-matrix
1. $16 \cdot 4 + 16 = 80$ verir.
2. $(S, j)$ ikililerinin sayımında: $s$ satırdan oluşan bir $S$ kümesi en çok $t - 1$ sütunda bulunur.
3. $z(100, 100; 2, 3)$ için sınır $\sqrt 2 \cdot 1000 + 100 \approx 1514.2$'dir. $z(100, 100; 3, 2)$ için sınır $100 \cdot 100^{2/3} + 200 \approx 2354.4$'tür. İki fonksiyon eşittir, çünkü satırlarla sütunların yerini değiştirebiliriz. Bu yüzden $z(100, 100; 3, 2) \le 1514$ olur.
:::

::: answer chk:zara-reiman
1. $\frac{31}{2} (1 + \sqrt{121}) = 186$. Bu sınıra ulaşılır, çünkü $31 = 5^2 + 5 + 1$ ve 5 bir asaldır.
2. Cauchy-Schwarz eşitsizliği: her doğru aynı sayıda nokta içerir. İkililerin sayımı: herhangi iki nokta yalnızca en çok bir doğru üzerinde değil, tek bir doğru üzerindedir.
3. $q = 2$ için $\frac{1}{2} \cdot 2 \cdot 9 = 9 = \operatorname{ex}(7, C_4)$ olur. Demek ki Füredi'nin formülü burada da geçerlidir, oysa onun teoremi $q > 13$ olmasını ister.
:::

::: answer chk:zara-norm-graph
1. $N(1 + \sqrt 2) = 1 - 2 = -1 = 4$. 5 modülünde 4'ün tersi 4'tür, bu yüzden $1 + \sqrt 2$'nin tersi $4 (1 - \sqrt 2) = 4 + \sqrt 2$'dir. Kontrol: $(1 + \sqrt 2)(4 + \sqrt 2) = 6 + 5 \sqrt 2 = 1$.
2. $N(X) = 0$ eşitliğinin yalnızca $X = 0$ için sağlanmasını gerektirir. Böylece $A_3 + X$ ve $A_i - A_3$ ile bölebiliriz ve $z^2$'nin katsayısı $N(Q)$ sıfır değildir.
3. $125 - 25 = 100$ köşesi vardır, dereceler 24 ve 23'tür.
:::

::: answer chk:zara-even-cycles
1. @lem:zara-ab-paths gereğince çizge, sınıfları iki renk olan iki parçalı bir çizge olmalıdır. $v_0 v_3$ kirişi bir çift sayıyla bir tek sayıyı birleştirir, bu yüzden bu mümkündür. Renkler dönüşümlü gelir ve böyle 2 boyama vardır.
2. $V_i$'deki ayrıtlar yalnızca $V_{i-1}$ ve $V_{i+1}$ kümelerine gider. Ayrıca $F$ iki parçalıdır, bu yüzden @lem:zara-dense madde 2 uygulanır ve çift uzunluklu bir yolun iki ucu aynı düzeydedir.
3. $k = 2$ için $16 \, n^{3/2}$ verir. @thm:tur-kst ile verilen sınır $\frac{1}{2} n^{3/2} + \frac{n}{2}$'dir ve bu çok daha küçüktür.
:::

::: answer chk:zara-wenger
1. 50 köşesi ve 125 ayrıtı vardır. $n = 25$ için sınır $\frac{25}{2} (1 + \sqrt{97}) \approx 135.6$, yani 135'tir.
2. $k$'den fazla farklı $z$ değerine sahip $\gamma(z)$ vektörleri doğrusal bağımlıdır, bu yüzden daha uzun bir döngünün adımları, bazı yönler yalnızca bir kez geçse de birbirini götürebilir.
3. $3 \le 5$ olduğundan $C_6$ içermez, $C_4$ de içermez. Ama bir $C_8$ içerir, bu yüzden çevresi 8'dir.
:::

::: answer chk:zara-exponents
1. Çizge $C_4$ içerir, bu yüzden üs, varsa, en az $\frac{3}{2}$'dir. $K_{3,3}$'ün bir alt çizgesidir, bu yüzden üs en çok $\frac{5}{3}$'tür.
2. $K_{4,7}$ içermeyen bir çizge $K_{4,t}$ de içermez, bu yüzden $\operatorname{ex}(n, K_{4,t}) \ge \operatorname{ex}(n, K_{4,7})$ olur. @thm:tur-kst ile verilen üst sınırın üssü her $t \ge 4$ için $2 - \frac{1}{4}$'tür.
3. $H$ çizgesi iki parçalı değildir, bu yüzden üssü 2'dir.
:::

::: answer chk:zara-unit-distances
1. Vektörler $(3, 4)$, $(4, 3)$, $(3, -4)$, $(4, -3)$ ve bunların ters işaretlileridir, çünkü $(5, 0)$ ızgara için fazla uzundur. Her yön $2 \cdot 1 = 2$ ikili verir, toplam 8 eder.
2. Kenarı 1 olan bir karenin köşeleri.
3. Altı uzaklığının hepsi 1 olan dört nokta düzleme sığmaz: aralarındaki uzaklık 1 olan iki nokta için, her ikisine de 1 uzaklıkta olan yalnızca iki nokta vardır ve bunların arasındaki uzaklık $\sqrt 3$'tür. Önerme bunu göstermez, çünkü $K_4$'ün yalnızca 4 köşesi vardır ve $K_{2,3}$ içermez.
:::

::: answer chk:zara-computing
1. Üç sütunun hepsi eşittir, bu yüzden bir sınıf vardır. Sonraki satırın birleri baştadır ve satır 111 ile en çok bir sütun paylaşır, bu yüzden 100 ya da 000'dır.
2. Birinci düzey 2 tane bir verir ve hiçbir şeye mal olmaz. İkinci düzey 2 tane bir verir ve 2 ikiliye mal olur. Üçüncü düzeyde bir tane bir 2 ikiliye mal olur ve geriye 2 ikili kalmıştır, bu yüzden 1 tane daha vardır. Sınır 5'tir.
3. $\binom{100}{3} = 161\,700$.
:::

## Alıştırmalar

::: solution exr:zara-four
1. $1100$, $1010$, $1001$, $0111$ satırlarında $2 + 2 + 2 + 3 = 9$ tane bir vardır. İlk üç satırdan herhangi ikisi yalnızca birinci sütunu paylaşır ve bunların her biri son satırla bir sütun paylaşır.
2. Sütunlardaki birlerin $c_j$ sayılarının toplamı 9'dur ve $\sum_j \binom{c_j}{2} \le \binom{4}{2} = 6$ olur. Birbirine en yakın seçim olan $3, 2, 2, 2$ seçimi $3 + 1 + 1 + 1 = 6$ verir. Başka her seçimde sayılardan ikisi arasındaki fark en az 2'dir. O zaman bir tane biri büyük sütundan küçük sütuna taşımak toplamı küçültür. Bu yüzden öbür toplamlar 6'dan büyüktür.
3. Toplam tam olarak 6'dır, bu yüzden her satır ikilisi tek bir sütunda geçer. 3 tane bir içeren sütunun birleri $a, b, c$ satırlarında olsun ve $d$ son satır olsun. $ad$, $bd$, $cd$ ikilileri öbür üç sütuna kalır. Bu yüzden matris, satırların ve sütunların sırası farkıyla belirlidir.
:::

::: solution exr:zara-thirteen
1. Sınır $13 \sqrt{13} + 13 \approx 59.87$, yani 59'dur. @thm:zara-reiman ile verilen sınır $\frac{13}{2} (1 + \sqrt{49}) = 52$'dir ve bu gerçek değerdir, çünkü mertebesi 3 olan bir düzlem vardır.
2. Sınır $2^{1/3} \cdot 13 \cdot 13^{2/3} + 2 \cdot 13 \approx 1.25992 \cdot 71.8741 + 26 \approx 116.56$, yani 116'dır.
:::

::: solution exr:zara-squares-seven
1. Kareler $1, 4, 9 = 2$, yani $1, 2, 4$'tür. Karesel kalan olmayanlar $3, 5, 6$'dır.
2. $(2 + \sqrt 3)(1 + 2 \sqrt 3) = 2 + 6 + 5 \sqrt 3 = 1 + 5 \sqrt 3$. $2 + \sqrt 3$'ün normu $4 - 3 = 1$'dir, bu yüzden tersi, eşleniği olan $2 - \sqrt 3 = 2 + 6 \sqrt 3$'tür. $1 + 2 \sqrt 3$'ün normu $1 - 12 = -11 = 3$'tür ve çarpımın normu $1 - 75 = -74 = 3 = 1 \cdot 3$'tür.
3. Burada $2 = 3^2$ olur. Bu yüzden $(3 + \sqrt 2)(3 - \sqrt 2) = 9 - 2 = 0$'dır ve $3 + \sqrt 2$'nin tersi yoktur.
:::

::: solution exr:zara-norm-nine
1. $N(1 + 2 \sqrt 2) = 1 + 4 = 2$. Tersi $(1 - 2 \sqrt 2)/2 = 2 (1 + \sqrt 2) = 2 + 2 \sqrt 2$'dir. Kontrol: $(1 + 2 \sqrt 2)(2 + 2 \sqrt 2) = 2 + 8 + 6 \sqrt 2 = 1$.
2. $g = 1 + \sqrt 2$ olsun. O zaman $g^2 = 3 + 2 \sqrt 2 = 2 \sqrt 2$, $g^3 = 2 \sqrt 2 + 4 = 1 + 2 \sqrt 2$, $g^4 = 8 = 2$ olur. Bu yüzden $g^5 = 2 + 2 \sqrt 2$, $g^6 = \sqrt 2$, $g^7 = 2 + \sqrt 2$ ve $g^8 = 1$ olur. Sıfırdan farklı 8 elemanın hepsi ortaya çıkar. Çift kuvvetlerin normu 1, tek kuvvetlerin normu 2'dir.
:::

::: solution exr:zara-six
*Alt sınır.* Fano düzleminin bir noktasını ve bu noktadan geçen bir doğruyu alın. Noktanın satırında 3 tane bir, doğrunun sütununda 3 tane bir vardır ve bu birlerden biri ortaktır. Silmeden sonra 6 satırda ve 6 sütunda $21 - 3 - 3 + 1 = 16$ tane bir kalır.

*Üst sınır.* 17 tane bir içeren bir matris verilsin. 6 sütun için birbirine en yakın seçim, 3 tane bir içeren beş sütun ve 2 tane bir içeren bir sütundur. Bu yüzden $\sum_j \binom{c_j}{2} \ge 5 \cdot 3 + 1 = 16$ olur. Ama yalnızca $\binom{6}{2} = 15$ satır ikilisi vardır. Bu yüzden bir satır ikilisi iki kez geçer ve bir dikdörtgen vardır. Aynı şey 17'den fazla bir için de geçerlidir.
:::

::: solution exr:zara-order-three
1. $P$ bir nokta olsun. Öbür $q^2 + q$ noktanın her biri $P$'den geçen tek bir doğru üzerindedir ve $P$'den geçen her doğru bu noktalardan $q$ tanesini içerir. $q \ge 1$ için bu, $P$'den geçen $(q^2 + q)/q = q + 1$ doğru verir. $q = 0$ için bir nokta ve bir doğru vardır. İki farklı doğru iki nokta paylaşamaz, çünkü iki nokta yalnız bir doğru üzerindedir. $L \ne M$ iki doğru olsun. $M$'nin bütün noktaları $L$ üzerinde olsaydı $M = L$ olurdu, çünkü her ikisinin de $q + 1$ noktası vardır. Bu yüzden $M$'nin, $L$ üzerinde olmayan bir $P$ noktası vardır. $L$'nin $q + 1$ noktası $P$ ile $q + 1$ doğruyla birleştirilir ve bu doğrular farklıdır, çünkü $L$'nin iki noktasını içeren bir doğru $L$'nin kendisidir. Demek ki bunlar $P$'den geçen bütün doğrulardır. Bunlardan biri $M$'dir, bu yüzden $M$ ile $L$ kesişir.
2. $\{0, 1, 3, 9\}$ kümesinin iki elemanının farkları $\pm 1, \pm 3, \pm 9, \pm 2, \pm 8, \pm 6$'dır. 13 modülünde bunlar $1, 12, 3, 10, 9, 4, 2, 11, 8, 5, 6, 7$'dir, yani sıfırdan farklı her sayı tam olarak bir kez geçer. $x \ne y$ iki nokta olsun. $\{0, 1, 3, 9\}$ kümesinin elemanlarından oluşan ve $x - y = a - b$ eşitliğini sağlayan yalnız bir $(a, b)$ ikilisi vardır. Noktaların her ikisi de $i$'ye ait kümededir ancak ve ancak böyle bir ikili için $i = x - a = y - b$ ise. Bu yüzden tek bir küme her ikisini de içerir. $13 = 3^2 + 3 + 1$ nokta ve bir o kadar da 4 noktalı küme vardır ve matriste $13 \cdot 4 = 52$ tane bir bulunur.
3. Bir noktayı ve bu noktadan geçen bir doğruyu silin. Madde 1 gereğince satırda ve sütunda 4'er tane bir vardır, bunlardan bir tanesi ortaktır. Bu yüzden $52 - 4 - 4 + 1 = 45$ tane bir kalır.
:::

::: solution exr:zara-k23
1. İki köşenin en çok 2 ortak komşusu vardır. Bu yüzden $d_v$ dereceleriyle $\sum_v \binom{d_v}{2} \le 2 \binom{n}{2}$ elde ederiz. $e = e(G)$ olsun. Cauchy-Schwarz eşitsizliği gereğince $\sum_v d_v^2 \ge 4 e^2/n$ olur, ayrıca $\sum_v d_v = 2e$'dir. Bu yüzden $\frac{4 e^2}{n} - 2e \le 2 n (n - 1)$, yani $e^2 - \frac{n}{2} e - \frac{n^2 (n - 1)}{2} \le 0$ olur. Büyük kök şudur:
$$ \frac{1}{2} \left( \frac{n}{2} + \sqrt{\frac{n^2}{4} + 2 n^2 (n - 1)} \right) = \frac{n}{4} \left( 1 + \sqrt{8n - 7} \right) . $$
2. $n = 4$ için sınır $1 + 5 = 6$'dır, yani $K_4$'ün ayrıt sayısıdır ve $K_4$'ün köşeleri $K_{2,3}$ için fazla azdır. Kale çizgesinin derecesi 6'dır, bu yüzden $16 \cdot 6/2 = 48$ ayrıtı vardır ve sınır $4 (1 + 11) = 48$'dir. Aynı satırdaki iki hücrenin ortak komşuları satırın öbür iki hücresidir ve aynı sütundaki iki hücre için de durum aynıdır. Farklı satırlarda ve farklı sütunlarda bulunan iki hücrenin ortak komşuları, dikdörtgenlerinin öbür iki köşesidir. Bu yüzden çizge $K_{2,3}$ içermez.
:::

::: solution exr:zara-paths
$n$ üzerinde tümevarım kullanırız. $n \le k$ ise $e \le \binom{n}{2} \le \frac{(k-1) n}{2}$ olur. $n > k$ olsun ve iddia daha küçük çizgeler için doğru olsun. $G$ bağlantılı değilse bileşenlerinin sınırlarını toplayın. $G$ bağlantılı olsun. $k = 1$ için hiç ayrıt yoktur, bu yüzden $k \ge 2$ ve $n \ge 3$ olsun.

Önce bir $v$ köşesinin derecesinin en çok $\frac{k-1}{2}$ olduğunu varsayalım. Bu köşeyi silin. Geri kalanın en çok $\frac{(k-1)(n-1)}{2}$ ayrıtı vardır ve iddia elde edilir.

Şimdi bütün derecelerin en az $\frac{k}{2}$ olduğunu varsayalım. $v_0 v_1 \dots v_\ell$ en uzun bir yol olsun. Bu yolun $\ell \le k - 1$ ayrıtı vardır ve $\ell \ge 2$'dir, çünkü $G$ bağlantılıdır ve en az 3 köşesi vardır. $v_0$'ın ve $v_\ell$'nin bütün komşuları yol üzerindedir. $I$, $0 \le i \le \ell - 1$ olan ve $v_0 v_{i+1}$ bir ayrıt olan $i$'lerin kümesi, $J$ de aynı aralıktaki $i$'lerden $v_i v_\ell$ bir ayrıt olanların kümesi olsun. O zaman $\lvert I \rvert + \lvert J \rvert \ge \frac{k}{2} + \frac{k}{2} = k > \ell$ olur, bu yüzden her iki kümede de bulunan bir $i$ vardır. O zaman $v_0 v_{i+1} v_{i+2} \dots v_\ell v_i v_{i-1} \dots v_0$, yolun $\ell + 1$ köşesinin hepsinden geçen bir döngüdür. $\ell + 1 \le k < n$ ve $G$ bağlantılı olduğundan, bir ayrıt döngüyü dışarıdaki bir köşeyle birleştirir. Oradan başlayın ve döngüyü dolaşın: bu yolun $\ell + 1$ ayrıtı vardır, bu bir çelişkidir.

Eşitlik için $K_k$'nin $n/k$ ayrık kopyasını alın. Bir yol aynı kopyanın içinde kalır, bu yüzden en çok $k - 1$ ayrıtı vardır ve ayrıt sayısı $\frac{n}{k} \binom{k}{2} = \frac{(k-1) n}{2}$'dir.
:::

::: solution exr:zara-trees
1. $T$'nin köşelerini, $i \ge 1$ olan her $x_i$'nin kendinden öncekiler arasında tek bir komşusu olacak şekilde $x_0, x_1, \dots, x_k$ olarak sıralayın. $x_0$'ı herhangi bir köşeye yerleştirin. Sıra $x_i$'ye geldiğinde, onun önceki komşusu en az $k$ komşusu olan bir $v$ köşesindedir. Bu komşuların en çok $i - 1 \le k - 1$ tanesi kullanılmıştır, çünkü $v$'nin kendisi kullanılmış $i$ köşeden biridir. Bu yüzden $x_i$ için boş bir komşu vardır.
2. $G$'nin $n$ köşesi ve en az $(k - 1) n$ ayrıtı olsun. @lem:zara-dense madde 1 gereğince, $a = k - 1 > 0$ ile, her derecenin en az $k$ olduğu bir alt çizgesi vardır. Bu alt çizge $T$'yi içerir.
3. $K_k$ tam çizgesinin bütün dereceleri $k - 1$'dir ve köşe sayısı $T$'ninkinden azdır.
:::

::: solution exr:zara-loops
1. Koşul $N(2A) = a^2$'dir. $p - 1$ tane $a$ değerinin her biri için $a^2$ sayısı sıfır değildir, bu yüzden @lem:zara-norm gereğince $N(X) = a^2$ olan $p + 1$ tane $X$ elemanı vardır. Her biri, tek bir $A$ için $X = 2A$ biçimindedir. Bu, $(p - 1)(p + 1) = p^2 - 1$ köşe verir.
2. @thm:zara-norm-graph ispatı gereğince bir köşenin derecesi $p^2 - 1$'dir ve ilmeği olan bir köşe için bir eksiktir. Bu yüzden derecelerin toplamı $(p^3 - p^2)(p^2 - 1) - (p^2 - 1) = (p^2 - 1)(p^3 - p^2 - 1)$'dir. Bunun yarısı $p = 3$ için $\frac{1}{2} \cdot 8 \cdot 17 = 68$ ve $p = 7$ için $\frac{1}{2} \cdot 48 \cdot 293 = 7032$'dir.
:::

::: solution exr:zara-eight-cycle
1. $\gamma(z)$ ve $\gamma(w)$ vektörleri doğrusal bağımsızdır, bu yüzden dört nokta birbirinden farklıdır. Her noktadan sonrakine giden adım sırasıyla $t \, \gamma(z)$, $s \, \gamma(w)$, $-t \, \gamma(z)$, $-s \, \gamma(w)$'dir. Bu yüzden ardışık iki nokta, izin verilen bir yöndeki bir doğru üzerindedir. $\gamma(z)$ yönündeki iki doğru farklıdır, çünkü $s \, \gamma(w)$, $\gamma(z)$'nin bir katı değildir. Aynı şey öbür iki doğru için de geçerlidir. Böylece dört farklı nokta ve dört farklı doğru vardır ve bunlar bir $C_8$ oluşturur.
2. Bir $C_8$'in adımları $t_1 \gamma(z_1), \dots, t_4 \gamma(z_4)$ olsun. Burada $4 \le k$ olmasını gerektiren @thm:zara-wenger ispatı gereğince, $z_i$'ler arasındaki her değer en az iki kez geçer ve komşular farklıdır. Bu yüzden $z_1 = z_3$ ve $z_2 = z_4$ olur, $z_1 \ne z_2$'dir ve $t_1 + t_3$ ile $t_2 + t_4$ toplamları 0'dır. Böylece noktalar madde 1'deki gibi bir paralelkenar oluşturur. İlk noktayı $p^k$ yolla, $(z_1, z_2)$'yi $p (p - 1)$ yolla ve $(t_1, t_2)$'yi $(p - 1)^2$ yolla seçeriz. Her $C_8$ 8 kez geçer: 4 ilk nokta ve 2 dolaşma yönü ile. Bu yüzden $\frac{1}{8} p^{k+1} (p - 1)^3$ döngü vardır.
:::

::: solution exr:zara-rhombus
1. $a$ ve $c$ noktalarının her ikisi de $b$'ye ve $d$'ye 1 uzaklıktadır. Bu yüzden bunlar, $b$ ve $d$ merkezli 1 yarıçaplı çemberlerin iki ortak noktasıdır. İki çemberden oluşan şekil, onu $bd$'nin orta noktası etrafında yarım tur döndürürsek değişmez. Bu dönme $b$ ile $d$'nin yerini değiştirir; $a$ ile $c$'nin de yerini değiştirir, çünkü hiçbir ortak nokta orta nokta değildir: öyle olsaydı $a = c$ tek ortak nokta olurdu. Bu yüzden $ac$ ve $bd$'nin orta noktaları aynıdır, bu da $a + c = b + d$ demektir.
2. Vektörleri birbiri ardına seçin. İlk $j$ vektörün $2^{j}$ toplamı birbirinden farklıysa, $v_{j+1}$ bu toplamlardan ikisinin farkı olmamalıdır. Bu, sonlu sayıda vektörü dışarıda bırakır ve uzunluğu 1 olan sonsuz sayıda vektör vardır. $i \notin S$ olmak üzere $S$ ve $S \cup \{i\}$ için toplamlar arasındaki uzaklık 1'dir. Böyle $k \, 2^{k-1} = \frac{1}{2} n \log_2 n$ ikili vardır.
:::

::: solution exr:zara-forest
1. *Alt sınır.* $H$'nin bir köşesinin derecesi en az 2 ise, $\lfloor n/2 \rfloor$ ayrık ayrıtı olan bir çizge $H$ içermez. Aksi hâlde $H$'nin iki ayrık ayrıtı vardır ve $n - 1 \ge \lfloor n/2 \rfloor$ ayrıtlı bir yıldız $H$ içermez. *Üst sınır.* $H$'nin en az iki ayrıtı olduğundan $h \ge 3$ olur. $H$, $h$ köşeli ve $k = h - 1 \ge 2$ ayrıtlı bir $T$ ağacı olana kadar bileşenleri arasına ayrıtlar ekleyin. $H$ içermeyen bir çizge $T$ de içermez, bu yüzden @exr:zara-trees gereğince ayrıt sayısı $(k - 1) n = (h - 2) n$'den azdır.
2. *Alt sınır.* $n \ge s$ olsun. $s - 1$ köşe alın ve her birini bütün öbür köşelerle birleştirin. Her ayrıt bu $s - 1$ köşeden birine değer, bu yüzden $s$ ayrık ayrıt yoktur. En az $(s - 1)(n - s + 1)$ ayrıt vardır. *Üst sınır.* $G$'nin $s$ ayrık ayrıtı olmasın ve ayrık ayrıtların mümkün olan en büyük $m \le s - 1$ sayısını alın. $U$ bunların $2m$ ucunun kümesi olsun. Hiçbir ayrıt $U$ dışındaki iki köşeyi birleştirmez. $ab$ bu $m$ ayrıttan biri olsun. $a$ ve $b$'nin $U$ dışında farklı $a'$ ve $b'$ komşuları varsa, $ab$ yerine alınan $aa'$ ve $bb'$ ile $m + 1$ ayrık ayrıt elde edilir, bu bir çelişkidir. Bu yüzden ya $a$, $b$ köşelerinden birinin $U$ dışında komşusu yoktur ya da her ikisinin orada aynı tek bir komşusu vardır. Her iki durumda da $a$ ve $b$'den dışarıya en çok $n + 1$ ayrıt gider. Bu yüzden $e(G) \le \binom{2m}{2} + m (n + 1) \le \binom{2s}{2} + (s - 1)(n + 1)$ olur. $n$ ile bölündükten sonra her iki sınır da $s - 1$'e yakınsar.
3. Bir çizge $s$ ayrıtlı bir yıldız içermez ancak ve ancak bütün dereceleri en çok $s - 1$ ise. Bu yüzden $\operatorname{ex}(n, H) \le \frac{(s-1) n}{2}$ olur. $0 \le i < s$ olmak üzere $n = js + i$ için $K_s$'nin $j$ ayrık kopyasını alın; bunların $j \binom{s}{2} \ge \frac{(s-1)(n - s)}{2}$ ayrıtı vardır. Bu yüzden limit $\frac{s-1}{2}$'dir. Madde 2'deki ormanın ayrıt sayısı aynıdır ama limiti iki kat büyüktür.
:::

::: solution exr:zara-unit-four-thirds
1. $P$'nin çember üzerindeki noktalarının sayısının bütün çemberler üzerinden toplamı $2U$'dur. En çok iki nokta içeren çemberleri çıkarın. Bu, toplamdan en çok $2n$ eksiltir. Öbür çemberlerin her birinde ardışık noktaları yaylarla birleştirin. $j \ge 3$ nokta içeren bir çember, farklı ikililer arasında $j$ yay verir, bu yüzden en az $2U - 2n$ yay vardır. İki nokta, yarıçapı 1 olan en çok iki çember üzerindedir, bu yüzden her ikili en çok iki yayla birleştirilir. Birleştirilen her ikili için bir yay tutun. Sayısı en az $U - n$ olan bu yaylar, $P$ üzerinde bir çizgenin ayrıtlarıdır. İki çemberin en çok iki ortak noktası vardır, bu yüzden kesişen ayrıt ikililerinin sayısı en çok $2 \binom{n}{2} \le n^2$'dir. @exr:altr-unit-circles alıştırmasındaki gibi, çizgenin kesişme sayısı en çok bu sayıdır.
2. $m \ge U - n$ ayrıt sayısı olsun. $m < 4n$ ise $m \le 4 n^{4/3}$ olur. $m \ge 4n$ ise @thm:altr-crossing-lemma $\frac{m^3}{64 n^2} \le n^2$ verir, bu yüzden $m \le (64 n^4)^{1/3} = 4 n^{4/3}$ olur. Her iki durumda da $U \le 4 n^{4/3} + n \le 5 n^{4/3}$ olur.
3. Birinci türden bir nokta ile ikinci türden bir nokta arasındaki uzaklığın karesi $\frac{1}{2} (\cos^2 \alpha + \sin^2 \alpha) + \frac{1}{2} (\cos^2 \beta + \sin^2 \beta) = 1$'dir. Birinci türden $\lfloor n/2 \rfloor$ ve ikinci türden $\lceil n/2 \rceil$ nokta alın. Bu, $\lfloor n/2 \rfloor \lceil n/2 \rceil = \lfloor n^2/4 \rfloor$ ikili verir.
:::

::: solution exr:zara-theta
$G$'nin $n$ köşesi ve en az $30 \, n^{4/3}$ ayrıtı olsun ve $\theta_{3,3}$ içermediğini varsayalım. Ayrıtların en az yarısını içeren iki parçalı bir alt çizgenin en az $15 \, n^{1/3} \cdot n$ ayrıtı vardır. @lem:zara-dense madde 1 gereğince, bunun bütün dereceleri $\delta = 15 \, n^{1/3}$'ten büyük olan bir $G'$ alt çizgesi vardır. $G'$'nün bir $x$ köşesinden başlayan düzeyleri alın.

1. $V_1$ ile $V_2$ arasında en az $3 (\lvert V_1 \rvert + \lvert V_2 \rvert)$ ayrıt olduğunu varsayalım. @lem:zara-dense gereğince bu çizgenin bir $D$ alt çizgesinin bütün dereceleri en az 4'tür. $y \in V_1$, $D$'nin bir köşesi olsun ve $b_1, b_2, b_3 \in V_2$, $y$'nin $D$'deki komşuları olsun. Her $b_i$'nin $V_1$'de $y$'den başka en az 3 komşusu vardır. Bu yüzden $a_i$ ile $b_i$ komşu olacak şekilde farklı $a_1, a_2, a_3 \ne y$ seçebiliriz. Üç $x a_i b_i y$ yolu bir $\theta_{3,3}$ oluşturur, bu bir çelişkidir.
2. $v \in V_3$ köşesinin, üç farklı $a_1, a_2, a_3$ ebeveyni olan $b_1, b_2, b_3 \in V_2$ komşuları olduğunu varsayalım. O zaman $x a_i b_i v$ yolları bir $\theta_{3,3}$ oluşturur.
3. $V_2$ ile $V_3$ arasında en az $6 (\lvert V_2 \rvert + \lvert V_3 \rvert)$ ayrıt olduğunu varsayalım. Her $v \in V_3$ için, yalnızca en çok iki ebeveynden birine, daha çok ayrıt veren ebeveyne sahip olan komşulara giden ayrıtları tutun. En az $3 (\lvert V_2 \rvert + \lvert V_3 \rvert)$ ayrıt kalır, bu yüzden bütün dereceleri en az 4 olan bir $D$ alt çizgesi vardır. $y \in V_2$, $D$'nin ebeveyni $a$ olan bir köşesi olsun ve $v_1, v_2, v_3 \in V_3$, $y$'nin $D$'deki komşuları olsun. $v_i$'nin $D$'deki bütün komşularının ebeveyni $y$'ninkiyle aynıdır, yani $a$'dır. Her $v_i$'nin $D$'de $y$'den başka en az 3 komşusu vardır, bu yüzden $b_i$ ile $v_i$ komşu olacak şekilde farklı $b_1, b_2, b_3 \ne y$ seçebiliriz. $a b_i v_i y$ yolları bir $\theta_{3,3}$ oluşturur, bu bir çelişkidir.
4. $m = n^{1/3} \ge 1$ olsun, yani $\delta = 15m$. $\lvert V_1 \rvert > \delta$ olur. $V_1$'deki ayrıtlar $\delta \lvert V_1 \rvert < \lvert V_1 \rvert + 3 (\lvert V_1 \rvert + \lvert V_2 \rvert)$ verir, bu yüzden $\lvert V_2 \rvert > \frac{\delta - 4}{3} \lvert V_1 \rvert \ge \lvert V_1 \rvert$ olur. $V_2$'deki ayrıtlar $\delta \lvert V_2 \rvert < 3 (\lvert V_1 \rvert + \lvert V_2 \rvert) + 6 (\lvert V_2 \rvert + \lvert V_3 \rvert) \le 12 \lvert V_2 \rvert + 6 \lvert V_3 \rvert$ verir, bu yüzden $\lvert V_3 \rvert > \frac{\delta - 12}{6} \lvert V_2 \rvert$ olur. $15m - 12 \ge 3m$ ve $15m - 4 \ge 11m$ olduğundan $\lvert V_3 \rvert > \frac{3m}{6} \cdot \frac{11m}{3} \cdot 15m > m^3 = n$ elde ederiz. Bu imkânsızdır.
:::

::: solution exr:zara-girth-deletion
1. Ayrıt sayısının beklenen değeri $p \binom{n}{2}$'dir ve bu, 1'e yakınsayan bir çarpan farkıyla $\frac{1}{2} n^{1 + b}$'dir. @prop:altr-short-cycles gereğince uzunluğu $2k$ olan döngülerin sayısının beklenen değeri, yine böyle bir çarpan farkıyla $\frac{1}{4k} n^{2kb}$'dir. $2kb < 1 + b$ ise, yani $b < \frac{1}{2k-1}$ ise, büyük $n$ için ikincisi daha küçüktür; $b = \frac{1}{2k-1}$ için de öyledir, çünkü $\frac{1}{4k} < \frac{1}{2}$'dir. $b > \frac{1}{2k-1}$ ise döngü sayısının ayrıt sayısına oranı sonsuza ıraksar. Yöntem her döngü için bir ayrıt siler, bu yüzden kalan ayrıtlar için verdiği sınır negatiftir. $n^{1 + 1/k}$ ayrıt için $b = \frac{1}{k}$ gerekir ve bu, $k \ge 2$ için $\frac{1}{2k-1}$'den büyüktür. Bu yüzden yöntemin verdiği en iyi üs $1 + \frac{1}{2k-1}$'dir.
2. Çizgenin en az $(n^{1/k} + 1) n$ ayrıtı olduğunu varsayalım. @lem:zara-dense gereğince bütün dereceleri $n^{1/k} + 1$'den büyük olan bir alt çizgesi vardır. Bu alt çizgenin bir $x$ köşesinden başlayan $V_i$ düzeylerini alın. $0 \le i \le k - 1$ olsun. $V_i$ içindeki bir ayrıt, uzunluğu en çok $2i + 1 \le 2k$ olan bir döngü verirdi. $V_{i+1}$'in $V_i$'de iki komşusu olan bir köşesi, uzunluğu en çok $2i + 2 \le 2k$ olan bir döngü verirdi. Bu yüzden $V_i$'nin her köşesinin $V_{i-1}$'de en çok bir komşusu vardır, $V_i$'de hiç komşusu yoktur, $V_{i+1}$'de ise $n^{1/k}$'den fazla komşusu vardır ve $V_i$'nin farklı köşelerinin $V_{i+1}$'deki komşuları farklıdır. Bu yüzden $\lvert V_{i+1} \rvert > n^{1/k} \lvert V_i \rvert$ ve $\lvert V_k \rvert > n$ olur. Bu bir çelişkidir.
:::

::: solution exr:zara-equality-graph
1. $G$'nin komşuluk matrisinde $2 e(G) = \frac{n}{2} (1 + \sqrt{4n - 3})$ tane bir vardır ve hiç dikdörtgen yoktur. @thm:zara-reiman gereğince bu, bir projektif düzlemin geliş matrisidir. Bu yüzden herhangi iki satır tek bir sütun paylaşır, bu da herhangi iki köşenin tek bir ortak komşusu olduğunu söyler. Bütün sütunlardaki birlerin sayısı aynı $q + 1$ sayısıdır, bu yüzden bütün dereceler eşittir.
2. $n = 1$ için sınır $\frac{1}{2}$'dir, bu yüzden eşitlik mümkün değildir; $n = 2$ için de iki köşenin ortak komşusu yoktur. $n \ge 3$ olsun. Madde 1 gereğince $G$ çizgesi bir dostluk çizgesidir ve @thm:srg-friendship onun bir yel değirmeni çizgesi olduğunu söyler: bir köşeyi paylaşan birkaç üçgen. İki ya da daha çok üçgen varsa, ortak köşenin derecesi en az 4, öbürlerininki 2'dir. Bütün dereceler eşittir, bu yüzden tek bir üçgen vardır. $K_3$ için sınır $\frac{3}{4} (1 + 3) = 3$'tür ve eşitlik sağlanır.
3. $M^2 = M M^{\mathsf T}$ matrisinin iki satıra karşılık gelen elemanı, bu satırların paylaştığı sütunların sayısıdır. Bu yüzden $M^2 = J + qI$ olur; burada $J$ birlerden oluşan matristir ve $n = q^2 + q + 1$'dir. Birlerden oluşan vektör, $M$'nin $q + 1$ özdeğerine ait bir özvektörüdür. Buna ortogonal olan her $v$ özvektörü için $Jv = 0$ olur, bu yüzden $M^2 v = qv$'dir ve özdeğeri $\sqrt q$ ya da $-\sqrt q$'dur. Bu yüzden $M$'nin izi, bir $j$ tam sayısı için $q + 1 + j \sqrt q$'dur. İz bir tam sayıdır ve $\sqrt q$ irrasyoneldir, bu yüzden $j = 0$ olur. İz, köşegendeki birlerin sayısıdır, bu yüzden bu sayı $q + 1$'dir.
4. Köşegendeki birlerin yerine sıfır koyun. Sonuç, $C_4$ içermeyen bir çizgenin komşuluk matrisidir. Ayrıt sayısı $\frac{1}{2} \left( (q + 1)(q^2 + q + 1) - (q + 1) \right) = \frac{1}{2} q (q + 1)^2$'dir. Bir $q$ asalı ve @thm:tur-polarity içindeki kutupluluğun matrisi için bu, kutupluluk çizgesidir.
:::

::: solution exr:zara-triples
Paketin `Triples` fonksiyonu bunları sayar. $\binom{100}{3} = 161\,700$ üçlüden 44 620 tanesinin ortak komşusu yoktur, 37 832 tanesinin bir, 79 248 tanesinin iki ortak komşusu vardır. Kontrol: 24 köşenin derecesi 23, 76 köşenin derecesi 24'tür, bu yüzden bir köşe ve onun üç komşusundan oluşan $24 \binom{23}{3} + 76 \binom{24}{3} = 42\,504 + 153\,824 = 196\,328$ ikili vardır. Bu, $37\,832 + 2 \cdot 79\,248$'dir.

$N(A - B) = ab$ ile hiçbir köşenin ilmeği yoktur, bu yüzden 100 köşenin hepsinin derecesi 24'tür ve 1188 yerine 1200 ayrıt vardır. Şimdi 43 300 üçlünün ortak komşusu yoktur, 34 400 üçlünün bir, 84 000 üçlünün iki ortak komşusu vardır. Kontrol: $100 \binom{24}{3} = 202\,400 = 34\,400 + 2 \cdot 84\,000$. Yine hiçbir üçlünün üç ortak komşusu yoktur.
:::

::: solution exr:zara-lean
Madde 1 için, dokuz dikdörtgenin her birine ait koşulu $M_{ij} + M_{ij'} + M_{i'j} + M_{i'j'} \le 3$ olarak yazın. Her eleman 9 dikdörtgenin 4'ünde bulunur. Bu yüzden dokuz koşulun toplamı, birlerin $S$ sayısı için $4S \le 27$'dir ve $S \le 6$ olur. `omega` taktiği bunu bulur.

```lean
import Mathlib.Algebra.BigOperators.Fin
import Mathlib.LinearAlgebra.Matrix.Notation
import Mathlib.Tactic.NormNum

/-- A matrix of zeros and ones with 3 rows and 3 columns and without a rectangle
has at most 6 ones. -/
example (M : Matrix (Fin 3) (Fin 3) ℕ) (h01 : ∀ i j, M i j ≤ 1)
    (h : ∀ i i' j j', i < i' → j < j' →
      ¬ (M i j = 1 ∧ M i j' = 1 ∧ M i' j = 1 ∧ M i' j' = 1)) :
    ∑ i, ∑ j, M i j ≤ 6 := by
  have key : ∀ i i' j j', i < i' → j < j' → M i j + M i j' + M i' j + M i' j' ≤ 3 := by
    intro i i' j j' hi hj
    have := h i i' j j' hi hj
    have := h01 i j
    have := h01 i j'
    have := h01 i' j
    have := h01 i' j'
    omega
  have a := fun i i' hi => key i i' 0 1 hi (by decide)
  have b := fun i i' hi => key i i' 0 2 hi (by decide)
  have c := fun i i' hi => key i i' 1 2 hi (by decide)
  have := a 0 1 (by decide)
  have := a 0 2 (by decide)
  have := a 1 2 (by decide)
  have := b 0 1 (by decide)
  have := b 0 2 (by decide)
  have := b 1 2 (by decide)
  have := c 0 1 (by decide)
  have := c 0 2 (by decide)
  have := c 1 2 (by decide)
  simp only [Fin.sum_univ_three]
  omega

/-- Six ones are possible. -/
example : ∃ M : Matrix (Fin 3) (Fin 3) ℕ, (∀ i j, M i j ≤ 1) ∧
    (∀ i i' j j', i < i' → j < j' →
      ¬ (M i j = 1 ∧ M i j' = 1 ∧ M i' j = 1 ∧ M i' j' = 1)) ∧
    ∑ i, ∑ j, M i j = 6 :=
  ⟨!![1, 1, 0; 0, 1, 1; 1, 0, 1], by simp [Fin.forall_fin_succ], by simp [Fin.forall_fin_succ],
    by simp [Fin.sum_univ_three]⟩
```

Madde 2 için, $\binom{n}{2}^2$ dikdörtgen vardır ve her eleman bunların $(n - 1)^2$ tanesinde bulunur. Bu yüzden $(n - 1)^2 S \le 3 \binom{n}{2}^2$, yani $S \le \frac{3}{4} n^2$ olur. Bu, $n^{3/2}$ mertebesinden uzaktır. $n = 3$ için yuvarlamadan sonra 6 verir, ama $n = 4$ için 12 verir, doğru değer ise 9'dur.
:::
