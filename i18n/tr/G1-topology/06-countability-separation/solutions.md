---
title: Çözümler
source: content/G1-topology/06-countability-separation/solutions.md
source_hash: "5bf3607b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sax-countability
1. $A \subseteq X$ ve $x \in A$ olsun, $B_1, B_2, \dots$ da $X$ içinde $x$ noktasındaki bir komşuluk tabanı olsun. $B_n \cap A$ kümeleri $A$ içinde $x$'in komşuluklarıdır. $A$ içinde $x$'in bir komşuluğu, $W$ kümesi $X$ içinde $x$'in bir komşuluğu olmak üzere bir $W \cap A$ kümesi içerir, dolayısıyla bir $B_n \cap A$ kümesi de içerir.
2. $\mathbb{R}$ doğrusu ikinci sayılabilirdir, bu yüzden bir Lindelöf uzayıdır. Sorgenfrey doğrusu @prop:sax-sorgenfrey gereğince bir Lindelöf uzayıdır. Sayılamaz bir ayrık uzay ise Lindelöf uzayı değildir.
3. $0$'ın her komşuluğu, büyük her $n$ için $1/n$ sayısını içeren bir $[0, \varepsilon)$ aralığı içerir. Yani $1/n \to 0$. $[0, 1)$ komşuluğu hiçbir $-1/n$ terimini içermez, bu yüzden $-1/n$ dizisi $0$'a yakınsamaz.
:::

::: answer chk:sax-t-axioms
1. İkisi de $T_0$ ve $T_1$ uzayıdır, çünkü sonlu kümeleri kapalıdır. İkisi de Hausdorff uzayı değildir, çünkü her ikisinde de boş olmayan iki açık küme kesişir. Bu yüzden ikisi de regüler ya da normal değildir.
2. Kapalı kümeler $\varnothing$, $\{ a \}$, $\{ b, c \}$ ve $X$'tir, yani açık kümelerle aynı kümelerdir. $C$ kapalı ve $x \notin C$ ise $C$ ve $X \setminus C$ ayrık açık kümelerdir. Yani evet. Uzay regüler değildir, çünkü $\{ b \}$ kapalı değildir ve uzay bir $T_1$ uzayı değildir.
3. $y \ne x$ olsun ve $U \ni x$ ile $V \ni y$ ayrık açık kümelerini alın. $X \setminus V$ kapalı kümesi $U$'yu içerir, bu yüzden $x$'in kapalı bir komşuluğudur ve $y$'yi içermez.
:::

::: answer chk:sax-normal
1. $F$, bir Lindelöf $X$ uzayında kapalı olsun ve $X$'in açık kümeleri $F$'yi örtsün. $X \setminus F$'yi ekleyin, $X$'in sayılabilir bir alt örtüsünü alın ve ondan $X \setminus F$'yi çıkarın.
2. $F = \{ n : n \ge 2 \}$ ve $G = \{ n + 1/n : n \ge 2 \}$ alın. İkisi de kapalıdır ve aralarındaki uzaklık $0$'dır. $n$ ve $n + 1/n$ noktaları etrafındaki $1/(3n)$ yarıçaplı aralıkların birleşimleri, onları içeren ayrık açık kümelerdir.
3. Kapalı kümelerin sonlu birleşimi kapalıdır, bu yüzden $U_n'$ açıktır. Bütün $\overline{V_k}$ kümelerinin birleşimi kapalı olmak zorunda değildir.
:::

::: answer chk:sax-products
1. $L$ ekseni kapalı ve ayrıktır, bu yüzden $L$'nin her alt kümesi kapalıdır ve $\mathbb{Z} \times \{ 0 \}$ kapalı ve ayrıktır. Sayılabilirdir, bu yüzden Jones lemması yalnızca $2^{\aleph_0} \le 2^{\aleph_0}$ verir ve hiçbir şeyi dışlamaz. Gerçekte, çift sayılı noktalardaki ve tek sayılı noktalardaki $1/4$ yarıçaplı teğet diskler ayrık açık kümeler verir.
2. @prop:sax-products gereğince birinci sayılabilirdir. İkinci sayılabilir değildir, çünkü alt uzayı $\mathbb{R}_{\ell} \times \{ 0 \}$ Sorgenfrey doğrusunun bir kopyasıdır ve o ikinci sayılabilir değildir.
3. $L$ uzayı ayrık ve sayılamazdır, bu yüzden noktalarından oluşan örtünün sayılabilir bir alt örtüsü yoktur.
:::

::: answer chk:sax-table
1. Sayılamaz ayrık uzay, Sorgenfrey doğrusu, Sorgenfrey düzlemi, Moore düzlemi, $[0, \omega_1)$ ve sıralı kare.
2. Karşı köşegeniyle Sorgenfrey düzlemi ve ekseniyle Moore düzlemi. İkisi de @thm:sax-jones gereğince normal değildir.
3. Hilbert küpü, $[0, \omega_1]$ ve sıralı kare. Üçü de @thm:sax-compact-normal gereğince normaldir.
:::

## Alıştırmalar

::: solution exr:sax-finite-five
1. Dört özelliğin hepsi sağlanır: uzay ayrıktır, bu yüzden regüler ve normaldir.
2. $T_0$ uzayı değildir. Kapalı kümeleri $\varnothing$ ve $X$'tir, bu yüzden açık kümelerden biri $\varnothing$ olmak üzere iki ayırma da sağlanır.
3. $T_0$ uzayı değildir, çünkü $b$ ve $c$ aynı açık kümelerde bulunur. Kapalı kümeleri $\varnothing$, $\{ b, c \}$ ve $X$'tir. $a$ noktası $\{ b, c \}$ içinde değildir ve $\{ b, c \}$'yi içeren tek açık küme $X$'tir, bu yüzden açık kümeler $a$'yı $\{ b, c \}$'den ayırmaz. İki ayrık kapalı kümeden biri $\varnothing$'tir, bu yüzden açık kümeler onları ayırır.
4. $T_0$ uzayıdır, çünkü $U_a = \{ a \}$, $U_b = \{ a, b \}$ ve $U_c = X$ birbirinden farklıdır. $T_1$ uzayı değildir. Kapalı kümeleri $\varnothing$, $\{ c \}$, $\{ b, c \}$ ve $X$'tir. $c$ etrafındaki tek açık küme $X$'tir, bu yüzden açık kümeler $a$'yı $\{ c \}$'den ayırmaz. İki ayrık kapalı kümeden biri $\varnothing$'tir, bu yüzden açık kümeler onları ayırır.
5. $T_0$ uzayı değildir. Her açık küme kapalıdır, bu yüzden iki ayırma da sağlanır, tıpkı @sec:sax-t-axioms kısmındaki “Kendinizi sınayın” kutusunun ikinci sorusundaki gibi.
:::

::: solution exr:sax-cofinite-meet
$U$ ve $V$ boş olmayan açık kümeler olsun. $U \cap V$'nin tümleyeni $(X \setminus U) \cup (X \setminus V)$ sonlu bir kümedir ve $X$ sonsuzdur, bu yüzden $U \cap V$ boş değildir. Sonlu kümeler kapalıdır, bu yüzden @prop:sax-t1-closed gereğince $X$ bir $T_1$ uzayıdır. İki farklı noktanın etrafında ayrık açık kümeler yoktur, bu yüzden $X$ bir Hausdorff uzayı değildir.
:::

::: solution exr:sax-sorgenfrey-sequences
$\mathbb{R}_{\ell}$ içinde $x_n \to x$ olsun. Her açık aralık $\mathbb{R}_{\ell}$ içinde açıktır, bu yüzden $\mathbb{R}$ içinde $x_n \to x$ olur. $[x, x + 1)$ kümesi açıktır, bu yüzden büyük her $n$ için $x_n \ge x$ olur. Tersine, $x$'in bir komşuluğu bir $[x, x + \varepsilon)$ aralığı içerir ve büyük her $n$ için $|x_n - x| < \varepsilon$ ve $x_n \ge x$ olur. $1/n$ dizisi $0$'a yakınsar. $-1/n$ ve $(-1)^n/n$ dizileri yakınsamaz, çünkü sonsuz sayıda negatif terimleri vardır.
:::

::: solution exr:sax-t1-closed-proof
Madde 1, madde 2'yi verir: her $y \ne x$ için $y$'yi içeren ve $x$'i içermeyen bir açık $V_y$ alın. O zaman $X \setminus \{ x \}$, $V_y$ kümelerinin birleşimidir, yani açıktır. Madde 2, madde 3'ü verir, çünkü kapalı kümelerin sonlu birleşimi kapalıdır. Madde 3, madde 1'i verir: $x \ne y$ için $X \setminus \{ y \}$ kümesi açıktır ve $x$'i içerir, $y$'yi içermez.
:::

::: solution exr:sax-subspace-regular
Her $x \in A$ için $\{ x \} \cap A$ kümesi $A$ içinde kapalıdır, bu yüzden $A$ bir $T_1$ uzayıdır. $G$, $A$ içinde kapalı ve $x \in A \setminus G$ olsun. O zaman $G = F \cap A$ olur, burada $F$ kümesi $X$ içinde kapalıdır ve $x \notin F$. $X$'in ayrık $U \supseteq F$ ve $V \ni x$ açık kümelerini alın. O zaman $U \cap A$ ve $V \cap A$, $A$'nın ayrık açık kümeleridir ve $G \subseteq U \cap A$, $x \in V \cap A$ olur.
:::

::: solution exr:sax-second-countable-proof
$\mathcal{B}$ sayılabilir bir taban olsun. $\mathcal{B}$'nin $x$'i içeren kümeleri, @def:tsp-basis gereğince $x$ noktasında sayılabilir bir komşuluk tabanı oluşturur. $\mathcal{B}$'nin boş olmayan her kümesinden bir nokta seçin. Bu noktalar sayılabilir bir $D$ kümesi oluşturur ve boş olmayan her açık küme $\mathcal{B}$'nin boş olmayan bir kümesini içerir, bu yüzden $D$ ile kesişir. Lindelöf özelliği için $\mathcal{U}$ açık bir örtü olsun ve kümeleri ipucundaki gibi seçin. Sayılabilir sayıda küme seçilmiştir. $x \in U \in \mathcal{U}$ ise bir $B \in \mathcal{B}$ için $x \in B \subseteq U$ olur ve $B$ için seçilen küme $x$'i içerir. Yani seçilen kümeler $X$'i örter.
:::

::: solution exr:sax-rr-not-first
$B_1, B_2, \dots$ sıfır fonksiyonunda bir komşuluk tabanı olsun. Her $B_n$, yalnızca sonlu bir $J_n \subseteq \mathbb{R}$ kümesinin noktalarındaki değerleri kısıtlayan bir temel küme içerir. $J_n$ kümelerinin birleşimi sayılabilirdir, bu yüzden hepsinin dışında kalan bir $t \in \mathbb{R}$ vardır. $\{ f : |f(t)| < 1 \}$ komşuluğu hiçbir $B_n$ içermez: $t$'de $5$, başka her yerde $0$ olan fonksiyon her $B_n$ içindedir ama bu komşuluğun içinde değildir. Bir metrik uzay birinci sayılabilirdir, bu yüzden $\mathbb{R}^{\mathbb{R}}$ metriklenebilir değildir.
:::

::: solution exr:sax-closed-subspace-normal
$A$, normal bir $X$ uzayında kapalı olsun. $A$ bir $T_1$ uzayıdır. $A$ kapalı olduğu için $A$'nın kapalı bir kümesi $X$ içinde de kapalıdır. Böylece $A$'nın iki ayrık kapalı kümesi $X$'in ayrık açık kümeleri $U$ ve $V$ içinde, dolayısıyla $A$'nın ayrık açık kümeleri $U \cap A$ ve $V \cap A$ içinde yer alır. Moore düzleminde, $y > 0$ olan bir noktadaki temel küme açık bir disktir ve eksenin bir noktasındaki temel kümenin $y > 0$ yarı düzlemiyle kesişimi açık bir disktir. Yani $y > 0$ alt uzayı, açık yarı düzlemin olağan topolojisine sahiptir. Bu bir metrik uzaydır, bu yüzden @thm:sax-metric-normal gereğince normaldir.
:::

::: solution exr:sax-k-line-row
Uzay $T_0$, $T_1$ ve Hausdorff'tur; regüler ve normal değildir (@ex:sax-k-line). Uçları rasyonel olan açık aralıklar, $K$ noktalarıyla ve onlar olmadan, sayılabilir bir taban oluşturur. Yani ikinci sayılabilirdir ve @thm:sax-second-countable gereğince birinci sayılabilir, ayrılabilir ve Lindelöf'tür. Kompakt değildir, çünkü $(-n, n)$ aralıkları onu örter ve bunların sonlu tanesi onu örtmez. Satır @thm:sax-lindelof-normal teoremiyle uyumludur: normal olmayan bir Lindelöf uzayı regüler olamaz.
:::

::: solution exr:sax-classify-compute
1. `examples` klasöründen `FINITETOP_CSV=1 go test -run TestClassifyTable -v ./G1/finitetop` komutu $n \le 5$ için sayıları yazdırır. $n = 4$ satırı şöyledir: $355$ topoloji, $219$ tanesi $T_0$ türünde, $1$ tanesi $T_1$ türünde, $15$ tanesi noktaları kapalı kümelerden ayırıyor ve $255$ tanesi kapalı kümeleri ayırıyor.
2. Uzayın noktaları kapalı kümelerden ayırdığını varsayın. $y \in U_x$ olsun ve $x \notin U_y$ olduğunu varsayın. $\{ x \}$'in kapanışı, $x \in U_z$ olan $z$ noktalarının kümesidir, bu yüzden $y$ onun içinde değildir. O zaman $U_y$, kapanıştaki $z$'ler için $U_z$ kümelerinin birleşimiyle kesişmez, oysa bu birleşim $y$'yi içeren $U_x$'i içerir, bu mümkün değildir. Yani $y \in U_x$ ise $x \in U_y$ olur. Bu bağıntı yansıyan ve geçişkendir, şimdi de simetriktir, bu yüzden sınıfları olan $U_x$ kümeleri bir bölüntü oluşturur. Tersine, $U_x$ kümeleri bir bölüntü oluşturuyorsa her açık küme blokların birleşimidir, tümleyeni de öyledir, bu yüzden her kapalı $C$ kümesi açıktır. O zaman $C$ ve $X \setminus C$, $C$'yi dışındaki her noktadan ayırır. Bell sayıları $n$ noktanın bölüntülerini sayar: $1, 2, 5, 15, 52$.
:::

::: solution exr:sax-lean
```lean
example {X : Type*} [TopologicalSpace X] [T1Space X] (s : Set X) (hs : s.Finite) :
    IsClosed s :=
  hs.isClosed

example {X Y : Type*} [TopologicalSpace X] [TopologicalSpace Y] [NormalSpace Y]
    (f : X → Y) (hf : Topology.IsClosedEmbedding f) : NormalSpace X :=
  hf.normalSpace
```
:::

::: solution exr:sax-well-ordered-1c
$\alpha < \omega_1$ olsun. $\alpha = 0$ ya da $\alpha$ bir $\beta + 1$ ardılı ise $\{ \alpha \}$ açıktır ve kendi başına bir komşuluk tabanıdır. $\alpha$ bir limit ordinal olsun. Sayılabilirdir, bu yüzden elemanları bir $\beta_1, \beta_2, \dots$ dizisi oluşturur. $\alpha_n$, $\beta_1, \dots, \beta_n$ içinde en büyük olan olsun. $\alpha$'nın bir komşuluğu, $\beta < \alpha$ olan bir $(\beta, \alpha]$ aralığı içerir ve bir $k$ için $\beta = \beta_k \le \alpha_k$ olur. Yani $(\alpha_n, \alpha]$ açık kümeleri $\alpha$ noktasında sayılabilir bir komşuluk tabanı oluşturur. $\omega_1$ noktasında $W_1, W_2, \dots$ bir komşuluk tabanı olsun. Her $W_n$, $\gamma_n < \omega_1$ olan bir $(\gamma_n, \omega_1]$ aralığı içerir ve sayılabilir ordinaller $\gamma_n$'nin supremumu olan $\gamma$ sayılabilirdir. $(\gamma + 1, \omega_1]$ komşuluğu hiçbir $W_n$ içermez, çünkü $\gamma + 1 \in W_n$.
:::

::: solution exr:sax-moore-regular
$\Gamma$ topolojisi, kapalı yarı düzlemin olağan topolojisinden daha incedir: $(x, 0)$ etrafındaki $r$ yarıçaplı yarım disk, $(x, 0)$ noktasındaki $r/2$ yarıçaplı temel kümeyi içerir. Yani $\Gamma$ bir Hausdorff uzayıdır ve bir kümenin $\Gamma$ içindeki kapanışı onun olağan kapanışının içinde kalır. @prop:sax-regular-nbhd önermesini kullanıyoruz. $y > 0$ olan bir $p$ noktasında $B(p, s)$ diski $y > 0$ içinde kalsın. $B(p, s/2)$'nin kapanışı, $s/2$ yarıçaplı kapalı diskin içindedir ve o da $B(p, s)$ içindedir. $(x, 0)$ noktasında $N_r$, $r$ yarıçaplı temel küme olsun. $N_{r/2}$'nin kapanışı, $(x, r/2)$ etrafındaki $r/2$ yarıçaplı kapalı $E$ diskinin içindedir. $p \in E$ için $|p - (x, r)| \le |p - (x, r/2)| + r/2 \le r$ olur ve eşitlik yalnızca $p = (x, 0)$ için sağlanır. Yani $E \subseteq N_r$.
:::

::: solution exr:sax-lindelof-compact-product
$\mathcal{U}$, $X \times K$'nin açık bir örtüsü olsun. Her $x \in X$ için $\{ x \} \times K$ kompakttır, bu yüzden $\mathcal{U}$'nun sonlu sayıda kümesi onu örter. Bunların birleşimi açıktır ve tüp lemması gereğince, $W_x$ açık ve $x \in W_x$ olmak üzere bir $W_x \times K$ kümesi içerir. $W_x$ kümeleri $X$'i örter, bu yüzden bunların sayılabilir tanesi, $W_{x_1}, W_{x_2}, \dots$, $X$'i örter. Her $k$ için $x_k$ noktasında seçilen, $\mathcal{U}$'nun sonlu sayıdaki kümelerini alın. Bu sayılabilir sayıdaki kümeler $X \times K$'yi örter. Sorgenfrey doğrusu kompakt değildir, bu yüzden sonuç Sorgenfrey düzlemi hakkında bir şey söylemez.
:::

::: solution exr:sax-jones
Makalesinde lemma, bu varsayım altında, noktalara doğru küçülen açık örtülerden oluşan sayılabilir bir ailesi olan ayrılabilir normal bir uzayın metriklenebilir olduğunu göstermeye yarar. $D$, ayrılabilir normal bir uzayın sayılamaz kapalı ayrık bir alt kümesi olsun. $|D'| = \aleph_1$ olan bir $D' \subseteq D$ alın. $D$'nin her alt kümesi kapalıdır, çünkü $D$ kapalı ve ayrıktır, bu yüzden $D'$ kapalı ve ayrıktır. @thm:sax-jones, varsayımın aksine $2^{\aleph_1} \le 2^{\aleph_0}$ verir. İspat, $A$ ve $D \setminus A$ kümelerinin $X$ içinde kapalı olduğunu söylerken $D$'nin kapalı olmasını kullanır.
:::

::: solution exr:sax-sorgenfrey
$A$ ve $B$ kümeleri kapalıdır, çünkü $L$ kapalı ve ayrıktır. Her gerçek sayı $\mathbb{Q}$ içinde ya da bir $K_n$ içinde bulunur. Hiçbir $\overline{K_n}$ kapanışının açık bir aralık içermediğini varsayın. O zaman $\mathbb{R} \setminus \overline{K_n}$ kümeleri ve $q \in \mathbb{Q}$ için $\mathbb{R} \setminus \{ q \}$ kümeleri sayılabilir sayıda yoğun açık kümedir ve @thm:baire-category gereğince kesişimleri boş değildir. Kesişimdeki bir nokta hiçbir $K_n$ içinde ve $\mathbb{Q}$ içinde değildir, bu mümkün değildir. Yani bir $K_n$, açık bir $I$ aralığında yoğundur. $I$ içinden rasyonel bir $q$ alın. O zaman $(q, -q) \in U$ olur, bu yüzden $U$, $\varepsilon \le 1/n$ olan bir $[q, q + \varepsilon) \times [-q, -q + \varepsilon)$ karesi içerir. $q - \varepsilon < x < q$ olan bir $x \in K_n$ alın. O zaman $(q, -x)$ noktası bu karenin içinde ve $[x, x + 1/n) \times [-x, -x + 1/n) \subseteq V$ karesinin içindedir. Yani $U$ ve $V$ kesişir, bu mümkün değildir.
:::
