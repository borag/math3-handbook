---
title: "Tüpler ve Hartogs bölgeleri"
source: content/N15-several-complex-variables/04-pseudoconvexity/08-plsh-tubes.md
source_hash: "1af25388"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{C}^n$'deki iki küme ailesi için sözde dışbükeylik, $\mathbb{R}^n$'de ya da boyutu bir eksik olan bir uzayda bir koşula dönüşür.

::: definition def:plsh-tube (Tüp bölge) {lean="none: not in Mathlib"}
$\omega \subseteq \mathbb{R}^n$ açık olsun. $\omega$ üzerindeki **tüp bölge** (tube domain) şudur:
$$ T_\omega = \{ z \in \mathbb{C}^n : \operatorname{Re} z \in \omega \} , \qquad \operatorname{Re} z = (\operatorname{Re} z_1, \ldots, \operatorname{Re} z_n) . $$ {#eq:plsh-tube}
:::

::: theorem thm:plsh-tube (Sözde dışbükey tüpler) {lean="none: not in Mathlib"}
$\omega \subseteq \mathbb{R}^n$ açık, bağlantılı ve boş olmayan bir küme olsun. Şu ifadeler denktir.

1. $\omega$ dışbükeydir.
2. $T_\omega$ bir holomorfluk bölgesidir.
3. $T_\omega$ sözde dışbükeydir.
:::

::: proof
$\omega$ dışbükeyse $T_\omega$ dışbükeydir ve (2), @prop:dhol-operations önermesinin 1. maddesinden çıkar. @thm:plsh-holomorphy gereğince (2), (3)'ü gerektirir.

**(3), (1)'i gerektirir.** $\omega \ne \mathbb{R}^n$ olsun. $T_\omega$'nın tümleyeni, $\operatorname{Re} z \notin \omega$ olan bütün $z$'lerin kümesidir. Demek ki $d_{T_\omega}(z)$, $\operatorname{Re} z$'nin $\mathbb{R}^n \setminus \omega$'ya $d_\omega(\operatorname{Re} z)$ uzaklığıdır. $\omega$ üzerinde $u = -\log d_\omega$ olsun.

*$u$ fonksiyonu $\omega$'daki her doğru parçası üzerinde dışbükeydir.* $x, y \in \omega$, $\omega$'daki bir doğru parçasının uçları olsun. @thm:plsh-pseudoconvex gereğince $v(\sigma + i\tau) = u(x + \sigma (y - x))$ fonksiyonu $0 \le \sigma \le 1$ şeridinin yakınında alt harmoniktir ve süreklidir. $\ell$, $\sigma$'nın, $\sigma = 0$ ve $\sigma = 1$'de $\ell = v$ olan afin fonksiyonu olsun. Bir yerde $v > \ell$ ise, $v - \ell$'nin şeritte, $0 < \sigma < 1$ olan bir noktada, pozitif bir maksimumu vardır. Maksimum ilkesi gereğince $v - \ell$, $0 < \sigma < 1$ için sabittir. Bu yanlıştır, çünkü uçlarda 0'a yaklaşır. Demek ki $v \le \ell$'dir. Bunu doğru parçasının her parçası için yapabiliriz.

*Uçları $\omega$'da olan her doğru parçası $\omega$'nın içindedir.* $S$, doğru parçası $\omega$'nın içinde olan bütün $(x, y) \in \omega \times \omega$'ların kümesi olsun. $(x, x)$ ikililerini içerir. Açıktır, çünkü bir doğru parçası kompakttır. $(x_k, y_k) \in S$, $(x, y) \in \omega \times \omega$'ya yaklaşsın. İlk kısım gereğince $x_k$'den $y_k$'ye giden doğru parçası üzerinde $u \le \max(u(x_k), u(y_k))$'dir ve bu sayılar en çok belli bir $M$'dir. Demek ki bu doğru parçalarının bütün noktalarının $\mathbb{R}^n \setminus \omega$'ya uzaklığı en az $e^{-M}$'dir. Bu limite geçer ve bu yüzden $(x, y) \in S$'dir. Bu yüzden $S$, bağlantılı $\omega \times \omega$ kümesi içinde açık ve kapalıdır ve $S = \omega \times \omega$'dır.
:::

İkinci adım gereklidir: $\omega$ dışbükey olmadığı halde bir fonksiyon $\omega$'daki her doğru parçası üzerinde dışbükey olabilir.

::: example ex:plsh-annulus-tube (Bir dairesel halka üzerindeki tüp)
$\omega = \{ x \in \mathbb{R}^2 : 1 < \lvert x \rvert < 2 \}$ olsun. $T_\omega$ tüpü sözde dışbükey değildir. Bunu şu disklerle görebiliriz:
$$ \varphi_t(\zeta) = \Bigl( \frac32 - t^2 - t^2 \zeta^2 , \ \frac32 t \zeta \Bigr) , \qquad 0 \le t \le 1 . $$ {#eq:plsh-tube-discs}
$\zeta = e^{i\theta}$ ve $c = t \cos\theta$ için gerçek kısım $x = (\frac32 - 2c^2, \frac32 c)$'dir; burada $\lvert x \rvert^2 = \frac94 - \frac{15}{4} c^2 + 4 c^4$ ve $0 \le c^2 \le 1$'dir. Bu değer $\frac{351}{256} \approx 1.371$ ($c^2 = \frac{15}{32}$'de) ile $\frac52$ ($c^2 = 1$'de) arasındadır. Demek ki bütün sınır çemberleri $T_\omega$'nın içinde, bir parabol yayı üzerindeki tüptedir. $\varphi_0$ diski $(\frac32, 0) \in T_\omega$ noktasıdır. Ama, @fig:plsh-tube içinde gördüğümüz gibi, $\varphi_1(0) = (\frac12, 0)$ merkezi $T_\omega$'da değildir.
:::

::: figure fig:plsh-tube {fig=n15-plsh-tube width=0.65}
Gerçek kısımlar düzleminde $\omega$ dairesel halkası. Eğri, $\varphi_1$'in sınır çemberinin görüntüsüdür: bir parabol yayı. Boyalı bölge $\varphi_1$ diskinin görüntüsüdür. Disklerin merkezleri $(\frac32, 0)$'dan $(\frac12, 0)$'a hareket eder ve $\omega$'dan çıkar.
:::

## Hartogs bölgeleri

::: definition def:plsh-hartogs-domain (Bir fonksiyonun Hartogs bölgesi) {lean="none: not in Mathlib"}
$G \subseteq \mathbb{C}^n$ açık ve $v \colon G \to [-\infty, \infty)$ üstten yarı sürekli olsun. $v$ ile verilen **fonksiyonun Hartogs bölgesi** (Hartogs domain of the function) şudur:
$$ G_v = \{ (z, w) \in G \times \mathbb{C} : \lvert w \rvert < e^{-v(z)} \} , \qquad e^{\infty} = \infty . $$ {#eq:plsh-hartogs-domain}
:::

$G_v$ kümesi açıktır, çünkü $v$ üstten yarı süreklidir. Her $z \in G$ üzerinde merkezi 0 olan bir diski, $v = -\infty$ olan yerde ise bütün bir düzlemi vardır.

::: proposition prop:plsh-hartogs-domain (Sözde dışbükey Hartogs bölgeleri) {lean="none: not in Mathlib"}
$G_v$ kümesi, ancak ve ancak $G$ sözde dışbükeyse ve $v \in \operatorname{PSH}(G)$ ise sözde dışbükeydir.
:::

::: proof
**$G$ ve $v$'den $G_v$'ye.** $p$, @def:plsh-pseudoconvex tanımındaki gibi $G$'nin bir tüketme fonksiyonuysa $p(z) + \lvert w \rvert^2$, $G \times \mathbb{C}$ için bir tüketme fonksiyonudur. $v(z) + \log \lvert w \rvert$ fonksiyonu $G \times \mathbb{C}$ üzerinde çoklu alt harmoniktir ve negatif olduğu küme tam olarak $G_v$'dir. @prop:plsh-operations önermesinin 5. maddesini kullanın.

**$G_v$'den $G$ ve $v$'ye.** $G$ kümesi, $G_v$'nin $\mathbb{C}^n$ üzerindeki $z \mapsto (z, 0)$ holomorf dönüşümü altındaki ters görüntüsüdür. @prop:plsh-operations önermesinin 4. maddesi gereğince sözde dışbükeydir. $a \in G$ ve $b \in \mathbb{C}^n$, $\lvert \zeta \rvert \le 1$ için $a + \zeta b \in G$ olacak biçimde verilsin. @eq:plsh-regular gereğince çember üzerinde, azalarak $v(a + e^{i\theta} b)$'ye giden sürekli $h_k$ fonksiyonları vardır. @cor:sw-trigonometric gereğince $h_k < g_k < h_k + \frac1k$ olan gerçek bir $g_k$ trigonometrik polinomu vardır. @thm:plsh-pseudoconvex teoreminin ispatındaki gibi, $f(0) \in \mathbb{R}$ olan bir $f$ polinomuyla $g_k(\theta) = \operatorname{Re} f(e^{i\theta})$ olsun.
$$ \varphi_t(\zeta) = (a + \zeta b , \ t \, e^{-f(\zeta)}) , \qquad 0 \le t \le 1 , $$
disklerinin sınırları $G_v$'nin içindedir, çünkü $e^{-g_k(\theta)} < e^{-v(a + e^{i\theta} b)}$'dir ve $\varphi_0(\overline\Delta) \subset G_v$'dir. Süreklilik ilkesi gereğince $\varphi_1(0) \in G_v$'dir. Bu, $v(a) < f(0)$ demektir ve $f(0)$, $g_k$'nin ortalamasıdır. $k \to \infty$ iken $g_k$'lerin ortalamaları, monoton yakınsaklık gereğince, $v$'nin ortalamasına yaklaşır. Bu, @eq:plsh-psh-mean eşitsizliğidir.
:::

Örneğin $B_2$ yuvarı, $G = \Delta$ ve $v(z) = -\frac12 \log(1 - \lvert z \rvert^2)$ için $G_v$'dir. Koordinatların yerleri değiştirildiğinde Hartogs üçgeninde $G = \Delta \setminus \{0\}$ ve $v(w) = -\log \lvert w \rvert$'dir; bu fonksiyon harmoniktir.

::: check chk:plsh-tubes
1. Hangi $\omega \subset \mathbb{R}$ aralıkları için $T_\omega$ sözde dışbükeydir? $\mathbb{C}$'deki açık kümeler için olan sonuçla karşılaştırın.
2. @thm:plsh-tube içinde $\omega$'nın bağlantılı olduğu koşulunu atın. Sözde dışbükey bir tüp o zaman her zaman dışbükey midir?
3. $\alpha \in \mathbb{R}$ olsun. $\{ (z, w) : 0 < \lvert z \rvert < 1, \ \lvert w \rvert < \lvert z \rvert^{\alpha} \}$ sözde dışbükey midir? Hangi $\alpha$'lar için, $v$ çoklu alt harmonik kalacak biçimde $G$'ye 0 noktasını ekleyebilir ve bir $v(0)$ değeri seçebiliriz?
:::
