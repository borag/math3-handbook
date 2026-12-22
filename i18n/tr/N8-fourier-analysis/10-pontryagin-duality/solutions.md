---
title: "Çözümler"
source: content/N8-fourier-analysis/10-pontryagin-duality/solutions.md
source_hash: "a1c2b146"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pont-examples
1. Denklem $\chi(0) = 1$ ve her $n \in \mathbb{Z}$ için $\chi(n) = \chi(1)^n$ verir.
2. Değerler $3$ ve $\frac13$'tür.
3. Hayır. $x = \frac{1}{4\xi}$'de $0$'dır, bir çözümün modülü ise $1$'dir.
:::

::: answer chk:pont-lca
1. $\mathbb{T}^2$ kompakttır, $\mathbb{Z}$ ayrıktır, $\mathbb{R} \times \mathbb{Z}/2\mathbb{Z}$ ise ne kompakt ne ayrıktır.
2. $0$'da $N$, başka yerlerde $0$'dır.
3. $(f * f)(x)$, $[0, 1] \cap [x - 1, x]$'in uzunluğudur. $[0, 1]$'de $x$, $[1, 2]$'de $2 - x$, başka yerlerde $0$'dır.
:::

::: answer chk:pont-dual
1. $\xi \in \mathbb{Z}$ için, çünkü $\chi_\xi(1) = e^{2\pi i \xi}$'dir.
2. $K = \{1\}$ alın. $|e^{i\theta} - 1| = 2 \big| \sin \frac{\theta}{2} \big|$ olduğundan sayı $\varepsilon = 2 \sin \frac{\pi}{12}$'dir.
3. $\chi = 1$ için $\varphi_\chi$'dir, dolayısıyla @eq:pont-multiplicative uygulanır.
:::

::: answer chk:pont-fourier
1. $\hat f(1) = \int_G f(x) \, dx$.
2. Evet, @thm:pont-compact-discrete teoreminin 2. maddesi gereğince.
3. Köşegen üzerinde $e^{i(n_1 \theta_1 + n_2 \theta_2)}$, $e^{i(n_1 + n_2)\theta}$'dır. $n_2 = -n_1$ olduğunda sabittir.
:::

::: answer chk:pont-positive-definite
1. @eq:pont-positive-bound gereğince $|\varphi(x)| \le \varphi(0) = 0$ olur.
2. Hayır. $0$'daki değeri $0$'dır, ama sıfır fonksiyonu değildir.
3. $\xi = 0$'daki $\delta_0$ birim kütlesi.
:::

::: answer chk:pont-plancherel
1. $\mathbb{T}$ üzerindeki çarpan $2\pi$'dir, dolayısıyla $\mathbb{Z}$'nin her noktasının kütlesi $\frac{1}{2\pi}$'dir.
2. Eşitlik $\sum_n 4^{-|n|} = \frac{1}{2\pi} \int_{-\pi}^{\pi} \frac{9}{(5 - 4\cos\theta)^2} \, d\theta$'dır. Sol taraf $1 + 2 \cdot \frac13 = \frac53$'tür.
3. $\frac{1}{100 h} = h$ olmalıdır, dolayısıyla $h = \frac{1}{10}$'dur.
:::

::: answer chk:pont-duality
1. $\mathbb{Z}$ üzerinde $e_\theta(n) = e^{in\theta}$ ve $e_\theta e_\eta = e_{\theta + \eta}$'dır.
2. $H^\perp$, $0 \le k < 5$ olmak üzere $\frac{2\pi k}{5}$ açılarının kümesidir. $\theta \mapsto 5\theta$ dönüşümü $\mathbb{T}/H^\perp \cong \mathbb{T}$ verir; bu, $5\mathbb{Z} \cong \mathbb{Z}$'nin dualidir.
3. Evet. @thm:pont-duality gereğince bu grup $G = \hat{\mathbb{Q}}$'dur ve @thm:pont-compact-discrete gereğince kompakttır.
:::

::: answer chk:pont-link-p3
1. $\frac12(\delta_1 + \delta_{-1})$. Değişken, her biri $\frac12$ olasılıkla, $1$ ya da $-1$'dir.
2. Bu noktaların matrisinin satırları $(1, \frac34, 0)$, $(\frac34, 1, \frac34)$, $(0, \frac34, 1)$'dir. Determinantı $\frac{7}{16} - \frac{9}{16} = -\frac18 < 0$'dır.
3. İntegrali alınan fonksiyon $s < |t|$ için $0$'dır. Demek ki integral $\int_{|t|}^\infty (s - |t|) e^{-s} \, ds = e^{-|t|} \int_0^\infty u e^{-u} \, du = e^{-|t|}$'dir.
:::

## Çözümler

::: solution exr:pont-z6
Karakterler $\chi_k(j) = e^{2\pi i jk/6}$'dır ve $k = 0, \dots, 5$ için değerleri $\chi_k(1) = e^{\pi i k/3}$'tür. Dual grubu $\chi_1$ üretir, $\chi_5$ de üretir. $\chi_k(3) = (-1)^k$ olduğundan $\{0, 3\}$ üzerinde $1$ olan karakterler $\chi_0, \chi_2, \chi_4$'tür.
:::

::: solution exr:pont-torus
$A$'nın elemanları tam sayı olduğundan $\theta \mapsto A\theta$, $\mathbb{R}^m / 2\pi\mathbb{Z}^m$ üzerinde iyi tanımlıdır. $n \cdot A\theta = (A^{\mathsf T} n) \cdot \theta$'dır, dolayısıyla $\chi_n(A\theta) = e^{i (A^{\mathsf T} n) \cdot \theta} = \chi_{A^{\mathsf T} n}(\theta)$ olur.
:::

::: solution exr:pont-circle-haar
İntegral $n = 0$ için $1$'dir. $n \ne 0$ için @eq:pont-orthogonal gereğince $0$'dır. $\mu$'nün $z \mapsto z^2$ altındaki $\mu'$ görüntüsünün kütlesi $1$'dir. $\mu$, $w$ ile çarpma altında değişmez olduğundan $\mu'$, $w^2$ ile çarpma altında değişmezdir. Çemberin her noktası bir karedir, dolayısıyla $\mu'$, kütlesi $1$ olan bir Haar ölçüsüdür ve $\mu' = \mu$ olur.
:::

::: solution exr:pont-dual-z
$H$, $\mathbb{T}$'nin kapalı bir alt grubu olsun. $H^\perp$ sıfırlayanı $\mathbb{Z}$'nin bir alt grubudur, dolayısıyla $m \ge 0$ olmak üzere $m\mathbb{Z}$'dir. @prop:pont-subgroups önermesinin 2. maddesi gereğince $H = (H^\perp)^\perp$, $m\theta \in 2\pi\mathbb{Z}$ olan $\theta$'ların kümesidir. $m = 0$ için bu $\mathbb{T}$'dir. $m \ge 1$ için $m$ tane $\frac{2\pi k}{m}$ açısının grubudur.

Madde 2, $\mathbb{T}/H$ için dualiteyi kullanır. Sonuç onsuz da açıktır. $H$'nin istediğimiz kadar küçük pozitif açıları varsa $H$ yoğundur ve $\mathbb{T}$'ye eşittir. Yoksa $H$, en küçük pozitif $a \le 2\pi$ açısıyla üretilir ve $2\pi$, $a$'nın bir katıdır.
:::

::: solution exr:pont-dual-r
Logaritma, $G$'den $\mathbb{R}$ üzerine bir topolojik grup izomorfizmasıdır. $t = \log x$ ile $\frac{dx}{x}$'i $dt$'ye götürür. Demek ki karakterler, $\lambda \in \mathbb{R}$ olmak üzere $x \mapsto x^{i\lambda} = e^{i\lambda t}$'dir. $\lambda = 2\pi \xi$ olduğundan dual ölçü $\frac{d\lambda}{2\pi}$'dir. Dönüşüm şudur:
$$ \hat f(\lambda) = \int_0^\infty x e^{-x} x^{-i\lambda} \, \frac{dx}{x} = \int_0^\infty x^{-i\lambda} e^{-x} \, dx = \Gamma(1 - i\lambda) . $$
:::

::: solution exr:pont-total-mass
1. $\hat 1(\chi) = \int_G \overline{\chi} \, d\mu$'dür. Bu, @eq:pont-orthogonal gereğince $\chi = 1$ için $M$, öbür her $\chi$ için $0$'dır. $\hat G$ grubu ayrıktır ve her noktanın dual kütlesi aynı $c$ sayısıdır. $1$ fonksiyonu için ters çevirme $1 = cM$ verir.
2. $f(0) = 1$ ve $x \ne 0$ için $f(x) = 0$ olsun. O zaman her $\chi$ için $\hat f(\chi) = m$'dir ve bu, kompakt $\hat G$ grubu üzerinde integrallenebilirdir. $\nu$ dual ölçü olmak üzere, $0$'da ters çevirme $1 = m \, \nu(\hat G)$ verir.
:::

::: solution exr:pont-exp-positive
$x \ge 0$ için $(f * f^*)(x) = \int f(x + y) f(y) \, dy = \int_0^\infty e^{-x - 2y} \, dy = \frac12 e^{-x}$ elde ederiz. $x < 0$ için integral $y > -x$ üzerindendir ve $\frac12 e^{x}$'tir. Demek ki $e^{-|x|} = 2 (f * f^*)(x)$ olur. Bütün integraller mutlak yakınsadığından @eq:pont-square içindeki hesap bu $f$ için geçerlidir.
:::

::: solution exr:pont-schur
$x_j$ noktalarını sabitleyin ve $a_{jk} = \varphi(x_j - x_k)$ ve $b_{jk} = \psi(x_j - x_k)$ olsun. $(b_{jk})$ matrisi Hermitsel ve pozitif yarı tanımlıdır. Spektral teorem gereğince bazı $v_{lj}$ karmaşık sayıları için $b_{jk} = \sum_l v_{lj} \overline{v_{lk}}$'dir. Demek ki
$$ \sum_{j, k} a_{jk} b_{jk} \, z_j \overline{z_k} = \sum_l \sum_{j, k} a_{jk} \, (z_j v_{lj}) \, \overline{(z_k v_{lk})} \ge 0 . $$
Böylece $\varphi\psi$ pozitif tanımlıdır, her $\varphi^n$ kuvveti de öyledir. $e^\varphi = \sum_n \frac{\varphi^n}{n!}$'in kısmi toplamları pozitif tanımlıdır, limitleri de öyledir.
:::

::: solution exr:pont-which
- $\cos^2 2\pi x = \frac12 + \frac12 \cos 4\pi x$, $\frac12 \delta_0 + \frac14 (\delta_2 + \delta_{-2})$ ölçüsüyle pozitif tanımlıdır.
- $\frac{1}{1 + x^2}$, $\pi e^{-2\pi|\xi|}$ yoğunluğuyla pozitif tanımlıdır. Gerçekten $2\pi \int_0^\infty e^{-2\pi\xi} \cos 2\pi x\xi \, d\xi = \frac{1}{1 + x^2}$'dir.
- $e^{-x^4}$ pozitif tanımlı değildir. $\nu$'nün onu temsil ettiğini varsayalım. O zaman $\int \frac{4 \sin^2 \pi x\xi}{x^2} \, d\nu(\xi) = \frac{2 - 2e^{-x^4}}{x^2}$ olur ve bu, $x \to 0$ iken $0$'a yakınsar. Fatou lemması gereğince $\int 4\pi^2 \xi^2 \, d\nu(\xi) = 0$'dır, dolayısıyla $\nu$, $\delta_0$'ın bir katıdır ve fonksiyon sabit olurdu.
- $\varphi(x) = \cos 2\pi x - \frac12$ pozitif tanımlı değildir. $\varphi(0) = \frac12$ ve $\varphi(\frac12) = -\frac32$'dir; bu, @eq:pont-positive-bound ile çelişir.
:::

::: hint exr:pont-dual-examples
1\. maddede bir $a > 0$ için $\int_0^a \chi \ne 0$'dır, yoksa hemen her yerde $\chi = 0$ olurdu. Sonra @thm:pont-dual-examples teoreminin ispatındaki ilk formülü kullanın. 2\. maddede $\mathbb{R}$'nin $\mathbb{Q}$ üzerinde $1$'i içeren bir tabanını alın. Bu, $g(1) = 0$ ve $g \ne 0$ olan $\mathbb{Q}$-doğrusal bir $g \colon \mathbb{R} \to \mathbb{Q}$ verir, dolayısıyla $g$ örtendir. O zaman $\chi = e^{2\pi i g}$, $\mathbb{Q}$ üzerinde $1$'dir. Sürekli olsaydı her yerde $1$ olurdu, ama bir $x$ için $g(x) = \frac12$'dir.
:::

::: hint exr:pont-compact-discrete
1\. maddede $L^2(G)$ uzayı ayrılabilirdir ve @eq:pont-orthogonal gereğince karakterler bu uzayda ortonormal bir sistemdir. 2\. maddede $x_1, x_2, \dots$, $G$'nin noktaları olsun. $d(\chi, \psi) = \sum_k 2^{-k} |\chi(x_k) - \psi(x_k)|$'nin, her noktadaki yakınsaklığın topolojisi için bir metrik olduğunu gösterin.
:::

::: hint exr:pont-plancherel
Karakterlerin sonlu doğrusal bileşimleri, sabitleri içeren ve eşlenik alma altında kapalı olan bir cebir oluşturur. Stone-Weierstrass teoremi gereğince bu cebir $C(G)$'de yoğundur, dolayısıyla karakterler $L^2(G)$'nin ortonormal bir tabanıdır. Bu, @eq:pont-plancherel eşitliğini verir ve karesi toplanabilir her katsayı ailesi ortaya çıktığından dönüşüm örtendir. $\sum |\hat f(\chi)| < \infty$ ise $\sum \hat f(\chi) \chi$ serisi, dönüşümü $\hat f$ olan bir fonksiyona düzgün yakınsar. $L^1(G)$'de dönüşümü $0$ olan bir fonksiyon $0$'dır, çünkü sürekli her fonksiyonla çarpımının integrali sıfırdır.
:::

::: hint exr:pont-duality
$K = \hat{\hat G}$ olsun. Bu grup kompakttır ve $x \mapsto e_x$, $G$'den $K$'nin kapalı bir $A$ alt grubu üzerine bir homeomorfizmadır. $\gamma \in \hat G$ için $K$ üzerinde $E_\gamma(\omega) = \omega(\gamma)$ olsun. $E_\gamma$ fonksiyonları $K$'nin noktalarını ayırır, dolayısıyla doğrusal bileşimleri $C(K)$'de yoğundur. $\gamma \ne 1$ için $E_\gamma$'nın integrali $K$'nin Haar ölçüsü için $0$'dır, $A$'nınki için de öyledir. Demek ki kütlesi $1$ olan bu iki ölçü çakışır. $A \ne K$ ise $A$ üzerinde $g = 0$ olan ve $g \ne 0$ olan sürekli bir $g \ge 0$ fonksiyonu bir çelişki verir.
:::

::: hint exr:pont-krein
$x, y, 0$ noktaları için $\mathbb{C}^3$ üzerindeki $\langle z, w \rangle = \sum_{j,k} \varphi(x_j - x_k) z_j \overline{w_k}$ formu pozitif yarı tanımlıdır. Cauchy-Schwarz eşitsizliğini $z = (1, -1, 0)$ ve $w = (0, 0, 1)$'e uygulayın. İddianın sağ tarafı yalnızca $x - y$'ye bağlıdır.
:::

::: hint exr:pont-pontryagin
1. Bir karakteri $H$'den $H + \mathbb{Z}x$'e genişletin. $n \ge 1$, $nx \in H$ olan en küçük sayı ise $x$'teki değer $\chi(nx)$'in $n$. dereceden bir köküdür; böyle bir sayı yoksa her değer işe yarar. Sonra Zorn lemmasını kullanın. $e_x$ fonksiyonları kompakt $\hat G$ grubunun noktalarını ayırır, dolayısıyla doğrusal bileşimleri $C(\hat G)$'de yoğundur. @eq:pont-orthogonal gereğince $\hat G$'nin başka bir karakteri bunların hepsine dik olurdu.
2. $f(x - y)$ çekirdeği $G \times G$ üzerinde süreklidir. $\ne 0$ olan özdeğerlerin özuzayları sonlu boyutludur. Ötelemeler bu uzaylar üzerinde, birbiriyle değişmeli üniter operatörlerle etki eder ve ortak bir özvektör bir karakterin bir katıdır. Bütün karakterler $x$'te $1$ ise böyle bütün $f$'ler ve bütün $g$'ler için $\tau_x(f * g) = f * g$ olur. $g$'yi bir birim kütleye yaklaştırın ve $f$'yi $0$ çevresinde küçük destekli seçin.
:::

::: hint exr:pont-weil
1. $F \in C_c(G/H)$ için $C_c(G)$'de, $F$'nin desteği üzerinde $g^\flat > 0$ olan bir $g \ge 0$ alın ve $g \cdot (F \circ \pi)$'yi $g^\flat \circ \pi$'ye bölün. $f^\flat \mapsto \int_G f$ fonksiyoneli iyi tanımlıdır, çünkü $\int_G u \cdot (f^\flat \circ \pi) = \int_G f \cdot (u^\flat \circ \pi)$'dir. $u$'yu, $f$'nin desteğinin görüntüsü üzerinde $u^\flat = 1$ olacak biçimde seçin.
2. $f^\flat$'nin $\widehat{G/H} \cong H^\perp$ üzerindeki dönüşümü $\hat f$'nin kısıtlanmasıdır. $f^\flat$ için $0$'da ters çevirme, $\int_H f = \int_{H^\perp} \hat f$ formülüdür. $\hat f$, $H^\perp$ üzerinde integrallenebilir olmak üzere $f \in C_c(G)$ alın.
:::

::: solution exr:pont-scaling-compute
Paketin testiyle hesaplanan en büyük hatalar şunlardır:

| $N$ | $16$ | $64$ | $256$ | $1024$ |
| --- | --- | --- | --- | --- |
| Gauss fonksiyonu | $2.7 \cdot 10^{-6}$ | $10^{-14}$'ün altında | $10^{-14}$'ün altında | $10^{-14}$'ün altında |
| $e^{-\lvert x \rvert}$ | $0.26167$ | $0.03408$ | $0.00123$ | $0.00029$ |

İki hata vardır. Toplam, $|x| \ge \frac{\sqrt N}{2}$ olan noktaları dışarıda bırakır. Bütün $jh$ noktaları üzerinden toplam, Poisson toplama formülü gereğince $\sum_m \hat f(\xi + m\sqrt N)$'dir ve yalnızca $m = 0$ istenir. Gauss fonksiyonu için iki hata da $e^{-\pi N/4}$ büyüklüğündedir. Bu, $N = 16$ için $3.5 \cdot 10^{-6}$'dır, $N = 64$ için ise $10^{-21}$'den küçüktür.

$e^{-|x|}$ için dışarıda bırakılan noktaların katkısı en çok yaklaşık $2 e^{-\sqrt N / 2}$'dir ve $N = 1024$ için küçüktür. Öbür hata en büyük değerini $\xi = -\frac{\sqrt N}{2}$'de alır. $\hat f(\xi) \approx \frac{1}{2\pi^2 \xi^2}$ ile bu hata yaklaşık olarak
$$ \frac{1}{2\pi^2 N} \sum_{m \ne 0} \frac{1}{(m - \frac12)^2} = \frac{\pi^2 - 4}{2\pi^2 N} \approx \frac{0.297}{N} , $$
kadardır, çünkü $\sum_{m \in \mathbb{Z}} (m - \frac12)^{-2} = \pi^2$'dir.
:::

::: solution exr:pont-lean
Mathlib'de `AddChar G ℂ`, sonlu değişmeli bir $G$ grubunun karakterlerinin grubudur ve `AddChar.doubleDualEmb`, $x \mapsto e_x$ dönüşümüdür.

```lean
import Mathlib.Analysis.Fourier.FiniteAbelian.PontryaginDuality

example (G : Type*) [AddCommGroup G] [Finite G] :
    Function.Bijective
      fun x : G => (AddChar.doubleDualEmb x : AddChar (AddChar G ℂ) ℂ) :=
  AddChar.doubleDualEmb_bijective

example (G : Type*) [AddCommGroup G] (x : G) (χ : AddChar G ℂ) :
    (AddChar.doubleDualEmb x : AddChar (AddChar G ℂ) ℂ) χ = χ x :=
  AddChar.doubleDualEmb_apply x χ
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
