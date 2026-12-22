---
title: Sınıflar ve periyotlar
source: content/P1-probability/12-markov/03-markov-classes.md
source_hash: "e6bf9fc6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir zincirin bazı durumları birbirine ulaşabilir, bazıları ulaşamaz. 5 birimi olan bir kumarbaz 0'a ulaşabilir, ama 0 birimi olan bir kumarbaz 0'da kalır. Bu kısım durumları sınıflara ayırır ve bir duruma dönüşlerin ritmini ölçer. İki fikir de geçiş çizgesinden gelir.

## Haberleşen sınıflar

::: definition def:markov-accessible (Ulaşılabilir ve haberleşen durumlar)
$P$, $S$ üzerinde bir geçiş matrisi olsun. Bir $n \ge 0$ için $P^n(i, j) > 0$ ise $j$ durumuna $i$ durumundan [ulaşılabilir]{.idx} denir ve $i \to j$ yazılır. $i \to j$ ve $j \to i$ ise $i$ ve $j$ durumları haberleşir ve $i \leftrightarrow j$ yazılır.
:::

::: lean def:markov-accessible
:::

@eq:markov-paths gereğince, $P^n(i, j) > 0$ olması için geçiş çizgesinde $i$'den $j$'ye oklar boyunca uzunluğu $n$ olan bir yürüyüş olması gerekir ve yeter: negatif olmayan terimlerden oluşan bir toplam, bir terim pozitifse pozitiftir. Yani çizgede $i$'den $j$'ye yönlü bir yürüyüş varsa $i \to j$ olur. Uzunluğu 0 olan yürüyüş sayesinde her duruma kendisinden ulaşılabilir, çünkü $P^0(i, i) = 1$'dir.

::: proposition prop:markov-communicate-equivalence (Haberleşme bir denkliktir)
$\leftrightarrow$ bağıntısı $S$ üzerinde bir [[equivalence-relation|denklik bağıntısı]]dır (@def:equivalence-relation).
:::

::: proof
Yansıyandır, çünkü $i \to i$. Simetriktir, çünkü $i \leftrightarrow j$ tanımı $i$ ve $j$ için simetriktir. Geçişkenlik için, $i \to j$ ve $j \to k$ olduğunda $i \to k$ olduğunu göstermek yeter. $P^m(i, j) > 0$ ve $P^n(j, k) > 0$ olacak şekilde $m$ ve $n$ alın. @eq:markov-ck gereğince $P^{m+n}(i, k) = \sum_l P^m(i, l) P^n(l, k) \ge P^m(i, j) P^n(j, k) > 0$ olur, çünkü toplamın bütün terimleri negatif değildir.
:::

::: lean prop:markov-communicate-equivalence
:::

Bu ispattaki eşitsizlik bu bölümde defalarca kullanılır: bütün $i, j, k$ durumları ve bütün $m, n \ge 0$ için
$$ P^{m+n}(i, k) \ge P^m(i, j) \, P^n(j, k) . $$ {#eq:markov-ck-lower}
Sözle: $i$'den $k$'ye $m + n$ adımda gitmenin bir yolu, $m$ anında $j$'den geçmektir.

::: definition def:communicating-class (Haberleşen sınıf)
$\leftrightarrow$ bağıntısının denklik sınıfları (@def:equivalence-class), zincirin **haberleşen sınıf**larıdır (communicating class). Bir $C$ durum kümesi, bir haberleşen sınıfsa ve her $i \in C$ ile $j \notin C$ için $P(i, j) = 0$ ise **kapalı sınıf**tır (closed class). $P(i, i) = 1$ olan bir $i$ durumu **yutucu durum**dur (absorbing state).
:::

::: lean def:communicating-class
:::

Kapalı bir sınıfa giren zincir ondan hiç çıkmaz. Yutucu bir $i$ durumu tek başına $\{i\}$ kapalı sınıfını oluşturur. Kumarbazın iflasında 0 ve $N$ durumları yutucudur. $1, \dots, N - 1$ durumları tek bir sınıf oluşturur ve bu sınıf kapalı değildir: 1'den zincir $q$ olasılıkla 0'a gider.

::: definition def:irreducible-chain (İndirgenemez zincir)
Bütün durumları haberleşiyorsa, yani $S$ tek bir haberleşen sınıfsa zincir **indirgenemez**dir (irreducible).
:::

::: lean def:irreducible-chain
:::

Hava durumu zinciri indirgenemezdir, çünkü matrisinin her elemanı pozitiftir. $\mathbb{Z}$ üzerindeki basit rastgele yürüyüş indirgenemezdir: $i$'den $j > i$'ye sağa doğru $j - i$ adımda gider. Ehrenfest zinciri de aynı nedenle indirgenemezdir. Bir çizge üzerindeki rastgele yürüyüş, ancak ve ancak çizge [[connected-graph|bağlantılı]] (@def:connected) ise indirgenemezdir, çünkü okları çizgenin ayrıtlarıdır, iki yönde de.

::: example ex:markov-classes (Üç sınıflı bir zincir)
$1, 2, 3, 4, 5$ durumlarında zincir 1'den 2'ye ya da 3'e $\frac12$'şer olasılıkla, 2'den 1'e, 2'ye ya da 5'e $\frac13$'er olasılıkla gitsin. 3'ten 4'e gitsin, 4'ten 3'e ya da 4'e $\frac12$'şer olasılıkla gitsin ve 5 yutucu olsun. @fig:classes içindeki resim çizgeyi gösteriyor. $1 \to 2 \to 1$ yürüyüşü $1 \leftrightarrow 2$ olduğunu, $3 \to 4 \to 3$ yürüyüşü $3 \leftrightarrow 4$ olduğunu gösterir. $\{3, 4\}$ kümesinden ya da $\{5\}$ kümesinden dışarı hiçbir ok çıkmaz, bu yüzden bu durumların hiçbiri 1'e ya da 2'ye ulaşmaz. Sınıflar $\{1, 2\}$, $\{3, 4\}$ ve $\{5\}$'tir. Son ikisi kapalıdır, ilki değildir: 1'den zincir 3'e, 2'den 5'e gider. 1 ya da 2'den başlayan bir zincir bir noktada $\{1, 2\}$'den çıkar ve bir daha dönmez. @sec:markov-hitting kısmı, zincirin $\{5\}$'te bitme olasılığını 1'den başlarken $\frac13$, 2'den başlarken $\frac23$ olarak hesaplar.
:::

::: figure fig:classes {fig=p1-classes width=0.85}
@ex:markov-classes örneğindeki zincir. Kutular onun üç haberleşen sınıfıdır. Kapalı sınıflar $\{3, 4\}$ ve $\{5\}$ gölgelidir: zincir bunlardan birine girince orada kalır. $\{1, 2\}$ sınıfı kapalı değildir ve zincir ondan bir kez çıkınca geri dönmez.
:::

Sınıflar ve aralarındaki oklar, yönlü döngüsü olmayan yönlü bir çizge oluşturur. $C$ sınıfından $D$ sınıfına bir ok gittiğini ve $D$'den $C$'ye bir yürüyüşün geri döndüğünü varsayalım. O zaman $C$'nin ve $D$'nin durumları birbiriyle haberleşirdi ve $C$ ile $D$ tek bir sınıf olurdu. Bu yüzden sonlu bir zincirin her zaman kapalı bir sınıfı vardır. Bir sınıfta başlayın ve oklarla sınıflardan dışarı çıkın; hiçbir sınıf tekrarlanmaz, bu yüzden sonlu sayıda hamleden sonra yürüyüş dışarı oku olmayan bir sınıfta durur.

## Bir durumun periyodu

Ehrenfest zinciri her adımda bir top taşır. Bu yüzden sol torbadaki top sayısının tek ya da çift olması her adımda değişir ve zincir başlangıcına ancak çift sayıda adımdan sonra dönebilir. Bu ritim periyottur.

::: definition def:period (Periyot)
$i$, bir $n \ge 1$ için $P^n(i, i) > 0$ olan bir durum olsun ve $R(i) = \{n \ge 1 : P^n(i, i) > 0\}$ olası dönüş zamanlarının kümesi olsun. $i$ durumunun **periyodu** (period) $d(i)$, $R(i)$'nin en büyük ortak bölenidir: $R(i)$'nin her elemanını bölen en büyük pozitif tam sayı. $d(i) = 1$ ise $i$ durumu aperiyodiktir. Bütün durumları aperiyodikse bir zincir **aperiyodik**tir (aperiodic).
:::

::: lean def:period
:::

Pozitif tam sayılardan oluşan sonsuz bir kümenin en büyük ortak böleni vardır ve bu, kümenin sonlu sayıda elemanının en büyük ortak bölenidir. Kümenin $a_1 < a_2 < \cdots$ elemanlarını sıralayın ve $g_k$, $a_1, \dots, a_k$ sayılarının en büyük ortak böleni olsun (@def:gcd, ikişer ikişer alınır). O zaman $g_{k+1}$, $g_k$'yi böler, yani $g_1 \ge g_2 \ge \cdots \ge 1$ olur. Artmayan bir pozitif tam sayı dizisi bir $k$'dan sonra sabittir. Son değeri her $a_k$'yi böler ve bu özelliği taşıyan en büyük sayıdır.

$R(i)$ kümesi toplamaya göre kapalıdır: $m, n \in R(i)$ ise @eq:markov-ck-lower gereğince $P^{m+n}(i, i) \ge P^m(i, i) P^n(i, i) > 0$ olur. $P(i, i) > 0$ ise $1 \in R(i)$ ve $d(i) = 1$ olur.

::: proposition prop:markov-period-class (Periyot bir sınıf özelliğidir)
Haberleşen iki durumun periyodu aynıdır. Özel olarak, indirgenemez bir zincirin bütün durumlarının tek bir periyodu vardır.
:::

::: proof
$i \ne j$ ve $i \leftrightarrow j$ olsun. $P^a(i, j) > 0$ ve $P^b(j, i) > 0$ olacak şekilde $a$ ve $b$ alın. @eq:markov-ck-lower gereğince $P^{a+b}(i, i) \ge P^a(i, j) P^b(j, i) > 0$ olur, yani $a + b \in R(i)$. $n \in R(j)$ için, $i$'den $j$'ye, sonra $j$'den $n$ adımda yine $j$'ye, sonra $j$'den $i$'ye giden yürüyüş $P^{a+n+b}(i, i) \ge P^a(i, j) P^n(j, j) P^b(j, i) > 0$ verir. Böylece $d(i)$ hem $a + b$'yi hem $a + n + b$'yi böler ve onların farkı olan $n$'yi böler. Yani $d(i)$, $R(j)$'nin bir ortak bölenidir ve $d(i) \le d(j)$ olur. Aynı akıl yürütme $i$ ve $j$ değiştirilerek $d(j) \le d(i)$ verir.
:::

::: lean prop:markov-period-class
:::

::: example ex:markov-ehrenfest-period (Ehrenfest zincirinin periyodu 2'dir)
$M = 3$ top alın. Zincir $k$'dan $k \pm 1$'e gider, bu yüzden her adım $k$'nın tek ya da çift oluşunu değiştirir ve $R(0)$ yalnızca çift sayılar içerir. $0 \to 1 \to 0$ yürüyüşünün olasılığı $1 \cdot \frac13$'tür, yani $2 \in R(0)$ ve $d(0) = 2$ olur. @prop:markov-period-class gereğince dört durumun hepsinin periyodu 2'dir. @fig:periodic-chain içindeki resim, $P^n(0, 0)$ dönüş olasılıklarını gösteriyor. Bunlar her tek $n$ sayısı için 0'dır ve çift $n$ sayıları boyunca $\frac14$'e yaklaşır; yani tek bir limitleri yoktur.
:::

::: figure fig:periodic-chain {fig=p1-periodic-chain width=1}
(a) 3 toplu Ehrenfest zinciri; durum, sol torbadaki top sayısıdır. Çift durumlar gölgelidir. Her adım çift numaralı bir durumdan tek numaralı bir duruma ya da tersine gider. (b) $n = 0, 1, \dots, 20$ için $P^n(0, 0)$ dönüş olasılığı. Tek $n$ için 0'dır, $n = 2$ için $\frac13$'tür ve çift $n$ boyunca $\frac14$ düzeyindeki kesikli çizgiye yaklaşır. Yani $P^n(0, 0)$'ın limiti yoktur.
:::

Aynı tek-çift akıl yürütmesi, periyodu 2 olan $\mathbb{Z}$ üzerindeki basit rastgele yürüyüş için de işler. Bağlantılı bir çizge üzerindeki rastgele yürüyüşün periyodu 1 ya da 2'dir ve hangisi olduğuna çizge karar verir.

::: example ex:markov-graph-period (Bir çizge üzerindeki yürüyüşün periyodu)
$G$, en az bir ayrıtı olan bağlantılı bir çizge ve $u$ bir köşe olsun. Bir ayrıt boyunca $u \to v \to u$ yürüyüşü $2 \in R(u)$ olduğunu gösterir, yani $d(u)$ 1 ya da 2'dir. $G$ [[bipartite-graph|iki parçalı]] (@def:bipartite-graph) ise her adım bir taraftan öbürüne gider, bu yüzden her kapalı yürüyüşün uzunluğu çifttir ve $d(u) = 2$ olur. $G$ iki parçalı değilse, @thm:bipartite-odd-cycle gereğince $G$'nin uzunluğu $\ell$ tek sayısı olan bir döngüsü vardır. $r$, $u$'dan döngüye olan uzaklık olsun. $r$ adımda döngüye gidin, $\ell$ adımda döngüyü dolaşın ve $r$ adımda geri dönün: bu, uzunluğu $2r + \ell$ tek sayısı olan bir kapalı yürüyüştür. Böylece $R(u)$ 2'yi ve tek sayı olan bir elemanı içerir ve $d(u) = 1$ olur.
:::

Periyodik bir zincir aperiyodik yapılabilir. $P$'nin tembel zincirinin geçiş matrisi $\frac12 (P + I)$'dir: her adımda $\frac12$ olasılıkla olduğu yerde kalır, aksi hâlde $P$'nin bir adımını yapar. Burada $I(i, j)$, $i = j$ için 1, aksi hâlde 0'dır. Tembel zincirin her durumunda $P(i, i) \ge \frac12 > 0$ olur, bu yüzden tembel zincir aperiyodiktir ve $P$ ile aynı sınıflara sahiptir. Kısım 7 tembel Ehrenfest zincirini kullanır.

## Aperiyodik zincirlerin kuvvetleri pozitiftir

Aperiyodik bir durum için yeterince büyük her zaman bir olası dönüş zamanıdır. İspat, F1'deki Bézout özdeşliğini (@thm:bezout) kullanır.

::: lemma lem:markov-aperiodic-power (Büyük dönüş zamanları)
$A$, toplamaya göre kapalı olan ve en büyük ortak böleni 1 olan pozitif tam sayılardan oluşan bir küme olsun. O zaman her $n \ge N$ için $n \in A$ olacak şekilde bir $N$ vardır.
:::

::: proof
İspatı @exr:markov-large-returns alıştırmasına bırakıyoruz.
:::

::: lean lem:markov-aperiodic-power
:::

::: proposition prop:markov-positive-power (Pozitif kuvvetler)
$P$, sonlu bir $S$ kümesi üzerinde indirgenemez ve aperiyodik bir zincirin geçiş matrisi olsun. O zaman bütün $i, j$ durumları ve bütün $n \ge n_0$ için $P^n(i, j) > 0$ olacak şekilde bir $n_0$ vardır.
:::

::: proof
Her $i$ durumu için $R(i)$ kümesi toplamaya göre kapalıdır ve en büyük ortak böleni 1'dir, bu yüzden @lem:markov-aperiodic-power gereğince her $n \ge N_i$ sayısını içerir. Her $i, j$ çifti için, indirgenemezlik gereğince $P^{m_{ij}}(i, j) > 0$ olacak şekilde $m_{ij}$ seçin. $n \ge N_i + m_{ij}$ için @eq:markov-ck-lower şunu verir:
$$ P^n(i, j) \ge P^{n - m_{ij}}(i, i) \, P^{m_{ij}}(i, j) > 0 . $$
$n_0$'ı, sonlu sayıdaki $N_i + m_{ij}$ sayılarının en büyüğü olarak alın.
:::

::: lean prop:markov-positive-power
:::

Önerme periyodik zincirlerde geçerli değildir: Ehrenfest zincirinde her tek $n$ sayısı için $P^n(0, 0) = 0$ olur. Bazı $P^n(i, j)$ değerlerinin her $n$ için 0 olduğu indirgenebilir zincirlerde de geçerli değildir. Kısım 7 bunu, bir zincirin iki kopyasını buluşturmak için kullanır.

::: pitfall pit:markov-period-one-step
Periyot, en kısa dönüşün uzunluğu değildir. Olası dönüş zamanları 4, 6, 8, 10 ve böyle devam eden bir durumun periyodu 2'dir, 4 değil. Ayrıca bir durumun periyodu $P(i, i) = 0$ iken 1 olabilir: @ex:markov-three örneğindeki zincirde 1 durumu için $P(1, 1) = 0$'dır, ama $1 \to 2 \to 1$ ile 2 adımda, $1 \to 2 \to 3 \to 1$ ile 3 adımda döner, yani $d(1) = 1$.
:::

::: check chk:markov-classes
1. $N = 4$ olan kumarbazın iflasının haberleşen sınıflarını bulun ve hangilerinin kapalı olduğunu söyleyin.
2. @ex:markov-three örneğindeki zincirin her durumunun periyodunu bulun. Zincir indirgenemez mi?
3. 5 köşeli döngü çizgesi üzerinde bir rastgele yürüyüş var. Periyodu kaçtır? 6 köşeli döngü çizgesi için periyot kaçtır?
:::
