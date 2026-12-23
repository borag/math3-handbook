---
title: Sigma-bir formülleri
source: content/F5-computability/09-incompleteness-theorems/01-ginc-sigma-one.md
source_hash: "6ac39967"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F2, $\mathsf{Q}$ teorisinin her sınırlı cümleye karar verdiğini gösterdi (@prop:pa-delta-zero-absolute). Sınırlı bir formülün önüne konan sınırsız tek bir $\exists$, bunun yarısını korur: $\mathsf{Q}$, cümle doğru olduğunda onu ispatlar. Bu bölümün ispatları bu yarıyı kullanır.

::: definition def:ginc-sigma-one ($\Sigma_1$ formülü)
$\mathcal{L}_A$ dilinin **$\Sigma_1$ formülü** ($\Sigma_1$ formula), $\varphi$ sınırlı (@def:pa-delta-zero) olmak üzere $\exists y_1 \cdots \exists y_n \, \varphi$ biçimindeki formüldür. $\Pi_1$ formülü, $\varphi$ sınırlı olmak üzere $\forall y_1 \cdots \forall y_n \, \varphi$ biçimindeki formüldür. Bir $R \subseteq \mathbb{N}^k$ bağıntısını $\mathfrak{N}$ içinde bir $\Sigma_1$ formülü tanımlıyorsa, bu bağıntı $\Sigma_1$'dir.
:::

::: lean def:ginc-sigma-one
:::

Bir $\Sigma_1$ formülünün değillemesi bir $\Pi_1$ formülüne denktir. $\exists a \, \exists b \, (x = a \cdot a + b \cdot b)$ formülü iki kare toplamı olan sayıları tanımlar. Bu formül $\Sigma_1$'dir ve $a$ ile $b$ en çok $x$ olduğu için sınırlı bir formüle de denktir. $\exists x \, (x \cdot x = \overline{49})$ formülü bir $\Sigma_1$ cümlesidir. @fig:ginc-sigma-one, $x = 0, 1, 2, \dots$ örneklerini $7$ tanığına kadar kontrol eder.

::: figure fig:ginc-sigma-one {fig=f5-ginc-sigma-one width=1.0}
Bir $\Sigma_1$ cümlesi bir arama ile kontrol edilir. $\exists x \, (x \cdot x = \overline{49})$ için sınırlı kısım $x \cdot x = \overline{49}$, $x = 0, 1, 2, \dots$ değerlerinde karara bağlanır ve arama $7$ tanığında durur. $\exists x \, (x \cdot x = \overline{50})$ için arama hiç durmaz.
:::

::: theorem thm:ginc-sigma-one-complete ($\Sigma_1$-tamlık) {lean="none: Mathlib has no proof system for first order logic"}
$\mathfrak{N}$ içinde doğru olan her $\Sigma_1$ cümlesi $\mathsf{Q}$ içinde ispatlanabilir.
:::

::: proof
$\varphi$ sınırlı olmak üzere $\exists y_1 \cdots \exists y_n \, \varphi$ doğru olsun. O zaman bazı $m_1, \dots, m_n$ için $\mathfrak{N} \models \varphi[m_1, \dots, m_n]$ olur. @prop:pa-delta-zero-absolute gereğince $\mathsf{Q} \vdash \varphi(\bar{m}_1, \dots, \bar{m}_n)$ elde edilir. ${\exists}\mathrm{I}$ kuralını $n$ kez kullanmak $\mathsf{Q} \vdash \exists y_1 \cdots \exists y_n \, \varphi$ sonucunu verir.
:::

Bu özelliğe **$\Sigma_1$-tamlık** ($\Sigma_1$-completeness) denir. $\mathfrak{N} \models \mathsf{Q}$ olduğu için karşıtı da geçerlidir: bir $\Sigma_1$ cümlesi $\mathsf{Q}$ içinde ancak ve ancak doğru ise ispatlanabilir. Aynısı, teoremleri doğru olan ve $\mathsf{Q}$ teorisini kapsayan her tutarlı $T$ teorisi için de geçerlidir, örneğin $\mathsf{PA}$.

$\Pi_1$ cümleleri için bunun benzeri bir şey geçerli değildir. Doğru bir $\forall y \, \varphi(y)$ $\Pi_1$ cümlesinin sonsuz sayıda doğru örneği vardır ve her birinin bir ispatı vardır, ama bu ispatlar tek bir ispat oluşturmaz. @sec:ginc-halting, aksiyomları h.s. olan ve $\mathsf{Q}$ teorisini kapsayan her tutarlı $T$ teorisinin, bir $\Pi_1$ cümlesine denk olan doğru bir cümleyi ispatlayamadığını gösterir. Bu asimetri @thm:cenum-complement içindeki asimetridir: doğru $\Sigma_1$ cümleleri h.s.'dir, değillemelerinin ise olmadığı görülecektir.

@thm:ginc-sigma-one-complete ispatının kendisi bir algoritmadır. $(m_1, \dots, m_n)$ demetleri üzerinde eşleme fonksiyonunun sırasıyla yapılan bir arama bir tanık bulur ve @alg:pa-delta-zero onu doğrular. `examples/F5/arith` paketi bunu `Search` içinde yapar. $\exists x \, \exists y \, (x \cdot y = \overline{91} \wedge \bar{1} < x \wedge \bar{1} < y)$ cümlesi için arama $217$ kodunda $(13, 7)$ ikilisine ulaşır.

::: check chk:ginc-sigma-one
1. $\forall x < \bar{5} \, \exists y \, (x + y = \bar{5})$ bir $\Sigma_1$ formülü müdür? Bir $\Sigma_1$ formülüne denk midir?
2. $\mathsf{Q}$, $\exists x \, (S(x) = \bar{3})$ cümlesini ispatlar mı?
3. $\exists x \, (S(x) = 0)$ cümlesi $\Sigma_1$'dir. $\mathsf{Q}$ bunu ispatlar mı?
:::
