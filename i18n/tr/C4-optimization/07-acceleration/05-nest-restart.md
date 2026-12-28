---
title: Yeniden başlatma ve hızlandırmanın bedeli
source: content/C4-optimization/07-acceleration/05-nest-restart.md
source_hash: "b995624e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kuvvetli dışbükey bir fonksiyonda @alg:nest-agd algoritmasının $1/k^2$ hızı fazla yavaştır ve @alg:nest-agd-strong algoritması $\mu$ değerini bilmek zorundadır. Yeniden başlatma bunu düzeltir. Kısım daha sonra gradyandaki hataları ve bir diferansiyel denklemi ele alır.

## Dalgalanmalar

Kuvvetli dışbükey bir fonksiyonda $f(x_k)$ tekrar tekrar yükselir. @fig:nest-ripples, @alg:nest-agd algoritmasını $\frac12 (x^2 + 100 y^2)$ vadisinde $(1, 1)$ noktasından, $L = 100$ ile çalıştırır. İlk adım $y$ koordinatını sıfır yapar, bu yüzden çalışma $\lambda = \mu = 1$ olan, $x$ değişkenli bir problemdir. $x_k$ koordinatı $k = 36$, $68$, $100$ ve $131$ adımlarından sonra işaret değiştirir ve $f(x_k)$ fonksiyonunun yerel minimumları $k = 37$, $69$, $100$, $132$ ve $163$ adımlarındadır. $f(x_{100}) = 2.05 \cdot 10^{-8}$ olur, ama $f(x_{200}) = 6.70 \cdot 10^{-6}$ ve $f(x_{300}) = 2.13 \cdot 10^{-6}$ bulunur.

::: figure fig:nest-ripples {fig=c4-nest-ripples width=0.85}
@alg:nest-agd Nesterov yöntemi, $\frac12 (x^2 + 100 y^2)$ fonksiyonunda $(1, 1)$ noktasından 300 adım, logaritmik ölçekte. $f(x_k)$ değerleri $k = 100$ civarında $2 \cdot 10^{-8}$'e düşer ve $10^{-6}$'nın üstüne tekrar yükselir. Kesikli çizgi, @thm:nest-convex-rate içindeki $400/(k + 1)^2$ sınırıdır.
:::

Dalgalanmalara momentum neden olur. Özdeğeri $\lambda$ olan bir özvektör üzerinde $h = \lambda/L$ olsun. Sabit bir $m$ momentumuyla bir adım, $u_k$ koordinatına şöyle etki eder:
$$ u_{k+1} = (1 + m)(1 - h) u_k - m (1 - h) u_{k-1} . $$
$m$ değeri $1$'e yakınken karakteristik kökler $z^2 - 2(1 - h) z + (1 - h) = 0$ denklemini çözer. Küçük $h$ için bu köklerin modülü $\sqrt{1 - h}$, argümanı $\theta \approx \sqrt{h}$ olur; bu yüzden koordinat her $\pi/\theta$ adımda işaret değiştirir. $\lambda = \mu$ için bu $\pi \sqrt{\kappa} \approx 31.4$ adımdır ve ölçülen $32$, $32$ ve $31$ aralıklarına yakındır. @alg:nest-agd algoritmasının momentumu $1$'e yakınsar, bu yüzden kuvvetli dışbükey bir fonksiyonda sonunda her zaman fazla büyük kalır.

## Uyarlamalı yeniden başlatma

Büyük bir momentum minimum noktasından uzakta yardımcı olur, yakınında zarar verir; $f$ değerinin yükselmesi ikinci durumun işaretidir.

::: definition def:nest-restart (Uyarlamalı yeniden başlatma)
O'Donoghue ve Candès'e [@odonoghue2015] ait olan ve @alg:nest-agd algoritmasında yapılan şu değişikliğe fonksiyon değerleriyle **uyarlamalı yeniden başlatma** (adaptive restart) denir. Bir adım $f(x_{k+1}) > f(x_k)$ verirse yöntem $x_{k+1}$ noktasını tutar, $t = 1$ ve $y_{k+1} = x_{k+1}$ yapar ve devam eder.
:::

::: lean def:nest-restart
:::

::: algorithm alg:nest-restart (Uyarlamalı yeniden başlatmalı Nesterov yöntemi) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: $f$ ve gradyanı, $L$ sabiti, bir $x_0$ başlangıç noktası ve bir $n$ adım sayısı.
1. $x = y = x_0$ ve $t = 1$ olsun; $f(x)$ değerini kaydedin
2. $k = 0, 1, \dots, n - 1$ için:
3. | $x^+ = y - \nabla f(y)/L$ olsun
4. | $f(x^+) > f(x)$ ise: $k$ adımını yeniden başlatma olarak not edin, $t = 1$ ve $y = x^+$ yapın
5. | değilse: $t^+ = (1 + \sqrt{1 + 4t^2})/2$, $y = x^+ + \frac{t - 1}{t^+} (x^+ - x)$ ve $t = t^+$ olsun
6. | $x = x^+$ olsun; $f(x)$ değerini kaydedin
7. $x$, kayıt ve yeniden başlatma adımlarını döndürün
:::

`examples/C4/accel/` içindeki `Restart` fonksiyonu algoritmayı izler. Gradyan adımından sonra şunu çalıştırır:

```go file=examples/C4/accel/accel.go region=restart
if p.F(next) > tr.F[len(tr.F)-1] { // f went up: forget the momentum
    restarts = append(restarts, k)
    t = 1
    copy(y, next)
} else {
    tn := NextT(t)
    m := (t - 1) / tn
    for i := range y {
        y[i] = next[i] + m*(next[i]-x[i])
    }
    t = tn
}
```

@fig:nest-restart içindeki resim, @fig:nest-ripples içindeki çalışmayı yeniden başlatmayla tekrarlar. Yöntem $k = 37$, $75$, $113$ adımlarından sonra ve böyle $265$'e kadar her 38 adımda bir, her seferinde bir dalgalanmanın dibinde yeniden başlar. Yeniden başlatma olmadan $2.1 \cdot 10^{-6}$ olan değerin yerine $f(x_{300}) = 5.1 \cdot 10^{-27}$ değerine ulaşır (`TestRateAndRestart`). $f$ değerinin onluk logaritması adım başına yaklaşık $0.086$ düşer; bu, gradyan inişindeki $0.0087$ değerinin on katıdır.

::: figure fig:nest-restart {fig=c4-nest-restart width=0.85}
@fig:nest-ripples içindeki çalışma, @alg:nest-restart uyarlamalı yeniden başlatmasıyla, logaritmik ölçekte. Noktalar yeniden başlatmadan sonraki adımları işaretler. Değerler bir doğruya yakın, merdiven biçiminde düşer. Noktalı eğri, yeniden başlatmasız çalışmadır.
:::

O'Donoghue ve Candès, $\langle \nabla f(y_k), x_{k+1} - x_k \rangle > 0$ olduğunda da yeniden başlatır. Bu test $f$ değerine ihtiyaç duymaz.

## Sabit yeniden başlatma

O'Donoghue ve Candès uyarlamalı yeniden başlatmayı kuadratik fonksiyonlarda inceler. Sabit aralıklarla yeniden başlatmanın doğrusal bir hızı vardır ve bunun ispatı kısadır.

::: proposition prop:nest-restart-linear (Sabit yeniden başlatma) {lean="none: the proof needs the convergence rate of the accelerated method, which Mathlib does not have"}
$f$, minimum noktası $x^*$ olan $\mu$-kuvvetli dışbükey ve L-pürüzsüz bir fonksiyon olsun ve $K \ge 1$ sayısı $K + 1 \ge \sqrt{8 \kappa}$ koşulunu sağlasın. @alg:nest-agd algoritmasını $\hat x_0 = x_0$ noktasından $K$ adım çalıştırın ve son yinelemeye $\hat x_1$ deyin. $\hat x_1$ noktasından $t = 1$ ile yeniden başlatıp $K$ adım daha çalıştırın ve böyle sürdürün. O zaman her $j \ge 0$ için şu eşitsizlik geçerlidir:
$$ f(\hat x_j) - f^* \le 2^{-j} \big( f(x_0) - f^* \big) . $$ {#eq:nest-restart-linear}
:::

::: proof
Bir devir, @alg:nest-agd algoritmasının $\hat x_j$ noktasından başlayan bir çalışmasıdır; bu yüzden $k = K$ ile @thm:nest-convex-rate şunu verir:
$$ f(\hat x_{j+1}) - f^* \le \frac{2L \lVert \hat x_j - x^* \rVert^2}{(K + 1)^2} . $$
$\nabla f(x^*) = 0$ olduğundan, $x^*$ noktasındaki @eq:cvxf-strong-lower sınırı $\lVert \hat x_j - x^* \rVert^2 \le \frac{2}{\mu} (f(\hat x_j) - f^*)$ sonucunu verir. İkisi birlikte şunu verir:
$$ f(\hat x_{j+1}) - f^* \le \frac{4 \kappa}{(K + 1)^2} \big( f(\hat x_j) - f^* \big) \le \frac12 \big( f(\hat x_j) - f^* \big) , $$
çünkü $(K + 1)^2 \ge 8 \kappa$ olur. $j$ üzerinden tümevarım @eq:nest-restart-linear sonucunu verir.
:::

Böylece yaklaşık $\sqrt{8 \kappa}$ adımlık $\lceil \log_2 (1/\varepsilon) \rceil$ devir, farkı $\varepsilon$ katına indirir. Bu yaklaşık $4.1 \sqrt{\kappa} \log(1/\varepsilon)$ adımdır ve @thm:nest-lower-strong alt sınırıyla aynı mertebededir. $\mu$ değeri yalnızca $K$ seçiminde yer alır: vadide $\sqrt{800} \approx 28.3$ olduğundan $K = 28$ olur. Uyarlamalı yeniden başlatma ise 38 adımlık aralığını $\mu$ olmadan bulur.

## Gradyandaki hatalar

Hızlandırma, gradyandaki hatalara gradyan inişinden daha duyarlıdır. Gradyanların Devolder, Glineur ve Nesterov'un [@devolder2014] anlamında $\delta$ düzeyinde doğru olduğunu varsayın. O zaman gradyan inişinin hatası $\delta$ mertebesinde kalır, ama hızlı yöntemin hatası $k \delta$ gibi büyüyebilir: momentum eski hataları ileri taşır. Bu yazarlar, kesin gradyanlarla $1/k^2$ hızına sahip her birinci mertebeden yöntemin hataları bu biçimde biriktirdiğini gösterir.

## Bir diferansiyel denklem

Adım $0$'a yakınsarken gradyan inişi, $X' = -\nabla f(X)$ gradyan akışını izler. Su, Boyd ve Candès Nesterov yönteminin limitini buldu [@su2016].

::: proposition prop:nest-ode (Nesterov yönteminin diferansiyel denklemi) {lean="none: the limit of the iterates to the solution of a differential equation is not in Mathlib"}
$f$ dışbükey ve L-pürüzsüz olsun ve bir $x^*$ minimum noktası olsun. @alg:nest-agd algoritmasını $1/L$ yerine $s \le 1/L$ adımıyla çalıştırın. $s \to 0$ iken $x_k$ yinelemeleri, $t = k \sqrt{s}$ anında şu denklemin $X(t)$ çözümünü izler:
$$ X'' + \frac{3}{t} X' + \nabla f(X) = 0 , \qquad X(0) = x_0 , \quad X'(0) = 0 . $$ {#eq:nest-ode}
Her $t > 0$ için şu eşitsizlik geçerlidir:
$$ f(X(t)) - f^* \le \frac{2 \lVert x_0 - x^* \rVert^2}{t^2} . $$ {#eq:nest-ode-rate}
:::

Denklemi görmek için $m_{k-1} \approx 1 - 3/k = 1 - 3\sqrt{s}/t$ ile $x_{k+1} - x_k = m_{k-1} (x_k - x_{k-1}) - s \nabla f(y_k)$ yazın, $x_k = X(k \sqrt{s})$ koyun, $s$ mertebesindeki terimleri tutun ve $s$ ile bölün. Bu, @eq:nest-ode denklemini verir. Böylece $3/t$ sürtünmesi, @sec:nest-method kısmındaki $1 - 3/(k + 3)$ momentumundan gelir. Sabit $1 - c \sqrt{s}$ momentumlu ağır top, sabit $c$ sürtünmesine sahiptir. Su, Boyd ve Candès çözüme yakınsamayı ispatlar; biz yalnızca hızı, bir enerjiyle ispatlarız.

::: proof (@eq:nest-ode-rate eşitsizliğinin ispatı)
$V(t) = X + \frac{t}{2} X' - x^*$ olsun ve şunu tanımlayın:
$$ E(t) = t^2 \big( f(X(t)) - f^* \big) + 2 \lVert V(t) \rVert^2 . $$
@eq:nest-ode gereğince $V' = \frac32 X' + \frac{t}{2} X'' = -\frac{t}{2} \nabla f(X)$ olur. Böylece şu elde edilir:
$$ E' = 2t (f(X) - f^*) + t^2 \langle \nabla f(X), X' \rangle - 2t \Big\langle X - x^* + \frac{t}{2} X', \nabla f(X) \Big\rangle = 2t \big( f(X) - f^* - \langle \nabla f(X), X - x^* \rangle \big) . $$
$X$ noktasından $x^*$'a doğru uygulanan @eq:cvxf-first-order dışbükeylik eşitsizliği gereğince $E' \le 0$ olur. $X'(0) = 0$ olduğundan $t^2 (f(X(t)) - f^*) \le E(t) \le E(0) = 2 \lVert x_0 - x^* \rVert^2$ bulunur.
:::

$t = 2 t_{k-1} \sqrt{s}$ ve $s = 1/L$ ile $E$ değerinin yarısı, baş mertebeden terimler düzeyinde @eq:nest-energy enerjisidir ve $1/t^2$ hızı, @thm:nest-convex-rate içindeki $L/k^2$ hızıdır.

::: check chk:nest-restart
$\kappa = 100$ alın. @prop:nest-restart-linear önermesi hangi $K$ değerini seçer ve $f - f^*$ farkının kaç adımda $10^{-6}$ katına ineceğini garanti eder? Bunu vadide @alg:nest-agd-strong algoritmasının 84 adımıyla ve gradyan inişinin 653 adımıyla karşılaştırın.
:::
