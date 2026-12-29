---
title: "ε₀'a kadar ordinal gösterimleri"
source: content/F13-proof-theory/03-ordinal-notations/index.md
source_hash: "f4ad1189"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Masanın üzerine, üstünde 2 sayısı yazılı bir kutu koyun. Bu sayı kutunun düzeyidir. Her hamlede bir kutuyu kaldırın. Düzeyi 2 ya da 1 idiyse masaya, her biri bir düzey daha aşağıda olan üç yeni kutu koyun. Düzeyi 0 idiyse hiçbir şey koymayın. @fig:onot-opening bir oyunun ilk dört hamlesini gösterir. Birkaç hamleden sonra masa boşalır. Kaç hamle vardır?

::: figure fig:onot-opening {fig=f13-onot-opening width=1.0}
Bir oyunun ilk dört hamlesi. Her kutunun üzerinde düzeyi yazar; kalın kenarlı kutu, bir sonraki hamlenin kaldırdığı kutudur. Her durumun altında, bu bölümün ona verdiği ordinal vardır. Bu ordinal her hamlede küçülür.
:::

Bu soruyu bir sayı cevaplar. Daha serbest bir oyunda bunu hiçbir sayı yapamaz, çünkü kaç kutu geleceğini oyuncu oyun sırasında seçer. O oyun da biter ve bunun nedeni, her hamlede küçülen bir ordinaldir.

Böyle oyunların ordinallerinin sonlu adları vardır. Adlar sembol dizgileri ya da sonlu ağaçlardır; bir makine onları karşılaştırabilir ve onlarla hesap yapabilir. Bölüm 4 bu adlarla Peano aritmetiğinin tutarlı olduğunu ispatlar, Bölüm 5 ve 6 ise fonksiyonların ne kadar hızlı büyüyebildiğini bu adlarla ölçer. Bu bölüm araçları hazırlar. @sec:onot-codes, kod dediğimiz adları tanımlar. Sonraki üç kısım kodları toplar, sayar ve onlardan aşağı yürür. @sec:onot-arithmetic kısmında zayıf bir teori kodları kullanmayı öğrenir. @sec:onot-pathological, kötü seçilmiş bir sıralamayla nelerin ters gidebileceğini gösterir. @sec:onot-multisets, bu kez düzeyleri herhangi bir iyi temelli sıralamadan gelen kutulara geri döner.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\varepsilon_0$'ın altındaki her ordinali bir kod olarak yazmak ve iki kodu elle ve bir programla karşılaştırmak;
- kodları iki yolla toplamak ve bu iki toplamın her birinin ne işe yaradığını söylemek;
- bir kodun normunu hesaplamak ve normu küçük bir sayı olan bütün kodları listelemek;
- bir koddan sabit bir sayıyla aşağı yürümek ve yürüyüşün hangi kodlara uğradığını söylemek;
- $\mathsf{PRA}$'nın kodlar hakkında hangi olguları ispatladığını ve bir teorinin bir koda kadar sonlu ötesi tümevarıma sahip olmasının ne demek olduğunu söylemek;
- sıralamanın nasıl verildiği söylenmezse bir sıralamanın tipinin neden az şey söylediğini açıklamak;
- bir programın durduğunu, sonlu çoklu kümeler üzerindeki bir sıralamayla ispatlamak.

## Ön koşullar

F3'ten iyi sıralamaları ve tiplerini (@def:wo-order-type), iyi temelli bağıntıları (@def:tfr-well-founded), ordinal aritmetiğini (@prop:oar-add-laws ve @prop:oar-exp-laws), Cantor normal biçimini (@thm:oar-cantor-normal-form) ve $\varepsilon_0$ ordinalini (@prop:oar-epsilon-zero) bilmeniz gerekir. F5'ten ilkel özyinelemeli fonksiyonları, dizilerin kodlanmasıyla (@prop:prec-coding) ve bütün küçük değerler üzerinde özyinelemeyle (@prop:prec-course-of-values) birlikte bilmeniz gerekir. Bölüm 1'den $\mathsf{PRA}$ teorisini (@def:hilp-pra), @lem:hilp-indicator ve @lem:hilp-computes ile birlikte bilmeniz gerekir. @sec:onot-arithmetic kısmının sonu ve @sec:onot-pathological ayrıca $\mathrm{Con}_{\mathsf{PA}}$ cümlesini (@sec:hilp-arithmetization) ve ikinci eksiklik teoremini (@thm:hilp-second) kullanır. Zor alıştırmaların ikisi durma problemini (@thm:halt-halting) ve limit lemmasını (@thm:ahier-limit) kullanır. Bölüm 2 gerekmez.
