---
title: "Bir yükseltmenin hesaplanması"
source: content/G12-lie-groups/04-lie-correspondence/09-lcor-computing.md
source_hash: "3947f498"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayar bir yolu yalnızca sonlu sayıda noktada bilir. Onu adım adım yükseltiyoruz ve her adım yeterince küçük olmalıdır. Paket `examples/G12/lifting` içindedir.

## Bir dönme yolunun yükseltmesi

$180°$'den küçük bir dönme için $\operatorname{tr} A > -1$'dir. Bu dönmelerin $U$ açık kümesi üzerinde $\sigma(A) = (a, b, c, d)$, @eq:lgp-section ile verilen birim kuaterniyon olsun:
$$ a = \tfrac12\sqrt{1 + \operatorname{tr} A} , \qquad (b, c, d) = \frac{1}{4a}(A_{32} - A_{23}, \; A_{13} - A_{31}, \; A_{21} - A_{12}) . $$ {#eq:lcor-section}
Bu, $A$'nın üzerindeki iki kuaterniyondan gerçek kısmı pozitif olanıdır.

::: algorithm alg:lcor-lift (Bir dönme yolunun yükseltmesi)
Girdi: her $A_{k-1}^TA_k$'nin izi $-1$'den büyük olacak biçimde $A_0 = I, A_1, \dots, A_m$ dönmeleri. Çıktı: $\rho(q_k) = A_k$ olan $q_0, \dots, q_m$ birim kuaterniyonları.

1. $q_0 = 1$ alın.
2. $k = 1, \dots, m$ için $s = \sigma(A_{k-1}^TA_k)$'yi hesaplayın ve $q_k = q_{k-1}s$ alın.
3. $q_0, \dots, q_m$'yi döndürün.
:::

::: proposition prop:lcor-lift-correct (Algoritma yükseltmeyi verir) {lean="none: the statement uses the covering map from SU(2) onto SO(3), which this library has not defined yet"}
$A \colon [0, 1] \to SO(3)$, $A(0) = I$ olan sürekli bir yol olsun ve $\tilde A$, onun $1$'den başlayan, $SU(2)$'ye yükseltmesi olsun. $0 = t_0 < \dots < t_m = 1$, $t_{k-1} \le t \le t_k$ ve her $k$ için $\operatorname{tr}(A(t_{k-1})^TA(t)) > -1$ olacak biçimde olsun. O zaman $A_k = A(t_k)$ ile @alg:lcor-lift, $q_k = \tilde A(t_k)$ verir. Her yol için böyle bir alt bölüntü vardır.
:::

::: proof
$q_{k-1} = \tilde A(t_{k-1})$ olduğunu varsayın. $[t_{k-1}, t_k]$ üzerinde $q_{k-1}\sigma(A(t_{k-1})^TA(t))$ yolu süreklidir, $q_{k-1}$'de başlar ve $\rho$ onu $A(t_{k-1})A(t_{k-1})^TA(t) = A(t)$'ye gönderir. Demek ki yükseltmeler biricik olduğundan (@prop:covr-unique-lift) orada $\tilde A$'dır. $(s, t) \mapsto \operatorname{tr}(A(s)^TA(t))$ fonksiyonu düzgün süreklidir ve $s = t$ için $3$'tür. Demek ki yeterince küçük bütün adımlara izin vardır.
:::

```go file=examples/G12/lifting/lifting.go region=lift
// Section returns the unit quaternion with positive real part over a rotation by less than 180 degrees.
func Section(m Mat3) (Quat, error) {
    t := 1 + m[0][0] + m[1][1] + m[2][2]
    if t < 1e-12 {
        return Quat{}, errStep
    }
    a := math.Sqrt(t) / 2
    return Quat{a, (m[2][1] - m[1][2]) / (4 * a), (m[0][2] - m[2][0]) / (4 * a), (m[1][0] - m[0][1]) / (4 * a)}, nil
}

// Lift returns the lift of a path of rotations that starts at the identity.
func Lift(path []Mat3) ([]Quat, error) {
    q := []Quat{{1, 0, 0, 0}}
    for k := 1; k < len(path); k++ {
        s, err := Section(TransposeMul(path[k-1], path[k]))
        if err != nil {
            return nil, err
        }
        q = append(q, QuatMul(q[k-1], s))
    }
    return q, nil
}
```

::: example ex:lcor-lift-turns (Bir tur ve iki tur)
$\mathbf{e}_3$ ekseni çevresindeki dönmeleri $30°$'lik adımlarla alın. Her adım $s = \cos 15° + \sin 15° \, k \approx 0.9659 + 0.2588k$ verir. $0°$'den $360°$'ye $12$ adım vardır ve $q_{12} = s^{12} = \cos 180° + \sin 180° \, k = -1$'dir. Demek ki yükseltme $1$'den $-1$'e bir yoldur. $0°$'den $720°$'ye $24$ adım vardır ve $q_{24} = 1$'dir: yükseltme kapalıdır.
:::

::: pitfall pit:lcor-coarse (Çok uzun adımlar)
Algoritma çok uzun bir adımı göremez. Bir turu $180°$'lik iki adımda alın: o zaman $\operatorname{tr} = -1$'dir ve $\sigma$ tanımlı değildir. $450°$ kadar dönmeyi bir adımda alın: algoritma $90°$ kadar bir dönme görür ve $\cos 45° + \sin 45° \, k$ verir. Yükseltme ise $\cos 225° + \sin 225° \, k$'de biter ve bu, onun ters işaretlisidir.
:::

## $SL(2, \mathbb{R})$ içinde dolanım sayısı

$g = \begin{pmatrix} a & b \\ c & d \end{pmatrix} \in SL(2, \mathbb{R})$ olsun ve $P$ simetrik ve pozitif tanımlı olmak üzere $g = R(\theta)P$ olsun. $P = \begin{pmatrix} x & y \\ y & z \end{pmatrix}$ için bir çarpma şunu verir:
$$ a + d = (x + z)\cos\theta , \qquad c - b = (x + z)\sin\theta . $$ {#eq:lcor-polar-angle}
$x + z > 0$ olduğundan kutupsal çarpanın $\theta$ açısı, hiçbir zaman $0$ olmayan $(a + d, c - b)$ vektörünün açısıdır. O zaman $SL(2, \mathbb{R})$ içindeki kapalı bir $\gamma$ yolu, orijini çıkarılmış düzlemde kapalı bir yol verir. $w(\gamma)$, bu yolun orijin çevresindeki [[winding-number|dolanım sayısı]] olsun.

@thm:gsub-polar ve @cor:gsub-components gereğince $[\gamma] \mapsto w(\gamma)$, $0$'dan $2\pi$'ye dönmelerin yolunu $1$'e götüren $\pi_1(SL(2, \mathbb{R})) \cong \mathbb{Z}$ izomorfizmasıdır. Demek ki $I$'daki iki kapalı yol, ancak ve ancak dolanım sayıları aynı ise $SL(2, \mathbb{R})$ içinde birbirine deforme edilebilir. @prop:lcor-pi1-abelian gereğince
$$ w(t \mapsto \gamma(t)\delta(t)) = w(\gamma) + w(\delta) . $$ {#eq:lcor-winding-sum}

::: algorithm alg:lcor-winding (Kapalı bir yolun dolanım sayısı)
Girdi: $SL(2, \mathbb{R})$ içinde, $\theta$ açısı her birinden sonrakine $\pi$'den az değişecek biçimde $g_0, g_1, \dots, g_m = g_0$ matrisleri. Çıktı: dolanım sayısı.

1. Her $k$ için $g_k$'nin elemanlarından $z_k = (a + d) + i(c - b)$'yi hesaplayın.
2. $\delta_k$, $z_k\bar z_{k-1}$'in $(-\pi, \pi)$ içindeki argümanı olsun.
3. $(\delta_1 + \dots + \delta_m)/(2\pi)$'yi döndürün.
:::

```go file=examples/G12/lifting/lifting.go region=winding
// Winding returns the winding number of a closed path in SL(2, R).
func Winding(path []Mat2) (int, error) {
    sum, prev := 0.0, complex(0, 0)
    for k, g := range path {
        z := complex(g.A+g.D, g.C-g.B)
        if k > 0 {
            sum += cmplx.Phase(z * cmplx.Conj(prev))
        }
        prev = z
    }
    w := sum / (2 * math.Pi)
    if math.Abs(w-math.Round(w)) > 1e-6 {
        return 0, errors.New("lifting: the path is not closed")
    }
    return int(math.Round(w)), nil
}
```

::: example ex:lcor-winding (İki çarpanlı bir yol)
$D = \operatorname{diag}(3, \frac13)$ olsun ve $0 \le t \le 1$ için $\gamma(t) = R(4\pi t) \, D R(-2\pi t)D^{-1}$ olsun. $D$'yi $\operatorname{diag}(s, 1/s)$ üzerinden $I$'ya taşırsak ikinci çarpan $R(-2\pi t)$'ye deforme edilebilir. Demek ki @eq:lcor-winding-sum, $w(\gamma) = 2 - 1 = 1$ verir. @fig:lcor-winding yolu gösterir. $24$ adımla algoritma da $1$ verir.
:::

::: figure fig:lcor-winding {fig=g12-lcor-winding width=1.0}
(a) @ex:lcor-winding örneğindeki kapalı yol için $\frac12(a + d, c - b)$ noktaları. Bunlar açık birim diskin dışında kalır, çünkü $(a + d)^2 + (c - b)^2 = (a - d)^2 + (b + c)^2 + 4$'tür. (b) Yol boyunca $\theta$ açısı, $\mathbb{R}$'ye yükseltilmiş olarak. $0$'dan $2\pi$'ye gider, dolayısıyla açı başta azalsa da dolanım sayısı $1$'dir.
:::

::: check chk:lcor-computing
1. Bir dönme yolu bir eksen çevresinde $0°$'den $1080°$'ye gider. Yükseltmesi nerede biter?
2. $\begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$'nin kutupsal çarpanının $\theta$ açısını bulun.
3. $\gamma$, $SL(2, \mathbb{R})$ içinde, simetrik pozitif tanımlı matrislerden oluşan kapalı bir yol olsun. Dolanım sayısı nedir?
:::
