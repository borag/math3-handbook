---
title: "Analitik veriler"
source: content/N9-partial-differential-equations/01-examples-classification/06-pcl-kovalevskaya.md
source_hash: "bde1e753"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Analitik katsayılı bir adi denklem için başlangıç değeri, çözümün kuvvet serisini verir. Cauchy-Kovalevskaya teoremi aynısını karakteristik olmayan bir yüzey üzerinde yapar.

## Birden çok karmaşık değişkenli fonksiyonlar

$\Omega \subseteq \mathbb{C}^n$ açık olsun. Sürekliyse ve ötekiler sabitken her $x_j$ değişkeninin bir [[holomorphic-function|holomorf fonksiyonu]] ise $v \colon \Omega \to \mathbb{C}$'ye holomorf deriz. $\mathbb{R}^n$'de $0$ yakınında gerçek analitik olan bir fonksiyon, $\mathbb{C}^n$'de $0$ yakınında holomorf bir fonksiyona genişler, çünkü kuvvet serisi orada yakınsar. $r > 0$ ve $v \colon P_r \to \mathbb{C}^N$ için
$$ P_r = \{ x \in \mathbb{C}^n : |x_j| < r \text{, şu değerler için: } j = 1, \dots, n \} , \qquad \lVert v \rVert_r = \sup_{x \in P_r} \max_i |v_i(x)| $$
olsun. $N \times N$ boyutlu bir $A$ matris fonksiyonu için $\lVert A \rVert_r = \sup_{x \in P_r} \max_i \sum_l |A_{il}(x)|$ olsun. O zaman $\lVert Av \rVert_r \le \lVert A \rVert_r \lVert v \rVert_r$ olur.

::: lemma lem:pcl-loss (Bir türev yarıçapın bir parçasına mal olur) {lean="none: this library has it only in one complex variable, not on a polydisc"}
$v \colon P_r \to \mathbb{C}^N$ holomorf ve $0 < \varepsilon < r$ olsun. O zaman her $v_{x_j}$, $P_r$ üzerinde holomorftur. $\lVert v \rVert_r < \infty$ ise $\lVert v_{x_j} \rVert_{r - \varepsilon} \le \frac{1}{\varepsilon} \lVert v \rVert_r$ olur.
:::

::: proof
Önce sınırı ispatlayalım. $\lVert v \rVert_r < \infty$, $x \in P_{r - \varepsilon}$ ve $0 < \rho < \varepsilon$ olsun. Her $v_i$ bileşeni, yalnızca $x_j$ değişkeninin fonksiyonu olarak, $x_j$ merkezli $\rho$ yarıçaplı kapalı diski içeren bir açık küme üzerinde holomorftur. Cauchy kestirimi (@thm:cif-estimates) $|\partial_{x_j} v_i(x)| \le \lVert v \rVert_r / \rho$ verir. $\rho \to \varepsilon$ alın. İlk iddia için $x$, bir $x^0 \in P_r$ noktasının yakınında olsun. @thm:cif-derivative-formula gereğince, $x^0_j$ çevresinde sabit tutulan küçük bir $\Gamma$ çemberiyle şu elde edilir:
$$ v_{x_j}(x) = \frac{1}{2\pi i} \oint_\Gamma \frac{v(x_1, \dots, \zeta, \dots, x_n)}{(\zeta - x_j)^2} \, d\zeta , $$
burada $\zeta$, $j$ yerindedir. İntegrant $(\zeta, x)$'e göre sürekli ve her $x_l$'ye göre holomorftur. Demek ki integral $x$'e göre süreklidir ve @prop:cif-integral-holomorphic gereğince her $x_l$'ye göre holomorftur.
:::

## Teorem

$R > 0$ olsun. $A_1, \dots, A_n$ ve $B$, elemanları $P_R$ üzerinde sınırlı holomorf fonksiyonlar olan $N \times N$ matrisler olsun. Şunu tanımlayalım:
$$ Lv = \sum_{j=1}^{n} A_j(x) v_{x_j} + B(x) v . $$ {#eq:pcl-operator}

::: theorem thm:pcl-kovalevskaya (Cauchy-Kovalevskaya, doğrusal sistemler) {lean="none: Mathlib has no Cauchy-Kovalevskaya theorem and no majorant method for power series in several variables"}
$u_0 \colon P_R \to \mathbb{C}^N$ holomorf ve sınırlı, $0 < \delta < R$ olsun ve şunlar tanımlansın:
$$ C = \sum_{j=1}^{n} \lVert A_j \rVert_R + \delta \lVert B \rVert_R , \qquad T = \frac{\delta}{eC} \quad (T = \infty \text{, eğer } C = 0) . $$

1. Aşağıdaki seri
$$ u(t, x) = \sum_{k=0}^{\infty} \frac{t^k}{k!} L^k u_0(x) $$ {#eq:pcl-exponential-series}
$|t| < T$, $x \in P_{R - \delta}$ için yakınsar; $T' < T$ ise $|t| \le T'$ için düzgün yakınsar. Toplam $(t, x)$'e göre holomorftur, $|u_i(t, x)| \le \frac{\lVert u_0 \rVert_R}{1 - |t|/T}$'yi sağlar ve şunlar geçerlidir:
$$ u_t = Lu , \qquad u(0, x) = u_0(x) . $$ {#eq:pcl-system}
2. $w$, $r \le R - \delta$ olmak üzere $|t| < T_1$, $x \in P_{r}$ için holomorf olsun ve orada @eq:pcl-system problemini sağlasın. O zaman $|t| < \min(T, T_1)$ ve $x \in P_r$ için $w = u$ olur.
:::

Buna doğrusal sistemler için **Cauchy-Kovalevskaya teoremi** (Cauchy-Kovalevskaya theorem) denir. Bir $L$ matrisi için seri $e^{tL} u_0$'dır ve her zaman yakınsar. Burada $L$ türevler içerir ve @fig:pcl-radius içindeki resim, ispatın bunların bedelini nasıl ödediğini gösteriyor.

::: figure fig:pcl-radius {fig=n9-pcl-radius width=0.85}
$k = 5$ için ispattaki yarıçap kaybı. $L$'nin her kullanımı daha küçük bir polidiske geçer. $k$ adımın her birinin uzunluğu $\delta/k$'dir ve bu adımlar $R$ yarıçapından $R - \delta$'ya götürür.
:::

::: proof
Planın dört adımı vardır. Adım 1, $L$'nin bir kullanımını sınırlar. Adım 2, $\delta$ kaybını $k$ adım arasında paylaştırarak $L^k u_0$'ı sınırlar. Adım 3 seriyi toplar, Adım 4 tekliği ispatlar.

Adım 1. $v$, $r \le R$ olmak üzere $P_r$ üzerinde holomorf ve sınırlı, $0 < \varepsilon < r$ olsun. @lem:pcl-loss gereğince $Lv$, $P_r$ üzerinde holomorftur ve şu geçerlidir:
$$ \lVert Lv \rVert_{r - \varepsilon} \le \Big( \frac{1}{\varepsilon} \sum_j \lVert A_j \rVert_R + \lVert B \rVert_R \Big) \lVert v \rVert_r . $$

Adım 2. $k \ge 1$ sabit ve $\varepsilon = \delta/k$ olsun. $\varepsilon \lVert B \rVert_R \le \delta \lVert B \rVert_R$ olduğundan, Adım 1'deki çarpan en çok $C/\varepsilon = Ck/\delta$'dır. $i = 0, \dots, k$ için $r_i = R - i\delta/k$ olsun. $L^i u_0$ fonksiyonları $P_R$ üzerinde holomorftur. $v = L^i u_0$, $r = r_i$ ile Adım 1 şunu verir:
$$ \lVert L^{i+1} u_0 \rVert_{r_{i+1}} \le \frac{Ck}{\delta} \lVert L^i u_0 \rVert_{r_i} , \qquad i = 0, \dots, k - 1 . $$
Burada $L^i u_0$, bir önceki eşitsizlik gereğince $P_{r_i}$ üzerinde sınırlıdır. $k$ adımdan sonra şu elde edilir:
$$ \lVert L^k u_0 \rVert_{R - \delta} \le \Big( \frac{Ck}{\delta} \Big)^k \lVert u_0 \rVert_R . $$ {#eq:pcl-power-bound}

Adım 3. $e^k = \sum_m k^m/m!$ serisinin bir terimi $k^k/k!$'dir, dolayısıyla $k^k \le e^k k!$ olur. @eq:pcl-power-bound ile $x \in P_{R - \delta}$ için şu elde edilir:
$$ \Big| \frac{t^k}{k!} (L^k u_0)_i(x) \Big| \le \frac{|t|^k}{k!} \cdot \frac{C^k e^k k!}{\delta^k} \lVert u_0 \rVert_R = \Big( \frac{|t|}{T} \Big)^k \lVert u_0 \rVert_R . $$ {#eq:pcl-term-bound}
Bu, $k = 0$ için de doğrudur. $|t| \le T' < T$ için serinin yakınsak bir geometrik majorantı vardır. Demek ki seri düzgün yakınsar, toplam süreklidir ve 1. maddedeki sınırı sağlar. @cor:cif-series gereğince toplam $t$'ye ve her $x_j$'ye göre holomorftur ve terim terim türevi alınabilir. $t$'ye göre türev şudur:
$$ u_t = \sum_{k=1}^{\infty} \frac{t^{k-1}}{(k-1)!} L^k u_0 = \sum_{k=0}^{\infty} \frac{t^k}{k!} L (L^k u_0) = L u . $$
Son eşitlikte $L$'yi toplamın dışına aldık. Buna izin vardır, çünkü $L$ yalnızca $x_j$'lere göre birinci türevler ve $x$'in fonksiyonlarıyla çarpımlar içerir. $t = 0$'da toplam $u_0$'dır.

Adım 4. $w$, 2. maddedeki gibi olsun. @lem:pcl-loss gereğince $w$'nin bütün türevleri holomorftur, dolayısıyla süreklidir ve türevlerin sırası önemli değildir. $L$'nin katsayıları $t$'yi içermez. Demek ki $\partial_t (Lw) = L(\partial_t w)$ ve tümevarımla $\partial_t^k w = L^k w$ olur. $t = 0$'da bu, $\partial_t^k w(0, x) = L^k u_0(x)$'tir. Demek ki sabit $x$ için, $t$'nin fonksiyonları olarak $w$ ve $u$'nun $0$'daki Taylor serileri aynıdır ve @thm:cif-analytic gereğince $|t| < \min(T, T_1)$ için çakışırlar.
:::

Bir öteleme, teoremi herhangi bir $x^0$ noktasının yakınında verir. Katsayılar ve $u_0$ gerçek $x$ için gerçekse, bütün $L^k u_0$'lar da gerçektir ve $u$ gerçek $t$ için gerçektir. Demek ki $\mathbb{R}^n$'nin bir noktası yakınındaki gerçek analitik veriler, bu noktanın yakınında gerçek analitik bir çözüm verir.

::: example ex:pcl-laplace-system (Bir sistem olarak Laplace denklemi)
Harmonik bir $u(x, y)$ fonksiyonu için $p = u_x$ ve $q = u_y$ olsun ve $t$'nin rolünü $y$ oynasın. O zaman $p_y = q_x$ ve $q_y = -p_x$ olur. Demek ki $w = (p, q)$, $A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$ ile $w_y = A w_x$'i sağlar. Burada $\lVert A \rVert = 1$ ve $B = 0$'dır, dolayısıyla her $\delta$ için $C = 1$ olur. Veriler $|x| < R$ için holomorf ve sınırlıysa, çözüm $|x| < R - \delta$ ve $|y| < \delta/e$ için vardır. Bu, @prop:pcl-hadamard ile çelişmez. Teoremin sınırı $\mathbb{C}$'deki $|x| < R$ diskini kullanır ve orada Hadamard'ın verileri büyüktür: $x = iR$ yakınında $|\sin nx|$, $\frac12 e^{nR}$'ye yakındır.
:::

## Daha genel denklemler

::: remark rem:pcl-time-dependent ($t$'ye bağlı katsayılar ve bir sağ taraf)
Katsayılar $A_j(t, x)$, $B(t, x)$ holomorf fonksiyonları olsun. Bir $s$ değişkeni ekleyin ve şunu çözün:
$$ W_t = -W_s + \sum_j A_j(s, x) W_{x_j} + B(s, x) W , \qquad W(0, s, x) = u_0(x) . $$
Bunun katsayıları $t$'yi içermez. O zaman $u(t, x) = W(t, t, x)$, $u_t = W_t + W_s = \sum_j A_j(t, x) u_{x_j} + B(t, x) u$ ve $u(0, x) = u_0(x)$'i sağlar. Bir $f(t, x)$ sağ tarafı bir bilinmeyen daha gerektirir: onu, $\partial_t u_{N+1} = 0$ denklemi ve $u_{N+1} = 1$ verisiyle $f \cdot u_{N+1}$ olarak yazın.
:::

::: corollary cor:pcl-second-order (İkinci mertebeden denklemler) {lean="none: follows from the Cauchy-Kovalevskaya theorem, which Mathlib does not have"}
$a_{ij}$, $b_i$, $e_i$, $d$, $g$, $P_R$ üzerinde sınırlı holomorf fonksiyonlar olsun; $u_0$, $u_1$ de $P_R$ üzerinde holomorf, $u_0$, $\nabla u_0$ ve $u_1$ sınırlı olsun. O zaman her $r < R$ için öyle bir $T > 0$ vardır ki şu problemin
$$ u_{tt} = \sum_{i,j} a_{ij} u_{x_i x_j} + \sum_i e_i u_{t x_i} + \sum_i b_i u_{x_i} + d u_t + g u , \qquad u(0, x) = u_0 , \ u_t(0, x) = u_1 $$ {#eq:pcl-ck-second}
$|t| < T$, $x \in P_r$ için tek bir holomorf çözümü vardır.
:::

::: proof
$q = u_t$ ve $p_i = u_{x_i}$ olsun. @eq:pcl-ck-second probleminin bir çözümü, verileri $u_0$, $\partial_{x_i} u_0$, $u_1$ olan şu sistemin bir çözümünü verir:
$$ u_t = q , \qquad (p_i)_t = q_{x_i} , \qquad q_t = \sum_{i,j} a_{ij} (p_i)_{x_j} + \sum_i e_i q_{x_i} + \sum_i b_i p_i + d q + g u $$ {#eq:pcl-first-order-system}
Bu, $N = n + 2$ ile @eq:pcl-system biçimindedir, dolayısıyla $\delta = R - r$ ile @thm:pcl-kovalevskaya gereğince tek bir holomorf çözümü vardır. Demek ki @eq:pcl-ck-second probleminin en çok bir çözümü vardır. Tersine, $(u, p, q)$ sistemi çözsün. O zaman $(p_i - u_{x_i})_t = q_{x_i} - q_{x_i} = 0$'dır ve $t = 0$'da $p_i = u_{x_i}$'dir, dolayısıyla her $t$ için $p_i = u_{x_i}$ olur. @eq:pcl-ck-second problemini elde etmek için bunu ve $q = u_t$'yi son denklemde yerine koyun.
:::

$2$. mertebeden bir denklem ancak ve ancak $u_{tt}$'nin katsayısı $0$ değilse, yani $t = 0$ yüzeyi karakteristik değilse $u_{tt}$ için çözülebilir. Aynı yöntem $m$ mertebesi için de işler. Karakteristik olmayan analitik bir yüzey, analitik bir değişken değiştirmeyle bir düzlem olur.

::: remark rem:pcl-nonlinear (Doğrusal olmayan teorem, ispatsız)
$F(t, x, u, p_1, \dots, p_n)$, $(0, 0, u_0(0), \nabla u_0(0))$ yakınında gerçek analitik, $u_0$ da $0$ yakınında gerçek analitik olsun. O zaman $u(0, x) = u_0(x)$ ile $u_t = F(t, x, u, u_{x_1}, \dots, u_{x_n})$ sisteminin $(0, 0)$ yakınında tek bir gerçek analitik çözümü vardır. İspat, kuvvet serisini, katsayıları daha büyük olan daha basit bir problemin serisiyle karşılaştırır. İspat [@evans2010, Kısım 4.6] ve [@john1982, Bölüm 3] içindedir; @exr:pcl-majorants doğrusal durumu yapar.
:::

::: check chk:pcl-kovalevskaya
1. $n = N = 1$ ve $\delta = 1$ ile $u_t = 3u_x$ için $C$ ve $T$'yi bulun.
2. İspat, $L$'nin yalnızca $x$'e göre $1$ mertebeli türevler içerdiğini nerede kullanır?
3. $u_t = u_{xx}$ ısı denklemi, $x = 0$ yakınında, $x = 0$ doğrusu üzerindeki $u(0, t)$ ve $u_x(0, t)$ analitik verileriyle çözülebilir mi?
:::
