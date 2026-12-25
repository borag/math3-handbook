---
title: Çözümler
source: content/F9-forcing/07-chain-conditions/solutions.md
source_hash: "b488a02d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pcar-opening
1. $\{(3, 1), (5, 0)\}$ koşulu $\dot{g}(3) = 1$ ve $\dot{g}(5) = 0$ olmasını zorlar.
2. $\omega$'dan $2$'ye giden bütün fonksiyonları alın. Bunların her biri $\omega_1$'den $2$'ye giden sayılabilir bir kısmi fonksiyondur ve farklı iki tanesi en az bir $n$'de farklı değerler alır.
3. $\alpha$, $M$'de bir kardinal değilse, $M$'de bir $\beta < \alpha$'dan $\alpha$ üzerine örten bir fonksiyon vardır. Bu fonksiyon $M[G]$'de de bulunur.
:::

::: answer chk:pcar-chain-condition
1. Kısmi sıralı küme, @prop:pcar-small gereğince $\aleph_6$-cc'yi sağlar. Bu yüzden $\omega$ ve $\omega_6^M$'den başlayarak bütün kardinaller güvendedir. $\omega_1^M, \dots, \omega_5^M$ için büyüklük hiçbir şey söylemez.
2. Yalnızca madde 3'te, $\kappa = \theta$ için. $\theta$ tekilse, daha küçük kardinallerin bir supremumudur ve bu ispat onların kardinal kaldığını göstermez. O zaman bütün düzenli $\mu \ge \theta$ kardinalleri $\theta$'dan büyüktür ve onlar için ispat değişmez. Gerçekte $\theta$ da güvendedir: @exr:pcar-least-theta gereğince böyle bir kısmi sıralı küme, düzenli bir $\theta' < \theta$ için $\theta'$-cc'yi sağlar.
3. Bunlar $\omega$, $\omega_3^M$ ve $\omega_4^M$'dir. Kısmi sıralı kümenin $M$'deki büyüklüğü $\aleph_2$'dir, bu yüzden $\omega_3$-cc'yi sağlar ve $\omega_2^M$'yi sayılabilir yapar.
4. Kısmi sıralı küme sayılabilirdir, bu yüzden ccc'yi sağlar ve kardinaller iki modelde aynıdır. $\kappa = \omega_3$ ile @prop:pcar-power-bound gereğince $M[G]$'de $2^{\aleph_3} \le \aleph_0^{\aleph_3} = \aleph_4$ olur. O hâlde $2^{\aleph_3} = \aleph_4$.
:::

::: answer chk:pcar-delta-system
1. Kök boştur. Bütün $A_\delta$'lar aynı $A$ kümesiyse, $S'$'nün $A$'nın bütün elemanlarının üstünde durağan bir parçası vardır ve orada $A_\delta \cap \delta = A = R$ olur. Üst parçalar boştur.
2. $A_\delta \cap \delta$ kümesinin $\mu$ elemanı olabilir. Bu küme $\delta$'da sınırlı olmalıdır ve bunun için $\delta$'nın kofinalitesi $\mu$'den büyük olmalıdır. Kofinalitesi $\omega$ olan bir $\delta$'nın sonsuz bir alt kümesi $\delta$'da kofinal olabilir.
3. Burada $2^{<\omega_3} = 2^{\aleph_2} = \aleph_3$'tür. Bu yüzden sonuç $\omega_4$-cc'yi ve onunla birlikte bütün $\theta \ge \omega_4$ için $\theta$-cc'yi verir.
4. Hayır. $\alpha < \beta < \gamma$ için $A_\alpha \cap A_\beta = \alpha$ ve $A_\beta \cap A_\gamma = \beta$ olur. Demek ki bu kümelerin üçü bile bir Δ-sistemi oluşturmaz. $\kappa = \omega_1$ ve $\theta = \omega_1$ için lemma yanlıştır.
:::

::: answer chk:pcar-closed
1. $\aleph_\omega$ kardinali tekildir. $|p_n| = \aleph_n$ olan $p_0 \subseteq p_1 \subseteq \dots$ koşullarını alın. Bir alt sınır $\bigcup_n p_n$'yi içerir. Bu kümenin $\aleph_\omega$ elemanı vardır, bu yüzden bir alt sınır yoktur. Dizinin uzunluğu olan $\omega$, $\aleph_\omega$'dan küçüktür.
2. Hayır. Kısmi sıralı küme bir koşulun altında atomsuz olsaydı, alıştırma orada sayılamaz bir antizincir verirdi. Bu yüzden genişlemeleri ikişer ikişer bağdaşan $q$ koşulları yoğundur. O zaman, @exr:pcar-finite alıştırmasındaki gibi, her jenerik filtre $M$'dedir.
3. Varsayım $\lambda^{\aleph_2} = \lambda$'dır. @prop:cof-gch-powers gereğince bu, ancak ve ancak $\operatorname{cf} \lambda > \omega_2$ ise doğrudur. Bu yüzden $\aleph_3$, $\aleph_{\omega + 1}$ ve $\aleph_{\omega_3}$ onu sağlar. $\aleph_\omega$ ve $\aleph_{\omega_1}$ için sağlanmaz.
4. $\omega_1$'in alt kümelerini ekler. Bunların sayılabilir başlangıç parçalarının her biri $M$'dedir.
:::

::: answer chk:pcar-product
1. $\mathbb{Q}$ üzerindeki tek jenerik filtre $H = \{\mathbb{1}\}$'dir ve $M[H] = M$ olur. Teorem yeni bir şey söylemez: $G \times \{\mathbb{1}\}$ ancak ve ancak $G$ jenerik ise jeneriktir.
2. $d \in M[c_0]$ ise, $2$ modülüne göre $c_1(n) = d(n) - c_0(n)$ olur, yani $c_1 \in M[c_0]$. Ama $c_1$, $M[c_0]$ üzerinde bir Cohen gerçek sayısıdır, bu yüzden $M[c_0]$'da değildir.
3. Evet. Azalan bir ikililer dizisi, azalan iki dizi verir. Bunların $p$ ve $q$ alt sınırları $(p, q)$ alt sınırını verir.
4. Her koşulda $0$ ve $1$ değerlerini birbiriyle değiştirin. Bu, $\operatorname{Fn}(\omega, 2)$'nin $M$'de bulunan bir otomorfizmasıdır, bu yüzden $c'$, $M$ üzerinde bir Cohen gerçek sayısıdır. $M[c]$'dedir, bu yüzden $M[c]$ üzerinde bir Cohen gerçek sayısı değildir.
:::

::: answer chk:pcar-knaster
1. Sayılabilir bir kısmi sıralı kümenin sayılamaz alt kümesi yoktur, bu yüzden gösterilecek bir şey yoktur.
2. $t_1$ düğümü $u = t_0$'ın altında ya da ona eşit değildir, bu yüzden $i = 1$. $u_1$ düğümü $t_0$'ın üstündedir ve $t_0$ ile $t_1$ aynı düzeyin karşılaştırılamayan düğümleridir. Bu yüzden $t_1$ ve $u_1$ karşılaştırılamaz ve ikililer ikinci yerde bağdaşmaz.
3. Evet. $\operatorname{Fn}(\omega, 2)$ kısmi sıralı kümesi sayılabilirdir, bu yüzden Knaster özelliğine sahiptir ve $\mathbb{P}_T$ ccc'yi sağlar. @prop:pcar-knaster içindeki madde 1'i kullanın.
4. Evet. Kısmi sıralı küme ccc'yi sağlar, bu yüzden bütün kardinaller aynı kalır.
:::

::: answer chk:pcar-collapse
1. Burada $\kappa = \omega_2$ ve $\operatorname{cf} \omega_{\omega_1} = \omega_1 < \omega_2$'dir. Bu yüzden $\rho = \omega_{\omega_1 + 1}$. Kısmi sıralı küme, $\omega_3$'ten $\omega_{\omega_1 + 1}$'e kadar bütün kardinalleri yok eder.
2. $\operatorname{Fn}(\omega, \omega_4)^M$ kısmi sıralı kümesi. Büyüklüğü $\aleph_4$'tür, bu yüzden $\omega_5^M$'den başlayarak bütün kardinaller kalır ve $\omega_4^M$ sayılabilir olur.
3. Satır $0$ her koşulda boştur, çünkü $0$'ın altında ordinal yoktur. Satır $1$'de olabilecek tek değer $0$'dır.
4. $\omega_1^{M[G]} = \theta$ olur ve $\omega_2^{M[G]}$, $\theta$'nın $M$'deki ardıl kardinalidir.
:::

::: answer chk:pcar-proper
1. $X$'in sayılabilir bir elemanı $X$'in bir alt kümesidir. Bu yüzden her yoğun $D \in X$ kümesi için $D \cap X = D$ olur ve her koşul bir ana koşuldur.
2. Hayır. @exr:pcar-closed-antichain gereğince $p$'nin altında sayılamaz bir antizincir vardır. $\mathbb{P}$'nin, $p$'nin altında sayılamaz çoklukta elemanı olan bir maksimal $A \in X$ antizincirini alabiliriz. $D$, $A$'nın bir elemanının altındaki koşulların kümesi olsun. $D$ yoğundur ve $X$'tedir. $a \le p$ olan bir $a \in A \setminus X$ alın. Bir $d \in D \cap X$ elemanı, bir $a' \in A \cap X$'in altındadır ve $a' \perp a$'dır. Bu yüzden $a$, $D \cap X$'in hiçbir elemanıyla bağdaşmaz.
3. Madde 1'de, $\delta_X \in S$ olan bir $X$ alt modeli elde etmek için. $\delta_X$'lerin kümesi bir club içerir ve sınırsız bir kümenin bir club ile kesişimi boş olabilir.
4. Evet. $S$ bir club'dır, bu yüzden azalan bir koşullar dizisinin birleşimine supremumu eklenince bir alt sınır elde edilir. Demek ki $\mathbb{C}_S$ $\sigma$-kapalıdır ve @thm:pcar-proper gereğince hastır.
:::

::: answer chk:pcar-computing
1. $\gamma = 1$ seçimi. $R = \{0\}$ grubunda, üst parçaları $\{1\}$, $\{2\}$ ve $\{3\}$ olan $\{0, 1\}$, $\{0, 2\}$ ve $\{0, 3\}$ vardır. $\{1, 2\}$ kümesi $R = \emptyset$ grubundadır.
2. Üç kümenin hepsi, kökü $\{9\}$ olan bir Δ-sistemi oluşturur ve bulucu onu kaçırır. $\gamma = 0$ için bütün kümeler bir gruptadır ve $9$ noktasını paylaşır. $\gamma \ge 1$ için kümelerin ikisi ancak her ikisinin de $\gamma$'nın altında elemanı yoksa aynı gruptadır ve o zaman yine $9$'u paylaşırlar. Bu yüzden bulucu bir üyeli bir sistem verir.
3. Burada $\operatorname{cf} \omega_{\omega + 1} = \omega_{\omega + 1}$'dir, bu yüzden $\rho = \aleph_{\omega + 1}$. $\aleph_0$, $\aleph_1$ ve $\aleph_2$'nin adları değişmez. $\aleph_3$, $\aleph_4$, $\aleph_\omega$ ve $\aleph_{\omega + 1}$ kardinalleri kaybolur ve $\aleph_{\omega + 2}$, $\aleph_3$ olur.
:::

## Alıştırmalar

::: solution exr:pcar-finite
1. En büyük antizincirin büyüklüğü $8$'dir. Uzunluğu $3$ olan sekiz dizi ikişer ikişer bağdaşmaz. Herhangi bir antizincirde her diziyi, uzunluğu $3$ olan bir genişlemesiyle değiştirin. Farklı üyeler farklı genişlemeler alır, bu yüzden en çok $8$ üye vardır. Kısmi sıralı küme sonludur, bu yüzden bütün sonsuz $\theta$'lar için $\theta$-cc'yi sağlar.
2. Bir $p$'nin böyle bir genişlemesi olmadığını varsayalım. O zaman $p$'nin bağdaşmayan iki genişlemesi $r_0$ ve $p_1$ vardır. $p_1$ koşulunun bağdaşmayan iki genişlemesi $r_1$ ve $p_2$ vardır ve bu böyle sürer. $m < n$ için $r_n \le p_{m + 1} \perp r_m$ olur. Bu yüzden $\{r_0, r_1, \dots\}$ sonsuz bir antizincirdir ve $\mathbb{Q}$, $\omega$-cc'yi sağlamaz.
3. Madde 2'deki $q$ koşullarının kümesi $M$'dedir ve yoğundur. $q \in G$ bunlardan biri olsun. İddiamız $G = \{s : s \text{ şununla bağdaşır: } q\}$ eşitliğidir ve bu küme $M$'dedir. $s \in G$ ise $s$ ve $q$'nun ortak bir genişlemesi vardır. Tersine $r \le s$ ve $r \le q$ olsun. $t \le r$ ya da $t \perp r$ olan bütün $t$'lerin kümesi yoğundur, bu yüzden $G$'de böyle bir $t$ vardır. $t$ ve $q$'nun altında bir $t' \in G$ alın. O zaman $t'$ ve $r$'nin ikisi de $q$'nun genişlemesidir, bu yüzden bağdaşırlar. Dolayısıyla $t \perp r$ yanlıştır ve $t \le r \le s$ olur. O hâlde $s \in G$.
:::

::: solution exr:pcar-closed-antichain
$p_\emptyset$ herhangi bir koşul olsun. $p_s$ verilmişse, $p_{s0}$ ve $p_{s1}$, $p_s$'nin bağdaşmayan iki genişlemesi olsun. Bunlar vardır, çünkü $\mathbb{P}$ atomsuzdur. $x \in 2^\omega$ için $(p_{x \restriction n})_{n \in \omega}$ dizisi azalandır, bu yüzden bir $p_x$ alt sınırı vardır.

$x \ne y$ olsun ve $n$, $x(n) \ne y(n)$ olan ilk yer olsun. O zaman $p_x$ ve $p_y$, $p_{x \restriction n}$'nin bağdaşmayan iki genişlemesinin altındadır. Bu yüzden $p_x \perp p_y$. $\{p_x : x \in 2^\omega\}$ kümesi, büyüklüğü $2^{\aleph_0}$ olan bir antizincirdir. Bu sayılamazdır, bu yüzden $\mathbb{P}$ ccc'yi sağlamaz.
:::

::: solution exr:pcar-powers
$\mathbb{P}$ kısmi sıralı kümesinin $M$'deki büyüklüğü $\aleph_3$'tür, $\omega_2$-cc'yi sağlar ve bütün kardinaller korunur. @ex:pcar-aleph-three örneğinde $2^{\aleph_0} = \aleph_1$ ve $2^{\aleph_1} = \aleph_3$ olduğunu gördük.

- $\kappa = \omega_2$ için kısmi sıralı küme $\kappa^+$-cc'yi sağlar ve GCH altında $|\mathbb{P}|^{\aleph_2} = \aleph_3^{\aleph_2} = \aleph_3$ olur. @prop:pcar-power-bound gereğince $2^{\aleph_2} \le \aleph_3$. O hâlde $2^{\aleph_2} = \aleph_3$.
- $\kappa = \omega_3$ için $\aleph_3^{\aleph_3} = \aleph_4$ buluruz. O hâlde $2^{\aleph_3} = \aleph_4$.
- $\kappa = \omega_4$ için $\aleph_3^{\aleph_4} = \aleph_5$ buluruz. O hâlde $2^{\aleph_4} = \aleph_5$.

Demek ki $2^\mu = \mu^+$ eşitliği $\mu = \aleph_0, \aleph_2, \aleph_3, \aleph_4$ için doğrudur ve yalnızca $\mu = \aleph_1$ için yanlıştır.
:::

::: solution exr:pcar-countable-product
$\mathbb{P} \times \mathbb{Q}$ kümesi $M$'de sayılabilirdir, bu yüzden içindeki bütün antizincirler sayılabilirdir. Atomsuzdur: $p_0 \perp p_1$, $p$'nin genişlemeleriyse, $(p_0, q)$ ve $(p_1, q)$, $(p, q)$'nun bağdaşmayan genişlemeleridir.

@thm:fpos-countable-atomless gereğince $\omega^{<\omega}$'dan $\mathbb{P} \times \mathbb{Q}$ içine yoğun bir gömme vardır. $\operatorname{Fn}(\omega, 2)$ kısmi sıralı kümesi de sayılabilir ve atomsuzdur, bu yüzden $\omega^{<\omega}$'dan onun içine de yoğun bir gömme vardır. @prop:fnam-dense-embedding gereğince üç kısmi sıralı kümenin hepsi aynı jenerik genişlemelere sahiptir. @thm:pcar-product gereğince $M[G][H] = M[G \times H]$ olur. Bu, $\operatorname{Fn}(\omega, 2)$ üzerindeki bir jenerik filtreyle elde edilen bir genişlemedir, bu yüzden bir $c$ Cohen gerçek sayısı için $M[c]$'dir.
:::

::: solution exr:pcar-theta-necessary
$x, y, z$ birbirinden farklı olsun ve $A_x, A_y, A_z$'nin, kökü $R$ olan bir Δ-sistemi oluşturduğunu varsayalım. $x \ne y$ için $k$, $x(k) \ne y(k)$ olan ilk yer olsun. O zaman $A_x \cap A_y = \{x \restriction n : n \le k\}$ olur. Bu yüzden kök $k$'yi belirler ve $k$ üç ikilinin hepsi için aynıdır. O zaman $x(k)$, $y(k)$ ve $z(k)$, $\{0, 1\}$'in birbirinden farklı üç elemanıdır; bu bir çelişkidir.

En az $\aleph_2$ tane $A_x$ kümesi vardır ve her biri sayılabilirdir. Bu yüzden $\kappa = \omega_1$ ve $\theta = \omega_2$ için lemmanın sonucu geçerli değildir. Sağlanmayan varsayım $|\omega_1|^{\aleph_0} < \aleph_2$'dir.
:::

::: solution exr:pcar-suslin-branch
$\dot{b}$'nin bir ad olduğunu ve $p$'nin, $\dot{b}$'nin $\check{T}$'nin kofinal bir dalı olmasını zorladığını varsayalım. $M$'de çalışıyoruz.

*Farklı iki düğüm.* $q \le p$ olsun. Her $\alpha < \omega_1$ için, $q$'nun, $\dot{b}$'nin $\alpha$ düzeyindeki düğümünü karara bağlayan bütün genişlemelerinin aynı $b_\alpha$ düğümünü verdiğini varsayalım. $\alpha < \beta$ için $q$'nun bir genişlemesi her iki düğümü de karara bağlar, bu yüzden $b_\alpha <_T b_\beta$. O zaman $\{b_\alpha : \alpha < \omega_1\}$, $M$'de kofinal bir daldır; bu bir çelişkidir. Demek ki $q$'nun, aynı düzeyin farklı düğümlerinin $\dot{b}$'de olmasını zorlayan iki genişlemesi vardır.

*Bir koşullar ağacı.* $s \in 2^{<\omega}$ için $p_s \le p$ koşullarını, sayılabilir $\alpha_0 < \alpha_1 < \dots$ ordinallerini ve $t_s$ düğümlerini kurarız. $n$, $s$'nin uzunluğu olmak üzere, $p_s$ koşulu $t_s$'nin, $\dot{b}$'nin $\alpha_n$ düzeyindeki düğümü olmasını zorlar. Bunun $n$ uzunluğu için yapıldığını varsayalım. $2^n$ tane $p_s$ koşulunun her birinin, bir $\beta_s$ düzeyinde farklı düğümleri zorlayan iki genişlemesi vardır. $\alpha_{n + 1}$, $\alpha_n$'den ve bütün $\beta_s$'lerden büyük olsun. Bütün bu koşulları, $\alpha_{n + 1}$ düzeyindeki düğümü karara bağlayacak şekilde genişletin ve onlara $p_{s0}$ ve $p_{s1}$ deyin. O zaman $t_{s0} \ne t_{s1}$ olur, çünkü bu düğümler $\beta_s$ düzeyinin farklı düğümlerinin üstündedir.

*Fazla sayıda düğüm.* $\alpha = \sup_n \alpha_n < \omega_1$ olsun. $x \in 2^\omega$ için $q_x$, $p_{x \restriction n}$'lerin, $\dot{b}$'nin $\alpha$ düzeyindeki $u_x$ düğümünü de karara bağlayan bir alt sınırı olsun. O zaman $u_x$ bütün $t_{x \restriction n}$'lerin üstündedir. $x \ne y$ için $u_x \ne u_y$ buluruz. Bu yüzden $\alpha$ düzeyinin en az $2^{\aleph_0}$ düğümü vardır. Ama bu düzey sayılabilirdir; bu bir çelişkidir.

Bir Suslin ağacının sayılamaz zinciri yoktur, bu yüzden $M$'de kofinal dalı yoktur. Düzeyleri sayılabilir olan bir ağacın sayılamaz bir dalı kofinaldir.
:::

::: solution exr:pcar-sigma-stationary
$M$'de çalışıyoruz. $p$, $\dot{C}$'nin $\check{\omega}_1$'de bir club olmasını zorlasın. $p_0 = p$ ve $\gamma_0 = 0$ olsun. $p_\alpha$ ve $\gamma_\alpha$ verilmişken, $p_{\alpha + 1} \Vdash \check{\gamma}_{\alpha + 1} \in \dot{C}$ olacak şekilde $p_{\alpha + 1} \le p_\alpha$ ve $\gamma_{\alpha + 1} > \gamma_\alpha$ seçin. Bu mümkündür, çünkü $p_\alpha$, $\dot{C}$'nin sınırsız olmasını zorlar. Bir $\alpha < \omega_1$ limit ordinali için $p_\alpha$, $(p_\xi)_{\xi < \alpha}$'nın bir alt sınırı olsun ve $\gamma_\alpha = \sup_{\xi < \alpha} \gamma_\xi$ olsun. $p_\alpha$ koşulu, $\gamma_\alpha$'nın $\dot{C}$'nin elemanlarının bir limiti olmasını zorlar. Bu yüzden $p_\alpha \Vdash \check{\gamma}_\alpha \in \dot{C}$.

$\{\gamma_\alpha : 0 < \alpha < \omega_1 \text{ bir limit ordinal}\}$ kümesi $M$'de bir club'dır. Bu yüzden bir $\gamma_\alpha \in S$ elemanı vardır. O zaman $p_\alpha \le p$, $\dot{C} \cap \check{S} \ne \emptyset$ olmasını zorlar. Aynı kurmayla, $p$'nin her genişlemesinin altında da böyle bir koşul vardır. Bu yüzden $S$, $M[G]$'nin her club'ıyla kesişir. @thm:pcar-closed gereğince $\omega_1$ iki modelde aynıdır.
:::

::: solution exr:pcar-chain-union
$H$, $\mathbb{P} \in M$ üzerinde $M$'ye göre jenerik olmak üzere, $M[H]$'nin bütün $M_n$'leri içerdiğini varsayalım. $\mu$, $M$'nin $|\mathbb{P}| < \mu$ olan sayılamaz düzenli bir kardinali olsun. O zaman $\mathbb{P}$, $M$'de $\mu$-cc'yi sağlar. @thm:pcar-cc gereğince $\mu$ ordinali $M[H]$'nin bir kardinalidir ve orada sayılamazdır.

$\delta_n \ge \mu$ olan bir $n$ vardır. $G_n$'nin birleşimi, $\omega$'dan $\delta_n$ üzerine örten bir fonksiyondur ve $M_{n + 1} \subseteq M[H]$'dedir. Bu yüzden $\mu$, $M[H]$'de sayılabilirdir; bu bir çelişkidir.

Her $M_n$, ordinalleri $M$'ninkilerle aynı olan, ZFC'nin sayılabilir geçişken bir modelidir. Bu yüzden dizi, ZFC modellerinin bir zinciridir ve bir adımdaki hiçbir şey limitin erişilemez olduğunu göstermez.
:::

::: solution exr:pcar-no-amalgam
$D_0, D_1, \dots$, $\operatorname{Fn}(\omega, 2)$'nin $M$'deki bütün açık yoğun alt kümelerinin bir listesi olsun. Liste vardır, çünkü $M$ sayılabilirdir. $c$ ve $d$'yi gittikçe büyüyen sonlu kümeler üzerinde tanımlarız. $k_0 = 0$ olsun. $c$ ve $d$'nin $k = k_n$'nin altında tanımlandığını varsayalım.

- $c \restriction k$'yi, tanım kümesi bir $l \ge k$ ordinali olan $D_n$'deki bir koşula genişletin. Bu, $c$'yi $l$'nin altında tanımlar. $k \le i < l$ için $d(i) = 0$ olsun, $d(l) = 1$ olsun ve $c(l) = z(n)$ olsun; burada $z$, $2$'ye giden bir fonksiyon olarak okunur.
- $d \restriction (l + 1)$'i, tanım kümesi bir $m \ge l + 1$ ordinali olan $D_n$'deki bir koşula genişletin. Bu, $d$'yi $m$'nin altında tanımlar. $l + 1 \le i < m$ için $c(i) = 0$ olsun, $c(m) = 1$ ve $d(m) = 0$ olsun. $k_{n + 1} = m + 1$ olsun.

$c$'nin ve $d$'nin sonlu parçaları her $D_n$'de bulunur. Bu yüzden her ikisi de $M$ üzerinde Cohen gerçek sayısıdır.

ZFC'nin geçişken bir $N$ modelinin $c$ ve $d$'yi içerdiğini varsayalım. $N$'de $z$'yi yeniden buluruz. $k = k_n$ biliniyorsa, $l$, $k$'den başlayarak $d(l) = 1$ olan ilk yerdir ve $z(n) = c(l)$'dir. Sonra $m$, $l$'den sonra $c(m) = 1$ olan ilk yerdir ve $k_{n + 1} = m + 1$'dir. Bu yüzden $z \in N$. $z$, $\omega$'nın bir iyi sıralamasını kodlar ve @thm:absm-recursion gereğince bu iyi sıralamanın tipi $N$'dedir. Bu tip, $M$'de olmayan en küçük ordinaldir. Bu yüzden $N$'nin $M$'den daha çok ordinali vardır. Özel olarak $N$, $M$'nin bir jenerik genişlemesi değildir.
:::

::: solution exr:pcar-cohen-knaster
1. $C_n$'ler merkezli kümeler olmak üzere $\mathbb{P} = \bigcup_{n < \omega} C_n$ olsun ve $X \subseteq \mathbb{P}$ sayılamaz olsun. Bir $X \cap C_n$ sayılamazdır ve onun herhangi iki elemanı bağdaşır.
2. $\operatorname{Fn}(\omega, 2)$ kısmi sıralı kümesi sayılabilirdir ve her $\{p\}$ kümesi merkezlidir.
3. $(s_0, e_0), \dots, (s_{k - 1}, e_{k - 1})$, $s_i \in 2^{<\omega}$ ve $e_i \in 2$ olan ikililerin sonlu bir listesi olsun, öyle ki $N_{s_i}$ komşulukları ikişer ikişer ayrık olsun. $C$, her $x \in \operatorname{dom}(p)$ bir $N_{s_i}$'de olacak ve o zaman $p(x) = e_i$ olacak şekildeki bütün $p$ koşullarının kümesi olsun. $C$'deki bütün koşullar, $\bigcup_i N_{s_i}$ üzerindeki aynı fonksiyonun parçalarıdır. Bu yüzden bunların sonlu tanesinin birleşimi bir koşuldur ve $C$ merkezlidir.

   $p$ herhangi bir koşul olsun. Tanım kümesi $2^\omega$'nın sonlu bir alt kümesidir, bu yüzden noktalarının ikişer ikişer ayrık $N_s$ komşulukları vardır. $p$'nin değerleriyle, $C$ kümesi $p$'yi içeren bir liste elde ederiz. Böyle listeler yalnızca sayılabilir çokluktadır. Bu yüzden $\operatorname{Fn}(2^\omega, 2)$, sayılabilir çoklukta merkezli kümenin birleşimidir.
:::

::: solution exr:pcar-collapse-cohen
$\alpha = \omega \cdot \xi + k$ için $e(\alpha) \in \{0, 1\}$, $k$'nin paritesi olsun. $\operatorname{Fn}(\omega, \omega_1)$'in bir $p$ koşulu için $\bar{p} = e \circ p$ olsun. Bu, $\operatorname{Fn}(\omega, 2)$'nin bir koşuludur.

$D \in M$, $\operatorname{Fn}(\omega, 2)$'de yoğun olsun ve $D'$, $\bar{p} \in D$ olan $p$'lerin kümesi olsun. $D'$ $M$'dedir ve yoğundur: $p$ verilmişken, $d \supseteq \bar{p}$ olan bir $d \in D$ alın. $p'$, $n \in \operatorname{dom}(d) \setminus \operatorname{dom}(p)$ için $p'(n) = d(n)$ ile $p$'yi genişletsin. $e(0) = 0$ ve $e(1) = 1$ olduğundan $\bar{p}' = d$ olur. Bu yüzden $G$'nin, $\bar{p} \in D$ olan bir $p$ elemanı vardır ve $\bar{p}$, $c$'nin sonlu bir parçasıdır. O hâlde $c$, $M$ üzerinde bir Cohen gerçek sayısıdır.

Modeller farklıdır. ccc gereğince $\omega_1^M$, $M[c]$'de sayılamazdır ve $M[G]$'de sayılabilirdir.
:::

::: solution exr:pcar-levy-homogeneous
$p$ ve $q$ koşullar olsun. $\kappa$'nın bir $\pi$ permütasyonu için tanımımız şudur:
$$ i_\pi(p) = \{((\alpha, \pi(\xi)), \eta) : ((\alpha, \xi), \eta) \in p\} . $$
$\alpha$ satırındaki değerler $\alpha$ satırında kalır, bu yüzden $i_\pi(p)$ bir koşuldur. $i_\pi$ dönüşümü $\subseteq$ bağıntısını iki yönde de korur ve tersi $i_{\pi^{-1}}$'dir. Bu yüzden bir otomorfizmadır.

$a$, $\operatorname{dom}(p)$'deki ikinci koordinatların kümesi, $b$ de $q$ için aynısı olsun. Her ikisinin büyüklüğü $\kappa$'dan küçüktür. Bu yüzden $\kappa$'nın $\pi[a] \cap b = \emptyset$ olan bir $\pi$ permütasyonu vardır: büyüklüğü $|a|$ olan bir $b' \subseteq \kappa \setminus (a \cup b)$ seçin, $a$ ile $b'$'yü birbiriyle değiştirin ve bütün öbür noktaları sabit bırakın. O zaman $\operatorname{dom}(i_\pi(p))$ ve $\operatorname{dom}(q)$ ayrıktır. Bu yüzden $i_\pi(p) \cup q$ bir koşuldur ve $i_\pi(p)$ ile $q$ bağdaşır.
:::

::: solution exr:pcar-least-theta
$s = s(\mathbb{P})$ yazalım. Her antizincirin büyüklüğü $s$'den küçüktür ve her $\mu < s$ kardinali için büyüklüğü $\mu$ olan bir antizincir vardır. Aynısı $s(p)$ ve $p$'nin altındaki koşullar için de doğrudur. $q \le p$ ise $s(q) \le s(p)$ olur.

1. $p$ verilmiş olsun. $q \le p$'ler arasından $s(q)$'su en küçük olan birini alın. O zaman $q$'nun bütün genişlemelerinin sayısı aynıdır, bu yüzden $q$ kararlıdır. O hâlde $W$ antizinciri $\mathbb{P}$'nin maksimal bir antizinciridir ve $|W| < s$ olur.
2. *$s = \omega$ olsun.* Kararlılık gereğince bütün $q \le p$ için $s(q) = \omega$ olur, bu yüzden her $q \le p$'nin bağdaşmayan iki genişlemesi vardır. @exr:pcar-finite alıştırmasındaki gibi $p$'nin altında sonsuz bir antizincir elde ederiz. Bu, $s = \omega$ ile çelişir.

   *$s$ tekil olsun.* $\lambda = \operatorname{cf} s < s$ olsun ve $(s_i)_{i < \lambda}$, $s$'nin altında, supremumu $s$ olan kardinaller olsun. $\lambda < s(p)$ olduğundan, $p$'nin altında bir $\{q_i : i < \lambda\}$ antizinciri vardır. Kararlılık gereğince $s(q_i) = s > s_i$ olur. Bu yüzden $q_i$'nin altında büyüklüğü $s_i$ olan bir $A_i$ antizinciri vardır. $i \ne j$ için $A_i$'nin her elemanı $A_j$'nin her elemanıyla bağdaşmazdır. Bu yüzden $\bigcup_i A_i$, büyüklüğü $s$ olan bir antizincirdir. Bu bir çelişkidir.
3. $\nu$, $p \in W$ olan $s(p)$'lerin supremumu olsun. $A$ herhangi bir antizincir olsun. Her $a \in A$ en az bir $p \in W$ ile bağdaşır ve $a$ ile bu $p$'nin ortak bir $a'$ genişlemesini seçeriz. Farklı $a$'lar için $a'$'ler bağdaşmaz. Bu yüzden $A$'nın $s(p)$'den az elemanı $p$'ye aittir ve $|A| \le |W| \cdot \nu$ olur.

   *$s = \omega$ olsun.* O zaman $W$ sonludur ve bütün $s(p)$'ler sonludur. Bu yüzden bütün antizincirlerin büyüklüğü en çok $|W| \cdot \nu < \omega$'dır ve bu, $s = \omega$ ile çelişir.

   *$s$ tekil olsun.* $\nu < s$ ise $|W| \cdot \nu < s$ olur. $s$ kardinali bir limit kardinaldir, bu yüzden bir $\mu < s$ bu çarpımdan büyüktür ve büyüklüğü $\mu$ olan bir antizincir yoktur. Bu bir çelişkidir. O hâlde $\nu = s$. $\lambda$ ve $(s_i)_{i < \lambda}$ madde 2'deki gibi olsun. Özyinelemeyle, $s(p_i) > s_i$ olan farklı $p_i \in W$'ler seçin. Bu mümkündür: $j < i$ için $s(p_j)$ sayıları, $s$'nin altında, $\lambda = \operatorname{cf} s$'den az sayıdadır, bu yüzden $s$'nin altında bir sınırları vardır. Her $p_i$'nin altında büyüklüğü $s_i$ olan bir antizincir alın. Birleşim, büyüklüğü $s$ olan bir antizincirdir; bu bir çelişkidir.
:::

::: solution exr:pcar-shooting-complement
1. $\delta = \delta_X \notin S$ olsun ve $q$'nun $X$ için bir ana koşul olduğunu varsayalım. $\max r > \delta$ olan bir $r \le q$ alın. $\beta < \delta$ olsun. $E_\beta = \{c : \max c > \beta\}$ kümesi yoğundur ve $X$'tedir. Bu yüzden $r$ ile bağdaşan bir $d \in E_\beta \cap X$ vardır. $d$ ve $r$'den biri öbürünün bir başlangıç parçasıdır. $d \in X$ olduğundan $\max d \in X \cap \omega_1 = \delta$ olur. Bu yüzden $d$, $r$'nin bir başlangıç parçasıdır ve $\max d$, $r$'nin $\beta < \max d < \delta$ olan bir elemanıdır. Bu, her $\beta < \delta$ için böyledir. Bu yüzden $\delta$, kapalı $r$ kümesinin bir yığılma noktasıdır ve $\delta \in r \subseteq S$ olur. Bu bir çelişkidir.
2. $S' \subseteq S$, $M$'de durağan olsun ve $p$, $\dot{C}'$'nün bir club olmasını zorlasın. $E$'yi @thm:pcar-proper ispatının madde 3'ündeki gibi, bu kez $\mathbb{C}_S$ ve $\dot{C}'$ için alın. $S'$ durağan olduğundan, $S, \mathbb{C}_S, p, E \in X$ ve $\delta_X \in S'$ olan sayılabilir bir $X \preccurlyeq H(\theta)$ vardır. $D_0, D_1, \dots$, $X$'teki yoğun kümelerin bir listesi olsun. @thm:pcar-club-shooting ispatındaki gibi, $X$'te, $p_{n + 1} \in D_n$ olan ve maksimumları $\delta_X$'e yakınsayan azalan bir $p = p_0 \ge p_1 \ge \dots$ dizisi vardır. Bu dizinin birleşimi, $\delta_X \in S$ ile birlikte bir $q$ koşuludur. $q$, her $n$ için $D_n \cap X$'in bir elemanının altındadır, bu yüzden bir ana koşuldur. @thm:pcar-proper ispatının sonu $q \Vdash \check{\delta}_X \in \dot{C}'$ olduğunu gösterir. Bu yüzden $q$, $\dot{C}'$'nün $S'$ ile kesişmesini zorlar.
3. $S' \cap S$, $M$'de durağansa, madde 2 gereğince $M[G]$'de durağandır ve $S'$ de öyledir. Değilse, bir $E \in M$ club'ı $S' \cap S$ ile kesişmez. $M[G]$'de $E \cap C$ kümesi bir club'dır ve $C \subseteq S$'dir. Bu yüzden $E \cap C$, $S'$ ile kesişmez ve $S'$ durağan değildir.
:::

::: solution exr:pcar-sigma-size
*Büyük antizincirler.* $r \in \mathbb{P}$ olsun. $r$'nin altındaki koşullar atomsuz, $\sigma$-kapalı bir kısmi sıralı küme oluşturur. @exr:pcar-closed-antichain ve CH gereğince $r$'nin altında büyüklüğü $\aleph_1$ olan bir antizincir vardır.

*Gömme.* $i(\emptyset) = \mathbb{1}$ olsun. $\alpha < \omega_1$ olsun, $s: \alpha \to \omega_1$ olsun ve $i$, $\beta \le \alpha$ olan bütün $s \restriction \beta \in \mathbb{T}$'ler üzerinde, daha uzun fonksiyonların değerleri daha güçlü olacak şekilde tanımlanmış olsun. $L_s$, bütün bu değerlerin altında olan koşulların kümesi olsun. Boş değildir, çünkü $\mathbb{P}$ $\sigma$-kapalıdır. Açıktır. $D_s$, $q \le p_\alpha$ ya da $q \perp p_\alpha$ olan $q \in L_s$'lerin kümesi olsun. $L_s$'nin her elemanının $D_s$'de bir genişlemesi vardır ve $D_s$ açıktır. Bu yüzden $D_s$, büyüklüğü $\aleph_1$ olan bir antizincir içerir ve onu $L_s$'nin maksimal bir $A_s \subseteq D_s$ antizincirine genişletiriz. Bunun büyüklüğü $\aleph_1$'dir, çünkü $|\mathbb{P}| = \aleph_1$. $\xi \mapsto i(s \cup \{(\alpha, \xi)\})$, $\omega_1$'den $A_s$ üzerine birebir örten bir dönüşüm olsun. Bu, özyinelemeyle $i$'yi $\mathbb{T}$'nin tamamında tanımlar.

*Sıralama ve bağdaşmazlık.* $t \supseteq s$ ise $i(t) \le i(s)$ olur. $t$ ve $t'$ bağdaşmıyorsa, $\alpha$ farklı oldukları ilk yer olsun ve $s = t \restriction \alpha$ olsun. O zaman $i(t)$ ve $i(t')$, $A_s$'nin farklı iki elemanının altındadır. Bu yüzden $i(t) \perp i(t')$.

*Yoğunluk.* $r \in \mathbb{P}$ olsun ve $\alpha < \omega_1$, $p_\alpha = r$ olacak şekilde olsun. Bir $t: \alpha + 1 \to \omega_1$ fonksiyonu ve $r$'nin altında, $r_\beta \le i(t \restriction (\beta + 1))$ olan azalan bir $(r_\beta)_{\beta \le \alpha}$ dizisi kurarız. Bunun $\beta$'nın altında yapıldığını varsayalım. $r'$, $r$'nin ve $\eta < \beta$ olan bütün $r_\eta$'ların bir alt sınırı olsun. O zaman $r' \in L_{t \restriction \beta}$. $A_{t \restriction \beta}$ maksimal olduğundan $r'$ onun elemanlarından biriyle bağdaşır. Bu eleman $t(\beta)$'yı verir ve $r_\beta$ ortak bir genişlemedir. Sonunda $r_\alpha$, $i(t)$'nin altında ve $p_\alpha$'nın altındadır. $D_{t \restriction \alpha}$'nın seçimi gereğince $i(t)$ koşulu ya $p_\alpha$'nın altındadır ya da onunla bağdaşmaz. O hâlde $i(t) \le p_\alpha = r$.

*Son.* Demek ki $i$ yoğun bir gömmedir. $\operatorname{Fn}(\omega_1, 2, \omega_1)$ kısmi sıralı kümesi atomsuz ve $\sigma$-kapalıdır ve büyüklüğü $\aleph_1^{\aleph_0} = 2^{\aleph_0} = \aleph_1$'dir. Bu yüzden $\mathbb{T}$'den onun içine de yoğun bir gömme vardır. @thm:fpos-completion gereğince üç tamlama izomorftur.

CH, $\operatorname{Fn}(\omega_1, 2, \omega_1)$'in büyüklüğünün $\aleph_1$ olduğunu ve antizincirlerin doğru büyüklükte olduğunu verir. Gerçekte CH öbür varsayımlardan çıkar: $\mathbb{P}$'nin büyüklüğü $2^{\aleph_0}$ olan bir antizinciri ve yalnızca $\aleph_1$ elemanı vardır.
:::

::: solution exr:pcar-not-proper
1. $T$ kümesi $\omega_2$'de durağandır, bu yüzden sınırsızdır. $c$ verilmişken, $s > \beta$ ve $s > \max c$ olan bir $s \in T$ alın. O zaman $c \cup \{s\}$, $c$'nin kümedeki bir genişlemesidir.
2. $H(\theta)$'nın büyüklüğü $\aleph_1$ olan elemanter alt modellerinden, $T, \mathbb{P} \in N_0$, $\omega_1 \subseteq N_0$ ve $\xi \in N_{\xi + 1}$ olan, sürekli ve artan bir $(N_\xi)_{\xi < \omega_2}$ zinciri kurun. $\alpha \in N_\xi \cap \omega_2$ için $N_\xi$'de $\omega_1$'den $\alpha + 1$ üzerine örten bir fonksiyon vardır. Bu yüzden $\alpha \subseteq N_\xi$ olur ve $\delta_\xi = N_\xi \cap \omega_2$, $\omega_2$'nin altında bir ordinaldir. Bütün $\delta_\xi$'lerin kümesi $\omega_2$'de bir club'dır. Bu yüzden bir $\delta_\xi$, $T'$'dedir ve $N = N_\xi$ ile $\delta = \delta_\xi$ alırız.

   $\operatorname{cf} \delta = \omega$ olur. Bu yüzden $\delta$'da kofinal olan sayılabilir bir $a \subseteq \delta$ kümesi vardır. @thm:lsk-downward gereğince $T, \mathbb{P} \in X$ ve $a \subseteq X$ olan sayılabilir bir $X \preccurlyeq N$ vardır. O zaman $\sup(X \cap \omega_2) = \delta$ ve $X \preccurlyeq H(\theta)$ olur.

   $q$'nun $X$ için bir ana koşul olduğunu varsayalım. $\max r > \delta$ olan bir $r \le q$ alın. $\beta \in X \cap \omega_2$ için madde 1'deki küme $X$'tedir. Bu yüzden onun, $r$ ile bağdaşan bir $d \in X$ elemanı vardır ve $\beta < \max d < \delta$ olur. O hâlde $d$, $r$'nin bir başlangıç parçasıdır ve $\max d \in r$. Bu, $\delta$'nın kofinal bir alt kümesindeki bütün $\beta$'lar için böyledir. $r$ kapalı olduğundan $\delta \in r \subseteq T$ olur. Ama $\delta \in T'$ ve $T \cap T' = \emptyset$'dir. Bu bir çelişkidir.
3. $E = \{(r, \beta, \gamma) : r \le p, \ \beta < \gamma < \omega_1, \ r \Vdash \check{\gamma} \in \dot{C}\}$ olsun. Madde 2'deki gibi, büyüklüğü $\aleph_1$ olan ve $T, \mathbb{P}, p, E \in N$, $\omega_1 \subseteq N$ ve $\delta = N \cap \omega_2 \in T$ koşullarını sağlayan bir $N \preccurlyeq H(\theta)$ vardır. $(X_\xi)_{\xi < \omega_1}$, alıştırmadaki gibi, birleşimi $N$ olan bir zincir olsun, öyle ki $X_0$, $T, \mathbb{P}, p, E$'yi ve $\delta$'nın kofinal bir alt kümesini içersin. $X_\xi \cap \omega_1$ ordinalleri sürekli ve artan bir dizi oluşturur ve bu dizinin supremumu $\omega_1$'dir. Bu yüzden bir club'daki bütün $\xi$'ler için $X_\xi \cap \omega_1 = \xi$ olur ve $\xi \in S$ alabiliriz. $X = X_\xi$ olsun.

   $D_0, D_1, \dots$, $\mathbb{P}$'nin $X$'teki yoğun kümelerinin bir listesi olsun. $X$'te, $p_{n + 1} \in D_n$ olan $p = p_0 \ge p_1 \ge \dots$ seçin. $\beta \in X \cap \omega_2$ olan madde 1'deki kümeler listededir. Bu yüzden $\max p_n$ maksimumları $\sup(X \cap \omega_2) = \delta$'ya yakınsar. $q = \bigcup_n p_n \cup \{\delta\}$ olsun. $\delta \in T$ olduğundan bu, $T$'nin en büyük elemanı $\delta$ olan sayılabilir kapalı bir alt kümesidir. Bu yüzden $q$, $p$'nin altında bir koşuldur ve $X$ için bir ana koşuldur. @thm:pcar-proper ispatının madde 3'ündeki gibi $q \Vdash \check{\xi} \in \dot{C}$ olur. Bu yüzden $q$, $\dot{C}$'nin $S$ ile kesişmesini zorlar.
4. Madde 2 gereğince kısmi sıralı küme has değildir. Madde 3 gereğince $\omega_1$'in durağan alt kümelerini korur. $\omega_1$'i de korur. Bunun için $p$, $\dot{f}$'nin $\check{\omega}$'dan $\check{\omega}_1$'e giden bir fonksiyon olmasını zorlasın. Madde 3'ü $E' = \{(r, n, \gamma) : r \le p, \ r \Vdash \dot{f}(\check{n}) = \check{\gamma}\}$ ile yapın. $q$ koşulu, $\dot{f}$'nin bütün değerlerinin $X \cap \omega_1$'de olmasını zorlar, bu yüzden $\dot{f}$ örten değildir. [@fengjech1998] makalesi, bu türden bir kısmi sıralı kümenin durağan kümeleri ne zaman koruduğunu inceler.
:::

::: solution exr:pcar-seven
Kökün iki elemanı varsa, üyelerin öbür elemanları kalan beş noktanın farklı noktalarıdır. Bu yüzden en çok $5$ üye vardır ve $\{0, 1, 2\}, \{0, 1, 3\}, \dots, \{0, 1, 6\}$ bir örnektir. Kökün bir elemanı varsa, üyeler kalan altı noktadan ayrık ikililer kullanır. Bu yüzden en çok $3$ üye vardır, örneğin $\{0, 1, 2\}, \{0, 3, 4\}, \{0, 5, 6\}$. Kök boşsa, üyeler yedi noktadan alınan ayrık üçlülerdir, bu yüzden en çok $2$ üye vardır.

`examples/F9/chains` içindeki `WithRoot` fonksiyonu bu üç sayıyı doğrular ve `Largest` $5$ verir. @alg:pcar-delta da beş üye bulur: $\gamma = 2$ için $R = \{0, 1\}$ grubunda üst parçaları farklı olan beş küme vardır.
:::

::: solution exr:pcar-lean
```lean
import Mathlib.SetTheory.Cardinal.Regular

open Ordinal

example (F : ℕ → Set Ordinal) (hF : ∀ n, (F n).Countable)
    (h : ∀ n, ∀ β ∈ F n, β < ω_ 1) :
    ∃ γ < ω_ 1, ∀ β ∈ ⋃ n, F n, β ≤ γ := by
  have hU : Countable (⋃ n, F n) := (Set.countable_iUnion hF).to_subtype
  have hlt : ∀ x : ⋃ n, F n, (x : Ordinal) < ω_ 1 := by
    rintro ⟨β, hβ⟩
    obtain ⟨n, hn⟩ := Set.mem_iUnion.1 hβ
    exact h n β hn
  refine ⟨⨆ x : ⋃ n, F n, (x : Ordinal), Ordinal.iSup_lt_omega_one hlt, ?_⟩
  intro β hβ
  exact Ordinal.le_iSup (fun x : ⋃ n, F n ↦ (x : Ordinal)) ⟨β, hβ⟩
```

$F_n$ kümeleri alıştırmadaki sayılabilir kümelerdir ve `h` varsayımı bunların $\omega_1$'in alt kümeleri olduğunu söyler. Birleşim, `Set.countable_iUnion` gereğince sayılabilirdir. $\gamma$ sınırı, birleşimin elemanlarının supremumudur. `Ordinal.iSup_lt_omega_one` lemması, sayılabilir ordinallerin sayılabilir bir supremumunun sayılabilir olduğunu söyler, bu yüzden $\gamma < \omega_1$. Bu lemma, ispatın $\omega_1$'in düzenli olduğunu kullandığı yerdir. `Ordinal.le_iSup` lemması son iddiayı verir.
:::
