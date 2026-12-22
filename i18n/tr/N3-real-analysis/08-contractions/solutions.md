---
title: Çözümler
source: content/N3-real-analysis/08-contractions/solutions.md
source_hash: "def0c353"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cmap-banach
1. Evet, $L = \tfrac12$ ile, çünkü $|f(x) - f(y)| = \tfrac12 |x - y|$. Sabit nokta $2$'dir ve $f^n(0) = 2 - 2^{1-n}$.
2. $[0, \tfrac13]$ üzerinde dönüşümün değerleri $[0, \tfrac19]$ içindedir ve $|x^2 - y^2| = (x + y) |x - y| \le \tfrac23 |x - y|$. Yani $L = \tfrac23$ ile bir büzülme dönüşümüdür. $[0, 1]$ üzerinde değildir, çünkü $0$ ve $1$ olmak üzere iki sabit noktası vardır.
3. @eq:cmap-distance-bound gereğince uzaklık en çok $10^{-3}/(1 - \tfrac12) = 2 \cdot 10^{-3}$ olur.
:::

::: answer chk:cmap-linear
1. Burada $T^2 = 0$ olduğundan seri $I + T$'dir ve satırları $(1, a)$ ile $(0, 1)$'dir. Her $a$ için yakınsar ve $(I - T)(I + T) = I - T^2 = I$.
2. Evet: her satırda köşegen elemanı $3$, diğer elemanların toplamı olan $2$'den büyüktür. Sabit $L = \tfrac23$'tür.
3. Fark $\sum_{k \ge 2} T^k$'dir ve normu en çok $\sum_{k \ge 2} 2^{-k} = \tfrac12$ olur.
:::

::: answer chk:cmap-integral-equations
1. Burada $\lambda = \tfrac12$ ve $[0, 1]^2$ üzerinde $|k| \le 1$. Yani $\lVert \lambda K \rVert \le \tfrac12$ ve $f \mapsto x + \lambda K f$ dönüşümü, $C[0, 1]$ Banach uzayının $\tfrac12$ sabitli bir büzülme dönüşümüdür.
2. Yinelemeler $f_1 = 1 + t$ ve $f_2 = 1 + t + t^2/2$'dir. Bunlar üstel serinin kısmi toplamlarıdır ve çözüm $e^t$'dir.
3. Tümevarımla $V^n 1 = t^n/n!$, dolayısıyla $\lVert V^n \rVert \ge 1/n!$. $M = 1$ ile @eq:cmap-volterra-bound sınırı $\lVert V^n \rVert \le 1/n!$ verir, yani $\lVert V^n \rVert = 1/n!$.
:::

::: answer chk:cmap-picard
1. $|\partial f/\partial y| = |t \cos y| \le 2$ olduğundan ortalama değer teoremi $L = 2$ verir. $f$ sürekli olduğundan @thm:cmap-picard-lindelof, $[0, 2]$ üzerinde tek bir çözüm verir.
2. Maksimum normu için büzülme dönüşümü değildir: $y = 1$ ve $z = 0$ ile $\Phi y - \Phi z = t$ olur ve normu $3$'tür. $\lVert \cdot \rVert_2$ için $\tfrac12$ sabitli bir büzülme dönüşümüdür, çünkü $K = 2 = 2L$.
3. $[0, 1]$ üzerinde $y = e^t$ için $e^{-t} y(t) = 1$, yani $\lVert y \rVert_1 = 1$. $[0, 2]$ üzerinde $y = t$ için $t e^{-t}$ fonksiyonunun maksimumu $t = 1$'de olur, yani $\lVert y \rVert_1 = 1/e$.
:::

::: answer chk:cmap-parameters
1. $f(x, \mu) = \tfrac12 \cos x + \mu$ dönüşümü $x$ değişkenine göre $L = \tfrac12$ ile bir büzülme dönüşümüdür ve $|f(x, \mu) - f(x, \nu)| = |\mu - \nu|$. $M = 1$ ile @prop:cmap-parameter gereğince $p$, $1/(1 - \tfrac12) = 2$ sabitiyle Lipschitz'tir.
2. Burada $f = g$, yani $\varepsilon = 0$ ve $|\cos| \le 1$ olduğundan $L = 1$. @thm:cmap-dependence, $|y(t) - z(t)| \le 10^{-3} e^5 \approx 0.148$ verir.
3. Koşul 1 bozulur, çünkü bütün $\mu$ değerleri için işe yarayan bir $L < 1$ yoktur: $\mu = 1$ için dönüşüm birim dönüşümdür. $\mu < 1$ için sabit nokta $0$'dır, $\mu = 1$ için ise her nokta sabittir.
:::

::: answer chk:cmap-fractals
1. $1$ noktasının $\{ 0 \}$ kümesine uzaklığı $1$'dir, yani $d_H(\{ 0 \}, [0, 1]) = 1$. Aynı biçimde $2$ noktası $d_H([0, 1], [0, 2]) = 1$ verir.
2. $[0, 1]$ aralığı, çünkü $[0, \tfrac12] \cup [\tfrac12, 1] = [0, 1]$ ve çekici tektir.
3. $\tfrac12 (x + v_i)$ dönüşümü $v_i$ köşesini sabit tutar. $x \in F$ olsun. O zaman her $n$ için $f_i^n(x) \in F$ ve @thm:cmap-banach gereğince $f_i^n(x) \to v_i$. $F$ kapalı olduğundan $v_i \in F$.
:::

::: answer chk:cmap-beyond
1. Koşul sağlanır, çünkü $|f'(x)| = x/\sqrt{x^2 + 1} < 1$. Ama $f(10) = \sqrt{101} > 10$, yani $f$, $[0, 10]$ aralığını kendi içine götürmez.
2. $f(x) = 4x^3 - 6x^2 + 3x$ olsun. O zaman $f'(x) = 3(2x - 1)^2 \ge 0$, $f(0) = 0$ ve $f(1) = 1$, yani $f$, $[0, 1]$ aralığını kendi içine götürür. Sabit noktaları $2x(2x - 1)(x - 1)$ ifadesinin kökleridir: $0$, $\tfrac12$ ve $1$.
3. Hayır. Çemberin, $2\pi$'nin katı olmayan bir açıyla dönmesinin sabit noktası yoktur.
:::

## Alıştırmalar

::: solution exr:cmap-constants
1. $L = \tfrac12$ ile bir büzülme dönüşümü, çünkü $|\sin x - \sin y| \le |x - y|$. Sabit nokta $p \approx 1.4987$'dir.
2. $[0, \infty)$ üzerinde $|f(x) - f(y)| = |x - y|/((1 + x)(1 + y))$ ve $x, y \to 0$ iken oran $1$'e yakınsar, yani hiçbir $L < 1$ işe yaramaz. Dönüşüm $[\tfrac12, 1]$ aralığını $[\tfrac12, \tfrac23]$ aralığına götürür ve orada oran en çok $\tfrac49$'dur. Sabit nokta $(\sqrt5 - 1)/2 \approx 0.618$'dir.
3. $L = \tfrac12$ ile bir büzülme dönüşümü, çünkü $|f(x, y) - f(x', y')| = \max(|y - y'|/2, \, |x - x'|/3)$. Sabit nokta $x = y/2$ ve $y = x/3 + 1$ denklemlerini çözer, yani $(\tfrac35, \tfrac65)$'tir.
4. $[1, \infty)$ üzerinde $|\sqrt x - \sqrt y| = |x - y|/(\sqrt x + \sqrt y) \le \tfrac12 |x - y|$ ve sabit nokta $1$'dir. $[0, 1]$ üzerinde dönüşümün $0$ ve $1$ olmak üzere iki sabit noktası vardır, yani büzülme dönüşümü değildir.
:::

::: solution exr:cmap-cosine
1. Değerler $x_1 = 1$, $x_2 = 0.5403$, $x_3 = 0.8576$, $x_4 = 0.6543$ ve $x_5 = 0.7935$'tir.
2. Burada $d(x_0, x_1) = 1$ ve $L = \sin 1 \approx 0.8415$. $L^n/(1 - L) \le 10^{-6}$ sınırı $n \ge 90.7$ ister, yani $n = 91$.
3. $L \, |x_{n-1} - x_n|/(1 - L) \le 10^{-6}$ sınırı ilk kez $n = 40$ için sağlanır ve $x_{40} = 0.7390851$. Sonsal sınır, adımların yarısından azını ister.
:::

::: solution exr:cmap-neumann-matrix
1. $k = 1$ için bu $T$'dir. $k$ için doğruysa $T^{k+1} = T^k T$ matrisinin sağ üst elemanı $a^k b + k a^{k-1} b \, a = (k + 1) a^k b$ olur.
2. Toplamlar $\sum a^k = 1/(1 - a)$ ve $\sum k a^{k-1} b = b/(1 - a)^2$'dir. Yani toplamın satırları $(1/(1 - a), \, b/(1 - a)^2)$ ve $(0, 1/(1 - a))$'dır. Satırları $(1 - a, -b)$ ve $(0, 1 - a)$ olan $I - T$ ile çarpımı $I$'dır.
3. Maksimum normu için norm, en büyük satır toplamı olan $\tfrac12 + 4 > 1$'dir. Ama $\lVert T^k \rVert = 2^{-k} + 8k \, 2^{-k}$ ve bu seri yakınsar. Yani ilk varsayım olan $\sum \lVert T^k \rVert < \infty$ sağlanır ve $(I - T)^{-1}$ matrisinin satırları $(2, 16)$ ve $(0, 2)$'dir.
:::

::: solution exr:cmap-jacobi-practice
1. Diğer elemanların satır toplamları köşegen elemanlarına bölününce $\tfrac24$, $\tfrac35$ ve $\tfrac36$ çıkar, yani $L = \tfrac35$.
2. Adımlar $x_1 = (1.5, 1.6, 1.5)$, $x_2 = (0.725, 0.7, 0.7167)$ ve $x_3 = (1.1458, 1.1683, 1.1458)$ verir. Önsel sınır $L^3 \cdot 1.6/(1 - L) = 0.864$, sonsal sınır $1.5 \cdot 0.4683 = 0.702$ ve gerçek hata $0.168$'dir.
3. Adımlar $(1.5, 1.3, 0.8167)$, $(0.9708, 1.0792, 0.9785)$ ve $(0.9856, 1.0115, 0.9986)$ verir, hata $0.0144$'tür.
4. Adım $x$'i $u$'ya, $x'$'yü $u'$'ye götürsün ve $e = x - x'$, $e' = u - u'$ olsun. O zaman $a_{ii} e'_i = -\sum_{j < i} a_{ij} e'_j - \sum_{j > i} a_{ij} e_j$. $j < i$ için $|e'_j| \le L \lVert e \rVert$ olsun. $L < 1$ olduğundan her terim en çok $|a_{ij}| \, \lVert e \rVert$'dir, yani $|e'_i| \le \lVert e \rVert \sum_{j \ne i} |a_{ij}|/|a_{ii}| \le L \lVert e \rVert$. $i$ üzerinden tümevarımla $\lVert e' \rVert \le L \lVert e \rVert$.
:::

::: solution exr:cmap-a-posteriori
1. Üçgen eşitsizliğiyle $d(x_n, x_{n+1}) \le d(x_n, p) + d(p, f(x_n)) \le (1 + L) \, d(x_n, p)$.
2. Tümevarımla $d(x_{n-1}, x_n) \le L^{n-1} d(x_0, x_1)$. $L/(1 - L)$ ile çarpın.
3. Burada $p = 0$ ve $d(x_n, p) = L^n$. Önsel sınır $L^n (1 - L)/(1 - L) = L^n$, sonsal sınır $L (L^{n-1} - L^n)/(1 - L) = L^n$'dir. İkisi de kesindir. Madde 1'deki alt sınır $L^n (1 - L)/(1 + L)$'dir ve daha küçüktür.
:::

::: solution exr:cmap-volterra-sine
1. $V f(t) = \int_0^t (t - s) f(s) \, ds$ olsun. $f(s) = s^k$ için $V f(t) = t^{k+2}/((k + 1)(k + 2))$. Yani $f_1 = t$, $f_2 = t - t^3/6$ ve $f_3 = t - t^3/6 + t^5/120$.
2. Yinelemeler $\sin t$ serisinin kısmi toplamlarıdır. Kısmi integrasyon $\int_0^t (t - s) \sin s \, ds = t - \sin t$ verir, yani $f = \sin$ denklemi çözer. @thm:cmap-volterra gereğince tek çözüm odur.
3. $\int_0^t (t - s) f(s) \, ds$ ifadesinin türevi, @thm:ftc-first gereğince $\int_0^t f(s) \, ds$'dir. Yani bir çözüm $f(0) = 0$, $f'(t) = 1 - \int_0^t f$ ve $f'' = -f$ koşullarını sağlar. Tersine, bu başlangıç değerleriyle $f'' = -f$ ise $f' = 1 - \int_0^t f$ olur ve bir integrasyon daha, yukarıdaki kısmi integrasyonla birlikte, denklemi verir.
:::

::: solution exr:cmap-segment-square
1. $S$'nin her noktası $Q$ içindedir ve $(x, 1)$ noktasının $S$'ye uzaklığı $1$'dir, yani $d_H(S, Q) = 1$. $(0, 1)$ ve $(1, 1)$ köşelerinin $S$'ye uzaklığı $1$'dir ve $S$'nin her noktasının bir köşeye uzaklığı en çok $\tfrac12$'dir, yani $d_H(S, V) = 1$. $Q$'nun merkezinin $V$'ye uzaklığı $\sqrt2/2$'dir ve $Q$'nun hiçbir noktası daha uzak değildir, yani $d_H(V, Q) = \sqrt2/2$.
2. Merkezin sınıra uzaklığı $\tfrac12$'dir ve hiçbir nokta daha uzak değildir. Yani uzaklık $\tfrac12$'dir.
3. $\delta = d_H(A, B)$ olsun. O zaman her $a \in A$ için $d(a, B) \le \delta$, yani $A \subseteq B_\delta$ ve aynı biçimde $B \subseteq A_\delta$. $A \subseteq B_\varepsilon$ ve $B \subseteq A_\varepsilon$ ise her $d(a, B)$ ve her $d(b, A)$ en çok $\varepsilon$'dur, yani $\delta \le \varepsilon$.
:::

::: solution exr:cmap-no-fixed-point
1. $x \ge 1$ için $f(x) > x \ge 1$. Ayrıca $f(x) - f(y) = (x - y)(1 - 1/(xy))$. $X$ içinde $x \ne y$ için $xy > 1$, yani çarpan $(0, 1)$ aralığındadır.
2. Bir sabit nokta $1/x = 0$ koşulunu sağlamalıydı. $x, y \to \infty$ iken $1 - 1/(xy)$ oranı $1$'e yakınsar, yani $f$'nin, @thm:cmap-banach içinde istenen bir $L < 1$ büzülme sabiti yoktur. $X$ uzayı tamdır ve kompakt değildir, yani @prop:cmap-edelstein de uygulanmaz.
3. Burada $x_{n+1}^2 = x_n^2 + 2 + 1/x_n^2 \ge x_n^2 + 2$ ve $x_0^2 = 1$. Tümevarımla $x_n^2 \ge 2n + 1$.
:::

::: solution exr:cmap-grid-constant
1. $c = e^{K t_{j-1}}$ ve $u = Kh$ olsun. Yamuk kuralı $\tfrac{h}{2} c (1 + e^u)$ verir ve integral $c (e^u - 1)/K$'dir. Oran $\tfrac{u}{2} (e^u + 1)/(e^u - 1) = \tfrac{u}{2} \coth(\tfrac{u}{2})$'dir ve $u/2 = Lh$.
2. $\delta = \lVert y - y' \rVert_K$ olsun, yani $|y_j - y'_j| \le \delta e^{K(t_j - a)}$. @eq:cmap-lipschitz gereğince şu olur:
$$ |z_i - z'_i| \le L \delta \sum_{j=1}^{i} \tfrac{h}{2} \big( e^{K(t_{j-1} - a)} + e^{K(t_j - a)} \big) = L \delta \, Lh \coth(Lh) \, \frac{e^{K(t_i - a)} - 1}{K} , $$
Burada her hücrede madde 1 kullanıldı. $e^{-K(t_i - a)}$ ile çarpın ve $L/K = \tfrac12$ olduğunu kullanın.
3. $x \to 0$ iken $x \coth x = x \cosh x/\sinh x \to 1$, yani $q \to \tfrac12$. $x \coth x$ fonksiyonu $(0, \infty)$ üzerinde artandır ve $\tfrac12 \coth \tfrac12 \approx 1.082$. Yani $Lh \le \tfrac12$ için $q \le 0.541$.
:::

::: solution exr:cmap-ode-dependence
1. $[a, b] \times P$ kümesi kompakttır ve $(t, \mu) \mapsto f(t, y(t), \mu)$ dönüşümü onun üzerinde süreklidir, dolayısıyla düzgün süreklidir. Yani $\varepsilon > 0$ için öyle bir $\delta > 0$ vardır ki $d(\mu, \nu) < \delta$ iken her $t$ için $|f(t, y(t), \mu) - f(t, y(t), \nu)| \le \varepsilon$. O zaman $\lVert \Phi_\mu y - \Phi_\nu y \rVert_\infty \le (b - a) \varepsilon$.
2. $X = C([a, b], \mathbb{R}^n)$ uzayını $K = 2L$ için $\lVert \cdot \rVert_K$ normuyla alın. @thm:cmap-picard-lindelof ispatına göre her $\Phi_\mu$, $\tfrac12$ sabitli bir büzülme dönüşümüdür. $\lVert \cdot \rVert_K \le \lVert \cdot \rVert_\infty$ olduğundan madde 1, @prop:cmap-parameter içindeki koşul 2'yi verir. Yani $\mu \mapsto y_\mu$ dönüşümü $\lVert \cdot \rVert_K$ için süreklidir ve @eq:cmap-weighted-equivalent gereğince maksimum normu için de süreklidir.
3. $f(t, x, \mu) - f(t, x, \nu) = (\mu - \nu) x$ farkı $x$ değişkenine göre sınırlı değildir, yani böyle bir $\varepsilon$ yoktur. Çözümler $e^{\mu t}$'dir ve $\mu$ değişkenine göre ortalama değer teoremiyle $|e^{\mu t} - e^{\nu t}| \le |\mu - \nu| \, t e^t$.
:::

::: solution exr:cmap-ifs-compute
1. `examples/N3/ifs` paketi, Sierpiński üçgeni ve Barnsley eğrelti otuyla birlikte iki algoritmayı da içerir.
2. $2^k \times 2^k$ piksellik tam ızgaradan başlayınca yineleme $3^k$ pikselde durur: $k = 3$ için $4$ adım sonra $27$, $k = 6$ için $7$ adım sonra $729$ ve $k = 8$ için $9$ adım sonra $6561$. $k = 6$ ızgarasında bir köşedeki tek pikselden başlayınca yine aynı $729$ pikselde biter.
3. Kaos oyununun $100\,000$ noktasıyla, ilk $20$ tanesi atılarak, noktalar $8521$ pikseli işaretler. Küme yinelemesi bu piksellerden başlayarak $17$ adım sonra $8980$ pikselde durur. Kaos oyunu eğrelti otunun ince kısımlarını nadiren ziyaret eder, küme yinelemesi ise onları doldurur.
:::

::: solution exr:cmap-lean
Değişkenler, boş olmayan tam bir $X$ metrik uzayı bildirir.

```lean
open Function

variable {X : Type*} [MetricSpace X] [CompleteSpace X] [Nonempty X]
  {K : NNReal} {f : X → X}

example (hf : ContractingWith K f) : IsFixedPt f (ContractingWith.fixedPoint f hf) :=
  hf.fixedPoint_isFixedPt

example (hf : ContractingWith K f) {x : X} (hx : IsFixedPt f x) :
    x = ContractingWith.fixedPoint f hf :=
  hf.fixedPoint_unique hx

example (hf : ContractingWith K f) (x : X) (n : ℕ) :
    dist (f^[n] x) (ContractingWith.fixedPoint f hf) ≤ dist x (f x) * (K : ℝ) ^ n / (1 - K) :=
  hf.apriori_dist_iterate_fixedPoint_le x n

example [CompleteSpace (Set.Icc (0 : ℝ) 1)] [Nonempty (Set.Icc (0 : ℝ) 1)]
    (g : Set.Icc (0 : ℝ) 1 → Set.Icc (0 : ℝ) 1) (hg : ∀ x, (g x : ℝ) = Real.cos x)
    (hc : ContractingWith K g) :
    ∃! p : Set.Icc (0 : ℝ) 1, Real.cos p = p := by
  refine ⟨ContractingWith.fixedPoint g hc, ?_, fun q hq => ?_⟩
  · rw [← hg]
    exact congrArg Subtype.val hc.fixedPoint_isFixedPt
  · exact hc.fixedPoint_unique (Subtype.ext ((hg q).trans hq))

example {R : Type*} [NormedRing R] [CompleteSpace R] (x : R) (h : ‖x‖ < 1) :
    (1 - x) * ∑' k : ℕ, x ^ k = 1 :=
  mul_neg_geom_series x h
```

$[0, 1]$ kümesi $\mathbb{R}$ içinde kapalıdır, bu yüzden alt tip tamdır ve boş değildir. Örnek bu iki olguyu örnek argümanları olarak alır ve `isClosed_Icc.completeSpace_coe` birincisini ispatlar. $K = \sin 1$ sabiti, @exr:cmap-cosine içindeki gibi ortalama değer teoreminden gelir.
:::

::: solution exr:cmap-power-contraction
1. $g = f^m$ olsun ve $p$ onun sabit noktası olsun. O zaman $g(f(p)) = f(g(p)) = f(p)$, yani $f(p)$, $g$'nin bir sabit noktasıdır ve $f(p) = p$. $f$'nin her sabit noktası $g$'nin de sabit noktasıdır, yani tek sabit nokta $p$'dir.
2. $r = 0, \dots, m - 1$ için $f^{km + r}(x_0) = g^k(f^r(x_0))$ dizisi $k \to \infty$ iken $p$'ye yakınsar. Bu $m$ dizi birlikte bütün yinelemeleri içerir, yani $f^n(x_0) \to p$.
3. $k$ üzerinden tümevarımla $|\Phi^k y(t) - \Phi^k z(t)| \le \dfrac{L^k (t - a)^k}{k!} \lVert y - z \rVert_\infty$. $k$'den $k + 1$'e geçişte bu sınır @eq:cmap-picard-difference içine konur ve integral alınır. $c^m/m! \to 0$ olduğundan bir $m$ için $\Phi^m$ bir büzülme dönüşümüdür ve madde 1 ile 2 teoremi verir.
:::

::: solution exr:cmap-attractor-points
1. $L_i \le L$ sabitli $k$ dönüşümün bileşkesinin sabiti $L^k$ olur. $f_w$ dönüşümü $F$'yi $F$ içine götürür ve $F$ tamdır, yani $f_w$'nin $F$ içinde bir sabit noktası vardır. Teklikten dolayı bu, $X$ içindeki $p_w$ sabit noktasıdır.
2. $F = H^k(F)$ olduğundan $F$, $k$ uzunluklu kelimeler üzerinden $f_w(F)$ kümelerinin birleşimidir. Her $f_w$ uzaklıkları en çok $L^k$ ile çarpar.
3. Bütün $p_w$ noktaları kapalı $F$ kümesi içindedir, yani kapanışları da $F$ içindedir. $x \in F$ ve $k \ge 1$ olsun. Madde 2 gereğince $k$ uzunluklu bir $w$ kelimesi için $x \in f_w(F)$. Ayrıca $p_w = f_w(p_w) \in f_w(F)$, yani $d(x, p_w) \le L^k \operatorname{diam} F$. Bu sınır $0$'a yakınsar.
4. $0$ ve $1$ basamaklarından oluşan $d_1 \cdots d_k$ kelimesi için $f_w(x) = 0.d_1 \cdots d_k + 2^{-k} x$ (2 tabanında). Yani $p_w$, ikili basamakları $d_1 \cdots d_k$ dizisini sonsuza kadar yineleyen sayıdır. Bu sayılar $[0, 1]$ çekicisinde yoğundur.
:::

::: solution exr:cmap-cantor-ifs
1. $f_1$ dönüşümü üçlü tabandaki basamakları bir basamak sağa kaydırır ve öne $0$ koyar, $f_2$ ise öne $2$ koyar. Yani $f_1(C) \cup f_2(C)$ kümesi, bütün basamakları $0$ ya da $2$ olan sayıların kümesidir ve bu, @prop:cpt-cantor-digits gereğince $C$'dir. Çekici tek olduğundan o $C$'dir.
2. @eq:cpt-cantor-step adımı $C_{n+1} = H(C_n)$ der ve $C_0 = [0, 1]$. @thm:cmap-hutchinson, $d_H(C_n, C) \le 3^{-n} d_H([0, 1], C)$ verir ve $d_H([0, 1], C) = \tfrac16$. Bu $\tfrac16 3^{-n}$ verir; @ex:cmap-hausdorff-cantor içindeki $\tfrac12 3^{-n}$ sınırından daha iyidir.
3. Çekici, madde 1'deki gibi her $a_k \in \{ 0, 3 \}$ olan $\sum_k a_k 4^{-k}$ sayılarının kümesidir. Bu, @exr:cpt-box-dimension içindeki $D$ kümesidir, çünkü $D_n$'den $D_{n+1}$'e adım bu sistemin $H$ operatörüdür.
:::

::: solution exr:cmap-edelstein-iterates
1. $x_n \ne p$ ise $d(x_{n+1}, p) = d(f(x_n), f(p)) < d(x_n, p)$. $x_n = p$ ise sonraki bütün terimler $0$'dır.
2. Uzay kompakttır, bu yüzden bir $x_{n_k}$ alt dizisi bir $q$'ya yakınsar. O zaman $d(q, p) = \lim d(x_{n_k}, p) = r$. $f$ süreklidir, yani $x_{n_k + 1} \to f(q)$ ve $d(f(q), p) = \lim d(x_{n_k + 1}, p) = r$.
3. $r > 0$ ise $q \ne p$ ve $d(f(q), p) = d(f(q), f(p)) < d(q, p) = r$. Bu, madde 2 ile çelişir, yani $r = 0$.
4. Ortalama değer teoremiyle $(\sin x - \sin y)/(x - y) = \cos \xi$, burada $\xi$, $x$ ile $y$ arasındadır. $x, y \to 0$ iken bu oran $1$'e yakınsar.
:::

::: solution exr:cmap-bielecki
1. $|f| \le R$ olsun. $k$ fonksiyonu kompakt $\Delta \times [-R, R]$ kümesi üzerinde düzgün süreklidir. $t < t'$ için
$$ Ff(t') - Ff(t) = g(t') - g(t) + \int_a^t \big( k(t', s, f(s)) - k(t, s, f(s)) \big) ds + \int_t^{t'} k(t', s, f(s)) \, ds , $$
ve $t' - t$ küçükken her terim küçüktür.
2. $\delta = \lVert f - h \rVert_K$ olsun. O zaman şu olur:
$$ |Ff(t) - Fh(t)| \le L \int_a^t |f(s) - h(s)| \, ds \le L \delta \int_a^t e^{K(s - a)} \, ds \le \frac{L}{K} \delta e^{K(t - a)} . $$
Yani $\lVert Ff - Fh \rVert_K \le \tfrac12 \delta$. $\lVert \cdot \rVert_K$ normuyla $C[a, b]$ uzayı tamdır ve @thm:cmap-banach tek bir çözüm verir.
3. Burada $k(t, s, u) = e^{s - t} \arctan u$ ve $g(t) = t$. $\Delta$ üzerinde $|\arctan u - \arctan v| \le |u - v|$ ve $e^{s - t} \le 1$ olduğundan madde 2, $L = 1$ ile uygulanır.
4. $g = y_0$ ve $t$'ye bağlı olmayan $k(t, s, u) = f(s, u)$ alın. O zaman denklem @eq:cmap-ivp-integral olur.
:::

::: solution exr:cmap-self-similar
1. $\varphi(s) = \sum r_i^s$ fonksiyonu $[0, \infty)$ üzerinde sürekli ve kesin azalandır, $\varphi(0) = m \ge 1$ ve $\varphi(s) \to 0$. Yani $1$ değerini tek bir noktada alır.
2. Cantor kümesi için $2 \cdot 3^{-s} = 1$, $s = \log 2/\log 3 \approx 0.631$ verir. Sierpiński üçgeni için $3 \cdot 2^{-s} = 1$, $s = \log 3/\log 2 \approx 1.585$ verir. Koch eğrisi için $s = \log 4/\log 3 \approx 1.262$. $\tfrac12$ ve $\tfrac14$ oranları için $u = 2^{-s}$ olsun. O zaman $u + u^2 = 1$, yani $u = (\sqrt5 - 1)/2$ ve $s = \log((1 + \sqrt5)/2)/\log 2 \approx 0.694$.
3. $k$ uzunluklu kelimeler için $3^k$ tane $f_w(T)$ üçgeni $F$'yi örter; burada $T$, köşeleri verilen üç köşe noktası olan üçgendir. Her biri kenarı $2^{-k}$ olan bir karenin içindedir, yani $N(2^{-k}) \le 3^k$. $3^k$ tane $f_w(0)$ noktası $F$ içindedir ve $2^{-k}$'nin katlarından oluşan ızgaranın farklı noktalarıdır. Kenarı $2^{-k}$ olan bir kare bu ızgaranın en çok $4$ noktasını içerir, yani $N(2^{-k}) \ge 3^k/4$. O zaman $\log N(2^{-k})/\log 2^k \to \log 3/\log 2$ ve @exr:cpt-box-dimension içindeki akıl yürütme bunu bütün $s \to 0$ için genişletir.
4. Burada $3 \cdot 2^{-s} = 1$, yani $s = \log 3/\log 2 > 1$. Çekici $[0, 1]$'dir, çünkü $H([0, 1]) = [0, \tfrac12] \cup [\tfrac14, \tfrac34] \cup [\tfrac12, 1] = [0, 1]$ ve kutu sayma boyutu $1$'dir. Görüntüler çakışır, bu yüzden kopyalar bazı noktaları birden çok kez sayar. Hutchinson, $U$ içinde ayrık $f_i(U)$ görüntülerine sahip bir açık $U$ kümesi varken iki boyutun eşit olduğunu ispatladı [@hutchinson1981].
:::
