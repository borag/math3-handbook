---
title: Tarski teoremi
source: content/F2-logic/11-incompleteness/05-inc-tarski.md
source_hash: "14163455"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5, bir yapıda doğruluğu formüller üzerinde özyineleme ile tanımladı (@def:fol-satisfaction). Bu tanım üst dilde yazılmıştır. $\mathcal{L}_A$ dilinin kendisi, Gödel numaraları aracılığıyla $\mathfrak{N}$ içindeki doğruluğu tanımlayabilir mi? Şunu alın:
$$ \mathrm{Tr} = \{ \ulcorner \sigma \urcorner : \sigma \text{ bir } \mathcal{L}_A \text{ cümlesidir ve } \mathfrak{N} \models \sigma \} . $$
Soru, $\mathrm{Tr}$ kümesinin $\mathfrak{N}$ içinde tanımlanabilir bir küme olup olmadığıdır (@def:dfn-definable).

::: theorem thm:inc-tarski (Tarski teoremi)
$\mathrm{Tr}$ kümesi $\mathfrak{N}$ içinde tanımlanamaz: “$\mathfrak{N} \models \mathrm{True}[n]$ ancak ve ancak $n \in \mathrm{Tr}$ ise geçerlidir” koşulunu bütün $n$ için birden sağlayan bir $\mathrm{True}(y)$ $\mathcal{L}_A$ formülü yoktur.
:::

::: proof
$\mathrm{True}(y)$ formülünün $\mathrm{Tr}$ kümesini tanımladığını varsayalım. Köşegen lemmasını (@thm:inc-diagonal) $\neg \mathrm{True}(y)$ formülüne uygulayın. Bu, şu özelliğe sahip bir $\lambda$ cümlesi verir:
$$ \mathsf{Q} \vdash \lambda \leftrightarrow \neg \mathrm{True}(\overline{\ulcorner \lambda \urcorner}) . $$
$\mathsf{Q}$ aksiyomlarının her biri $\mathfrak{N}$ içinde doğrudur, bu yüzden sağlamlık teoremi (@thm:fnd-soundness) gereğince bu iki yönlü koşullu önerme $\mathfrak{N}$ içinde doğrudur. $\overline{\ulcorner \lambda \urcorner}$ sayı teriminin $\mathfrak{N}$ içindeki değeri $\ulcorner \lambda \urcorner$ sayısıdır. Böylece
$$ \mathfrak{N} \models \lambda \iff \mathfrak{N} \not\models \mathrm{True}[\ulcorner \lambda \urcorner] \iff \ulcorner \lambda \urcorner \notin \mathrm{Tr} \iff \mathfrak{N} \not\models \lambda , $$
olur. Burada ikinci adım $\mathrm{True}$ formülünün $\mathrm{Tr}$ kümesini tanımlamasını, üçüncü adım ise $\mathrm{Tr}$ kümesinin tanımını kullanır. Bu bir çelişkidir.
:::

$\lambda$ cümlesi “Ben doğru değilim” der. Bu, “bu cümle yanlıştır” diyen yalancı paradoksudur ve Gödel numaralarıyla kesin hâle getirilmiştir (@fig:inc-tarski). Doğal dilde paradoks, “doğru” sözcüğünün dikkatsizce kullanılamayacağını gösterir. Aritmetikte bu bir ispattır ve $\mathrm{True}$ formülünün var olmadığını gösterir. Bu sonuca **doğruluğun tanımlanamazlığı** (undefinability of truth) denir.

::: figure fig:inc-tarski {fig=f2-inc-tarski width=0.95}
Yalancı cümle. Köşegen lemması, $\neg \mathrm{True}(y)$ formülüne uygulandığında $\neg \mathrm{True}(\overline{\ulcorner \lambda \urcorner})$ formülüne denk bir $\lambda$ cümlesi verir. $\lambda$ doğruysa numarası $\mathrm{Tr}$ içinde değildir, yani $\lambda$ yanlıştır. $\lambda$ yanlışsa numarası $\mathrm{Tr}$ içindedir, yani $\lambda$ doğrudur. Bu yüzden hiçbir $\mathrm{True}$ formülü $\mathrm{Tr}$ kümesini tanımlamaz.
:::

İspat yalnızca köşegen lemmasını ve $\mathsf{Q}$'nun $\mathfrak{N}$ içindeki sağlamlığını kullanır. Bu yüzden bir sabit noktanın bulunduğu her yapı için geçerlidir. Bir dil için doğruluk, üst dilin @def:fol-satisfaction içinde yaptığı gibi, daha güçlü bir dilde tanımlanabilir ama dilin kendisinde tanımlanamaz.

Tarski teoremi zaten bir eksiklik biçimi verir. $\mathsf{Q}$ içinde temsil edilen her küme, $\mathfrak{N}$ içinde aynı formülle tanımlanır. Dolayısıyla $\mathrm{Tr}$ temsil edilemez ve @prop:inc-representability gereğince hiçbir program ona karar vermez. $T$, aksiyomları $\mathfrak{N}$ içinde doğru olan ve aksiyom kümesi karar verilebilir olan bir teori olsun. $T$'nin ispatladığı cümlelerin Gödel numaralarından oluşan küme, @sec:inc-statements içindeki $\mathrm{Prf}_T$ formülünden kurulan bir formülle $\mathfrak{N}$ içinde tanımlanabilir. Bu küme sağlamlık gereğince $\mathrm{Tr}$ içinde yer alır ve ona eşit değildir. Yani bazı doğru cümleler $T$'nin teoremi değildir. @sec:inc-statements böyle bir cümle bulur ve $T$'nin $\mathfrak{N}$ içinde doğru olduğu varsayımını kaldırır.

::: check chk:inc-tarski
1. @thm:inc-tarski ispatı, $\mathfrak{N}$'nin $\mathsf{Q}$ için bir model olduğunu nerede kullanır?
2. Doğru sınırlı cümlelerin Gödel numaralarından oluşan küme, @alg:pa-delta-zero gereğince karar verilebilirdir. Bu neden @thm:inc-tarski ile çelişmez?
3. $X$, $\mathfrak{N}$ içinde yanlış olan cümlelerin Gödel numaralarından oluşan küme olsun. $X$ kümesi $\mathfrak{N}$ içinde tanımlanabilir mi?
:::
