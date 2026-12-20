---
title: Çözümler
source: content/D12-algorithms/09-network-flows/solutions.md
source_hash: "6fc48392"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:flw-networks
1. $c$ köşesinde giren akış $4 + 3 = 7$, çıkan akış 7'dir. $e$ köşesinde giren akış 7, çıkan akış $0 + 7$'dir. $f$ köşesinde giren akış $6 + 0$, çıkan akış 6'dır.
2. Korunum $a$ köşesinde bozulur: $a$ artık $5 + 1 = 6$ alır ve 7 gönderir. Kapasiteler yine geçerlidir.
3. $m = n(n - 1)$.
:::

::: answer chk:flw-cuts
1. Üçünün de kapasitesi 17'dir: $9 + 8$, sonra $4 + 6 + 7$, sonra $8 + 9$.
2. İleri yaylar $sa$, $ba$, $dc$, $df$ olup akışları $6, 1, 3, 6$'dır. Geri yay $ad$'dir ve akışı 3'tür. Net akış $16 - 3 = 13$'tür.
3. Hayır. @prop:flw-weak-duality gereğince, bir en büyük akış ile bir en küçük kesim için $|f| = c(S, T)$ olur ve o zaman her geri yay boştur.
:::

::: answer chk:flw-residual
1. Boşluğu olan yaylar $sa, sb, ba, ad, bd, ce, ef, et, ft$ yaylarıdır ve akışı olan her yay bir ters yay verir. $s$ köşesinden arama $a$, $b$ ve $d$ köşelerine ulaşır. $d$ köşesinden yalnızca $a$ ve $b$ köşelerine giden ters yaylar çıkar, bu yüzden $t$ köşesine giden bir yol yoktur.
2. İki yoldan sonra değer 2'dir ve $sa$, $at$, $sb$, $bt$ yaylarının her birinde bir birim vardır. $s, a, b, t$ yolunun artık kapasitesi hâlâ 1'dir ve değeri en büyük değer olan 3'e çıkarır.
3. Bu, $c(u, v) - f(u, v) \ge 0$ ile $f(v, u) \ge 0$ değerlerinin toplamıdır.
:::

::: answer chk:flw-mfmc
1. İkinci koşuldan dolayı $N_f$ içinde $s$'den $t$'ye giden bir yol yoktur, bu yüzden arama $t$ köşesine ulaşmaz.
2. @thm:flw-integrality gereğince bir en büyük akış tam değerlidir, bu yüzden en büyük değer bir tam sayıdır. Bütün en büyük akışların değeri budur.
3. $\{s\}$ ve $\{s, a, b\}$ kesimleri, ikisinin de kapasitesi 3'tür. $\{s, a\}$ ve $\{s, b\}$ kesimlerinin kapasitesi 4'tür.
:::

::: answer chk:flw-edmonds-karp
1. Arama $a$ ve $b$ için 1, $c$ ve $d$ için 2, $e$ ve $f$ için 3, $t$ için 4 uzaklığını verir. Yani ilk yol 4 yaydan oluşur. 4 yaylı yollar $s, a, c, e, t$ ile $s, a, d, f, t$ ve $s, b, d, f, t$ yollarıdır.
2. Bir evre vardır ve $s, a, b, t$ için düzeyler $0, 1, 1, 2$'dir. $ab$ yayı düzeyi 1 olan iki köşeyi birleştirir, bu yüzden düzey çizgesinde değildir. Evre $s, a, t$ boyunca $C = 5$ ve $s, b, t$ boyunca 5 gönderir: iki yol.
3. Böyle bir çalışmanın başında uzaklıklar $d$ olsun, $d(t) = k$ olsun ve $A$, başlangıçta $d(v) = d(u) + 1$ olan artık yayların $(u, v)$ kümesi olsun. Çalışma sırasında her artık yay ya başlangıçtaki bir yaydır ve $d(v) \le d(u) + 1$ sağlar, ya da daha önceki bir yolda bulunan $A$ yayının tersidir ve $d(v) = d(u) - 1$ sağlar. $k$ yaylı bir $s$-$t$ yolu her yayda $d$ değerini 1 artırır, bu yüzden bütün yayları $A$ içindedir. Her artırma $A$'dan bir yayı doldurur. Bu yay çalışma boyunca geri gelmez, çünkü bunun için tersinden geçen bir yol gerekir. Dolayısıyla çalışmada en çok $|A| \le 2m$ artırma vardır.
:::

::: answer chk:flw-matching
1. $u_1 v_2$, $u_3 v_3$, $u_4 v_1$, $u_5 v_4$. Örtü, $u_1 v_1$ ve $u_1 v_2$ ayrıtlarını $u_1$ ile, $u_3$'teki üç ayrıtı $u_3$ ile, $u_5$'teki iki ayrıtı $u_5$ ile, $u_2 v_1$ ve $u_4 v_1$ ayrıtlarını da $v_1$ ile örter.
2. Kapasite 1 olduğunda bir en küçük kesim, $u \in S$ ve $w \in T$ olan bir $(u, w)$ yayı içerebilir. O zaman $C$ içindeki hiçbir köşe $uw$ ayrıtını örtmez. Kapasite büyük olduğunda böyle bir kesim en küçük değildir.
3. Evet: $u_1 v_2$, $u_2 v_1$, $u_3 v_3$, $u_4 v_5$, $u_5 v_4$.
:::

::: answer chk:flw-applications
1. İki yol: $s, a, t$ ve $s, b, t$. $sa$ ve $sb$ yayları bütün yolları keser.
2. $s^*$ köşesindeki bütün yaylar $s^*$ köşesinden çıkar ve kapasiteleri toplamı $D$'dir. Değeri $D$ olan bir akış $s^*$ köşesinden $D$ gönderir, bu yüzden hepsini doldurur.
3. Kâr 21, araçların maliyeti 17'dir, bu yüzden net kâr 4'tür ve 5'ten azdır.
:::

## Alıştırmalar

::: solution exr:flw-check-flow
İlk fonksiyon, değeri $5 + 8 = 13$ olan bir akıştır. Her değer kapasitesini aşmaz ve $a, b, c, d, e, f$ köşelerinin giren akışları $7, 8, 7, 9, 7, 7$ olup çıkan akışlarına eşittir. İkinci fonksiyon kapasitelere uyar. Korunum, giren akışı 7 ve çıkan akışı $4 + 2 = 6$ olan $a$ köşesinde ve giren akışı 7 ve çıkan akışı $1 + 7 = 8$ olan $b$ köşesinde bozulur. $d$ köşesinde geçerlidir: $2 + 7 = 3 + 6$.
:::

::: solution exr:flw-cut-capacities
Kesimler $S$ ile verilir. Akış $sa$, $ab$ ve $bt$ üzerinde 2'dir.

| $S$ | kapasite | ileri akış | geri akış | net |
|---|---|---|---|---|
| $\{s\}$ | $2 + 1 = 3$ | 2 | 0 | 2 |
| $\{s, a\}$ | $1 + 2 + 1 = 4$ | 2 | 0 | 2 |
| $\{s, b\}$ | $2 + 2 = 4$ | 4 | 2 | 2 |
| $\{s, a, b\}$ | $1 + 2 = 3$ | 2 | 0 | 2 |

Her kesim için net akış 2'dir. En küçük kesimler $\{s\}$ ve $\{s, a, b\}$ kesimleridir.
:::

::: solution exr:flw-ford-fulkerson-hand
Yollar sırasıyla şunlardır: $\delta = 4$ ile $s, a, c, e, t$, sonra $\delta = 5$ ile $s, a, d, f, t$, sonra $\delta = 1$ ile $s, b, d, f, t$ ve $\delta = 3$ ile $s, b, d, c, e, t$. Değer 13'tür. Son akış $sa$ üzerinde 9, $sb$ üzerinde 4, $ba$ üzerinde 0, $ac$ üzerinde 4, $ad$ üzerinde 5 ve $bd$ üzerinde 4'tür. $dc$ üzerinde 3, $ce$ üzerinde 7, $df$ üzerinde 6, $ef$ üzerinde 0, $et$ üzerinde 7 ve $ft$ üzerinde 6'dır. Bu akış @fig:flw-opening içindeki akıştan farklıdır. Son arama $s, a, b, d$ köşelerine ulaşır ve kesim, resimdeki kapasitesi 13 olan gölgeli kesimdir.
:::

::: solution exr:flw-min-cut-from-flow
1. @prop:flw-weak-duality gereğince $f$, $(S, T)$ kesiminin her ileri yayını doldurur ve her geri yayını boş bırakır. Yani $u \in S$ ve $v \in T$ için $c_f(u, v) = 0$ olur ve $s$ köşesinden başlayan arama $S$ dışına çıkmaz. $(S_f, V \setminus S_f)$ kesimi, @thm:flw-max-flow-min-cut ispatına göre bir en küçük kesimdir. $g$ başka bir en büyük akışsa, bu akıl yürütmeyi iki kesime de uygulayınca $S_g \subseteq S_f$ ve $S_f \subseteq S_g$ elde edilir.
2. $N_f$ içinde $s$ köşesinden $t$ köşesine yol olmadığından $s \notin T_f$ olur. $u \notin T_f$ ve $v \in T_f$ için $c_f(u, v) = 0$ olur, yoksa $u$ köşesi $t$ köşesine ulaşırdı. Teoremin ispatındaki gibi $f$ ileri yayları doldurur ve geri yayları boşaltır, bu yüzden kapasite $|f|$'dir. 1. maddeden dolayı $N_f$ içinde $S$'den $T$'ye giden yayların artık kapasitesi 0'dır, bu yüzden $S$ içindeki hiçbir köşe $t$ köşesine ulaşmaz ve $T_f \subseteq T$ olur.
3. $S_f \cup T_f = V$ ise her en küçük kesimde $S \supseteq S_f$ ve $T \supseteq T_f$ olur, yani $S = S_f$. Bir $v$ köşesi iki kümenin de dışındaysa $(S_f, V \setminus S_f)$ ve $(V \setminus T_f, T_f)$, $v$ köşesini farklı taraflara koyan iki en küçük kesimdir.
:::

::: solution exr:flw-vertex-capacities
Her $v \ne s, t$ köşesini iki köşe $v^-$ ve $v^+$ ile, kapasitesi $c(v)$ olan $(v^-, v^+)$ yayıyla değiştirin. Bir $(u, v)$ yayı $(u^+, v^-)$ olur, $s^+ = s$ ve $t^- = t$ alınır. $v$ üzerinden geçen bütün akış yeni yayın içinden geçer, bu yüzden akışlar ancak ve ancak yeni ağda akış iseler köşe kapasitelerine uyar.

Menger teoremi için her köşeye 1, her yaya $n$ kapasitesi verin. İç köşe paylaşmayan yollar, her biri bir birim olacak biçimde bir akış verir. Tam değerli bir akış, @thm:flw-menger-arcs ispatındaki gibi yollara ayrılır ve bu yollar iç köşe paylaşmaz, çünkü her $(v^-, v^+)$ yayı en çok 1 taşır. Bir en küçük kesimin kapasitesi en çok $n - 2$'dir, çünkü bütün $(v^-, v^+)$ yaylarından oluşan kesimin kapasitesi budur, bu yüzden kapasitesi $n$ olan hiçbir yayı içermez. İleri yayları $(v^-, v^+)$ biçimindeki yaylardır ve bu $v$ köşelerinden biri her yolun üzerindedir. $(s, t)$ yayı olmadığı için bu işler. Bütün yollarla kesişen her köşe kümesi, ayrık yolların her biriyle farklı bir köşede kesişir ve bu da öbür eşitsizliği verir.
:::

::: solution exr:flw-multi-source
Her $i$ için $(s^*, s_i)$ yayı olan bir $s^*$ köşesi ve her $j$ için $(t_j, t^*)$ yayı olan bir $t^*$ köşesi ekleyin. Bu yaylara bütün kapasitelerin toplamından büyük bir kapasite verin. Tek kaynaktaki gibi, hiçbir yay bir kaynağa girmesin ve hiçbir yay bir kuyudan çıkmasın. Eski problemin bir akışı, $(s^*, s_i)$ üzerinde $s_i$'nin çıkan akışı ve $(t_j, t^*)$ üzerinde $t_j$'nin giren akışı olacak biçimde $s^*$'dan $t^*$'a bir akış olur. Tersine, yeni köşeleri silin. Değerler aynıdır. $s_i$ arzı üzerindeki bir $a_i$ sınırı $(s^*, s_i)$ kapasitesi olur ve $t_j$'nin alabileceği miktar üzerindeki bir sınır $(t_j, t^*)$ kapasitesi olur.
:::

::: solution exr:flw-decomposition
Bir yayın akışı pozitif olduğu sürece şunu yineleyin. Akışı pozitif olan yaylar bir döngü içeriyorsa, onun en küçük akışı $\epsilon$ olsun ve döngü boyunca $\epsilon$ çıkarın. Aksi hâlde pozitif yaylar döngüsüz bir çizge oluşturur. Bir köşenin çıkan akışı pozitif, giren akışı ise pozitif değildir. Bu köşe korunumlu bir köşe değildir ve $t$ de değildir, yani $s$'dir ve $|f| > 0$ olur. $s$ köşesinden pozitif yaylar boyunca yürüyün. Yürüyüşün girdiği her $v \ne t$ köşesinin giren akışı pozitiftir, dolayısıyla çıkan akışı da pozitiftir ve yürüyüş hiçbir köşeyi tekrarlamaz. Bu yüzden $t$ köşesinde biter ve yol boyunca en küçük akışı $\epsilon$ çıkarmak değeri $\epsilon$ kadar azaltır.

Her adım bir akış bırakır ve en az bir yayı daha 0 yapar. Yani en çok $m$ adım vardır ve $f$, çıkarılan yol ve döngü akışlarının toplamıdır. Yol akışlarının değerleri toplamı $|f|$'dir, çünkü döngüler değeri değiştirmez. $f$ tam değerliyse her $\epsilon$ bir tam sayıdır ve bütün parçalar tam değerlidir.
:::

::: solution exr:flw-konig-matrix
Satırları bir tarafa, sütunları öbür tarafa koyun ve her 1 için bir ayrıt çizin. Hiçbir ikisi aynı hatta olmayan birlerden oluşan bir küme bir eşlemedir ve bütün birleri örten bir hat kümesi bir köşe örtüsüdür. Yani @prop:flw-konig iddiayı verir. Matris için, 2. ve 4. satırların tek 1'i 1. sütundadır, bu yüzden en çok 3 bağımsız bir vardır. (1, 2), (2, 1), (3, 3) konumlarındaki birler bağımsızdır ve 1. satır, 3. satır ve 1. sütun bütün birleri örter. İki sayı da 3'tür.
:::

::: solution exr:flw-distances-to-t
Bir $v$ için $\bar d_{f'}(v) < \bar d_f(v)$ olduğunu varsayın ve $\bar d_{f'}(v)$ en küçük olanı seçin. O zaman $v \ne t$ olur. $w$, $N_{f'}$ içinde $v$'den $t$'ye giden bir en kısa yolda $v$'den sonra gelen köşe olsun, yani $\bar d_{f'}(w) = \bar d_{f'}(v) - 1 \ge \bar d_f(w)$. $(v, w)$, $N_f$ ağının bir yayıysa $\bar d_f(v) \le 1 + \bar d_f(w) \le 1 + \bar d_{f'}(w) = \bar d_{f'}(v)$ olur ve bu bir çelişkidir. Aksi hâlde $(w, v)$ artırıcı yol $P$ üzerindedir. Şimdi $P$'nin $s$'den $t$'ye bir en kısa yol olduğunu kullanırız: bu durumda onun bir köşeden $t$'ye giden her parçası $t$'ye bir en kısa yoldur, yani $\bar d_f(w) = \bar d_f(v) + 1$. O zaman $\bar d_f(v) = \bar d_f(w) - 1 \le \bar d_{f'}(v) - 2$ olur ve bu yine bir çelişkidir.
:::

::: solution exr:flw-menger-undirected
$D$, her ayrıt için iki yayı olan ve bütün kapasiteleri 1 olan yönlü çizge olsun ve $f$ tam değerli bir en büyük akış olsun. $f(u, v) = f(v, u) = 1$ ise ikisini de 0 yapın. Bu, korunumu ve değeri korur. Artık her ayrıt akışı en çok bir yönde taşır. @thm:flw-menger-arcs ispatındaki yollar yay paylaşmaz ve hiçbir ikisi bir ayrıtın iki yayını kullanmaz, bu yüzden ayrıt paylaşmazlar. Bu, ayrıt paylaşmayan $|f|$ yol verir.

$D$'nin bir en küçük kesimi $(S, T)$ için ileri yaylar, $S$ ile $T$ arasındaki her ayrıt için bir yaydır. Bu $|f|$ ayrıtı kaldırmak $s$'yi $t$'den ayırır, çünkü $s$'den $t$'ye giden her yolun $S$'den $T$'ye giden bir ayrıtı vardır. Daha önceki gibi, $s$'yi $t$'den ayıran her ayrıt kümesi ayrık yolların her birini farklı bir ayrıtta keser.
:::

::: solution exr:flw-lower-bounds
$f = \ell + g$ yazın. $\ell \le f \le c$ koşulu $0 \le g \le c - \ell$ olur. Talep koşulu $g(V, v) - g(v, V) = d(v) - \bigl( \ell(V, v) - \ell(v, V) \bigr) = d'(v)$ olur. Yani $f$ ancak ve ancak $c - \ell$ kapasiteli ve $d'$ talepli bir $g$ dolaşımı varsa vardır ve buna @prop:flw-circulation karar verir. Alt sınırlı $s$-$t$ akışı için, alt sınırı 0 ve kapasitesi bütün kapasitelerin toplamından büyük olan $(t, s)$ yayını ekleyin ve bütün talepleri 0 yapın. Yeni çizgenin bir dolaşımı, eski çizgenin değeri $f(t, s)$ olan bir $s$-$t$ akışıdır ve tersi de doğrudur.
:::

::: solution exr:flw-elimination
$G^*$, $k$ dışındaki takımlar arasında kalan maç sayısı olsun. $\{i, j\}$ ikili köşesi $S$ içindeyse $i, j \in S$ olur, yoksa kapasitesi $\infty$ olan bir yay kesimden geçer. Yani $S$ içindeki ikililer $R$ içindeki ikililerdir. $R$ içindeki bütün ikilileri $S$ içine koymak kapasiteyi artırmaz, bu yüzden bunu varsayabiliriz. O zaman şu olur:
$$c(S, T) = G^* - g(R) + \sum_{i \in R} (W - w_i),$$
burada $g(R)$, $R$ içinde kalan maç sayısıdır. $c(S, T) < G^*$ ise $\sum_{i \in R} w_i + g(R) > |R| W$ olur. Bu maçlar galibiyetlerini $R$ takımlarına verir, yani sonunda $R$ takımlarının toplam galibiyeti $|R| W$'den çokdır ve $R$'nin bir takımının galibiyeti $W$'den çokdır.

Örnekte $W = 15 + 3 = 18$ olur ve hiçbir takımın şimdi 18'den çok galibiyeti yoktur. $R = \{A, B, C\}$ kümesinin $18 + 17 + 17 = 52$ galibiyeti ve takımları arasında kalan 4 maçı vardır. $56 > 3 \cdot 18$ olduğundan $D$ takımı elenmiştir. Ağda $t$'ye giden yayların kapasiteleri $0, 1, 1$'dir, bu yüzden 4 maçın en çok 2'si yerleştirilebilir.
:::

::: solution exr:flw-hall-deficiency
$X \subseteq U$ için $S = \{s\} \cup X \cup N(X)$ olan kesimin $(u, w)$ biçiminde bir ileri yayı yoktur ve kapasite $|U| - |X| + |N(X)|$'tir. @prop:flw-hall ispatı, her en küçük kesimin kapasitesinin $X = U \cap S$ için en az $|U| - |X| + |N(X)|$ olduğunu gösterir. Yani en küçük kapasite $\min_X \bigl( |U| - |X| + |N(X)| \bigr)$'tir ve @thm:flw-max-flow-min-cut ile @thm:flw-bipartite-matching gereğince bu, en büyük bir eşlemenin büyüklüğüdür. @fig:flw-matching içindeki çizgede $X = \{u_2, u_4\}$ için $|X| - |N(X)| = 1$ olur ve formül $5 - 1 = 4$ verir; resimdeki eşleme buna ulaşır.
:::

::: solution exr:flw-ford-paper
Yollar boyunca akışlar, her yaydaki toplam kapasiteyi aşmıyorsa, @def:flw-flow anlamında bir akış oluşturur ve değeri yol akışlarının toplamıdır. Tersine, @exr:flw-decomposition gereğince bir en büyük akış yol akışları ile döngü akışlarının toplamıdır ve yol akışlarının toplamı akışın değeridir. Döngüleri atmak kapasiteleri korur. Yani iki en büyük değer aynıdır. Ford ve Fulkerson problemi T. E. Harris'e atfeder ve Schrijver [@schrijver2002], bunu @sec:flw-networks kısmındaki Harris ve Ross'un demiryolu çalışmasıyla ilişkilendirir.
:::

::: solution exr:flw-elias-paper
$F$, içermeye göre minimal olan ve $G - F$ içinde $s$'den $t$'ye yol bırakmayan bir yay kümesi olsun. $S$, $s$'nin $G - F$ içinde ulaştığı köşeler kümesi olsun ve $T = V \setminus S$ olsun. O zaman $t \in T$ olur. Bir $(u, v) \in F$ yayı alın. Minimallikten dolayı $G - F + (u, v)$ içinde $s$'den $t$'ye bir yol vardır ve bu yol $(u, v)$ yayını kullanır. Yolun $(u, v)$'den önceki kısmı $G - F$ içindedir, yani $u \in S$ olur. $v$ köşesi $S$ içinde olsaydı yolun geri kalanı $G - F$ içinde $s$'den $t$'ye bir yol verirdi, yani $v \in T$ olur. Tersine, $S$'den $T$'ye giden ve $F$ içinde olmayan bir yay, bitiş köşesini $S$ içine koyardı. Yani $F$, $(S, T)$ kesiminin ileri yayları kümesidir. Kapasiteler pozitifken en küçük kapasiteli bir küme minimal alınabilir, bu yüzden iki en küçük değer aynıdır.
:::

::: solution exr:flw-edmonds-karp-paper
Her kesim için, @lem:flw-cut-flow gereğince $c_f(S, T) = c(S, T) - f(S, T) + f(T, S) = c(S, T) - |f| \ge |f^*| - |f|$ olur. $\delta^*$, bir artırıcı yolun en büyük artık kapasitesi olsun. $N_f$ içinde $c_f > \delta^*$ olan yaylar $s$'den $t$'ye bir yol içermez. $S$, $s$'nin bu yaylar boyunca ulaştığı küme olsun. O zaman $S$'den $T$'ye giden, $N_f$ ağının her yayı için $c_f \le \delta^*$ olur ve bunların sayısı en çok $2m$'dir. Yani $|f^*| - |f| \le c_f(S, T) \le 2m \delta^*$.

Her artırma $|f^*| - |f|$ farkını en az $1 - 1/(2m)$ çarpanı kadar küçültür, yani fark en çok eski farkın $1 - 1/(2m)$ katı olur. $k$ artırmadan sonra fark en çok $|f^*| e^{-k/(2m)}$ olur ve bu $k > 2m \ln |f^*|$ için 1'in altındadır. Fark bir tam sayı olduğundan o zaman 0'dır. Bu, $O(m \log |f^*|)$ artırma verir. En büyük artık kapasiteli bir yolu bulmak için, en kısa uzunluk yerine en iyi darboğazı tutan bir Dijkstra algoritması varyantı kullanın. $\Delta$ üzerinde ikili arama yapıp $c_f \ge \Delta$ olan yaylar boyunca arama yapmak da işe yarar.
:::

::: solution exr:flw-history
Harris ve Ross, 1955 tarihli ABD Hava Kuvvetleri raporunda Sovyetler Birliği'nden Doğu Avrupa ülkelerine uzanan demiryolu ağını incelediler. Ağın taşıyabileceği en büyük miktarı ve en küçük kapasiteli bir kesimi, yani kesilecek en ucuz hat kümesini istiyorlardı. Taşıma problemi, her güzergâhın maliyeti verilmişken malların arzlardan taleplere en ucuz nasıl gönderileceğini sorar. Bu, bir kaynak tarafı ve bir kuyu tarafı olan bir ağda maliyetli bir akış problemidir ve bir sevkiyatın hiç olup olmadığı sorusu bir en büyük akıştır. Schrijver bunu 1930 dolaylarında Sovyetler Birliği'ndeki çalışmalara ve 1940 dolaylarında L. V. Kantorovich ile F. L. Hitchcock'un çalışmalarına dayandırır. Ford ve Fulkerson en büyük akış en küçük kesim teoremini 1954 tarihli bir raporda ispatladı ve teorem 1956'da yayımlandı [@ford1956]; Elias, Feinstein ve Shannon da onu 1956'da bağımsız olarak ispatladı [@elias1956].
:::

::: solution exr:flw-dinitz-paper
$d$, bir evrenin başındaki uzaklıklar ve $f'$, evrenin sonundaki akış olsun. $N_{f'}$ içindeki her $(u, v)$ yayı ya $N_f$ içindeki bir yaydı ve $d(v) \le d(u) + 1$ sağlar, ya da düzey çizgesindeki bir yayın tersidir ve $d(v) = d(u) - 1$ sağlar. $N_{f'}$ içindeki her yol boyunca $d$ değeri yay başına en çok 1 artar. Yani $N_{f'}$ içinde $s$'den $t$'ye giden her yolun en az $d(t)$ yayı vardır. Tam $d(t)$ yayı varsa her yayı $d$ değerini 1 artırır, yani her biri düzey çizgesinin bir yayıdır. Her birinin artık kapasitesi pozitiftir, bu yüzden yolda dolu bir yay yoktur ve evre bitmemiş olurdu. Yani $d_{f'}(t) > d(t)$. $t$ ulaşılabilir olduğu sürece $1 \le d_f(t) \le n - 1$ olduğundan en çok $n - 1$ evre vardır.
:::

::: solution exr:flw-random-compute
Deneyi Go 1.26 yüklü bir Linux sunucusunda yaptık. Her köşeye rastgele köşelere giden beş yay verildi ve ilmekler atıldı. Tablo $m$, en büyük değeri, `EdmondsKarp` artırmalarını, `Dinitz` evrelerini ve yollarını ve süreleri veriyor.

| $n$ | $m$ | değer | EK artırmaları | EK süresi | Dinitz evreleri | Dinitz yolları | Dinitz süresi |
|---|---|---|---|---|---|---|---|
| 250 | 1246 | 219 | 13 | 0.3 ms | 4 | 13 | 0.2 ms |
| 500 | 2495 | 246 | 20 | 0.8 ms | 4 | 20 | 0.5 ms |
| 1000 | 4993 | 296 | 18 | 1.9 ms | 4 | 18 | 0.9 ms |
| 2000 | 9995 | 236 | 18 | 15.1 ms | 4 | 18 | 3.5 ms |

Sayılar, $n = 2000$ için yaklaşık $2 \cdot 10^7$ olan $nm$ sınırının yanında çok küçüktür ve evreler $n - 1$'in çok altındadır. Bu türden rastgele ağlar kolaydır. En küçük kesimleri $s$'nin ya da $t$'nin yanındadır ve bu köşelerin beş yayı yalnızca yaklaşık 250 birim taşır, bu yüzden birkaç kısa yol onu doldurur. Bu algoritmalar için zor durumlar, bu amaçla kurulmuş ağlar gerektirir.
:::
