---
title: "Saçılmayı hesaplamak"
source: content/N12-spectral-theory/12-scattering/08-scat-computing.md
source_hash: "9c162013"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$[-L, L]$'nin dışında sıfır olan bir potansiyel için katsayılar, @eq:scat-ode denklemini $[-L, L]$ üzerinde bir kez çözmekle bulunur. $V$'nin sabit olduğu bir parça üzerinde, $\kappa = \sqrt{k^2 - V}$ ile ($V > k^2$ ise karmaşık), çözüm kesin olarak bilinir:
$$ \begin{pmatrix} u \\ u' \end{pmatrix}(x + h) = \begin{pmatrix} \cos \kappa h & \frac{\sin \kappa h}{\kappa} \\ -\kappa \sin \kappa h & \cos \kappa h \end{pmatrix} \begin{pmatrix} u \\ u' \end{pmatrix}(x) . $$
Bu transfer matrisinin determinantı $1$'dir. $x_0$'daki bir $\alpha\delta$ nokta etkileşimi $u$'yu korur ve $u'$'ye $\alpha u(x_0)$ ekler. Pürüzsüz bir potansiyelin yerine, çok sayıda kısa parçanın orta noktalarındaki değerleri konur.

::: algorithm alg:scat-transfer (Transfer matrisleriyle katsayılar)
1. girdi: $k > 0$, $V_j$ değerleriyle $[x_{j-1}, x_j)$ parçaları ve nokta etkileşimleri; $x_L$ ve $x_R$ en dıştaki noktalar olsun
2. $x_R$'de $f_+$ çözümü olan $(u, u') = (e^{ikx_R}, ik e^{ikx_R})$ ile başlayın
3. her parçayı, transfer matrisinin tersiyle, her nokta etkileşimini $u' \mapsto u' - \alpha u$ ile geçerek sola ilerleyin
4. $x_L$'de $u = A e^{ikx} + B e^{-ikx}$ yazın, dolayısıyla $A = e^{-ikx_L} \frac{iku + u'}{2ik}$ ve $B = e^{ikx_L} \frac{iku - u'}{2ik}$'dir
5. $t = 1/A$ ve $r = B/A$ döndürün
:::

@def:scat-coefficients gereğince, $f_- = e^{-ikx}$ olan $x_L$'nin solunda $f_+ = A e^{ikx} + B e^{-ikx}$'tir, dolayısıyla $a = A$ ve $b = B$'dir.

```go file=examples/N12/scattering/scattering.go region=transfer
for j := n - 1; j >= 0; j-- {
    x := nodes[j]
    if j < n-1 && nodes[j+1] > x {
        h := nodes[j+1] - x
        kap := cmplx.Sqrt(complex(k*k-value(x+h/2), 0))
        c := cmplx.Cos(kap * complex(h, 0))
        s := sinc(kap * complex(h, 0))
        hs := complex(h, 0) * s // sin(kap h)/kap
        u, du = c*u-hs*du, kap*kap*hs*u+c*du
    }
    if a, ok := alpha[x]; ok && (j == 0 || nodes[j-1] < x) {
        du -= complex(a, 0) * u
    }
}
xl := complex(nodes[0], 0)
A := cmplx.Exp(-ik*xl) * (ik*u + du) / (2 * ik)
B := cmplx.Exp(ik*xl) * (ik*u - du) / (2 * ik)
```

`examples/N12/scattering` testleri, kuyular, engeller ve nokta etkileşimleri için $k$'nin $300$ değerinde $|r|^2 + |t|^2 = 1$ eşitliğini $10^{-12}$ hassaslıkla, @prop:scat-delta önermesinin formülünü $10^{-12}$ hassaslıkla, @ex:scat-square-well örneğinin kare kuyusunu $10^{-10}$ hassaslıkla ve @eq:scat-two-barriers eşitliğini kontrol eder. $[-20, 20]$'de kesilen ve $4000$ parça üzerinde örneklenen $-2 \operatorname{sech}^2 x$ için $|r|^2$, $10^{-7}$'nin altında kalır (yaklaşık $5 \cdot 10^{-8}$); hata, $h^2$ mertebesinden olan orta nokta kuralından ve $\pm 20$'nin ötesindeki, $e^{-40}$ mertebesinden olan kuyruklardan gelir. @fig:scat-reflectionless aynı kodla çizilmiştir.

Bir rezonans $|t|^2$'nin bir tepesi olarak görünür ve @eq:scat-breit-wigner, tepenin yakınında $1/|t|^2$'nin, $E$'ye göre, tepe noktası $E_r$'de olan bir parabole yakın olduğunu söyler.

::: algorithm alg:scat-breit-wigner (Breit-Wigner uydurması)
1. girdi: bir tepenin çevresinde $E_1 < \cdots < E_m$ enerjileri ve $T_i = |t|^2$ değerleri
2. en büyük $T_j$'yi ve solda $T_j/2$'de ya da onun altında olan sonuncusundan sağda $T_j/2$'de ya da onun altında olan ilkine kadar olan örnekleri alın
3. $s_i = E_i - E_j$ ile $1/T_i \approx c_0 + c_1 s_i + c_2 s_i^2$'yi en küçük karelerle uydurun
4. $E_r = E_j - \frac{c_1}{2c_2}$'yi, $v = c_0 - \frac{c_1^2}{4c_2}$ tepe noktası değerini, $P = 1/v$ yüksekliğini ve $\Gamma = 2\sqrt{v/c_2}$ genişliğini döndürün
:::

```go file=examples/N12/scattering/scattering.go region=fit
m := 0
for i := range T {
    if T[i] > T[m] {
        m = i
    }
}
lo, hi := m, m
for lo > 0 && T[lo] > T[m]/2 {
    lo--
}
for hi < len(T)-1 && T[hi] > T[m]/2 {
    hi++
}
if T[lo] > T[m]/2 || T[hi] > T[m]/2 || hi-lo < 2 {
    return 0, 0, 0, ErrInput
}
var g [3][4]float64
for i := lo; i <= hi; i++ {
    s := E[i] - E[m]
    phi := [3]float64{1, s, s * s}
    for a := 0; a < 3; a++ {
        for b := 0; b < 3; b++ {
            g[a][b] += phi[a] * phi[b]
        }
        g[a][3] += phi[a] / T[i]
    }
}
c, ok := solve3(g)
if !ok || !(c[2] > 0) {
    return 0, 0, 0, ErrInput
}
Er = E[m] - c[1]/(2*c[2])
low := c[0] - c[1]*c[1]/(4*c[2])
if !(low > 0) {
    return 0, 0, 0, ErrInput
}
```

@fig:scat-resonance içindeki birinci tepe için uydurma $E_r = 8.199$, $\Gamma = 0.414$ ve $P = 0.9995$ verir; @ex:scat-two-barriers örneğindeki $k_1$ kutbundan ise $E_r = 8.189$ ve $\Gamma = 0.412$ gelir. Uydurma, kutup eksene yakın olduğu için bu kadar iyidir; geniş tepeler için parabol yalnızca bir ilk tahmindir.

::: example ex:scat-packet (Paket ve katsayılar)
@fig:scat-opening içindeki paket $\psi_0(x) = c \, e^{-(x + 48)^2/256 + 0.4 i x}$'tir ve dalga sayılarının yoğunluğu $\propto e^{-128 (k - 0.4)^2}$, ortalaması $0.4$, yayılması $\frac{1}{16}$'dır. Her $e^{ikx}$ düzlem dalgası $|t(k)|^2$ olasılığıyla iletilir, dolayısıyla iletilen kütle $\int |\hat\psi_0|^2 |t|^2 = 0.7376$ olmalıdır; burada $|t|^2$, @fig:scat-reflectionless içindeki $a = 1$ eğrisidir; $k = 0.4$'ün kendisinde $|t|^2 = 0.7500$'dür. @alg:ston-split-step algoritmasının bölünmüş adım yöntemi, $0.01$ adımıyla $[-200, 200)$'ün $4096$ noktası üzerinde, paketin en yavaş parçasının kuyuyu henüz geçmediği $t = 120$'de $0.7365$ verir. $[-400, 400)$'ün $8192$ noktasıyla $t = 200$'de $0.73758$ verir ve beş basamağa kadar öngörü de $0.73758$'dir.
:::

::: check chk:scat-computing
1. Bir parçanın transfer matrisinin determinantının, $\kappa$ sanal olduğunda da, $1$ olduğunu kontrol edin.
2. @alg:scat-breit-wigner neden $|t|^2$'yi değil de $1/|t|^2$'yi uydurur?
:::
