---
title: "Alıştırmalar"
source: content/N15-several-complex-variables/12-ohsawa-takegoshi/exercises.md
source_hash: "8126f843"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:otex-disc-two {level=1}
$\Omega \subseteq \mathbb{C}^{n-1} \times D(0, 2)$ sözde dışbükey olsun. @thm:otex-extension hangi sabiti verir? Bir $\Omega$ ve bir $f$ ile, daha küçük hiçbir sayının yeterli olmadığını gösterin.
:::

::: exercise exr:otex-capacity-disc {level=1}
$D = D(b, R)$ ve $a \in D$ için $c_D(a) = \frac{R}{R^2 - \lvert a - b \rvert^2}$ olduğunu gösterin. $b = \frac12$ ve $R = 1$ için $\pi / c_D(0)^2$'yi hesaplayın ve $\lambda(D)$ ile karşılaştırın.
:::

::: exercise exr:otex-lelong-three {level=1}
$\mathbb{C}^2$ üzerinde $\log \lvert z^2 w \rvert$, $\log(\lvert z \rvert^2 + \lvert w \rvert^4)$ ve $\lvert z \rvert^2$'nin 0'daki Lelong sayılarını bulun. Birinci fonksiyon için @thm:otex-siu içindeki $E_1$, $E_2$ ve $E_3$ kümelerini bulun.
:::

::: exercise exr:otex-three-log {level=1}
Her $x \in \mathbb{C}$ için $\mathcal{I}(3 \log \lvert z \rvert)_x$'i bulun.
:::

::: exercise exr:otex-conformal {level=2}
$\Phi \colon D \to D'$, $\mathbb{C}$'deki sınırlı bölgeler arasında biholomorf bir dönüşüm olsun. $c_D(a) = \lvert \Phi'(a) \rvert \, c_{D'}(\Phi(a))$ olduğunu gösterin. $D$ basit bağlantılıysa köşegen üzerinde $c_D^2 = \pi K_D$ olduğu sonucuna varın.
:::

::: exercise exr:otex-ellipsoid {level=2}
$m \ge 1$ bir tam sayı ve $\Omega = \{ \lvert z \rvert^2 + \lvert w \rvert^{2m} < 1 \}$ olsun. $f = 1$'in $w = 0$ diliminden bir genişlemesinin normunun karesinin en küçük değerini bulun ve @thm:otex-extension teoreminin üst sınırıyla karşılaştırın. $m \to \infty$ için ne olur?
:::

::: exercise exr:otex-ball-center {level=2}
$\Omega = B_n$, $\varphi = 0$ ve $a = 0$ olsun. @cor:otex-point içindeki üst sınırın mümkün olan en küçük sayıya oranını bulun.
:::

::: exercise exr:otex-codimension {level=2}
$1 \le k \le n$ olsun, $D_1, \ldots, D_k \subset \mathbb{C}$, 0'ı içeren sınırlı bölgeler olsun ve $\Omega \subseteq \mathbb{C}^{n-k} \times D_1 \times \cdots \times D_k$ sözde dışbükey olsun. Son $k$ koordinatın 0 olduğu kümeden bir genişletme teoremi ifade edin ve ispatlayın. Bütün $D_j$'ler 0 çevresinde disklerse sabiti en iyisi midir?
:::

::: exercise exr:otex-monomial {level=2}
$a, b > 0$ ve $\mathbb{C}^2$ üzerinde $\varphi = \log(\lvert z \rvert^{2a} + \lvert w \rvert^{2b})$ olsun. $\mathcal{I}(\varphi)_0$'ı, $\frac{i+1}{a} + \frac{j+1}{b} > 1$ olan $z^i w^j$ tek terimlilerinin ürettiğini gösterin.
:::

::: exercise exr:otex-max-ideal {level=2}
$\varphi_1, \varphi_2 \in \operatorname{PSH}(\Omega)$ ile $\varphi = \max(\varphi_1, \varphi_2)$ olsun. $\mathcal{I}(\varphi_1) + \mathcal{I}(\varphi_2) \subseteq \mathcal{I}(\varphi)$ olduğunu gösterin. $\mathbb{C}^2$ üzerinde $2 \log \lvert z \rvert$ ve $2 \log \lvert w \rvert$ için bu bir eşitlik midir?
:::

::: exercise exr:otex-product-integral {level=2}
$z_1, \ldots, z_N \in \mathbb{C}$ ve $A = \sum a_j < 2$ olan $a_1, \ldots, a_N > 0$ olsun. Şunu gösterin:
$$ \int_\Delta \prod_{j=1}^N \lvert z - z_j \rvert^{-a_j} \, d\lambda \le \frac{2\pi}{2 - A} . $$
:::

::: exercise exr:otex-line-restriction {level=2}
$L$, $x$'ten geçen karmaşık bir doğru olsun; $\varphi$, $x$ yakınında çoklu alt harmonik olsun ve $x$ yakınında $L$ üzerinde özdeş olarak $-\infty$ olmasın. $\nu(\varphi|_L, x) \ge \nu(\varphi, x)$ olduğunu gösterin. $\log \lvert z^2 - w^3 \rvert$ için, 0'dan geçen hangi doğrularda bu eşitsizlik kesindir?
:::

::: exercise exr:otex-constants {level=2}
$s \in C^2(0, \infty)$, $s > 0$, $s' > 0$ ve $(s')^2 > s s''$ olsun. $h = -\log s$ ve $g = \log(s'/s)$ alın.

1. @eq:otex-ode eşitliğinin ancak ve ancak $s = e^{-t} + A t + B$ olacak biçimde $A$ ve $B$ sabitleri varsa geçerli olduğunu gösterin. Demek ki $s'' + s' = A$'dır.
2. @lem:otex-tail lemmasının ispatıyla, @eq:otex-tail içindeki integralin üst sınırının $T \to \infty$ için $A$ olduğunu gösterin.
3. $A \ge 1$ olduğunu ve $A = 1$'in yalnızca $B = -1$ için mümkün olduğunu gösterin.
:::

::: exercise exr:otex-annulus-numbers {level=2 compute=true}
$r = 0.2$ ve $\lvert a \rvert = \sqrt{r}$ olan dairesel halka için $c_A(a)^2$ ve $\pi K_A(a, a)$'yı hesaplayın. Sonra $\lvert a \rvert = \sqrt r$ ve $r \to 0$ için oranın 0'a yaklaştığını gösterin. Demek ki bütün $D$'ler için $\pi K_D \le C c_D^2$ olan bir $C$ sayısı yoktur.
:::

::: exercise exr:otex-lean {level=2 lean=true}
@eq:otex-hg içindeki $s$, $h$ ve $g$ fonksiyonlarını Lean'de $\mathbb{R}$'nin tamamı üzerinde tanımlayın. Türevler `deriv` değerleri olmak üzere, $t > 0$ için @eq:otex-ode eşitliğini ispatlayın.
:::

::: exercise exr:otex-prekopa {level=3}
$I \subseteq \mathbb{R}$ açık bir aralık, $\varphi \colon \mathbb{R}^n \times I \to \mathbb{R}$ dışbükey ve $J(t) = \int_{\mathbb{R}^n} e^{-\varphi(x, t)} \, dx$ olsun. Prékopa teoremini [@prekopa1973, Teorem 6] gösterin: ya $I$ üzerinde $J = \infty$'dur ya da $-\log J$, $I$ üzerinde dışbükey bir fonksiyondur. *İpucu:* $z_1 \cdots z_n \ne 0$ ve $\operatorname{Re} \tau \in I$ olan bütün $(z, \tau)$'ların kümesi üzerinde $\varphi(\log \lvert z_1 \rvert, \ldots, \log \lvert z_n \rvert, \operatorname{Re} \tau) + 2 \sum \log \lvert z_j \rvert$ ağırlığını kullanın. 1 fonksiyonunu bir dilimden genişletin ve dönmeler üzerinden ortalama alın.
:::

::: exercise exr:otex-openness {level=3}
$\varphi$, $0 \in \mathbb{C}$ yakınında alt harmonik olsun ve 0 yakınında özdeş olarak $-\infty$ olmasın. $\nu = \nu(\varphi, 0)$ olsun.

1. 0 yakınında, $\nu(\psi, 0) = 0$ olan ve $z \ne 0$ için $\varphi = \nu \log \lvert z \rvert + \psi$'yi sağlayan alt harmonik bir $\psi$ bulun.
2. $\mathcal{I}(\varphi)_0$'ı, $k = \lfloor \nu / 2 \rfloor$ olan $z^k$'nin ürettiğini gösterin.
3. En az bir $\varepsilon > 0$ için $\mathcal{I}(\varphi)_0 = \mathcal{I}((1 + \varepsilon) \varphi)_0$ olduğu sonucuna varın.
:::

::: exercise exr:otex-sublevel {level=4 source=berndtssonlempert2016}
$\Omega \subset \mathbb{C}^n$ sınırlı ve sözde dışbükey ve $a \in \Omega$ olsun. $G \in \operatorname{PSH}(\Omega)$ için $G < 0$ olsun ve $a$ yakınında $G(z) \le \log \lvert z - a \rvert + C$ olsun. $\sigma \ge 0$ için $\Omega_\sigma = \{ G < -\sigma \}$ ve $\kappa(\sigma) = \log K_{\Omega_\sigma}(a, a)$ olsun.

1. $\kappa$'nın $[0, \infty)$ üzerinde dışbükey olduğunu gösterin. *İpucu:* $G(z) + \operatorname{Re} \tau < 0$.
2. $\kappa(\sigma) - 2 n \sigma$'nın üstten sınırlı olduğunu ve artmadığını gösterin.
3. Bütün $\sigma \ge 0$ için $K_\Omega(a, a) \ge \frac{1}{e^{2 n \sigma} \lambda(\Omega_\sigma)}$ olduğu sonucuna varın.
4. $n = 1$ ve $G = G_\Omega(\cdot, a)$ olsun. $\sigma \to \infty$ için hangi eşitsizlik çıkar?
:::

## Konuşalım

- **Öğretin.** Bir arkadaşınıza bir disk, merkezi çıkarılmış bir disk ve bir dairesel halkayla $c_D(a)$ sayısının neyi ölçtüğünü anlatın.
- **Tartışın.** Teorem, ortak bir sabitle, her çoklu alt harmonik ağırlığa izin verir. Bu bölümün hangi sonuçları bu özgürlüğe ihtiyaç duyar?
- **Proje.** $c_D^2 / (\pi K_D)$ oranını bir dairesel halkanın bir yarıçapı boyunca hesaplayın ve nerede en küçük olduğunu bulun.
