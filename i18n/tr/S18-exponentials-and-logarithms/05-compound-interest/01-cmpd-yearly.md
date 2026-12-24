---
title: "Yılda bir faiz"
source: content/S18-exponentials-and-logarithms/05-compound-interest/01-cmpd-yearly.md
source_hash: "75a8c9e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S9'da 10 000'i yıllık $\%10$ ile biriktirmiştiniz ve banka her yılın sonunda [[interest|faizi]] [[principal|anaparaya]] ekliyordu. Üç yıl sonra paranız $10\,000 \cdot 1.1^3 = 13\,310$ olmuştu. Bölüm 1'in diliyle söylersek, para sabit bir çarpanla büyür. Bu kısımda bu bakışla yeni sorulara cevap veriyoruz: şimdi ne kadar biriktirmeli ve hangi oran bir tutarı başka bir tutara dönüştürür?

## Bir çarpanla büyüme olarak bileşik faiz

Bundan sonra bir [[interest-rate|faiz oranını]] ondalık sayı olarak yazarız: $\%5$, $r = 0.05$ demektir. Bir yılda tutar kendisinin $r$ katı kadar artar, yani $1 + r$ ile çarpılır.

::: proposition prop:cmpd-yearly (Yılda bir faiz)
$P$ anaparası, her yılın sonunda eklenen yıllık $r$ oranıyla bileşik faiz kazanır. Tam $t$ yıl sonra tutar şudur:
$$ A = P (1 + r)^t. $$
:::

::: proof
Her yıl tutarı $1 + r$ ile çarpar. Yani tutar, başlangıç değeri $P$ olmak üzere $1 + r$ sabit çarpanıyla büyür ve @prop:dbl-formula önermesi $t$ adım sonra $A = P(1 + r)^t$ sonucunu verir.
:::

Demek ki anapara [[initial-value|başlangıç değeri]] ve $1 + r$ [[growth-factor|büyüme çarpanı]]dır. Bileşik faiz, yılda bir adımlık [[exponential-growth|üstel büyüme]]dir. @fig:cmpd-ladder, $\%5$ ile 1000 için adımları gösterir.

::: figure fig:cmpd-ladder {fig=s18-cmpd-ladder width=0.95}
Yıllık $\%5$ ile 1000. (a) Zamanda ileri: her yıl tutarı 1.05 ile çarpar. (b) Zamanda geri: geriye giden her yıl tutarı 1.05'e böler. Şimdi 1000 olan tutarın bir yıl önceki değeri 952.38, iki yıl önceki değeri 907.03'tür.
:::

## Uzun vadede basit ve bileşik faiz

$r$ oranlı basit faizde anapara her yıl $Pr$ kazanır ve $t$ yıl sonra tutar $P(1 + rt)$ olur. Bu doğrusal bir kuraldır. Bileşik faizde tutar $P(1 + r)^t$ olur. Bölüm 1'de Bernoulli eşitsizliğini ispatlamıştınız: $(1 + r)^t \ge 1 + rt$. Bu eşitsizlik, bileşik faizin basit faizden hiçbir zaman az ödemediğini söyler. İspatı bundan fazlasını verir.

::: proposition prop:cmpd-beats-simple (Bileşik faiz daha çok öder)
$P > 0$ ve $r > 0$ olsun. $t \ge 2$ olan her $t$ doğal sayısı için şu eşitsizlik vardır:
$$ P(1 + r)^t > P(1 + rt). $$
$t = 0$ ve $t = 1$ için iki tutar eşittir.
:::

::: proof
$t = 0$ için iki taraf da $P$'dir, $t = 1$ için iki taraf da $P(1 + r)$'dir. $t = 2$ için $(1 + r)^2 = 1 + 2r + r^2 > 1 + 2r$ olur, çünkü $r^2 > 0$. Bir $t \ge 2$ için $(1 + r)^t > 1 + rt$ olduğunu varsayalım. Pozitif $1 + r$ sayısıyla çarpalım:
$$ (1 + r)^{t+1} > (1 + rt)(1 + r) = 1 + r(t + 1) + r^2 t > 1 + r(t + 1). $$
Böylece eşitsizlik her $t$'den $t + 1$'e geçer ve her $t \ge 2$ için geçerlidir. $P > 0$ ile çarpalım.
:::

Fark başta küçüktür, sonra büyür. @fig:cmpd-race, $\%6$ ile 1000'i 30 yıl boyunca gösterir. Basit faizle tutar 2800'e ulaşır. Bileşik faizle $1000 \cdot 1.06^{30} \approx 5743.49$ olur; bu, basit faizle bulunanın iki katından fazladır.

::: figure fig:cmpd-race {fig=s18-cmpd-race width=0.85}
Yıllık $\%6$ ile 30 yıl boyunca 1000. Basit faiz $1000(1 + 0.06t)$ doğrusunu, bileşik faiz $1000 \cdot 1.06^t$ noktalarını verir. Boyalı fark, faizin faizidir. 30 yıl sonra bu fark 2943.49'dur.
:::

## Bugünkü değer

Yıllık $\%5$ ile 5 yıl sonra 10 000'iniz olması için bugün ne kadar biriktirmelisiniz? $P \cdot 1.05^5 = 10\,000$ eşitliğini sağlayan $P$ sayısı gerekir. Bölelim:
$$ P = \frac{10\,000}{1.05^5} = 10\,000 \cdot 1.05^{-5} \approx 7835.26. $$
$P$ sayısı, 5 yıl sonraki 10 000'in bugünkü değeridir. Genel olarak $t$ yıl sonraki $A$ tutarının bugünkü değeri $P = A(1 + r)^{-t}$ olur. Negatif üs, @sec:dbl-back-in-time kısmında olduğu gibi saati geriye çalıştırır.

::: example ex:cmpd-present (Hangi hediye daha değerli?)
Canan şimdi 5000 ya da 4 yıl sonra 6000 alabilir. Banka yıllık $\%4$ öder. Hangi hediye daha değerlidir?

4 yıl sonraki 6000'in bugünkü değeri $6000 \cdot 1.04^{-4} \approx 5128.83$'tür. Bu 5000'den fazladır, yani sonra gelen hediye daha değerlidir. Başka bir deyişle, şimdi biriktirilen 5000, 4 yılda yalnızca $5000 \cdot 1.04^4 \approx 5849.29$ olur.
:::

## Hangi oran?

Hangi yıllık oran bir tutarı 10 yılda ikiye katlar? $(1 + r)^{10} = 2$ olmalıdır. $1 + r$ pozitif bir sayıdır, yani 2'nin pozitif onuncu köküdür ve Bölüm 2 bunu bir kuvvet olarak yazar:
$$ 1 + r = 2^{1/10} \approx 1.0718, \qquad r \approx 0.0718. $$
Yaklaşık $\%7.18$'lik bir oran parayı 10 yılda ikiye katlar. Aynı şekilde, $P$ tutarı $t$ yılda $A$ olursa $1 + r = \left(\frac{A}{P}\right)^{1/t}$ olur.

::: example ex:cmpd-house (Bir fiyatın büyümesi)
Bir dairenin fiyatı 2010'da 80 000, 2022'de 125 000 idi. Fiyatın her yıl aynı yüzdeyle büyüdüğünü varsayın. Bu yüzdeyi bulun.

12 yıl var, bu yüzden $(1 + r)^{12} = \frac{125\,000}{80\,000} = 1.5625$ olur. O hâlde $1 + r = 1.5625^{1/12} \approx 1.0379$ olur. Fiyat yılda yaklaşık $\%3.8$ artmıştır.
:::

::: pitfall pit:cmpd-divide-growth (Büyümeyi yıl sayısına bölmeyin)
“Fiyat 12 yılda $\%56.25$ büyüdü, yani her yıl yüzde $\frac{56.25}{12} \approx 4.69$ büyüdü.” Bu, basit faizin kuralıdır. Kontrol edin: $1.0469^{12} \approx 1.73$, $1.5625$ değil. Yıllık çarpanlar çarpılır, bu yüzden bölme değil kök alırız.
:::

“Para kaç yıl sonra ikiye katlanır?” sorusu daha zordur. $1.05^t = 2$ denklemindeki $t$ sayısını bulmamız gerekir ve bilinmeyen üstedir. Şimdilik yalnızca değer deneyebiliriz: $1.05^{14} \approx 1.98$ ve $1.05^{15} \approx 2.08$, yani para on beşinci yılda ikiye katlanır. Bölüm 9 bu tür denklemleri logaritmalarla çözer.

::: check chk:cmpd-yearly
1. Yıllık $\%3$ ile 2500'ün 8 yıl sonraki tutarını bulun.
2. Yıllık $\%5$ ile 6 yıl sonraki 20 000'in bugünkü değerini bulun.
3. Bir tutar 5 yılda 4000'den 5000'e çıkıyor. Yıllık oranı yüzde olarak iki ondalık basamakla bulun.
4. @fig:cmpd-race içindeki farkın her yıl neden büyüdüğünü @prop:cmpd-beats-simple önermesiyle açıklayın.
:::
