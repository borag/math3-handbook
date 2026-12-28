---
title: Nesterov yöntemi
source: content/C4-optimization/07-acceleration/03-nest-method.md
source_hash: "dc482a8b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:nest-heavy-ball kısmındaki ağır top, kuadratik olmayan kuvvetli dışbükey fonksiyonlarda başarısız olabilir (@prop:nest-heavy-ball-fails). Nesterov 1983'te iki şeyi değiştirdi [@nesterov1983]. Gradyanı momentumun eriştiği noktada alır ve momentumun önceden belirlenmiş bir dizi boyunca büyümesine izin verir. Ortaya çıkan yöntem her dışbükey L-pürüzsüz fonksiyon için, @thm:nest-lower-convex alt sınırındaki $1/k^2$ hızıyla yakınsar. Bu kısımda $f$ dışbükey ve L-pürüzsüzdür, bir $x^*$ minimum noktası vardır ve $f^* = f(x^*)$ olur.

## Yöntem

::: definition def:nest-accelerated (Hızlandırılmış gradyan yöntemi)
$f$ dışbükey ve L-pürüzsüz olsun ve $x_0 \in \mathbb{R}^n$ olsun. $y_0 = x_0$ ve $t_0 = 1$ ile başlayıp $k = 0, 1, 2, \dots$ için şu değerleri kuran yönteme **hızlandırılmış gradyan yöntemi** (accelerated gradient method) denir:
$$ x_{k+1} = y_k - \frac1L \nabla f(y_k), \qquad t_{k+1} = \frac{1 + \sqrt{1 + 4 t_k^2}}{2}, \qquad y_{k+1} = x_{k+1} + \frac{t_k - 1}{t_{k+1}} \big( x_{k+1} - x_k \big) . $$ {#eq:nest-agd}
:::

::: lean def:nest-accelerated
:::

Bu yönteme Nesterov yöntemi de denir. Beck ve Teboulle'nin biçimini kullanıyoruz [@beck2009]; onlar bu biçimi FISTA'da bir prox adımıyla birlikte kullanır (Bölüm 10). $y_k$ noktası, ekstrapole edilmiş noktadır. $m_k = (t_k - 1)/t_{k+1}$ sayısı, $k$ adımının [[momentum-coefficient|momentumu]]dur.

Ağır top @eq:nest-heavy-ball gradyanı $x_k$ noktasında alır. Nesterov yöntemi ise önce momentumla $y_k = x_k + m_{k-1}(x_k - x_{k-1})$ noktasına gider, sonra hareketi orada alınan gradyanla düzeltir. Momentum yinelemeyi vadinin bir yamacında fazla yukarı taşırsa, $y_k$ noktasındaki gradyan yamacı görür ve geri iter.

Tümevarımla, $y_k$ ve $x_k$ noktaları $x_0 + \operatorname{span}\{\nabla f(y_0), \dots, \nabla f(y_{k-1})\}$ kümesinde yer alır. Dolayısıyla yöntem bir [[first-order-method|birinci mertebeden yöntem]]dir (@def:nest-first-order-model) ve @sec:nest-lower-bounds kısmındaki alt sınırlar ona uygulanır.

## $t_k$ dizisi

$t_0 = 1$ olduğundan ilk momentum $m_0 = 0$'dır; bu yüzden ilk iki adım gradyan inişi adımlarıdır.

::: proposition prop:nest-t-sequence (Nesterov yönteminin dizisi)
@eq:nest-agd içindeki $t_k$ sayıları her $k \ge 0$ için şunları sağlar:
$$ t_{k+1}^2 - t_{k+1} = t_k^2 $$ {#eq:nest-t-identity}
ve
$$ \frac{k + 2}{2} \le t_k \le k + 1 . $$ {#eq:nest-t-bounds}
:::

::: proof
Kökler $(1 \pm \sqrt{1 + 4t_k^2})/2$ olduğundan, $t_{k+1}$ sayısı $s^2 - s - t_k^2 = 0$ denkleminin büyük köküdür. Bu, @eq:nest-t-identity eşitliğidir.

Sınırlar için tümevarım kullanın. Sınırlar $t_0 = 1$ için geçerlidir. $t \ge 0$ için $\sqrt{1 + 4t^2} \ge 2t$ olduğundan $t_{k+1} \ge (1 + 2t_k)/2 = t_k + \frac12$ olur. $\sqrt{1 + 4t^2} \le 1 + 2t$ olduğundan $t_{k+1} \le t_k + 1$ olur. Bu adımları $t_0 = 1$'e ekleyin.
:::

::: lean prop:nest-t-sequence
:::

`TestTSequence` testi @eq:nest-t-identity eşitliğini $k \le 1000$ için kontrol eder; @exr:nest-lean-t-sequence alıştırması da bunu Lean'de ispatlar. $t_k \approx (k + 2)/2$ ile momentum şudur:
$$ m_k = \frac{t_k - 1}{t_{k+1}} \approx \frac{k}{k + 3} = 1 - \frac{3}{k + 3} . $$
$3$ sayısı @sec:nest-restart kısmındaki diferansiyel denklemde yeniden karşımıza çıkar.

## Algoritma

::: algorithm alg:nest-agd (Nesterov yöntemi ve $t_k$ dizisi) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: $f$ ve gradyanı, $L$ sabiti, bir $x_0$ başlangıç noktası ve bir $n$ adım sayısı.
1. $x = y = x_0$ ve $t = 1$ olsun; $f(x)$ değerini kaydedin
2. $k = 0, 1, \dots, n - 1$ için:
3. | $g = \nabla f(y)$, $x^+ = y - g/L$ ve $t^+ = (1 + \sqrt{1 + 4t^2})/2$ olsun
4. | $y = x^+ + \frac{t - 1}{t^+} (x^+ - x)$ olsun, sonra $x = x^+$ ve $t = t^+$ olsun
5. | $f(x)$ değerini kaydedin
6. $x$ ve kaydı döndürün
:::

`examples/C4/accel/` içindeki `AGD` fonksiyonu algoritmayı izler. Döngü gövdesi şudur:

```go file=examples/C4/accel/accel.go region=agd
tn := NextT(t)
m := (t - 1) / tn // the momentum coefficient
for i := range x {
    next := y[i] - g[i]/L // a gradient step from the extrapolated point
    y[i] = next + m*(next-x[i])
    x[i] = next
}
t = tn
```

## Hız

::: theorem thm:nest-convex-rate (Nesterov yönteminin hızı) {lean="none: Mathlib has no convergence rates for accelerated methods"}
$f$ dışbükey ve L-pürüzsüz olsun ve bir $x^*$ minimum noktası olsun. @eq:nest-agd yinelemeleri her $k \ge 1$ için şunu sağlar:
$$ f(x_k) - f^* \le \frac{2L \lVert x_0 - x^* \rVert^2}{(k + 1)^2} . $$ {#eq:nest-convex-rate}
:::

@thm:nest-lower-convex alt sınırı $3L \lVert x_0 - x^* \rVert^2 / (32 (k + 1)^2)$ olup üst sınırın $64/3$ sabit çarpanına bölünmüş hâlidir. Yani en kötü durumda hiçbir birinci mertebeden yöntem Nesterov yöntemini bundan büyük bir çarpanla geçemez. @thm:gdes-convex-rate sınırına sahip gradyan inişi ise yaklaşık olarak bu adım sayısının karesi kadar adıma ihtiyaç duyar.

## Bir Lyapunov fonksiyonu

@thm:gdes-convex-rate ispatı $f(x_k)$ değerlerinin azaldığını kullandı; burada ise değerler her zaman azalmaz (@prop:nest-not-monotone). Yinelemelerden hesaplanan, adımdan adıma artmayan ve hatayı sınırlayan bir $E_k$ sayısına **yöntemin Lyapunov fonksiyonu** (Lyapunov function of a method) denir. Bu sayı, sürtünmeli bir sistemin enerjisi gibi davranır.

::: proposition prop:nest-lyapunov (Artmayan bir enerji) {lean="none: Mathlib has no energy bounds for accelerated methods, and the proof is a long chain of bounds"}
$f$ dışbükey ve L-pürüzsüz olsun, bir $x^*$ minimum noktası olsun, @eq:nest-agd yöntemini çalıştırın ve $v_k = f(x_k) - f^*$ yazın. $k \ge 1$ için şunları tanımlayın:
$$ u_k = t_{k-1} x_k - (t_{k-1} - 1) x_{k-1} - x^* , \qquad E_k = \frac2L t_{k-1}^2 v_k + \lVert u_k \rVert^2 . $$ {#eq:nest-energy}
O zaman her $k \ge 1$ için $E_{k+1} \le E_k$ olur ve $E_1 \le \lVert x_0 - x^* \rVert^2$ olur.
:::

İspatın üç adımı vardır: tek bir gradyan adımı için temel bir eşitsizlik, bu eşitsizliğin $x_k$'ye ve $x^*$'a karşı $t_k - 1$ ve $1$ ağırlıklarıyla kullanılması ve $t_k$ ile bir çarpma. Son adımda @eq:nest-t-identity özdeşliği $t_k^2 - t_k$ ifadesini $t_{k-1}^2$ yapar ve cebir kapanır. @exr:nest-convex-rate-proof alıştırması rutin kısımları ayrıntılı yazar.

::: proof
Adım 1. $y^+ = y - \nabla f(y)/L$ olsun. @eq:cvxf-sufficient-decrease yeterli azalması ile $y$ noktasındaki @eq:cvxf-first-order birinci mertebe koşulu, $\nabla f(y) = -L(y^+ - y)$ ile her $x$ için şunu verir:
$$ f(x) - f(y^+) \ge \frac L2 \lVert y^+ - y \rVert^2 + L \langle y^+ - y, y - x \rangle . $$ {#eq:nest-basic}

Adım 2. $k \ge 1$ sabitleyin ve $s = t_k \ge 1$ ile $d = x_{k+1} - y_k$ yazın. @eq:nest-basic eşitsizliğini $y = y_k$ ile, $s - 1$ ağırlığıyla $x = x_k$'ye karşı ve $1$ ağırlığıyla $x = x^*$'a karşı uygulayın. Toplam şudur:
$$ (s - 1) v_k - s v_{k+1} \ge \frac{sL}{2} \lVert d \rVert^2 + L \langle d, s y_k - (s - 1) x_k - x^* \rangle . $$

Adım 3. $s$ ile çarpın. Solda @eq:nest-t-identity gereğince $s(s - 1) = t_{k-1}^2$ olur. Sağda $a = s d$ ve $b = s y_k - (s - 1) x_k - x^*$ alın; böylece sağ taraf $\frac L2 (\lVert a + b \rVert^2 - \lVert b \rVert^2)$ olur. @eq:nest-agd içindeki $y_k$ güncellemesi $b = u_k$ ve $a + b = u_{k+1}$ verir. $2/L$ ile çarpın:
$$ \frac2L t_{k-1}^2 v_k - \frac2L t_k^2 v_{k+1} \ge \lVert u_{k+1} \rVert^2 - \lVert u_k \rVert^2 , $$
bu da $E_{k+1} \le E_k$ demektir. $E_1$ için @eq:nest-basic eşitsizliğini $y = x_0$ ve $x = x^*$ ile uygulayın ve tam kareyi aynı biçimde tamamlayın.
:::

Beck ve Teboulle $t_1 = 1$ ile başlar [@beck2009, Lemma 4.1]; bu yüzden onların $t_k$ sayısı bizim $t_{k-1}$ sayımızdır.

::: proof (@thm:nest-convex-rate ispatı)
@prop:nest-lyapunov gereğince $\frac2L t_{k-1}^2 v_k \le E_k \le E_1 \le \lVert x_0 - x^* \rVert^2$ olur. @eq:nest-t-bounds gereğince $t_{k-1} \ge (k + 1)/2$ olduğundan $t_{k-1}^2 \ge (k + 1)^2/4$ olur. Dolayısıyla şu elde edilir:
$$ f(x_k) - f^* = v_k \le \frac{L \lVert x_0 - x^* \rVert^2}{2 t_{k-1}^2} \le \frac{2L \lVert x_0 - x^* \rVert^2}{(k + 1)^2} . $$
:::

## Yöntem monoton değildir

::: proposition prop:nest-not-monotone (Değerler artabilir) {lean="none: the example needs bounds on nested square roots in the iterates that are long to check in Lean"}
Nesterov yöntemi bir iniş yöntemi değildir: bir $k$ için $f(x_{k+1}) > f(x_k)$ olan dışbükey L-pürüzsüz fonksiyonlar ve başlangıçlar vardır. Örneğin $\mathbb{R}$ üzerinde $f(x) = \frac12 x^2$ olsun ve $L = 2$, $x_0 = 1$ alın. O zaman $f(x_5) > f(x_4)$ olur.
:::

::: proof
$f'' = 1 \le 2$ olduğundan fonksiyon $L = 2$ ile L-pürüzsüzdür. Adım $x_{k+1} = y_k - y_k/2 = y_k/2$ olur. $t_1 = (1 + \sqrt5)/2$, $t_2 \approx 2.1935$, $t_3 \approx 2.7498$ ve $t_4 \approx 3.2949$ değerlerinden momentumlar $m_0 = 0$, $m_1 \approx 0.2818$, $m_2 \approx 0.4340$ ve $m_3 \approx 0.5311$ bulunur. Yinelemeler şunlardır:

- $x_1 = 0.5$ ve $y_1 = x_1$, çünkü $m_0 = 0$;
- $x_2 = 0.25$ ve $y_2 = 0.25 - 0.2818 \cdot 0.25 \approx 0.1796$;
- $x_3 \approx 0.0898$ ve $y_3 \approx 0.0898 - 0.4340 \cdot 0.1602 \approx 0.0202$;
- $x_4 \approx 0.0101$ ve $y_4 \approx 0.0101 - 0.5311 \cdot 0.0797 \approx -0.0322$;
- $x_5 \approx -0.0161$.

Dolayısıyla $\lvert x_5 \rvert > \lvert x_4 \rvert$ ve $f(x_5) \approx 1.3 \cdot 10^{-4} > f(x_4) \approx 5.1 \cdot 10^{-5}$ olur. Momentum $y_4$ noktasını minimum noktasının ötesine taşıdı.
:::

$E_k$ içinde farkın artışı, $\lVert u_k \rVert^2$ değerinin azalmasıyla ödenir. $\frac12 (x^2 + 100 y^2)$ vadisinde artışlar büyüktür (@fig:nest-ripples). `TestRateAndRestart` testi orada $f$ değerinin bazı adımlarda arttığını ve @eq:nest-convex-rate sınırının $k \le 300$ için geçerli olduğunu kontrol eder. @sec:nest-restart kısmı, yöntemi yeniden başlatmak için bu artışları kullanır.

## Aynı problemde iki hız

İki sınırın eğimlerini göstermek için, Bölüm 6'daki @eq:gdes-octaves gibi, problemin her ölçekte eğrilikleri olması gerekir. @fig:nest-rates şu problemi kullanır:
$$ f(x) = \frac12 \sum_{i=1}^{N} \frac{1}{i^2} \Big( x_i - \frac{1}{\sqrt{i}} \Big)^2 \qquad \text{uzay: } \mathbb{R}^N, \ N = 20000 , $$ {#eq:nest-scales}
burada $L = 1$ ve $f^* = 0$ olur ve $x_0 = 0$ başlangıcından $\lVert x_0 - x^* \rVert^2 = \sum_{i \le N} 1/i \approx 10.48$ bulunur. $k = 100$ ile $k = 1000$ arasında $\log f(x_k)$ değerinin $\log k$'ye karşı eğimi gradyan inişi için yaklaşık $-1.00$, Nesterov yöntemi için yaklaşık $-1.95$'tir. $k = 1000$ için farklar $1.25 \cdot 10^{-4}$ ve $9.6 \cdot 10^{-7}$ olur.

::: figure fig:nest-rates {fig=c4-nest-rates width=0.85}
$1/L$ adımlı gradyan inişi ve @eq:nest-agd Nesterov yöntemi, @eq:nest-scales problemi üzerinde, $0$ noktasından, logaritmik eksenlerde. Kesikli doğrular, eğimleri $-1$ ve $-2$ olan $L \lVert x_0 - x^* \rVert^2/(2k)$ ve $2L \lVert x_0 - x^* \rVert^2/(k + 1)^2$ üst sınırlarıdır. Noktalı doğru, @thm:nest-lower-convex alt sınırıdır. Bu sınır bu fonksiyon için değil, en kötü fonksiyon için geçerlidir; bu yüzden Nesterov yöntemi onu kesebilir.
:::

::: check chk:nest-method
$f(x, y) = \frac12 (x^2 + 4y^2)$ ve $L = 4$ olsun ve @eq:nest-agd yöntemini $x_0 = (1, 1)$ noktasından başlatın. $x_1$, $x_2$, $y_2$ ve $x_3$ değerlerini hesaplayın ve $f(x_3)$ değerini @eq:nest-convex-rate sınırıyla ve $1/4$ adımlı gradyan inişinin üçüncü yinelemesindeki $f$ değeriyle karşılaştırın.
:::
