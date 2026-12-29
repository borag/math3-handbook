---
title: Hilbert programı ve ondan kalanlar
source: content/F13-proof-theory/01-hilberts-program/index.md
source_hash: "1748897d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Matematik, çelişkisiz olduğunu ispatlayabilir mi? 1920'lerde Hilbert bunun mümkün olduğunu düşünüyordu. Matematiği kesin kurallara bağlı sembol dizgileri olarak yazmak, sonra da kuralların hiçbir zaman $0 = 1$'e götürmediğini sonlu araçlarla ispatlamak istiyordu. Birkaç yıl sonra Gödel, bunun Hilbert'in tasarladığı biçimde yürüyemeyeceğini gösterdi.

Bu bölüm hikâyenin iki yarısını da kesin tanımlar ve eksiksiz ispatlarla anlatır. Sonra geriye ne kaldığını sorar. Cevap, her teoriye yöneltilebilecek bir sorular listesidir ve ispat teorisi bu soruları inceler. Bu kitabın geri kalanı bunu aritmetik için yapar.

@fig:hilp-opening, bu türden bir sistem gösterir. Sistem o kadar küçüktür ki bütünüyle anlaşılabilir.

::: figure fig:hilp-opening {fig=f13-hilp-opening width=1.0}
$SS0 + SS0 = SSSS0$ eşitliğinin ağaç olarak türetimi. Sonuç en alttadır. Her yatay çizginin üstünde bir kuralın kullandığı eşitlikler, sağında kuralın adı vardır. Üç yaprak, toplama ilişkin iki kuralın örnekleridir.
:::

@sec:hilp-opening, her şeyin görülebildiği sekiz kurallı bir hesapla başlar: $2 + 2 = 4$ eşitliğinin türetimi ve $0 = S0$ eşitliğinin hiçbir türetiminin olmadığının ispatı. @sec:hilp-program, Hilbert'in ne istediğini ve bunun neden yeterli olacağını açıklar. @sec:hilp-pra, “sonlu araçlar” sözünün kesin bir biçimini, $\mathsf{PRA}$ teorisini verir. @sec:hilp-arithmetization ispatları sayılara çevirir ve $\mathsf{PRA}$'nın kendi hesaplarını izleyebildiğini gösterir. @sec:hilp-second, ikinci eksiklik teoremini $\mathsf{PRA}$'yı içeren bütün teoriler için ispatlar ve “ispattır” diyen formüle ne kadar çok şeyin bağlı olduğunu gösterir. İyi haber @sec:hilp-relative kısmındadır: $\mathsf{PRA}$, başka bir teori tutarlıysa belli bir teorinin de tutarlı olduğunu sık sık ispatlayabilir. @sec:hilp-speedup, daha güçlü bir teorinin, zayıf teorinin de ispatladığı cümleler için bile çok daha kısa ispatları olduğunu gösterir. @sec:hilp-questions kitabın sorularını listeler ve @sec:hilp-computing ispatları denetleyen bir program içerir.

İlk iki kısım az hazırlık ister. Bölümün merkezi, sonucuyla birlikte @thm:hilp-provable-completeness teoremidir ve Bölüm 4 ile Bölüm 8 ikisini de kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Hilbert programının ne istediğini ve Gödel'in teoreminin bunun hangi kısmını olanaksız kıldığını söylemek;
- $\mathsf{PRA}$ içinde, niceleyicisiz formüller için tümevarımla ispat yapmak;
- üç türetilebilirlik koşulunu $\mathsf{PRA}$ içinde ispatlamak ve ikinci eksiklik teoremini bunlardan türetmek;
- bir tutarlılık önermesinin neden “ispattır” diyen formüle bağlı olduğunu açıklamak;
- bir teorinin yorumunu, $\mathsf{PRA}$ içinde bir göreli tutarlılık ispatına çevirmek;
- tek bir yeni aksiyomun ispatları, her hesaplanabilir fonksiyonun ölçüsünden daha çok kısaltabildiğini ispatlamak;
- ispat teorisinin beş sorusunu ve bunların $\mathsf{PA}$ için cevaplarını söylemek.

## Ön koşullar

F2'den doğal çıkarım (@def:fnd-derivable), $\mathsf{Q}$ ve $\mathsf{PA}$'nın aksiyomları (@def:pa-robinson, @def:pa-peano-arithmetic) ile formüllerin ve türetimlerin kodlanması (@def:inc-godel-number) gerekir. Eksiklik teoremlerinin ifadeleri de gerekir (@thm:inc-first, @thm:inc-second). F5'ten, kapalılık özellikleriyle birlikte ilkel özyinelemeli fonksiyonlar gerekir (@def:prec-primitive-recursive, @thm:prec-closure, @prop:prec-course-of-values). Kleene'nin normal biçim teoremi (@thm:murec-normal-form), $\Sigma_1$ formülleri (@def:ginc-sigma-one) ve Löb teoremi (@thm:ginc-lob) de gerekir. F7'den, teorilerin güçlerine göre nasıl karşılaştırıldığını bilmek yararlıdır (@sec:tstr-ways).
