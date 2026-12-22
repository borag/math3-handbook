---
title: Çözümler
source: content/D3-graph-theory/10-graphs-and-matrices/solutions.md
source_hash: "31a87662"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gmx-matrices
1. $\sum \lambda_i^2 = 8 = 2m$, bu yüzden $m = 4$. $\sum \lambda_i^3 = 8 - 8 = 0$, bu yüzden hiç üçgen yoktur.
2. $L = nI - J$. Bu matris $\mathbf{1}$ vektörünü $\mathbf{0}$ vektörüne, $\mathbf{1}$ vektörüne ortogonal her vektörü de kendisinin $n$ katına götürür. Bu yüzden spektrum, bir kez $0$ ve $n - 1$ katlılıkla $n$'dir.
3. İki ucuyla birlikte her ayrıt $K_2$'dir ve özdeğerleri $1$ ile $-1$'dir. Komşuluk matrisi blok köşegendir, bu yüzden spektrum $1, 1, -1, -1$'dir.
:::

::: answer chk:gmx-matrix-tree
1. $\tau = (1 \cdot 1 \cdot 4)/4 = 1$.
2. $G$ bağlantılı değilse, @thm:laplacian-components gereğince 0, $L$'nin en az iki kez özdeğeridir. Bu yüzden $\mu_2 = 0$ olur ve çarpım 0'dır.
3. $L_5$, köşegeninde $2$ ve onun yanında $-1$ bulunan $4 \times 4$ matristir. İlk satır boyunca açınca, $1, 2, 3, 4$ boyutları için determinantlar $2, 3, 4, 5$ çıkar. Böylece $\tau(C_5) = 5$: beş ayrıttan herhangi birini silin.
:::

::: answer chk:gmx-best
1. $v \ne r$ köşelerinden çıkan yaylar, var olan tek köklü yönlü ağacı oluşturur, bu yüzden $\tau_r = 1$ olur ve @eq:gmx-best $1 \cdot (0!)^n = 1$ verir. Tek Euler devresi döngünün kendisidir.
2. Tek köklü yönlü ağaç boş kümedir ve $\operatorname{ec} = 1 \cdot 1! = 1$: ilmeklerin iki sıralaması birbirinin kaydırılmışıdır.
3. $a, b$ yayları 1'den 2'ye, $c, d$ yayları 2'den 1'e gitsin. 1'e yönelen bir köklü yönlü ağaç $\{c\}$ ya da $\{d\}$'dir, bu yüzden $\tau_1 = 2$. Her çıkış derecesi 2'dir, bu yüzden $\operatorname{ec} = 2$. Devreler $a, c, b, d$ ve $a, d, b, c$'dir.
:::

::: answer chk:gmx-tutte-matrix
1. $\det T = \det T^{\mathsf T} = \det(-T) = (-1)^n \det T$. $n$ tek sayı ise bu $\det T = -\det T$ verir, yani $\det T = 0$.
2. $P_4$'ün tek mükemmel eşlemesi $\{12, 34\}$'tür. @thm:gmx-tutte-matrix ispatına göre $\det T = (x_{12}x_{34})^2$.
3. $f(3) = f(2) + f(1) = 3$. @thm:gmx-kasteleyn içinde $m = 2$ ve $n = 3$ için çarpanlar $1 + 4\cos^2(\pi/4) = 3$ ve $1 + 4\cos^2(\pi/2) = 1$'dir, çarpım 3'tür.
:::

::: answer chk:gmx-eigenvalues
1. Ayrıtsız çizgeler ve yalnızca onlar: $m > 0$ ise @thm:gmx-degree-bounds gereğince $\lambda_1 \ge 2m/n > 0$ olur.
2. @thm:gmx-diameter gereğince çap en çok 2'dir. Petersen çizgesi ve $p + q \ge 3$ olan $K_{p,q}$ bu değere ulaşır.
3. Spektrum 0'a göre simetrik değildir: $2$'yi içerir ama $-2$'yi içermez. @thm:gmx-bipartite-symmetric gereğince $C_5$ iki parçalı değildir.
:::

::: answer chk:gmx-bounds
1. Sınır $8 \cdot 3/(3 + 3) = 4$'tür. $\{0, 1\}^3$ içinde çift sayıda 1 içeren dört kelime bağımsızdır, bu yüzden sınır kesindir.
2. Wilf sınırı $\chi \le 1 + \sqrt{pq}$ verir; $p$ ve $q$ büyükken bu, 2'nin çok üstündedir.
3. $K_n$ için $\lambda_1 = n - 1$ ve $\lambda_n = -1$'dir. Wilf sınırı $1 + (n - 1) = n$, Hoffman sınırı da $1 + (n - 1) = n$ verir. Böylece ikisi de kesindir.
:::

::: answer chk:gmx-algebraic-connectivity
1. Spektrum $0, 1, 1, 4$'tür, bu yüzden $\mu_2 = 1$. Merkez yıldızı ayırır, bu yüzden $\kappa = 1$ olur ve @thm:gmx-fiedler eşitlikle sağlanır.
2. $X$, ilk $n/2$ köşe olsun. $X$'ten bir ayrıt çıkar, bu yüzden $h(P_n) \le 1/(n/2) = 2/n$. @thm:gmx-cheeger teoreminin ilk yarısı $\mu_2 \le 4/n$ der; oysa $\mu_2(P_n)$ yaklaşık $\pi^2/n^2$'dir ve çok daha küçüktür.
3. $K_n$'nin ayırıcı kümesi yoktur ve ispat bir tane ister. Gerçekten de $\mu_2(K_n) = n > n - 1 = \kappa(K_n)$.
:::

## Alıştırmalar

::: solution exr:gmx-star-spectrum
@prop:gmx-spectra-examples ile $p = 1$ ve $q = 3$ için spektrum $\sqrt3, 0, 0, -\sqrt3$'tür. Laplace matrisi için, merkezde 0 olan ve yapraklarda toplamı 0 olan bir vektör $L\mathbf{x} = \mathbf{x}$ eşitliğini sağlar, çünkü her yaprağın derecesi 1'dir ve merkez 0 toplamını görür. Bu, 1 özdeğerini iki kez verir. $L$'nin izi 6'dır, bu yüzden son özdeğer $6 - 0 - 1 - 1 = 4$'tür.
:::

::: solution exr:gmx-kite-trees
Eksik ayrıt $34$ olsun. Dereceler $3, 3, 2, 2$'dir ve $L_4$ matrisinin satırları $(3, -1, -1)$, $(-1, 3, -1)$ ve $(-1, -1, 2)$'dir. Determinantı $3 \cdot 5 - 1 \cdot 3 - 1 \cdot 4 = 8$'dir. Spektrumdan, $\tau = (2 \cdot 4 \cdot 4)/4 = 8$.
:::

::: solution exr:gmx-tutte-c4
Matrisin satırları $(0, x_{12}, 0, x_{14})$, $(-x_{12}, 0, x_{23}, 0)$, $(0, -x_{23}, 0, x_{34})$ ve $(-x_{14}, 0, -x_{34}, 0)$'tür. Determinantı
$$ (x_{12}x_{34} + x_{14}x_{23})^2 = x_{12}^2x_{34}^2 + 2x_{12}x_{23}x_{34}x_{14} + x_{14}^2x_{23}^2 . $$
$\{12, 34\}$ ve $\{14, 23\}$ eşlemeleri birinci ve son terimi verir. Ortadaki terim, döngü boyunca, her yönde biri olmak üzere, dolaşan iki permütasyondan gelir.
:::

::: solution exr:gmx-complete-bipartite-trees
$P$ tarafında derecesi $q$ olan $p$ köşe olsun. $\mathbf{x}$ vektörü diğer taraf $Q$ üzerinde 0, $P$ üzerinde toplamı 0 olsun. $P$'nin bir köşesinin $P$ içinde komşusu yoktur ve $Q$'nun bir köşesi 0 toplamını görür. Bu yüzden $L\mathbf{x} = q\mathbf{x}$ olur ve bu, boyutu $p - 1$ olan bir uzayda geçerlidir. Aynı şekilde $p$'nin katlılığı $q - 1$'dir. $\mu_1 = 0$ ve iz $2pq$ olduğundan son özdeğer $2pq - q(p - 1) - p(q - 1) = p + q$'dur. @thm:gmx-laplacian-eigenvalues-trees gereğince $\tau = q^{p-1}p^{q-1}(p + q)/(p + q)$.
:::

::: solution exr:gmx-star-lambda
Yıldız $K_{1,n-1}$'dir, bu yüzden @prop:gmx-spectra-examples gereğince $\lambda_1 = \sqrt{n - 1}$. Bir $G$ çizgesi için $v$ köşesinin derecesi $\Delta$ olsun ve $\mathbf{x}$ vektörü $v$'de $\sqrt\Delta$, $v$'nin komşularında 1, başka yerde 0 olsun. $v$'deki ayrıtlar $\mathbf{x}^{\mathsf T}A\mathbf{x} \ge 2\Delta\sqrt\Delta$ verir ve diğer ayrıtlar negatif olmayan terimler ekler. $\mathbf{x}^{\mathsf T}\mathbf{x} = 2\Delta$ olduğundan @thm:rayleigh, $\lambda_1 \ge R(\mathbf{x}) \ge \sqrt\Delta$ verir.
:::

::: solution exr:gmx-petersen-trees
Çizge 3-düzenlidir, bu yüzden $\mu_i = 3 - \lambda_i$: $0$ bir kez, $2$ beş kez ve $5$ dört kez. O zaman $\tau = 2^5 \cdot 5^4/10 = 2000$.
:::

::: solution exr:gmx-cube-ratio
$Q_d$ için $n = 2^d$, $k = d$ ve $\lambda_n = -d$'dir, bu yüzden sınır $2^d d/(2d) = 2^{d-1}$'dir. Çift sayıda 1 içeren kelimeler bu büyüklükte bir bağımsız küme oluşturur, çünkü bir komşu tek yerde farklıdır. Hoffman sınırı $1 - d/(-d) = 2$ verir ve bu kesindir.
:::

::: solution exr:gmx-complement-laplacian
Tümleyenin $A(\bar G) = J - I - A$ ve $D(\bar G) = (n - 1)I - D$ olduğunu görürüz, bu yüzden $L(\bar G) = nI - J - L$. $L$'nin özvektörlerinden, $\mathbf{q}_1 = \mathbf{1}/\sqrt n$ olan bir ortonormal taban alın. $i \ge 2$ için $J\mathbf{q}_i = \mathbf{0}$ ve $L(\bar G)\mathbf{q}_i = (n - \mu_i)\mathbf{q}_i$ olur, ayrıca $L(\bar G)\mathbf{1} = \mathbf{0}$. Şimdi $K_n - e$, bir ayrıtın ve $n - 2$ yalıtılmış köşenin tümleyenidir. Bu çizgenin Laplace spektrumu, katlılığı $n - 1$ olan $0$ ve $2$'dir. Böylece $K_n - e$ için spektrum $0$, katlılığı $n - 2$ olan $n$ ve $n - 2$'dir ve $\tau = n^{n-2}(n - 2)/n$.
:::

::: solution exr:gmx-lagrange
$MM^{\mathsf T}$ matrisinin satırları $(\sum a_i^2, \sum a_ib_i)$ ve $(\sum a_ib_i, \sum b_i^2)$'dir, bu yüzden determinantı sol taraftır. $i < j$ olan $S = \{i, j\}$ için $\det M_S = a_ib_j - a_jb_i$ ve $N^S = M_S^{\mathsf T}$'dir. Böylece @eq:gmx-cauchy-binet içindeki her terim $(a_ib_j - a_jb_i)^2$'dir. Sağ taraf en az 0'dır; bu, $(\sum a_ib_i)^2 \le \sum a_i^2 \sum b_i^2$ Cauchy-Schwarz eşitsizliğidir.
:::

::: solution exr:gmx-complete-digraph-circuits
Her köşenin çıkış derecesi $n - 1$'dir ve bu $((n - 2)!)^n$ çarpanını verir. $K_n$'nin her kapsayan ağacının ayrıtlarının $r$'ye doğru tek bir yönü vardır, bu yüzden $r$'ye yönelen köklü yönlü ağaçlar $K_n$'nin kapsayan ağaçlarına karşılık gelir ve Cayley formülüyle $\tau_r = n^{n-2}$ olur. Böylece $\operatorname{ec}(K_3^{*}) = 3$ ve $\operatorname{ec}(K_4^{*}) = 16 \cdot 2^4 = 256$.
:::

::: solution exr:gmx-find-matching
Evet cevabı her zaman doğrudur, bu yüzden güncel çizgenin her zaman bir mükemmel eşlemesi vardır. $e$, sonda kalan bir ayrıt olsun. $e$ test edildiğinde, $e$'siz çizgenin mükemmel eşlemesi yoktu ve $e$'siz son çizge daha küçüktür, bu yüzden onun da yoktur. Böylece son çizgenin her ayrıtı, onun her mükemmel eşlemesinde yer alır ve son çizge bir mükemmel eşlemedir. $G$'nin ilk testiyle birlikte $m + 1$ test vardır ve her biri en çok $n/q$ olasılıkla yanlıştır, bu yüzden birleşim sınırı yaklaşık $mn/q$ verir.
:::

::: solution exr:gmx-odd-cycle-bounds
@prop:gmx-spectra-examples gereğince $\lambda_1 = 2$ ve $\lambda_n = 2\cos(\pi(n - 1)/n) = -2\cos(\pi/n)$. Hoffman sınırı $1 + 1/\cos(\pi/n)$'dir ve bu 2'den büyüktür, bu yüzden $\chi \ge 3$ olur ve bu kesindir. Oran sınırı $n\cos(\pi/n)/(1 + \cos(\pi/n))$'dir ve bu $n/2$'den küçüktür. $n$ tek sayı, $\alpha$ da tam sayı olduğundan $\alpha \le (n - 1)/2$ olur ve bu kesindir.
:::

::: solution exr:gmx-three-eigenvalues
1. @thm:gmx-diameter gereğince çap en çok 1'dir, bu yüzden herhangi iki köşe komşudur.
2. $p(x) = (x - \theta)(x - \eta)$ olsun. Burada $\lambda_1 = k$ olup özvektörü $\mathbf{1}$'dir ve @prop:gmx-perron-graph gereğince basittir. Bu yüzden $\mathbf{1}$'e ortogonal özvektörlerin özdeğerleri $\theta$ ya da $\eta$'dır ve $p(A)$ onları $\mathbf{0}$'a götürür. Ayrıca $p(A)\mathbf{1} = p(k)\mathbf{1}$. $\frac{p(k)}{n}J$ matrisi bu tabanda aynısını yapar, bu yüzden iki matris eşittir. Komşu olmayan $u \ne v$ köşeleri için $(u, v)$ elemanı $(A^2)_{uv} = p(k)/n > 0$ verir, bu yüzden $u$ ve $v$'nin ortak bir komşusu vardır. Çizge tam değildir, çünkü $K_n$'nin iki farklı özdeğeri vardır. Böylece çapı 2'dir.
:::

::: solution exr:gmx-kirchhoff
1. $z$ birleştirilmiş köşe olsun. Diğer köşeler derecelerini korur, çünkü $u$ ve $v$'ye giden ayrıtları $z$'ye giden ayrıtlar olur ve aralarındaki ayrıtlar değişmez. Bu yüzden $G_{uv}$'nin $z$'nin satırı ve sütunu çıkarılmış Laplace matrisi, $G$'nin $u$ ve $v$'nin satırları ve sütunları çıkarılmış Laplace matrisidir. Çoklu çizgeler için @thm:gmx-matrix-tree gereğince determinantı $\tau(G_{uv})$'dir.
2. $\tau(C_4) = 4$ ve iki komşu köşeyi birleştirmek $\tau = 3$ olan bir üçgen verir. Devre, seri bağlı üç dirence paralel bağlanmış bir dirençtir ve $1 \cdot 3/(1 + 3) = 3/4$.
:::

::: solution exr:gmx-kasteleyn-8
$j, k = 1, \dots, 4$ üzerinde çift döngü kurup çarpanları `float64` ile çarpmak, $12988816$'ya $10^{-6}$ içinde bir sayı verir.
:::

::: solution exr:gmx-schwartz-degrees
$m$ üzerinden tümevarım. $p = \sum_{i=0}^{t} x_1^i q_i$ yazın; burada $q_t \ne 0$ ve $t \le d_1$. $q_t$ polinomunun $i \ge 2$ için $x_i$'deki derecesi en çok $d_i$'dir, bu yüzden en çok $\sum_{i \ge 2} d_i/|S_i|$ olasılıkla sıfır olur. Aksi hâlde $p(x_1, s_2, \dots, s_m)$ polinomunun $x_1$'deki derecesi $t \le d_1$'dir ve en çok $d_1/|S_1|$ olasılıkla sıfır olur.
:::

::: solution exr:gmx-wilf-equality
Tam çizgeler ve uzunluğu tek sayı olan döngüler sınıra ulaşır. Karşıtı için önce $H$ üretilmiş bir öz alt çizge olsun. $H$'nin $\lambda_1(H)$ için elemanları negatif olmayan bir birim özvektörünü alın; @eq:gmx-perron-chain gereğince böyle bir vektör vardır. Bunu sıfırlarla genişletip $\mathbf{z}$ yapın. O zaman $R_A(\mathbf{z}) = \lambda_1(H)$. $\lambda_1(H) = \lambda_1(G)$ ise $\mathbf{z}$, $G$'nin $\lambda_1$ için sıfır elemanı olan bir özvektörüdür ve bu @prop:gmx-perron-graph ile çelişir. Böylece $\lambda_1(H) < \lambda_1(G)$.

Şimdi $\chi(G) = 1 + \lambda_1(G)$ olsun. @thm:vcol-szekeres-wilf gereğince bir üretilmiş $H$ için $\chi(G) \le 1 + \delta(H)$ olur. Böylece $\delta(H) \ge \lambda_1(G) \ge \lambda_1(H) \ge \bar d(H) \ge \delta(H)$ ve hepsi eşittir. O zaman $H = G$ olur ve $G$, $\lambda_1$ derecesiyle düzenlidir, $\chi = \Delta + 1$. Brooks teoremiyle (@thm:vcol-brooks) $G$ tam çizge ya da uzunluğu tek sayı olan bir döngüdür.
:::

::: solution exr:gmx-fiedler-paper
1. $ij$ ayrıtını eklemek, her $\mathbf{x}$ için @eq:gmx-fiedler-min payına $(x_i - x_j)^2 \ge 0$ ekler. Bu yüzden minimum azalmaz.
2. $v$'nin derecesi $\delta$ olsun ve $\mathbf{x} = \mathbf{e}_v - \frac1n\mathbf{1}$ alın. O zaman $\sum_i x_i = 0$ ve $L\mathbf{1} = \mathbf{0}$ olduğundan $\mathbf{x}^{\mathsf T}L\mathbf{x} = \mathbf{e}_v^{\mathsf T}L\mathbf{e}_v = \delta$. Ayrıca $\mathbf{x}^{\mathsf T}\mathbf{x} = 1 - \frac1n$. Böylece $\mu_2 \le \delta n/(n - 1)$.
3. $\delta \le n - 1$, bu yüzden $\mu_2 \le n$. Eşitlik için $\delta = n - 1$ gerekir, yani $G = K_n$ ve $\mu_2(K_n) = n$.
:::
