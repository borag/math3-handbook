---
title: "Halkalar ve afin şemalar"
source: content/G13-schemes/02-spectrum-of-a-ring/04-aff-duality.md
source_hash: "363d7feb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir fonksiyon, doğruya giden bir dönüşümdür

G7'de bir $X$ varyetesinden $\mathbb{A}^n$'ye giden bir morfizma, $X$ üzerindeki $n$ regüler fonksiyonla aynı şeydir (@prop:mrat-to-affine). Aynı önermeyi afin şemalar için arıyoruz. Bir $\varphi : A \to B$ homomorfizması, $\operatorname{Spec} B$'den $\operatorname{Spec} A$'ya giden sürekli $\mathfrak{q} \mapsto \varphi^{-1}(\mathfrak{q})$ dönüşümünü verir (@prop:prsp-functorial). Önce bir duruma bakıyoruz.

::: example ex:aff-squaring (Kare alma dönüşümü)
$\varphi : \mathbb{C}[t] \to \mathbb{C}[x]$, $\mathbb{C}$-cebirlerinin $\varphi(t) = x^2$ olan homomorfizması olsun. Bir $g(t)$ polinomu $g(x^2)$'ye gider. $(x - a)$ asalı $\{ g : g(a^2) = 0 \} = (t - a^2)$'ye gider. Demek ki kapalı noktalar üzerinde dönüşüm $a \mapsto a^2$'dir ve bir $g$ fonksiyonu, kare alma dönüşümüyle bileşkesi olan $g(x^2)$'ye geri taşınır. $\varphi$ birebir olduğundan jenerik nokta jenerik noktaya gider.
:::

Halkaların her oku, ters yönde, uzayların bir okunu verir (@fig:aff-duality).

::: figure fig:aff-duality {fig=g13-aff-duality width=0.95}
Solda: halkaların ve homomorfizmaların bir karesi. Sağda: bütün okları ters çevrilmiş olarak spektrumlarının karesi. $i$'nin $\mathbb{F}_5 \times \mathbb{F}_5$'teki sınıfı $(2, 3)$'tür. $\operatorname{Spec}(\mathbb{F}_5 \times \mathbb{F}_5)$'in iki noktası, $\operatorname{Spec}\mathbb{Z}[i]$'nin $(5)$ üzerindeki iki noktasına gider.
:::

## Bir afin şemaya giden dönüşümler

::: theorem thm:aff-adjunction (Bir afin şemaya giden dönüşümler)
$A$ bir halka ve $X$ bir yerel halkalı uzay olsun. Yerel halkalı uzayların morfizmalarından halka homomorfizmalarına giden
$$ \operatorname{Hom}(X, \operatorname{Spec} A) \to \operatorname{Hom}(A, \Gamma(X, \mathcal{O}_X)) , \qquad f \mapsto f^\flat_{\operatorname{Spec} A} $$ {#eq:aff-adjunction}
dönüşümü bir birebir eşlemedir. $\varphi : A \to \Gamma(X, \mathcal{O}_X)$'e ait olan $f$ morfizması noktalar üzerinde şöyle verilir:
$$ \mathfrak{p}_{f(x)} = \{ a \in A : \varphi(a)(x) = 0 \} . $$ {#eq:aff-point-map}
:::

::: proof
$Y = \operatorname{Spec} A$ yazarız. Önce $\varphi$'nin $f$'yi belirlediğini gösterir, sonra $f$'yi kurarız.

*Biriciklik.* $f : X \to Y$, $f^\flat_Y = \varphi$ olan bir yerel halkalı uzay morfizması olsun. $x \in X$ ve $a \in A$ olsun. @prop:lrs-vanish gereğince $a$'nın $f(x)$'teki değeri, ancak ve ancak $\varphi(a) = f^\flat(a)$'nın $x$'teki değeri $0$ ise $0$'dır. Bu, @eq:aff-point-map eşitliğidir ve $f(x)$ noktasını belirler. Burada $\mathcal{O}_{Y,f(x)} \to \mathcal{O}_{X,x}$ homomorfizmalarının yerel olduğunu kullandık.

Temel açık kümeler üzerindeki $f^\flat$ homomorfizmaları da belirlidir. $a$, $A_a$'da tersinir olduğundan $\varphi(a)$'nın $f^{-1}(D(a))$'ya kısıtlaması tersinirdir.
$$ \begin{array}{ccc} A & \xrightarrow{\ \varphi\ } & \Gamma(X, \mathcal{O}_X) \\ \downarrow & & \downarrow \\ A_a & \xrightarrow{\ f^\flat\ } & \mathcal{O}_X(f^{-1}(D(a))) \end{array} $$ {#eq:aff-square}
karesi değişmelidir. Evrensel özellik (@thm:lclz-universal) gereğince alttaki homomorfizma, onu değişmeli yapan biricik homomorfizmadır. Her kesit, temel kümelere kısıtlamalarından yapıştırıldığından, bir demet morfizması bir taban üzerindeki değerleriyle belirlenir. Demek ki $\varphi$, $f^\flat$'ı belirler.

*Noktalar üzerindeki dönüşüm.* $\varphi$ verilsin. $x \in X$ için $\varphi_x : A \to \mathcal{O}_{X,x}$, $\varphi$'nin sapa giden dönüşümle bileşkesi olsun. $\mathcal{O}_{X,x}$ halkası yereldir, dolayısıyla $\mathfrak{m}_x$ asal ideali vardır ve $\varphi_x^{-1}(\mathfrak{m}_x)$, $A$'nın bir asal idealidir. $f(x)$, $Y$'nin bu noktası olsun. Bu, @eq:aff-point-map kuralıdır. $a \in A$ için
$$ f^{-1}(D(a)) = \{ x \in X : \varphi(a)(x) \ne 0 \} = X_{\varphi(a)} , $$ {#eq:aff-preimage}
ve bu küme @prop:lrs-invertible gereğince açıktır. $D(a)$ kümeleri bir tabandır, dolayısıyla $f$ süreklidir.

*Demetlerin dönüşümü.* Aynı önerme gereğince $\varphi(a)$, $X_{\varphi(a)}$ üzerinde tersinirdir. Demek ki yalnız bir
$$ A_a \to \mathcal{O}_X(X_{\varphi(a)}) , \qquad b/a^n \mapsto \varphi(b) \varphi(a)^{-n} , $$ {#eq:aff-sheaf-map}
homomorfizması @eq:aff-square karesini değişmeli yapar. $D(b) \subseteq D(a)$ olsun. $A_a$'dan $\mathcal{O}_X(X_{\varphi(b)})$'ye, kısıtlamanın önce ya da sonra yapıldığı iki yol da, $A$'dan gelen homomorfizmalara uyan homomorfizmalardır. Böyle yalnız bir homomorfizma vardır, dolayısıyla eşittirler. Aynı akıl yürütme, homomorfizmanın yalnızca $D(a)$ kümesine bağlı olduğunu gösterir. Demek ki @eq:aff-sheaf-map homomorfizmaları kısıtlamalarla değişmelidir. @thm:lrs-basis teoreminin 3. maddesi gereğince, halka demetlerinin yalnız bir $f^\flat : \mathcal{O}_Y \to f_\ast\mathcal{O}_X$ morfizmasına genişlerler. $a = 1$ için $f^\flat_Y = \varphi$ elde ederiz.

*Saplar.* $x \in X$ ve $\mathfrak{p} = \mathfrak{p}_{f(x)} = \varphi_x^{-1}(\mathfrak{m}_x)$ olsun. @eq:aff-sheaf-map gereğince saplar üzerindeki homomorfizma şudur:
$$ A_{\mathfrak{p}} \to \mathcal{O}_{X,x} , \qquad b/s \mapsto \varphi_x(b) \varphi_x(s)^{-1} . $$
$s \notin \mathfrak{p}$ için $\varphi_x(s)$ filizi $\mathfrak{m}_x$'te değildir, dolayısıyla tersinirdir. $b \in \mathfrak{p}$ için $\varphi_x(b)$ filizi $\mathfrak{m}_x$'tedir. Demek ki $\mathfrak{p}A_{\mathfrak{p}}$, $\mathfrak{m}_x$'in içine gider ve homomorfizma yereldir. Bu yüzden $f$, yerel halkalı uzayların bir morfizmasıdır.
:::

::: lean thm:aff-adjunction
:::

Yerel halkalar iki yerde kullanılır. $\mathcal{O}_{X,x}$'in bir yerel halka olması bize bir asal ideal, dolayısıyla bir $f(x)$ noktası verir. Bir morfizmanın saplar üzerinde yerel olması $f(x)$'i bu nokta olmaya zorlar. İkinci koşul olmadan teorem yanlıştır.

::: pitfall pit:aff-not-local (Halkalı uzayların, hiçbir homomorfizmanın vermediği morfizmaları)
$R$, kesirler cismi $K$ olan bir ayrık değerleme halkası olsun. $\operatorname{Spec} R$ uzayının, sapları $R$ ve $K$ olan, maksimal idealin $s$ kapalı noktası ve $\eta$ jenerik noktası vardır. Bu, @ex:lrs-not-local örneğinin iki noktalı uzayıdır. $\operatorname{Spec} K$'den $\operatorname{Spec} R$'ye, global fonksiyonlar üzerinde $R \to K$ içermesini veren iki halkalı uzay morfizması vardır. Biri $\eta$'ya, öteki $s$'ye gider. $R \to K$'nin çekirdeği $(0)$ olduğundan, @eq:aff-point-map gereğince yalnızca birincisi yerel halkalı uzayların bir morfizmasıdır.
:::

@eq:aff-adjunction birebir eşlemesi bileşkeye uyar. Bir $h : X' \to X$ morfizması için global fonksiyonlar üzerinde $(f \circ h)^\flat = h^\flat \circ f^\flat$'tır ve bir $\psi : A' \to A$ homomorfizması için $X \to \operatorname{Spec} A$'nın $\operatorname{Spec} A \to \operatorname{Spec} A'$ ile bileşkesi $\varphi \circ \psi$'ye aittir. Demek ki $\Gamma$ ve $\operatorname{Spec}$ eşlenik funktörlerdir. @exr:aff-unit-counit alıştırmasında birimi ve kobirimi bulursunuz.

## Dualite

::: corollary cor:aff-duality (Afin şemalar halkalara dualdir)
1. $A$ ve $B$ halkaları için yerel halkalı uzayların $\operatorname{Spec} B \to \operatorname{Spec} A$ morfizmaları, $A \to B$ halka homomorfizmalarıyla birebir eşleme içindedir. $\varphi$'nin morfizması $\mathfrak{q}$'yu $\varphi^{-1}(\mathfrak{q})$'ya gönderir, $D(a)$ üzerinde fonksiyonları $A_a \to B_{\varphi(a)}$ ile geri taşır ve saplar üzerinde $A_{\varphi^{-1}(\mathfrak{q})} \to B_{\mathfrak{q}}$'dur.
2. $\operatorname{Spec}$, değişmeli halkalar kategorisi ile afin şemalar kategorisi arasında bir [[equivalence-of-categories|dual denkliktir]]. Tersi $X \mapsto \Gamma(X, \mathcal{O}_X)$'tir.
:::

::: proof
1. @thm:aff-adjunction teoreminde, $\Gamma(X, \mathcal{O}_X) = B$ olmak üzere, $X = \operatorname{Spec} B$ alın. $\varphi(a) \in B$ elemanının $\mathfrak{q}$'daki değeri, ancak ve ancak $\varphi(a) \in \mathfrak{q}$ ise $0$'dır. Demek ki @eq:aff-point-map, $\mathfrak{p}_{f(\mathfrak{q})} = \varphi^{-1}(\mathfrak{q})$ der ve öteki iki iddia @eq:aff-sheaf-map ve saplar üzerindeki formüldür.
2. $\operatorname{Spec}$ funktörü $\varphi$'yi birinci maddenin morfizmasına gönderir ve yönü ters çevirir. Birinci madde gereğince tam sadıktır. Her afin şema, tanım gereği, bir $\operatorname{Spec} A$'ya izomorftur. Demek ki @thm:eqv-criterion gereğince bir dual denkliktir (@def:eqv-dual). Bir $X \cong \operatorname{Spec} A$ afin şeması için $\Gamma(X, \mathcal{O}_X)$ halkası $A$'ya izomorftur ve $f \mapsto f^\flat$, morfizmalar üzerindeki terstir.
:::

::: lean cor:aff-duality
:::

::: corollary cor:aff-canonical-map (Bir afin şemaya giden kanonik dönüşüm)
$X$ bir yerel halkalı uzay ve $B = \Gamma(X, \mathcal{O}_X)$ olsun. $B$'nin birim dönüşümü bir $u_X : X \to \operatorname{Spec} B$ morfizması verir. $X$ uzayı, ancak ve ancak $u_X$ bir izomorfizma ise bir afin şemadır. Ayrıca $\operatorname{Spec}\mathbb{Z}$ her yerel halkalı uzaydan yalnız bir morfizma alır ve $\operatorname{Spec} 0 = \varnothing$'den her yerel halkalı uzaya yalnız bir morfizma vardır.
:::

::: proof
$u_X$ bir izomorfizma ise $X$, tanım gereği afindir. Tersine, $g : X \to \operatorname{Spec} A$ bir izomorfizma olsun. O zaman $\varphi = g^\flat : A \to B$ halkaların bir izomorfizmasıdır ve bir $h : \operatorname{Spec} B \to \operatorname{Spec} A$ izomorfizması verir. $h \circ u_X$ bileşkesi, $g$ gibi, $\varphi$'ye aittir. Demek ki $h \circ u_X = g$'dir ve $u_X = h^{-1} \circ g$ bir izomorfizmadır.

$\mathbb{Z}$'den her halkaya yalnız bir homomorfizma vardır, dolayısıyla yalnız bir $X \to \operatorname{Spec}\mathbb{Z}$ morfizması vardır. Boş uzaydan her $Y$ uzayına yalnız bir sürekli dönüşüm vardır ve $f^\flat$'ın hedefi yalnızca sıfır halkasıdır.
:::

::: lean cor:aff-canonical-map
:::

Demek ki her yerel halkalı uzay $\operatorname{Spec}\mathbb{Z}$'nin üzerinde yalnız bir biçimde durur. Bir $x$ noktası, $p = \operatorname{char}\kappa(x)$ olmak üzere $(p)$ asalına, karakteristik $0$ ise $(0)$'a gider. $\operatorname{Spec}\mathbb{Z}[x]$ için bunlar @fig:aff-zx içindeki liflerdir.

::: example ex:aff-line-maps (Bir doğruya ve bir eğriye giden dönüşümler)
$X$ bir yerel halkalı uzay olsun.

1. Bir $\mathbb{Z}[t] \to B$ homomorfizması, $t$'nin, herhangi bir eleman olabilen görüntüsüyle verilir. Demek ki $X \to \operatorname{Spec}\mathbb{Z}[t]$ morfizmaları $X$ üzerindeki global fonksiyonlardır.
2. $X$'ten $\operatorname{Spec}\mathbb{Z}[x, y]/(x^2 + y^2 - 1)$'e giden morfizmalar, $X$ üzerindeki fonksiyonların $a^2 + b^2 = 1$ olan $(a, b)$ ikilileridir. $X = \operatorname{Spec}\mathbb{Q}$ için bunlardan biri $(3/5, 4/5)$'tir.
:::

::: check chk:aff-duality
1. $\operatorname{Spec}\mathbb{F}_5$'ten $\operatorname{Spec}\mathbb{Z}[i]$'ye kaç morfizma vardır? $\operatorname{Spec}\mathbb{F}_3$'ten kaç tane vardır?
2. Bir $X$ yerel halkalı uzayından $\operatorname{Spec}\mathbb{Z}[t, t^{-1}]$'e giden morfizmaları $X$ üzerindeki fonksiyonlarla betimleyin.
3. $\mathbb{Z} \to \mathbb{Q}$ homomorfizması bir $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$ morfizması verir. Görüntüsü nedir? Görüntü açık mı, kapalı mıdır?
4. $\operatorname{Spec}\mathbb{F}_2$'den $\operatorname{Spec}\mathbb{Q}$'ya bir morfizma var mıdır? $\operatorname{Spec} 0$'dan bir morfizma var mıdır?
:::
