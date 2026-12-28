---
title: "Çözümler"
source: content/C7-combinatorial-optimization/06-matching-polytope/solutions.md
source_hash: "1d4c42dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mpol-opening
1. Formül $x_{ab} = \frac12 (1 - \frac13 - \frac13 + \frac13) = \frac13$ verir ve öbür altı değerin hepsi $\frac13$'tür. Nokta, ikinci, üçüncü ve dördüncü eşlemenin $\frac13$ ağırlıklı karışımıdır.
2. Maliyet $3 - (p + q + r)$'dir. $(1, 1, 1)$ köşesinde 0'dır. Bu köşe $\{ad, be, cf\}$ mükemmel eşlemesidir, bu yüzden iki minimum da 0'dır.
3. Kesim bu $e$ ayrıtından oluşur. Demek ki $x_e \ge 1$'dir ve bir uçtaki denklemle $x_e = 1$ olur. Ayrıt her mükemmel eşlemededir.
4. Yedi köşenin hepsinin kümesinin köşe sayısı tektir ve ondan hiçbir ayrıt çıkmaz. Eşitsizliği $0 \ge 1$'dir. Bu, ayrıtlar ne olursa olsun geçerlidir.
:::

::: answer chk:mpol-bipartite
1. Bunlar, $\frac12$ ağırlıklarıyla $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ ve $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ matrisleridir. Başka $2 \times 2$ permütasyon matrisi yoktur ve yalnızca birincisinin 11 yerinde 1 vardır. Demek ki karışım tektir.
2. Sayım en az $16 - 7 = 9$ verir. Bir köşe, 12 sıfırı olan bir permütasyon matrisidir.
3. Köşeler eşlemelerdir: boş eşleme, üç tek ayrıt ve $\{12, 34\}$. Nokta olarak bunlar 0, üç birim vektör ve $(1, 0, 1)$'dir.
4. $\theta \le \frac12$ için $A$'nın bütün köşeleri $C_\theta$'dadır ve $B$'nin hiçbir köşesi değildir, çünkü $\frac12 > 1 - \theta$ yanlıştır. $\theta > \frac12$ için durum tersinedir. Demek ki ortaya çıkan örtüler, her birinde iki köşe olan iki taraftır.
:::

::: answer chk:mpol-edmonds
1. Tümevarım, $G_1$ ve $G_2$'nin ikisinin de $G$'den daha az köşesi olmasını gerektirir. $U$'nun yalnızca bir köşesi varsa $U$'yu büzmek hiçbir şeyi değiştirmez ve $G_2 = G$ olur.
2. Hayır. Döngünün iki mükemmel eşlemesinin orta noktasıdır. Hiçbir değer 0 değildir ve köşe sayısı tek olan, $3 \le \lvert U \rvert \le 1$ koşulunu sağlayan bir küme yoktur. Demek ki Durum 3'teyiz, ama bu durum bir köşe gerektirir: dört denklemin rankı yalnızca 3'tür.
3. Aralarında ayrıt olmayan iki üçgen ve her ayrıtta $\frac12$.
4. Durum 2'de $x^1$ noktası için: onun eşitsizlikleri, $U$'nun köşe sayısı tek olan alt kümelerininkilerdir. Durum 3'te uzunluğu tek sayı olan döngüleri böyle bir eşitsizlik dışlar.
:::

::: answer chk:mpol-matching
1. Üçgen $a, b, c$ olsun. Eşitsizlik $x_{ab} + x_{ac} + x_{bc} \le 1$'dir. Dördüncü ayrıt onda geçmez.
2. $z_V = 1$ ve bütün öbür sayıları 0 alın. Her ayrıt $V$'nin içindedir ve değer $\frac{5 - 1}{2} = 2$'dir. İki ayrıtlı bir eşleme vardır.
3. Hayır. O zaman $\lvert W \rvert = 2 \lvert A \rvert$ çifttir.
4. İki üçgen için de $z_U = 1$ ya da $z_V = 1$ alın. İki durumda da değer 2'dir ve iki ayrıtlı bir eşleme vardır. Hiçbir $y_v$ pozitif değildir, bu yüzden $A$ boştur. Çizgenin beş köşeli bir bileşeni vardır ve formül $\frac{5 + 0 - 1}{2} = 2$ verir.
:::

::: answer chk:mpol-facets
1. $K_8$'in $7 \cdot 5 \cdot 3 = 105$ mükemmel eşlemesi vardır ve bunların 15'i 12 ayrıtını içerir. Demek ki 90'ı fasetin üzerindedir.
2. Parçalar $\{1\}$, $\{2, 3\}$, $\{4, 5\}$ ve $\{6\}$'dır. $\{12, 34, 56\}$ eşlemesinin $\delta(U)$'da yalnızca 34 ayrıtı, $\delta(W)$'de ise üç ayrıtının hepsi vardır.
3. Üç tane vardır: $x_{12} \ge 0$, $x_{23} \ge 0$ ve $x_{12} + x_{23} \le 1$. Sonuncusu, iki komşusu birbirine komşu olmayan 2 köşesine aittir.
4. Politop bir noktadır ve boyutu 0'dır, ama $\binom22 - 2 = -1$'dir. İki köşenin denklemi aynıdır. İspatın, denklemlerin bağımsız olduğunu göstermek için üç köşeye ihtiyacı vardır.
:::

::: answer chk:mpol-t-join
1. $a$ üzerinden giden yolun ağırlığı $\frac23$, $b$ üzerinden giden yolun ağırlığı $\frac13$'tür.
2. $c \ge 0$ için $s$'den $t$'ye giden bir en kısa yolun uzunluğu, $s$'yi içeren ve $t$'yi içermeyen her $U$ kümesi için $x(\delta(U)) \ge 1$ olan bütün $x \ge 0$'lar üzerinden $cx$'in minimumudur. $T = \{s, t\}$ olan bir $T$-birleşimi böyle bir yol içerir.
3. Ancak ve ancak yaprakların sayısı çiftse. O zaman her $T$-kesimi bir ayrıt içerir, çünkü ağaç bağlantılıdır. Sayı tekse $T$-birleşimi yoktur ve sistemin çözümü yoktur.
4. Mükemmel eşlemeler için @thm:mpol-edmonds teoreminin sistemi.
:::

::: answer chk:mpol-separation
1. Ağaçta 0'dan 5'e giden yolun ayrıtları 01, 12, 24 ve 45'tir ve bu dördü $T$'yi böler. Etiketleri 10, 4, 8, 4'tür. Bir en küçük kesimin kapasitesi, onda birlerle, 4'tür; örneğin $\{0, 1\}$ kümesiyle.
2. Bir Gomory-Hu ağacı iki köşe arasındaki en küçük kesimlerden kurulur ve akışlar bunları yalnızca negatif olmayan kapasiteler için bulur. Negatif bir değeri olan bir noktayı $x_e \ge 0$ ayırır.
3. Evet: o zaman her kesimin değeri en az 1'dir. Öbür yön yanlıştır. $K_4$'ün $\{12, 34\}$ mükemmel eşlemesinin $\{1, 2\}$'nin kesimindeki değeri 0'dır, bu yüzden ağacının bir etiketi 0'dır.
4. Ağacın $n - 1$ ayrıtı ve en az iki yaprağı vardır. Bir yapraktaki ayrıtın kesimi tek bir köşenin kesimidir ve değeri 1'dir. Demek ki en çok $n - 3$ ayrıt ihlal edilen bir kesim verebilir.
:::

::: answer chk:mpol-extension
1. $j$ numaralı köşenin karşı kenara uzaklığı 1, öbür ikisine uzaklığı 0'dır. Demek ki $S$, sıralama dışında, üç satırlı birim matristir. Rankı 3'tür, bu yüzden negatif olmayan rankı da 3'tür.
2. 15 mükemmel eşlemeyi kullanın: $x = \sum_M \lambda_M \chi^M$, $\sum_M \lambda_M = 1$ ve $\lambda_M \ge 0$. Bunlar 15 eşitsizliktir.
3. En çok 6, yani yüzlerinin sayısı. Sekiz köşe için, iki satırdan birinin elemanı, öbürününkinin 0 olduğu yerde 1'dir.
4. $(1, 1, 0)$ ve $(0, 2, 1)$ noktaları.
:::

::: answer chk:mpol-computing
1. Programın bir köşesidir ve $\operatorname{PM}(G)$'dedir. İki ya da daha çok mükemmel eşlemenin bir karışımı köşe değildir.
2. Satır 1 ve sütun 2 olmadan yalnızca $B_{21} = 8$ kalır. Demek ki sayı $4 \cdot 8 / 4 = 8$'dir. Bu çifttir ve 12 en hafif eşlemede değildir.
3. O zaman $\det B = 4 - 4 = 0$'dır. İki eşlemenin ağırlığı aynıdır ve terimleri birbirini götürür.
4. Hayır. Son turdan sonra bütün tek kesim eşitsizlikleri geçerlidir, bu yüzden nokta $\operatorname{PM}(G)$'nin bir köşesidir.
:::

## Alıştırmalar

::: solution exr:mpol-quarter
Dört döndürmeyi alın: $k = 0, 1, 2, 3$ için $P_k$'nin birleri, $j - i \equiv k \pmod 4$ olan $(i, j)$ yerlerindedir. Her yer bunlardan tam olarak birine aittir, bu yüzden matris $\frac14 (P_0 + P_1 + P_2 + P_3)$'tür. Üç permütasyon matrisinin bir karışımının en çok $3 \cdot 4 = 12$ pozitif elemanı vardır ve bize 16 tane gerekir.
:::

::: solution exr:mpol-fractional-triangle
Bir köşede üç bağımsız kısıt sıkıdır (@prop:cvxs-extreme-active). Üç toplamın hepsi 1 ise $x = (\frac12, \frac12, \frac12)$'dir. Değilse bir $x_i = 0$'dır; $x_3 = 0$ diyelim. Kalan $x_1, x_2 \ge 0$, $x_1 + x_2 \le 1$ ve $x_1, x_2 \le 1$'dir. Bu, köşeleri $(0, 0)$, $(1, 0)$ ve $(0, 1)$ olan bir üçgendir. $P$'nin $x_3 = 0$ olan bir köşesi bu üçgenin bir köşesidir. Demek ki başka adaylar yalnızca 0 ve üç birim vektördür. Beş noktanın hepsi $P$'dedir ve her birinde üç bağımsız kısıt sıkıdır.
:::

::: solution exr:mpol-five-cycle
Eşitsizlik $x_1 + \dots + x_5 \le 2$'dir. Her ayrıtında $\frac12$ olan köşenin toplamı $\frac52$'dir. Yüzde iki ayrıtlı beş eşleme vardır. Ayrıtları döngü boyunca numaralayın. Eşlemeler, numaralar modulo 5 olmak üzere, $\{i, i + 2\}$'dir. Hepsi için $a_i + a_{i+2} = \beta$ olsun. O zaman her $i$ için $a_{i+4} = \beta - a_{i+2} = a_i$'dir. Modulo 5'te 4'lük adımlar bütün ayrıtlara ulaşır, bu yüzden bütün $a_i$'ler eşittir. O hâlde yüzde yalnızca çiçek eşitsizliğinin katları sıkıdır ve yüz bir fasettir.
:::

::: solution exr:mpol-square-slack
Kenarlar ve köşeler sırayla alınırsa şunu elde ederiz:
$$ S = \begin{pmatrix} 0 & 0 & 1 & 1 \\ 1 & 0 & 0 & 1 \\ 1 & 1 & 0 & 0 \\ 0 & 1 & 1 & 0 \end{pmatrix} . $$
Birinci ve üçüncü satırın toplamı $(1, 1, 1, 1)$'dir, ikinci ve dördüncününki de öyledir. Demek ki rank en çok 3'tür ve ilk üç satır bağımsızdır. @thm:mpol-yannakakis gereğince negatif olmayan rank, karenin genişletme karmaşıklığıdır. Bu, en çok 4, yani kenarların sayısıdır. En çok 3 olsaydı, Kısım 6.8'deki akıl yürütmeyle, kare, denklemlerden başka en çok üç eşitsizliği olan bir politopun gölgesi olurdu. Böyle bir politopun boyutu en çok 2'dir ve en çok üç köşesi vardır, ama karenin dört köşesi vardır.
:::

::: solution exr:mpol-neighbors
Her köşenin $M$'de bir ayrıtı ve $N$'de bir ayrıtı vardır. Demek ki $M \cup N$, ortak ayrıtlardan ve ayrıtları sırayla $M$'de ve $N$'de olan döngülerden oluşur. $M \ne N$ olduğundan en az bir döngü vardır.

Tam olarak bir $C$ döngüsü olsun. $M \cup N$'nin her ayrıtına 0, bütün öbürlerine 1 maliyetini verin. Maliyeti 0 olan mükemmel eşlemeler $M \cup N$'nin içindedir. Ortak ayrıtları ve $C$'nin iki mükemmel eşlemesinden birini içerirler. Demek ki bunlar $M$ ve $N$'dir. $\operatorname{PM}(G)$'nin $cx = 0$ olan noktaları bir yüz oluşturur ve bu yüz bu iki eşlemenin örtüsüdür.

İki $C$ ve $D$ döngüsü ya da daha çoğu olsun. O zaman $M' = M \mathbin{\triangle} C$ ve $N' = N \mathbin{\triangle} C$ mükemmel eşlemelerdir ve $\chi^{M'} + \chi^{N'} = \chi^M + \chi^N$'dir. $D$ nedeniyle $M$ ve $N$'den farklıdırlar. Doğru parçası bir yüz olsaydı $\chi^{M'}$'nü içerirdi, çünkü $\chi^{M'}$ ile $\chi^{N'}$'nün orta noktası onun üzerindedir. Ama $\chi^{M'}$ politopun bir köşesidir ve doğru parçasının köşeleri yalnızca uçlarıdır.
:::

::: solution exr:mpol-birkhoff-count
Bir çift stokastik matris, ilk $n - 1$ satırının ve ilk $n - 1$ sütununun bloğu biliniyorsa bilinir: son sütun satırlardan, son satır da sütunlardan çıkar. Demek ki yalnızca $(n-1) \times (n-1)$ bloğu tutan dönüşüm $D_n$ üzerinde birebirdir ve karışımları korur. @thm:cvxs-caratheodory gereğince bir $A \in D_n$ matrisinin bloğu, permütasyon matrislerinin en çok $(n-1)^2 + 1$ bloğunun bir karışımıdır. Tam permütasyon matrislerinin aynı karışımı, bloğu $A$'nınki olan bir çift stokastik matristir, bu yüzden $A$'dır.
:::

::: solution exr:mpol-regular
$x_e = \frac1r$ koyun. O zaman $x \ge 0$'dır ve her $v$ için $x(\delta(v)) = 1$'dir. Köşe sayısı tek olan her $U$ kümesi için $x(\delta(U)) = \lvert \delta(U) \rvert / r \ge 1$'dir. @thm:mpol-edmonds gereğince $x$ mükemmel eşlemelerin bir karışımıdır. Her $e$ ayrıtı için $e$'yi içeren eşlemelerin ağırlıklarının toplamı $x_e = \frac1r > 0$'dır. Demek ki en az bir mükemmel eşleme $e$'yi içerir. (Köşelerin sayısı çift olmalıdır: bu sayı tekse $V$'nin kesimi boştur.)
:::

::: solution exr:mpol-cubic
Her köşede üç ayrıt $3n = 2m$ verir, bu yüzden $n$ çifttir. $U$'nun köşe sayısı tek olsun. $U$'daki derecelerin toplamı $3 \lvert U \rvert = 2 \lvert E[U] \rvert + \lvert \delta(U) \rvert$'dur. Demek ki $\lvert \delta(U) \rvert$ tek sayıdır. 1 değildir, çünkü o zaman kesimin tek ayrıtı bir köprü olurdu. Demek ki en az 3'tür. Şimdi $r = 3$ ile @exr:mpol-regular, $x_e = \frac13$ noktasıyla iddiayı verir. Paralel ayrıtlara izin vardır.
:::

::: solution exr:mpol-half-integral
$x$ bir köşe olsun. $x_e > 0$ olan ayrıtların $G^+$ çizgesine ve $G^+$'nın $k$ köşeli ve $l$ ayrıtlı bir bileşenine bakın. Bütün değerleri pozitiftir, bu yüzden onları belirleyen sıkı kısıtlar, köşelerinin $k$ denklemidir. Bunların rankı $l$ olmalıdır (@prop:cvxs-extreme-active). Demek ki $l \le k$'dir. Bileşen iki parçalıysa denklemleri bağımlıdır: iki tarafın toplamları eşittir. O zaman $l \le k - 1$'dir ve bileşen bir ağaçtır. İki parçalı değilse bağlantılıdır ve bir döngü içerir, bu yüzden $l = k$'dir.

Bileşenin bir köşesinin $G^+$'da yalnızca bir $uv$ ayrıtı varsa $x_{uv} = 1$'dir. Demek ki $u$ ve $v$'nin $G^+$'da başka ayrıtı yoktur ve bileşen bu ayrıttır. Her köşenin en az iki ayrıtı varsa $2l \ge 2k$'dir. Demek ki $l = k$'dir, her köşenin tam olarak iki ayrıtı vardır ve bileşen bir döngüdür. İki parçalı değildir, bu yüzden uzunluğu tek sayıdır. Döngü boyunca değerler $t, 1 - t, t, \dots$'dir ve uzunluk tek sayı olduğundan $t = 1 - t = \frac12$'dir.
:::

::: solution exr:mpol-two-forms
1. Denklemleri $U$ üzerinden toplayın. $U$'nun içindeki her ayrıt iki kez, kesimin her ayrıtı bir kez sayılır: $\lvert U \rvert = 2 x(E[U]) + x(\delta(U))$. Demek ki $x(\delta(U)) \ge 1$, $2 x(E[U]) \le \lvert U \rvert - 1$ ile aynı anlama gelir.
2. Şimdi yalnızca $2 x(E[U]) + x(\delta(U)) \le \lvert U \rvert$ geçerlidir. Demek ki $x(\delta(U)) \ge 1$ çiçek eşitsizliğini gerektirir. Öbür yön yanlıştır: $x = 0$ her çiçek eşitsizliğini sağlar, ama hiçbir tek kesim eşitsizliğini sağlamaz.
:::

::: solution exr:mpol-edge-cover
1. $F$ bir ayrıt örtüsü olsun. $F$'nin $U$'ya değen ayrıtları $U$'nun köşelerini örter ve her biri bunların en çok ikisini örter. Demek ki bunlar en az $\lvert U \rvert / 2$ tanedir ve $\lvert U \rvert$ tek sayı olduğundan en az $(\lvert U \rvert + 1)/2$ tanedir. Bu ayrıtlar $E[U]$'dadır ya da $\delta(U)$'dadır. Eşitsizlikler karışımlar için de doğru kalır.
2. Sistemin tam sayı noktaları ayrıt örtülerinin vektörleridir, bu yüzden @cor:pldy-right-system gereğince her $x$ köşesinin bir tam sayı noktası olduğunu gösteriyoruz. $F$, $0 < x_e < 1$ olan ayrıtların kümesi olsun ve $F$ boş olmasın. $F$ bir döngü içeriyorsa uzunluğu çifttir ve @thm:mpol-bipartite ispatındaki gibi sırayla $\varepsilon$ ve $-\varepsilon$ ekleyebiliriz. İçermiyorsa $F$'de bir en uzun yol alın. Ucu $u$'nun $F$'de tam olarak bir ayrıtı vardır, bu yüzden $x(\delta(u))$ bir tam sayı değildir ve 1'den büyüktür. Aynısı öbür uçta da geçerlidir. Demek ki yol boyunca, işaretlerin iki seçimiyle de, sırayla $\varepsilon$ ve $-\varepsilon$ ekleyebiliriz. İki durumda da $x$ başka iki çözümün orta noktasıdır ve köşe değildir.
3. Üçgen için sistem $0 \le x_i \le 1$, her çift için $x_i + x_j \ge 1$ ve $U = V$'den gelen $x_1 + x_2 + x_3 \ge 2$'dir. Çiftlerin koşulları, $x_k \le 1$ ile sonuncusundan çıkar. $y_i = 1 - x_i$ koyun. Sistem $y \ge 0$ ve $y_1 + y_2 + y_3 \le 1$ olur, çünkü o zaman $y_i \le 1$ de geçerlidir. Köşeleri 0 ve birim vektörlerdir. Demek ki $x$ köşeleri, üç ayrıtın hepsinin kümesi ve iki ayrıtlı üç kümedir ve bunlar bütün ayrıt örtüleridir. $V$ kümesi olmasaydı $(\frac12, \frac12, \frac12)$ noktası bir köşe olurdu.
:::

::: solution exr:mpol-rank-side
$T$'nin $r$ sütunu olmak üzere $S = TW$ ise $S$'nin rankı en çok $r$'dir. Bu, birinci eşitsizliği verir. İkincisi için birim matrislerle $S = S \cdot I_q$ ve $S = I_p \cdot S$ yazın. Bütün çarpanlar negatif olmayan matrislerdir. @thm:mpol-yannakakis teoreminde satırlar eşitsizliklere, sütunlar noktalara aittir. Her faset için bir satır ve her köşe için bir sütun alın. O zaman $\operatorname{xc}(P)$ en çok fasetlerin sayısı ve en çok köşelerin sayısı kadardır. (Boyutu pozitif olan bir politop için, teoremin istediği gibi, her faset eşitsizliği bir yerde sıkıdır. Bir denklem, elemanları 0 olan iki satır verir.)
:::

::: solution exr:mpol-isolation
$e$ dışındaki bütün elemanların ağırlıklarını sabit tutun. $p$, $\mathcal{F}$'nin $e$'yi içermeyen bir kümesinin en küçük ağırlığı; $p'$ de $e$'yi içeren bir $A \in \mathcal{F}$ kümesinin geri kalanı olan $A \setminus \{e\}$'nin en küçük ağırlığı olsun. İki tür kümeden biri yoksa $e$ hiçbir zaman kuşkulu değildir. İkisi de varsa $e$'yi içeren en hafif kümelerin ağırlığı $p' + w_e$, $e$'yi içermeyenlerinki $p$'dir. Bunlar yalnızca $w_e = \alpha_e = p - p'$ için eşittir. $w_e = \alpha_e$ ise $e$'ye *kuşkulu* deyin. $\alpha_e$ sayısı yalnızca öbür ağırlıklara bağlıdır ve $w_e$ onlardan bağımsızdır. Demek ki $e$ en çok $\frac{1}{2m}$ olasılıkla kuşkuludur.

İki farklı $A$ ve $B$ kümesinin ikisinin de ağırlığı en küçükse birinin, öbüründe olmayan bir $e$ elemanı vardır. O zaman $e$'yi içeren bir en hafif küme ile $e$'yi içermeyen bir en hafif kümenin ağırlığı aynıdır ve $e$ kuşkuludur. Demek ki iki en hafif kümenin bulunma olasılığı en çok bütün elemanlar üzerinden toplam, yani $m \cdot \frac{1}{2m} = \frac12$'dir.
:::

::: solution exr:mpol-join-from-matching
@thm:mpol-t-join ispatındaki gibi, yalnızca bir $x$ çözümünün $T$-birleşimlerinin bir karışımının üstünde olduğunu göstermemiz gerekir. Böyle bir $N$ vardır, çünkü $x$'in sonlu sayıda elemanı vardır. $d(v)$, $G$'de $v$'deki ayrıtların sayısı olsun. Ayrıtı olmayan bir köşe $T$'de değildir, çünkü kesimi boştur; $C_v$ kümesi de boştur. Bütün öbürleri için $D = \lvert C_v \rvert$ koyun. Bu, $N d(v) \ge 4$'tür; $v \in T$ ise buna 1 eklenir.

1. $M$, $G'$'nün bir mükemmel eşlemesi olsun. $C_v$'nin, bir ayrıtın bir kopyasıyla örtülmeyen köşeleri $C_v$'nin içinde eşleşir. Demek ki $M$'deki, $C_v$'de biten kopyaların sayısının paritesi $\lvert C_v \rvert$'ninkidir. $N$ çift olduğundan bu sayı ancak ve ancak $v \in T$ ise tek sayıdır. $J$, $G$'nin, $M$'de tek sayıda kopyası olan $e$ ayrıtlarının kümesi olsun. O zaman $v$'nin $J$'deki derecesi ancak ve ancak $v \in T$ ise tek sayıdır, bu yüzden $J$ bir $T$-birleşimidir.
2. $\varepsilon = \max_e x_e / N \le \frac1{16}$ olsun. $C_v$'nin içindeki ayrıtlar, $e$'nin bir kopyasının $p$ ucuna $b_p = 1 - x_e/N$ toplamını ve $b_{v^*} = 1$ toplamını vermelidir. Bütün bu sayılar $1 - \varepsilon$ ile 1 arasındadır. $b$ onların ortalaması olsun ve $pq$ ayrıtına $\alpha + \beta_p + \beta_q$ değerini verin; burada katsayılar şunlardır:
$$ \alpha = \frac{b}{D - 1}, \qquad \beta_p = \frac{b_p - b}{D - 2} . $$
$\beta_p$ sayılarının toplamı 0'dır. Demek ki $p$'deki toplam $(D - 1) \alpha + (D - 1) \beta_p - \beta_p = b + (b_p - b) = b_p$'dir. Her değer en az $\frac{1 - \varepsilon}{D - 1} - \frac{2 \varepsilon}{D - 2}$'dir. $D \ge 4$ olduğundan $\frac{1}{D-2} \le \frac{3/2}{D - 1}$'dir, bu yüzden değer en az $\frac{1 - 4 \varepsilon}{D - 1} > 0$'dır.
3. $W$, $G'$'nün köşe sayısı tek olan bir kümesi olsun. Önce bir $C_v$'nin en az iki köşesinin $W$'de, en az iki köşesinin dışarıda olduğunu varsayın. Ayrıtlarının en az $2 (D - 2)$ tanesi kesimdedir, bu yüzden kesimin değeri en az şudur:
$$ \frac{2 (D - 2)(1 - 4 \varepsilon)}{D - 1} \ge \frac43 \cdot \frac34 = 1 . $$
Değilse $W$ bir $C_v$ kümesini yalnızca, bir tarafta tek bir $p$ köşesi kalacak biçimde böler. $C_v$'nin $p$'deki ayrıtlarının toplamı $b_p \ge 1 - \varepsilon$'dur. İki küme bölünüyorsa kesimin değeri en az $2 - 2 \varepsilon \ge 1$'dir. Hiçbir küme bölünmüyorsa $W$, bir $U \subseteq V$ için $u \in U$ olan $C_u$ kümelerinin birleşimidir. Paritesi $\lvert U \cap T \rvert$'ninkidir. Demek ki bu sayı tek sayıdır ve kesimin değeri $x(\delta(U)) \ge 1$'dir. Son olarak tam olarak bir $C_v$ kümesi, tek bir $p$ köşesiyle, bölünsün. Gerekirse $W$'nin yerine tümleyenini koyun, öyle ki $p \in W$ ve $C_v$'nin geri kalanı dışarıda olsun. (Kesim aynı kalır.) $p = v^*$ ise değer en az $b_p = 1$'dir. $p$, $e = uv$'nin bir kopyasının ucu olsun. $C_v$'deki ayrıtlar $1 - x_e / N$ verir. Bu kopyanın öbür ucu $W$'nin dışındaysa kopya $x_e / N$ ekler. $W$'deyse $C_u$'nun tamamı $W$'dedir ve $e$'nin öbür $N - 1$ kopyası kesimdedir. İki durumda da değer en az 1'dir.

Son durum için, $e$'nin bütün kopyalarının $C_u$'da ve $C_v$'de bittiğine ve $v$ tarafında yalnızca $p$'nin $W$'de olduğuna dikkat edin. Demek ki yeni $x'$ noktası, @thm:mpol-edmonds gereğince, $\operatorname{PM}(G')$'dedir. Burada $G'$'nün köşe sayısı çifttir, çünkü öyle olmasaydı bütün köşelerin kümesi $C_u$ kümelerinin bir birleşimi olurdu ve $U = V$ için 3. madde $0 \ge 1$ verirdi. $x' = \sum_M \lambda_M \chi^M$ yazın ve $J_M$, $M$'nin $T$-birleşimi olsun. $x'$'nün $e$'nin kopyaları üzerinden toplamı $x_e$'dir ve bu, $e$'nin $M$'deki kopyalarının ortalama sayısıdır. $e \in J_M$ için bu sayı en az 1'dir. Demek ki $\sum_M \lambda_M \chi^{J_M} \le x$'tir.
:::

::: solution exr:mpol-tree-extension
*Her ağacın bir çözümü vardır.* $H$ bir kapsayan ağaç ve $x = \chi^H$ olsun. Bir $k$ köşesi ve $H$'nin bir $ij$ ayrıtı için, $H$'de $i$'den $k$'ye giden yolda $i$'den sonraki köşe $j$ ise $\lambda_{kij} = 1$, değilse $\lambda_{kij} = 0$ koyun. $H$'nin dışındaki ayrıtlar için iki sayı da 0'dır. $H$'nin bir $ij$ ayrıtının uçlarından tam olarak biri $k$'ye daha yakındır. Demek ki $\lambda_{kij} + \lambda_{kji} = 1 = x_{ij}$'dir. Her $i \ne k$'nin tam olarak bir sonraki köşesi vardır, $k$'nin ise yoktur. Demek ki bütün denklemler geçerlidir. Bir çözüme ait olan bütün $x$'lerin kümesi dışbükeydir, bu yüzden kapsayan ağaç politopunu içerir.

*Her çözüm politoptadır.* $(x, \lambda)$ bir çözüm olsun. @thm:spst-tree-polytope sistemini kontrol ediyoruz. Önce $x \ge 0$'dır. $U$ boş olmayan bir köşe kümesi olsun ve $k \in U$ seçin. O zaman şu geçerlidir:
$$ x(E[U]) = \sum_{ij \in E[U]} (\lambda_{kij} + \lambda_{kji}) \le \sum_{i \in U} \sum_j \lambda_{kij} = \lvert U \rvert - 1 . $$
Ortada $j$ üzerinden toplam $i$'nin bütün komşularını dolaşır ve $i \ne k$ için 1, $i = k$ için 0'dır. $U = V$ için hiçbir terim eklenmez, bu yüzden $x(E) = n - 1$'dir.

Eşitsizlikler $\lambda \ge 0$'dır. Bunlar $n \cdot 2 \lvert E \rvert \le n^2 (n - 1)$ tanedir.
:::

::: solution exr:mpol-general-facets
İki geçerli eşitsizliğin toplamı yalnızca ikisinin de sıkı olduğu yerde sıkıdır. Demek ki bir faset veriyorsa ikisi de bu fasette sıkıdır. Teklik gereğince o zaman her biri toplamın bir katıdır. İpucundaki kural budur.

1. 0 noktası ve $\lvert E \rvert - 1$ tane $f \ne e$ ayrıtı için $\chi^{\{f\}}$ noktaları yüzdedir ve afin bağımsızdır.
2. *Yeter.* Yüzdeki bütün eşlemeler, yani $v$'yi örten bütün eşlemeler için $ax = \beta$ geçerli olsun. $v$'deki tek bir $f$ ayrıtı $a_f = \beta$ verir. $g = pq$, $v$'de olmayan bir ayrıt olsun. $v$'nin bir $u$ komşusu $p$ ya da $q$ değilse $\{uv\}$ ve $\{uv, g\}$'nin ikisi de yüzdedir ve $a_g = 0$'dır. $v$'nin üç komşusu ya da birbirine komşu olmayan iki komşusu varsa ya da $uv$ bir bileşense böyle bir $u$ vardır. Demek ki yüzün her denklemi $x(\delta(v)) = 1$'in bir katıdır ve yüz bir fasettir.

   *Gerek.* $v$'nin ayrıtı yoksa yüz boştur. $v$'nin bir $p$ komşusu varsa ve $p$'nin başka ayrıtları da varsa $x_{vp} \le 1$, $x(\delta(p)) \le 1$ ile $p$'deki öbür $g$ ayrıtları için $-x_g \le 0$ eşitsizliklerinin toplamıdır. $v$'nin tam olarak iki $p$ ve $q$ komşusu varsa ve bunlar komşuysa $x_{vp} + x_{vq} \le 1$, üçgenin çiçek eşitsizliği ile $-x_{pq} \le 0$'ın toplamıdır. Kural gereğince bunların hiçbiri faset vermez.
3. Faset, $k = \frac12(\lvert U \rvert - 1)$ ile $x(E[U]) \le k$'nin yüzü olsun. Bir $p \in U$ için $G[U] - p$ çizgesinin mükemmel eşlemesi olmadığını varsayın. Yüzdeki her eşlemenin $E[U]$'da $k$ ayrıtı vardır ve bunlarla $U$'nun yalnızca bir köşesini örtmez. Bu hiçbir zaman $p$ değildir. Demek ki $x(\delta(p)) \le 1$ fasette sıkıdır ve iki eşitsizlik bir çarpan farkıyla aynıdır. O zaman faseti bir köşe verir ve bu, varsayıma aykırıdır. Demek ki $G[U]$ faktör-kritiktir.

   Faktör-kritik bir çizge bağlantılıdır. Çünkü iki ya da daha çok bileşeni olduğunu varsayın. Bir $K$ bileşeninin dışındaki bir köşeyi silin. Kalanın bir mükemmel eşlemesi vardır, bu yüzden $\lvert K \rvert$ çifttir. Bu her bileşen için geçerlidir, ama $\lvert U \rvert$ tek sayıdır. Şimdi $G[U] - p$'nin bağlantılı olmadığını varsayın. Bir mükemmel eşlemesi vardır, bu yüzden köşeleri, aralarında ayrıt olmayan, boş olmayan ve köşe sayıları çift olan iki $A$ ve $B$ kümesine bölünebilir. $E[U]$'nun ayrıtları $E[A \cup \{p\}]$'nin ve $E[B \cup \{p\}]$'nin ayrıtlarıdır ve iki küme de boş değildir. Sayılar da uyar, çünkü $\frac12 \lvert A \rvert + \frac12 \lvert B \rvert = k$'dir. Demek ki eşitsizlik, $A \cup \{p\}$ ve $B \cup \{p\}$'nin çiçek eşitsizliklerinin toplamıdır ve faset vermez.
4. $f \notin E[U]$ olsun. $f$'nin en çok bir ucu $U$'dadır. $p$ bu uç, yoksa $U$'nun herhangi bir köşesi olmak üzere, $H - p$'nin bir $N$ mükemmel eşlemesini alın. O zaman $N$ ve $N \cup \{f\}$'nin ikisi de yüzdedir, bu yüzden $a_f = 0$'dır. İkinci iddia için $N$, $H$'de $k$ ayrıtı olan, $x$'i örtmeyen ve $pz$'yi içeren bir eşleme olsun. O zaman $N' = (N \setminus \{pz\}) \cup \{px\}$ de $k$ ayrıtlı bir eşlemedir. $a\chi^N = a\chi^{N'}$'nden $a_{pz} = a_{px}$ elde ederiz.
5. $H'$, $p$ köşesi $p'$ ve $p''$ köşelerine bölündüğünde $H$'den ortaya çıksın. $p$'deki, değeri aynı bir $a_1$ olan ayrıtlar $p'$'ne, bütün öbürleri $p''$'ne gider. İki köşenin de bir ayrıtı vardır ve $H - p$ bağlantılıdır, bu yüzden $H'$ bağlantılıdır. $\lvert U \rvert + 1$ köşesi vardır ve bu bir çift sayıdır.

   *$H'$'nün mükemmel eşlemesi yoktur.* Olsaydı ve $p'x$ ile $p''z$ ayrıtlarını içerseydi, $p'x$ olmadan, $H$'nin $k$ ayrıtlı, $x$'i örtmeyen ve $pz$'yi içeren bir eşlemesi olurdu. 4. madde gereğince $px$ ve $pz$ ayrıtlarının değeri aynı olurdu.

   *$H'$'nün her köşesi için, $k$ ayrıtlı bir eşleme onu örtmez.* $H - p$'nin bir mükemmel eşlemesi $p'$ ve $p''$ köşelerini örtmez. $v \ne p$ için $H - v$'nin bir mükemmel eşlemesi, $H'$'nün, $v$'yi ve $p'$ ile $p''$'nden birini örtmeyen bir eşlemesidir.

   Demek ki $\nu(H') = k$'dir ve bir en büyük eşleme, $H'$'nün $\lvert U \rvert + 1$ köşesinden tam olarak ikisini serbest bırakır. @thm:gmat-tutte-berge gereğince $H'$'nün, $\operatorname{odd}(H' - S) = \lvert S \rvert + 2$ olan bir $S$ köşe kümesi vardır. $S$ bir $v$ köşesi içeriyorsa $v$'yi örtmeyen, $k$ ayrıtlı bir eşleme alın. $H' - S$'nin köşe sayısı tek olan her bileşeninin, serbest olan ya da $S$'nin bir köşesiyle eşleşen bir köşesi vardır. Bunların en çok $\lvert S \rvert - 1$ tanesinin böyle bir eşi vardır, bu yüzden en az üç köşe serbesttir. Ama yalnızca iki tane vardır. Demek ki $S$ boştur ve $H'$'nün köşe sayısı tek olan iki bileşeni vardır. Bu, $H'$'nün bağlantılı olmasıyla çelişir.

   O hâlde $H$'nin bir köşedeki bütün ayrıtlarının değeri aynıdır. $H$ bağlantılı olduğundan bütün ayrıtlarının değeri aynı $a_1$'dir. 4. maddeyle birlikte $ax = \beta$ denklemi $x(E[U]) = k$'nin bir katıdır. Demek ki yüz bir fasettir ve 1., 2., 3. maddelerdeki toplamlar ile @thm:mpol-matching-polytope sistemi gereğince başka faset yoktur.
:::

::: solution exr:mpol-forty-points
`matchpoly` paketinin `Points(40, seed)` ve `Cheapest` fonksiyonlarıyla şunları bulduk:

| tohum | ilk değer | son değer | turlar | tur başına eşitsizlikler | 1. turda değeri $\frac12$ olan ayrıtlar |
| ---: | ---: | ---: | ---: | --- | ---: |
| 10 | 2101.5 | 2238 | 3 | 4, 2, 0 | 12 |
| 11 | 1839.5 | 2046 | 5 | 4, 2, 2, 2, 0 | 12 |
| 12 | 2216.5 | 2254 | 2 | 4, 0 | 12 |
| 13 | 1973.5 | 2029 | 3 | 4, 1, 0 | 12 |
| 14 | 1950 | 1973 | 2 | 2, 0 | 6 |
| 15 | 2010.5 | 2091 | 4 | 2, 2, 2, 0 | 6 |
| 19 | 2203 | 2203 | 1 | 0 | 0 |
| 20 | 1828.5 | 1945 | 3 | 4, 3, 0 | 12 |

İlk değer, sonuncudan en çok yaklaşık $\%10$ daha küçüktür. İlk turda $\frac12$ değerli ayrıtlar, @exr:mpol-half-integral gereğince, uzunluğu tek sayı olan çift sayıda döngü oluşturur. Burada bunlar üçgenlerdeki 6 ya da 12 ayrıttır, yani iki ya da dört üçgen vardır. Her birinin köşe kümesinin eleman sayısı tek ve kesimi 0'dır ve arama önce bu kümeleri bulur. Turların sayısı noktalara bağlıdır ve onu burada sınırlamıyoruz.
:::

::: solution exr:mpol-lean-birkhoff
Mathlib matrisi, toplamı 1 olan $w_\sigma \ge 0$ ağırlıklarıyla $\sum_\sigma w_\sigma P_\sigma$ olarak yazar. Demek ki maliyeti, permütasyonların maliyetlerinin ortalamasıdır. Hepsi ortalamadan büyük olsaydı ortalama kendisinden büyük olurdu.

```lean
import Mathlib

open Finset

variable {n : Type*} [Fintype n] [DecidableEq n]

/-- The corners of the polytope of the doubly stochastic matrices. -/
example : Set.extremePoints ℝ (doublyStochastic ℝ n : Set (Matrix n n ℝ))
    = {σ.permMatrix ℝ | σ : Equiv.Perm n} :=
  extremePoints_doublyStochastic

/-- The cost of a permutation matrix is the cost of the permutation. -/
theorem cost_permMatrix (c : Matrix n n ℝ) (σ : Equiv.Perm n) :
    ∑ i, ∑ j, c i j * σ.permMatrix ℝ i j = ∑ i, c i (σ i) := by
  refine sum_congr rfl fun i _ => ?_
  simp [Equiv.Perm.permMatrix, PEquiv.toMatrix_apply, Equiv.toPEquiv_apply]

/-- Some plan with one job for each person costs at most as much as the table `M`. -/
theorem exists_perm_cost_le (c M : Matrix n n ℝ) (hM : M ∈ doublyStochastic ℝ n) :
    ∃ σ : Equiv.Perm n, ∑ i, c i (σ i) ≤ ∑ i, ∑ j, c i j * M i j := by
  obtain ⟨w, hw, hw1, rfl⟩ := exists_eq_sum_perm_of_mem_doublyStochastic hM
  have key : ∑ i, ∑ j, c i j * (∑ σ, w σ • σ.permMatrix ℝ) i j
      = ∑ σ, w σ * ∑ i, c i (σ i) := by
    simp_rw [← cost_permMatrix, Matrix.sum_apply, Matrix.smul_apply, smul_eq_mul, mul_sum]
    rw [sum_congr rfl fun i _ => sum_comm, sum_comm]
    exact sum_congr rfl fun σ _ => sum_congr rfl fun i _ => sum_congr rfl fun j _ => by ring
  rw [key]
  by_contra! h
  set K := ∑ σ, w σ * ∑ i, c i (σ i)
  have h1 : ∑ σ, w σ * K < ∑ σ, w σ * ∑ i, c i (σ i) := by
    obtain ⟨σ, hσ⟩ : ∃ σ, 0 < w σ := by
      by_contra! h0
      have : ∑ σ, w σ ≤ 0 := sum_nonpos fun σ _ => h0 σ
      linarith
    exact sum_lt_sum (fun σ _ => mul_le_mul_of_nonneg_left (h σ).le (hw σ))
      ⟨σ, mem_univ σ, mul_lt_mul_of_pos_left (h σ) hσ⟩
  rw [← sum_mul, hw1, one_mul] at h1
  exact lt_irrefl _ h1
```

Program bu kitabın Mathlib'iyle derlenir. Yalnızca alışılmış üç aksiyomu kullanır.
:::
