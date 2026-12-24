---
title: "Virial teoremi"
source: content/N12-spectral-theory/10-schrodinger-operators/07-schr-virial.md
source_hash: "1b54b304"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$U(\theta)$, @prop:ston-dilation önermesinin $L^2(\mathbb{R}^3)$ üzerindeki genleşme grubu olsun, yani $(U(\theta) f)(x) = e^{3\theta/2} f(e^\theta x)$, ve $\psi_\theta = U(\theta) \psi$ olsun. Bir $G$ Borel fonksiyonu için, @prop:ston-dilation önermesinin 3. maddesindeki hesap gereğince, $U(\theta) M_G U(\theta)^{-1} = M_{G(e^\theta \cdot)}$'dir. Hidrojenin normlanmış bir $\psi$ özvektörünü $s = e^\theta$ çarpanıyla sıkıştırmak enerjisini $E(s) = \langle \psi_\theta, H \psi_\theta \rangle = s^2 T + s \langle \psi, V \psi \rangle$ yapar; burada $T = \lVert \nabla \psi \rVert^2$ kinetik enerjidir. $\psi$ bir özvektör olduğundan $E$, $s = 1$'de durağandır (@fig:schr-virial).

::: figure fig:schr-virial {fig=n12-schr-virial width=0.95}
$s$ çarpanıyla genleştirilmiş bir özvektörün $E(s)$ enerjisi. (a) Hidrojenin temel durumu: $E(s) = \frac{s^2}{4} - \frac{s}{2}$; $\frac{s^2}{4}$ kinetik kısmı ve $-\frac s2$ potansiyel kısmı kesiklidir; minimum, $s = 1$'de $-\frac14$'tür. (b) $-\frac{d^2}{dx^2} + x^2$ salınıcısının temel durumu: $E(s) = \frac{s^2}{2} + \frac{1}{2s^2}$; minimum, $s = 1$'de $1$'dir.
:::

::: theorem thm:schr-virial (Virial teoremi)
$V \in C^1(\mathbb{R}^3 \setminus \{0\})$ gerçek olsun ve $V$ ile $G = x \cdot \nabla V$'nin ikisi de $L^2(\mathbb{R}^3) + L^\infty(\mathbb{R}^3)$'te olsun. $\psi \in H^2(\mathbb{R}^3)$ ve $(-\Delta + V) \psi = \lambda \psi$ ise
$$ 2 \langle \psi, -\Delta \psi \rangle = \langle \psi, (x \cdot \nabla V) \psi \rangle . $$ {#eq:schr-virial}
:::

::: proof
$H = -\Delta + V$, $H^2(\mathbb{R}^3)$ üzerinde olsun; @thm:krel-kato gereğince öz-eşleniktir. @prop:ston-dilation önermesinin 3. maddesi gereğince $U(\theta) H^2 = H^2$ üzerinde $H_\theta = U(\theta) H U(\theta)^{-1} = e^{-2\theta} (-\Delta) + M_{V(e^\theta \cdot)}$'dir, bu operatör öz-eşleniktir ve $H_\theta \psi_\theta = \lambda \psi_\theta$'dır. Demek ki
$$ \langle \psi_\theta, (H_\theta - H) \psi \rangle = \langle H_\theta \psi_\theta, \psi \rangle - \langle \psi_\theta, H \psi \rangle = \lambda \langle \psi_\theta, \psi \rangle - \lambda \langle \psi_\theta, \psi \rangle = 0 . $$
Burada $(H_\theta - H) \psi = (e^{-2\theta} - 1)(-\Delta \psi) + \big( V(e^\theta \cdot) - V \big) \psi$'dir ve $x \ne 0$ için
$$ V(e^\theta x) - V(x) = \int_0^\theta \frac{d}{ds} V(e^s x) \, ds = \int_0^\theta G(e^s x) \, ds . $$
$\theta$'ya bölün ve $\theta \to 0$ yapın. $\psi_\theta \to \psi$ olduğundan birinci terim $-2 \langle \psi, -\Delta \psi \rangle$ verir. İkincisi için, $\psi$ sınırlıdır (@lem:krel-sobolev-infinity) ve $G(e^s \cdot)$'nin $L^2 + L^\infty$'daki normları $|s| \le 1$ için sınırlıdır, dolayısıyla Fubini teoremi (@thm:fub-fubini) şunu verir:
$$ \frac1\theta \big\langle \psi_\theta, \big( V(e^\theta \cdot) - V \big) \psi \big\rangle = \frac1\theta \int_0^\theta \langle \psi_\theta, G(e^s \cdot) \psi \rangle \, ds = \frac1\theta \int_0^\theta \langle \psi_{\theta - s}, G \psi_{-s} \rangle \, ds , $$
burada $M_{G(e^s \cdot)} = U(s) M_G U(-s)$'yi kullanıyoruz. @prop:ston-dilation önermesinin 3. maddesi gereğince $\Delta U(t) f = e^{2t} U(t) \Delta f$'dir, dolayısıyla $t \to 0$ iken $H^2(\mathbb{R}^3)$'te $U(t) f \to f$'dir. $G$'ye uygulanan @eq:krel-kato-bound gereğince $L^2$'de $G \psi_{-s} \to G \psi$'dir ve ortalama $\langle \psi, G \psi \rangle$'ye yakınsar. Demek ki $-2 \langle \psi, -\Delta \psi \rangle + \langle \psi, G \psi \rangle = 0$'dır.
:::

::: corollary cor:schr-no-positive (Negatif olmayan özdeğer yoktur)
$V \in C^1(\mathbb{R}^3 \setminus \{0\})$ gerçek ve $-\beta$ dereceli homojen olsun, yani $t > 0$ için $V(tx) = t^{-\beta} V(x)$ olsun; $0 < \beta < \frac32$ olsun. O zaman $-\Delta + V$'nin her özdeğeri negatiftir. Kinetik enerjisi $T = \langle \psi, -\Delta \psi \rangle$ olan bir $\psi$ özvektörü için
$$ \lambda \lVert \psi \rVert^2 = \Big( 1 - \frac2\beta \Big) T , \qquad \langle \psi, V \psi \rangle = -\frac2\beta \, T . $$ {#eq:schr-virial-homogeneous}
:::

::: proof
$M = \max_{S^2} |V|$ ile $|V(x)| \le M |x|^{-\beta}$'dır; bu, $2\beta < 3$ olduğundan $|x| < 1$ üzerinde karesi integrallenebilirdir ve $|x| \ge 1$ üzerinde sınırlıdır. $V(tx) = t^{-\beta} V(x)$'in $t = 1$'de türevini almak $x \cdot \nabla V = -\beta V$ verir, dolayısıyla @thm:schr-virial uygulanır ve $2T = -\beta \langle \psi, V \psi \rangle$ verir. O zaman $\lambda \lVert \psi \rVert^2 = T + \langle \psi, V \psi \rangle = (1 - 2/\beta) T$'dir. Son olarak $\psi \ne 0$ için $T = \int 4\pi^2 |\xi|^2 |\hat\psi(\xi)|^2 \, d\xi > 0$ ve $1 - 2/\beta < 0$'dır.
:::

$\frac32 \le \beta < 2$ için potansiyel $L^2 + L^\infty$'da değildir ve sonuç, Bölüm 7'nin form yöntemlerini gerektirir: Hardy eşitsizliği (@thm:krel-hardy) ve KLMN teoremi (@thm:krel-klmn), $-\Delta + V$'yi bir form toplamı olarak tanımlar.

Hidrojen için $\beta = 1$'dir: $E$ özdeğerli normlanmış bir özvektör için $T = -E$ ve $\langle \psi, V \psi \rangle = 2E$'dir. $\psi_{n\ell m}$ için bu, integral almadan, $\langle 1/r \rangle = 1/(2n^2)$ ortalama değerini verir. İki özdeşlik birlikte **kuantum virial teoremi**ni (quantum virial theorem) oluşturur; bu, klasik bir yörüngenin zaman ortalamaları için olan virial teoreminin benzeridir.

Ölçekleme olmadan *pozitif özdeğerler üzerine Kato teoremi* vardır [@reedsimon1978, Kısım XIII.13]: $\mathbb{R}^3$ üzerinde gerçek bir $V \in L^2 + L^\infty$ bir yuvarın dışında sürekliyse ve $|x| \to \infty$ iken $|x| V(x) \to 0$ ise $-\Delta + V$'nin $(0, \infty)$'da özdeğeri yoktur. Koşul $|V(x)| \le C/|x|$'e zayıflatılamaz: von Neumann ve Wigner, bu büyüklükte olan ve pozitif bir özdeğeri olan salınımlı bir potansiyel buldular.

::: check chk:schr-virial
1. @eq:schr-virial eşitliğini, @ex:schr-hydrogen-states örneğinin özvektörü olan $\psi = x_3 e^{-|x|/4}$ için, onda $\langle 1/r \rangle$'yi hesaplayarak kontrol edin.
2. @cor:schr-no-positive, $-\Delta + |x|^2$ salınıcısına neden uygulanamaz?
:::
