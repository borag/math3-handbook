---
title: Çözümler
source: content/N10-dynamical-systems/10-chaos/solutions.md
source_hash: "7e233be3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:chao-definition
1. Hayır. Her yörünge yoğun olduğu için geçişlidir (@thm:orb-irrational-rotation), ama periyodik noktası yoktur ve bir izometri olduğundan başlangıç koşullarına hassas bağımlılığı da yoktur.
2. $T \circ T$ dört monoton parçaya sahiptir. Her parça eğimi $\pm 4$ olacak biçimde $[0, 1]$ üzerine gönderilir, bu yüzden her parçada tek bir sabit nokta vardır: $0$, $\frac25$, $\frac23$ ve $\frac45$. $\frac25$ ve $\frac45$ noktaları bir $2$-çevrim oluşturur.
3. İspat, her $x$ için $x$'ten uzak bütün bir periyodik yörünge ister, çünkü $p$ ile bilinmeyen bir $m - k$ için $f^{m-k}(q)$ karşılaştırılır. Aynı yörüngenin iki farklı noktası bunu sağlamaz.
:::

::: answer chk:chao-entropy
1. $i < n + 1$ üzerindeki maksimum, $i < n$ üzerindeki maksimumu içerir. Dolayısıyla bir $(n, \varepsilon)$-ayrılmış küme $(n + 1, \varepsilon)$-ayrılmıştır.
2. $h(f) = 0$, çünkü $d(f(x), f(y)) \le d(x, y)$ eşitsizliği $d_n = d$ verir (@exr:chao-rotation-entropy).
3. $\log 3$ ve $\log(1 + \sqrt3) = 1.005$. Burada $1 + \sqrt3$, satırları $(1, 1, 1)$, $(1, 1, 1)$ ve $(1, 1, 0)$ olan matrisin Perron köküdür. Matrisin karakteristik polinomu $-x (x^2 - 2x - 2)$'dir.
:::

::: answer chk:chao-interval-entropy
1. İki dönüşüm de monotondur, bu yüzden her biri için $\ell(f^n) = 1$ ve $h(f) = 0$'dır.
2. $\ell(f^n) \le 3^n$, dolayısıyla $h(f) \le \log 3$.
3. $3$-çevrim hemen hemen her yörüngeyi çeker, ama entropi bütün yörüngeleri sayar. $3$ periyotlu bir nokta bütün periyotlardaki noktaları zorunlu kılar (@thm:logi-sharkovskii) ve $3$ ikinin kuvveti değildir. Çevrime gitmeyen yörüngeler bir Cantor kümesi oluşturur ve birbirinden ayrılırlar.
:::

::: answer chk:chao-lyapunov
1. $\lambda(p_\mu) = \log |f_\mu'(p_\mu)| = \log |2 - \mu|$ ve bu, $\mu = 1$ ile $\mu = 3$ için $0$'dır.
2. $(1, 0)$ ve $(0, 1)$ vektörleri için $\log 3$ ve $-\log 2$.
3. İlgilenilen üsler çekiciye aittir. Geçici rejim yörüngenin çekiciye ulaşmasını sağlar ve başlangıcın ortalamayı yanlı kılmasını önler.
:::

::: answer chk:chao-attractors
1. $\bigcap_n [-2^{-n}, 2^{-n}] = \{ 0 \}$. $f(x) = 2x/(1 + x^2)$ için $f([-2, 2]) = [-1, 1]$ ve $f([-1, 1]) = [-1, 1]$, dolayısıyla çeken küme $[-1, 1]$'dir. Bu küme, iten sabit nokta $0$'ı ve çeken sabit noktalar $\pm 1$'i içerir.
2. @exr:chao-henon-basics alıştırmasına bakın: ters dönüşüm $(x, y) \mapsto (y/b, \, x - 1 + a y^2/b^2)$'dir ve iki dönüşüm de süreklidir.
3. $f(K)$, $K$'nin iç noktaları kümesinde kalıyorsa $f$, $K$'nin bir komşuluğunu $K$'nin içine gönderir ve komşuluktaki noktalar çeken kümeye yaklaşır. Birim dönüşüm için $f(K) = K$ olur ve $K$'nin dışındaki hiçbir nokta $K$'ye yaklaşmaz.
:::

::: answer chk:chao-shadowing
1. $\lambda u^u_k - e^u_k = \sum_{j \ge 0} \lambda^{-j} e^u_{k+j} - e^u_k = \sum_{j \ge 0} \lambda^{-(j+1)} e^u_{k+1+j} = u^u_{k+1}$ ve $\lambda^{-1} u^s_k - e^s_k = -\sum_{j \ge 0} \lambda^{-j} e^s_{k-j} = u^s_{k+1}$.
2. $u^s_k = 0$ ve $u^u_k = \delta/(\lambda - 1)$, dolayısıyla $\tilde x_k = \tilde y_k + \frac{\delta}{\lambda - 1} e_u$ ve $|u_k| = 0.618\,\delta$.
3. $e_u$ yönünde dönüşüm $\lambda > 1$ ile çarpar. Sabit bir $u^u_0$'dan ileriye doğru çalıştırılırsa hatalar her adımda $\lambda$ ile çarpılır ve büyür. Geriye doğru çalıştırılırsa $\lambda$'ya bölünür ve seri yakınsar.
:::

::: answer chk:chao-dimension
1. $1$ ve $2$. $1, \frac12, \ldots, \frac1k$ noktaları birbirinden en az $\varepsilon$ uzaktadır ve $k$ kutu gerektirir, $[0, \frac1k]$ ise yaklaşık $k$ kutu daha gerektirir. Böylece $N(\varepsilon) \approx 2k$ ve $\log N / \log(1/\varepsilon) \to \frac12$.
2. $D_{KY} = 2 + 0.5/2 = 2.25$. Kedi dönüşümü için $\lambda_1 + \lambda_2 = 0$, dolayısıyla $j = 2$ ve $D_{KY} = 2$.
3. Görüntüler $[0, 1]$'i döşer, bu yüzden çekici $[0, 1]$'dir ve boyutu $1 = \log 4 / \log 4$'tür.
:::

## Alıştırmalar

::: solution exr:chao-tripling-exponent
1. Her noktada $E'(x) = 3$, bu yüzden @eq:chao-mean-log denkleminin her terimi $\log 3$'tür.
2. $E$, $\frac16$'dan küçük uzaklıkları üç katına çıkarır. $j/(2 \cdot 3^n)$ biçimindeki $3^n \cdot 2$ nokta $(n, \frac16)$-ayrılmıştır, çünkü en az $1/(2 \cdot 3^n)$ olan bir uzaklık en çok $n - 1$ üç katına çıkarmadan sonra $\frac16$'ya ulaşır. Tersine, $\varepsilon \le \frac16$ için birbirine $\varepsilon 3^{1-n}$ kadar yakın noktalar $n$ adım boyunca $\varepsilon$ içinde kalır, bu yüzden $r(n, \varepsilon) \le 3^{n-1}/\varepsilon + 1$. Dolayısıyla $h(E) = \log 3$.
:::

::: solution exr:chao-rotation-entropy
1. $|f^i(x) - f^i(y)| = 2^{-i} |x - y| \le |x - y|$, dolayısıyla $d_n = d$ ve @prop:chao-rotation içindeki gibi $s(n, \varepsilon) = s(1, \varepsilon) \le 1/\varepsilon + 1$.
2. Aynı biçimde: $d(f^i x, f^i y) \le d(x, y)$ eşitsizliği $d_n = d$ verir.
:::

::: solution exr:chao-identity
1. Her nokta sabittir, bu yüzden periyodik noktalar yoğundur. Birim dönüşüm geçişli değildir, çünkü $f^n(U) = U$ ayrık bir $V$ kümesini ıskalar ve $d_n = d$ başlangıç koşullarına hassas bağımlılığı dışlar.
2. Her noktanın periyodu $3$'tür, bu yüzden periyodik noktalar yoğundur. Küçük bir $U$ yayının görüntüleri $U$, $U + \frac13$ ve $U + \frac23$'tür ve bunlar çoğu açık yayı ıskalar, dolayısıyla $R_{1/3}$ geçişli değildir. Bir izometridir, bu yüzden hassas değildir.
3. Herhangi bir $\delta$ ile hassas bağımlılığı vardır, çünkü $|2^n x - 2^n y| = 2^n |x - y|$. Tek periyodik noktası $0$'dır ve bir yörünge terk ettiği açık bir kümeye hiç dönmez, bu yüzden diğer iki koşulun hiçbirini sağlamaz.
:::

::: solution exr:chao-exponent-periodic
1. $T$'nin $0$ ve $\frac23$ sabit noktaları vardır, ikisinde de $|T'| = 2$ ve üs $\log 2$'dir. $L$'nin $0$ noktasında $L'(0) = 4$ ve üs $\log 4$'tür. $\frac34$ noktasında $L'(\frac34) = -2$ ve üs $\log 2$'dir.
2. $p_\mu = 0.6875$ ve $f_\mu'(p_\mu) = 2 - \mu = -1.2$, dolayısıyla $\lambda = \log 1.2 = 0.182 > 0$ ve $p_\mu$ iter.
3. @eq:chao-mean-log denkleminin her periyottaki terimlerinden biri $\log |f_\mu'(\frac12)| = \log 0 = -\infty$'dur.
:::

::: solution exr:chao-doubling-devaney
1. $D^n(x) = 2^n x \bmod 1$, yay üzerinde $x \mapsto 2^n x - j$ dönüşümüdür ve bu dönüşüm $[0, 1]$ üzerine gider.
2. Her açık $U$ kümesi, $n$ yeterince büyükken böyle bir yay içerir, dolayısıyla $D^n(U)$ bütün çemberdir ve her $V$ ile kesişir. $k/(2^n - 1)$ biçimindeki periyodik noktalar @prop:orb-doubling-periodic gereğince yoğundur ve çember sonsuzdur, bu yüzden @thm:chao-banks hassas bağımlılığı verir.
3. $\delta = \frac14$ işe yarar: $x$'e $\varepsilon$ kadar yakın bir $y \ne x$ noktası için, $d(D^n x, D^n y) = 2^n d(x, y)$ değeri $\frac14$'ün altında kaldığı sürece geçerlidir, bu yüzden uzaklık bir $n$ için $\frac14$'ü aşar.
:::

::: solution exr:chao-tent-laps
1. $T^n$, $[j 2^{-n}, (j + 1) 2^{-n}]$ biçimindeki $2^n$ aralığın her birinde $\pm 2^n$ eğimli doğrusaldır ve eğimlerin işareti dönüşümlü olarak değişir.
2. $f$, $[0, 1]$'i $[0, f(c)] \subseteq [0, c]$ aralığının içine gönderir ve $f$ bu aralıkta artandır. Dolayısıyla $f^{n-1}$, $[0, f(c)]$ üzerinde artar ve $f^n = f^{n-1} \circ f$ dönüşümünün monoton parçaları $f$'nin iki monoton parçasıyla aynıdır. O zaman @thm:chao-misiurewicz-szlenk gereğince $h(f) = 0$. $f_\mu$ için $f_\mu(\frac12) = \mu/4 \le \frac12$ koşulu $\mu \le 2$ demektir.
3. Tablo $[0, 1] \mapsto 1$ ile başlar. $\frac12$ içeride olduğundan ve $f_4([0, \frac12]) = f_4([\frac12, 1]) = [0, 1]$ olduğundan adım 1 $[0, 1] \mapsto 2$ tablosunu verir. Adım 2 ve 3 $[0, 1] \mapsto 4$ ve $[0, 1] \mapsto 8$ verir, dolayısıyla $\ell_1, \ell_2, \ell_3 = 2, 4, 8$.
:::

::: solution exr:chao-two-cycle-exponent
1. Bir $2$-çevrimin üssü $\frac12 \log |(f^2)'(q_1)|$'dir ve $(f^2)'(q_1) = 5 - (\mu - 1)^2 = 4 + 2\mu - \mu^2$.
2. Çarpan $\mu = 3$ için $1$, $\mu = 1 + \sqrt6$ için $-1$'dir, dolayısıyla üs orada $0$'dır. Çarpanın $0$ olduğu $\mu = 1 + \sqrt5$ noktasında üs $-\infty$'dur.
3. Resimde üs, $\mu = 3$'te $0$'dan $3.236$'daki aşağı yönlü bir sivri uca düşer ve $3.449$'da yeniden $0$'a çıkar.
:::

::: solution exr:chao-middle-half
1. $f_1([0, 1]) \cup f_2([0, 1]) = [0, \frac14] \cup [\frac34, 1]$ ilk aşamadır ve $H$'yi $k$-inci aşamaya uygulamak bir sonrakini verir. Dolayısıyla $H^k([0, 1])$, $k$-inci aşamadır ve limiti $C_{1/4}$, @thm:cmap-hutchinson gereğince çekicidir.
2. $k$-inci aşama, uzunlukları $4^{-k}$ olan $2^k$ aralıktır ve aralarındaki boşluklar en az $2 \cdot 4^{-k}$ uzunluğundadır. @prop:chao-box-cantor içindeki gibi $2^{k-1} \le N(4^{-k}) \le 2^k$ ve $\log 2^k / \log 4^k = \frac12$.
:::

::: solution exr:chao-kaplan-yorke
1. Kedi dönüşümü: $2$. Hénon dönüşümü: $1 + 0.4195/1.6235 = 1.258$. Lorenz sistemi: $2 + 0.908/14.57 = 2.062$.
2. $S_j = \lambda_1 + \cdots + \lambda_j$ kısmi toplamı en az $0$'dır ve $S_j + \lambda_{j+1} < 0$, dolayısıyla $0 \le S_j / |\lambda_{j+1}| < 1$.
3. $j = 1$ ve $D_{KY} = 1 + \lambda_1/|\lambda_2|$, burada $0 < \lambda_1 < |\lambda_2|$. Alanlar $\lambda_1 + \lambda_2 < 0$ hızıyla küçülür, bu yüzden çekicinin alanı $0$'dır.
:::

::: solution exr:chao-henon-basics
1. $X = 1 - a x^2 + y$ ve $Y = b x$ eşitliklerinden $x = Y/b$ ve $y = X - 1 + a Y^2/b^2$ bulunur, dolayısıyla ters dönüşüm vardır ve süreklidir.
2. $DH = \begin{pmatrix} -2ax & 1 \\ b & 0 \end{pmatrix}$ matrisinin determinantı $-b$'dir. $R_1, \ldots, R_n$ köşegen elemanlarının çarpımı $|\det DH^n| = |b|^n$'dir, bu yüzden @eq:chao-qr içindeki iki ortalamanın toplamı tam olarak $\log |b|$ eder.
3. $x = 1 - a x^2 + bx$ denklemi $1.4 x^2 + 0.7 x - 1 = 0$ verir, dolayısıyla $x = 0.6314$ ya da $x = -1.1314$ ve $y = 0.3x$: $(0.6314, 0.1894)$ ve $(-1.1314, -0.3394)$ noktaları.
:::

::: solution exr:chao-lyapunov-compute
1. $(0, 0)$ noktasından $1000$ adım sonra, $n = 10^3, \ldots, 10^6$ için birinci üs $0.4083, 0.4267, 0.4180, 0.4195$ olur. Üs, rastgele bir ortalamanın hızı olan $n^{-1/2}$ gibi yavaşça dengelenir. @exr:chao-henon-basics gereğince toplam, $\log 0.3$'ten yalnızca yuvarlama kadar, yani $10^{-13}$'ün altında bir farkla ayrılır.
2. $h = 0.01$ ve $T = 1000$ ile: $0.9053, -0.0008, -14.571$. $h = 0.005$ ile: $T = 1000$ için $0.9019, -0.0012, -14.567$ ve $T = 4000$ için $0.9080, -0.0001, -14.5745$. $\lambda_1$'in yalnızca ilk ondalık basamağı ve $\lambda_3$'ün iki basamağı kararlıdır. Toplam, $h = 0.005$ ile $10^{-5}$ ve $h = 0.01$ ile $2 \cdot 10^{-4}$ duyarlılıkla $-\frac{41}{3} = -13.6667$'dir. Bu çok daha iyidir, çünkü toplamın hatası yalnızca Runge-Kutta adımından gelir.
3. Hénon dönüşümü için $D_{KY} = 1.258$ ve Lorenz sistemi için $2.062$. Kutu sayma değeri olan $1.23$, $1.258$'den düşüktür. Kutu sayımları limitlerine yavaş yaklaşır ve @eq:chao-kaplan-yorke bu çekici için bir sanıdır.
:::

::: solution exr:chao-lean
```lean
import Mathlib.Analysis.Calculus.Deriv.Comp
import Mathlib.Analysis.Calculus.Deriv.Mul

/-- The map `x ↦ 2x` on the real line. -/
def dbl (x : ℝ) : ℝ := 2 * x

theorem dbl_hasDerivAt (x : ℝ) : HasDerivAt dbl 2 x := by
  show HasDerivAt (fun y : ℝ => 2 * y) 2 x
  simpa using (hasDerivAt_id' x).const_mul (2 : ℝ)

/-- At the fixed point `0`, by the chain rule along the orbit. -/
theorem dbl_iterate_hasDerivAt_zero (n : ℕ) : HasDerivAt dbl^[n] (2 ^ n) 0 :=
  HasDerivAt.iterate (hf := dbl_hasDerivAt 0) (hx := by simp [dbl]) (n := n)

theorem dbl_iterate (n : ℕ) : dbl^[n] = fun x => 2 ^ n * x := by
  induction n with
  | zero => funext x; simp
  | succ n ih =>
    funext x
    rw [Function.iterate_succ_apply', ih]
    simp only [dbl]
    ring

/-- At every point. -/
theorem dbl_iterate_hasDerivAt (n : ℕ) (x : ℝ) : HasDerivAt dbl^[n] (2 ^ n) x := by
  rw [dbl_iterate]
  simpa using (hasDerivAt_id' x).const_mul ((2 : ℝ) ^ n)
```

Dosya Mathlib ile kontrol edildi. `HasDerivAt.iterate` bir sabit nokta ister, çünkü aynı türevi $n$ kez çarpar. Diğer noktalarda iş, yinelemenin formülüne düşer.
:::

::: solution exr:chao-banks-finite
1. Her nokta periyodiktir ve her $\{ x \}$ kümesi açıktır. $f$ tek bir çevrim olduğundan, verilen her $y$ için $f^n$'nin $x$'i $y$'ye gönderdiği bir $n$ vardır, dolayısıyla $f$ geçişlidir. $\varepsilon$, iki noktanın en küçük uzaklığından küçük alınırsa, $x$'e $\varepsilon$ kadar yakın tek $y$ noktası $x$'in kendisidir, bu yüzden hassas bağımlılık yoktur. İspat ilk adımında bozulur: $X$ sonludur ve yalnızca bir periyodik yörünge vardır.
2. $|2^n x - 2^n y| = 2^n |x - y|$ sınırsız büyür. $\log$ dönüşümü, onu $\mathbb{R}$ üzerinde bir izometri olan $u \mapsto u + \log 2$ dönüşümüne eşlenik yapar.
3. $h \colon X \to Y$, $f$'den $g$'ye bir eşleniklik olsun ve $\delta$, $f$ için işe yarasın. $h^{-1}$ düzgün süreklidir, bu yüzden $d(u, v) < \delta'$ iken $d(h^{-1} u, h^{-1} v) < \delta$ olacak şekilde bir $\delta' > 0$ vardır. $u \in Y$ ve $\varepsilon > 0$ için, $d(x, y) < \eta$ iken $d(h x, h y) < \varepsilon$ olacak şekilde $\eta$ seçin. $f$'nin $x = h^{-1}(u)$ noktasında $\eta$ için hassas bağımlılığı $y$ ve $n$ verir. O zaman $v = h(y)$ noktasının $u$'ya uzaklığı $\varepsilon$'dan küçüktür ve $d(g^n u, g^n v) \ge \delta'$ olur.
:::

::: solution exr:chao-entropy-power
1. $m$'yi sabitleyin ve $n = qm + r$ yazın, burada $0 \le r < m$. O zaman $a_n \le q a_m + a_r$ ($a_0 = 0$ ile) ve $\limsup a_n/n \le a_m/m$. $m$ üzerinden infimum almak $\limsup a_n / n \le \inf a_m/m \le \liminf a_n/n$ verir.
2. $g = f^k$ yazın ve $d^g_n$ ile $d^f_n$ metriklerini kullanın. $d^g_n \le d^f_{nk}$ olduğundan, $g$'nin bir $(n, \varepsilon)$-ayrılmış kümesi $f$ için $(nk, \varepsilon)$-ayrılmıştır, dolayısıyla $h(g) \le k h(f)$. Tersine, düzgün süreklilikle, $d(x, y) < \eta$ iken $i < k$ için $d(f^i x, f^i y) < \varepsilon$ olacak şekilde bir $\eta$ vardır. O zaman $g$'nin bir $(n, \eta)$-geren kümesi $f$ için $(nk, \varepsilon)$-gerendir. @eq:chao-r-s ile $s_f(nk, 2\varepsilon) \le r_f(nk, \varepsilon) \le r_g(n, \eta) \le s_g(n, \eta)$, dolayısıyla $k h(f, 2\varepsilon) \le h(g, \eta) \le h(g)$.
3. $h(f_\mu^2) = 2 h(f_\mu)$, madde 2'nin bir durumudur ve $h(L^3) = 3 \log 2$.
:::

::: solution exr:chao-doubling-shadowing
1. @thm:chao-shadowing içindeki gibi yükseltmeleri seçin ve $k \ge N$ için $e_k = 0$ olsun. O zaman $2u_k - e_k = \sum_{j \ge 1} 2^{-j} e_{k+j} = u_{k+1}$, dolayısıyla $\tilde x_k = \tilde y_k + u_k$ noktaları $\tilde x_{k+1} = 2 \tilde x_k$ eşitliğini sağlar ve $|u_k| \le \delta \sum_{j \ge 0} 2^{-(j+1)} = \delta$.
2. Sonlu bir sözde yörünge için madde 1'deki gölgede $|u_k| \le (1 - 2^{k-N}) \delta$ olur, çünkü $j \ge N$ için $e_j = 0$. $x_0$'a $2^{-N} \delta$ kadar yakın bir nokta, $k \le N$ adımına gelindiğinde $y_k$'den en çok $2^{k-N} \delta$ daha uzaklaşır. Dolayısıyla o da sözde yörüngeyi $\delta$-gölgeler ve gölgeleyen nokta tek değildir. $k \ge 0$ için iki gölgeleyen noktanın birbirine uzaklığı sonsuza dek en çok $2\delta < \frac14$ olur ve $D$ bu uzaklıkları ikiye katlar, bu yüzden noktalar çakışır.
3. İkili bir kayan noktalı sayıyı ikiye katlayıp tam kısmı atmak kesindir. Dolayısıyla program, saklanan sayının, yani diyadik bir rasyonel sayının gerçek yörüngesini hesaplar ve bu yörünge, ikili basamak sayısı kadar adım sonra $0$'a ulaşır. Bu yörünge kendini gölgeler ve tipik bir yörünge değildir.
:::

::: solution exr:chao-entropy-factor
1. $x \le \frac12$ için $T(T x) = T(2x) = T(D x)$. $x \ge \frac12$ için $T(T x) = T(2 - 2x) = T(2x - 1) = T(D x)$, çünkü $T(1 - y) = T(y)$. $T(0) = T(1)$ olduğundan $T$ çember üzerinde süreklidir ve örtendir.
2. @thm:chao-entropy-conjugacy ve @ex:chao-doubling-entropy gereğince $h(T) \le h(D) = \log 2$.
3. $\pi(s) = \sum_i s_i 2^{-i-1}$ süreklidir, örtendir ve @eq:orb-doubling-binary gereğince $\pi \circ \sigma = D \circ \pi$. Bir eşleniklik değildir, çünkü $\pi(0111\ldots) = \pi(1000\ldots)$.
:::

::: solution exr:chao-akm
1. $X$'in $\mathcal{U}_m$ kümeleriyle bir örtüsü ve $\mathcal{U}_n$ kümeleriyle bir örtüsü, $f^m$ ile geri çekilerek, $\mathcal{U}_{m+n}$ kümelerinden bir örtüye kesişir, dolayısıyla $N(\mathcal{U}_{m+n}) \le N(\mathcal{U}_m) N(\mathcal{U}_n)$. @exr:chao-entropy-power alıştırmasının madde 1'i $\log N(\mathcal{U}_n)$'ye uygulanır.
2. $\mathcal{U}$, çapı $\varepsilon$'dan küçük açık kümelerden oluşan bir örtü olsun. Bir $(n, \varepsilon)$-ayrılmış kümenin herhangi iki noktası hiçbir zaman $\mathcal{U}_n$'nin aynı kümesinde bulunmaz, dolayısıyla $s(n, \varepsilon) \le N(\mathcal{U}_n)$. Tersine, $\varepsilon$, $\mathcal{U}$'nun bir Lebesgue sayısı olsun. Bir $(n, \frac\varepsilon3)$-geren kümenin bir noktası etrafındaki $\frac\varepsilon3$ yarıçaplı her $d_n$-yuvarı $\mathcal{U}_n$'nin bir kümesinde yer alır, dolayısıyla $N(\mathcal{U}_n) \le r(n, \frac\varepsilon3)$. Limit almak $h(f) = h_{AKM}(f)$ verir.
3. Bir $h$ eşlenikliği, $X$'in sonlu açık örtülerini $Y$'nin örtülerine gönderir ve $h(\mathcal{U}_n) = (h \mathcal{U})_n$.
:::

::: solution exr:chao-lorenz-paper
1. $x_0, \ldots, x_{p-1}$ bir çevrim olsun. Köşelerde tek taraflı türevlerle zincir kuralına göre, $x_0$'ın her iki yanında $|(g^p)'| > 1$, dolayısıyla yakındaki noktalar uzaklaşır ve çevrim iter. O zaman Lorenz dönüşümünün her çevrimi iter. Bu, Lorenz'in ileri sürdüğü gibi, çekicideki çözümlerin periyodik olmadığını düşündürür.
2. $(1, 1, 1)$ noktasından, Euler çözümünün $x$ koordinatı, ilk hızlı salınımda, daha $t = 0.23$'te Runge-Kutta çözümününkinden $1$'den fazla farklıdır. Lorenz'inki gibi ikinci mertebeden olan Heun yöntemi $t = 10.5$'e kadar farkı $1$'in altında tutar. Her adım bir hata yapar ve hatalar, başlangıçtaki pertürbasyonlar gibi, $\lambda_1$ hızıyla büyür.
3. Hesaplanmış bir çözüm, zaman-$0.01$ dönüşümünün küçük hatalı bir sözde yörüngesidir. Gölgeleme geçerli olsaydı, çözüm gerçek bir çözüme yakın olurdu ve çekicinin biçimi doğru çıkardı. Lorenz çekicisi orijindeki denge noktasını içerir ve hiperbolik bir küme değildir, bu yüzden @thm:chao-shadowing ve Bowen'in lemması doğrudan uygulanmaz.
:::
