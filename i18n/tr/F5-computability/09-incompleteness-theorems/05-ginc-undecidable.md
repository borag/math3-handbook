---
title: Karar verilemez teoriler
source: content/F5-computability/09-incompleteness-theorems/05-ginc-undecidable.md
source_hash: "60ac0627"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:ginc-undecidable, $\mathsf{Q}$'yu içeren teorilerle ilgilidir. Bu kısım karar verilemezliği daha ileri götürür: yalnızca $\mathsf{Q}$ ile tutarlı olan teorilere ve yorumlar aracılığıyla tam sayılara ve rasyonel sayılara.

::: definition def:ginc-essentially-undecidable (Karar verilemez teori) {lean="none: Mathlib has no proof system for first order logic"}
Teoremlerinin kümesi karar verilebilir olmayan bir $T$ teorisine **karar verilemez teori** (undecidable theory) denir. Aynı dilde $T$'yi içeren her tutarlı $T' \supseteq T$ teorisi karar verilemez ise tutarlı bir $T$ teorisine **özünde karar verilemez** (essentially undecidable) denir.
:::

::: proposition prop:ginc-q-essentially ($\mathsf{Q}$ özünde karar verilemezdir) {lean="none: Mathlib has no proof system for first order logic"}
$\mathsf{Q}$ özünde karar verilemezdir. Üstelik $T \cup \mathsf{Q}$'nun tutarlı olduğu, $\mathcal{L}_A$ içindeki her $T$ teorisi karar verilemezdir. Özel olarak $\mathcal{L}_A$ içindeki geçerli cümlelerin kümesi karar verilemezdir.
:::

::: proof
İlk iddia @thm:ginc-undecidable teoreminin 1. maddesidir. İkinci iddia için $\bigwedge \mathsf{Q}$, $\mathsf{Q}$'nun sekiz aksiyomunun tümel evetlemesi olsun. O zaman ancak ve ancak $T \vdash \bigwedge \mathsf{Q} \to \sigma$ ise $T \cup \mathsf{Q} \vdash \sigma$ olur. $T$ karar verilebilir olsaydı, tutarlı olan ve $\mathsf{Q}$'yu içeren $T \cup \mathsf{Q}$ da karar verilebilir olurdu. Son iddia için $T = \emptyset$ alın.
:::

Son iddia, $\mathcal{L}_A$ dili için Church teoremidir (@thm:rice-church). Bölüm 7 bunu Turing makinelerinin çalışmalarından ispatlamıştı. Burada ise @cor:inc-church gibi aritmetikten gelir. İspat $\mathsf{Q}$'nun sonlu olmasını gerektirir. Yine de $\mathsf{PA}$'yı da kapsar, çünkü $\mathsf{PA}$ ile tutarlı bir teori $\mathsf{Q}$ ile de tutarlıdır.

## Yorumlar

$\mathfrak{N}$'nin bir $\mathfrak{A}$ yapısındaki yorumu (@def:dfn-interpretation), $\mathcal{L}_A$'nın her $\sigma$ cümlesini $\mathfrak{A}$ hakkında bir $\sigma^*$ cümlesine çevirir ve bu çeviri hesaplanabilirdir. @prop:dfn-interpretation-transfer, ancak ve ancak $\mathfrak{A} \models \sigma^*$ ise $\mathfrak{N} \models \sigma$ olduğunu söyler.

::: proposition prop:ginc-interpretation (Yorumlar karar verilemezliği taşır) {lean="none: Mathlib has no proof system for first order logic and no interpretations of one theory in another"}
$\mathfrak{N}$, $\mathfrak{A}$ içinde yorumlanabilir olsun. O zaman $\mathfrak{A} \models T$ olan her $T$ teorisi karar verilemezdir. Özel olarak $\operatorname{Th}(\mathfrak{A})$ karar verilemezdir.
:::

::: proof
$\chi$, $\mathsf{Q}$'nun sekiz aksiyomunun çevirilerinin tümel evetlemesi olsun. Buna, yorumun formüllerinin bir evren, öteki formüllere saygı gösteren bir denklik bağıntısı ve fonksiyonlar tanımladığını söyleyen cümleleri ekleyin. $C$, $T \vdash \chi \to \sigma^*$ olan $\sigma$ cümlelerinin kümesi olsun. $\mathsf{Q} \vdash \sigma$ ise hem $T$'nin hem $\chi$'nin modeli olan her $\mathfrak{M}$ $\mathsf{Q}$'nun bir modelini yorumlar. Bu model $\sigma$'yı sağlar, dolayısıyla $\mathfrak{M} \models \sigma^*$ olur. Böylece $\sigma \in C$. $\mathsf{Q} \vdash \neg \sigma$ ise $\mathfrak{N} \models \neg \sigma$ olur, yani $\mathfrak{A} \models \chi \wedge \neg \sigma^*$ ve $\mathfrak{A} \models T$ olduğundan $\sigma \notin C$ olur. $T$ karar verilebilir olsaydı $C$ de karar verilebilir olurdu. Bu, @thm:ginc-undecidable ile çelişir.
:::

Lagrange'ın dört kare teoremi gereğince doğal sayılar, $a^2 + b^2 + c^2 + e^2$ biçimindeki tam sayılardır. Bu yüzden $\exists a \, \exists b \, \exists c \, \exists e \, (x = a \cdot a + b \cdot b + c \cdot c + e \cdot e)$ formülü $(\mathbb{Z}, +, \cdot)$ içinde $\mathbb{N}$'yi tanımlar. Yorum ayrıca $0$, $S$ ve $<$ için parametresiz tanımlar ister (@def:dfn-interpretation). Burada $0$, $x + x = x$ olan $x$'tir, $1$ birim elemandır, $S(x) = x + 1$'dir ve $x < y$ ifadesi $\exists a \, \exists b \, \exists c \, \exists e \, (y = x + 1 + a \cdot a + b \cdot b + c \cdot c + e \cdot e)$ anlamına gelir. Önerme şunları verir.

- $\operatorname{Th}(\mathbb{Z}, +, \cdot)$ karar verilemezdir.
- Değişmeli halkalar teorisi karar verilemezdir, çünkü $\mathbb{Z}$ onun bir modelidir.

::: proposition prop:ginc-robinson-q (J. Robinson, ispatsız) {lean="none: the book states this result without a proof"}
$\mathbb{Z}$ kümesi, $(\mathbb{Q}, +, \cdot)$ cismi içinde tanımlanabilir. Dolayısıyla $\operatorname{Th}(\mathbb{Q}, +, \cdot)$ ve cisimler teorisi karar verilemezdir [@robinson1949].
:::

Robinson'ın formülü $\mathbb{Q}$ üzerindeki kuadratik formların aritmetiğini kullanır ve bu bölüm onu ispatlamaz. @fig:ginc-interpretations ile gösterilen resim bu kısmın teorilerini bir araya getirir.

::: figure fig:ginc-interpretations {fig=f5-ginc-interpretations width=1.0}
Karar verilemez ve karar verilebilir teoriler. $\mathfrak{B}$'den $\mathfrak{A}$'ya giden bir ok, $\mathfrak{B}$'nin $\mathfrak{A}$ içinde yorumlanabildiğini gösterir ve karar verilemezlik bu ok boyunca taşınır. $\mathfrak{N}$, $\mathbb{Z}$ içinde dört kare ile yer alır, $\mathbb{Z}$ ise $\mathbb{Q}$ içinde Robinson'ın formülü ile yer alır. Presburger aritmetiği $\mathsf{Pr}$ ve gerçek sayılar cismi karar verilebilirdir.
:::

Öte yanda, dili $(\mathbb{N}, 0, S, +, <)$ olan ve karar verilebilir olan Presburger aritmetiği $\mathsf{Pr}$ (@thm:pa-presburger-complete) ile, Tarski'nin niceleyici eleme ile karara bağladığı $(\mathbb{R}, +, \cdot)$ teorisi durur [@tarski1951]. $\mathbb{N}$ içinde çarpma toplamadan tanımlanamaz (@prop:pa-mul-not-definable) ve $\mathbb{R}$ içinde tam sayılar tanımlanamaz. Demek ki aritmetiği karar verilemez yapan, tam sayılar üzerinde $+$ ve $\cdot$ işlemlerinin bir arada bulunmasıdır. @thm:ginc-undecidable ispatı $\mathsf{Pr}$ için @prop:ginc-graph noktasında bozulur: $\beta$ fonksiyonu çarpmaya ihtiyaç duyar.

::: check chk:ginc-undecidable
1. $\mathcal{L}_A$ içindeki boş teori özünde karar verilemez midir?
2. $\mathcal{L}_A$ içinde $\mathsf{Q}$'yu içeren karar verilebilir bir teori söyleyin ya da böyle bir teorinin neden olmadığını açıklayın.
3. $\mathfrak{N}$'nin $\mathbb{Z}$ içindeki yorumu neden çarpmaya ihtiyaç duyar?
:::
