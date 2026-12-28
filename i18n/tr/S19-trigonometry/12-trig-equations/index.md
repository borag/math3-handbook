---
title: Trigonometrik denklemleri çözmek
source: content/S19-trigonometry/12-trig-equations/index.md
source_hash: "786edf6b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7'de, bir limandaki suyun gece yarısından $t$ saat sonraki derinliğini metre cinsinden veren bir model bulduk:
$$ d(t) = 2.7 + 1.9\cos\frac{2\pi(t - 3)}{12.4} . $$
Bir teknenin 2 m derinliğe ihtiyacı var. Tekne limana hangi saatlerde girebilir? @fig:teq-tide içindeki resim cevabı grafik üzerinde gösterir: dalga $d = 2$ doğrusunun yukarısında olduğu sürece tekne girebilir. Saatleri hesapla bulmak için $d(t) = 2$ denklemini çözmemiz gerekir. Bu denklem şudur:
$$ \cos\frac{2\pi(t - 3)}{12.4} = -\frac{0.7}{1.9} . $$

::: figure fig:teq-tide {fig=s19-teq-tide width=0.9}
Bir gün boyunca suyun $d(t)$ derinliği ve $d = 2$ doğrusu. Dört kez kesişirler. İlk iki zaman arasında ve son iki zaman arasında derinlik 2 m'den azdır.
:::

Bölüm 11'deki arkkosinüs, bu denklemin yalnız bir çözümünü verir. Ama grafik doğruyla bir günde dört kez kesişir, grafiği sürdürürsek sonsuz kez kesişir. Bu bölümde, çözümlerden birinden yola çıkarak bütün çözümleri bulmayı öğreneceğiz.

::: note {for=teachers}
Kısım 1, $\sin x = a$, $\cos x = a$ ve $\tan x = a$ denklemlerinin bütün çözümlerini Bölüm 11'deki esas değerlerden bulur. Kısım 2, bir aralıktaki çözümleri seçer ve gelgit problemini çözer. Kısım 3, daha zor denklemleri cebir ve özdeşliklerle temel denklemlere dönüştürür ve 0 olabilen bir ifadeye bölmeye karşı uyarır. Kısım 4, $a\sin x + b\cos x = c$ denklemini iki yolla çözer. Öğrencilerden, hesaplamadan önce grafiği ve doğruyu çizmelerini isteyin; ön bölüm de bunu önerir. Çizim, her periyotta kaç çözüm bekleyeceklerini söyler.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $\sin x = a$, $\cos x = a$ ve $\tan x = a$ denklemlerinin bütün çözümlerini bulmak ve bunları bir $k$ tam sayısıyla yazmak;
2. bir denklemin verilen bir aralıktaki çözümlerini bulmak ve çözüm sayısını grafiğin bir çizimiyle kontrol etmek;
3. bir yerine koyma, bir çarpanlara ayırma ya da bir özdeşlik sonrasında temel denkleme dönüşen denklemleri, hiçbir çözümü kaybetmeden çözmek;
4. $a\sin x + b\cos x = c$ denklemini çözmek ve trigonometrik denklemleri dalga modellerinde kullanmak.

## Başlamadan önce

Bölüm 7'den sinüsün ve kosinüsün $2\pi$ periyodunu (@thm:wav-period), tanjantın $\pi$ periyodunu (@prop:wav-tan-period) ve üç fonksiyonun sıfırlarını (@prop:wav-zeros) bilmeniz gerekir. Bölüm 8'den $\sin^2 x + \cos^2 x = 1$ kuralını (@thm:idn-pythagorean) bilmeniz gerekir. Bölüm 9 ve 10'dan toplam formüllerini ve iki kat açı formüllerini, $R\sin(x + \varphi)$ biçimini (@thm:afm-harmonic) ve $t = \tan\frac{x}{2}$ yerine koymasını (@thm:dha-t) bilmeniz gerekir. Bölüm 11'den $\arcsin$, $\arccos$ ve $\arctan$ fonksiyonlarını bilmeniz gerekir. S15'ten ikinci dereceden bir denklemin çözümünü bilmeniz gerekir.
