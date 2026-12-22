---
title: Eksiklik teoremlerinin bir ifadesi ve F5'e giden yol
source: content/F2-logic/11-incompleteness/index.md
source_hash: "87046dd6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 10, $\mathsf{PA}$'nın aritmetiğin yasalarını ispatladığını gösterdi ve $\mathsf{PA}$'nın ispatlamadığı iki doğru cümleyi belirtti. Bu bölüm, hiçbir listelenebilir aksiyom kümesinin aritmetiğin bütün doğru cümlelerini neden ispatlayamadığını açıklıyor. Yöntemin üç adımı var. Formüller ve türetimler sayı olur. Formüller ve türetimler hakkındaki önermeler de sayılar hakkındaki önermeler olur ve bunları $\mathcal{L}_A$'nın formülleri ifade edebilir. Son olarak bir formül kendi sayısı hakkında konuşturulabilir ve “Ben ispatlanabilir değilim” diyen cümleye karar verilemez.

::: figure fig:inc-opening {fig=f2-inc-opening width=0.95}
Sayılarla kodlama. Bir formül, sembollerden oluşan bir dizgidir. Her sembolün bir kodu vardır ve formül, sembollerinin $a_1, a_2, a_3, \dots$ kodlarından kurulan $2^{a_1 + 1} 3^{a_2 + 1} 5^{a_3 + 1} \cdots$ sayısını alır. Bir türetim, formüllerden oluşan bir ağaçtır ve formüllerinin sayılarından aynı biçimde kurulan bir sayı alır: kodların kodu.
:::

@fig:inc-opening kodlamayı gösteriyor. @sec:inc-numbering her formüle ve her türetime bir sayı verir ve bir programın türetimleri bu sayılar üzerinden denetlediğini gösterir. @sec:inc-beta, $+$ ve $\cdot$ içeren bir formülün sonlu sayı dizileri hakkında konuşabildiğini gösterir. @sec:inc-representable, bir formülün $\mathsf{Q}$'da bir fonksiyonu ne zaman temsil ettiğini tanımlar ve her hesaplanabilir fonksiyonun temsil edildiğini belirtir. @sec:inc-diagonal, kendileri hakkında konuşan cümleler veren köşegen lemmasını ispatlar. @sec:inc-tarski, $\mathfrak{N}$'deki doğruluğun $\mathfrak{N}$'de tanımlanamadığını ispatlar. @sec:inc-statements, iki eksiklik teoremini ispatsız verilen iki sonuçtan ispatlar. @sec:inc-road teoremlerin neleri söylemediğini listeler, ispatlanabilirliğin karar verilebilir olmadığını ispatlar ve F5 Hesaplanabilirlik cildinin neleri ispatladığını listeler.

Bu bölümdeki bazı sonuçlar ispatsız belirtilir, çünkü ispatları bir programın tam tanımını gerektirir. Böyle her sonuç “ispatsız” diye işaretlenir. Bunları kullanan ispatlar, bu sonuçlar ispatlandığında tamdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kısa bir formülün Gödel numarasını hesaplamak ve bir sayıyı bir formüle çözmek;
- sonlu bir diziyi iki sayıyla kodlamak için Gödel'in $\beta$ fonksiyonunu kullanmak;
- bir fonksiyonun ya da kümenin $\mathsf{Q}$'da temsil edilebilir olmasının ne demek olduğunu söylemek;
- köşegen lemmasını, yerine koymanın temsil edilebilirliğinden ispatlamak;
- $\mathfrak{N}$'deki doğruluğun tanımlanamadığını söyleyen Tarski teoremini ispatlamak;
- birinci eksiklik teoremini temsil edilebilirlik teoreminden ispatlamak, Rosser biçimini ve ikinci teoremi belirtmek;
- eksiklik teoremlerinin neleri iddia etmediğini söylemek.

## Ön koşullar

Bölüm 10'u bilmeniz gerekir: $\mathsf{Q}$'nun aksiyomları (@def:pa-robinson), sayı terimleri (@def:pa-numeral), @prop:pa-numerals ve @prop:pa-delta-zero-absolute önermesinden sonra verilen, $\mathsf{Q}$'nun her doğru $\Sigma_1$ cümlesini ispatladığını söyleyen olgu. Bölüm 5'ten formüllerin resmî dizgilerini (@def:fol-formula) ve tek türlü okunabilirliği (@prop:fol-formula-readability) bilmeniz gerekir. Bölüm 6'dan türetimleri (@def:fnd-derivable) ve denetleyiciyi (@alg:fnd-eigenvariable), Bölüm 7'den tamlık teoremini (@thm:henk-completeness) bilmeniz gerekir. F1'den asal çarpanlara ayırmayı (@thm:fundamental-theorem-arithmetic), Çin kalan teoremini (@thm:chinese-remainder) ve köşegen yöntemini (@thm:cantor-diagonal) bilmeniz gerekir.
