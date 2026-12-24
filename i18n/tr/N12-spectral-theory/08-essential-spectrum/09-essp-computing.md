---
title: "Spektrumları hesaplamak"
source: content/N12-spectral-theory/08-essential-spectrum/09-essp-computing.md
source_hash: "94d370fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayar yalnızca matrisler görür ve bir matrisin esas spektrumu yoktur. $H = -\frac{d^2}{dx^2} + V$'yi Dirichlet koşuluyla $(-L, L)$ kutusuna koyun ve $-u''$'nün yerine, $(N + 1) h = 2L$ ve $u_0 = u_{N+1} = 0$ ile, $x_j = -L + jh$, $j = 1, \ldots, N$, noktalarında $(2u_j - u_{j+1} - u_{j-1})/h^2$ fark bölümünü koyun. Bu, köşegeni $2/h^2 + V(x_j)$ ve onun yanındaki elemanları $-1/h^2$ olan üç köşegenli simetrik $T$ matrisini verir. $V = 0$ için özdeğerleri $\frac{4}{h^2} \sin^2 \frac{k\pi h}{4L}$'dir ve $k \ll L/h$ için $(\frac{k\pi}{2L})^2$'ye yakındır: $L$ büyüdükçe $[0, \infty)$'u daha sık doldururlar.

Pivotlamasız Gauss yok etmesi, $a_j$ köşegen elemanları ve $b = -1/h^2$ olmak üzere, $L_0$ birim alt üçgensel ve $D$ köşegen olacak biçimde $T - x = L_0 D L_0^{T}$ yazar; pivotlar $d_1 = a_1 - x$ ve $d_j = a_j - x - b^2/d_{j-1}$'dir. Simetrik bir $S$ matrisinin negatif özdeğerlerinin sayısı, üzerinde $y \ne 0$ için $\langle y, S y \rangle < 0$ olan bir alt uzayın en büyük boyutudur ve $y \mapsto L_0^{T} y$, $T - x$ için böyle alt uzayları $D$ için böyle alt uzayların üzerine götürür. Demek ki negatif pivotların sayısı, $T$'nin $x$'ten küçük özdeğerlerinin sayısıdır ve $x$ üzerinde ikiye bölme her özdeğeri bulur. Bir pivot $0$ ise kod onun yerine $-10^{-300}$ koyar. Bu, çok küçük bir miktar yukarı kaydırılmış $x$ için sayıyı verir; bu sayı $x$ için olandan yalnızca $x$ bir özdeğerse farklıdır ve ikiye bölme için tam eşitlik durumları gerekmez.

::: algorithm alg:essp-box-eigenvalues (Sturm ikiye bölmesiyle kutu özdeğerleri)
1. girdi: $V$, $L$ kutusu, $h$ adımı ve $k \ge 0$ indisi
2. $j = 1, \ldots, N$ için $a_j = 2/h^2 + V(x_j)$ ve $b = -1/h^2$ olsun
3. $[\ell, r]$, $\sigma(T)$'yi içersin, örneğin $\ell = \min_j a_j - 2|b|$ ve $r = \max_j a_j + 2|b|$
4. $r - \ell$ küçük olana kadar yineleyin: $x = (\ell + r)/2$ olsun, $T - x$'in negatif $d_j$ pivotlarını sayın ve sayı $k$'den büyükse $r = x$, değilse $\ell = x$ alın
5. $(\ell + r)/2$'yi, yani $0$'dan başlayarak sayılan $k$ numaralı özdeğeri döndürün
:::

```go file=examples/N12/essential/essential.go region=sturm
d := 1.0
for j, a := range t.Diag {
    if j == 0 {
        d = a - x
    } else {
        d = a - x - b2/d
    }
    if d == 0 {
        d = -1e-300
    }
    if d < 0 {
        count++
    }
}
```

@sec:essp-opening kısmındaki $-2 \operatorname{sech}^2 x$ kuyusu için, $h = 10^{-3}$ ile:

| $L$ | $E_0$ | $E_1$ | $E_2$ |
| --- | --- | --- | --- |
| $2.5$ | $-0.94360371$ | $0.86647710$ | $2.79453016$ |
| $5$ | $-0.99963658$ | $0.15072171$ | $0.57464654$ |
| $10$ | $-1.00000002$ | $0.03039448$ | $0.12083551$ |
| $20$ | $-1.00000004$ | $0.00683327$ | $0.02731386$ |

$0$'ın aşağısındaki özdeğer $-1$'e oturur. $\operatorname{sech} x$ özfonksiyonunun duvarlardaki büyüklüğü $e^{-L}$'dir ve hata, fark bölümünün burada $4 \cdot 10^{-8}$ olan $O(h^2)$ hatası baskın çıkana kadar $e^{-2L}$ mertebesindedir. $0$'ın yukarısındaki özdeğerler, $V = 0$'ın kutu özdeğerleri gibi, $L^{-2}$ gibi $0$'a düşer ve birbirine yaklaşır. Limitte $[0, \infty) = \sigma_{ess}$'i doldururlar ve hiçbiri $H$'nin bir özdeğeri değildir (@fig:essp-box). $L$ büyürken hareket etmeyen, hesaplanmış bir özdeğer $\sigma_d$ için bir adaydır; $L^{-2}$ gibi hareket eden biri sürekli kısma aittir.

::: figure fig:essp-box {fig=n12-essp-box width=0.95}
(a) $(-L, L)$ üzerinde $-\frac{d^2}{dx^2} - 6 \operatorname{sech}^2 x$'in en küçük özdeğerleri, $L \in [0.5, 12]$'ye göre. İkisi $-4$ ve $-1$'e oturur (kesikli); ötekiler $0$'a azalır. (b) En küçük ikisinin $L = 20$'deki değerlerine uzaklıkları, logaritmik ölçekte $L$'ye göre, $e^{-4L}$ ve $e^{-2L}$ eğimleriyle (noktalı).
:::

Periyodik bir Jacobi matrisi için @eq:essp-discriminant, bantları tek değişkenli bir probleme çevirir. Monodromi, boyutu $2$ olan $p$ matrisin çarpımıdır, dolayısıyla $\Delta(E)$, $O(p)$ işleme mal olur.

::: algorithm alg:essp-bands (Diskriminanttan bantlar)
1. girdi: $v(0), \ldots, v(p - 1)$ periyodu ve bir $m$ ızgara boyutu
2. $[\min v - 3, \max v + 3]$'ün $m + 1$ noktalı bir ızgarasındaki $E$'ler için $\Delta(E)$'yi $M_{p-1} \cdots M_0$'ın izi olarak hesaplayın
3. $g(E) = |\Delta(E)| - 2$'nin işaret değiştirdiği her ızgara adımı için $g$'nin sıfırını ikiye bölmeyle bulun
4. ardışık sıfırlar arasındaki, üzerinde $g \le 0$ olan aralıkları döndürün
:::

```go file=examples/N12/essential/essential.go region=discriminant
a, b, c, d := 1.0, 0.0, 0.0, 1.0
for _, vn := range v {
    a, b, c, d = (e-vn)*a-c, (e-vn)*b-d, a, b
}
```

```go file=examples/N12/essential/essential.go region=bands
var bands [][2]float64
step := (hi - lo) / float64(grid)
start, inside := lo, g(lo) <= 0
prev := lo
for i := 1; i <= grid; i++ {
    t := lo + float64(i)*step
    switch {
    case !inside && g(t) <= 0:
        start, inside = edge(prev, t), true
    case inside && g(t) > 0:
        bands = append(bands, [2]float64{start, edge(t, prev)})
        inside = false
    }
    prev = t
}
if inside {
    bands = append(bands, [2]float64{start, hi})
}
```

Burada $\lVert H - M_v \rVert \le 2$ olduğundan $\sigma(H) \subset [\min v - 2, \max v + 2]$'dir. Izgara, adımından daha kısa olan bir bandı ya da bir spektral aralığı kaçırabilir. @thm:essp-floquet-bloch bir kontrol verir: en çok $p$ bant vardır ve uçları, $\Delta = \pm 2$ olan $H(0)$ ve $H(\pi)$'nin özdeğerleridir. $v = (a, -a)$ için algoritma, $10^{-12}$ hatayla, $[-\sqrt{a^2 + 4}, -|a|]$ ve $[|a|, \sqrt{a^2 + 4}]$'ü döndürür. $v = (1, -\frac12, 2)$ için şu üç bandı döndürür:
$$ [-1.52101, -1.08378] , \qquad [0.44029, 1.35772] , \qquad [2.66329, 3.14350] . $$
$k$ değişkeninde, $\Delta = 2 \cos k + \frac{\alpha}{k} \sin k$ ile yapılan aynı arama Kronig-Penney bantlarını verir. $\alpha = 5$ için bunlar $k$ cinsinden $[1.86151, \pi]$, $[4.21275, 2\pi]$, $[6.97179, 3\pi]$ ve $[9.91860, 4\pi]$'dir; $\pi$, $2\pi$, $3\pi$ ve $4\pi$'nin yukarısındaki spektral aralıkların genişlikleri ise $1.071$, $0.689$, $0.494$ ve $0.381$'dir.

::: check chk:essp-computing
1. $-1 \in \sigma_d(H)$ kesin olarak doğruyken kutu matrisinin neden yalnızca yaklaşık olarak $-1$ özdeğeri vardır?
2. @alg:essp-bands algoritmasının döndürdüğü bantların sayısı neden en çok $p$'dir?
:::
