---
title: Yapıştırma
source: content/G4-manifolds/06-vector-bundles/07-vbd-clutching.md
source_hash: "1216a5bd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S^2$ küresi, ekvator boyunca birbirine yapıştırılmış iki dairedir. Her dairenin üzerindeki demet bir çarpımdır ve bütün demet, iki çarpımın ekvator boyunca nasıl yapıştırıldığıyla belirlenir. Yapıştırma, matrislerden oluşan bir döngüdür. Bu kısım $TS^2$ teğet demetini bu yolla okur ve @thm:vbd-ts2-nontrivial teoremini ispatlar.

## Matris döngülerinden demetler

@eq:smf-stereographic içindeki, $S^2 \setminus \{ N \}$ üzerinde $\varphi_N$ ve $S^2 \setminus \{ S \}$ üzerinde $\varphi_S$ stereografik haritalarını kullanın. Bunların kesişimi $S^2 \setminus \{ N, S \}$, $\mathbf{u} = \varphi_N(p)$ koordinatında $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ kümesinin bir kopyasıdır. Ekvator $\lVert \mathbf{u} \rVert = 1$ çemberidir ve bu çemberin üzerinde @eq:smf-inversion gereğince $\varphi_S = \varphi_N$ olur. $S^1$ üzerindeki noktaları $\mathbf{u} = (\cos\theta, \sin\theta)$ biçiminde yazarız.

::: definition def:vbd-clutching (Yapıştırma fonksiyonu)
**Yapıştırma fonksiyonu** (clutching function), $c \colon S^1 \to \mathrm{GL}(k, \mathbb{R})$ biçiminde pürüzsüz bir dönüşümdür. $S^2$ üzerindeki $E_c$ demeti, $S^2 \setminus \{ N \}$, $S^2 \setminus \{ S \}$ örtüsü ve aşağıdaki geçiş fonksiyonu için @thm:vbd-cocycle teoreminin verdiği demettir:
$$ g_{SN}(p) = c\Big( \frac{\mathbf{u}}{\lVert \mathbf{u} \rVert} \Big) , \qquad \mathbf{u} = \varphi_N(p) \ne \mathbf{0} . $$ {#eq:vbd-clutching}
Tersine, $E$, $S^2$ üzerinde $k$ rankında bir demetse ve $S^2 \setminus \{ N \}$ ile $S^2 \setminus \{ S \}$ üzerinde yerel aşikârlaştırmaları varsa, $E$'nin yapıştırma fonksiyonu, onun ekvator üzerindeki $g_{SN}$ geçiş fonksiyonudur.
:::

İki kümeyle koçevrim koşulu yalnızca $g_{NS} = g_{SN}^{-1}$ ister, bu yüzden her pürüzsüz $c$ dönüşümü bir demet verir. $c = I$ sabit döngüsü aşikâr demeti verir. $k = 2$ için, $m$ bir tam sayı olmak üzere $m\theta$ açısıyla dönme olan $R_m(\theta)$ döngüleri, rankı $2$ olan $E_{R_m}$ demetlerini verir. Koordinat aşikârlaştırmalarıyla teğet demet için @eq:vbd-ts2-transition şu yapıştırma fonksiyonunu verir:
$$ c_{TS^2}(\theta) = I - 2\mathbf{u}\mathbf{u}^{\mathsf T} = \begin{pmatrix} -\cos 2\theta & -\sin 2\theta \\ -\sin 2\theta & \cos 2\theta \end{pmatrix} . $$ {#eq:vbd-ts2-clutching}
Bu, $\mathbf{u}$'ya ortogonal doğruya göre yansımadır. $\lVert \mathbf{u} \rVert = r$ çemberinde geçiş fonksiyonu, aynı matrisin $r^{-2}$ katıdır.

## Bir matris döngüsünün dolanım sayısı

$A(0) = A(2\pi)$ olan bir $A \colon [0, 2\pi] \to \mathrm{GL}(2, \mathbb{R})$ döngüsü için, $A(\theta)\mathbf{e}_1$ ilk sütunu hiçbir zaman $\mathbf{0}$ olmaz. Dolayısıyla $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ içinde kapalı bir eğridir. Bu eğrinin $\mathbf{0}$ etrafındaki [[winding-number|dolanım sayısı]]na döngünün $w(A)$ dolanım sayısı deriz. $A(\theta)$'nın determinantı hiçbir zaman $0$ olmaz, bu yüzden işareti döngü boyunca değişmez.

::: example ex:vbd-winding-examples (Üç dolanım sayısı)
1. $R_m$ dönme döngüsünün ilk sütunu $(\cos m\theta, \sin m\theta)$'dır, bu yüzden $w(R_m) = m$ ve $\det R_m = 1$.
2. @eq:vbd-ts2-clutching ifadesinin ilk sütunu $(-\cos 2\theta, -\sin 2\theta)$'dır; bu, $2\theta + \pi$ açısındaki noktadır. Orijinin etrafında iki kez döner, bu yüzden $w(c_{TS^2}) = 2$ ve $\det c_{TS^2} = -1$.
3. Sabit bir döngünün dolanım sayısı $0$'dır.
:::

::: lemma lem:vbd-winding-homotopy (Deformasyonlar dolanım sayısını korur)
$0 \le s \le 1$ ve $0 \le \theta \le 2\pi$ için $A_s(\theta)$, $A_s(0) = A_s(2\pi)$ olan tersinir $2 \times 2$ matrisler olsun. $A_s(\theta)$ ve $\partial_\theta A_s(\theta)$, $(s, \theta)$ bakımından sürekli olsun. O zaman $w(A_s)$, $s$'ye bağlı değildir.
:::

::: proof
$\boldsymbol{\gamma}_s(\theta) = A_s(\theta)\mathbf{e}_1 = (x, y)$ olsun. @eq:li-winding gereğince
$$ w(A_s) = \frac{1}{2\pi} \int_0^{2\pi} \frac{x \, \partial_\theta y - y \, \partial_\theta x}{x^2 + y^2} \, d\theta . $$
Payda hiçbir zaman $0$ olmadığından, integrand kompakt $[0, 1] \times [0, 2\pi]$ dikdörtgeni üzerinde süreklidir. Dolayısıyla düzgün süreklidir ve integral $s$'nin sürekli bir fonksiyonudur. @thm:winding-integer gereğince bu fonksiyon tam sayı değerleri alır. $[0, 1]$ aralığından $\mathbb{Z}$'ye giden sürekli bir fonksiyon, ara değer teoremi gereğince sabittir.
:::

::: proposition prop:vbd-clutching-degree (TS^2'nin yapıştırma fonksiyonu iki kez döner)
$TS^2$'nin @eq:vbd-ts2-clutching yapıştırma fonksiyonunun dolanım sayısı $2$, determinantı $-1$'dir. $\lVert \mathbf{u} \rVert = r$ çemberlerinin her birinde $g_{SN}$ geçiş fonksiyonunun da dolanım sayısı $2$'dir.
:::

::: proof
İlk kısım @ex:vbd-winding-examples örneğinden çıkar. $r$ yarıçaplı çemberde matris $r^{-2} c_{TS^2}(\theta)$'dır ve pozitif çarpan ilk sütunun açısını değiştirmez.
:::

@fig:vbd-clutching, iki yarım küreyi koordinat çatılarıyla ve $c_{TS^2}$'nin iki kez dönen ilk sütununu gösterir.

::: figure fig:vbd-clutching {fig=g4-vbd-clutching width=1.0}
(a) Ekvatorun on iki noktasında, $\varphi_N$'nin (mavi) ve $\varphi_S$'nin (turuncu) $\partial/\partial u^1$ koordinat vektörüyle küre. İki çatı @eq:vbd-ts2-clutching ile yapıştırılır. (b) $c_{TS^2}(\theta)$'nın ilk sütunu, $\theta$'nın on iki değeri için $(\cos\theta, \sin\theta)$ noktasında çizilmiştir. Nokta bir kez dolaşırken sütun iki kez döner.
:::

Bilgisayar dolanım sayısını örneklerden okur. Bir örnekten sonrakine açı adımı $(-\pi, \pi]$ içinde alınır ve adımlar toplanır.

::: algorithm alg:vbd-clutching (Bir matris döngüsünün dolanım sayısı)
Girdi: tersinir $2 \times 2$ matrislerden oluşan bir $A$ döngüsü ve bir $n$ örnek sayısı.

1. $j = 0, 1, \dots, n$ için $\theta_j = 2\pi j / n$ olsun ve $\mathbf{a}_j$, $A(\theta_j)$'nın ilk sütunu olsun. $\det A(\theta_j)$'nın $\det A(0)$ ile aynı işarette olduğunu kontrol edin.
2. $j = 1, \dots, n$ için $\delta_j$, $\mathbf{a}_{j-1}$'den $\mathbf{a}_j$'ye $(-\pi, \pi]$ içindeki açı olsun; bunu vektörel çarpım ile iç çarpımın $\operatorname{atan2}$ değeri olarak hesaplayın.

Çıktı: $w = \frac{1}{2\pi} \sum_j \delta_j$ ve determinantın işareti.
:::

```go file=examples/G4/bundle/bundle.go region=clutching
// Loop is a loop of invertible 2 by 2 matrices, a map of the angle t in [0, 2 pi] with Loop(2 pi) = Loop(0).
type Loop func(t float64) Mat2

// Det returns the determinant of A.
func Det(A Mat2) float64 { return A[0][0]*A[1][1] - A[0][1]*A[1][0] }

// ErrDet reports a loop whose determinant is 0 or changes its sign at a sample point.
var ErrDet = errors.New("bundle: the determinant vanishes or changes its sign along the loop")

// Winding returns the winding number of the loop A, sampled at the n angles 2 pi k/n, and the sign of its
// determinant. The determinant must keep one sign, so the loop stays in one of the two parts of GL(2, R). The winding
// number is the sum of the angle steps of the first column, each step taken in (-pi, pi], divided by 2 pi. It is
// correct when each true step is less than pi in size, which holds for n large enough.
func Winding(A Loop, n int) (w float64, sign int, err error) {
    col := func(t float64) Vec2 { M := A(t); return Vec2{M[0][0], M[1][0]} }
    d0 := Det(A(0))
    if d0 == 0 {
        return 0, 0, ErrDet
    }
    sum := 0.0
    prev := col(0)
    for k := 1; k <= n; k++ {
        t := 2 * math.Pi * float64(k) / float64(n)
        if Det(A(t))*d0 <= 0 {
            return 0, 0, ErrDet
        }
        c := col(t)
        sum += math.Atan2(prev[0]*c[1]-prev[1]*c[0], prev[0]*c[0]+prev[1]*c[1])
        prev = c
    }
    sign = 1
    if d0 < 0 {
        sign = -1
    }
    return sum / (2 * math.Pi), sign, nil
}

// TS2Clutching is the clutching map of TS^2 for the stereographic charts: the transition from North to South on the
// circle |u| = r, at the angle t. On the equator r = 1 it is the reflection I - 2 u u^T.
func TS2Clutching(r float64) Loop {
    return func(t float64) Mat2 { return InversionJacobian(Vec2{r * math.Cos(t), r * math.Sin(t)}) }
}

// Rotation returns the loop of rotations by the angle k t.
func Rotation(k float64) Loop {
    return func(t float64) Mat2 {
        c, s := math.Cos(k*t), math.Sin(k*t)
        return Mat2{{c, -s}, {s, c}}
    }
}
```

`TestWinding` testi, $n = 100$ ile $r = 0.3$, $1$ ve $2.5$ çemberlerindeki geçiş fonksiyonu için determinant işareti $-1$ olmak üzere $w = 2.000000000000$ bulur. Yöntem, açının her gerçek adımı $\pi$'den küçük olduğunda doğrudur. $n = 3$ ile $c_{TS^2}$'nin gerçek adımları $4\pi/3$'tür, her biri $-2\pi/3$ okunur ve çıktı $-1$ olur. $n = 5$ ve $n = 8$ ile çıktı yine $2$'dir (@exr:vbd-compute).

## S^2'nin teğet demeti aşikâr değildir

Şimdi @thm:vbd-ts2-nontrivial teoremini ispatlayalım. $X_1, X_2$'nin $TS^2$'nin global bir çatısı olduğunu varsayın. $S^2 \setminus \{ N \}$ üzerinde, $\varphi_N$ koordinatlarında $X_j = \sum_i a_{ij} \, \partial/\partial u^i$ yazın. Bu, $a \colon S^2 \setminus \{ N \} \to \mathrm{GL}(2, \mathbb{R})$ biçiminde pürüzsüz bir dönüşüm verir. $X_1, X_2$ bir taban olduğu için değerleri $\mathrm{GL}(2, \mathbb{R})$ içindedir. Aynı biçimde $\varphi_S$ koordinatları, pürüzsüz bir $b \colon S^2 \setminus \{ S \} \to \mathrm{GL}(2, \mathbb{R})$ dönüşümü verir. Kesişimde $b$'nin sütunları, $a$'nın $g_{SN}$ ile değiştirilmiş sütunlarıdır, yani $b = g_{SN} \, a$ ve
$$ g_{SN}(p) = b(p) \, a(p)^{-1} , \qquad p \in S^2 \setminus \{ N, S \} . $$ {#eq:vbd-frame-split}
Şimdi ekvatoru kutuplara doğru büzün. $0 \le s \le 1$ için şunu tanımlayın:
$$ A_s(\theta) = b\big( \varphi_S^{-1}((1 - s)\mathbf{u}) \big) \, a\big( \varphi_N^{-1}((1 - s)\mathbf{u}) \big)^{-1} , \qquad \mathbf{u} = (\cos\theta, \sin\theta) . $$
$\varphi_S^{-1}((1 - s)\mathbf{u})$ noktası ekvatordan $b$'nin tanımlı olduğu $N$'ye gider, $\varphi_N^{-1}((1 - s)\mathbf{u})$ ise $a$'nın tanımlı olduğu $S$'ye gider. Böylece $A_s(\theta)$ tersinirdir ve $(s, \theta)$ bakımından pürüzsüzdür. $s = 0$ için iki nokta da ekvatorun $\mathbf{u}$ noktasıdır ve @eq:vbd-frame-split gereğince $A_0 = c_{TS^2}$ olur. $s = 1$ için $A_1(\theta) = b(N) \, a(S)^{-1}$ döngüsü sabittir. @lem:vbd-winding-homotopy gereğince $w(c_{TS^2}) = w(A_1) = 0$ olur. Bu, @prop:vbd-clutching-degree ile çelişir, dolayısıyla global çatı yoktur.

Aynı argüman daha fazlasını gösterir. İki kapak üzerinde aşikârlaştırmaları olan $S^2$ üzerindeki bir demet aşikârsa, yapıştırma fonksiyonu sabit bir döngüye deforme edilebilir ve dolanım sayısı $0$'dır. Bu yüzden $m \ne 0$ için $E_{R_m}$ aşikâr değildir. $S^2$ üzerinde rankı $2$ olan yönlendirilmiş demetlerin izomorfizma sınıflarının, determinantı pozitif bir yapıştırma fonksiyonunun dolanım sayısı aracılığıyla tam sayılara karşılık geldiği gösterilebilir [@steenrod1951]. $\varphi_S$ haritasını $(u^1, u^2) \mapsto (u^1, -u^2)$ yansımasıyla değiştirirsek, $TS^2$'nin yapıştırma fonksiyonu dolanım sayısı $-2$ olan bir dönme döngüsü olur (@exr:vbd-clutching-ts2). Haritaların belirlediği işaret farkıyla $2$ sayısı bir rastlantı değildir: o, $S^2$'nin Euler karakteristiğidir ve Bölüm 10 ona yeniden rastlar.

## Çember üzerindeki doğru demetleri

Çember, iki yerde yapıştırılmış iki yaydır ve üzerindeki bir doğru demeti iki işaretle belirlenir. Sonraki teorem, $S^1$ üzerinde yalnızca iki doğru demeti olduğunu söyler.

::: theorem thm:vbd-line-bundles-circle (Çember üzerindeki doğru demetleri)
$S^1$ üzerindeki her pürüzsüz doğru demeti, $E_0$ silindirine ya da $E_1$ Möbius şeridine izomorftur, ikisine birden değil.
:::

::: proof
$L$, $S^1$ üzerinde bir doğru demeti olsun. Her noktanın, üzerinde $L$'nin aşikâr olduğu bir komşuluğu vardır. $\eta = 0.1$ alın. Kompaktlık gereğince, yeterince büyük $m \ge 3$ için $L$, $j = 1, \dots, m$ olmak üzere açıları $(2\pi(j - 1) - \eta)/m$ ile $(2\pi j + \eta)/m$ arasında olan her $I_j$ açık yayı üzerinde aşikârdır. O zaman, indisler $m$ modülünde alınırsa, $I_j$ yalnızca $I_{j-1}$ ve $I_{j+1}$ ile kesişir ve her $I_j \cap I_{j+1}$ kesişimi bağlantılı olan kısa bir yaydır. $I_j$ üzerinde $\Phi_j$ yerel aşikârlaştırmalarını sabitleyin.

$g_{j, j+1}$ geçiş fonksiyonu, bağlantılı $I_j \cap I_{j+1}$ yayı üzerinde sıfırı olmayan sürekli bir fonksiyondur, bu yüzden sabit bir $\epsilon_j$ işareti taşır. $\epsilon(L) = \epsilon_1 \cdots \epsilon_m$ olsun. $I_j$ üzerindeki her başka aşikârlaştırma $\lambda_j \Phi_j$ biçimindedir; burada $\lambda_j$, $I_j$ yayı üzerinde sıfırı olmayan bir fonksiyondur, yani sabit işaretlidir. Yeni geçiş fonksiyonları $\lambda_j g_{j, j+1} / \lambda_{j+1}$'dir. Her $\lambda_j$ çarpıma iki kez girer, bu yüzden $\epsilon(L)$ aşikârlaştırmalara bağlı değildir. Bir $L \to L'$ izomorfizması, $L'$ aşikârlaştırmalarını geçiş fonksiyonları aynı olan $L$ aşikârlaştırmalarına taşır, bu yüzden $\epsilon(L) = \epsilon(L')$.

$\epsilon(L) = 1$ olsun. $\epsilon_1 = -1$ ise $\Phi_2$'nin işaretini değiştirin, yeni $\epsilon_2 = -1$ ise $\Phi_3$'ün işaretini değiştirin ve böyle $\Phi_m$'ye kadar sürdürün. O zaman $\epsilon_1 = \dots = \epsilon_{m-1} = 1$ olur ve $\epsilon_m = \epsilon(L) = 1$'dir. Artık bütün geçiş fonksiyonları pozitiftir. $I_j$ üzerinde $\sigma_j = \Phi_j^{-1}(\cdot, 1)$ olsun ve $\psi_j$, @thm:pou-partition-exists gereğince $\operatorname{supp} \psi_j \subseteq I_j$ olan, $S^1$ üzerinde pürüzsüz bir birimin ayrışımı olsun. $s = \sum_j \psi_j \sigma_j$ kesiti pürüzsüzdür. $p \in I_l$ noktasında, değeri $\Phi_l$ aşikârlaştırmasında $\sum_j \psi_j(p) \, g_{lj}(p)$'dir; bu, $p \in I_j$ olan $j$'ler üzerinden bir toplamdır. Her $g_{lj}(p)$ pozitiftir ve $\psi_j(p)$'ler negatif değildir ve toplamları $1$'dir, bu yüzden bu değer pozitiftir. Böylece $s$'nin sıfırı yoktur ve @thm:vbd-frame-trivial gereğince $L$ aşikârdır.

Möbius şeridi için $\Phi_j$'leri, $I_j$'nin açıları yukarıdaki aralıkta olacak biçimde @eq:vbd-mobius-chart ifadesinden alın. $j < m$ için $I_j \cap I_{j+1}$ üzerinde ikisi de aynı açıyı kullanır, bu yüzden $g_{j, j+1} = 1$. $I_m \cap I_1$ üzerinde $\Phi_1$'in açısı, $\Phi_m$'nin açısından $2\pi$ eksiktir ve @prop:vbd-mobius ispatındaki gibi $g_{m, 1} = -1$ olur. Böylece $\epsilon(E_1) = -1$, $\epsilon(E_0) = 1$ ve iki demet izomorf değildir.

$\epsilon(L) = -1$ olsun. $\mathrm{Hom}(E_1, L)$ demetinin geçiş fonksiyonları, @sec:vbd-constructions gereğince $g^L_{j, j+1} / g^{E_1}_{j, j+1}$'dir ve işaretleri $\epsilon_j(L) \, \epsilon_j(E_1)$'dir. Bunların çarpımı $(-1)(-1) = 1$ olduğundan $\mathrm{Hom}(E_1, L)$ aşikârdır ve sıfırı olmayan bir $F$ kesiti vardır. O zaman $F$, her lifte izomorfizma olan bir $E_1 \to L$ demet homomorfizmasıdır ve @lem:vbd-fibrewise-iso gereğince bir izomorfizmadır.
:::

Böylece işaret çarpımı $\epsilon(L)$, çember üzerindeki doğru demetlerinin tam bir değişmezidir. Doğru demetlerinin tensör çarpımı onu çarpar, çünkü geçiş fonksiyonları çarpılır. Bu yüzden yine $E_1 \otimes E_1 \cong E_0$ olur ve $S^1$ üzerindeki doğru demetleri $\otimes$ altında iki elemanlı bir grup oluşturur. Bölüm 9 bu işarete, bir demetin yönlendirilebilirliği olarak yeniden rastlar.

::: check chk:vbd-clutching
1. $\theta \mapsto \operatorname{diag}(e^{\cos\theta}, 1) \, R_3(\theta)$ döngüsünün dolanım sayısı kaçtır?
2. Üç yaylı örtüsü ve geçiş işaretleri $\epsilon_1 = -1$, $\epsilon_2 = -1$, $\epsilon_3 = 1$ olan, $S^1$ üzerindeki doğru demeti için $\epsilon(L)$'yi bulun. Bu hangi demettir?
3. Dönme döngüleri için $w(R_m R_l) = m + l$ olduğunu gösterin.
:::
