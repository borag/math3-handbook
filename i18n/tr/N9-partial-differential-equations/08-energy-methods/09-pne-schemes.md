---
title: "Bir enerjiyi koruyan şemalar"
source: content/N9-partial-differential-equations/08-energy-methods/09-pne-schemes.md
source_hash: "892d22a1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kendi enerjisi olan bir fark şeması hataların denetimsiz büyümesine izin veremez. Isı için bir, dalgalar için bir şemaya bakıyoruz; ikisi de $(0, 1)$ üzerinde ve uçlarda $0$ değeriyledir. $\delta = \frac1N$ uzaydaki adım, $\tau$ zamandaki adım ve $U_j^k$, $U_0^k = U_N^k = 0$ olmak üzere $x = j\delta$, $t = k\tau$'da hesaplanan değer olsun. $V_0 = V_N = W_0 = W_N = 0$ olan $V$ ve $W$ satırları için şunları alın:
$$ \langle V, W \rangle = \delta \sum_{j=1}^{N-1} V_j W_j , \qquad (AV)_j = V_{j+1} - 2V_j + V_{j-1} , \qquad (DV)_j = V_{j+1} - V_j . $$
$\lVert V \rVert = \langle V, V \rangle^{1/2}$ olsun. $\lVert DV \rVert^2 = \delta \sum_{j=0}^{N-1} (DV)_j^2$ ve çarpım için aynı toplam ile, kısmi toplama şunu verir:
$$ \langle AV, W \rangle = -\langle DV, DW \rangle . $$ {#eq:pne-sum-parts}

## Crank-Nicolson şeması

$\mu = \frac{\tau}{\delta^2}$ olsun. Açık şema ikinci farkı eski anda, kapalı şema ise yeni anda alır (@alg:pht-schemes). Bu ikisinin ortalamasını alan şemaya **Crank-Nicolson şeması** (Crank-Nicolson scheme) denir [@cranknicolson1947]:
$$ U^{k+1} - U^k = \frac\mu2 \big( A U^{k+1} + A U^k \big) . $$ {#eq:pne-crank}

::: proposition prop:pne-crank (Norm her adım için düşer) {lean="none: needs the invertibility of the Crank-Nicolson matrix and Taylor bounds for the scheme, a long computation not done here"}
1. Her $\mu > 0$ ve her $U^k$ satırı için @eq:pne-crank denkleminin tek bir $U^{k+1}$ çözümü vardır. Şunu sağlar:
$$ \lVert U^{k+1} \rVert^2 = \lVert U^k \rVert^2 - \frac\mu2 \, \lVert D (U^{k+1} + U^k) \rVert^2 , $$ {#eq:pne-crank-energy}
ve $U^k \ne 0$ ise $\lVert U^{k+1} \rVert < \lVert U^k \rVert$'dir.
2. $u$, $x = 0$ ve $x = 1$'de $u = 0$ ile $u_t = u_{xx}$'i çözsün. $u$'nun $t$'ye göre $3$. mertebeye kadar ve $x$'e göre $4$. mertebeye kadar türevleri, $|u_{ttt}|, |u_{xxxx}| \le M$ ile, $[0, 1] \times [0, T]$ üzerinde sürekli olsun. $U_j^0 = u(j\delta, 0)$ ise ve $u^k$, $u(j\delta, k\tau)$ değerlerinin satırıysa, $k\tau \le T$ için $\lVert U^k - u^k \rVert \le \frac{M}{12} \, k\tau \, (\tau^2 + \delta^2)$'dir.
:::

::: proof
*Madde 1.* $V = \frac\mu2 AV$ ise $\lVert V \rVert^2 = -\frac\mu2 \lVert DV \rVert^2 \le 0$'dır, dolayısıyla $V = 0$'dır. Buradan $U^{k+1}$ için kare doğrusal sistemin tek bir çözümü vardır. @eq:pne-crank eşitliğinin $W = U^{k+1} + U^k$ ile çarpımı @eq:pne-crank-energy eşitliğidir. $DW = 0$ ise $W = 0$'dır. O zaman $U^{k+1} = -U^k$'dir ve @eq:pne-crank $-2U^k = 0$ verir.

*Madde 2.* Yamuk kuralının hatası, $|\varrho| \le \frac{\tau^2}{12} M$ ile $\frac{u^{k+1} - u^k}{\tau} = \frac12 (u_t^{k+1} + u_t^k) + \varrho$'dur ve $u_t = u_{xx}$, kendi ikinci farkından en çok $\frac{\delta^2}{12} M$ kadar farklıdır. Demek ki $e^k = U^k - u^k$, $|r_j| \le \frac{M}{12} (\tau^2 + \delta^2)$ olan bir $\tau r$ terimi farkıyla @eq:pne-crank eşitliğini sağlar. $e^{k+1} + e^k$ ile çarpım şunu verir:
$$ \lVert e^{k+1} \rVert^2 - \lVert e^k \rVert^2 \le \tau \langle r, e^{k+1} + e^k \rangle \le \tau \lVert r \rVert \big( \lVert e^{k+1} \rVert + \lVert e^k \rVert \big) , $$
dolayısıyla $\lVert e^{k+1} \rVert \le \lVert e^k \rVert + \tau \lVert r \rVert$'dir. $e^0 = 0$ olduğundan iddia çıkar.
:::

@eq:pne-crank denklemi $U^{k+1} - \frac\mu2 A U^{k+1} = U^k + \frac\mu2 A U^k$ der. Demek ki bir adım, ikisi de $\frac\mu2$ ile, bir açık adım ve ardından bir kapalı adımdır.

::: algorithm alg:pne-crank (Crank-Nicolson şeması)
Girdi: $U^0$ satırı, $\mu$ sayısı ve adım sayısı. Çıktı: bu adımlardan sonraki satır. Her adımda, ikisi de $\lambda = \frac\mu2$ ile, @alg:pht-schemes algoritmasının önce bir açık, sonra bir kapalı adımını yapın.
:::

```go file=examples/N9/energy/energy.go region=crank
// CrankNicolson does the given number of steps of the Crank-Nicolson scheme
// with mu = tau/delta^2, and keeps the two end values.
func CrankNicolson(u []float64, mu float64, steps int) []float64 {
    for ; steps > 0; steps-- {
        u = heat.Implicit(heat.Explicit(u, mu/2, 1), mu/2, 1)
    }
    return u
}
```

Kazanç $\tau^2$ mertebesidir. $\sin \pi x$ başlangıcı için, $\tau = \delta$ ile ve $t = 0.2$'de en büyük hata, $N = 10, 20, 40, 80$ için $2.14 \cdot 10^{-2}$, $5.08 \cdot 10^{-3}$, $1.25 \cdot 10^{-3}$, $3.13 \cdot 10^{-4}$'tür. $N$'nin her iki katına çıkışı onu yaklaşık $4$'e böler. Kapalı şema için bu yalnızca yaklaşık $2$'dir.

Norm her şey değildir. $\mu \le 1$ için iki yarım adım da maksimum ilkesini sağlar (@prop:pht-explicit, @prop:pht-implicit), dolayısıyla Crank-Nicolson şeması da sağlar. Büyük $\mu$ için sağlamaz; bunu @fig:pne-crank gösteriyor. Nedeni modlardadır: $\sin(m\pi j\delta)$ satırı, $s = \sin^2 \frac{m\pi\delta}{2}$ ile $\frac{1 - 2\mu s}{1 + 2\mu s}$ çarpanını alır. $1$'e yakın $s$ ve büyük $\mu$ için bu, $-1$'e yakındır. Başlangıcın pürüzlü bir kısmı her adımda işaret değiştirir ve yavaş söner.

::: figure fig:pne-crank {fig=n9-pne-crank width=0.95}
Üç ızgara noktasında, $0.45$, $0.5$ ve $0.55$'te $1$, başka yerlerde $0$ olan başlangıç için $N = 20$ ve $\mu = 10$ ile iki adım. (a) Açık şema $-280$ ile $281$ arasında değerler verir. (b) Crank-Nicolson şeması $-0.12$ ile $0.42$ arasında değerler verir. Normu $0.387$'den $0.180$'e düşer, ama negatif değerler ortaya çıkar. İnce çizgi, $0.425 < x < 0.575$ üzerinde $1$, başka yerlerde $0$ olan başlangıç için $t = 0.05$'teki kesin çözümdür.
:::

## Sıçramalı şemanın enerjisi

$u_{tt} = c^2 u_{xx}$ için @eq:pwv-leapfrog sıçramalı şeması, $\lambda = \frac{c\tau}{\delta}$ Courant sayısıyla, $U^{k+1} - 2U^k + U^{k-1} = \lambda^2 A U^k$ biçimindedir. Enerjisi aynı anda iki satıra aittir:
$$ E^{k+1/2} = \frac12 \Big\lVert \frac{U^{k+1} - U^k}{\tau} \Big\rVert^2 + \frac{c^2}{2\delta^2} \, \langle D U^{k+1} , D U^k \rangle . $$ {#eq:pne-leapfrog-energy}

::: proposition prop:pne-leapfrog (Sıçramalı şema bir enerjiyi korur) {lean="none: needs the summation by parts for the leapfrog scheme with the boundary values, a long computation not done here"}
1. Her $\lambda > 0$ için, sıçramalı şemanın bir çözümünün $E^{k+1/2}$ enerjisi $k$'ye bağlı değildir.
2. $M^k = \frac12 (U^{k+1} + U^k)$ ortalamasıyla şu geçerlidir:
$$ E^{k+1/2} \ge \frac{1 - \lambda^2}{2} \Big\lVert \frac{U^{k+1} - U^k}{\tau} \Big\rVert^2 + \frac{c^2}{2\delta^2} \lVert D M^k \rVert^2 . $$ {#eq:pne-leapfrog-positive}
Demek ki $\lambda < 1$ için, $U^k = U^{k+1} = 0$ olmadıkça, enerji pozitiftir ve $E$ enerjinin sabit değeri olmak üzere bütün $k$'ler için $\max_j |M_j^k| \le \frac{\sqrt{2E}}{c}$'dir.
:::

::: proof
*Madde 1.* Şemanın $U^{k+1} - U^{k-1} = (U^{k+1} - U^k) + (U^k - U^{k-1})$ ile çarpımını alın ve $2\tau^2$'ye bölün. @eq:pne-sum-parts ve $\frac{\lambda^2}{\tau^2} = \frac{c^2}{\delta^2}$ gereğince şunu elde ederiz:
$$ \frac{\lVert U^{k+1} - U^k \rVert^2 - \lVert U^k - U^{k-1} \rVert^2}{2\tau^2} = -\frac{c^2}{2\delta^2} \, \langle DU^k, DU^{k+1} - DU^{k-1} \rangle , $$
ve bu, $E^{k+1/2} = E^{k-1/2}$'dir.

*Madde 2.* $V = U^{k+1} - U^k$ olsun. O zaman $DU^{k+1}$ ve $DU^k$, $DM^k \pm \frac12 DV$'dir, dolayısıyla çarpımları $\lVert DM^k \rVert^2 - \frac14 \lVert DV \rVert^2$'dir. $(V_{j+1} - V_j)^2 \le 2V_{j+1}^2 + 2V_j^2$'den $\lVert DV \rVert^2 \le 4 \lVert V \rVert^2$ elde ederiz. Bu, @eq:pne-leapfrog-positive eşitsizliğini verir. Sağ taraf $0$ ise $V = 0$ ve $M^k = 0$'dır. Son olarak Cauchy-Schwarz eşitsizliği gereğince $|M_j^k| \le \sum_i |(DM^k)_i| \le \frac1\delta \lVert DM^k \rVert \le \frac{\sqrt{2E}}{c}$'dir.
:::

Bu, @prop:pwv-leapfrog önermesinin söylediğinden fazladır. Orada @eq:pwv-stable sınırı $k$ gibi büyür. Burada, sabitlenmiş uçlar arasında ve $\lambda < 1$ ile, iki satırın ortalamaları her zaman için sınırlı kalır.

::: algorithm alg:pne-energy (Sıçramalı şemanın enerjisi)
Girdi: $U^k$ ve $U^{k+1}$ satırları ve $c$, $\delta$, $\tau$ sayıları. Çıktı: $E^{k+1/2}$ enerjisi. $j = 0, \dots, N - 1$ için $\big( \frac{U_j^{k+1} - U_j^k}{\tau} \big)^2 + \frac{c^2}{\delta^2} (DU^{k+1})_j (DU^k)_j$'yi toplayın ve toplamı $\frac\delta2$ ile çarpın.
:::

```go file=examples/N9/energy/energy.go region=energy
// Energy returns the discrete energy of two rows of the leapfrog scheme.
func Energy(old, now []float64, c, delta, tau float64) float64 {
    sum := 0.0
    for j := 0; j < len(now)-1; j++ {
        v := (now[j] - old[j]) / tau
        sum += v*v + c*c/(delta*delta)*(now[j+1]-now[j])*(old[j+1]-old[j])
    }
    return delta / 2 * sum
}
```

$N = 100$, $\lambda = 0.9$ ve @eq:pwv-leapfrog-start başlangıcıyla çekilip bırakılan tel için enerji $10^5$ adımda $2.637867$'dir ve $10^{-12}$'den daha az değişir. Telin kendisinin enerjisi $\frac83 = 2.667$'dir. Bu sayı sizin programınızda oynarsa kodda bir yanlış vardır.

::: check chk:pne-schemes
1. Crank-Nicolson şemasında $\lVert D U^k \rVert$'nin de büyümediğini gösterin. @eq:pne-crank eşitliğini $U^{k+1} - U^k$ ile çarpın.
2. $\mu = 10$ ve $N = 20$ için $m = 19$ modunun çarpanını hesaplayın.
3. $N = 2$ için sıçramalı şemanın tek bir $U_1^k$ bilinmeyeni vardır. Hangi $\lambda$ için enerjisi, sıfır olmayan bütün satırlar için pozitiftir?
:::
