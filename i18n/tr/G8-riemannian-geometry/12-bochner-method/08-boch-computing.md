---
title: "Hesaplamak"
source: content/G8-riemannian-geometry/12-bochner-method/08-boch-computing.md
source_hash: "4b782713"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir dönel küre üzerinde özdeğerler

$S$, metriği $W(s)^2 ds^2 + A(s)^2 d\theta^2$ olan bir küre olsun; burada $A$ yalnızca iki kutupta $0$'dır. $dt = \frac{W}{A} \, ds$ olan $t$ değişkenini kullanıyoruz. $-\infty$'dan $\infty$'a gider ve metrik $A^2(dt^2 + d\theta^2)$'dir. $m = 0, 1, 2, \dots$ ile $f = u(t) \cos m\theta$ için
$$ \Delta f = \frac{1}{A^2} (u'' - m^2 u) \cos m\theta , \qquad -\Delta f = \lambda f \iff u'' = (m^2 - \lambda A^2) u . $$ {#eq:boch-shooting}
Her özfonksiyon, böyle fonksiyonların ve $\sin m\theta$'lı olanların bir toplamıdır, çünkü $\theta$'ya göre Fourier katsayıları aynı denklemi sağlar. Demek ki her $m$ *frekans*ı için özdeğerlere ihtiyacımız var. Verilen bir $m$ için en küçüğünün bir $u_m > 0$ özfonksiyonu vardır; bu, Sturm teorisinin bir olgusudur. @eq:boch-shooting ile, $m$'nin $\lambda$ ve $l$'nin $\lambda'$ en küçük özdeğerleri için $(\lambda - \lambda') \int A^2 u_m u_l \, dt = (m^2 - l^2) \int u_m u_l \, dt$ elde ederiz. Demek ki en küçük özdeğer $m$ ile artar. $m = 0$ için $0$'dır. Dolayısıyla $\lambda_1$, $m = 0$ için ikinci ya da $m = 1$ için birinci özdeğerdir.

::: algorithm alg:boch-eigenvalue (Atışla birinci özdeğer)
Girdi: $A$ ve $W$ fonksiyonları, bir $h$ adımı, bir $m$ frekansı ve bir $j$ indisi.

1. Birinci kutba yakın bir noktadan ikincisine yakın bir noktaya kadar $0, \frac{h}{2}, h, \dots$ anlarında $A^2$'yi hesaplayın.
2. Bir $\lambda$ sayısı için @eq:boch-shooting denklemini başlangıçta $u = 1$ ve $u' = m$ ile çözün. Bu, kutupta sınırlı olan çözümdür. Sıfırlarını sayın. Son noktadan sonra $A$ hemen hemen $0$'dır. Demek ki $u$ orada doğrusaldır ya da $e^{mt}$ ile $e^{-mt}$'nin bir toplamıdır. $(u' + mu)u < 0$ ise bir sıfır ekleyin.
3. Sıfırların sayısı, $\lambda$'nın altındaki özdeğerlerin sayısıdır. $j$'inci özdeğeri ikiye bölmeyle bulun.
:::

```go file=examples/G8/bochner/eigenvalue.go region=below

// Below returns the number of eigenvalues less than lam for the frequency m.
// The slice a2 has A^2 at the times 0, h/2, h, ... and v is the derivative of u.
func Below(a2 []float64, h, m, lam float64) int {
    u, v, zeros := 1.0, m, 0
    for i := 0; i+2 < len(a2); i += 2 {
        q0, q1, q2 := m*m-lam*a2[i], m*m-lam*a2[i+1], m*m-lam*a2[i+2]
        u1, v1 := v, q0*u
        u2, v2 := v+h/2*v1, q1*(u+h/2*u1)
        u3, v3 := v+h/2*v2, q1*(u+h/2*u2)
        u4, v4 := v+h*v3, q2*(u+h*u3)
        old := u
        u += h / 6 * (u1 + 2*u2 + 2*u3 + u4)
        v += h / 6 * (v1 + 2*v2 + 2*v3 + v4)
        if (u < 0) != (old < 0) {
            zeros++
        }
    }
    if (v+m*u)*u < 0 {
        zeros++
    }
    return zeros
}
```

Adım 3'te bu teorinin, yine ispatsız, ikinci bir olgusunu kullanıyoruz. $\lambda$ büyürse $u$'nun sıfırları birinci kutba doğru hareket eder. $\lambda$ bir özdeğeri geçtiğinde ikinci kutupta bir sıfır daha içeri girer.

$h = 0.02$ ile birim küre için program, en çok $10^{-8}$ hatayla $\lambda_1 = 2$ verir. Yarı eksenleri $1, 1, c$ olan sferoitleri alıyoruz. @ex:rcur-spheroid gereğince $K$, $c^2$ ile $c^{-2}$ arasındadır, dolayısıyla $nk = 2\min(c^2, c^{-2})$'dir.

| $c$ | $m = 0$, ikinci | $m = 1$, birinci | $\lambda_1$ | $nk$ |
| --- | --- | --- | --- | --- |
| $0.5$ | $3.7407$ | $2.5751$ | $2.5751$ | $0.5$ |
| $1$ | $2$ | $2$ | $2$ | $2$ |
| $2$ | $0.7288$ | $1.5336$ | $0.7288$ | $0.5$ |

Uzun sferoit üzerinde birinci özfonksiyon yalnızca yüksekliğe bağlıdır. Yassı olanında, $m = 1$ ile, iki bağımsız birinci özfonksiyon vardır (@fig:boch-eigenvalue). Üçünün arasında, @thm:boch-obata teoreminin söylediği gibi, sınıra yalnızca küre ulaşır.

::: figure fig:boch-eigenvalue {fig=g8-boch-eigenvalue width=1.0}
$c = 0.5$, $1$ ve $2$ olan sferoitler üzerinde birinci özfonksiyonlar; seviye çizgileri $0$'da (kalın) ve maksimumun $\frac14$'ünün katlarındadır. Fonksiyon mavi parça üzerinde pozitiftir. Sayılar $\lambda_1$'dir.
:::

## Bir simit üzerinde harmonik bir form

Şimdi $\mathbb{R}^2/\mathbb{Z}^2$ üzerinde, elemanları $E, F, G$ olan bir metrik verilsin. @prop:boch-shortest önermesini bir ızgara üzerinde taklit ediyoruz.

::: algorithm alg:boch-harmonic (Bir sınıfın harmonik formu)
Girdi: metrik, $a, b$ sayıları ve $N \times N$ noktalı bir ızgara.

1. Bir $1$-form, her kenar için bir sayıdır: kenar üzerindeki integrali. Bir fonksiyonun her düğümde bir değeri vardır ve $df$, iki uçtaki farktır. $\omega_0 = a \, dx + b \, dy$ formu kapalıdır: her karenin çevresindeki toplam $0$'dır.
2. $\|\omega\|^2$, düğümler üzerinden $\sqrt{EG - F^2} \, |\omega|^2 / N^2$'nin toplamı olsun; burada $|\omega|^2$, düğümdeki dört kenar çifti üzerinden ortalamadır. $\omega$'nın bileşenleri, kenarların sayılarının $N$ ile çarpımlarıdır. $\delta$, ızgara üzerinde $d$'nin eşleniği olsun.
3. $\delta \, df = -\delta\omega_0$ denklemini eşlenik gradyan yöntemiyle, denklemin hatası verilen bir toleransın altına inene kadar çözün. $\omega_0 + df$'yi döndürün.
:::

```go file=examples/G8/bochner/harmonic.go region=harmonic

// Harmonic returns the harmonic form w + df in the class of the closed form w,
// and the number of steps. It solves delta(df) = -delta(w) by the method of
// conjugate gradients.
func (t Torus) Harmonic(w Form, tol float64) (Form, int) {
    f := make([]float64, len(w.P))
    r := t.Delta(w)
    for i := range r {
        r[i] = -r[i]
    }
    d, rr, steps := append([]float64{}, r...), dot(r, r), 0
    for ; math.Sqrt(rr) > tol; steps++ {
        q := t.Delta(t.D(d))
        a := rr / dot(d, q)
        for i := range f {
            f[i] += a * d[i]
            r[i] -= a * q[i]
        }
        old := rr
        rr = dot(r, r)
        for i := range d {
            d[i] = r[i] + rr/old*d[i]
        }
    }
    return t.Plus(w, 1, t.D(f)), steps
}
```

Her $f$ için her karenin çevresindeki toplam $0$ kalır. Sonuç, yuvarlama farkıyla, sınıfının ızgara üzerindeki en kısa formudur. Pürüzsüz metriğin harmonik formuna yakın olduğunu test ediyoruz, ama ispatlamıyoruz.

Bir test olarak @ex:hori-bump örneğindeki tümsekli simidi ve $dx$'in sınıfını alın (@fig:boch-torus-form). Orada $\|dx\|^2 = 1.06471$'dir. Harmonik $\eta$ formu için $\|\eta\|^2$, $N = 32$ ile $1.00117$ ve $N = 64$ ile $1.00030$'dur. Kesin değer $1$'dir. Bunu görmek için $\eta'$, $dy$'nin sınıfındaki harmonik form olsun. $x \mapsto -x$ yansıması ve $x$ ile $y$'nin yer değiştirmesi izometrilerdir, dolayısıyla $(\eta, \eta') = 0$ ve $\|\eta\| = \|\eta'\|$'dür. $\star\eta$ formu harmoniktir (@exr:boch-star), $\eta$'ya ortogonaldir ve uzunluğu $\eta$'nınkine eşittir. Demek ki $\star\eta = \pm\eta'$ ve $\|\eta\|^2 = \int \eta \wedge \star\eta = \pm\int \eta \wedge \eta' = \pm\int dx \wedge dy = 1$'dir.

::: figure fig:boch-torus-form {fig=g8-boch-torus-form width=0.9}
(a) Birim karenin üzerinde bir grafik olarak, tümseği olan simit. (b) $x$'in (kesikli) ve $x + f$'nin seviye çizgileri; burada $\eta = dx + df$, $dx$'in sınıfındaki harmonik formdur. Bir çizginin her $v$ teğet vektörü için $\eta(v) = 0$'dır. Çizgiler tümseğin çevresinden dolaşır.
:::

$2$ boyutunda bir $1$-formun yıldızı $90°$ dönmedir. Metriği $e^{2v}$ ile çarparsak değişmez. Demek ki harmonik $1$-formlar yalnızca açılara bağlıdır. Başka boyutlarda bu yanlıştır.

::: check chk:boch-computing
1. Birim küre üzerinde $A = 1/\cosh t$'dir. $u = 1/\cosh t$'nin @eq:boch-shooting denklemini $m = 1$ ve $\lambda = 2$ için çözdüğünü kontrol edin.
2. $m = 0$ ve $\lambda = 2$'ye hangi $u$ fonksiyonu aittir?
3. @alg:boch-harmonic algoritmasında sonuç hangi $\omega_0$ formları için $0$'dır?
:::
