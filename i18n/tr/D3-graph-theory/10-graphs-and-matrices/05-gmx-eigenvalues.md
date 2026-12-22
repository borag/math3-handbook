---
title: En büyük özdeğer ve iç içe geçme
source: content/D3-graph-theory/10-graphs-and-matrices/05-gmx-eigenvalues.md
source_hash: "fd5e8e53"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En büyük özdeğer $\lambda_1$, bir çizgenin ne kadar yoğun olduğunu ölçer. Bu kısımda $\lambda_1$ için sınırlar bulacağız, iki parçalılığı ve çapı spektrumdan okuyacağız ve bir çizgenin spektrumunu üretilmiş alt çizgelerinin spektrumlarıyla karşılaştıracağız.

Bu kısım boyunca $\mathbf{q}_1, \dots, \mathbf{q}_n$, $A$ matrisinin özvektörlerinden oluşan bir ortonormal tabandır ve $A\mathbf{q}_i = \lambda_i\mathbf{q}_i$ olur. $R(\mathbf{x}) = \mathbf{x}^{\mathsf T}A\mathbf{x}/\mathbf{x}^{\mathsf T}\mathbf{x}$ ise Rayleigh bölümüdür (@def:rayleigh-quotient). $\mathbf{x} = \sum_i c_i\mathbf{q}_i$ ise
$$ R(\mathbf{x}) = \frac{\sum_i c_i^2\lambda_i}{\sum_i c_i^2} . $$ {#eq:gmx-rayleigh-sum}
@thm:rayleigh bu yolla ispatlanır. Daha fazlasını da gösterir: $R(\mathbf{x}) = \lambda_1$ ise $\lambda_i < \lambda_1$ olan her $i$ için $c_i = 0$ olur, yani $\mathbf{x}$, $\lambda_1$ için bir özvektördür. $\mathbf{q}_i, \dots, \mathbf{q}_n$ vektörlerinin germesinde $R \le \lambda_i$, $\mathbf{q}_1, \dots, \mathbf{q}_i$ vektörlerinin germesinde ise $R \ge \lambda_i$ olur.

## En büyük özdeğer

::: theorem thm:gmx-degree-bounds (Derecelerle sınırlar) {lean="none: Mathlib has the Rayleigh quotient, but not its link to the largest eigenvalue of the adjacency matrix"}
$G$ çizgesinin ortalama derecesi $\bar d = 2m/n$, en büyük derecesi $\Delta$ olsun. O zaman $\bar d \le \lambda_1 \le \Delta$ olur. Ayrıca ancak ve ancak $G$ düzenli ise $\lambda_1 = \bar d$ olur.
:::

::: proof
$R(\mathbf{1}) = \mathbf{1}^{\mathsf T}A\mathbf{1}/n = 2m/n$ ve @thm:rayleigh gereğince $\lambda_1 \ge R(\mathbf{1})$ olur. Üst sınır için $A\mathbf{x} = \lambda_1\mathbf{x}$ ve $\mathbf{x} \ne \mathbf{0}$ olsun. $|x_v|$, $|x_u|$ değerlerinin en büyüğü olsun. O zaman
$$ \lambda_1 |x_v| = \Big| \sum_{u \sim v} x_u \Big| \le \deg(v)\, |x_v| \le \Delta |x_v| . $$
$G$ çizgesi $k$-düzenli ise $\bar d = \Delta = k$ olur. $\lambda_1 = \bar d = R(\mathbf{1})$ ise $\mathbf{1}$, $\lambda_1$ için bir özvektördür. Bu yüzden her $(A\mathbf{1})_v$ derecesi $\lambda_1$'e eşittir.
:::

$K_{1,n-1}$ yıldızı için $\bar d < 2$ ve $\Delta = n - 1$ olur, ama $\lambda_1 = \sqrt{n - 1}$ değerini alır. Sonraki sonuç, Perron ve Frobenius teoreminin çizgeler için biçimidir. A2 bu teoremi, elemanları negatif olmayan bütün matrisler için ispatlar. Çizgeler için ispat kısadır.

::: proposition prop:gmx-perron-graph (Çizgeler için Perron teoremi) {lean="none: A2 has the Perron-Frobenius theorem, but its link to the sorted eigenvalues of a graph is long"}
$G$ bağlantılı bir çizge olsun. O zaman:

1. $\lambda_1$'in, bütün elemanları pozitif olan bir özvektörü vardır;
2. $\lambda_1$ basit bir özdeğerdir;
3. her $i$ için $|\lambda_i| \le \lambda_1$ olur.
:::

::: proof
$A\mathbf{x} = \lambda\mathbf{x}$ ve $\mathbf{x} \ne \mathbf{0}$ olsun. $\mathbf{y}$, $|x_v|$ sayılarından oluşan vektör olsun. O zaman
$$ |\lambda|\, \mathbf{y}^{\mathsf T}\mathbf{y} = |\mathbf{x}^{\mathsf T}A\mathbf{x}| = \Big| \sum_{u, v} a_{uv}x_ux_v \Big| \le \sum_{u, v} a_{uv}|x_u||x_v| = \mathbf{y}^{\mathsf T}A\mathbf{y} \le \lambda_1 \mathbf{y}^{\mathsf T}\mathbf{y} . $$ {#eq:gmx-perron-chain}
Bu, 3'ü ispatlar. $\lambda = \lambda_1$ için bütün adımlar eşitliktir, yani $R(\mathbf{y}) = \lambda_1$ olur ve $\mathbf{y}$, $\lambda_1$ için bir özvektördür. $y_v = 0$ ise $0 = \lambda_1 y_v = \sum_{u \sim v} y_u$ olur, yani her $u$ komşusu için $y_u = 0$ olur. $G$ bağlantılı olduğundan $\mathbf{y} = \mathbf{0}$ çıkar ve bu yanlıştır. Demek ki $\lambda_1$ için her $\mathbf{x}$ özvektörünün hiçbir elemanı sıfır değildir. Bu, 1'i ispatlar. $\lambda_1$'in özuzayı 2 boyutlu olsaydı, iki bağımsız özvektörün bir birleşimi olan ve $x_1 = 0$ koşulunu sağlayan bir $\mathbf{x} \ne \mathbf{0}$ vektörü içerirdi. Bu da 2'yi ispatlar.
:::

$\lambda_1$ için pozitif birim özvektöre $G$'nin [Perron vektörü]{.idx} denir. @thm:gmx-degree-bounds içindeki üst sınıra ne zaman ulaşıldığını bu vektör belirler: bağlantılı bir çizgede ancak ve ancak çizge düzenli ise $\lambda_1 = \Delta$ olur. $\mathbf{x}$ Perron vektörü ve $x_v$ onun en büyük elemanı olsun. O zaman $\lambda_1 x_v = \sum_{u \sim v} x_u \le \deg(v)\, x_v \le \Delta x_v$ olur. $\lambda_1 = \Delta$ ise $\deg(v) = \Delta$ olur ve $v$'nin her $u$ komşusu için $x_u = x_v$ olur. Her komşu yine en büyük elemandır, bu yüzden bağlantılılıktan bütün elemanlar eşittir ve bütün dereceler $\Delta$'dır.

## İki parçalı çizgeler ve çap

::: theorem thm:gmx-bipartite-symmetric (İki parçalı çizgelerin spektrumu simetriktir) {lean="none: needs the multiplicities of eigenvalues and the traces of powers; the proof is long"}
Bir $G$ çizgesi ancak ve ancak spektrumu 0'a göre simetrik ise iki parçalıdır: yani her $\lambda$ için $\lambda$ ile $-\lambda$'nın katlılıkları eşitse. Bağlantılı bir $G$ çizgesi ancak ve ancak $\lambda_n = -\lambda_1$ ise iki parçalıdır.
:::

::: proof
$G$, $X$ ve $Y$ tarafları olan iki parçalı bir çizge olsun. $A\mathbf{x} = \lambda\mathbf{x}$ ise $\mathbf{x}$'in $Y$ üzerindeki işaretini değiştirin. Her ayrıt $X$ ile $Y$'yi bağlar, bu yüzden yeni $\mathbf{x}'$ vektörü $A\mathbf{x}' = -\lambda\mathbf{x}'$ koşulunu sağlar. $\mathbf{x} \mapsto \mathbf{x}'$ dönüşümü doğrusal ve tersinirdir, bu yüzden $\lambda$ ve $-\lambda$ özuzaylarının boyutları eşittir.

Spektrum simetrik ise tek sayı olan her $k$ için $\operatorname{tr} A^k = \sum_i \lambda_i^k = 0$ olur. @thm:walks gereğince $G$'nin, uzunluğu tek sayı olan kapalı yürüyüşü yoktur, dolayısıyla uzunluğu tek sayı olan döngüsü yoktur ve @thm:bipartite-odd-cycle gereğince iki parçalıdır.

$G$ bağlantılı ve $\lambda_n = -\lambda_1$ olsun. $\mathbf{x}$, $\lambda_n$ için bir özvektör olsun. $\lambda = \lambda_n$ için @eq:gmx-perron-chain bir eşitlik zinciridir. @prop:gmx-perron-graph ispatındaki gibi, $\mathbf{x}$'in hiçbir elemanı sıfır değildir. Üçgen eşitsizliğindeki eşitlik ve $\sum a_{uv}x_ux_v = \lambda_n\mathbf{x}^{\mathsf T}\mathbf{x} < 0$ olması, her $uv$ ayrıtı için $x_ux_v < 0$ demektir. Böylece $\mathbf{x}$'in işaretleri $V$'yi, kendi içinde hiç ayrıt bulunmayan iki tarafa ayırır.
:::

::: theorem thm:gmx-diameter (Çap ve farklı özdeğerler) {lean="none: needs the minimal polynomial of the adjacency matrix and counts of walks; the proof is long"}
Çapı $D$ olan bağlantılı bir çizgenin en az $D + 1$ farklı özdeğeri vardır.
:::

::: proof
$\theta_1, \dots, \theta_s$ farklı özdeğerler olsun. $(A - \theta_1 I) \cdots (A - \theta_s I)$ matrisi her $\mathbf{q}_i$ vektörünü $\mathbf{0}$'a götürür, yani bu matris 0'dır. Dolayısıyla $A^s$, $I, A, \dots, A^{s-1}$ matrislerinin bir birleşimidir. $A$ ile çarpıp bunu yineleyin: her $A^k$ kuvveti $I, A, \dots, A^{s-1}$ matrislerinin bir birleşimidir. $u$ ve $v$ arasındaki uzaklık $D$ olsun. @thm:walks gereğince $A^k$ matrisinin $(u, v)$ elemanı $k < D$ için 0, $k = D$ için pozitiftir. $s \le D$ olsaydı $A^D$, $(u, v)$ elemanı 0 olan kuvvetlerin bir birleşimi olurdu ve bu yanlıştır. Demek ki $s \ge D + 1$ olur.
:::

Bu sınır $K_n$, Petersen çizgesi ve $Q_d$ küpleri için keskindir.

## İç içe geçme

Bir köşeyi silmek özdeğerleri fazla oynatamaz. $G - v$ çizgesinin özdeğerleri, $G$'nin özdeğerleri arasındaki boşluklara düşer. Bu **iç içe geçme** (interlacing), silinen köşe sayısı kadar bir kaymayla her üretilmiş alt çizge için geçerlidir.

::: theorem thm:gmx-interlacing (İç içe geçme) {lean="none: Mathlib has no Courant-Fischer theorem and no interlacing of eigenvalues"}
$H$, $G$'nin $n - k$ köşeli bir üretilmiş alt çizgesi olsun ve $\theta_1 \ge \dots \ge \theta_{n-k}$ onun özdeğerleri olsun. O zaman
$$ \lambda_i \ge \theta_i \ge \lambda_{i+k} \qquad (1 \le i \le n - k) . $$
Özel olarak, $G - v$ çizgesinin özdeğerleri $G$'nin özdeğerleriyle iç içe geçer: $\lambda_1 \ge \theta_1 \ge \lambda_2 \ge \theta_2 \ge \dots \ge \theta_{n-1} \ge \lambda_n$.
:::

::: proof
$H$'nin komşuluk matrisi $B$, $A$'nın $V(H)$ üzerindeki esas alt matrisidir. $\mathbf{y}_1, \dots, \mathbf{y}_{n-k}$, $B$'nin özvektörlerinden oluşan bir ortonormal taban olsun. $\mathbf{z}_j \in \mathbb{R}^n$, $\mathbf{y}_j$ vektörünün silinen köşelerde sıfırlarla genişletilmiş hâli olsun. O zaman böyle her genişletme için $\mathbf{z}^{\mathsf T}A\mathbf{z} = \mathbf{y}^{\mathsf T}B\mathbf{y}$ olur, yani $R_A(\mathbf{z})$ Rayleigh bölümü $R_B(\mathbf{y})$'ye eşittir.

$\mathbf{z}_1, \dots, \mathbf{z}_i$ vektörlerinin germesi $i$ boyutludur ve bunun üzerinde $R_A \ge \theta_i$ olur. $\mathbf{q}_i, \dots, \mathbf{q}_n$ vektörlerinin germesi $n - i + 1$ boyutludur ve bunun üzerinde $R_A \le \lambda_i$ olur. Boyutların toplamı $n + 1$ eder, bu yüzden iki germenin ortak bir $\mathbf{z} \ne \mathbf{0}$ vektörü vardır. O zaman $\theta_i \le R_A(\mathbf{z}) \le \lambda_i$ olur.

Aynı biçimde, $R_A \le \theta_i$ olan $\mathbf{z}_i, \dots, \mathbf{z}_{n-k}$ vektörlerinin germesi ile $R_A \ge \lambda_{i+k}$ olan $\mathbf{q}_1, \dots, \mathbf{q}_{i+k}$ vektörlerinin germesinin boyutları toplamı $n + 1$ eder. Ortak bir vektör $\lambda_{i+k} \le \theta_i$ sonucunu verir.
:::

@fig:gmx-interlacing, $P_5$ yol çizgesini ve bir ucu silinince kalan $P_4$ yol çizgesini gösteriyor.

::: figure fig:gmx-interlacing {fig=d3-gmx-interlacing width=0.7}
Üst doğru üzerinde gösterilen $P_5$'in özdeğerleri $\pm\sqrt3$, $\pm 1$ ve $0$'dır. Alt doğru üzerinde gösterilen $P_4$'ün özdeğerleri $\pm 1.618$ ve $\pm 0.618$'dir. $P_4$'ün her özdeğeri, $P_5$'in birbirine komşu iki özdeğeri arasında yer alır.
:::

İç içe geçme, $\alpha(G)$ bağımsızlık sayısını sınırlar. Eleman sayısı $\alpha$ olan bir bağımsız $S$ kümesi, $A = 0$ olan bir alt çizge üretir ve bu alt çizgenin bütün özdeğerleri 0'dır. $k = n - \alpha$ alınırsa @thm:gmx-interlacing, $\lambda_\alpha \ge 0$ ve $\lambda_{n - \alpha + 1} \le 0$ sonucunu verir. Böylece $\alpha(G)$, $\ge 0$ olan özdeğerlerin sayısını ve $\le 0$ olan özdeğerlerin sayısını aşamaz. Petersen çizgesinde $\le 0$ olan özdeğerler dört tane $-2$'dir, dolayısıyla $\alpha \le 4$ olur. İki dış köşe ile iki iç köşe, aralarında hiç ayrıt olmayacak biçimde seçilebilir, yani $\alpha = 4$ olur.

::: check chk:gmx-eigenvalues
1. Hangi çizgeler için $\lambda_1 = 0$ olur?
2. Tam olarak üç farklı özdeğeri olan bağlantılı bir çizgenin en büyük çapı nedir? Bu çapa ulaşan bir çizge söyleyin.
3. $C_5$'in spektrumu $2$, iki kez $0.618$ ve iki kez $-1.618$'dir. Bunu kullanarak $C_5$'in iki parçalı olmadığını gösterin.
:::
