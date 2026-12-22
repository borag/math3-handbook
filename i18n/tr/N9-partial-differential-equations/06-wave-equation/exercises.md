---
title: "Alıştırmalar"
source: content/N9-partial-differential-equations/06-wave-equation/exercises.md
source_hash: "5a37edaa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pwv-sine {level=1}
$\mathbb{R}$ üzerinde $u_{tt} = c^2 u_{xx}$ denklemini $u(x, 0) = \sin x$ ve $u_t(x, 0) = 0$ ile çözün. Sonucu bir çarpım olarak yazın. Hangi noktalar hiçbir zaman hareket etmez?
:::

::: exercise exr:pwv-cosine {level=1}
$\mathbb{R}$ üzerinde $u_{tt} = c^2 u_{xx}$ denklemini $u(x, 0) = 0$ ve $u_t(x, 0) = \cos x$ ile çözün.
:::

::: exercise exr:pwv-domain {level=1}
Doğru üzerinde $c = 1$ olsun. $(3, 2)$'nin bağımlılık bölgesini bulun. Hangi aralık üzerindeki veriler, köşeleri $(0, 0)$, $(6, 0)$ ve $(3, 3)$ olan üçgende $u$'yu belirler? $[0, 1]$ üzerindeki veriler $u(4, t)$'yi hangi anlarda değiştirebilir?
:::

::: exercise exr:pwv-spherical-waves {level=1}
$F \in C^2(\mathbb{R})$ ve $x \in \mathbb{R}^3$ için $r = |x|$ olsun.

1. $u = \frac{F(r - t)}{r}$'nin $x \ne 0$ için $u_{tt} = \Delta u$'yu çözdüğünü gösterin.
2. Hangi $F$'ler için $u$, her $t \in \mathbb{R}$ için $x = 0$ yakınında sınırlıdır?
3. $\frac{F(r - t)}{r}$, $\mathbb{R}^2$'de $x \ne 0$ için, bütün $F$'ler için bir çözüm müdür?
:::

::: exercise exr:pwv-parallelogram {level=2}
@prop:pwv-parallelogram önermesini ispatlayın. $\xi = x + ct$ ve $\eta = x - ct$ değişkenlerini kullanın ve bir dikdörtgen üzerinden integral alın.
:::

::: exercise exr:pwv-free-end {level=2}
$[0, \infty)$ üzerindeki bir tel $g \in C^2([0, \infty))$ biçimiyle durgun hâlden başlar ve ucu serbesttir: $t \ge 0$ için $u_x(0, t) = 0$.

1. $C^2$ sınıfından bir çözüm için $g$ üzerinde hangi koşul gereklidir? Koşulun yeterli olduğunu gösterin ve çözümü $x \ge ct$ için ve $x \le ct$ için bulun. Çözüm biricik midir?
2. Yüksekliği $1$ olan bir darbe serbest uca ilerler. Uç ne kadar yükselir?
:::

::: exercise exr:pwv-right-wave {level=2}
$g \in C^2(\mathbb{R})$ ve $h \in C^1(\mathbb{R})$ olsun. Hangi veriler için $\mathbb{R}$ üzerindeki çözüm $u(x, t) = G(x - ct)$ biçimindedir, yani sola giden bir dalga olmadan sağa giden bir dalgadır?
:::

::: exercise exr:pwv-period {level=2}
$u$, $[0, \pi] \times [0, \infty)$ üzerinde $C^2$ sınıfından olsun ve $u_{tt} = u_{xx}$ ve $u(0, t) = u(\pi, t) = 0$ olsun. $u(x, t + \pi) = -u(\pi - x, t)$ olduğunu ve $u$'nun $t$'ye göre $2\pi$ periyodu olduğunu gösterin. Periyodu daha küçük, yani $\pi$ olan bir çözüm verin.
:::

::: exercise exr:pwv-duration {level=2}
$\mathbb{R}^3$'te, $c$ hızıyla, $g$ ve $h$, yarıçapı $a$ olan bir yuvarın dışında $0$ olsun. Bir dinleyici yuvarın merkezinden $d > a$ uzaklığında duruyor.

1. Dinleyici hangi anlar arasında bir şey duyabilir ve ne kadar süreyle? Bu süre $d$'ye nasıl bağlıdır?
2. Sesin hızı $340 \, \mathrm{m/s}$'dir. $a = 1 \, \mathrm{m}$ ve $d = 100 \, \mathrm{m}$ için anları bulun.
:::

::: exercise exr:pwv-epd {level=3}
1. Kitabı kapatın ve $w \in C^2(\mathbb{R}^n)$ ve $r > 0$ için @eq:pwv-darboux denklemini, birim yuvarda diverjans teoremiyle ispatlayın. Sonra @eq:pwv-epd denklemini ispatlayın.
2. Karşıtını ispatlayın. $u$, $\mathbb{R}^n \times (0, T)$ üzerinde $C^2$ sınıfından olsun ve her $x$ için $M_u(x, r, t)$, $r > 0$ için @eq:pwv-epd içindeki birinci denklemi sağlasın. O zaman $u_{tt} = \Delta u$'dur.
:::

::: exercise exr:pwv-decay {level=3}
@prop:pwv-decay önermesini ispatlayın.

1. $S$, $\partial B(x, t)$'nin $B(0, a)$ içindeki parçası olsun. Alanının en çok $4\pi a^2$ olduğunu gösterin. $S$'yi, $x$'teki açısı $\theta_0$ olan bir küre kapağı olarak ele alın ve $\theta_0 \le \frac\pi2$ ve $\theta_0 > \frac\pi2$ durumlarını ayrı ayrı inceleyin.
2. Buradan $t \ge a$ için ve $t < a$ için sınırı çıkarın.
3. Son iddiayı @eq:pwv-radial ile ispatlayın.
:::

::: exercise exr:pwv-telegraph {level=3}
Uzun bir kablodaki $u$ gerilimi, zaman ve uzunluk uygun birimlerle ölçüldüğünde ve kablo dengeli olduğunda, $u_{tt} + 2u_t + u = u_{xx}$ telgraf denklemine uyar.

1. $v = e^t u$'nun dalga denklemini çözdüğünü gösterin ve $u(x, 0) = g(x) \in C^2(\mathbb{R})$ ve $u_t(x, 0) = h(x) \in C^1(\mathbb{R})$ için $u$'yu bulun.
2. $g$ ve $h$, sınırlı bir aralığın dışında $0$ olsun. Hangi $h$'ler için $e^t u$, her biri sınırlı bir aralığın dışında $0$ olan ve birbirinden uzaklaşan iki darbenin toplamıdır? Hangi $h$ için bunların her biri $t = 0$'da $\frac12 g$'dir? Sönüm bir iletiye ne yapar?
:::

::: exercise exr:pwv-five {level=3}
$u$, $\mathbb{R}^5$'te $u_{tt} = \Delta u$'nun, $\mathbb{R}^5 \times [0, \infty)$ üzerinde $C^3$ sınıfından, $g$ ve $h$ verileriyle bir çözümü olsun.

1. $M = M_u(x, r, t)$ ve $v = 3rM + r^2 M_r$ olsun. $v = \frac1r \partial_r (r^3 M)$ ve $v_{tt} = v_{rr}$ olduğunu gösterin.
2. Buradan $t > 0$ için şunu çıkarın:
$$ u(x, t) = \frac13 \, \partial_t \Big( \frac1t \, \partial_t \big( t^3 M_g(x, t) \big) \Big) + \frac13 \cdot \frac1t \, \partial_t \big( t^3 M_h(x, t) \big) . $$ {#eq:pwv-five}
3. $g$ ve $h$'nin hangi türevleri geçer? Huygens ilkesi geçerli midir? Formülü $g = 0$, $h(x) = |x|^2$ ile test edin.
:::

::: exercise exr:pwv-wall {level=3}
Hava, $c = 1$ ile, $\mathbb{R}^3$'ün $x_3 > 0$ yarı uzayını doldurur. $g \in C^3(\mathbb{R}^3)$ ve $h \in C^2(\mathbb{R}^3)$, $p = (0, 0, b)$ ve $b > a$ olmak üzere $B(p, a)$ yuvarının dışında $0$ olsun.

1. $x_3 \ge 0$ için, bu verilerle ve $x_3 = 0$ duvarı üzerinde $u = 0$ ile çözümü bulun. Duvara kadar $C^2$ sınıfından başka çözüm olmadığını gösterin.
2. Aynısını duvar üzerinde $\partial u / \partial x_3 = 0$ için yapın. Teklik istenmiyor.
3. Bir dinleyici $x$'te duruyor. Yankı ne zaman başlar? Hangi $x$'ler için ses ile yankı arasında sessizlik vardır?
:::

::: exercise exr:pwv-functions {level=4 source=dalembert1747}
D'Alembert iki dalgayı 1747'de buldu. $F$ ve $G$'nin bir formülle verilmesini istedi. Euler, çekilip bırakılan bir tel gibi, bir elin çizebileceği her eğriye izin vermek istiyordu.

1. $u$, $\mathbb{R}^2$ üzerinde sürekli olsun ve @eq:pwv-parallelogram paralelkenar kuralını sağlasın. $F$ ve $G$ sürekli olmak üzere $u(x, t) = F(x + ct) + G(x - ct)$ olduğunu ispatlayın.
2. Böyle bir fonksiyonun, her sınırlı küme üzerinde, $C^2$ sınıfından çözümlerin düzgün limiti olduğunu gösterin.
3. Karşıtını ispatlayın: $\mathbb{R}^2$ üzerinde $C^2$ sınıfından çözümler sınırlı kümeler üzerinde düzgün olarak $u$'ya yakınsıyorsa $u$ süreklidir ve kuralı sağlar.
4. Çekilip bırakılan tel konusunda kim haklıydı?
:::

::: exercise exr:pwv-light-rays {level=4 source=kirchhoff1883}
Kirchhoff, ışık ışınları üzerine makalesinde bir noktadaki ışığı, onun etrafındaki kapalı bir yüzey üzerindeki ışıktan bulur. $U \subseteq \mathbb{R}^3$ sınırlı ve açık, sınırı pürüzsüz, $x \in U$ olsun ve $u$, $u_{tt} = \Delta u$'nun $\mathbb{R}^3 \times \mathbb{R}$ üzerinde $C^2$ sınıfından bir çözümü olsun. $\varrho(y) = |y - x|$ olsun ve bir $\varphi(y, t)$ fonksiyonu için $[\varphi](y) = \varphi(y, t - \varrho(y))$ olsun. Şunu ispatlayın:
$$ u(x, t) = \frac{1}{4\pi} \int_{\partial U} \Big( \frac{[\partial_\nu u]}{\varrho} - [u] \, \partial_\nu \frac1\varrho + \frac{[u_t]}{\varrho} \, \partial_\nu \varrho \Big) dS . $$ {#eq:pwv-light-rays}

1. $\frac1\varrho [\nabla u] - [u] \nabla \frac1\varrho + \frac1\varrho [u_t] \nabla\varrho$ alanının diverjansının $y \ne x$ için $0$ olduğunu gösterin.
2. $x$ etrafındaki küçük bir yuvarı çıkarın ve ispatı bitirin.
3. $U = B(x, t)$ durumu bu bölümün hangi formülüdür?
:::

::: exercise exr:pwv-order {level=2 compute=true}
@alg:pwv-leapfrog algoritmasını $c = 1$ ile kullanın.

1. $u = \sin \pi x \cos \pi t + \frac12 \sin 3\pi x \cos 3\pi t$ fonksiyonu $[0, 1]$ üzerinde denklemi sabit uçlarla çözer. $N = 20, 40, 80, 160$ ile $\delta = \frac1N$ alın ve $t = \frac34$'e kadar hesaplayın. $\lambda = \frac12$ için ve $\lambda = 1$ için bu andaki en büyük hatayı ve mertebeyi bulun.
2. $\lambda = 1.05$ için, $N = 400$ olan bir satırın ortasında $U_j^0 = U_j^1 = 1$, başka yerlerde $0$ ile başlayın. $k = 50$, $100$ ve $150$ için $\lVert U^{k+1} \rVert / \lVert U^k \rVert$'yi hesaplayın ve $q$ ile karşılaştırın.
:::

::: exercise exr:pwv-lean {level=2 lean=true}
Lean'de Mathlib ile, $F, G \colon \mathbb{R} \to \mathbb{R}$ iki kez türevlenebilir olsun. $u(x, t) = F(x - t) + G(x + t)$'nin her noktada $u_{tt} = u_{xx}$'i sağladığını ispatlayın. `deriv_comp_const_sub`'ı ya da `HasDerivAt`'i kullanın.
:::

## Konuşalım

- $\mathbb{R}^3$'te bir sesin keskin bir sonu olduğu hâlde, duvarları çıplak bir oda konuşmayı neden zor anlaşılır kılar?
- Isı denklemi verilerini pürüzsüzleştirir, dalga denklemi pürüzsüzleştirmez. Çözüm formüllerinin hangi özelliği bunu gösterir?
- İki kişi size bir kırbacın bir odak yüzünden ya da ince bir uç yüzünden şakladığını söylüyor. Karar vermeye bu bölümün hangi olguları yardım ederdi?
- Proje: büyük bir salonda ya da bir duvarın önünde bir el çırpma sesini kaydedin. Kayıtta el çırpma ile ilk yankı arasındaki süreyi bulun ve duvarın uzaklığını hesaplayın. Sonra salonu bir kutu olarak modelleyin ve kaynağın üç yansımaya kadar ayna görüntülerini bulun. Zamanları kayıtla karşılaştırın.
