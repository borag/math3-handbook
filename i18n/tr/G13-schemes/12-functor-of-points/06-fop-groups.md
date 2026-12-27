---
title: "Grup şemaları"
source: content/G13-schemes/12-functor-of-points/06-fop-groups.md
source_hash: "30710a84"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Her test şeması için bir grup

Çember ve $\operatorname{GL}_n$ her halka için bir grup verir. Uzayların noktaları işe yarar bir biçimde bir grup oluşturmaz, dolayısıyla grubu funktörün üzerine koyarız.

::: definition def:fop-group-scheme (Grup şeması)
$S$ üzerinde bir **grup şeması** (group scheme), $G(T) \to G(T')$ dönüşümleri homomorfizma olacak biçimde, her $T$ $S$-şeması için $G(T)$ üzerinde bir grup yapısı taşıyan bir $G$ $S$-şemasıdır. *Grup şemalarının bir homomorfizması* $G \to H$, bütün $G(T) \to H(T)$ dönüşümleri grup homomorfizması olan bir $S$-morfizmasıdır.
:::

::: lean def:fop-group-scheme
:::

Yoneda lemması gereğince bu, üç morfizmayla aynı şeydir. $G(T) \times G(T) \to G(T)$ çarpmaları, $G \times_S G$'nin funktöründen $h_G$'ye giden bir doğal dönüşüm oluşturur (@eq:fpr-functor-base). Demek ki tek bir $m : G \times_S G \to G$ morfizmasından gelirler. Etkisiz elemanlar bir $e : S \to G$ morfizmasından, tersler ise bir $G \to G$ morfizmasından gelir. Bir grubun yasaları morfizmalar arasında eşitliklere dönüşür, örneğin $m \circ (m \times \operatorname{id}) = m \circ (\operatorname{id} \times m)$. $S = \operatorname{Spec} k$ ise, @thm:fop-rings gereğince, $A$ $k$-cebirleri için $G(A)$ gruplarını vermek yeter. Afin $G = \operatorname{Spec} B$ için $m$ morfizması bir $B \to B \otimes_k B$ homomorfizmasıdır.

::: example ex:fop-groups (Dört grup şeması)
| Grup şeması | $A$'daki noktalar | Halka | $m$'nin homomorfizması |
| --- | --- | --- | --- |
| $\mathbb{G}_a$ | toplamayla $A$ | $k[x]$ | $x \mapsto x \otimes 1 + 1 \otimes x$ |
| $\mathbb{G}_m$ | $A^\times$ | $k[x, x^{-1}]$ | $x \mapsto x \otimes x$ |
| $\operatorname{GL}_n$ | tersinir matrisler | $k[x_{ij}, 1/\det]$ | $x_{ij} \mapsto \sum_l x_{il} \otimes x_{lj}$ |
| $C$ çemberi | $x^2 + y^2 = 1$ | $k[x, y]/(x^2 + y^2 - 1)$ | $x \mapsto x \otimes x - y \otimes y$, $y \mapsto x \otimes y + y \otimes x$ |

Determinant bir $\operatorname{GL}_n \to \mathbb{G}_m$ homomorfizmasıdır. $A^\times \to A^\times$, $a \mapsto a^2$ dönüşümü bir $\mathbb{G}_m \to \mathbb{G}_m$ homomorfizmasıdır.
:::

::: pitfall pit:fop-point-set (Noktalar kümesi bir grup değildir)
$\mathbb{G}_a = \mathbb{A}^1_k$ uzayının noktalarının işe yarar bir toplaması yoktur. $\mathbb{G}_a \times_k \mathbb{G}_a$'nın bir noktası, bir nokta ikilisinden daha fazlasıdır: iki jenerik noktanın ikilisinin üzerinde, düzlemin jenerik noktası ve sonsuz sayıda eğrinin jenerik noktaları bulunur. $m$ morfizması düzlemin jenerik noktasını $\mathbb{A}^1_k$'nin jenerik noktasına gönderir, ama $x + y = 0$ eğrisinin jenerik noktasını $0$ noktasına gönderir. Demek ki bir nokta ikilisinin toplamı yoktur.
:::

## Çekirdekler ve birim kökler

Bir $f : G \to H$ homomorfizması için $\ker(G(T) \to H(T))$ grupları, $f$'nin ve $e : S \to H$'nin $G \times_H S$ lif çarpımının değerleridir. Demek ki $f$'nin çekirdeği yine bir grup şemasıdır; $H$ ayrılmış ise $f$'nin etkisiz eleman üzerindeki kapalı lifidir.

::: definition def:fop-mu (Birim kökler) {lean="none: Mathlib has the group of roots of unity of one ring, but not the scheme"}
$n \ge 1$ olsun. $S$ üzerinde $\mu_n$ **$n$. dereceden birim kökler şeması** (scheme of n-th roots of unity), $\mathbb{G}_m \to \mathbb{G}_m$, $a \mapsto a^n$'nin çekirdeğidir. Demek ki
$$ \mu_n(A) = \{ a \in A : a^n = 1 \} , \qquad \mu_n = \operatorname{Spec} k[x]/(x^n - 1) \quad\text{şu taban için: } S = \operatorname{Spec} k . $$ {#eq:fop-mu}
:::

Halka $k$ üzerinde serbesttir ve tabanı $1, x, \dots, x^{n - 1}$'dir. Demek ki $\mu_n$, dereceleriyle ve katlılıklarıyla sayılan $n$ noktanın düz bir ailesidir. @fig:fop-mu, $\mu_3$'ü dört asal sayı üzerinde gösterir.

::: figure fig:fop-mu {fig=g13-fop-mu width=0.95}
$2$, $3$, $5$ ve $7$ asalları üzerinde $\mu_3$ şeması. $x^3 - 1$'i bir program çarpanlarına ayırdı. $2$ ve $5$ üzerinde derecesi $1$ olan bir nokta ve derecesi $2$ olan bir nokta, $3$ üzerinde üç katlı tek bir nokta, $7$ üzerinde ise üç nokta vardır.
:::

::: example ex:fop-mu-two (Birin karekökleri)
$A = \mathbb{Z}/5, \mathbb{Z}/7, \mathbb{Z}/8, \mathbb{Z}/9$ için $\mu_2(A)$ grubunun sırasıyla $2, 2, 4, 2$ elemanı vardır. $\mathbb{Z}/8$'de tek sayıların dört sınıfının hepsinin karesi $1$'dir. $\mu_2 = \operatorname{Spec}\mathbb{Z}[x]/(x^2 - 1)$ şeması, $x = 1$ ve $x = -1$ kesitlerinin birleşimidir ve bunlar $2$ asalı üzerinde kesişir.
:::

$p$ bir asal sayı ve $k$, içinde $p = 0$ olan bir halka olsun. O zaman her $k$-cebirinde $(a + b)^p = a^p + b^p$'dir. Demek ki $a \mapsto a^p$ *Frobenius dönüşümü* bir $\mathbb{G}_a \to \mathbb{G}_a$ homomorfizmasıdır. Çekirdeği şudur:
$$ \alpha_p = \operatorname{Spec} k[x]/(x^p) , \qquad \alpha_p(A) = \{ a \in A : a^p = 0 \} . $$ {#eq:fop-alpha}
$k$ bir cisim ise, $k$ üzerindeki her $K$ cismi için $\alpha_p(K)$ aşikâr gruptur. Yalnız bir elemanı olan bir grup sıkıcı görünür, ama $\alpha_p$ şeması $\operatorname{Spec} k$ değildir: örneğin $\alpha_p(k[\varepsilon]) \cong k$'dir. $\mu_n$ şeması her taban üzerinde vardır, $\alpha_p$ ise yalnızca $p = 0$ olan yerde vardır.

## Pürüzsüz ya da değil

Karakteristiği $p$ olan bir cisim üzerinde $\mu_p = \operatorname{Spec} k[x]/((x - 1)^p)$ şeması indirgenmiş değildir, dolayısıyla pürüzsüz değildir. Aynısı $\alpha_p$ için de geçerlidir. $0$ karakteristiğinde, Cartier'nin adını taşıyan bir teorem gereğince, bu olamaz.

::: theorem thm:fop-cartier (Cartier) {lean="none: stated here, not proved"}
$k$, karakteristiği $0$ olan bir cisim ve $G$, $k$ üzerinde yerel olarak sonlu tipli bir grup şeması olsun. O zaman $G$, $k$ üzerinde pürüzsüzdür.
:::

Bir ispat için bkz. [@stacksproject2026, Etiket 047N]. Fikir şudur: $k$'nin bir cebirsel kapanışına taban değişiminden sonra ötelemeler $e$'yi öteki her kapalı noktaya götürür, dolayısıyla diferansiyeller demeti serbesttir ve $0$ karakteristiğinde serbest bir diferansiyeller demeti pürüzsüzlük verir. Demek ki $\mathbb{Q}$ üzerinde, çözümleri her $\mathbb{Q}$-cebirinde bir grup oluşturan bir polinom denklemleri sistemi, pürüzsüz bir şema tanımlar. Hiçbir türev hesaplamak gerekmez.

$k$ üzerindeki bir grup şemasının $T_eG$ teğet uzayı bir vektör uzayıdır ve @ex:fop-tangent-groups gereğince $\operatorname{GL}_n$ için bütün matrislerden oluşur. Matrislerin komütatörü de gruptan gelir ve $T_eG$'yi bir Lie cebiri yapar (A9).

::: check chk:fop-groups
1. $\operatorname{GL}_2$'nin ters alma dönüşümünü $k[x_{ij}, 1/\det]$ halkasının bir homomorfizması olarak yazın.
2. $\mathbb{F}_2$ üzerinde $a \mapsto 1 + a$ bir $\alpha_2 \to \mu_2$ homomorfizması mıdır? Bunu $A = \mathbb{F}_2[s, t]/(s^2, t^2)$ üzerinde test edin.
3. $\mu_6$'nın $p$ üzerindeki lifi hangi $p$ asalları için indirgenmiştir?
4. Bir $k$ cismi üzerinde $T_1\mu_n$'yi bulun. Ne zaman $0$ değildir?
:::
