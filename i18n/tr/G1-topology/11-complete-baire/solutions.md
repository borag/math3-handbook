---
title: Çözümler
source: content/G1-topology/11-complete-baire/solutions.md
source_hash: "e1ab0858"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cplt-recall
1. Hayır: $1/n$ dizisi, $(0, \infty)$ içinde limiti olmayan bir Cauchy dizisidir. Uzay tam metriklenebilirdir, çünkü $\log$, $\mathbb{R}$ üzerine bir homeomorfizmadır.
2. Evet. $\mathbb{R}$ üzerindeki $|\arctan x - \arctan y|$ metriği tam değildir ve $\mathbb{R}$, olağan metriğiyle tamdır.
3. $(x_k, f(x_k)) \to (x, y)$ ise limitte $y \, x (1 - x) = 1$ olur, dolayısıyla $0 < x < 1$ ve $y = f(x)$ bulunur. $(0, 1)$ üzerinde $1/x$ fonksiyonunun grafiği kapalı değildir: $(x, 1/x)$ noktaları $x \to 1$ iken $(1, 1)$'e yaklaşır, bu yüzden $1$'deki uç tam olmayan kalır.
:::

::: answer chk:cplt-gdelta
1. $[0, 1) = \bigcap_n (-1/n, 1)$.
2. Burada $F = (-\infty, 0]$ ve $d(x, F) = x$ olur, dolayısıyla $\rho(x, y) = |x - y| + |1/x - 1/y|$ olur.
3. $[0, 1]$ içindeki irrasyonel sayılar, tam $[0, 1]$ uzayının $[0, 1] \setminus \{ q \}$ açık kümelerinin kesişimidir, bu yüzden @thm:cplt-alexandrov gereğince tam metriklenebilirdir. $[0, 1]$ içindeki rasyonel sayılar öyle değildir: birer rasyonel sayı çıkarılarak elde edilen kümeler, kesişimi boş olan sayılabilir çoklukta yoğun açık kümedir ve bu @cor:cplt-baire ile çelişir.
:::

::: answer chk:cplt-polish
1. İlk fark $2$ indisindedir, dolayısıyla $d(x, y) = 2^{-2} = 1/4$ olur.
2. Hayır. $m \in \mathbb{N}$ için $(2, 5, m, 0, 0, \dots)$ noktalarının birbirine uzaklığı $1/4$'tür, bu yüzden hiçbir alt dizi yakınsamaz.
3. $1/x = (7 + \sqrt{2})/3 \approx 2.80$, dolayısıyla $a_1 = 2$ olur. Sonra $1/x - 2 = (1 + \sqrt{2})/3$ olur ve tersi $3/(1 + \sqrt{2}) = 3 (\sqrt{2} - 1) \approx 1.24$ eder, yani $a_2 = 1$ olur.
:::

::: answer chk:cplt-baire
1. Evet. Bu bir Hausdorff uzayıdır ve her $\alpha$ noktası kompakt açık $[0, \alpha]$ kümesinde yer alır, bu yüzden yerel kompakttır ve @thm:cplt-baire-lch uygulanır. Metriklenebilir değildir, bu yüzden @cor:cplt-baire uygulanmaz.
2. $V_{n + 1}$ seçiminde: $V_n \cap U_{n + 1}$ kümesi açık olmalıdır ki kapanışı kendi içinde kalan bir açık küme içerebilsin.
3. $\mathbb{R}$ içindeki $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$ kümesi. Her $1/n$ noktası yalıtılmış noktadır, $0$ ise değildir.
:::

::: answer chk:cplt-uniform
1. $U_1$'i içerir, çünkü $|x - y| < 1$ olması $|x - y| < 1 + |x|$ sonucunu verir ve bir dolayı içeren küme de bir dolaydır.
2. $U_V = \{ (x, y) : |y - x| < 1 \}$, yani $|x - y|$ metriğinin $U_1$ kümesi.
3. Evet, $X$ boş değilse. Aile, $X \times X$ üzerinde bir filtredir. Her üye $\Delta_X$'i içerir, böyle bir kümenin tersi $\Delta_X$'i içerir ve $V = \Delta_X$ için $V \circ V = \Delta_X$ olur. $\Delta_X[x] = \{ x \}$ olduğundan topoloji ayrıktır.
:::

## Alıştırmalar

::: solution exr:cplt-which-gdelta
1. $[0, 1) = \bigcap_n (-1/n, 1)$ bir $G_\delta$ kümesidir, bu yüzden @thm:cplt-alexandrov gereğince tam metriklenebilirdir.
2. $\mathbb{Z}$ kapalıdır, dolayısıyla bir $G_\delta$ kümesidir ve tamdır.
3. Kümenin $K = \{ 0 \} \cup \{ 1/n \}$ kapanışı kapalıdır ve küme, $K \cap (\mathbb{R} \setminus \{ 0 \})$ kümesidir, yani bir $G_\delta$ kümesi ile bir açık kümenin kesişimidir. Dolayısıyla bir $G_\delta$ kümesidir. Topolojisi ayrıktır ve ayrık metrik tamdır.
4. Küme sayılabilirdir ve hiçbir noktası yalıtılmış değildir. Tam $[0, 1]$ uzayında @prop:baire-rationals ispatı onun bir $G_\delta$ kümesi olmadığını gösterir, sonra @thm:cplt-gdelta-converse onun tam metriklenebilir olmadığını gösterir.
:::

::: solution exr:cplt-sqrt2
$(\sqrt{2} - 1)(\sqrt{2} + 1) = 1$ olduğundan $1/(\sqrt{2} - 1) = 2 + (\sqrt{2} - 1)$ olur. Dolayısıyla $a_1 = 2$ ve algoritma aynı sayıyla devam eder. Bütün kısmi bölümler $2$'dir ve $x = (1, 1, 1, \dots)$ için $\Phi(x) = \sqrt{2} - 1$ olur.
:::

::: solution exr:cplt-discrete-uniformity
Bir $\mathcal{F}$ filtresi, $A \times A \subseteq \Delta_X$ olan bir $A$ kümesi içerdiğinde, yani $A = \{ x \}$ biçiminde bir küme içerdiğinde, bir Cauchy filtresidir. O zaman $\mathcal{F}$, $x$'i içeren kümelerin filtresidir. Topoloji ayrık olduğundan $x$'e yakınsar. Dolayısıyla $X$ tamdır.
:::

::: solution exr:cplt-interval-metric
Burada $F = (-\infty, 0] \cup [1, \infty)$ ve $d(x, F) = \min(x, 1 - x)$ olur, dolayısıyla
$$ \rho(x, y) = |x - y| + \left| \frac{1}{\min(x, 1 - x)} - \frac{1}{\min(y, 1 - y)} \right| . $$
$n \ge 1$ için iki nokta da en çok $1/2$'dir, bu yüzden $\rho(2^{-n}, 2^{-n - 1}) = 2^{-n - 1} + |2^n - 2^{n + 1}| = 2^{-n - 1} + 2^n$ olur. Bu en az $2$'dir, dolayısıyla dizi $\rho$ için bir Cauchy dizisi değildir.
:::

::: solution exr:cplt-closed-polish
Tam bir metrik uzayın kapalı alt kümesi tamdır ve açık alt kümesi @thm:cplt-open-subset gereğince tam metriklenebilirdir. Ayrılabilir bir metrik uzayın alt uzayı ayrılabilirdir, çünkü uzay ikinci sayılabilirdir (@prop:metz-necessary). $X = \{ x_1, x_2, \dots \}$ sayılabilir, boş olmayan ve yalıtılmış noktası olmayan bir küme olsun. $X \setminus \{ x_n \}$ kümeleri açık ve yoğundur, kesişimleri boştur ve bu @cor:cplt-baire ile çelişir.
:::

::: solution exr:cplt-product-polish
$(x^{(m)})$, $D$ için bir Cauchy dizisi olsun. $D \ge 2^{-n} \min(d_n, 1)$ olduğundan her $(x^{(m)}_n)_m$ koordinat dizisi $d_n$ için bir Cauchy dizisidir ve bir $x_n$'e yakınsar. Böylece $x^{(m)}$ dizisi $x$'e her koordinatta, dolayısıyla çarpım topolojisinde ve @thm:metz-countable-product gereğince $D$ için de yakınsar. Ayrılabilirlik için $X_n$ içinde sayılabilir yoğun $Q_n$ kümelerini ve $a_n \in X_n$ noktalarını alın. $k$ bütün değerleri alırken, $n \le k$ için $x_n \in Q_n$ ve $n > k$ için $x_n = a_n$ olan noktaların hepsi birlikte sayılabilir bir küme oluşturur. Bu küme her temel açık kümeyle kesişir, çünkü böyle bir küme yalnızca sonlu sayıda koordinatı kısıtlar.
:::

::: solution exr:cplt-open-baire
$V$, bir $X$ Baire uzayı içinde açık olsun ve $U_n$, $V$'nin yoğun açık kümeleri olsun. $W_n = U_n \cup (X \setminus \overline{V})$ alın. Her $W_n$ açıktır. Yoğundur: $V$ ile kesişen bir açık $O$ kümesi $U_n$ ile kesişir ve $V$ ile kesişmeyen bir açık küme $\overline{V}$ ile de kesişmez, dolayısıyla $W_n$ içinde kalır. Yani $\bigcap_n W_n$, $X$ içinde yoğundur. Boş olmayan her açık $O \subseteq V$ kümesi onunla kesişir ve $V$'nin $W_n$ içindeki noktaları $U_n$ içindedir. Dolayısıyla $\bigcap_n U_n$, $V$ içinde yoğundur.

Kapalı bir alt uzayın Baire uzayı olması gerekmez. $X = (\mathbb{Q} \times \{ 0 \}) \cup (\mathbb{R} \times (0, 1))$ olsun. $D = \mathbb{R} \times (0, 1)$ açık kümesi tam metriklenebilirdir ve $X$ içinde yoğundur. $U_n$, $X$'in yoğun açık kümeleri ise $U_n \cap D$ kümeleri $D$ içinde yoğun ve açıktır, dolayısıyla kesişimleri $D$ içinde, bu yüzden $X$ içinde yoğundur. Yani $X$ bir Baire uzayıdır. $X$'in $\mathbb{Q} \times \{ 0 \}$ kapalı alt uzayı, Baire uzayı olmayan $\mathbb{Q}$'nun bir kopyasıdır.
:::

::: solution exr:cplt-lean
Mathlib, her `BaireSpace` için Baire teoremini `dense_iInter_of_isOpen` olarak, Polonya uzaylarının $G_\delta$ alt kümeleri üzerindeki teoremi ise `IsGδ.polishSpace` olarak içerir.

```lean
import Mathlib

open Topology

theorem cplt_baire {X : Type*} [TopologicalSpace X] [BaireSpace X] (U : ℕ → Set X)
    (ho : ∀ n, IsOpen (U n)) (hd : ∀ n, Dense (U n)) : Dense (⋂ n, U n) :=
  dense_iInter_of_isOpen ho hd

theorem cplt_gdelta_polish {X : Type*} [TopologicalSpace X] [PolishSpace X] {s : Set X}
    (hs : IsGδ s) : PolishSpace s :=
  hs.polishSpace

#print axioms cplt_baire
#print axioms cplt_gdelta_polish
```

Son iki satır şunu yazdırır:

```text
'cplt_baire' depends on axioms: [propext, Classical.choice, Quot.sound]
'cplt_gdelta_polish' depends on axioms: [propext, Classical.choice, Quot.sound]
```

İki ispat da `Classical.choice` kullanır. Baire teoreminin ispatı her adımda bir açık küme seçer, @thm:cplt-alexandrov ispatı ise kesişimi $G$ olan $U_n$ açık kümelerini ve tam bir $d$ metriğini seçer.
:::

::: solution exr:cplt-uniform-topology
1. Boş küme ve $X$ açıktır. Açık kümelerin birleşimi açıktır. $U_1[x] \subseteq O_1$ ve $U_2[x] \subseteq O_2$ ise $(U_1 \cap U_2)[x] \subseteq O_1 \cap O_2$ olur ve $U_1 \cap U_2$ bir dolaydır.
2. $O$, bir $W$ dolayı için $W[y] \subseteq U[x]$ olan $y$ noktalarının kümesi olsun. $y \in W[y]$ olduğundan her $y \in O$ noktası $U[x]$ içindedir. $O$ kümesi açıktır: $W[y] \subseteq U[x]$ ve $W' \circ W' \subseteq W$ ise her $z \in W'[y]$ için $W'[z] \subseteq W[y] \subseteq U[x]$ olur, dolayısıyla $W'[y] \subseteq O$ olur. Son olarak $W = U$ ile $x \in O$ olur. Yani $x$, $O \subseteq U[x]$ açık kümesinde yer alır.
3. $x$'i içeren bir açık küme, bir $U[x]$ kümesini içerir. Tersine, $N \supseteq U[x]$ olan her küme, 2. maddedeki, $x$'i içeren $O$ açık kümesini içerir. Dolayısıyla iki tür komşuluk örtüşür.
:::

::: solution exr:cplt-nn-sigma-compact
1. $K$ kompakt olsun. $\mathcal{N}$ bir Hausdorff uzayı olduğundan $K$ kapalıdır. $n$ koordinatına izdüşüm süreklidir, bu yüzden $K$'yı ayrık $\mathbb{N}$ uzayının kompakt, yani sonlu bir alt kümesine gönderir. Bu kümenin en büyük elemanı $b_n$ olsun. Tersine, $K$ kapalı ve $b$ ile sınırlıysa $K$, @thm:tych-tychonoff gereğince kompakt olan $\prod_n \{ 0, \dots, b_n \}$ kümesinin kapalı bir alt kümesidir. Dolayısıyla $K$ kompakttır.
2. Boş olmayan bir açık küme, uzunluğu $k$ olan bir $s$ için bir $N_s$ silindirini içerir ve $k$ koordinatı $N_s$ üzerinde sınırlı değildir. Yani kompakt bir kümenin içi boştur ve kapalı olduğundan hiçbir yerde yoğun olmayan bir kümedir. $\mathcal{N} = \bigcup_n K_n$ ve her $K_n$ kompakt ise $\mathcal{N} \setminus K_n$ kümeleri yoğun ve açıktır, kesişimleri boştur ve bu @cor:cplt-baire ile çelişir.
:::

::: solution exr:cplt-irrationals-nn
$k \in \mathbb{Z}$ için $\mathbb{P} \cap (k, k + 1)$ kümeleri $\mathbb{P}$ içinde açıktır ve onu örter. Her birinde $\lfloor x \rfloor = k$ sabittir, bu yüzden $x \mapsto (\lfloor x \rfloor, x - \lfloor x \rfloor)$ süreklidir. Tersi $(k, t) \mapsto k + t$ süreklidir. Dolayısıyla @thm:cplt-nn-irrationals gereğince $\mathbb{P} \cong \mathbb{Z} \times (\mathbb{P} \cap (0, 1)) \cong \mathbb{Z} \times \mathcal{N}$ olur. Birebir örten bir $\mathbb{Z} \to \mathbb{N}$ dönüşümü ayrık uzayların bir homeomorfizmasıdır ve $(k, x) \mapsto (k, x_0, x_1, \dots)$ bir $\mathbb{N} \times \mathcal{N} \to \mathcal{N}$ homeomorfizmasıdır: $\{ k \} \times N_s$ temel kümelerini $N_{k s}$ silindirlerine götürür.
:::

::: solution exr:cplt-cantor-nn
Her $N$ için, bir $n \ge N$ için $y_n = 1$ olan $y \in C$ noktalarının kümesi silindirlerin birleşimidir, dolayısıyla açıktır ve $C_\infty$ bu kümelerin kesişimidir. Dönüşüme $\psi$ diyelim. Her $y \in C_\infty$ tek bir biçimde $0^{k} 1$ bloklarına ayrılır, bu yüzden $\psi$, $C_\infty$ üzerine birebir örtendir. $x$'in ilk $k + 1$ terimi, $\psi(x)$'in ilk $x_0 + \dots + x_k + k + 1$ terimini belirler. Dolayısıyla $\psi$ süreklidir. Tersine, $\psi^{-1}(y)$'nin ilk $k + 1$ terimi yalnızca $y$'nin $(k + 1)$'inci $1$ terimine kadarki kısmına bağlıdır. Bu kısımda $y$ ile uyuşan her $z \in C_\infty$ aynı ilk $k + 1$ bloğa sahiptir. Dolayısıyla $\psi^{-1}$ süreklidir.
:::

::: solution exr:cplt-alexandroff-paper
Alexandroff'un notu, tam ve ayrılabilir bir metrik uzayın $G_\delta$ alt kümesinin tam bir metrik uzaya homeomorf olduğunu gösterir. Bu bölümün terimleriyle, bir Polonya uzayının $G_\delta$ alt kümesi Polonya uzayıdır. @thm:cplt-alexandrov ispatı ayrılabilirlik kullanmaz ve sonucu Hausdorff'un genel biçimidir. Sonuç $F_\sigma$ kümeleri için geçerli değildir. $\mathbb{Q}$ kümesi, $\{ q \}$ kapalı kümelerinin sayılabilir birleşimidir, dolayısıyla $\mathbb{R}$ içinde bir $F_\sigma$ kümesidir ve @prop:cplt-rationals gereğince tam metriklenebilir değildir.
:::

::: solution exr:cplt-weil-paper
$F$, tam bir $X$ düzgün uzayı içinde kapalı olsun; $F$'nin dolayları $U \cap (F \times F)$ kümeleridir. $\mathcal{G}$, $F$ üzerinde bir Cauchy filtresi olsun. $\mathcal{G}$'nin bir üyesini içeren $A \subseteq X$ kümeleri, $X$ üzerinde bir Cauchy filtresi oluşturur ve bu filtre bir $x$'e yakınsar. $x$'in her komşuluğu $\mathcal{G}$'nin bir üyesini içerir, bu yüzden $F$ ile kesişir ve $x \in \overline{F} = F$ olur. Dolayısıyla $F$ içinde $\mathcal{G} \to x$ olur.

$A$ tam olsun ve topolojisi Hausdorff olan bir uzayda yer alsın, ayrıca $x \in \overline{A}$ olsun. $N$, $x$'in bir komşuluğu olmak üzere $N \cap A$ kümeleri boş değildir ve $A$ üzerinde bir filtre tabanı oluşturur. Bunun filtresi bir Cauchy filtresidir: bir $U$ dolayı için $V \circ V \subseteq U$ olan simetrik bir $V$ alın, o zaman $(V[x] \cap A)^2 \subseteq U$ olur. Dolayısıyla filtre bir $a \in A$ noktasına yakınsar. $a \ne x$ ise $a$'nın ve $x$'in ayrık $N_a$ ve $N_x$ komşuluklarını alın. Filtre, $N_a$ içinde kalan bir küme ve $N_x \cap A$ kümesini içerir, dolayısıyla bunların kesişimini de içerir ve bu kesişim boştur. Bu mümkün olmadığından $x = a \in A$ olur.
:::

::: solution exr:cplt-baire-thesis
1. $F_N$, $m, n \ge N$ için $\{ x : |f_m(x) - f_n(x)| \le \varepsilon \}$ kapalı kümelerinin kesişimidir. Her $x$ için $f_n(x)$ dizisi yakınsar, dolayısıyla bir Cauchy dizisidir ve bir $N$ için $x \in F_N$ olur.
2. $O_\varepsilon$ kümesi açıktır. $W$ boş olmayan bir açık küme olsun. @exr:cplt-open-baire gereğince $W$ bir Baire uzayıdır ve $W$ içinde kapalı olan $W \cap F_N$ kümelerinin birleşimidir. Hiçbirinin iç noktası olmasaydı, $W$ içindeki tümleyenleri kesişimi boş olan yoğun açık kümeler olurdu. Dolayısıyla bir $W \cap F_N$ kümesi boş olmayan bir açık küme içerir ve bu küme $F_N$'nin içinde (iç noktalarının kümesinde) yer alır. Yani $W$, $O_\varepsilon$ ile kesişir. $F_N$'nin içi $G$ olsun ve $x \in G$ olsun. $y \in G$ için $|f_m(y) - f_N(y)| \le \varepsilon$ ifadesinde $m \to \infty$ alın; o zaman $|f(y) - f_N(y)| \le \varepsilon$ olur. $f_N$ sürekli olduğundan $x$'in, $G' \subseteq G$ olan bir komşuluğu vardır ve $G'$ üzerinde $|f_N(y) - f_N(x)| < \varepsilon$ olur. $G'$ üzerinde $|f(y) - f(x)| \le 3 \varepsilon$ elde ederiz.
3. $\bigcap_k O_{1/k}$ kümesinin bir noktasında, her $k$ için $f$ bir komşulukta en çok $3/k$ kadar değişir. Dolayısıyla $f$ orada süreklidir. Küme, yoğun açık kümelerin sayılabilir kesişimidir, bu yüzden yoğundur.
:::
