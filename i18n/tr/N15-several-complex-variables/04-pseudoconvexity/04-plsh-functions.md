---
title: "Çoklu alt harmonik fonksiyonlar"
source: content/N15-several-complex-variables/04-pseudoconvexity/04-plsh-functions.md
source_hash: "af25d790"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ üzerindeki gerçek bir fonksiyon, her doğru üzerinde dışbükeyse dışbükeydir. Şimdi doğruların yerine karmaşık doğruları, dışbükey fonksiyonların yerine alt harmonik fonksiyonları koyuyoruz.

::: definition def:plsh-psh (Çoklu alt harmonik fonksiyon) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık olsun. Bir $v \colon \Omega \to [-\infty, \infty)$ fonksiyonu üstten yarı sürekliyse ve her $a \in \Omega$ ve $w \in \mathbb{C}^n$ için
$$ \tau \mapsto v(a + \tau w) \qquad \text{şu açık küme üzerinde: } \{ \tau \in \mathbb{C} : a + \tau w \in \Omega \} $$ {#eq:plsh-line-function}
fonksiyonu alt harmonikse $v$'ye $\Omega$ üzerinde bir **çoklu alt harmonik fonksiyon** (plurisubharmonic function) denir. Bu fonksiyonların kümesi $\operatorname{PSH}(\Omega)$'dır. Gerçek bir $v$ fonksiyonu, $v$ ve $-v$ çoklu alt harmonikse *çoklu harmoniktir*.
:::

Kısım 4.2'deki gibi, $-\infty$ fonksiyonuna $\Omega$ üzerinde ya da $\Omega$'nın bazı bileşenleri üzerinde izin vardır. $n = 1$ için çoklu alt harmonik fonksiyonlar alt harmonik fonksiyonlardır, çünkü $w \ne 0$ için $\tau \mapsto a + \tau w$, bir dönme, bir homoteti ve bir ötelemenin bileşkesidir.

@prop:plsh-subharmonic önermesinin 2. maddesi gereğince, üstten yarı sürekli bir $v$, ancak ve ancak, $\lvert \tau \rvert \le 1$ için $a + \tau w \in \Omega$ olan her $a \in \Omega$ ve $w \in \mathbb{C}^n$ için
$$ v(a) \le \frac{1}{2\pi} \int_0^{2\pi} v(a + e^{i\theta} w) \, d\theta $$ {#eq:plsh-psh-mean}
ise çoklu alt harmoniktir. Bunun, her $a$ için bir $r_a > 0$ ile, $\lvert w \rvert \le r_a$ için geçerli olması yeter. Demek ki özellik yereldir.

## Levi formu

::: definition def:plsh-levi-form (Levi formu) {lean="none: not in Mathlib"}
$v$, bir $\Omega \subseteq \mathbb{C}^n$ açık kümesi üzerinde $C^2$ sınıfından gerçek bir fonksiyon olsun ve $v_{j \bar k} = \partial_j \bar\partial_k v$ yazın. $v$'nin $z \in \Omega$'daki **Levi formu** (Levi form) şudur:
$$ L_v(z; w) = \sum_{j, k = 1}^n v_{j \bar k}(z) \, w_j \bar w_k , \qquad w \in \mathbb{C}^n . $$ {#eq:plsh-levi-form}
:::

$v$ gerçek olduğundan $v_{k \bar j} = \overline{v_{j \bar k}}$'dir. Demek ki $(v_{j \bar k})$ matrisi Hermitseldir ve $L_v(z; w)$ bir gerçek sayıdır.

::: proposition prop:plsh-levi-form (Pürüzsüz fonksiyonlar için test) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık ve $v$, $\Omega$ üzerinde $C^2$ sınıfından gerçek bir fonksiyon olsun.

1. $v$ fonksiyonu, ancak ve ancak her $z \in \Omega$ ve $w \in \mathbb{C}^n$ için $L_v(z; w) \ge 0$ ise $\Omega$ üzerinde çoklu alt harmoniktir.
2. $D \subseteq \mathbb{C}^m$ açık ve $F \colon D \to \Omega$ holomorf olsun. O zaman şu geçerlidir:
$$ L_{v \circ F}(z; w) = L_v \bigl( F(z) ; F'(z) w \bigr) \qquad \text{şunlar için: } z \in D , \ w \in \mathbb{C}^m . $$ {#eq:plsh-levi-map}
3. $\chi$, $v$'nin değerlerini içeren bir aralık üzerinde $C^2$ sınıfından gerçek bir fonksiyon olsun. O zaman şu geçerlidir:
$$ L_{\chi \circ v}(z; w) = \chi'(v(z)) \, L_v(z; w) + \chi''(v(z)) \, \Bigl\lvert \sum_{j=1}^n \partial_j v(z) \, w_j \Bigr\rvert^2 . $$ {#eq:plsh-levi-chi}
:::

::: proof
*Madde 2.* $F_i$ fonksiyonları holomorftur, dolayısıyla $\bar\partial_k F_i = 0$ ve $\bar\partial_k \overline{F_i} = \overline{\partial_k F_i}$'dir. Zincir kuralı $\bar\partial_k (v \circ F) = \sum_l \bigl( (\bar\partial_l v) \circ F \bigr) \, \overline{\partial_k F_l}$ verir. $\overline{\partial_k F_l}$ çarpanı $\partial_j \overline{\partial_k F_l} = 0$'ı sağlar. Demek ki şu geçerlidir:
$$ \partial_j \bar\partial_k (v \circ F) = \sum_{i, l} (v_{i \bar l} \circ F) \, \partial_j F_i \, \overline{\partial_k F_l} . $$
$w_j \bar w_k$ ile çarpın ve toplamı alın.

*Madde 1.* $m = 1$ ile $F(\tau) = a + \tau w$ olsun. 2\. madde gereğince $\partial_\tau \bar\partial_\tau \, v(a + \tau w) = L_v(a + \tau w; w)$'dir. Şimdi @prop:plsh-subharmonic önermesinin 5. maddesini kullanın.

*Madde 3.* $\bar\partial_k (\chi \circ v) = \chi'(v) \, \bar\partial_k v$ ve $\partial_j \bar\partial_k (\chi \circ v) = \chi'(v) \, v_{j \bar k} + \chi''(v) \, \partial_j v \, \bar\partial_k v$'dir. $v$ gerçek olduğundan $\bar\partial_k v = \overline{\partial_k v}$'dir.
:::

Her $z \in \Omega$ ve her $w \ne 0$ için $L_v(z; w) > 0$ ise $v$'ye *kesin çoklu alt harmonik* deriz. $L(z; w) = \lvert w \rvert^2$ ile $\lvert z \rvert^2 = \sum z_j \bar z_j$ bir örnektir.

::: example ex:plsh-levi (Dört noktada bir Levi formu)
$\mathbb{C}^2$ üzerinde $v(z, w) = \lvert z \rvert^2 - \lvert w \rvert^2 + \lvert zw \rvert^2$ olsun. Levi formunun matrisi şudur:
$$ \begin{pmatrix} v_{z \bar z} & v_{z \bar w} \\ v_{w \bar z} & v_{w \bar w} \end{pmatrix} = \begin{pmatrix} 1 + \lvert w \rvert^2 & \bar z w \\ z \bar w & \lvert z \rvert^2 - 1 \end{pmatrix} , \qquad \det = \lvert z \rvert^2 - \lvert w \rvert^2 - 1 . $$ {#eq:plsh-matrix}
$(0, 0)$'da matris, elemanları $1$ ve $-1$ olan bir köşegen matristir, dolayısıyla form iki işareti de alır. $(1, 0)$'da elemanlar $1$ ve $0$'dır ve form $\ge 0$'dır, ama pozitif tanımlı değildir. $(2, 0)$'da $1$ ve $3$'tür. $(1, 1)$'de determinant $-1$'dir ve iki işaret yeniden ortaya çıkar. İlk eleman pozitiftir, dolayısıyla form, ancak ve ancak determinantın $\ge 0$ olduğu yerde $\ge 0$'dır. Bu yüzden $v$, $\lvert z \rvert^2 > 1 + \lvert w \rvert^2$ açık kümesi üzerinde çoklu alt harmoniktir ve orada kesin çoklu alt harmoniktir.
:::

`examples/N15/levi/` içindeki program, polinomların Levi formlarını kesin türevlerle bulur. Form için olan fonksiyon şudur:

```go file=examples/N15/levi/levi.go region=form
// Form gives the Levi form of v at the point (z, w) for the vector (s, t).
func Form(v Poly, z, w, s, t complex128) float64 {
    a := v.D(Z).D(ZBar).Eval(z, w)
    b := v.D(Z).D(WBar).Eval(z, w)
    d := v.D(W).D(WBar).Eval(z, w)
    mixed := 2 * real(b*s*cmplx.Conj(t))
    return real(a)*abs2(s) + mixed + real(d)*abs2(t)
}
```

## Kurallar

::: proposition prop:plsh-calculus (Çoklu alt harmonik fonksiyonlar için kurallar) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık olsun.

1. *Toplamlar ve maksimumlar.* $v_1, v_2 \in \operatorname{PSH}(\Omega)$ ve $c > 0$ ise $v_1 + v_2$, $c v_1$ ve $\max(v_1, v_2)$, $\operatorname{PSH}(\Omega)$'dadır.
2. *Limitler ve supremumlar.* $v_k \in \operatorname{PSH}(\Omega)$ ve $v_1 \ge v_2 \ge \cdots$ ise $\lim v_k \in \operatorname{PSH}(\Omega)$'dır. $(v_\alpha)$, $\operatorname{PSH}(\Omega)$'da boş olmayan bir aile olsun. $v = \sup_\alpha v_\alpha$, $v < \infty$ ile üstten yarı sürekliyse $v \in \operatorname{PSH}(\Omega)$'dır.
3. *Dışbükey fonksiyonlar.* $T \in (-\infty, \infty]$ olsun ve $\chi \colon (-\infty, T) \to \mathbb{R}$, $\chi(-\infty) = \lim_{t \to -\infty} \chi(t)$ ile, dışbükey ve artan olsun. $v \in \operatorname{PSH}(\Omega)$ ve $v < T$ ise $\chi \circ v \in \operatorname{PSH}(\Omega)$'dır.
4. *Yumuşatılmış fonksiyonlar.* $v \in \operatorname{PSH}(\Omega)$ olsun. $\Omega$'nın her $C$ bileşeni üzerinde ya $v = -\infty$'dur ya da $v$, $C$'nin her kompakt altkümesi üzerinde integrallenebilirdir. Her bileşen için ikinci durumun geçerli olduğunu varsayın. $\kappa$, $\mathbb{C}^n$ üzerinde yalnızca $\lvert z \rvert$'ye bağlı bir yumuşatıcı olsun ve $\Omega_\varepsilon$, yarıçapı $\varepsilon$ olan kapalı yuvarı $\Omega$'nın içinde olan bütün $z$'lerin kümesi olsun. O zaman
$$ v_\varepsilon(z) = \int_{\lvert \zeta \rvert \le 1} v(z + \varepsilon \zeta) \, \kappa(\zeta) \, d\lambda(\zeta) , \qquad z \in \Omega_\varepsilon , $$ {#eq:plsh-psh-mollified}
$\Omega_\varepsilon$ üzerinde çoklu alt harmoniktir ve $C^\infty$ sınıfındandır. Her noktada, $\varepsilon$ azalarak 0'a giderken $v_\varepsilon(z)$ değerleri azalarak $v(z)$'ye gider.
5. *Holomorf dönüşümler.* $D \subseteq \mathbb{C}^m$ açık ve $F \colon D \to \Omega$ holomorf olsun. $v \in \operatorname{PSH}(\Omega)$ ise $v \circ F \in \operatorname{PSH}(D)$'dir.
6. *Maksimum ilkesi.* $v \in \operatorname{PSH}(\Omega)$ olsun. $\Omega$ bağlantılıysa ve $v$ bir en büyük değer alıyorsa $v$ sabittir. $\Omega$ sınırlıysa, $m \in \mathbb{R}$ ise ve her $p \in \partial\Omega$ için $\limsup_{z \to p} v(z) \le m$ ise $\Omega$ üzerinde $v \le m$'dir.
:::

::: proof
@eq:plsh-psh-mean eşitsizliğini kullanırız. Bütün ortalamalar $[-\infty, \infty)$'da vardır, çünkü fonksiyonlar çemberler üzerinde üstten sınırlıdır.

*Madde 1.* Değerleri $[-\infty, \infty)$'da olan, üstten yarı sürekli iki fonksiyonun toplamı üstten yarı süreklidir, maksimumu da öyledir. @eq:plsh-psh-mean eşitsizliği toplamlar için ve $c v_1$ için geçerlidir. $v_1(a) \ge v_2(a)$ ise $a$'daki maksimum $v_1(a)$'dır. Bu, $v_1$'in ortalamasını, dolayısıyla maksimumun ortalamasını aşmaz.

*Madde 2.* $v = \lim v_k = \inf v_k$ olsun. O zaman $\{ v < c \}$, $\{ v_k < c \}$ açık kümelerinin birleşimidir. $v_k$ için olan eşitsizlik, çember üzerinde hemen hemen her yerde tanımlı olan $v_1 - v_k \ge 0$ fonksiyonları için @thm:mct-monotone gereğince limite geçer. ($v_1$'in ortalaması $-\infty$ ise $v_1(a) = -\infty$'dur ve ispatlanacak bir şey yoktur.) Supremum için, $v_\alpha(a)$, $v_\alpha$'nın ortalamasını, dolayısıyla $v$'nin ortalamasını aşmaz. $\alpha$ üzerinden supremumu alın.

*Madde 3.* $\chi$ fonksiyonu $[-\infty, T)$ üzerinde sürekli ve artandır, dolayısıyla $\chi \circ v$ üstten yarı süreklidir. $v(a) = -\infty$ ise $\chi(v(a))$, $\chi$'nin infimumudur ve eşitsizlik geçerlidir. $t_0 = v(a) \in \mathbb{R}$ olsun. @lem:mvt-three-chords gereğince $\chi$'nin kirişlerinin eğimleri artar. Demek ki $t_0$'ın solundaki ve sağındaki eğimlerin arasında, her $t < T$ için $\chi(t) \ge \chi(t_0) + s (t - t_0)$ olan bir $s$ sayısı vardır ve $\chi$ artan olduğundan $s \ge 0$'dır. $s > 0$ için bu, $t = -\infty$ için de geçerlidir, çünkü sağ taraf $-\infty$'dur. $s = 0$ için sağ tarafı $\chi(t_0)$ olarak okuruz. $t = v(a + e^{i\theta} w)$ koyun ve $\theta$ üzerinden ortalamayı alın. $v$'nin ortalaması en az $t_0$'dır, dolayısıyla $\chi \circ v$'nin ortalaması en az $\chi(t_0)$'dır.

*Madde 4.* $b \in \Omega$ olsun ve $b$'nin çevresindeki, yarıçapı $R$ olan kapalı yuvar $\Omega$'nın içinde olsun. Her $\theta$ için $\zeta \mapsto e^{i\theta} \zeta$ dönüşümü hacmi ve $B_n$ birim yuvarını korur. Demek ki şu geçerlidir:
$$ \int_{B_n} v(b + R \zeta) \, d\lambda(\zeta) = \int_{B_n} \Bigl( \frac{1}{2\pi} \int_0^{2\pi} v(b + R e^{i\theta} \zeta) \, d\theta \Bigr) d\lambda(\zeta) \ge v(b) \, \lambda(B_n) . $$ {#eq:plsh-ball-mean}
Tonelli teoremi uygulanabilir, çünkü $v$ yuvar üzerinde üstten sınırlıdır. Bu, @eq:plsh-area-mean eşitsizliğinin benzeridir. İlk iddianın geri kalanı, disklerin yerine yuvarlarla, @prop:plsh-subharmonic önermesinin 4. maddesindeki gibi çıkar.

$\kappa(e^{i\theta} \zeta) = \kappa(\zeta)$ olduğundan aynı adım şunu verir:
$$ v_\varepsilon(z) = \int_{\lvert \zeta \rvert \le 1} \Bigl( \frac{1}{2\pi} \int_0^{2\pi} v(z + \varepsilon e^{i\theta} \zeta) \, d\theta \Bigr) \kappa(\zeta) \, d\lambda(\zeta) . $$
İçteki ortalama, $\tau \mapsto v(z + \tau \zeta)$ fonksiyonunun yarıçapı $\varepsilon$ olan çember ortalamasıdır. @prop:plsh-subharmonic önermesinin 3. maddesi gereğince, $\varepsilon \to 0$ iken azalarak $v(z)$'ye gider. Monoton yakınsaklık yukarıdan $v_\varepsilon(z) \to v(z)$ verir. Tek değişkendeki gibi, $v_\varepsilon$, $v(\omega) \, \varepsilon^{-2n} \kappa \bigl( \frac{\omega - z}{\varepsilon} \bigr)$'un integralidir, dolayısıyla $C^\infty$ sınıfındandır. $v_\varepsilon$ için @eq:plsh-psh-mean eşitsizliği, $v$ için olandan Fubini teoremiyle çıkar.

*Madde 5.* $v \circ F$ fonksiyonu üstten yarı süreklidir. İddia yereldir, bu yüzden $D$ bir $a$ noktasının çevresinde küçük bir yuvar olsun ve $\Omega$, $F(a)$'nın çevresinde, her küçük $\varepsilon$ için $F(D) \subseteq \Omega_\varepsilon$ olan bir yuvar olsun. $v = -\infty$ için iddia aşikârdır. Değilse $v_\varepsilon \circ F$ fonksiyonları @prop:plsh-levi-form önermesinin 1. ve 2. maddesi gereğince çoklu alt harmoniktir. Azalarak $v \circ F$'ye giderler ve 2. madde uygulanır.

*Madde 6.* $m = \max v$ ve $m \ne -\infty$ olsun. $\{ v = m \}$ kümesi $\Omega$ içinde kapalıdır. Bu küme $a$'yı içeriyorsa ve $\Omega$, $a$'nın çevresindeki yarıçapı $r$ olan yuvarı içeriyorsa, @prop:plsh-subharmonic önermesinin 1. maddesi gereğince $\lvert w \rvert = 1$ olan her $\{ a + \tau w : \lvert \tau \rvert < r \}$ diski üzerinde $v = m$'dir. Demek ki küme açıktır. İkinci iddia $n = 1$ için olduğu gibi çıkar.
:::

::: example ex:plsh-standard (Sık sık kullandığımız fonksiyonlar)
*Logaritmalar.* $f \in \mathcal{O}(\Omega)$ olsun. Bir karmaşık doğru üzerinde $f$, $\tau$'ya göre holomorftur, dolayısıyla @ex:plsh-log gereğince $\log \lvert f \rvert$ çoklu alt harmoniktir. Özel olarak $\max(\log \lvert z \rvert, \log \lvert w \rvert)$, $\mathbb{C}^2$ üzerinde çoklu alt harmoniktir. Negatif olduğu küme tam olarak $\Delta^2$'dir.

*Toplamların logaritmaları.* $\mathbb{C}^m \setminus \{0\}$ üzerinde $u(\zeta) = \log \lvert \zeta \rvert^2$ olsun. $\chi = \log$ ve $v = \lvert \zeta \rvert^2$ ile @eq:plsh-levi-chi gereğince şu geçerlidir:
$$ L_u(\zeta; w) = \frac{\lvert w \rvert^2}{\lvert \zeta \rvert^2} - \frac{\lvert \langle w, \zeta \rangle \rvert^2}{\lvert \zeta \rvert^4} \ge 0 . $$ {#eq:plsh-log-norm}
Bu, Cauchy-Schwarz eşitsizliğidir ve form, ancak ve ancak $w$, $\zeta$'nın bir katıysa 0'dır. $u(0) = -\infty$ ile $u$ fonksiyonu $\mathbb{C}^m$ üzerinde çoklu alt harmoniktir. Demek ki 5. madde gereğince $f_1, \ldots, f_m \in \mathcal{O}(\Omega)$ için $\log(\lvert f_1 \rvert^2 + \cdots + \lvert f_m \rvert^2) \in \operatorname{PSH}(\Omega)$'dır.

*Yuvar.* $B_n$ üzerinde $u(z) = -\log(1 - \lvert z \rvert^2)$ olsun. $\chi(t) = -\log(1 - t)$ fonksiyonu $t < 1$ için dışbükey ve artandır ve şu geçerlidir:
$$ L_u(z; w) = \frac{\lvert w \rvert^2}{1 - \lvert z \rvert^2} + \frac{\lvert \langle w, z \rangle \rvert^2}{(1 - \lvert z \rvert^2)^2} . $$ {#eq:plsh-ball}
Demek ki $u$ kesin çoklu alt harmoniktir ve sınırda $\infty$'a yaklaşır.
:::

::: example ex:plsh-powers (Normun kuvvetleri)
$a \in \mathbb{R}$, $a \ne 0$ olsun. $z \ne 0$ için, $u = \log \lvert z \rvert^2$ ve $\chi(t) = e^{at/2}$ ile $\lvert z \rvert^a = \chi(u)$'dur.

$a > 0$ için $\chi$ fonksiyonu, $\chi(-\infty) = 0$ ile, dışbükey ve artandır. Demek ki $\lvert z \rvert^a$, 3. madde gereğince $\mathbb{C}^n$ üzerinde çoklu alt harmoniktir.

$a < 0$ için $\chi$ fonksiyonu dışbükey ve azalandır. $n = 1$ ise $u$, $\mathbb{C} \setminus \{0\}$ üzerinde harmoniktir. @eq:plsh-levi-chi içindeki terimlerden yalnızca ikincisi kalır ve pozitiftir. Demek ki $\frac{1}{\lvert z \rvert}$ orada alt harmoniktir. $n \ge 2$ için $\langle w, z \rangle = 0$ olan bir $w \ne 0$ alın. O zaman ikinci terim 0'dır ve form $\frac a2 \lvert z \rvert^{a - 2} \lvert w \rvert^2 < 0$'dır. Demek ki $n \ge 2$ için $\frac{1}{\lvert z \rvert}$, $\mathbb{C}^n \setminus \{0\}$'ın hiçbir noktasının yakınında çoklu alt harmonik değildir.
:::

## Yapıştırma

::: lemma lem:plsh-glue (Yapıştırma) {lean="none: not in Mathlib"}
$\Omega' \subseteq \Omega \subseteq \mathbb{C}^n$ açık kümeler, $v_2 \in \operatorname{PSH}(\Omega)$ ve $v_1 \in \operatorname{PSH}(\Omega')$ olsun. Şunu varsayın:
$$ \limsup_{\Omega' \ni z \to p} v_1(z) \le v_2(p) \qquad \text{şunların her biri için: } p \in \Omega \cap \partial\Omega' . $$ {#eq:plsh-glue}
O zaman
$$ v = \max(v_1, v_2) \text{, şu küme üzerinde: } \Omega' , \qquad v = v_2 \text{, şu küme üzerinde: } \Omega \setminus \Omega' $$
ile verilen fonksiyon $\Omega$ üzerinde çoklu alt harmoniktir.
:::

::: proof
$\Omega'$ üzerinde ve $\Omega \setminus \Omega'$'nın içi üzerinde gösterilecek bir şey yoktur, çünkü özellik yereldir. $p \in \Omega \cap \partial\Omega'$ olsun. O zaman $v(p) = v_2(p)$'dir ve @eq:plsh-glue gereğince $v$'nin $p$'deki üst limiti en çok $v_2(p)$'dir. Demek ki $v$ üstten yarı süreklidir. Her küçük $w$ için $v(p) = v_2(p)$ değeri, $v_2$'nin $p + e^{i\theta} w$ çemberi üzerindeki ortalamasını aşmaz. $\Omega$ üzerinde $v \ge v_2$ olduğundan $v$'nin ortalamasını da aşmaz.
:::

@fig:plsh-glue içinde bir fonksiyondan ötekine geçiş $\Omega'$'nın içinde olur.

::: figure fig:plsh-glue {fig=n15-plsh-glue width=0.8}
$\mathbb{C}$ üzerindeki $v_2(z) = \lvert z \rvert^2 - 1$ ve $\lvert z \rvert < \frac45$ diski üzerindeki $v_1(z) = \frac15 \operatorname{Re} z - \frac35$ için gerçek eksen üzerindeki değerler. Kalın çizgi yapıştırılmış fonksiyondur. Aralığın uçlarında $v_1$, $v_2$'nin altındadır.
:::

::: check chk:plsh-functions
1. Bunlardan hangileri $\mathbb{C}^2$ üzerinde çoklu alt harmoniktir: $\operatorname{Re}(zw)$, $\lvert z \rvert^2 - \lvert w \rvert^2$, $\lvert zw \rvert$, $\log \lvert z \rvert + \log \lvert w \rvert$?
2. $\mathbb{C}^2$ üzerinde $\lvert z + w \rvert^2$'nin Levi formunu bulun. Hangi vektörler için 0'dır?
3. $\lvert z \rvert < 1$ diski üzerinde $v_1 = 0$ ve $\mathbb{C}$ üzerinde $v_2 = -1$ olsun. @lem:plsh-glue neden uygulanamaz? Lemmadaki $v$ fonksiyonu alt harmonik midir?
:::
