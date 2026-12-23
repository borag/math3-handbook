---
title: "Kesişim sayısı"
source: content/G7-algebraic-varieties/07-bezout-theorem/02-bzt-number.md
source_hash: "4a2fa237"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım

Ortak bir $p$ noktasının yakınında $f = 0$ ve $g = 0$ eğrilerinin kendilerine ait bir halkası vardır: düzlemin $p$'deki yerel halkasının $f$ ve $g$ modülündeki hâli. $f = y - x^2$ parabolü ve $g = y$ doğrusu için bu halka, $k$ üzerindeki boyutu $2$ olan $k[x]/(x^2)$'dir. $g = y - x$ için, boyutu $1$ olan $k$'dir. Sayı olarak bu boyutu alırız.

$\mathcal{O}_p = \mathcal{O}_{\mathbb{P}^2, p}$, düzlemin $p$'deki yerel halkası olsun. Derecesi $d$ olan bir $F$ formu bir fonksiyon değildir, ama $L$, $L(p) \ne 0$ olan bir doğrusal formsa $F/L^d$, $\mathcal{O}_p$'nin içindedir. Başka bir $L'$ seçimi $F/L^d$'yi $(L/L')^d$ tersinir elemanıyla çarpar. Demek ki dereceleri $d$ ve $e$ olan, sıfırdan farklı $F$ ve $G$ formları için
$$ (F, G)_p = \left( \frac{F}{L^d}, \frac{G}{L^e} \right) \subseteq \mathcal{O}_p $$
ideali $L$'ye bağlı değildir.

::: definition def:bzt-number (Kesişim sayısı)
$F$ ve $G$, $k[x, y, z]$ içinde sıfırdan farklı formlar ve $p \in \mathbb{P}^2$ olsun. Katlı çarpanlara ve ortak çarpanlara izin verilir. $F$ ve $G$ için $p$'deki **iki düzlem eğrisinin kesişim sayısı** (intersection number of two plane curves) şudur:
$$ i_p(F, G) = \dim_k \mathcal{O}_p/(F, G)_p , $$
bu, $\ge 0$ olan bir tam sayı ya da $\infty$'dur. Sıfırdan farklı $f, g \in k[x, y]$ polinomları ve $p \in \mathbb{A}^2$ için $i_p(f, g) = \dim_k \mathcal{O}_{\mathbb{A}^2, p}/(f, g)$ koyarız.
:::

::: lean def:bzt-number
:::

İki biçim uyuşur. $p = [a : b : 1]$ ise $L = z$ alın. O zaman $\mathcal{O}_p$, $k[x, y]$'nin $(a, b)$'ye ait maksimal idealdeki yerelleştirmesidir (@prop:mrat-local-ring) ve $F/z^d$, $f = F(x, y, 1)$ homojenlikten çıkarılmış hâlidir. Demek ki $i_p(F, G) = i_{(a, b)}(f, g)$'dir ve aynısı öteki afin parçalarda da geçerlidir. $\mathbb{P}^2$'nin bir $T$ koordinat değişikliği bir $\mathcal{O}_{T(p)} \to \mathcal{O}_p$, $u \mapsto u \circ T$ izomorfizması verir. Bu, $(F, G)_{T(p)}$'yi $(F \circ T, G \circ T)_p$'ye taşır. Demek ki sayı koordinatlara bağlı değildir.

Bir doğru için sayıyı zaten biliyoruz. $f = y$ ve $p = (a, 0)$ olsun. O zaman $\mathcal{O}_p/(y, g)$, $k[x]_{(x - a)}$'nın $g(x, 0)$'a göre bölüm halkasıdır, dolayısıyla
$$ i_{(a, 0)}(y, g) = \text{şu polinomun sıfırının mertebesi: } g(x, 0) \text{, şu noktada: } x = a , $$ {#eq:bzt-line}
ve $g(x, 0) = 0$ ise bu, $\infty$'dur. Bir koordinat değişikliğinden sonra bu, keyfî bir doğru için @prop:pcrv-lines önermesindeki sayıdır.

::: proposition prop:bzt-finite (Sayının ne zaman sıfır ya da sonsuz olduğu) {lean="none: the Lean files define the intersection number as a dimension over k, but its finiteness needs the Nullstellensatz for the ideal (f, g) in the local ring, which Mathlib does not give as a short proof"}
$F$ ve $G$, $k[x, y, z]$ içinde sıfırdan farklı formlar ve $p \in \mathbb{P}^2$ olsun.

1. Ancak ve ancak $F(p) \ne 0$ ya da $G(p) \ne 0$ ise $i_p(F, G) = 0$ olur.
2. $i_p(F, G)$ ancak ve ancak $F$ ve $G$'nin $p$'de sıfır olan ortak bir indirgenemez çarpanı yoksa sonludur.
:::

::: proof
$p$ bir afin parçanın orijini, $f$ ve $g$ de homojenlikten çıkarılmış hâller olsun. $\mathcal{O} = k[x, y]_{(x, y)}$ ve maksimal ideali $\mathfrak{m} = (x, y)\mathcal{O}$ olsun. $F$'nin $p$'de sıfır olan indirgenemez bir çarpanı, $f$'nin orijinde sıfır olan indirgenemez bir çarpanı olur; tersi yönde de öyledir (@lem:pvar-homogenization).

*Madde 1.* Bölüm halkası ancak ve ancak $(f, g) = \mathcal{O}$ ise $0$'dır. Bir yerel halkada bu, $f$ ya da $g$'nin bir tersinir eleman olması, yani orijinde $0$ olmaması demektir.

*Madde 2, ortak bir çarpan.* $h$, $h(0, 0) = 0$ olan ortak bir indirgenemez çarpan olsun ve $\mathcal{O}/(f, g)$'nin sonlu bir $N$ boyutu olduğunu varsayın. O zaman onun $M = \mathcal{O}/(h)$ bölüm halkasının boyutu en çok $N$'dir. Nakayama lemması gereğince (@thm:jrad-nakayama) $M \supseteq \mathfrak{m}M \supseteq \mathfrak{m}^2M \supseteq \cdots$ zinciri $0$'a ulaşana dek kesin azalandır. Demek ki $\mathfrak{m}^NM = 0$'dır ve $x^N$ ile $y^N$, $h\mathcal{O}$'nun içindedir. Paydaları kaldırın: $u$ ve $a$ polinomlarıyla $ux^N = ha$ ve $u(0, 0) \ne 0$. İndirgenemez $h$, $u$'yu bölmez, dolayısıyla $x$'i böler. Aynı biçimde $y$'yi böler. Bu imkânsızdır.

*Madde 2, ortak çarpan yok.* $c$, $f$ ve $g$'nin bir en büyük ortak böleni olmak üzere $f = cf_1$ ve $g = cg_1$ yazın. Varsayım gereğince $c(0, 0) \neq 0$'dır. Demek ki $c$, $\mathcal{O}$'nun bir tersinir elemanıdır ve $(f, g)\mathcal{O} = (f_1, g_1)\mathcal{O}$'dur. $V(f_1, g_1)$ kümesi sonludur (@prop:avar-plane-closed). $u(0, 0) \neq 0$ olan ve $V(f_1, g_1)$'in orijin dışındaki noktalarında sıfır olan bir $u$ polinomu seçin. O zaman $ux$ ve $uy$, $V(f_1, g_1)$ üzerinde sıfırdır. Nullstellensatz gereğince (@thm:avar-dictionary) $(ux)^N, (uy)^N \in (f_1, g_1)$ olan bir $N$ vardır. $u$, $\mathcal{O}$'nun bir tersinir elemanı olduğundan $x^N$ ve $y^N$'nin ikisi de $(f, g)\mathcal{O}$'nun içindedir.

Demek ki $\mathcal{O}/(f, g)$, $\mathcal{O}/(x^N, y^N)$'nin bir bölüm halkasıdır. $k[x, y]/(x^N, y^N)$'de sabit terimi sıfırdan farklı olan her polinom tersinirdir, çünkü bir sabit artı nilpotent bir elemandır. Bu nedenle bu halka zaten $\mathcal{O}/(x^N, y^N)$'dir. Boyutu $N^2$'dir.
:::

## Tek terimlileri saymak

::: example ex:bzt-cusp-node (Bir sivri nokta ve bir düğüm)
$F = y^2z - x^3$ ve $G = y^2z - x^3 - x^2z$ olsun. Orijinde $g - f = -x^2$'dir, dolayısıyla ideal şudur:
$$ (y^2 - x^3, x^2) = (y^2, x^2) . $$
Bölüm halkasının tabanı $1, x, y, xy$'dir ve sayı $4$'tür.

Ortak bir noktada $x^2z = 0$'dır. $z = 0$ ise, $F = 0$ olduğundan $x = 0$'dır. Demek ki öteki biricik ortak nokta $q = [0 : 1 : 0]$'dır. $y = 1$ parçasında denklemler $z = x^3$ ve $z = x^3 + x^2z$'dir. İdeal $(z - x^3, x^2z) = (z - x^3, x^5)$'tir ve bölüm halkası $k[x]/(x^5)$'tir. Demek ki $i_q(F, G) = 5$ ve $4 + 5 = 9 = 3 \cdot 3$'tür. Bu, her karakteristikte geçerlidir (@fig:bzt-cusp-node).
:::

::: figure fig:bzt-cusp-node {fig=g7-bzt-cusp-node width=0.95}
Düzlemin iki afin parçasında $y^2 = x^3$ sivri noktalı eğrisi ve $y^2 = x^3 + x^2$ düğümlü eğrisi (kesikli). Solda, orijinde $4$ sayısıyla $z = 1$ parçası, sağda, $[0 : 1 : 0]$ noktasında $5$ sayısıyla $y = 1$ parçası. Parçaların hiçbiri iki noktayı birden göstermez.
:::

Genel olarak tek terimlilerden oluşan bir taban bir merdivene benzer. Orijindeki ikinci bir çift bunu gösterir: $f = y^2 - x^3$ ve $g = x^2y$. Burada $y^2$, $x^3$'e eşittir ve $x^5 = x^2y^2 = 0$ ve $y^3 = x^3y = 0$'dır. Demek ki şu yedi tek terimli
$$ 1, \; x, \; x^2, \; x^3, \; x^4, \; y, \; xy $$
bölüm halkasını gerer. @sec:bzt-rules kısmında sayının $7$ olduğunu göreceğiz, dolayısıyla bunlar bir tabandır (@fig:bzt-stairs).

::: figure fig:bzt-stairs {fig=g7-bzt-stairs width=0.85}
$a$ sütunundaki ve $b$ satırındaki kutu $x^ay^b$'yi gösterir. Dolu kutular $\mathcal{O}/(f, g)$'nin bir tabanını verir; solda $(y^2 - x^3, x^2)$ için, sağda $(y^2 - x^3, x^2y)$ için. Öteki tek terimliler bölüm halkasında $0$'dır ya da, sağdaki $y^2 = x^3$ gibi, tabandakilerden birine eşittir.
:::

::: check chk:bzt-number
1. $i_p(y - x^2, y - x^3)$'ü $p = (0, 0)$'da ve $p = (1, 1)$'de hesaplayın.
2. $i_p(xy, xz)$ hangi $p$ noktaları için sonsuzdur?
:::
