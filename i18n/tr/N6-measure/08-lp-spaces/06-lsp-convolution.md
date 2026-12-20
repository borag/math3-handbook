---
title: Evrişim ve yumuşatıcılar
source: content/N6-measure/08-lp-spaces/06-lsp-convolution.md
source_hash: "20d1a586"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7, $\mathbb{R}^n$ üzerinde iki integrallenebilir fonksiyonun $(f * g)(x) = \int f(x - y) \, g(y) \, dy$ evrişimini tanımladı (@def:fub-convolution). Aynı formül, integralin mutlak yakınsadığı her $x$ için, $f \in L^1$ ve $g \in L^p$ olduğunda da $f * g$ fonksiyonunu tanımlar. @prop:lint-translation gereğince $y \mapsto x - y$ değişken değişikliği $(f * g)(x) = \int f(y) \, g(x - y) \, dy$ eşitliğini verir. Demek ki $f * g$, $g$'nin ötelemelerinin, $f(y)$ ağırlıklarıyla alınmış bir ortalamasıdır.

## Young eşitsizliği

::: proposition prop:lsp-young-convolution (Evrişim için Young eşitsizliği)
$1 \le p \le \infty$, $f \in L^1(\mathbb{R}^n)$ ve $g \in L^p(\mathbb{R}^n)$ olsun. O zaman $(f * g)(x)$ hemen her $x$ için mutlak yakınsar ve şu eşitsizlik geçerlidir:
$$ \lVert f * g \rVert_p \le \lVert f \rVert_1 \, \lVert g \rVert_p . $$ {#eq:lsp-young-convolution}
:::

::: proof
$p = \infty$ için her $x$'te $\int |f(y)| \, |g(x - y)| \, dy \le \lVert f \rVert_1 \lVert g \rVert_\infty$ olur. $p < \infty$ olsun, $q$ da $p$'nin eşleniği olsun ve $F(x) = \int |f(y)| \, |g(x - y)| \, dy$ olsun. $p > 1$ için $|f| \, |g(x - \cdot)| = |f|^{1/q} \cdot |f|^{1/p} |g(x - \cdot)|$ yazın. Hölder eşitsizliği şunu verir:
$$ F(x)^p \le \lVert f \rVert_1^{p/q} \int |f(y)| \, |g(x - y)|^p \, dy , $$
$\frac{p}{q} = 0$ olan $p = 1$ için ise bu bir eşitliktir. $x$ üzerinden integral alın ve integral sırasını, @prop:fub-convolution-l1 içindeki gibi $f$ ve $g$'nin Borel sürümleriyle, Tonelli teoremiyle değiştirin:
$$ \int F^p \le \lVert f \rVert_1^{p/q} \int |f(y)| \Big( \int |g(x - y)|^p \, dx \Big) dy = \lVert f \rVert_1^{p/q + 1} \lVert g \rVert_p^p = \lVert f \rVert_1^p \, \lVert g \rVert_p^p . $$
Böylece hemen her yerde $F < \infty$ olur ve $|f * g| \le F$ eşitsizliği @eq:lsp-young-convolution sonucunu verir.
:::

## Yumuşatıcılar

Toplam kütlesi $1$ olan dar bir tümsekle evrişim, $g$'nin her değerini yakınındaki değerlerin bir ortalamasıyla değiştirir. Bu, $g$'yi yumuşatır ve onu az değiştirir.

::: definition def:lsp-mollifier (Yumuşatıcı)
$\mathbb{R}^n$ üzerinde bir **yumuşatıcı** (mollifier), her mertebeden türevi olan, $|x| \ge 1$ için $0$ olan ve $\int \varphi = 1$ koşulunu sağlayan bir $\varphi \ge 0$ fonksiyonudur. Her $\varepsilon > 0$ için yumuşatıcı, $\varphi_\varepsilon(x) = \varepsilon^{-n} \varphi(x / \varepsilon)$ fonksiyonunu verir.
:::

$\varphi_\varepsilon$ fonksiyonu $|x| \ge \varepsilon$ için $0$'dır ve @prop:lint-translation gereğince $\int \varphi_\varepsilon = 1$ olur. Standart örnek, $|x| < 1$ için $\varphi(x) = c \, e^{-1/(1 - |x|^2)}$ ve diğer yerlerde $\varphi(x) = 0$ olan fonksiyondur. $t = 0$ noktasındaki $e^{-1/t}$ gibi, bu fonksiyonun da her mertebeden türevi vardır. $\mathbb{R}$ üzerinde $c$ sabiti $c \approx 2.2523$'tür.

$\mathbb{R}$ üzerinde $g = \mathbf{1}_{[0, 1]}$ alın. O zaman $(g * \varphi_\varepsilon)(x) = \int_{x - 1}^{x} \varphi_\varepsilon(y) \, dy$ olur. Bu fonksiyon $[-\varepsilon, \varepsilon]$ üzerinde $0$'dan $1$'e çıkar ve $[1 - \varepsilon, 1 + \varepsilon]$ üzerinde geri düşer. @fig:lsp-mollifier içindeki resim bunu üç $\varepsilon$ değeri için gösterir.

::: figure fig:lsp-mollifier {fig=n6-lsp-mollifier width=0.95}
Solda: $\varepsilon = \frac12, \frac14, \frac18$ için $\mathbb{R}$ üzerindeki $\varphi_\varepsilon$ yumuşatıcıları, her birinin alanı $1$'dir. Sağda: $\mathbf{1}_{[0, 1]}$ (kesikli çizgi) ve aynı $\varepsilon$ değerleri için yumuşatılmış hâlleri $\mathbf{1}_{[0, 1]} * \varphi_\varepsilon$. Her yumuşatılmış fonksiyon, $\mathbf{1}_{[0, 1]}$'den yalnızca iki sıçrama noktasının $\varepsilon$ yakınında farklıdır.
:::

$\varepsilon \le \frac12$ için $L^1$ hatası $2 \varepsilon \int |y| \varphi(y) \, dy \approx 0.669 \, \varepsilon$ olur (@exr:lsp-mollify-error). @alg:lsp-mollify bunu bir ızgara üzerinde bulur.

::: algorithm alg:lsp-mollify (Basamak fonksiyonunu yumuşatmak)
1. girdi: $\varepsilon$ ve $h = \frac1N$ ızgara adımı
2. $|y_j| < \varepsilon$ olan $y_j = j h$ noktalarını ve toplamlarına bölünmüş $w_j = \varphi(y_j / \varepsilon)$ ağırlıklarını listeleyin
3. $[-1, 2]$ üzerindeki ızgaranın her $x_i$ orta noktası için:
4. | $g = \mathbf{1}_{[0, 1]}$ ile $u_i = \sum_j w_j \, g(x_i - y_j)$ olsun
5. $L^1$ hatası olan $E = h \sum_i |u_i - g(x_i)|$ değerini döndürün
:::

Adım 2 ile 5 arası, Go paketi `lp` içindeki şu satırlardır.

```go file=examples/N6/lp/lp.go region=mollify
var ys, ws []float64
total := 0.0
for j := -n; j <= n; j++ {
    y := float64(j) * h
    if w := Bump(y / eps); w > 0 {
        ys, ws = append(ys, y), append(ws, w)
        total += w
    }
}
errL1 := 0.0
for i := 0; i < 3*n; i++ {
    x := -1 + (float64(i)+0.5)*h
    u := 0.0
    for j, y := range ys {
        u += ws[j] / total * f(x-y)
    }
    errL1 += math.Abs(u-f(x)) * h
}
```

$N = 4096$ ile $\varepsilon = \frac12, \frac14, \frac18, \frac1{16}$ için yaklaşık $0.334$, $0.167$, $0.084$ ve $0.042$ bulunur. Hata $\varepsilon$ ile birlikte yarıya iner ve paketin testleri bunu $0.669 \, \varepsilon$ ile karşılaştırarak kontrol eder.

::: proposition prop:lsp-mollify (Yumuşatma)
$\varphi$ bir yumuşatıcı, $1 \le p < \infty$ ve $g \in L^p(\mathbb{R}^n)$ olsun. O zaman $g * \varphi_\varepsilon$, bütün $\mathbb{R}^n$ üzerinde tanımlı ve süreklidir ve $\varepsilon \to 0$ iken $\lVert g * \varphi_\varepsilon - g \rVert_p \to 0$ olur.
:::

::: proof
$q$, $p$'nin eşleniği olsun. Hölder eşitsizliği gereğince $\int |g(x - y)| \varphi_\varepsilon(y) \, dy \le \lVert g \rVert_p \lVert \varphi_\varepsilon \rVert_q$ olur ve bu sonludur. Böylece $g * \varphi_\varepsilon(x)$ her $x$'te tanımlıdır ve aynı yolla şu bulunur:
$$ |g * \varphi_\varepsilon(x + z) - g * \varphi_\varepsilon(x)| \le \int |g(x + z - y) - g(x - y)| \, \varphi_\varepsilon(y) \, dy \le \lVert \tau_z g - g \rVert_p \lVert \varphi_\varepsilon \rVert_q , $$
bu da @prop:lsp-translation gereğince $z \to 0$ iken $0$'a yakınsar.

İkinci iddia için, $\int \varphi_\varepsilon = 1$ olduğundan $g * \varphi_\varepsilon(x) - g(x) = \int \big( g(x - y) - g(x) \big) \varphi_\varepsilon(y) \, dy$ olur. $\varphi_\varepsilon(y) \, dy$ ölçüsü bir olasılık ölçüsüdür ve $t \mapsto |t|^p$ dışbükeydir. Bu yüzden Jensen eşitsizliği, hemen her $x$ için şunu verir:
$$ |g * \varphi_\varepsilon(x) - g(x)|^p \le \int |g(x - y) - g(x)|^p \, \varphi_\varepsilon(y) \, dy . $$
$x$ üzerinden integral alın ve Tonelli teoremini kullanın:
$$ \lVert g * \varphi_\varepsilon - g \rVert_p^p \le \int \lVert \tau_{-y} g - g \rVert_p^p \, \varphi_\varepsilon(y) \, dy \le \sup_{|y| \le \varepsilon} \lVert \tau_{-y} g - g \rVert_p^p , $$ {#eq:lsp-mollify-bound}
bu da @prop:lsp-translation gereğince $\varepsilon \to 0$ iken $0$'a yakınsar.
:::

Aslında $g * \varphi_\varepsilon$ fonksiyonunun her mertebeden türevi vardır: $\int g(y) \varphi_\varepsilon(x - y) \, dy$ ifadesinin integral işareti altında türevini alın (@thm:mct-parameter-derivative). Bir $x_0$ noktasının yakınında zarf, $|y - x_0| \le \varepsilon + 1$ yuvarında $|g|$ ile $\varphi_\varepsilon$ türevinin bir sınırının çarpımıdır ve @prop:lsp-inclusions gereğince $|g|$ bir yuvarda integrallenebilirdir. $g$ sınırlı bir kümenin dışında $0$ ise, $g * \varphi_\varepsilon$ de öyledir. @thm:lsp-dense ile birlikte bu, kompakt destekli ve her mertebeden türevi bulunan fonksiyonların $p < \infty$ için $L^p(\mathbb{R}^n)$ içinde yoğun olduğunu gösterir.

::: check chk:lsp-convolution
1. $f = \mathbf{1}_{[0, 1]}$ ve $g = \mathbf{1}_{[0, 2]}$ olsun. @eq:lsp-young-convolution eşitsizliğini $p = \infty$ ve $p = 1$ için kontrol edin.
2. $\varepsilon < \frac12$ için $\mathbf{1}_{[0, 1]} * \varphi_\varepsilon$ nerede $1$'e eşittir?
3. $g * \varphi_\varepsilon(x)$ neden yalnızca hemen her yerde değil, her $x$'te tanımlıdır?
:::
