---
title: Taban değişimi
source: content/F14-monoidal-categories/07-enriched-categories/04-enrc-base.md
source_hash: "c9ec9132"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yolculukların ne kadar sürdüğünü unutsanız da kasaba size nereye gidebileceğinizi yine söyler. Böylece $[0, \infty]$ üzerinde bir uzay, doğruluk değerleri üzerinde bir kategori olur. İki taban arasındaki hangi dönüşümler zenginleştirilmiş kategorileri zenginleştirilmiş kategorilere dönüştürür?

$F \colon \mathcal{V} \to \mathcal{W}$ bir funktör olsun. $F$'yi bir $\mathcal{A}$ $\mathcal{V}$-kategorisinin her hom nesnesine uygulayabiliriz. O zaman $F(M)$, $F(\mathcal{A}(b, c) \otimes \mathcal{A}(a, b))$'den başlar, ama $\mathcal{W}$ içinde bileşke almak için $F(\mathcal{A}(b, c)) \otimes F(\mathcal{A}(a, b))$'den başlamalıyız. Bir gevşek monoidal funktörde (@def:mcc-monoidal-functor) eksik olan $\varphi$ oku vardır ve bu ok doğru yöndedir (@fig:enrc-base).

::: definition def:enrc-change (Zenginleştirme değişimi)
$(F, \varphi, \varphi_0) \colon \mathcal{V} \to \mathcal{W}$ bir gevşek monoidal funktör, $\mathcal{A}$ da bir $\mathcal{V}$-kategorisi olsun. $\mathcal{A}$'nın $F$ boyunca **zenginleştirme değişimi** (change of enrichment), nesneleri $\mathcal{A}$'nın nesneleri, hom nesneleri $F(\mathcal{A}(a, b))$, bileşkesi $F(M) \circ \varphi$ ve birimleri $F(j_a) \circ \varphi_0$ olan $F_* \mathcal{A}$ $\mathcal{W}$-kategorisidir.
:::

::: figure fig:enrc-base {fig=f14-enrc-base width=0.95}
Taban değişimi. $F$ funktörü, $\mathcal{A}$'nın üst satırdaki bileşkesini sağ alttaki oka taşır. Alt satırın bileşkesi yeni bileşkedir. Sağda aynısı, $9$, $16$ ve $25$ uzaklıklarıyla, $[0, \infty]$ üzerindeki karekök için.
:::

::: theorem thm:enrc-change (Taban değişimi)
$(F, \varphi, \varphi_0) \colon \mathcal{V} \to \mathcal{W}$, monoidal kategoriler arasında bir gevşek monoidal funktör olsun. O zaman her $\mathcal{A}$ $\mathcal{V}$-kategorisi için $F_* \mathcal{A}$ bir $\mathcal{W}$-kategorisidir. Bir $H$ $\mathcal{V}$-funktörü, morfizmaları $F(H_{a, b})$ olan $F_* H$ $\mathcal{W}$-funktörünü, bir $\theta$ $\mathcal{V}$-doğal dönüşümü de bileşenleri $F(\theta_a) \circ \varphi_0$ olan $\mathcal{W}$-doğal dönüşümü verir. @prop:enrc-two-category içindeki bütün bileşkeler ve birimler korunur, dolayısıyla yerel olarak küçük $\mathcal{V}$ ve $\mathcal{W}$ için $F_*$, küçük $\mathcal{V}$-kategorilerinden küçük $\mathcal{W}$-kategorilerine bir 2-funktördür.
:::

::: proof
$\mathcal{V}$ içindeki $f \colon X \to \mathcal{A}(b, c)$ ve $g \colon Y \to \mathcal{A}(a, b)$ için, $\varphi$'nin doğallığı gereğince, $F_* \mathcal{A}$'nın nokta işlemi şudur:
$$ F(f) \cdot F(g) = F(M) \circ \varphi \circ (F(f) \otimes F(g)) = F(f \cdot g) \circ \varphi_{X, Y} , $$ {#eq:enrc-change-dot}
$f$, $g$, $h$, üç $A_3$, $A_2$, $A_1$ hom nesnesinin birim morfizmaları olsun. O zaman
$$ \begin{aligned} (F(f) \cdot F(g)) \cdot F(h) &= F((f \cdot g) \cdot h) \circ \varphi_{A_3 \otimes A_2, A_1} \circ (\varphi_{A_3, A_2} \otimes 1) , \\ F(f) \cdot (F(g) \cdot F(h)) &= F(f \cdot (g \cdot h)) \circ \varphi_{A_3, A_2 \otimes A_1} \circ (1 \otimes \varphi_{A_2, A_1}) . \end{aligned} $$
@eq:enrc-dot-laws ve $\varphi$'nin @eq:mnct-lax-assoc birleşme yasası gereğince bunlar eşittir. Birim için @eq:enrc-change-dot ve @eq:mnct-lax-unit içindeki birinci eşitlik $(F(j_b) \circ \varphi_0) \cdot F(g) = F(j_b \cdot g) \circ \varphi_{I, Y} \circ (\varphi_0 \otimes 1) = F(g)$ verir. Öbür yan, ikinci eşitlikle aynıdır. Demek ki $F_* \mathcal{A}$ bir $\mathcal{W}$-kategorisidir.

$H$ için @eq:enrc-change-dot gereğince $F(H(f)) \cdot F(H(g)) = F(H(f \cdot g)) \circ \varphi$ olur, dolayısıyla $F_* H$ bileşkeyi korur; $F(H(j_a)) \circ \varphi_0$ da yeni birimdir. $\theta \colon H \Rightarrow K$ için $\bar\theta_a = F(\theta_a) \circ \varphi_0$ alın. Birimlerdeki gibi, @eq:mnct-lax-unit $\bar\theta_b \cdot F(H_{a, b}) = F(\theta_b \cdot H_{a, b})$ ve $F(K_{a, b}) \cdot \bar\theta_a = F(K_{a, b} \cdot \theta_a)$ verir. $\theta$ için @eq:enrc-natural gereğince bunlar aynıdır. $K_{a, b}$ yerine $\kappa_a$ ile aynı hesap $\bar\kappa_a \cdot \bar\theta_a = F(\kappa_a \cdot \theta_a) \circ \varphi_0$ verir, dolayısıyla düşey bileşkeler korunur. Bir yatay bileşke, böyle iki ailenin nokta işlemidir, dolayısıyla o da korunur.
:::

İspatta hiçbir örgü geçmez ve $\varphi$'nin tersinir olması gerekmez. $F$ ve $G$ gevşek monoidal funktörleri için, @prop:mnct-compose formülleri gereğince $(G \circ F)_* = G_* \circ F_*$ olur.

::: example ex:enrc-changes (Bir uzaklığın iki değişimi)
1. *Ulaşılabilirlik.* $u < \infty$ için $R(u) = 1$ ve $R(\infty) = 0$ olsun. $u \ge v$ olmasından $R(u) \le R(v)$ çıkar ve $u + v$ ancak ve ancak $u$ ve $v$ sonlu ise sonludur. Demek ki $R$, doğruluk değerlerine giden bir güçlü monoidal funktördür. $R_* X$ içinde, $x$'ten $y$'ye gidilebiliyorsa $x \le y$ olur.
2. *Karekökler.* $u \mapsto \sqrt{u}$ fonksiyonu monotondur, $\sqrt{0} = 0$'dır ve $\varphi_{u, v}$, $\sqrt{u} + \sqrt{v} \ge \sqrt{u + v}$ eşitsizliğidir. Bu eşitsizlik geçerlidir, çünkü sol tarafın karesi $u + v + 2 \sqrt{u v}$'dir. Demek ki $d$ ile birlikte $\sqrt{d}$ de bir Lawvere metriğidir. $u \mapsto u^2$ karesi gevşek değildir: $u = v = 1$ için $2 \ge 4$ gerekirdi.
:::

## Altta yatan kategori

::: definition def:enrc-underlying (Altta yatan kategori)
$\mathcal{V}$ yerel olarak küçük olsun. Bir $\mathcal{A}$ $\mathcal{V}$-kategorisinin *altta yatan kategorisi* $\mathcal{A}_0$, onun @prop:mnct-points içindeki $\operatorname{Hom}(I, -) \colon \mathcal{V} \to \mathsf{Set}$ gevşek monoidal funktörü boyunca zenginleştirme değişimidir. Demek ki $\mathcal{A}_0(a, b)$, $f \cdot g$ bileşkesi ve $j_a$ birim morfizmalarıyla $I \to \mathcal{A}(a, b)$ morfizmalarının kümesidir.
:::

@thm:enrc-change gereğince bir $F$ $\mathcal{V}$-funktörünün altta yatan bir $F_0$ funktörü vardır. Bir $\mathcal{V}$-doğal dönüşüm, genel olarak daha çok koşulu olan bir $F_0 \Rightarrow G_0$ doğal dönüşümüdür, çünkü @eq:enrc-natural yalnızca $\mathcal{A}(a, b)$'nin noktalarından değil, bütününden söz eder. @exr:enrc-graded içinde noktalar yalnızca derecesi $1$ olan elemanlardır.

$\mathcal{V} = \mathsf{Vect}_K$ için bir $K \to \mathcal{A}(a, b)$ doğrusal dönüşümü bir vektördür. Demek ki $\mathcal{A}_0$'ın morfizmaları bütün vektörlerdir, ama onların toplamları ve skaler katları yoktur. Ne kadarı kaybolur?

::: proposition prop:enrc-underlying (Altta yatan kategori yapıyı unutur)
$s$, $K$ cisminin bir otomorfizması, $\mathcal{A}$ da bir $K$-doğrusal kategori olsun. $\mathcal{A}^s$'nin nesneleri, morfizmaları, toplamları ve bileşkesi aynı, skalerle çarpması ise yeni $c \bullet f = s(c) f$ olsun. O zaman $\mathcal{A}^s$, altta yatan kategorisi $\mathcal{A}$'nınkiyle aynı olan bir $K$-doğrusal kategoridir. Öyle $K$ ve $s$ ve öyle tek nesneli bir $\mathcal{A}$ kategorisi vardır ki $\mathcal{A}$ ile $\mathcal{A}^s$, $K$-doğrusal kategoriler olarak izomorf değildir.
:::

::: proof
$s$ bir halka homomorfizması olduğundan $\bullet$ her hom-kümesini bir vektör uzayı yapar. Bileşke çift doğrusal kalır, çünkü $(c \bullet f) \circ g = s(c) (f \circ g) = c \bullet (f \circ g)$ ve $g$ için de aynısı geçerlidir.

Örnek için $s(\sqrt 2) = - \sqrt 2$ ile $K = \mathbb{Q}(\sqrt 2)$ cismini, $A = K[x] / (x^2 - \sqrt 2)$ cebirini ve $\mathcal{A} = \mathsf{B}A$ kategorisini alın. $A^s$ içinde $x^2 = \sqrt 2 = (- \sqrt 2) \bullet 1$ olur. Bir $\mathcal{A} \to \mathcal{A}^s$ izomorfizması, cebirlerin bir $A \to A^s$ izomorfizmasıdır. Bu izomorfizma $x$'i, $A$ içinde hesaplandığında $y^2 = \sqrt 2 \bullet 1 = - \sqrt 2$ olan bir $y$ elemanına gönderirdi. $p, q \in K$ ile $y = p + q x$ yazın. O zaman $y^2 = p^2 + \sqrt 2 \, q^2 + 2 p q x$, dolayısıyla $p q = 0$ olur. $p = 0$ ise $q^2 = -1$ olur. $q = 0$ ise $p^2 = - \sqrt 2$ olur. İkisi de olanaksızdır, çünkü $K$, $\mathbb{R}$'nin içindedir.
:::

::: check chk:enrc-base
1. $u \mapsto \min(u, 1)$, $[0, \infty]$'dan kendisine bir gevşek monoidal funktör müdür? $d$'den hangi uzaklığı yapar?
2. $\mathsf{Vect}_K \to \mathsf{Ab}$ unutkan funktörü gevşek monoidaldir. $\varphi_{V, W}$ nedir ve tersinir midir?
:::
