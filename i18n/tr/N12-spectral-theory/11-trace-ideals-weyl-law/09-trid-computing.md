---
title: "Isı izlerini hesaplamak"
source: content/N12-spectral-theory/11-trace-ideals-weyl-law/09-trid-computing.md
source_hash: "1e740923"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birim diskin Dirichlet özdeğerleri $j_{m,k}^2$'dir; burada $j_{m,k}$, $J_m$ Bessel fonksiyonunun $k$-ıncı pozitif sıfırıdır. $J_m(r) e^{\pm im\theta}$'dan dolayı $m = 0$ için basit, $m \ge 1$ için çift katlıdırlar. Birçoğunu hesaplamak için iyi başlangıç noktaları ve güvenli kök aralıkları gerekir. Birincisini McMahon açılımı verir: $\beta = (k + \frac m2 - \frac14)\pi$ ve $\mu = 4m^2$ olmak üzere $j_{m,k} \approx \beta - \frac{\mu - 1}{8\beta} - \frac{4(\mu - 1)(7\mu - 31)}{3(8\beta)^3}$. Kök aralıkları iç içe geçmeden gelir. $(x^{1-m} J_{m-1})' = -x^{1-m} J_m$ ve $(x^m J_m)' = x^m J_{m-1}$ olduğundan Rolle teoremi, $J_{m-1}$'in ardışık iki sıfırı arasına $J_m$'nin bir sıfırını, $J_m$'nin ardışık iki sıfırı arasına da $J_{m-1}$'in bir sıfırını koyar.

::: algorithm alg:trid-bessel-zeros (Diskin Dirichlet özdeğerleri)
1. girdi: bir $\lambda > 0$ sınırı; $x = \sqrt\lambda$ olsun
2. $J_0$'ın $x + 2\pi(x + 4)$'ün altındaki sıfırlarını, McMahon tahminlerinden başlayan Newton yöntemiyle, her birini tahmininin çevresindeki $1$ uzunluğundaki aralıkta bulun
3. $J_{m-1}$'in ilk sıfırı $x$'in altında olduğu sürece $m = 1, 2, \ldots$ için: $J_{m-1}$'in her ardışık iki sıfırı arasında $J_m$'nin sıfırını bulun. McMahon tahmininden başlayan Newton yöntemini kullanın ve bir Newton adımı kök aralığından çıkarsa ikiye bölün
4. $x$'in altındaki sıfırların karelerini, $m \ge 1$ olan $J_m$'lerin sıfırlarını iki kez alarak, artan sırada döndürün
:::

```go file=examples/N12/heattrace/heattrace.go region=mcmahon
beta := (float64(k) + float64(m)/2 - 0.25) * math.Pi
mu := 4 * float64(m*m)
b8 := 8 * beta
return beta - (mu-1)/b8 - 4*(mu-1)*(7*mu-31)/(3*b8*b8*b8)
```

Son kök aralığı yukarıdan açık olduğundan her mertebe en üstteki sıfırını kaybeder, dolayısıyla üst uç $\pi/2$'den biraz fazla aşağı iner. $j_{m,1} > m$ olduğundan $x$'e kadar olan mertebeler gerekir ve 2. adımdaki $2\pi(x + 4)$ payı bu kaybı karşılar. Test, $j_{0,1}$ ve $j_{1,1}$'i $10^{-9}$ hassaslıkla, $m \le 20$ için ise sıfırlarda $|J_m| < 10^{-12}$ olduğunu kontrol eder. $\lambda = 9000$ ile, $\lambda_{2000} = \lambda_{2001} = 8161.13$ olmak üzere $2000$'den fazla özdeğer döndürür, dolayısıyla $2000$'de bir kesme çift katlı bir çifti ayırır. Bu $\lambda$'da Weyl yasası Ivrii'nin terimiyle birlikte $N(\lambda) \approx \lambda/4 - \sqrt\lambda/2 = 1995$ verir.

Sınırı pürüzsüz olan düzlemsel bir bölge için, $A$ alan ve $L$ sınırın uzunluğu olmak üzere $\operatorname{tr} e^{t\Delta_U} = \frac{A}{4\pi t} - \frac{L}{8\sqrt{\pi t}} + c + o(1)$'dir ve deliksiz bir bölge için $c = \frac16$'dır. Bir zaman penceresinde en küçük kareler uydurması $A$, $L$ ve $c$'yi geri verir.

::: algorithm alg:trid-heat-fit (Bir ısı izinden alan ve uzunluk)
1. girdi: $\lambda_1, \ldots, \lambda_K$ özdeğerleri, bir $[t_0, t_1]$ penceresi ve bir $n \ge 3$ zaman sayısı
2. eşit aralıklı $n$ tane $t_i \in [t_0, t_1]$ için $Z_i = \sum_{k \le K} e^{-t_i \lambda_k}$ ve $\phi(t_i) = \big( \frac{1}{4\pi t_i}, -\frac{1}{8\sqrt{\pi t_i}}, 1 \big)$ olsun
3. $\sum_i \phi(t_i) \phi(t_i)^T x = \sum_i Z_i \phi(t_i)$ normal denklemlerini Gauss eleme yöntemiyle çözün
4. $(A, L, c) = x$ döndürün
:::

```go file=examples/N12/heattrace/heattrace.go region=fit
phi := [3]float64{1 / (4 * math.Pi * t), -1 / (8 * math.Sqrt(math.Pi*t)), 1}
z := Trace(eig, t)
for a := 0; a < 3; a++ {
    for b := 0; b < 3; b++ {
        g[a][b] += phi[a] * phi[b]
    }
    r[a] += phi[a] * z
}
```

Diskin ilk $2000$ özdeğeri, $n = 50$ ve $[0.002, 0.02]$ penceresiyle uydurma $A = 3.141690$, $L = 6.287627$ ve $c = 0.170516$ verir; gerçek değerler $\pi = 3.141593$, $2\pi = 6.283185$ ve $\frac16$'dır. Pencere bir uzlaşmadır. $t_0$'da eksik özdeğerlerin katkısı yaklaşık $e^{-t_0 \lambda_{2000}}/(4t_0) \approx 10^{-5}$'tir. $t_1$'de modelin dışarıda bıraktığı $\sqrt t$ mertebesindeki terimler daha büyüktür ve en çok $c$'yi kaydırırlar. Kare için test, $t = 0.01$'de @eq:trid-square-trace eşitliğini $10^{-8}$ hassaslıkla kontrol eder.

::: check chk:trid-computing
1. Disk için yapılan uydurma neden $A$'yı $L$'den, $L$'yi de $c$'den daha doğru verir?
2. $j_{2,1} = 5.1356$ ve $j_{0,2} = 5.5201$ verildiğine göre, katlılıkla sayıldığında $j_{2,1}^2$ diskin kaçıncı özdeğeridir?
:::
