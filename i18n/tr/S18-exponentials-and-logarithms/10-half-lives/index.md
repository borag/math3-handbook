---
title: Yarı ömürler ve ikiye katlanma süreleri
source: content/S18-exponentials-and-logarithms/10-half-lives/index.md
source_hash: "e3617ac4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fincan kahvede yaklaşık 100 mg kafein vardır. Vücut kafeini yavaş yavaş atar. Birçok yetişkinde kafeinin yarısı 5 saat sonra gitmiş olur, geri kalanın yarısı da 5 saat daha sonra gider. Fincanı saat 8:00'de içersiniz. Saat 13:00'te vücudunuzda yaklaşık 50 mg, saat 18:00'de yaklaşık 25 mg, saat 23:00'te yaklaşık 12.5 mg kalır (@fig:hlf-opening).

::: figure fig:hlf-opening {fig=s18-hlf-opening width=0.8}
Bir fincan kahvedeki kafeinin vücuttaki miktarı; yarı ömür 5 saattir. Her 5 saatte miktar yarıya düşer: 100, 50, 25, 12.5 ve 6.25 mg. İlk 5 saatte vücut 50 mg atar, saat 23:00 ile 4:00 arasında ise yalnızca 6.25 mg atar.
:::

Yalnızca 10 mg, yani fincanın onda biri ne zaman kalır? Grafik şunu söylüyor: 15 saatten sonra ve 20 saatten önce. Peki tam olarak ne zaman? Ayrıca vücut ilk adımda 50 mg, dördüncü adımda yaklaşık 6 mg atarken, 5 saatlik adımlar başta ve sonda neden eşit? Bu bölümde iki soruyu da cevaplıyoruz. İlk sorunun cevabı $5 \log_2 10 \approx 16.6$ saattir, yani o gece, gece yarısını biraz geçe, 0:37 civarı.

::: note {for=teachers}
@sec:hlf-doubling-time ve @sec:hlf-half-life bölümün çekirdeğidir. İki ispat da $b^{t + s} = b^t b^s$ eşitliğinden gelir ve öğrenciler başlangıç anı $t$'nin sadeleştiğini görmelidir. @sec:hlf-rule-of-70, 70 kuralını $\ln(1 + r)$ için sınırlarla ispatlar ve $e^x > 1 + x$ eşitsizliğini N1 Analiz cildinden alır. @sec:hlf-dating, yarı ömrü karbon-14 ile yaş tayinine uygular. @sec:hlf-semi-log için yarı logaritmik kâğıtla ya da bir hesap tablosuyla yapılacak bir ders gerekir. @ex:hlf-dice örneğindeki zarlar iyi bir sınıf deneyi olur.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir üstel modelde niceliğin, hangi andan başlarsak başlayalım, aynı sürede ikiye katlandığını ya da yarıya indiğini ispatlamak ve bu süreyi logaritmalarla hesaplamak;
2. bir modeli $a \cdot 2^{t/T}$ ya da $a \left(\frac12\right)^{t/H}$ biçiminde yazmak ve iki ölçümden $T$ ya da $H$ değerini bulmak;
3. 70 kuralını kullanmak, neden işe yaradığını açıklamak ve hatası için bir sınır vermek;
4. bir örneğin yaşını karbon-14 oranından bulmak;
5. verileri yarı logaritmik grafikte çizmek, üstel bir modelin uyup uymadığına karar vermek ve modeli bir doğrudan okumak.

## Başlamadan önce

Bölüm 1'den bir çarpanla büyümeyi ve azalmayı bilmeniz gerekir. Bölüm 4'ten $Q(t) = a \cdot b^t$ üstel modelini ve grafiğini bilmeniz gerekir. Bölüm 6'dan $e$ sayısını ve sürekli bileşik faizi bilmeniz gerekir. Bölüm 7'den logaritmayı bilmeniz gerekir (@def:logd-log): $\log_b x$, $b^y = x$ eşitliğini sağlayan $y$ üssüdür. $\log$ onluk logaritma, $\ln$ doğal logaritmadır. Bölüm 8'den logaritmanın özelliklerini ve taban değiştirmeyi (@thm:logl-change), Bölüm 9'dan $a \cdot b^x = c$ denkleminin çözümünü (@thm:xeq-solve) bilmeniz gerekir.
