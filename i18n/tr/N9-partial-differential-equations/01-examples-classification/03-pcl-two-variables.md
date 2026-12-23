---
title: "İki değişkende ikinci mertebeden denklemler"
source: content/N9-partial-differential-equations/01-examples-classification/03-pcl-two-variables.md
source_hash: "12b4a109"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bir $U \subseteq \mathbb{R}^2$ açık kümesi üzerinde şu denklemi inceler:
$$ a\, u_{xx} + 2b\, u_{xy} + c\, u_{yy} + H(x, y, u, u_x, u_y) = 0 $$ {#eq:pcl-second-order}
$a$, $b$, $c$ katsayıları $(x, y)$'nin sürekli gerçek fonksiyonlarıdır ve her noktada $(a, b, c) \ne (0, 0, 0)$'dır. $u$ çözümleri $C^2$ sınıfındandır, dolayısıyla @thm:schwarz gereğince $u_{xy} = u_{yx}$ olur.

::: definition def:pcl-types (Üç tip)
$U$'nun bir noktasında @eq:pcl-second-order denklemine

1. $b^2 - ac > 0$ ise **hiperbolik denklem** (hyperbolic equation) denir;
2. $b^2 - ac = 0$ ise **parabolik denklem** (parabolic equation) denir;
3. $b^2 - ac < 0$ ise **eliptik denklem** (elliptic equation) denir.

$U$'nun her noktasında bu tipteyse, denklem $U$ üzerinde bu tiptedir.
:::

::: lean def:pcl-types
:::

$y = t$ ile $c^2 u_{xx} - u_{tt} = 0$ dalga denkleminde $b^2 - ac = c^2 > 0$'dır: denklem hiperboliktir. $k u_{xx} - u_t = 0$ ısı denkleminde $b = c = 0$'dır: denklem paraboliktir. Laplace denkleminde $b^2 - ac = -1$'dir: denklem eliptiktir.

Adlar konik kesitlerden gelir. $\partial_x$ ve $\partial_y$'nin yerine $p$ ve $q$ sayıları konduğunda, $2$ mertebeli terimler şu [[quadratic-form|kuadratik formu]] verir:
$$ Q(p, q) = a p^2 + 2b\, pq + c q^2 = \begin{bmatrix} p & q \end{bmatrix} \begin{bmatrix} a & b \\ b & c \end{bmatrix} \begin{bmatrix} p \\ q \end{bmatrix} . $$ {#eq:pcl-form}
@fig:pcl-conics içindeki resim, üç model denklem için $Q = 1$ eğrilerini gösteriyor.

::: figure fig:pcl-conics {fig=n9-pcl-conics width=0.95}
$Q(p, q) = 1$ düzey kümesi. (a) $Q = p^2 + q^2$, eliptik: kapalı bir eğri. (b) $Q = p^2$, parabolik: iki paralel doğru. (c) $Q = p^2 - q^2$, hiperbolik: iki kol. (c)'deki kesikli doğrular üzerinde $Q = 0$'dır.
:::

## Yeni koordinatlar

Bir noktanın yakınında bir değişken değiştirme, [[jacobian-matrix|Jacobi matrisi]] $J = \begin{bmatrix} \xi_x & \xi_y \\ \eta_x & \eta_y \end{bmatrix}$ tersinir olan, $C^2$ sınıfından bir $\xi = \xi(x, y)$, $\eta = \eta(x, y)$ çiftidir. @thm:inverse-function gereğince bu dönüşümün noktanın yakınında $C^1$ sınıfından bir tersi vardır ve bu tersin türevi için olan formül gereğince ters $C^2$ sınıfındandır. $u(x, y) = v(\xi(x, y), \eta(x, y))$ yazın. Zincir kuralı $u_x = v_\xi \xi_x + v_\eta \eta_x$, sonra da şunu verir:
$$ u_{xx} = v_{\xi\xi} \xi_x^2 + 2 v_{\xi\eta} \xi_x \eta_x + v_{\eta\eta} \eta_x^2 + v_\xi \xi_{xx} + v_\eta \eta_{xx} . $$ {#eq:pcl-uxx}
$u_{xy}$ ve $u_{yy}$ türevleri aynı biçimdedir. Son iki terimin $v$'ye göre mertebesi $1$'dir. Demek ki yeni denklem $A v_{\xi\xi} + 2B v_{\xi\eta} + C v_{\eta\eta} + \dots = 0$'dır; burada noktalar yalnızca $\xi$, $\eta$, $v$, $v_\xi$ ve $v_\eta$'yı içerir ve katsayılar şunlardır:
$$ \begin{aligned} A &= a \xi_x^2 + 2b\, \xi_x \xi_y + c \xi_y^2 , \\ B &= a \xi_x \eta_x + b (\xi_x \eta_y + \xi_y \eta_x) + c \xi_y \eta_y , \\ C &= a \eta_x^2 + 2b\, \eta_x \eta_y + c \eta_y^2 . \end{aligned} $$ {#eq:pcl-new-coefficients}
Demek ki $A = Q(\nabla \xi)$ ve $C = Q(\nabla \eta)$'dır.

::: proposition prop:pcl-invariant (Tip koordinatlara bağlı değildir)
@eq:pcl-new-coefficients ile $B^2 - AC = (\det J)^2 (b^2 - ac)$ olur. Demek ki bir değişken değiştirme her noktada tipi korur.
:::

::: proof
$M$, @eq:pcl-form içindeki $Q$'nun matrisi olsun. $J$'nin satırları $\nabla \xi$ ve $\nabla \eta$'dır, dolayısıyla @eq:pcl-new-coefficients yeni matrisin $J M J^{\mathsf T}$ olduğunu söyler. Determinantı $AC - B^2 = (\det J)^2 (ac - b^2)$'dir ve $(\det J)^2 > 0$'dır.
:::

::: lean prop:pcl-invariant
:::

@exr:pcl-invariant matrissiz ikinci bir ispat ister.

::: example ex:pcl-wave-variables ($x + ct$ ve $x - ct$ değişkenleriyle dalga denklemi)
$c > 0$ ile düzlemde $c^2 u_{xx} - u_{tt} = 0$ denklemini alın ve $\xi = x + ct$, $\eta = x - ct$ olsun. Katsayılar $c^2$, $0$ ve $-1$'dir; ayrıca $\xi_x = \eta_x = 1$, $\xi_t = c$, $\eta_t = -c$'dir. Demek ki $A = c^2 - c^2 = 0$, $C = 0$ ve $B = c^2 + c^2 = 2c^2$ olur. $\xi$ ve $\eta$'nın ikinci türevleri $0$'dır ve denklem $4c^2 v_{\xi\eta} = 0$'a dönüşür.

Demek ki $(v_\xi)_\eta = 0$'dır ve sürekli bir $\varphi$ için $v_\xi = \varphi(\xi)$ olur. $F$, $\varphi$'nin bir ters türevi olsun. O zaman $(v - F(\xi))_\xi = 0$'dır, dolayısıyla $v = F(\xi) + G(\eta)$ ve şu elde edilir:
$$ u(x, t) = F(x + ct) + G(x - ct) . $$ {#eq:pcl-two-waves}
$C^2$ sınıfından her çözüm, sola ilerleyen bir dalga ile sağa ilerleyen bir dalganın toplamıdır. Tersine, $C^2$ sınıfından bütün $F$ ve $G$'ler bir çözüm verir. Bu biçimi 1747'de D'Alembert buldu [@dalembert1747]. @fig:pcl-characteristics içindeki resim iki doğru ailesini gösteriyor.
:::

::: figure fig:pcl-characteristics {fig=n9-pcl-characteristics width=0.7}
$c = 1$ ile dalga denkleminin karakteristikleri. @eq:pcl-two-waves içinde $F$ her kesikli doğru üzerinde, $G$ her düz çizgili doğru üzerinde sabittir.
:::

## Üzerinde $Q = 0$ olan eğriler

Dalga denklemi, $Q(\nabla \xi) = Q(\nabla \eta) = 0$ olduğu için basitleşti. Böyle fonksiyonları genel olarak arıyoruz. $a \ne 0$ olsun ve $\varphi$, $Q(\nabla \varphi) = 0$ ve $\varphi_y \ne 0$ koşullarını sağlasın. Üzerinde $\varphi$'nin sabit olduğu bir $y = y(x)$ eğrisi için $\varphi_x + \varphi_y y' = 0$'dır. $Q(\nabla \varphi) = 0$'da $\varphi_x = -y' \varphi_y$ koyun ve $\varphi_y^2$'ye bölün:
$$ a\, y'^2 - 2b\, y' + c = 0 , \qquad y' = \frac{b \pm \sqrt{b^2 - ac}}{a} . $$ {#eq:pcl-characteristic-ode}
Bu adi denklemin çözümlerine @eq:pcl-second-order denkleminin karakteristikleri denir. Hiperbolik durumda iki aile, parabolik durumda bir aile vardır, eliptik durumda ise hiç aile yoktur.

::: pitfall pit:pcl-sign (Ortadaki terimin işareti)
$y'$ için olan denklemde $-2b$ vardır. $u_{xx} + 2 u_{xy} - 3 u_{yy} = 0$ için eğimler $y'^2 - 2y' - 3 = 0$'ı çözer, dolayısıyla $-3$ ve $1$ değil, $3$ ve $-1$'dir. Kontrol için: $\varphi = y - 3x$'in gradyanı $\nabla \varphi = (-3, 1)$'dir ve $Q(-3, 1) = 9 - 6 - 3 = 0$'dır.
:::

::: lemma lem:pcl-first-integral (Çözüm eğrileri üzerinde sabit olan bir fonksiyon) {lean="none: Mathlib has no solution curves of a first-order linear equation in two variables and no first integrals"}
$\lambda$, $(x_0, y_0)$ yakınında $C^\infty$ sınıfından gerçek bir fonksiyon olsun. O zaman $(x_0, y_0)$ yakınında $C^\infty$ sınıfından, $\varphi_x + \lambda \varphi_y = 0$ ve $\varphi_y \ne 0$ olan bir $\varphi$ fonksiyonu vardır.
:::

::: proof
$Y(x; s)$, $y' = \lambda(x, y)$ denkleminin $y(x_0) = s$ olan çözümü olsun. @thm:exu-picard-lindelof ve @cor:dep-ck gereğince bu çözüm vardır ve $(x_0, y_0)$ yakınındaki $(x, s)$ için $C^\infty$ sınıfındandır. $(x, s) \mapsto (x, Y(x; s))$ dönüşümünün $(x_0, y_0)$'daki Jacobi determinantı $\partial_s Y(x_0; y_0) = 1$'dir. @thm:inverse-function gereğince bu noktanın yakınında bir $(x, y) \mapsto (x, \varphi(x, y))$ tersi vardır ve tersin türevi için olan formül gereğince $\varphi$, $C^\infty$ sınıfındandır. $\varphi(x, Y(x; s)) = s$ eşitliğinde $x$'e göre türev $\varphi_x + \lambda \varphi_y = 0$ verir; $s$'ye göre türev ise $\varphi_y \, \partial_s Y = 1$ verir, dolayısıyla $\varphi_y \ne 0$'dır.
:::

## Kanonik biçimler

Gerçek bir fonksiyon, bir noktanın yakınında, $x - x_0$ ve $y - y_0$'ın o noktanın yakınında yakınsayan bir kuvvet serisinin toplamıysa, o noktanın yakınında gerçek analitiktir. Sonraki teoremde “düşük mertebeli terimler”; $\xi$, $\eta$, $v$, $v_\xi$ ve $v_\eta$'nın bir fonksiyonu demektir.

::: theorem thm:pcl-canonical (Kanonik biçimler) {lean="none: needs local characteristic coordinates from the inverse function theorem and the change of variables in a second-order operator, which Mathlib does not have"}
$a$, $b$, $c$ bir $P$ noktasının yakınında $C^\infty$ sınıfından ve $P$'de $(a, b, c) \ne (0, 0, 0)$ olsun. @eq:pcl-second-order denkleminin $P$ yakınındaki bütün noktalarda aynı tipte olduğunu varsayın. O zaman $P$ yakınında $C^\infty$ sınıfından öyle bir değişken değiştirme vardır ki, sıfırı olmayan bir fonksiyona bölündükten sonra denklem şu biçimi alır:

1. hiperbolik durumda $v_{\xi\eta} + \text{düşük mertebeli terimler} = 0$;
2. parabolik durumda $v_{\eta\eta} + \text{düşük mertebeli terimler} = 0$;
3. $a$, $b$, $c$ sabitse ya da $P$ yakınında gerçek analitikse, eliptik durumda $v_{\xi\xi} + v_{\eta\eta} + \text{düşük mertebeli terimler} = 0$.
:::

::: proof
Plan: Adım 1 $a \ne 0$ yapar, Adım 2-4 üç durumda $\xi$ ve $\eta$'yı seçer. $d = b^2 - ac$ ve $P = (x_0, y_0)$ olsun.

Adım 1: $a(P) \ne 0$ alabiliriz. $a(P) = 0$ ve $c(P) \ne 0$ ise $x$ ile $y$'nin yerlerini değiştirin. $a(P) = c(P) = 0$ ise $b(P) \ne 0$'dır. $x' = x + y$, $y' = y$ değişkenlerinde yeni ilk katsayı $Q(1, 1) = 2b(P) \ne 0$'dır. İki değişken değiştirme de doğrusaldır, dolayısıyla katsayılar pürüzsüz, ya da sabit, ya da gerçek analitik kalır ve tip değişmez. $a \ne 0$ olduğu yerde, $P$ yakınında çalışırız.

Adım 2: hiperbolik durum. Burada $d > 0$'dır, dolayısıyla $\lambda_\pm = (b \pm \sqrt d)/a$ fonksiyonları $C^\infty$ sınıfındandır; $\lambda_+ \ne \lambda_-$ ve $a \lambda_\pm^2 - 2b \lambda_\pm + c = 0$'dır. $\xi$ ve $\eta$, @lem:pcl-first-integral lemmasının $\lambda_+$ ve $\lambda_-$ için verdiği fonksiyonlar olsun. O zaman $\xi_x = -\lambda_+ \xi_y$'dir, dolayısıyla şu elde edilir:
$$ A = \xi_y^2 (a \lambda_+^2 - 2b \lambda_+ + c) = 0 , $$
ve aynı yolla $C = 0$ olur. Jacobi determinantı $\xi_x \eta_y - \xi_y \eta_x = (\lambda_- - \lambda_+) \xi_y \eta_y \ne 0$'dır. @prop:pcl-invariant gereğince $B^2 = (\det J)^2 d > 0$'dır, dolayısıyla denklemi $2B$'ye bölebiliriz.

Adım 3: parabolik durum. Burada $d = 0$'dır ve $\lambda = b/a$, eğim için olan denklemin çift katlı köküdür. $\xi$, @lem:pcl-first-integral lemmasının $\lambda$ için verdiği fonksiyon ve $\eta = x$ olsun. O zaman Adım 2'deki gibi $A = 0$ ve $\det J = \xi_x \cdot 0 - \xi_y \cdot 1 \ne 0$ olur. @prop:pcl-invariant gereğince $B^2 - AC = 0$'dır, dolayısıyla $B = 0$ olur. Son olarak $C = Q(1, 0) = a \ne 0$'dır ve $a$'ya böleriz.

Adım 4: eliptik durum. Burada $d < 0$'dır. $\lambda = (b + i\sqrt{-d})/a$ olsun; dolayısıyla yine $a\lambda^2 - 2b\lambda + c = 0$'dır. $P$ yakınında $C^\infty$ sınıfından karmaşık bir $\varphi$ fonksiyonunun şu koşulları sağladığını varsayın:
$$ \varphi_x + \lambda \varphi_y = 0 , \qquad \varphi_y(P) = 1 , $$ {#eq:pcl-complex-first-integral}
ve $\xi = \operatorname{Re} \varphi$, $\eta = \operatorname{Im} \varphi$ olsun. Adım 2'deki hesap $a \varphi_x^2 + 2b \varphi_x \varphi_y + c \varphi_y^2 = 0$ verir. Bu denklemde $\varphi = \xi + i\eta$ koyun. @eq:pcl-new-coefficients gereğince sol taraf $A - C + 2iB$'dir, dolayısıyla $A = C$ ve $B = 0$ olur. $P$'de $\xi_y = 1$, $\eta_y = 0$ ve $\eta_x = -\operatorname{Im} \lambda$'dır. Demek ki $P$'de, süreklilik gereğince $P$ yakınında da, $\det J = \operatorname{Im} \lambda \ne 0$'dır. @prop:pcl-invariant gereğince $A^2 = AC - B^2 > 0$'dır ve $A$'ya böleriz.

Geriye $\varphi$'yi bulmak kalır. $a$, $b$, $c$ sabitse $\varphi = y - \lambda x$ alın. Şimdi bunlar $P$ yakınında gerçek analitik olsun. Kuvvet serileri, $x_0$ ve $y_0$ yakınındaki karmaşık $x$ ve $y$ için de yakınsar. $P$'de $a \ne 0$ ve $-d > 0$ olduğundan, $\lambda$ için olan formül, $\mathbb{C}^2$'de $P$ yakınında sürekli ve her değişkene göre holomorf olan bir fonksiyon verir. $|x - x_0| \le r$, $|y - y_0| \le r$ için $|\lambda| \le K$ ve $|\lambda_y| \le K$ olsun. $h \le r$, $hK \le r/2$ ve $hK \le \frac12$ olan bir $h > 0$ seçin. $|z - x_0| \le h$ ve $|s - y_0| \le r/2$ için $Y_0 = s$ ve
$$ Y_{k+1}(z; s) = s + \int_{x_0}^z \lambda(\zeta, Y_k(\zeta; s)) \, d\zeta , $$
olsun; integral doğru parçası boyunca alınır. Tümevarımla $|Y_k - y_0| \le r$ olur. Her $Y_k$ süreklidir, $z$'ye ve $s$'ye göre holomorftur (@prop:cif-integral-holomorphic). $\lambda$'nın aynı $\zeta$'daki iki değerinin farkı, uzaklığın en çok $K$ katıdır, dolayısıyla $\sup |Y_{k+1} - Y_k| \le \frac12 \sup |Y_k - Y_{k-1}|$ olur. Demek ki $Y_k$ bir $Y$ fonksiyonuna düzgün yakınsar ve @thm:cif-weierstrass gereğince $Y$, $z$'ye ve $s$'ye göre holomorftur. Limit $Y_z = \lambda(z, Y)$ ve $Y(x_0; s) = s$ koşullarını sağlar.

Gerçek $x$ için, $\mathbb{R} \times \mathbb{C} = \mathbb{R}^3$'ün $(x, s) \mapsto (x, Y(x; s))$ dönüşümünü ele alın. Bu dönüşüm $C^\infty$ sınıfındandır: türevler için Cauchy formülü (@thm:cif-derivative-formula) gereğince $Y$'nin $z$ ve $s$'ye göre bütün türevleri süreklidir; bunu @lem:pcl-loss ispatı gösterir. $(x_0, y_0)$'da $\partial_s Y = 1$'dir, dolayısıyla dönüşümün türevi tersinirdir. @thm:inverse-function gereğince $\mathbb{R} \times \mathbb{C}$'de $P$ yakınındaki $(x, y)$ için pürüzsüz bir $(x, y) \mapsto (x, \varphi(x, y))$ tersi vardır. Sabit $x$ için $y \mapsto \varphi(x, y)$ fonksiyonu, türevi sıfırdan farklı olan holomorf bir fonksiyonun tersidir, dolayısıyla holomorftur (@prop:conf-inverse). @lem:pcl-first-integral lemmasındaki gibi, $\varphi(x, Y(x; s)) = s$'nin $x$'e göre türevi $\varphi_x + \lambda \varphi_y = 0$ verir. $\varphi(x_0, y) = y$ olduğundan $\varphi_y(P) = 1$ de olur. $\varphi$'yi gerçek $y$'ye kısıtlayın.
:::

$H$; $u$, $u_x$ ve $u_y$'ye göre doğrusalsa, @eq:pcl-uxx gereğince düşük mertebeli terimler de doğrusaldır. Hiperbolik durumda $\xi + \eta$ ve $\xi - \eta$ değişkenleri ikinci bir biçim verir: $v_{\xi\xi} - v_{\eta\eta} + \text{düşük mertebeli terimler} = 0$.

::: remark rem:pcl-smooth-elliptic (Eliptik durumda pürüzsüz katsayılar, ispatsız)
Madde 3, $C^\infty$ sınıfından bütün katsayılar için doğrudur. Yukarıdaki ispat bunu vermez, çünkü pürüzsüz bir $\lambda$'nın karmaşık noktalarda değeri yoktur. $A = C$, $B = 0$'ın çözümlerine izotermal koordinatlar denir ve Chern bunların var olduğunu ispatlar [@chern1955].
:::

## Tipi değişen bir denklem

::: example ex:pcl-tricomi (Tricomi denklemi)
Tricomi denklemi $y u_{xx} + u_{yy} = 0$'dır. Burada $a = y$, $b = 0$, $c = 1$ ve $b^2 - ac = -y$'dir. Demek ki denklem $y < 0$ için hiperbolik, $y = 0$ doğrusu üzerinde parabolik ve $y > 0$ için eliptiktir.

$y < 0$ için @eq:pcl-characteristic-ode denklemi $y\, y'^2 + 1 = 0$, yani $\frac{dx}{dy} = \pm \sqrt{-y}$'dir. Çözümler şunlardır:
$$ x \pm \tfrac23 (-y)^{3/2} = \text{sabit} . $$ {#eq:pcl-tricomi-curves}
Bir $(x_0, 0)$ noktasında bu eğrilerden ikisi, ortak bir düşey teğetle buluşur. $\xi = x + \frac23 (-y)^{3/2}$, $\eta = x - \frac23 (-y)^{3/2}$ ve $s = \sqrt{-y}$ için $\xi_y = -s$, $\eta_y = s$, $\xi_{yy} = \frac{1}{2s}$ ve $\eta_{yy} = -\frac{1}{2s}$'dir. Demek ki $A = C = 0$ ve $B = -2s^2$ olur. Denklem $-4s^2 v_{\xi\eta} + \frac{1}{2s} (v_\xi - v_\eta) = 0$'a dönüşür. $\xi - \eta = \frac43 s^3$ olduğundan bu şudur:
$$ v_{\xi\eta} = \frac{v_\xi - v_\eta}{6 (\xi - \eta)} . $$
Katsayının, $\xi = \eta$ olduğu ve tipin değiştiği $y = 0$ doğrusu üzerinde limiti yoktur. @fig:pcl-tricomi içindeki resim eğrileri gösteriyor.
:::

::: figure fig:pcl-tricomi {fig=n9-pcl-tricomi width=0.85}
Tricomi denklemi. $y = 0$ doğrusunun yukarısında gerçek karakteristiği yoktur. Aşağısında, @eq:pcl-tricomi-curves ile verilen iki aile bu doğrunun üzerinden düşey olarak başlar.
:::

::: check chk:pcl-two-variables
1. $u_{xx} + 2x u_{xy} + y u_{yy} = 0$ denkleminin $(2, 1)$, $(1, 1)$ ve $(0, 1)$ noktalarındaki tipini bulun.
2. $u_{xx} - 4 u_{yy} = 0$ denkleminin karakteristiklerini ve düzlemdeki $C^2$ sınıfından bütün çözümlerini bulun.
3. Bir değişken değiştirme, ısı denklemini neden $v_{\xi\xi} + v_{\eta\eta} + \dots = 0$ biçimine getiremez?
:::
