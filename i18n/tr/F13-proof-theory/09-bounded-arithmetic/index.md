---
title: Sınırlı aritmetik ve polinom zaman
source: content/F13-proof-theory/09-bounded-arithmetic/index.md
source_hash: "431cc4f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Beş basamaklı bir sayı, örneğin 99 999 alın ve onu kâğıt kalemle kendisiyle çarpın. Bu birkaç dakika sürer ve 9 999 800 001 sonucunun on basamağı vardır. Şimdi bir arkadaşınız $2^{99\,999}$ sayısını istiyor. Bu sayının 30 103 basamağı vardır ve yaklaşık on sayfa doldurur.

Bir program da sizinle aynı durumdadır. $x$'in basamaklarını alır ve bir cevabın basamaklarını yazmak zorundadır. Cevap sorudan çok daha uzunsa hiçbir zekâ işe yaramaz: Program hızlı olamaz, çünkü yazmak çok uzun sürer.

@fig:barm-opening, aynı $x$'ten yapılmış dört sayının uzunluklarını gösterir. İlk üçü yazılabilir. Sonuncusu büyük $x$'ler için erişim dışındadır.

::: figure fig:barm-opening {fig=f13-barm-opening width=0.9}
$x$'in değeri 99 ise dört sayının kaçar ikili basamağı vardır? $x \cdot x$'in çubuğu $x$'in çubuğunun iki katı uzunluktadır. $x \mathbin{\#} x$'in çubuğunun uzunluğu, $x$'in uzunluğunun karesinden bir fazladır. $2^x$'in çubuğunun uzunluğu, $x$'in kendisinden bir fazladır.
:::

Bölüm 8'de tümevarımlı bir ispat bir programa dönüştü. Program ilkel özyinelemeliydi ve böyle bir program, herhangi bir bilgisayarın var olduğu süreden daha uzun çalışabilir. Bu bölümde, ispatları *hızlı* programlar veren bir teori arıyoruz. Hesaplama teorisinde “hızlı” sözcüğünün kesin bir anlamı vardır: Adım sayısı en çok, girdinin basamak sayısının bir polinomu kadardır.

Demek ki iki şeyi küçük tutmalıyız: sayıları ve tümevarımları. 0'dan $x$'e bir tümevarımın $x$ adımı vardır ve bu çok fazladır. Her adımda bir basamak ekleyen bir tümevarımın ise yalnızca $x$'in basamakları kadar adımı vardır. S. Buss bu tek değişikliğin yettiğini buldu. Doğru biçimdeki bir önermenin kısa tümevarımlı bir ispatından, polinom zamanda çalışan bir program okunabilir. Ve böyle her program bir ispattan gelir.

Bu, ispatları P'nin NP'ye eşit olup olmadığı sorusuna bağlar. Bölüm bu soruyu cevaplamaz. Belli bir ispat türünün ne vereceğini gösterir.

@sec:barm-parikh, sembolleri yalnızca kısa sayılar yapan bir teorinin $2^x$'in var olduğunu ispatlayamayacağını gösterir. @sec:barm-smash, doğru uzunlukta sayılar veren bir sembol ekler ve @sec:barm-cobham hızlı fonksiyonları makineler olmadan betimler. @sec:barm-formulas ve @sec:barm-theories formülleri ve teorileri kurar. @sec:barm-witnessing ana teoremi ispatlar ve @sec:barm-complexity teorileri P ve NP ile karşılaştırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir terimin değerinin ne kadar uzun olabileceğini tahmin etmek ve bununla bir teorinin bir fonksiyonun tam olduğunu ispatlamadığını göstermek;
- bir fonksiyonu, bir sınırla, basamaklar üzerinde özyinelemeyle tanımlamak ve adımlarını saymak;
- kısa tanığı olan bir koşulu, bir sınırlı niceleyicisi olan bir formül olarak yazmak ve formülün tanımladığı NP kümesini bulmak;
- olağan bir tümevarımı bir polinom tümevarımına çevirmek ve bunun bedelini söylemek;
- polinom tümevarımlı bir ispattan hızlı bir program okumak;
- Buss'ın teorileri ve polinom hiyerarşisi hakkında neyin bilindiğini, neyin açık olduğunu söylemek.

## Ön koşullar

F2'den sınırlı formülleri ve kompaktlık teoremini bilmeniz gerekir (@def:pa-delta-zero, @thm:lsk-compactness). F5'ten bir makinenin süresini ve P ile NP sınıflarını bilmeniz gerekir (@def:pnp-time, @def:pnp-time-class, @def:pnp-np). Bölüm 8'den $\mathsf{I}\Sigma_0$ teorisi (@def:frag-sigma-induction), @sec:barm-witnessing için ayrıca @thm:frag-free-cut ve @lem:frag-witnessing lemmasının ispatı gerekir.

Ana teoreme çabuk ulaşmak istiyorsanız Kısım 9.3-9.7'yi okuyun. Oradaki ispatlar Kısım 9.2'yi kullanmaz.
