---
title: "Kutular için A ve B teoremleri"
source: content/N15-several-complex-variables/10-stein-manifolds/06-stei-box.md
source_hash: "bbb04ad9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cartan'ın iki teoremini de önce $\mathbb{C}^m$'de kapalı bir $K$ kutusunun yakınında ispatlarız. Tümevarım, $K$'nin gerçek bir kutu olarak boyutu üzerinden yapılır. Bu mümkündür, çünkü $K$'nin uzunluğu $0$ olan kenarları olabilir. $0$ boyutlu bir kutu bir noktadır ve bir noktanın yakınında koherent bir demetin, tanım gereğince, sonlu sayıda üreteci vardır.

## Kompakt bir kümenin yakınında kohomoloji

$K$, bir Hausdorff uzayında kompakt bir küme ve $\mathcal{F}$, $K$'nin bir komşuluğu üzerinde bir değişmeli grup demeti olsun. $\mathcal{F}$'nin tanımlı olduğu açık $U \supseteq K$ kümeleri yönlendirilmiş bir sistem oluşturur ve şunu koyarız:
$$ H^q(K, \mathcal{F}) = \operatorname{colim}_{U \supseteq K} H^q(U, \mathcal{F}) . $$ {#eq:stei-colimit}
Demek ki $H^0(K, \mathcal{F})$'nin bir elemanı $K$'nin bir komşuluğu üzerinde bir kesittir ve iki kesit, daha küçük bir komşulukta uyuşuyorsa eşittir. $H^q(K, \mathcal{F})$'deki bir sınıf, $K$'nin bir komşuluğu üzerinde $0$ ise $0$'dır. Filtreli bir kolimit tamlığı koruduğundan (@prop:lexh-filtered) $K$ yakınında demetlerin bir kısa tam dizisi bu grupların bir uzun tam dizisini verir. Bu bölümde $H^q(K, \mathcal{F})$ her zaman bu kolimit anlamına gelir ve $K$ uzayının kendisinin kohomolojisine ihtiyacımız yoktur.

::: lemma lem:stei-near (Kompakt kümelerin yakınında Mayer-Vietoris) {lean="none: rests on sheaf cohomology of a topological space, which Mathlib does not have in this form"}
$K'$ ve $K''$, bir Hausdorff uzayında kompakt kümeler ve $\mathcal{F}$, $K' \cup K''$ yakınında bir değişmeli grup demeti olsun. Şu uzun tam dizi vardır:
$$ \cdots \to H^{q - 1}(K' \cap K'', \mathcal{F}) \to H^q(K' \cup K'', \mathcal{F}) \to H^q(K', \mathcal{F}) \oplus H^q(K'', \mathcal{F}) \to H^q(K' \cap K'', \mathcal{F}) \to \cdots . $$ {#eq:stei-near}
İkinci dönüşüm iki kısıtlamayla, üçüncüsü bunların farkıyla verilir.
:::

::: proof
Bu ispattaki bütün açık kümeler, $\mathcal{F}$'nin verildiği açık kümenin içindedir. $U' \supseteq K'$ ve $U'' \supseteq K''$ açık olsun. @thm:drvf-mayer-vietoris gereğince $U' \cup U''$, $U'$, $U''$ ve $U' \cap U''$ için böyle bir dizi vardır. Bütün $(U', U'')$ ikilileri üzerinden kolimiti alın. @prop:lexh-filtered gereğince bu tamdır. $U' = U''$'ye izin verildiğinden $U' \cup U''$ kümeleri $K' \cup K''$'nin bütün komşuluklarıdır. Geriye her açık $W \supseteq K' \cap K''$'nin, bir ikili için $U' \cap U''$'yi içerdiğini görmek kalır. $K' \setminus W$ ve $K'' \setminus W$ kümeleri kompakt ve ayrıktır. Demek ki ayrık açık $V'$ ve $V''$ komşulukları vardır. $U' = W \cup V'$ ve $U'' = W \cup V''$ koyun. O zaman $U' \cap U'' = W$'dir.
:::

## Boyut dereceyi sınırlar

Kapalı bir kutunun *boyutu*, uzunluğu pozitif olan kenarlarının sayısıdır. $\mathbb{C}^m$'de en çok $2m$'dir.

::: lemma lem:stei-slices (Bir kutunun dilimleri) {lean="none: rests on lem:stei-near"}
$K$, $d$ boyutlu kapalı bir kutu olsun.

1. $\mathcal{F}$, $K$ yakınında bir değişmeli grup demeti olsun. O zaman $q > d$ için $H^q(K, \mathcal{F}) = 0$'dır.
2. $M$ bir değişmeli grup olsun. O zaman, sapları $M$ olan sabit demet için, bütün $q \ge 1$'lerde $H^q(K, M) = 0$'dır.
:::

::: proof
$d$ üzerinden tümevarım kullanırız. $d = 0$ ise $K$ bir noktadır ve pozitif dereceli her sınıf @prop:drvf-locally-zero gereğince bu noktanın yakınında $0$'dır. $d \ge 1$ olsun ve $x$, $K$ üzerindeki $[a, b]$ aralığı $a < b$ olan bir gerçek koordinat olsun. $\alpha \in H^q(K, \mathcal{F})$ olsun; 1. maddede $q > d$, 2. maddede $q \ge 1$'dir.

$t \in [a, b]$ için $K_t = \{x = t\} \cap K$ olsun; bu, $d - 1$ boyutlu bir kutudur. Tümevarım gereğince $\alpha$, $K_t$ yakınında $0$'dır. Bu, 1. maddede $q > d - 1$ olduğundan geçerlidir. Kompakt $K_t$ kümesinin bir komşuluğu, bir $\delta_t > 0$ için, $K$'nin $|x - t| < \delta_t$ olan bütün noktalarını içerir. Bu açık aralıkların sonlu sayıdası $[a, b]$'yi örter. Demek ki $\alpha$, @fig:stei-slices içindeki gibi, her $S_j = \{t_{j - 1} \le x \le t_j\} \cap K$ levhasının yakınında $0$ olacak biçimde $a = t_0 < t_1 < \dots < t_k = b$ sayıları vardır.

$L_j = S_1 \cup \dots \cup S_j$ olsun. $\alpha$'nın $L_j$ yakınında $0$ olduğunu $j$ üzerinden tümevarımla gösteririz. $j = 1$ için bunu biliyoruz. $j \ge 2$ olsun. $L_j = L_{j - 1} \cup S_j$ ve $t = t_{j - 1}$ ile $L_{j - 1} \cap S_j = K_t$'dir. @lem:stei-near gereğince
$$ H^{q - 1}(L_{j - 1}, \mathcal{F}) \oplus H^{q - 1}(S_j, \mathcal{F}) \to H^{q - 1}(K_t, \mathcal{F}) \to H^q(L_j, \mathcal{F}) \to H^q(L_{j - 1}, \mathcal{F}) \oplus H^q(S_j, \mathcal{F}) $$
dizisi tamdır. $\alpha$'nın $H^q(L_j, \mathcal{F})$'deki sınıfı sağda $0$'a gider. Demek ki ilk dönüşümün örten olması yeterlidir. 1\. maddede $q - 1 > d - 1$ olduğundan hedefi $0$'dır. 2\. maddede $q \ge 2$ için hedef $0$'dır. $q = 1$ için hedef $H^0(K_t, M)$'dir. $K_t$ bağlantılı olduğundan $K_t$ yakınında yerel sabit bir fonksiyon $K_t$ yakınında sabittir ve bir sabit $S_j$'ye genişler. Demek ki ilk dönüşüm örtendir. $j = k$ için $\alpha = 0$ elde ederiz.
:::

::: figure fig:stei-slices {fig=n15-stei-slices width=1.0 panels=2}
Boyut üzerinden tümevarım. Solda: her $K_t$ diliminin yakınında iddia bilinmektedir ve dilimin çevresindeki bir levha üzerinde geçerlidir. Sağda: sonlu sayıda levha kutuyu örter ve komşu iki levha, boyutu daha küçük olan bir dilimde kesişir.
:::

## İki teorem

$\mathcal{F}$, kapalı bir $K \subseteq \mathbb{C}^m$ kutusunun bir komşuluğu üzerinde koherent bir demet olsun. $s_1, \dots, s_p$ kesitleri, $K$'nin bir komşuluğunun her $x$ noktasında $\mathcal{F}_x$ sapını üretiyorsa $\mathcal{F}$'yi $K$ yakınında *ürettiklerini* söyleriz. @lem:ochr-near gereğince bunu $x \in K$ için bilmek yeterlidir.

::: theorem thm:stei-box (Kutular için A ve B teoremleri) {lean="none: Mathlib has no coherent analytic sheaves"}
$\mathcal{F}$, kapalı bir $K \subseteq \mathbb{C}^m$ kutusunun yakınında koherent bir demet olsun.

1. $K$ yakınında sonlu sayıda kesit $\mathcal{F}$'yi $K$ yakınında üretir.
2. Bütün $q \ge 1$'ler için $H^q(K, \mathcal{F}) = 0$'dır.
3. $s_1, \dots, s_p$, $\mathcal{F}$'yi $K$ yakınında üretsin. O zaman $\mathcal{F}$'nin $K$ yakınındaki her $s$ kesiti, $K$ yakınında holomorf $c_i$ fonksiyonlarıyla, $K$ yakınında $s = \sum_i c_is_i$ biçimindedir.
:::

::: proof
Planda dört adım vardır.

1. Boyutu en çok $d$ olan bütün kapalı kutular için $A_d$ 1. madde, $B_d$ 2. madde olsun.
2. $A_0$, koherent demetin tanımı gereğince geçerlidir, $B_0$ ise @lem:stei-slices lemmasıdır.
3. $A_{d - 1}$ ve $B_{d - 1}$, $A_d$'yi verir: ince levhalar üzerinde üreteçler bulur ve bunları Cartan lemmasıyla yapıştırırız.
4. $A_d$, $B_d$'yi verir: $\mathcal{O}^p$ ile bir çözülüm soruyu $q$ derecesinden $q + 1$ derecesine taşır.

*2\. maddeden 3. madde.* $B_d$ geçerli ve $K$'nin boyutu $d$ olsun. $s_i$'ler $K$ yakınında örten bir $\mathcal{O}^p \to \mathcal{F}$ dönüşümü tanımlar. Bunun $\mathcal{R}$ çekirdeği @cor:ochr-calculus gereğince koherenttir. $0 \to \mathcal{R} \to \mathcal{O}^p \to \mathcal{F} \to 0$ dizisi şu tam diziyi verir:
$$ H^0(K, \mathcal{O}^p) \to H^0(K, \mathcal{F}) \to H^1(K, \mathcal{R}) = 0 . $$ {#eq:stei-lift}
Demek ki $K$ yakınındaki her kesit bir $(c_1, \dots, c_p)$ sıralı listesinden gelir.

*Planın 3. adımı.* $d \ge 1$ ve $K$'nin boyutu $d$ olsun. $K$'yi @lem:stei-slices lemmasının ispatındaki gibi bir $x$ koordinatıyla keseriz. $A_{d - 1}$ gereğince her $K_t$ diliminin yakınında üreteçler vardır, dolayısıyla bunlar dilimin çevresindeki bir levhanın yakınında üretir. Buna göre her birinin yakınında üreteçler bulunan $S_1, \dots, S_k$ levhalarını elde ederiz. $L_j = S_1 \cup \dots \cup S_j$ olsun. Sonlu sayıda kesitin $L_j$ yakınında ürettiğini $j$ üzerinden tümevarımla gösteririz. $j = k$ için bu $A_d$'dir.

$s' = (s'_1, \dots, s'_p)$, $K' = L_{j - 1}$ yakınında, $s'' = (s''_1, \dots, s''_r)$ de $K'' = S_j$ yakınında üretsin. $K' \cap K''$ kutusu $d - 1$ boyutlu bir dilimdir. $B_{d - 1}$ ve 3. madde gereğince $K' \cap K''$ yakınında holomorf olan ve şunu sağlayan $A$ ve $B$ matrisleri vardır:
$$ s'' = s'A , \qquad s' = s''B . $$
Matrislerin kare ya da tersinir olması gerekmez. Bu yüzden iki tarafta da $p + r$ kesit kullanırız. Şu matris
$$ T = \begin{pmatrix} I & A \\ 0 & I \end{pmatrix}\begin{pmatrix} I & 0 \\ -B & I \end{pmatrix} = \begin{pmatrix} I - AB & A \\ -B & I \end{pmatrix} $$ {#eq:stei-trick}
tersinirdir ve $s'AB = s''B = s'$ olduğundan $(s', 0)T = (s' - s'AB, s'A) = (0, s'')$'dir. @lem:stei-cartan gereğince, $K'$ yakınında tersinir bir $c'$ ve $K''$ yakınında tersinir bir $c''$ ile, $T = c'c''$'dir. Buna göre şu geçerlidir:
$$ (s', 0)c' = (0, s'')(c'')^{-1} \qquad \text{şunun yakınında: } K' \cap K'' . $$
Sol taraf $K'$ yakınında, sağ taraf $K''$ yakınında $p + r$ kesitin bir sıralı listesidir. $q = 0$ için @lem:stei-near gereğince bunlar, $K' \cup K'' = L_j$ yakınındaki $p + r$ kesitin kısıtlamalarıdır. Bunlar $\mathcal{F}$'yi $K'$ yakınında üretir, çünkü $s'$ üretir ve $c'$ tersinirdir. Aynı şekilde onu $K''$ yakınında da üretirler.

*Planın 4. adımı.* $K$'nin boyutu $d$ olsun. $q > d$ için, $K$ yakınındaki her koherent $\mathcal{G}$ için, @lem:stei-slices gereğince $H^q(K, \mathcal{G}) = 0$'dır. Şimdi $q \ge 1$ olsun ve $K$ yakınındaki her koherent $\mathcal{G}$ için $H^{q + 1}(K, \mathcal{G}) = 0$ olduğunu varsayalım. $A_d$ gereğince $K$ yakınında koherent demetlerin bir $0 \to \mathcal{R} \to \mathcal{O}^p \to \mathcal{F} \to 0$ tam dizisi vardır, dolayısıyla
$$ H^q(K, \mathcal{O})^p \to H^q(K, \mathcal{F}) \to H^{q + 1}(K, \mathcal{R}) = 0 $$
tamdır. Açık $N_r(K)$ kutuları dışbükeydir, dolayısıyla sözde dışbükeydir ve @cor:stei-vanishing gereğince $H^q(N_r(K), \mathcal{O}) = 0$'dır. $K$'nin her komşuluğu böyle bir kutu içerir. Demek ki $H^q(K, \mathcal{O}) = 0$ ve $H^q(K, \mathcal{F}) = 0$'dır. $q$ üzerinden azalan tümevarım gereğince bu, bütün $q \ge 1$'ler için geçerlidir ve bu $B_d$'dir.
:::

İki teorem birbirine ihtiyaç duyar. İki levha üzerindeki üreteçler, bir dilim üzerindeki B teoremiyle karşılaştırılır; bütün kutu üzerindeki B teoremi ise orada üreteçler gerektirir.

::: check chk:stei-box
1. Teoremi iç noktaları olan kutular için istediğimiz hâlde tümevarım neden uzunluğu $0$ olan kenarları bulunan kutuları kullanır?
2. $\mathcal{F}$, $\mathbb{C}$ üzerinde, $\mathcal{O}/z\mathcal{O}$ bölüm demeti olarak, $0$'daki sapı $\mathbb{C}$, başka yerlerdeki sapları $0$ olan demet olsun. $s' = s'' = 1$ olsun. $A$, $B$ ve $T$'yi bulun.
3. İspatın hangi adımında demetin yalnızca her noktanın yakınında sonlu sayıda üreteci olmasına değil, koherent olmasına ihtiyaç duyarız?
:::
