---
title: Çözümler
source: content/D7-extremal-combinatorics/12-hypergraph-containers/solutions.md
source_hash: "d10e8361"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hcon-opening
1. 7 tane vardır: dört yıldız $K_{1,3}$ ve $K_{2,2}$ çizgeleri olan üç 4-döngü. Dört köşe üzerinde üçgen içermeyen bir maksimal çizgenin tek döngüsü yoktur, bu yüzden iki parçalıdır ve tam iki parçalıdır.
2. O zaman @eq:hcon-short-list $2^{(1/2 + \varepsilon) n^2}$ sınırını verir. Bu, $[n]$ üzerindeki bütün çizgelerin sayısı olan $2^{\binom n2}$ sayısından daha kötüdür.
3. Hayır. Hiçbir $y_j$'nin hem $x_1$'e hem $x_2$'ye bağlı olmadığını varsayalım. O zaman $x_1 x_2$ ayrıtını ekleyebiliriz ve hiçbir üçgen ortaya çıkmaz.
:::

::: answer chk:hcon-graphs
1. 1'i sorarız ve cevap “hayır” olur. Geriye $2, 3, \dots, 8$ yolu kalır. İki açık komşusu olan ilk köşe 3'tür ve cevap “hayır” olur. Şimdi $2, 4, 5, 6, 7, 8$ açıktır ve iki açık komşusu olan ilk köşe 5'tir. Cevap “evet” olur, bu yüzden $4, 5, 6$ çıkarılır. Üç köşe açıktır ve $S(I) = \{5\}$, $A(I) = \{2, 7, 8\}$ olur.
2. Her açık kümede bütün dereceler eşittir, bu yüzden $v_1, v_2, \dots$ köşelerini bu sırayla sorarız. Son köşe $v_n$ hiçbir zaman sorulmaz. Demek ki parmak izleri $\emptyset$ ve $1 \le i \le n - 1$ için $\{v_i\}$ kümeleridir. $\emptyset$ ve $\{v_n\}$ kümelerinin parmak izi $\emptyset$ olur.
3. $F_m$ içindeki bütün dereceler için $d - 1$ alt sınırını verir. Bu, $d \le \sqrt m + 2$ sınırı için ve $G$'yi yoğun yapan $\sum_z d_U(z) \ge D \lvert U \rvert$ eşitsizliği için kullanılır.
:::

::: answer chk:hcon-lemma
1. Üç $\Delta_\ell$ sayısının hepsi 1'dir. $\ell = 1$ için $1 \le \frac1r$ gerekir, bu yüzden $r = 1$ olur. $\ell = 3$ için $(b/7)^2 \ge 1$ gerekir, bu yüzden $b \ge 7$ olur.
2. $\ell = 1$ için olan koşul.
3. Bu cümle $I$'nın bir fonksiyonunu tanımlar. Tanım ise $S(I)$'nın bir fonksiyonunu ister. Aynı parmak izine sahip iki bağımsız kümenin aynı kapsayıcıya sahip olduğunu göstermeliyiz. Bu özellik olmadan kapsayıcıları sayamayız.
:::

::: answer chk:hcon-proof
1. Geriye $235, 246, 257$ ve $347$ üçlüleri kalır. 2 sayısı bunların üçünde bulunur ve diğer her sayı en çok ikisinde bulunur. Bu yüzden sıradaki soru 2 içindir.
2. @alg:hcon-round içindeki Adım 5'te kullanılır ve @lem:hcon-round için madde 2 buna ihtiyaç duyar. Bu olmadan bir $T$ kümesinin $\mathcal{G}^*$ içinde büyük bir derecesi olabilirdi. O zaman sonraki aile kendi derece sınırlarını sağlamaz ve sonraki turun birçok köşeyi dışladığını bilemeyiz.
3. En çok iki tur vardır. Birincisi ayrıtlardan tek tek köşelerin bir listesini yapar. Kendisi yeterince köşe dışlamazsa, ikincisi bu listedeki köşeleri sorar. Bütün cevaplar “hayır” olur, bu yüzden bunların hepsini dışlar.
:::

::: answer chk:hcon-main
1. Çizgenin 4 köşesi ve 5 ayrıtı vardır, bu yüzden $\frac{5-1}{4-2} = 2$ verir. İçindeki üçgenler de 2 verir. Diğer alt çizgeler daha azını verir. Demek ki $m_2 = 2$ olur.
2. Süreç hemen durur. Bu yüzden $S = \emptyset$ ve $f(S) = V$ olur.
3. @ex:hcon-two-densities gereğince $m_2(C_4) = \frac32$ olur, bu yüzden kuvvet $n^{2 - 2/3} = n^{4/3}$'tür. 4-döngü içermeyen bir çizgenin yaklaşık $\frac12 n^{3/2}$ ayrıtı olabilir. Demek ki büyük $n$ için parmak izi böyle bir çizgenin küçük bir parçasıdır.
:::

::: answer chk:hcon-counting
1. Limit $\frac13$'tür. Turán teoremi gereğince $\operatorname{ex}(n, K_4) = \big( \frac13 + o(1) \big) n^2$ olur.
2. $\varepsilon' = 0.001$ alırız. O zaman $D \le (0.25 - 0.24 + 0.006)\, n^2 = 0.016\, n^2$ olur.
3. Bu kapsayıcıların hepsinin birlikte en çok $2^{(1/4 - \eta) n^2 + o(n^2)}$ alt çizgesi vardır. Bu, sayısı $2^{\lfloor n^2/4 \rfloor}$ ya da daha fazla olan üçgensiz çizgelerin küçük bir parçasıdır.
:::

::: answer chk:hcon-random-turan
1. @ex:hcon-two-densities gereğince $m_2(K_4) = \frac52$ olur. Bu yüzden $0 \le a < \frac25$ için geçerlidir: o zaman bütün büyük $n$ için $n^{-a} \ge C n^{-2/5}$ olur. $a = \frac25$ için $C$ sabiti önem taşır.
2. İlk adımda. $V_p$, $I$'yı içeriyorsa $S(I)$'yı da içerir ve bunun olasılığı $p^{\lvert S \rvert}$'dir. Bu çarpan, bütün parmak izleri üzerinden alınan toplamı küçük yapar.
3. Üçgen. Maksimum olan 2'yi verir ve çizgenin bütünü yalnızca $\frac{4-1}{4-2} = \frac32$ verir.
:::

::: answer chk:hcon-applications
1. $\{2, 3, 4, 5\}$ kapsayıcısı. Bunun içinde kalan toplamlar $2 + 2 = 4$ ve $2 + 3 = 5$'tir.
2. İki elemanın toplamı en az $2 \lfloor n/2 \rfloor + 2 > n$ olur. Bu yüzden toplam bir eleman değildir. Kümenin $n - \lfloor n/2 \rfloor = \lceil n/2 \rceil$ elemanı vardır.
3. Böyle bir $\{x, 2x\}$ ayrıtının yalnızca iki elemanı vardır, ama bütün ayrıtların üç elemanı olmalıdır. Bize yalnızca her toplamsız kümenin bağımsız olması gerekir. Bazı yasak kümeleri dışarıda bırakırsak bu doğrudur.
:::

::: answer chk:hcon-computing
1. 1 kümedeyken $z = 2$'ye ulaşıldığında, $1 + 1 = 2$ olduğu için `sums` değişkeninin 2 numaralı biti 1'dir. Bu yüzden test başarısız olur ve 2 kümeye konmaz.
2. $v$ köşesinin iki açık komşusu vardır. “Evet” cevabı $v$'yi ve bu ikisini çıkarır.
3. $R = 20$'dir. $R < 20$ için algoritma önce 1 köşesini sorar ve $\{1\}$ kümesinin parmak izi $\{1\}$ olur.
:::

## Alıştırmalar

::: solution exr:hcon-two-densities
*$K_{3,3}$ çizgesi.* 6 köşesi ve 9 ayrıtı vardır ve $\frac{9-1}{6-2} = 2$ verir. 5 köşeli bir alt çizgenin en çok $K_{2,3}$'ün 6 ayrıtı vardır ve en çok $\frac53$ verir. 4 köşeli bir alt çizgenin en çok 4 ayrıtı vardır ve en çok $\frac32$ verir. 3 köşeli bir alt çizge en çok 1 verir. Demek ki $m_2(K_{3,3}) = 2$ olur ve kuvvet $n^{-1/2}$'dir.

*$K_5$ çizgesi.* $v$ köşeli bir alt çizgenin en çok $\binom v2$ ayrıtı vardır ve şu geçerlidir:
$$ \frac{\binom v2 - 1}{v - 2} = \frac{(v-2)(v+1)}{2(v-2)} = \frac{v+1}{2} . $$
Bu, $v = 5$ için en büyüktür. Demek ki $m_2(K_5) = 3$ olur ve kuvvet $n^{-1/3}$'tür.
:::

::: solution exr:hcon-four-cycles
1. $N = \binom n2$ köşesi vardır. Dört nokta üç 4-döngü taşır. Bu yüzden $3 \binom n4$ ayrıtı vardır.
2. Bir $xy$ ikilisi, diğer iki $z, w$ noktasının sıralı bir seçimiyle $x, y, z, w$ 4-döngülerinde bulunur. Bu yüzden $\Delta_1 = (n-2)(n-3)$ olur. Ortak bir noktası olan iki $xy, yz$ ikilisi, dördüncü noktanın her seçimi için bir tane olmak üzere $n - 3$ döngüde bulunur. Ortak noktası olmayan iki ikili 2 döngüde bulunur. $n \ge 5$ için $n - 3 \ge 2$ olur, bu yüzden $\Delta_2 = n - 3$'tür. Bir 4-döngünün üç ayrıtı bir yol oluşturur ve dördüncü ayrıtı belirler. Bu yüzden $\Delta_3 = \Delta_4 = 1$ olur.
3. $r \le e/\Delta_1$ gerekir. $\mathcal{C}_n$'nin her köşesinin derecesi $\Delta_1$'dir, bu yüzden $4 e = N \Delta_1$ olur. Dolayısıyla koşul $r \le \frac N4$'tür ve en büyük değer $\big\lfloor \frac14 \binom n2 \big\rfloor$ olur.
:::

::: solution exr:hcon-maximal-five
1. $G$'nin bir 5-döngü içerdiğini varsayalım. Altıncı bir ayrıt bu döngünün bir kirişidir ve bir üçgen oluşturur. Demek ki $G$, 5-döngüdür. $G$'nin 5-döngü içermediğini varsayalım. Üçgeni yoktur, bu yüzden tek döngüsü yoktur ve tarafları $A$ ve $B$ olan iki parçalı bir çizgedir. $A$ ile $B$ arasındaki bütün ayrıtlar üçgen oluşmadan eklenebilir, bu yüzden hepsi $G$'dedir. Taraflardan hiçbiri boş değildir, çünkü ayrıtsız çizge maksimal değildir.
2. Bu çizgelerin hepsi maksimaldir: tam iki parçalı bir çizgenin bir tarafının içindeki yeni bir ayrıt, diğer tarafın her köşesiyle bir üçgen oluşturur. 5 tane $K_{1,4}$ yıldızı, $\binom52 = 10$ tane $K_{2,3}$ çizgesi ve $\frac{4!}{2} = 12$ döngü vardır. Hepsi birlikte 27 eder.
:::

::: solution exr:hcon-sum-free-four
Bunlar şunlardır:
$$ \emptyset, \ \{1\}, \ \{2\}, \ \{3\}, \ \{4\}, \ \{1, 3\}, \ \{1, 4\}, \ \{2, 3\}, \ \{3, 4\} . $$
$\{1, 2\}$ ve $\{2, 4\}$ ikilileri, $1 + 1 = 2$ ve $2 + 2 = 4$ olduğu için listede yoktur. Üç elemanlı bir küme ya bu ikililerden birini içerir ya da $\{1, 3, 4\}$'tür ve $1 + 3 = 4$ olur. Demek ki 9 toplamsız alt küme vardır. Listedeki dört ikili daha büyük bir toplamsız kümenin içinde değildir.
:::

::: solution exr:hcon-path-seven
1. *$\{2, 5, 7\}$ kümesi.* Derecesi 2 olan ilk köşe 2'dir ve cevap “evet” olur. Bu yüzden $1, 2, 3$ çıkarılır. $4, 5, 6, 7$ yolunda derecesi 2 olan ilk köşe 5'tir. Cevap “evet” olur ve $4, 5, 6$ çıkarılır. Demek ki $S = \{2, 5\}$ ve $A = \{7\}$ olur.

*$\{1, 3, 7\}$ kümesi.* 2, 4 ve 6 için cevaplar “hayır” olur. Şimdi $1, 3, 5, 7$ açıktır. Bunlar aralarında ayrıt olmayan dört köşedir ve 1'i sorarız. Cevap “evet” olur. Demek ki $S = \{1\}$ ve $A = \{3, 5, 7\}$ olur.

2. Diğer çalıştırmalar aynı yolla bulunur.

| $S(I)$ | $A(I)$ | bağımsız $I$ kümelerinin sayısı |
| --- | --- | --- |
| $\emptyset$ | $\{3, 5, 7\}$ | 8 |
| $\{1\}$ | $\{3, 5, 7\}$ | 8 |
| $\{2\}$ | $\{4, 6, 7\}$ | 6 |
| $\{4\}$ | $\{1, 6, 7\}$ | 6 |
| $\{6\}$ | $\{1, 3\}$ | 4 |
| $\{2, 5\}$ | $\{7\}$ | 2 |

Toplam 34'tür ve bu, yolun bütün bağımsız kümelerinin sayısıdır.
:::

::: solution exr:hcon-same-fingerprint
1. $J$ bağımsız ve $S(J) = S$ ise @lem:hcon-graph-container gereğince $A(J) = A$ ve $S \subseteq J \subseteq S \cup A$ olur. Demek ki $T = J \setminus S \subseteq A$ olmak üzere $J = S \cup T$ olur ve $T$ bağımsızdır.

Şimdi $T \subseteq A$ bağımsız olsun ve $J = S \cup T$ olsun. $S$'nin elemanlarının komşuları çıkarılmıştır, bu yüzden $A$'nın hiçbir köşesi $S$'nin bir elemanının komşusu değildir. Dolayısıyla $J$ bağımsızdır. $I$ ve $J$ için çalıştırmaları karşılaştıralım. $I$ için çalıştırmada sorulan bir $v$ köşesi çıkarılır, bu yüzden $v \notin A$ ve $v \notin T$ olur. Demek ki $v \in J$ ancak ve ancak $v \in S$ ise doğrudur ve bu da ancak ve ancak $v \in I$ ise geçerlidir. Bütün cevaplar aynıdır. Bu yüzden çalıştırmalar eşittir ve $S(J) = S$ olur.

8-döngünün tablosunda $A(I)$'nın bağımsız alt kümelerini sayarız. $\{2, 4, 6, 8\}$ kümesinin ayrıtı yoktur ve $2^4 = 16$ verir. $\{3\} \cup \{5, 6, 7\}$ kümesi $2 \cdot 5 = 10$ verir. $5, 6, 7, 8$ yolu 8 verir. $\{2\} \cup \{7, 8\}$ kümesi $2 \cdot 3 = 6$ verir. $\{2, 4\}$ ve $\{6, 7\}$ kümeleri 4 ve 3 verir.

2. Yeni kural için $S = S(I)$ olsun. $S$ için çalıştırmanın $I$ için çalıştırmaya eşit olduğunu gösterelim. Bir adıma kadar aynı olduklarını varsayalım ve $M$, en büyük dereceli açık köşelerin kümesi olsun. $M \cap I$ boşsa $M \cap S$ de boştur ve her iki çalıştırma $M$'nin ilk köşesini “hayır” cevabıyla alır. $M \cap I$ boş değilse $I$ için çalıştırma bunun ilk köşesi $v$'yi alır ve $S$'ye koyar. Bu yüzden $v \in M \cap S$ olur. $M \cap S \subseteq M \cap I$ olduğundan $v$ köşesi $M \cap S$'nin de ilk köşesidir. Demek ki $S$ için çalıştırma da onu alır. Dolayısıyla $A(I)$ kümesi yalnızca $S$'yi kullanan bir çalıştırmanın sonucudur ve $S \cup A(I)$ kapsayıcısı $S$ tarafından belirlenir.
:::

::: solution exr:hcon-regular
1. $U$'daki köşelerin derecelerinin toplamı $d \lvert U \rvert$'dur. Bu toplam $U$'nun içindeki her ayrıtı iki kez, $U$'dan $V \setminus U$'ya giden her ayrıtı bir kez sayar. İkinci türden en çok $d(n - \lvert U \rvert)$ ayrıt vardır. Bu yüzden $2 e(G[U]) \ge d \lvert U \rvert - d (n - \lvert U \rvert)$ olur.
2. $A$, $\lvert A \rvert > R$ olan bir açık küme olsun. Madde 1 gereğince ortalama derecesi en az şu kadardır:
$$ d \Big( 2 - \frac{n}{\lvert A \rvert} \Big) \ge d \Big( 2 - \frac{2}{1 + \varepsilon} \Big) = \frac{2 \varepsilon d}{1 + \varepsilon} \ge \varepsilon d . $$
Bu yüzden her “evet” cevabı $\varepsilon d$'den fazla köşe çıkarır. Çıkarılan bütün köşeler farklıdır. Dolayısıyla en çok $\frac{n}{\varepsilon d}$ tane “evet” cevabı vardır.
3. Bir bağımsız küme, parmak izi $S$ ile ve $A(I)$'nın bir alt kümesiyle verilir ve $A(I)$ yalnızca $S$'ye bağlıdır. $\sum_{s \le x} \binom ns \le \big( \frac{en}{x} \big)^x$ eşitsizliğini $0 < x \le n$ için kullanırız. $\varepsilon = d^{-1/2}$ ve $x = \frac{n}{\sqrt d}$ ile bağımsız kümelerin sayısı en çok şu kadardır:
$$ \big( e \sqrt d\, \big)^{n / \sqrt d} \cdot 2^{(1 + 1/\sqrt d)\, n/2} . $$
Demek ki $\eta(d) = \frac{1}{\sqrt d} \log_2 (e \sqrt d) + \frac{1}{2 \sqrt d}$ olur ve bu 0'a yakınsar.
4. $K_{d,d}$'nin $\frac{n}{2d}$ ayrık kopyasını alın. Bütün dereceler $d$'dir. Her kopyanın $2^d$'den fazla bağımsız kümesi vardır, yani iki tarafının bütün alt kümeleri. Bu yüzden en az $(2^d)^{n/(2d)} = 2^{n/2}$ bağımsız küme vardır.
:::

::: solution exr:hcon-few-triangles
1. $D$, silinmesi $W$'yi iki parçalı yapan ayrıtların en küçük sayısı olsun. @lem:tstb-far gereğince şu geçerlidir:
$$ \frac{1000}{6} \big( 245\,000 + D - 250\,000 \big) \le 10^6 . $$
Demek ki $D \le 6000 + 5000 = 11\,000$ olur.
2. $D = 0$ ile $m \le 250\,000 + 6000 = 256\,000$ elde ederiz.
3. $\binom{1000}{3} = 166\,167\,000$ üçgen vardır ve $10^6$ bunların yaklaşık $\%0.6$'sıdır.
:::

::: solution exr:hcon-lower-bound
1. $A$'daki iki köşenin, $\big( \frac34 \big)^{\lvert B \rvert}$ olasılık dışında, $B$'de ortak bir komşusu vardır, çünkü her $y \in B$ her ikisine $\frac14$ olasılıkla bağlıdır. Aynısı, üste $\lvert A \rvert$ yazılarak, $B$'deki iki köşe için de doğrudur. Böyle en çok $n^2$ ikili vardır. Bu yüzden en az $1 - n^2 \big( \frac34 \big)^{\lfloor n/2 \rfloor}$ olasılıkla aynı taraftaki herhangi iki köşenin ortak bir komşusu vardır. O zaman çizge bağlantılıdır: $A$'nın bütün köşeleri aynı bileşendedir, $B$'nin bütün köşeleri aynı bileşendedir ve $A$ ile $B$ arasında bir ayrıt vardır.
2. Madde 1 gereğince, her bölüntü için, tarafları bunlar olan $2^{\lfloor n^2/4 \rfloor}$ iki parçalı çizgenin $1 - o(1)$ kadarlık bir kısmı bağlantılıdır. Bağlantılı iki parçalı bir çizgede iki taraf çizge tarafından belirlenir. Bu yüzden farklı bölüntüler farklı bağlantılı çizgeler verir. Büyüklükleri $\lfloor n/2 \rfloor$ ve $\lceil n/2 \rceil$ olan taraflara bölüntülerin sayısı, $n$ tekse $\binom{n}{\lfloor n/2 \rfloor}$, $n$ çiftse bunun yarısıdır.
3. Yeni çarpan en çok $2^n$'dir ve $2^n = 2^{o(n^2)}$ olur. Teorem böyle çarpanları görmez.
:::

::: solution exr:hcon-density
1. $H$, $\ell$ köşeli bir döngü içersin. Bu alt çizge $m_2(H) \ge \frac{\ell - 1}{\ell - 2} > 1$ verir.
2. $v = v(H)$ ve $e = e(H)$ olsun. $e \le v$ ise $\frac ev \le 1 < m_2(H)$ olur. $e > v$ olsun. O zaman şu geçerlidir:
$$ v(e - 1) - e(v - 2) = 2e - v > 0 , $$
bu yüzden $m_2(H) \ge \frac{e-1}{v-2} > \frac ev$ olur. Şimdi $F$ bir alt çizge olsun. Bir döngüsü varsa $m_2(H) \ge m_2(F) > \frac{e(F)}{v(F)}$ olur, çünkü $F$'nin her alt çizgesi $H$'nin bir alt çizgesidir. Döngüsü yoksa $e(F) < v(F)$ olur ve oran 1'den küçüktür.
3. $\mu$, $e(F)/v(F)$ oranlarının en büyüğü olsun. $H$'nin bir kopyası için eşik $n^{-1/\mu}$'dür. Madde 2 gereğince bu eşik $n^{-1/m_2(H)}$'den, $n$'nin bir kuvveti olan bir çarpan kadar küçüktür. Demek ki $p \ge C n^{-1/m_2(H)}$ için rastgele çizge tipik olarak $H$'nin kopyalarını içerir.
4. Madde 2 gereğince $H$ çizgesinin döngüsü yoktur, bu yüzden $\frac{e(H)}{v(H)} < 1$ olur. $H$'nin derecesi en az 2 olan bir köşesi varsa $m_2(H) \ge 1$ olur. Demek ki en büyük derece 1'dir ve $H$'nin $s \ge 1$ ayrı ayrıtı vardır. $s \ge 2$ ise bunların ikisi $m_2(H) \ge \frac{2-1}{4-2} = \frac12 \ge \frac{s}{v(H)}$ verir. $s = 1$ ise $m_2(H) = 0 < \frac{1}{v(H)}$ olur. Demek ki cevap şudur: tam olarak bir ayrıtı olan çizgeler ve yalnız onlar.
:::

::: solution exr:hcon-progression-degrees
1. $D = \big\lfloor \frac{n-1}{k-1} \big\rfloor$, mümkün olan en büyük $d$ olsun. Her $d \le D$ için $n - (k-1)d$ dizi vardır. $(k-1) D \le n - 1$ olduğundan şu geçerlidir:
$$ e(\mathcal{P}) = \sum_{d=1}^{D} \big( n - (k-1) d \big) = D \Big( n - \frac{(k-1)(D+1)}{2} \Big) \ge \frac{D (n - k + 2)}{2} . $$
Ayrıca $D \ge \frac{n - 1 - (k-2)}{k-1} = \frac{n - (k-1)}{k-1}$ olur. $k - 1 \le \frac n4$ olduğundan hem $n - (k-1)$ hem $n - k + 2$ en az $\frac34 n$'dir. Demek ki $e(\mathcal{P}) \ge \frac{9 n^2}{32 (k-1)} \ge \frac{n^2}{4(k-1)}$ olur.
2. Bir sayı birinci, ikinci, ... ya da $k$ numaralı terim olabilir. Her yer için $d$'nin en çok $D$ seçimi vardır. Bu yüzden $\Delta_1 \le k D \le \frac{k}{k-1} n \le 2n$ olur. Bir dizi verilen iki sayıyı içeriyorsa bu iki sayının yerleri diziyi belirler ve $\binom k2$ yer ikilisi vardır. Bu yüzden $\Delta_2 \le \binom k2$ olur ve @eq:hcon-delta-falls gereğince aynı sınır $\ell \ge 2$ için geçerlidir.
3. $r \ge 1$ ve $\frac{e(\mathcal{P})}{r} \ge \frac{n^2}{4(k-1)} \cdot \frac{8(k-1)}{n} = 2n$ olur. Bu, $\ell = 1$ için koşuldur. $\ell \ge 2$ için $\frac bn \ge k^2 n^{-1/(k-1)}$ ve $\ell - 1 \le k - 1$ olur. Demek ki şu geçerlidir:
$$ \Big( \frac bn \Big)^{\ell - 1} \frac{e(\mathcal{P})}{r} \ge 2 k^{2(\ell - 1)}\, n^{1 - (\ell-1)/(k-1)} \ge 2 k^2 \ge \binom k2 \ge \Delta_\ell(\mathcal{P}) . $$
:::

::: solution exr:hcon-count-containers
$m = m_2(H)$ olsun. @cor:hcon-number gereğince en çok $\exp \big( C' n^{2 - 1/m} \log n \big)$ kapsayıcı vardır. $n \ge 2$ için $\binom n2 \ge \frac{n^2}{4}$ olur. Bu yüzden birleşim sınırı en çok şunu verir:
$$ \exp \Big( C' n^{2 - 1/m} \log n - \frac{\varepsilon^2}{80}\, p n^2 \Big) . $$
Bu, $C = 160\, C'/\varepsilon^2$ olmak üzere $p \ge C n^{-1/m} \log n$ ise 0'a yakınsar. Demek ki kısa ispat bu $p$ değerleri için işe yarar. Teorem $\log n$ çarpanı kadar daha iyidir. @lem:hcon-union içindeki $p^{\lvert S \rvert}$ çarpanı logaritmanın bedelini öder.
:::

::: solution exr:hcon-two-uniform
1. $e = \frac{dN}{2}$, $\Delta_1 = d$ ve $\Delta_2 = 1$ olur. $\ell = 1$ için koşul $r \le \frac N2$'dir, bu yüzden $r = \lfloor \frac N2 \rfloor$ olur. $\ell = 2$ için koşul $1 \le \frac bN \cdot \frac{dN}{2r}$, yani $b \ge \frac{2r}{d}$'dir. Demek ki $b = \lceil \frac{2r}{d} \rceil$ olur ve bu yaklaşık $\frac Nd$'dir. Lemma en çok $b$ elemanlı parmak izleri ve en çok $N - 2^{-6} \lfloor \frac N2 \rfloor$ elemanlı kapsayıcılar verir.
2. $\lvert A \rvert > \frac34 N$ olsun. @exr:hcon-regular için madde 1 gereğince $G[A]$'nın ortalama derecesi en az $d \big( 2 - \frac{N}{\lvert A \rvert} \big) > \frac23 d$ olur. Bu yüzden her “evet” cevabı $\frac23 d$'den fazla köşe çıkarır. Son “evet” cevabından önce $\frac N4$'ten az köşe çıkarılmıştır. Demek ki $(\lvert S \rvert - 1) \cdot \frac23 d \le \frac N4$ ve $\lvert S \rvert \le \frac{3N}{8d} + 1$ olur. $S \cup A$ kapsayıcısının en çok $\frac34 N + \frac{3N}{8d} + 1$ elemanı vardır. $S$ için sınırlar her iki maddede aynı mertebededir, ama bu kapsayıcı çok daha küçüktür.
3. @alg:hcon-graph-container seçilen bir köşenin komşularını hemen dışlar. Lemmanın ilk turu onları yalnızca bir listeye koyar. $V$'de kalırlar ve hâlâ sorulabilirler. İkinci turda dışlanırlar. Liste bir köşeyi birçok kez içerebilir. Bu yüzden lemmanın dolu kümeler kuralına ihtiyacı vardır ve @lem:hcon-round ispatının (c) kısmı bu kuralın neleri sildiğini sayar. Bu kısmın @sec:hcon-graphs içinde bir karşılığı yoktur.
:::

::: solution exr:hcon-k2t
@thm:hcon-c4-free ispatındaki gibi, bütün büyük $m$ için $g(m) \le e^{c \sqrt m}$ olduğunu göstermek yeter. Diğer $m$ için $g(m) \le 2^m$ kullanırız. $d \le \sqrt m / \log(m+1)$ için $d$ elemanlı en çok $e^{\sqrt m}$ tane $I$ kümesi vardır. Bu yüzden $d$ bundan büyük olsun.

1. $I$'nın $t$ elemanının $F_m$ içinde ortak bir $z$ komşusu olsaydı, $z$ ve $u_{m+1}$ bunların hepsine bağlı olurdu. Bu bir $K_{2,t}$'dir. $F_m$'nin iki köşesinin $t$ ortak komşusu olsaydı, bu da bir $K_{2,t}$ olurdu. İkiden fazla köşenin, bunların ikisinden daha fazla ortak komşusu yoktur.
2. $F_m$'nin her köşesinin en az $D$ komşusu vardır, bu yüzden seçim mümkündür. $\frac{Du}{2m} \ge t$ olur, bu yüzden $w \ge t$'dir. $\lvert U_z \rvert$ sayılarının toplamı $Du$'dur. Artanların hepsinin birlikte $mw \le \frac{Du}{2}$'den az elemanı vardır. Bu yüzden blokların hepsinin birlikte en az $\frac{Du}{2}$ elemanı vardır ve bloklar en az $\frac{Du}{2w}$ tanedir.
3. Bir $z$'nin blokları ayrıktır. İki farklı $z$'nin bloklarında bulunan $t$ köşeli bir küme bir $K_{2,t}$ verirdi. Demek ki her ayrıt tek bir blokta bulunur ve şu geçerlidir:
$$ e(\mathcal{H}) \ge \frac{Du}{2w} \binom wt = \frac{Du}{2t} \binom{w-1}{t-1} . $$
Bir $x$ köşesi, seçilen her komşu için bir tane olmak üzere, en çok $D$ blokta bulunur. Bunların her birinde $\binom{w-1}{t-1}$ ayrıtta bulunur. $\ell \ge 2$ olsun. Madde 1 gereğince $\ell$ köşeli bir küme en çok $t - 1$ blokta bulunur ve bunların her birinde $\binom{w-\ell}{t-\ell}$ ayrıtta bulunur.
4. $r = \lfloor \frac{u}{2t} \rfloor$ koyalım. $\frac mD \ge 1$ olduğundan pozitiftir. O zaman $e(\mathcal{H})/r \ge D \binom{w-1}{t-1}$ olur ve $\ell = 1$ için koşul geçerlidir. $\ell \ge 2$ için şu geçerlidir:
$$ \binom{w - \ell}{t - \ell} \Big/ \binom{w-1}{t-1} = \prod_{i=1}^{\ell-1} \frac{t - i}{w - i} \le \Big( \frac tw \Big)^{\ell-1} . $$
Bu yüzden $\frac{t-1}{D} \big( \frac tw \big)^{\ell - 1} \le \big( \frac bu \big)^{\ell-1}$ eşitsizliğinin $2 \le \ell \le t$ için sağlanması yeter. Büyük $m$ için $D \ge t - 1$ olur. O zaman $\ell = t$ için koşul en güçlü olandır ve şunu alırız:
$$ b = \Big\lceil \frac{tu}{w} \Big( \frac{t-1}{D} \Big)^{1/(t-1)} \Big\rceil . $$
$w \ge \frac{Du}{4m}$ olduğundan, bir $c_1$ sabitiyle $b \le 1 + c_1 m D^{-1 - 1/(t-1)}$ elde ederiz. Büyük $m$ için $D \ge \frac{\sqrt m}{2 \log(m+1)}$ olur. Demek ki şu geçerlidir:
$$ b \le 1 + 4 c_1 m^{1/2 - 1/(2t-2)} \log^2(m+1) . $$
Madde 1 gereğince $I \cap U$ kümesi $\mathcal{H}$'de bağımsızdır. Lemma $U$'nun yerine bir kapsayıcı koyar ve en az $2^{-t(t+1)} r \ge 2^{-t(t+1)} \frac{u}{4t}$ köşe çıkarılır. Bu yüzden $\lvert U \rvert$ her adımda sabit bir çarpanla küçülür ve en çok $c_2 \log(m+1)$ adım vardır. Her parmak izinin en çok $(t-1) b$ elemanı vardır. Demek ki büyük $m$ için hepsinin birlikte en çok $m^{1/2 - \gamma}$ elemanı vardır, örneğin $\gamma = \frac{1}{4t}$ ile.
5. $U = V(F_m)$ ile başlarız. Büyük $m$ için bunun en az $2tm/D$ köşesi vardır. Madde 2'deki seçimleri sabitlersek her adımın hiperçizgesi $U$ tarafından belirlenir. Bu yüzden son $U$ kümesi parmak izlerinin dizisi tarafından belirlenir. Bu diziyi, her parmak izinin sonuna yeni bir $\ast$ harfi koyarak bir kelime olarak yazarız. Bu kelimenin, $m + 1$ harfli bir alfabeden en çok $m^{1/2 - \gamma} + c_2 \log(m+1)$ harfi vardır. Demek ki büyük $m$ için en çok $e^{\sqrt m}$ dizi vardır.

$I$ kümesi, $R = 2tm/D$'den az elemanı olan son $U$'nun bir alt kümesidir. $d > R$ ise böyle bir $I$ yoktur. Değilse, $D \ge \frac d2$ olduğundan her dizi için $I$'nın seçimlerinin sayısı en çok şu kadardır:
$$ \binom{\lfloor R \rfloor}{d} \le \Big( \frac{eR}{d} \Big)^d \le \Big( \frac{4etm}{d^2} \Big)^d \le \exp \Big( \frac 2e \sqrt{4etm} \Big) $$
Toplamı, $d$'nin en çok $c_0 \sqrt m$ tane olan değerleri üzerinden alırız. Demek ki $g(m) \le e^{c \sqrt m}$ olur ve @eq:hcon-c4-product ispatı bitirir.
:::

::: solution exr:hcon-random-progressions
1. $d \le \frac{\eta n}{4M}$ olsun. $(M-1) d < x \le n - (M-1) d$ olan bir $x$ sayısı, $Q$ dizilerinin tam $M$ tanesinde bulunur. $A$'nın en çok $2(M-1) d \le \frac{\eta n}{2}$ elemanı bu türden değildir. Bu yüzden $\sum_Q \lvert A \cap Q \rvert \ge \frac{\eta n}{2} M$ olur. En çok $n$ tane $Q$ dizisi vardır. $A$'nın $\frac \eta4 M$'den az elemanını içerenler toplama en çok $\frac{\eta n}{4} M$ katar. Demek ki diğerleri en az $\frac{\eta n}{4} M$ katar ve bunların her biri en çok $M$ katar.
2. $n \ge 4M/\eta$ için $d$'nin en az $\frac{\eta n}{8M}$ değeri vardır. Bu yüzden $A$'nın en az $\frac \eta4 M$ elemanını içeren en az $\frac{\eta n}{8M} \cdot \frac{\eta n}{4}$ tane $Q$ dizisi vardır. Bunların her biri $[M]$ gibi görünür, bu yüzden $A$'da üç terimli bir dizi içerir. Verilen üç terimli bir dizi, $Q$'ların en çok $M^2$ tanesinde bulunur: ilk iki teriminin $Q$ içindeki yerleri $Q$'yu belirler. Demek ki $A$ en az $\frac{\eta^2 n^2}{32 M^3}$ tane üç terimli dizi içerir.
3. Bir $v$ sayısı en çok $\frac n2$ dizinin orta terimi, en çok $\frac n2$ dizinin de ilk ya da son terimidir. Bu yüzden $\Delta_1 \le n$ olur. İki sayı, her yer ikilisi için bir tane olmak üzere, en çok 3 dizide bulunur ve $\Delta_3 \le 1$ olur. @cor:hcon-iterate sonucunu $k = 3$, $N = n$ ve
$$ E = c n^2 , \qquad r = \lfloor c n \rfloor , \qquad b = \lceil \sqrt n\, \rceil , $$
ile $n \ge \max(9, \frac1c)$ için kullanırız. O zaman $\frac Er \ge n$ olur. Koşullar $n \le n$, $3 \le b$ ve $1 \le \frac{b^2}{n}$'dir ve bunlar geçerlidir. Demek ki üç terimli dizi içermeyen her $I \subseteq [n]$ kümesinin $I \subseteq f(S)$ olan bir $S$ alt kümesi vardır ve burada $f(S)$, $c n^2$'den az dizi içerir. Madde 2 gereğince $n \ge 4M/\eta$ için $\lvert f(S) \rvert < \eta n = \frac \delta4 n$ olur. $b \le 2 \sqrt n$ ve $r \ge \frac{cn}{2}$ ile şunu elde ederiz:
$$ \lvert S \rvert \le 2^{12} \cdot 2 \cdot \frac{bn}{r} \le K \sqrt n , \qquad K = \frac{2^{15}}{c} . $$
4. @lem:hcon-union lemmasını $V = [n]$, $\alpha = 0$ ve $\varepsilon = \delta$ ile kullanırız. $\mathcal{I}$ ailesi, üç terimli dizi içermeyen kümelerden oluşur. $C = 400 K/\delta^3$ olsun. $p \ge C n^{-1/2}$ için $\frac{\delta^3}{400}\, p n \ge K \sqrt n \ge \lvert S \rvert$ olur. Demek ki $V_p$'nin, $\mathcal{I}$'da olan ve en az $\delta p n$ elemanı bulunan bir küme içermesi olasılığı en çok $e^{-\delta^2 p n/40}$'tır. $p n \ge C \sqrt n$ olduğundan bu 0'a yakınsar.
:::

::: solution exr:hcon-two-colors
1. $n \ge 6$ olsun. $[n]$'de, hiçbir ikilisi $D$'de olmayan altı nokta alın. Bir ikiliye, $W_1$'deyse 1 rengini, değilse 2 rengini verin. İkinci durumda ikili $W_2$'dedir. Tek renkli bir üçgen vardır, bu yüzden altı nokta $W_1$'in ya da $W_2$'nin bir üçgenini içerir. Her üçgen altı noktalı $\binom{n-3}{3}$ kümede, her ikili $\binom{n-2}{4}$ kümede bulunur. Demek ki şu geçerlidir:
$$ \binom n6 \le 2 \varepsilon n^3 \binom{n-3}{3} + \lvert D \rvert \binom{n-2}{4} . $$
$\binom{n-2}{4}$'e böler ve şunu elde ederiz:
$$ \lvert D \rvert \ge \frac{n(n-1)}{30} - \frac{8 \varepsilon n^3}{n-2} = \Big( \frac{1}{30} - \frac{8}{1000} + o(1) \Big) n^2 . $$
$\frac{1}{30} - \frac{8}{1000} > 0.025 > \frac{1}{60}$ olduğundan iddia büyük $n$ için geçerlidir.
2. $G_1$ ve $G_2$ iki rengin çizgeleri, $S_i$ de $G_i$'nin parmak izi olsun. O zaman $S_1 \cup S_2 \subseteq G(n, p)$ olur. $G(n, p)$'nin her ayrıtı $f(S_1)$'de ya da $f(S_2)$'de bulunur. Bu yüzden $D$'deki hiçbir ikili $G(n, p)$'nin ayrıtı değildir. Madde 1 gereğince büyük $n$ için $\lvert D \rvert \ge \frac{n^2}{60}$ olur.
3. $D$ kümesi ile $T = S_1 \cup S_2$ kümesi ayrıktır. Bu yüzden verilen $S_1$ ve $S_2$ için madde 2'deki iki olayın birlikte olasılığı $p^{\lvert T \rvert} (1 - p)^{\lvert D \rvert} \le p^{\lvert T \rvert} e^{-p n^2/60}$ olur. $s$ elemanlı bir $T$ kümesi en çok $3^s$ tane $(S_1, S_2)$ ikilisinin birleşimidir, çünkü her eleman ya yalnızca $S_1$'de, ya yalnızca $S_2$'de, ya da her ikisindedir. $s \le 2 K n^{3/2}$ olur. Bütün ikililer üzerinden toplam, alıştırmadaki sınırdır.

$N = \binom n2$ ve $\mu = \frac{1}{2000}$ olsun, ayrıca $q = 3 \mu p N$ olsun. $C = 6000 K$ seçeriz. $n \ge 2$ için $N \ge \frac{n^2}{4}$ olur, bu yüzden $q \ge \frac{3}{8000}\, C n^{3/2} \ge 2 K n^{3/2}$ olur. @lem:hcon-union ispatındaki gibi şu geçerlidir:
$$ \sum_{s \le q} \binom Ns (3p)^s \le \sum_{s \le q} \frac{(3pN)^s}{s!} \le \mu^{-q} e^q = \exp \big( \mu ( 1 + \log 2000 ) \cdot 3 p N \big) . $$
Burada $\log 2000 < 7.7$ ve $3N \le \frac32 n^2$ olur, bu yüzden üs en çok $0.0066\, p n^2$'dir. $\frac{1}{60} > 0.0166$ olduğundan olasılık en çok $e^{-0.01 p n^2}$'dir. $p n^2 \ge C n^{3/2}$ olduğu için bu 0'a yakınsar.
:::

::: solution exr:hcon-explicit
1. $\Delta_1 \le n$ ve $\Delta_2 = \Delta_3 = 1$, ayrıca $\frac Er \ge n$ olur. Bir de $\frac bN \ge \frac{2 b}{n^2} \ge 2 n^{-1/2}$ olur. Demek ki $\frac bN \cdot n \ge 2 \sqrt n \ge 1$ ve $\big( \frac bN \big)^2 n \ge 4 \ge 1$ olur ve @eq:hcon-iterate-condition geçerlidir. Büyük $n$ için $b \le 2 n^{3/2}$, $r \ge \frac12 \varepsilon' n^2$ ve $N \le \frac12 n^2$ olur. Demek ki şu geçerlidir:
$$ \lvert S \rvert \le 2^{12} \cdot 2 \cdot \frac{bN}{r} \le 2^{13} \cdot \frac{2 n^{3/2}}{\varepsilon'} = \frac{100 \cdot 2^{14}}{\varepsilon}\, n^{3/2} . $$
2. Kapsayıcının $m$ ayrıtı olsun. $\varepsilon' n^3$'ten az üçgeni vardır. $D = 0$ ile @lem:tstb-far gereğince $m < \frac{n^2}{4} + 6 \varepsilon' n^2 = \frac{n^2}{4} + 0.06\, \varepsilon n^2$ olur. Diğer yandan şu geçerlidir:
$$ \Big( \frac12 + \frac \varepsilon4 \Big) N = \frac{n^2}{4} + 0.125\, \varepsilon n^2 - \frac n4 - \frac{\varepsilon n}{8} . $$
Bu yüzden $0.065\, \varepsilon n \ge \frac14 + \frac \varepsilon8$ olması yeter. $n \ge 6/\varepsilon$ için sol taraf en az $0.39$, sağ taraf en çok $0.375$'tir.
3. Rastgele çizge $S$'yi içermelidir ve bunun olasılığı $p^s$'dir. Ayrıca $f(S) \setminus S$ içinde en az $\big( \frac12 + \varepsilon \big) p N - s \ge \big( \frac12 + \frac{3 \varepsilon}{4} \big) p N$ ayrıtı olmalıdır. Bu iki olay bağımsızdır. @lem:hcon-union ispatının ikinci adımı, $\alpha = \frac12$ ile, ikinci olayın olasılığını $e^{-\varepsilon^2 p N/20}$ ile sınırlar.
4. $n \ge 2$ için $N \ge \frac{n^2}{4}$ olur, bu yüzden şu geçerlidir:
$$ \lambda p N \ge \frac{\varepsilon^3}{1600}\, C n^{3/2} = \frac{3 \cdot 10^9}{1600\, \varepsilon}\, n^{3/2} = \frac{1\,875\,000}{\varepsilon}\, n^{3/2} \ge \frac{1\,638\,400}{\varepsilon}\, n^{3/2} = q . $$
$q' = \lambda p N$ olsun. $s \le q'$ için $\binom Ns p^s \le \frac{(pN)^s}{s!} = \lambda^{-s} \frac{q'^s}{s!} \le \lambda^{-q'} \frac{q'^s}{s!}$ olur. Bütün $s$ üzerinden toplam en çok $\lambda^{-q'} e^{q'}$ olur.
5. Madde 4 gereğince her parmak izinin en çok $\lambda p N \le \frac \varepsilon4 p N$ ayrıtı vardır, bu yüzden madde 3 onun için geçerlidir. $P_S$'lerin bütün parmak izleri üzerinden toplamı en çok şu kadardır:
$$ e^{-\varepsilon^2 p N/20} \Big( \frac e\lambda \Big)^{\lambda p N} \le e^{-\varepsilon^2 p N/40} , $$
çünkü @lem:hcon-union ispatındaki gibi $\lambda \big( 1 + \log \frac1\lambda \big) \le \frac{\varepsilon^2}{40}$ olur. $p N \ge \frac C4 n^{3/2}$ olduğundan bu 0'a yakınsar.
:::

::: solution exr:hcon-count-sum-free
1. @sec:hcon-computing içindeki program şu değerleri verir.

| $n$ | $s(n)$ | $n$ | $s(n)$ | $n$ | $s(n)$ | $n$ | $s(n)$ | $n$ | $s(n)$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | 5 | 16 | 10 | 151 | 15 | 1400 | 20 | 9583 |
| 1 | 2 | 6 | 24 | 11 | 253 | 16 | 1954 | 21 | $15\,456$ |
| 2 | 3 | 7 | 42 | 12 | 369 | 17 | 3139 | 22 | $20\,982$ |
| 3 | 6 | 8 | 61 | 13 | 607 | 18 | 4398 | 23 | $32\,816$ |
| 4 | 9 | 9 | 108 | 14 | 847 | 19 | 6976 | 24 | $45\,417$ |

2. Çift $n$ için oran, $n = 0$ için 1'den $n = 10$ için $4.72$'ye ve $n = 24$ için $11.09$'a büyür. Tek $n$ için, $n = 1$ için $1.41$'den $n = 11$ için $5.59$'a ve $n = 23$ için $11.33$'e büyür. 13'ten 23'e kadar her tek $n$ için oran, $n - 1$ ve $n + 1$ için olan oranlardan büyüktür. Bu yüzden iki duruma ayrı ayrı bakılmalıdır. Tablo, oranın sınırlı olduğunu göstermez. Bu, Green ve Sapozhenko'nun teoremidir.
3. $s(n) - s(n-1)$ sayısı, $[n]$'nin $n$'yi içeren toplamsız alt kümelerini sayar. $n$ tek olsun. Tek sayılardan oluşan ve $n$'yi içeren her küme bunlardan biridir. $\frac{n-1}{2} = \lfloor \frac n2 \rfloor$ tane daha küçük tek sayı vardır, bu yüzden böyle $2^{\lfloor n/2 \rfloor}$ küme vardır.
:::

::: solution exr:hcon-lean-path
`SimpleGraph.pathGraph 5` çizgesinin köşeleri `Fin 5` tipinin elemanlarıdır ve biri diğerinin ardından geldiğinde iki köşe komşudur. Bir köşe kümesi ancak ve ancak $i + 1 = j$ olan $i$ ve $j$ elemanlarını içermiyorsa bağımsızdır. Bu, ikinci teoremdir. Birinci teorem, $2^5 = 32$ alt küme arasında bu özelliği taşıyan kümeleri `decide +kernel` ile sayar. Son teorem ikisini birleştirir.

```lean
/-- The check of the 32 subsets of the vertices. -/
theorem path_count :
    (Finset.univ.filter fun s : Finset (Fin 5) =>
      ∀ i ∈ s, ∀ j ∈ s, i.val + 1 ≠ j.val).card = 13 := by
  decide +kernel

/-- Independence in the path means that no two members follow each other. -/
theorem indep_iff (s : Finset (Fin 5)) :
    (SimpleGraph.pathGraph 5).IsIndepSet (s : Set (Fin 5)) ↔
      ∀ i ∈ s, ∀ j ∈ s, i.val + 1 ≠ j.val := by
  constructor
  · intro h i hi j hj hij
    have hne : i ≠ j := by
      rintro rfl
      omega
    exact h (Finset.mem_coe.2 hi) (Finset.mem_coe.2 hj) hne
      (SimpleGraph.pathGraph_adj.2 (Or.inl hij))
  · intro h i hi j hj _ hadj
    rcases SimpleGraph.pathGraph_adj.1 hadj with hij | hij
    · exact h i (Finset.mem_coe.1 hi) j (Finset.mem_coe.1 hj) hij
    · exact h j (Finset.mem_coe.1 hj) i (Finset.mem_coe.1 hi) hij

/-- The path with 5 vertices has exactly 13 independent sets. -/
theorem path_independent_sets :
    {s : Finset (Fin 5) |
      (SimpleGraph.pathGraph 5).IsIndepSet (s : Set (Fin 5))}.ncard = 13 := by
  simp only [indep_iff]
  rw [← path_count, ← Set.ncard_coe_finset]
  congr 1
  ext s
  simp
```
:::
