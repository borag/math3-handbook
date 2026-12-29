---
title: "Birim matrise yakın matrisler"
source: content/N15-several-complex-variables/10-stein-manifolds/05-stei-matrices.md
source_hash: "df0c71e5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir demetin, biri bir $K'$ kutusunun, öteki bir $K''$ kutusunun yakınında iki üreteç takımı verilsin. $K' \cap K''$ üzerinde bir matris bir takımı ötekine götürür. Bu matris, $c'$ $K'$ yakınında ve $c''$ $K''$ yakınında holomorf olmak üzere, bir $c'c''$ çarpımıysa iki takımı da uyuşacak biçimde düzeltebiliriz. Cartan lemması böyle bir çarpımın her zaman var olduğunu söyler.

*Kapalı bir kutu* $K \subseteq \mathbb{C}^m$, her $\operatorname{Re} z_1, \operatorname{Im} z_1, \dots, \operatorname{Im} z_m$ gerçek koordinatı için bir tane olmak üzere $2m$ kapalı aralığın çarpımıdır. Uzunluğu $0$ olan aralıklara izin verilir. $r > 0$ için $N_r(K)$, $K$'nin her $[a, b]$ aralığının yerine $(a - r, b + r)$ konmuş açık kutu olsun. $K$ kompakt olduğundan $K$'nin her komşuluğu bir $N_r(K)$ içerir. *$K$ yakınında*, $K$'nin bir komşuluğu üzerinde demektir.

Bu kısımda $K'$ ve $K''$, bir gerçek koordinat dışında aralıkları aynı olan kapalı kutulardır. O koordinatta aralıklar, $a \le b' \le b \le c$ olmak üzere, $[a, b]$ ve $[b', c]$'dir. Demek ki @fig:stei-boxes içindeki gibi $K' \cap K''$ ve $K' \cup K''$ de kutulardır ve şu geçerlidir:
$$ N_r(K') \cap N_r(K'') = N_r(K' \cap K'') . $$ {#eq:stei-boxes}

::: figure fig:stei-boxes {fig=n15-stei-boxes width=0.9}
$z_1$ düzleminde, ortak bir levhası olan iki kutu ve genişletilmiş kutular. Cauchy integrali kesikli çizgili dikdörtgenin kenarı boyunca alınır. Sol kenar, sağ kutu üzerinde bir fonksiyon verir. Öteki üç kenar, sol kutu üzerinde bir fonksiyon verir.
:::

## Toplamsal problem

Matrisleri operatör normuyla ölçeriz, dolayısıyla $|AB| \le |A||B|$'dir.

::: lemma lem:stei-additive (Bir toplamı ayırma) {lean="none: rests on the integral formula of Cauchy on a rectangle"}
Yalnızca $K' \cap K''$'ye bağlı olan ve şu özelliği taşıyan bir $C \ge 1$ sabiti vardır. $0 < \eta < s \le 1$ ve $g$, $N_s(K' \cap K'')$ üzerinde, değerleri $p \times p$ matrisler olan ve $|g| \le \varepsilon$'u sağlayan holomorf bir fonksiyon olsun. O zaman $N_{s - \eta}(K' \cap K'')$ üzerinde $g = a' + a''$ ve $|a'|, |a''| \le C\varepsilon/\eta$ olacak biçimde $N_{s - \eta}(K')$ üzerinde holomorf bir $a'$ ve $N_{s - \eta}(K'')$ üzerinde holomorf bir $a''$ vardır.
:::

::: proof
Özel koordinat $\operatorname{Re} z_1$ olsun. $\operatorname{Im} z_1$ ise $-iz_1$ koordinatını kullanın. $K' \cap K''$'nin $z_1$ düzlemine izdüşümü, $\operatorname{Re} z_1$ için aralığı $[b', b]$ olan bir dikdörtgendir. $R$, @fig:stei-boxes içindeki gibi, bu dikdörtgenin her yanda $s - \eta/2$ kadar genişletilmişi olsun. Birinci değişkende Cauchy formülü gereğince şu geçerlidir:
$$ g(z) = \frac{1}{2\pi i}\int_{\partial R} \frac{g(\zeta, z_2, \dots, z_m)}{\zeta - z_1} \, d\zeta , \qquad z \in N_{s - \eta}(K' \cap K'') . $$ {#eq:stei-cauchy}
$a''(z)$, integralin $R$'nin $\operatorname{Re}\zeta = b' - s + \eta/2$ olan sol kenarı üzerindeki parçası, $a'(z)$ ise öteki üç kenar üzerindeki parçası olsun. $N_{s - \eta}(K'')$ üzerinde $\operatorname{Re} z_1 > b' - s + \eta$'dır, dolayısıyla $z_1$'in sol kenara uzaklığı en az $\eta/2$'dir ve $a''$ orada holomorftur. $N_{s - \eta}(K')$ üzerinde $\operatorname{Re} z_1 < b + s - \eta$'dır ve $\operatorname{Im} z_1$'in üst ve alt kenara uzaklığı en az $\eta/2$'dir. Demek ki $a'$ orada holomorftur. $\ell$, $s = 1$ ve $\eta = 0$ için $\partial R$'nin uzunluğu olsun. İki integralin de normu en çok $\frac{1}{2\pi} \cdot \ell \cdot \varepsilon \cdot \frac{2}{\eta}$'dır. Demek ki $C = \ell/\pi$ işe yarar ve $C \ge 8/\pi > 1$'dir.
:::

Daha az yer feda ettiğimizde üst sınır kötüleşir. Sıradaki ispat bu kaybı karesel bir kazançla dengeler.

## Çarpımsal problem

$a'$ ve $a''$ küçük olmak üzere $M = I + a' + a''$ olsun. $(I + a')(I + a'')$ çarpımının $M$'den farkı yalnızca $a'a''$'dır. Demek ki iki çarpana böler ve şunu elde ederiz:
$$ M_1 = (I + a')^{-1}M(I + a'')^{-1} = I - (I + a')^{-1}a'a''(I + a'')^{-1} . $$ {#eq:stei-step}
$|a'|, |a''| \le \frac12$ ise geometrik seri gereğince terslerin normu en çok $2$'dir. Buna göre $|M_1 - I| \le 4|a'||a''|$'dır. Hata bir kare olur ve adımı yineleriz.

::: lemma lem:stei-close (I matrisine yakın matrisler) {lean="none: rests on lem:stei-additive"}
Her $s \in (0, 1]$ için şu özelliği taşıyan bir $\varepsilon > 0$ vardır. $M$, $N_s(K' \cap K'')$ üzerinde $|M - I| \le \varepsilon$ olan holomorf bir matris olsun. O zaman $N_{s/2}(K' \cap K'')$ üzerinde $M = c'c''$'dir; burada $c'$ ve $c''$, $N_{s/2}(K')$ ve $N_{s/2}(K'')$ üzerinde holomorf ve tersinir matrislerdir.
:::

::: proof
$C$, @lem:stei-additive içindeki sabit, $D = 64C^2/s^2$ ve $\varepsilon = 1/(8D)$ olsun. $k \ge 0$ adımında $\eta_k = s/2^{k + 2}$ kadar yer feda ederiz. $s_0 = s$ ve $s_{k + 1} = s_k - \eta_k$ olsun. Bütün $\eta_k$'lerin toplamı $s/2$'dir, dolayısıyla $s_k > s/2$'dir.

*Yineleme.* $M_0 = M$ olsun. $M_k$, $N_{s_k}(K' \cap K'')$ üzerinde biliniyorsa $\varepsilon_k$, $|M_k - I|$'nın supremumu olsun. $M_k - I = a'_k + a''_k$'yi, $\eta = \eta_k$ ile @lem:stei-additive gereğince ayırın ve $M_{k + 1} = (I + a'_k)^{-1}M_k(I + a''_k)^{-1}$ olsun. Birinci üst sınır en çok $\frac12$ olduğu sürece şu geçerlidir:
$$ |a'_k|, |a''_k| \le \frac{4C}{s}2^k\varepsilon_k , \qquad \varepsilon_{k + 1} \le 4\Bigl(\frac{4C}{s}2^k\varepsilon_k\Bigr)^2 = D \, 4^k\varepsilon_k^2 , $$ {#eq:stei-quadratic}
$\theta_k = D \, 4^{k + 1}\varepsilon_k$ olsun. O zaman $\theta_{k + 1} \le \theta_k^2$ ve $\theta_0 \le \frac12$'dir, dolayısıyla $\theta_k \le 2^{-2^k}$'dir. Birinci üst sınır şudur:
$$ \frac{4C}{s}2^k\varepsilon_k = \frac{4C}{s} \cdot \frac{2^k\theta_k}{D \, 4^{k + 1}} = \frac{s}{64C} \cdot \frac{\theta_k}{2^k} \le \frac{1}{64} \cdot 2^{-k} . $$
Demek ki her adımda $\frac12$'den küçüktür ve yineleme hiçbir zaman durmaz.

*Çarpımlar.* $N_{s/2}(K')$ üzerinde $c'_k = (I + a'_0)(I + a'_1) \cdots (I + a'_{k - 1})$ ve $N_{s/2}(K'')$ üzerinde $c''_k = (I + a''_{k - 1}) \cdots (I + a''_1)(I + a''_0)$ olsun. O zaman şu geçerlidir:
$$ M = c'_kM_kc''_k \qquad \text{şu küme üzerinde: } N_{s/2}(K' \cap K'') . $$ {#eq:stei-products}
$|c'_k| \le \prod_j(1 + |a'_j|) \le \exp(\frac{1}{32})$ ve $|c'_{k + 1} - c'_k| \le |c'_k||a'_k|$'dir ve bu sayıların toplamı yakınsar. Demek ki $c'_k$, holomorf bir $c'$ matrisine düzgün yakınsar. $I + a'_k$'nin tersi, $|b_k| \le 2|a'_k|$ ile $I + b_k$'dir. Demek ki $c'_k$'lerin tersleri de aynı akıl yürütmeyle düzgün yakınsar. İki limitin çarpımı $I$'dır ve $c'$ tersinirdir. Aynı şekilde $c''_k$, tersinir bir $c''$'ye yakınsar. $M_k \to I$ olduğundan @eq:stei-products, $M = c'c''$'yi verir.
:::

::: example ex:stei-annulus (Birim çember üzerinde yineleme)
$a'$, $k \ge 0$ olan $z^k$ terimleri, $a''$ ise $k < 0$ olanlar olsun. O zaman $a'$ birim disk üzerinde, $a''$ onun dışında holomorftur ve aynı yinelemeyi birim çember üzerindeki matrisler için yapabiliriz.

*Bir adımda ayrılan bir matris.* $M = \begin{pmatrix} 1 & \varepsilon z \\ \varepsilon/z & 1 \end{pmatrix}$ olsun. Burada $a'$'nın sıfır olmayan biricik elemanı $\varepsilon z$, $a''$'nınki $\varepsilon/z$'dir. $a'a'' = \begin{pmatrix} \varepsilon^2 & 0 \\ 0 & 0 \end{pmatrix}$ elde ederiz ve @eq:stei-step şunu verir:
$$ M = \begin{pmatrix} 1 & \varepsilon z \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 1 - \varepsilon^2 & 0 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & 0 \\ \varepsilon/z & 1 \end{pmatrix} . $$ {#eq:stei-one-step}
$\varepsilon$ hatası $\varepsilon^2$ oldu ve ortadaki matris sabittir.

*Daha çok adım gerektiren bir matris.* $A = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ ve $B = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ ile $M = I + \frac15\bigl(zA + z^{-1}B\bigr)$ olsun. $|M - I|$'nın çember üzerindeki en büyük değeri $\frac25$'tir ve örneğin $z = e^{i\pi/4}$'te alınır. Elle hesapla $|a'| = |a''| = \frac15$ ve $|(I + a')^{-1}| \le \frac54$'tür. Demek ki $|M_1 - I| \le \frac{1}{25} \cdot \frac{25}{16} = 0.0625$'tir. Program şunu verir:
$$ \varepsilon_0 = 0.4 , \qquad \varepsilon_1 = 0.0557 , \qquad \varepsilon_2 = 0.000438 , \qquad \varepsilon_3 = 2.86 \cdot 10^{-8} . $$ {#eq:stei-errors}
`Step` fonksiyonu, $M$'nin çemberin 64 noktasındaki değerlerinden bir adım hesaplar.

```go file=examples/N15/cartan-lemma/circle.go region=step
// Step splits M = I + left + right and divides M by I + left on the left side
// and by I + right on the right side.
func Step(M []Matrix) []Matrix {
    left, right := Split(M)
    next := make([]Matrix, len(M))
    for j := range M {
        x := I.Plus(1, left[j]).Inverse()
        y := I.Plus(1, right[j]).Inverse()
        next[j] = x.Times(M[j]).Times(y)
    }
    return next
}
```

Bu sayıları @fig:stei-iteration içinde görüyorsunuz. Şekil, satırları $(1, 0.2e^z)$ ve $(0.2\cos z, 1 + 0.2z)$ olan matrisin, $-\frac{i}{2}$'den $\frac{i}{2}$'ye giden ortak kenarlı iki dikdörtgen üzerindeki hatalarını da gösterir. Orada program @lem:stei-additive içindeki integralleri kullanır.
:::

::: figure fig:stei-iteration {fig=n15-stei-iteration width=0.8}
@ex:stei-annulus içindeki iki matris için, $k = 0, 1, 2, 3$ olmak üzere, $|M_k - I|$'nın en büyük değeri, logaritmik ölçekte. Çember üzerindeki matris için ondalık ayırıcıdan sonraki sıfırların sayıları $0, 1, 3, 7$'dir.
:::

## Her tersinir matris

$I$'ya yakın olmayan bir matrisi önce, elemanları tam fonksiyon olan bir matrise böleriz. Bunun için bir yaklaşım teoremine ihtiyacımız var.

::: lemma lem:stei-polynomials (Bir kutu üzerinde polinomlar) {lean="none: rests on the integral formula of Cauchy on a rectangle"}
$K \subseteq \mathbb{C}^m$ kapalı bir kutu ve $f$, $K$ yakınında holomorf bir fonksiyon olsun. O zaman $f$, $K$ üzerinde $z_1, \dots, z_m$'ye göre polinomların düzgün limitidir.
:::

::: proof
$S_j$, $K$'nin $z_j$ düzlemine izdüşümü olsun ve $R_j$, onun çevresinde, $f$, $R_1 \times \dots \times R_m$ yakınında holomorf olacak biçimde, biraz daha büyük kapalı bir dikdörtgen olsun. Cauchy formülünü birbiri ardına her değişkende uygularız. $z \in K$ için şu geçerlidir:
$$ f(z) = \frac{1}{(2\pi i)^m}\int_{\partial R_1} \cdots \int_{\partial R_m} \frac{f(\zeta)}{(\zeta_1 - z_1) \cdots (\zeta_m - z_m)} \, d\zeta_m \cdots d\zeta_1 . $$
İntegrali alınan fonksiyon $\zeta_j \in \partial R_j$ ve $z \in K$ için düzgün süreklidir. Demek ki Riemann toplamları integrale $z \in K$ üzerinde düzgün yakınsar. Bunlar, $\zeta_j \in \partial R_j$ olan $1/(\zeta_j - z_j)$ fonksiyonlarının çarpımlarının doğrusal bileşimleridir. Buna göre sabit bir $\zeta \notin S$ için $1/(\zeta - z)$'ye $S = S_j$ üzerinde $z$'ye göre polinomlarla yaklaşmak yeterlidir.

$S = \{z : s_1 \le \operatorname{Re} z \le s_2, \ s_3 \le \operatorname{Im} z \le s_4\}$ olsun; $s_1 = s_2$ ya da $s_3 = s_4$ olabilir. $\zeta$ noktası dört eşitsizlikten birini bozar. Demek ki kapalı bir yarı düzlem $S$'yi içerir, $\zeta$'yı içermez. Merkezi $c$ bu yarı düzlemin çok içerisinde olan büyük bir $|z - c| \le \rho$ diski $S$'yi içerir, $\zeta$'yı içermez. $z \in S$ için $|z - c| \le \rho < |\zeta - c|$'dir, dolayısıyla
$$ \frac{1}{\zeta - z} = \sum_{k \ge 0} \frac{(z - c)^k}{(\zeta - c)^{k + 1}} $$
$S$ üzerinde düzgün yakınsar. Kısmi toplamlar polinomdur.
:::

::: lemma lem:stei-cartan (Cartan lemması) {lean="none: rests on lem:stei-close and lem:stei-polynomials"}
$K'$ ve $K''$ yukarıdaki gibi kapalı kutular ve $M$, $K' \cap K''$ yakınında holomorf ve tersinir bir $p \times p$ matris olsun. O zaman $K' \cap K''$ yakınında $M = c'c''$'dir; burada $c'$ ve $c''$, $K'$ yakınında ve $K''$ yakınında holomorf ve tersinir matrislerdir.
:::

Bu, **holomorf matrisler üzerine Cartan lemması**dır (Cartan's lemma on holomorphic matrices).

::: proof
$M$, $N_{2s}(K' \cap K'')$ üzerinde tanımlı olacak biçimde bir $s \in (0, 1]$ seçin. $L$, $N_s(K' \cap K'')$'nin kapanışı olan kapalı kutu, $z_0$ da onun merkezi olsun.

*Üstellerin bir çarpımı.* $I$'yı $M$'ye tersinir matrislerin bir yoluyla bağlarız. Önce, $\det(I + \tau(M(z_0) - I))$, $\tau \in \mathbb{C}$'ye göre, $\tau = 0$'da $1$ olan bir polinomdur. Sonlu sayıda sıfırı vardır ve $\tau = 1$ bunlardan biri değildir. Demek ki $\mathbb{C}$'de $\tau = 0$'dan $\tau = 1$'e bu sıfırlardan kaçınan bir yolla gidebiliriz. Bu, $I$'dan sabit $M(z_0)$ matrisine giden bir yoldur. Sonra $M(z_0 + t(z - z_0))$, $0 \le t \le 1$, $M(z_0)$'dan $M(z)$'ye giden bir yoldur ve $L$ yakınında $z$'ye göre holomorftur. İkisi birlikte $L$ yakınında tersinir matrislerin sürekli bir $M_t$ ailesidir. $L$ üzerindeki düzgün süreklilik gereğince sonlu sayıda $0 = t_0 < \dots < t_k = 1$ parametresini, her $M_{t_{i - 1}}^{-1}M_{t_i}$'nin $L$ üzerinde, dolayısıyla $L$ yakınında da, $I$'ya uzaklığı $\frac12$'den küçük olacak biçimde seçebiliriz. Logaritma serisi böyle bir matrise, holomorf bir $g_i$ ile, $\exp(g_i)$ biçimini verir. Demek ki şu geçerlidir:
$$ M = \exp(g_1)\exp(g_2) \cdots \exp(g_k) \qquad \text{şunun yakınında: } L . $$ {#eq:stei-exponentials}

*Polinomlar.* @lem:stei-polynomials gereğince, $L$ üzerinde $g_i$'ye istediğimiz kadar yakın olan, elemanları polinom $G_i$ matrisleri vardır. $\tilde M = \exp(G_1) \cdots \exp(G_k)$ olsun. Bu matris $\mathbb{C}^m$ üzerinde holomorftur ve tersinirdir; tersi $\exp(-G_k) \cdots \exp(-G_1)$'dir. $G_i$'ler $g_i$'lere yeterince yakınsa $L$ üzerinde, @lem:stei-close içindeki $\varepsilon$ sayısıyla, $|M\tilde M^{-1} - I| \le \varepsilon$'dur. Demek ki $K' \cap K''$ yakınında $M\tilde M^{-1} = c'c''$ ve $M = c'(c''\tilde M)$'dir.
:::

::: check chk:stei-matrices
1. @eq:stei-one-step içindeki üç matrisi çarpın.
2. $m = 1$ ve $K' \cap K''$, $0$ noktası olsun. $s = 1$ ve $\eta = \frac12$ için @lem:stei-additive lemmasının ispatındaki $R$ hangi dikdörtgendir?
3. @lem:stei-cartan lemmasının ispatı, $K' \cap K''$'nin yalnızca kompakt bir küme değil, bir kutu olduğunu nerede kullanır?
:::
