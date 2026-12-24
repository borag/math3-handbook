---
title: Çözümler
source: content/P8-high-dimensional-probability/09-vc-dimension/solutions.md
source_hash: "39fcdad4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:vcu-opening
1. Sınır $2M e^{-2Nt^2}$'dir. $N = 1000$ ve $t = 0.05$ için bu $2M e^{-5} = 0.01348 M$ olur ve $M \le 74$ için $1$'in altındadır.
2. Her $A$ için, üzerinde $P_N(A) \to P(A)$ olan $1$ olasılıklı bir olay vardır. Sayılamaz çoklukta $A$ için bu olayların ortak kısmı boş olabilir. Sayılabilir çoklukta küme için de yakınsamanın düzgün olması gerekmez.
3. Hatalar $\emptyset$ ve $S$ için $0$, $\{0\}$ ve $\{1\}$ için $\lvert \frac kN - \frac12 \rvert$ olur. Demek ki supremum $\lvert \frac kN - \frac12 \rvert$'dir.
:::

::: answer chk:vcu-symmetrization
1. Supremum $\frac12 \lvert \varepsilon_1 + \varepsilon_2 \rvert$'dir. Değeri, her biri $\frac12$ olasılıkla olmak üzere, $1$ ya da $0$'dır, bu yüzden $R_2(\mathcal{F}) = \frac12$.
2. $\mathcal{F} \cup \{0\}$ üzerindeki supremum, $0$ ile $\sup_f \frac1N \sum_i \varepsilon_i f(X_i)$ sayılarının büyük olanıdır ve her ikisi de en çok $\sup_f \lvert \frac1N \sum_i \varepsilon_i f(X_i) \rvert$'dir.
3. $1$ olasılıkla noktalar birbirinden farklıdır. En iyi küme tam da $\varepsilon_i = 1$ olan noktaları içerir ve supremum bunların payıdır. Beklenen değeri $\frac12$'dir.
:::

::: answer chk:vcu-dimension
1. Yarı doğrular için $\Pi(N) = N + 1$. Aralıklar için boş olmayan bir alt küme, ilk ve son noktasıyla verilir, bu yüzden $\Pi(N) = \frac{N(N+1)}{2} + 1$. Tekrarlanan noktalar daha fazlasını vermez.
2. $\mathcal{A}$'nın parçaladığı bir kümeyi $\mathcal{B}$ de parçalar. Demek ki $\mathcal{A}$'nın boyutu en çok $\mathcal{B}$'ninki kadardır.
3. $\lvert x - c \rvert^2 < r^2$, $-\lvert x \rvert^2 + 2 \langle c, x \rangle + r^2 - \lvert c \rvert^2 > 0$ demektir. Bu fonksiyonlar $1$, $x_1$, $x_2$ ve $\lvert x \rvert^2$ fonksiyonlarının germesindedir, bu yüzden boyut en çok $4$'tür. Gerçek değer $3$'tür (@exr:vcu-discs).
:::

::: answer chk:vcu-sauer
1. $d = 3$ için sınır $176 < 200$, $d = 4$ için ise $386$'dır. Demek ki $d \ge 4$.
2. Bunlar $\emptyset$ ve $\{1\}, \ldots, \{7\}$ kümeleridir. Sınıf $\emptyset$ kümesini ve bir noktalı her kümeyi parçalar, ama hiçbir ikiliyi parçalamaz. Bunlar $8$ kümedir, bu yüzden @lem:vcu-pajor eşitlikle sağlanır.
3. $\Pi(6) = 63$ mümkündür, çünkü $\sum_{k \le 5} \binom 6k = 63$ olur ve en çok $5$ noktalı bütün kümelerin sınıfı bu değeri alır. $N = 7$ için sınır $128 - 7 - 1 = 120$'dir, bu yüzden $127$ mümkün değildir.
:::

::: answer chk:vcu-uniform
1. $\mathcal{A}$ üzerindeki supremumun, vektörlerden oluşan sonlu bir $T$ kümesi üzerindeki bir maksimuma dönüştüğü adım için. Sınıfın kendisi sonsuz olabilir.
2. $\log 2 + 10 \log(e \cdot 10^5) = 125.8$, bu yüzden sınır $2 \sqrt{2 \cdot 125.8/10^6} = 0.032$'dir.
3. Hiçbiri. Boyut sonsuzdur, bu yüzden bütün dağılımlar için geçerli bir hız yoktur. Ama teorem bir dağılım hakkında hiçbir şey söylemez.
:::

::: answer chk:vcu-covering
1. Dağılım fonksiyonunun değerleri en az $\frac14$ kadar farklı olmalıdır, bu yüzden $0, \frac14, \ldots, 1$ olabilirler. Sayı $5$'tir.
2. Farklı iki kümenin uzaklığı en az $1/\sqrt n$'dir, bu yüzden sayı $2^n$'dir. Sınır en az $(2 \sqrt n)^{7n}$'dir.
3. İkililer üzerindeki birleşim sınırında. Sonsuz bir paketleme, $k$'si sınırın üstünde olan sonlu paketlemeler içerirdi.
:::

::: answer chk:vcu-functions
1. Sol taraf $\mathbb{E} \sup_t \varepsilon_1 \lvert t \rvert = \mathbb{E} \, \varepsilon_1 = 0$'dır. Sağ taraf $\mathbb{E} \sup_t \varepsilon_1 t = 1$'dir.
2. Supremum bir toplamdır: hemen hemen kesin olarak $\lvert X_1 \rvert \le R$ ise $R_N(\mathcal{F}) \le \frac{BR}{\sqrt N} + b_0 \, \mathbb{E} \big\lvert \frac1N \sum_i \varepsilon_i \big\rvert \le \frac{BR + b_0}{\sqrt N}$.
3. $Y_i \langle w, X_i \rangle < \gamma$ olan noktaların sayısı yalnızca küçülebilir, ama sağ taraf $\infty$'a gider. Sınır $\gamma \le 2/\sqrt N$ için hiçbir şey söylemez.
:::

::: answer chk:vcu-learning
1. Değer vektörlerinin kümesinin en çok $M$ üyesi vardır ve bunların uzunluğu en çok $\sqrt N$'dir. @eq:vcu-one-sided içindeki gibi $R_N(\mathcal{F}) \le \sqrt{2 \log M/N}$, bu yüzden sınır $2 \sqrt{2 \log M / N}$'dir.
2. $\{X_1, \ldots, X_N\}$ kümesi örneklem üzerinde hiç hata yapmaz. Yeni bir nokta için $1$ olasılıkla $0$ der, bu yüzden hata olasılığı $1$'dir.
3. $\varepsilon, 2\varepsilon, \ldots, \lfloor 1/\varepsilon \rfloor \varepsilon$ noktalarını alın. $b - a \ge \varepsilon$ olan bir $[a, b]$ aralığı, $j \ge 1$ olmak üzere en küçük $j \varepsilon \ge a$ katını içerir. $a > 0$ için bu kat $a + \varepsilon \le b$'den küçüktür, $a = 0$ için ise $\varepsilon \le b$'dir.
:::

::: answer chk:vcu-computing
1. $k = 0, 1, 2, 3$ için $\Pi(k) = 2^k$, $d = 3$ ve $s = 8$.
2. $\frac{i+1}{3} - x$ sayıları $0.133$, $0.167$ ve $0.1$, $x - \frac i3$ sayıları ise $0.2$, $0.167$ ve $0.233$'tür. Sonuç $0.233$'tür.
3. $3 \sqrt{2 \log 40/10\,000} = 0.081$.
:::

## Alıştırmalar

::: solution exr:vcu-unit-intervals
Boyut $2$'dir. $\{0, \frac12\}$ için $a = 5, -1, \frac14, 0$ sayıları sırasıyla $\emptyset$, $\{0\}$, $\{\frac12\}$ kümelerini ve her iki noktayı kesip ayırır. $x < y < z$ için $x$ ile $z$'yi içeren bir aralık $y$'yi de içerir, bu yüzden üç nokta hiçbir zaman parçalanmaz.
:::

::: solution exr:vcu-seven
Parçalanan $d$ noktalı bir küme $2^d$ farklı küme gerektirir ve $2^3 > 7$. $j = 0, \ldots, 6$ için yedi $\{1, \ldots, j\}$ kümesi $\{1\}$ kümesini parçalar. Hiçbir $x < y$ ikilisini parçalamazlar, çünkü hiçbir üye $y$'yi içerip $x$'i dışarıda bırakmaz. Demek ki boyut $1$'dir.
:::

::: solution exr:vcu-three-points
$\{1, 3\}$ dışındaki bütün alt kümeler, yani $7$ alt küme. Bu sınıf $\emptyset$ kümesini, bir noktalı üç kümeyi ve üç ikiliyi parçalar, $\{1, 3\}$ ikilisini de: $\emptyset$, $\{1\}$, $\{3\}$ ve $\{1, 3\}$ izleri $\emptyset$, $\{1\}$, $\{3\}$ ve $\{1, 2, 3\}$ kümelerinden gelir. $\{1, 2, 3\}$ kümesini parçalamaz. Demek ki $7$ kümeyi parçalar ve lemma eşitlikle sağlanır.
:::

::: solution exr:vcu-one-function
1. $\mathbb{E} \, \frac1N \sum_i \varepsilon_i f(X_i) = 0$, çünkü işaretler örneklemden bağımsızdır ve beklenen değerleri $0$'dır.
2. Supremum, $0$ ile $\frac12(\varepsilon_1 + \varepsilon_2)$ sayılarının büyük olanıdır. $\frac14$ olasılıkla $1$, aksi hâlde $0$ olur. Demek ki $R_2 = \frac14$.
:::

::: solution exr:vcu-pajor
$\mathcal{A} = \emptyset$ için ispatlanacak bir şey yoktur. $F = \emptyset$ ve $\mathcal{A} = \{\emptyset\}$ ise $\mathcal{A}$ bir kümeyi, $\emptyset$ kümesini parçalar. Şimdi $F$'nin en az bir $x$ noktası olsun ve lemma $F' = F \setminus \{x\}$ için geçerli olsun. $\mathcal{A}_0$, $x$'i içermeyen üyelerden, $\mathcal{A}_1$ ise $x$'i içeren $A$ üyeleri için $A \setminus \{x\}$ kümelerinden oluşsun. Her ikisi de $F'$'nün alt kümelerinden oluşan sınıflardır ve $\lvert \mathcal{A} \rvert = \lvert \mathcal{A}_0 \rvert + \lvert \mathcal{A}_1 \rvert$. $\mathcal{S}_0$ ve $\mathcal{S}_1$, $F'$'nün bunların parçaladığı alt kümelerinin sınıfları olsun. Varsayım gereğince $\lvert \mathcal{A} \rvert \le \lvert \mathcal{S}_0 \rvert + \lvert \mathcal{S}_1 \rvert = \lvert \mathcal{S}_0 \cup \mathcal{S}_1 \rvert + \lvert \mathcal{S}_0 \cap \mathcal{S}_1 \rvert$.

Her $B \in \mathcal{S}_0 \cup \mathcal{S}_1$ kümesini $\mathcal{A}$ parçalar, çünkü $x \notin B$. $B \in \mathcal{S}_0 \cap \mathcal{S}_1$ için $B \cup \{x\}$ kümesi de parçalanır: $x$'i içermeyen bir alt küme $\mathcal{A}_0$'dan, $x$'i içeren bir alt küme $\mathcal{A}_1$'den gelir. Birinci türdeki kümeler $x$'i içermez, ikinci türdekiler içerir. Demek ki $\mathcal{A}$ en az $\lvert \mathcal{A} \rvert$ kümeyi parçalar.
:::

::: solution exr:vcu-powers
1. $\binom Nd = \prod_{j=0}^{d-1} \frac{N - j}{d - j}$ ve $0 \le j < d$ için $\frac{N-j}{d-j} \ge \frac Nd$, çünkü $d(N - j) - N(d - j) = j(N - d) \ge 0$. Üst sınır @eq:vcu-binomial ile verilir.
2. Elemanları $\{0, 1, \ldots, N\}$ kümesinde olan bir $(a_1, \ldots, a_d)$ listesine, $0$ dışındaki elemanlarının kümesini karşılık getirin. $\{1, \ldots, N\}$ kümesinin en çok $d$ noktalı her alt kümesi bir listenin kümesidir. $(N + 1)^d$ liste vardır. $d = 0$ için her iki taraf $1$'dir.
:::

::: solution exr:vcu-discs
*Alt sınır.* Üç kenarının uzunluğu $1$ olan bir üçgenin köşelerini alın. Bir köşenin çevresindeki küçük bir disk yalnız bu köşeyi, uzaktaki küçük bir disk hiçbirini, büyük bir disk ise hepsini içerir. Bir kenarın ortası çevresindeki $0.6$ yarıçaplı disk, kenarın her iki ucunu içerir. Üçüncü köşenin oraya uzaklığı $\frac{\sqrt3}{2} > 0.6$'dır.

*Üst sınır.* $x_1, \ldots, x_4$ dört farklı nokta olsun. $\sum_i v_i = 0$ ve $\sum_i v_i x_i = 0$ koşulları $v \in \mathbb{R}^4$ için üç doğrusal denklemdir, bu yüzden bir $v \ne 0$ çözümü vardır. Bir işaret değişikliğinden sonra $\sum_i v_i \lvert x_i \rvert^2 \ge 0$ olur. Bir diskin $v_i > 0$ olan noktaları kesip ayırdığını varsayalım ve $f(x) = r^2 - \lvert x - c \rvert^2$ koyalım. O zaman $f(x_i) > 0$ ancak ve ancak $v_i > 0$ ise geçerlidir. Demek ki $\sum_i v_i f(x_i)$ toplamının bütün terimleri en az $0$'dır ve biri pozitiftir, çünkü $\sum_i v_i = 0$ ve $v \ne 0$. Ama $\sum_i v_i f(x_i) = -\sum_i v_i \lvert x_i \rvert^2 \le 0$. Demek ki hiçbir dört nokta parçalanmaz.
:::

::: solution exr:vcu-complement
1. $B = A \cap F$ ise $F \setminus B = A^c \cap F$. $B$, $F$'nin bütün alt kümelerini dolaşırken $F \setminus B$ de dolaşır. Büyüme fonksiyonu için: $\mathbf{1}_{A^c}(x_i) = 1 - \mathbf{1}_A(x_i)$, bu yüzden iki vektör sayısı noktaların her seçimi için eşittir.
2. $2$'dir. $x < y$ için yarı doğrular $\emptyset$, $\{x\}$ ve $\{x, y\}$ kümelerini, $(x, \infty)$ ise $\{y\}$ kümesini kesip ayırır. Üç $x < y < z$ noktası için hiçbir üye $\{x, z\}$ kümesini kesip ayırmaz.
:::

::: solution exr:vcu-tail
$Z$'yi $x_1, \ldots, x_N$ noktalarının bir $h$ fonksiyonu olarak yazın. Supremum kuralı gereğince $h$, sayılabilir bir sınıf üzerindeki supremumdur, bu yüzden ölçülebilirdir. Yalnızca $x_k$ değişirse her $f \in \mathcal{F}$ için $P_N f$, $\frac1N \lvert f(x_k) - f(x_k') \rvert \le \frac1N$ kadar değişir ve $Pf$ değişmez. Demek ki $P_N f - Pf$ ve mutlak değeri en çok $\frac1N$ kadar değişir, supremum da öyle. @prop:mart-azuma içindeki madde 2, $c_k = \frac1N$ ile $\sum_k c_k^2 = \frac1N$ toplamını alır ve her iki sınırı $e^{-Nt^2/2}$ ile verir.
:::

::: solution exr:vcu-k-intervals
$2k$'dir. Artan sırada $2k$ nokta ve bir $B$ alt kümesi alın. $B$'deki komşulardan oluşan iki blok arasında $B$'de olmayan bir nokta vardır. Demek ki $m$ blok en az $2m - 1$ nokta gerektirir ve $m \le k$. Her blok için bir aralık $B$'yi kesip ayırır. $2k + 1$ tane $x_1 < \cdots < x_{2k+1}$ noktası için $B = \{x_1, x_3, \ldots, x_{2k+1}\}$ alın. $B$'nin iki noktasını içeren bir aralık, $B$'de olmayan bir nokta içerir. Demek ki $k + 1$ aralık gerekirdi.
:::

::: solution exr:vcu-linear
*Üst sınır.* $x_1, \ldots, x_{k+1}$, $S$'nin farklı noktaları olsun. $f \mapsto (f(x_1), \ldots, f(x_{k+1}))$ dönüşümü doğrusaldır, bu yüzden görüntüsünün boyutu en çok $k$'dir. Öyle bir $v \ne 0$ vektörü vardır ki bütün $f \in L$ için $\sum_i v_i f(x_i) = 0$ olur. Bir işaret değişikliğinden sonra bir $v_i$ pozitif olur. $\{f > 0\}$ kümesinin $v_i > 0$ olan noktaları kesip ayırdığını varsayalım. O zaman bu $i$'ler için $v_i f(x_i) > 0$. Diğerleri için $v_i \le 0$ ve $f(x_i) \le 0$, bu yüzden $v_i f(x_i) \ge 0$. Toplam pozitif olurdu. Demek ki hiçbir $k + 1$ nokta parçalanmaz.

*Alt sınır.* $k = 0$ için sınıfın tek bir üyesi, $\emptyset$, vardır ve boyutu $0$'dır. $k \ge 1$ olsun. $L^*$ dual uzayında $x \in S$ için $\delta_x(f) = f(x)$ değerlendirmelerine bakın. Bütün $x$'ler için $\delta_x(f) = 0$ ise $f = 0$. Demek ki $\delta_x$'ler $L^*$'ı gerer ve değerlendirmeleri $L^*$'ın bir tabanı olan $x_1, \ldots, x_k$ noktaları vardır. O zaman $f \mapsto (f(x_1), \ldots, f(x_k))$, $L$'den $\mathbb{R}^k$'ye birebir örten bir dönüşümdür. Bir $B$ alt kümesi için, $B$'nin noktalarında $1$, diğerlerinde $-1$ değerini alan bir $f$ seçin.
:::

::: solution exr:vcu-radon
1. $\sum_i v_i = 0$ ve $\sum_i v_i x_i = 0$ koşulları $v \in \mathbb{R}^{n+2}$ için $n + 1$ doğrusal denklemdir. Bir $v \ne 0$ çözümü alın ve $I = \{i : v_i > 0\}$ ile $J = \{i : v_i \le 0\}$ olsun. Her ikisi de boş değildir ve $\sigma = \sum_{i \in I} v_i = \sum_{i \in J} (-v_i) > 0$. $y$ dediğimiz $\sum_{i \in I} \frac{v_i}{\sigma} x_i = \sum_{i \in J} \frac{-v_i}{\sigma} x_i$ noktası her iki dışbükey örtüdedir.
2. Bir $H$ yarı uzayı $i \in I$ olan $x_i$ noktalarını kesip ayırsın. O zaman $H$ dışbükeydir ve $y$'yi içerir. $H$'nin tümleyeni de dışbükeydir ve $i \in J$ olan $x_i$'leri içerir. Demek ki $y$'yi içerir, bu bir çelişkidir.
3. Bir $B$ alt kümesi için, $e_i \in B$ ise $a_i = -1$, aksi hâlde $a_i = 1$ olsun. $0 \in B$ ise $b = 0$, aksi hâlde $b = -\frac12$ olsun. O zaman $\langle a, 0 \rangle = 0 \le b$ ancak ve ancak $0 \in B$ ise, $\langle a, e_i \rangle = a_i \le b$ de ancak ve ancak $e_i \in B$ ise geçerlidir.
:::

::: solution exr:vcu-sine
1. $j$'yi sabit tutalım. O zaman
$$ m x_j = 2^{-j} + \sum_{i<j} (1 - y_i) 2^{i-j} + (1 - y_j) + \sum_{i>j} (1 - y_i) 2^{i-j} . $$
Son toplam bir çift tam sayıdır, bu yüzden $\sin(\pi m x_j)$ değerini değiştirmez. $\theta$ ilk iki terimin toplamı olsun. En az $2^{-j}$, en çok $2^{-j} + \sum_{i<j} 2^{i-j} = 2^{-j} + 1 - 2^{1-j} = 1 - 2^{-j}$ olur. Demek ki $0 < \theta < 1$ ve $\sin(\pi\theta) > 0$. $y_j = 1$ için sinüs $\sin(\pi\theta) > 0$ olur. $y_j = 0$ için $\sin(\pi\theta + \pi) < 0$ olur.
2. $m = 1 + 2 + 4 + 8 = 15$. $m x_j$ sayıları $7.5$, $3.75$ ve $1.875$'tir. Her biri bir çift tam sayıdan $1$'den az bir farkla küçüktür, bu yüzden üç sinüs negatiftir.
:::

::: solution exr:vcu-lower
1. Sınıf, $\frac{N_j}{N} > \frac1d$ olan noktaların kümesini kesip ayırır. Böyle bir $A$ için $P_N(A) - P(A)$ sayısı, pozitif $\frac{N_j}{N} - \frac1d$ terimlerinin toplamıdır. Bütün terimlerin toplamı $0$'dır, bu yüzden pozitif olanların toplamı mutlak değerler toplamının yarısıdır.
2. $\lvert Y \rvert^{2/3} \cdot \lvert Y \rvert^{4/3}$ için $\frac32$ ve $3$ üsleriyle Hölder eşitsizliği (@thm:lsp-holder) $\mathbb{E} Y^2 \le (\mathbb{E} \lvert Y \rvert)^{2/3} (\mathbb{E} Y^4)^{1/3}$ verir. $\frac32$ kuvvetini alın. Burada $\mathbb{E} Y^2 > 0$. Dördüncü moment için $p = \frac1d$ koyun; böylece $Y$, $1 - p$ ve $-p$ değerlerini alan $N$ bağımsız merkezlenmiş $\xi_i$ değişkeninin toplamıdır. $\sigma^2 = \mathbb{E} Y^2 = Np(1 - p)$ olsun. $\mathbb{E}(\sum_i \xi_i)^4$ içinde yalnızca ikili içeren terimler kalır, bu yüzden $\mathbb{E} Y^4 \le N \, \mathbb{E} \xi_1^4 + 3 (N \, \mathbb{E} \xi_1^2)^2 \le \sigma^2 + 3 \sigma^4$, çünkü $\lvert \xi_i \rvert \le 1$. $p \le \frac12$ ve $Np \ge 1$ olduğundan $\sigma^2 \ge \frac12$. Demek ki $\sigma^2 \le 2 \sigma^4$ ve $\mathbb{E} Y^4 \le 5 \sigma^4$.
3. Madde 2 gereğince $\mathbb{E} \lvert Y \rvert \ge \sigma^3/(\sqrt5 \, \sigma^2) = \sigma/\sqrt5 \ge \sqrt{N/(10d)}$, çünkü $\sigma^2 \ge \frac{N}{2d}$. Bütün $N_j$'lerin dağılımı aynıdır. Demek ki madde 1'deki beklenen değer en az $\frac12 \cdot d \cdot \frac1N \sqrt{\frac{N}{10d}} = \frac{1}{2\sqrt{10}} \sqrt{\frac dN}$'dir.
4. $\{\emptyset, S\}$ sınıfı bir noktalı her kümeyi parçalar, bu yüzden boyutu $1$'dir. $\emptyset$ ve $S$ için hatalar $0$'dır.
:::

::: solution exr:vcu-net
1. Örneklem, $P(A) \ge \varepsilon$ olan bir $A \in \mathcal{A}$ kümesini ıskalasın. Kural gereğince, her noktada $\mathbf{1}_{C_k} \to \mathbf{1}_A$ olan $C_k \in \mathcal{C}$ kümeleri vardır. O zaman $P(C_k) \to P(A) > \frac\varepsilon2$ ve büyük $k$ için $C_k$ kümesi $N$ örneklem noktasında $A$ ile uyuşur. Demek ki $E_1$ gerçekleşir. $\mathcal{C}$ sayılabilir olduğu için bu bir olaydır.
2. Birinci örneklem sabit ve $E_1$'de olsun. $C$, $\mathcal{C}$'nin bir listesinde örneklemin ıskaladığı ve $q = P(C) > \frac\varepsilon2$ olan ilk küme olsun. $X'$'nün $C$'deki noktalarının sayısının beklenen değeri $Nq$, varyansı en çok $Nq$'dur. Chebyshev eşitsizliği (@thm:chebyshev-inequality) gereğince bu sayı en çok $\frac{4}{Nq} \le \frac{8}{N\varepsilon} \le \frac12$ olasılıkla $\frac12 Nq$'nun altındadır, çünkü $N\varepsilon \ge 80 \log 2 > 16$. Aksi hâlde en az $\frac12 Nq \ge \frac14 \varepsilon N$ olur ve $E_2$ gerçekleşir. Demek ki $\mathbb{P}(E_2) \ge \frac12 \mathbb{P}(E_1)$.
3. Değiş tokuş, $2N$ noktanın dağılımını değiştirmez. Bu noktaları sabit tutun ve yalnızca rastgele değiş tokuşlara bakın. Bir $C$ kümesi için olay yalnızca $C$'nin $2N$ nokta üzerindeki örüntüsüne bağlıdır ve en çok $\Pi(2N)$ örüntü vardır. Bunlardan birini sabit tutun. Bir ikilinin her iki noktası da $C$'deyse $X$ hiçbir zaman $C$'yi ıskalamaz. Değilse $h$, $C$'de bir noktası olan ikililerin sayısı olsun. Olay için $h \ge \varepsilon N/4$ olması ve bu $h$ noktanın hepsinin ikinci örneklemde olması gerekir. Bunun olasılığı $2^{-h} \le 2^{-\varepsilon N/4}$'tür. Örüntüler üzerindeki birleşim sınırı iddiayı verir.
4. Madde 2 ve 3 ile @eq:vcu-sauer gereğince $\mathbb{P}(E_1) \le 2 \, (2eN/d)^d \, 2^{-\varepsilon N/4}$. $4 \, (2eN/d)^d \le 2^{\varepsilon N/4}$ ise bu en çok $\frac12$'dir. $4^{1/d} \le 4$ olduğundan $\log \frac{8eN}{d} \le \frac{\log 2}{4} \cdot \frac{\varepsilon N}{d}$ olması yeterlidir. $u = \varepsilon N/d$ ve $\ell = \log \frac2\varepsilon \ge \log 2$ koyun; böylece $u \ge 80 \ell$ ve $\log \frac{8eN}{d} = \log(4e) + \log u + \ell$ olur. $\frac{\log 2}{4} u - \log u$ farkı $u \ge 6$ için artar. Demek ki yalnızca $u = 80 \ell$ durumuna, yani $\log(4e) + \log 80 + \log \ell + \ell \le 20 \ell \log 2$ eşitsizliğine ihtiyacımız var. $\ell = \log 2$ için sol taraf $7.09$, sağ taraf $9.61$'dir. Daha büyük $\ell$ için sol tarafın türevi en çok $1 + \frac{1}{\log 2} < 2.5$, sağ tarafın türevi ise $20 \log 2 > 13$'tür.
:::

::: solution exr:vcu-haussler
1. $m$ üzerinde tümevarım. $m = 0$ için bir vektör vardır ve hiç ayrıt yoktur. $m \ge 1$ olsun. $V_0$ ve $V_1$, sırasıyla $(u, 0) \in V$ ve $(u, 1) \in V$ olan $u \in \{0, 1\}^{m-1}$ vektörlerinin kümeleri olsun. O zaman $\lvert V \rvert = \lvert V_0 \cup V_1 \rvert + \lvert V_0 \cap V_1 \rvert$. Son yerdeki ayrıtlar $u \in V_0 \cap V_1$ vektörleridir. Diğer ayrıtlar $V_0$'ın ya da $V_1$'in ayrıtlarıdır. Bunların her biri $V_0 \cup V_1$'in bir ayrıtıdır ve her ikisinde de bulunan bir ayrıt $V_0 \cap V_1$'in bir ayrıtıdır. $V_0 \cup V_1$ sınıfının boyutu en çok $d$'dir. $V_0 \cap V_1$ boş değilse ve $B$'yi parçalıyorsa $V$, $B \cup \{m\}$ kümesini parçalar, bu yüzden boyutu en çok $d - 1$'dir. Varsayım gereğince $V$'nin ayrıt sayısı en çok şudur:
$$ d \, \lvert V_0 \cup V_1 \rvert + (d - 1) \lvert V_0 \cap V_1 \rvert + \lvert V_0 \cap V_1 \rvert = d \, \lvert V \rvert $$

2. $z > 0$ için $V_z = \{v : w(v) \ge z\}$ olsun. Uçları $v, v'$ olan bir ayrıtın ağırlığı $\min(w(v), w(v')) = \int_0^\infty \mathbf{1}_{v, v' \in V_z} \, dz$'dir. $V_z$ kümeleri için madde 1 gereğince bütün ayrıtlar üzerindeki toplam en çok $\int_0^\infty d \, \lvert V_z \rvert \, dz = d \sum_v w(v)$'dir.
3. İlk $s - 1$ nokta, $1, \ldots, k$ indislerini aynı vektöre sahip gruplara böler; bunların sayısı en çok $\Pi(s - 1)$'dir. Son nokta, $b$ üyeli bir grubu $Y_s \in A_i$ olan $b_1$ indise ve diğer $b_2$ indise böler. Son yerdeki ayrıtın, varsa, ağırlığı $\min(b_1, b_2) \ge b_1 b_2/b$'dir. Yoksa bu sayı $0$'dır. $b_1 b_2$ çarpımı, grubun $Y_s \in A_i \mathbin{\triangle} A_j$ olan $i < j$ ikililerinin sayısıdır. Her ikilinin olasılığı en az $\varepsilon^2$'dir. Demek ki bu grup için beklenen ağırlık en az $\frac1b \cdot \frac{b(b-1)}{2} \varepsilon^2 = \frac{\varepsilon^2}{2} (b - 1)$'dir. Gruplar üzerindeki toplam en az $\frac{\varepsilon^2}{2} (k - \Pi(s - 1))$'dir.
4. $Y_1, \ldots, Y_s$ noktalarının rolü aynıdır, bu yüzden ayrıtların beklenen ağırlığı her yerde aynıdır. Madde 2 gereğince toplam ağırlık en çok $dk$'dir. $k \le \Pi(s - 1)$ ise ispatlanacak bir şey yoktur. $k > \Pi(s - 1)$ olsun. O zaman
$$ dk \ge s \cdot \frac{\varepsilon^2}{2} \big( k - \Pi(s - 1) \big) \ge 2d \, \big( k - \Pi(s - 1) \big) , $$
ve $k \le 2 \Pi(s - 1)$. $d \le 4d - 1 \le s - 1 < 4d/\varepsilon^2$ olduğundan @eq:vcu-sauer, $k \le 2 (4e/\varepsilon^2)^d$ verir. $\log k$ yoktur, çünkü örneklemin bütün ikilileri aynı anda ayırması gerekmez: yeni bir nokta birçok grubu yalnızca ortalamada bölmelidir.
:::

::: solution exr:vcu-table
1. `TestHalfPlaneTable` testi aşağıdaki ortalamaları verir. Sınır $2 \sqrt{2 \log(2c(N))/N}$'dir.

| $N$ | örneklem sayısı | ortalama | sınır | ortalama çarpı $\sqrt N$ |
| --- | --- | --- | --- | --- |
| $10$ | $1000$ | $0.3734$ | $2.043$ | $1.18$ |
| $30$ | $500$ | $0.2251$ | $1.411$ | $1.23$ |
| $100$ | $200$ | $0.1231$ | $0.890$ | $1.23$ |
| $300$ | $50$ | $0.0716$ | $0.568$ | $1.24$ |
| $1000$ | $20$ | $0.0425$ | $0.341$ | $1.34$ |

2. Hayır. Son sütun $1.18$ ile $1.34$ arasında kalır ve son ortalamanın standart hatası $0.002$'dir. Sınır çarpı $\sqrt N$, ilk satırdan son satıra $1.67$ katına çıkar. Bölüm 10, beklenen değerin en çok bir sabit çarpı $1/\sqrt N$ olduğunu ispatlar.
:::

::: solution exr:vcu-lean-line
Üç nokta için $B$ en küçük ve en büyük noktayı içersin. $am \le b$ ve $aM \le b$ ve $m < y < M$ ise $ay \le b$.

```lean
example :
    (∀ B ⊆ ({0, 1} : Finset ℝ), ∃ a b : ℝ, ∀ x ∈ ({0, 1} : Finset ℝ), x ∈ B ↔ a * x ≤ b) ∧
    ∀ F : Finset ℝ, F.card = 3 → ∃ B ⊆ F, ¬ ∃ a b : ℝ, ∀ x ∈ F, x ∈ B ↔ a * x ≤ b := by
  constructor
  · intro B _
    refine ⟨if (1 : ℝ) ∈ B then -1 else 1, if (0 : ℝ) ∈ B then 0 else -1 / 2, ?_⟩
    intro x hx
    simp only [Finset.mem_insert, Finset.mem_singleton] at hx
    rcases hx with rfl | rfl <;> split_ifs <;> simp [*] <;> norm_num
  · intro F hF
    have hne : F.Nonempty := Finset.card_pos.mp (by omega)
    have two : ({F.min' hne, F.max' hne} : Finset ℝ).card < F.card :=
      Finset.card_le_two.trans_lt (by omega)
    obtain ⟨y, hyF, hy⟩ := Finset.exists_mem_notMem_of_card_lt_card two
    simp only [Finset.mem_insert, Finset.mem_singleton, not_or] at hy
    have low : F.min' hne < y := lt_of_le_of_ne (F.min'_le y hyF) (Ne.symm hy.1)
    have high : y < F.max' hne := lt_of_le_of_ne (F.le_max' y hyF) hy.2
    refine ⟨{F.min' hne, F.max' hne}, ?_, ?_⟩
    · intro x hx
      simp only [Finset.mem_insert, Finset.mem_singleton] at hx
      rcases hx with rfl | rfl
      · exact F.min'_mem hne
      · exact F.max'_mem hne
    · rintro ⟨a, b, h⟩
      have hmin := (h _ (F.min'_mem hne)).1 (by simp)
      have hmax := (h _ (F.max'_mem hne)).1 (by simp)
      have out : ¬ a * y ≤ b := fun hle => by
        have := (h y hyF).2 hle
        simp [hy.1, hy.2] at this
      rcases le_total 0 a with ha | ha <;> nlinarith
```
:::
