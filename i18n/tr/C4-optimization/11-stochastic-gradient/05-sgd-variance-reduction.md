---
title: "Varyans azaltma"
source: content/C4-optimization/11-stochastic-gradient/05-sgd-variance-reduction.md
source_hash: "6d60360d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

SGD'nin gürültüsü minimum noktasında yok olmaz, çünkü $\sigma^2(x^*) > 0$'dır. Bu, kısa adımları ve yavaş $1/k$ hızını zorunlu kılar. Gradyan inişinin gürültüsü yoktur ve hızı doğrusaldır, ama her adımı $n$ gradyana mal olur. Sonlu bir toplamda ikisine birden sahip olabiliriz: gürültüsü $x^*$'da yok olan ucuz bir adım. Bunu yapan yöntemlere **varyans azaltma** (variance reduction) yöntemleri denir.

## SVRG

Bir $\tilde x$ anlık görüntüsünü, bir kez hesaplanan $\nabla f(\tilde x)$ tam gradyanıyla birlikte saklayın. $\tilde x$ yakınında bir terimin $\nabla f_i(x) - \nabla f(x)$ hatası, anlık görüntüdeki $\nabla f_i(\tilde x) - \nabla f(\tilde x)$ hatasına yakındır ve bunu biliriz. Bilinen hatayı çıkarın.

::: definition def:sgd-svrg (SVRG)
$f$, @eq:sgd-finite-sum biçiminde sonlu bir toplam olsun. Bir $\tilde x$ anlık görüntüsü ve bir $x$ noktası için, $i$ indisli **SVRG** gradyanı şudur:
$$ v = \nabla f_i(x) - \nabla f_i(\tilde x) + \nabla f(\tilde x) . $$ {#eq:sgd-svrg-gradient}
SVRG yöntemi dönemler hâlinde çalışır. Her dönem $\nabla f(\tilde x)$'i hesaplar, $x_0 = \tilde x$ noktasından başlar, $x_t$'deki @eq:sgd-svrg-gradient gradyanıyla ve her adımda yeni bir düzgün dağılımlı $i_t$ indisiyle $m$ tane $x_{t+1} = x_t - \eta v_t$ adımı atar ve sonra yeni bir anlık görüntü belirler.
:::

::: lean def:sgd-svrg
:::

::: algorithm alg:sgd-svrg (SVRG) {lean="none: the routine draws random indices, so its output is random and has no exact value to prove"}
Girdi: $f_1, \dots, f_n$ terimleri ve $\nabla f_i$ için bir kural, bir $\tilde x_0$ başlangıç noktası, bir $\eta$ adımı, iç adımların $m$ sayısı ve dönemlerin $S$ sayısı.
1. $\tilde x = \tilde x_0$ olsun
2. $s = 1, \dots, S$ için:
3. | $n$ terim gradyanı maliyetiyle $\tilde g = \nabla f(\tilde x)$'i hesaplayın
4. | $x = \tilde x$ olsun
5. | $t = 0, \dots, m - 1$ için:
6. | | $\{1, \dots, n\}$ kümesinden düzgün dağılımla $i$ çekin
7. | | $x = x - \eta \big( \nabla f_i(x) - \nabla f_i(\tilde x) + \tilde g \big)$ olsun
8. | $\tilde x = x$ olsun
9. $\tilde x$ döndürün
:::

Bir dönem $n + 2m$ terim gradyanına mal olur. `examples/C4/stochastic/` içindeki `SVRG` fonksiyonunun iç adımı şudur:

```go file=examples/C4/stochastic/stochastic.go region=svrg
i := r.Intn(p.N())
p.GradI(i, x, g1)
p.GradI(i, xt, g2)
for j := range x { // v = ∇f_i(x) − ∇f_i(x̃) + ∇f(x̃)
    x[j] -= eta * (g1[j] - g2[j] + mu[j])
}
```

Satır 8, uygulamada alışılmış olduğu gibi, son iç yinelemeyi yeni anlık görüntü olarak alır. Aşağıdaki ispat yöntemin biraz farklı bir biçimini kullanır: yeni anlık görüntü, $\{0, \dots, m - 1\}$ kümesinden düzgün dağılımla çekilen bir $t$ indisi için $x_t$'dir.

::: proposition prop:sgd-svrg-variance (SVRG gradyanı) {lean="none: the variance bound needs the co coercivity of smooth convex functions, which Mathlib does not have"}
Her $f_i$ dışbükey ve L-pürüzsüz olsun ve $x^*$, $f$'yi minimize etsin. Düzgün dağılımlı bir indisle @eq:sgd-svrg-gradient SVRG gradyanı $\mathbb{E}\, v = \nabla f(x)$ eşitliğini ve şunu sağlar:
$$ \mathbb{E} \lVert v \rVert^2 \le 4L \big( f(x) - f^* + f(\tilde x) - f^* \big) . $$ {#eq:sgd-svrg-variance}
:::

::: proof
@prop:sgd-unbiased gereğince $\nabla f_i(x) - \nabla f_i(\tilde x)$'in ortalaması $\nabla f(x) - \nabla f(\tilde x)$'tir, dolayısıyla $\mathbb{E}\, v = \nabla f(x)$ olur. İkinci iddia için önce her $y$ için şunu gösterelim:
$$ \frac1n \sum_{i=1}^n \lVert \nabla f_i(y) - \nabla f_i(x^*) \rVert^2 \le 2L \big( f(y) - f^* \big) . $$ {#eq:sgd-gradient-gap}
$\phi_i(z) = f_i(z) - f_i(x^*) - \langle \nabla f_i(x^*), z - x^* \rangle$ fonksiyonu dışbükey ve L-pürüzsüzdür ve $\nabla \phi_i(x^*) = 0$'dır, bu yüzden minimumu $\phi_i(x^*) = 0$'dır. @eq:cvxf-sufficient-decrease gereğince $0 \le \phi_i(y) - \frac{1}{2L} \lVert \nabla \phi_i(y) \rVert^2$, yani $\lVert \nabla f_i(y) - \nabla f_i(x^*) \rVert^2 \le 2L \phi_i(y)$ olur. $\phi_i(y)$'lerin ortalaması $f(y) - f^* - \langle \nabla f(x^*), y - x^* \rangle = f(y) - f^*$'dir ve bu @eq:sgd-gradient-gap eşitsizliğini verir.

Şimdi $p = \nabla f_i(x) - \nabla f_i(x^*)$ ve $q = -\big( \nabla f_i(\tilde x) - \nabla f_i(x^*) - \nabla f(\tilde x) \big)$ ile $v = p + q$ yazalım; burada $\nabla f(x^*) = 0$ eşitliğini kullandık. O zaman $\lVert v \rVert^2 \le 2 \lVert p \rVert^2 + 2 \lVert q \rVert^2$ olur. $-q$ vektörü, $u = \nabla f_i(\tilde x) - \nabla f_i(x^*)$ rastgele vektöründen onun $\nabla f(\tilde x)$ ortalamasının çıkarılmış hâlidir. Bir varyans en çok karelerin ortalaması kadardır, bu yüzden @eq:sgd-variance-shortcut gereğince $\mathbb{E} \lVert q \rVert^2 \le \mathbb{E} \lVert u \rVert^2$ olur. @eq:sgd-gradient-gap eşitsizliğini $y = x$ ile $\mathbb{E} \lVert p \rVert^2$'ye ve $y = \tilde x$ ile $\mathbb{E} \lVert u \rVert^2$'ye uygulayın.
:::

Demek ki $x$ ve $\tilde x$, $x^*$'a yakınsadığında SVRG gradyanının normunun karesinin ortalaması sıfıra yakınsar ve sabit bir adım, @thm:sgd-constant-step teoremindeki taban olmadan yakınsayabilir.

## Doğrusal hız

::: theorem thm:sgd-svrg-rate (SVRG'nin doğrusal hızı) {lean="none: Mathlib has no convergence rates for variance reduced methods"}
Her $f_i$ dışbükey ve L-pürüzsüz olsun ve $f$, $\mu$ modülüyle kuvvetli dışbükey olsun. SVRG'yi bir $\eta < 1/(2L)$ adımıyla, $m$ iç adımla ve $x_0, \dots, x_{m-1}$ iç yinelemelerinden düzgün dağılımla çekilen yeni anlık görüntüyle çalıştırın. Eğer
$$ \rho = \frac{1}{\mu \eta (1 - 2L\eta) m} + \frac{2L\eta}{1 - 2L\eta} < 1 , $$ {#eq:sgd-svrg-rho}
ise anlık görüntüler $\mathbb{E} f(\tilde x_s) - f^* \le \rho^s \big( f(\tilde x_0) - f^* \big)$ eşitsizliğini sağlar.
:::

İspatın planı (ayrıntılar @exr:sgd-svrg-rate-proof alıştırmasında):

1. Bir dönemde $\lVert x_{t+1} - x^* \rVert^2$ ifadesini, stokastik gradyanın yerinde $v_t$ ile @prop:sgd-one-step içindeki gibi açın. $\mathbb{E}\, v_t = \nabla f(x_t)$ eşitliğini, dışbükeyliği ve @eq:sgd-svrg-variance eşitsizliğini kullanın. Bu, $\mathbb{E} \lVert x_{t+1} - x^* \rVert^2 \le \mathbb{E} \lVert x_t - x^* \rVert^2 - 2\eta (1 - 2L\eta) \mathbb{E}(f(x_t) - f^*) + 4L\eta^2 (f(\tilde x) - f^*)$ verir.
2. $x_0 = \tilde x$ ile $t = 0, \dots, m - 1$ üzerinden toplayın. $f(x_t)$'lerin ortalaması, $f$'nin yeni anlık görüntüdeki beklenen değeridir. @eq:cvxf-strong-lower ile $\lVert \tilde x - x^* \rVert^2 \le \frac{2}{\mu} (f(\tilde x) - f^*)$ sınırını kurun ve $2\eta(1 - 2L\eta)m$'ye bölün.

$\eta = 1/(10L)$ ve $m = 50L/\mu$ seçimi $\rho = \frac14 + \frac14 = \frac12$ verir. $\kappa = L/\mu$ oranı, terimlerin $L$ sabitiyle, bir koşul sayısının rolünü oynar.

::: corollary cor:sgd-total-cost (SVRG'nin maliyeti) {lean="none: the proof needs the convergence rate of SVRG, which Mathlib does not have"}
@thm:sgd-svrg-rate koşulları altında $\kappa = L/\mu$, $\eta = 1/(10L)$ ve $m \ge 50\kappa$ olsun. O zaman $s = \lceil \log_2(1/\varepsilon) \rceil$ dönemden sonra, $(n + 2m) s$ terim gradyanı maliyetiyle, $\mathbb{E} f(\tilde x_s) - f^* \le \varepsilon \big( f(\tilde x_0) - f^* \big)$ olur. $m = \lceil 50 \kappa \rceil$ ile bu maliyet $O\big( (n + \kappa) \log(1/\varepsilon) \big)$'dur.
:::

::: proof
@eq:sgd-svrg-rho içindeki $\rho$ sayısı $m$'ye göre azalır ve $m = 50\kappa$, $\rho = \frac12$ verir. Dolayısıyla $\rho^s \le 2^{-s} \le \varepsilon$ olur. Her dönem $n + 2m \le n + 100\kappa + 2$ terim gradyanına mal olur.
:::

$1/L$ adımlı gradyan inişi farkı her adımda $1 - \mu/L$ çarpanıyla küçültür (@thm:gdes-strong-rate). Her biri $n$ gradyan tutan yaklaşık $\kappa \log(1/\varepsilon)$ adıma, yani $O(n \kappa \log(1/\varepsilon))$ terim gradyanına ihtiyaç duyar. SVRG, $n\kappa$ çarpımının yerine $n + \kappa$ toplamını koyar. Terimlerin $L$ sabiti $f$'nin $L_f$ sabitinden büyük olabilir, ama en çok $n$ kat büyük olabilir. Dolayısıyla $n + \kappa \le n(1 + L_f/\mu)$ olur ve SVRG mertebe olarak hiçbir zaman daha kötü değildir.

@fig:sgd-svrg içindeki resimde üç yöntem @sec:sgd-finite-sums kısmındaki lojistik regresyon üzerinde çalıştırılır. SVRG, $\eta = 1/(10 L_{\max})$ ve uygulamadaki $m = 2n$ değerini kullanır, bu yüzden her dönem beş geçişe mal olur. $10^{-8}$ farkına ulaşmak için $40$ geçişe ihtiyaç duyar; gradyan inişi ise $222$ geçiş ister.

::: figure fig:sgd-svrg {fig=c4-sgd-svrg width=1}
$\mathbb{R}^{10}$ içinde $n = 1000$ örnek ve $\lambda = 10^{-3}$ ile lojistik regresyonda $f(x) - f^*$ farkı, logaritmik bir ölçekte, veri üzerinden yapılan geçiş sayısına karşı. $0.1$ adımlı SGD birkaç geçişte düşer, sonra $2.0 \cdot 10^{-4}$ ile $8.1 \cdot 10^{-3}$ arasında kalır. $1/L$ adımlı gradyan inişi $87$ geçişten sonra $10^{-4}$'e, $222$ geçişten sonra $10^{-8}$'e ulaşır. $\eta = 1/(10 L_{\max})$ ve noktalarla işaretlenen $m = 2n$ adımlık dönemlerle SVRG, $15$ geçişten sonra $10^{-4}$'e, $40$ geçişten sonra $10^{-8}$'e (noktalı) ve $60$ geçişten sonra $6.9 \cdot 10^{-13}$'e ulaşır.
:::

SVRG her anlık görüntüde bir tam gradyan hesaplar. Başka iki yöntem bunu, bellek pahasına, önler. SAG, her terim için hesaplanan son gradyanı bir tabloda tutar ve tablonun ortalaması boyunca adım atar [@schmidt2017]. SAGA tabloyu, SVRG'nin anlık görüntüyü kullandığı gibi kullanır: $y_1, \dots, y_n$ tablosuyla $\nabla f_i(x) - y_i + \frac1n \sum_j y_j$ gradyanı yansızdır [@defazio2014]. Genelde ikisi de $n$ vektör saklar. Doğrusal modellerde her $\nabla f_i$, $a_i$'nin bir katıdır, bu yüzden tablo $n$ sayı tutar. İkisinin de hızı doğrusaldır ve maliyeti $(n + \kappa) \log(1/\varepsilon)$ mertebesindedir.

::: check chk:sgd-svrg
$L = 1$ ve $\mu = 0.01$ olsun ve @thm:sgd-svrg-rate içinde $\eta = 0.1$ ve $m = 5000$ alın. $\rho$'yu hesaplayın. $n = 10^5$ ile SVRG'nin farkı $10^{-6}$ çarpanıyla küçültmesi için kaç terim gradyanı gerekir? Her adımda $1 - \mu/L$ çarpanıyla küçülten gradyan inişi için kaç tane gerekir?
:::
