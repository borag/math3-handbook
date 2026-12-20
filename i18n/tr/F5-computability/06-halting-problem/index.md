---
title: "Evrensel makineler ve durma problemi"
source: content/F5-computability/06-halting-problem/index.md
source_hash: "9e168148"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1 yazmaç programlarını numaralandırdı, Bölüm 4 ise çalışmalarını sayılarla kodladı. Bu bölüm bu kodları iki sonuca dönüştürür. Birincisi olumludur: evrensel program denen tek bir program, her programı numarasından çalıştırır. Yani tek bir makine hepsinin işini görür. İkincisi olumsuzdur: verilen bir programın verilen bir girdide durup durmadığına karar veren bir program yoktur. İkisi de aynı fikirden doğar: programları veri olarak okuyan bir program. @fig:halt-opening ikincisinin Cantor'un köşegen yöntemiyle nasıl çıktığını gösterir.

::: figure fig:halt-opening {fig=f5-halt-opening width=1.0}
Durma tablosu. On iki $e$ sayısı ve aynı on iki $x$ sayısı için, $e$ satırı ile $x$ sütunundaki hücre, $P_e$ programı $x$ girdisinde duruyorsa dolu, çalışma hiç bitmiyorsa boştur. $x = e$ olan hücreler köşegeni oluşturur ve çerçevelenmiştir. Aşağıdaki $D$ satırının bir hücresi, ancak ve ancak köşegenin aynı sütundaki hücresi boş ise doludur. $e$ girdisinde ancak ve ancak $(e, e)$ hücresi boş ise duran bir $D$ programı, bu tür her tabloda her satırdan farklıdır, dolayısıyla hiçbir $P_e$ değildir. @thm:halt-halting ispatı budur.
:::

`examples/F5/univ` Go paketinde evrensel program, s-m-n dönüştürücüsü ve dönüşümlü yürütme vardır. Böylece bölümdeki her iz paketle yeniden çalıştırılabilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kısa bir programın numarasını ve bir numaranın programını bulmak, bir fonksiyonun birçok indisini üretmek;
- evrensel programın bir programı numarasından nasıl çalıştırdığını açıklamak ve izini izlemek;
- s-m-n teoremini ifade etmek ve ispatlamak, onu programlardan program kurmak için kullanmak;
- durma probleminin hem $K$ için hem de ikililer için karar verilemez olduğunu ispatlamak;
- meşgul kunduz fonksiyonunun her tam hesaplanabilir fonksiyonu sonunda aştığını ispatlamak;
- bir programın durduğu girdileri dönüşümlü yürütmeyle listelemek ve akla ilk gelen sıranın neden işe yaramadığını söylemek.

## Ön koşullar

Bölüm 1'den $P_e$ ve $\varphi_e$ program numaralamasını (@prop:rgm-numbering), makroları (@prop:rgm-macro) ve @thm:rgm-uncomputable-exists köşegen yöntemini bilmeniz gerekir. Bölüm 2'den kelimeler üzerinde hesaplanabilir fonksiyonları (@def:turm-computable), @thm:turm-equivalence teoremini, meşgul kunduz fonksiyonlarını (@def:turm-busy-beaver) ve @exr:turm-two-symbols-proof alıştırmasını bilmeniz gerekir. Bölüm 3'ten kapanış kurallarını (@thm:prec-closure) ve dizilerin kodlanmasını (@prop:prec-coding) bilmeniz gerekir. Bölüm 4'ten Kleene normal biçimini (@thm:murec-normal-form), adım fonksiyonunu (@thm:murec-step-primitive) ve @thm:murec-recursive-computable teoremini bilmeniz gerekir.
