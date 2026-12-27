---
title: "Temsiller ve karakterler"
source: content/G12-lie-groups/06-representations-su2/02-sutw-representations.md
source_hash: "3054fb76"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde $dg$, kompakt bir $G$ grubunun toplam kütlesi $1$ olan Haar ölçüsüdür (@thm:lhaa-haar). Başka bir şey söylemedikçe vektör uzayları karmaşıktır ve bir iç çarpım ikinci yerde doğrusaldır.

::: definition def:sutw-representation (Sürekli temsil)
$G$ bir Lie grubu ve $V$ sonlu boyutlu bir gerçek ya da karmaşık vektör uzayı olsun. $G$'nin $V$ üzerinde bir **sürekli temsil**i (continuous representation), $G$'den $GL(V)$'ye sürekli bir homomorfizmadır. $v \in V$'nin $g \in G$ altındaki görüntüsü için $gv$ yazarız.

$V$ sonsuz boyutlu bir Hilbert uzayıysa her $g$, $(gh)v = g(hv)$ ve $ev = v$ olmak üzere, sınırlı bir doğrusal dönüşümle etki etmelidir. $G$'den $V$'ye $g \mapsto gv$ dönüşümü her $v \in V$ için sürekli olmalıdır.
:::

::: lean def:sutw-representation
:::

Sonlu boyutta her $v$ için olan koşul birincisiyle aynıdır: onu bir tabanın vektörlerine uygulayın. Bu bölümde, Kısım 6.6 ve 6.7'deki fonksiyon uzayları dışında, her temsil sonlu boyutludur.

İki temsil arasındaki bir $A \colon V \to W$ doğrusal dönüşümü, bütün $g$ ve $v$ için $A(gv) = g(Av)$ ise bir [$G$-dönüşümü]{.idx}dür. Birebir örten bir $G$-dönüşümü varsa temsiller izomorftur. Değişmez alt uzaylar ve indirgenemez temsiller @sec:lhaa-averaging kısmında tanımlanmıştır. $G$ kompaktsa $V$'nin değişmez bir iç çarpımı vardır (@thm:lhaa-averaging) ve $V$ indirgenemez temsillerin bir direkt toplamıdır (@cor:lhaa-complete-reducibility).

$V$ ve $W$'den yeni temsiller yaparız. $V \oplus W$ üzerinde grup iki parçada da etki eder. [[tensor-product|Tensör çarpımı]] ve [[dual-space|dual uzay]] üzerinde $g(v \otimes w) = gv \otimes gw$ ve $(g\varphi)(v) = \varphi(g^{-1}v)$ ile, $A \colon V \to W$ doğrusal dönüşümleri üzerinde $gAg^{-1}$ ile etki eder. Ters eleman, ikinci kuralı bir homomorfizma yapar. $\operatorname{Sym}^2 V$ [[symmetric-power|simetrik kuvveti]] ve $\Lambda^2 V$ [[exterior-power|dış kuvveti]], $s(v \otimes w) = w \otimes v$ olmak üzere $V \otimes V$'nin $\frac12(1 \pm s)$ izdüşümlerinin görüntüleridir. Aynı biçimde $\operatorname{Sym}^n V$, $V^{\otimes n}$'nin bütün permütasyonların sabit tuttuğu parçasıdır. $s$ bir $G$-dönüşümü olduğundan temsil olarak $V \otimes V = \operatorname{Sym}^2 V \oplus \Lambda^2 V$'dir.

::: proposition prop:sutw-schur (Schur lemması)
$V$ ve $W$, $G$'nin sonlu boyutlu indirgenemez karmaşık temsilleri olsun.

1. Bir $A \colon V \to W$ $G$-dönüşümü ya $0$'dır ya da birebir örtendir.
2. Bir $A \colon V \to V$ $G$-dönüşümü, bir $c \in \mathbb{C}$ sayısıyla $c \cdot 1$'dir.
:::

::: proof
$A$'nın çekirdeği ve görüntüsü değişmezdir. $A \ne 0$ ise çekirdek $0$, görüntü $W$'dir. 2. maddede $c$, $A$'nın bir özdeğeri olsun. O zaman $A - c \cdot 1$, birebir örten olmayan bir $G$-dönüşümüdür, dolayısıyla 1. madde gereğince $0$'dır.
:::

::: lean prop:sutw-schur
:::

Bu, gruplar için [[schur-lemma|Schur lemmasıdır]]. $V_i$'ler indirgenemez olmak üzere $V = V_1 \oplus \dots \oplus V_r$ ve $W$ indirgenemez ise, $W \to V$ $G$-dönüşümleri bir uzay oluşturur ve bu uzayın boyutu, $V_i$'lerden $W$'ye izomorf olanların sayısıdır. Demek ki bu sayı yalnızca $V$'ye bağlıdır. Buna $W$'nin $V$'deki katlılığı deriz.

::: lemma lem:sutw-orthogonal (Ortogonal parçalar) {lean="none: this library has not stated it yet"}
$U$ ve $W$, değişmez iç çarpımlı bir $V$ temsilinin indirgenemez alt uzayları olsun; burada $V$ bir Hilbert uzayı olabilir, $U$ ve $W$ ise sonlu boyutludur. $U$ ve $W$ izomorf değilse $U \perp W$'dir.
:::

::: proof
$W$ üzerine dik izdüşüm bir $G$-dönüşümüdür, çünkü $W$ ve $W^\perp$ değişmezdir. @prop:sutw-schur gereğince bunun $U \to W$ kısıtlaması $0$'dır.
:::

::: definition def:sutw-character (Karakter)
$V$, $G$'nin sonlu boyutlu bir karmaşık sürekli temsili olsun. $V$ ile verilen bir **sürekli temsilin karakteri** (character of a continuous representation), $\chi_V(g)$, $g$'nin $V$ üzerindeki izi olmak üzere $\chi_V \colon G \to \mathbb{C}$ fonksiyonudur.
:::

::: lean def:sutw-character
:::

Karakter süreklidir, $\chi_V(e) = \dim V$ ve $\chi_V(hgh^{-1}) = \chi_V(g)$'dir. Son özelliği olan bir fonksiyona [sınıf fonksiyonu]{.idx} denir. İzomorf temsillerin karakteri aynıdır. Blok matrislerin izlerinden şunu elde ederiz:
$$ \chi_{V \oplus W} = \chi_V + \chi_W , \qquad \chi_{V \otimes W} = \chi_V\chi_W , \qquad \chi_{V^*}(g) = \chi_V(g^{-1}) . $$ {#eq:sutw-character-rules}

$G$ kompakt olsun. Değişmez bir iç çarpım için bir ortonormal tabanda her $g$ üniter bir matristir, dolayısıyla köşegenleştirilebilirdir ve $\lambda_1, \dots, \lambda_n$ özdeğerlerinin mutlak değeri $1$'dir. Demek ki $\chi_{V^*} = \overline{\chi_V}$'dir. $g$'nin özdeğerleri $\operatorname{Sym}^2 V$ üzerinde $i \le j$ olan, $\Lambda^2 V$ üzerinde $i < j$ olan $\lambda_i\lambda_j$'lerdir. O hâlde
$$ \chi_{\operatorname{Sym}^2 V}(g) = \tfrac12\big( \chi_V(g)^2 + \chi_V(g^2) \big) , \qquad \chi_{\Lambda^2 V}(g) = \tfrac12\big( \chi_V(g)^2 - \chi_V(g^2) \big) . $$ {#eq:sutw-squares}

::: example ex:sutw-circle (Çember)
$G = U(1)$ çember grubu olsun. $V$ indirgenemezse, $G$ değişmeli olduğundan her $g$'nin kendisi bir $G$-dönüşümüdür. Demek ki $g$ bir skalerle etki eder ve $\dim V = 1$'dir. Sürekli $U(1) \to \mathbb{C}^\times$ homomorfizmaları, $k \in \mathbb{Z}$ olmak üzere $e^{it} \mapsto e^{ikt}$'dir: bir $t \mapsto e^{ct}$ tek parametreli grubunun periyodu ancak ve ancak $c \in i\mathbb{Z}$ ise $2\pi$'dir.
:::

::: pitfall pit:sutw-real (Gerçek uzaylar)
@prop:sutw-schur önermesinin 2. maddesi gerçek vektör uzayları için yanlıştır. Düzlemin dönmeleri $\mathbb{R}^2$ üzerinde etki eder ve bu temsil indirgenemezdir. Ama her dönme bütün ötekilerle değişmelidir. $\mathbb{C}^2$ [[complexification|karmaşıklaştırması]] üzerinde bunların ortak $(1, \pm i)$ özvektörleri vardır, dolayısıyla $\mathbb{C}^2$ parçalara ayrılır.
:::

::: check chk:sutw-representations
1. $SO(3)$, $V = \mathbb{C}^3$ üzerinde etki etsin. $\theta$ açılı dönmede $\chi_V$ nedir, $\chi_{V \otimes V}$ nedir?
2. $V \to W$ doğrusal dönüşümleri üzerindeki $A \mapsto gAg^{-1}$'in $V^* \otimes W$'ye izomorf olduğunu gösterin.
3. $V$ indirgenemez olsun. Kaç tane $V \oplus V \to V \oplus V$ $G$-dönüşümü vardır, yani bu uzayın boyutu nedir?
:::
