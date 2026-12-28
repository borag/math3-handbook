---
title: Çözümler
source: content/D14-computational-complexity/07-counting-complexity/solutions.md
source_hash: "69fea77a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:shrp-opening
1. Yeni terimler $m_{22}$ içeren çarpımlardır: $m_{11} m_{22} m_{33} = 0$ ve bir tek permütasyon olan $3, 2, 1$ için $m_{13} m_{22} m_{31} = 1$. Demek ki permanent $3 + 1 = 4$, determinant ise $1 - 1 = 0$'dır.
2. Satırların permütasyonları, sütunların permütasyonları ve devrik alma. Bir satırı $c$ ile çarparsak permanent $c$ ile çarpılır.
3. Bütün ilmeklerden oluşan tek bir örtü. $n$'den $1$'e giden yayla ve $n \geq 2$ için iki tane vardır: ilmekler ve bütün köşelerden geçen döngü.
:::

::: answer chk:shrp-class
1. Tam olarak bir sertifikayı dışarıda bırakmamız gerekir. $B$'nin makinesi bir $y$ kelimesi görür ve bunun dışarıda bırakılacak olan, örneğin en küçük sertifika olup olmadığını bilmez. Daha küçük bir sertifika olup olmadığı $\mathrm{NP}$ türünden bir sorudur.
2. Birincisi için üç, ikincisi için yedi tane vardır: $x_1 \vee x_2$'nin doğru olduğu altı tane ve $x_1 = x_2 = 0$, $z = 1$ olan bir tane. Sayılar arasındaki çarpan formüle bağlıdır, dolayısıyla sayı kaybolur.
3. Altı yayın hepsiyle üç köşe ve yaysız dördüncü bir köşe. İki yaylı üç döngü $3 \cdot 2^2 = 12$ döngü, üç yaylı iki döngü $2 \cdot 2^3 = 16$ döngü verir. $28$ toplamı $2^4$'ten büyüktür.
:::

::: answer chk:shrp-valiant
1. $p = 3$ ve $q = 0$'dır, dolayısıyla değişken çizgesinin üç köşesi vardır: boş yanlış döngüsü için ilmeği olan taban ve doğru döngüsü üzerinde iki köşe daha. Matrisin $12 + 4 + 3 = 19$ satırı vardır. Formülü bir atama sağlar, dolayısıyla permanent $4^3 = 64$'tür.
2. Bir determinantta her örtünün, döngülerine bağlı bir işareti vardır. Bu yüzden sağlayan atamaların örtülerinin hepsi aynı işaretle sayılmazdı ve $X$ matrisi için altı koşul da değişirdi. Bir determinant polinom zamanda hesaplanabilir.
3. Birinci sütunda $0$'dan farklı bir elemanı olan tek satır ikinci satırdır. Demek ki
$$ \operatorname{perm} X = \operatorname{perm} \begin{pmatrix} 1 & -1 & -1 \\ 1 & 1 & 2 \\ 1 & 3 & 0 \end{pmatrix} = 1 \cdot 6 - 1 \cdot (0 + 2) - 1 \cdot (3 + 1) = 0 . $$
:::

::: answer chk:shrp-zero-one
1. İkili yazılışla $5 = 101$'dir, dolayısıyla $k = 2$'dir ve beş yeni köşe vardır: $a_2, a_1, a_0, b_2, b_1$. $a_2$'den dört yol, $a_0$'dan bir yol vardır.
2. Modül daha büyük değilse $s$'nin farklı değerleri aynı kalanı verebilir. $2^{6m} = 4^{3m}$ için kalan her formül için $0$'dır.
3. $t = n + 1$ noktası $\mathbb{F}_p$ içinde $0$'dır. Orada $A + tR = A$'dır; bu rastgele bir matris değildir ve $\beta$, $A$'da yanlış olabilir.
:::

::: answer chk:shrp-unique
1. En küçük küme için $|S| = 1 = 2^{2-2}$'dir ve $k = 2$ ona uyar. Demek ki $2, \dots, n + 1$ sayıları bütün büyüklükler için yeterlidir ve daha uzun bir liste her sayının olasılığını küçültürdü.
2. $a \cdot 111 = 0$ ise $000$ ve $111$ kelimelerinin ya ikisi de sağ kalır ya da ikisi de kalmaz. $a \cdot 111 = 1$ ise tam olarak biri sağ kalır. Demek ki olasılık $\frac12$'dir.
3. $0$ kelimesi her zaman sağ kalır. Madde 1, iki farklı $y, z \neq 0$ kelimesi için doğrudur: bunlar $\mathbb{F}_2$ üzerinde doğrusal bağımsızdır, dolayısıyla $a \cdot y$ ile $a \cdot z$ bağımsız iki hilesiz bittir.
:::

::: answer chk:shrp-parity
1. Önce “çift” der ve $6$'yı $0$'dan ayırt edemeyiz. Denklemden sonra “tek” der, dolayısıyla sağlayan bir atama vardır.
2. Herhangi sayıda çarpanın çarpımı ancak ve ancak hepsi tek sayı ise tek sayıdır. Ama çarpım için bir sertifika $2^n$ sertifikalık bir liste olurdu ve bu çok uzundur.
3. $v$ kelimesi, $y$ üzerindeki niceleyiciden önce seçilir ve $C$'nin makinesi onu bütün $y$'ler için kullanır. Her $y$ için $\frac13$ hatayla, $2^{q(n)}$ kelime üzerindeki birleşim sınırı hiçbir şey vermez ve her $v$'nin en az bir $y$ için yanlış olması mümkündür.
:::

::: answer chk:shrp-toda
1. $i = \lceil \log 8 \rceil = 3$ ve $K = 8$'dir. Modül $2^8 = 256$'dır.
2. $G(x) \equiv -3 \equiv 13 \pmod{16}$.
3. $t \equiv 0 \pmod m$ ise $t^2 \equiv 0 \pmod{m^2}$ olur. Ama $t \equiv -1 \pmod m$ için $t^2$ değerinin $m^2$ modülüne göre sabit bir kalanı yoktur: $m = 4$ için $3^2 = 9$ ve $7^2 = 49 \equiv 1 \pmod{16}$ olur.
:::

::: answer chk:shrp-approximate
1. $S = \emptyset$ için hiçbir kelime sağ kalmaz, dolayısıyla daha $k = 1$'de “hayır” için bir çoğunluk olur ve cevap pozitif bir sayı olurdu. $k^* = 1$ için $|T| > \frac{1}{16} \cdot 2^{k^*}$ sınırı $|S| \geq 1$ olmasını kullanır.
2. $\ell = 12$, $M = 60$ ve $t = 4 \cdot 73 = 292$. $k$'nin $63$ değeri vardır.
3. $\ell = 1$ için $8$ çarpanı farkıyla, $\ell = 3$ için $8^{1/3} = 2$ çarpanı farkıyla.
:::

::: answer chk:shrp-sampling
1. $|S_1| = |S_2| = 2$'dir, dolayısıyla $|U| = 4 = 2^L$ olur. $s = 3$'tür ve bir isabetin olasılığı $\frac34$'tür.
2. O zaman $2^L H / t$, $S_i$'lerin büyüklüklerinin toplamı olan $|U|$'ya yaklaşır. Bu, $s$'nin $m$ katı büyüklükte olabilir.
3. Hayır. $\neg \varphi$ için hata, $\neg \varphi$'nin $2^n$'ye yakın olabilen sayımına göre bağıldır. $\varphi$'yi sağlayan az sayıda atama varsa hata $\mathrm{\#SAT}(\varphi)$'den büyüktür.
:::

::: answer chk:shrp-link-chains
1. $8$ eşlemesi vardır: $e_4$'ü içermeyen $5$ eşleme ve ilk iki ayrıtın $e_4$ ile birlikte alınan $3 = 2 + 1$ eşlemesi. Demek ki $\rho_4 = \frac58$'dir.
2. $e_i$'yi bir mükemmel eşlemeden çıkarırsak geri kalan mükemmel değildir. Demek ki $N_{i-1} \geq \frac12 N_i$ yanlış olabilir. Çizgenin köşeleri varsa ilk $N_i$ sayıları $0$'dır ve bir oran, hiçbir örneğin onu göstermeyeceği kadar küçük olabilir.
:::

## Alıştırmalar

::: solution exr:shrp-three-rows
Birinci satıra göre açın: permanent $1 \cdot (1 \cdot 1 + 1 \cdot 2) + 2 \cdot (3 \cdot 1 + 1 \cdot 0) = 3 + 6 = 9$, determinant ise $1 \cdot (1 - 2) - 2 \cdot (3 - 0) = -7$'dir. Üç örtü vardır. Üç ilmeğin ağırlığı $1$'dir. $1$'deki ilmek ile $2$ ve $3$'ten geçen döngününki $1 \cdot 1 \cdot 2 = 2$'dir. $3$'teki ilmek ile $1$ ve $2$'den geçen döngününki $1 \cdot 2 \cdot 3 = 6$'dır. Toplam $9$'dur. $1$'den $3$'e ya da $3$'ten $1$'e yay yoktur, dolayısıyla hiçbir döngü üç köşenin hepsinden geçmez.
:::

::: solution exr:shrp-board
$b_n$ için ek kareye bakın. Boşsa geri kalan bir $2 \times n$ tahtadır. Değilse yatay bir domino onu ve $n$ sütununun üst karesini örter. Geriye $n - 1$ sütunlu ve alt satırda bir karesi daha olan bir tahta kalır. Simetriyle bu $b_{n-1}$ verir.

$a_n$ için son sütuna bakın. İki kare de boşsa ya da onları düşey bir domino örtüyorsa, her biri için $a_{n-1}$ yol vardır. İki yatay domino onları örtüyorsa $a_{n-2}$ yol vardır. Karelerden tam olarak birini yatay bir domino örtüyorsa, geri kalan $n - 2$ sütunlu ve bir karesi daha olan bir tahtadır. Her birinde $b_{n-2}$ yol olan böyle iki durum vardır.

Demek ki $a_1 = 2$ ve $b_1 = 2 + 1 = 3$ olur. O zaman $a_2 = 4 + 1 + 2 = 7$, $b_2 = 10$, $a_3 = 14 + 2 + 6 = 22$ ve $a_4 = 44 + 7 + 20 = 71$ olur.
:::

::: solution exr:shrp-sums
$f$ ve $g$, $B_f, B_g \in \mathrm{P}$ kümelerine ve $q_f$ ile $q_g$ polinomlarına ait olsun. Çarpım için bir sertifika, $|y| = q_f(|x|)$, $|z| = q_g(|x|)$, $\langle x, y \rangle \in B_f$ ve $\langle x, z \rangle \in B_g$ olan bir $yz$ kelimesidir. Bunlardan $f(x) g(x)$ tane vardır.

Toplam için $q = q_f + q_g$ olsun. Bir sertifika, $\langle x, y \rangle \in B_f$ olan $0 \, y \, 0^{q_g(|x|)}$ ya da $\langle x, z \rangle \in B_g$ olan $1 \, z \, 0^{q_f(|x|)}$ kelimesidir. Bütün bu kelimelerin uzunluğu $1 + q(|x|)$'tir ve ilk harf iki türü birbirinden ayırır.
:::

::: solution exr:shrp-fp
Makine, bir $q$ polinomu için en çok $q(|x|)$ adım atsın. Demek ki $f(x)$'in en çok $q(|x|)$ ikili basamağı vardır ve $f(x) < 2^{q(|x|)}$ olur. $B$, $|y| = q(|x|)$ olan ve ikili yazılışta bir sayı olarak okunan $y$'nin $f(x)$'ten küçük olduğu bütün $\langle x, y \rangle$ ikililerinin kümesi olsun. Bir makine $f(x)$'i hesaplar ve karşılaştırır, dolayısıyla $B \in \mathrm{P}$ olur. Tam olarak $f(x)$ tane $y$ kelimesi $f(x)$'ten küçüktür.
:::

::: solution exr:shrp-pp-oracle
$A \in \mathrm{PP}$ olsun. O zaman polinomu $q$ olan bir $f \in \mathrm{\#P}$ için $x \in A$ ancak ve ancak $f(x) > 2^{q(|x|)-1}$ ise geçerlidir. Demek ki $f(x)$ için bir soru $A$ hakkındaki bir sorunun yerini tutar ve $\mathrm{P}^A \subseteq \mathrm{P}^f$ olur.

$g \in \mathrm{\#P}$, polinomu $q$ ve kümesi $B$ olan bir fonksiyon olsun ve $q = q(|z|)$ yazın. $D$, $k$ ikili yazılışla verilmek üzere, $0 \leq k \leq 2^q$ ve $g(z) > k$ olan bütün $\langle z, k \rangle$ ikililerinin kümesi olsun. Bir makine $q + 1$ para atar ve $|y| = q$ olmak üzere bir $c \, y$ kelimesi elde eder. $c = 0$ için, $\langle z, y \rangle \in B$ ise kabul eder. $c = 1$ için, $y$ bir sayı olarak $2^q - k$'den küçükse kabul eder. Demek ki $2^{q+1}$ kelimenin $g(z) + 2^q - k$ tanesi “kabul” sonucuna götürür. Bu, ancak ve ancak $g(z) > k$ ise yarıdan çoktur. Demek ki $D \in \mathrm{PP}$ olur. Bir makine ikili aramayla $g(z) \in \{0, \dots, 2^q\}$ değerini $D$'ye en çok $q + 1$ soruyla bulur. Demek ki $\mathrm{P}^g \subseteq \mathrm{P}^D$ olur.
:::

::: solution exr:shrp-mod-two
(a) İki toplam yalnızca işaretlerde farklıdır ve $1 \equiv -1 \pmod 2$'dir. $\det M$'nin $2$ modülüne göre kalanı, kalanlar matrisinin $\mathbb{F}_2$ cismi üzerindeki determinantıdır. Yok etme onu $O(n^3)$ adımda hesaplar ve bütün sayılar $0$ ya da $1$'dir.

(b) İki parçalı çizgenin matrisinin permanentı mükemmel eşlemelerin sayısıdır. Tarafların büyüklükleri farklıysa bu sayı $0$'dır.
:::

::: solution exr:shrp-clause-table
Bir dış yay için $\Rightarrow$ yazarız. $3$ köşesindeki tek iç yaylar $4$ merkezine giden ve oradan gelen yaylardır.

| $F$ | örtü |
| --- | --- |
| $\emptyset$ | $1 \to 2 \to 1$ ve $3 \to 4 \to 3$ |
| $\{e_1\}$ | $1 \Rightarrow 2 \to 1$ ve $3 \to 4 \to 3$ |
| $\{e_2\}$ | $1 \to 2 \Rightarrow 3 \to 4 \to 1$ |
| $\{e_3\}$ | $3 \Rightarrow 1 \to 2 \to 4 \to 3$ |
| $\{e_1, e_2\}$ | $1 \Rightarrow 2 \Rightarrow 3 \to 4 \to 1$ |
| $\{e_2, e_3\}$ | $2 \Rightarrow 3 \Rightarrow 1 \to 4 \to 2$ |
| $\{e_1, e_3\}$ | $3 \Rightarrow 1 \Rightarrow 2 \to 4 \to 3$ |

$F$ ne $e_2$'yi ne de $e_3$'ü içeriyorsa $3 \to 4$ ve $4 \to 3$ zorunludur. Geri kalan $1$ ve $2$'nin bir örtüsüdür, dolayısıyla $2 \to 1$ zorunludur ve $1$'den $2$'ye $e_1$ ya da iç yay götürür. $\{e_2\}$ durumu metindedir. $\{e_3\}$ için $3$ köşesine $4 \to 3$ ile girilmelidir. O zaman $2$ köşesine $1 \to 2$ ile girilir ve $1$ kullanılmış olduğundan $2$'den yalnızca $4$'e çıkılabilir. $\{e_1, e_2\}$ için $3$ köşesinden $4$'e çıkılır. $1$ köşesine $2$'den ya da $4$'ten girilir, ama $2$, $e_2$'yi kullanır. $\{e_2, e_3\}$ için merkeze $1$'den girilir, çünkü $2$ ve $3$ dış yayları kullanır, ve geriye $4 \to 2$ kalır. $\{e_1, e_3\}$ için $3$ köşesine $4 \to 3$ ile girilir ve geriye $2 \to 4$ kalır.
:::

::: solution exr:shrp-ryser
Sabit bir $S$ kümesi için çarpımı açın: çarpım, $\prod_i m_{i f(i)}$ çarpımlarının bütün $f \colon \{1, \dots, n\} \to S$ fonksiyonları üzerindeki toplamıdır. $P_f = \prod_i m_{i f(i)}$ olsun ve $J$, $f$'nin görüntüsü olsun. Bütün formülde $P_f$, her $S \supseteq J$ için ortaya çıkar. Demek ki katsayısı şudur:
$$ \sum_{J \subseteq S \subseteq \{1, \dots, n\}} (-1)^{n - |S|} = \sum_{i=0}^{n - |J|} \binom{n - |J|}{i} (-1)^i , $$
burada $i = n - |S|$'dir. Bu, $|J| = n$ için $1$, aksi hâlde $(1 - 1)^{n - |J|} = 0$'dır. $|J| = n$ olan $f$ fonksiyonları permütasyonlardır, dolayısıyla toplam $\operatorname{perm} M$'dir.
:::

::: solution exr:shrp-parity-oracle
$f \in \mathrm{\#P}$, $A$'ya ait olsun. Bir $u$ kelimesi ve bir $b$ biti için $h(u, 1) = f(u)$ ve $h(u, 0) = f(u) + 1$ olsun. Demek ki $h(u, b)$ ancak ve ancak $b$, “$u \in A$ mıdır?” sorusunun doğru cevabı ise tek sayıdır ve $h \in \mathrm{\#P}$ olur.

$A$ kâhinli bir makine $B$'ye karar versin ve $T$, $|x|$'in bir polinomu olmak üzere, en çok $T$ soru sorsun. Bir $y$ kelimesi ve $b_1, \dots, b_T$ bitleri için makineyi $\langle x, y \rangle$ üzerinde çalıştırırız ve $i$ numaralı soruya cevap olarak $b_i$ bitini veririz. $u_1, \dots, u_{T'}$ bu çalışmanın soruları olsun. Çalışma kabul ediyorsa ve $i > T'$ için $b_i = 0$ ise $w(y, b)$, $\prod_{i \leq T'} h(u_i, b_i)$ çarpımı, aksi hâlde $0$ olsun. Sabit $y$ için, yalnızca doğru cevapları olan ve son sorudan sonra $b_i = 0$ olan tam olarak bir $b$ vardır. Öbür bütün $b$'ler için $w(y, b)$ sayısı çifttir. Demek ki $\sum_{y, b} w(y, b)$ toplamının paritesi, $\langle x, y \rangle \in B$ olan $y$'lerin sayısının paritesiyle aynıdır. @lem:shrp-closure gereğince toplam $\mathrm{\#P}$ içindedir.
:::

::: solution exr:shrp-two-sat
Fonksiyon $\mathrm{\#P}$ içindedir. $\Gamma$ bir çizge olsun. Her $v$ köşesi için bir $x_v$ değişkeni ve her $uv$ ayrıtı için $\neg x_u \vee \neg x_v$ tümcesini alın. Bir atama, ancak ve ancak $x_v = 1$ olan köşeler bağımsız bir küme oluşturuyorsa bütün tümceleri sağlar. Demek ki indirgeme sayıyı korur ve @exr:shrp-independent-sets zorluğu verir. Ayrıtsız bir çizge, $x_v$ değişkenlerinde boş formülü verir ve bu formülü sağlayan $2^n$ atama vardır.
:::

::: solution exr:shrp-naive
(a) Her terimi sağlayan $2^{40}$ atama vardır ve tam olarak bir atama ikisini de sağlar. Demek ki $s = 2^{41} - 1 = 2\,199\,023\,255\,551$ olur.

(b) Bir seçim $s \cdot 2^{-80} < 2^{-39}$ olasılıkla iyidir. Birleşim sınırı gereğince bir milyon seçim, $10^6 \cdot 2^{-39} \approx 1.8 \cdot 10^{-6}$'dan küçük bir olasılıkla iyi bir seçim içerir.

(c) $8 \cdot 2 \cdot 10^2 = 1600$ örnek.
:::

::: solution exr:shrp-boxes
Birleşim, $c_j$ tam sayı olmak üzere $[c_1, c_1 + 1] \times \dots \times [c_d, c_d + 1]$ birim küplerinden oluşur ve hacmi bunların $s$ sayısıdır. $S_i$, $i$ numaralı kutudaki birim küplerin kümesi olsun. $|S_i| = \prod_j (b_j - a_j)$ sayısının polinom sayıda basamağı vardır. $c \in S_i$ olan $(i, c)$ ikililerinin $U$ kümesinin $z$ numaralı ikilisi, @thm:shrp-karp-luby ispatındaki gibi bulunur. $i$'yi bulmak için büyüklükleri çıkarın, sonra $b_1 - a_1$, $b_2 - a_2$ ve devamına bölün. Kalanlar $c_j - a_j$ sayılarıdır. $i$'den önceki hiçbir kutu küpü içermiyorsa örnek bir isabettir. İspatın geri kalanı, $8 m e^2$ örnekle, aynıdır.

Birleşim, büyük kutunun çok küçük bir parçası olabilir. $[0, 1]^d$ ve $[1, 2]^d$ kutularının birlikte hacmi $2$'dir, onları çevreleyen $[0, 2]^d$ kutusunun hacmi ise $2^d$'dir.
:::

::: solution exr:shrp-sampling
Makine $s = \mathrm{\#SAT}(\varphi) \geq 1$ değerini sorar. $2^L$, $2$'nin $2^L \geq s$ olan en küçük kuvveti olsun. Makine $L$ para atar ve bir $z < 2^L$ sayısı elde eder. $z \geq s$ ise yeniden dener; toplam $k$ kez dener. Her denemede $z < s$ olması olasılığı $\frac12$'den büyüktür. Demek ki $k$ denemenin hepsi $2^{-k}$'den küçük bir olasılıkla başarısız olur. $z < s$ ise $z$, $\{0, \dots, s - 1\}$ içinde düzgün dağılımlıdır.

Şimdi makine, kelimelerin sırasında $z$ numaralı sağlayan atamayı bulur. $i = 1, \dots, n$ için $\varphi$'ye, $x_1, \dots, x_{i-1}$'i seçilmiş değerlerde ve $x_i$'yi $0$'da sabitleyen bir literalli tümceleri ekler. Yeni formülün $c$ sayımını sorar. $z < c$ ise $x_i = 0$ seçer. Aksi hâlde $z$'den $c$'yi çıkarır ve $x_i = 1$ seçer. Farklı $z$'ler farklı atamalara götürür ve $s$ atamanın hepsi ortaya çıkar.
:::

::: solution exr:shrp-independent-sets
*Madde 1.* Yeni çizgenin bir eşlemesi, $\Gamma$'nın $i$ ayrıtlı bir eşlemesinden ve birinci tarafın hâlâ serbest olan $n - i$ köşesinin her biri için bir seçimden oluşur. Bu seçim $k$ yeni komşudan biri ya da hiçbiridir. Demek ki sayı $\sum_{i=0}^{n} m_i (k+1)^{n-i}$'dir.

*Madde 2.* Bu, $k + 1$'in, katsayıları $m_i$ olan ve derecesi en çok $n$ olan bir polinomudur. $k = 0, \dots, n$ için değerleri onu belirler. Bir makine katsayılar için doğrusal denklemleri polinom zamanda çözer ve $m_n$ mükemmel eşlemelerin sayısıdır. @thm:shrp-zero-one gereğince iki parçalı bir çizgenin bütün eşlemelerinin sayısı #P-zordur.

*Madde 3.* $\Gamma'$ bir çizge olsun. Köşeleri $\Gamma'$'nün ayrıtları olan yeni bir çizge alın ve bir köşeyi paylaşan herhangi iki ayrıtı birleştirin. Bağımsız kümeleri $\Gamma'$'nün eşlemeleridir. Demek ki bağımsız kümelerin sayısı #P-zordur. $\mathrm{\#P}$ içindedir, çünkü bir sertifika bir köşe kümesidir.
:::

::: solution exr:shrp-mod-four
$4$ modülüne göre kalanlarla hesaplayın. Satırların yerlerini değiştirebiliriz. $M$'nin iki satırının eşit olduğunu varsayalım, diyelim ki $1$ ve $i$ satırları, elemanları $r_1, \dots, r_n$ olmak üzere eşit olsun. Permütasyonları bu satırların kullandığı iki sütuna göre sınıflandırırsak, her sütun çifti iki sırada da ortaya çıkar. Demek ki
$$ \operatorname{perm} M = 2 \sum_{j < k} r_j r_k \operatorname{perm} M_{jk} \equiv 2 \sum_{j < k} r_j r_k \det M_{jk} \pmod 4 , $$
burada $M_{jk}$, bu iki satır ve $j$ ile $k$ sütunları çıkarılmış $M$'dir. Son adım @exr:shrp-mod-two alıştırmasını kullanır. Demek ki iki satırı eşit olan matrisler için $n^2$'den az determinant gerekir.

*Birinci sütunda tek sayı olan bir eleman var.* Onu $1$ satırına taşıyın ve ona $u$ deyin. Öbür her $i$ satırı için $m_{i1} + c u \equiv 0 \pmod 4$ olan bir $c$ seçin ve $i$ satırına $1$ satırının $c$ katını ekleyin. Permanent $i$ satırına göre doğrusaldır. Demek ki, $i$ satırının yerinde $1$ satırı bulunan matrisin permanentının $c$ katı kadar artar ve bu sayıyı biliyoruz. $n - 1$ adımdan sonra birinci sütun $u, 0, \dots, 0$ olur. O zaman permanent, $n - 1$ satırlı bir matrisin permanentının $u$ katıdır ve bu matrisle devam ederiz.

*Birinci sütunun bütün elemanları çift sayı.* Bu sütuna göre açın. $m_{i1}$ çift sayı olduğundan daha küçük matrislerin permanentlarının yerine determinantları koyabiliriz. Demek ki $\operatorname{perm} M \equiv \sum_i m_{i1} \det M_{i1} \pmod 4$ olur ve ispat biter.

Toplamda $n^2$'den az satır işlemi vardır ve her biri için $n^2$'den az determinant gerekir.
:::

::: solution exr:shrp-average
$A$'nın $n$ satırı olsun.

*Bir asal.* $R$ düzgün dağılımlı ve $M$'nin rastgele seçimlerinden bağımsızsa, @thm:shrp-lipton ispatındaki gibi $n + 1$ değerin hepsi en az $\frac34$ olasılıkla doğrudur. Hilesiz paralar atan bir makine, $\mathbb{F}_p$'nin neredeyse düzgün dağılımlı elemanlarını elde eder: $L$ parayı bir sayı olarak okur ve $p$ modülüne göre kalanını alır. O zaman her kalanın olasılığı $\frac1p$'den $2^{-L}$'den daha az farklıdır. Demek ki $R$'nin $n^2$ elemanı birlikte bir olayın olasılığını $n^2 p \, 2^{-L}$'den daha az değiştirir. $L = 5 \lceil \log (n+1) \rceil + 9$ ile bu, $\frac1{12}$'den küçüktür, çünkü $n^2 p \leq 32 n^4$'tür. Demek ki @eq:shrp-lipton, $p$ modülüne göre $\operatorname{perm} A$ değerini en az $\frac23$ olasılıkla verir. Bunu tekrarlayın ve en sık çıkan cevabı alın. @thm:hoeffding gereğince $O(\log n + 1)$ çalışma, hatayı en çok $\frac{1}{3n}$ yapar.

*Yeterince asal.* @lem:spcx-primes lemmasını $m$ yerine $16n^2$ ile uygulayın: $32n^2$'ye kadar en az $16n^2 / \log (32n^2) = 16n^2 / (5 + 2 \log n)$ asal vardır. $2 \log n \leq 5(n - 1)$ olduğundan bu en az $\frac{16}{5} n$'dir. Bunlardan en çok $n$ tanesi en çok $n + 1$'dir. Demek ki en az $n$ asal, $p_1, \dots, p_n$, $n + 1$'den büyüktür ve onları bölme denemeleriyle buluruz. Çarpımları $n! \geq \operatorname{perm} A$ sayısından büyüktür.

*Hepsi birlikte.* Makine, en çok $n \cdot \frac{1}{3n} = \frac13$ toplam hatayla, her $p_i$ modülüne göre $\operatorname{perm} A$ değerini bulur. Çin kalan teoremi (@cor:pc-crt-many) $\operatorname{perm} A$ değerini verir.
:::

::: solution exr:shrp-third-level
$z \neq y$ olan bütün $z \in T$ için $h(z) \neq h(y)$ ise $h$'nin $y \in T$ kelimesini *yalıttığını* söyleriz.

*Madde 1.* $|T| \leq 2^{k-1}$ olsun. İki farklı kelime için $h(y) = h(z)$ olasılığı $2^{-k}$'dir, çünkü her denklem için $a \cdot (y + z) = 0$ olasılığı $\frac12$'dir. Demek ki rastgele bir $h$, $2^{k-1} \cdot 2^{-k} = \frac12$'den küçük bir olasılıkla $y$'yi yalıtmaz ve $M$ bağımsız listenin hepsi $2^{-M}$'den küçük bir olasılıkla $y$ için başarısız olur. $T$'de en çok $2^M$ kelime vardır. Demek ki pozitif olasılıkla her kelimenin onu yalıtan bir listesi vardır.

Şimdi $I(k)$ doğru olsun. Bir $h$ listesinin yalıttığı kelimelerin $h(y)$ değerleri farklıdır, dolayısıyla bunlardan en çok $2^k$ tane vardır. $M$ liste birlikte en çok $M \cdot 2^k$ kelimeyi yalıtır ve bunlar $T$'nin bütün kelimeleridir.

*Madde 2.* $I(k)$ önermesi şunu söyler: öyle $h_1, \dots, h_M$ vardır ki bütün $y, z_1, \dots, z_M$ için, şunun yanlış olduğu bir $i$ vardır: $y, z_i \in T$, $z_i \neq y$ ve $h_i(z_i) = h_i(y)$. Bir makine $M$ tane $i$ sayısını dener. $S$, $m$ ve $p$'yi @thm:shrp-stockmeyer ispatındaki gibi ve $M = m \ell$ ile $T = S^\ell$ alın. O zaman bunlar $\Sigma_2^p$ içindeki bir kümeye sorulardır.

Makine önce $S$'nin boş olup olmadığını sorar. Bu soru aynı kümeye sorulabilir: bir ilk harf, iki sorudan hangisinin sorulduğunu söyler. Sonra $I(k^*)$'ın doğru olduğu en küçük $k^* \geq 0$ sayısını bulur. Bu sayı en çok $M + 1$'dir ve şu geçerlidir:
$$ \tfrac14 \cdot 2^{k^*} < |T| \leq M \cdot 2^{k^*} . $$
Soldaki sınır, $k^* \geq 1$ için $I(k^* - 1)$ yanlış olduğundan, $k^* = 0$ için ise $|T| \geq 1$ olduğundan geçerlidir. $\ell = 16 m p^2$ ve $u = mp$ alın. O zaman $\log M = \log (16 u^2) = 4 + 2 \log u \leq 4u$ olur, dolayısıyla $\frac{1}{\ell} \log M \leq \frac{4 m p}{16 m p^2} = \frac{1}{4p}$ olur. Ayrıca $\frac{2}{\ell} \leq \frac{1}{8p}$'dir. Demek ki $R = 2^{k^*/\ell}$, $2^{-1/(4p)} |S| \leq R < 2^{1/(8p)} |S|$ koşulunu sağlar. Bu sınırlar en az @eq:shrp-root sınırları kadar iyidir ve o ispatın sonundaki yuvarlama $F$'yi verir.
:::

::: solution exr:shrp-lipton-half
$R$ ve $Q$'yu düzgün dağılımla seçin. $t \in \{1, \dots, N\}$ için $A_t = A + tR + t^2 Q$ ve $v_t = \beta(A_t)$ olsun. $p > N$ olduğundan bu $t$'ler $\mathbb{F}_p$'nin farklı elemanlarıdır ve $0$ değildir. $t \neq t'$ için $(R, Q) \mapsto (A_t, A_{t'})$ dönüşümü birebir örtendir, çünkü $t t'^2 - t' t^2 = t t' (t' - t) \neq 0$'dır. Demek ki her $A_t$ düzgün dağılımlıdır ve $A_t$'ler ikişerli bağımsızdır.

$X$, $v_t = \operatorname{perm} A_t$ olan $t$'lerin sayısı olsun. Ortalaması en az $(\frac12 + \varepsilon) N$ ve varyansı en çok $\frac{N}{4}$'tür (@prop:indep-variance-pairwise). $n + \frac12 \leq \frac{\varepsilon N}{2}$ olduğundan, $X < \frac{N}{2} + n + \frac12$ olayı ortalamadan $\frac{\varepsilon N}{2}$'den büyük bir sapma gerektirir. @thm:chebyshev-inequality gereğince olasılığı en çok şudur:
$$ \frac{N/4}{\varepsilon^2 N^2 / 4} = \frac{1}{\varepsilon^2 N} \leq \frac13 . $$

Aksi hâlde değerlerin en çok $\frac{N - (2n + 1)}{2}$ tanesi yanlıştır. $h(t) = \operatorname{perm} A_t$ fonksiyonu derecesi en çok $2n$ olan bir polinomdur. $N$ nokta ve $k = 2n + 1$ katsayıyla @thm:bwd-welch gereğince, $\mathbb{F}_p$ üzerindeki doğrusal denklemler $h$'yi $v_t$'lerden belirler. Cevap $h(0) = \operatorname{perm} A$'dır.
:::

::: solution exr:shrp-compute
(a) $n!$ çarpımın her biri $2^{-n}$ olasılıkla $1$'dir. Demek ki ortalama $n! \, 2^{-n}$'dir. $n = 18$ için bu yaklaşık $2.44 \cdot 10^{10}$'dur.

(b) Permanent $40\,661\,590\,272$'dir. Bu, ortalamanın $1.66$ katıdır.

(c) $0$'dır. $(19 - i) j \equiv - ij \pmod{19}$ olduğundan, $m_{ij}$ ile $m_{19 - i, j}$'den tam olarak biri $1$'dir. Demek ki her $i$ için $i$ ve $19 - i$ satırlarının toplamı birlerden oluşan satırdır. $1$ ve $18$ satırlarının toplamı $2$ ve $17$ satırlarının toplamına eşittir ve satırlar doğrusal bağımlıdır.
:::

::: solution exr:shrp-lean-ryser
İspat @exr:shrp-ryser çözümünü izler. `signs` adımı, $T$, $S$'nin tümleyeni olmak üzere, $f$'nin görüntüsünü içeren $S$ kümeleri üzerindeki toplamdır.

```lean
import Mathlib.LinearAlgebra.Matrix.Permanent
import Mathlib.Algebra.BigOperators.Ring.Finset
import Mathlib.Combinatorics.Enumerative.InclusionExclusion
import Mathlib.Data.Fintype.Perm

open Finset Equiv

theorem ryser {n : ℕ} {R : Type*} [CommRing R] (M : Matrix (Fin n) (Fin n) R) :
    M.permanent = ∑ S : Finset (Fin n), (-1) ^ #Sᶜ * ∏ i, ∑ j ∈ S, M i j := by
  classical
  have expand (S : Finset (Fin n)) : ∏ i, ∑ j ∈ S, M i j
      = ∑ f : Fin n → Fin n, if ∀ i, f i ∈ S then ∏ i, M i (f i) else 0 := by
    rw [prod_univ_sum, ← sum_filter]
    refine sum_congr ?_ fun _ _ => rfl
    ext f; simp [Fintype.mem_piFinset]
  have signs (f : Fin n → Fin n) :
      ∑ S : Finset (Fin n), (if ∀ i, f i ∈ S then (-1 : R) ^ #Sᶜ else 0)
        = if Function.Surjective f then 1 else 0 := by
    have h : ∑ S : Finset (Fin n), (if ∀ i, f i ∈ S then (-1 : R) ^ #Sᶜ else 0)
        = ∑ T ∈ (univ.image f)ᶜ.powerset, (-1 : R) ^ #T := by
      rw [← sum_filter]
      refine sum_nbij' (fun S => Sᶜ) (fun T => Tᶜ) ?_ ?_ ?_ ?_ ?_
      · intro S hS
        simp only [mem_filter, mem_univ, true_and] at hS
        simp only [mem_powerset]
        intro j hj
        simp only [mem_compl, mem_image, mem_univ, true_and, not_exists] at hj ⊢
        exact fun i hi => hj (hi ▸ hS i)
      · intro T hT
        simp only [mem_powerset] at hT
        simp only [mem_filter, mem_univ, true_and, mem_compl]
        intro i hi
        simpa using hT hi
      · simp
      · simp
      · simp
    have z := sum_powerset_neg_one_pow_card (x := (univ.image f)ᶜ)
    rw [h]
    have z' := congrArg (Int.cast : ℤ → R) z
    push_cast at z'
    rw [z']
    congr 1
    rw [eq_iff_iff, compl_eq_empty_iff]
    exact image_univ_eq_univ
  simp_rw [expand, mul_sum]
  rw [sum_comm]
  have pull (f : Fin n → Fin n) :
      ∑ S : Finset (Fin n), (-1 : R) ^ #Sᶜ * (if ∀ i, f i ∈ S then ∏ i, M i (f i) else 0)
        = if Function.Surjective f then ∏ i, M i (f i) else 0 := by
    have := congrArg (· * ∏ i, M i (f i)) (signs f)
    simp only [sum_mul, ite_mul, zero_mul, one_mul] at this
    rw [← this]
    refine sum_congr rfl fun S _ => ?_
    split_ifs <;> simp
  simp_rw [pull]
  rw [← sum_filter, ← Matrix.permanent_transpose, Matrix.permanent]
  symm
  refine sum_bij' (fun f hf => Equiv.ofBijective f
      (Finite.surjective_iff_bijective.1 (mem_filter.1 hf).2)) (fun σ _ => ⇑σ) ?_ ?_ ?_ ?_ ?_
  · simp
  · intro σ _
    simpa using σ.surjective
  · intro f _; rfl
  · intro σ _; ext; rfl
  · intro f _; simp [Matrix.transpose_apply]
```

`Matrix.permanent`, $\prod_i m_{\sigma(i) i}$ çarpımlarıyla tanımlanır, dolayısıyla ispat bir matris ile devriğinin aynı permanenta sahip olmasını kullanır.
:::
