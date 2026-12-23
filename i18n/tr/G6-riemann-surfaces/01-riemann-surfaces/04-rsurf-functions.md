---
title: "Bir Riemann yüzeyi üzerindeki fonksiyonlar"
source: content/G6-riemann-surfaces/01-riemann-surfaces/04-rsurf-functions.md
source_hash: "e798a091"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir harita, Riemann yüzeyinin bir parçası üzerindeki bir fonksiyonu $\mathbb{C}$'nin bir açık kümesi üzerindeki bir fonksiyona çevirir. O zaman, holomorf geçiş dönüşümlerinin koruduğu bir özellik herhangi bir haritada okunabilir. Bu kısım holomorf ve meromorf fonksiyonları, özdeşlik teoremini ve maksimum ilkesini yüzeylere taşır ve $\mathbb{P}^1$ üzerindeki ve bir simit üzerindeki bütün meromorf fonksiyonları bulur.

## Holomorf ve meromorf fonksiyonlar

::: definition def:rsurf-meromorphic (Holomorf ve meromorf fonksiyonlar)
$X$ bir Riemann yüzeyi ve $W \subseteq X$ bir açık küme olsun. Bir $f \colon W \to \mathbb{C}$ fonksiyonu, $X$'in her $\varphi \colon U \to V$ haritası için $f \circ \varphi^{-1}$, $\varphi(U \cap W)$ üzerinde holomorf ise *holomorftur*. $P \subseteq X$, $X$ içinde yığılma noktası olmayan bir küme olsun. $X \setminus P$ üzerinde holomorf olan bir $f$ fonksiyonuna, her $p \in P$ ve $p$'deki her $\varphi$ haritası için $f \circ \varphi^{-1}$'in $\varphi(p)$'de bir kutbu varsa, $X$ **Riemann yüzeyi üzerinde meromorf fonksiyon** (meromorphic function on a Riemann surface) denir. $P$'nin noktaları $f$'nin kutuplarıdır.
:::

::: lean def:rsurf-meromorphic
:::

Tek bir atlasın haritalarını kontrol etmek yeter. $\psi$ başka bir haritaysa her noktanın yakınında $f \circ \psi^{-1} = (f \circ \varphi^{-1}) \circ (\varphi \circ \psi^{-1})$ olur ve geçiş dönüşümü holomorftur. Aynı nedenle, bir haritada kutup olan nokta her haritada kutuptur. Bir $f$ fonksiyonu, ancak ve ancak her noktanın, $f$'nin N5 anlamında (@def:laur-meromorphic) bir [[meromorphic-function|meromorf fonksiyon]] olduğu bir haritası varsa meromorftur. @thm:laur-pole-order gereğince kutup, $x \to p$ iken $|f(x)| \to \infty$ olan bir noktadır.

$f$, $p$ yakınında meromorf olsun ve $z$, $p$ merkezli bir harita olsun. O zaman $f$'nin $p$ yakınında $f = \sum_{n \ge m} c_n z^n$ Laurent serisi vardır; burada $f$, $p$ yakınında $0$ olmadıkça $c_m \neq 0$'dır. $f$'nin $p$'deki mertebesi şudur:
$$ \operatorname{ord}_p f = m , $$ {#eq:rsurf-order}
ve $\operatorname{ord}_p 0 = \infty$'dur. $m > 0$ ise $f$'nin $p$'de mertebesi $m$ olan bir sıfırı vardır (@def:cif-order-of-zero). $m < 0$ ise mertebesi $-m$ olan bir kutbu vardır (@def:laur-order). Mertebe haritaya bağlı değildir. $w$, $p$ merkezli ikinci bir harita olsun ve $p$ yakınında $z = h(w)$ olsun. O zaman $h(0) = 0$ ve $h'(0) \neq 0$'dır, dolayısıyla $k(0) \neq 0$ olmak üzere $h(w) = w k(w)$ olur. $g(0) \neq 0$ olmak üzere $f = z^m g(z)$ yazın. $w$ haritasında $f = w^m k(w)^m g(h(w))$ olur ve son iki çarpan $0$'da sıfır olmaz. Demek ki $w$'deki mertebe de $m$'dir. İki fonksiyon için $\operatorname{ord}_p (fg) = \operatorname{ord}_p f + \operatorname{ord}_p g$ olur, çünkü baştaki terimler çarpılır.

## Özdeşlik teoremi ve maksimum ilkesi

::: proposition prop:rsurf-identity (Özdeşlik teoremi)
$X$ bir Riemann yüzeyi olsun ve $f$ ile $g$, $X$ üzerinde holomorf olsun. $X$ içinde bir yığılma noktası olan bir $E \subseteq X$ kümesi üzerinde $f = g$ ise $X$ üzerinde $f = g$ olur.
:::

::: proof
$A$, bir komşuluğu üzerinde $f = g$ olan $x \in X$ noktalarının kümesi olsun. Tanımı gereğince açıktır. $a$, $E$'nin bir yığılma noktası olsun ve $a$'da, bir disk üzerine giden bir $\varphi \colon U \to D$ haritası alın. $f \circ \varphi^{-1}$ ve $g \circ \varphi^{-1}$ fonksiyonları, $\varphi(a)$ yığılma noktası olan $\varphi(E \cap U)$ üzerinde uyuşur. Demek ki @thm:cif-identity gereğince $D$ üzerinde uyuşurlar ve $a \in A$'dır. $x$, $A$'nın kapanışında olsun ve $x$'te, bir disk üzerine giden bir $\psi \colon U' \to D'$ haritası alın. $A \cap U'$ kümesi açıktır ve boş değildir, bu yüzden iki fonksiyon $D'$'nin bir açık kümesi üzerinde, @thm:cif-identity gereğince de $D'$'nin tamamı üzerinde uyuşur. Demek ki $x \in A$'dır ve $A$ kapalıdır. $X$ bağlantılı olduğundan ve $A$ boş olmadığından $A = X$ olur.
:::

::: lean prop:rsurf-identity
:::

Demek ki $0$ olmayan bir holomorf fonksiyonun sıfırlarının $X$ içinde yığılma noktası yoktur. Aynısı, $X$'ten kutupları çıkarılarak elde edilen ve kutuplar yalıtılmış olduğu için bağlantılı olan küme üzerinde uygulanınca, bir meromorf fonksiyon için de geçerlidir. Demek ki $f$ meromorf ise ve $0$ değilse $1/f$ meromorftur ve kutupları $f$'nin sıfırlarındadır. $X$ üzerindeki meromorf fonksiyonlar, holomorf fonksiyonları içeren bir cisim oluşturur.

::: theorem thm:rsurf-compact-constant (Kompakt bir yüzey üzerindeki holomorf fonksiyonlar)
$X$ kompakt bir Riemann yüzeyi olsun. $X$ üzerindeki her holomorf fonksiyon sabittir.
:::

::: proof
$f$, $X$ üzerinde holomorf olsun. Sürekli $|f|$ fonksiyonunun kompakt $X$ uzayı üzerinde, bir $p$ noktasında maksimumu vardır. $p$'de, bir disk üzerine giden bir $\varphi \colon U \to D$ haritası alın. O zaman $|f \circ \varphi^{-1}|$'in $\varphi(p)$'de maksimumu vardır, bu yüzden [[maximum-modulus-principle|maksimum modül ilkesi]] (@thm:cif-maximum-modulus) gereğince $f \circ \varphi^{-1}$, $D$ üzerinde sabittir. Demek ki $U$ açık kümesi üzerinde $f = f(p)$ ve @prop:rsurf-identity gereğince $X$ üzerinde $f = f(p)$ olur.
:::

::: lean thm:rsurf-compact-constant
:::

Kompakt bir $X$ yüzeyi üzerindeki meromorf bir fonksiyonun sonlu sayıda kutbu vardır, çünkü kompakt bir uzayda yığılma noktası olmayan bir küme sonludur. @thm:rsurf-compact-constant gereğince kutbu olmayan bir meromorf fonksiyon sabittir. Demek ki kutupları aynı olan ve bazı haritalarda esas kısımları aynı olan iki meromorf fonksiyon bir sabit kadar farklıdır. Kompakt bir yüzeyin sabit olmayan herhangi bir meromorf fonksiyonu olup olmadığı zor bir sorudur. Kesim II bunu yanıtlar.

## Küre ve simitler

::: proposition prop:rsurf-sphere-functions (Küre üzerindeki meromorf fonksiyonlar) {lean="none: Mathlib does not make the Riemann sphere a complex manifold"}
$\mathbb{P}^1$ üzerindeki meromorf fonksiyonlar rasyonel fonksiyonlardır. $p \ne 0$ ve $q$, ortak sıfırı olmayan polinomlar olmak üzere $f = p/q$ ise şu eşitlikler geçerlidir:
$$ \operatorname{ord}_\infty f = \deg q - \deg p , \qquad \sum_{x \in \mathbb{P}^1} \operatorname{ord}_x f = 0 . $$ {#eq:rsurf-sphere-orders}
:::

::: proof
$f$, $\mathbb{P}^1$ üzerinde meromorf olsun. Kutuplarının sayısı sonludur, bu yüzden bir $R$ için $f$, $|z| > R$ üzerinde holomorftur. $\infty$'daki $w = 1/z$ haritasında fonksiyon $f(1/w)$'dir ve bunun $0$'da kaldırılabilir bir tekil noktası ya da bir kutbu vardır. Demek ki $f$, N5 anlamında genişletilmiş düzlem üzerinde meromorftur ve @thm:laur-rational gereğince rasyoneldir. Tersine, rasyonel bir fonksiyon $\mathbb{C}$ üzerinde meromorftur ve $f(1/w)$, $w$'nin rasyonel bir fonksiyonudur. $f = p/q$ için
$$ f(1/w) = \frac{p(1/w)}{q(1/w)} = w^{\deg q - \deg p} \, \frac{w^{\deg p} p(1/w)}{w^{\deg q} q(1/w)} , $$
olur ve son oranın $w = 0$'daki değeri, $p$'nin başkatsayısı $a$ ve $q$'nun başkatsayısı $b$ olmak üzere, $a/b \ne 0$'dır. Bu, $\operatorname{ord}_\infty f$'yi verir. $\mathbb{C}$ içinde $p$'nin sıfırlarının mertebelerinin toplamı $\deg p$, $f$'nin kutuplarının, yani $q$'nun sıfırlarının mertebelerinin toplamı ise $\deg q$'dur. Demek ki $\mathbb{C}$ içindeki mertebelerin toplamı $\deg p - \deg q$'dur ve $\mathbb{P}^1$ üzerindeki toplam $0$'dır.
:::

Örneğin $f(z) = z^2/(z - 1)$ fonksiyonunun $0$'da çift katlı bir sıfırı, $1$'de basit bir kutbu ve $\infty$'da basit bir kutbu vardır. Mertebelerin toplamı $2 - 1 - 1 = 0$'dır.

$X = \mathbb{C}/\Lambda$ simidinde $\pi$ bölüm dönüşümü, @ex:rsurf-torus içindeki her $D(a, \varepsilon)$ diski üzerinde bir haritanın tersidir. Demek ki $f \mapsto f \circ \pi$, $X$ üzerindeki meromorf fonksiyonları, $\mathbb{C}$ üzerinde her $\omega \in \Lambda$ için $g(z + \omega) = g(z)$ olan $g$ meromorf fonksiyonlarına taşır. Bunlar @def:ell-elliptic-function içindeki [[elliptic-function|eliptik fonksiyonlardır]]. Tersine, bir $g$ eliptik fonksiyonu $X$ üzerinde $f([z]) = g(z)$ fonksiyonunu verir ve bu, her $\varphi_a$ haritasında $g$'nin kendisidir. Örneğin N5'in $\wp$ Weierstrass fonksiyonu, $X$ üzerinde yalnız bir kutbu olan bir meromorf fonksiyon verir; bu kutup $[0]$ noktasındadır ve mertebesi $2$'dir. @thm:rsurf-compact-constant gereğince holomorf bir eliptik fonksiyon sabittir; bu, Liouville'in eliptik fonksiyonlar üzerine birinci teoremidir.

::: check chk:rsurf-functions
1. $f(z) = (z^2 + 1)/z$'nin $\mathbb{P}^1$'in her noktasındaki mertebesini bulun ve @eq:rsurf-sphere-orders eşitliğini kontrol edin.
2. $f$, bir $p$ noktası çıkarılmış $\mathbb{C}/\Lambda$ üzerinde holomorf olsun ve $p$'de mertebesi $1$ olan bir kutbu olsun. $f \circ \pi$'nin, $\Lambda$'nın kenarları kutuplardan geçmeyen bir paralelkenarının çevresinde integralini alın ve böyle bir $f$ olmadığını gösterin.
3. Birim disk üzerindeki holomorf bir fonksiyonun sabit olmasının gerekmediğini gösterin ve @thm:rsurf-compact-constant teoreminin hangi varsayımının sağlanmadığını söyleyin.
:::
