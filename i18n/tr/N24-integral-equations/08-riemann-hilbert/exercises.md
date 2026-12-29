---
title: Alıştırmalar
source: content/N24-integral-equations/08-riemann-hilbert/exercises.md
source_hash: "63d979c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rhpr-index-rational {level=1}
$G(t) = \frac{(t - 2)(2t - 1)}{t^3}$ olsun.

1. $G$'nin birim çember üzerindeki indeksini bulun.
2. $G$'nin $|t| = 3$ çemberi üzerindeki indeksini bulun.
3. $|t| = r$ çemberi üzerindeki indeks, $G$'nin çember üzerinde sıfırı olmayan bir $r$ değerinde sıçrayabilir mi?
:::

::: exercise exr:rhpr-t-squared {level=1}
$\Gamma$ birim çember olsun.

1. $\Phi^+ = t^2 \, \Phi^-$'nin $\infty$'da sınırlı olan bütün çözümlerini Fourier katsayılarını karşılaştırarak bulun.
2. Bunların hangileri $\Phi(\infty) = 0$'ı ve $\Phi(0) = 1$'i sağlar?
:::

::: exercise exr:rhpr-additive {level=1}
$\Phi^+(t) - \Phi^-(t) = \frac{1}{t - 3}$'ün $\Phi(\infty) = 0$ olan çözümünü

1. birim çember üzerinde bulun;
2. $|t| = 4$ çemberi üzerinde bulun.
:::

::: exercise exr:rhpr-zero {level=2}
$\Gamma$ birim çember ve $G(t) = t - 1$ olsun. Bu katsayının $\Gamma$ üzerinde bir sıfırı vardır.

1. $\Phi^+ = G\Phi^-$'nin $\infty$'da sınırlı olan bütün çözümlerini bulun. *İpucu: İçeride $\Phi$, dışarıda $(z - 1)\Phi$ olan fonksiyonu ele alın.*
2. Boyutu, küçük bir $\varepsilon > 0$ ile $t - (1 - \varepsilon)$ ve $t - (1 + \varepsilon)$ katsayıları için olanla karşılaştırın.
3. $t \ne 1$ için esas kökle $g(t) = \big( 1 - \frac1t \big)^{1/2}$ ve $g(1) = 0$ olsun. Bu fonksiyon $C^{1/2}(\Gamma)$'dadır. $\Phi^+ = G\Phi^- + g$'nin $\infty$'da sonlu dereceli bir çözümü olmadığını gösterin.
:::

::: exercise exr:rhpr-rational-factor {level=2}
$0 \in D$ olsun ve $G$, $\Gamma$ üzerinde sıfırı ve kutbu olmayan rasyonel bir fonksiyon olsun. Şöyle yazarız:
$$ G(t) = c \, \frac{\prod_{j=1}^m (t - a_j)}{\prod_{j=1}^n (t - b_j)} \cdot \frac{\prod_{j=1}^p (t - c_j)}{\prod_{j=1}^q (t - d_j)} $$
burada $a_j, b_j \in D$'dir, $c_j, d_j$, $\Gamma$'nın dışındadır ve $c \ne 0$'dır.

1. $\kappa$'yı ve $X$ kanonik çözümünü bulun.
2. $\Gamma$ birim çember ve $G(t) = \frac{(3t - 1)(t - 2)}{t (2t + 1)}$ olsun. $X$'i yazın.
3. Bu $G$ için $\Phi^+ = G\Phi^- + \frac1t$'yi, $\Phi$ $\infty$'da sınırlı olacak biçimde çözün. Kaç çözüm vardır?
:::

::: exercise exr:rhpr-conditions {level=2}
0 ve $\frac12$, $\Gamma$'nın $D$ iç bölgesinde olsun ve $G(t) = t^{-3}$ olsun.

1. $\Phi^+ = G\Phi^- + g$'nin $\infty$'da sınırlı olan bir çözümü için $g$ üzerindeki hangi koşullar gerekli ve yeterlidir?
2. $g(t) = \frac{1}{t - 1/2} + \frac pt + \frac{q}{t^2}$ olsun. Hangi $p$ ve $q$ sayıları için bunlar sağlanır? Çözümü bulun.
3. $\Phi(\infty) = 0$ olan bir çözüm için hangi koşul eklenmelidir? 2. maddede bu sağlanır mı?
:::

::: exercise exr:rhpr-exponential {level=2}
$\Gamma$ birim çember ve $G(t) = e^{t + 1/t}$ olsun.

1. $\kappa$ ve $X$'i bulun.
2. $\Phi^+ = G\Phi^- + e^t$'yi, $\Phi$ $\infty$'da sınırlı olacak biçimde çözün.
3. $\Phi^+ = G\Phi^- + \frac1t$'yi, $\Phi(\infty) = 0$ ile çözün.
:::

::: exercise exr:rhpr-real {level=2}
$G$, $C^\alpha(\Gamma)$'da, sıfırı olmayan gerçek bir fonksiyon olsun.

1. $\kappa = 0$ olduğunu gösterin.
2. $\Gamma$ birim çember ve $G > 0$ olsun ve $c_0$, $\log G$'nin ortalama değeri olsun. $|z| < 1$ için $X(z) \, \overline{X(1/\bar z)} = e^{c_0}$ olduğunu gösterin.
3. Buradan, çember üzerinde $G = |f|^2$ olduğu sonucunu çıkarın; burada $f$, diskte sıfırı olmayan bir holomorf fonksiyonun sınır değeridir.
:::

::: exercise exr:rhpr-segment {level=2}
$\Gamma = [-1, 1]$ olsun. $(-1, 1)$ üzerinde $\Phi^+ = -\Phi^-$ ve $z \to \infty$ için $z \Phi(z) \to 1$ olan fonksiyonlar arıyoruz.

1. @def:rhpr-class tanımının dört sınıfında böyle bütün fonksiyonları bulun.
2. $\varphi = \Phi^+ - \Phi^-$'yi ve $\int_{-1}^1 \varphi \, dx$'i hesaplayın.
3. Uçlarda hiçbir şey varsaymazsak daha çok çözüm olduğunu bir örnekle gösterin.
:::

::: exercise exr:rhpr-hilbert-negative {level=2}
$\lambda(e^{i\theta}) = e^{-i\theta}$ ve gerçek bir $c \in C^\alpha(\Gamma)$ fonksiyonu için Hilbert problemini ele alın.

1. Ne zaman bir çözüm vardır? Onu $c$'nin Fourier katsayılarıyla yazın.
2. $c(e^{i\theta}) = \cos\theta + 2\sin 3\theta$ için $F$'yi bulun.
3. Diskte, çember üzerindeki normal türevi 2. maddenin $c$ fonksiyonu olan $u$ harmonik fonksiyonlarını bulun.
:::

::: exercise exr:rhpr-minus-one {level=2}
$\kappa = \operatorname{wind} G = -1$ olsun.

1. Her $g \in C^\alpha(\Gamma)$ için $\Phi^+ = G\Phi^- + g$ probleminin $\infty$'da sınırlı olan tam olarak bir çözümü olduğunu ve @eq:rhpr-moments içindeki $\mu_0$ momentiyle $\Phi(\infty) = -\frac{\mu_0}{2\pi i}$ olduğunu gösterin.
2. $\Gamma$ birim çember, $G(t) = \frac1t$ ve $g(t) = \frac{1}{t - 3} + \frac{1}{3t - 1}$ olsun. Çözümü bulun ve $\Phi(\infty)$'u kontrol edin.
3. Bir program, $\Phi(\infty) = 0$ ve $\kappa = -1$ ile $\Phi^+ = G\Phi^- + g$ problemini çözmek zorundadır. $g$ verisinde küçük hatalar vardır. Ne beklersiniz?
:::

::: exercise exr:rhpr-null-space {level=2}
$0 \in D$ olsun, $\Gamma$ üzerinde $a + b = 1$ olsun ve $p = a - b$, $\Gamma$ üzerinde sıfırı olmayan bir polinom olsun. $a_1, \ldots, a_m$, onun $D$'deki, mertebeleri kadar yinelenmiş sıfırları ve $p_i(t) = \prod_{j=1}^m (t - a_j)$ olsun.

1. $aI + bS$'nin $C^\alpha(\Gamma)$'daki çekirdeğinin (sıfır uzayının), derecesi en çok $m - 1$ olan $Q$ polinomlarıyla $\frac{b \, Q}{p_i}$ fonksiyonlarından oluştuğunu gösterin.
2. Birim çember üzerinde $p(t) = 4t^2 - 1$ için $a$'yı, $b$'yi ve çekirdeği yazın. Çekirdeğin bir fonksiyonunu denklemde kontrol edin.
:::

::: exercise exr:rhpr-point {level=3}
@eq:rhpr-canonical içinde 0 noktasının özel bir rolü vardır.

1. $z_0 \in D$ olsun. $\log \big( \tau^{-\kappa} G(\tau) \big)$ yerine $\log \big( (\tau - z_0)^{-\kappa} G(\tau) \big)$'nun ve $z^{-\kappa}$ yerine $(z - z_0)^{-\kappa}$'nın aynı $X$ fonksiyonunu verdiğini gösterin.
2. $z_0$ neden $D$'de olmalıdır?
3. Şimdi $\Phi$'nin $\Gamma$ üzerinde olmayan sonlu sayıda kutbu olmasına izin verelim. $\Phi^+ = G\Phi^-$'nin bu çözümlerinin, $\Gamma$ üzerinde kutbu olmayan rasyonel bir $R$ fonksiyonuyla $XR$ fonksiyonları olduğunu gösterin.
4. $z_1 \in D$ ve $\kappa \ge -1$ olsun. $\infty$'da sınırlı olan, $z_1$'de en çok basit bir kutbu olan ve başka kutbu olmayan kaç bağımsız çözüm vardır?
:::

::: exercise exr:rhpr-transposed {level=3}
$a$, $b$, $\kappa$, $Z$ ve $A = aI + bS$, @thm:rhpr-dominant içindeki gibi olsun ve $\psi \in C^\alpha(\Gamma)$ için $A'\psi = a\psi - S(b\psi)$ olsun.

1. $\int_\Gamma (A\varphi) \, \psi \, d\tau = \int_\Gamma \varphi \, (A'\psi) \, d\tau$ olduğunu gösterin.
2. $A'\psi = 0$ olsun. $\Theta = C(b\psi)$'nin $\Theta^+ = \frac12(a + b)\psi$ ve $\Theta^- = \frac12 (a - b) \psi$'yi sağladığını gösterin. $\Theta$ hangi Riemann-Hilbert problemini çözer?
3. $A'$ operatörünün çekirdeğinin, derecesi en çok $-\kappa - 1$ olan $Q$ polinomlarıyla $\frac QZ$ fonksiyonlarından, $\kappa \ge 0$ ise yalnızca 0'dan oluştuğunu gösterin.
4. Buradan, ancak ve ancak $A'\psi = 0$ olan her $\psi$ için $\int_\Gamma f \psi \, d\tau = 0$ ise $A\varphi = f$'nin bir çözümü olduğu sonucunu çıkarın.
5. Aynı yolla şunu gösterin: $\Phi^+ = G\Phi^- + g$'nin $\Phi(\infty) = 0$ olan bir çözümü, ancak ve ancak $\Theta^+ = G^{-1} \Theta^-$'nin $\Theta(\infty) = 0$ olan her $\Theta$ çözümü için $\int_\Gamma g \, \Theta^+ \, d\tau = 0$ ise vardır.
:::

::: exercise exr:rhpr-jump {level=3}
$\Gamma$ birim çember, $0 < \beta < 1$ ve $0 < \theta < 2\pi$ için $G(e^{i\theta}) = e^{i\beta\theta}$ olsun. $t = 1$'de katsayı $e^{2\pi i\beta}$'dan 1'e sıçrar.

1. Esas kuvvetlerle, içeride $X_0(z) = e^{i\pi\beta} (1 - z)^\beta$ ve dışarıda $X_0(z) = \big( 1 - \frac1z \big)^\beta$ olan fonksiyonun $t \ne 1$ için $X_0^+ = GX_0^-$'yi sağladığını gösterin. *İpucu: $1 - e^{i\theta}$'yı $\sin \frac\theta2$ ile yazın.*
2. $\Phi^+ = G\Phi^-$'nin $t \ne 1$ için, $\infty$'da sınırlı ve 1'de hemen hemen sınırlı olan bütün çözümlerini bulun. Bu sınıfın indeksi nedir?
3. Aynısını, 1'in yakınında, bir $\delta < 1$ ile $|\Phi(z)| \le M|z - 1|^{-\delta}$ olan çözümler için yapın.
4. $\beta \to 1$ için ve $\beta \to 0$ için ne olur? $G = t$ ve $G = 1$ ile karşılaştırın.
:::

::: exercise exr:rhpr-determinant {level=3}
$\Gamma$ birim çember olsun.

1. $G$, @eq:rhpr-birkhoff biçiminde olsun. $\kappa_1 + \dots + \kappa_N = \operatorname{wind} \det G$ olduğunu gösterin. *İpucu: $0 \le r \le 1$ için $\det X^+(rt)$'yi ele alın.*
2. $p \in C^\alpha(\Gamma)$ ve $G(t) = \begin{pmatrix} t & 0 \\ p(t) & \frac1t \end{pmatrix}$ olsun. Kısmi indeksleri bulun. Bunlar $p$'nin yalnızca bir Fourier katsayısına bağlıdır.
:::

::: exercise exr:rhpr-near-identity {level=4}
$\Gamma$ birim çember olsun ve $G$, elemanları, $0 < \alpha < 1$ ile $C^\alpha(\Gamma)$'da olan bir $N \times N$ matrisi olsun.

1. Operatör normuyla, her $t$ için $|\Delta(t)| \le \delta < 1$ olmak üzere $G = I + \Delta$ olsun. $G$'nin tersinir olduğunu ve $G$'nin bütün kısmi indekslerinin 0 olduğunu gösterin. *İpucu: Kısmi indekslerden biri pozitifse @prop:rhpr-partial-indices, $m = -1$ için ne söyler? Sonra $\Phi^+$ ve $\Phi^-$'nin $L^2$'de ortogonal olduğunu kullanın.*
2. Bu $G$ için @thm:rhpr-small-norm teoreminin verdiği çözümün, iki taraftan çembere kadar Hölder sürekli olduğunu gösterin.
3. Her $v \in \mathbb{C}^N$ ve her $t$ için $\operatorname{Re} \langle G(t)v, v \rangle \ge c|v|^2$ olacak biçimde $c > 0$ olsun. $G$, $I$'ya yakın olmasa da $G$'nin bütün kısmi indekslerinin 0 olduğunu gösterin.
:::

::: exercise exr:rhpr-fft {level=2 compute=true}
@alg:rhpr-canonical için bir program yazın ya da `examples/N24/rhp` paketini kullanın.

1. $t = e^{i\theta}$ için $G(t) = \frac{t}{5/4 - \cos\theta}$ olsun. $X$'i kapalı biçimde bulun. *İpucu: $\frac54 - \cos\theta$'yı $\big( 1 - \frac t2 \big) \big( 1 - \frac{1}{2t} \big)$ olarak çarpanlara ayırın.*
2. $n = 8, 16, 32, 64$ noktayla $X^+$ ve $X^-$'yi hesaplayın ve çember üzerindeki en büyük hataları verin.
3. Aynısını $\frac54$ yerine 1.01 ile yapın ve $n = 16, \ldots, 256$ için $X^+$'nın bağıl hatalarını verin. Farkı $\log(t^{-1}G)$'nin Fourier katsayılarıyla açıklayın.
:::

::: exercise exr:rhpr-lean {level=2 lean=true}
Lean'de ispatlayın:

1. Bütün $z$'ler için $|f(z)| \le C(1 + |z|)^n$ olan bir $f$ tam fonksiyonu, derecesi en çok $n$ olan bir polinomdur.
2. $f$ ve $g$ tam fonksiyonlarsa ve $|t| = 1$ için $f(t) = t^n g(\frac1t)$ ise $f$, derecesi en çok $n$ olan bir polinomdur.
3. $f$ ve $g$ tam fonksiyonlarsa ve $n \ge 1$ ile, $|t| = 1$ için $t^n f(t) = g(\frac1t)$ ise $f = 0$'dır.

Sonra kâğıt üzerinde, madde 2 ve 3'ün neden birim çember, $G(t) = t^\kappa$ ve $\infty$'da sınırlı çözümler için @thm:rhpr-homogeneous teoreminin sayımı olduğunu açıklayın.
:::

## Konuşalım

1. Bir arkadaşınız şöyle diyor: “Doğrusal bir problemin ya bir çözümü vardır ya hiç çözümü yoktur ya da sonsuz çoklukta çözümü vardır. Bu yüzden daha fazla saymanın anlamı yoktur.” İndeks buna ne ekler? $\kappa = 3$ olan bir problem ve $\kappa = -3$ olan bir problem kullanın.
2. $\infty$'da üç sınıf ve bir yayın uçlarında dört sınıf seçtik. Bir sınıfın seçimi matematiğin mi, yoksa fizikten gelen problemin mi bir parçasıdır? Kanat için buna ne karar verir?
3. Bir bilgisayar, elemanları ölçülmüş olan bir matris için kısmi indeksleri 0 ve 0 olarak veriyor. Bu cevaba ne kadar güvenirsiniz? Ya yalnızca bir fonksiyonun indeksini veriyorsa?
