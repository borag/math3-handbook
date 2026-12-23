---
title: "Kesimler yerine Poisson çekirdeği"
source: content/N13-harmonic-analysis/05-littlewood-paley/06-hlp-g-function.md
source_hash: "3a9205c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Parçalar $\Phi$'nin seçimine bağlıdır. $u(x, t) = P_t * f(x)$ Poisson genişlemesi hiçbir seçime bağlı değildir. $f$'nin yaklaşık $\frac1t$'ye kadar olan frekanslarını tutar ve $t \, \partial_t u$, $t$ ölçeğinde neyin değiştiğini gösterir. Demek ki $t \, \partial_t u$, $2^{-j}$ yerine sürekli bir $t$ ölçeğiyle, bir parçanın rolünü üstlenebilir.

::: definition def:hlp-g-function ($g(f)$ fonksiyonu ve alan integrali) {lean="none: Mathlib has no Poisson extension to the half-space"}
$f \in L^p(\mathbb{R}^n)$, $1 \le p < \infty$, olsun ve $u$, Poisson genişlemesi olsun. $x \in \mathbb{R}^n$ için şunları tanımlarız:
$$ g(f)(x) = \Big( \int_0^\infty |\partial_t u(x, t)|^2 \, t \, dt \Big)^{1/2} , \qquad Af(x) = \Big( \int_0^\infty \! \int_{|y - x| < t} |\partial_t u(y, t)|^2 \, t^{1-n} \, dy \, dt \Big)^{1/2} . $$ {#eq:hlp-g-function}
:::

$\partial_t u$ türevi süreklidir, dolayısıyla Tonelli teoremi gereğince ikisi de değerleri $[0, \infty]$'da olan Borel fonksiyonlarıdır. $g(f)(x)$, $\partial_t u$'yu $x$'in üzerindeki düşey doğru boyunca okur ve $Af(x)$ alan integrali onu, teğetsel olmayan limitleri aldığımız, $x$'in üzerindeki konide okur. @fig:hlp-g-function, $t^{1/2} |\partial_t u|$'yu gösteriyor.

::: figure fig:hlp-g-function {fig=n13-hlp-g-function width=0.95}
Solda: $f = 1_{[-1, 1]}$'in $u(x, t)$ Poisson genişlemesi. Sağda: $t^{1/2} |\partial_t u(x, t)|$, büyük olduğu yerde daha koyu. $f$'nin iki sıçramasının yakınında büyüktür ve açık renkli $x^2 = 1 + t^2$ eğrileri üzerinde sıfırdır.
:::

$p = 2$ için normu hesaplayabiliriz. $\partial_t u(\cdot, t)$'nin dönüşümü $-2\pi |\xi| e^{-2\pi t |\xi|} \hat f(\xi)$'dir. Plancherel teoremi ve Tonelli teoremi şunu verir:
$$ \lVert g(f) \rVert_2^2 = \int |\hat f(\xi)|^2 \int_0^\infty 4 \pi^2 |\xi|^2 e^{-4\pi t |\xi|} \, t \, dt \, d\xi = \frac14 \lVert f \rVert_2^2 . $$ {#eq:hlp-g-l2}
$\int (Af)^2 \, dx$'te önce $x$ üzerinden integral alırız. $|x - y| < t$ kümesinin ölçüsü $\omega_n t^n$'dir, dolayısıyla $\lVert Af \rVert_2^2 = \omega_n \lVert g(f) \rVert_2^2$'dir.

::: theorem thm:hlp-g-function (Poisson genişlemesinden normlar) {lean="none: new; Mathlib has no Poisson extension to the half-space"}
1. $f \in L^2(\mathbb{R}^n)$ için $\lVert g(f) \rVert_2 = \frac12 \lVert f \rVert_2$ ve $\lVert Af \rVert_2 = \frac12 \sqrt{\omega_n} \, \lVert f \rVert_2$'dir.
2. $1 < p < \infty$ için, yalnızca $n$ ve $p$'ye bağlı, şunu sağlayan $c, C > 0$ vardır:
$$ c \lVert f \rVert_p \le \lVert g(f) \rVert_p \le C \lVert f \rVert_p , \qquad c \lVert f \rVert_p \le \lVert Af \rVert_p \le C \lVert f \rVert_p \qquad (f \in L^p(\mathbb{R}^n)) . $$ {#eq:hlp-g-norms}
:::

Parçaların listesi artık $t$'nin ya da $t$'nin ve konideki bir noktanın bir fonksiyonudur. İntegrallerin yerine sonlu toplamlar koyar, @lem:hlp-vector lemmasını kullanır ve limite geçeriz.

::: proof
1\. madde yukarıda ispatlandı.

*Çekirdekler.* $k = \partial_t P_t |_{t=1}$ olsun. $P_t(x) = t^{-n} P_1(\frac xt)$ olduğundan $t \, \partial_t P_t = k_t$'dir. @eq:hmx-poisson gereğince $|k(x)| \le c (1 + |x|)^{-n-1}$ ve $|\nabla k(x)| \le c (1 + |x|)^{-n-2}$'dir. $|z| \le 1$ için $k^z(x) = k(x + z)$ olsun. $1 + |x|$ çarpanı en çok $2(1 + |x + z|)$'dir, dolayısıyla $k^z$ daha büyük bir $c$ ile aynı sınırları sağlar. $t \, \partial_t u(x + tz, t) = f * k^z_t(x)$ elde ederiz. Konide $y = x + tz$ ile
$$ g(f)(x)^2 = \int_0^\infty |f * k^0_t(x)|^2 \, \frac{dt}{t} , \qquad Af(x)^2 = \int_0^\infty \! \int_{|z| < 1} |f * k^z_t(x)|^2 \, dz \, \frac{dt}{t} . $$ {#eq:hlp-g-kernel}

*$Af$ için üst sınır.* $0 < a < b$ olsun. $h = \frac1N \log \frac ba \le 1$ olan bir $N$ alın ve $1 \le i \le N$ için $t_i = a e^{ih}$ olsun. $\mathbb{R}^n$'yi kenarı $\frac1N$ olan küplere ayırın ve $z_1, \dots, z_L$, bunlardan birim yuvarın içinde kalanların merkezleri olsun. O zaman $L N^{-n} \le \omega_n$'dir. @lem:hlp-vector lemmasını şu çekirdeklere uygularız:
$$ K_{i,l} = (h N^{-n})^{1/2} \, k^{z_l}_{t_i} \qquad (1 \le i \le N, \ 1 \le l \le L) . $$
$m(s) = 2\pi s e^{-2\pi s}$ olsun, dolayısıyla $|\hat{k^z_t}(\xi)| = m(t|\xi|)$'dir. $t_{i-1} \le t \le t_i$ için $t \le t_i \le et$'dir. Demek ki $m(t_i |\xi|) \le 2 \pi e \, t|\xi| \, e^{-2\pi t|\xi|}$ ve $t_i (t_i + |x|)^{-n-2} \le e \, t (t + |x|)^{-n-2}$'dir. $h = \int_{t_{i-1}}^{t_i} \frac{dt}{t}$ olduğundan $i$ üzerinden toplamlar integrallere dönüşür:
$$ \sum_{i,l} |\hat K_{i,l}(\xi)|^2 \le \omega_n \int_0^\infty 4\pi^2 e^2 \, t^2 |\xi|^2 e^{-4\pi t|\xi|} \, \frac{dt}{t} = \frac{e^2 \omega_n}{4} , $$ {#eq:hlp-g-symbols}
$$ \sum_{i,l} |\nabla K_{i,l}(x)|^2 \le \omega_n \int_0^\infty \frac{c^2 e^2 \, t^2}{(t + |x|)^{2n+4}} \, \frac{dt}{t} = C |x|^{-2n-2} . $$ {#eq:hlp-g-gradients}
Demek ki lemmanın varsayımları, yalnızca $n$'ye bağlı olan ve $a$, $b$ ve $N$'ye bağlı olmayan bir sabitle sağlanır.

$x$'i sabit tutun. Hölder eşitsizliği ve baskın yakınsaklık gereğince $f * k^z_t(x)$, $a \le t \le b$ ve $|z| \le 1$ için $(t, z)$'ye göre süreklidir. Demek ki $N \to \infty$ için $\sum_{i,l} |f * K_{i,l}(x)|^2$ toplamları, $Af(x)^2$ için olan integralin $a < t < b$ parçasına yakınsar. Fatou lemması bu parça için sınırı verir. $a \to 0$ ve $b \to \infty$ için parçalar $Af(x)^2$'ye büyür ve monoton yakınsaklık $\lVert Af \rVert_p \le C \lVert f \rVert_p$ verir. $g(f)$ için, $l$ üzerinden toplam olmadan, yalnızca $z = 0$ kullanırız.

*Alt sınır.* $f \in L^2 \cap L^p$ olsun, $h$, ölçüsü sonlu bir kümenin dışında $0$ olan bir basit fonksiyon ve $v$ onun Poisson genişlemesi olsun. @eq:hlp-g-l2 ve kutuplama gereğince
$$ \int f \, \overline h \, dx = 4 \int \! \int_0^\infty \partial_t u \, \overline{\partial_t v} \, t \, dt \, dx \le 4 \int g(f) \, g(h) \, dx \le 4 C \lVert g(f) \rVert_p \lVert h \rVert_{p'} , $$ {#eq:hlp-g-duality}
burada ilk $\le$ sol tarafın mutlak değeri içindir, sonuncusu da $p'$ için üst sınırdır. Demek ki @lem:hip-converse gereğince $\lVert f \rVert_p \le 4C \lVert g(f) \rVert_p$'dir. $g(f_1 + f_2) \le g(f_1) + g(f_2)$ olduğundan iddia bütün $f \in L^p$ için, @thm:hlp-sharp teoreminin ispatındaki gibi, yoğunluktan çıkar. $Af$ için ispat, $4$'ün yerine $\frac{4}{\omega_n}$ ile aynıdır.
:::

Her noktada, $\partial_t u$ harmonik fonksiyonunun ortalama değer özelliği gereğince $g(f)(x) \le C_n Af(x)$'tir. Birçok kitap $\partial_t u$'nun yerine $u$'nun tam gradyanını alır; [@stein1970, Bölüm IV]'e bakın.

::: check chk:hlp-g-function
1. $s > 0$ için $\int_0^\infty 4\pi^2 s^2 e^{-4\pi s t} \, t \, dt$'yi hesaplayın.
2. $f_\lambda(x) = f(\lambda x)$, $\lambda > 0$, için $g(f_\lambda)$'yı bulun.
3. $g(f)$ formülü sınırlı $f$ için de anlamlıdır. $n = 1$ ve bütün $x$ için $g(\operatorname{sgn})(x)$'i bulun.
:::
