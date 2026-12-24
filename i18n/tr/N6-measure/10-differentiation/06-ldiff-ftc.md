---
title: Analizin temel teoremi
source: content/N6-measure/10-differentiation/06-ldiff-ftc.md
source_hash: "197dfa63"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sürekli bir $f$ için analizin temel teoremi iki şey söyler: $F(x) = \int_a^x f$ fonksiyonunun türevi $F' = f$ olur ve $F'$ sürekli ise $\int_a^b F' = F(b) - F(a)$ olur. Lebesgue integrali için birincisi hemen her yerde geçerlidir. İkincisi, $F$ üzerinde süreklilikten daha güçlü bir koşul ister.

::: definition def:ldiff-absolutely-continuous (Mutlak sürekli fonksiyon)
$F : [a, b] \to \mathbb{R}$, kapalı ve sınırlı bir aralık üzerinde bir fonksiyon olsun. Her $\varepsilon > 0$ için, şu koşulu sağlayan bir $\delta > 0$ varsa $F$ fonksiyonuna **mutlak sürekli fonksiyon** (absolutely continuous function) denir: $\sum_i (b_i - a_i) < \delta$ olan ve $[a, b]$ içinde kalan ayrık $(a_i, b_i)$ aralıklarından oluşan her sonlu aile için
$$ \sum_{i=1}^{k} |F(b_i) - F(a_i)| < \varepsilon $$
:::

$k = 1$ alınırsa, mutlak sürekli bir fonksiyonun düzgün sürekli olduğu görülür. $|F(x) - F(y)| \le L |x - y|$ koşulunu sağlayan bir Lipschitz fonksiyonu, $\delta = \varepsilon / L$ ile mutlak süreklidir. $f \in L^1[a, b]$ için $F(x) = \int_a^x f$ fonksiyonu mutlak süreklidir: $|f|$ için @thm:lint-absolute-continuity içindeki $\delta$'yı ve aralıkların birleşimini alın. Mutlak sürekli fonksiyonların toplamları ve katları mutlak süreklidir.

::: proposition prop:ldiff-cantor (Cantor fonksiyonu)
Cantor fonksiyonu $c$, $[0, 1]$ üzerinde sürekli ve artandır ve hemen her yerde $c' = 0$ olur. Mutlak sürekli değildir ve şu sağlanır:
$$ \int_0^1 c'(x) \, dx = 0 < 1 = c(1) - c(0) . $$
:::

::: proof
Her $x \in [0, 1] \setminus C$ noktası, bir aşamada $[0, 1]$'den çıkarılmış açık bir aralıkta yer alır ve $c$ orada sabittir (@prop:bv-cantor-function), bu yüzden $c'(x) = 0$ olur. Cantor kümesi $C$ sıfır ölçülüdür (@ex:leb-cantor-null). $C_j$ aşaması, toplam uzunluğu $(2/3)^j$ olan $2^j$ tane ayrık $[s_i, t_i]$ kapalı aralığının birleşimidir. $c$ aralarındaki boşluklarda sabit olduğundan $\sum_i (c(t_i) - c(s_i)) = c(1) - c(0) = 1$ olur. Toplam uzunluk $0$'a yakınsarken toplam $1$ kalır, bu yüzden $\varepsilon = 1$ için hiçbir $\delta$ işe yaramaz (@fig:ldiff-cantor).
:::

::: figure fig:ldiff-cantor {fig=n6-ldiff-cantor width=0.95}
Solda: Cantor fonksiyonu $c$ (mürekkep rengi) ve eksen üzerinde $C_3$ aralıkları (vurgu rengi). Fonksiyon yalnızca bu aralıklar üzerinde yükselir. Sağda: $j = 0, \dots, 8$ için $C_j$ aralıklarının toplam uzunluğu $(2/3)^j$ (vurgu rengi) ve $c$ fonksiyonunun bu aralıklar üzerindeki toplam artışı $1$ (mürekkep rengi).
:::

::: theorem thm:ldiff-ftc (Lebesgue integrali için analizin temel teoremi)
$a < b$ olsun.

1. $f \in L^1[a, b]$ ve $F(x) = \int_a^x f$ ise, $f$ fonksiyonunun her Lebesgue noktası $x \in (a, b)$ için $F'(x) = f(x)$ olur; dolayısıyla bu eşitlik hemen her yerde geçerlidir.
2. Bir $F : [a, b] \to \mathbb{R}$ fonksiyonu ancak ve ancak hemen her yerde türevlenebilirse, $F' \in L^1[a, b]$ ise ve şu eşitlik sağlanıyorsa mutlak süreklidir:
$$ F(x) = F(a) + \int_a^x F'(t) \, dt \qquad \text{şu değerlerin her biri için: } x \in [a, b] . $$ {#eq:ldiff-ftc}
:::

::: proof
Madde 1 için $f$ fonksiyonunu $[a, b]$ dışında $0$ alın. $h > 0$ için şu sağlanır:
$$ \Big| \frac{F(x + h) - F(x)}{h} - f(x) \Big| = \Big| \frac1h \int_x^{x + h} (f(y) - f(x)) \, dy \Big| \le \frac{1}{h} \int_{x - h}^{x + h} |f(y) - f(x)| \, dy , $$
ve sağdaki ifade $B(x, h)$ üzerindeki ortalamanın iki katıdır, dolayısıyla $0$'a yakınsar. $h < 0$ durumu aynıdır.

Madde 2'de, gördüğümüz gibi @eq:ldiff-ftc ile verilen fonksiyon mutlak süreklidir. Şimdi $F$ mutlak sürekli olsun. $F$ sınırlı değişimlidir (@exr:ldiff-ac-bv), bu yüzden $v(x) = V_a^x(F)$ değişim fonksiyonu tanımlıdır. Toplam uzunluğu $\delta$'dan küçük ayrık $(a_i, b_i)$ aralıklarını ve her $[a_i, b_i]$ için bir $P_i$ bölüntüsünü alın. Bütün $P_i$ bölüntülerinin parçaları birlikte yine toplam uzunluğu $\delta$'dan küçük ayrık aralıklardır, bu yüzden $\sum_i V(F, P_i) < \varepsilon$ olur. Supremum alınca $\sum_i (v(b_i) - v(a_i)) \le \varepsilon$ elde edilir. Böylece $v$ mutlak süreklidir ve @thm:bv-jordan içindeki, $F = F(a) + F_+ - F_-$ olan artan $F_+$ ve $F_-$ fonksiyonları da mutlak süreklidir.

$G$, $[a, b]$ üzerinde artan ve mutlak sürekli olsun. $a$'nın solunda $G = G(a)$, $b$'nin sağında $G = G(b)$ alın ve $\mu_G$ onun Lebesgue-Stieltjes ölçüsü olsun (@thm:omeas-stieltjes). $G$ sürekli olduğundan $\mu_G((s, t)) = G(t) - G(s)$ olur. $m(A) = 0$ olsun ve $\varepsilon$ için $\delta$ alın. $A$'yı örten, toplam uzunluğu $\delta$'dan küçük $I_1, I_2, \dots$ açık aralıkları vardır (@def:omeas-lebesgue-outer). Her $k$ için $I_1 \cup \dots \cup I_k$, toplam uzunluğu $\delta$'dan küçük, ayrık $(c_j, d_j)$ açık aralıklarının birleşimidir. Bunları $[a, b]$'ye kırpmak $G(d_j) - G(c_j)$ artışlarını değiştirmez, bu yüzden $\mu_G(I_1 \cup \dots \cup I_k) < \varepsilon$ olur. $k \to \infty$ iken $\mu_G(A) \le \varepsilon$ elde edilir. Böylece $\mu_G \ll m$ olur ve @thm:radn-radon-nikodym, $\mu_G = g \cdot m$ olan bir $g \ge 0$ verir. O zaman $G(x) - G(a) = \mu_G((a, x]) = \int_a^x g$ olur ve $\int_a^b g = G(b) - G(a)$ eşitliği sağlanır.

Bunu yoğunlukları $g_+$ ve $g_-$ olan $F_+$ ve $F_-$ için uygulayın. O zaman $f = g_+ - g_- \in L^1[a, b]$ ile $F(x) = F(a) + \int_a^x f$ olur. Madde 1 gereğince hemen her yerde $F' = f$ olur ve @eq:ldiff-ftc çıkar.
:::

Demek ki mutlak sürekli bir fonksiyon, türevinin integralidir ve Cantor fonksiyonu, sürekliliğin ve hemen her yerde $F' = 0$ olmasının yetmediğini gösterir. Bölüm 1, sınırlı bir türevin integralini sormuştu.

::: corollary cor:ldiff-bounded-derivative (Sınırlı türevler)
$F$, $[a, b]$ aralığının her noktasında türevlenebilir olsun ($a$ ve $b$ noktalarında tek taraflı türevlerle) ve $|F'| \le L$ olsun. O zaman $F'$ integrallenebilirdir ve $\int_a^b F' = F(b) - F(a)$ olur.
:::

::: proof
Ortalama değer teoremi gereğince $|F(x) - F(y)| \le L |x - y|$ olur, yani $F$ Lipschitz'tir ve dolayısıyla mutlak süreklidir. @thm:ldiff-ftc teoreminin 2. maddesi sonucu verir. Türev ölçülebilirdir: $b$'nin sağında $F = F(b)$ alınırsa, $[a, b)$ üzerinde $k (F(x + \frac1k) - F(x))$ sürekli fonksiyonlarının limitidir ve tek bir nokta ölçülebilirliği değiştirmez.
:::

@rem:riem-volterra içindeki Volterra fonksiyonuna burada $W$ deyin. $[0, 1]$ üzerinde sınırlı bir türevi vardır, bu yüzden Lebesgue integrali için $\int_0^1 W' = W(1) - W(0)$ olur. $W'$ fonksiyonunun Riemann integrali ise yoktur.

::: check chk:ldiff-ftc
1. $[0, 1]$ üzerinde $f = \mathbf{1}_{[0, 1/2]}$ ve $F(x) = \int_0^x f$ olsun. Hangi noktalarda $F' = f$ olur?
2. Sıçraması olan bir fonksiyon neden mutlak sürekli değildir?
3. Cantor fonksiyonu Lipschitz midir?
:::
