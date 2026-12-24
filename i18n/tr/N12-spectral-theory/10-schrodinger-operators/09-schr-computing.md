---
title: "Radyal operatörlerin özdeğerlerini hesaplamak"
source: content/N12-spectral-theory/10-schrodinger-operators/09-schr-computing.md
source_hash: "7e44f376"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:schr-hydrogen gereğince $v(r) = -1/r$ ile $\tau_\ell$'nin özdeğerleri $n \ge \ell + 1$ için $-1/(4n^2)$'dir. Bir hesap bunu kontrol eder. $(0, \infty)$'u $(0, R)$'ye kesin, $u(0) = u(R) = 0$ koyun ve $r_j = jh$'de $-u''$ yerine $(2u_j - u_{j-1} - u_{j+1})/h^2$ fark bölümünü koyun. Bu, simetrik ve üç köşegenli bir matris verir; özdeğerlerini @sec:essp-computing kısmındaki Sturm sayımı bulur.

::: algorithm alg:schr-radial-eigen (Hidrojenin radyal özdeğerleri)
1. girdi: $\ell \ge 0$, $h$ adımı, $R$ uzunluğu ve $k \ge 0$ indisi
2. $N = R/h - 1$, $j = 1, \ldots, N$ için $r_j = jh$, $a_j = 2/h^2 + \ell(\ell + 1)/r_j^2 - 1/r_j$ ve $b = -1/h^2$ olsun
3. köşegeni $a_j$, köşegen dışı elemanları $b$ olan üç köşegenli matrisin $k$ numaralı özdeğerini @alg:essp-box-eigenvalues ile bulun
4. onu $-1/(4(k + \ell + 1)^2)$'nin bir yaklaşık değeri olarak döndürün
:::

```go file=examples/N12/schrodinger/schrodinger.go region=radial
for j := range d {
    r := float64(j+1) * h
    d[j] = 2/(h*h) + c/(r*r) - 1/r
}
```

$h = 0.01$ ve $R = 200$ ile:

| $n$ | $-1/(4n^2)$ | $\ell = 0$ | $\ell = 1$ | $\ell = 2$ |
| --- | --- | --- | --- | --- |
| $1$ | $-0.2500000000$ | $-0.2499984375$ | | |
| $2$ | $-0.0625000000$ | $-0.0624999023$ | $-0.0625000326$ | |
| $3$ | $-0.0277777778$ | $-0.0277777585$ | $-0.0277777928$ | $-0.0277777791$ |
| $4$ | $-0.0156250000$ | $-0.0156249939$ | $-0.0156250077$ | $-0.0156250012$ |

$n$ düzeyi, teoremin söylediği gibi, her $\ell < n$ için $\ell$ sütununda ortaya çıkar ve bir satırdaki değerler birbiriyle en çok $2 \cdot 10^{-7}$, $-1/(4n^2)$ ile en çok $2 \cdot 10^{-6}$ hatayla uyuşur. $\ell = 0$ için hata $h^2$ gibi küçülür ve $h^2/(64 n^4)$ ile üç basamağa kadar uyuşur (@fig:schr-computing). Daha büyük $n$ için, büyüklüğü $r^n e^{-r/(2n)}$ olan özfonksiyon $r = 200$'de küçük değildir ve $R$'deki duvar özdeğeri yükseltir (@exr:schr-compute-radial).

::: figure fig:schr-computing {fig=n12-schr-computing width=0.95}
Sonlu fark özdeğerinin hatası, $\ell = 0$, $R = 200$ ve $n = 1, 2, 3$ için, logaritmik ölçeklerde $h$ adımına karşı; $h = 0.2, 0.1, 0.05, 0.025, 0.0125$. Noktalı doğrular $h^2/(64 n^4)$'tür.
:::

@eq:schr-hermite içindeki Hermite fonksiyonları $2^n n!$'i ve katsayıları büyük polinomları içerir. Bir indirgeme bağıntısı ikisinden de kaçınır. $\mathcal{S}(\mathbb{R})$ üzerinde $x = (a + a^*)/\sqrt 2$ olduğundan @prop:schr-ladder, $x \varphi_k = (\sqrt{k} \, \varphi_{k-1} + \sqrt{k + 1} \, \varphi_{k+1})/\sqrt 2$ verir.

::: algorithm alg:schr-hermite (İndirgeme bağıntısıyla Hermite fonksiyonları)
1. girdi: $n \ge 0$ ve bir $x$ noktası
2. $\varphi_0 = \pi^{-1/4} e^{-x^2/2}$ olsun
3. $k = 0, \ldots, n - 1$ için, $\varphi_{-1} = 0$ ile, $\varphi_{k+1} = (\sqrt 2 \, x \varphi_k - \sqrt k \, \varphi_{k-1}) / \sqrt{k + 1}$ olsun
4. $\varphi_0(x), \ldots, \varphi_n(x)$'i döndürün
:::

```go file=examples/N12/schrodinger/schrodinger.go region=hermite
for k := 0; k < n; k++ {
    next := math.Sqrt2 * x * p[k]
    if k > 0 {
        next -= math.Sqrt(float64(k)) * p[k-1]
    }
    p[k+1] = next / math.Sqrt(float64(k+1))
}
```

Paketin testi $\varphi_m \varphi_n$'yi $[-14, 14]$ üzerinde, adımı $0.01$ olan bir Riemann toplamıyla toplar ve $m, n \le 30$ için birim matrisi en çok $10^{-12}$ hatayla bulur. Toplam bu kadar doğrudur, çünkü integrali alınan fonksiyonlar pürüzsüzdür ve uçlarda çok küçüktür.

::: check chk:schr-computing
1. $n$ düzeyini sabit bir doğrulukla hesaplamak için $R$ neden $n^2$ gibi büyümelidir?
2. $\varphi_1(1)$ ve $\varphi_2(1)$'i @alg:schr-hermite ile hesaplayın ve @ex:schr-first-hermite ile karşılaştırın.
:::
