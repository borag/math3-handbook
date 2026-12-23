---
title: "Bilineer bağıntılar"
source: content/G6-riemann-surfaces/07-abel-jacobi/03-ajac-bilinear.md
source_hash: "45841a09"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım $\int_X \theta \wedge \eta$'yı $\theta$ ve $\eta$'nın periyotlarından hesaplar. Holomorf diferansiyeller için sonuç, periyotlar arasında bir denklem ve bir eşitsizliktir ve bunlar periyot matrisine götürür.

## Formül

$X$, cinsi $g$ olan ve $a_1, b_1, \dots, a_g, b_g$ kanonik homoloji tabanı verilmiş kompakt bir Riemann yüzeyi olsun. Kapalı bir $\theta$ $1$-formu için $A_i(\theta) = \int_{a_i} \theta$ ve $B_i(\theta) = \int_{b_i} \theta$ yazın. Bunlar $\theta$'nın *A-periyotları* ve *B-periyotlarıdır*.

::: theorem thm:ajac-bilinear (Riemann'ın bilineer bağıntıları) {lean="none: the proof integrates differentials over a canonical basis and uses the theorem of Stokes on the cut surface, and Mathlib has no differential forms on a manifold"}
1. $X$ üzerindeki $\theta$ ve $\eta$ kapalı karmaşık $1$-formları için
$$ \int_X \theta \wedge \eta = \sum_{i=1}^g \big( A_i(\theta) B_i(\eta) - B_i(\theta) A_i(\eta) \big) . $$ {#eq:ajac-bilinear}
2. $\omega, \omega' \in \Omega(X)$ için $\sum_i \big( A_i(\omega) B_i(\omega') - B_i(\omega) A_i(\omega') \big)$ toplamı $0$'dır.
3. $\omega \neq 0$ olan $\omega \in \Omega(X)$ için
$$ \operatorname{Im} \sum_{i=1}^g \overline{A_i(\omega)} \, B_i(\omega) = \frac{i}{2} \int_X \omega \wedge \bar\omega > 0 . $$ {#eq:ajac-positivity}
:::

::: proof
1. $\eta_c$, @eq:ajac-dual-form içindeki formlar olsun ve $\theta' = \sum_j \big( A_j(\theta) \, \eta_{b_j} - B_j(\theta) \, \eta_{a_j} \big)$ olsun. $\eta_c$'nin $a$ boyunca periyodu $a \cdot c$'dir. Demek ki @eq:ajac-canonical-table, $\int_{a_i} \theta' = A_i(\theta)$ ve $\int_{b_i} \theta' = - B_i(\theta) \, (b_i \cdot a_i) = B_i(\theta)$ verir. $\theta$ ve $\theta'$ formlarının periyotları aynıdır, dolayısıyla pürüzsüz bir $F$ fonksiyonuyla $\theta - \theta' = dF$'dir (@thm:sdf-period-map). Stokes teoremi gereğince $\int_X dF \wedge \eta = \int_X d(F \eta) = 0$'dır. Buradan
$$ \int_X \theta \wedge \eta = \sum_j \Big( A_j(\theta) \int_X \eta_{b_j} \wedge \eta - B_j(\theta) \int_X \eta_{a_j} \wedge \eta \Big) , $$
çıkar ve @eq:ajac-dual-form gereğince sağdaki iki integral $B_j(\eta)$ ve $A_j(\eta)$'dır.

2. Bir haritada $\omega \wedge \omega' = f f' \, dz \wedge dz = 0$'dır.

3. $\bar\omega$'nın periyotları $\omega$'nınkilerin eşlenikleridir. Demek ki 1. madde, $A_i = A_i(\omega)$ ve $B_i = B_i(\omega)$ ile, $\int_X \omega \wedge \bar\omega = \sum_i (A_i \bar B_i - B_i \bar A_i) = - 2i \operatorname{Im} \sum_i \bar A_i B_i$ verir. $\frac{i}{2}$ ile çarpın. Sonuç, @thm:sdf-positivity gereğince pozitiftir.
:::

2\. ve 3. maddeler **Riemann'ın bilineer bağıntıları**dır (Riemann bilinear relations). Kısım 7.2'deki $a$ ve $b$ çevrimleriyle $\mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$ simidi üzerinde $\theta = dx$ ve $\eta = dy$ alın. O zaman $\int_X dx \wedge dy = 1$, $A(\theta) = B(\eta) = 1$ ve $B(\theta) = A(\eta) = 0$'dır ve bu, @eq:ajac-bilinear eşitliğindeki işareti doğrular.

## Kesilmiş yüzeyin resmi

Riemann, formülü yüzeyi kesip açarak buldu. $a_i, b_i$ çevrimlerinin, $X$ üzerinde, @fig:ajac-cut-open içindeki gibi, onu $4g$ kenarlı bir $P$ çokgenine kesen parçalı pürüzsüz eğriler olduğunu varsayın. $P$ basit bağlantılıdır, dolayısıyla $P$ üzerinde $\theta = dF$'dir ve Stokes teoremi gereğince $\int_X \theta \wedge \eta = \int_{\partial P} F \eta$'dır.

$F$'nin, $a_i$ ve $a_i^{-1}$'in birbirine yapıştırılan noktalarındaki değerlerinin farkı $B_i(\theta)$'dır, $b_i$ ve $b_i^{-1}$'in birbirine yapıştırılan noktalarındaki değerlerinin farkı ise $- A_i(\theta)$'dır. Demek ki bu dört kenar $A_i(\theta) B_i(\eta) - B_i(\theta) A_i(\eta)$ verir ve $i$ üzerinden toplam @eq:ajac-bilinear eşitliğidir. @exr:ajac-cut-open ayrıntıları tamamlar.

Bu akıl yürütme pürüzsüz eğriler gerektirir ve $X$ ile çokgen arasındaki homeomorfizma yalnızca süreklidir. Bizim ispatımız yalnızca çevrimlerin sınıflarını kullanır.

::: figure fig:ajac-cut-open {fig=g6-ajac-cut-open width=0.62}
Kesilmiş $P$ yüzeyinin sınırının, $a_i$, $b_i$, $a_i^{-1}$, $b_i^{-1}$ kenarlarını içeren bir kısmı. $x$ ve $x'$ noktaları $X$'in aynı noktasıdır, $y$ ve $y'$ de öyledir. $dF = \theta$ olan $F$ fonksiyonu $x$'ten $x'$'e $B_i(\theta)$ kadar, $y$'den $y'$'ye $- A_i(\theta)$ kadar büyür.
:::

## Periyot matrisi

::: proposition prop:ajac-normalized (Normalleştirilmiş taban) {lean="none: the proof uses the bilinear relations of Riemann, which Mathlib does not have"}
$\omega \mapsto (A_1(\omega), \dots, A_g(\omega))$ ile verilen $\Omega(X) \to \mathbb{C}^g$ dönüşümü bir izomorfizmadır. Demek ki $\Omega(X)$'in, şu koşulu sağlayan yalnız bir $\omega_1, \dots, \omega_g$ tabanı vardır:
$$ A_k(\omega_j) = \int_{a_k} \omega_j = \delta_{kj} . $$ {#eq:ajac-normalized}
:::

::: proof
Bütün $A_i(\omega)$'lar $0$ ise @eq:ajac-positivity eşitliğinin sol tarafı $0$'dır, dolayısıyla $\omega = 0$'dır. Demek ki dönüşüm birebirdir ve iki uzayın da boyutu $g$'dir (@thm:hodg-dimension).
:::

::: definition def:ajac-period-matrix (Periyot matrisi) {lean="none: the definition uses the periods of holomorphic differentials over a canonical basis, which Mathlib does not have"}
$\omega_1, \dots, \omega_g$, $X$'in bir kanonik homoloji tabanı için @eq:ajac-normalized ile verilen normalleştirilmiş taban olsun. $X$'in bu homoloji tabanı için **periyot matrisi** (period matrix), elemanları $Z_{kj} = B_k(\omega_j) = \int_{b_k} \omega_j$ olan $g \times g$ $Z$ matrisidir.
:::

Birinci indis çevrim, ikincisi diferansiyeldir. Uygulamada $\Omega(X)$'in herhangi bir $\omega'_1, \dots, \omega'_g$ tabanıyla başlar ve $\mathcal{A} = (A_k(\omega'_j))$ ve $\mathcal{B} = (B_k(\omega'_j))$ matrislerini hesaplarız. $\omega_j = \sum_i \omega'_i M_{ij}$ normalleştirilmiş taban ise $\mathcal{A} M = I$'dır, dolayısıyla $M = \mathcal{A}^{-1}$ ve $Z = \mathcal{B} \mathcal{A}^{-1}$'dir.

::: proposition prop:ajac-symmetric (Simetri) {lean="none: the proof uses the bilinear relations of Riemann, which Mathlib does not have"}
Periyot matrisi simetriktir: $Z_{kj} = Z_{jk}$.
:::

::: proof
@thm:ajac-bilinear teoreminin 2. maddesi, $\omega_k$ ve $\omega_j$ için, $0 = \sum_i (\delta_{ik} Z_{ij} - Z_{ik} \delta_{ij}) = Z_{kj} - Z_{jk}$ olduğunu söyler.
:::

::: proposition prop:ajac-positive (Pozitif sanal kısım) {lean="none: the proof uses the bilinear relations of Riemann, which Mathlib does not have"}
$\operatorname{Im} Z$ gerçek simetrik matrisi pozitif tanımlıdır.
:::

::: proof
$t \neq 0$ olmak üzere $t \in \mathbb{R}^g$ ve $\omega = \sum_j t_j \omega_j \neq 0$ olsun. O zaman $A_k(\omega) = t_k$ ve $B_k(\omega) = \sum_j Z_{kj} t_j$'dir. @eq:ajac-positivity gereğince $0 < \operatorname{Im} \sum_{k, j} t_k Z_{kj} t_j = t^{\mathsf T} (\operatorname{Im} Z) \, t$'dir.
:::

$g = 1$ için matris, $\operatorname{Im} \tau > 0$ olan bir $\tau$ sayısıdır. Homoloji tabanına bağlıdır. $ps - qr = 1$ ile $a' = pa + qb$ ve $b' = ra + sb$ ise $\omega_1$'in $a'$ ve $b'$ boyunca periyotları $p + q\tau$ ve $r + s\tau$'dur, dolayısıyla
$$ \tau' = \frac{s \tau + r}{q \tau + p} . $$ {#eq:ajac-change}
Bu, $\operatorname{SL}_2(\mathbb{Z})$'nin üst yarı düzlem üzerindeki etkisidir.

::: example ex:ajac-fifth-periods ($y^2 = x^5 - 1$'in periyot matrisi)
$\zeta = e^{2\pi i/5}$ olsun ve $\omega'_1 = dx/y$, $\omega'_2 = x \, dx/y$ ile @fig:ajac-hyperelliptic-basis içindeki $c_1, \dots, c_4$ eğrilerini alın. $\rho(x, y) = (\zeta x, y)$ otomorfizması için $\rho^* \omega'_j = \zeta^j \omega'_j$'dir. Bu otomorfizma $c_k$'yi bir sonraki doğru parçasının üzerindeki bir eğriye, dolayısıyla $\pm c_{k+1}$'e götürür. Kesişim sayılarını korur. $\varepsilon = c_1 \cdot \rho(c_1) = \pm 1$ olsun. O zaman $k = 1, 2, 3$ için $c_{k+1} = \varepsilon \rho(c_k)$, $c_k \cdot c_{k+1} = 1$ olan bir seçimdir. $P_j = \int_{c_1} \omega'_j$ ve $t_j = \varepsilon \zeta^j$ ile $\int_{c_k} \omega'_j = t_j^{k-1} P_j$ elde ederiz, dolayısıyla $a_1 = c_1$, $b_1 = c_2$, $a_2 = c_1 + c_3$ ve $b_2 = c_4$ için
$$ \mathcal{A} = \begin{pmatrix} P_1 & P_2 \\ (1 + t_1^2) P_1 & (1 + t_2^2) P_2 \end{pmatrix} , \qquad \mathcal{B} = \begin{pmatrix} t_1 P_1 & t_2 P_2 \\ t_1^3 P_1 & t_2^3 P_2 \end{pmatrix} . $$ {#eq:ajac-fifth-ab}
$\omega'_1$ için @eq:ajac-positivity ile verilen pozitiflik $|P_1|^2 \operatorname{Im}(2 t_1 + t_1^3) > 0$'dır ve $\operatorname{Im}(2\zeta + \zeta^3) = 2 \sin 72^\circ - \sin 36^\circ > 0$'dır. Demek ki $P_1 \neq 0$ ve $\varepsilon = 1$'dir. Ayrıca $P_2 \neq 0$'dır, çünkü @prop:ajac-normalized gereğince $\mathcal{A}$ tersinirdir. $Z = \mathcal{B} \mathcal{A}^{-1}$'de $P_j$ sayıları birbirini götürür ve
$$ Z = \begin{pmatrix} 2i \sin 36^\circ & \dfrac{1}{\zeta + \zeta^2} \\[2ex] \dfrac{1}{\zeta + \zeta^2} & - \zeta^4 \end{pmatrix} \approx \begin{pmatrix} 1.17557 \, i & -0.19098 - 0.58779 \, i \\ -0.19098 - 0.58779 \, i & -0.30902 + 0.95106 \, i \end{pmatrix} . $$ {#eq:ajac-fifth-matrix}
Bu matris simetriktir. Sanal kısmın izi pozitif $2.12663$ sayısı, determinantı $0.77254$'tür, dolayısıyla sanal kısım pozitif tanımlıdır.
:::

## Periyotları hesaplamak

@eq:ajac-circle ile verilen $c_k$ eğrisi üzerinde $dx = - r_k \sin \varphi \, d\varphi$'dir, dolayısıyla $\sin \varphi$ çarpanı sadeleşir ve
$$ \int_{c_k} \frac{x^{j-1} \, dx}{y} = i \int_0^{2\pi} \frac{x^{j-1}}{s_k(x)} \, d\varphi , \qquad x = m_k + r_k \cos \varphi . $$ {#eq:ajac-circle-period}
İntegrali alınan fonksiyon, $w = e^{i \varphi}$'nin, birim çemberin çevresindeki bir dairesel halkada holomorf bir fonksiyonudur. Böyle fonksiyonlar için $n$ eşit adımlı yamuk kuralının hatası $n$ ile geometrik olarak düşer.

::: algorithm alg:ajac-periods ($y^2 = h(x)$'in periyot matrisi) {lean="none: the proof that the method is correct needs error bounds for the quadrature along the cycles, which Mathlib does not have"}
Girdi: $N = 2g + 1$ ya da $2g + 2$ olmak üzere, $h$'nin Kısım 7.2'deki gibi numaralanmış, birbirinden farklı $e_1, \dots, e_N$ kökleri ve çift sayı olan bir $n$ düğüm sayısı. Bu sayı, adım 1'deki seçimin sürekli $s_k$ kökünü izleyeceği kadar büyüktür.

Çıktı: $x^{j-1} dx/y$ diferansiyelleri için $\mathcal{A}$ ve $\mathcal{B}$ matrisleri ve $Z$.

1. $k = 1, \dots, 2g$ için, $0 \leq \nu < n$ olmak üzere $x_\nu = m_k + r_k \cos(2\pi\nu/n)$'yi ve $q_k(x_\nu)$'nün $s_\nu$ kareköklerini hesaplayın. $\nu \geq 1$ olan $s_\nu$ için $s_{\nu - 1}$'e daha yakın olan kökü alın.
2. $k \geq 2$ ise @eq:ajac-directions ile $u$'yu $c_{k-1}$ eğrisinden, $v$'yi $c_k$'den hesaplayın. $\operatorname{Im}(\bar u v) < 0$ ise bütün $s_\nu$'lerin işaretini değiştirin.
3. $1 \leq j \leq g$ için $C_{kj} = \frac{2 \pi i}{n} \sum_\nu x_\nu^{j-1}/s_\nu$ olsun.
4. $\mathcal{A}$'nın $i$. satırı $C$'nin $1, 3, \dots, 2i - 1$ numaralı satırlarının toplamı, $\mathcal{B}$'nin $i$. satırı $C$'nin $2i$ numaralı satırıdır.
5. $\mathcal{A}$, $\mathcal{B}$ ve $Z = \mathcal{B} \mathcal{A}^{-1}$'i döndürün.
:::

`periodmatrix` paketinin `Circles` fonksiyonu, $s_0$'ın yeri $e_{k+1}$ kökü ve $s_{n/2}$'nin yeri $e_k$ kökü olmak üzere, 1, 2 ve 3. adımları yerine getirir.

```go file=examples/G6/periodmatrix/periodmatrix.go region=circles
// Circles carries out steps 1 to 3 of the algorithm for y^2 = h(x). The
// slice e holds the 2g+1 or 2g+2 distinct roots of h, in the order of the
// text. Row k of the result holds the integrals of x^j dx/y, 0 <= j < g,
// along the curve over the segment from e[k] to e[k+1]. The signs are such
// that neighbours have the intersection number +1. The number n is even.
func Circles(e []complex128, n int) [][]complex128 {
    g := (len(e) - 1) / 2
    c := make([][]complex128, 2*g)
    var u complex128 // direction of the last curve at its end e[k]
    for k := range c {
        m, r := (e[k]+e[k+1])/2, (e[k+1]-e[k])/2
        x, s := make([]complex128, n), make([]complex128, n)
        for i := range x {
            x[i] = m + r*complex(math.Cos(2*math.Pi*float64(i)/float64(n)), 0)
            q := complex(1, 0)
            for l, root := range e {
                if l != k && l != k+1 {
                    q *= x[i] - root
                }
            }
            s[i] = cmplx.Sqrt(q)
            if i > 0 && cmplx.Abs(s[i]-s[i-1]) > cmplx.Abs(s[i]+s[i-1]) {
                s[i] = -s[i]
            }
        }
        sign := complex(1, 0)
        v := -1i * r * s[n/2]
        if k > 0 && imag(cmplx.Conj(u)*v) < 0 {
            sign = -1
        }
        u = sign * 1i * r * s[0]
        c[k] = make([]complex128, g)
        for i := range x {
            term := sign * complex(0, 2*math.Pi/float64(n)) / s[i]
            for j := range c[k] {
                c[k][j] += term
                term *= x[i]
            }
        }
    }
    return c
}
```

Kökleri $-1, 0, 1$ olan $y^2 = x^3 - x$ için program @eq:sdf-agm-period içindeki $5.24411510\ldots$ ve $5.24411510\ldots \, i$ periyotlarını bulur, dolayısıyla $Z = i$'dir. $y^2 = x^5 - 1$ için @eq:ajac-fifth-matrix ile $10^{-12}$ duyarlılığında uyuşur.

::: check chk:ajac-bilinear
1. @eq:ajac-bilinear eşitliğini $\mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$ üzerinde $\theta = dz$ ve $\eta = d\bar z$ için, $a = [0, 1]$ ve $b = [0, \tau]$ çevrimleriyle kontrol edin.
2. Sıfırdan farklı bir $\omega \in \Omega(X)$'in bütün periyotları gerçek olabilir mi? Bütün A-periyotları gerçek olabilir mi?
3. Bir program $Z = \left( \begin{smallmatrix} i & 2 \\ 2 & -i \end{smallmatrix} \right)$ döndürüyor. Bunun bir periyot matrisi olmadığını gösterin.
:::
