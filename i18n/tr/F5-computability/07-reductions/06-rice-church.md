---
title: Church teoremi
source: content/F5-computability/07-reductions/06-rice-church.md
source_hash: "377ab2de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1928'de Hilbert ve Ackermann, birinci mertebeden mantığın bir cümlesinin geçerli olup olmadığına karar veren bir yöntem istedi ve buna matematiksel mantığın ana problemi, yani *Entscheidungsproblem* dedi. F2, böyle bir yöntemin bulunmadığını **Church teoremi** (Church's theorem) adıyla ispatsız ifade etti (@thm:henk-church) ve ispatı bu cilde bıraktı. İspat, bir makinenin çalışmasını bir cümle olarak yazar.

## Çalışma bir cümle olarak

$M$, hücreleri $0, 1, 2, \dots$ olan ve $0$ hücresinde sola hareketi kafayı orada tutan tek yönlü bir makine olsun. @thm:turm-one-way gereğince her makine için aynı girdilerde duran bir tek yönlü makine vardır. $\mathcal{L}_M$ dilinde bir $0$ sabiti ve tek değişkenli bir $S$ fonksiyon sembolü vardır. Her $q$ durumu ve her $a$ şerit simgesi için ikili bağıntı sembolleri $\mathsf{Q}_q$ ve $\mathsf{C}_a$ vardır. Amaçlanan yapıda evren $\mathbb{N}$'dir ve $S$, $n \mapsto n + 1$ fonksiyonudur. Orada $\mathsf{Q}_q(t, x)$ “$t$ adım sonra durum $q$ ve kafa $x$ hücresinde” der, $\mathsf{C}_a(t, x)$ ise “$t$ adım sonra $x$ hücresinde $a$ var” der. $\bar{n}$ sayı terimi, F2'deki gibi, $0$'a $n$ kez uygulanan $S$'dir.

$w = a_0 \cdots a_{n - 1}$ girdisi için $\sigma_w$ cümlesi $(\alpha \wedge \iota \wedge \rho) \to \eta$ biçimindedir ve dört parçadan kurulur.

1. $\alpha$, $S$'nin birebir olduğunu ve hiçbir zaman $0$ olmadığını söyler:
$$ \forall x \, \forall y \, (S(x) = S(y) \to x = y) \wedge \forall x \, \neg (S(x) = 0). $$
2. $\iota$ başlangıcı anlatır: $\mathsf{Q}_{q_0}(0, 0)$, $j < n$ için $\mathsf{C}_{a_j}(0, \bar{j})$ formülleri ve
$$ \forall y \, (\neg (y = \bar{0}) \wedge \cdots \wedge \neg (y = \overline{n - 1}) \to \mathsf{C}_{\sqcup}(0, y)). $$
3. $\rho$, $M$'nin her satırı için bir formülün tümel evetlemesidir. $F(t, x)$, $x$ dışındaki her hücrenin simgesini koruduğunu söylesin:
$$ F(t, x) = \forall y \, \Bigl( \neg (y = x) \to \bigwedge_{c} \bigl( \mathsf{C}_c(t, y) \to \mathsf{C}_c(S(t), y) \bigr) \Bigr), $$
burada $c$ şerit simgeleri üzerinden gider. $q, a \mapsto b, \mathrm{R}, p$ satırı şunu verir:
$$ \forall t \, \forall x \, \bigl( \mathsf{Q}_q(t, x) \wedge \mathsf{C}_a(t, x) \to \mathsf{Q}_p(S(t), S(x)) \wedge \mathsf{C}_b(S(t), x) \wedge F(t, x) \bigr). $$
$q, a \mapsto b, \mathrm{L}, p$ satırı şunu verir:
$$ \forall t \, \forall x \, \bigl( \mathsf{Q}_q(t, S(x)) \wedge \mathsf{C}_a(t, S(x)) \to \mathsf{Q}_p(S(t), x) \wedge \mathsf{C}_b(S(t), S(x)) \wedge F(t, S(x)) \bigr), $$
ve kafanın $0$ hücresinde olduğu, orada kaldığı durum için ikinci bir formül verir:
$$ \forall t \, \bigl( \mathsf{Q}_q(t, 0) \wedge \mathsf{C}_a(t, 0) \to \mathsf{Q}_p(S(t), 0) \wedge \mathsf{C}_b(S(t), 0) \wedge F(t, 0) \bigr). $$
4. $\eta$, makinenin bir anda durduğunu söyler: $\exists t \, \exists x \, \bigvee (\mathsf{Q}_q(t, x) \wedge \mathsf{C}_a(t, x))$ biçimindedir ve $M$'nin satırı olmayan $q, a$ ikilileri üzerinden alınır.

$\sigma_w$ cümlesi, bu parçalar yazılarak $M$ ve $w$'den hesaplanır. @fig:rice-tableau, bu cümlenin anlattığı çalışmayı, her an için bir satırı olan bir tablo olarak gösteriyor.

::: figure fig:rice-tableau {fig=f5-rice-tableau width=1.0}
İki durumlu meşgul kunduzun tek yönlü makine olarak çalışması, bir tablo biçiminde: $t$ satırı $t$ adım sonraki hücreleri gösterir ve durum kafanın üstündedir. Amaçlanan yapıda, $t$ satırı ve $x$ sütunundaki hücrede $a$ varsa $\mathsf{C}_a(t, x)$ geçerlidir, kafa orada ve $q$ durumundaysa $\mathsf{Q}_q(t, x)$ geçerlidir. Tek yönlü makine olarak $6$ değil $4$ adım sonra durur, çünkü $0$ hücresindeki sola hareketi kafayı orada tutar. Oklar, $\rho$'nun $0$ hücresindeki kafa için olan formülünün $t = 2$'den $t = 3$'e geçişi için ne söylediğini gösterir. $4$. satırda $H$ durumunun satırı yoktur, bu yüzden $\eta$ geçerlidir.
:::

::: proposition prop:rice-tableau-sentence (Ancak ve ancak makine durursa geçerli) {lean="none: the proof needs a first order sentence that describes the runs of a machine, and it is long"}
$\sigma_w$ cümlesi, ancak ve ancak $M$'nin $w$ üzerindeki çalışması durursa geçerlidir.
:::

::: proof
Çalışma $T$ adım sonra dursun. $q_t$, $\tau_t$ ve $i_t$, $t$ adım sonraki durum, şerit ve kafa olsun. $\mathfrak{A}$, $\alpha$, $\iota$ ve $\rho$'yu sağlayan bir $\mathcal{L}_M$ yapısı olsun. $\alpha$ gereğince, $m \ne n$ iken $\bar{m}$ ve $\bar{n}$'nin $\mathfrak{A}$ içindeki değerleri farklıdır; bu, ikisinden küçüğü üzerinden tümevarımla görülür. $t \le T$ için tümevarımla şunu gösteririz:
$$ \mathfrak{A} \models \mathsf{Q}_{q_t}(\bar{t}, \bar{i_t}) \quad \text{ve} \quad \mathfrak{A} \models \mathsf{C}_{\tau_t(x)}(\bar{t}, \bar{x}) \text{ şu hücrelerin her biri için: } x. $$
$t = 0$ için bu $\iota$'dır, çünkü $x \ge n$ için $\bar{x}$'in değeri $\bar{0}, \dots, \overline{n - 1}$'in değerlerinden farklıdır. $t$'den $t + 1$'e geçişte, $M$'nin kullandığı satırın $\rho$ içindeki formülünü, $t$ yerine $\bar{t}$ ve kafa konumunun sayı terimiyle uygularız. Bu, yeni durumu ve kafayı, kafadaki yeni simgeyi ve $F$ ile sayı terimlerinin farklı değerleri sayesinde diğer her hücredeki eski simgeyi verir. $t = T$ için $q_T, \tau_T(i_T)$ ikilisinin satırı yoktur, bu yüzden $\eta$, $\bar{T}$ ve $\bar{i_T}$ ile geçerlidir. Demek ki her yapı $\sigma_w$'yi sağlar.

Çalışma durmasın. Evreni $\mathbb{N}$ olan ve $\mathsf{Q}_q$ ile $\mathsf{C}_a$'nın her $t$ için süren çalışmadan okunduğu amaçlanan yapıyı alın. Bu yapı $\alpha$ ve $\iota$'yı sağlar. $\rho$'nun her formülünü de sağlar: $\mathsf{Q}_q(t, x)$ ve $\mathsf{C}_a(t, x)$ geçerliyse, $t$ adım sonra makine $x$ hücresinde $q$ durumundadır ve $a$ okur, $q, a$ satırı da $t + 1$. adımı anlatır. $\eta$'yı sağlamaz, çünkü makine hiçbir zaman satırı olmayan bir ikiliyle karşılaşmaz. Böylece $\sigma_w$ bu yapıda yanlıştır, yani geçerli değildir.
:::

::: theorem thm:rice-church (Church, Turing) {lean="none: the statement uses a numbering of first order sentences, which Mathlib does not have"}
Öyle sonlu bir $\mathcal{L}$ dili vardır ki $\mathcal{L}$'nin geçerli cümleleri kümesi karar verilebilir değildir ve $K$ ona m-indirgenebilirdir. Bu, @thm:henk-church teoremini ispatlar.
:::

::: proof
$M$, @thm:rice-pcp ve @thm:turm-one-way içindeki $M_K$ makinesinden gelen ve $1^e$ üzerinde ancak ve ancak $e \in K$ ise duran bir tek yönlü makine olsun. Cümleler sayılarla kodlanırsa $e \mapsto \sigma_{1^e}$ dönüşümü hesaplanabilirdir ve @prop:rice-tableau-sentence gereğince $K$'yı sonlu $\mathcal{L}_M$ dilinin geçerli cümlelerine indirger.
:::

Dilin yalnızca ikili bağıntı sembollerine, tek bir tek değişkenli fonksiyon sembolüne ve bir sabite ihtiyacı vardır. Church'ün kendi ispatı 1936'da lambda hesabından, Turing'in ispatı aynı yıl kendi makinelerinden geçti.

## İspatlar ve aranmaları

Church teoremi, ispatları denetlemeyi zorlaştırmaz. @prop:henk-listable gereğince bir program, her dizgiye bir denetleyici uygulayarak geçerli cümleleri listeler. Verilen bir ispatı denetlemek karar verilebilirdir ve Lean gibi bir ispat asistanı tam da bunu yapar. Zor olan, bir ispat bulmaktır. $\sigma$ için bir ispat arayan program, $\sigma$ geçerliyse durur. Ama henüz durmadıysa, $\sigma$'nın geçersiz mi yoksa ispatın uzun mu olduğunu bilemez. @prop:henk-listable ile birlikte teorem, geçerli olmayan cümlelerin listelenemeyeceğini gösterir. Bölüm 8 bu iki tür kümeye ad verir.

::: check chk:rice-church
1. $\alpha$ neden $\neg (S(x) = 0)$ koşuluna ihtiyaç duyar? $\alpha$'nın geri kalanını sağlayan tek elemanlı bir yapı verin.
2. Meşgul kunduzun $A, \sqcup \mapsto 1, \mathrm{R}, B$ satırı için $\rho$'nun formülünü yazın.
3. $F$ olmasaydı, duran bir makine için $\sigma_w$ yine geçerli olur muydu? Durmayan bir makine için yine geçerli olmaz mıydı?
:::
