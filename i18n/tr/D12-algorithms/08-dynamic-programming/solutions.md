---
title: Çözümler
source: content/D12-algorithms/08-dynamic-programming/solutions.md
source_hash: "d249572f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dyp-subproblems
1. `FibNaive`, $n = 10$ için $2F_{11} - 1 = 177$ çağrı yapar. `FibTable` 10 toplama yapar, döngüsünün her turunda bir tane.
2. $T_0$, $T_1$ ve $T_2$ verildiğinde köşeler $T_0, \dots, T_5$'tir. $T_3$, $T_4$ ve $T_5$'in her birinin üç yayı vardır, bu yüzden 9 yay vardır.
3. Alt problemler, $m \le n$ ve $i \le k$ olan $\binom{m}{i}$ değerleridir. Bunlardan $O(nk)$ tane vardır ve her biri bir toplamayla bulunur, bu yüzden tablo $O(nk)$ adım sürer. Bu, $k$ sütununda kesilmiş Pascal üçgenidir.
:::

::: answer chk:dyp-intervals
1. İstekler zaten bitiş zamanı sırasındadır. O zaman $p = (0, 0, 1, 2)$ ve tablo $M = (0, 2, 5, 5, 10)$ olur. Geri yürüyüş 4'ü alır, $p(4) = 2$'ye gider, 2'yi alır ve durur. En iyi küme $\{[2, 5), [6, 9)\}$'dir ve değeri 10'dur.
2. İspat, $j$ ile uyumlu olan ve $j$'den önce gelen isteklerin bir $1, \dots, p(j)$ önekini oluşturmasına ihtiyaç duyar. Bu, bitiş zamanları artarken geçerlidir. Başlangıç zamanına göre bir sıralamada, $s_j$'ye kadar biten istekler bir önek oluşturmak zorunda değildir.
3. En büyük bir küme verir ama her zaman aynı kümeyi vermez. $[0, 2)$, $[1, 3)$, $[3, 4)$ için açgözlü kural $[0, 2)$ ve $[3, 4)$'ü alır. Geri yürüyüş $[3, 4)$'ü alır, sonra $[1, 3)$'ü alır, çünkü $1 + M[0] \ge M[1]$.
:::

::: answer chk:dyp-sequences
1. $\ell = (1, 2, 1, 3, 2, 3)$. $T$ tablosu $[2]$, $[2, 7]$, $[1, 7]$, $[1, 7, 8]$, $[1, 2, 8]$, $[1, 2, 8]$'dir. Yani $L = 3$, örneğin $2, 7, 8$.
2. $\operatorname{lcs}(\text{ABCB}, \text{BACB}) = 3$ ve son sütun $0, 1, 2, 2, 3$'tür. ACB bir en uzun ortak alt dizidir, BCB de öyledir.
3. $d(\text{cat}, \text{act}) = 2$. c, a, t'nin a, c, t üzerine hizalanmasının maliyeti 2'dir. Bir değişiklik yetmez, çünkü kelimeler aynı uzunluktadır ve iki yerde farklıdır.
:::

::: answer chk:dyp-knapsack
1. Satırlar $0, 0, 0, 0, 0, 0$; sonra $0, 0, 3, 3, 3, 3$; sonra $0, 0, 3, 4, 4, 7$; sonra $0, 0, 3, 4, 5, 7$'dir. En iyi değer 7'dir ve ilk iki öğeyle elde edilir.
2. Yukarı doğru gidildiğinde $s - a_i$ elemanı yeni satırı zaten içerebilir, bu yüzden bir öğe iki kez kullanılabilir. $a_1 = 2$ ile döngü önce $s = 2$'yi, sonra $s = 2$'den $s = 4$'ü işaretler ve 4 toplamını bildirir.
3. Hayır. Girdi olan $n$ sayısı yaklaşık $\log_2 n$ bittir ve tablo $n$ adım sürer, bu da bu uzunluğa göre üsteldir. Tablo sözde polinomdur.
:::

::: answer chk:dyp-chains
1. En iyi sıra $(A_1 A_2)(A_3 A_4)$'tür ve maliyeti $150 + 180 + 75 = 405$'tir.
2. $C_5 = 42$.
3. Kökü 3 olan, altında 1 ya da 2 anahtarı, onun da altında öbür anahtarı bulunan ağacın maliyeti $0.6 + 2 \cdot 0.2 + 3 \cdot 0.2 = 1.6$'dır. Dengeli ağacın maliyeti $0.2 + 2 \cdot 0.8 = 1.8$'dir.
:::

::: answer chk:dyp-trees-subsets
1. Uzak uçtan başlayınca $\operatorname{in}/\operatorname{out}$ çiftleri $1/0$, $1/1$, $2/1$, $2/2$, $3/2$'dir. Yanıt 3'tür.
2. $(n - 1) 2^{n-2}$: $n - 1$ tane $j$ şehrinin her biri $2^{n-2}$ tane $S$ kümesinde bulunur.
3. Yolun sonraki yayı son şehirden başlar, bu yüzden uzunluğu $j$'ye bağlıdır. Aynı kümeden geçen ve farklı şehirlerde biten iki yol farklı biçimlerde uzar.
:::

::: answer chk:dyp-shortest-paths
1. $k = 0$ için yalnızca $d_0(s) = 0$ sonludur. Her tur bir köşe ekler: $k \ge 1$ için $d_k(a) = 1$, $k \ge 2$ için $d_k(b) = 2$ ve $d_3(c) = 3$.
2. $P_1 Q P_3$ yürüyüşünden bir döngüyü çıkaran adımda. Negatif bir döngü, yürüyüşü aynı uçlar arasındaki her yoldan daha hafif yapardı.
:::

## Alıştırmalar

::: solution exr:dyp-lcs-hand
Tablonun son satırı $0, 0, 1, 2, 2, 3, 3, 3$'tür, bu yüzden $\operatorname{lcs} = 3$. Geri yürüyüş ONE'ı bulur ve bu, uzunluğu 3 olan tek ortak alt dizidir.
:::

::: solution exr:dyp-knapsack-hand
Son satır $0, 1, 3, 4, 5, 7, 8, 9$'dur, bu yüzden en iyi değer 9'dur. Geri yürüyüş 4 ve 3 numaralı öğeleri atlar, 2 ve 1 numaralı öğeleri alır. $\{2, 3, 4\}$ kümesi de en iyidir.
:::

::: solution exr:dyp-edit-hand
Uzaklık 5'tir. Optimal hizalamalardan biri, bir silme, üç değiştirme ve bir eklemeyle, inte-ntion üzerine -execution hizalamasıdır.
:::

::: solution exr:dyp-stairs
Son hamle bir ya da iki basamaktır, bu yüzden yolların sayısı $s_n$, $s_1 = 1$ ve $s_2 = 2$ ile $s_n = s_{n-1} + s_{n-2}$ bağıntısını sağlar. Bu, aynı başlangıçla $F_{n+1}$'in indirgeme bağıntısıdır. Üç basamaklık hamlelerle, $t_0 = 1$ olmak üzere $t_n = t_{n-1} + t_{n-2} + t_{n-3}$ olur ve $t_0, \dots, t_{10}$ değerleri $1, 1, 2, 4, 7, 13, 24, 44, 81, 149, 274$'tür.
:::

::: solution exr:dyp-rod-cutting
İlk parçanın bir $i$ uzunluğu vardır ve geri kalan $n - i$ uzunluğunda bir çubuktur. Yani $r_0 = 0$ ile $r_n = \max_{1 \le i \le n} (p_i + r_{n-i})$ olur ve tablo $\sum_n n = O(n^2)$ adım sürer. Değerler $1, 5, 8, 10, 13, 17, 18, 22$'dir. Yani $r_8 = 22$ ve 2 ile 6 uzunluğundaki parçalardan elde edilir.
:::

::: solution exr:dyp-palindrome
$P(i, j)$, $x_i \cdots x_j$ için yanıt olsun. O zaman $P(i, i) = 1$, $P(i, i - 1) = 0$ ve $x_i = x_j$ ise $P(i, j) = P(i + 1, j - 1) + 2$, değilse $\max(P(i + 1, j), P(i, j - 1))$ olur. İspat, @thm:dyp-lcs teoreminin ispatıyla aynıdır. $O(n^2)$ aralık vardır. “character” için yanıt 5'tir ve “carac” ile elde edilir. $x$'in palindromik bir alt dizisi aynı zamanda $x^R$'nin de alt dizisidir, bu yüzden yanıt en çok $\operatorname{lcs}(x, x^R)$'dir. Tersine, $L$ uzunluğundaki ortak bir $z$, $x$'te $i_1 < \dots < i_L$ konumlarında ve $x^R$ içinde okunduğunda $x$'in $j_1 > \dots > j_L$ konumlarında olsun. $k$, $i_k \le j_k$ olan son indis olsun, yoksa 0. O zaman $i_1, \dots, i_k, j_k, \dots, j_1$ konumlarındaki $z_1 \cdots z_k z_k \cdots z_1$, $2k$ uzunluğunda, $i_k = j_k$ ise $2k - 1$ uzunluğunda bir palindromdur. Ayrıca $j_L, \dots, j_{k+1}, i_{k+1}, \dots, i_L$ konumlarındaki $z_L \cdots z_{k+1} z_{k+1} \cdots z_L$, $2(L - k)$ uzunluğunda bir palindromdur. İkisinden birinin uzunluğu en az $L$'dir.
:::

::: solution exr:dyp-coin-change
$N(0) = 0$ ve $N(W) = 1 + \min\{N(W - c_i) : c_i \le W\}$, çünkü son madenî para değerlerden biridir. Her birinde $k$ terim olan $W$ eleman vardır. $1, 3, 4$ madenî paraları için $N(0), \dots, N(6)$ değerleri $0, 1, 2, 1, 1, 2, 2$'dir, yani $N(6) = 2$ ve $3 + 3$ ile elde edilir. Yolları sırasız saymak için madenî paraları değerlerine göre birer birer ele alın: her $c_i$ için ve artan sırada her $w \ge c_i$ için, $w - c_i$ noktasındaki sayıyı $w$ noktasındaki sayıya ekleyin. $1, 3, 4$ madenî paraları ve $W = 6$ için 4 yol vardır.
:::

::: solution exr:dyp-path-independent
1. $\lceil n/2 \rceil$; tek numaralı köşeler bunu sağlar. Her $\{2i - 1, 2i\}$ ayrıtı kümeden en çok bir köşe içerir.
2. $1, \dots, j$ arasındaki en iyi bir küme ya $j$'yi içermez, ya da $j$'yi içerir, $j - 1$'i içermez ve geri kalanı için $1, \dots, j - 2$ arasındaki en iyi kümedir.
3. $3, 1, 1, 3$ ağırlıkları için tek numaralı köşeler 4, çift numaralı köşeler de 4 ağırlığındadır, ama $\{1, 4\}$ 6 ağırlığındadır.
4. $v$'yi içeren ya da içermeyen $T_v$ örtüleri için $\operatorname{in}(v)$ ve $\operatorname{out}(v)$ değerlerini tutun. O zaman $\operatorname{in}(v) = 1 + \sum \min(\operatorname{in}(u), \operatorname{out}(u))$ ve $\operatorname{out}(v) = \sum \operatorname{in}(u)$ olur, çünkü bir çocuğa giden her ayrıt çocuk tarafından örtülmelidir.
:::

::: solution exr:dyp-longest-path
$a$'dan $b$'ye en uzun basit yol $a, d, c, b$'dir ve $a$'dan $d$'ye en uzun yol $a, b, c, d$'dir. İlk yolun $a, d$ parçası, $a$'dan $d$'ye en uzun yol değildir. $d$'den $b$'ye en uzun yol $d, c, b$ ya da $d, a, b$'dir. Her biri $a, b, c, d$ ile $d$ dışında bir köşe paylaşır, bu yüzden birleşip basit bir yol oluşturmazlar. Demek ki iki uca göre indislenen bir tablo elemanlarını birleştiremez: en iyi parça, kendi dışında kullanılan köşelere bağlıdır.
:::

::: solution exr:dyp-bst-weights
Kökü $r$ olan bir ağaçta sol alt ağaç $i, \dots, r - 1$ anahtarlarını ve $i - 1, \dots, r - 1$ yapraklarını, sağ alt ağaç da $r + 1, \dots, j$ anahtarlarını ve $r, \dots, j$ yapraklarını içerir. Bir alt ağacın her anahtarı ve her yaprağı bütün ağaçta bir düzey daha derindedir. Böylece maliyet, $p_r$ artı alt ağaçların maliyetleri artı onların bütün anahtarlarının ve yapraklarının ağırlıklarıdır; bu da $w(i, j)$ artı alt ağaçların maliyetleridir. $i, \dots, i - 1$ üzerindeki boş ağaç, 1 derinliğindeki $i - 1$ yaprağıdır ve maliyeti 0'dır. İspatın geri kalanı @thm:dyp-optimal-bst teoreminin ispatıyla aynıdır.
:::

::: solution exr:dyp-hirschberg
1. Ortak bir $z$ alt dizisini, $x_{\le h}$'den gelen terimlerden sonra bölün ve bu terimlerin sonuncusunun $y$ içindeki konumuna $j$ deyin. O zaman $|z| \le c^{+}(j) + c^{-}(j)$. Tersine, iki yarı için iki ortak alt dizi, birleşerek $x$ ve $y$ için bir ortak alt dizi verir.
2. $c^{+}$ satırı, $x_{\le h}$ ve $y$ için tablonun son satırıdır ve iki satırla hesaplanır. $c^{-}$ satırı, iki kelimenin tersten okunması için aynıdır.
3. Yarıların büyüklükleri $h \times j$ ve $(m - h) \times (n - j)$'dir. Özyinelemenin her düzeyinde bunların çarpımları toplamı en çok $mn/2$, sonra $mn/4$ ve böyle devam eder. Bu yüzden toplam en çok $2 c\, mn$'dir. Bellek, iki satır artı $O(\log m)$ derinliğindeki yığıt ve çıktıdır.
:::

::: solution exr:dyp-lis-fast
$a_j$, $T[k]$ içine girdiğinde, $T[k - 1]$ içindeki terimin indisini saklayın, $k = 1$ ise hiçbir şey saklamayın. Bu terim $a_j$'den öncedir ve ondan küçüktür, bu yüzden saklanan indisler her terimden geriye doğru artan bir alt dizi oluşturur. @prop:dyp-lis-patience gereğince $a_j$'nin işaret ettiği terim $k - 1$ uzunluğunda bir alt dizinin sonudur, bu yüzden $T[L]$'den başlayan zincirin uzunluğu tümevarımla $L$'dir. Her adım ikili aramaya $O(1)$ iş ekler.
:::

::: solution exr:dyp-tsp-table
1. $n - 1$ tane $j$ şehrinin her biri $\{1, \dots, n-1\}$ kümesinin $2^{n-2}$ alt kümesinde bulunur.
2. $n = 30$ için $29 \cdot 2^{28}$ durum vardır, bu yüzden $8 \cdot 29 \cdot 2^{28}$ bayt, yani 58 GiB.
3. Her durumda en iyi $i$ saklandığında, tam küme için minimumu veren $j$'den başlayın ve $S$ tek şehirli olana kadar $(S \setminus \{j\}, i)$ durumuna geri adım atın.
4. $n = 10, 20, 30$ için $2^n n^2$ yaklaşık $10^5$, $4 \cdot 10^8$ ve $10^{12}$'dir. $(n - 1)!$ yaklaşık $3.6 \cdot 10^5$, $1.2 \cdot 10^{17}$ ve $8.8 \cdot 10^{30}$'dur.
:::

::: solution exr:dyp-subset-sum-pseudo
1. $n$ öğenin her biri için $t + 1$ eleman bir kez taranır.
2. Sayıların her biri en çok $n$ bit uzunluğundadır, bu yüzden girdi $O(n^2)$ bittir, ama $t + 1 = 2^n$.
3. Bütün sayılar en çok $n^3$ ise $t$ değeri $n \cdot n^3$ noktasında kesilebilir ve tablo $O(n^5)$ adım sürer. Birli düzende girdinin uzunluğu en az $t$'dir, bu yüzden $O(nt)$ uzunluğun bir polinomudur.
4. P sınıfında zaman, girdinin bit sayısının bir polinomu olmalıdır ve $t$ bu sayıya göre üstel olabilir.
:::

::: solution exr:dyp-bellman-paper
Sırt çantasının durumu, kalan $w$ kapasitesi ve haklarında henüz karar verilmemiş öğelerin $i$ sayısıdır. Karar, $i$ öğesini almak ya da almamaktır. Fonksiyonel denklem $f_i(w) = \max\bigl(f_{i-1}(w), v_i + f_{i-1}(w - w_i)\bigr)$'dir; yani kararların üzerinden, kararın ödülü artı yeni durumdan elde edilen en iyi değerin maksimumu alınır. Bu, $f_i(w) = K(i, w)$ alındığında @thm:dyp-knapsack teoremidir.
:::

::: solution exr:dyp-wagner-paper
$\gamma(a \to b)$, $\gamma(a \to -)$ ve $\gamma(- \to b)$ maliyetleriyle indirgeme bağıntısı, $\gamma(a \to a) = 0$ ile $d(i, j) = \min\bigl(d(i - 1, j) + \gamma(x_i \to -), d(i, j - 1) + \gamma(- \to y_j), d(i - 1, j - 1) + \gamma(x_i \to y_j)\bigr)$ olur. En iyi düzenleme dizisinin en iyi izle aynı maliyette olduğunun ispatı, makalenin belirttiği $\gamma$ koşullarını gerektirir. Üçgen eşitsizliği türünden bir koşul olmazsa, bir harf üzerindeki iki düzenleme tek bir doğrudan düzenlemeden daha ucuz olabilir ve bir iz bunları kaydedemezdi.
:::

::: solution exr:dyp-needleman-paper
Bir harf çifti için $s(a, b)$ puanı ve bir boşluk için $g$ cezasıyla en iyi puan $S(i, j) = \max\bigl(S(i - 1, j - 1) + s(x_i, y_j), S(i - 1, j) - g, S(i, j - 1) - g\bigr)$ bağıntısını sağlar. $s(a, a) = 1$, $a \ne b$ için $s(a, b) = 0$ ve $g = 0$ ile, eşleşmeyen bir sütun iki boşluk sütunuyla aynı puanı alır. O zaman $S(i, j)$, @thm:dyp-lcs teoremindeki indirgeme bağıntısını sağlar, çünkü bir eşleşmeyi almak değerlidir, aksi hâlde son harflerden biri atılabilir. Yani $S(m, n) = \operatorname{lcs}(x, y)$.
:::

::: solution exr:dyp-held-karp-paper
İki makale de durumu bir şehir kümesi ve yolun bittiği şehirle indisler ve ikisi de @thm:dyp-held-karp teoremindeki indirgeme bağıntısını yazar. Held ve Karp bunu diğer sıralama problemleri arasına yerleştirir. Alıştırmanın asıl amacı, $(n - 1) 2^{n-2}$ durumlu ve $O(2^n n^2)$ adımlı iş sayımlarını ve gösterimi karşılaştırmaktır.
:::

::: solution exr:dyp-knuth-paper
Sabit bir $\ell$ için $\rho(i, j)$ kökü $\rho(i, j - 1)$ ile $\rho(i + 1, j)$ arasındadır, bu yüzden 4. adım $\rho(i + 1, j) - \rho(i, j - 1) + 1$ kök dener. $j = i + \ell - 1$ ile $i$ üzerindeki toplam teleskopiktir: $\rho(i + 1, i + \ell - 1)$ terimi, sonraki $i$'nin $-\rho(i + 1, i + \ell - 1)$ terimiyle sadeleşir. Geriye kalan en çok $\rho(n - \ell + 2, n) - \rho(1, \ell - 1) + n \le 2n$'dir. $\ell$'nin $n$ değeri üzerinden toplandığında iş $O(n^2)$'dir.
:::

::: solution exr:dyp-edit-compute
$499\,500$ çift vardır ve her birinin tablosunda yaklaşık $8.5^2 \approx 72$ eleman vardır, yani toplamda yaklaşık $3.6 \cdot 10^7$ eleman. Go'da bu bir saniyenin çok altında sürer. Uzunluklar iki katına çıktığında süre yaklaşık 4 katına çıkar, çünkü tabloda $mn$ eleman vardır. Rastgele kelime çiftlerinin çoğunun uzaklığı, uzun kelimenin uzunluğuna yakındır ve uzaklığı 1 ya da 2 olan çiftler nadirdir.
:::
