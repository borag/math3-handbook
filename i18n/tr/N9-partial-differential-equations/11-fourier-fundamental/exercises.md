---
title: "Alıştırmalar"
source: content/N9-partial-differential-equations/11-fourier-fundamental/exercises.md
source_hash: "5fa0b2fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pfs-symbols {level=1}
$\mathbb{R}$ üzerinde $\frac{d}{dx} + 2$ için, $\mathbb{R}^n$ üzerinde $\Delta^2$ için, $\mathbb{R}^2$ üzerinde $\partial_x\partial_y$ ve $\partial_x + i\partial_y$ için, $\mathbb{R}^n \times \mathbb{R}$ üzerinde $\mu > 0$ ile $i\partial_t + \Delta$ ve $\partial_t^2 - \Delta + \mu^2$ için sembolü ve gerçek sıfırlarını verin. $t$'nin dual değişkeni $\tau$'dur.
:::

::: exercise exr:pfs-first-order {level=1}
$a \in \mathbb{R}$ olsun. $\frac{d}{dx} + a$'nın, desteği $[0, \infty)$'da olan bir temel çözümünü ve desteği $(-\infty, 0]$'da olan bir temel çözümünü bulun. Bunların hangileri ılımlıdır?
:::

::: exercise exr:pfs-third-order {level=1}
Doğru üzerinde $u_t + u_{xxx} = 0$'ın dağılma bağıntısını, faz hızını ve grup hızını bulun. Paketler hangi yönde hareket eder?
:::

::: exercise exr:pfs-heat-semigroup {level=1}
$K_t$'nin dönüşümünü yazın. Onu, $s, t > 0$ için $\int K_t \, dx = 1$ ve $K_s * K_t = K_{s+t}$ olduğunu ispatlamak için kullanın.
:::

::: exercise exr:pfs-exponential {level=2}
$a > 0$ olsun. $\mathbb{R}$ üzerinde $\frac{d^2}{dx^2} - a^2$'nin, $\pm\infty$'da $0$'a yakınsayan temel çözümünü ve desteği $[0, \infty)$'da olan temel çözümünü bulun. Farkları nedir?
:::

::: exercise exr:pfs-heat-proof {level=2}
@prop:pfs-heat önermesinin 1. maddesini, @thm:pfs-wave teoreminin ispatının 5 ve 6. adımlarındaki gibi, $x$'e göre dönüşümle ispatlayın.
:::

::: exercise exr:pfs-complex {level=2}
$E = \frac{1}{2\pi(x + iy)}$'nin $(\partial_x + i\partial_y)E = \delta$'yı sağladığını logaritma olmadan ispatlayın. Kutupsal koordinatları kullanın.
:::

::: exercise exr:pfs-difference {level=2}
1. $P(\partial)$'nin iki temel çözümünün farkının $P(\partial)u = 0$'ın bir çözümü olduğunu ve böyle her $u$'nun ortaya çıktığını gösterin. $\frac{d^2}{dx^2}$'nin bütün temel çözümlerini bulun.
2. $\partial_t - \Delta$'nın @eq:pfs-heat içindeki $E$'den başka ılımlı ileri temel çözümünün olmadığını gösterin. Bunlardan ikisinin farkının dönüşümünün desteği nedir?
:::

::: exercise exr:pfs-tensor {level=2}
$E_1$ ve $E_2$, $\mathbb{R}$ üzerinde $P_1(\frac{d}{dx})E_1 = \delta$ ve $P_2(\frac{d}{dx})E_2 = \delta$ olan yerel integrallenebilir fonksiyonlar olsun. $E_1(x)E_2(y)$'nin $\mathbb{R}^2$ üzerinde $P_1(\partial_x)P_2(\partial_y)$'nin bir temel çözümü olduğunu gösterin. $\partial_x\partial_y$'nin bir temel çözümünü bulun.
:::

::: exercise exr:pfs-laplace-proof {level=3}
@prop:pfs-laplace önermesinin 2. maddesini ispatlayın. Bir $\varphi$ test fonksiyonu için $m(t) = \int K_t\varphi \, dx$'i inceleyin.
:::

::: exercise exr:pfs-bilaplacian {level=3}
$-\frac{|x|}{8\pi}$'nin $\mathbb{R}^3$ üzerinde $\Delta^2$'nin bir temel çözümü olduğunu gösterin. $\mathbb{R}^5$ üzerinde $c|x|^{-1}$ biçiminde radyal bir temel çözüm bulun.
:::

::: exercise exr:pfs-three-weights {level=3}
@lem:pfs-weights lemmasında $m = 2$ olsun.

1. Üç toplamı bir hesapla kontrol edin ve $\sum_j a_j\lambda_j^3 = \lambda_0 + \lambda_1 + \lambda_2$ olduğunu gösterin.
2. $\frac{d^2}{dx^2}$ için, $\eta = 1$ ve pozitif $\lambda_j$'lerle @eq:pfs-wagner formülünü kullanın. Hangi temel çözümü buluyorsunuz?
:::

::: exercise exr:pfs-plane-wave {level=3}
@thm:pfs-wave teoreminin 1. maddesini $n = 2$ için küre olmadan ispatlayın: $\xi$'yi birinci eksene döndürün ve önce $x_2$ üzerinden integral alın. Sonra $\mathbb{R}^2$ üzerinde, $t = 0$'da $u = g$, $u_t = h$ ve $g, h \in \mathcal{S}(\mathbb{R}^2)$ ile $u_{tt} = \Delta u$'nun çözümünü $t > 0$ için integrallerle yazın.
:::

::: exercise exr:pfs-liouville {level=3}
1. $\mathbb{R}^n$ üzerinde $P(\partial)$'nin sembolünün, belki $\xi = 0$ dışında, gerçek sıfırı olmasın. $P(\partial)u = 0$'ın her ılımlı çözümünün bir polinom olduğunu gösterin.
2. $u$, $\mathbb{R}^n$ üzerinde $|u(x)| \le C(1 + |x|)^N$ ile harmonik olsun. $u$'nun, derecesi en çok $N$ olan bir polinom olduğunu gösterin.
:::

::: exercise exr:pfs-malgrange1956 {level=4 source=malgrange1956}
Malgrange'ın ve Ehrenpreis'in [@ehrenpreis1954] ilk ispatları $P(\partial)\varphi$ için bir kestirimden başlar ve Hahn-Banach teoremini kullanır. İşte bu türden bir kestirim. $P$'nin derecesi $m$ olsun ve bir $\eta \in \mathbb{R}^n$ için $P_m(\eta) \ne 0$ olsun.

1. $p(z)$, bir değişkenli, $m$. dereceden, başkatsayısı $a$ olan bir polinom ve $F$, $\mathbb{C}$ üzerinde holomorf olsun. $|aF(0)| \le \frac{1}{2\pi} \int_0^{2\pi} |p(e^{i\theta})F(e^{i\theta})| \, d\theta$ olduğunu gösterin. $z^m \, \overline{p(1/\bar z)}$ polinomunun birim çember üzerindeki mutlak değeri aynıdır.
2. $\varphi \in C_c^\infty(\mathbb{R}^n)$, $|x| > R$ için $0$ olsun. 1. maddeyi $p(z) = P(2\pi i\xi + z\eta)$ ve $F(z) = \int \varphi(x) e^{-(2\pi i\xi + z\eta) \cdot x} \, dx$'e uygulayın ve $|P_m(\eta)| \, \lVert\varphi\rVert_{L^2} \le e^{|\eta|R} \, \lVert P(\partial)\varphi \rVert_{L^2}$ olduğunu gösterin.
3. $U$ sınırlı ve açık, $f \in L^2(U)$ olsun. Distribüsyonlar anlamında $P(\partial)u = f$ olan bir $u \in L^2(U)$ bulmak için $P(-\partial)$ için 2. maddeyi kullanın.
:::

::: exercise exr:pfs-lewy1957 {level=4 source=lewy1957}
$\mathbb{R}^3$ üzerinde $z = x + iy$ ve $L = \partial_x + i\partial_y - 2iz\partial_t$ olsun. $u$'nun $0$ yakınında $C^1$ sınıfından olduğunu ve $C^1$ sınıfından gerçek bir $\psi$ fonksiyonuyla $Lu = \psi'(t)$ olduğunu varsayın.

1. Küçük $r > 0$ için $V(r^2, t) = \int_{|z| = r} u(x, y, t) \, dz$ olsun. $s = r^2$ ile $V_s = i\pi\psi' + iV_t$ olduğunu gösterin.
2. $V + \pi\psi$'nin, $s > 0$ için $t + is$'ye göre holomorf, $s = 0$'a kadar sürekli ve orada gerçek olduğunu gösterin. Yansıma ile, $\psi$'nin $0$ yakınında analitik olduğu sonucunu çıkarın.
3. $Lu = f$'nin $0$ yakınında $C^1$ sınıfından çözümünün olmadığı pürüzsüz bir $f$ bulun.
:::

::: exercise exr:pfs-period {level=2 compute=true}
$g = e^{-x^2}$ ile ısı denklemini, $N = 256$ ve $t = 1$ ile @alg:pfs-spectral kullanarak çözün.

1. $\ell = 8, 12, 16, 20$ için ızgara üzerindeki en büyük hatayı hesaplayın ve @eq:pfs-period-error ile karşılaştırın.
2. $\ell = 8$ için $x = 0$'daki hatayı hesaplayın. Ona hangi kopyalar yol açar?
3. $t = 4$ ve $10^{-6}$'nın altında bir hata için hangi periyodu alırdınız?
:::

::: exercise exr:pfs-lean {level=2 lean=true}
Mathlib ile Lean'de $x$, $y$ ve $z$ birbirinden farklı üç gerçek sayı olsun. @lem:pfs-weights lemmasının $m = 2$ için ağırlıklarının toplamının $0$ olduğunu ispatlayın. `field_simp` ve `ring` kullanın.
:::

## Konuşalım

- İki kişi bir operatörün farklı temel çözümlerini buluyor. İkisini de nasıl kontrol edebilirler ve hangisini kullanmalılar?
- Isı her yere bir anda varır, bir ses varmaz. Bunu $E$ ve $W$'nin resimlerinde nerede görüyorsunuz?
- Bir gölete atılan taş, şapırtının bir dalga boyu olmadığı hâlde, neden farklı dalga boylarında halkalar oluşturur?
- Proje: bir kez vurulan bir yayın ya da uzun bir telin sesini on saniye kaydedin. Kısa dönüşümlerle zamanın frekansa karşı bir resmini yapın. Her frekansın varış zamanını bulun ve grup hızını $u_{tt} + a^2 u_{xxxx} = 0$ modeliyle karşılaştırın.
