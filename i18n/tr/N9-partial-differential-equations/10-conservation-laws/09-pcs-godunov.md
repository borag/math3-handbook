---
title: "Godunov şeması"
source: content/N9-partial-differential-equations/10-conservation-laws/09-pcs-godunov.md
source_hash: "5c78fc4d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Genel bir dışbükey akı için, şokları olan bir çözüm nasıl hesaplanır? Doğruyu, uzunluğu $h$ olan $C_j = [jh, (j + 1)h]$ hücrelerine, zamanı da $\tau$ adımlarına böleriz. $U_j^k$, $u(\cdot, k\tau)$'nun $C_j$ üzerindeki ortalamasının bir yaklaşık değeri olsun. $g$'nin kesin ortalamalarıyla başlarız. Bir hücre üzerindeki @eq:pcs-balance dengesi ortalamanın nasıl değiştiğini söyler: iki uçtan geçen akıyla. Demek ki bir şema
$$ U_j^{k+1} = U_j^k - \frac\tau h \Big( F(U_j^k, U_{j+1}^k) - F(U_{j-1}^k, U_j^k) \Big) $$ {#eq:pcs-conservative}
biçiminde olmalıdır; burada $F(a, b)$ fonksiyonu, değerleri $a$ ve $b$ olan iki hücrenin arasındaki noktadan geçen akıdır ve $F(a, a) = f(a)$'dır. Böyle bir şemaya [korunumlu]{.idx} denir. Bir hücreden çıkan, sonrakine girer.

Bu, şokların doğru hızını verir. Çok solda kalan bütün $j$'ler için $U_j^k = u_-$, çok sağda $U_j^k = u_+$ olduğunu varsayın. @eq:pcs-conservative eşitliklerini uzun bir hücre dizisi üzerinden toplarız. İçteki bütün akılar birbirini götürür ve $h\sum_j U_j$ miktarı bir adımda tam olarak $\tau(f(u_-) - f(u_+))$ kadar büyür. $s$ hızlı keskin bir cephe bu miktarı $\tau s(u_- - u_+)$ kadar değiştirir. Demek ki ortalamada, hesaplanan cephenin hızı, her $h$ için, @eq:pcs-speed hızıdır.

$u_t + uu_x = 0$ biçiminden yola çıkan bir şema başarısız olur. $u \ge 0$ için @sec:pfo-upwind kısmının rüzgâr yönlü düşüncesi şunu önerir:
$$ U_j^{k+1} = U_j^k - \frac\tau h U_j^k \big( U_j^k - U_{j-1}^k \big) . $$ {#eq:pcs-wrong-scheme}
$x < 0$ için $1$ ve $x > 0$ için $0$ verilerini alın. $U_j^k = 0$ olan yerde yeni değer $0$'dır ve bütün değerlerin $1$ olduğu yerde hiçbir şey değişmez. Demek ki sıçrama, her $h$ ve $\tau$ için, hiç hareket etmez. $1.2$ ve $0.4$ verileri için cephe hareket eder, ama $\tau = \frac h2$ için hızı $0.8$ değil, $0.692$'dir ve daha küçük hücreler işe yaramaz. @fig:pcs-godunov içindeki resim bunu gösteriyor.

::: figure fig:pcs-godunov {fig=n9-pcs-godunov width=0.95}
Burgers denklemi için iki şema, $t = 2$ anında, $h = \frac{1}{20}$ ve $\tau = \frac h2$ ile. Çizgi kesin şoktur; dolu noktalar Godunov şemasıyla, içi boş noktalar @eq:pcs-wrong-scheme ile hesaplanmıştır. (a) $x < 0$ için $1$ ve $x > 0$ için $0$ verileri. (b) $1.2$ ve $0.4$ verileri.
:::

## Riemann probleminden gelen akı

Hangi $F$'yi almalıyız? Godunov'un düşüncesi, denklemi kısa bir süre için kesin olarak çözmektir [@godunov1959]. Her hücre üzerinde $U_j^k$ olan fonksiyonun, iki hücre arasındaki her noktada bir Riemann problemi vardır. Bunun çözümü yalnızca $\frac xt$'ye bağlıdır, dolayısıyla noktadaki değer zamanla değişmez, akı da değişmez. **Godunov şeması** (Godunov scheme), şu akıyla @eq:pcs-conservative şemasıdır:
$$ F(a, b) = f(w) , \qquad w = \text{şu verilerle çözümün } x = 0 \text{ noktasındaki değeri: } u_- = a , \; u_+ = b . $$ {#eq:pcs-godunov-flux}
$f$, $f'(u_*) = 0$ ile kesin dışbükey olsun; demek ki $u_*$ minimum noktasıdır. $a > b$ için şok, $f(a) > f(b)$ ise sağa, $f(a) < f(b)$ ise sola hareket eder, dolayısıyla $f(w)$, $f(a)$ ile $f(b)$'nin büyük olanıdır. $a < b$ için $w$ değeri, $u_* \le a$, $a \le u_* \le b$ ya da $b \le u_*$ olmasına göre, $a$, $u_*$ ya da $b$'dir. Bütün durumlarda şu geçerlidir:
$$ F(a, b) = \max\Big( f(\max(a, u_*)) , \; f(\min(b, u_*)) \Big) . $$ {#eq:pcs-godunov-formula}
Her yerde $f' > 0$ ise $F(a, b) = f(a)$, her yerde $f' < 0$ ise $F(a, b) = f(b)$'dir. Bunlar $u_* = -\infty$ ve $u_* = \infty$ durumlarıdır ve aşağıdaki ispat onları içerir.

::: algorithm alg:pcs-godunov (Godunov şemasının bir adımı)
1. girdi: $U_j$ değerleri, $\frac\tau h$ oranı ve $u_*$ minimum noktasıyla birlikte $f$
2. iki hücre arasındaki her nokta için $F(U_j, U_{j+1})$ akısını @eq:pcs-godunov-formula ile hesaplayın
3. her $U_j$'nin yerine, sağ tarafta eski değerlerle, $U_j - \frac\tau h (F(U_j, U_{j+1}) - F(U_{j-1}, U_j))$ koyun
:::

```go file=examples/N9/conservation/conservation.go region=step
func (c Convex) Flux(a, b float64) float64 {
    return math.Max(c.F(math.Max(a, c.Low)), c.F(math.Min(b, c.Low)))
}

func (c Convex) Step(u []float64, mu float64) []float64 {
    n := len(u)
    v := make([]float64, n)
    left := c.Flux(u[0], u[0])
    for j := range v {
        right := c.Flux(u[j], u[min(j+1, n-1)])
        v[j] = u[j] - mu*(right-left)
        left = right
    }
    return v
}
```

::: proposition prop:pcs-godunov (Godunov şemasının özellikleri) {lean="none: needs the monotonicity of the Godunov flux with the CFL condition and a total variation bound, a long computation not done here"}
$f$ kesin dışbükey olsun, bütün $j$'ler için $|U_j^0| \le B$ olsun, $M$, @eq:pcs-speed-bound sayısı olsun ve $\frac\tau h M \le 1$ olsun.

1. Şema monotondur: $V_j^0$, $|V_j^0| \le B$ olan ikinci bir veri kümesiyse ve bütün $j$'ler için $U_j^0 \le V_j^0$ ise, bütün $j$ ve $k$'ler için $U_j^k \le V_j^k$ olur. Özel olarak bütün değerler $\inf_j U_j^0$ ile $\sup_j U_j^0$ arasında kalır.
2. $\sum_j |U_{j+1}^k - U_j^k|$ [toplam değişimi]{.idx} $k$ ile büyümez.
:::

::: proof
$\mu = \frac\tau h$ olsun. Bir adımı ele almak yeter.

Madde 1. $f$, $[u_*, \infty)$ üzerinde arttığı ve $(-\infty, u_*]$ üzerinde azaldığı için, @eq:pcs-godunov-formula formülü $F(a, b)$'nin $a$'ya göre azalmayan, $b$'ye göre artmayan olduğunu gösterir. Demek ki $a$ ya da $c$ büyürse $b - \mu(F(b, c) - F(a, b))$ yeni değeri azalmaz. $b$, $u_*$'ın bir yanında $b_1$'den $b_2$'ye büyüsün. $b_1 \ge u_*$ ise $F(a, b)$ sabit kalır ve $F(b, c)$ en çok $M(b_2 - b_1)$ kadar büyür. $b_2 \le u_*$ ise $F(b, c)$ sabit kalır ve $F(a, b)$ en çok $M(b_2 - b_1)$ kadar düşer. İki durumda da yeni değer azalmaz, çünkü $\mu M \le 1$'dir. $b$, $u_*$'ı geçerse iki adımı da kullanırız. Bu, birinci iddiayı ispatlar. Sabit değerler bir adımda değişmez ve $\inf U_j^0$ ve $\sup U_j^0$ sabitleriyle karşılaştırma ikincisini verir.

Madde 2. $a \ne b$ için $p(a, b) = \frac{f(a) - F(a, b)}{b - a}$ ve $q(a, b) = \frac{f(b) - F(a, b)}{b - a}$, $a = b$ için ise $p = q = 0$ olsun. $F(a, a) = f(a)$ ve $F(b, b) = f(b)$ olduğundan 1. madde $p, q \ge 0$ verir. $p + q \le M$'dir: $F(a, b)$, $f(a)$ ve $f(b)$'den biriyse $p + q = \frac{|f(b) - f(a)|}{|b - a|}$'dır. Aksi hâlde $a < u_* < b$ ve $F(a, b) = f(u_*)$'dır; o zaman $(b - a)(p + q) = (f(a) - f(u_*)) + (f(b) - f(u_*)) \le M(b - a)$ olur.

$d_j = U_{j+1} - U_j$, $p_j = p(U_j, U_{j+1})$ ve $q_j = q(U_j, U_{j+1})$ olsun. İki akının arasına $f(U_j)$'yi sokarız ve yeni değer $U_j + \mu p_jd_j - \mu q_{j-1}d_{j-1}$ olur. Yeni farklar şunlardır:
$$ d_j' = \big( 1 - \mu(p_j + q_j) \big) d_j + \mu p_{j+1}d_{j+1} + \mu q_{j-1}d_{j-1} . $$
Bütün katsayılar $\ge 0$'dır. Mutlak değerleri alır ve $j$ üzerinden toplarız. Toplamda $|d_j|$'nin katsayısı $1 - \mu(p_j + q_j) + \mu p_j + \mu q_j = 1$'dir. Demek ki $\sum |d_j'| \le \sum |d_j|$ olur.
:::

$\frac\tau h M \le 1$ koşulu, $b$'nin yerinde en büyük hız $M$ ile, Bölüm 2'nin koşuludur. Bir adımda bir dalga en çok bir hücre geçer.

Şema, @thm:pcs-kruzkov içindeki çözümler gibi, $h\sum_j |U_j - V_j|$ uzaklığını da büzer (@exr:pcs-l1-scheme). $[0, 1]$ üzerinde $1$ verileri için, $t = 4$ anında, program şoku $2\sqrt2$'nin iki hücre yakınına koyar. Ortalamadaki hata $h$'den biraz daha yavaş düşer (@exr:pcs-order). Böyle şemalar için yakınsaklık ispatları [@leveque2002] içindedir.

Godunov şemasını bir gazın denklemleri için, yani yoğunluk, momentum ve enerji için bir korunum yasaları sistemi için yaptı. Orada da şoklar ve yelpazeler vardır, ama çözümlerin karşılaştırılması yoktur ve teori başkadır. Bu, N22'nin konusudur.

::: check chk:pcs-godunov
1. $\frac\tau h = \frac12$ ve $\dots, 1, 1, 0, 0, \dots$ değerleriyle Burgers denklemi için Godunov şemasının bir adımını hesaplayın.
2. $f(u) = \frac12 u^2$ için $F(-1, 1)$ nedir? Peki $F(1, -1)$?
3. @fig:pfo-upwind içindeki resmin merkezi şema için gösterdiği salınımları @prop:pcs-godunov önermesinin hangi maddesi dışlar?
:::
