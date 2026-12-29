---
title: ln x'te bir ızgara üzerinde hesap
source: content/N23-special-functions-asymptotics-approximation/11-mellin-and-hankel/09-melh-computing.md
source_hash: "f19cddbf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## $\ln x$'te yamuk kuralı

$x = e^u$ ile Mellin dönüşümü, $F(u) = f(e^u) \, e^{su}$ olmak üzere $f^*(s) = \int_{-\infty}^\infty F(u) \, du$'dur. Temel şeritte $F$ iki uçta da üstel olarak azalır. Bu yüzden bütün doğru üzerinde, adımı $h > 0$ olan yamuk kuralını alırız:
$$ S_h(s) = h \sum_{j=-\infty}^\infty f(e^{jh}) \, e^{jhs} . $$ {#eq:melh-trapezoid}
$e^{jh}$ düğümleri logaritmik ölçekte eşit aralıklıdır ve 0 yakınında birçoğu vardır. Tekil bir $x^{s-1}$ çarpanı zarar vermez.

*Hata.* $s = \sigma + it$ olsun, $f$, $\alpha \le \pi$ ile $|{\operatorname{Arg} z}| < \alpha$ sektöründe holomorf olsun ve şöyle olsun:
$$ M = \sup_{|\theta| < \alpha} e^{-t\theta} \int_0^\infty |f(x e^{i\theta})| \, x^{\sigma - 1} \, dx < \infty . $$ {#eq:melh-sector-bound}
O zaman $F$, $|\operatorname{Im} z| < \alpha$ için holomorftur ve $\int |F(u + i\theta)| \, du \le M$'dir. Ayrıca $|u| \to \infty$ için, daha küçük her şeritte düzgün olarak, $F(u + i\theta) \to 0$ ise @thm:eums-trapezoid-line şunu verir:
$$ |S_h(s) - f^*(s)| \le \frac{2M}{e^{2\pi\alpha/h} - 1} . $$ {#eq:melh-trapezoid-error}
Demek ki adım yarıya indirilince üstel çarpanın karesi alınmış olur ve doğru basamakların sayısı iki katına çıkar. @thm:psum-poisson, $u \mapsto h F(hu)$'ya uygulanabiliyorsa kesin bir biçim de vardır:
$$ S_h(s) = \sum_{m=-\infty}^\infty f^* \Big( s + \frac{2\pi i m}{h} \Big) . $$ {#eq:melh-aliasing}
Hata, $m \ne 0$ olan terimlerin toplamıdır. $f^*$ doğrunun yukarılarında ve aşağılarında küçükse bunlar da küçüktür.

::: example ex:melh-grid ($\Gamma(\frac12)$ değeri)
$f(x) = e^{-x}$ ve $s = \frac12$ olsun. $\alpha < \frac\pi2$ olan sektörde $\int_0^\infty e^{-x \cos\theta} x^{-1/2} \, dx = \sqrt{\pi / \cos\theta}$'dır. Demek ki $M = \sqrt{\pi/\cos\alpha}$'dır ve en iyi sınırı veren $\alpha$'yı alabiliriz. $S_h - \sqrt\pi$ hataları $2 \operatorname{Re} \sum_{m \ge 1} \Gamma(\frac12 + \frac{2\pi i m}{h})$ sayılarıdır.

| $h$ | hata | @eq:melh-trapezoid-error sınırı |
| --- | --- | --- |
| 1 | $1.37 \cdot 10^{-4}$ | $1.1 \cdot 10^{-3}$ |
| $\frac12$ | $1.24 \cdot 10^{-8}$ | $7.9 \cdot 10^{-8}$ |
| $\frac14$ | $2.9 \cdot 10^{-17}$ | $3.0 \cdot 10^{-16}$ |

Toplam bir yerde kesilmelidir. Sağ uçta $u \ge 4$ için $e^{-e^u}$, $10^{-23}$'ün altındadır. Sol uçta $F$ yalnızca $e^{u/2}$ gibi azalır ve $u = -U$'nun altındaki parça yaklaşık $2 e^{-U/2}$'dir. $U = 64$ için bu $2.5 \cdot 10^{-14}$'tür ve $h = \frac12$ ile $[-64, 4]$ üzerinde 137 düğüm gerekir. Yavaş azalan bir sol uç, ortadaki doğruluktan daha çok düğüme mal olur. Bu, @thm:melh-direct ile iyileştirilebilir: $f$'nin 0'daki ilk terimlerini çıkarın; bunların $(0, e^{-U})$ üzerindeki integralleri bilinir.
:::

@fig:melh-grid (a), örneğin $F$ fonksiyonunu düğümlerle birlikte gösteriyor. (b) kısmı kuralı, $x$'te bir kuralla karşılaştırıyor. Orada tekil $x^{-1/2}$ çarpanı mertebeyi sınırlar ve hata yalnızca adımın karekökü gibi azalır.

::: figure fig:melh-grid {fig=n23-melh-grid width=1}
$e^{-x}$'in $s = \frac12$'deki dönüşümü. (a) $-8 \le u \le 3$ için $F(u) = e^{u/2} e^{-e^u}$ fonksiyonu ve $h = \frac12$ ile düğümler. (b) Hatanın mutlak değeri, düğüm sayısına göre. Noktalar: $[-64, 4]$ üzerinde $u = \ln x$'te yamuk kuralı. Kareler: $[0, 50]$ üzerinde $e^{-x} x^{-1/2}$ için $x$'te orta nokta kuralı.
:::

*Aynı anda birçok değer.* $s = c + \frac{2\pi i k}{Nh}$ ve $N$ tane $u_j = u_0 + jh$ düğümü için toplam şudur:
$$ h \, e^{2\pi i k u_0/(Nh)} \sum_{j=0}^{N-1} f(e^{u_j}) \, e^{c u_j} \, e^{2\pi i jk/N} . $$
$-\frac N2 \le k < \frac N2$ için sayılar bir [[discrete-fourier-transform|ayrık Fourier dönüşümü]] oluşturur. Hızlı Fourier dönüşümü onları $N^2$ yerine $N \log_2 N$'nin bir katı kadar işlemle hesaplar. $\operatorname{Re} s = c$ doğrusu üzerindeki ters dönüşüm aynı türden bir toplamdır.

## Bir korelasyon olarak Hankel dönüşümü

$x = e^u$ ve $y = e^w$ olsun. O zaman
$$ \mathcal{H}_\nu f(e^w) = \int_{-\infty}^\infty f(e^u) \, e^{2u} \, J_\nu(e^{u + w}) \, du . $$ {#eq:melh-correlation}
Çekirdek yalnızca $u + w$'ye bağlıdır. $0 \le j, k < N$ için $u_j = u_0 + jh$ ve $w_k = w_0 + kh$ ile yamuk kuralı şunu verir:
$$ \mathcal{H}_\nu f(e^{w_k}) \approx \sum_{j=0}^{N-1} a_j \, b_{j+k} , \qquad a_j = h \, f(e^{u_j}) \, e^{2u_j} , \quad b_m = J_\nu(e^{u_0 + w_0 + mh}) . $$ {#eq:melh-discrete-hankel}
$J_\nu$'nün $N^2$ değil, yalnızca $2N - 1$ değeri gerekir. $a_j$'yi çevrimsel bir dizinin $-j$ yerine koyarsak toplam çevrimsel bir evrişim olur ve üç Fourier dönüşümü onu hesaplar. Dizinin en az $2N - 1$ yeri olmalı, boş yerler sıfırlarla doldurulmalıdır; böylece hiçbir indis başa dönüp yanlış bir değere rastlamaz.

```go file=examples/N23/mellin/grid.go region=hankel
size := 1
for size < 2*n {
    size *= 2
}
a, b := make([]complex128, size), make([]complex128, size)
for j, v := range f {
    a[(size-j)%size] = complex(h*v*math.Exp(2*(u0+float64(j)*h)), 0)
}
for m := 0; m < 2*n-1; m++ {
    b[m] = complex(J(math.Exp(u0+w0+float64(m)*h)), 0)
}
fft(a, 1)
fft(b, 1)
for i := range a {
    a[i] *= b[i]
}
fft(a, -1)
g := make([]float64, n)
for k := range g {
    g[k] = real(a[k]) / float64(size)
}
return g
```

::: example ex:melh-hankel-check (Özfonksiyonlarla bir kontrol)
@thm:melh-hankel-plancherel gereğince $\phi_0(x) = e^{-x^2/2}$ ve $\phi_1(x) = e^{-x^2/2}(1 - x^2)$ için $\mathcal{H}_0 \phi_0 = \phi_0$ ve $\mathcal{H}_0 \phi_1 = -\phi_1$'dir. $u$ ve $w$ $-11.5$'ten $2.3$'e gitmek üzere $N$ düğüm alırız, dolayısıyla $x$ ve $y$ $1.0 \cdot 10^{-5}$'ten $10.0$'a gider. Tablo, $N$ tane $y$ noktasındaki mutlak değerce en büyük hatayı içerir.

| $N$ | $h$ | $\phi_0$ için hata | $\phi_1$ için hata |
| --- | --- | --- | --- |
| 32 | 0.445 | $7.5 \cdot 10^{-2}$ | $2.0 \cdot 10^{-1}$ |
| 64 | 0.219 | $5.2 \cdot 10^{-3}$ | $1.9 \cdot 10^{-2}$ |
| 128 | 0.109 | $2.4 \cdot 10^{-6}$ | $3.1 \cdot 10^{-5}$ |
| 256 | 0.0541 | $4.9 \cdot 10^{-11}$ | $4.9 \cdot 10^{-11}$ |

Son hata, integralin $x_0 = e^{-11.5}$'in altındaki parçasıdır ve $\frac{x_0^2}{2} = 5.1 \cdot 10^{-11}$'e yakındır. Orada daha çok düğüm yardım etmez, sol ucu kaydırmak gerekir. Büyük hatalar büyük $y$'lere aittir. $|{\operatorname{Arg} z}| < \alpha$ sektöründe $J_0(yz)$ çarpanı $e^{y |z| \sin\alpha}$ gibi büyür, dolayısıyla $M$ güçlü biçimde $y$'ye bağlıdır ve $h$, en büyük $y$ için yeterince küçük olmalıdır.

$\mathcal{H}_0 f(y) = \frac12 e^{-y^2/4}$ olan $f(x) = e^{-x^2}$ için programı $N = 256$ ile aynı ızgara üzerinde iki kez uyguladık. Sonuç ile $f$ arasındaki fark en çok $2.6 \cdot 10^{-9}$'dur.
:::

::: pitfall pit:melh-cutoff (Sonucu değiştiren bir kesme)
$f(x) = x^{-1/2}$ olsun. $\mathcal{H}_0 f(1) = \int_0^\infty \sqrt x \, J_0(x) \, dx$ integrali yakınsamaz, çünkü $J_0(x)$ yalnızca $\sqrt{\frac{2}{\pi x}}$ gibi azalır. Bir program bir $R$'de durmak zorundadır ve bir sayı yazar:

| $R$ | 50 | 51 | 52 | 53 |
| --- | --- | --- | --- | --- |
| $\int_0^R \sqrt x \, J_0(x) \, dx$ | $-0.215$ | $0.435$ | $1.125$ | $1.220$ |

Değer, ne kadar büyük olursa olsun her $R$ için $\sqrt{2/\pi} = 0.798$ genliğiyle yükselir ve alçalır. $\ln x$'teki ızgara bunu gizler, çünkü kesmesi çok uzaktadır ve oradaki adımı $J_0$'ın bir periyodundan büyüktür. Bir $e^{-\delta x}$ çarpanıyla integral yakınsar. $\delta = 0.1$, $0.01$ ve $0.001$ için $0.5244$, $0.4832$ ve $0.4785$'tir. $\delta \to 0+$ iken limit, @exr:melh-bessel çözümünün gösterdiği gibi, $\frac{\sqrt2 \, \Gamma(3/4)}{\Gamma(1/4)} = 0.4780$'dir. Hesaplamadan önce bu sayılardan hangisinin kastedildiği söylenmelidir.
:::

::: check chk:melh-computing
1. $f(x) = \frac{1}{1 + x}$ için $s = \frac12$'deki @eq:melh-aliasing hatası $h$'ye nasıl bağlıdır? İlk terimi verin.
2. @eq:melh-discrete-hankel formülü neden $w_0 \ne u_0$ ile de kullanılabilir ve bu, yapılacak işte neyi değiştirir?
3. Bir program, $[0, 1]$'in gösterge fonksiyonunun $\mathcal{H}_0$ dönüşümünü $\ln x$'te bir ızgara üzerinde hesaplıyor. @eq:melh-trapezoid-error uygulanabilir mi?
:::
