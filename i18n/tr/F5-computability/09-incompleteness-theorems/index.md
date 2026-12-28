---
title: "Gödel'in eksiklik teoremleri"
source: content/F5-computability/09-incompleteness-theorems/index.md
source_hash: "26e115e9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F2, eksiklik teoremlerini köşegen lemmasıyla, yani kendisi hakkında konuşan bir cümleyle ispatlamıştı. Bu bölüm onları durma probleminden yeniden ispatlıyor. Durma kümesi $K$ h.s.'dir ama karar verilebilir değildir. Hesaplanabilir sayılabilir bir küme bir $\Sigma_1$ formülüyle tanımlanır ve $\mathsf{Q}$ her doğru $\Sigma_1$ cümlesini ispatlar. Bu yüzden her cümleye karar veren, h.s. aksiyomlu tutarlı bir teori $K$'ya karar verirdi. @fig:ginc-opening iki yolu yan yana gösteriyor.

::: figure fig:ginc-opening {fig=f5-ginc-opening width=1.0}
Eksikliğe giden iki yol. F2, $\beta$ fonksiyonundan, temsil edilebilirlikten ve köşegen lemmasından geçerek “Ben ispatlanamam” diyen bir cümleye varır. Bu bölüm, h.s. kümelerin $\Sigma_1$ tanımından ve $\Sigma_1$-tamlıktan geçerek Bölüm 8'deki özyinelemeli ayrılamaz kümelere varır. İki yol da birinci teoremin Rosser biçiminde son bulur.
:::

Aynı araçlar, F2'de ifade edilen temsil edilebilirlik teoremini ispatlar. Ayrıca aritmetiğin ve tam sayıların teorilerinin karar verilemez olduğunu gösterirler. Julia Robinson'ın ispatsız ifade ettiğimiz bir teoremiyle, aynısı rasyonel sayılar için de doğrudur. Bu araçlar bunların yanında ispatlanabilirlik üzerine Löb teoremini ve $\mathsf{PA}$'nın hiçbir standart olmayan modelinin hesaplanamayacağını söyleyen Tennenbaum teoremini de verirler.

`examples/F5/arith` Go paketi, bir yazmaç programını grafiğinin $\Sigma_1$ formülüne çevirir, bir çalışmadan bir tanık kurar ve kontrol eder, küçük $\Sigma_1$ cümleleri için tanık arar ve Rosser yarışını yürütür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\Sigma_1$ formüllerini tanımlamak ve $\mathsf{Q}$'nun her doğru $\Sigma_1$ cümlesini ispatladığını göstermek;
- bir yazmaç programının çalışmasını bir $\Sigma_1$ formülü olarak yazmak ve h.s. kümeler ile $\Sigma_1$ kümelerinin aynı olduğunu ispatlamak;
- her hesaplanabilir fonksiyonun $\mathsf{Q}$'da temsil edilebilir olduğunu ispatlamak;
- birinci eksiklik teoremini özyinelemeli ayrılamaz kümelerden Rosser biçiminde türetmek ve aritmetiğin doğrularının h.s. olmadığını göstermek;
- $\mathsf{Q}$'nun özünde karar verilemez olduğunu göstermek ve karar verilemezliği yorumlarla başka teorilere taşımak;
- Löb teoremini ve ikinci teoremi türetilebilirlik koşullarından türetmek;
- $\mathsf{PA}$'nın hiçbir standart olmayan modelinin hesaplanabilir bir toplamaya sahip olmadığını ispatlamak.

## Ön koşullar

F2'den sınırlı formülleri (@def:pa-delta-zero, @prop:pa-delta-zero-absolute), $\mathsf{Q}$ ve $\mathsf{PA}$'yı (@def:pa-robinson, @prop:pa-numerals), taşmayı (@thm:pa-overspill), Gödel'in $\beta$ fonksiyonunu (@def:inc-beta, @thm:inc-beta), $\mathsf{Q}$'da temsili (@def:inc-representable), köşegen lemmasını (@thm:inc-diagonal), ispatlanabilirlik yüklemini (@def:inc-provability-predicate) ve yorumları (@def:dfn-interpretation) bilmeniz gerekir. Bölüm 6'dan $K$'yı (@def:halt-halting-set) ve evrensel programı (@alg:halt-universal) bilmeniz gerekir. Bölüm 8'den h.s. kümeleri (@def:cenum-ce), tümleyen teoremini (@thm:cenum-complement), teorileri (@thm:cenum-theories, @prop:cenum-complete-decidable) ve ayrılamaz kümeleri (@thm:cenum-inseparable) bilmeniz gerekir.
