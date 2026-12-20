---
title: Çözümler
source: content/C1-numerical-analysis/02-nonlinear-equations/solutions.md
source_hash: "c1d6fd78"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:nle-brackets
1. $(1, -1)$ ve $(2, 2)$ noktalarından geçen kiriş eksenle $x = 2 - 2/3 = 4/3$ noktasında kesişir. $f(4/3) = -2/9 < 0$ olduğu için yeni kök aralığı $[4/3, 2]$'dir.
2. Kiriş dışbükey grafiğin üstünde kalır, bu yüzden sıfırı kökün solunda, $f < 0$ olan yerde bulunur. Sol uç hareket eder, sağ uç yerinde kalır.
3. Aralık testi: kök, kök aralığının içindedir, bu yüzden kök aralığının uzunluğu hatayı sınırlar.
:::

::: answer chk:nle-fixed-point
1. $g'(x) = -2/x^2$ olduğundan $g'(\sqrt{2}) = -1$. $x_0 = 1$ ile başlarsak noktalar $1, 2, 1, 2, \dots$ olur, yani bir devirdir.
2. $\Delta x_0 = -1/2$ ve $\Delta^2 x_0 = 1/4$ olduğundan $\hat{x}_0 = 1 - (1/4)/(1/4) = 0$ bulunur, bu da limittir.
3. $f'$ yerine, $p$ noktasına uzaklığı hatayla birlikte küçülen noktalardan geçen bir fark bölümü koyar. Böylece fark bölümü yeterince hızlı biçimde kesinleşir. @exr:nle-aitken-secant kiriş yöntemiyle bağlantıyı gösterir.
:::

::: answer chk:nle-newton
1. $x_1 = 2 - 2/4 = 1.5$ ve $x_2 = 1.5 - 0.25/3 = 17/12 \approx 1.41667$.
2. $1 - a x_n (2 - a x_n) = 1 - 2 a x_n + a^2 x_n^2 = (1 - a x_n)^2$.
3. Oran $1/2$'dir. $x - 2 f(x)/f'(x)$ adımı ikinci mertebeyi geri getirir.
:::

::: answer chk:nle-secant
1. $f(1) = -1$ ve $f(2) = 2$ olduğundan $x_2 = 2 - 2 \cdot 1/3 = 4/3$.
2. $F_{11} = 144$. On bir adımdan sonra sınır $\delta^{144}$ olur. Örneğin $\delta = 1/2$ için $2^{-144}$.
3. $\theta = 1 > 0.44$ olduğunda kazanan kiriş yöntemidir.
:::

::: answer chk:nle-brent
1. $(a, f_a) = (0, -1)$, $(b, f_b) = (1, 1)$ ve $(c, f_c) = (2, 5)$ için @eq:nle-iqi şunu verir: $0 + 5/8 - 1/12 = 13/24 \approx 0.542$.
2. $a$ ve $b$ kökün aynı tarafında olabilir. $c$ noktası işaret değişimini korur, bu yüzden bir ikiye bölme adımı her zaman mümkündür.
3. $a = c$ olduğunda, yani yalnızca iki farklı nokta bilindiğinde: başlangıçta ve bir ikiye bölme adımından sonra.
:::

::: answer chk:nle-polynomials
1. $q = 1, 1, -1, -6$ ve $d = 0, 1, 2, 1$ olduğundan $p(1) = -6$ ve $p'(1) = 1$.
2. İleriye doğru: $b_2 = 1$, $b_1 = -6 + 1 = -5$, $b_0 = 11 - 5 = 6$. Geriye doğru: $b_0 = 6$, $b_1 = (6 - 11)/1 = -5$, $b_2 = (-5 + 6)/1 = 1$. İkisi de $x^2 - 5x + 6$ verir.
3. Matrisin satırları $(0, -2)$ ve $(1, 3)$'tür. Karakteristik polinomu $\lambda^2 - 3\lambda + 2 = (\lambda - 1)(\lambda - 2)$'dir.
:::

::: answer chk:nle-systems
1. $J_{\mathbf{f}}$ matrisinin satırları $(y, x)$ ve $(1, -1)$'dir. $(2, 1)$ noktasında $\mathbf{f} = (1, 1)$ olur ve $s_1 + 2 s_2 = -1$, $s_1 - s_2 = -1$ denklemleri $\mathbf{s} = (-1, 0)$ verir. Adım $(1, 1)$ köküne iner.
2. Yarıçap, $J_{\mathbf{f}}$ matrisini bütün yuvarda $\lVert J_{\mathbf{f}}^{-1} \rVert \le 2\beta$ ile tersinir tutar ve hatanın ilk adımda küçülmesini sağlar.
3. İlkinden sonra Jacobi matrislerinden ve ayrışımlardan tasarruf eder, karesel yakınsamayı kaybeder: yakınsama doğrusaldır.
:::

## Alıştırmalar

::: solution exr:nle-by-hand
1. Orta noktalar $1.5$, $1.25$ ve $1.375$'tir. Hatalar $0.175$, $-0.075$ ve $0.050$'dir.
2. İkisi de $1.16667$ ve $1.25311$ değerlerini verir, çünkü kiriş yöntemi iki adım boyunca kök aralığıyla aynı iki noktayı kullanır. Sonra regula falsi $1.29344$ verir, hata $-0.031$'dir. Kiriş yöntemi $1.33721$ verir, hata $0.012$'dir.
3. $1.347826$, $1.325200$ ve $1.3247182$. Hatalar $2.3 \cdot 10^{-2}$, $4.8 \cdot 10^{-4}$ ve $2.2 \cdot 10^{-7}$'dir.
:::

::: solution exr:nle-half-plus
Sabit nokta $p = \sqrt{2}$'dir. $g'(x) = 1/2 - 1/x^2$ orada sıfır olur ve $g''(x) = 2/x^3$ sıfır olmaz. Bu yüzden @thm:nle-fixed-point-order gereğince mertebe 2'dir ve sabit $g''(p)/2 = 1/(2\sqrt{2}) \approx 0.354$'tür. Bu, $x^2 - 2$ için Newton yöntemidir.
:::

::: solution exr:nle-reciprocal
1. $f'(x) = -1/x^2$ olduğundan $x - f/f' = x + x^2 (1/x - a) = x(2 - ax)$.
2. $r_n = r_0^{2^n}$ dizisi ancak ve ancak $\lvert r_0 \rvert < 1$, yani $0 < x_0 < 2/a$ ise 0'a yakınsar.
3. $r_0 = 0.1$ olur ve $x_1 = 0.33$, $x_2 = 0.3333$, $x_3 = 0.33333333$ bulunur, $r_3 = 10^{-8}$'dir.
:::

::: solution exr:nle-stopping
Artık testi, $\lvert x - 1 \rvert < 10^{-1.2} \approx 0.063$ olan her $x$'i kabul eder. Newton yöntemi @prop:nle-multiple-root gereğince $9/10$ oranıyla doğrusaldır, bu yüzden hata adımın yaklaşık 9 katıdır. Aralık testi başlayamaz, çünkü $f \ge 0$ olduğundan işaret değişimi yoktur.
:::

::: solution exr:nle-falsi-sqrt2
1. $[1, 2]$ aralığından kiriş $f = -2/9$ ile $4/3$ verir, sonra $f = -1/25$ ile $2 - 2 (2/3)/(20/9) = 7/5$, sonra $2 - 2 (3/5)/(51/25) = 24/17$.
2. $f'(p)(2 - p)/f(2) = 2\sqrt{2}(2 - \sqrt{2})/2 = 2\sqrt{2} - 2$ olduğundan oran $3 - 2\sqrt{2}$'dir. $-0.0809$, $-0.0142$, $-0.00245$ hatalarının oranları $0.176$ ve $0.172$'dir.
:::

::: solution exr:nle-aitken-secant
1. $f(x_n) = \Delta x_n$ ve $f(x_{n + 1}) = \Delta x_{n + 1}$ olduğundan kiriş adımı $x_{n + 1} - \Delta x_{n + 1} \Delta x_n / \Delta^2 x_n$ olur. $\hat{x}_n$ ile farkı $\Delta x_n - \Delta x_n (\Delta x_{n + 1} - \Delta x_n)/\Delta^2 x_n = 0$'dır.
2. $\Delta x_n = -1/((n + 1)(n + 2))$ ve $\Delta^2 x_n = 2/((n + 1)(n + 2)(n + 3))$ değerleri $\hat{x}_n = 1/(2(n + 2))$ verir. $e_{n + 1}/e_n$ oranları $C = 1$'e yakınsar ve önerme bunu dışarıda bırakır.
:::

::: solution exr:nle-triple
1. $f/f' = (x - 1)/3$ olduğundan $x - f/f' - 1 = \frac{2}{3}(x - 1)$ ve $x - 3f/f' = 1$ olur.
2. $(m - 1)/m = 0.75$ denkleminden $m = 4$ bulunur.
:::

::: solution exr:nle-cos-forms
$\lvert g_1'(p) \rvert = \sin p = 0.674$. $\sqrt{1 - p^2} = \sin p$ olduğundan $\lvert g_2'(p) \rvert = 1/\sin p = 1.485 > 1$ olur, bu yüzden $g_2$, $p$ noktasından uzaklaşır. $\lvert g_3'(p) \rvert = (1 - \sin p)/2 = 0.163$. $g_1$ ve $g_3$ biçimleri yakınsar ve en hızlısı $g_3$'tür.
:::

::: solution exr:nle-system-circle
$(2, 0)$ noktasında $\mathbf{f} = (2, 2)$ olur ve $J_{\mathbf{f}}$ matrisinin satırları $(4, 0)$ ve $(1, -1)$'dir, bu yüzden $\mathbf{x}_1 = (1.5, 1.5)$ bulunur. Köşegen üzerinde yöntem, $2t^2 - 2$ için Newton yöntemidir: $\mathbf{x}_2 = (13/12, 13/12)$ ve $\mathbf{x}_3 = (1.003205, 1.003205)$. $0.5$, $0.0833$, $0.0032$, $5.1 \cdot 10^{-6}$ hatalarının $e_{n + 1}/e_n^2$ oranları $0.33$, $0.46$, $0.50$'dir.
:::

::: solution exr:nle-cost-digits
Newton yöntemi basamakları ikiye katlar: 4 adımda $1, 2, 4, 8, 16$, maliyet $4(1 + \theta)$, yani $5$ ya da $8$. Kiriş yöntemi son iki adımın basamaklarını toplar: 6 adımda $1, 1, 2, 3, 5, 8, 13, 21$, maliyet 6. @eq:nle-cost eşitsizliğinin söylediği gibi, Newton yöntemi $\theta = 0.25$ için kazanır, $\theta = 1$ için kaybeder.
:::

::: hint exr:nle-secant-full
$\rho_n = \lvert e_{n + 1} \rvert / \lvert e_n \rvert^\phi$ ve $c_n = e_{n + 1}/(e_n e_{n - 1}) \to C$ alın. $\phi^2 = \phi + 1$ eşitliğini kullanarak $\rho_n = \lvert c_n \rvert \rho_{n - 1}^{-1/\phi}$ olduğunu gösterin. Sonra $\log \rho_n$, $-1/\phi$ çarpanlı doğrusal bir indirgeme bağıntısını sağlar ve $\log \lvert C \rvert / (1 + 1/\phi) = \log \lvert C \rvert / \phi$ değerine yakınsar.
:::

::: hint exr:nle-halley
Halley adımının, $h = f/\sqrt{\lvert f' \rvert}$ için Newton adımı olduğunu ve $h''(p) = 0$ olduğunu gösterin. O zaman $h$ için @thm:nle-newton-local teoreminin 1. maddesi $e_{n + 1} = O(e_n^3)$ verir.
:::

::: hint exr:nle-convex-everywhere
Teğet grafiğin altında kalır, bu yüzden her $x_0$ için $f(x_1) \ge 0$ ve $x_1 \ge p$ olur. Bundan sonra @prop:nle-newton-convex uygulanır. $f(x) = e^x - 2$ ve $x_0 = -5$ için $x_1 = 2e^5 - 6 \approx 290.8$ bulunur.
:::

::: hint exr:nle-double-condition
Taylor teoremi $p(x) - \varepsilon = \tfrac12 p''(r) (x - r)^2 + O(\lvert x - r \rvert^3) - \varepsilon$ verir. Katsayılardaki $u$ bağıl hatası, $\varepsilon \approx u \sum \lvert a_i r^i \rvert$ gibi etki eder, bu yüzden kökün hatası $\sqrt{u}$ mertebesindedir, yaklaşık $10^{-8}$.
:::

::: hint exr:nle-basins-four
$z = t(1 + i)$ için Newton adımı $(1 + i)(12 t^4 - 1)/(16 t^3)$ verir, yine köşegen üzerindedir, oysa 1'in dördüncü köklerinden hiçbiri orada değildir.
:::
