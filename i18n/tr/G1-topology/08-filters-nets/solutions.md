---
title: Çözümler
source: content/G1-topology/08-filters-nets/solutions.md
source_hash: "8e835b94"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fil-sequences
1. Evet, ilk sonsuz ordinal olan $\omega$'ya. $\omega$'nın bir komşuluğu, $\beta$ sonlu olmak üzere bir $(\beta, \omega]$ aralığını içerir ve bu aralık her $n > \beta$ sayısını içerir.
2. Evet. Uzay @exr:sax-well-ordered-1c alıştırması gereğince birinci sayılabilirdir, dolayısıyla @prop:fil-first-countable-sequential önermesi gereğince dizisel uzaydır.
3. $X$ içinde her dizi her noktaya yakınsar, çünkü boş olmayan tek açık küme $X$'tir. Bu yüzden bir $a$ noktasını içeren dizisel kapalı bir küme, $a$ sabit dizisinin her limitini de içerir; bu limitler de bütün noktalardır. Dizisel kapalı kümeler $\emptyset$ ve $X$'tir. Bunlar kapalı kümelerdir, dolayısıyla $X$ dizisel uzaydır.
:::

::: answer chk:fil-nets
1. Evet: $0$ civarındaki iki açık aralığın kesişimi, $0$ civarında bir açık aralıktır ve bu aralık bir üst sınırdır. Tam sıralı değildir, çünkü $(-1, 2)$ ve $(-2, 1)$ birbirini içermez.
2. Evet. $n_0 \ge 1$ için her $t \ge n_0$ değerinde $\lfloor t \rfloor \ge n_0$ olur. Alt ağ yakınsamaz, çünkü $y_t = \lfloor t \rfloor$ sınırlı değildir.
3. $x_{d_0}$ noktası $X$ içindedir ve $X$, $x$'in bir komşuluğudur.
:::

::: answer chk:fil-filters
1. Evet: $[x, x + \varepsilon) \cap [x, x + \delta) = [x, x + \min(\varepsilon, \delta))$. Bu kümeler Sorgenfrey doğrusunda $x$ noktasında bir komşuluk tabanı oluşturur, dolayısıyla $\mathbb{R}_{\ell}$ içinde $x$'in komşuluk filtresini üretir.
2. İkisine de hayır. Bir $x$ noktası için $(x - 1, x + 1)$ komşuluğu, $\mathcal{F}$'nin $(x + 1, \infty)$ üyesiyle kesişmez. Bu yüzden $x$ bir kümelenme noktası değildir, dolayısıyla limit de değildir.
3. $\delta > 0$ olmak üzere $[0, \delta)$ aralıkları. Her biri $f(\mathcal{N}(0))$ içindedir, çünkü $f^{-1}([0, \delta)) = (-\sqrt{\delta}, \sqrt{\delta})$. Bir $B$ üyesi için bir $\varepsilon$ ile $f^{-1}(B) \supseteq (-\varepsilon, \varepsilon)$ olur, dolayısıyla $B \supseteq [0, \varepsilon^2)$.
:::

::: answer chk:fil-nets-filters
1. Kuyruklar, $\beta < \omega_1$ olmak üzere $[\beta, \omega_1)$ kümeleridir. Bu yüzden kuyruk filtresi, bir $[\beta, \omega_1)$ içeren $A \subseteq [0, \omega_1]$ kümelerinin ailesidir. $\omega_1$'e yakınsar, çünkü $\omega_1$'in bir komşuluğu bir $(\gamma, \omega_1] \supseteq [\gamma + 1, \omega_1)$ aralığını içerir.
2. O indisten itibaren kuyruklar $\{ a \}$'dır ve her kuyruk $a$'yı içerir. Bu yüzden kuyruk filtresi, $a$ noktasındaki esas ultrafiltredir, yani $a$'yı içeren kümelerin ailesidir.
3. Örneğin $(0, (-1, 1))$, çünkü $(-1, 1)$, $0$'ın $(-2, 2)$ içinde kalan bir komşuluğudur.
:::

::: answer chk:fil-ultrafilters
1. Hayır. $\mathcal{U}$'yu, $B \cap \mathbb{N} \in \mathcal{U}$ olan $B \subseteq \mathbb{R}$ kümelerinin filtresi, yani $\mathcal{U}$'nun içerme altındaki görüntüsü olarak görün. Bir $x$ noktasının, $N \cap \mathbb{N}$ sonlu olan bir $N$ komşuluğu vardır ve esas olmayan bir ultrafiltre hiçbir sonlu küme içermez. Yani $N \notin \mathcal{U}$. Önerme 3 sağlanmaz; $\mathbb{R}$ kompakt olmadığına göre böyle olmalıdır.
2. Esas olanlar. Ayrık bir uzayda $\{ x \}$, $x$'in bir komşuluğudur, dolayısıyla $\mathcal{U} \to x$ ancak ve ancak $\{ x \} \in \mathcal{U}$ ise, yani $\mathcal{U}$ $x$ noktasındaki esas ultrafiltreyse doğrudur.
3. $x$ noktası seçilen $Q$ karesinin kapanışında yer alır ve kapanışın çapı $\sqrt{2} \cdot 2^{-k}$'dır. Bu yüzden $Q$'nun her noktası $x$'e $\sqrt{2} \cdot 2^{-k} < r$ uzaklığı içindedir.
:::

## Alıştırmalar

::: solution exr:fil-directed-which
1. Evet, her tam sıralı küme gibi.
2. Hayır. $\{ 1, 2 \}$ ve $\{ 3 \}$ kümelerinin en çok iki elemanlı bir üst sınırı yoktur.
3. Hayır. $(0, 1)$ ve $(2, 3)$ kümelerinin ikisinin de içinde kalan boş olmayan bir açık küme yoktur.
4. Evet. Bağıntı yansıyan ve geçişkendir ve mutlak değeri büyük olan, $x$ ya da $y$, ikisinin de üst sınırıdır. Ters simetrik değildir, çünkü $1 \le -1$ ve $-1 \le 1$.
:::

::: solution exr:fil-tails
1. Bir $n$ için $\{ 1/m : m \ge n \}$ kümesini içeren kümeler. $0$'a yakınsar.
2. $5$'i içeren kümelerin esas filtresi $\langle \{ 5 \} \rangle$. $5$'e yakınsar.
3. Her kuyruk $\{ 0, 1 \}$'dir, dolayısıyla filtre $\langle \{ 0, 1 \} \rangle$'dir. Yakınsamaz: $0$'ın $(-\tfrac12, \tfrac12)$ komşuluğu $\{ 0, 1 \}$'i içermez, $(\tfrac12, \tfrac32)$ de $1$ için aynısını yapar ve diğer noktaların ikisiyle de kesişmeyen komşulukları vardır. $0$ ve $1$ noktaları onun kümelenme noktalarıdır.
:::

::: solution exr:fil-finite-nbhd
$a$ civarındaki en küçük açık küme $\{ a \}$'dır, $b$ civarındaki $\{ a, b \}$'dir, $c$ civarındaki ise $X$'tir. Bu yüzden $\mathcal{N}(a) = \langle \{ a \} \rangle$, $\mathcal{N}(b) = \langle \{ a, b \} \rangle$ ve $\mathcal{N}(c) = \langle X \rangle = \{ X \}$. $a$ noktasındaki esas ultrafiltre $\langle \{ a \} \rangle$'dır. Üç filtreyi de içerir, dolayısıyla $a$'ya, $b$'ye ve $c$'ye yakınsar. Bu, @thm:fil-closure-filters teoremiyle uyumludur, çünkü $X$ bir Hausdorff uzayı değildir.
:::

::: solution exr:fil-open-nets
$U$ açık olsun ve $x_d \to x \in U$ olsun. O zaman $U$, $x$'in bir komşuluğudur, dolayısıyla ağ sonunda $U$ içindedir. Tersine, $U$ açık olmasın. O zaman bir $x \in U$ noktasının $U$ içinde kalan komşuluğu yoktur, yani her $N \in \mathcal{N}(x)$ için $U$ dışında bir $x_N$ noktası vardır. @thm:fil-closure-nets teoremindeki gibi $x_N \to x$ olur ve ağ hiçbir zaman $U$ içinde değildir.

$f \colon X \to Y$ ağların limitlerini korusun ve $V$, $Y$ içinde açık olsun. $x_d \to x \in f^{-1}(V)$ ise $f(x_d) \to f(x) \in V$ olur, dolayısıyla $f(x_d)$ sonunda $V$ içindedir ve $x_d$ sonunda $f^{-1}(V)$ içindedir. Yani $f^{-1}(V)$ açıktır ve $f$ süreklidir.
:::

::: solution exr:fil-unique-limit
Bir Hausdorff uzayında $x \ne y$ için $x_d \to x$ ve $x_d \to y$ olsun. $x \in U$ ve $y \in V$ olan ayrık açık kümeler alın. Ağ sonunda $U$ içindedir ve sonunda $V$ içindedir, dolayısıyla sonunda $U \cap V = \emptyset$ içindedir, bu da yanlıştır.

$\mathbb{R}_c$ içinde $0$'ın bir $N$ komşuluğu ve $1$'in bir $M$ komşuluğu, tümleyenleri sayılabilir olan açık kümeler içerir, dolayısıyla $N \cap M$ boş değildir. $z_{(N, M)} \in N \cap M$ seçin. @thm:fil-hausdorff-nets teoreminin ispatındaki gibi, $\mathcal{N}(0) \times \mathcal{N}(1)$ ile indislenen bu ağ $0$'a ve $1$'e yakınsar.
:::

::: solution exr:fil-image-ultra
$f(\mathcal{U})$ görüntüsü, @eq:fil-image-filter gereğince bir filtredir. $B \subseteq Y$ olsun. $\mathcal{U}$ bir ultrafiltre olduğundan $f^{-1}(B)$ ya da $X \setminus f^{-1}(B) = f^{-1}(Y \setminus B)$ kümesini içerir. Bu yüzden $f(\mathcal{U})$, $B$'yi ya da $Y \setminus B$'yi içerir. $\mathcal{U}$, $a$ noktasındaki esas ultrafiltre ise $B \in f(\mathcal{U})$ ancak ve ancak $a \in f^{-1}(B)$, yani $f(a) \in B$ ise doğrudur.
:::

::: solution exr:fil-riemann
1. $m_i$, $[t_{i-1}, t_i]$ aralığının orta noktası ve $\Delta_i = t_i - t_{i-1}$ olsun. O zaman $\sum_i m_i \Delta_i = \sum_i \tfrac12 (t_i^2 - t_{i-1}^2) = \tfrac12$. Bu yüzden $|S(P) - \tfrac12| \le \sum_i |s_i - m_i| \Delta_i \le \sum_i \tfrac12 \Delta_i^2 \le \tfrac12 \max_i \Delta_i \sum_i \Delta_i = \tfrac12 \max_i \Delta_i$.
2. $\varepsilon > 0$ olsun ve $P_0$'ın bütün aralıkları $2 \varepsilon$'dan kısa olsun. $Q \ge P_0$ bölüntüsü $P_0$'ın bütün noktalarını içerir, dolayısıyla aralıkları da kısadır ve madde 1 gereğince $|S(Q) - \tfrac12| < \varepsilon$ olur.
3. Her aralık rasyonel ve irrasyonel noktalar içerir. Bu yüzden her $P$ bölüntüsünden sonra, $P$'nin noktalarını içeren iki bölüntü vardır: biri rasyonel etiketli ve toplamı $1$ olan, diğeri irrasyonel etiketli ve toplamı $0$ olan. Ağın bir $L$ limiti olsaydı, bir $P_1$'den sonraki bütün toplamların $L$'ye uzaklığı $\tfrac12$'den küçük olurdu ve $P_1$'den sonraki iki bölüntü $|1 - 0| < 1$ verirdi.
:::

::: solution exr:fil-cocountable-net
$\emptyset \in D$ olduğundan $D$ ailesi boş değildir; iki sayılabilir kümenin birleşimi sayılabilir olduğundan da $D$ yönlendirilmiştir. $x_C$ noktası vardır, çünkü $[0, 1]$ sayılabilir değildir. $y \in \mathbb{R}$ olsun ve $U$, $y$'yi içeren bir açık küme olsun. O zaman $C_0 = \mathbb{R} \setminus U$ sayılabilirdir. $C \supseteq C_0$ için $x_C$ noktası $C$ içinde değildir, dolayısıyla $C_0$ içinde de değildir ve $x_C \in U$ olur. Yani $x_C \to y$. $y = 2$ ile ağ, $2$'ye yakınsayan $[0, 1]$ içindeki bir ağdır ve bu yüzden @thm:fil-closure-nets teoremi gereğince $2 \in \overline{[0, 1]}$.
:::

::: solution exr:fil-universal-sequence
$(x_n)$ evrensel olsun. Dizi bir $a$ değerini sonsuz çoklukta $n$ için alıyorsa dizi sonunda $X \setminus \{ a \}$ içinde değildir, dolayısıyla sonunda $\{ a \}$ içindedir ve bir indisten itibaren sabittir. Aksi hâlde her değeri sonlu kez alır ve değerleri hep farklı olan $n_1 < n_2 < \dots$ indislerini seçebiliriz. $A = \{ x_{n_1}, x_{n_3}, x_{n_5}, \dots \}$ olsun. Dizi her $n_{2k+1}$ için $A$ içindedir, dolayısıyla sonunda $X \setminus A$ içinde değildir. Değerler farklı olduğundan her $n_{2k}$ için $A$ dışındadır, dolayısıyla sonunda $A$ içinde de değildir. Bu, evrenselliğe aykırıdır.
:::

::: solution exr:fil-lean
Mathlib'de bir dizinin limiti `Tendsto u atTop (𝓝 a)` ile yazılır ve `f ≤ 𝓟 s` ifadesi $s \in \mathcal{U}$ demektir.

```lean
import Mathlib

open Filter Topology

example {X : Type*} [TopologicalSpace X] [T2Space X] (u : ℕ → X) (a b : X)
    (ha : Tendsto u atTop (𝓝 a)) (hb : Tendsto u atTop (𝓝 b)) : a = b :=
  tendsto_nhds_unique ha hb

example {X : Type*} [TopologicalSpace X] (s : Set X)
    (h : ∀ f : Ultrafilter X, (f : Filter X) ≤ 𝓟 s → ∃ x ∈ s, (f : Filter X) ≤ 𝓝 x) :
    IsCompact s :=
  isCompact_iff_ultrafilter_le_nhds.mpr h
```
:::

::: solution exr:fil-nets-filters-proof
1. $(x_{\varphi(e)})_{e \in E}$, $(x_d)_{d \in D}$ ağının bir alt ağı olsun ve $T_d$ ağın bir kuyruğu olsun. Bir $e_0$ için $e \ge e_0$ iken $\varphi(e) \ge d$ olur, dolayısıyla alt ağın $e_0$ indisindeki kuyruğu $T_d$ içinde kalır. Yani ağın bir kuyruğunu içeren her küme, alt ağın bir kuyruğunu da içerir.

2. Ağın her $T_d$ kuyruğu $\mathcal{G}$ içindedir. $(d_1, A_1)$ ve $(d_2, A_2)$, $E$ içinde olsun ve $d_3$, $d_1$ ile $d_2$'nin bir üst sınırı olsun. $A_1 \cap A_2 \cap T_{d_3}$ kümesi $\mathcal{G}$ içindedir, dolayısıyla boş değildir ve $x_d \in A_1 \cap A_2$ olan bir $d \ge d_3$ verir. O zaman $(d, A_1 \cap A_2)$, $E$ içinde bir üst sınırdır. $d_0 \in D$ için $(d_0, X)$ ikilisi $E$ içindedir ve ondan sonraki her ikilinin ilk bileşeni $d_0$'dan sonradır. Yani $y$ bir alt ağdır.

$y$'nin $(d, A)$ indisindeki kuyruğu $A$ içinde kalır, çünkü sonraki bir $(d', A')$ ikilisi için $x_{d'} \in A' \subseteq A$. $A \cap T_d$'yi içerir, çünkü $x_{d'} \in A$ olan $d' \ge d$ için $(d', A)$ ikilisi $E$ içindedir ve $(d, A)$'dan sonra gelir. Her $A \in \mathcal{G}$ herhangi bir $d$ için $T_d$ ile kesişir, dolayısıyla bir $(d, A)$ ikilisi $E$ içindedir ve $A$, $y$'nin bir kuyruğunu içerir. $y$'nin her kuyruğu $\mathcal{G}$'nin bir $A \cap T_d$ kümesini içerir. Yani $y$'nin kuyruk filtresi $\mathcal{G}$'dir.
:::

::: solution exr:fil-compact-proof
$\mathcal{C}$, kapalı kümelerin sonlu kesişim özelliğine sahip ve boş olmayan bir ailesi olsun. Üyelerinin sonlu kesişimleri boş değildir ve bu sonlu kesişimlerden ikisinin kesişimi yine böyle bir kesişimdir. Bu yüzden bir filtre tabanı oluştururlar. $\mathcal{U}$, onun filtresini içeren bir ultrafiltre olsun (@thm:club-ultrafilter-exists). Önerme 3 gereğince bir $x$ için $\mathcal{U} \to x$ olur, dolayısıyla $x$, $\mathcal{U}$'nun bir kümelenme noktasıdır. Her $C \in \mathcal{C}$, $\mathcal{U}$ içindedir, dolayısıyla $x \in \overline{C} = C$. Böylece $x \in \bigcap \mathcal{C}$ olur ve @thm:tcpt-fip teoremi gereğince $X$ kompakttır. (Boş ailenin kesişimi $X$'tir ve $X = \emptyset$ olmadıkça boş değildir; boş uzay ise kompakttır.)
:::

::: solution exr:fil-universal-subnet
$\mathcal{F}$, bir ağın kuyruk filtresi olsun. @thm:club-ultrafilter-exists teoremi gereğince bir $\mathcal{U}$ ultrafiltresi $\mathcal{F}$'yi içerir. @exr:fil-nets-filters-proof alıştırmasının 2. maddesi gereğince ağın, kuyruk filtresi $\mathcal{U}$ olan bir alt ağı vardır ve bu alt ağ evrenseldir.

$X$ kompakt olsun. Evrensel bir ağın kuyruk filtresi bir ultrafiltredir, dolayısıyla @thm:fil-compact-ultrafilters teoremi gereğince yakınsar; @thm:fil-nets-filters teoreminin 1. maddesi gereğince ağ da yakınsar. Tersine, her evrensel ağ yakınsasın ve $\mathcal{U}$ bir ultrafiltre olsun. $\mathcal{U}$'nun ağının kuyruk filtresi $\mathcal{U}$'dur, dolayısıyla evrenseldir ve yakınsar. @thm:fil-nets-filters teoreminin 3. maddesi gereğince $\mathcal{U}$ yakınsar ve @thm:fil-compact-ultrafilters teoremi gereğince $X$ kompakttır.
:::

::: solution exr:fil-arens
1. $\emptyset$ ve $X$ kümeleri iki koşulu da sağlar. Onları sağlayan kümelerin birleşimi de sağlar, çünkü her koşul tek bir kümenin noktalarından söz eder. $U$ ve $V$ onları sağlıyorsa ve $a_n \in U \cap V$ ise $U$ ile $V$'nin her biri yeterince büyük her $m$ için $a_{n, m}$ noktasını içerir, dolayısıyla $U \cap V$ de içerir. Aynısı $\infty$ ve $a_n$ noktaları için de geçerlidir.

2. $\infty$ civarındaki bir açık küme bir $a_n$ içerir, dolayısıyla bir $a_{n, m}$ içerir ve $\infty \in \overline{A}$. $(s_k)$, $A$ içinde bir dizi olsun. Sonsuz çoklukta terim tek bir $\{ a_{n, m} : m \ge 1 \}$ sütununda yer alıyorsa, bu sütunun dışındaki ve $a_n$'den farklı tüm noktaların $U$ kümesi açıktır, $\infty$'u içerir ve bu terimlerin hiçbirini içermez. Aksi hâlde her sütun sonlu sayıda terim içerir ve terim olmayan tüm noktaların $U$ kümesi açıktır ve $\infty$'u içerir. Her iki durumda da dizi sonunda $U$ içinde değildir.

3. $F$ dizisel kapalı olsun. Her $a_{n, m}$ yalıtılmıştır. $a_n \notin F$ ise $F$ yalnızca sonlu sayıda $a_{n, m}$ içerir, çünkü aksi hâlde bu noktalar $a_n$'ye yakınsayan bir dizi oluşturur. Bu yüzden büyük bir $k$ için $\{ a_n \} \cup \{ a_{n, m} : m \ge k \}$ kümesi $F$ ile kesişmez ve açıktır. $\infty \notin F$ ise $F$ yalnızca sonlu sayıda $a_n$ içerir, çünkü farklı $a_n$ noktalarının bir dizisi $\infty$'a yakınsar. Bunların üstünde bir $n_0$ alın. $\infty$'un, $n \ge n_0$ olan $a_n$'lerin ve $F$ içinde olmayan, $n \ge n_0$ olan $a_{n, m}$'lerin kümesi açıktır ve $F$ ile kesişmez. Yani $X \setminus F$ her noktasının bir komşuluğudur ve $F$ kapalıdır.

4. $X$ birinci sayılabilir olsaydı @thm:sax-sequence-lemma teoremi gereğince $A$'nın noktalarından oluşan bir dizi $\infty$'a yakınsardı; bu da madde 2'ye aykırıdır.
:::

::: solution exr:fil-product-convergence
1. Her $p_i$ süreklidir, dolayısıyla $x_d \to x$ olması @thm:fil-continuity-nets teoremi gereğince $p_i(x_d) \to p_i(x)$ verir. Tersine, $x$'in bir komşuluğu, $i$ sonlu bir $K$ kümesinin dışındayken $U_i = X_i$ olan bir $\prod_i U_i$ temel açık kümesini içerir. Her $k \in K$ için bir $d_k$ vardır ve $d \ge d_k$ iken $p_k(x_d) \in U_k$ olur. Sonlu sayıdaki $d_k$'nin ortak bir üst sınırı olan $d_0$, $d \ge d_0$ için $x_d \in \prod_i U_i$ verir.
2. Bir yön, @thm:fil-closure-filters teoreminin 2. maddesidir. Tersine, yukarıdaki temel açık küme için her $U_k$, $\mathcal{N}(p_k(x)) \subseteq p_k(\mathcal{F})$ içindedir, dolayısıyla $p_k^{-1}(U_k) \in \mathcal{F}$ olur ve $\prod_i U_i = \bigcap_{k \in K} p_k^{-1}(U_k)$ kümesi $\mathcal{F}$ içindedir. $x$'in her komşuluğu böyle bir küme içerir, dolayısıyla $\mathcal{N}(x) \subseteq \mathcal{F}$.
:::

::: solution exr:fil-moore-smith
Moore ve Smith, herhangi iki indisin ortak bir ardılı olduğu, geçişken bağıntılı bir indis kümesi alır. Bu, limit teorisinin kullanmadığı yansıyan özellik olmadan @def:fil-directed-set tanımıdır.

Cauchy testi için $x_d \to L$ olsun. $\varepsilon > 0$ için bir $d_0$ vardır ve $d \ge d_0$ iken $|x_d - L| < \varepsilon / 2$ olur, dolayısıyla $d, e \ge d_0$ iken $|x_d - x_e| < \varepsilon$ olur. Tersine, $d, e \ge d_k$ iken $|x_d - x_e| < 1/k$ olacak şekilde $d_1 \le d_2 \le \dots$ seçin. $d_{k+1}$'i, $d_k$'nin ve $1/(k + 1)$ için işleyen bir indisin üst sınırı olarak alın. $x_{d_k}$ dizisi bir Cauchy dizisidir, dolayısıyla $\mathbb{R}$ tam olduğundan bir $L$ limiti vardır. $d \ge d_k$ ve $j \ge k$ için hem $d$ hem $d_j$, $d_k$'den sonra gelir, dolayısıyla $|x_d - x_{d_j}| < 1/k$. $j \to \infty$ alın: o zaman $d \ge d_k$ için $|x_d - L| \le 1/k$ olur ve $x_d \to L$.
:::

::: solution exr:fil-cartan
Cartan'ın filtresi, bir üyesinin her üst kümesini ve iki üyesinin kesişimini içeren, boş olmayan kümelerin ailesidir. Bu, @def:club-filter tanımıdır. Bir filtre, $x$'in her komşuluğu ona ait olduğunda $x$'e yakınsar, @def:fil-filter-limit tanımındaki gibi.

$X$ kompakt ve $f \colon X \to Y$ sürekli olsun ve $Z = f(X)$ olsun. $\mathcal{V}$, $Z$ üzerinde bir ultrafiltre olsun. $B \in \mathcal{V}$ için $f^{-1}(B)$ kümeleri boş değildir, çünkü $f$ dönüşümü $Z$ üzerinedir; ayrıca bu kümeler kesişim altında kapalıdır. Bu yüzden $X$ üzerinde bir filtre tabanı oluştururlar ve bir $\mathcal{U}$ ultrafiltresi onun filtresini içerir. @thm:fil-compact-ultrafilters teoremi gereğince bir $x$ için $\mathcal{U} \to x$ olur. O zaman $f$ $Z$ içine bir dönüşüm olarak görülüp @thm:fil-closure-filters teoreminin 2. maddesi uygulanırsa $f(\mathcal{U}) \to f(x)$ olur. Her $B \in \mathcal{V}$ için $f^{-1}(B) \in \mathcal{U}$, dolayısıyla $\mathcal{V} \subseteq f(\mathcal{U})$. İkisi de ultrafiltredir (@prop:fil-image-ultrafilter) ve bir ultrafiltre maksimal bir filtredir, dolayısıyla $\mathcal{V} = f(\mathcal{U})$, $f(x)$'e yakınsar. Yani $Z$ üzerindeki her ultrafiltre yakınsar ve $Z$ kompakttır.
:::
