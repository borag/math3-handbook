---
title: Alıştırmalar
source: content/C4-optimization/09-interior-point/exercises.md
source_hash: "07cdcb73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ipm-penalty-numbers {level=1}
$x = 1$ koşulu altında $x^2$ ifadesini, @eq:ipm-penalty ile verilen karesel ceza yöntemiyle minimize edin. $P_\rho$'nun minimum noktası $x_\rho$'yu ve bunun $\rho = 1$ ile $\rho = 100$ için değerlerini bulun. $\rho \, h(x_\rho) \to \nu^*$ olduğunu gösterin. $\lvert x_\rho - 1 \rvert < 10^{-6}$ için $\rho$ ne kadar büyük olmalıdır?
:::

::: exercise exr:ipm-central-path-interval {level=1}
“$[0, 1]$ üzerinde $x$'i minimize edin” problemi için @sec:ipm-barrier kısmındaki $x^*(t)$ formülünü kontrol edin. $t = 2$ için $x^*(2)$'yi ve @thm:ipm-central-path-gap teoremindeki $\lambda^*(2)$ çarpanlarını hesaplayın ve $q(\lambda^*(2)) = x^*(2) - 1$ olduğunu kontrol edin.
:::

::: exercise exr:ipm-triangle-barrier {level=1}
$T$, $x \ge 0$, $y \ge 0$, $x + y \le 1$ koşullarıyla verilen üçgen olsun. $T$'nin analitik merkezini ve engelinin orada aldığı Hesse matrisini bulun. @sec:ipm-self-concordance kısmındaki elipsin eksenlerini merkezde bulun.
:::

::: exercise exr:ipm-penalty-multiplier-limit {level=2}
$x_1^2 + x_2^2 = 2$ koşulu altında $x_1 + x_2$ ifadesini minimize edin. Çözümü ve $\nu^*$'yi bulun. $P_\rho$'nun her durağan noktasının $(u, u)$ biçiminde olduğunu ve $4 \rho u (u^2 - 1) = -1$ sağlandığını gösterin. $-1$'e yakın $u$ kökü için $\rho \, h = -1/(2u)$ olduğunu ve $\rho \to \infty$ iken bunun $\nu^*$'ye yakınsadığını gösterin.
:::

::: exercise exr:ipm-multipliers-error {level=2}
$Q$ pozitif tanımlı olmak üzere $f(x) = \frac12 x^{\mathsf T} Q x$ ve $a \ne 0$ olmak üzere $h(x) = \langle a, x \rangle - 1$ olsun. $\beta = a^{\mathsf T} Q^{-1} a$ alın. $\nu^* = -1/\beta$ olduğunu ve çarpanlar yönteminin $\nu_{k+1} - \nu^* = (\nu_k - \nu^*)/(1 + \rho \beta)$ verdiğini gösterin. Sonucu @sec:ipm-augmented kısmındaki örnekle karşılaştırın.
:::

::: exercise exr:ipm-log-self-concordant {level=2}
$-\log x$ fonksiyonunun @eq:ipm-self-concordant koşulunu eşitlikle sağladığını gösterin. $e^x$ fonksiyonunun $\mathbb{R}$ üzerinde öz-uyumlu olmadığını ve $x \log x - \log x$ fonksiyonunun $(0, \infty)$ üzerinde öz-uyumlu olduğunu gösterin.
:::

::: exercise exr:ipm-logdet-self-concordant {level=2}
$X$ pozitif tanımlı, $V$ simetrik olsun ve $\mu_1, \dots, \mu_n$, $X^{-1/2} V X^{-1/2}$ matrisinin özdeğerleri olsun. $-\log \det (X + sV) = -\log \det X - \sum_i \log (1 + s \mu_i)$ olduğunu gösterin. $-\log \det$ fonksiyonunun pozitif tanımlı matrisler üzerinde dışbükey ve öz-uyumlu olduğu sonucunu çıkarın.
:::

::: exercise exr:ipm-lp-path-gap {level=2}
$s_i = b_i - a_i^{\mathsf T} x$ aylak değişkenleriyle “$Ax \le b$ koşulu altında $\langle c, x \rangle$ ifadesini minimize edin” problemi için, $x^*(t)$ noktasında $\lambda_i = 1/(t s_i)$ vektörünün $c + A^{\mathsf T} \lambda = 0$ ve $\lambda > 0$ koşullarını sağladığını gösterin. Bu vektörün “$A^{\mathsf T} \lambda + c = 0$, $\lambda \ge 0$ koşulları altında $-\langle b, \lambda \rangle$ ifadesini maksimize edin” dual problemi için olurlu olduğunu ve boşluğun $\sum_i \lambda_i s_i = m/t$ olduğunu gösterin.
:::

::: exercise exr:ipm-lambda-max-dual {level=2}
$A \in \mathbb{S}^n$ olsun. “$tI - A \succeq 0$ koşulu altında $t$'yi minimize edin” problemini @eq:ipm-sdp-dual biçiminde yazın ve duali olan @eq:ipm-sdp probleminin “$\operatorname{tr} X = 1$, $X \succeq 0$ koşulları altında $\operatorname{tr}(AX)$ ifadesini maksimize edin” olduğunu gösterin. İki değerin de $A$'nın en büyük özdeğeri olduğunu, $v$ bir birim özvektör olmak üzere $X = v v^{\mathsf T}$ alarak gösterin.
:::

::: exercise exr:ipm-penalty-convergence-proof {level=3}
@thm:ipm-penalty-convergence teoremini ispatlayın. $a_k = f(x_k)$ ve $b_k = \frac12 \lVert h(x_k) \rVert^2$ yazın, $x_k$ ile $x_{k+1}$'i hem $P_{\rho_k}$ hem de $P_{\rho_{k+1}}$ içinde karşılaştırın ve iki eşitsizliği toplayın.
:::

::: exercise exr:ipm-central-path-gap-proof {level=3}
@thm:ipm-central-path-gap teoremini, @eq:ipm-problem problemine $Ax = b$ kısıtı eklenmiş hâli için ispatlayın; burada $x^*(t)$, $\{ Ax = b \}$ üzerinde $t f + \varphi$ fonksiyonunu minimize eder. $(\lambda^*(t), \nu)$ çiftinin dual değerinin $f(x^*(t)) - m/t$ olmasını sağlayan bir $\nu$ bulunduğunu gösterin.
:::

::: exercise exr:ipm-newton-stays-near-proof {level=3}
@prop:ipm-newton-stays-near önermesini ispatlayın. Önce $\langle u, v \rangle \ge 0$ olan vektörler için $\lVert UVe \rVert \le 2^{-3/2} \lVert u + v \rVert^2$ olduğunu ispatlayın: indisleri $u_j v_j$'nin işaretine göre ayırın ve $u_j v_j \le \frac14 (u_j + v_j)^2$ eşitsizliğini kullanın.
:::

::: exercise exr:ipm-short-step-proof {level=3}
@thm:ipm-short-step teoremini ispatlayın. $x_+ > 0$ ve $s_+ > 0$ olduğunu göstermek için, $\alpha \in [0, 1]$ olmak üzere $\alpha \Delta$ adımı için $x_j(\alpha) s_j(\alpha)$ çarpımlarını $\alpha$'ya göre kuadratik bir ifade olarak yazın ve bunların pozitif kaldığını gösterin.
:::

::: exercise exr:ipm-frisch {level=4 source=frisch1955}
1955'te R. Frisch, doğrusal programların logaritmik potansiyelle, yani amaç fonksiyonu ile $\sum_i \log (b_i - a_i^{\mathsf T} x)$ ifadesinin bir katının toplamıyla çözülmesini önerdi [@frisch1955].

1. “$Ax \le b$ koşulu altında $\langle c, x \rangle$ ifadesini maksimize edin” problemi için, $\langle c, x \rangle + \mu \sum_i \log (b_i - a_i^{\mathsf T} x)$ fonksiyonunun maksimum noktasının, “$-\langle c, x \rangle$ ifadesini minimize edin” probleminin merkezî yolu üzerindeki $x^*(1/\mu)$ noktası olduğunu gösterin.
2. Frisch, potansiyelin gradyanı boyunca ilerledi. “$[0, 1]$ üzerinde $x$'i minimize edin” problemi için, büyük $t$ değerlerinde $t x + \varphi(x)$ fonksiyonunun $x^*(t)$ noktasındaki ikinci türevinin yaklaşık $t^2$ olduğunu gösterin. Orada bir gradyan adımı hangi adım uzunluğunu gerektirir ve Newton yöntemi neden böyle bir seçime ihtiyaç duymaz?
3. Yöntem 1955'te neden simpleks yönteminin yerini almadı ve bu bölümün hangi kısmı engeli kaldırdı?
:::

::: exercise exr:ipm-fiacco-mccormick {level=4 source=fiacco1968}
A. Fiacco ve G. McCormick, 1968 tarihli kitaplarında [@fiacco1968], logaritmanın yanı sıra $B(x) = -\sum_i 1/g_i(x)$ ters engeliyle kısıtsız problem dizilerini incelediler.

1. Her $g_i$ dışbükey olduğunda $B$'nin $\{ g_i < 0 \}$ üzerinde dışbükey olduğunu gösterin.
2. “$[0, 1]$ üzerinde $x$'i minimize edin” problemi için $x_r$, $x + r B(x)$'i minimize etsin. $r \to 0$ iken $x_r \approx \sqrt r$ olduğunu, $x + r \varphi(x)$'in minimum noktasının ise yaklaşık $r$ olduğunu gösterin.
3. $r / g_i(x_r)^2$ ifadesinin çarpanları kestirdiğini gösterin ve logaritmanın boşluk için neden daha iyi bir sınır verdiğini açıklayın.
:::

::: exercise exr:ipm-diet-compute {level=2 compute=true}
@alg:ipm-primal-dual algoritmasını, Bölüm 5'teki diyet problemine standart biçimde, $x = s = e$, $y = 0$ noktasından başlayarak uygulayın. Her adımda $\mu$, $\lVert r_p \rVert$, $\lVert r_d \rVert$, $\sigma$, $\alpha_p$ ve $\alpha_d$ değerlerini yazdırın. Aynı işlemi $x = s = 10 e$ noktasından başlayarak ve 7. adımda $0.99$ yerine $0.9$ çarpanıyla tekrarlayın. Sayılar nasıl değişir? Sonra kısa adım yöntemini $\mu = 1$ olan merkezî noktadan başlatın ve karşılaştırın.
:::

::: exercise exr:ipm-barrier-counts-compute {level=2 compute=true}
$n = 50$ değişkenli ve $m = 100$ eşitsizlikli rastgele bir doğrusal program alın: “$Ax \le b$ koşulu altında $\langle c, x \rangle$ ifadesini minimize edin”. Kesin olurlu bir nokta bilinsin. @alg:ipm-barrier engel yöntemini $t_0 = 1$ değerinden $10^{-6}$ boşluğuna kadar $\kappa = 2$, $10$, $50$ ve $100$ ile çalıştırın. Merkezlemeleri ve Newton adımlarını sayın ve $m/t$ boşluğunu toplam Newton adımı sayısına karşı çizin. Hangi $\kappa$ en iyisidir ve bu, @thm:ipm-self-concordant-newton teoreminin sınırıyla nasıl karşılaştırılır?
:::

::: exercise exr:ipm-lean-neg-log {level=2 lean=true}
$(0, \infty)$ aralığının engeli kesin dışbükeydir. Bunu Lean'de, logaritmanın kesin içbükeyliğinden, yani `strictConcaveOn_log_Ioi` teoreminden ispatlayın.
```lean
import Mathlib
theorem ipm_neg_log_strictConvex :
    StrictConvexOn ℝ (Set.Ioi 0) (fun x : ℝ => -Real.log x) := by
  sorry
```
:::

::: lean exr:ipm-lean-neg-log
:::
