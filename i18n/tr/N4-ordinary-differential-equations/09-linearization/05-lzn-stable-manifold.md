---
title: Kararlı ve kararsız manifoldlar
source: content/N4-ordinary-differential-equations/09-linearization/05-lzn-stable-manifold.md
source_hash: "1de52be1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hartman-Grobman teoremi, çözümleri hiperbolik bir denge noktasına yakınsayan noktaların $E^s$'nin topolojik bir kopyasını oluşturduğunu söyler. Bu kısım daha fazlasını ispatlar: bu noktalar pürüzsüz bir yüzey, yani $E^s$ üzerinde tanımlı pürüzsüz bir fonksiyonun grafiği oluşturur ve bu yüzey denge noktasında $E^s$'ye teğettir. Bu kararlı ve kararsız manifoldlar faz portresini düzenler. Rekabet örneğinde iki sonucu birbirinden ayırırlar ve Bölüm 1'deki Runge-Kutta yöntemiyle hesaplanabilirler.

## Kararlı kümeler

::: definition def:lzn-stable-set (Kararlı ve kararsız kümeler)
$\mathbf{p}$, @eq:lzn-system denkleminin bir denge noktası olsun. $\mathbf{p}$ noktasının **kararlı küme**si (stable set) $W^s(\mathbf{p})$, çözümü her $t \ge 0$ için var olan ve $t \to \infty$ iken $\varphi_t(\boldsymbol{\xi}) \to \mathbf{p}$ sağlayan $\boldsymbol{\xi} \in W$ noktalarının kümesidir. Aynı biçimde $t \le 0$ ve $t \to -\infty$ ile tanımlanan $W^u(\mathbf{p})$ kümesine **kararsız küme** (unstable set) denir. $\mathbf{p}$ noktasının bir $U$ komşuluğu için *yerel kararlı küme* $W^s_U(\mathbf{p})$, her $t \ge 0$ için $\varphi_t(\boldsymbol{\xi}) \in U$ olan $\boldsymbol{\xi} \in U$ noktalarının kümesidir.
:::

::: lean def:lzn-stable-set
:::

Her iki küme de değişmezdir: $\boldsymbol{\xi}$ ile birlikte onun bütün yörüngesini içerirler. $A$ hiperbolik olmak üzere $\mathbf{y}' = A\mathbf{y}$ doğrusal sistemi için $\mathbf{0}$ noktasının kararlı kümesi $E^s$, kararsız kümesi $E^u$'dur. Bir çukur için $W^s(\mathbf{p})$, @thm:lzn-attracting gereğince açık bir küme olan çekim havzasıdır. Bir eyer için ince bir kümedir. @eq:lzn-quadratic-saddle için bu küme $y = -x^2/3$ parabolüdür, kararsız küme ise $y$-eksenidir.

::: theorem thm:lzn-stable-manifold (Kararlı manifold teoremi)
$\mathbf{f}$, $W \subseteq \mathbb{R}^n$ açık kümesi üzerinde $C^k$ sınıfından olsun, $k \ge 1$. $\mathbf{p}$, $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ denkleminin hiperbolik bir denge noktası olsun ve $A = D\mathbf{f}(\mathbf{p})$ matrisinin kararlı ve kararsız alt uzayları $E^s$ ve $E^u$ olsun. $\mathbf{p}$ noktasının bir $U$ komşuluğu, $E^s$ içinde $\mathbf{0}$ noktasının bir $B$ komşuluğu ve $\boldsymbol{\psi}(\mathbf{0}) = \mathbf{0}$, $D\boldsymbol{\psi}(\mathbf{0}) = 0$ olan $C^k$ sınıfından bir $\boldsymbol{\psi} \colon B \to E^u$ dönüşümü vardır ve şu eşitlik geçerlidir:
$$ W^s_U(\mathbf{p}) = \{ \mathbf{p} + \mathbf{u} + \boldsymbol{\psi}(\mathbf{u}) : \mathbf{u} \in B \} . $$
Bu kümeden başlayan bütün çözümler $\mathbf{p}$ noktasına üstel hızla yakınsar ve $W^s(\mathbf{p})$, $t \ge 0$ için $\varphi_{-t}\big(W^s_U(\mathbf{p})\big)$ kümelerinin birleşimidir. Aynısı $W^u_U(\mathbf{p})$ için de geçerlidir; bu kez dönüşüm $E^u$ içinde $\mathbf{0}$ noktasının bir komşuluğundan $E^s$'ye gider.
:::

$W^s_U(\mathbf{p})$ kümesine $\mathbf{p}$ noktasının **yerel kararlı manifold**u (local stable manifold), $W^s(\mathbf{p})$ kümesine ise **kararlı manifold**u (stable manifold) denir. Aynı biçimde $W^u(\mathbf{p})$ kümesine onun **kararsız manifold**u (unstable manifold) denir. Yerel kararlı manifold, $E^s$ üzerinde bir grafiktir, boyutu $E^s$'nin boyutuna eşittir ve $D\boldsymbol{\psi}(\mathbf{0}) = 0$ olduğundan $\mathbf{p}$ noktasında $E^s$'ye teğettir. Global kararlı manifold, @fig:lzn-stable-manifold içindeki gibi faz uzayında katlanıp dolanabilir. Teoremin son ifadesi şu nedenle geçerlidir: $\mathbf{p}$ noktasına yakınsayan bir çözüm $U$ kümesine girer ve belli bir zamandan sonra içinde kalır.

## Düzlemdeki eyer

Teoremi, düzlemde bir eyer için, doğrusal kısmın köşegen olduğu ve doğrusal olmayan kısmın küçük bir global Lipschitz sabitine sahip olduğu koordinatlarda ispatlıyoruz. Genel durum aynı çizgiyi izler; yalnızca iki eksenin yerine $E^s$ ve $E^u$, mutlak değerlerin yerine de @lem:lzn-adapted içindeki uyarlanmış normlar gelir [@teschl2012, Kısım 9.2]. Düzlemde $\mathbf{z} = (x, y)$ için maksimum normu $|\mathbf{z}| = \max(|x|, |y|)$ kullanırız.

::: proposition prop:lzn-planar-saddle (Düzlemdeki bir eyerin kararlı manifoldu)
$\lambda, \mu > 0$ olsun ve şu sistemi ele alın:
$$ x' = -\lambda x + g(x, y) , \qquad y' = \mu y + h(x, y) , $$ {#eq:lzn-planar-saddle}
Burada $g$ ve $h$, $\mathbf{0}$ noktasında sıfır olur ve her $\mathbf{z}, \mathbf{w} \in \mathbb{R}^2$ için $|g(\mathbf{z}) - g(\mathbf{w})| \le L |\mathbf{z} - \mathbf{w}|$ ve $|h(\mathbf{z}) - h(\mathbf{w})| \le L |\mathbf{z} - \mathbf{w}|$ sağlar; ayrıca $4L \le \min(\lambda, \mu)$ olur. O zaman $\psi(0) = 0$ ve $|\psi(\xi) - \psi(\eta)| \le \frac13 |\xi - \eta|$ olan bir $\psi \colon \mathbb{R} \to \mathbb{R}$ fonksiyonu vardır ve şunlar geçerlidir:

1. $(\xi, \zeta)$ noktasından geçen çözüm ancak ve ancak $\zeta = \psi(\xi)$ ise $t \ge 0$ için sınırlıdır.
2. Bu çözümler $t \ge 0$ için $|\mathbf{z}(t)| \le 2 |\xi| e^{-\lambda t / 2}$ eşitsizliğini sağlar.
3. $h$, $Dh(\mathbf{0}) = 0$ olacak biçimde $C^1$ sınıfındansa $\psi$, $0$ noktasında türevlenebilirdir ve $\psi'(0) = 0$ olur.

Yani $\mathbf{0}$ noktasının kararlı kümesi $\psi$'nin grafiğidir.
:::

::: proof
@eq:lzn-planar-saddle denkleminin sağ tarafı global olarak Lipschitz'tir, bu yüzden en çok doğrusal büyür ve @prop:exu-linear-growth gereğince bütün çözümler her $t$ için vardır. $X$, $\mathbf{z} \colon [0, \infty) \to \mathbb{R}^2$ sınırlı sürekli dönüşümlerinin $\lVert \mathbf{z} \rVert = \sup_{t \ge 0} |\mathbf{z}(t)|$ normuyla oluşturduğu uzay olsun. Bu uzay tamdır: @thm:cmpl-bounded-functions gereğince sınırlı fonksiyonlar tam bir uzay oluşturur ve sürekli fonksiyonların düzgün limiti süreklidir.

*Sınırlı çözümler sabit noktalardır.* $\mathbf{z} = (x, y)$, $t \ge 0$ için sınırlı ve $x(0) = \xi$ olan bir çözüm olsun; $g(\mathbf{z}(s))$ ve $h(\mathbf{z}(s))$ yerine $g(s)$ ve $h(s)$ yazalım. $|h(\mathbf{z})| \le L|\mathbf{z}|$ olduğundan bunlar sınırlıdır. Sabitlerin değişimi (@thm:lsys-variation-constants) şunu verir:
$$ x(t) = e^{-\lambda t} \xi + \int_0^t e^{-\lambda(t - s)} g(s) \, ds , \qquad y(t) = e^{\mu t} \Big( y(0) + \int_0^t e^{-\mu s} h(s) \, ds \Big) . $$
$\int_0^\infty e^{-\mu s} h(s) \, ds$ integrali yakınsar. $y$ sınırlı ve $e^{\mu t} \to \infty$ olduğundan parantez $0$'a yakınsar; dolayısıyla $y(0) = -\int_0^\infty e^{-\mu s} h(s) \, ds$ olur ve şu eşitlik elde edilir:
$$ y(t) = -\int_t^\infty e^{-\mu(s - t)} h(s) \, ds . $$
Böylece $\mathbf{z}$, $X$ üzerinde şöyle tanımlanan $T_\xi$ operatörünün bir sabit noktasıdır:
$$ T_\xi(\mathbf{z})(t) = \Big( e^{-\lambda t} \xi + \int_0^t e^{-\lambda(t - s)} g(\mathbf{z}(s)) \, ds , \; -\int_t^\infty e^{-\mu(s - t)} h(\mathbf{z}(s)) \, ds \Big) . $$ {#eq:lzn-saddle-operator}
Tersine, $T_\xi$'nin bir sabit noktası türevlenebilirdir, iki integralin türevi alınınca görüldüğü gibi @eq:lzn-planar-saddle denklemini çözer ve $X$ içinde olduğu için sınırlıdır.

*$T_\xi$ bir büzülme dönüşümüdür.* $\mathbf{z} \in X$ için $T_\xi(\mathbf{z})$'nin iki bileşeni süreklidir ve sırasıyla $|\xi| + \frac{L}{\lambda} \lVert \mathbf{z} \rVert$ ve $\frac{L}{\mu} \lVert \mathbf{z} \rVert$ ile sınırlıdır, bu yüzden $T_\xi$, $X$'i $X$'e götürür. $\mathbf{z}, \mathbf{w} \in X$ için şu eşitsizlik geçerlidir:
$$ \Big| \int_0^t e^{-\lambda(t - s)} \big( g(\mathbf{z}(s)) - g(\mathbf{w}(s)) \big) ds \Big| \le L \lVert \mathbf{z} - \mathbf{w} \rVert \int_0^t e^{-\lambda(t - s)} ds \le \frac{L}{\lambda} \lVert \mathbf{z} - \mathbf{w} \rVert , $$
ve aynı biçimde ikinci bileşenler en çok $\frac{L}{\mu} \lVert \mathbf{z} - \mathbf{w} \rVert$ kadar farklıdır. Böylece $\lVert T_\xi(\mathbf{z}) - T_\xi(\mathbf{w}) \rVert \le \frac14 \lVert \mathbf{z} - \mathbf{w} \rVert$ bulunur. @thm:cmap-banach gereğince $T_\xi$'nin tek bir sabit noktası $\mathbf{z}_\xi$ vardır. Demek ki $x(0) = \xi$ olan tek bir sınırlı çözüm vardır ve bu çözüm $(\xi, \psi(\xi))$ noktasından başlar; burada $\psi(\xi)$ şudur:
$$ \psi(\xi) = -\int_0^\infty e^{-\mu s} h(\mathbf{z}_\xi(s)) \, ds . $$
Bu, 1. maddeyi ispatlar. $T_0(\mathbf{0}) = \mathbf{0}$ olduğundan $\mathbf{z}_0 = \mathbf{0}$ ve $\psi(0) = 0$ olur.

*Lipschitz sınırı.* $T_\xi$ ve $T_\eta$ operatörleri yalnızca $e^{-\lambda t} \xi$ teriminde farklıdır, bu yüzden şu eşitsizlik geçerlidir:
$$ \lVert \mathbf{z}_\xi - \mathbf{z}_\eta \rVert \le \lVert T_\xi(\mathbf{z}_\xi) - T_\xi(\mathbf{z}_\eta) \rVert + \lVert T_\xi(\mathbf{z}_\eta) - T_\eta(\mathbf{z}_\eta) \rVert \le \tfrac14 \lVert \mathbf{z}_\xi - \mathbf{z}_\eta \rVert + |\xi - \eta| , $$
ve dolayısıyla $\lVert \mathbf{z}_\xi - \mathbf{z}_\eta \rVert \le \frac43 |\xi - \eta|$ olur. O zaman $|\psi(\xi) - \psi(\eta)| \le \frac{L}{\mu} \cdot \frac43 |\xi - \eta| \le \frac13 |\xi - \eta|$ bulunur.

*Azalma.* $\alpha = \lambda / 2$ olsun ve $X_\alpha$, $\lVert \mathbf{z} \rVert_\alpha = \sup_{t \ge 0} e^{\alpha t} |\mathbf{z}(t)| < \infty$ olan sürekli $\mathbf{z}$ dönüşümlerinin uzayı olsun. Bu, @def:cmap-weighted-norm içindeki gibi bir ağırlıklı sup normudur, ancak ağırlık büyür. Uzay, $X$ ile aynı nedenle tamdır ve $X_\alpha \subseteq X$ olur. $\mathbf{z}, \mathbf{w} \in X_\alpha$ için şu eşitsizlikler geçerlidir:
$$ e^{\alpha t} \int_0^t e^{-\lambda(t - s)} L |\mathbf{z}(s) - \mathbf{w}(s)| \, ds \le L \lVert \mathbf{z} - \mathbf{w} \rVert_\alpha \int_0^t e^{-(\lambda - \alpha)(t - s)} ds \le \frac{2L}{\lambda} \lVert \mathbf{z} - \mathbf{w} \rVert_\alpha , $$
$$ e^{\alpha t} \int_t^\infty e^{-\mu(s - t)} L |\mathbf{z}(s) - \mathbf{w}(s)| \, ds \le L \lVert \mathbf{z} - \mathbf{w} \rVert_\alpha \int_t^\infty e^{-(\mu + \alpha)(s - t)} ds \le \frac{L}{\mu} \lVert \mathbf{z} - \mathbf{w} \rVert_\alpha , $$
ve $e^{\alpha t} e^{-\lambda t} |\xi| \le |\xi|$ olur. Böylece $T_\xi$, $X_\alpha$'yı kendisine götürür ve orada $\frac12$ sabitiyle bir büzülme dönüşümüdür. $X_\alpha$ içindeki sabit noktası $X$ içinde de bir sabit noktadır, dolayısıyla $\mathbf{z}_\xi$'dir. $\lVert \mathbf{z}_\xi \rVert_\alpha \le |\xi| + \frac12 \lVert \mathbf{z}_\xi \rVert_\alpha$ eşitsizliğinden $\lVert \mathbf{z}_\xi \rVert_\alpha \le 2|\xi|$ elde ederiz; bu da 2. maddedir.

*Teğetlik.* $\eta(r)$, $|\mathbf{w}| \le r$ için $Dh(\mathbf{w})$'nin en büyük normu olsun. O zaman $r \to 0$ iken $\eta(r) \to 0$ olur ve ortalama değer eşitsizliği gereğince $|\mathbf{w}| \le r$ için $|h(\mathbf{w})| \le \eta(r) |\mathbf{w}|$ olur. 2. madde gereğince her $s \ge 0$ için $|\mathbf{z}_\xi(s)| \le 2|\xi|$ olduğundan şu eşitsizlik elde edilir:
$$ |\psi(\xi)| \le \int_0^\infty e^{-\mu s} \eta(2|\xi|) \, 2|\xi| \, ds = \frac{2 \eta(2|\xi|)}{\mu} |\xi| , $$
ve bu ifade $o(|\xi|)$ olur. Bu da 3. maddedir.
:::

@thm:lzn-stable-manifold teoreminin düzlemdeki bir eyerde yerel ifadesi için sistemi $\mathbf{p}$ civarında özvektörlerin koordinatlarında yazın. Sistem o zaman $g$ ve $h$, $C^1$ sınıfından olmak üzere @eq:lzn-planar-saddle biçimini alır. Türevleri $\mathbf{0}$ noktasında sıfır olur, bu yüzden $g$ ve $h$'nin küçük bir $|\mathbf{z}| \le r$ karesi üzerindeki Lipschitz sabiti küçüktür. $g$ yerine $g \circ \boldsymbol{\pi}$, $h$ yerine $h \circ \boldsymbol{\pi}$ yazın. Burada $\boldsymbol{\pi}$, kare üzerine radyal izdüşümdür: $|\mathbf{z}| \le r$ için $\boldsymbol{\pi}(\mathbf{z}) = \mathbf{z}$, aksi hâlde $\boldsymbol{\pi}(\mathbf{z}) = r\mathbf{z}/|\mathbf{z}|$. İzdüşümün Lipschitz sabiti $2$'dir, bu yüzden küçük $r$ için yeni sistem önermenin varsayımlarını sağlar ve kare üzerinde eskisiyle aynıdır. $t \ge 0$ için açık karenin içinde kalan bir çözüm yeni sistemin sınırlı bir çözümüdür, dolayısıyla $\psi$'nin grafiğinden başlar. Tersine, 2. madde gereğince grafikten $|\xi| < r/2$ ile başlayan bir çözüm karenin içinde kalır ve $\mathbf{0}$ noktasına yakınsar.

## Limit olarak kararlı manifoldlar

İspattaki büzülmenin bir resmi vardır. $W^s$ için ilk tahmin olan $E^s$ doğrusuyla başlayın ve onu akışla zamanda geriye doğru kaydırın. $t$ süresi sonra $E^s$'ye ulaşan bir nokta kararlı manifoldun yakınındadır, çünkü $E^s$, $\mathbf{p}$ civarında ona yakındır ve geriye doğru akış noktaları $W^s$'ye doğru, $W^u$'dan uzağa çeker. Bu yüzden $t \to \infty$ iken $\varphi_{-t}(E^s)$ eğrileri $\mathbf{p}$ civarında $W^s$'ye yakınsar. @eq:lzn-quadratic-saddle için @sec:lzn-hartman-grobman kısmındaki çözüm formülü bunları açıkça verir: $\varphi_t(x, y)$ noktası $x$-ekseni üzerinde olan noktalar şu koşulu sağlar:
$$ y = -\frac{x^2}{3} \big( 1 - e^{-3t} \big) , $$
ve bu eğriler, @fig:lzn-graph-transform içindeki resimde görüldüğü gibi $y = -x^2/3$ parabolüne yakınsar.

::: figure fig:lzn-graph-transform {fig=n4-lzn-graph-transform width=0.62}
$T = 0.3$ ve $k = 0, \dots, 4$ için @eq:lzn-quadratic-saddle denkleminin $\Gamma_k = \varphi_{-kT}(E^s)$ eğrileri; $x$-ekseni olan $\Gamma_0 = E^s$ ile başlar. Kararlı manifold $y = -x^2/3$ eğrisine (vurgu renginde) yaklaşırlar.
:::

## Manifoldların hesaplanması

Kararsız manifold için resim daha da basittir. $E^u$ üzerinde $\mathbf{p}$ yakınındaki noktalar $W^u$'ya yakındır ve ileri akış noktaları $W^u$'ya doğru çeker. Bu yüzden, pozitif özdeğerin bir birim özvektörü $\mathbf{v}$ ve küçük bir $\varepsilon$ için $\mathbf{p} + \varepsilon \mathbf{v}$ noktasından başlayan çözüm, $W^u$'nun bir kolunun yakınından geçer. Hatası başlangıçta teğetlik nedeniyle yaklaşık $\varepsilon^2$ kadardır ve komşu çözümler $W^u$'ya yaklaştığı için büyümez. Kararlı manifold, ters sistem $\mathbf{x}' = -\mathbf{f}(\mathbf{x})$ için kararsız manifolddur, bu yüzden aynı yöntem geriye doğru zamanda onu verir.

::: algorithm alg:lzn-unstable-manifold (Düzlemdeki bir eyerin manifoldlarının kolları)
1. girdi: $\mathbf{f}$ alanı, $\mathbf{p}$ eyeri, küçük bir $\varepsilon > 0$, bir $h$ adımı, bir $n$ adım sayısı ve bir $r$ yarıçapı
2. $\mathbf{f}$'nin $\mathbf{p}$ noktasındaki Jacobi matrisi $A$'yı merkezî farklarla hesaplayın ve $\det A < 0$ değilse başarısızlıkla durun
3. $A$'nın $\lambda_s < 0 < \lambda_u$ özdeğerlerini ve $\mathbf{v}_s$ ile $\mathbf{v}_u$ birim özvektörlerini hesaplayın
4. $\sigma = 1$ ile $\mathbf{v} = \pm \mathbf{v}_u$ ve $\sigma = -1$ ile $\mathbf{v} = \pm \mathbf{v}_s$ değerlerinin her biri için:
5. $\quad$ $\mathbf{z}_0 = \mathbf{p} + \varepsilon \mathbf{v}$ olsun
6. $\quad$ $i = 0, \dots, n - 1$ için: $\mathbf{z}_{i+1}$'i, $\sigma \mathbf{f}$ alanı için $h$ adımıyla @alg:foe-rk4 algoritmasının bir adımıyla hesaplayın ve $|\mathbf{z}_{i+1} - \mathbf{p}| > r$ olunca kolu durdurun
7. $\quad$ $\mathbf{z}_0, \mathbf{z}_1, \dots$ noktalarını bir kol olarak döndürün
:::

Bu cildin Go paketi `manifold`, yöntemi `Manifolds` fonksiyonu olarak içerir. Bu fonksiyon adım 2 ve 3 için `Jacobian` ve `Saddle` fonksiyonlarını, her kol için de `Branch` fonksiyonunu çağırır. Adım 5 ile 7 arası, Bölüm 1'deki Runge-Kutta adımı `rk.RK4` ile yazılmış şu `Branch` satırlarıdır.

```go file=examples/N4/manifold/manifold.go region=unstable-manifold
s := 1.0
if backward {
    s = -1
}
field := func(_ float64, z []float64) []float64 {
    u, w := f(z[0], z[1])
    return []float64{s * u, s * w}
}
z := []float64{p[0] + eps*v[0], p[1] + eps*v[1]}
pts := [][2]float64{{z[0], z[1]}}
for i := 0; i < n; i++ {
    z = rk.RK4(field, 0, z, h)
    pts = append(pts, [2]float64{z[0], z[1]})
    if math.Hypot(z[0]-p[0], z[1]-p[1]) > r {
        break
    }
}
return pts
```

Paketin testleri yöntemi, yanıtın bilindiği iki sistemde kontrol eder. @eq:lzn-quadratic-saddle için hesaplanan kararsız kollar $y$-ekseni üzerinde, kararlı kollar $y = -x^2/3$ parabolü üzerinde, $10^{-8}$ hassasiyetle durur. $x' = y$, $y' = x - x^3$ için $H = \frac12 y^2 - \frac12 x^2 + \frac14 x^4$ fonksiyonu çözümler boyunca sabittir ve $\mathbf{0}$ eyerinin sağ kararsız kolu $H = 0$ eğrisidir. Bu kol $x = \sqrt 2$ noktasına kadar gider ve eyere geri döner. Testler kol boyunca $H = 0$ olduğunu $10^{-9}$ hassasiyetle, en büyük $x$ değerini $10^{-4}$ hassasiyetle ve geri dönüşü $10^{-3}$ hassasiyetle doğrular. Bir eyerden çıkıp ona geri dönen böyle bir yörünge, bir homoklinik yörüngedir. Sistemdeki küçük değişikliklerde bozulur ve sonraki örnek bunun nasıl olduğunu gösterir.

Küçük bir sönümle gerçekten bozulur. @fig:lzn-stable-manifold içindeki resim, şu sönümlü Duffing denkleminin eyerinin manifoldlarını gösteriyor:
$$ x' = y , \qquad y' = x - x^3 - \tfrac14 y . $$ {#eq:lzn-duffing}
Şimdi $H' = -\frac14 y^2 \le 0$ olur. Kararsız manifoldun iki kolu $(\pm 1, 0)$ çukurlarına doğru spiral çizer. Kararlı manifoldun iki kolu uzaklardan gelir ve bu çukurların arasında dolanır. Düzlemi, çukurların birbirinin etrafında dolanan iki çekim havzasına ayırırlar.

::: figure fig:lzn-stable-manifold {fig=n4-lzn-stable-manifold width=0.7}
$[-2, 2] \times [-1.5, 1.5]$ kutusunda sönümlü Duffing denklemi @eq:lzn-duffing, @alg:lzn-unstable-manifold ile hesaplanmıştır. $\mathbf{0}$ eyerinin kararlı manifoldu (düz, vurgu renginde) ve kararsız manifoldu (kesikli, vurgu renginde) orada özvektör doğrularına (soluk kesikli) teğettir. Kararsız kollar $(\pm 1, 0)$ çukurlarına doğru spiral çizer. Kutunun kenarlarından başlayan siyah yörüngeler, kararlı manifoldun iki yanında, çukurlardan birinde ya da ötekinde biter.
:::

Rekabet örneğinde $(1, 1)$ eyerinin kararlı manifoldu, @fig:lzn-competition içinde $(3, 0)$ noktasında biten yörüngeleri $(0, 2)$ noktasında bitenlerden ayıran eğridir. Kararsız manifoldu iki yörüngeden oluşur, her düğüme bir tane.

::: check chk:lzn-stable-manifold
1. $x' = -x$, $y' = -2y$ için orijinin kararlı ve kararsız kümeleri nelerdir?
2. $x' = -x$, $y' = y + x^2$ için hangi çözümler $t \ge 0$ için sınırlıdır?
3. @alg:lzn-unstable-manifold içinde kararlı kollar neden $-\mathbf{f}$ alanını kullanır?
:::
