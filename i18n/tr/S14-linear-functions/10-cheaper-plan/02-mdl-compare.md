---
title: Hangi tarife daha ucuz?
source: content/S14-linear-functions/10-cheaper-plan/02-mdl-compare.md
source_hash: "7feeb617"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün başındaki iki telefon tarifesine yeniden bakın: A tarifesi için $y = 4x + 50$, B tarifesi için $y = x + 110$. A tarifesi daha düşükten başlar, B tarifesi ise daha yavaş artar. Yani A tarifesi önce daha ucuzdur ve bir noktada B tarifesi ona yetişir. Bu nokta nerede ve ondan sonra ne olur?

## Kesişme noktası karar verir

Tarifeler $4x + 50 = x + 110$ olduğunda aynı tutar. Bu, $3x = 60$ ve $x = 20$ verir. Yani doğrular $(20, 130)$ noktasında kesişir. Bir $x$ için hangi tarifenin daha ucuz olduğuna karar vermek için, S11'deki $4x + 50 < x + 110$ [[linear-inequality|birinci dereceden eşitsizliğinde]] olduğu gibi tutarları karşılaştırırız. Sıradaki teorem bunu bütün tarife çiftleri için bir kerede yapar.

::: theorem thm:mdl-cheaper (İki modelden hangisi daha düşük)
$y = m_1 x + b_1$ ve $y = m_2 x + b_2$, $m_1 > m_2$ olan iki doğrusal model olsun. Şu sayıyı alalım:
$$x^{*} = \frac{b_2 - b_1}{m_1 - m_2}.$$
O zaman $x < x^{*}$ için $m_1 x + b_1 < m_2 x + b_2$ olur, $x = x^{*}$ için iki değer eşittir ve $x > x^{*}$ için $m_1 x + b_1 > m_2 x + b_2$ olur.
:::

::: proof
@prop:mdl-sum gereğince iki değerin farkı şudur:
$$(m_1 x + b_1) - (m_2 x + b_2) = (m_1 - m_2)x - (b_2 - b_1) = (m_1 - m_2)(x - x^{*}),$$
çünkü $(m_1 - m_2)x^{*} = b_2 - b_1$. İlk çarpan $m_1 - m_2$ pozitiftir. Bu yüzden farkın işareti $x - x^{*}$ ile aynıdır: $x < x^{*}$ için negatif, $x = x^{*}$ için sıfır, $x > x^{*}$ için pozitiftir.
:::

Sözle söylersek: değişim oranı büyük olan model kesişme noktasından önce daha düşük, sonra daha yüksektir. Değişim oranı küçük olan model büyük girdilerde kazanır.

::: example ex:mdl-phone (İki telefon tarifesi)
A tarifesinin değişim oranı daha büyüktür: $m_1 = 4$ ve $b_1 = 50$. B tarifesinde $m_2 = 1$ ve $b_2 = 110$. O zaman $x^{*} = \frac{110 - 50}{4 - 1} = 20$ olur. @thm:mdl-cheaper gereğince A tarifesi 20 gigabaytın altında daha ucuzdur, 20 gigabaytta iki tarife aynı tutar, 20 gigabaytın üstünde B tarifesi daha ucuzdur. 10 gigabaytla kontrol edin: A 90, B 120 lira tutar. 30 gigabaytla: A 170, B 140 lira tutar.
:::

::: example ex:mdl-never (Örnek olmayan bir durum: hiç yer değiştirmeyen tarifeler)
C tarifesi her ay 60 lira ve her gigabayt için 4 lira tutar. Değişim oranı A tarifesininkiyle aynıdır, bu yüzden teorem uygulanmaz. $y = 4x + 50$ ve $y = 4x + 60$ doğruları, Bölüm 5'teki gibi paraleldir ve hiç kesişmez. A tarifesi her veri miktarında 10 lira daha ucuzdur.

D tarifesi her ay 40 lira ve her gigabayt için 3 lira tutar. A tarifesiyle karşılaştırınca $x^{*} = \frac{40 - 50}{4 - 3} = -10$ olur. Her veri miktarı en az 0'dır, yani $-10$'un sağında kalır. Bu yüzden D tarifesi bütün veri miktarlarında A tarifesinden ucuzdur. Kesişme noktası vardır ama anlamlı girdilerin dışındadır.
:::

## Üç tarife

Üç tarife olunca onları ikişer ikişer karşılaştırırız ve kesişme noktaları girdileri aralıklara böler. @fig:mdl-three bir yüzme havuzu için üç ödeme biçimini gösteriyor.

::: figure fig:mdl-three {fig=s14-mdl-three width=0.65}
Bir havuz için üç ödeme biçiminin aylık tutarı: girişe göre $y = 20x$, kartla $y = 10x + 60$ ve abonelikle $y = 150$. Kalın kırık çizgi, her giriş sayısı için en düşük tutardır. 6 ve 9 girişte bir ödeme biçiminden ötekine geçer.
:::

::: example ex:mdl-three (Üç ödeme biçimi)
Bir havuzda üç ayrı ücret var. P: her giriş için 20 lira. Q: aylık 60 lira tutan bir kart, sonra her giriş için 10 lira. R: aylık 150 lira tutan bir abonelik, giriş sayısı sınırsız. Bir aydaki her $x$ giriş sayısı için hangisi en ucuzdur?

Adım 1. Modelleri yazın: P için $y = 20x$, Q için $y = 10x + 60$, R için $y = 150$ (değişim oranı 0).

Adım 2. Çiftlerin kesişme noktalarını bulun. P ve Q: $20x = 10x + 60$, yani $x = 6$. Q ve R: $10x + 60 = 150$, yani $x = 9$. P ve R: $20x = 150$, yani $x = 7.5$.

Adım 3. Her çift için @thm:mdl-cheaper kullanın. $x < 6$ için P, Q'dan ucuzdur ve $x < 7.5$ olduğundan P, R'den de ucuzdur. $6 < x < 9$ için Q, P'den ucuzdur ve $x < 9$ olduğundan Q, R'den de ucuzdur. $x > 9$ için R, Q'dan ucuzdur ve $x > 7.5$ olduğundan R, P'den de ucuzdur.

Adım 4. Cevaplayın ve kontrol edin. 5 girişe kadar girişe göre ödeyin, 7 ya da 8 giriş için kartı alın, 10 ya da daha fazla giriş için aboneliği alın. 6 girişte P de Q da 120 lira, 9 girişte Q da R de 150 lira tutar. 8 girişle kontrol edin: P 160, Q 140, R 150 lira tutar.
:::

P ve R'nin kesişme noktası olan 7.5 cevabı değiştirmez, çünkü orada Q ikisinden de ucuzdur.

::: pitfall pit:mdl-one-number (Tek bir sayı cevap değildir)
Hangi telefon tarifesinin daha ucuz olduğu sorulunca Canan $x = 20$ bulur ve “20 gigabayt” yazar. Bu, tarifelerin aynı tuttuğu yerdir, sorunun cevabı değildir. Cevap her girdi aralığı için bir tarife söyler: 20 gigabaytın altında A tarifesi, üstünde B tarifesi. Hangi tarafın hangisi olduğundan emin olmak için her iki taraftan birer girdi deneyin.
:::

::: check chk:mdl-compare
1. E tarifesi $5x + 30$ lira, F tarifesi $3x + 70$ lira tutuyor. Hangi $x$ değerleri için E tarifesi daha ucuzdur?
2. A taksisi açılışta 10 lira, her kilometre için 3 lira alıyor. B taksisi açılışta 4 lira, her kilometre için 4 lira alıyor. 4 km'lik bir yolculukta ve 10 km'lik bir yolculukta hangi taksi daha ucuzdur? Ücretler nerede eşitlenir?
3. İki tarife $6x + 25$ ve $6x + 40$ lira tutuyor. Doğruları nerede kesişir?
4. G tarifesi her ay 30 lira ve her saat için 5 lira tutuyor. H tarifesi her ay 20 lira ve her saat için 2 lira tutuyor. H tarifesi her saat sayısı için daha ucuz mudur? @thm:mdl-cheaper kullanın.
:::
