---
title: Cebirsel bağlantılılık
source: content/D3-graph-theory/10-graphs-and-matrices/07-gmx-algebraic-connectivity.md
source_hash: "fe1584f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mu_1$ Laplace özdeğeri her zaman 0'dır ve ancak ve ancak $G$ bağlantılı ise $\mu_2 > 0$ olur. M. Fiedler, $\mu_2$'nin büyüklüğünün $G$'nin ne kadar iyi bağlandığını ölçtüğünü fark etti [@fiedler1973]. Onun özvektörü, çizgeyi ikiye kesmek için iyi bir yer bulur.

## İkinci Laplace özdeğeri

::: definition def:gmx-algebraic-connectivity (Cebirsel bağlantılılık)
$G$ çizgesinin **cebirsel bağlantılılık** (algebraic connectivity) değeri, ikinci en küçük Laplace özdeğeri olan $\mu_2$'dir. $G$'nin bir **Fiedler vektörü** (Fiedler vector), $L$'nin $\mu_2$ için özvektörüdür.
:::

::: lean def:gmx-algebraic-connectivity
:::

@thm:laplacian-components gereğince, $L$'nin 0 özdeğerinin katlılığı $G$'nin bileşen sayısıdır. Yani ancak ve ancak $G$ bağlantılı ise $\mu_2 > 0$ olur. $\mathbf{1}$ vektörü $\mu_1 = 0$ için bir özvektördür, bu yüzden $\mathbf{1}/\sqrt n$ vektörünü $L$'nin özvektörlerinden oluşan bir ortonormal tabanın ilk vektörü olarak alabiliriz. Diğerleri, $\mathbf{1}$'e ortogonal vektörlerin uzayını gerer. @eq:gmx-rayleigh-sum içindeki gibi, özdeğerlerin sırası ters çevrilerek şunu elde ederiz:
$$ \mu_2 = \min \left\{ \frac{\sum_{ij \in E} (x_i - x_j)^2}{\sum_i x_i^2} : \mathbf{x} \ne \mathbf{0}, \ \sum_i x_i = 0 \right\} , $$ {#eq:gmx-fiedler-min}
ve minimuma ancak ve ancak $\mathbf{x}$ bir Fiedler vektörü ise ulaşılır. $\mathbf{1}$'e ortogonal bir $\mathbf{x}$ vektörü köşeleri bir doğru üzerine yerleştirir. Ayrıtlar köşelerin dağılımına göre kısa olduğunda Rayleigh bölümü küçüktür.

$k$-düzenli bir çizge için $\mu_i = k - \lambda_i$ olduğundan, $\mu_2$'nin bazı değerleri @prop:gmx-spectra-examples sonucundan çıkar:

- $K_n$ için $\mu_2 = n$;
- $Q_d$ küpü ve Petersen çizgesi için $\mu_2 = 2$;
- $C_n$ döngü çizgesi için $\mu_2 = 2 - 2\cos(2\pi/n)$;
- $K_{1,n-1}$ yıldızının Laplace spektrumu $0$, katlılığı $n - 2$ olan $1$ ve $n$ sayılarıdır, dolayısıyla $\mu_2 = 1$.

$P_n$ yol çizgesi düzenli değildir. Laplace özdeğerleri $j = 0, \dots, n - 1$ için $2 - 2\cos(\pi j/n)$ sayılarıdır ve özvektörleri $x_v = \cos((2v - 1)\pi j/(2n))$ biçimindedir. Bunu kontrol etmek için $x_0 = x_1$ ve $x_{n+1} = x_n$ alın. O zaman bir uçtaki denklem, bir iç köşedeki denkleme dönüşür. Böylece $\mu_2(P_n) = 2 - 2\cos(\pi/n)$ olur ve bu yaklaşık $\pi^2/n^2$'dir.

## Cebirsel bağlantılılık ve köşe bağlantılılığı

::: theorem thm:gmx-fiedler (Fiedler sınırı) {lean="none: needs the algebraic connectivity and the vertex connectivity; the proof is long"}
$G$ tam çizge değilse $\mu_2 \le \kappa(G)$ olur.
:::

::: proof
$S$, $\kappa(G)$ köşeli bir ayırıcı küme olsun ve $V - S$ kümesini, aralarında hiç ayrıt bulunmayan boş olmayan iki kümeye, $X$ ve $Y$'ye ayıralım. $\mathbf{x}$ vektörü $X$ üzerinde $|Y|$, $Y$ üzerinde $-|X|$ ve $S$ üzerinde 0 olsun. O zaman $\sum_i x_i = |X||Y| - |Y||X| = 0$ olur. @eq:gmx-fiedler-min içinde paya yalnızca $X$'ten $S$'ye ve $Y$'den $S$'ye giden ayrıtlar katkı yapar. Bunların sayısı en çok sırasıyla $|X||S|$ ve $|Y||S|$ olduğundan
$$ \sum_{ij \in E} (x_i - x_j)^2 \le |S| \big( |X||Y|^2 + |Y||X|^2 \big) = |S| \sum_i x_i^2 . $$
:::

Whitney eşitsizliği (@thm:kcon-whitney-inequality) ile birlikte, tam olmayan her çizge için $\mu_2 \le \kappa \le \kappa' \le \delta$ olur. Yıldızda $\mu_2 = \kappa = 1$ olduğundan sınır kesindir. $C_n$ döngü çizgesinde $\kappa = 2$ ve $\mu_2 \to 0$ olduğundan, $\mu_2$, $\kappa$'dan çok daha küçük olabilir.

## Bir çizgeyi ikiye kesmek

Bir $X$ köşe kümesi için $e(X, \bar X)$, $X$'ten tümleyenine giden ayrıtların sayısı olsun. İzoperimetrik sayı şudur:
$$ h(G) = \min \left\{ \frac{e(X, \bar X)}{|X|} : 0 < |X| \le n/2 \right\} . $$
Küçük bir $h(G)$, büyük bir parçayı ayıran küçük bir kesim demektir, yani bir darboğazdır. $h(G)$ ile $\mu_2$'yi [ayrık Cheeger eşitsizliği]{.idx} karşılaştırır.

::: theorem thm:gmx-cheeger (Ayrık Cheeger eşitsizliği) {lean="none: the discrete Cheeger inequality is not in Mathlib; the proof is long"}
Her $G$ çizgesi için $\mu_2 \le 2h(G)$ olur. $G$ çizgesi $k$-düzenliyse $h(G) \le \sqrt{2k\mu_2}$ olur.
:::

Yalnızca ilk yarısını ispatlıyoruz. $X$ minimuma ulaşsın, $s = |X|$ olsun ve $\mathbf{x} = \mathbf{1}_X - \frac{s}{n}\mathbf{1}$ alalım. O zaman $\sum_i x_i = 0$ olur ve $x_i - x_j$, $X$'ten $\bar X$'e giden ayrıtlarda $\pm 1$, diğerlerinde 0'dır. Böylece @eq:gmx-fiedler-min şunu verir:
$$ \mu_2 \le \frac{e(X, \bar X)}{s(n - s)/n} \le \frac{2\,e(X, \bar X)}{s} = 2h(G) , $$
çünkü $n - s \ge n/2$. İkinci yarı daha zordur. Onu ispatsız veriyoruz ve D22 ona geri döner [@alon1986]. İkisi birlikte, bir çizgenin ancak ve ancak $\mu_2$ küçük değilse darboğazı olmadığını söyler. Derecesi sınırlı olan ve $\mu_2$ değeri 0'dan uzak kalan çizgelere [genişletici]{.idx} çizgeler denir.

İkinci yarının ispatı bir yöntem de verir. Köşeleri Fiedler vektöründeki elemanlarına göre sıralayın ve ilk $j$ köşeden oluşan $n - 1$ kümenin en iyisini $X$ olarak alın. Buna spektral bölümleme denir. @fig:gmx-fiedler bunu iki kümeli bir çizge üzerinde gösteriyor.

::: figure fig:gmx-fiedler {fig=d3-gmx-fiedler width=0.85}
Solda: yedişer köşeli iki kümesi olan ve iki ayrıtla birleşen bir çizge. Köşeler, Fiedler vektöründeki elemanlarının işaretine göre boyanmıştır. Sağda: Fiedler vektörünün sıralanmış elemanları. İşaret değişimi, yani sıralanmış elemanlardaki büyük sıçrama, kümeler arasındaki iki ayrıtı keser.
:::

::: check chk:gmx-algebraic-connectivity
1. $K_{1,3}$ çizgesinin $\mu_2$ değerini Laplace spektrumundan hesaplayın ve $\kappa$ ile karşılaştırın.
2. $n$ çift olan $P_n$ yol çizgesi için $h(P_n) \le 2/n$ olduğunu gösteren bir $X$ kümesi bulun. Bunu $\mu_2(P_n)$ ve @thm:gmx-cheeger teoreminin ilk yarısıyla karşılaştırın.
3. @thm:gmx-fiedler neden $K_n$ için geçerli değildir?
:::
