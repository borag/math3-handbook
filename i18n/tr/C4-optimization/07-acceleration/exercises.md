---
title: Alıştırmalar
source: content/C4-optimization/07-acceleration/exercises.md
source_hash: "38c6dd55"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:nest-t-values {level=1}
@eq:nest-agd içindeki $t_1, \dots, t_5$ değerlerini $t_0 = 1$ ile başlayarak dört basamağa kadar hesaplayın. Ayrıca $k = 0, \dots, 4$ için $(t_k - 1)/t_{k+1}$ momentumlarını hesaplayın. Bunları $(k + 2)/2$ ve $k/(k + 3)$ ile karşılaştırın. Yöntemin hangi adımları gradyan inişi adımlarıdır?
:::

::: exercise exr:nest-t-lower {level=1}
$\sqrt{1 + 4t^2} \ge 2t$ eşitsizliğinden yola çıkarak her $k$ için $t_k \ge (k + 2)/2$ olduğunu gösterin. @thm:nest-convex-rate ile $f(x_k) - f^* \le 10^{-6} L \lVert x_0 - x^* \rVert^2$ koşulunu sağlayan bir $k$ bulun. Aynı doğruluk için @thm:gdes-convex-rate sınırı kaç adım ister?
:::

::: exercise exr:nest-heavy-ball-step {level=1}
$\mathbb{R}$ üzerinde $f(x) = x^2$ olsun. $\alpha = \frac14$, $\beta = \frac12$ ve $x_0 = x_{-1} = 1$ ile @eq:nest-heavy-ball ağır top yönteminin beş adımını, ayrıca $\frac14$ adım uzunluğuyla gradyan inişinin üç adımını çalıştırın. Bu $f$ için @eq:nest-char denkleminin köklerini bulun. Momentum burada yardımcı oluyor mu? $\kappa$ ile açıklayın.
:::

::: exercise exr:nest-heavy-ball-roots {level=2}
$\lambda > 0$ için $f(x) = \frac{\lambda}{2} x^2$ olsun ve $0 \le \beta < 1$, $\alpha > 0$ alalım. Ağır top yönteminin her başlangıçtan $0$'a ancak ve ancak $0 < \alpha \lambda < 2(1 + \beta)$ ise yakınsadığını gösterin. $\alpha \lambda$ hangi değerler için @eq:nest-char denkleminin kökleri karmaşıktır ve bu durumda modülleri nedir?
:::

::: exercise exr:nest-heavy-ball-optimal {level=2}
@eq:nest-heavy-ball-parameters parametrelerini şu iki koşuldan bulun: @eq:nest-char polinomunun $\lambda = \mu$ için $\sqrt\beta$ çift katlı kökü, $\lambda = L$ için $-\sqrt\beta$ çift katlı kökü vardır. Bunların @eq:nest-chebyshev-step parametrelerinin limitleri olduğunu gösterin.
:::

::: exercise exr:nest-one-variable {level=2}
@alg:nest-agd-strong algoritmasını $f(x) = \frac12 x^2$ üzerinde $x_0 = 1$ ile, $\mu = 1$ ve bir $L \ge 1$ için çalıştırın. $\kappa = L$ ve $s = \sqrt\kappa$ olsun.

1. $\theta = 1 - 1/\kappa$ ve $\beta = (s - 1)/(s + 1)$ için $x_{k+1} = \theta(1 + \beta) x_k - \theta \beta x_{k-1}$ olduğunu gösterin.
2. Karakteristik polinomun $1 - 1/s$ çift katlı köküne sahip olduğunu ve $x_k = (1 + k/s)(1 - 1/s)^k$ olduğunu gösterin.
3. $\kappa = 100$ için $f(x_k) < 10^{-6}$ olan en küçük $k$'yi bulun. Bu sayı neden $(1, 1)$ noktasından başlayan @eq:gdes-valley üzerindeki $84$ sayısıdır?
:::

::: exercise exr:nest-t-identity {level=2}
@eq:nest-t-identity eşitliğini $t_{k+1}$ tanımından ispatlayın. Sonra $t_{k+1} - t_k \to \frac12$ ve $t_k / k \to \frac12$ olduğunu, ayrıca $m_k = (t_k - 1)/t_{k+1}$ momentumunun $k(1 - m_k) \to 3$ koşulunu sağladığını gösterin. Bunu $k/(k + 3)$ momentumu ile karşılaştırın.
:::

::: exercise exr:nest-worst-smooth {level=2}
@prop:nest-worst-function önermesinin 2. maddesini ispatlayın: @eq:nest-worst içindeki en kötü $f_n$ fonksiyonu dışbükey ve L-pürüzsüzdür.
:::

::: exercise exr:nest-chebyshev-steps {level=2}
$\lambda_1 < \dots < \lambda_k$, @eq:nest-chebyshev içindeki $c_k$ polinomunun kökleri olsun. $1/\lambda_1, \dots, 1/\lambda_k$ adım uzunluklarıyla, herhangi bir sırada yapılan $k$ gradyan adımının $c_k$ polinomunu verdiğini gösterin. $\mu = 1$, $L = 100$ ve $k = 8$ için en büyük adım uzunluğunu ve bu adımın $\lambda = L$ hata bileşenini hangi çarpanla çarptığını bulun. Adımların sırası kayan noktalı aritmetikte neden önemlidir?
:::

::: exercise exr:nest-heavy-ball-proof {level=3}
@thm:nest-heavy-ball-quadratic teoremini ispatlayın: $T$'nin her özdeğerinin modülünün $\sqrt\beta$ olduğunu gösterin ve Gelfand formülünden $C_\varepsilon$ ile sınırı çıkarın. Sonra $L$, $A$'nın bir özdeğeri olduğunda $\varepsilon$'un atılamayacağını gösterin: $\lambda = L$ hata bileşenini kapalı formda bulun.
:::

::: exercise exr:nest-lower-convex-proof {level=3}
@thm:nest-lower-convex teoremini, @eq:nest-worst içindeki $f_{2k+1}$ fonksiyonunu $x_0$'a kaydırarak ispatlayın. İspatın üç adımının cebirini doldurun: $x_k - x_0$'ın sıfırları, $f(x_k)$ değeri ve $\lVert x_0 - x^* \rVert^2$ ile karşılaştırma.
:::

::: exercise exr:nest-convex-rate-proof {level=3}
@prop:nest-lyapunov ispatının 1. ve 3. adımlarını, $E_1$ sınırı dâhil, eksiksiz yazın. Sonra $(t_k)$, $t_0 = 1$, $t_k \ge 1$ ve $t_{k+1}^2 - t_{k+1} \le t_k^2$ koşullarını sağlayan herhangi bir dizi olsun ve @eq:nest-agd içinde yöntemin dizisi yerine kullanılsın. $f(x_k) - f^* \le L \lVert x_0 - x^* \rVert^2 / (2 t_{k-1}^2)$ olduğunu ispatlayın. $t_k = (k + 2)/2$ dizisinin, $k/(k + 3)$ momentumuyla böyle bir dizi olduğunu ve @thm:nest-convex-rate ile aynı sınırı verdiğini gösterin.
:::

::: exercise exr:nest-strong-rate-proof {level=3}
@thm:nest-strong-rate ispatını tamamlayın.

1. @eq:nest-strong-identities eşitliklerini @eq:nest-agd-strong ve @eq:nest-strong-energy eşitliklerinden çıkarın.
2. İspatın 2. adımında kullanılan $\lVert (1 - q) a + q b \rVert^2$ özdeşliğini ispatlayın.
3. İspatın 2. ve 3. adımlarını yazın ve toplamda $f(y_k)$ değerlerinin ve $\lVert y_k - x^* \rVert^2$ içindeki terimlerin birbirini götürdüğünü kontrol edin.
4. $\Phi_0 \le 2 \bigl( f(x_0) - f^* \bigr)$ olduğunu, dolayısıyla $\sqrt\kappa \log \bigl( 2(f(x_0) - f^*)/\varepsilon \bigr)$ adımın yeterli olduğunu gösterin. Bu sayıyı, $\kappa = 100$ ve $\varepsilon = 10^{-6}$ için @eq:gdes-valley üzerindeki $84$ sayısı ile karşılaştırın.
:::

::: exercise exr:nest-nesterov-1983 {level=4 source=nesterov1983}
Y. Nesterov'un 1983 tarihli yöntemi $L$ değerine ihtiyaç duymaz. $k$. adımda $y_k$ noktasından $h_{k-1}, h_{k-1}/2, h_{k-1}/4, \dots$ adım uzunluklarını dener ve $g = \nabla f(y_k)$ için $f(y_k - h g) \le f(y_k) - \frac{h}{2} \lVert g \rVert^2$ koşulunu sağlayan ilk $h$'yi kabul eder.

1. Kabul edilen adım uzunluklarının artmadığını ve $h_k \ge \min(h_{-1}, 1/(2L))$ olduğunu gösterin.
2. @prop:nest-lyapunov ispatını $1/L$ yerine $h_k$ ve $E_k = 2 h_{k-1} t_{k-1}^2 v_k + \lVert u_k \rVert^2$ ile tekrarlayın. Adım uzunluklarının artmaması nerede gereklidir?
3. $h_{-1} \ge 1/(2L)$ iken $f(x_k) - f^* \le 4L \lVert x_0 - x^* \rVert^2/(k + 1)^2$ olduğunu çıkarın. Aramanın ek olarak harcadığı fonksiyon değerlendirmelerini sınırlayın.
:::

::: exercise exr:nest-polyak-1964 {level=4 source=polyak1964}
B. Polyak 1964'te ağır top yönteminin yerel bir hızını ispatladı. $f$, bir $x^*$ minimum noktasının yakınında iki kez sürekli türevlenebilir olsun; $\nabla^2 f(x^*)$ matrisinin özdeğerleri $[\mu, L]$ aralığında ve $\mu > 0$ olsun.

1. Ağır top yöntemini $(x_k, x_{k-1})$ çiftinin bir dönüşümü olarak yazın ve $(x^*, x^*)$ noktasındaki türevini bulun.
2. @eq:nest-heavy-ball-parameters ile, $x^*$'a yeterince yakın her başlangıçtan yinelemelerin $x^*$'a yakınsadığını, $\lVert x_k - x^* \rVert \le C (r + \varepsilon)^k$ ve $r = (\sqrt\kappa - 1)/(\sqrt\kappa + 1)$ olduğunu gösterin.
3. @eq:nest-heavy-ball-ode içindeki gibi $\alpha = h^2$ ve $\beta = 1 - ah$ alarak en iyi parametrelerin $a$ sürtünmesini bulun. Bunu, $\ddot x + a \dot x + \mu x = 0$ hareketini en hızlı sönümleyen sürtünme ile karşılaştırın.
:::

::: exercise exr:nest-counts-kappa {level=2 compute=true}
$(1, 1)$ noktasından başlayan @eq:gdes-valley üzerinde, $\kappa = 10$, $100$, $1000$ ve $10^4$ için $f$ değerini $10^{-6}$'nın altına indirmek için gereken adım sayısını, $1/L$ adım uzunluklu gradyan inişi ve @alg:nest-agd-strong ile sayın. Sayıları $\kappa$'ya ve $\sqrt\kappa$'ya bölün. Bu oranların limitlerini @exr:nest-one-variable ile açıklayın.
:::

::: exercise exr:nest-logistic-restart {level=2 compute=true}
$\mathbb{R}^{20}$ içinde $m = 1000$ örnek $a_i$ ve bir $w_0$ vektörü alın; hepsinin elemanları standart normal olsun. Etiketler, standart normal gürültü $\xi_i$ ile $b_i = \operatorname{sign}(a_i^{\mathsf T} w_0 + 0.5 \, \xi_i)$ olsun. Şu fonksiyonu minimize edin:
$$ f(w) = \frac1m \sum_{i=1}^m \log \bigl( 1 + e^{-b_i a_i^{\mathsf T} w} \bigr) + \frac{10^{-3}}{2} \lVert w \rVert^2 , $$
başlangıç noktası $w = 0$ olsun ve satırları $a_i^{\mathsf T}$ olan $A$ matrisiyle $L = \lVert A \rVert^2/(4m) + 10^{-3}$ alın. Gradyan inişini, @eq:nest-agd yöntemini ve @alg:nest-restart algoritmasını karşılaştırın. $f - f^* < 10^{-4}$, $10^{-8}$ ve $10^{-12}$ için gereken adım sayılarını sayın ve sade yöntemin dalgalanmalarını açıklayın.
:::

::: exercise exr:nest-lean-t-sequence {level=2 lean=true}
@eq:nest-agd içindeki $t \mapsto (1 + \sqrt{1 + 4t^2})/2$ adımı @eq:nest-t-identity eşitliğini sağlar. Bunu Lean'de `Real.sq_sqrt` ve `nlinarith` ile ispatlayın.

```lean
import Mathlib

theorem nest_t_sequence (t : ℝ) :
    ((1 + Real.sqrt (1 + 4 * t ^ 2)) / 2) ^ 2
      - (1 + Real.sqrt (1 + 4 * t ^ 2)) / 2 = t ^ 2 := by
  sorry
```
:::

::: lean exr:nest-lean-t-sequence
:::
