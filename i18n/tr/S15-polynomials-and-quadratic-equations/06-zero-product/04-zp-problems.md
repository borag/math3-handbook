---
title: İkinci dereceden denklemlere götüren problemler
source: content/S15-polynomials-and-quadratic-equations/06-zero-product/04-zp-problems.md
source_hash: "52dd072a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sayılar, alanlar ve hareketle ilgili birçok problem ikinci dereceden denklemlere götürür. Yöntem hep aynıdır. Bilinmeyen niceliğe bir ad veririz, problemin verilerini bir denklem olarak yazarız ve denklemi çarpanlara ayırarak çözeriz. En sonda probleme döneriz: ikinci dereceden bir denklemin iki kökü olabilir ve problem bu köklerden birini, ikisini ya da hiçbirini kabul edebilir.

## Sayılar

::: example ex:zp-consecutive
Ardışık iki tam sayının çarpımı 156'dır. Bu sayıları bulun.

Sayılar $n$ ve $n + 1$ olsun. O zaman $n(n + 1) = 156$ olur, yani $n^2 + n - 156 = 0$. Çarpımı $-156$, toplamı 1 olan iki sayı gerekir. $156 = 12 \cdot 13$ olduğundan bu sayılar 13 ve $-12$'dir:
$$ (n + 13)(n - 12) = 0. $$
Demek ki $n = 12$ ya da $n = -13$. Sayıların pozitif olması gerekiyorsa bunlar 12 ve 13'tür. Negatif sayılara izin varsa $-13$ ve $-12$ ikinci bir cevaptır, çünkü $(-13) \cdot (-12) = 156$.
:::

İki kök yalnızca denkleme değil, probleme de aittir. Hangi köklerin soruyu cevapladığına karar vermek için soruyu yeniden okuyun.

## Alanlar

::: example ex:zp-frame
Bir resim 30 cm genişliğinde ve 20 cm yüksekliğindedir. Resmin dört kenarında da aynı genişlikte bir çerçeve vardır. Resim ve çerçeve birlikte 1200 santimetrekarelik yer kaplar. Çerçeve kaç santimetre genişliğindedir?

Çerçevenin genişliği $x$ cm olsun. Çerçeveli resmin genişliği $30 + 2x$ cm, yüksekliği $20 + 2x$ cm olur (@fig:zp-frame). Buradan şu denklem çıkar:
$$ (30 + 2x)(20 + 2x) = 1200. $$
Sol tarafı açın: $600 + 100x + 4x^2 = 1200$. Yani $4x^2 + 100x - 600 = 0$. Her iki tarafı 4'e bölün. Bu işlem güvenlidir, çünkü 4 sıfırdan farklı bir sayıdır:
$$ x^2 + 25x - 150 = 0, \qquad (x + 30)(x - 5) = 0. $$
Demek ki $x = 5$ ya da $x = -30$. Genişlik pozitiftir, bu yüzden çerçeve 5 cm genişliğindedir. Kontrol edin: $40 \cdot 30 = 1200$.
:::

::: figure fig:zp-frame {fig=s15-zp-frame width=0.6}
$x$ cm genişliğinde bir çerçeve içindeki 30 cm × 20 cm boyutlarında bir resim. Dıştaki dikdörtgenin kenarları $30 + 2x$ cm ve $20 + 2x$ cm'dir.
:::

::: example ex:zp-paths
Bir tarla 20 m uzunluğunda ve 15 m genişliğindedir. Aynı genişlikte iki düz yol, her biri bir kenara paralel olacak şekilde tarlayı keser. Tarlanın geri kalanı, 234 metrekare, çimendir. Yollar kaç metre genişliğindedir?

Yolların genişliği $x$ m olsun. Yollar çimeni dört parçaya böler. @fig:zp-paths içindeki (b) resminde dört parçayı birbirine yaklaştırıyoruz. Parçalar $20 - x$ m uzunluğunda ve $15 - x$ m genişliğinde tek bir dikdörtgen oluşturur. Buradan şu denklem çıkar:
$$ (20 - x)(15 - x) = 234. $$
Açın: $300 - 35x + x^2 = 234$, yani $x^2 - 35x + 66 = 0$. Çarpımı 66, toplamı $-35$ olan iki sayı gerekir: bunlar $-2$ ve $-33$'tür. Böylece
$$ (x - 2)(x - 33) = 0, $$
yani $x = 2$ ya da $x = 33$. 33 m'lik bir yol tarladan geniştir, bu yüzden bu kökü reddederiz. Yollar 2 m genişliğindedir. Kontrol edin: $18 \cdot 13 = 234$.
:::

::: figure fig:zp-paths {fig=s15-zp-paths width=0.75}
(a) $x$ m genişliğinde iki yol, 20 m × 15 m boyutlarındaki bir tarlayı keser. (b) Dört çimen parçası birbirine yaklaştırılınca kenarları $20 - x$ m ve $15 - x$ m olan bir dikdörtgen oluşturur.
:::

Bu örnekte iki kök de pozitiftir ve yine de yalnızca biri problemi cevaplar. Denklem yolun tarlanın içinde olduğunu bilmez. Bu bilgiyi en sonda biz geri getirmeliyiz.

## Hareket

Bir topu dümdüz yukarı attığınızda top yükselir, yavaşlar, tepede bir an durur ve geri düşer. Fizik kitapları yüksekliğini zamanın ikinci dereceden bir polinomu olarak verir. Elden saniyede 20 metre hızla ayrılan bir top için basit bir model, $t$ saniye sonraki yüksekliği
$$ h = 20t - 5t^2 $$
olarak verir. Burada $h$, topun elin kaç metre üstünde olduğunu gösterir. 5 sayısı, 10'un yarısıdır. 10 ise Dünya'nın yüzeyine yakın düşen bir cismin ivmesinin yuvarlanmış değeridir. Gerçek değer yaklaşık 9.8 metre bölü saniye karedir ve sayıları küçük tutmak için 10 kullanırız.

::: example ex:zp-throw
Modeldeki top ne zaman elin 15 m üstündedir? Ne zaman ele geri döner?

İlk soru için $20t - 5t^2 = 15$. Bütün terimleri sağ tarafa geçirin, böylece $t^2$'nin katsayısı pozitif olur: $5t^2 - 20t + 15 = 0$. 5'e bölün:
$$ t^2 - 4t + 3 = 0, \qquad (t - 1)(t - 3) = 0. $$
Demek ki $t = 1$ ya da $t = 3$ (@fig:zp-throw). İki kök de soruyu cevaplar: top 1 saniye sonra, çıkarken, ve 3 saniye sonra, inerken 15 m yüksekliktedir.

İkinci soru için $h = 0$ olur, yani $20t - 5t^2 = 0$ ve $5t(4 - t) = 0$. Demek ki $t = 0$ ya da $t = 4$. 0 kökü topun elden ayrıldığı andır, 4 kökü ise ele geri döndüğü andır.
:::

::: figure fig:zp-throw {fig=s15-zp-throw width=0.55}
Topun $h = 20t - 5t^2$ yüksekliği. $t = 1$ ve $t = 3$ anlarında 15 m'dir, en yüksek noktaya $t = 2$ anında çıkar ve $t = 4$ anında ele geri döner.
:::

@fig:zp-throw iki soruyu gösteriyor. $h = 15$ doğrusu eğriyle iki kez kesişir. Eğrinin tepesi, 1 ile 3'ün tam ortasındaki $t = 2$ anındadır. Bu bir rastlantı değildir: @eq:zp-sum-of-roots gereğince iki kökün toplamı $-\frac{b}{a} = 4$'tür ve Bölüm 9, tepenin her zaman bu iki kökün tam ortasında olduğunu gösterir.

::: pitfall pit:zp-forget-problem (Probleme dönün)
Denklemin kökleri henüz cevap değildir. Her kök için sorun: bu kök probleme uyuyor mu? Uzunluklar ve süreler pozitiftir, bir yol da tarlasından geniş olamaz. Sonra cevabı birimiyle birlikte sözcüklerle yazın.
:::

::: check chk:zp-problems
1. Bir dikdörtgenin alanı 40 metrekaredir ve uzunluğu genişliğinden 3 m fazladır. Kenarlarını bulun.
2. Bir sayı ile karesinin toplamı 42'dir. Böyle bütün sayıları bulun.
3. $h = 20t - 5t^2$ modelinde top ne zaman elin 20 m üstündedir?
:::
