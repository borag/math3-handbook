---
title: "Çarpımlardan denklemlere"
source: content/N9-partial-differential-equations/11-fourier-fundamental/01-pfs-opening.md
source_hash: "6e22149b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bölme

$P(z) = \sum_{|\alpha| \le m} a_\alpha z^\alpha$, karmaşık katsayılı, $z \in \mathbb{C}^n$'nin bir polinomu ve $P(\partial) = \sum_{|\alpha| \le m} a_\alpha \partial^\alpha$ bu katsayılarla operatör olsun. Bir $e^{2\pi i x \cdot \xi}$ dalgası her türevin bir özfonksiyonudur ve $P(\partial) e^{2\pi i x \cdot \xi} = P(2\pi i \xi) \, e^{2\pi i x \cdot \xi}$'dir. @prop:tdis-rules gereğince dönüşüm, operatörü bir çarpıma çevirir:
$$ \widehat{P(\partial) u}(\xi) = P(2\pi i \xi) \, \hat u(\xi) \qquad \text{şunun için: } u \in \mathcal{S}'(\mathbb{R}^n) . $$ {#eq:pfs-symbol}
$P(2\pi i \xi)$ fonksiyonuna $P(\partial)$'nin *sembolü* deriz. Demek ki $P(\partial)u = f$, $\hat u = \hat f / P(2\pi i \xi)$ bölmesi olur. İki şey ters gidebilir.

Birincisi, sembolün gerçek sıfırları olabilir. Laplace operatörü için sembol $-4\pi^2|\xi|^2$'dir ve bir sıfırı vardır. $\partial_t^2 - \Delta$ dalga operatörü ve $(\xi, \tau)$ dual değişkenleri için $4\pi^2(|\xi|^2 - \tau^2)$'dir ve bu, bir koni üzerinde sıfırdır. Bir sıfırın yakınında çarpmaya göre ters integrallenebilir olmayabilir.

İkincisi, çözüm büyüyebilir. $u$'nun dönüşümü yalnızca ılımlı $u$ için vardır. Doğru üzerinde $u' - u = 0$ denkleminin çözümleri $ce^x$'tir ve $c \ne 0$ için dönüşüm bunları görmez.

Isı ve dalgalar için dönüşümü yalnızca $x$'e göre alır ve $t$'ye göre bir adi denklem çözeriz. Genel operatör için @sec:pfs-malgrange kısmında gerçek noktalardan ayrılırız.

## Temel çözümler ve işaretleri

$P(\partial)$'nin bir [[pde-fundamental-solution|temel çözümü]], $P(\partial)E = \delta$ olan bir $E \in \mathcal{D}'(\mathbb{R}^n)$'dir (@def:lcvx-fundamental). $f \in C_c^\infty(\mathbb{R}^n)$ için $E * f$ fonksiyonu pürüzsüzdür ve $P(\partial)(E * f) = f$'yi çözer (@prop:lcvx-solve). $E$ ılımlıysa $P(2\pi i \xi) \hat E = 1$'dir.

İşaret operatöre bağlıdır ve ciltler Laplace operatörü için birbirinden ayrılır:

| Cilt | Operatör | $\mathbb{R}^3$'te temel çözüm | $\mathbb{R}^2$'de |
| --- | --- | --- | --- |
| N7 | $\Delta$ | $-\frac{1}{4\pi\lvert x\rvert}$ | $\frac{1}{2\pi} \log\lvert x\rvert$ |
| N8 ve N9 | $-\Delta$ | $\Phi(x) = \frac{1}{4\pi\lvert x\rvert}$ | $\Phi(x) = -\frac{1}{2\pi} \log\lvert x\rvert$ |

Bu bölümde $\Phi$ her zaman $-\Delta$'ya aittir, dolayısıyla $-\Delta\Phi = \delta$'dır. Evrim denklemleri için, çözümleri pozitif olan $\partial_t - \Delta$ ve $\partial_t^2 - \Delta$ operatörlerini alırız.

::: example ex:pfs-oscillator (İki sıfırlı operatör)
Doğru üzerinde $P(\partial) = \frac{d^2}{dx^2} + 1$ olsun. $1 - 4\pi^2\xi^2$ sembolü $\xi = \pm\frac{1}{2\pi}$'de sıfırdır. Bir adi denklem yardım eder. $H$, $(0, \infty)$'un gösterge fonksiyonu ve $E = H(x) \sin x$ olsun. O zaman $\sin 0 = 0$ olduğundan $E' = H(x) \cos x$'tir, $\cos 0 = 1$ olduğundan $E'' = \delta - H(x) \sin x$'tir. Demek ki $E'' + E = \delta$ olur.

$E$, $0$ anındaki bir birimlik itmeye kadar duran bir osilatörün hareketidir. Başka temel çözümler de vardır. $a \cos x + b \sin x$ ekleyebiliriz ve $\frac12 \sin|x| = E - \frac12 \sin x$ bir çift fonksiyondur.
:::

## Test etme üzerine bir lemma

$P(-\partial) = \sum a_\alpha (-1)^{|\alpha|} \partial^\alpha$ operatörü $P(\partial)$'nin devriğidir: $\langle P(\partial)u, \varphi \rangle = \langle u, P(-\partial)\varphi \rangle$ olur. $u$'nun *desteği*, üzerinde $u$'nun $0$ olduğu en büyük açık kümenin tümleyenidir.

::: lemma lem:pfs-testing (Ötelenmiş bir fonksiyonla test etme) {lean="none: Mathlib has distributions but no smoothness of a distribution tested against translates of a test function"}
$F \in \mathcal{D}'(\mathbb{R}^n)$ ve $\varphi \in C_c^\infty(\mathbb{R}^n)$ olsun ve $y \in \mathbb{R}^n$ için $\psi(y) = \langle F, \varphi(y + \cdot) \rangle$ koyun.

1. $\psi$ fonksiyonu pürüzsüzdür ve $P(-\partial)\psi(y) = \langle P(\partial)F, \varphi(y + \cdot) \rangle$'dir. $P(\partial)F = \delta$ ise $P(-\partial)\psi = \varphi$'dir.
2. $\psi$'nin desteği kapalı $\{ a - b : a \in \operatorname{supp} \varphi, \ b \in \operatorname{supp} F \}$ kümesinin içindedir.
:::

::: proof
*Madde 1.* $\check F$ yansıtılmış distribüsyon olsun: $\langle \check F, \chi \rangle = \langle F, \chi(-\cdot) \rangle$. O zaman $\psi(y) = \langle \check F, \varphi(y - \cdot) \rangle = (\check F * \varphi)(y)$ olur. @prop:lcvx-solve gereğince bu pürüzsüzdür ve her türev $\varphi$'nin üzerine konabilir. Demek ki $P(-\partial)\psi(y) = \langle F, (P(-\partial)\varphi)(y + \cdot) \rangle$'dir; bu da $\langle P(\partial)F, \varphi(y + \cdot) \rangle$'dir. $P(\partial)F = \delta$ için bu $\varphi(y)$'dir.

*Madde 2.* $\varphi(y + \cdot)$'nin desteği $\operatorname{supp} \varphi - y$'dir. Bu, $\operatorname{supp} F$ ile kesişmiyorsa $\psi(y) = 0$'dır. Kesişiyorsa, $a \in \operatorname{supp} \varphi$ ve $b \in \operatorname{supp} F$ ile $y = a - b$'dir. $\operatorname{supp} \varphi$ kompakt olduğundan bu farkların kümesi kapalıdır: $a_j - b_j \to y$ ve bir alt dizi için $a_j \to a$ olmasından $b_j \to a - y \in \operatorname{supp} F$ çıkar.
:::

::: check chk:pfs-opening
1. $\mathbb{R}^n$ üzerinde $-\Delta + q$'nun sembolünün hangi gerçek $q$'lar için gerçek sıfırı yoktur?
2. $E$, @ex:pfs-oscillator içindeki $\frac{d^2}{dx^2} + 1$'in temel çözümü olsun. $f = \mathbf{1}_{[0, \pi]}$ için $x > \pi$'de hangi $u = E * f$'yi elde ederiz?
3. $E$, $P(\partial)$'nin bir temel çözümüdür. $3P(\partial)$'nin ve $P(-\partial)$'nin birer temel çözümünü verin.
:::
