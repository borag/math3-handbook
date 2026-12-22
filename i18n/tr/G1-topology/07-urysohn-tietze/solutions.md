---
title: Çözümler
source: content/G1-topology/07-urysohn-tietze/solutions.md
source_hash: "7e155212"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ury-metric
1. Burada $g(x) = |x|/(|x| + |x - 1|)$. $[0, 1]$ üzerinde bu fonksiyon $x$'tir. $x < 0$ için $-x/(1 - 2x) < \tfrac12$, $x > 1$ için $x/(2x - 1) > \tfrac12$ olur. Böylece $U_r = \{ x < 0 : -x < r(1 - 2x) \} \cup [0, r)$. $r < \tfrac12$ için $-x(1 - 2r) < r$ koşulu $U_r = (-r/(1 - 2r), r)$ verir ve $U_{1/2} = (-\infty, \tfrac12)$. $\tfrac12 < r < 1$ için $x < r(2x - 1)$ koşulunu sağlayan $x > 1$ noktaları $x > r/(2r - 1)$ olanlardır, yani $U_r = (-\infty, r) \cup (r/(2r - 1), \infty)$ ve $U_1 = \mathbb{R} \setminus \{ 1 \}$.
2. Bir $x < 1$ noktası ancak ve ancak $r > x$ ise $U_r$ içindedir, dolayısıyla $x < 1$ için $f(x) = \max(x, 0)$ ve $x \ge 1$ için $f(x) = 1$. $\overline{U_r} = (-\infty, r] \subseteq U_s$ kapanış koşulu $r < s$ için sağlanır.
3. $s$ noktası $x \notin U_s$ sonucunu verir. $r$ noktası, $X \setminus \overline{U_r}$ açık kümesinin $x$'i içermesi için gerekir: $\overline{U_r} \subseteq U_s$ koşulu $x \notin U_s$ bilgisini $x \notin \overline{U_r}$ bilgisine çevirir. Tek bir nokta ile yalnızca $x \notin U_s$ bilirdik ve $U_s$'nin tümleyeninin açık olması gerekmez.
:::

::: answer chk:ury-lemma
1. $U_{1/4}$ ve $U_{3/4}$ kümeleri; $\overline{U_0} \subseteq U_{1/4} \subseteq \overline{U_{1/4}} \subseteq U_{1/2}$ ve $\overline{U_{1/2}} \subseteq U_{3/4} \subseteq \overline{U_{3/4}} \subseteq U_1$ ile birlikte.
2. $U_r = [0, \tfrac54 + \tfrac34 r)$ alın. O zaman $U_0 = [0, \tfrac54)$ kümesi $A$'yı içerir, $U_1 = [0, 2) = X \setminus B$ ve $\overline{U_r} = [0, \tfrac54 + \tfrac34 r]$ kümesi $r < s$ için $U_s$ içinde kalır. Bunlar $f = 0$ ($[0, \tfrac54]$ üzerinde), $f(x) = (4x - 5)/3$ ($[\tfrac54, 2]$ üzerinde) ve $f = 1$ ($[2, 3]$ üzerinde) fonksiyonunu tanımlar.
3. Her $U_{k+1}$, $U_k$'nin kapanışını içerir. Bu yüzden $U_k$ tüm ızgara değilse $U_{k+1}$, $U_k$'den en az bir piksel fazladır. $U_0$'dan $U_{2^n}$'ye giden $2^n$ adım, $A$ ile $B$ arasında en az $2^n$ piksel ister ve sonlu bir ızgarada sonlu sayıda piksel vardır.
:::

::: answer chk:ury-tietze
1. $(-\infty, 0]$ üzerinde $F = 1$, $[0, 1]$ üzerinde $F(x) = 1 - 2x$ ve $[1, \infty)$ üzerinde $F = -1$ olan fonksiyon.
2. Adımda: $A_-$ ve $A_+$ kümeleri $A$ içinde kapalıdır ve @thm:ury-urysohn teoreminin uygulanabilmesi için $X$ içinde kapalı olmaları gerekir.
3. $A$ üzerinde $|f - S_N|$ hatası yalnızca en çok $(\tfrac23)^N$'dir ve $0$ olması gerekmez. $F$ toplamı $S_N$'nin limitidir ve $A$ üzerinde hatalar $0$'a yakınsar, dolayısıyla orada $F = f$.
:::

::: answer chk:ury-partitions
1. Fonksiyonun $0$ olmadığı küme $(0, \pi)$'dir, dolayısıyla destek $[0, \pi]$'dir.
2. $W_1, \dots, W_n$ kümeleri $X$'i örter, dolayısıyla bir $x$ noktası bir $W_i$ içinde yer alır. Orada $\psi_i(x) = 1$ ve diğer terimler en az $0$'dır.
3. Bölüm dönüşümü $\mathbb{R}$'nin her kopyasında birebirdir ve açıktır, dolayısıyla her kopyayı bir açık kümeye homeomorf olarak gönderir ve bu iki küme iki orijinli doğruyu örter.
:::

::: answer chk:ury-completely-regular
1. $\{ x \}$ ve $F$ üzerinde @thm:ury-urysohn teoremini kullanmak için $\{ x \}$ kümesi kapalı olmalıdır.
2. Hayır. @ex:sax-k-line gereğince regüler değildir ve tam regüler bir uzay @prop:ury-hierarchy gereğince regülerdir.
3. $\{ y \}$ kümesi kapalıdır ve $x$'i içermez, dolayısıyla $f(x) = 0$ ve $f(y) = 1$ olan sürekli bir $f \colon X \to [0, 1]$ vardır. $e(x)$'in $f$ koordinatı $0$, $e(y)$'ninki $1$'dir.
:::

## Alıştırmalar

::: solution exr:ury-metric-formula
Uzaklıklar şöyledir: $d(x, A) = \max(x, 0)$; $d(x, B)$ ise $x \le 2$ iken $2 - x$, $[2, 3]$ üzerinde $0$ ve $x \ge 3$ iken $x - 3$'tür. Böylece $(-\infty, 0]$ üzerinde $g = 0$, $[0, 2]$ üzerinde $g(x) = x/2$, $[2, 3]$ üzerinde $g = 1$ ve $x \ge 3$ için $g(x) = x/(2x - 3)$ olur. $[3, \infty)$ üzerinde fonksiyon $1$'den $\tfrac12$'ye doğru düşer ve $\tfrac12$'nin üstünde kalır. Dolayısıyla $\{ g < \tfrac14 \} = (-\infty, \tfrac12)$ ve $\{ g < \tfrac12 \} = (-\infty, 1)$. $x > 3$ için ancak ve ancak $x > \tfrac92$ ise $x/(2x - 3) < \tfrac34$ olur, dolayısıyla $\{ g < \tfrac34 \} = (-\infty, \tfrac32) \cup (\tfrac92, \infty)$.
:::

::: solution exr:ury-partition-03
$\varphi_1$, $[0, \tfrac54]$ üzerinde $1$, $[\tfrac54, \tfrac74]$ üzerinde $\varphi_1(x) = \tfrac72 - 2x$ ve $[\tfrac74, 3]$ üzerinde $0$ olsun ve $\varphi_2 = 1 - \varphi_1$ alın. İkisi de $[0, 1]$ değerli ve süreklidir. $\varphi_1$'in desteği $[0, \tfrac74] \subseteq [0, 2)$, $\varphi_2$'nin desteği $[\tfrac54, 3] \subseteq (1, 3]$'tür.
:::

::: solution exr:ury-supports
1. Fonksiyonun $0$ olmadığı noktaların kümesi $(-1, 1)$'dir, dolayısıyla destek $[-1, 1]$'dir.
2. Fonksiyon $0$'da ve $k$ sıfırdan farklı bir tam sayı olmak üzere $1/(k\pi)$ noktalarında $0$'dır. Fonksiyonun $0$ olmadığı küme $\mathbb{R}$ içinde yoğundur, dolayısıyla destek $\mathbb{R}$'dir.
3. Fonksiyonun $0$ olmadığı noktaların kümesi $(0, \infty)$'dur, dolayısıyla destek $[0, \infty)$'dir.
:::

::: solution exr:ury-converse-proof
$A$ ve $B$ ayrık kapalı kümeler olsun ve $f$ ifadedeki gibi olsun. $U = f^{-1}([0, \tfrac12))$ ve $V = f^{-1}((\tfrac12, 1])$ kümeleri, $f$ sürekli olduğu için açıktır. Bunlar ayrıktır; $A$ üzerinde $f = 0$ olduğundan $A \subseteq U$ ve $B$ üzerinde $f = 1$ olduğundan $B \subseteq V$. $T_1$ özelliğiyle birlikte $X$ normaldir.
:::

::: solution exr:ury-cr-regular
$X$ tam regüler, $F$ kapalı ve $x \notin F$ olsun. $f(x) = 0$ ve $F$ üzerinde $f = 1$ olan bir $f$ alın. O zaman $f^{-1}([0, \tfrac12))$ ve $f^{-1}((\tfrac12, 1])$ kümeleri sırasıyla $x$'i ve $F$'yi içeren ayrık açık kümelerdir. $T_1$ özelliğiyle birlikte $X$ regülerdir.
:::

::: solution exr:ury-extend-gap
Boşluklar $(-\infty, 0)$, $(0, 1)$, $(1, 2)$ ve $(3, \infty)$'dur. Yöntem şunu verir: $(-\infty, 0]$ üzerinde $F = 1$, $[0, 1]$ üzerinde $F(x) = 1 - 2x$, $f(2) = -1$ olduğundan $[1, 2]$ üzerinde $F = -1$, sonra $[2, 3]$ üzerinde $F(x) = 2x - 5$ ve $[3, \infty)$ üzerinde $F = 1$. Parçalar uçlarda uyuşur, dolayısıyla $F$, @thm:tmap-pasting gereğince süreklidir ve $|F| \le 1$. İkinci bir genişleme, $[0, 1]$ üzerinde $1 - 2x$ yerine $\cos \pi x$ alır; bu da $1$'den $-1$'e gider ve $[-1, 1]$ içinde kalır.
:::

::: solution exr:ury-tietze-normal
$A$ ve $B$ ayrık kapalı kümeler olsun. $A$ üzerinde $f = 0$ ve $B$ üzerinde $f = 1$ olan $f$ fonksiyonu, $A$ ve $B$ kümeleri $A \cup B$ içinde kapalı olduğundan, @thm:tmap-pasting gereğince kapalı $A \cup B$ kümesi üzerinde süreklidir. Varsayım gereğince bu fonksiyon sürekli bir $F \colon X \to [0, 1]$ fonksiyonuna genişler. O zaman @prop:ury-converse gereğince $X$ normaldir.
:::

::: solution exr:ury-sorgenfrey-cr
Sorgenfrey doğrusu regüler olduğu için bir $T_1$ uzayıdır. $F$ kapalı ve $x \notin F$ olsun. $[x, b)$ taban kümesi $X \setminus F$ açık kümesi içinde yer alır. $[x, b)$ üzerinde $f = 0$ ve başka yerde $f = 1$ olsun. $[x, b)$ kümesi açıktır ve tümleyeni $(-\infty, x) \cup [b, \infty)$ açık olduğundan kapalıdır. Dolayısıyla her kümenin $f$ altındaki ters görüntüsü $\varnothing$, $[x, b)$, tümleyeni ve $\mathbb{R}$'den biridir ve hepsi açıktır, dolayısıyla $f$ süreklidir. $\mathbb{R}$ üzerinde $[x, b)$ kümesi açık değildir, dolayısıyla orada $f$ sürekli değildir: $x$'te sıçrar.
:::

::: solution exr:ury-dyadic-compute
1. İki küme de tam sütunların birleşimidir. Sütunların bir birleşiminin kapanışı ve adım uzaklığı yine sütunların birleşimidir, dolayısıyla her $U_k$ sütunların bir birleşimidir ve fonksiyon yalnızca $x$'e bağlıdır. $3$ derinliğinde değerler $7, 20, 33, 46, 60, 73, 87$ ve $100$ sütunlarında değişir, yani yaklaşık $13$ sütun arayla, $6$ derinliğinde ise yaklaşık her $1.7$ sütunda bir.
2. $U_0$ kümesi $A$'nın kapanışıdır, yani $x \le 6$ sütunlarıdır ve $U_{128}$, $B$'nin tümleyenidir, yani $x \le 113$ sütunlarıdır. $128$ adımın her biri en az bir sütun ekler ama $7$'den $113$'e yalnızca $107$ sütun vardır.
3. Adımlarla, şeritler arasında $d(x, A) = x - 5$ ve $d(x, B) = 114 - x$ olur, dolayısıyla metrik fonksiyon $(x - 5)/109$'dur. $6$ derinliğinde iki fonksiyon her sütunda $0.03$'ten az, $3$ derinliğinde yaklaşık $0.13$ farklıdır. Fark, $1/2^n$ katlarına yuvarlamadan ve kurulumdaki kapanışlardan gelir.
:::

::: solution exr:ury-lean
$(-\infty, \tfrac12)$ ve $(\tfrac12, \infty)$ kümelerinin Urysohn fonksiyonu altındaki ters görüntüleri, aranan açık kümelerdir.

```lean
example {X : Type*} [TopologicalSpace X] [NormalSpace X] {s t : Set X}
    (hs : IsClosed s) (ht : IsClosed t) (hd : Disjoint s t) :
    ∃ U V : Set X, IsOpen U ∧ IsOpen V ∧ s ⊆ U ∧ t ⊆ V ∧ Disjoint U V := by
  obtain ⟨f, hfs, hft, -⟩ := exists_continuous_zero_one_of_isClosed hs ht hd
  refine ⟨f ⁻¹' Set.Iio (1 / 2), f ⁻¹' Set.Ioi (1 / 2),
    isOpen_Iio.preimage f.continuous, isOpen_Ioi.preimage f.continuous, ?_, ?_, ?_⟩
  · intro x hx
    have h0 : f x = 0 := by simpa using hfs hx
    show f x < 1 / 2
    rw [h0]
    norm_num
  · intro x hx
    have h1 : f x = 1 := by simpa using hft hx
    show (1 : ℝ) / 2 < f x
    rw [h1]
    norm_num
  · rw [Set.disjoint_left]
    intro x hx hx'
    exact lt_asymm (show f x < 1 / 2 from hx) (show (1 : ℝ) / 2 < f x from hx')
```
:::

::: solution exr:ury-manifold-proof
1. $U_i$ üzerinde $g_i = \varphi_i h_i$ ve $X \setminus \operatorname{supp} \varphi_i$ üzerinde $g_i = 0$ olsun. Kesişimde $\varphi_i = 0$ olduğundan iki kural uyuşur. İki küme açıktır ve $\operatorname{supp} \varphi_i \subseteq U_i$ olduğundan $X$'i örter. Her kural kendi kümesi üzerinde süreklidir, dolayısıyla $g_i$, @thm:tmap-pasting gereğince süreklidir.
2. $F(x) = F(y)$ olsun. $\sum_i \varphi_i(x) = 1$ olduğundan bir $\varphi_i(x) > 0$ vardır ve o zaman $\varphi_i(y) = \varphi_i(x) > 0$. Dolayısıyla $x$ ve $y$, $\operatorname{supp} \varphi_i \subseteq U_i$ içinde yer alır ve $\varphi_i(x) h_i(x) = \varphi_i(y) h_i(y)$ eşitliği $h_i(x) = h_i(y)$ verir. $h_i$ haritası birebirdir, dolayısıyla $x = y$.
3. $F$ dönüşümü, kompakt $X$ uzayından görüntüsüne, yani bir Hausdorff uzayına giden sürekli bir birebir örten dönüşümdür. @thm:tcpt-homeomorphism gereğince görüntüsü üzerine bir homeomorfizmadır, dolayısıyla bir gömmedir.
:::

::: solution exr:ury-cube-proof
1. $[0, 1]$ aralığı bir metrik uzaydır, dolayısıyla @thm:sax-metric-normal gereğince normaldir ve @prop:ury-hierarchy gereğince tam regülerdir. $[0, 1]^J$ çarpımı ve her alt uzayı, önermenin 3. maddesi gereğince tam regülerdir. Bunlardan birine homeomorf olan bir uzay da tam regülerdir.
2. $x \ne y$ olsun. $\{ y \}$ kümesi kapalıdır, dolayısıyla $f(x) = 0$ ve $f(y) = 1$ olan bir $f \in J$ vardır. O zaman $e(x)$ ve $e(y)$, $f$ koordinatında farklıdır.
3. $p_f(e(y)) = f(y) < 1$ olan bir $y \in X$ alın. $U$ dışında $f = 1$ olduğundan $y \in U$. Dolayısıyla $e(U)$, $e(X) \cap p_f^{-1}([0, 1))$ kümesini içerir; bu küme $e(X)$ içinde açıktır ve $e(x)$'i içerir. Böylece $e(U)$, $e(X)$ içinde açıktır. $e$ dönüşümü sürekli, birebir ve görüntüsü üzerine açıktır, dolayısıyla bir gömmedir.
:::

::: solution exr:ury-moore-cr
Moore düzlemi regüler olduğu için bir $T_1$ uzayıdır. $D$ diski, $(u - a)^2 + (v - \varepsilon)^2 < \varepsilon^2$, yani $(u - a)^2 + v^2 < 2 \varepsilon v$ koşulunu sağlayan noktalar kümesidir. Dolayısıyla $v > 0$ için $q(u, v) = ((u - a)^2 + v^2)/(2 \varepsilon v)$ oranı ancak ve ancak $(u, v) \in D$ ise $1$'den küçüktür; böylece $f < 1$ koşulunu sağlayan noktaların kümesi tam olarak $\{ p \} \cup D$'dir.

Fonksiyon $v > 0$ olan noktalarda süreklidir; orada $q$ süreklidir ve topoloji olağandır. $p$'de: $p$ noktasındaki $\delta$ yarıçaplı taban kümesi $(u - a)^2 + v^2 < 2 \delta v$ koşulunu sağlayan kümedir ve orada $q < \delta/\varepsilon$. Dolayısıyla orada $f < \delta/\varepsilon$ ve $f$, $p$'de süreklidir. Eksenin başka bir $(b, 0)$ noktasında $\delta = |b - a|/2$ alın. $(b, 0)$ noktasındaki $\delta$ yarıçaplı taban kümesinde $|u - a| > \delta$ ve $v < 2\delta$ olduğundan $q > \delta^2/(4 \varepsilon \delta) = \delta/(4\varepsilon)$. Yarıçapı $\eta \le \delta$ olacak şekilde küçültün: o zaman $v < 2\eta$ ve $q > \delta^2/(4 \varepsilon \eta)$ olur, bu da $\eta \le \delta^2/(4\varepsilon)$ iken en az $1$'dir. Dolayısıyla $(b, 0)$ yakınında $f = 1$.

Böylece $p \notin F$ olan her kapalı $F$ için $\{ p \} \cup D$ taban kümesi $F$ ile kesişmez ve $f$, $p$'de $0$, $F$ üzerinde $1$'dir. Eksenin üstündeki bir $x$ noktası ve $x \notin F$ olan kapalı bir $F$ için, eksenin üstünde kalan ve $F$ ile kesişmeyen bir $B(x, s)$ diski alın ve $f(y) = \min(1, |y - x|/s)$ alın. Bu fonksiyon, kapalı yarı düzlemin olağan topolojisi için süreklidir, dolayısıyla daha ince olan Moore topolojisi için de süreklidir ve $F$ üzerinde $1$'dir.
:::

::: solution exr:ury-urysohn-paper
1. $f$, $\{ x \}$ ve $\{ y \}$ kapalı kümeleri için bir Urysohn fonksiyonu olsun. $f(X)$ görüntüsü bağlantılıdır ve $0$ ile $1$'i içerir, dolayısıyla $[0, 1]$'dir. Her $t \in [0, 1]$ için $f$ altında $t$'ye giden bir nokta seçin. Bu noktalar farklıdır, dolayısıyla $|X| \ge \mathfrak{c}$.
2. Sayılabilir bir $X$ uzayı bir Lindelöf uzayıdır: bir açık örtüden her nokta için bir küme seçin. Regüler bir Lindelöf uzayı @thm:sax-lindelof-normal gereğince normaldir. $X$ bağlantılı olsaydı ve iki noktası olsaydı, madde 1 $\mathfrak{c}$ nokta verirdi.
3. Urysohn'un uzayı, regüler olmayan bir Hausdorff uzayıdır. Bir Hausdorff uzayının Urysohn fonksiyonlarına sahip olması gerekmez ve madde 1 normalliği gerektirir.
:::

::: solution exr:ury-tietze-paper
1. $a \in A$ için $d(x, a) \ge d(x, A) > 0$ ve $f(a) \ge 1$ olduğundan her terim en az $1$'dir ve $F(x) \ge 1$. Her terim en çok $2 d(x, a)/d(x, A)$'dır ve $a \in A$ üzerinden $d(x, a)$'nın infimumu $d(x, A)$ olduğundan $F(x) \le 2$.
2. $x_0 \notin A$ ve $\rho = d(x_0, A) > 0$ olsun ve $d(x, x_0) < \delta \le \rho/4$ olsun. O zaman her $a$ için $d(x, a)$, $d(x_0, a)$'nın $\delta$ kadar yakınındadır ve $d(x, A)$, $\rho$'nun $\delta$ kadar yakınındadır, dolayısıyla $d(x, A) \ge \tfrac34 \rho$. $d(x_0, a) > 3\rho$ olan $a \in A$ noktasına uzak diyelim. Uzak bir $a$ için $x$'teki terim en az $(3\rho - \delta)/(\rho + \delta) > 2$'dir, $x_0$'daki terim de öyledir. İki noktada da $F \le 2$ olduğundan iki noktadaki infimum, diğer $a$ noktaları üzerinden alınan infimumdur. Bu $a$ noktaları için,
$$ \Big| \frac{d(x, a)}{d(x, A)} - \frac{d(x_0, a)}{d(x_0, A)} \Big| \le \frac{|d(x, a) - d(x_0, a)|}{d(x, A)} + d(x_0, a) \frac{|d(x_0, A) - d(x, A)|}{d(x, A)\, d(x_0, A)} \le \frac{4\delta}{3\rho} + \frac{4\delta}{\rho} , $$
dolayısıyla $f \le 2$ olduğundan $x$ ve $x_0$'daki terimler en çok $C\delta$ kadar farklıdır, burada $C = 32/(3\rho)$. Terim terim en çok $C\delta$ kadar farklı olan iki ailenin infimumları da en çok $C\delta$ kadar farklıdır. Dolayısıyla $|F(x) - F(x_0)| \le C\delta$ ve $F$, $x_0$'da süreklidir.
3. $d(a, a_0) < \eta$ olan $a \in A$ için $|f(a) - f(a_0)| < \varepsilon/2$ olacak şekilde $\eta > 0$ seçin ve $\delta \le \eta/3$ olsun. $d(x, a_0) < \delta$ olan $x \in A$ noktaları için $|F(x) - f(a_0)| < \varepsilon/2$. $d(x, a_0) < \delta$ olan $x \notin A$ alın, yani $d(x, A) < \delta$. Alt sınır: $d(a, a_0) < \eta$ olan bir terim en az $f(a) > f(a_0) - \varepsilon/2$'dir ve $d(a, a_0) \ge \eta$ olan bir terim için $d(x, a) \ge \eta - \delta \ge 2\delta$ olduğundan terim en az $2 \ge f(a_0)$'dır. Dolayısıyla $F(x) \ge f(a_0) - \varepsilon/2$. Üst sınır: $d(x, a) < (1 + \varepsilon/8)\, d(x, A)$ olan bir $a \in A$ alın; $\varepsilon < 8$ iken bu $2\delta$'dan küçüktür. O zaman $d(a, a_0) < 3\delta \le \eta$, dolayısıyla $f(a) < f(a_0) + \varepsilon/2$ ve $a$'daki terim $(f(a_0) + \varepsilon/2)(1 + \varepsilon/8) \le f(a_0) + \varepsilon/2 + \varepsilon/4 + \varepsilon^2/16$'dan küçüktür; bu da $\varepsilon < 4$ için $f(a_0) + \varepsilon$'dan küçüktür. Dolayısıyla $|F(x) - F(a_0)| < \varepsilon$.
:::
