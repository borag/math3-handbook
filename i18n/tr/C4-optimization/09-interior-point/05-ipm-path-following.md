---
title: Doğrusal programlar için yol izleme
source: content/C4-optimization/09-interior-point/05-ipm-path-following.md
source_hash: "829ca097"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğrusal bir program için engel yönteminin daha keskin bir biçimi vardır. @eq:lpsx-standard standart biçimini ve @eq:lpsx-dual dualini alın; dual aylak değişken $s = c - A^{\mathsf T} y$ olsun. $A$'nın rankı $m$ olsun. $x \ge 0$ koşulunun engeli $-\sum_j \log x_j$'dir ve parametreyi $\mu = 1/t$ diye yazarız. Böylece merkezleme problemi “$Ax = b$ koşuluyla $\langle c, x \rangle - \mu \sum_j \log x_j$ ifadesini minimize edin” olur. Optimallik koşulları $x$, $y$ ve $s$'ye aynı biçimde davranır.

::: proposition prop:ipm-relaxed-kkt (Doğrusal programın merkezî yolu) {lean="none: the proof needs Lagrange multipliers for linear constraints with a long argument on the range of the transpose"}
$\mu > 0$ olsun ve $Ax = b$ koşulunu sağlayan $x > 0$ alın. O zaman $x$, ancak ve ancak şu koşulları sağlayan $y$ ve $s$ varsa $\{ Ax = b \}$ üzerinde $\langle c, x \rangle - \mu \sum_j \log x_j$ ifadesini minimize eder:
$$ A^{\mathsf T} y + s = c , \qquad x_j s_j = \mu \quad (j = 1, \dots, n) . $$ {#eq:ipm-relaxed-kkt}
Bu durumda $s > 0$ olur ve çiftin @eq:lpsx-gap boşluğu $\langle c, x \rangle - \langle b, y \rangle = \langle x, s \rangle = n \mu$ değerindedir.
:::

::: proof
$F(x) = \langle c, x \rangle - \mu \sum_j \log x_j$ fonksiyonu dışbükeydir ve gradyanı $c - \mu X^{-1} e$'dir; burada $X = \operatorname{diag}(x)$ ve $e = (1, \dots, 1)$. $x$ noktası, ancak ve ancak bu gradyan $A$'nın sıfır uzayına ortogonal ise, yani $A^{\mathsf T}$'nin görüntüsünde yer alıyorsa afin küme üzerinde $F$'yi minimize eder. Yani bir $y$ için $c - \mu X^{-1} e = A^{\mathsf T} y$ olur. $s = \mu X^{-1} e$ alın: o zaman $A^{\mathsf T} y + s = c$ ve $x_j s_j = \mu$ olur; tersi de doğrudur. Boşluk $\langle c, x \rangle - \langle Ax, y \rangle = \langle x, c - A^{\mathsf T} y \rangle = \langle x, s \rangle$ değerindedir.
:::

Demek ki merkezî yol, $(x(\mu), y(\mu), s(\mu))$ üçlülerinden oluşan bir eğridir. @eq:ipm-relaxed-kkt koşulları ise tamamlayıcı gevşeklik $x_j s_j = 0$ koşulunun $x_j s_j = \mu$ biçimine gevşetildiği doğrusal programın KKT koşullarıdır. $x, s > 0$ olan her nokta için
$$ \mu = \frac{\langle x, s \rangle}{n} $$
sayısına dualite ölçüsü denir. Merkezî yol üzerinde bu sayı parametredir; olurlu bir noktada ise boşluğun $n$'ye bölünmüş hâlidir. Yinelemelerini yolun yakınında tutan ve $\mu$'yu $0$'a götüren yönteme **yol izleme yöntemi** (path-following method) denir. Bu yöntem “yakınlığı” şöyle ölçer.

::: definition def:ipm-neighbourhood (Merkezî yolun komşuluğu)
$\theta \in (0, 1)$ için $\mathcal{N}_2(\theta)$ komşuluğu, $Ax = b$, $A^{\mathsf T} y + s = c$, $x > 0$, $s > 0$ koşullarını ve şu eşitsizliği sağlayan $(x, y, s)$ üçlülerinin kümesidir:
$$ \lVert XSe - \mu e \rVert \le \theta \mu , $$
burada $\mu = \langle x, s \rangle / n$ ve $S = \operatorname{diag}(s)$'dir.
:::

::: lean def:ipm-neighbourhood
:::

$\mathcal{N}_2(\theta)$ içinde her $x_j s_j$ çarpımı $(1 - \theta) \mu$ ile $(1 + \theta) \mu$ arasındadır. Geniş komşuluk ise küçük bir $\gamma$ için yalnızca $x_j s_j \ge \gamma \mu$ ister ve çok daha uzun adımlara izin verir [@wright1997, Bölüm 5].

## Newton adımı

@eq:ipm-relaxed-kkt denklemlerinde $\mu$ yerine $\sigma \mu$ hedefini alalım; $\sigma \in [0, 1]$ bir merkezleme parametresidir. O zaman $(x, y, s)$ için $n + m + n$ denklem elde ederiz. $XSe = \sigma \mu e$ dışında hepsi doğrusaldır. $(x, y, s)$ noktasından atılan bir Newton adımı şu sistemi çözer:
$$ \begin{bmatrix} A & 0 & 0 \\ 0 & A^{\mathsf T} & I \\ S & 0 & X \end{bmatrix} \begin{bmatrix} \Delta x \\ \Delta y \\ \Delta s \end{bmatrix} = \begin{bmatrix} r_p \\ r_d \\ r_c \end{bmatrix} , $$ {#eq:ipm-newton-system}
Burada artıklar $r_p = b - Ax$, $r_d = c - A^{\mathsf T} y - s$ ve $r_c = \sigma \mu e - XSe$'dir. Olurlu bir noktada $r_p = 0$ ve $r_d = 0$ olur. $\sigma = 1$ seçimi, aynı $\mu$'ya sahip yol noktasını hedefler; $\sigma = 0$ ise çözümü hedefler. Kısa adım yöntemi $1$'e yakın bir $\sigma$ ve tam adımı alır.

::: algorithm alg:ipm-short-step (Kısa adımlı yol izleme) {lean="none: the routine works with floating point numbers and a tolerance, and Mathlib has no specification for its output"}
Girdi: $(x, y, s) \in \mathcal{N}_2(0.4)$ noktası ve bir $\varepsilon > 0$ toleransı.
1. $\sigma = 1 - 0.4/\sqrt n$ olsun
2. $\mu = \langle x, s \rangle / n \ge \varepsilon$ iken:
3. | @eq:ipm-newton-system sistemini $r_p = 0$, $r_d = 0$ ve $r_c = \sigma \mu e - XSe$ ile çözün
4. | $(x, y, s) = (x + \Delta x, y + \Delta y, s + \Delta s)$ olsun
:::

`examples/C4/interior/` içindeki `ShortStep` fonksiyonunda döngü gövdesi şudur:

```go file=examples/C4/interior/primaldual.go region=short-step
rc := make([]float64, len(x)) // σμe − XSe
for j := range rc {
    rc[j] = sigma*mu - x[j]*s[j]
}
dx, dy, ds := Newton(lp.A, Factor(lp.A, x, s), x, s, zp, zd, rc) // rp = 0, rd = 0
x, y, s = step(x, 1, dx), step(y, 1, dy), step(s, 1, ds)
```

`Newton` fonksiyonu @eq:ipm-newton-system sistemini, bu bölümün sonundaki Bağlantı kısmında anlatılan normal denklemlerle çözer.

## Analiz

Adım, $x_j s_j$ çarpımlarını sistemin belirlediği doğrusal bir kısımla ve ikinci mertebeden $\Delta x_j \Delta s_j$ kısmıyla değiştirir. Analiz, ikinci mertebeden kısmı sınırlar.

::: proposition prop:ipm-newton-stays-near (İkinci mertebeden terim) {lean="none: the norm bounds on the Newton step need a long chain of estimates that Mathlib does not have"}
$(x, y, s) \in \mathcal{N}_2(\theta)$ olsun ve $(\Delta x, \Delta y, \Delta s)$, @eq:ipm-newton-system sistemini $r_p = 0$, $r_d = 0$ ve $r_c = \sigma \mu e - XSe$ ile çözsün. O zaman $\langle \Delta x, \Delta s \rangle = 0$ olur ve şu eşitsizlik sağlanır:
$$ \lVert \Delta X \Delta S e \rVert \le \frac{\theta^2 + n (1 - \sigma)^2}{2^{3/2} (1 - \theta)} \, \mu . $$
:::

İspatın planı üç adımdan oluşur; ayrıntılar @exr:ipm-newton-stays-near-proof alıştırmasında istenir.

1. $A \Delta x = 0$ ve $\Delta s = -A^{\mathsf T} \Delta y$ eşitlikleri $\langle \Delta x, \Delta s \rangle = 0$ sonucunu verir.
2. $\langle u, v \rangle \ge 0$ olan $u$ ve $v$ vektörleri için $u_j v_j \le \frac14 (u_j + v_j)^2$ sınırı, $U = \operatorname{diag}(u)$ ve $V = \operatorname{diag}(v)$ olmak üzere $\lVert UVe \rVert \le 2^{-3/2} \lVert u + v \rVert^2$ sonucunu verir. $D = XS^{-1}$ ile bu sınırı $u = D^{-1/2} \Delta x$ ve $v = D^{1/2} \Delta s$ vektörlerine uygulayın; üçüncü satıra göre bunlar için $u + v = (XS)^{-1/2} r_c$ olur.
3. $\sum_j x_j s_j = n \mu$ olduğundan $XSe - \mu e$ ve $e$ vektörleri ortogonaldir ve $\lVert r_c \rVert^2 = \lVert XSe - \mu e \rVert^2 + n (1 - \sigma)^2 \mu^2 \le (\theta^2 + n(1 - \sigma)^2) \mu^2$ olur. $\min_j x_j s_j \ge (1 - \theta) \mu$ değerine bölün.

::: theorem thm:ipm-short-step (Kısa adım yöntemi) {lean="none: Mathlib has no convergence results for interior point methods"}
@alg:ipm-short-step algoritması, $\mu_0$ dualite ölçüsüne sahip $(x_0, y_0, s_0) \in \mathcal{N}_2(0.4)$ noktasından başlasın. O zaman her yineleme $\mathcal{N}_2(0.4)$ içinde yer alır, $k$. yinelemenin dualite ölçüsü $\mu_k = \sigma^k \mu_0$ olur ve şu koşulu sağlayan her $k$ için $\mu_k < \varepsilon$ olur:
$$ k \ge 2.5 \sqrt n \, \log \frac{\mu_0}{\varepsilon} . $$
:::

İspatın planı üç adımdan oluşur; ayrıntılar @exr:ipm-short-step-proof alıştırmasında istenir.

1. @eq:ipm-newton-system sisteminin üçüncü satırı $(x_j + \Delta x_j)(s_j + \Delta s_j) = \sigma \mu + \Delta x_j \Delta s_j$ eşitliğini verir. $\langle \Delta x, \Delta s \rangle = 0$ ile $j$ üzerinden toplamak $\mu_+ = \sigma \mu$ sonucunu verir; dolayısıyla $X_+ S_+ e - \mu_+ e = \Delta X \Delta S e$ olur.
2. $\theta = 0.4$ ve $n(1 - \sigma)^2 = 0.16$ ile @prop:ipm-newton-stays-near, $\lVert \Delta X \Delta S e \rVert$ değerini $0.1886 \mu$ ile sınırlar; $\sigma \ge 0.6$ olduğundan bu değer en çok $\theta \sigma \mu = \theta \mu_+$ kadardır. Aynı sınır, $(x, s)$ noktasından $(x_+, s_+)$ noktasına giden doğru parçası boyunca da bütün çarpımları pozitif tutar; dolayısıyla $x_+ > 0$ ve $s_+ > 0$ olur.
3. $\sigma^k \le e^{-0.4 k / \sqrt n}$ olur ve bu değer, belirtilen $k$ için en çok $\varepsilon / \mu_0$ kadardır.

Sınır $\sqrt n$ gibi büyür ve her adım bir doğrusal sistem çözmeye mal olur. @fig:ipm-short-step içindeki resim, $n = 2$ olan bir problemde bir çalıştırmayı $x_j s_j$ çarpımlarının düzleminde gösterir.

::: figure fig:ipm-short-step {fig=c4-ipm-short-step width=0.75}
“$x_1 + x_2 = 1$, $x \ge 0$ koşullarıyla $x_1 + 2 x_2$ ifadesini minimize edin” problemi üzerinde, $x = (\frac12, \frac12)$, $y = -1$, $s = (2, 3)$ noktasından başlayan kısa adım yöntemi. Her nokta, logaritmik eksenlerde $(x_1 s_1, x_2 s_2)$ çarpım çiftidir. Kesikli köşegen merkezî yoldur, renkli bant ise $\mathcal{N}_2(0.4)$ komşuluğudur. Yöntem $\mu < 10^{-3}$ değerine $22$ adımda ulaşır ve ilk adımdan sonra noktalar köşegene yakındır.
:::

Bu garanti pratikte yavaştır. $\sigma = 1 - 0.4/\sqrt n$ ile her adım $\mu$'yu yalnızca az bir oranda küçültür. Bölüm 5'teki diyet problemini $n = 5$ olan standart biçimde alın. Yöntem, $\mu = 1$ olan merkezî yol noktasından başlar ve $\mu < 10^{-8}$ değerine $94$ adımda ulaşır; teoremin sınırı ise $103$'tür (`TestShortStep`). @fig:ipm-gap içindeki resim bu çalıştırmayı, bir sonraki kısmın $6$ adım atan yöntemiyle karşılaştırır.

::: figure fig:ipm-gap {fig=c4-ipm-gap width=0.8}
Diyet probleminde dualite ölçüsü $\mu_k$ ile $k$ adımının grafiği, logaritmik ölçekte. İlk çizgi, $\mu = 1$ olan merkezî noktadan başlayan kısa adım yöntemidir; $\sigma = 0.821$ ile eğimi $\log \sigma$ olan bir doğrudur. İşaretli noktalar, @sec:ipm-primal-dual kısmındaki Mehrotra yöntemidir; $x = s = e$, $y = 0$ noktasından başlar ve $6$ adımda $\mu \approx 4.9 \cdot 10^{-11}$ değerine ulaşır.
:::

::: check chk:ipm-path-following
@fig:ipm-short-step içindeki resmin problemi için başlangıç noktasının $\mathcal{N}_2(0.4)$ içinde olduğunu kontrol edin; $\sigma$ değerini ve $10$ adım sonraki dualite ölçüsünü hesaplayın. Sonra @eq:ipm-relaxed-kkt denklemlerini bu problem için $x_1$, $x_2$ ve $y$ bilinmeyenleriyle yazın.
:::
