---
title: Radon-Nikodym teoremi
source: content/N6-measure/09-radon-nikodym/05-radn-theorem.md
source_hash: "6c41403b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\nu$'nün $\mu$'ye göre bir $g$ yoğunluğu varsa, onu nasıl bulabiliriz? $x$ çevresindeki küçük bir $I$ aralığında $\nu(I) = \int_I g \, d\mu \approx g(x) \mu(I)$ olur. Bu yüzden, giderek küçülen aralıklarda $\nu(I) / \mu(I)$ oranları $g(x)$'e yakınsamalıdır. @fig:radn-ratios bunu $I = (k 2^{-n}, (k + 1) 2^{-n}]$ biçimindeki dyadik aralıklar üzerinde gösterir.

::: figure fig:radn-ratios {fig=n6-radn-ratios width=0.95}
$[0, 1]$ üzerinde $\nu = g \cdot m$ ölçüsü, $g(x) = 1 + 0.8 \sin 2\pi x$. Basamak fonksiyonları, $n = 2$, $4$ ve $6$ için $2^{-n}$ uzunluklu dyadik aralıklardaki $\nu(I) / m(I)$ oranlarıdır. $n$ büyüdükçe ince bir eğri olarak çizilen $g$'ye yaklaşırlar.
:::

::: algorithm alg:radn-dyadic (İki ölçünün dyadik oranları)
1. girdi: $[0, 1]$ üzerinde $\nu$'nün $F$ dağılım fonksiyonu ile $\mu$'nün $M$ dağılım fonksiyonu, bir $x \in (0, 1]$ noktası ve bir $n$ düzeyi
2. $k = \lceil 2^n x \rceil - 1$, $s = k 2^{-n}$ ve $t = (k + 1) 2^{-n}$ olsun
3. $(F(t) - F(s)) / (M(t) - M(s))$ değerini döndürün; bu, $I = (s, t]$ üzerinde $\nu(I) / \mu(I)$ oranıdır
:::

```go file=examples/N6/radon/radon.go region=dyadic
// x lies in (k w, (k+1) w], with w = 2^-n
w := math.Ldexp(1, -n)
k := math.Ceil(x/w) - 1
s, t := k*w, (k+1)*w
return (F(t) - F(s)) / (M(t) - M(s))
```

$\mu = m$ ve sürekli bir yoğunluk için oranlar, integraller için ortalama değer teoremi gereğince her noktada $g(x)$'e yakınsar. $\mu = m$ ve integrallenebilir bir yoğunluk için oranlar hemen her noktada $g(x)$'e yakınsar. Bu, Bölüm 10'un ispatladığı Lebesgue türev teoremidir. Burada yoğunluğun var olduğunu başka bir yoldan ispatlıyoruz.

::: theorem thm:radn-radon-nikodym (Radon-Nikodym teoremi)
$\mu$ ve $\nu$, $(X, \mathcal{A})$ üzerinde $\nu \ll \mu$ olan σ-sonlu ölçüler olsun. O zaman ölçülebilir bir $g : X \to [0, \infty)$ vardır ve
$$ \nu(A) = \int_A g \, d\mu \qquad (A \in \mathcal{A}) , $$ {#eq:radn-rn}
eşitliği sağlanır. Böyle iki fonksiyon $\mu$-hemen her yerde eşittir. $\nu$, $\nu \ll \mu$ olan bir işaretli ölçü ise @eq:radn-rn, $\mu$'ye göre integrallenebilir ve $\mu$-hemen her yerde tek olan bir $g$ fonksiyonu için geçerlidir.
:::

::: proof
Önce $\mu$ ve $\nu$ sonlu olsun ve $\rho = \mu + \nu$ alın. $f \in L^2(\rho)$ için Hölder eşitsizliği (@thm:lsp-holder) şunu verir:
$$ \Big| \int f \, d\nu \Big| \le \int |f| \, d\rho \le \rho(X)^{1/2} \Big( \int f^2 \, d\rho \Big)^{1/2} . $$
$\rho$-sıfır olan her küme $\nu$-sıfırdır, bu yüzden $\Lambda f = \int f \, d\nu$, $L^2(\rho)$ üzerinde sınırlı bir doğrusal fonksiyoneldir. @prop:lsp-l2-functional gereğince her $f \in L^2(\rho)$ için $\int f \, d\nu = \int f h \, d\rho$ olacak şekilde bir $h \in L^2(\rho)$ vardır. $f = \mathbf{1}_A$ için bu, $0 \le \nu(A) = \int_A h \, d\rho \le \rho(A)$ demektir. $A = \{h < 0\}$ ve $A = \{h > 1\}$ alınca bu kümelerin $\rho$-sıfır olduğunu görürüz, dolayısıyla $0 \le h \le 1$ alabiliriz. $\rho = \mu + \nu$ olduğundan
$$ \int f (1 - h) \, d\nu = \int f h \, d\mu . $$ {#eq:radn-von-neumann}
Bu, sınırlı ölçülebilir $f \ge 0$ için geçerlidir. @thm:mct-monotone teoremini $\min(f, j)$ fonksiyonlarına uygulayınca eşitlik her ölçülebilir $f \ge 0$ için de geçerli olur.

$Z = \{h = 1\}$ olsun. $f = \mathbf{1}_Z$ için @eq:radn-von-neumann, $0 = \int_Z h \, d\mu = \mu(Z)$ verir, dolayısıyla $\nu(Z) = 0$ da olur. Şimdi $f = \mathbf{1}_{A \setminus Z} / (1 - h)$ alın. @eq:radn-von-neumann eşitliğinin sol tarafı $\nu(A \setminus Z) = \nu(A)$ olur. Sağ tarafı ise $Z$ dışında $g = h / (1 - h)$, $Z$ üzerinde $g = 0$ için $\int_A g \, d\mu$ olur.

σ-sonlu durumda $X$'i, hem $\mu$-ölçüsü hem $\nu$-ölçüsü sonlu olan ayrık $X_k$ kümelerine bölün. Sonlu durum her $X_k$ üzerinde bir $g_k$ verir. O zaman $g = \sum_k g_k \mathbf{1}_{X_k}$, iki taraftaki sayılabilir toplamsallık sayesinde @eq:radn-rn eşitliğini sağlar. Tekliğin ve işaretli $\nu$ durumunun ispatı @exr:radn-rn-proof alıştırmasıdır.
:::

Bu ispat von Neumann'a aittir. @fig:radn-von-neumann, $[0, 1]$ üzerinde $\mu = m$ ve $\nu = 2x \, dx$ için ispatı izler. Burada $\rho$'nun yoğunluğu $1 + 2x$'tir, $\Lambda$'yı temsil eden fonksiyon $h = \frac{2x}{1 + 2x}$'tir ve $g = \frac{h}{1 - h} = 2x$ bulunur.

::: figure fig:radn-von-neumann {fig=n6-radn-von-neumann width=0.95}
$[0, 1]$ üzerinde $\mu = m$ ve $\nu = 2x \, dx$ için von Neumann'ın ispatı. Solda: $\mu$'nün $1$, $\nu$'nün $2x$ ve $\rho = \mu + \nu$'nün $1 + 2x$ yoğunlukları. Sağda: $\int f \, d\nu = \int f h \, d\rho$ eşitliğini sağlayan ve $0$ ile $1$ arasında kalan $h = \frac{2x}{1 + 2x}$ fonksiyonu ile $g = \frac{h}{1 - h} = 2x$ yoğunluğu.
:::

::: definition def:radn-derivative (Radon-Nikodym türevi)
@thm:radn-radon-nikodym içindeki $g$ fonksiyonuna $\nu$'nün $\mu$'ye göre **Radon-Nikodym türevi** (Radon-Nikodym derivative) denir ve $\frac{d\nu}{d\mu}$ ile gösterilir. $\mu$-hemen her yerde eşitlik farkıyla belirlidir.
:::

::: pitfall pit:radn-counting ($\mu$ ölçüsü σ-sonlu olmalıdır)
$\kappa$, $[0, 1]$'in Borel kümeleri üzerindeki sayma ölçüsü olsun. $\kappa$-sıfır olan tek küme $\emptyset$'dir, dolayısıyla $m \ll \kappa$ olur. $m = g \cdot \kappa$ olsaydı, her $x$ için $0 = m(\{x\}) = g(x)$ olurdu. Bu da $m = 0$ demektir ve yanlıştır. $[0, 1]$ üzerindeki sayma ölçüsü σ-sonlu değildir.
:::

Türevler, gösterimin kurallarına uyar.

::: proposition prop:radn-chain-rule (Zincir kuralı)
$\lambda$, $\nu$ ve $\mu$, $\lambda \ll \nu \ll \mu$ olan σ-sonlu ölçüler olsun.

1. Her ölçülebilir $f \ge 0$ için $\int f \, d\nu = \int f \frac{d\nu}{d\mu} \, d\mu$.
2. $\lambda \ll \mu$ ve $\mu$-hemen her yerde $\frac{d\lambda}{d\mu} = \frac{d\lambda}{d\nu} \frac{d\nu}{d\mu}$.
:::

::: proof
Birinci madde, $\nu = \frac{d\nu}{d\mu} \cdot \mu$ için @eq:mct-density eşitliğidir. İkinci madde için $\mu$-sıfır olan bir küme $\nu$-sıfırdır, sonra da $\lambda$-sıfırdır. $f = \mathbf{1}_A \frac{d\lambda}{d\nu}$ ile birinci madde gereğince $\lambda(A) = \int_A \frac{d\lambda}{d\nu} \, d\nu = \int_A \frac{d\lambda}{d\nu} \frac{d\nu}{d\mu} \, d\mu$ olur. @thm:radn-radon-nikodym içindeki teklik ispatı tamamlar.
:::

::: check chk:radn-theorem
1. $[0, \infty)$ üzerinde $\nu(A) = \int_A e^{-x} \, dx$ için $\frac{d\nu}{dm}$'yi ve $\frac{dm}{d\nu}$'yi bulun.
2. Von Neumann'ın ispatında, elemanları fonksiyon sınıfları olan $L^2(\rho)$ üzerinde $\Lambda$ fonksiyoneli neden iyi tanımlıdır?
3. $\mu$ ve $\nu$ sonlu ve $\nu \le \mu$ olsun. Hemen her yerde $0 \le \frac{d\nu}{d\mu} \le 1$ olduğunu gösterin.
:::
