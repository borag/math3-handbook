---
title: "Odak ve azalma"
source: content/N9-partial-differential-equations/06-wave-equation/07-pwv-focus.md
source_hash: "4bcc0e58"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Radyal veriler

$n = 3$, $c = 1$ olsun ve $g$ ile $h$ yalnızca $|x|$'e bağlı olsun. $\gamma$ ve $\eta$, $\mathbb{R}$ üzerinde çift fonksiyonlar olmak üzere $g(x) = \gamma(|x|)$ ve $h(x) = \eta(|x|)$ yazarız. Bunlar $\gamma(s) = g(se_1)$ ve $\eta(s) = h(se_1)$'dir, dolayısıyla $g$ ve $h$ kadar pürüzsüzdürler. $R$ bir dönmeyse $u(Rx, t)$ aynı verilerle bir çözümdür. Demek ki $u$ da radyaldir ve $r = |x|$ için $u(\cdot, t)$'nin $\partial B(0, r)$ üzerindeki ortalaması $u(x, t)$'dir. @cor:pwv-string ve d'Alembert formülü $r = |x| > 0$ için şunu verir:
$$ u(x, t) = \frac{(r + t) \gamma(r + t) + (r - t) \gamma(r - t)}{2r} + \frac{1}{2r} \int_{r - t}^{r + t} s \, \eta(s) \, ds . $$ {#eq:pwv-radial}

Orijinden uzakta bu, $\frac1r$ çarpanlı iki dalganın bir toplamıdır. Merkeze ilerleyen dalga $\frac1r$ gibi büyür.

::: proposition prop:pwv-focus (Bir odakta bir türevin kaybı) {lean="none: needs Kirchhoff's formula with radial data, which Mathlib does not have"}
$\mathbb{R}^3$'te $u_{tt} = \Delta u$'yu radyal verilerle ele alalım.

1. $g(x) = \gamma(|x|)$, $C^3$ sınıfından ve $h(x) = \eta(|x|)$, $C^2$ sınıfından ise $t \ge 0$ için $u(0, t) = \gamma(t) + t \gamma'(t) + t \eta(t)$'dir.
2. Her $\varepsilon > 0$ için, $|x| \ge 2$ için $g = 0$ ve $\sup |g| \le \varepsilon$ olan öyle bir radyal $g \in C^\infty(\mathbb{R}^3)$ fonksiyonu vardır ki $h = 0$ ile çözümü $u(0, 1) = \frac1\varepsilon$'u sağlar.
3. $|x| \le 1$ için $g(x) = (1 - |x|^2)^{5/2}$, $|x| > 1$ için $g(x) = 0$ ve $h = 0$ olsun. O zaman $g$, $\mathbb{R}^3$ üzerinde $C^2$ sınıfındandır, ama $\mathbb{R}^3 \times [0, 1]$ üzerinde $C^2$ sınıfından hiçbir fonksiyon denklemi bu verilerle çözmez.
:::

::: proof
*Madde 1.* $\partial B(0, t)$ üzerindeki ortalamalar $M_g(0, t) = \gamma(t)$ ve $M_h(0, t) = \eta(t)$'dir. Bunu @eq:pwv-kirchhoff içine koyun.

*Madde 2.* $\chi \ge 0$, $\mathbb{R}$ üzerinde $C^\infty$ sınıfından olsun ve çift fonksiyon olsun; $\chi \le 1$, $\chi(1) = 1$ ve $\frac12 < |s| < \frac32$ olmadıkça $\chi(s) = 0$ olsun. $s \ge 0$ için $\gamma(s) = \varepsilon \chi(s) \sin \frac{s - 1}{\varepsilon^2}$ olsun. O zaman $g(x) = \gamma(|x|)$ pürüzsüzdür, çünkü orijinin yakınında $0$'dır. $\gamma(1) = 0$ ve $\gamma'(1) = \varepsilon \cdot \frac{1}{\varepsilon^2} = \frac1\varepsilon$'dur. 1\. madde gereğince $u(0, 1) = \frac1\varepsilon$'dur.

*Madde 3.* $\max(0, s)^{5/2}$ fonksiyonu $\mathbb{R}$ üzerinde $C^2$ sınıfındandır ve $g$ onun $1 - |x|^2$ ile bileşkesidir. Demek ki $g \in C^2$'dir. $u$'nun $\mathbb{R}^3 \times [0, 1]$ üzerinde $C^2$ sınıfından bir çözüm olduğunu varsayalım. @cor:pwv-string gereğince $v = rM_u(0, r, t)$ fonksiyonu, $v(r, 0) = r\gamma(r)$ ve $v_t(r, 0) = 0$ ile $C^2$ sınıfındandır. Demek ki $v$ için d'Alembert formülü geçerlidir ve $t < 1$ için şu elde edilir:
$$ u(0, t) = v_r(0, t) = \frac{d}{dt} \big( t \gamma(t) \big) = \frac{d}{dt} \Big( t (1 - t^2)^{5/2} \Big) = (1 - t^2)^{3/2} (1 - 6t^2) . $$
$t \to 1$ iken sağ tarafın ikinci türevi $-15 (1 - t^2)^{-1/2}$ gibi davranır ve sınırlı değildir. Bu, $u \in C^2(\mathbb{R}^3 \times [0, 1])$ ile çelişir.
:::

2\. madde gereğince $\mathbb{R}^3$'te hiçbir $\sup_x |u(x, t)| \le C(t) \sup |g|$ sınırı geçerli olamaz. @eq:pwv-kirchhoff-bound içindeki $t \sup|\nabla g|$ terimi gereklidir. Bir doğru üzerinde, @eq:pwv-stability gereğince, $\sup |g|$ yetiyordu. 3\. madde, @thm:pwv-kirchhoff içindeki $C^3$ sınıfının yerine $C^2$ konamayacağını gösterir. Merkezden uzakta @eq:pwv-radial formülünde verilerin hiçbir türevi yoktur: kayıp, dalganın kendisiyle karşılaştığı yerde olur.

::: example ex:pwv-focus (Merkezine ilerleyen bir kabuk)
$h = 0$ olsun; $2 \le s \le 4$ için $\gamma(s) = \big( 1 - (s - 3)^2 \big)^4$ ve öteki $s \ge 0$'larda $\gamma = 0$ olsun. Veriler, yarıçapı $3$ ve en büyük değeri $1$ olan bir kabuktur. $C^3$ sınıfındandır, çünkü $\gamma$ ve üç türevi $s = 2$ ve $s = 4$'te $0$'dır. Kabuk, biri dışa, biri içe ilerleyen iki yarıya ayrılır.

$t = 1.5$'te iç kabuğun yarıçapı $1.5$'tir. Gücü orada $\frac12 \cdot \frac{3}{1.5} = 1$'dir. Merkezde çözüm $u(0, t) = \gamma(t) + t\gamma'(t)$'dir. $t = 2$'ye kadar $0$'dır, sonra $t = 2.667$'de $5.62$'ye büyür, $t = 3.414$'te $-5.96$'ya düşer ve $t = 4$'ten itibaren $0$'dır. Değerleri büyüten, $\gamma'$ türevidir.

$t > 4$ için dalga dışa ilerler. $r < t$ için @eq:pwv-radial içindeki ikinci terim $-\frac{(t - r)\gamma(t - r)}{2r}$'dir, çünkü $\gamma$ çift fonksiyondur. Demek ki iç kabuk odaktan zıt işaretle çıkar. $t = 5$'te $r = 2$'deki değeri $-\frac{3}{2 \cdot 2} = -0.75$, dış kabuğun $r = 8$'deki değeri ise $\frac{3}{2 \cdot 8} = 0.1875$'tir (@fig:pwv-focus).
:::

::: figure fig:pwv-focus {fig=n9-pwv-focus width=0.95}
@ex:pwv-focus örneğindeki radyal dalga, merkeze olan $r$ uzaklığına göre: (a) odaktan önce, $t = 1.5$'te, (b) odağın yakınında, $t = 2.667$'de, (c) ondan sonra, $t = 5$'te. (a) içindeki kesikli eğri $\gamma$ başlangıcıdır.
:::

## Azalma

Odaktan sonra dalga gitgide büyüyen küreler üzerine yayılır. Enerjisi $\frac12 (u_t^2 + |\nabla u|^2)$'nin integralidir ve Bölüm 8 bunun değişmediğini gösterir. Enerji, genişliği sabit, alanı $4\pi t^2$'ye yakın bir kabuktadır. Bu yüzden $u$'nun $\frac1t$ gibi düşmesi beklenir. Kirchhoff formülü bunu, bir sabitle, ispatlar.

::: proposition prop:pwv-decay (Üç boyutta azalma) {lean="none: needs Kirchhoff's formula and surface integrals on spheres, which Mathlib does not have"}
$g \in C^3(\mathbb{R}^3)$ ve $h \in C^2(\mathbb{R}^3)$, $B(0, a)$ yuvarının dışında $0$ olsun. $\mathbb{R}^3$ üzerinde $|g| \le A$, $|\nabla g| \le A_1$ ve $|h| \le B$ olsun. O zaman bütün $x \in \mathbb{R}^3$ ve $t > 0$ için şu geçerlidir:
$$ |u(x, t)| \le \frac at \big( A + aA_1 + aB \big) . $$ {#eq:pwv-decay}
$t$'nin kuvveti en iyisidir: $g = 0$ ise ve $h(x) = \eta(|x|) \ge 0$ özdeş olarak $0$ değilse $|x| = t \ge \frac a2$ için $u(x, t) = \frac{1}{2t} \int_0^a s \, \eta(s) \, ds > 0$'dır.
:::

Düşünce, herhangi bir yarıçaptaki bir kürenin $B(0, a)$ yuvarı içindeki alanının en çok $4\pi a^2$ olmasıdır. @eq:pwv-kirchhoff-surface içinde bu alan $4\pi t^2$'ye bölünür ve bir $t$ çarpanı $\nabla g$ ve $h$ ile geri gelir. @exr:pwv-decay ispatı ister.

Sınır, bütün $x$'ler üzerindeki en büyük değer içindir. Sabit tutulan bir $x$ noktasında çözüm, Huygens ilkesi gereğince, $|x| + a$ anından sonra $0$'dır.

::: check chk:pwv-focus
1. $g = 0$ ve $h(x) = |x|^2$ olsun. $u(x, t)$'yi @eq:pwv-radial formülünden bulun.
2. @ex:pwv-focus içinde neden $t \ge 4$ için $u(0, t) = 0$'dır?
3. @prop:pwv-decay önermesini $a = 1$, $A = 0$ ve $B = 1$ olan veriler için kullanın. $t = 5$'teki sınırı @ex:pwv-sound içindeki değerle karşılaştırın.
:::
