---
title: Çözümler
source: content/C4-optimization/09-interior-point/solutions.md
source_hash: "1c46d71c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ipm-penalty
$x = 1$ noktasında $2x + \nu = 0$ koşulu $\nu^* = -2$ verir. $x < 1$ için $x^2 + \rho (1 - x)$ fonksiyonunun türevi $2x - \rho$'dur. $\rho = 1$ için türev $x = \frac12$ noktasında sıfır olur. Bu nokta minimum noktasıdır ve olurlu değildir. $\rho = 3$ için $x = 1$ noktasındaki alt diferansiyel $2 + [-3, 3] = [-1, 5]$'tir ve $0$'ı içerir, bu yüzden $x = 1$ minimum noktasıdır. @prop:ipm-exact-penalty içindeki eşik $\lvert \nu^* \rvert = 2$'dir ve $1 < 2 < 3$ olur.
:::

::: answer chk:ipm-augmented
$2x + \nu + \rho (x - 1) = 0$ koşulu $x = (\rho - \nu)/(2 + \rho)$ verir, dolayısıyla $h = x - 1 = -(\nu + 2)/(2 + \rho)$ olur. Buradan $\nu_{k+1} + 2 = (\nu_k + 2)\big(1 - \rho/(2 + \rho)\big) = (\nu_k + 2)/(1 + \rho/2)$ bulunur. $\rho = 2$ için $2 \cdot 2^{-k}$ hatası, $2^{k-1} > 10^6$ olduğunda, yani $21$ turdan sonra $10^{-6}$'nın altına iner.
:::

::: answer chk:ipm-barrier
Problem ayrışır. Her koordinatta $t x - \log(1 - x) - \log(1 + x)$ fonksiyonunun türevi $t + 1/(1 - x) - 1/(1 + x)$'tir ve bu türev $t(1 - x^2) + 2x = 0$ olduğunda sıfır olur. $(-1, 1)$ aralığındaki kök $x = (1 - \sqrt{1 + t^2})/t$'dir ve $x^*(t)$ her iki koordinatta bu değeri alır. $t = 1$ için değer $1 - \sqrt 2 \approx -0.414$'tür, dolayısıyla $f(x^*(1)) = 2 - 2\sqrt 2 \approx -0.828$ olur. $p^* = -2$ ile boşluk $1.172 \le 4$'tür. Büyük $t$ için $\sqrt{1 + t^2} = t + 1/(2t) + O(t^{-3})$ olduğundan $x = -1 + 1/t + O(t^{-2})$ bulunur.
:::

::: answer chk:ipm-self-concordance
Burada $f'' = 1/x^2 + 1/(1 - x)^2$ ve $f''' = -2/x^3 + 2/(1 - x)^3$'tür. $x = \frac14$ noktasında $f'' = 16 + \frac{16}{9} = \frac{160}{9} \approx 17.78$ ve $\lvert f''' \rvert = 128 - \frac{128}{27} \approx 123.3$'tür, oysa $2 f''^{3/2} \approx 149.9$'dur. Aralık $\lvert y - \frac14 \rvert < 3/\sqrt{160} \approx 0.237$, yani $(0.013, 0.487)$'dir ve $(0, 1)$ içinde kalır.
:::

::: answer chk:ipm-path-following
Başlangıç noktası olurludur: $x_1 + x_2 = 1$ ve $A^{\mathsf T} y + s = (-1 + 2, -1 + 3) = c$. Çarpımlar $(1, \frac32)$'dir, dolayısıyla $\mu = \frac54$ ve $\lVert XSe - \mu e \rVert / \mu = \frac{\sqrt 2}{4} / \frac54 \approx 0.283 \le 0.4$ olur. Burada $\sigma = 1 - 0.4/\sqrt 2 \approx 0.717$ ve $\mu_{10} = \frac54 \sigma^{10} \approx 0.045$'tir. Denklemler $x_1 + x_2 = 1$, $s_1 = 1 - y$, $s_2 = 2 - y$ ve $x_1 (1 - y) = x_2 (2 - y) = \mu$'dur. Böylece $y < 1$, $\mu/(1 - y) + \mu/(2 - y) = 1$ denklemini çözer ve $\mu \to 0$ iken nokta $x = (1, 0)$, $y = 1$ noktasına gider.
:::

::: answer chk:ipm-primal-dual
Burada $r_p = 1 - 2 = -1$, $r_d = (1, 2) - (1, 1) = (0, 1)$ ve $\mu = 1$'dir. $x = s = e$ iken üçüncü satır $\Delta x_j + \Delta s_j = -1$ olur ve ikinci satır $\Delta s = (-\Delta y, 1 - \Delta y)$ verir. Böylece $\Delta x = (-1 + \Delta y, -2 + \Delta y)$ olur ve $\Delta x_1 + \Delta x_2 = -1$ koşulundan $\Delta y = 1$, $\Delta x = (0, -1)$ ve $\Delta s = (-1, 0)$ bulunur. Tam adım $x = (1, 0)$, $y = 1$, $s = (0, 1)$ verir. Bu nokta her iki problem için olurludur ve $\langle x, s \rangle = 0$ olduğundan optimaldir. Dolayısıyla $\mu_a = 0$ ve $\sigma = 0$'dır. $\Delta X^a \Delta S^a e$ terimi $0$'dır, bu yüzden düzeltici adım afin adıma eşittir. 7. adım yolun $0.99$'unda durur; o noktada $x = (1, 0.01)$, $s = (0.01, 1)$, $y = 0.99$, $\mu = 0.01$ ve $r_p = -0.01$'dir.
:::

::: answer chk:ipm-conic
Matrisin özdeğerleri $t + 1$ ve $t - 1$'dir. Bu yüzden matris ancak ve ancak $t \ge 1$ ise pozitif yarı tanımlıdır ve en küçük $t$ değeri $1 = \lambda_{\max}(A)$'dır. $v = (1, 1)/\sqrt 2$ olmak üzere $X = \frac12 \left[\begin{smallmatrix} 1 & 1 \\ 1 & 1 \end{smallmatrix}\right] = v v^{\mathsf T}$ matrisi için $\operatorname{tr} X = 1$ ve $\operatorname{tr}(AX) = 1$'dir. Her olurlu $t$ için $t - \operatorname{tr}(AX) = \operatorname{tr}\big((tI - A) X\big) \ge 0$'dır, dolayısıyla $t \ge 1$ olur ve $X$ bu değerin sertifikasıdır.
:::

::: answer chk:ipm-link-c3
Burada $D = \operatorname{diag}(\frac14, \frac16)$, $A D A^{\mathsf T} = \frac{5}{12}$, $r_c = \mu e - XSe = (\frac14, -\frac14)$ ve sağ taraf $-A S^{-1} r_c = -(\frac18 - \frac1{12}) = -\frac1{24}$'tür. Böylece $\Delta y = -\frac1{10}$, $\Delta s = -A^{\mathsf T} \Delta y = (0.1, 0.1)$ ve $\Delta x = S^{-1}(r_c - X \Delta s) = (0.1, -0.1)$ bulunur. Yeni nokta $x = (0.6, 0.4)$, $s = (2.1, 3.1)$ için çarpımlar $(1.26, 1.24)$'tür, dolayısıyla $\mu$ yine $1.25$ kalır ve yakınlık ölçüsü $0.283$'ten $0.011$'e düşer.
:::

## Alıştırmalar

::: solution exr:ipm-penalty-numbers
$P_\rho(x) = x^2 + \frac\rho2 (x - 1)^2$ fonksiyonunun türevi $2x + \rho(x - 1)$'dir, dolayısıyla $x_\rho = \rho/(2 + \rho)$ olur: $\rho = 1$ için $\frac13$, $\rho = 100$ için $\frac{50}{51} \approx 0.980$. $\rho (x_\rho - 1) = -2\rho/(2 + \rho)$ kestirimi $\nu^* = -2$'ye yakınsar. $1 - x_\rho = 2/(2 + \rho)$ olduğundan hata, $\rho > 2 \cdot 10^6 - 2$ için $10^{-6}$'nın altındadır.
:::

::: solution exr:ipm-central-path-interval
$t - 1/x + 1/(1 - x) = 0$ denklemini $x(1 - x)$ ile çarpın: $t x^2 - (t + 2) x + 1 = 0$. Köklerin çarpımı $1/t$, toplamı $1 + 2/t$'dir. Bu yüzden köklerden biri $(0, 1)$ içinde, öbürü $1$'in üstündedir ve $x^*(t)$ küçük olanıdır. $t = 2$ için $x^*(2) = (4 - \sqrt 8)/4 = 1 - \frac{\sqrt 2}{2} \approx 0.293$'tür. $g_1 = -x$ ve $g_2 = x - 1$ ile $\lambda_1 = 1/(2 x^*) = 1 + \frac{\sqrt 2}{2}$ ve $\lambda_2 = 1/(2(1 - x^*)) = \frac{\sqrt 2}{2}$ olur. Dual fonksiyon $q(\lambda) = \inf_x \big( (1 - \lambda_1 + \lambda_2) x - \lambda_2 \big)$'dir ve $1 - \lambda_1 + \lambda_2 = 0$ olduğundan $-\lambda_2$'ye eşittir. Böylece $q = -\frac{\sqrt 2}{2} = x^*(2) - 1 = f(x^*(2)) - 2/t$ bulunur.
:::

::: solution exr:ipm-triangle-barrier
$-\log x - \log y - \log(1 - x - y)$ fonksiyonunun gradyanı $1/x = 1/y = 1/(1 - x - y)$ olduğunda sıfır olur, dolayısıyla merkez $(\frac13, \frac13)$'tür. Bütün aylaklıklar $\frac13$'tür ve @prop:ipm-barrier-convex ile $\nabla^2 \varphi = 9 \big( e_1 e_1^{\mathsf T} + e_2 e_2^{\mathsf T} + (1, 1)(1, 1)^{\mathsf T} \big) = \left[\begin{smallmatrix} 18 & 9 \\ 9 & 18 \end{smallmatrix}\right]$ bulunur. Özdeğerleri $(1, 1)$ boyunca $27$, $(1, -1)$ boyunca $9$'dur. Dolayısıyla elipsin yarı eksenleri bu yönlerde $1/\sqrt{27} \approx 0.19$ ve $\frac13$'tür.
:::

::: solution exr:ipm-penalty-multiplier-limit
Çözüm $(-1, -1)$'dir ve orada $(1, 1) + \nu (2x_1, 2x_2) = 0$ koşulu $\nu^* = \frac12$ verir. $h = x_1^2 + x_2^2 - 2$ ile $P_\rho$'nun gradyanı $(1, 1) + 2\rho h \, (x_1, x_2)$'dir. Bu yüzden durağan bir noktada $h \ne 0$'dır ve $x_1 = x_2 = u = -1/(2\rho h)$ olur. Buradan $h = 2u^2 - 2$ ve $1 + 4\rho u (u^2 - 1) = 0$ elde edilir, ayrıca $\rho h = -1/(2u)$'dur. $\rho \to \infty$ iken $u(u^2 - 1) = -1/(4\rho) \to 0$ olur, dolayısıyla $-1$ civarındaki kök $-1$'e yakınsar ve $\rho h \to \frac12 = \nu^*$ olur.
:::

::: solution exr:ipm-multipliers-error
$Q x^* + \nu^* a = 0$ ve $\langle a, x^* \rangle = 1$ koşullarından $x^* = -\nu^* Q^{-1} a$ ve $\nu^* = -1/\beta$ bulunur. $L_\rho(\cdot, \nu)$ fonksiyonunun minimum noktasında $Qx + (\nu + \rho h) a = 0$ olur, dolayısıyla $h = \langle a, x \rangle - 1 = -(\nu + \rho h)\beta - 1$ ve $h = -(1 + \nu \beta)/(1 + \rho \beta)$ elde edilir. Sonra şu olur:
$$ \nu_+ - \nu^* = \nu + \frac1\beta - \frac{\rho (1 + \nu \beta)}{1 + \rho \beta} = \frac{1 + \nu \beta}{\beta (1 + \rho \beta)} = \frac{\nu - \nu^*}{1 + \rho \beta} . $$
@sec:ipm-augmented içindeki örnekte $Q = 2I$ ve $a = (1, 1)$'dir, dolayısıyla $\beta = 1$, $\nu^* = -1$ ve çarpan $1/(1 + \rho)$'dur.
:::

::: solution exr:ipm-log-self-concordant
$-\log x$ için $\phi'' = 1/x^2$ ve $\lvert \phi''' \rvert = 2/x^3 = 2 \phi''^{3/2}$'dir. $e^x$ için $\phi''' / \phi''^{3/2} = e^{-x/2}$'dir ve bu, $x < -2 \log 2$ için $2$'yi aşar. $f(x) = x \log x - \log x$ için $f'' = 1/x + 1/x^2$ ve $f''' = -1/x^2 - 2/x^3$'tür. $u = 1/x > 0$ ile koşul $u^2 (1 + 2u) \le 2 \big( u (1 + u) \big)^{3/2}$ biçimini alır. Karesini alıp $u^3$'e bölün: $u (1 + 2u)^2 \le 4 (1 + u)^3$, yani $0 \le 4 + 11u + 8u^2$ ve bu doğrudur.
:::

::: solution exr:ipm-logdet-self-concordant
$M = X^{-1/2} V X^{-1/2}$ ile $X + sV = X^{1/2} (I + s M) X^{1/2}$'dir, dolayısıyla $\det(X + sV) = \det X \prod_i (1 + s \mu_i)$ olur ve $X + sV$ ancak ve ancak bütün $1 + s \mu_i > 0$ ise pozitif tanımlıdır. Bu aralıkta $-\log \det(X + sV)$, bir sabit artı $-\log(1 + s \mu_i)$ fonksiyonlarının toplamıdır. Bunların her biri afin bir değişken değişiminden sonra $-\log$ olduğundan dışbükey ve öz-uyumludur. @prop:ipm-self-concordant-calculus gereğince toplam da öyledir. Bu her doğru için geçerli olduğundan $-\log \det$ dışbükey ve öz-uyumludur.
:::

::: solution exr:ipm-lp-path-gap
Burada $\nabla \varphi(x) = \sum_i a_i / s_i$'dir, dolayısıyla $t c + \nabla \varphi(x^*(t)) = 0$ koşulu, $\lambda_i = 1/(t s_i) > 0$ olmak üzere $c + A^{\mathsf T} \lambda = 0$ demektir. Dual fonksiyon $q(\lambda) = \inf_x \big( \langle c + A^{\mathsf T} \lambda, x \rangle - \langle b, \lambda \rangle \big)$'dir. Bu, $c + A^{\mathsf T} \lambda = 0$ iken $-\langle b, \lambda \rangle$, aksi hâlde $-\infty$'dur. Yani $\lambda$ dual olurludur ve boşluk $\langle c, x \rangle + \langle b, \lambda \rangle = \langle \lambda, b - Ax \rangle = \sum_i \lambda_i s_i = m/t$'dir.
:::

::: solution exr:ipm-lambda-max-dual
$m = 1$, $y = t$, $b = -1$, $C = -A$ ve $A_1 = -I$ alın. O zaman @eq:ipm-sdp-dual “$tI - A \succeq 0$ koşulu altında $-t$ değerini maksimize edin” olur ve @eq:ipm-sdp “$\operatorname{tr} X = 1$, $X \succeq 0$ koşulları altında $-\operatorname{tr}(AX)$ değerini minimize edin” olur. $tI - A \succeq 0$ koşulu $t \ge \lambda_{\max}$ demektir, dolayısıyla ilk değer $-\lambda_{\max}$'tır. $X = \sum_k \mu_k v_k v_k^{\mathsf T}$ yazın; burada $\mu_k \ge 0$ ve $\sum_k \mu_k = 1$'dir. Bu durumda $\operatorname{tr}(AX) = \sum_k \mu_k v_k^{\mathsf T} A v_k \le \lambda_{\max}$ olur. Eşitlik, $\lambda_{\max}$ için bir birim özvektör $v$ ile $X = v v^{\mathsf T}$ olduğunda sağlanır. Böylece formülasyondaki işaret dışında iki değer de $\lambda_{\max}$'a eşittir.
:::

::: solution exr:ipm-penalty-convergence-proof
$x_k$ ve $x_{k+1}$'in minimum noktası olması $a_k + \rho_k b_k \le a_{k+1} + \rho_k b_{k+1}$ ve $a_{k+1} + \rho_{k+1} b_{k+1} \le a_k + \rho_{k+1} b_k$ eşitsizliklerini verir. Toplamları $(\rho_{k+1} - \rho_k)(b_{k+1} - b_k) \le 0$'dır, dolayısıyla $b_{k+1} \le b_k$ olur. Birinci eşitsizlik de $a_{k+1} - a_k \ge \rho_k (b_k - b_{k+1}) \ge 0$ verir. Ayrıca $P_{\rho_{k+1}}(x_{k+1}) \ge P_{\rho_k}(x_{k+1}) \ge P_{\rho_k}(x_k)$ ve $f(x_k) \le P_{\rho_k}(x_k) \le P_{\rho_k}(x^*) = f(x^*)$'dır. Bu, birinci maddedir. İkinci madde için bir alt dizi boyunca $x_k \to \bar x$ olsun. O zaman $\rho_k b_k \le f(x^*) - a_k \le f(x^*) - a_0$ olur, dolayısıyla $b_k \to 0$ ve süreklilikten $h(\bar x) = 0$ bulunur. Ayrıca $f(\bar x) = \lim a_k \le f(x^*)$'dır, yani olurlu nokta $\bar x$ bir global minimum noktasıdır.
:::

::: solution exr:ipm-central-path-gap-proof
@prop:ipm-relaxed-kkt önermesinin ispatındaki gibi, $x = x^*(t)$ noktası ancak ve ancak bir $w$ için $t \nabla f(x) + \nabla \varphi(x) = -A^{\mathsf T} w$ ise $\{ Ax = b \}$ üzerinde dışbükey $t f + \varphi$ fonksiyonunu minimize eder. $t$'ye bölün ve @prop:ipm-barrier-convex içindeki gradyanı kullanın: $\nu = w/t$ olmak üzere $\nabla f + \sum_i \lambda_i^*(t) \nabla g_i + A^{\mathsf T} \nu = 0$ olur. $\lambda^*(t) > 0$ olduğundan $f + \sum_i \lambda_i^*(t) g_i + \langle \nu, Ax - b \rangle$ Lagrange fonksiyonu $x$'e göre dışbükeydir ve gradyanı $x^*(t)$ noktasında sıfırdır. Dolayısıyla $x^*(t)$ onu minimize eder ve $Ax^*(t) = b$ ile her $\lambda_i^* g_i$ terimi $-1/t$ olduğundan $q(\lambda^*(t), \nu) = f(x^*(t)) + \sum_i \lambda_i^*(t) g_i(x^*(t)) = f(x^*(t)) - m/t$ bulunur. Zayıf dualite $q \le p^*$ verir.
:::

::: solution exr:ipm-newton-stays-near-proof
Lemma: $P = \{ j : u_j v_j \ge 0 \}$ olsun ve $M$ diğer indisler olsun. $\langle u, v \rangle \ge 0$ olduğundan $\sum_M \lvert u_j v_j \rvert \le \sum_P u_j v_j$'dir. Böylece şu elde edilir:
$$ \lVert UVe \rVert^2 \le \Big( \sum_P u_j v_j \Big)^2 + \Big( \sum_M \lvert u_j v_j \rvert \Big)^2 \le 2 \Big( \sum_P u_j v_j \Big)^2 \le 2 \Big( \frac14 \sum_P (u_j + v_j)^2 \Big)^2 \le \frac18 \lVert u + v \rVert^4 . $$
Önerme: $A \Delta x = 0$ ve $\Delta s = -A^{\mathsf T} \Delta y$ olduğundan $\langle \Delta x, \Delta s \rangle = -\langle A \Delta x, \Delta y \rangle = 0$ olur. $S \Delta x + X \Delta s = r_c$ üçüncü satırını $(XS)^{-1/2}$ ile çarpın: $u = D^{-1/2} \Delta x$ ve $v = D^{1/2} \Delta s$ ile $u + v = (XS)^{-1/2} r_c$ olur. Burada $\langle u, v \rangle = 0$ ve $u_j v_j = \Delta x_j \Delta s_j$'dir. Dolayısıyla $\lVert \Delta X \Delta S e \rVert \le 2^{-3/2} \lVert (XS)^{-1/2} r_c \rVert^2 \le 2^{-3/2} \lVert r_c \rVert^2 / \min_j x_j s_j$ bulunur. Şimdi $r_c = -(XSe - \mu e) - (1 - \sigma) \mu e$'dir, $\langle e, XSe \rangle = n \mu$ olduğundan iki parça ortogonaldir ve $\lVert r_c \rVert^2 \le (\theta^2 + n (1 - \sigma)^2) \mu^2$ olur. Son olarak $x_j s_j \ge \mu - \lVert XSe - \mu e \rVert \ge (1 - \theta) \mu$'dür.
:::

::: solution exr:ipm-short-step-proof
Nokta $\mathcal{N}_2(0.4)$ içinde olsun. $r_p = 0$ ve $r_d = 0$ olan satırlar, her adım uzunluğu için $Ax = b$ ve $A^{\mathsf T} y + s = c$ koşullarını korur. $\alpha \Delta$ adımı için şu olur:
$$ x_j(\alpha) s_j(\alpha) = (1 - \alpha) x_j s_j + \alpha \sigma \mu + \alpha^2 \Delta x_j \Delta s_j . $$
$\alpha = 1$ iken $j$ üzerinden toplam $n \sigma \mu$'dur, çünkü $\langle \Delta x, \Delta s \rangle = 0$. Dolayısıyla $\mu_+ = \sigma \mu$ ve $X_+ S_+ e - \mu_+ e = \Delta X \Delta S e$ olur. $\theta = 0.4$ ve $n(1 - \sigma)^2 = 0.16$ ile @prop:ipm-newton-stays-near, $\lVert \Delta X \Delta S e \rVert \le 0.32 \mu / (2^{3/2} \cdot 0.6) \le 0.1886 \mu$ verir. $\sigma \ge 0.6$ olduğundan bu değer en çok $0.24 \mu \le \theta \mu_+$'dır. $\alpha \in [0, 1]$ için formül $x_j(\alpha) s_j(\alpha) \ge (1 - \alpha) 0.6 \mu + 0.6 \alpha \mu - 0.1886 \mu > 0$ verir. Böylece $x(\alpha)$ ve $s(\alpha)$'nın hiçbir bileşeni $0$'a ulaşmaz ve süreklilikten $x_+ > 0$ ve $s_+ > 0$ olur. Tümevarımla her yineleme $\mathcal{N}_2(0.4)$ içinde kalır ve $\mu_k = \sigma^k \mu_0$ olur. Son olarak $\log \sigma < -0.4/\sqrt n$ olduğundan $k \ge 2.5 \sqrt n \log(\mu_0/\varepsilon)$ için $\mu_k < \mu_0 e^{-0.4 k/\sqrt n} \le \varepsilon$ olur.
:::

::: solution exr:ipm-frisch
1. $\mu$'ye bölmek maksimum noktasını değiştirmez ve $\frac1\mu \langle c, x \rangle - \varphi(x)$'i maksimize etmek, $t = 1/\mu$ ile $t \langle -c, x \rangle + \varphi(x)$'i minimize etmektir. 2. $x^*(t) \approx 1/t$ noktasında ikinci türev $1/x^2 + 1/(1 - x)^2$ yaklaşık $t^2$'dir. Bir gradyan adımı $1/t^2$ mertebesinde bir uzunluk ister, yoksa minimum noktasını aşar; doğru uzunluk da yol boyunca değişir. Newton yöntemi ikinci türeve böler ve afin değişmezdir (@prop:qnwt-affine-invariance), bu yüzden $1$ adım uzunluğu yolun her noktasının yakınında işe yarar. 3. Akla yatkın bir cevap: 1955'te her adım, elle ya da erken bir bilgisayarla bir doğrusal sistemin çözülmesine mal oluyordu. Ayrıca adım uzunlukları ve $\mu$'nün düşebileceği hız için bir kural yoktu. @sec:ipm-self-concordance ve @sec:ipm-path-following kısımlarının teorisi bu kuralları sınırlarla verir ve Bağlantı kısmındaki seyrek Cholesky ayrışımı her adımı ucuz kılar.
:::

::: solution exr:ipm-fiacco-mccormick
1. $(-\infty, 0)$ üzerinde $u \mapsto -1/u$ fonksiyonunun türevleri $1/u^2 > 0$ ve $-2/u^3 > 0$'dır, dolayısıyla fonksiyon dışbükey ve artandır ve @prop:cvxf-composition gereğince her $-1/g_i$ dışbükeydir. 2. Burada $B(x) = 1/x + 1/(1 - x)$'dir ve $x_r$, $1 - r/x^2 + r/(1 - x)^2 = 0$ denklemini çözer. Bu yüzden $x_r^2 = r / \big( 1 + r/(1 - x_r)^2 \big)$ olur. Küçük $r$ için kök küçüktür, dolayısıyla $x_r^2 = r (1 + O(r))$ ve $x_r \approx \sqrt r$'dir. $x + r \varphi$ fonksiyonunun minimum noktası $x^*(1/r) \approx r$'dir. 3. $-1/g_i$'nin gradyanı $\nabla g_i / g_i^2$'dir, dolayısıyla $f + rB$ fonksiyonunun durağanlığı, $\lambda_i = r / g_i^2 > 0$ olmak üzere $\nabla f + \sum_i \lambda_i \nabla g_i = 0$ olur. @thm:ipm-central-path-gap içindeki gibi $\lambda$ dual olurludur ve boşluk $-\sum_i \lambda_i g_i = r B(x_r)$'dir. Örnekte bu yaklaşık $r/\sqrt r = \sqrt r$'dir ve genel durumda önceden bilinmez. Logaritma ise $m r$ boşluğunu tam olarak verir; bu boşluk $r$'ye göre doğrusaldır ve problemden bağımsızdır.
:::

::: solution exr:ipm-diet-compute
$x = s = e$ noktasından başlayan yöntem $6$ adım atar. $\mu$ değerleri @sec:ipm-primal-dual kısmındakilerdir. $\lVert r_p \rVert$ ve $\lVert r_d \rVert$ artıkları başlangıçta $4.12$ ve $2.83$'tür, bir adım sonra yaklaşık $0.29$ ve $0.51$ olur, sonra $\mu$ ile birlikte düşer. $\sigma$ parametresi ilk adımda $7.8 \cdot 10^{-3}$, sonrasında $10^{-6}$'nın altındadır. Adım uzunlukları ilk adımda $\alpha_p = 0.929$ ve $\alpha_d = 0.821$, ikinci adımda $0.982$ ve $0.987$, ondan sonra $0.99$'dur. $x = s = 10e$ noktasından başlayan yöntem $8$ adım atar. $0.9$ çarpanıyla $e$ noktasından $10$, $10e$ noktasından $12$ adım atar, çünkü sonda $\mu$ adım başına yalnızca yaklaşık onda birine iner. $\mu = 1$ olan merkezî noktadan başlayan kısa adım yöntemi $94$ adım atar (`TestShortStep`).
:::

::: solution exr:ipm-barrier-counts-compute
`TestBarrierCounts` problemi için, merkezleme $\frac12 \lambda^2 \le 10^{-5}$ olduğunda durdurulduğunda merkezleme ve Newton adımı sayıları şöyledir:

| $\kappa$ | merkezleme | Newton adımı |
| --- | --- | --- |
| $2$ | $28$ | $70$ |
| $10$ | $10$ | $61$ |
| $50$ | $6$ | $40$ |
| $100$ | $6$ | $48$ |

$\kappa = 10$ için merkezlemeler sırasıyla $4$, $10$, $8$, $7$, $7$ ve sonra $5$ adım alır, $\kappa = 100$ için $4$, $11$, $12$, $7$, $7$ ve $7$ adım alır. Toplam, geniş bir $\kappa$ aralığında yataydır ve burada en iyisi $\kappa = 50$'dir. Büyük bir $\kappa$ merkezlemelerden tasarruf sağlar ve her merkezleme birkaç adım daha fazla ister. @thm:ipm-self-concordant-newton sınırı, bir merkezlemenin ilk boşluğunun her birimi için $375$ adıma izin verir; bu, tablodaki her sayıdan çok daha fazladır.
:::

::: solution exr:ipm-lean-neg-log
Kesin içbükey bir fonksiyonun negatifi kesin dışbükeydir, bu yüzden `strictConcaveOn_log_Ioi.neg` bunu ispatlar.
```lean
import Mathlib
theorem ipm_neg_log_strictConvex :
    StrictConvexOn ℝ (Set.Ioi 0) (fun x : ℝ => -Real.log x) := by
  exact strictConcaveOn_log_Ioi.neg
```
:::
