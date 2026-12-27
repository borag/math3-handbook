---
title: Çarpımsal sorular
source: content/T8-diophantine-approximation/11-metric-approximation/08-dmet-littlewood.md
source_hash: "d4a2f30e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki $\alpha$ ve $\beta$ sayısı için Dirichlet teoremi, sonsuz çoklukta $q$ için hem $\lVert q\alpha\rVert$ hem de $\lVert q\beta\rVert$ sayısını $q^{-1/2}$'den küçük yapar. O zaman $q\lVert q\alpha\rVert\lVert q\beta\rVert < 1$ olur. Bu çarpım istediğimiz kadar küçük olabilir mi?

Evet diyen sanıya **Littlewood sanısı** (Littlewood's conjecture) denir: bütün gerçek $\alpha$ ve $\beta$ sayıları için
$$ \liminf_{q\to\infty}q\,\lVert q\alpha\rVert\,\lVert q\beta\rVert = 0 . $$ {#eq:dmet-littlewood}
2026-12-25 tarihinde, bildiğimiz hakemli yayınlarda ne bir ispat ne de bir karşı örnek bilinmektedir. $\alpha$ kötü yaklaşılabilir değilse @eq:dmet-littlewood her $\beta$ için geçerlidir, çünkü $q\lVert q\alpha\rVert$ ifadesinin alt limiti $0$'dır. Demek ki sanı hemen hemen bütün ikililer için doğrudur ve yalnızca kötü yaklaşılabilir sayılardan oluşan ikililer önemlidir (@exr:dmet-littlewood-half).

$\alpha = \sqrt2$ ve $\beta = \sqrt3$ için çarpım, $q = 1, 4, 7, 12, 15, 41$ ve $10\,864$ değerlerinde yeni bir en küçük değer alır. $q = 41$ için çarpım $0.0099\ldots$, $q = 10\,864$ için $0.0046\ldots$ olur. Başka hiçbir $q \leq 200\,000$ daha küçük bir değer vermez.

::: theorem thm:dmet-littlewood-exceptions (Einsiedler, Katok ve Lindenstrauss, ispatsız) {lean="none: the proof is not in Mathlib"}
@eq:dmet-littlewood eşitliğinin yanlış olduğu $(\alpha, \beta) \in \mathbb{R}^2$ ikililerinin kümesinin Hausdorff boyutu $0$'dır.
:::

2006 tarihli ispat [@einsiedlerkatoklindenstrauss2006], $SL(3, \mathbb{R})/SL(3, \mathbb{Z})$ kafesler uzayı üzerindeki, bütün köşegen matrislerin değişmez bıraktığı ölçüler hakkındadır. @thm:dmet-winning-dimension ile karşılaştırın: kötü yaklaşılabilir sayılar boyutu $1$ olan bir küme oluşturur, dolayısıyla bunlardan oluşan birçok ikili vardır. Bu ikililerin neredeyse hepsi sanıyı sağlar.

## Ağırlıklar

$i, j > 0$ ve $i + j = 1$ olsun. $\mathrm{Bad}(i, j)$, aşağıdaki koşulu sağlayan bir $c > 0$ sayısı bulunan $(\alpha, \beta)$ ikililerinin kümesi olsun:
$$ \max\bigl(\lVert q\alpha\rVert^{1/i}, \lVert q\beta\rVert^{1/j}\bigr) \geq \frac cq \quad \text{her sayı için: } q \geq 1 . $$ {#eq:dmet-weights}
$i = j = \frac12$ için bunlar düzlemin kötü yaklaşılabilir vektörleridir. Schmidt, $\mathrm{Bad}(\frac13, \frac23)$ ile $\mathrm{Bad}(\frac23, \frac13)$ kümelerinin ortak bir noktası olduğu sanısını ortaya attı. Ortak noktaları olmasaydı Littlewood sanısı doğru olurdu.

::: proposition prop:dmet-weights (Bir karşı örnek her kümede bulunur) {lean="none: Mathlib has no weighted sets of this kind"}
$\liminf_{q\to\infty}q\lVert q\alpha\rVert\lVert q\beta\rVert > 0$ ise, $(\alpha, \beta) \in \mathrm{Bad}(i, j)$ içermesi $i + j = 1$ koşulunu sağlayan bütün $i, j > 0$ sayıları için geçerlidir.
:::

::: proof
Hiçbir $\lVert q\alpha\rVert$ ya da $\lVert q\beta\rVert$ sayısı $0$ değildir, çünkü aksi hâlde çarpım $q$'nun bütün katları için $0$ olurdu. Dolayısıyla öyle bir $c > 0$ vardır ki $q\lVert q\alpha\rVert\lVert q\beta\rVert \geq c$ eşitsizliği bütün $q \geq 1$ için geçerlidir. $\lVert q\alpha\rVert < (\frac cq)^i$ ve $\lVert q\beta\rVert < (\frac cq)^j$ olsaydı, $\lVert q\alpha\rVert\lVert q\beta\rVert$ çarpımı $\frac cq$'dan küçük olurdu, bu bir çelişkidir.
:::

::: theorem thm:dmet-schmidt-weights (Badziahin, Pollington ve Velani, ispatsız) {lean="none: the proof is not in Mathlib"}
Sonlu sayıda $(i_1, j_1), \dots, (i_k, j_k)$ ağırlık ikilisi için $\mathrm{Bad}(i_1, j_1), \dots, \mathrm{Bad}(i_k, j_k)$ kümelerinin kesişiminin Hausdorff boyutu $2$'dir.
:::

Bu sonuç 2011 tarihlidir [@badziahinpollingtonvelani2011]. Demek ki Littlewood sanısının bir ispatına giden bu yol kapalıdır.

## Bir eğri üzerindeki sayılar

@thm:dmet-groshev içinde $A$'nın bütün elemanları serbestçe seçilir. Elemanlar birbirine bağlıysa, örneğin nokta $(\xi, \xi^2, \dots, \xi^n)$ ise, eğrinin $\mathbb{R}^n$ içindeki ölçüsü $0$'dır ve teorem hiçbir şey söylemez.

::: theorem thm:dmet-curve (Kleinbock ve Margulis, ispatsız) {lean="none: the proof is not in Mathlib"}
$n \geq 1$ ve $\varepsilon > 0$ olsun. Hemen hemen her gerçek $\xi$ için yalnızca sonlu sayıda $q \geq 1$ şu eşitsizliği sağlar: $\prod_{i=1}^n\lVert q\xi^i\rVert < q^{-1-\varepsilon}$.
:::

$\max_i\lVert q\xi^i\rVert < q^{-1/n-\varepsilon}$ için bu, Mahler'in bir problemiydi ve Sprindžuk onu çözdü [@sprindzuk1969]. Kleinbock ve Margulis, çarpımlı önermeyi 1998'de geniş bir eğri ve yüzey sınıfı için ispatladı [@kleinbockmargulis1998].

::: check chk:dmet-littlewood
1. @eq:dmet-littlewood eşitliğini $\alpha = \beta$ için gösterin.
2. $(\sqrt2, 0)$ ikilisi en az bir $\mathrm{Bad}(i, j)$ kümesinde midir?
3. @thm:dmet-curve $n = 1$ için ne söyler ve bu bölümün hangi sonucu bunu ispatlar?
:::
