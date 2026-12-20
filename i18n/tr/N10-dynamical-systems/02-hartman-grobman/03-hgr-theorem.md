---
title: Dönüşümler için Hartman-Grobman teoremi
source: content/N10-dynamical-systems/02-hartman-grobman/03-hgr-theorem.md
source_hash: "d77d7f05"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir eyerin yakınında bir dönüşümün yörüngeleri, @fig:hgr-opening içindeki gibi, doğrusal kısmının yörüngelerinden uzağa kıvrılır ama örüntü aynı kalır. Bu kısım, bir homeomorfizmanın bir örüntüyü ötekine taşıdığını ispatlar. İspat, Pugh'un kısa akıl yürütmesini izler [@pugh1969]. Bütün $\mathbb{R}^n$ üzerinde tanımlı ve doğrusal bir dönüşümden küçük, sınırlı bir terimle ayrılan dönüşümlerle çalışır ve eşleniklik dönüşümünü bir büzülme dönüşümünün sabit noktası olarak bulur.

::: theorem thm:hgr-hartman-grobman (Dönüşümler için Hartman-Grobman teoremi)
$f$, $\mathbb{R}^n$'nin bir açık kümesinden $\mathbb{R}^n$'ye giden, hiperbolik bir $p$ sabit noktası olan bir $C^1$ dönüşümü olsun ve $A = Df(p)$ olsun. $p$'nin bir $U$ ve $0$'ın bir $V$ açık komşuluğu ile $h(p) = 0$ olan ve şu eşitliği sağlayan bir $h \colon U \to V$ homeomorfizması vardır:
$$ h(f(x)) = A \, h(x) \qquad \text{şu koşulu sağlayan her } x \in U \text{ için: } f(x) \in U . $$ {#eq:hgr-conjugacy}
:::

İspatın dört adımı vardır. Önce $f$'yi, bütün $\mathbb{R}^n$ üzerinde $A$'nın küçük bir pertürbasyonu olacak biçimde keseriz. İkinci olarak $h = I + u$ yazarız ve @eq:hgr-conjugacy denklemini bir Banach uzayında $u$ için bir sabit nokta denklemine çeviririz. Üçüncü olarak onu bir büzülme dönüşümüyle çözeriz. Dördüncü olarak çözümün tekliğinden $h$'nin bir homeomorfizma olduğunu gösteririz.

## Adım 1: kesme

$p$'yi $0$'a taşırız ve $f(x) = Ax + F(x)$ yazarız; burada $F(0) = 0$ ve $DF(0) = 0$. $[0, \infty)$ üzerinde şu $\chi$ fonksiyonunu sabitleyelim: $s \le 1$ için $\chi(s) = 1$, $s \ge 2$ için $\chi(s) = 0$ ve arada $\chi(s) = 1 - 3(s - 1)^2 + 2(s - 1)^3$. Bu fonksiyon $C^1$ sınıfındandır ve $|\chi'| \le \frac32$ olur.

::: proposition prop:hgr-cutoff (Kesme)
Her $\delta > 0$ için aşağıdaki özelliği taşıyan bir $r > 0$ vardır. $\tilde F(x) = \chi(\lVert x \rVert_2 / r) F(x)$ olsun ve $2r$ yarıçaplı yuvarın dışında $0$ ile genişletilsin. O zaman $\tilde F$, $r$ yarıçaplı yuvar üzerinde $F$'ye eşittir, $\tilde F(0) = 0$ olur ve $\tilde F$, $\mathbb{R}^n$ üzerinde sınırlıdır ve Lipschitz sabiti $\delta$'dır.
:::

::: proof
Burada Öklid normu $\lVert \cdot \rVert_2$'yi kullanırız. $\eta(r) = \sup \{ \lVert DF(x) \rVert : \lVert x \rVert_2 \le 2r \}$ olsun. $DF$ sürekli ve $DF(0) = 0$ olduğundan $r \to 0$ iken $\eta(r) \to 0$ olur. $2r$ yarıçaplı yuvar üzerinde ortalama değer eşitsizliği $\lVert F(x) \rVert_2 \le \eta(r) \lVert x \rVert_2 \le 2r \, \eta(r)$ verir. Çarpım kuralı gereğince, $0 < \lVert x \rVert_2 < 2r$ için şu eşitsizlik geçerlidir:
$$ \lVert D\tilde F(x) \rVert \le \frac{|\chi'|}{r} \lVert F(x) \rVert_2 + \chi \, \lVert DF(x) \rVert \le \frac{3}{2r} \cdot 2r \, \eta(r) + \eta(r) = 4 \eta(r) , $$
ve dışarıda $D\tilde F = 0$ olur. Yani $\tilde F$ bir $C^1$ dönüşümüdür ve her yerde $\lVert D\tilde F \rVert \le 4 \eta(r)$ olur. Ortalama değer eşitsizliği Lipschitz sabitini $4 \eta(r)$ olarak verir. $4 \eta(r) \le \delta$ olacak şekilde $r$'yi seçin. $\lVert \tilde F \rVert_2 \le 2r \eta(r)$ sınırı her yerde geçerlidir.
:::

$\tilde f = A + \tilde F$ dönüşümü $0$ yakınında $f$ ile, uzakta $A$ ile aynıdır (@fig:hgr-cutoff). Başka bir norm Lipschitz sabitini en çok sabit bir çarpanla değiştirir, bu yüzden Lipschitz sabiti $\delta$'yı $A$'nın uyarlanmış normunda isteyebiliriz.

::: figure fig:hgr-cutoff {fig=n10-hgr-cutoff panels=2 width=1.0}
(a) $\chi$ kesme fonksiyonu. (b) $f(x, y) = (x/2, 2y + x^2)$ dönüşümü için $f(x, 0) = (x/2, x^2)$ değerinin ikinci koordinatı ve $r = 0.5$ ile kesilmiş $\tilde f$ dönüşümünün ikinci koordinatı. $\tilde f$, $|x| \le 0.5$ için $f$ ile, $|x| \ge 1$ için doğrusal kısım ile aynıdır.
:::

## Adım 2: eşleniklik için denklem

Bundan sonra $A$ hiperboliktir, $\lVert \cdot \rVert$, @thm:hgr-adapted-norm içindeki $\lambda < 1$ sabitiyle uyarlanmış bir normdur ve $x_s$ ile $x_u$, $x$'in $E^s$ ve $E^u$ içindeki parçalarıdır. $C_b$, $\lVert u \rVert_\infty = \sup_x \lVert u(x) \rVert$ normuyla, $u \colon \mathbb{R}^n \to \mathbb{R}^n$ sınırlı sürekli dönüşümlerin uzayı olsun. Her koordinata uygulanan @thm:nsp-ck-banach gereğince bu bir Banach uzayıdır.

::: lemma lem:hgr-perturbation-homeomorphism (Küçük pertürbasyonlar homeomorfizmadır)
$F \colon \mathbb{R}^n \to \mathbb{R}^n$ dönüşümünün Lipschitz sabiti $\delta$ olsun ve $\delta \lVert A^{-1} \rVert < 1$ olsun. O zaman $f = A + F$, $\mathbb{R}^n$'nin bir homeomorfizmasıdır.
:::

::: proof
$f(x) = z$ denklemi $x = A^{-1}(z - F(x))$ demektir. Sağ taraf, $x$ bakımından $\lVert A^{-1} \rVert \delta < 1$ sabitli bir büzülme dönüşümüdür. Bu yüzden @thm:cmap-banach gereğince tek bir çözümü, $x = f^{-1}(z)$, vardır. $x = f^{-1}(z)$ ve $x' = f^{-1}(z')$ ise $\lVert x - x' \rVert \le \lVert A^{-1} \rVert (\lVert z - z' \rVert + \delta \lVert x - x' \rVert)$ olur. Yani $f^{-1}$, $\lVert A^{-1} \rVert / (1 - \lVert A^{-1} \rVert \delta)$ sabitiyle Lipschitz'tir.
:::

İspatın kalbi, $A$'nın iki pertürbasyonu hakkında aynı anda söylenen bir önermedir.

::: lemma lem:hgr-unique (Pertürbasyonların eşlenikliği)
Aşağıdaki özelliği taşıyan bir $\delta_0 > 0$ vardır. $F$ ve $G$, $\mathbb{R}^n$'nin uyarlanmış normda Lipschitz sabiti $\delta \le \delta_0$ olan sınırlı sürekli dönüşümleri olsun ve $f = A + F$, $g = A + G$ olsun. O zaman $h = I + u$ dönüşümü şu eşitliği sağlayacak biçimde tek bir $u \in C_b$ vardır:
$$ h \circ f = g \circ h . $$ {#eq:hgr-two-maps}
:::

::: proof
$\delta_0 \lVert A^{-1} \rVert < 1$ ve $\lambda + \delta_0 < 1$ olacak şekilde $\delta_0 > 0$ alın. @lem:hgr-perturbation-homeomorphism gereğince $f$ bir homeomorfizmadır. $h = I + u$ ile @eq:hgr-two-maps eşitliğinin iki tarafı $Ax + F(x) + u(f(x))$ ve $Ax + Au(x) + G(x + u(x))$ olur, yani denklem şunu söyler:
$$ A \, u(x) = u(f(x)) + F(x) - G(x + u(x)) . $$
$\Phi(u)(x) = F(x) - G(x + u(x))$ yazın; bu sınırlı sürekli bir dönüşümdür. Denklemi $E^s$ ve $E^u$ içindeki parçalarına ayırın. $E^u$ üzerinde $A^{-1}$ uygularız, $E^s$ üzerinde $x$ yerine $f^{-1}(x)$ koyarız. Denklem, şu $T$ ile $u = T(u)$ olur:
$$ T(u)_s = A \, u_s \circ f^{-1} - \Phi(u)_s \circ f^{-1}, \qquad T(u)_u = A^{-1} \big( u_u \circ f + \Phi(u)_u \big) . $$ {#eq:hgr-operator}
Her iki parça da sınırlı ve süreklidir, bu yüzden $T$, $C_b$'yi kendisine taşır. $u, v \in C_b$ için $\lVert \Phi(u)(x) - \Phi(v)(x) \rVert \le \delta \lVert u(x) - v(x) \rVert$ ve izdüşümlerin normu en çok $1$'dir. Böylece @eq:hgr-adapted şunu verir:
$$ \lVert T(u)_s - T(v)_s \rVert_\infty \le (\lambda + \delta) \lVert u - v \rVert_\infty , \qquad \lVert T(u)_u - T(v)_u \rVert_\infty \le \lambda (1 + \delta) \lVert u - v \rVert_\infty . $$
İki sabit de $1$'den küçüktür. Yani $T$, $C_b$'nin bir büzülme dönüşümüdür ve @thm:cmap-banach tek bir sabit nokta verir.
:::

## Adım 3: eşleniklik bir homeomorfizmadır

::: proof (@thm:hgr-hartman-grobman teoreminin ispatı)
$\delta \le \delta_0$ olsun ve $\tilde f = A + \tilde F$, @prop:hgr-cutoff içindeki kesme olsun; $0$ çevresindeki bir $W$ yuvarı üzerinde $\tilde f = f$. $(F, G) = (\tilde F, 0)$ ile @lem:hgr-unique gereğince $h_1 \circ \tilde f = A \circ h_1$ olan bir $h_1 = I + u_1$ vardır. $(F, G) = (0, \tilde F)$ ile $h_2 \circ A = \tilde f \circ h_2$ olan bir $h_2 = I + u_2$ vardır. O zaman şu eşitlik geçerlidir:
$$ (h_1 \circ h_2) \circ A = h_1 \circ \tilde f \circ h_2 = A \circ (h_1 \circ h_2) , $$
ve $h_1 \circ h_2 = I + u_2 + u_1 \circ h_2$, birim dönüşüm artı sınırlı sürekli bir dönüşümdür. Birim dönüşüm de bu denklemi çözer, bu yüzden $F = G = 0$ ile @lem:hgr-unique içindeki teklik $h_1 \circ h_2 = I$ verir. Aynı biçimde $h_2 \circ h_1 \circ \tilde f = h_2 \circ A \circ h_1 = \tilde f \circ h_2 \circ h_1$ olur ve $F = G = \tilde F$ ile teklik $h_2 \circ h_1 = I$ verir. Yani $h = h_1$, tersi $h_2$ olan bir $\mathbb{R}^n$ homeomorfizmasıdır.

$h(0)$ noktası $A h(0) = h(\tilde f(0)) = h(0)$ eşitliğini sağlar ve $A$'nın $1$ özdeğeri yoktur, bu yüzden $h(0) = 0$ olur. $U = W$ ve $V = h(W)$ olsun. $x \in U$ için $f(x) = \tilde f(x)$ olduğundan $h(f(x)) = A h(x)$ olur.
:::

Teorem, hiperbolik bir sabit noktanın yakınında dönüşümün, sürekli bir koordinat değişimiyle görülen doğrusal kısmının bir kopyası olduğunu söyler. Bu yüzden $f$'nin $p$ yakınındaki yörüngeleri, @prop:hgr-splitting önermesinin $A$'nın yörüngeleri hakkında söylediğini yapar. Yörüngeleri $p$ yakınında kalan ve ona yakınsayan noktalar, $h^{-1}(E^s \cap V)$ görüntüsünü oluşturur; bu, boyutu $E^s$'nin boyutu olan bir topolojik manifolddur. Bölüm 3 bunun pürüzsüz olduğunu gösterir.

## Eşlenikliği hesaplamak

$G = 0$ için denklem $u$ bakımından doğrusaldır: $\Phi(u) = F$, $u$'ya bağlı değildir. $T^k(0)$ yinelemeleri iki serinin kısmi toplamlarıdır. @eq:hgr-operator açıldığında şu seriler bulunur:
$$ u_u(x) = \sum_{k \ge 0} A^{-(k+1)} F_u\big(f^k(x)\big), \qquad u_s(x) = -\sum_{k \ge 1} A^{k-1} F_s\big(f^{-k}(x)\big) . $$ {#eq:hgr-series}
$h$'nin kararsız kısmı $x$'in ileri yörüngesi boyunca, kararlı kısmı geri yörüngesi boyunca hesaplanır ve her ikisinde de geometrik ağırlıklar vardır.

::: algorithm alg:hgr-conjugacy (Düzlemsel bir eyerin eşlenikliği)
1. girdi: $|\lambda_s| < 1 < |\lambda_u|$ çarpanları, küçük Lipschitz sabitli sınırlı bir $F$ dönüşümü, öyle ki $f(z) = (\lambda_s z_0, \lambda_u z_1) + F(z)$; bir $z$ noktası; bir $n$ terim sayısı
2. $u_1 \leftarrow 0$, $w \leftarrow z$, $q \leftarrow 1/\lambda_u$; $n$ kez tekrarlayın: $u_1 \leftarrow u_1 + q F_1(w)$, $w \leftarrow f(w)$, $q \leftarrow q / \lambda_u$
3. $u_0 \leftarrow 0$, $w \leftarrow z$, $q \leftarrow 1$; $n$ kez tekrarlayın: $w \leftarrow f^{-1}(w)$, bu @lem:hgr-perturbation-homeomorphism içindeki $w \leftarrow A^{-1}(z' - F(w))$ yinelemesiyle bulunur; $u_0 \leftarrow u_0 - q F_0(w)$, $q \leftarrow q \lambda_s$
4. $h(z) = (z_0 + u_0, z_1 + u_1)$ değerini döndürün; kontrol olarak $h(f(z)) = A h(z)$ hatasına bakın
:::

```go file=examples/N10/linearize/linearize.go region=conjugacy
var u0, u1 float64
w, q := z, 1/m.Lu
for k := 0; k < n; k++ { // forward orbit: unstable part
    u1 += m.F(w)[1] * q
    w, q = m.Map(w), q/m.Lu
}
w, p := z, 1.0
for k := 1; k <= n; k++ { // backward orbit: stable part
    w = m.Inverse(w)
    u0 -= p * m.F(w)[0]
    p *= m.Ls
}
return Vec{z[0] + u0, z[1] + u1}
```

Kırpma hataları $|\lambda_u|^{-n}$ ve $|\lambda_s|^n$ mertebesindedir. $f(x, y) = (x/2, 2y + x^2)$ dönüşümü için seriler elle toplanabilir. $F$'nin yalnızca ikinci bileşeni sıfırdan farklıdır ve $f^k(x, y)$ dönüşümünün ilk bileşeni $x/2^k$'dır, bu yüzden şunu buluruz:
$$ u_u(x, y) = \sum_{k \ge 0} \frac{(x/2^k)^2}{2^{k+1}} = \frac{x^2}{2} \sum_{k \ge 0} 8^{-k} = \frac{4x^2}{7} , $$
ve $h(x, y) = (x, y + \frac47 x^2)$ olur. Gerçekten de $h(f(x, y)) = (x/2, 2y + x^2 + \frac17 x^2) = (x/2, 2(y + \frac47 x^2))$. Burada $F$ sınırlı değildir ama seri yine de yakınsar ve `linearize` paketi bu durumu $10^{-12}$ duyarlılıkla kontrol eder. @fig:hgr-conjugacy-grid içindeki resim, sınırlı bir pertürbasyonu olan bir eyerin eşlenikliğini gösterir.

::: figure fig:hgr-conjugacy-grid {fig=n10-hgr-conjugacy-grid panels=2 width=1.0}
$f(x, y) = (x/2, 3y) + 0.2 \, \chi(\lVert z \rVert_2) (y^2, x^2)$ için @alg:hgr-conjugacy algoritmasıyla bulunan eşleniklik. (a) Kare bir ızgara. (b) $h$ altındaki görüntüsü. Bir doğru, noktalarının yörüngeleri $2$ yarıçaplı daireden (kesik çizgi) geçtiği yerde bükülür; bu dairenin dışında $f$ doğrusaldır. Izgara üzerinde $h(f(z)) = A h(z)$ hatası $10^{-12}$'nin altındadır.
:::

::: check chk:hgr-theorem
1. @lem:hgr-unique içinde $T$'nin tanımlı olması için $f$ neden bir homeomorfizma olmalıdır?
2. $f(x, y) = (x/2 + y^2, 2y)$ için @eq:hgr-series serisini toplayarak $h$'yi bulun.
3. $A = \operatorname{diag}(\frac12, 2)$ ve $F = 0$ olsun. $h \circ A = A \circ h$ eşitliğini sağlayan, $u \in C_b$ olan $h = I + u$ çözümleri nelerdir?
:::
