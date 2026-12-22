---
title: Chvátal-Erdős teoremi
source: content/D3-graph-theory/04-hamiltonicity/03-ham-chvatal-erdos.md
source_hash: "cc0527ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki koşullar dereceleri sayıyordu. Bir çizgenin dereceleri küçük olsa da yapısal bir nedenle Hamilton çizgesi olabilir: çizgeyi kesmek zordur ve çizgede birbirinden kaçan büyük bir köşe kümesi yoktur. Chvátal ve Erdős iki sayıyı karşılaştırdı [@chvatal1972]. Bölüm 1'deki $\kappa(G)$ bağlantılılığı, bir ayırıcı kümenin en küçük büyüklüğüdür. D1'deki $\alpha(G)$ bağımsızlık sayısı ise bir [[independent-set|bağımsız kümenin]] en büyük büyüklüğüdür.

::: theorem thm:ham-chvatal-erdos (Chvátal ve Erdős) {lean="none: rests on Menger's theorem, which is not in Mathlib"}
$G$ çizgesinin $n \ge 3$ köşesi olsun. $\kappa(G) \ge \alpha(G)$ ise $G$ bir Hamilton çizgesidir.
:::

::: proof
$k = \kappa(G)$ yazalım. $\alpha(G) = 1$ ise $G = K_n$ olur ve bu bir Hamilton çizgesidir. Öyleyse $\alpha(G) \ge 2$ olsun. O zaman $k \ge 2$ olur ve $G$'nin bir döngüsü vardır. $C$ en uzun döngülerden biri olsun. @prop:kcon-dirac-cycle gereğince herhangi $k$ köşe ortak bir döngü üzerindedir, bu yüzden $C$'nin en az $k$ köşesi vardır.

Bir $x$ köşesinin $C$ üzerinde olmadığını varsayalım. Yelpaze lemması (@lem:kcon-fan) gereğince $x$'ten $V(C)$'ye giden, yalnızca $x$'i ortak kullanan ve $C$ ile yalnızca $u_1, \dots, u_k$ uç köşelerinde kesişen $k$ tane $P_1, \dots, P_k$ yolu vardır. $C$ boyunca bir yön seçelim ve $u_i^+$, $u_i$'den sonra gelen köşe olsun. Üç olgu göstereceğiz. Her biri, aksi hâlde $C$'den daha uzun bir döngü bulunacağını söyler.

1. Hiçbir $u_i^+$ bir $u_j$ uç köşesi değildir. Aksi hâlde $C$'nin $u_i u_j$ ayrıtını, $u_i$'den geriye doğru $x$'e giden $P_i$ yolu ve sonra ileriye doğru $u_j$'ye giden $P_j$ yolu ile değiştirin. Yeni döngü $x$'i de içerir.
2. Hiçbir $u_i^+$, $x$'e komşu değildir. Aksi hâlde $u_i u_i^+$ ayrıtını, $u_i$'den geriye doğru $x$'e giden $P_i$ yolu ve $x u_i^+$ ayrıtı ile değiştirin.
3. Hiçbir $u_i^+$ ve $u_j^+$ köşe ikilisi komşu değildir. Aksi hâlde şu döngüyü alın: $x$'ten $P_i$ boyunca $u_i$'ye, sonra $C$ boyunca $u_i$'den geriye doğru $u_j^+$'ya, $u_j^+ u_i^+$ ayrıtı, $C$ boyunca $u_i^+$'dan ileriye doğru $u_j$'ye ve $P_j$ boyunca geri $x$'e. Bu döngü $C$'nin her köşesini ve ayrıca $x$'i kullanır.

$u_i$ uç köşeleri birbirinden farklı olduğu için $u_1^+, \dots, u_k^+$ köşeleri de farklıdır ve hiçbiri $x$ değildir. 2. ve 3. olgular gereğince $\{x, u_1^+, \dots, u_k^+\}$ kümesi bağımsızdır. Bu kümenin $k + 1 > \alpha(G)$ köşesi vardır ve bu bir çelişkidir. Demek ki $C$ her köşeyi içerir.
:::

@fig:ham-chvatal-erdos içindeki resim üçüncü olguyu gösteriyor. Kesikli ayrıt, bir döngünün bir yelpaze yolu boyunca dışarı çıkmasına, $C$ çevresinde iki yönde de dolaşmasına ve başka bir yelpaze yolu boyunca geri dönmesine izin verirdi.

::: figure fig:ham-chvatal-erdos {fig=d3-ham-chvatal-erdos width=0.6}
$k = 3$ için @thm:ham-chvatal-erdos ispatı. $C$ döngüsü çemberdir ve $x$ onun dışında durur. Üç yelpaze yolu $x$'i $u_1, u_2, u_3$'e bağlar ve içi boş köşeler $C$ boyunca saat yönünde bir sonra gelenlerdir. Kesikli ayrıt olsaydı, $x$, $u_1$, $C$ boyunca geriye $u_2^+$, $u_1^+$, $C$ boyunca $u_2$, $x$ döngüsü $C$'den daha uzun olurdu.
:::

Teorem keskindir. $K_{k,k+1}$ çizgesinde $\kappa = k$ ve $\alpha = k + 1$'dir ve bu çizge bir Hamilton çizgesi değildir. Petersen çizgesinde $\kappa = 3$ ve $\alpha = 4$'tür. $K_{k,k}$ için iki sayı da $k$'dir ve teorem bir Hamilton döngüsü verir. Koşul dereceleri hiç dikkate almaz.

$K_1$ ile katılım, yollar için olan biçimi verir.

::: corollary cor:ham-path-chvatal-erdos (Yollar) {lean="none: rests on thm:ham-chvatal-erdos"}
$\kappa(G) \ge \alpha(G) - 1$ ise $G$ izlenebilirdir.
:::

::: proof
$G$'nin tek bir köşesi varsa izlenebilirdir. Aksi hâlde yeni köşesi $y$ olan $G' = G \vee K_1$ çizgesini alın. $y$ öbür bütün köşelere komşu olduğu için $G'$'nin her ayırıcı kümesi $y$'yi içerir ve $y$ çıkarıldıktan sonra $G$'yi ayırır. Bu yüzden $\kappa(G') \ge \kappa(G) + 1$ olur; bu, $G'$ tam çizge olduğunda da geçerlidir. $G'$'nin iki ya da daha çok köşeli bir bağımsız kümesi $y$'yi içermez, bu yüzden $\alpha(G') = \alpha(G)$ olur. Dolayısıyla $\kappa(G') \ge \alpha(G')$ olur ve $G'$'nin en az üç köşesi vardır. @thm:ham-chvatal-erdos gereğince $G'$ bir Hamilton çizgesidir ve @prop:ham-traceable ispatı tamamlar.
:::

`examples/D3/hamilton` içindeki test, @thm:ham-chvatal-erdos teoremini rastgele çizgeler üzerinde kontrol eder. $\kappa$'yı Bölüm 1'deki akış programıyla, $\alpha$'yı bir aramayla hesaplar ve $\kappa \ge \alpha$ olan 200'den fazla çizge bulur; bunların hepsi Hamilton çizgesidir.

::: check chk:ham-chvatal-erdos
1. $C_n$ döngüsü, $W_n$ tekerleği (bir $C_n$ döngüsü ve onun bütün köşelerine bağlı bir köşe) ve $Q_3$ küpü için $\kappa$ ve $\alpha$ değerlerini hesaplayın. Teorem hangilerine uygulanır?
2. İspattaki $u_i^+$ köşeleri neden $x$'ten farklıdır?
3. Petersen çizgesinin bir Hamilton yolu vardır. Bunu bu kısmın hangi önermesi gösterir?
:::
