---
title: "Bir telin uçları"
source: content/N9-partial-differential-equations/06-wave-equation/03-pwv-reflection.md
source_hash: "8528f42f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yansıma yöntemi

$x \ge 0$ yarı doğrusu üzerindeki bir telin $x = 0$'da sabit bir ucu vardır. $x \ge ct$ için d'Alembert formülü $[x - ct, x + ct] \subseteq [0, \infty)$ üzerindeki verileri kullanır ve çözümü verir. $x < ct$ için, telin olmadığı negatif noktalardaki $g$ ve $h$'yi sorar. Verileri, uç simetri gereği durgun kalacak biçimde genişletiriz. $\mathbb{R}$ üzerinde $\varphi(-x) = -\varphi(x)$ olan bir $\varphi$ fonksiyonu tek fonksiyondur ve tek fonksiyon olan veriler için çözüm $x$'e göre tek fonksiyondur. Demek ki $x = 0$'da $0$'dır.

::: proposition prop:pwv-reflection (Sabit uçlar) {lean="none: needs the uniqueness of the solution of the wave equation with fixed ends, which Mathlib does not have"}
$c > 0$ olsun.

1. $[0, \infty)$ üzerinde $g$, $C^2$ sınıfından ve $h$, $C^1$ sınıfından olsun.
$$ u_{tt} = c^2 u_{xx} \ (x > 0, \, t > 0), \quad u(x, 0) = g(x), \quad u_t(x, 0) = h(x), \quad u(0, t) = 0 $$ {#eq:pwv-half-line}
probleminin $[0, \infty) \times [0, \infty)$ üzerinde $C^2$ sınıfından bir çözümü ancak ve ancak şu geçerliyse vardır:
$$ g(0) = 0 , \qquad h(0) = 0 , \qquad g''(0) = 0 . $$ {#eq:pwv-corner}
O zaman tek bir çözüm vardır. Onu $x \ge ct$ için @eq:pwv-dalembert, $0 \le x \le ct$ için de şu verir:
$$ u(x, t) = \frac{g(ct + x) - g(ct - x)}{2} + \frac{1}{2c} \int_{ct - x}^{ct + x} h(y) \, dy . $$ {#eq:pwv-reflected}
2. $L > 0$ olsun ve $g \in C^2([0, L])$ ve $h \in C^1([0, L])$ olsun. $[0, L]$ üzerinde $u(0, t) = u(L, t) = 0$ ile aynı problemin $[0, L] \times [0, \infty)$ üzerinde $C^2$ sınıfından bir çözümü ancak ve ancak $g$, $h$ ve $g''$ iki uçta da $0$ ise vardır. O zaman tek bir çözüm vardır. Bu, $g$ ve $h$'nin $2L$ periyotlu tek fonksiyona genişletmeleri için @eq:pwv-dalembert ile verilendir. $u\big( x, t + \frac{2L}{c} \big) = u(x, t)$'yi sağlar.
:::

::: proof
*Koşullar gereklidir.* $u$, sınıra kadar $C^2$ sınıfından bir çözüm olsun. Bütün $t \ge 0$ için $u(0, t) = 0$ olduğundan $u_t(0, t) = 0$ ve $u_{tt}(0, t) = 0$'dır. $t = 0$'da bu, $g(0) = 0$, $h(0) = 0$ ve $c^2 g''(0) = c^2 u_{xx}(0, 0) = u_{tt}(0, 0) = 0$ verir. Aynısı $L$'de de geçerlidir.

*Koşullar yeterlidir.* @eq:pwv-corner geçerli olsun ve $\tilde g$ ve $\tilde h$ tek fonksiyona genişletmeler olsun. $g(0) = 0$ olduğundan $\tilde g$ süreklidir. Türevi $g'$'nün çift fonksiyona genişletmesidir; bu süreklidir ve $0$'da iki yandan, aynı $\pm g''(0) = 0$ değeriyle türevlenebilirdir. İkinci türev $g''$'nün tek fonksiyona genişletmesidir ve $g''(0) = 0$ olduğundan süreklidir. Demek ki $\tilde g \in C^2(\mathbb{R})$ ve aynı yolla $\tilde h \in C^1(\mathbb{R})$'dir. $u$, bu veriler için @thm:pwv-dalembert teoreminin çözümü olsun. O zaman $-u(-x, t)$ aynı veriler için bir çözümdür ve teklik gereğince $u(x, t)$'ye eşittir. Demek ki $u(0, t) = 0$'dır. $0 \le x \le ct$ için $\tilde g(x - ct) = -g(ct - x)$'tir ve $\tilde h$'nin $[x - ct, ct - x]$ üzerindeki integrali $0$'dır. Bu, @eq:pwv-reflected formülüdür.

*Teklik.* $u$, $[0, \infty) \times [0, \infty)$ üzerinde $C^2$ sınıfından bir çözüm olsun ve onu $u(-x, t) = -u(x, t)$ ile genişletin. $u$, $u_t$, $u_{tt}$ ve $u_{xx} = c^{-2}u_{tt}$, $x = 0$'da $0$ olduğundan tek fonksiyona genişletmeleri süreklidir. $u_x$ ve $u_{xt}$ türevlerinin çift fonksiyona genişletmeleri vardır ve bunlar süreklidir. Demek ki genişletilmiş fonksiyon $\mathbb{R} \times [0, \infty)$ üzerinde $C^2$ sınıfındandır ve denklemi $\tilde g$ ve $\tilde h$ verileriyle çözer. @thm:pwv-dalembert gereğince böyle yalnızca bir fonksiyon vardır.

*Aralık.* Genişletme $0$'a göre tek fonksiyondur ve $2L$ periyoduyla $L$'ye göre de tek fonksiyondur. Üç adım, iki uçla, aynıdır. $t$, $\frac{2L}{c}$ kadar artınca $\tilde g$'nin değerleri değişmez. İntegral aralığı her uçta bir periyot büyür ve $\tilde h$ tek fonksiyonunun bir periyot üzerindeki integrali $0$'dır. Demek ki $u$ değişmez.
:::

Koşullar bozulursa formül, $g(0) = 0$ olan veriler için yine genelleştirilmiş çözümü verir. Kusur köşede başlar ve telin içine ilerler. $c = 1$, $g(x) = x^2$ ve $h = 0$ için formül, $x \ge t$ için $u = x^2 + t^2$ ve $x \le t$ için $u = 2xt$ verir. Bu iki fonksiyonun $x = t$ doğrusu üzerinde değerleri ve birinci türevleri aynıdır. Ama $u_{xx}$ orada $2$'den $0$'a sıçrar.

@fig:pwv-reflection içinde bir darbe sabit uca ilerler ve baş aşağı geri gelir. Bütün doğru üzerinde bu, iki dalganın karşılaşmasıdır. Darbe yarı doğrudan çıkar ve onun zıt işaretli ayna görüntüsü girer. Karşılaştıklarında $x = 0$'da her an birbirlerini götürürler.

::: figure fig:pwv-reflection {fig=n9-pwv-reflection width=0.9}
Bir $u = \big( 1 - (x + t - 4)^2 \big)_+^3$ darbesi $1$ hızıyla sola ilerler ve $x = 0$ sabit ucunda yansır. $x < 0$ için ince kesikli eğriler ayna görüntüsünü gösterir.
:::

Uç, eksene dik yönde serbestçe kayabiliyorsa orada hiçbir kuvvet etki etmez ve $u_x(0, t) = 0$'dır. O zaman doğru olan, çift fonksiyona genişletmedir ve darbe aynı işaretle geri gelir (@exr:pwv-free-end).

## Çekilip bırakılan bir tel, sekiz anda

::: example ex:pwv-plucked (Uçları sabit bir tel)
$L = 1$ ve $c = 1$ olsun. Tel $x = \frac14$'te $1$ yüksekliğine çekilir ve durgun hâlden başlar, dolayısıyla $h = 0$'dır ve $g$ şudur:
$$ g(x) = 4x \ \text{ şunun için: } 0 \le x \le \tfrac14 , \qquad g(x) = \tfrac43 (1 - x) \ \text{ şunun için: } \tfrac14 \le x \le 1 . $$
O zaman, $\tilde g$, $2$ periyotlu tek fonksiyona genişletme olmak üzere, $u(x, t) = \frac12 \big( \tilde g(x + t) + \tilde g(x - t) \big)$'dir. Örneğin $x = \frac12$ ve $t = 1$ için $\tilde g(\frac32) = -g(\frac12) = -\frac23$ ve $\tilde g(-\frac12) = -\frac23$'tür. Demek ki $u = -\frac23$'tür. İşte sekiz andaki yükseklikler.

| $t$ | $0$ | $\frac14$ | $\frac12$ | $\frac34$ | $1$ | $\frac54$ | $\frac32$ | $\frac74$ |
|---|---|---|---|---|---|---|---|---|
| $x = \frac14$ | $1$ | $\frac13$ | $-\frac13$ | $-\frac13$ | $-\frac13$ | $-\frac13$ | $-\frac13$ | $\frac13$ |
| $x = \frac12$ | $\frac23$ | $\frac23$ | $0$ | $-\frac23$ | $-\frac23$ | $-\frac23$ | $0$ | $\frac23$ |
| $x = \frac34$ | $\frac13$ | $\frac13$ | $\frac13$ | $-\frac13$ | $-1$ | $-\frac13$ | $\frac13$ | $\frac13$ |

$t = 2$'de tel yeniden ilk biçimindedir. $t = 1$'de bu biçimin orta noktası etrafında döndürülmüş hâlindedir: $u(x, 1) = -g(1 - x)$. Köşe şimdi $x = \frac34$'te, eksenin altındadır.
:::

$g$'nin köşesi, yarısı kadar güçlü iki köşeye ayrılır ve bunlar $1$ hızıyla birbirinden uzaklaşır. Aralarında eğim, $4$ ile $-\frac43$'ün ortalaması olan $\frac43$'tür. Bu, @fig:pwv-opening içindeki ortadaki doğru parçasıdır. Bir köşe bir uca ulaşınca geri döner.

$\frac{2L}{c}$ periyodu, her biçim ve çekişin her gücü için aynıdır. Demek ki telin tek bir perdesi vardır ve $g$ biçimi yalnızca tonun rengini belirler. Bölüm 7 $u$'yu, $m = 1, 2, \dots$ ile $\sin \frac{m\pi x}{L} \cos \frac{m\pi ct}{L}$ duran dalgalarının bir toplamı olarak yazar ve bunların güçlerini $g$'den bulur.

::: check chk:pwv-reflection
1. $[0, \infty)$ üzerinde $g(x) = \sin x$, $h(x) = \cos x$, @eq:pwv-corner koşullarının hangisini bozar? Neden $C^2$ sınıfından hiçbir çözüm var olamaz?
2. @ex:pwv-plucked içinde $u(\frac14, \frac18)$'i bulun.
3. $L$ uzunluğundaki bir tel için $g = 0$'dır. Her $h$ başlangıç hızı için $u(\cdot, t) = 0$ olan bir $t > 0$ anı bulun.
:::
