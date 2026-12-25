---
title: Kuvvetli dışbükey durum
source: content/C4-optimization/07-acceleration/04-nest-strong.md
source_hash: "18be8ab7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mu$-kuvvetli dışbükey bir $f$ için gradyan inişinin çarpanı $1 - 1/\kappa$'dır (@thm:gdes-strong-rate), $t_k$ kullanan yöntemin ise yalnızca $1/k^2$ sınırı vardır. $\kappa$'dan seçilen sabit bir momentum $1 - 1/\sqrt{\kappa}$ çarpanını verir. Bu kısımda $f$, $\mu$-kuvvetli dışbükey ve L-pürüzsüzdür, $\kappa = L/\mu$ olur ve $x^*$ minimum noktasıdır.

## Sabit momentum

::: algorithm alg:nest-agd-strong (Sabit momentumlu Nesterov yöntemi) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: $f$ ve gradyanı, $L$ ve $\mu$ sabitleri, bir $x_0$ başlangıç noktası ve bir $n$ adım sayısı.
1. $\kappa = L/\mu$ olmak üzere $\beta = (\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$ ve $x = y = x_0$ olsun; $f(x)$ değerini kaydedin
2. $k = 0, 1, \dots, n - 1$ için:
3. | $x^+ = y - \nabla f(y)/L$ olsun
4. | $y = x^+ + \beta (x^+ - x)$ ve $x = x^+$ olsun; $f(x)$ değerini kaydedin
5. $x$ ve kaydı döndürün
:::

Formüllerle, $x_{-1} = x_0$ başlangıcından şöyle yazılır:
$$ x_{k+1} = y_k - \frac1L \nabla f(y_k) , \qquad y_{k+1} = x_{k+1} + \frac{\sqrt{\kappa} - 1}{\sqrt{\kappa} + 1} \big( x_{k+1} - x_k \big) . $$ {#eq:nest-agd-strong}
$\kappa = 100$ için momentum $\beta = 9/11 \approx 0.818$ olur; @thm:nest-heavy-ball-quadratic içindeki ağır top bunun karesini kullanır. `examples/C4/accel/` içindeki `AGDStrong` fonksiyonu algoritmayı izler; döngü gövdesi şudur:

```go file=examples/C4/accel/accel.go region=agd-strong
for i := range x {
    next := y[i] - g[i]/L
    y[i] = next + beta*(next-x[i]) // constant momentum
    x[i] = next
}
```

## Doğrusal hız

::: theorem thm:nest-strong-rate (Kuvvetli dışbükey fonksiyonlar için Nesterov yönteminin hızı) {lean="none: Mathlib has no convergence rates for accelerated methods"}
$f$, minimum noktası $x^*$ olan $\mu$-kuvvetli dışbükey ve L-pürüzsüz bir fonksiyon olsun ve @eq:nest-agd-strong yöntemini $x_{-1} = x_0$ ile çalıştıralım. O zaman her $k \ge 0$ için şu eşitsizlik geçerlidir:
$$ f(x_k) - f^* \le \Big( 1 - \frac{1}{\sqrt{\kappa}} \Big)^k \Big( f(x_0) - f^* + \frac{\mu}{2} \lVert x_0 - x^* \rVert^2 \Big) . $$ {#eq:nest-strong-rate}
:::

Nesterov bu hızı kestirim dizileriyle ispatlar [@nesterov2018, Teorem 2.2.3]. Biz, @sec:nest-method kısmındaki gibi, [[lyapunov-function-algorithm|yöntemin Lyapunov fonksiyonu]] ile bir ispat veriyoruz. $q = 1/\sqrt{\kappa} = \sqrt{\mu/L}$ yazalım; böylece $\beta = (1 - q)/(1 + q)$ ve $q^2 = \mu/L$ olur. Şunları tanımlayalım:
$$ z_k = x_k + (\sqrt{\kappa} - 1)(x_k - x_{k-1}) , \qquad \Phi_k = f(x_k) - f^* + \frac{\mu}{2} \lVert z_k - x^* \rVert^2 . $$ {#eq:nest-strong-energy}
O zaman $z_0 = x_0$ olur ve $\Phi_0$, @eq:nest-strong-rate içindeki büyük parantezde duran sayıdır. @eq:nest-agd-strong eşitliğinden yerine koyarak iki özdeşlik elde edilir:
$$ (1 + q) y_k = x_k + q z_k , \qquad z_{k+1} = (1 - q) z_k + q y_k - \frac{q}{\mu} \nabla f(y_k) . $$ {#eq:nest-strong-identities}
Birincisi $x_k - y_k = q (y_k - z_k)$ verir. @exr:nest-strong-rate-proof alıştırması ispatın cebirini ayrıntılı yazar.

::: proof
$k$'yi sabitleyelim ve $y = y_k$, $z = z_k$ ve $g = \nabla f(y)$ yazalım.

Adım 1. @eq:cvxf-sufficient-decrease yeterli azalma eşitsizliği $f(x_{k+1}) \le f(y) - \frac{1}{2L} \lVert g \rVert^2$ verir.

Adım 2. $\frac{\mu}{2} \lVert z_{k+1} - x^* \rVert^2$ ifadesini ikinci özdeşlikle ve $a = z - x^*$, $b = y - x^*$ için $\lVert (1 - q) a + q b \rVert^2 = (1 - q) \lVert a \rVert^2 + q \lVert b \rVert^2 - q (1 - q) \lVert a - b \rVert^2$ ile açın. $\frac{q^2}{2\mu} \lVert g \rVert^2 = \frac{1}{2L} \lVert g \rVert^2$ terimi Adım 1'deki terimi götürür ve çapraz terim $-q \langle g, (y - x^*) + (1 - q)(z - y) \rangle$ olur.

Adım 3. $y$ noktasından $x^*$'a doğru uygulanan @eq:cvxf-strong-lower kuvvetli dışbükeylik eşitsizliği $-q \langle g, y - x^* \rangle$ ifadesini $q (f^* - f(y)) - \frac{q\mu}{2} \lVert y - x^* \rVert^2$ ile sınırlar. Birinci özdeşlikle ve $x_k$'ye doğru dışbükeylikle $-q(1 - q) \langle g, z - y \rangle = (1 - q) \langle g, x_k - y \rangle \le (1 - q)(f(x_k) - f(y))$ olur.

Üç adımı toplayın. $f(y)$ değerleri ve $\lVert y - x^* \rVert^2$ içeren terimler sadeleşir ve şu elde edilir:
$$ \Phi_{k+1} \le (1 - q) \Phi_k - \frac{\mu}{2} q (1 - q) \lVert z - y \rVert^2 \le (1 - q) \Phi_k . $$
Böylece $f(x_k) - f^* \le \Phi_k \le (1 - q)^k \Phi_0$ bulunur.
:::

## Adımları saymak

$1 - q \le e^{-q}$ olduğundan, @eq:nest-strong-rate sınırı $k \ge \sqrt{\kappa} \log(\Phi_0/\varepsilon)$ olduğunda $\varepsilon$'un altına iner. Gradyan inişi yaklaşık $\kappa \log(1/\varepsilon)$ adıma ihtiyaç duyar (@cor:gdes-iteration-count). @thm:nest-lower-strong gereğince hiçbir birinci mertebeden yöntem $\sqrt{\kappa} \log(1/\varepsilon)$'un bir sabit katından az adım gerektirmez; dolayısıyla @alg:nest-agd-strong, bir sabit çarpan farkıyla optimaldir.

$\frac12 (x^2 + 100 y^2)$ vadisinde $(1, 1)$ noktasından başlayan yöntem $84$ adımda $f < 10^{-6}$ koşuluna ulaşır; $\Phi_0 = 51.5$ ile sınır $k = 169$'dan itibaren $10^{-6}$'nın altındadır. $1/L$ adımlı gradyan inişi $653$ adıma ihtiyaç duyar (`TestCounts`).

$\kappa = 10$, $100$, $1000$ ve $10^4$ için gradyan inişi $63$, $653$, $6558$ ve $65609$ adım, Nesterov yöntemi ise $23$, $84$, $275$ ve $880$ adım gerektirir (`TestCountsKappa`, @fig:nest-counts). Koşul sayısının yüz katına çıkması, gradyan inişinin adımlarını yaklaşık yüz katına, Nesterov yönteminin adımlarını ise yaklaşık on katına çıkarır.

::: figure fig:nest-counts {fig=c4-nest-counts width=0.85}
$(1, 1)$ noktasından başlayarak $\frac12 (x^2 + \kappa y^2)$ üzerinde $f(x_k) < 10^{-6}$ değerine ulaşmak için gereken adım sayısı, logaritmik eksenlerde $\kappa$'ya karşı. $1/L$ adımlı gradyan inişi eğimi $1$ olan bir doğru üzerinde, sabit momentumlu Nesterov yöntemi @alg:nest-agd-strong ise eğimi $\frac12$ olan bir doğruya yakın durur.
:::

## Kestirim dizileri

Nesterov bu yöntemi başka bir yoldan buldu [@nesterov2018, Kısım 2.2]. $\lambda_k \to 0$ sayılarıyla birlikte şu koşulu sağlayan $\phi_k$ fonksiyonlarından oluşan bir diziye $f$'nin bir **kestirim dizisi** (estimate sequence) denir:
$$ \phi_k(x) \le (1 - \lambda_k) f(x) + \lambda_k \phi_0(x) \qquad \text{şu değerlerin her biri için: } x \text{ ve } k . $$ {#eq:nest-estimate}
Bir yöntem $f(x_k) \le \min \phi_k$ koşulunu koruyorsa şu elde edilir:
$$ f(x_k) \le \phi_k(x^*) \le (1 - \lambda_k) f^* + \lambda_k \phi_0(x^*) , $$
dolayısıyla $f(x_k) - f^* \le \lambda_k \big( \phi_0(x^*) - f^* \big)$ olur. Nesterov $\phi_k$ fonksiyonlarını kuadratik fonksiyonlar olarak kurar; her biri $\phi_{k-1}$ ile yeni bir noktadaki @eq:cvxf-strong-lower alt sınırının bir karışımıdır. Noktaları da $f(x_k) \le \min \phi_k$ doğru kalacak biçimde seçer. $\phi_0(x) = f(x_0) + \frac{\mu}{2} \lVert x - x_0 \rVert^2$ ve $\lambda_k = (1 - 1/\sqrt{\kappa})^k$ ile bu, @eq:nest-strong-rate sonucunu verir.

::: check chk:nest-strong
$\kappa = 400$ olsun. @alg:nest-agd-strong algoritmasının $\beta$ momentumunu ve @thm:nest-strong-rate teoremindeki $1 - 1/\sqrt{\kappa}$ çarpanını verin. Sınır, $\Phi_0$'ı $10^{-6}$ katına indirmek için kaç adım gerektirir? Gradyan inişinin $1 - 1/\kappa$ çarpanıyla karşılaştırın.
:::
