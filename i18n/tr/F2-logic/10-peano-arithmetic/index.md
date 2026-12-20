---
title: Peano aritmetiği ve standart olmayan modelleri
source: content/F2-logic/10-peano-arithmetic/index.md
source_hash: "3281e4a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, herhangi iki Peano sisteminin izomorf olduğunu ispatladı. Bu yüzden Peano aksiyomları doğal sayıları izomorfizma farkıyla betimler. Bölüm 8, $(\mathbb{N}, 0, S, +, \cdot, <)$ yapısındaki her doğru cümleyi sağlayan ama ona izomorf olmayan bir yapı buldu. İki sonuç da doğrudur. Fark tümevarım aksiyomundadır. F1'de tümevarım aksiyomu sayıların bütün alt kümelerinden söz eder. Birinci mertebeden bir cümle yalnızca elemanlardan söz edebilir. Bu yüzden birinci mertebeden bir teori tümevarımı yalnızca formüllerin tanımladığı kümeler için ifade edebilir.

Bu bölüm birinci mertebeden Peano aksiyomlarını yazar ve bu aksiyomların neyi ispatladığını, neyi açık bıraktığını inceler. Bu aksiyomların, bütün sayı terimlerinin üstünde bir elemanı olan bir modeline *standart olmayan model* denir. Bu modelin elemanları $\mathbb{N}$'nin bir kopyasıyla başlar, geri kalan elemanlar ise bloklar hâlinde gelir ve her blok $\mathbb{Z}$ gibi sıralanır. Model sayılabilir olduğunda bloklar $\mathbb{Q}$ gibi sıralanır. @fig:pa-opening bu sıralamayı gösteriyor.

::: figure fig:pa-opening {fig=f2-pa-opening width=0.95}
Peano aritmetiğinin sayılabilir bir standart olmayan modelinin sıralaması. Sıralama, $\mathbb{N}$'nin bir kopyası olan $0, 1, 2, \dots$ standart sayılarıyla başlar. Bunların üstünde, $c$, $2c$ ve $c^2$ gibi elemanların çevresinde, her biri $\mathbb{Z}$'nin bir kopyası olan bloklar gelir. Blokların ne ilk ne de son elemanı vardır ve herhangi iki bloğun arasında bir üçüncü blok bulunur, bu yüzden bloklar $\mathbb{Q}$ gibi sıralanır.
:::

@sec:pa-two-kinds, F1'deki tümevarım aksiyomunu birinci mertebeden biçimiyle karşılaştırır. @sec:pa-axioms, Robinson aritmetiği $\mathsf{Q}$'yu ve Peano aritmetiği $\mathsf{PA}$'yı verir. @sec:pa-proves, aritmetiğin yasalarını $\mathsf{PA}$ içinde türetir ve $\mathsf{Q}$'nun sınırlı niceleyicili her cümlenin doğruluğunu hesapladığını gösterir. @sec:pa-nonstandard, standart olmayan modeller kurar ve onların sıralamasını bulur. @sec:pa-overspill taşmayı ispatlar. Taşma, her standart sayıda doğru olan bir formülün standart olmayan bir sayıda da doğru olduğunu söyler. @sec:pa-presburger, toplamanın olduğu ve çarpmanın olmadığı sayılara bakar. Orada her cümleye aksiyomlarla karar verilir. @sec:pa-independent, doğal sayılar hakkında doğru olan ama $\mathsf{PA}$'nın ispatlamadığı teoremleri verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- birinci mertebeden tümevarımın neden yalnızca tanımlanabilir kümeleri kapsadığını ve bunun neden standart olmayan modellere izin verdiğini açıklamak;
- $\mathsf{Q}$ ve $\mathsf{PA}$ aksiyomlarını yazmak ve bunlardan aritmetiğin yasalarını türetmek;
- bir karşı modelle $\mathsf{Q}$'nun bir cümleyi ispatlamadığını göstermek;
- sınırlı niceleyicili bir cümlenin doğruluğuna elle ve bir programla karar vermek;
- $\mathsf{PA}$'nın sayılabilir bir standart olmayan modelinin sıralamasını betimlemek ve bu biçimde olduğunu ispatlamak;
- verilen özelliklere sahip standart olmayan elemanlar bulmak için taşmayı kullanmak;
- Goodstein dizilerini hesaplamak ve Peano aritmetiğinin bunlar hakkında neyi ispatlayamadığını söylemek.

## Ön koşullar

Bölüm 8'e ihtiyacınız var: kompaktlık (@thm:lsk-compactness), sayılabilir modeller (@cor:henk-countable-model) ve @prop:lsk-nonstandard-n içindeki standart olmayan model. Bölüm 9'dan tanımlanabilir kümelere (@def:dfn-definable), sayılabilir yoğun sıralamalar için Cantor teoremine (@thm:dfn-cantor) ve Presburger aritmetiğinin periyodik kümelerine (@prop:dfn-presburger-periodic) ihtiyacınız var. Bölüm 7'den tamlık teoremine, @cor:henk-strong-completeness biçiminde ihtiyacınız var. F1'den Peano sistemlerine (@def:peano-system), [[proof-by-induction|tümevarımla ispat]]a ve kalanlı bölmeye (@thm:division-algorithm) ihtiyacınız var.
