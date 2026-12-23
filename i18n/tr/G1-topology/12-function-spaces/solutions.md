---
title: Çözümler
source: content/G1-topology/12-function-spaces/solutions.md
source_hash: "d7ada099"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fsp-pointwise
1. Evet, $0$ dönüşümüne: her $x$ için $x/n$ sayıları $0$'a yaklaşır. @prop:fsp-pointwise-product gereğince dizi $\mathbb{R}^{\mathbb{R}}$ içinde $0$'a yakınsar.
2. Evet, $0$'a. $x = 0$ noktasında bütün değerler $0$'dır. $x > 0$ için büyük $n$ değerlerinde $1/n < x$ olur ve o zaman $f_n(x) = 0$ olur. $n$ değerleri büyür ama her nokta bunlardan yalnızca birini görür.
3. Evet. Her izdüşüm sürekli olduğu için $f \mapsto f(1) - f(0)$ dönüşümü süreklidir ve küme, $[0, \infty)$ kapalı kümesinin ters görüntüsüdür.
:::

::: answer chk:fsp-uniform
1. Düzgün değil: her $n$ için $x = n \pi/2$ noktasındaki değer $1$'dir, yani $\rho(f_n, 0) = 1$. Kompakt yakınsama topolojisinde evet: $[-a, a]$ üzerinde $|\sin(x/n)| \le a/n$ olur.
2. Hayır. Kompakt $[0, 1]$ uzayında bu, @prop:fsp-comparison gereğince düzgün yakınsamadır. Düzgün limit aynı zamanda noktasal limittir ve bu limit sürekli değildir. @thm:nsp-uniform-limit bunu yasaklar.
3. $K = \{ 1, 2 \}$ ve $\varepsilon = 1$ alın. $x = 1, 2$ için $|g(x)| < 1$ ise $|g(1)| < 1$ ve $|g(2)| < 3$ olur.
:::

::: answer chk:fsp-compact-open
1. Bu, her $x$ için $f(x) > 0$ olan sürekli fonksiyonların kümesidir. Düzgün metrikte açıktır: $f$ fonksiyonunun $[0, 1]$ üzerinde bir $m > 0$ minimumu vardır ve $f$ merkezli $\min(m, 1)$ yarıçaplı yuvar kümenin içinde kalır.
2. Bir dönüşüm $K \cup K'$ kümesini $U$ içine, ancak ve ancak $K$ kümesini $U$ içine ve $K'$ kümesini $U$ içine gönderiyorsa gönderir.
3. Evet. $V(\{ 0 \}, U)$ açık olduğu için $f \mapsto f(0)$ dönüşümü süreklidir ve küme, $\{ 0 \}$ kapalı kümesinin ters görüntüsüdür.
:::

::: answer chk:fsp-evaluation
1. $y \mapsto 2 y$ dönüşümü.
2. $H(x, t) = (1 - t) x$. O zaman $H_0$ birim dönüşüm olur ve $H_1 = 0$ olur.
3. Evet: $(t, x) \mapsto t x$ dönüşümü sürekli olduğu için $\gamma$, @thm:fsp-exponential-law teoreminin 1. maddesi gereğince süreklidir. Düzgün metrik için bu bir yol değildir: $s \ne t$ için $\rho(\gamma(s), \gamma(t)) = \sup_x \min(|s - t| |x|, 1) = 1$ olur.
:::

::: answer chk:fsp-ascoli
1. Evet: ailenin her dönüşümü için $|f(y) - f(x)| = |y - x|$ olur, yani $\delta = \varepsilon$ işe yarar. $x$ noktasındaki değerler $[x, x + 1]$ içinde kalır, bu yüzden aile noktasal sınırlıdır ve kapanışı @thm:fsp-ascoli gereğince kompakttır.
2. Hayır: her noktadaki değerler $\mathbb{R}$'yi doldurur. Aile eş süreklidir, dolayısıyla kapanışının kompakt olmamasının tek nedeni eksik olan sınırdır.
3. Her açık örtünün limiti içeren bir üyesi vardır. Bu üye, belli bir indisten sonraki bütün terimleri içerir ve sonlu sayıda başka üye diğer terimleri örter. $X$ yerel kompakt Hausdorff ise @thm:fsp-ascoli, dizinin eş sürekli olduğunu gösterir.
:::

::: answer chk:fsp-looking-back
1. Ascoli teoremi (@thm:fsp-ascoli), $\prod_x C_x$ çarpımı için Tychonoff teoremini kullanır. Üstel yasa (@thm:fsp-exponential-law) 1. maddesinde tüp lemmasını kullanır.
2. Bölüm 5 yerel kompaktlığı tanımladı ve tüp lemmasını ispatladı. Bölüm 11 ise @lem:cplt-lch-closures içindeki küçük kompakt kapanışları verdi. @thm:fsp-evaluation ispatı bunları kullanır.
:::

## Alıştırmalar

::: solution exr:fsp-neighbourhoods
Noktasal bir komşuluk $\{ g : |g(0)| < 1 \}$ kümesidir. Kompakt yakınsama için bir komşuluk $B_{[-1, 1]}(0, 1)$ kümesidir, yani $[-1, 1]$ üzerinde $|g(x)| < 1$ olan dönüşümlerin kümesidir. Düzgün bir komşuluk, $\{ g : \rho(g, 0) < 1/2 \}$ yuvarıdır. $g(x) = x^2/100$ dönüşümü ilk ikisinin içindedir, çünkü $g(0) = 0$ olur ve $[-1, 1]$ üzerinde $|g| \le 1/100$ olur. Üçüncünün içinde değildir: $|x| \ge 10$ için $g(x) \ge 1$ olur, yani $\rho(g, 0) = 1$ olur.
:::

::: solution exr:fsp-powers
Noktasal olarak evet: her $x \in [0, 1)$ için $x^n \to 0$ olur. Kompakt-açık topolojide evet: kompakt bir $K \subseteq [0, 1)$ kümesinin $a < 1$ olan en büyük bir noktası vardır, dolayısıyla $\sup_K x^n = a^n \to 0$ olur ve @thm:fsp-compact-open-metric, $0$'a yakınsamayı verir. Düzgün metrikte hayır. Düzgün limit aynı zamanda noktasal limittir, yani $0$ olurdu, ama her $n$ için $\sup_{[0, 1)} x^n = 1$ olur. Dolayısıyla $\rho(f_n, 0) = 1$ olur.
:::

::: solution exr:fsp-homotopy-plane
$H((\cos s, \sin s), t) = (2 t + \cos s, \sin s)$ olsun. $H$ süreklidir, $H_0 = f$ ve $H_1 = g$ olur. Her $H_t$, $f$ çemberinin $(2 t, 0)$ vektörü kadar kaydırılmış hâlidir, bu yüzden her $H_t$ birebirdir.
:::

::: solution exr:fsp-pointwise-product
$f_i \to f$ olsun ve $x \in X$ alın. $U$, $Y$'nin $f(x) \in U$ olan bir açık kümesi olsun. $\{ g : g(x) \in U \}$ kümesi $f$'nin açık bir komşuluğudur, bu yüzden @def:fil-net-limit gereğince belli bir indisten sonraki bütün $i$ için $f_i$'yi içerir. O zaman bu $i$ değerleri için $f_i(x) \in U$ olur, dolayısıyla $f_i(x) \to f(x)$ olur.

Tersine, her $x$ için $f_i(x) \to f(x)$ olsun ve $W$, $f$'nin bir komşuluğu olsun. $W$, $f$'yi içeren $\{ g : g(x_k) \in U_k \text{ şu değerler için: } k = 1, \dots, m \}$ biçiminde bir temel küme içerir. Her $k$ için, bütün $i \ge i_k$ değerlerinde $f_i(x_k) \in U_k$ olacak şekilde bir $i_k$ indisi vardır. İndis kümesi yönlendirilmiş olduğundan, öyle bir $i_0$ vardır ki her $k$ için $i_0 \ge i_k$ olur. $i \ge i_0$ için $f_i$ dönüşümü temel kümenin içindedir, dolayısıyla $f_i \to f$ olur.
:::

::: solution exr:fsp-discrete
$X$'in her alt kümesi açıktır, bu yüzden her ters görüntü açıktır ve her dönüşüm süreklidir. $X$'in her noktası açık bir kümedir, dolayısıyla $X$'in kompakt bir kümesini sonlu sayıda nokta örter ve küme sonludur. $K = \{ x_1, \dots, x_k \}$ için şu eşitlik geçerlidir:
$$ V(K, U) = \{ f : f(x_1) \in U \} \cap \dots \cap \{ f : f(x_k) \in U \} , $$
yani $V(K, U)$, çarpım topolojisinin alt taban kümelerinin sonlu bir kesişimidir. Tersine, çarpım topolojisinin her $\{ f : f(x) \in U \}$ alt taban kümesi $V(\{ x \}, U)$ kümesidir. Böylece her alt taban diğer topolojinin içinde kalır ve iki topoloji eşittir.
:::

::: solution exr:fsp-convex
$f, g \colon X \to C$ sürekli olsun ve $H(x, t) = (1 - t) f(x) + t g(x)$ alın. $C$ dışbükey olduğu için $H(x, t) \in C$ olur. Sürekli dönüşümlerin toplamları ve çarpımları sürekli olduğundan $H$ süreklidir. Dolayısıyla $H$, $f$'den $g$'ye bir homotopidir. @thm:fsp-exponential-law teoreminin 1. maddesi gereğince $t \mapsto H_t$ dönüşümü, $C(X, C)$ içinde $f$'den $g$'ye bir yoldur. Böylece $C$ boş değilse $C(X, C)$ yol bağlantılıdır. @prop:fsp-homotopy-paths önermesinin bu yarısı $X$ üzerinde hiçbir koşul istemez, bu yüzden sonuç her $X$ uzayı için geçerlidir.
:::

::: solution exr:fsp-lean
Mathlib, $C(X, Y)$ üzerine kompakt-açık topolojiyi koyar. Değerlendirme `continuous_eval` ile verilir ve üstel yasanın iki yarısı `ContinuousMap.curry` ile `ContinuousMap.uncurry`'dir.

```lean
import Mathlib

theorem fsp_eval {X Y : Type*} [TopologicalSpace X] [TopologicalSpace Y] [LocallyCompactSpace X] :
    Continuous (fun p : C(X, Y) × X => p.1 p.2) :=
  continuous_eval

theorem fsp_curry {X Y Z : Type*} [TopologicalSpace X] [TopologicalSpace Y] [TopologicalSpace Z]
    (f : C(X × Y, Z)) : ∃ g : C(X, C(Y, Z)), ∀ x y, g x y = f (x, y) :=
  ⟨f.curry, fun _ _ => rfl⟩

theorem fsp_uncurry {X Y Z : Type*} [TopologicalSpace X] [TopologicalSpace Y] [TopologicalSpace Z]
    [LocallyCompactSpace Y] (g : C(X, C(Y, Z))) : ∃ f : C(X × Y, Z), ∀ x y, f (x, y) = g x y :=
  ⟨g.uncurry, fun _ _ => rfl⟩

#print axioms fsp_eval
#print axioms fsp_curry
#print axioms fsp_uncurry
```

Son üç satır şunu yazdırır:

```text
'fsp_eval' depends on axioms: [propext, Classical.choice, Quot.sound]
'fsp_curry' depends on axioms: [propext, Classical.choice, Quot.sound]
'fsp_uncurry' depends on axioms: [propext, Classical.choice, Quot.sound]
```

Mathlib'in `LocallyCompactSpace` koşulu yalnızca her noktanın kompakt komşuluklardan oluşan bir tabanı olmasını ister ve Hausdorff koşulu aramaz, bu yüzden bu ifadeler @thm:fsp-evaluation teoreminden biraz daha geneldir. `curry` ve `uncurry` dönüşümleri $f$ ve $g$ ile tanım gereği uyuşur, bu yüzden `rfl` eşitlikleri kapatır. Sürekli olduklarının ispatları, kompakt kümeler hakkındaki genel olgular yoluyla `Classical.choice` kullanır.
:::

::: solution exr:fsp-closure-dense
$h \in \mathbb{R}^{[0, 1]}$ olsun ve $W$, $h$'nin bir komşuluğu olsun. $W$, $x_1 < \dots < x_k$ noktalarıyla ve $h(x_i)$ değerini içeren $U_i$ açık aralıklarıyla verilen bir temel küme içerir. $g$ dönüşümü, $[0, x_1]$ üzerinde $h(x_1)$, $[x_k, 1]$ üzerinde $h(x_k)$ olsun ve her $[x_i, x_{i + 1}]$ üzerinde $g(x_i) = h(x_i)$ olacak şekilde doğrusal olsun. O zaman $g$ süreklidir ve $g(x_i) = h(x_i) \in U_i$ olur, yani $g \in W$ olur. Her noktanın her komşuluğu $C([0, 1], \mathbb{R})$ ile kesiştiği için bu küme yoğundur.
:::

::: solution exr:fsp-eval-rationals
Önce, $\mathbb{Q}$'nun kompakt bir $K$ alt kümesinin içi boştur. $K$, $a < b$ için $(a, b) \cap \mathbb{Q}$ kümesini içerseydi, $(a, b)$ içinde bir irrasyonel $r$ ve $(a, b)$ içinde $q_n \to r$ olan rasyonel sayılar $q_n$ alırdık. $(q_n)$ dizisinin her alt dizisi $\mathbb{R}$ içinde $r$'ye yaklaşır, bu yüzden $\mathbb{Q}$ içinde limiti yoktur. Kompakt bir metrik uzay dizisel kompakt olduğundan bu bir çelişkidir.

$0$, sıfır dönüşümünü de göstersin ve $\operatorname{ev}$ dönüşümünün $(0, 0)$ noktasında sürekli olduğunu varsayın. Sıfır dönüşümünün bir $W$ komşuluğu ve $\mathbb{Q}$ içinde $0 \in N$ olan bir açık $N$ vardır ve $\operatorname{ev}(W \times N) \subseteq (-1, 1)$ olur. Her $j$ için $0 \in U_j$ olacak şekilde $W = V(K_1, U_1) \cap \dots \cap V(K_m, U_m)$ alabiliriz. $K = K_1 \cup \dots \cup K_m$ olsun, bu kompakt bir kümedir. İçi boş olduğu için $N$ içinde $K$'de olmayan bir $q$ vardır. $K$ boşsa $g = 2$ alın. Aksi hâlde $K$ kapalıdır, dolayısıyla $d(q, K) > 0$ olur. Şu fonksiyonu tanımlayın:
$$ g(x) = 2 \min \bigl( 1, d(x, K)/d(q, K) \bigr) . $$
O zaman $g$ süreklidir, her $K_j$ üzerinde $g = 0$ olur, yani $g \in W$ olur ve $g(q) = 2$ olur. Dolayısıyla $\operatorname{ev}(g, q) \notin (-1, 1)$ olur ve bu bir çelişkidir.
:::

::: solution exr:fsp-metric-r
$p_n(f, g) = \min(\sup_{|x| \le n} |f(x) - g(x)|, 1)$ yazın. Her $p_n$ simetriktir ve üçgen eşitsizliğini sağlar, dolayısıyla $D$ de sağlar ve $D \le 1$ olur. $D(f, g) = 0$ ise her $[-n, n]$ üzerinde $f = g$ olur, yani $f = g$ olur. Demek ki $D$ bir metriktir.

Topolojiler aynıdır. $0 < \varepsilon < 1$ ve $K \subseteq [-n, n]$ kompakt olsun. $D(f, g) < 2^{-n} \varepsilon$ ise $p_n(f, g) < \varepsilon$ olur, yani $g \in B_K(f, \varepsilon)$ olur. Böylece her $B_K(f, \varepsilon)$ kümesi $D$ için açıktır, çünkü her $g$ noktasının, kümenin içinde kalan bir $B_K(g, \delta)$ kümesi vardır. Tersine, $r > 0$ olsun ve $2^{-N} < r/2$ olacak şekilde bir $N$ alın. $g \in B_{[-N, N]}(f, r/2)$ ise $n \le N$ için $p_n(f, g) < r/2$ olur ve
$$ D(f, g) < \sum_{n \le N} 2^{-n} \frac{r}{2} + \sum_{n > N} 2^{-n} < \frac{r}{2} + 2^{-N} < r . $$
Dolayısıyla her $D$-yuvarı kompakt yakınsama için açıktır. @thm:fsp-compact-open-metric gereğince bu, kompakt-açık topolojidir.

$(f_k)$, $D$ için bir Cauchy dizisi olsun. İlk tahmin, $(f_k)$ dizisinin her $[-n, n]$ üzerinde düzgün Cauchy olduğunu gösterir. @prop:nsp-uniformly-cauchy gereğince dizi $[-n, n]$ üzerinde düzgün yakınsar ve aralıklar üzerindeki limitler birbiriyle uyuşur. Yani her $[-n, n]$ üzerinde $f_k \to f$ düzgün yakınsar ve @thm:nsp-uniform-limit gereğince $f$ her $(-n, n)$ üzerinde süreklidir. Dolayısıyla $f$ süreklidir ve ikinci tahmin gereğince $D(f_k, f) \to 0$ olur.
:::

::: solution exr:fsp-regular
$\{ f : f(K) \subseteq F \}$ kümesi, her $K \subseteq X$ ve her kapalı $F$ için kapalıdır. Tümleyeni, $x \in K$ üzerinden $V(\{ x \}, Y \setminus F)$ açık kümelerinin birleşimidir.

$Y$ regüler olduğu için bir Hausdorff uzayıdır ve @prop:fsp-hausdorff gereğince $C(X, Y)$ de bir Hausdorff uzayıdır. Dolayısıyla bir $T_1$ uzayıdır ve @prop:sax-regular-nbhd kullanılabilir. $f \in W = V(K_1, U_1) \cap \dots \cap V(K_m, U_m)$ olsun. Bir $j$ sabitleyin. Her $y \in f(K_j)$ için $\overline{O_y} \subseteq U_j$ olan bir açık $O_y \ni y$ vardır. Bu kümelerin sonlu sayıda tanesi kompakt $f(K_j)$ kümesini örter; bunların birleşimi $O_j$ olsun. O zaman $\overline{O_j}$, bu kümelerin kapanışlarının birleşimidir, yani $\overline{O_j} \subseteq U_j$ olur. Şimdi şu kapsamalar geçerlidir:
$$ f \in V(K_j, O_j) \subseteq \{ g : g(K_j) \subseteq \overline{O_j} \} \subseteq V(K_j, U_j) . $$
Ortadaki kümelerin $j$ üzerinden kesişimi kapalı bir kümedir. Bu küme, $f$'yi içeren $\bigcap_j V(K_j, O_j)$ açık kümesini içerir ve $W$'nin içinde kalır. Dolayısıyla $C(X, Y)$ regülerdir.
:::

::: solution exr:fsp-ascoli-sin
Aile $0$ noktasında eş sürekli değildir. $N$, $0$'ın bir komşuluğu olsun ve $N$ içinde $y > 0$ olan bir $y$ alın. $t = \pi/(2 y)$ için $|f_t(y) - f_t(0)| = 1$ olur. Dolayısıyla hiçbir $N$, $\varepsilon = 1/2$ için işe yaramaz. @thm:fsp-ascoli gereğince ailenin kapanışı kompakt değildir.

$(t, x) \mapsto \sin(t x)$ dönüşümü $[-1, 1] \times \mathbb{R}$ üzerinde süreklidir. @thm:fsp-exponential-law teoreminin 1. maddesi gereğince $[-1, 1]$'den $C(\mathbb{R}, \mathbb{R})$'ye giden $t \mapsto f_t$ dönüşümü süreklidir. Dolayısıyla bu dönüşümün $\{ f_t : |t| \le 1 \}$ görüntüsü @thm:tcpt-image gereğince kompakttır.
:::

::: solution exr:fsp-fox-paper
Fox bir $X$ uzayı, bir $Y$ uzayı ve sürekli $X \to Y$ dönüşümlerinin $F$ kümesini alır. $x$ değişkenine göre sürekli olan bir $h \colon X \times T \to Y$ dönüşümü bir $h^* \colon T \to F$ dönüşümü verir. Fox, $F$ üzerinde öyle bir topoloji arar ki her $T$ uzayı için $h^*$ ancak ve ancak $h$ sürekliyse sürekli olsun [@fox1945]. $T = [0, 1]$ için $h$ bir homotopidir ve $h^*$, $F$ içinde bir yoldur, bu yüzden böyle bir topoloji homotopileri yollarla aynı yapar. Bu, @prop:fsp-homotopy-paths önermesidir.

Fox, $X$ yerel kompakt olduğunda kompakt-açık topolojinin bu özelliğe sahip olduğunu not eder. Bu, çarpanların sırası değişmiş hâliyle @thm:fsp-exponential-law teoremidir. Ayrıca ayrılabilir bir $X$ metrik uzayı için böyle bir topolojinin yalnızca $X$ yerel kompakt olduğunda var olduğunu gösterir. Dolayısıyla teoremimizin 2. maddesi, genel olarak $Y$ üzerindeki koşulunu gerektirir.
:::

::: solution exr:fsp-arens-paper
$\tau$, $\operatorname{ev}$ dönüşümünü sürekli yapan bir $C(X, Y)$ topolojisi olsun. Her $V(K, U)$ kümesinin $\tau$ için açık olduğunu gösteririz. $f \in V(K, U)$ olsun. Her $x \in K$ için $\operatorname{ev}(f, x) = f(x) \in U$ olur. $\operatorname{ev}$ sürekli olduğu için, bütün $g \in W_x$ ve $y \in N_x$ için $g(y) \in U$ olacak şekilde $f$'yi içeren $\tau$-açık bir $W_x$ ve $x$'i içeren açık bir $N_x$ vardır. Bu, kompakt $\{ f \} \times K$ kümesi için tüp lemmasıdır. Sonlu sayıda $N_{x_1}, \dots, N_{x_m}$ kümesi $K$'yı örter. $W = W_{x_1} \cap \dots \cap W_{x_m}$ olsun, bu $f$'yi içeren $\tau$-açık bir kümedir. $g \in W$ ve $y \in K$ için $y \in N_{x_i}$ olan bir $i$ alın. O zaman $g(y) \in U$ olur. Dolayısıyla $W \subseteq V(K, U)$ olur ve $V(K, U)$ kümesi $\tau$-açıktır.

Böylece $\tau$, $X$ üzerinde hiçbir koşul olmadan kompakt-açık topolojiden daha incedir. Yerel kompakt Hausdorff bir $X$ için kompakt-açık topolojinin kendisi $\operatorname{ev}$ dönüşümünü sürekli yapar (@thm:fsp-evaluation). Dolayısıyla bu, böyle topolojilerin en kabasıdır [@arens1946].
:::

::: solution exr:fsp-ascoli-paper
Ascoli, $[a, b]$ kapalı aralığı üzerindeki $y = f(x)$ eğrilerinin bir ailesini inceler [@ascoli1884]. Koşulu şudur: her $\varepsilon > 0$ için, ailenin bütün eğrileri için aynı anda, $|x - x'| < \delta$ olduğunda $|f(x) - f(x')| < \varepsilon$ olacak şekilde ortak bir $\delta > 0$ vardır. N3'ün diliyle aile düzgün eş süreklidir (@def:asc-uniformly-equicontinuous). Kompakt aralıkta bu, her noktada eş süreklilikle aynıdır (@thm:asc-uniform-equicontinuity), yani bu bölümün diliyle aile eş süreklidir. Değerler üzerinde bir sınır varsa Ascoli teoremi düzgün yakınsak bir alt dizi verir ve karşıtını Arzelà ispatlamıştır [@arzela1895].
:::
