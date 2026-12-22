---
title: "Lax-Oleinik formülü"
source: content/N9-partial-differential-equations/10-conservation-laws/06-pcs-lax-oleinik.md
source_hash: "fe95aaf5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 9'da $U_t + f(U_x) = 0$ denkleminin türevini aldık ve $u = U_x$ eğiminin, akısı $f$ olan korunum yasasını sağladığını gördük; bkz. @eq:phj-slope. Orada çözüm pürüzsüzdü. Şimdi aynısını, köşeleri olabilen $U$ Hopf-Lax çözümü için yapıyoruz. $U$'nun bir köşesi $u$'nun bir sıçramasıdır.

$f \in C^2(\mathbb{R})$, $f'' \ge \theta > 0$ ile düzgün dışbükey olsun. O zaman $f$ dışbükey ve süperlineerdir, dolayısıyla @sec:phj-duality uygulanır. Bu kısım $L(q) = \max_p (pq - f(p))$ fonksiyonunu verir. $f'$ türevi $\mathbb{R}$'nin bir birebir örten dönüşümüdür ve maksimum $p = (f')^{-1}(q)$'da alınır. Demek ki bu $p$ ile $L(q) = pq - f(p)$'dir ve zincir kuralı şunu verir:
$$ L'(q) = (f')^{-1}(q) . $$ {#eq:pcs-l-prime}
$L'$ fonksiyonu kesin artandır ve $\frac1\theta$ sabitiyle Lipschitz'dir. $f(u) = \frac12 u^2$ için $L(q) = \frac12 q^2$ ve $L'(q) = q$'dur.

$g$, $|g| \le B$ ile ölçülebilir olsun. $G(x) = \int_0^x g(y) \, dy$ integrali $B$ sabitiyle Lipschitz'dir. Şu fonksiyon
$$ U(x, t) = \min_{y \in \mathbb{R}} A(y; x, t) , \qquad A(y; x, t) = tL\Big( \frac{x - y}{t} \Big) + G(y) , $$ {#eq:pcs-action}
$U_t + f(U_x) = 0$'ın $G$ verileriyle Hopf-Lax çözümü olsun (@thm:phj-hopf-lax).

::: theorem thm:pcs-lax-oleinik (Lax-Oleinik formülü) {lean="none: needs the Hopf-Lax formula and the Legendre transform, which Mathlib does not have"}
$f \in C^2(\mathbb{R})$, $f'' \ge \theta > 0$ ile verilsin ve $g$ sınırlı ve ölçülebilir olsun.

1. Her $t > 0$ için sayılabilir bir $N_t \subset \mathbb{R}$ kümesi vardır ki her $x \notin N_t$ için $A(\cdot; x, t)$ fonksiyonunun tek bir $y(x, t)$ minimum noktası vardır. $y(\cdot, t)$ fonksiyonu $N_t$'nin dışında azalmayandır.
2. $x \notin N_t$ için $U_x(x, t)$ türevi vardır ve şu geçerlidir:
$$ u(x, t) = U_x(x, t) = (f')^{-1}\Big( \frac{x - y(x, t)}{t} \Big) . $$ {#eq:pcs-lax-oleinik}
3. $z > 0$ ve $x, x + z \notin N_t$ ise şu geçerlidir:
$$ u(x + z, t) - u(x, t) \le \frac{z}{\theta t} . $$ {#eq:pcs-one-sided}
4. $u$ fonksiyonu, @eq:pcs-law denkleminin $g$ verileriyle entropi çözümüdür.
:::

@eq:pcs-lax-oleinik denklemine **Lax-Oleinik formülü** (Lax-Oleinik formula) denir. $(x, t)$'deki değerin, verilerin $y(x, t)$ noktasından bir doğru boyunca geldiğini ve bu noktanın bir minimumla bulunduğunu söyler. Bir şokta en az iki minimum noktası vardır ve ilki ile sonuncusu arasındaki bütün veriler şokta kaybolmuştur. @fig:pcs-lax-oleinik içindeki resim bunu $[0, 1]$ üzerinde $1$ verileri için gösteriyor.

::: figure fig:pcs-lax-oleinik {fig=n9-pcs-lax-oleinik width=0.95}
$f(u) = \frac12 u^2$ için, $[0, 1]$ üzerinde $g = 1$ ve başka yerlerde $g = 0$ ile, $t = 4$ anında $A(y; x, t) = \frac{(x - y)^2}{2t} + G(y)$ fonksiyonu. Soldan sağa $x = 2.4$, $x = 2\sqrt2$ ve $x = 3.2$. Minimum $y = 0$'dan $y = x$'e, $u = \frac{x - y}{t}$ ise $\frac{x}{4}$'ten $0$'a sıçrar.
:::

::: proof
Adım 1-3, 1-3. maddeleri $L$'nin kesin dışbükeyliğinden ispatlar. Adım 4, $u$'nun bir integral çözümü olduğunu gösterir. Adım 5'te $u$'yu yumuşatırız ve hatayı 3. madde denetim altında tutar. Adım 6 verileri ele alır.

Adım 1. $t > 0$'ı sabit tutun. Minimum noktaları @thm:phj-hopf-lax gereğince vardır. $x < x'$ olsun; $y$, $x$ için bir minimum noktası, $y'$ de $x'$ için bir minimum noktası olsun. $y \le y'$ olduğunu ileri sürüyoruz. $y' < y$ olduğunu varsayın. $x - y'$ ve $x' - y$ sayıları kesin olarak $x - y$ ile $x' - y'$ arasındadır ve toplamları bunlarınkiyle aynıdır. $L$ kesin dışbükey olduğundan şu elde edilir:
$$ L\Big( \frac{x - y'}{t} \Big) + L\Big( \frac{x' - y}{t} \Big) < L\Big( \frac{x - y}{t} \Big) + L\Big( \frac{x' - y'}{t} \Big) . $$
$t$ ile çarpar ve $G(y) + G(y')$'yü ekleriz. Demek ki $A(y'; x, t) + A(y; x', t) < A(y; x, t) + A(y'; x', t)$ olur; bu, $y$ ve $y'$'nün seçimine aykırıdır.

$y_-(x)$ ve $y_+(x)$, $x$ için en küçük ve en büyük minimum noktası olsun. Bu iddia gereğince, farklı $x$'ler için $(y_-(x), y_+(x))$ açık aralıkları ayrıktır. Demek ki en çok sayılabilir sayıda aralık boş değildir. Bu $x$'ler $N_t$'yi oluşturur ve 1. madde ispatlanmış olur.

Adım 2. $x \notin N_t$ ve $y = y(x, t)$ olsun. $x' \ne x$ için $y'$, $x'$ için bir minimum noktası olsun. $x'$ için $y$'yi, $x$ için $y'$'yü kullanırız:
$$ t \Big( L\Big( \frac{x' - y'}{t} \Big) - L\Big( \frac{x - y'}{t} \Big) \Big) \le U(x', t) - U(x, t) \le t \Big( L\Big( \frac{x' - y}{t} \Big) - L\Big( \frac{x - y}{t} \Big) \Big) . $$
$x' \to x$ iken $y'$ noktaları sınırlı kalır ve $A$ sürekli olduğu için bunların her limiti $x$ için bir minimum noktasıdır. Demek ki $y' \to y$ olur. $x' - x$'e böleriz. Ortalama değer teoremi gereğince iki taraf da $L'\big( \frac{x - y}{t} \big)$'ye yakınsar; bu, @eq:pcs-l-prime gereğince 2. maddedir.

$U(\cdot, t)$ fonksiyonunun Lipschitz sabiti $B$'dir, dolayısıyla $|u| \le B$'dir. $x \in N_t$ noktaları için $u(x, t)$'yi, $n \to \infty$ iken $n\big( U(x + \frac1n, t) - U(x, t) \big)$'nin üst limiti olarak tanımlarız; $U_x$ türevinin var olduğu yerde bu $U_x$'tir. O zaman $u$, $\mathbb{R} \times (0, \infty)$ üzerinde ölçülebilirdir, çünkü $U$ süreklidir.

Adım 3. $x < x + z$ noktalarının minimum noktaları $y \le y'$ olsun. $L'$ artan ve Lipschitz sabiti $\frac1\theta$ olduğundan şu elde edilir:
$$ u(x + z, t) - u(x, t) = L'\Big( \frac{x + z - y'}{t} \Big) - L'\Big( \frac{x - y}{t} \Big) \le L'\Big( \frac{x + z - y}{t} \Big) - L'\Big( \frac{x - y}{t} \Big) \le \frac{z}{\theta t} . $$

Adım 4. $U$ fonksiyonu $\mathbb{R} \times [0, \infty)$ üzerinde Lipschitz'dir ve hemen her noktada $U_t = -f(U_x) = -f(u)$ ile türevlenebilirdir (@thm:phj-hopf-lax, @prop:phj-rademacher). $\psi \in C^2$, $t > 0$ üzerinde bir test fonksiyonu olsun. Her doğru üzerinde $U$ Lipschitz fonksiyonu türevinin integralidir (@thm:ldiff-ftc). Demek ki $u\psi_t + f(u)\psi_x = U_x\psi_t - U_t\psi_x$ için, @prop:pcs-fan ispatındaki gibi kısmi integrasyon yapabiliriz ve integral $0$'dır.

Adım 5. $\zeta_\varepsilon$, düzlem üzerinde, $\varepsilon$ yarıçaplı diskin dışında $0$ olan pürüzsüz bir yumuşatıcı olsun. $t > 0$ üzerindeki bir $w$ fonksiyonu için $w_\varepsilon = w * \zeta_\varepsilon$ olsun; bu, $t > \varepsilon$ için tanımlı ve pürüzsüzdür. Adım 4'ü $\psi(y, s) = \zeta_\varepsilon(x - y, t - s)$ ile kullanırız. Bunun $y$ ve $s$'ye göre türevleri, $x$ ve $t$'ye göre türevlerinin ters işaretlisidir, dolayısıyla $(u_\varepsilon)_t + (f(u)_\varepsilon)_x = 0$, yani şu olur:
$$ (u_\varepsilon)_t + f(u_\varepsilon)_x = -(r_\varepsilon)_x , \qquad r_\varepsilon = f(u)_\varepsilon - f(u_\varepsilon) . $$
Şimdi Jensen eşitsizliği gereğince $r_\varepsilon \ge 0$'dır: bütün $w$ ve $m$'ler için $f(w) \ge f(m) + f'(m)(w - m)$'dir. $m = u_\varepsilon(x, t)$ koyar ve $u$'nun $(x, t)$ yakınındaki $w$ değerleri üzerinden $\zeta_\varepsilon$ ağırlığıyla ortalama alırız. Doğrusal terimin ortalaması $0$'dır.

$\eta \in C^2(\mathbb{R})$ dışbükey ve $q' = \eta'f'$ olsun; $\psi \ge 0$, desteği $t \ge 2t_0 > 0$ içinde kalan bir test fonksiyonu olsun. $\varepsilon < t_0$ için denklemi $\eta'(u_\varepsilon)\psi$ ile çarpar ve kısmi integrasyon yaparız:
$$ \iint \big( \eta(u_\varepsilon)\psi_t + q(u_\varepsilon)\psi_x \big) = \iint (r_\varepsilon)_x \eta'(u_\varepsilon)\psi = -\iint r_\varepsilon \big( \eta''(u_\varepsilon)(u_\varepsilon)_x\psi + \eta'(u_\varepsilon)\psi_x \big) . $$ {#eq:pcs-error}
@eq:pcs-one-sided sınırı, $t - s \ge t_0$ zamanları için, ortalama değerler için de geçerlidir. Demek ki $\psi$'nin desteği üzerinde $(u_\varepsilon)_x \le \frac{1}{\theta t_0}$'dır. $r_\varepsilon$, $\eta''$ ve $\psi$ $\ge 0$ olduğundan sağ taraf en az $-C\iint_K r_\varepsilon$'dur; burada $K$, $\psi$'nin desteğidir ve $C$, $\varepsilon$'a bağlı değildir.

$K$ üzerinde, $L^1$'de $u_\varepsilon \to u$ ve $f(u)_\varepsilon \to f(u)$ olur ($K$'den uzakta $u = 0$ koyduktan sonra @prop:lsp-mollify) ve $|f(u_\varepsilon) - f(u)| \le M|u_\varepsilon - u|$'dur. Demek ki $\iint_K r_\varepsilon \to 0$ olur. Aynı yolla $K$ üzerinde $L^1$'de $\eta(u_\varepsilon) \to \eta(u)$ ve $q(u_\varepsilon) \to q(u)$ olur. Buradan $\iint (\eta(u)\psi_t + q(u)\psi_x) \ge 0$ çıkar. Bunu @sec:pcs-entropy kısmının $\eta_\delta$ ve $q_\delta$'sı için kullanır ve $\delta \to 0$ alırız. Bu, @eq:pcs-entropy eşitsizliğidir.

Adım 6. $x$, $g$'nin bir Lebesgue noktası, $c = g(x)$ ve $q = f'(c)$ olsun. $x \notin N_t$ olan $t > 0$ için $p = \frac{x - y(x, t)}{t}$ olsun. @thm:phj-hopf-lax gereğince, $|p| \le R$ olan ve $t$'ye bağlı olmayan bir $R$ vardır. $R \ge |q|$ alabiliriz. $y = x - tp$ noktası $x - tq$ noktasından daha iyidir, dolayısıyla şu elde edilir:
$$ t\big( L(p) - L(q) \big) \le G(x - tq) - G(x - tp) = \int_{x - tp}^{x - tq} g(y) \, dy \le ct(p - q) + \int_{x - Rt}^{x + Rt} |g(y) - c| \, dy . $$
$x$ bir Lebesgue noktası olduğundan son integral $t \to 0$ iken $o(t)$'dir. Demek ki $L(p) - cp \le L(q) - cq + o(1)$ olur. $L(p) - cp$ fonksiyonu sürekli ve kesin dışbükeydir ve @eq:pcs-l-prime gereğince türevi $p = q$'da $0$'dır. $q$'dan başka minimum noktası yoktur, dolayısıyla $t \to 0$ iken $p \to q$ olur. Demek ki $u(x, t) = L'(p) \to L'(q) = g(x)$'tir.

Şimdi $t_j \to 0$ herhangi bir dizi olsun. Ölçüsü $0$ olan bir kümenin dışında $x$ bir Lebesgue noktasıdır ve hiçbir $N_{t_j}$'de değildir, dolayısıyla $u(x, t_j) \to g(x)$ olur. Baskın yakınsaklık gereğince $\int_{-R}^R |u(x, t_j) - g(x)| \, dx \to 0$ olur. Dizi keyfîydi, dolayısıyla $t \to 0$ iken limit vardır. Adım 5 ile birlikte $u$ bir entropi çözümüdür ve @cor:pcs-unique gereğince başka entropi çözümü yoktur.
:::

@eq:pcs-one-sided sınırı entropi koşulundan daha güçlüdür. $u$'nun istediği kadar hızlı düşebileceğini, ama yukarı doğru eğiminin en çok $\frac{1}{\theta t}$ olduğunu söyler. Burgers denkleminin yelpazesi için eğim tam olarak $\frac1t$'dir. Bu, $U$'nun yarı içbükeyliğidir (@prop:phj-semiconcave). Sınır verilere bağlı değildir ve @exr:pcs-oleinik1957, onun @eq:pcs-entropy eşitsizliklerinin yerini alabildiğini gösterir.

## Bir program olarak formül

Burgers denklemi için, $y$, $\frac{(x - y)^2}{2t} + G(y)$'yi en küçük yapmak üzere, $u(x, t) = \frac{x - y}{t}$ elde ederiz. $y$'yi bir ızgara üzerinde ararız. Teoremin 1. maddesi işi azaltır. $x$ noktalarından ortadaki için $y$ biliniyorsa, onun solundaki noktalar için ızgaranın yalnızca $y$'ye kadar olan parçası gerekir. Sağındakiler için yalnızca geri kalanı gerekir.

::: algorithm alg:pcs-lax-oleinik (Bir minimumla çözüm)
1. girdi: $G$'nin $y_j$ ızgara noktalarındaki $G_j$ değerleri, $t$ zamanı ve $x_0 < x_1 < \dots$ noktaları
2. listenin ortadaki $x$ noktası için, geçerli aralıkta $\frac{(x - y_j)^2}{2t} + G_j$ değeri en küçük olan $y_j$'yi bulun
3. $u(x, t) = \frac{x - y_j}{t}$ olsun
4. listenin sol yarısı için $y_j$'ye kadar olan aralıkla, sağ yarısı için $y_j$'den başlayan aralıkla 2 ve 3. adımları yapın
:::

```go file=examples/N9/conservation/conservation.go region=search
var solve func(lo, hi, first, last int)
solve = func(lo, hi, first, last int) {
    if lo > hi {
        return
    }
    mid, best, at := (lo+hi)/2, math.Inf(1), first
    for j := first; j <= last; j++ {
        d := x[mid] - (y0 + float64(j)*h)
        if a := d*d/(2*t) + G[j]; a < best {
            best, at = a, j
        }
    }
    u[mid] = (x[mid] - (y0 + float64(at)*h)) / t
    solve(lo, mid-1, first, at)
    solve(mid+1, hi, at, last)
}
solve(0, len(x)-1, 0, len(G)-1)
```

$N$ ızgara noktası ve $N$ tane $x$ noktasıyla, özyinelemenin her düzeyi en çok $3N$ adım alır ve yaklaşık $\log_2 N$ düzey vardır. $[0, 1]$ üzerinde $1$ verileri için, $t = 4$ anında, program şoku en çok iki hücrelik hatayla $x = 2\sqrt2$'de bulur. Şoktan uzakta $h = \frac{1}{100}$ için hata $0.00125 = \frac{h}{2t}$'dir, çünkü en iyi $y$, ızgaraya yarım hücre uzaklıkta olabilir.

::: check chk:pcs-lax-oleinik
1. $f(u) = \frac12 u^2$ ve $g(x) = x$ için $y(x, t)$'yi ve $u$'yu hesaplayın. $u_x$ ne kadar büyüktür?
2. $x < 0$ için $g = 1$ ve $x > 0$ için $g = 0$ olduğunda $U$'yu ve minimum noktalarını bulun. Nerede iki minimum noktası vardır?
3. Adım 5, $f$'nin dışbükey olduğunu nerede, $u$'nun hızlı yükselmediğini nerede kullanır?
:::
