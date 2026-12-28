---
title: "Sıçramalı şema"
source: content/N9-partial-differential-equations/06-wave-equation/09-pwv-leapfrog.md
source_hash: "3e4ce5b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Şema

$u_{tt} = c^2 u_{xx}$ denkleminin çözümünü bir ızgara üzerinde hesaplıyoruz. Bu bölümde $h$ harfi başlangıç hızıdır, dolayısıyla $\delta > 0$ uzaydaki adım, $\tau > 0$ da zamandaki adım olsun. $U_j^k$, $x = j\delta$, $t = k\tau$'da hesaplanan değerdir. İkinci türevlerin ikisinin de yerine ikinci farklar koyun:
$$ \frac{U_j^{k+1} - 2U_j^k + U_j^{k-1}}{\tau^2} = c^2 \, \frac{U_{j+1}^k - 2U_j^k + U_{j-1}^k}{\delta^2} . $$
$\lambda = \frac{c\tau}{\delta}$ [[courant-number|Courant sayısıyla]] bu, *sıçramalı şemadır*:
$$ U_j^{k+1} = 2U_j^k - U_j^{k-1} + \lambda^2 \big( U_{j+1}^k - 2U_j^k + U_{j-1}^k \big) . $$ {#eq:pwv-leapfrog}
Şema başlamak için iki satır gerektirir. Birincisi $U_j^0 = g(j\delta)$'dır. İkincisi için, $t = 0$'da $u_{tt} = c^2 u_{xx}$ ile Taylor formülü şunu verir:
$$ U_j^1 = g(j\delta) + \tau h(j\delta) + \frac{\lambda^2}{2} \Big( g\big( (j+1)\delta \big) - 2g(j\delta) + g\big( (j-1)\delta \big) \Big) . $$ {#eq:pwv-leapfrog-start}
$\lambda = 1$ için bu satır $h = 0$ ise kesindir, değilse $h \in C^2$ için $\delta^3$ mertebesinde bir hatası vardır.

::: algorithm alg:pwv-leapfrog (Sıçramalı şema)
Girdi: indisleri $0, \dots, N$ olan ve uç değerleri aynı olan $U^0$ ve $U^1$ satırları, $\lambda$ sayısı ve bir $K \ge 1$ sayısı. Çıktı: $U^K$ satırı.

1. $k = 1, \dots, K - 1$ için, $0 < j < N$ olan $U_j^{k+1}$'leri @eq:pwv-leapfrog formülünden hesaplayın ve iki uç değeri koruyun.
2. $U^K$'yi döndürün.
:::

```go file=examples/N9/wave/wave.go region=leapfrog
// Leapfrog returns the row number steps >= 1 of the leapfrog scheme with
// the Courant number lambda, from the rows 0 and 1. These rows must have
// the same end values, which are kept.
func Leapfrog(u0, u1 []float64, lambda float64, steps int) []float64 {
    old := append([]float64(nil), u0...)
    now := append([]float64(nil), u1...)
    for ; steps > 1; steps-- {
        for j := 1; j < len(now)-1; j++ {
            old[j] = 2*now[j] - old[j]
        }
        for j := 1; j < len(now)-1; j++ {
            old[j] += lambda * lambda * (now[j+1] - 2*now[j] + now[j-1])
        }
        old, now = now, old
    }
    return now
}
```

## Birde kesin, birin üstünde kararsız

Bir $V = (V_j)_{j \in \mathbb{Z}}$ satırı için $\lVert V \rVert = \big( \sum_j |V_j|^2 \big)^{1/2}$ olsun. Normu sonlu olan satırları ele alıyoruz. Courant sayısı $\lambda$ olan şemaya, şu koşulu sağlayan bir $C$ sabiti varsa *kararlı* denir:
$$ \lVert U^k \rVert \le Ck \big( \lVert U^0 \rVert + \lVert U^1 \rVert \big) \qquad \text{şunların hepsi için: } k \ge 1 \text{ ve bütün satırlar: } U^0, U^1 . $$ {#eq:pwv-stable}
Bir $k$ çarpanına izin verilmelidir. Şemanın, $u = t$ gibi, $U_j^k = k$ çözümü vardır ve sonlu normlu uzun dalgalar ona yaklaşır.

::: proposition prop:pwv-leapfrog (Bir doğru üzerinde sıçramalı şema) {lean="none: this library has only one growing solution of the scheme, not the bound for its stability"}
$\lambda > 0$ olsun. $\lambda \le 1$ ise $q = 1$, $\lambda > 1$ ise $q = \big( \lambda + \sqrt{\lambda^2 - 1} \, \big)^2$ alın.

1. $\lambda = 1$ olsun, $g$ ve $h$ sürekli olsun ve $u$, d'Alembert formülüyle verilsin. Bütün $j$'ler için $U_j^0 = g(j\delta)$ ve $U_j^1 = u(j\delta, \tau)$ ise bütün $j \in \mathbb{Z}$ ve $k \ge 0$ için $U_j^k = u(j\delta, k\tau)$'dur.
2. Bütün $k \ge 1$ ve bütün satırlar için $\lVert U^k \rVert \le kq^{k-1} \big( \lVert U^0 \rVert + \lVert U^1 \rVert \big)$'dir. Demek ki şema $\lambda \le 1$ için kararlıdır.
3. $\lambda > 1$ olsun. Şemanın $U_j^k = (-1)^{j+k} q^k$ çözümü vardır. Her $q' < q$ için, bütün $k$'ler için $\lVert U^k \rVert \ge (q')^k \lVert U^0 \rVert$ olan sonlu normlu $U^0 \ne 0$ ve $U^1$ satırları vardır. Demek ki şema kararlı değildir ve $q$ onun büyüme hızıdır.
:::

::: proof
*Madde 1.* $\lambda = 1$ için şema $U_j^{k+1} + U_j^{k-1} = U_{j+1}^k + U_{j-1}^k$ olduğunu söyler. Dört ızgara noktası, $\delta = c\tau$ olduğundan, $\alpha = \beta = \tau$ olan bir paralelkenarın köşeleridir. $u$ fonksiyonu bir $F(x + ct) + G(x - ct)$ toplamıdır ve @eq:pwv-parallelogram paralelkenar kuralını sağlar. Demek ki $u(j\delta, k\tau)$ şemaya uyar ve ilk iki satırı aynıdır. İddia, $k$ üzerinde tümevarımla çıkar.

*Madde 2.* Bir $V$ satırı için $\hat V(\theta) = \sum_j V_j e^{-ij\theta}$, $L^2(-\pi, \pi)$'de bir fonksiyon, olsun. Parseval özdeşliği (@thm:ltwo-parseval-fejer) gereğince $\lVert V \rVert^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} |\hat V|^2 \, d\theta$'dır. Satırın bir yer kaydırılması $\hat V$'yi $e^{\pm i\theta}$ ile çarpar ve $e^{i\theta} - 2 + e^{-i\theta} = -4 \sin^2 \frac\theta2$'dir. Demek ki şema şuna dönüşür:
$$ \hat U^{k+1} = 2p \, \hat U^k - \hat U^{k-1} , \qquad p(\theta) = 1 - 2\lambda^2 \sin^2 \tfrac\theta2 . $$
$z_1, z_2$, $z^2 - 2pz + 1 = 0$'ın kökleri ve $S_0 = 0$ ile $S_k = \sum_{m=0}^{k-1} z_1^m z_2^{k-1-m}$ olsun. O zaman $S_1 = 1$ ve $S_{k+1} = 2pS_k - S_{k-1}$'dir, çünkü $z_1 + z_2 = 2p$ ve $z_1 z_2 = 1$'dir. Tümevarımla şu elde edilir:
$$ \hat U^k = S_k \hat U^1 - S_{k-1} \hat U^0 \qquad (k \ge 1) . $$ {#eq:pwv-leapfrog-solution}
Kökler ne kadar büyüktür? $|p| \le 1$ ise kökler, mutlak değeri $1$ olan $p \pm i\sqrt{1 - p^2}$'dir. $|p| > 1$ ise $p < -1$'dir. Daha büyük olan mutlak değer $|p| + \sqrt{p^2 - 1}$'dir. $|p|$ ile büyür, dolayısıyla $\theta = \pi$'de en büyüktür; orada $|p| = 2\lambda^2 - 1$'dir ve şu geçerlidir:
$$ 2\lambda^2 - 1 + \sqrt{(2\lambda^2 - 1)^2 - 1} = 2\lambda^2 - 1 + 2\lambda \sqrt{\lambda^2 - 1} = \big( \lambda + \sqrt{\lambda^2 - 1} \, \big)^2 . $$
$\lambda \le 1$ için bütün $\theta$'larda $-1 \le p \le 1$'dir. Demek ki bütün durumlarda $|z_1|, |z_2| \le q$'dur. Demek ki $|S_k| \le kq^{k-1}$ ve $|S_{k-1}| \le kq^{k-1}$'dir ve 2. madde @eq:pwv-leapfrog-solution eşitliğinden ve Parseval özdeşliğinden çıkar.

*Madde 3.* $\theta = \pi$'de mutlak değeri $q$ olan kök negatiftir. Demek ki $U_j^k = (-1)^j (-q)^k$ şemayı çözer; bu, doğrudan da kontrol edilir. Normu sonlu değildir. İkinci iddia için $1 < q' < q$ olsun ve $z(\theta)$ mutlak değeri daha büyük olan kök olsun. $\theta = \pi$ yakınında süreklidir. Demek ki $\pi - \varepsilon \le |\theta| \le \pi$ için $|z(\theta)| \ge q'$ olan bir $\varepsilon > 0$ vardır. Bu $\theta$'larda $\hat U^0 = 1$, başka yerlerde $0$ olsun ve $\hat U^1 = z\hat U^0$ olsun. Bu fonksiyonların Fourier katsayıları sonlu normlu satırlardır. Yineleme bağıntısı gereğince $\hat U^k = z^k \hat U^0$'dır ve Parseval özdeşliği iddiayı verir.
:::

::: example ex:pwv-courant (Yüzde beş fazla büyük bir Courant sayısı)
$\lambda = 1.05$ için $\lambda^2 - 1 = 0.1025$ ve $q = (1.05 + 0.32016)^2 = 1.8773$'tür. $10^{-16}$ büyüklüğündeki yuvarlama hataları $(-1)^j$ desenini içerir. $59$ adımdan sonra $q^k$ çarpanı $10^{16}$'dan büyüktür. @fig:pwv-leapfrog içinde verilerin bu türden daha güçlü bir parçası vardır ve desen $18$ adımdan sonra görünür.
:::

::: figure fig:pwv-leapfrog {fig=n9-pwv-leapfrog width=0.95}
$c = 1$, $\delta = 0.1$, $g(x) = \max(0, 1 - x^2)^3$, $h = 0$ ve @eq:pwv-leapfrog-start başlangıcı için sıçramalı şemanın $18$ adımdan sonraki satırları. (a) $\lambda = 1$ için noktalar kesin çözümün üzerindedir. (b) $\lambda = 1.05$ için değerler, başka bir ölçekte, $-3.0$'dan $3.0$'a kadar uzanır. İnce eğriler $1.8$ ve $1.89$ anlarındaki kesin çözümdür.
:::

Hiçbir hesap gerektirmeyen bir neden vardır. $U_j^k$ değeri, $t = k\tau$ olmak üzere, $|x - j\delta| \le k\delta = \frac{ct}{\lambda}$ olan ızgara noktalarındaki verileri kullanır. Kesin değerin bağımlılık bölgesinin yarıçapı $ct$'dir. $\lambda > 1$ için şema bunun tümünü görmez. Verilerde onun görmediği bir değişiklik çözümü değiştirir, ama hesaplanan değeri değiştirmez. Demek ki hesaplanan değerler $\delta \to 0$ iken bütün veriler için çözüme yakınsayamaz. Courant, Friedrichs ve Lewy bu gerekçeyi 1928'de buldu [@courant1928].

$\lambda \le 1$ ve pürüzsüz çözümler için hata $\delta^2$ mertebesindedir. İki ikinci farkın hataları $\frac{\tau^2}{12} u_{tttt}$ ve $\frac{c^2\delta^2}{12} u_{xxxx}$'tir. $\lambda = 1$ için birbirlerini götürürler, çünkü $u_{tttt} = c^4 u_{xxxx}$'tir. @exr:pwv-order iki olguyu da ölçer. $\mathbb{R}^n$'de bütün yönlerde aynı $\delta$ adımlı bir ızgara üzerinde koşul $\lambda \le \frac{1}{\sqrt n}$ olur.

::: check chk:pwv-leapfrog
1. $\lambda = 1$, $h = 0$ olsun ve $g$, bir ızgara noktasında $1$, ötekilerde $0$ olsun. $U^1$, $U^2$ ve $U^3$ satırlarını hesaplayın.
2. $\lambda = 2$ için $q$ büyüme hızını hesaplayın.
3. $\lambda \le 1$ için @eq:pwv-stable, $U^1$'deki normu $10^{-16}$ olan bir hatanın $1000$ adımdan sonraki etkisi hakkında ne söyler?
:::
