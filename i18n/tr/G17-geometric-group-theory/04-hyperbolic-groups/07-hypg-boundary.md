---
title: Sınır
source: content/G17-geometric-group-theory/04-hyperbolic-groups/07-hypg-boundary.md
source_hash: "07590928"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Disk modelinde $0$'dan çıkan her yarıçap, birim çemberin bir noktasında biter ve bu çember $\mathbb{H}^2$'nin bir parçası değildir. Her hiperbolik uzayın böyle bir sınırı vardır. Bu kısımda $X$ has bir $\delta$-hiperbolik uzaydır, örneğin bir hiperbolik grubun Cayley çizgesidir.

$X$ içindeki iki jeodezik ışın $c, c'$ için $d(c(t), c'(t))$, $t \geq 0$, uzaklıkları sınırlıysa bu ışınlara denk denir.

::: definition def:hypg-boundary (Sınır)
$X$ içindeki jeodezik ışınların denklik sınıflarının kümesine **Gromov sınırı** (Gromov boundary) denir ve bu küme $\partial X$ ile gösterilir. Bir $G$ hiperbolik grubu için $\partial G$, grubun Cayley çizgesinin sınırıdır.
:::

::: lemma lem:hypg-rays (Işınlar ve sınıflar)
1. $c, c'$ ışınlar olsun ve bütün $t \geq 0$ için $c(t)$, $c'$'nün görüntüsüne en çok $K$ uzaklıkta olsun. O zaman bütün $t$ için $d(c(t), c'(t)) \leq 2K + d(c(0), c'(0))$ olur, dolayısıyla $c$ ve $c'$ denktir.
2. $c$ bir ışın ve $o \in X$ olsun. $o$'dan çıkan, $c$'ye denk olan ve her noktası $c$'ye en çok $\delta + d(o, c(0)) + 1$ uzaklıkta olan bir ışın vardır.
3. $c$ ve $c'$ denkse ve $c(0) = c'(0)$ ise, bütün $t$ için $d(c(t), c'(t)) \leq 4\delta$ olur.
:::

::: proof
1. $d(c(t), c'(s)) \leq K$ olsun. O zaman $|s - t| \leq K + d(c(0), c'(0))$ ve $d(c(t), c'(t)) \leq K + |s - t|$ olur.

2. $c_n$, $o$'dan $c(n)$'ye bir jeodezik olsun. $o, c(0), c(n)$ üçgeninde $c_n$'nin her noktası $c$'ye en çok $\delta + d(o, c(0))$ uzaklıktadır. @lem:hypg-limit gereğince $c_n$'lerin bir alt dizisi $o$'dan çıkan bir ışına yakınsar. Şimdi madde 1'i kullanın.

3. $o = c(0)$ ile $(c(n) \mid c'(n))_o = n - \frac12 d(c(n), c'(n)) \to \infty$ elde ederiz. @lem:hypg-product içindeki madde 2'yi kullanın.
:::

## Topoloji

Bir $o \in X$ noktasını sabit tutalım. $\mathcal{R}_o$, $o$'dan çıkan bütün ışınların kümesi olsun ve üzerinde $\sum_{n \geq 1} 2^{-n} \min\bigl( 1, \max_{t \leq n} d(c(t), c'(t)) \bigr)$ metriği bulunsun. Bu metrikteki yakınsaklık, kompakt kümeler üzerinde düzgün yakınsaklıktır ve @lem:hypg-limit gereğince bu uzay kompakttır. Son lemmanın ikinci maddesi gereğince, ışınları sınıflarına götüren $\pi \colon \mathcal{R}_o \to \partial X$ dönüşümü örtendir. $\partial X$'e bölüm topolojisini veririz.

::: proposition prop:hypg-boundary-compact (Sınır kompakt ve metriklenebilirdir)
1. Bu topolojiyle $\partial X$ kompakt ve metriklenebilirdir.
2. $c_n$ ve $c$, $o$'dan çıkan ve $\xi_n$ ve $\xi$ sınıflarında bulunan ışınlar olsun. O zaman $\xi_n \to \xi$ olması için ancak ve ancak şu koşul sağlanmalıdır: Öyle bir $K$ sayısı vardır ki her $t \geq 0$ için, yeterince büyük bütün $n$'lerde $d(c_n(t), c(t)) \leq K$ olur.
:::

::: proof
1. Kompakt bir uzayın görüntüsü olarak $\partial X$ kompakttır. @lem:hypg-rays içindeki madde 3 gereğince, $\mathcal{R}_o \times \mathcal{R}_o$ içindeki bütün denk ışın ikililerinin $E$ kümesi, bütün $t$ için $d(c(t), c'(t)) \leq 4\delta$ koşuluyla verilir. Dolayısıyla $E$ kapalı ve kompakttır.

$\pi$ dönüşümü kapalıdır. $F \subseteq \mathcal{R}_o$ kapalıysa $\pi^{-1}(\pi(F))$, kompakt $E \cap (F \times \mathcal{R}_o)$ kümesinin izdüşümüdür, dolayısıyla kapalıdır. Buna göre her açık $U \subseteq \mathcal{R}_o$ için $U^* = \{ \xi : \pi^{-1}(\xi) \subseteq U \}$ kümesi açıktır, çünkü tümleyeni $\pi(\mathcal{R}_o \setminus U)$ kümesidir.

Farklı iki sınıf $\mathcal{R}_o$ içinde ayrık kompakt kümelerdir, dolayısıyla ayrık $U_1$ ve $U_2$ açık komşulukları vardır ve $U_1^*$ ile $U_2^*$, $\partial X$'in bu iki noktasını ayırır. Demek ki $\partial X$ kompakt bir Hausdorff uzayıdır, dolayısıyla regülerdir. $\mathcal{B}$, $\mathcal{R}_o$'nun sayılabilir bir tabanı olsun. $\mathcal{B}$'nin elemanlarının sonlu $U$ birleşimleri için $U^*$ kümeleri, $\partial X$'in sayılabilir bir tabanıdır. Bunu görmek için $W$, $\xi$'nin açık bir komşuluğu olsun. $\mathcal{B}$'nin $\pi^{-1}(W)$ içinde kalan sonlu sayıda elemanı, kompakt $\pi^{-1}(\xi)$ kümesini örter. Bunların $U$ birleşimi için $\xi \in U^* \subseteq W$ olur. @thm:metz-urysohn gereğince $\partial X$ metriklenebilirdir.

2. $\xi_n \to \xi$ olduğunu ve koşulun $K = 4\delta + 1$ için sağlanmadığını varsayalım. O zaman bir $t$ ve $d(c_n(t), c(t)) > 4\delta + 1$ olan bir alt dizi vardır ve bu alt dizinin bir parçası bir $c'$ ışınına yakınsar. $\pi$'nin sürekliliği gereğince $c'$'nün sınıfı $\xi$'dir, ama $d(c'(t), c(t)) \geq 4\delta + 1$ olur. Bu, @lem:hypg-rays ile çelişir. Şimdi koşul sağlansın. $c_n$'nin her alt dizisinin, bir $c'$ ışınına yakınsayan bir parçası vardır. O zaman bütün $t$ için $d(c'(t), c(t)) \leq K$ olur, dolayısıyla $c'$, $\xi$ sınıfındadır ve bu parça boyunca $\xi_n \to \xi$ olur. Demek ki $\xi_n \to \xi$.
:::

::: theorem thm:hypg-boundary-map (Kuazi izometriler ve sınır)
$f \colon X \to Y$, has hiperbolik jeodezik uzayların bir kuazi izometrisi olsun. $X$ içindeki her $c$ ışını için $Y$ içinde $f \circ c$'ye sınırlı uzaklıkta bir ışın vardır ve bu ışının sınıfı yalnızca $c$'nin sınıfına bağlıdır. Bu yolla elde edilen $\partial f \colon \partial X \to \partial Y$ dönüşümü, $X$ ve $Y$ içindeki taban noktalarının her seçimi için bir homeomorfizmadır. Özel olarak $\partial X$'in topolojisi $o$'ya bağlı değildir.
:::

::: proof
$o \in X$ ve $o' \in Y$ taban noktaları olsun. $o$'dan çıkan bir $c$ ışını için $f \circ c$ dönüşümü bir kuazi jeodeziktir. @cor:hypg-rays gereğince ona yakın, $f(o)$'dan çıkan bir ışın vardır ve @lem:hypg-rays gereğince $o'$'den çıkan bir ışın da vardır. Dolayısıyla $c$'ye bağlı olmayan bir $K_1$ sabiti ve $o'$'den çıkan bir $c^f$ ışını vardır, öyle ki $c^f$'nin her noktası $f \circ c$'nin bir noktasına en çok $K_1$ uzaklıktadır ve tersine. $c_1$ ve $c_2$ denkse $f \circ c_1$ ile $f \circ c_2$ arasındaki uzaklık sınırlıdır, dolayısıyla @lem:hypg-rays içindeki madde 1 gereğince $c_1^f$ ve $c_2^f$ denktir. Demek ki $\partial f$ iyi tanımlıdır ve $c^f$'nin seçimine bağlı değildir.

*Süreklilik.* $\xi_n \to \xi$ olsun, $c_n, c$ bunlara karşılık gelen, $o$'dan çıkan ışınlar olsun ve $K$, @prop:hypg-boundary-compact içindeki gibi olsun. $s \geq 0$ olsun. O zaman $c^f(s)$, bir $f(c(t))$ noktasına en çok $K_1$ uzaklıktadır. Yeterince büyük bütün $n$'ler için bu nokta $f(c_n(t))$'ye en çok $LK + C$ uzaklıktadır, $f(c_n(t))$ de bir $c^f_n(s')$ noktasına en çok $K_1$ uzaklıktadır. Dolayısıyla $d(c^f(s), c^f_n(s')) \leq K_2 = 2K_1 + LK + C$ olur. Her iki ışın $o'$'de başlar, bu yüzden $|s - s'| \leq K_2$ ve $d(c^f(s), c_n^f(s)) \leq 2K_2$ olur. Aynı önerme gereğince $\partial f(\xi_n) \to \partial f(\xi)$.

*Ters dönüşüm.* Tanım gereğince $\partial(f' \circ f) = \partial f' \circ \partial f$ olur ve $f \colon X \to X$ özdeşlik dönüşümüne sınırlı uzaklıktaysa $\partial f$ özdeşliktir. Dolayısıyla $f$'nin bir kuazi tersi, $\partial f$'nin sürekli bir tersini verir. İki taban noktasıyla $f = \mathrm{id}_X$ için son iddiayı elde ederiz.
:::

Demek ki $\partial G$ sonlu üreteç kümesine bağlı değildir ve kuazi izometrik hiperbolik grupların sınırları homeomorftur. $G$, soldan çarpma yoluyla $\partial G$ üzerinde homeomorfizmalarla etki eder.

## İki sınır

::: example ex:hypg-boundaries (Çember ve Cantor kümesi)
1. *Hiperbolik düzlem.* Disk modelinde $0$'dan çıkan ışınlar yarıçaplardır. Aralarındaki açı $\gamma \neq 0$ olan iki yarıçap, @eq:qiso-cosine gereğince $\cosh d(c(t), c'(t)) = 1 + \sinh^2 t \, (1 - \cos\gamma)$ eşitliğini sağlar ve bu sınırlı değildir. Dolayısıyla yön, $S^1$ çemberinden $\partial\mathbb{H}^2$'ye birebir örten bir dönüşüm verir. Bu dönüşüm süreklidir, dolayısıyla bir homeomorfizmadır (@thm:tcpt-homeomorphism). @thm:qiso-octagon gereğince, $\partial\pi_1(M_g) \cong S^1$ olur ($g \geq 2$ için).
2. *Serbest gruplar.* $F_n$, rankı $n \geq 2$ olan serbest grup olsun. Ağaçta $1$'den çıkan ışınlar sonsuz indirgenmiş kelimelerdir ve @lem:hypg-rays içindeki madde 3 gereğince, $\delta = 0$ alındığında, farklı olanlar denk değildir. İki kelimenin uzun bir ortak başlangıcı varsa bu kelimeler birbirine yakındır. $n = 2$ için olanaklı dört ilk harfi $00, 01, 10, 11$ ile, olanaklı üç sonraki harfi $0, 10, 11$ ile kodlarız. $\{0, 1\}^{\mathbb{N}}$ içindeki her dizinin kodu tek bir biçimde çözülebilir. Bu, kompakt Hausdorff uzayları arasında sürekli ve birebir örten bir dönüşümdür, dolayısıyla $\partial F_2 \cong \{0, 1\}^{\mathbb{N}}$ olur ve bu da Cantor kümesidir (@thm:tych-cantor-cube, @fig:hypg-boundary). $n > 2$ için doğru sayıda $0, 10, 110, \dots, 1 \cdots 10, 1 \cdots 11$ kodunu kullanın.
:::

::: figure fig:hypg-boundary {fig=g17-hypg-boundary width=1.0}
(a) $F_2$'nin Cayley ağacı. $1$'den çıkan bir ışın sınırın bir noktasında biter. (b) Sınırın $1$, $2$, $3$ ve $4$ harfli kelimelere karşılık gelen parçaları, aralıklar olarak çizilmiştir. Bütün harf sayıları için kalan noktalar bir Cantor kümesi oluşturur.
:::

::: corollary cor:hypg-surface-not-free (Yüzey grupları sanal serbest değildir)
$g \geq 2$ için $\pi_1(M_g)$ grubunun sonlu indeksli serbest bir alt grubu yoktur.
:::

::: proof
$F$ böyle bir alt grup olsun. $F$ sonlu üreteçlidir ve $\pi_1(M_g)$'ye kuazi izometriktir (@prop:qiso-first), dolayısıyla sonlu bir $n$ rankı vardır ve $\partial F$ bir çembere homeomorftur. Ama $\partial F$'nin $n = 0$ için hiç noktası yoktur, $n = 1$ için iki noktası vardır, $n \geq 2$ için ise bir Cantor kümesidir ve bu küme bağlantılı değildir.
:::

::: check chk:hypg-boundary
1. Sınırlı bir uzayın sınırı nedir? $\mathbb{Z} \times \mathbb{Z}/2$'nin sınırı nedir?
2. $\mathbb{R}^2$ içinde $0$'dan çıkan ışınları sınırlı uzaklık farkıyla alın. Bu küme nedir? @prop:qiso-spiral içindeki sarmal bir kuazi jeodeziktir. @cor:hypg-rays içindeki hangi iddia onun için geçerli değildir?
3. $ababab\cdots$ ve $abbbbb\cdots$ sonsuz kelimeleri $t$ anında birbirinden ne kadar uzaktır?
:::
