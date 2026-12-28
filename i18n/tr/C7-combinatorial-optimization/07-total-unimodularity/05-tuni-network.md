---
title: Matrisin arkasındaki bir ağaç
source: content/C7-combinatorial-optimization/07-total-unimodularity/05-tuni-network.md
source_hash: "e1932cd9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:tuni-network beş yaylı bir ağaç ve 3'ten 6'ya giden bir $b$ yayı daha gösterir. Ağaçta 3'ten 6'ya gitmek için $a_2$'yi ileri, $a_3$'ü ileri ve $a_5$'i geri yönde kullanırız. İleri için $1$, geri için $-1$ ve kullanmadığımız yaylar için $0$ yazın. Bu, sağdaki sütunu verir. Başka yaylar için de aynısını yaparsak bir matris elde ederiz.

::: figure fig:tuni-network {fig=c7-tuni-network width=0.95}
$a_1, \dots, a_5$ yayları olan bir yönlü ağaç ve onun dışında bir $b$ yayı. Ağacın, $b$'nin başlangıcından bitişine giden yolunun yayları kalındır. $b$'nin sütununda, yolun ileri yönde kullandığı yaylar için $1$, geri yönde kullandıkları için $-1$ vardır.
:::

::: definition def:tuni-network-matrix (Ağ matrisi) {lean="none: Mathlib has no network matrices"}
$T$, sonlu bir $V$ kümesi üzerinde, yönleri unutursak bir ağaç olan bir yönlü çizgenin yay kümesi olsun. $A$, $V$ üzerinde sonlu bir yay kümesi olsun. $T$ ve $A$'nın **ağ matrisi**nin (network matrix) $T$'deki her yay için bir satırı ve $A$'daki her yay için bir sütunu vardır. $A$'daki $b = (v, w)$ ve $a \in T$ için, $T$'de $v$'den $w$'ye giden yola bakın. Yol $a$'dan başlangıçtan bitişe doğru geçiyorsa eleman $1$, bitişten başlangıca doğru geçiyorsa $-1$, $a$'yı kullanmıyorsa $0$'dır.
:::

$A$'daki paralel yaylar eşit sütunlar verir; bir ilmek ise 0 sütununu verir, çünkü yolunun hiç yayı yoktur.

## Ağ matrisleri tümüyle unimodülerdir

::: theorem thm:tuni-network (Ağ matrisleri) {lean="none: Mathlib has no network matrices"}
Her ağ matrisi tümüyle unimodülerdir.
:::

::: proof
$M$, $n$ köşeli $V$ köşe kümesi üzerinde $T$ ve $A$'nın ağ matrisi olsun. Demek ki $M$'nin $n - 1$ satırı vardır.

*Bütün satırları olan alt matrisler.* $V$ üzerindeki bir $B$ yay kümesi için $N_B$, her köşe için bir satırı ve $B$'nin her yayı için bir sütunu olan matris olsun. Sütunda başlangıçta $-1$, bitişte $1$ vardır; bir ilmek için sütun sıfırdır. Bir $b = (v, w)$ yayı alın. $T$'nin $v$'den $w$'ye giden yolu boyunca ilerleyin ve yolun yaylarının $N_T$'deki sütunlarını toplayın; geri yönde kullandığımız yaylara eksi işareti koyun. $p$'den $q$'ya her adım $q$ satırına $1$, $p$ satırına $-1$ ekler. $w$ satırındaki $1$ ve $v$ satırındaki $-1$ dışında her şey birbirini götürür. Bu, $b$'nin $N_A$'daki sütunudur. Matrislerle bu şunu söyler:
$$ N_T M = N_A . $$ {#eq:tuni-basis}
$B \subseteq A$'nın $n - 1$ yayı olsun, $M_B$, $M$'nin bu sütunları ve bütün satırları olan alt matrisi olsun ve bir $r$ köşesi seçin. @eq:tuni-basis eşitliğinin iki tarafında $r$'nin satırını silin. Üç kare matrisle $N_T' M_B = N_B'$ elde ederiz. Devrikler için @prop:gmx-incidence-minors gereğince $\det N_T' = \pm 1$'dir, $\det N_B'$ ise $\pm 1$ ya da $0$'dır. $B$'de bir ilmek varsa sıfır sütunu nedeniyle bu 0'dır. @thm:det-product gereğince $M_B$'nin determinantı $0$, $1$ ya da $-1$'dir.

*Öbür bütün alt matrisler.* $C$, satırları $I \subseteq T$ ve sütunları $B \subseteq A$ olan kare alt matris olsun. $T \setminus I$'nın her yayını daraltın, yani iki ucunu bir köşe yapın. Bu, $T$'yi yay kümesi $I$ olan bir ağaca dönüştürür. Bir $b \in B$ yayı, yeni köşeler arasında bir yaya dönüşür. Daraltılan yaylar çıkarılınca $T$'deki eski yolu, yeni ağaçta yeni yayın uçları arasında bir yürüyüştür ve her yayı en çok bir kez kullanır. Bir ağaçta böyle bir yürüyüş, yolun kendisidir. Demek ki $C$, yeni ağacın ve $B$'nin yaylarının ağ matrisidir ve bu matrisin bütün satırlarını içerir. Birinci kısım gereğince determinantı $0$, $1$ ya da $-1$'dir.
:::

@eq:tuni-basis eşitliğinin simpleks yöntemi için bir anlamı vardır. Bir kapsayan ağacın $N_T'$ matrisi, bir akış programının bir temel matrisidir ve $M$'nin sütunları tablonun sütunlarıdır. Demek ki akış problemlerinde bütün tabloların yalnızca $0$, $1$, $-1$ elemanları vardır. Bir pivot toplamalar gerektirir, ama hiç bölme gerektirmez.

## Tanıdık durumlar

Ağacı iyi seçersek birçok matris ağ matrisidir.

::: example ex:tuni-star-path (Bir yıldız ve bir yol)
*Yönlü çizgeler.* $D = (V, A)$ bir yönlü çizge olsun. Yeni bir $r$ köşesi ekleyin ve $T$'nin yayları $v \in V$ için $(r, v)$ olsun. $v$'den $w$'ye giden yol, $(r, v)$'den geri yönde ve $(r, w)$'den ileri yönde geçer. Demek ki ağ matrisi, başlangıçta $-1$ ve bitişte $1$ olmak üzere $D$'nin geliş matrisidir.

*Aralık matrisleri.* $T$, satırları $(i - 1, i)$ yayları olan $0, 1, \dots, m$ yolu olsun. $p < q$ olan $(p, q)$ yayının $p + 1, \dots, q$ satırlarında birleri, başka yerlerde sıfırları vardır. Demek ki her sütunundaki birler ardışık satırlarda olan her 0/1 matrisi bir ağ matrisidir. Bir sıfır sütunu bir ilmeğe aittir.

*İki küme zinciri.* $S_1 \subseteq \dots \subseteq S_p$ ve $U_1 \subseteq \dots \subseteq U_q$, sonlu bir $E$ kümesinin alt kümeleri olsun. Bu kümelerin her biri için bir satır ve her $e \in E$ için bir sütun alın; $e$ kümedeyse 1 koyun. Satırları $S_1, \dots, S_p, U_q, \dots, U_1$ olarak sıralayın. Bir $e$ elemanı, bir indisten başlayarak bütün $S_i$'lerde ve bir indisten başlayarak bütün $U_j$'lerdedir. Demek ki birleri ardışık satırlardadır ve yine bir aralık matrisi elde ederiz. Bölüm 8 iki matroidi bir araya getirdiğinde onunla karşılaşacağız.
:::

Birinci durum, Bölüm 4'ün akış programlarını verir: tam sayılı fazlalıklar, kapasiteler ve alt sınırlar için, gerçek sayı olan her maliyetle, tam sayılı bir optimal akış vardır. Yönsüz çizgeler için cevap, uzunluğu tek sayı olan döngülere bağlıdır.

::: proposition prop:tuni-bipartite (İki parçalı çizgeler) {lean="none: Mathlib has no theorem on the incidence matrix of a bipartite graph"}
$G$ ilmeksiz bir çizge olsun. Her köşe için bir satırı, her ayrıt için bir sütunu olan ve ayrıtın iki ucunda birler bulunan matris, ancak ve ancak $G$ iki parçalıysa tümüyle unimodülerdir.
:::

::: proof
$G$, tarafları $X$ ve $Y$ olan iki parçalı bir çizge olsun. $X$'in satırlarını $-1$ ile çarpın. Artık her sütunda bir $-1$ ve bir $1$ vardır, dolayısıyla yayları $X$'ten $Y$'ye giden bir yönlü çizgenin geliş matrisini elde ederiz. Demek ki iddia @thm:tuni-network ve @lem:tuni-operations sonuçlarından çıkar.

$G$ iki parçalı değilse köşeleri $v_1, \dots, v_k$ ve ayrıtları $e_i = v_i v_{i+1}$ ve $e_k = v_k v_1$ olan, uzunluğu tek sayı olan bir döngüsü vardır. Bu satırların ve sütunların alt matrisini düşünün. @thm:det-formula içindeki formülde bir çarpım, yalnızca her ayrıt uçlarından birini seçer ve bütün seçimler farklı olursa 0'dan farklıdır. $e_1$, $v_1$'i seçerse $e_k$, $v_k$'yi seçmek zorundadır ve böyle sürer; her $e_i$, $v_i$'yi seçer. $e_1$, $v_2$'yi seçerse her ayrıt ikinci ucunu seçer. Birinci permütasyon özdeşliktir. İkincisi, işareti $(-1)^{k-1}$ olan $k$ uzunluğunda bir döngüdür. Demek ki determinant $1 + (-1)^{k-1} = 2$'dir, çünkü $k$ tek sayıdır.
:::

Uzunluğu çift sayı olan bir döngü için aynı formül 0 verir. $k = 3$ ve ayrıtların bu sırası için 2 elde ederiz; @ex:tuni-triangle-matrix içindeki sıra başkadır ve işaret değişir.

## Aynı kaynaktan üç min-maks teoremi

Sonlu bir kısmi sıralı $(X, \le)$ kümesinde bir *zincir*, herhangi iki elemanı karşılaştırılabilir olan bir alt kümedir. Bir *antizincir*, farklı herhangi iki elemanı karşılaştırılamayan bir alt kümedir. Bölünebilmeye göre sıralanan $\{1, \dots, 6\}$ kümesinde $\{1, 2, 4\}$ bir zincir, $\{4, 5, 6\}$ bir antizincirdir. Üç zincir her şeyi örter: $\{1, 2, 4\}$, $\{3, 6\}$, $\{5\}$. Daha azı örtemez, çünkü her zincir antizincirin en çok bir elemanını içerir.

::: corollary cor:tuni-minmax (En büyük akış en küçük kesim, Kőnig, Dilworth) {lean="none: the proofs need linear programming duality for these systems"}
1. $D = (V, E)$, $u \ge 0$ kapasiteleri olan bir yönlü çizge ve $s \ne t$ olsun. Bir $s$-$t$ akışının en büyük değeri, bir $s$-$t$ kesiminin en küçük kapasitesidir. $u$ tam değerliyse tam değerli bir en büyük akış vardır.
2. İki parçalı bir çizgede bir eşlemenin en büyük ayrıt sayısı, bir köşe örtüsünün en küçük köşe sayısıdır.
3. Sonlu bir kısmi sıralı kümede bir antizincirin en büyük eleman sayısı, birleşimi kümenin tamamı olan zincirlerin en küçük sayısıdır.
:::

::: proof
Her durumda eşitsizliklerden biri bir sayımdır. Bir akış her kesimden geçmek zorundadır, bir örtü bir eşlemenin her ayrıtı için yeni bir köşe gerektirir ve bir zincir bir antizincirin en çok bir elemanını içerir. Eşitliğin gerçekleştiğini gösteriyoruz.

*Madde 1.* Kapasitesi olmayan bir $a_0 = (t, s)$ yayı ekleyin. $N$, yeni yönlü çizgenin geliş matrisi olmak üzere, değeri $x_{a_0}$ olan bir akış şunun bir çözümüdür:
$$ \max x_{a_0} \quad \text{kısıtlar:} \quad Nx = 0, \quad x \ge 0, \quad x_a \le u_a \ (a \in E) . $$
Sıfır akışı olurludur ve bütün kapasitelerin toplamı bir sınırdır. @cor:tuni-both-integer gereğince $u$ tam değerliyse tam değerli bir optimal akış vardır. Maliyetler tam sayıdır, dolayısıyla her gerçek $u$ için dual programın tam sayılı bir optimal çözümü vardır. Her köşe için serbest bir $\pi_v$ bilinmeyeni ve her $a \in E$ için bir $y_a \ge 0$ bilinmeyeni vardır; koşullar şunlardır:
$$ y_a \ge \pi_v - \pi_w \ \text{ şunlar için: } a = (v, w) \in E, \qquad \pi_s - \pi_t \ge 1, $$
ve program $\sum_a u_a y_a$'yı minimize eder. $U = \{v : \pi_v \ge \pi_s\}$ olsun. O zaman $s \in U$ ve $t \notin U$'dur. $a = (v, w)$, $U$'dan çıkıyorsa $\pi_w < \pi_s \le \pi_v$'dir. Bunlar tam sayılardır, dolayısıyla $y_a \ge 1$'dir. Demek ki $U$ kesiminin kapasitesi en çok $\sum_a u_a y_a$'dır ve bu, bir akışın en büyük değeridir.

*Madde 2.* $B$, @prop:tuni-bipartite içindeki matris olsun. $Bx \le 1$ ve $x \ge 0$ kısıtlı $\max \sum_e x_e$ programının tam sayılı bir $x$ optimal çözümü vardır. Her ayrıtın bir ucu olduğundan elemanları 0 ya da 1'dir, dolayısıyla $x$ bir eşlemenin geliş vektörüdür. Dual program, her $vw$ ayrıtı için $z_v + z_w \ge 1$ ve $z \ge 0$ kısıtlı $\min \sum_v z_v$'dir. Tam sayılı bir optimal çözüm alın. 1'den büyük bir elemanın yerine 1 konabilirdi ve bu daha iyi olurdu. Demek ki bütün elemanlar 0 ya da 1'dir ve $\{v : z_v = 1\}$, eşlemeyle aynı büyüklükte bir köşe örtüsüdür.

*Madde 3.* $X$ bu küme olsun. $s$, $t$ ve her $v \in X$ için iki $v'$, $v''$ köşesi olan bir yönlü çizge kurarız. Yayları, her $v$ için $(s, v')$, $(v', v'')$ ve $(v'', t)$, bütün $v < w$ için $(v'', w')$ yayları ve $(t, s)$ yayıdır. Her $(v', v'')$ yayında $x \ge 1$ olan ve $x_{(t, s)}$'si en küçük olan bir $x \ge 0$ dolaşımı arayın. Her $v$ üzerinden $s, v', v'', t$ yolunda bir birim göndermek olurludur ve 0 bir alt sınırdır. Demek ki değeri $k$ olan tam sayılı bir $x$ optimal çözümü vardır. $(t, s)$ yayı olmadan yönlü çizgede döngü yoktur, çünkü sıralamada döngü yoktur. Demek ki @thm:fcut-decomposition gereğince $x$ akışı, $s$'den $t$'ye giden $k$ yolun toplamıdır. Bir yol üzerindeki $v'$ köşeleri bir zincire aittir. $(v', v'')$ üzerinde $x \ge 1$ olduğundan her $v$ en az bir yol üzerindedir. Demek ki $k$ zincir $X$'i örter.

Dual programın köşelerde serbest $\pi$ bilinmeyenleri ve her $v \in X$ için bir $z_v \ge 0$ bilinmeyeni vardır. $\sum_v z_v$'yi şu kısıtlarla maksimize eder:
$$ \pi_{v'} - \pi_{v''} \ge z_v, \qquad \pi_p \ge \pi_q \ \text{ öbür yaylar için: } (p, q) \ne (t, s), \qquad \pi_s - \pi_t \le 1 . $$
Tam sayılı bir optimal çözüm alın. $s$'den $t$'ye giden her yolda $\pi$ sayıları hiç yükselmez ve toplamda en çok 1 iner. Demek ki $z_v$'lerin bir yolun elemanları üzerindeki toplamı en çok 1'dir. Dolayısıyla $z_v \in \{0, 1\}$'dir. $v < w$ için $v'$, $v''$, $w'$, $w''$'den geçen bir yol vardır, dolayısıyla $z_v$ ve $z_w$'nin ikisi birden 1 değildir. Demek ki $\{v : z_v = 1\}$, $\sum_v z_v = k$ elemanlı bir antizincirdir.
:::

Birinci madde, başka bir yuvarlamayla yine @thm:fcut-lp-duality teoremidir: rastgele yüksekliğin yerini tam sayılı potansiyeller alır. İkincisi @thm:konig teoremidir. Üçüncüsü Dilworth teoremidir [@dilworth1950]. Üç durumda da iki programın tam sayılı çözümleri vardır ve onları kümeler olarak okuyabiliriz.

## Başkaları var mı?

Ne ağ matrisi ne de bir ağ matrisinin devriği olan tümüyle unimodüler matrisler vardır. Bunların ikisi şunlardır:
$$ \begin{pmatrix} 1 & -1 & 0 & 0 & -1 \\ -1 & 1 & -1 & 0 & 0 \\ 0 & -1 & 1 & -1 & 0 \\ 0 & 0 & -1 & 1 & -1 \\ -1 & 0 & 0 & -1 & 1 \end{pmatrix}, \qquad \begin{pmatrix} 1 & 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 0 & 0 \\ 1 & 0 & 1 & 1 & 0 \\ 1 & 0 & 0 & 1 & 1 \\ 1 & 1 & 0 & 0 & 1 \end{pmatrix} . $$ {#eq:tuni-sporadic}
Seymour'un bir teoremi başka hiçbir şeye gerek olmadığını söyler [@seymour1980; @schrijver1986, Bölüm 19]. Her tümüyle unimodüler matris, ağ matrislerinden, onların devriklerinden ve bu iki matristen kurulabilir. Kuruluş adımları @lem:tuni-operations içindeki işlemler, pivotlar ve iki matrisi birbirine yapıştırmanın üç yoludur. Bunu ispatsız veriyoruz. Bu, bir matrisin tümüyle unimodüler olup olmadığına karar veren polinom zamanlı bir algoritma verir [@schrijver1986, Bölüm 20]. Daha hızlı bir algoritma Truemper'e aittir [@truemper1990].

::: check chk:tuni-network
1. @fig:tuni-network içindeki ağaçta $(6, 5)$ yayının sütunu nedir?
2. Hangi yayın sütunu $(-1, 1, 0, 0, 0)$'dır?
3. @prop:tuni-bipartite için verilen ispattaki gibi, beş ayrıtlı bir döngünün matrisinin determinantı nedir?
4. Çizgenin hiç yayı ya da ayrıtı yoksa ya da sıralı küme boşsa @cor:tuni-minmax sonucunun üç maddesi ne söyler?
:::
