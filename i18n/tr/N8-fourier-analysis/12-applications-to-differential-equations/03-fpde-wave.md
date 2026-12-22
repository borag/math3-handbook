---
title: "Dalga denklemi"
source: content/N8-fourier-analysis/12-applications-to-differential-equations/03-fpde-wave.md
source_hash: "1b8d7119"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x \in \mathbb{R}^n$ ve $t \in \mathbb{R}$ olmak üzere bir $u(x, t)$ fonksiyonu için $u_{tt} = \Delta u$ denklemine **dalga denklemi** (wave equation) denir. Dalgaların hızının $1$ olduğu birimlerde, $n = 1$ için bir teli, $n = 2$ için bir zarı, $n = 3$ için sesi betimler. Veriler, $t = 0$'daki $u = f$ konumu ve $u_t = g$ hızıdır. Her frekansta çözüm $\hat u(\cdot, t) = C_t \hat f + S_t \hat g$'dir; burada
$$ C_t(\xi) = \cos(2\pi t |\xi|) , \qquad S_t(\xi) = \frac{\sin(2\pi t |\xi|)}{2\pi |\xi|} , \qquad S_t(0) = t . $$ {#eq:fpde-wave-factors}

## Çözüm

$|\xi|$ fonksiyonunun $0$'da türevi yoktur, ama $C_t$ ve $S_t$'nin her mertebeden türevleri vardır. Kuvvet serileri şunlardır:
$$ C_t(\xi) = \sum_{j \ge 0} \frac{(-1)^j (2\pi t)^{2j}}{(2j)!} \, |\xi|^{2j} , \qquad S_t(\xi) = \sum_{j \ge 0} \frac{(-1)^j (2\pi)^{2j} t^{2j + 1}}{(2j + 1)!} \, |\xi|^{2j} . $$
Bunlar $|\xi|$'nin yalnızca çift kuvvetlerini içerir ve $|\xi|^2 = \xi_1^2 + \dots + \xi_n^2$ bir polinomdur. $|\xi| \ge 1$ için $|\xi|$'nin mertebesi en az $1$ olan her türevi sınırlıdır. Demek ki $C_t$ ve $S_t$'nin $\xi$'ye göre her türevi, $|t| \le T$ için düzgün olarak, sınırlıdır. Demek ki $C_t$ ve $S_t$ yavaş artan fonksiyonlardır ve $\mathcal{S}'(\mathbb{R}^n)$ üzerinde etki ederler.

::: theorem thm:fpde-wave (Dalga denklemi) {lean="none: Mathlib has no wave equation for tempered distributions"}
$f, g \in \mathcal{S}'(\mathbb{R}^n)$ olsun.

1. $u''(t) = \Delta u(t)$, $u(0) = f$ ve $u'(0) = g$ olan ve $u(t)$ ile $u'(t)$'nin her $[-T, T]$ aralığında sınırlı aileler olduğu yalnızca bir $u(t) \in \mathcal{S}'(\mathbb{R}^n)$, $t \in \mathbb{R}$, ailesi vardır. Bu aile $\hat u(t) = C_t \hat f + S_t \hat g$ ile verilir.
2. $f, g \in \mathcal{S}(\mathbb{R}^n)$ ise $u$, $\mathbb{R}^n \times \mathbb{R}$ üzerinde her mertebeden türevleri olan bir fonksiyondur, $u_{tt} = \Delta u$'dur ve her $t$ için $u(\cdot, t) \in \mathcal{S}(\mathbb{R}^n)$'dir.
:::

::: proof
Plan, $C_t$ ve $S_t$'yi test fonksiyonuna taşımak ve tekliği, geriye doğru işleyen bir çözümle yapılan bir testle ispatlamaktır.

Varlık. $\psi \in \mathcal{S}(\mathbb{R}^n)$ olsun. Yukarıdaki sınırlar gereğince $q_N(C_t \psi)$ ve $q_N(S_t \psi)$, $|t| \le T$ için en çok $C q_N(\psi)$'dir. $t$'ye göre Taylor formülü gereğince $C_t \psi$ ve $S_t \psi$'nin $\mathcal{S}(\mathbb{R}^n)$'de $t$'ye göre türevleri vardır; bunlar $-4\pi^2 |\xi|^2 S_t \psi$ ve $C_t \psi$'dir. Demek ki $\hat u(t)(\psi) = \hat f(C_t \psi) + \hat g(S_t \psi)$'nin ikinci türevi $\hat u(t)(-4\pi^2 |\xi|^2 \psi)$'dir ve fonksiyonun ve türevinin $t = 0$'daki değerleri $\hat f(\psi)$ ve $\hat g(\psi)$'dir. Ters dönüşüm $u$'yu verir; $u$ ve $u'$, $[-T, T]$ üzerinde sınırlıdır.

Teklik. $u$ böyle herhangi bir aile olsun, $t$'yi sabitleyin ve $\varphi_s = S_{t - s} \psi$ olsun. O zaman $\varphi_s' = -C_{t - s} \psi$ ve $\varphi_s'' = -4\pi^2 |\xi|^2 \varphi_s$'dir. @lem:fpde-product gereğince $G(s) = \hat u'(s)(\varphi_s) - \hat u(s)(\varphi_s')$ fonksiyonunun türevi $\hat u''(s)(\varphi_s) - \hat u(s)(\varphi_s'') = \hat u(s)(-4\pi^2 |\xi|^2 \varphi_s + 4\pi^2 |\xi|^2 \varphi_s) = 0$'dır. $s = t$'de $\varphi_t = 0$ ve $\varphi_t' = -\psi$'dir, dolayısıyla $G(t) = \hat u(t)(\psi)$ olur. $s = 0$'da $G(0) = \hat g(S_t \psi) + \hat f(C_t \psi)$ elde ederiz. $G(t) = G(0)$ olduğundan veriler $\hat u(t)$'yi belirler.

Madde 2. Şimdi $\hat u(\cdot, t) \in \mathcal{S}(\mathbb{R}^n)$'dir, dolayısıyla $u(\cdot, t) \in \mathcal{S}(\mathbb{R}^n)$ ve $u(x, t) = \int \hat u(\xi, t) e^{2\pi i x \cdot \xi} \, d\xi$ olur. $x$ ve $t$'ye göre bütün türevler integral altında alınabilir (@thm:mct-parameter-derivative).
:::

## Bir boyut

::: proposition prop:fpde-dalembert (d'Alembert formülü) {lean="none: Mathlib has no d'Alembert formula for the wave equation"}
$n = 1$ olsun, $f$, $\mathbb{R}$ üzerinde $C^2$ sınıfından ve $g$, $C^1$ sınıfından olsun. O zaman
$$ u(x, t) = \frac{f(x + t) + f(x - t)}{2} + \frac12 \int_{x - t}^{x + t} g(y) \, dy $$ {#eq:fpde-dalembert}
$C^2$ sınıfındandır ve $\mathbb{R}^2$ üzerinde $u_{tt} = u_{xx}$ denkleminin $u(x, 0) = f(x)$ ve $u_t(x, 0) = g(x)$ olan yegâne $C^2$ çözümüdür. $f, g \in \mathcal{S}(\mathbb{R})$ için @thm:fpde-wave teoreminin çözümüdür.
:::

::: proof
İki kez türev almak, @eq:fpde-dalembert fonksiyonunun bu verilerle bir çözüm olduğunu gösterir. $u$ herhangi bir $C^2$ çözümü ve $w = u_t + u_x$ olsun. O zaman $w_t - w_x = u_{tt} - u_{xx} = 0$'dır. Demek ki $w$, $x + t$'nin sabit olduğu doğrular üzerinde sabittir ve $h = g + f'$ ile $w(x, t) = h(x + t)$'dir. Bir $x = a + s$, $t = s$ doğrusu üzerinde $u$ fonksiyonunun $s$'ye göre türevi $w = h(a + 2s)$'dir. $a = x - t$ ile $0$'dan $t$'ye integral alırız:
$$ u(x, t) = f(x - t) + \int_0^t h(x - t + 2s) \, ds = f(x - t) + \frac12 \int_{x - t}^{x + t} \big( g(y) + f'(y) \big) \, dy . $$
Bu, @eq:fpde-dalembert formülüdür. @thm:fpde-wave teoreminin fonksiyonu da bir $C^2$ çözümüdür, dolayısıyla aynı fonksiyondur.
:::

Çarpanlar da aynı şeyi söyler: $C_t(\xi) = \frac12 (e^{2\pi i t \xi} + e^{-2\pi i t \xi})$ iki ötelemenin toplamının yarısıdır ve $t > 0$ için $S_t$, $\frac12 \mathbf{1}_{[-t, t]}$'nin dönüşümüdür. @fig:fpde-wave içindeki resim iki terimi gösteriyor.

::: figure fig:fpde-wave {fig=n8-fpde-wave width=0.95}
$t = 0$ (ince çizgi), $1$ ve $2.5$'te d'Alembert formülünün iki parçası. Solda: $f = e^{-\pi x^2}$, $g = 0$. Tümsek, her birinin yüksekliği kendisininkinin yarısı olan iki tümseğe ayrılır. Sağda: $f = 0$, $g = e^{-\pi x^2}$. Çözüm yaklaşık $\frac12$'ye yükselir ve iki cephenin arasında orada kalır.
:::

$t > 0$ için $u(x, t)$ değeri yalnızca $[x - t, x + t]$ üzerindeki verilere bağlıdır. Demek ki bir sinyal en çok $1$ hızıyla ilerler. Dalga denklemi yumuşatmaz: $g = 0$ ise ve $f$'nin yalnızca bir köşesi varsa, $u$'nun her $t \ne 0$ anında iki köşesi vardır.

## Enerji

::: proposition prop:fpde-wave-energy (Enerji sabittir) {lean="none: Mathlib has no wave equation and no conservation of energy"}
$f \in H^1(\mathbb{R}^n)$, $g \in L^2(\mathbb{R}^n)$ ve $u$, @thm:fpde-wave teoreminin çözümü olsun. O zaman her $t$ için $u(t) \in H^1(\mathbb{R}^n)$ ve $u'(t) \in L^2(\mathbb{R}^n)$'dir ve
$$ E(t) = \frac12 \int_{\mathbb{R}^n} \big( |u'(t)|^2 + |\nabla u(t)|^2 \big) \, dx $$
enerjisi $t$'ye bağlı değildir.
:::

::: proof
$a(t) = 2\pi |\xi| \, \hat u(t)$, $b(t) = \hat u'(t)$ ve $\alpha = 2\pi t |\xi|$ olsun. @eq:fpde-wave-factors gereğince şu geçerlidir:
$$ a(t) = \cos \alpha \; a(0) + \sin \alpha \; b(0) , \qquad b(t) = -\sin \alpha \; a(0) + \cos \alpha \; b(0) . $$
Burada $a(0) = 2\pi|\xi| \hat f$ ve $b(0) = \hat g$, $L^2(\mathbb{R}^n)$'dedir, dolayısıyla $a(t)$ ve $b(t)$ de öyledir. $|C_t| \le 1$ ve $|S_t| \le |t|$ olduğundan $\hat u(t) \in L^2(\mathbb{R}^n)$'dir. Matris bir dönmedir, dolayısıyla hemen her $\xi$'de $|a(t)|^2 + |b(t)|^2 = |a(0)|^2 + |b(0)|^2$ olur. Plancherel teoremi gereğince $\int |\nabla u(t)|^2 = \int |a(t)|^2$ ve $\int |u'(t)|^2 = \int |b(t)|^2$'dir. $\xi$ üzerinden integral alırız.
:::

## Üç boyut

$n = 3$ için $M_t h(x)$, $h$'nin $|y - x| = t$ küresi üzerindeki ortalaması olsun. $f$, $C^3$ sınıfından ve $g$, $C^2$ sınıfından ise, $t > 0$ için çözüm Kirchhoff formülüyle verilir:
$$ u(x, t) = \frac{\partial}{\partial t} \big( t \, M_t f(x) \big) + t \, M_t g(x) . $$ {#eq:fpde-kirchhoff}
Onu burada yalnızca ifade ederiz [@kirchhoff1883], [@evans2010, Kısım 2.4.1]. @exr:fpde-kirchhoff onu $\mathcal{S}(\mathbb{R}^3)$'teki veriler için çıkarır, N9 ise ifade edildiği biçimiyle, küreler üzerinden ortalamalarla ispatlar.

$f$ ve $g$, $0$ çevresinde $r$ yarıçaplı yuvarın dışında sıfır olsun. $x$ çevresinde $t$ yarıçaplı küre bu yuvarla ancak $t - r \le |x| \le t + r$ ise kesişir. Demek ki bu kabuğun dışında $u(x, t) = 0$'dır (@fig:fpde-light-cone). Bu, *keskin cephedir*: $x$'teki bir dinleyici kısa bir sesi kısa bir ses olarak duyar.

::: figure fig:fpde-light-cone {fig=n8-fpde-light-cone width=0.75}
$\mathbb{R}^3$'te, $r = \frac12$ yarıçaplı yuvardaki verilerden çıkan dalgalar, $x_2 = x_3 = 0$ kesiti üzerinde. Çözüm yalnızca gölgeli $t - r \le |x| \le t + r$ kümesinde sıfırdan farklı olabilir. Kesikli doğrular $|x| = t$'dir. $x_1 = 2$'deki bir dinleyici dalgayı $t = 1.5$'ten $t = 2.5$'e kadar duyar.
:::

Cephenin keskin olmadığı boyutlar da vardır. $n = 1$ için @eq:fpde-dalembert formülünün hız terimi, @fig:fpde-wave içindeki resmin sağındaki gibi, cephenin arkasında $\frac12 \int g$ değerini bırakır. $n = 2$ için çözüm, bütün $|y - x| \le t$ diskindeki verileri kullanır ve bir zar üzerindeki dalga arkasında bir kuyruk bırakır. Her boyutta hız en çok $1$'dir. Bu olguları $n \ge 2$ için yalnızca ifade ederiz ve N9 onları ispatlar.

::: algorithm alg:fpde-wave (İki çarpanla dalga denklemi)
1. girdi: @alg:fpde-heat içindeki gibi $[-\frac L2, \frac L2)$ üzerinde $f_j$ ve $g_j$ örnekleri ve bir $t$ zamanı
2. $c, d \leftarrow$ $f$ ve $g$'nin hızlı dönüşümleri
3. $\xi$ frekanslı her $k$ için: $w \leftarrow 2\pi|\xi|$; $w > 0$ ise $s \leftarrow \sin(wt)/w$, değilse $s \leftarrow t$; $c_k \leftarrow \cos(wt) \, c_k + s \, d_k$
4. $c$'nin hızlı ters dönüşümünü döndürün
:::

```go file=examples/N8/pde/pde.go region=wave
c, d := Forward(f), Forward(g)
for k := range c {
    w := 2 * math.Pi * math.Abs(Freq(k, len(c), length))
    s := t
    if w > 0 {
        s = math.Sin(w*t) / w
    }
    c[k] = complex(math.Cos(w*t), 0)*c[k] + complex(s, 0)*d[k]
}
u := Backward(c)
```

Komşu bir kopyadan hiçbir dalga gelmediği sürece yanıt doğrudur. Herhangi bir $t$ anına bir adımda ulaşılır.

::: check chk:fpde-wave
1. $n = 1$, $f = 0$ ve $g$, $[-1, 1]$'in gösterge fonksiyonu olsun. $t > 0$ için $u(0, t)$'yi bulun.
2. Paydası olmadan $\sin(2\pi t|\xi|)$ neden yavaş artan bir fonksiyon değildir?
3. $f \in L^2(\mathbb{R}^n)$ ve $g = 0$ olsun. $\lVert u(t) \rVert_2 \le \lVert f \rVert_2$ olduğunu gösterin. Eşitlik var mıdır?
:::
