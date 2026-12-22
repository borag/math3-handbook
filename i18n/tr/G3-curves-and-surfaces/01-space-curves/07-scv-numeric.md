---
title: Bir eğriyi bilgisayarla yeniden kurmak
source: content/G3-curves-and-surfaces/01-space-curves/07-scv-numeric.md
source_hash: "fe7198e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çoğu $\kappa$ ve $\tau$ fonksiyonu için Frenet denklemlerinin kapalı biçimde bir çözümü yoktur. Ama @thm:scv-fundamental teoreminin ispatı yapıcıdır ve bir bilgisayar onu izleyebilir: çatı için doğrusal denklem sistemini çözer ve aynı anda teğetin integralini alır. Bu kısım yöntemi verir ve iki hatasını ölçer: konumdaki hata ve ortonormallik kaybı.

## Yöntem

Noktayı ve çatıyı tek bir duruma koyun: $\mathbf{x} = (\mathbf{P}, \mathbf{T}, \mathbf{N}, \mathbf{B}) \in \mathbb{R}^{12}$. Eğri ve çatısı şu sistemi çözer:
$$ \mathbf{P}' = \mathbf{T} , \quad \mathbf{T}' = \kappa\mathbf{N} , \quad \mathbf{N}' = -\kappa\mathbf{T} + \tau\mathbf{B} , \quad \mathbf{B}' = -\tau\mathbf{N} , $$ {#eq:scv-state}
bu, @thm:scv-linear-ode teoreminin uygulandığı $\mathbf{x}' = A(s)\mathbf{x}$ doğrusal sistemidir. Onu klasik Runge-Kutta yöntemiyle çözeriz (N4'teki @alg:foe-rk4). Bu yöntem $h$ adımıyla $h^4$ mertebesinde bir hata yapar. Sayısal bir adım çatıyı tam olarak ortonormal tutmaz. Bu yüzden her adımdan sonra çatıyı Gram-Schmidt yöntemiyle (@alg:gram-schmidt) onarırız ve $\mathbf{B} = \mathbf{T} \times \mathbf{N}$ alırız.

::: algorithm alg:scv-rebuild (Bir eğriyi eğriliğinden ve burulmasından yeniden kurmak)
Girdi: $[0, L]$ üzerinde sürekli $\kappa > 0$ ve $\tau$ fonksiyonları, bir $\mathbf{P}_0$ noktası, pozitif yönlü bir ortonormal $\mathbf{T}_0, \mathbf{N}_0, \mathbf{B}_0$ çatısı ve $n$ adım sayısı.

1. $h = L/n$ ve $\mathbf{x}_0 = (\mathbf{P}_0, \mathbf{T}_0, \mathbf{N}_0, \mathbf{B}_0)$ olsun. $\mathbf{f}(s, \mathbf{x})$, @eq:scv-state denkleminin sağ tarafı olsun.
2. $i = 0, 1, \dots, n - 1$ için, $s = ih$ ile, $\mathbf{k}_1 = \mathbf{f}(s, \mathbf{x}_i)$, $\mathbf{k}_2 = \mathbf{f}(s + h/2, \mathbf{x}_i + h\mathbf{k}_1/2)$, $\mathbf{k}_3 = \mathbf{f}(s + h/2, \mathbf{x}_i + h\mathbf{k}_2/2)$ ve $\mathbf{k}_4 = \mathbf{f}(s + h, \mathbf{x}_i + h\mathbf{k}_3)$ değerlerini hesaplayın. $\mathbf{y} = \mathbf{x}_i + h(\mathbf{k}_1 + 2\mathbf{k}_2 + 2\mathbf{k}_3 + \mathbf{k}_4)/6$ olsun.
3. $\mathbf{y}$ çatısını onarın: $\mathbf{T}$ yerine $\mathbf{T}/\lVert\mathbf{T}\rVert$ koyun, sonra $\mathbf{N}$ yerine onun $\mathbf{T}$'ye ortogonal kısmının normalleştirilmişini koyun, sonra $\mathbf{B}$ yerine $\mathbf{T} \times \mathbf{N}$ koyun. Sonuca $\mathbf{x}_{i+1}$ deyin.
4. $\mathbf{x}_0, \dots, \mathbf{x}_n$ durumlarının $\mathbf{P}$ noktalarını döndürün.
:::

```go file=examples/G3/frenet/frenet.go region=rk4
// Rebuild solves the Frenet system with the curvature kappa and the torsion tau on [0, L] by n steps of the
// classical Runge-Kutta method, from the state x0 at s = 0. If repair is true, it repairs the frame after each
// step. It returns the n + 1 states at s = 0, h, ..., L.
func Rebuild(kappa, tau func(float64) float64, x0 State, L float64, n int, repair bool) []State {
    h := L / float64(n)
    out := make([]State, n+1)
    out[0] = x0
    x := x0
    for i := 0; i < n; i++ {
        s := float64(i) * h
        k1 := rate(x, kappa(s), tau(s))
        k2 := rate(x.step(k1, h/2), kappa(s+h/2), tau(s+h/2))
        k3 := rate(x.step(k2, h/2), kappa(s+h/2), tau(s+h/2))
        k4 := rate(x.step(k3, h), kappa(s+h), tau(s+h))
        x = State{
            P: x.P.Add(k1.P.Add(k2.P.Scale(2)).Add(k3.P.Scale(2)).Add(k4.P).Scale(h / 6)),
            T: x.T.Add(k1.T.Add(k2.T.Scale(2)).Add(k3.T.Scale(2)).Add(k4.T).Scale(h / 6)),
            N: x.N.Add(k1.N.Add(k2.N.Scale(2)).Add(k3.N.Scale(2)).Add(k4.N).Scale(h / 6)),
            B: x.B.Add(k1.B.Add(k2.B.Scale(2)).Add(k3.B.Scale(2)).Add(k4.B).Scale(h / 6)),
        }
        if repair {
            x = Repair(x)
        }
        out[i+1] = x
    }
    return out
}
```

Programın testi, cevabını bildiğimiz bir eğri kullanır. $\kappa = 1/2$ ve $\tau = 1/2$ için @cor:scv-helix-unique gereğince yarıçapı $1$ ve adımı $2\pi$ olan bir helis elde edilir. Program onu $s \in [0, 20]$ üzerinde $200$ ve $400$ adımla yeniden kurar. Sondaki hata $14$ ile $18$ arasında bir çarpanla düşer. Bu çarpan, $h^4$ mertebesinin öngördüğü gibi $2^4 = 16$'ya yakındır.

## Çatının sürüklenmesi

Adım 3 olmadan çatı yavaş yavaş ortonormal olmaktan çıkar. $D(s) = \max_{i,j} \lvert (FF^{\mathsf T} - I)_{ij} \rvert$ çatının [sürüklenme]{.idx}sini ölçsün. Sabit $\kappa$ ve $\tau$ için bunu önceden hesaplayabiliriz. @eq:scv-frenet-matrix denklemindeki $K$ matrisinin özdeğerleri $0$ ve $\pm i\omega$'dır; burada $\omega = \sqrt{\kappa^2 + \tau^2}$. Bir Runge-Kutta adımı, $i\omega$ özdeğerine ait bir özvektörü şu sayıyla çarpar:
$$ R(iy) = 1 + iy - \frac{y^2}{2} - \frac{iy^3}{6} + \frac{y^4}{24} , \qquad \lvert R(iy) \rvert^2 = 1 - \frac{y^6}{72} + \frac{y^8}{576} , $$ {#eq:scv-rk4-damping}
burada $y = h\omega$'dır. Böylece her adım çatıyı yaklaşık $1 - (h\omega)^6/144$ çarpanıyla küçültür ve $L/h$ adımdan sonra sürüklenme yaklaşık $L h^5 \omega^6/72$ olur. Sürüklenme uzunlukla orantılı büyür ve $h$'yi yarıya indirmek onu yaklaşık $32$'ye böler.

@fig:scv-rebuild içindeki resim bunu $\kappa = 2 + \cos s$ ve $\tau = \sin s$ olan eğri üzerinde test eder. Burada $\omega$, $1$ ile $3$ arasındadır. $s \in [0, 200]$ üzerinde sondaki sürüklenme $h = 0.4$ için $0.98$, $h = 0.2$ için $0.14$, $h = 0.1$ için $4.7 \times 10^{-3}$ ve $h = 0.05$ için $1.5 \times 10^{-4}$'tür. Son iki oran, öngörüldüğü gibi yaklaşık $30$'dur. Onarımla birlikte sürüklenme yuvarlama düzeyinde, yaklaşık $2 \times 10^{-16}$'da kalır.

::: figure fig:scv-rebuild {fig=g3-scv-rebuild width=1.0}
Solda: $0 \le s \le 8\pi$ için $\kappa = 2 + \cos s$ ve $\tau = \sin s$ olan eğri, $4000$ adım ve onarımla yeniden kurulmuştur. Noktalar $s = 2\pi k$ değerlerini işaretler. Sağda: $h = 0.4$, $0.2$ ve $0.1$ adımları için onarımsız çatının sürüklenmesi, logaritmik ölçekte.
:::

Resmin $\kappa$ ve $\tau$ fonksiyonlarının periyodu $2\pi$'dir. @cor:scv-periodic gereğince eğrinin her periyot üzerindeki parçası, kendinden önceki parçanın her periyotta aynı olan yön koruyan bir $M$ rijit hareketi altındaki görüntüsüdür. Eğri kapanmaz: bir periyottan sonra orijinde değil, $(1.41, 0.90, 0.91)$ noktasındadır. İşaretli noktalar tek bir vida hareketinin $\mathbf{0}, M(\mathbf{0}), M^2(\mathbf{0}), \dots$ yörüngesidir, bu yüzden dairesel bir helis üzerinde yer alırlar.

Onarılmış bir çatı ortonormal kalır, ama konumdaki hata yine $h^4$ gibi büyür. Onarım bir hata türünü ortadan kaldırır. Yöntemi daha doğru yapmaz. Başka yöntemler çatıyı kendi yapıları sayesinde ortonormal tutar. Örneğin çatıyı $\exp(hK)$ dönme matrisleriyle (@def:matrix-exponential) ilerletirler. $K$ çarpık simetrik olduğu için bu matrisler determinantı $1$ olan ortogonal matrislerdir (@exr:scv-exp-skew).

::: check chk:scv-numeric
1. Adım 3'teki onarım, hesaplanan $\mathbf{B}$'yi normalleştirmek yerine neden $\mathbf{B}$'yi $\mathbf{T} \times \mathbf{N}$ olarak hesaplar?
2. @eq:scv-rk4-damping gereğince, $\kappa = 1$ ve $\tau = 0$ için $h = 0.01$ büyüklüğünde $10^6$ adımdan sonra sürüklenme yaklaşık ne kadardır?
:::
