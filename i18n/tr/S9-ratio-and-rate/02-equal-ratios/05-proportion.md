---
title: Orantı
source: content/S9-ratio-and-rate/02-equal-ratios/05-proportion.md
source_hash: "c4f94345"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai, okuldaki bir parti için 5 bardak suya 3 bardak şurup koyduğu bir karışım hazırlıyor. Büyük bir kâsesi var ve 40 bardak su kullanmak istiyor. Kaç bardak şurup koymalı? $3 : 5$ ile aynı karışım olan ? : 40 oranına ihtiyacı var. İki oranın eşit olduğunu söyleyen bir ifadenin kendine ait bir adı vardır.

## İki eşit oran

::: definition def:eqr-proportion (Orantı) {lean="none: school language for the statement that two ratios are equivalent; the proposition below gives the test"}
İki oranın eşit olduğunu söyleyen $a : b = c : d$ ifadesine **orantı** denir. Bunu “$a$'nın $b$'ye oranı, $c$'nin $d$'ye oranına eşittir” diye okuruz.
:::

$2 : 3$ ve $4 : 6$ oranları denktir, bu yüzden bir orantı oluşturur: $2 : 3 = 4 : 6$. $2 : 3$ ve $4 : 5$ oranları ise denk değildir, bu yüzden bir orantı oluşturmaz. Mai'nin kâsesi, bir terimi eksik olan $3 : 5 = ? : 40$ orantısını verir. Görevi, iki oranı eşit yapan sayıyı bulmaktır.

Bir orantıdaki dört sayının yerleri sabittir. $a : b = c : d$ içinde $a$ ve $c$ birinci niceliğin miktarlarıdır, $b$ ve $d$ ikinci niceliğin miktarlarıdır. $a$ şurupsa $c$ de şurup olmalıdır.

## Çarpımlarla bir test

İki oranın bir orantı oluşturup oluşturmadığını sınamanın hızlı bir yolu var. $2 : 3 = 4 : 6$ orantısına bakın. Birinci oranın ilk terimini ikinci oranın ikinci terimiyle çarpın: $2 \times 6 = 12$. Diğer iki terimi çarpın: $3 \times 4 = 12$. İki çarpım eşittir. @fig:eqr-cross bunları 12 kareden oluşan iki dikdörtgen olarak gösteriyor.

::: figure fig:eqr-cross {fig=s9-eqr-cross width=0.85}
$2 : 3 = 4 : 6$ orantısının iki çarpımı. (a) 2'ye 6 boyutundaki dikdörtgen 12 kare içerir. (b) 3'e 4 boyutundaki dikdörtgen de 12 kare içerir.
:::

::: proposition prop:eqr-products (Çarpım testi)
$a$, $b$, $c$ ve $d$, 0'dan büyük sayılar olsun. O zaman $a : b$ ve $c : d$ oranları, ancak ve ancak $a \times d = b \times c$ ise bir orantı oluşturur.
:::

::: proof
@prop:eqr-values gereğince iki oran, ancak ve ancak değerleri eşitse bir orantı oluşturur: $\tfrac{a}{b} = \tfrac{c}{d}$. İki kesri de $b \times d$ ortak paydasıyla yazalım. $\tfrac{a}{b}$ kesrinin payını ve paydasını $d$ ile çarparsak $\tfrac{a \times d}{b \times d}$ bulunur. $\tfrac{c}{d}$ kesrinin payını ve paydasını $b$ ile çarparsak $\tfrac{b \times c}{b \times d}$ bulunur. Paydaları aynı olan iki kesir, ancak ve ancak payları eşitse eşittir. Demek ki değerler, ancak ve ancak $a \times d = b \times c$ ise eşittir.
:::

İki çarpım, dış terimlerin çarpımı ($a$ ve $d$) ile iç terimlerin çarpımıdır ($b$ ve $c$). S11'de bu test [[cross-multiplication>|içler dışlar çarpımı]] olarak karşımıza çıkar.

::: example ex:eqr-product-test (Bu iki oran bir orantı oluşturur mu?)
$6 : 8$ ve $9 : 12$ oranları bir orantı oluşturur mu?

Adım 1. Dış terimleri çarpın. $6 \times 12 = 72$.

Adım 2. İç terimleri çarpın. $8 \times 9 = 72$.

Adım 3. Karşılaştırın. Çarpımlar eşit, bu yüzden iki oran bir orantı oluşturur.
:::

$3 : 4$ ve $5 : 6$ oranları için dış çarpım $3 \times 6 = 18$, iç çarpım $4 \times 5 = 20$'dir. Çarpımlar eşit değil, bu yüzden bu iki oran bir orantı oluşturmaz. Bu, @sec:same-mix kısmındaki karşı örnektir.

## Eksik terimi bulmak

Artık bir orantının eksik terimini bulmak için üç yolunuz var: oran tablosu, oranın değeri ve çarpım testi. Bunları Mai'nin kâsesinde, $3 : 5 = ? : 40$ orantısında kullanın.

Oran tablosuyla: @fig:eqr-missing içindeki gibi 3 ile 5'i ilk sütuna, 40'ı boş kutunun altına yazın. 5'ten 40'a geçiş $\times 8$'dir. Üst satırda aynı adım $3 \times 8 = 24$ verir. Demek ki Mai'nin 24 bardak şuruba ihtiyacı var.

::: figure fig:eqr-missing {fig=s9-eqr-missing width=0.7}
Bir oran tablosuyla eksik terimi bulmak. 5 bardak sudan 40 bardağa geçiş $\times 8$'dir, bu yüzden şurup 3 bardaktan $3 \times 8 = 24$ bardağa çıkar.
:::

Değerle: $3 : 5$ oranının değeri 0.6'dır, yani her bardak su için 0.6 bardak şurup vardır. 40 bardak su için $40 \times 0.6 = 24$ bardak şurup gerekir.

Çarpımlarla: dış çarpım $3 \times 40 = 120$, iç çarpıma, yani 5 ile eksik terimin çarpımına eşit olmalıdır. Demek ki eksik terim $120 \div 5 = 24$'tür.

::: example ex:eqr-missing (Bir odanın planı)
Bir planda 4 cm, 6 m'yi gösteriyor. Bir duvar planda 10 cm uzunluğunda. Gerçek duvar kaç metre uzunluğunda?

Adım 1. Orantıyı cm, m sırasıyla yazın. $4 : 6 = 10 : ?$.

Adım 2. Birinci oranın içindeki çarpanı bulun. İkinci terim, ilk terimin $6 \div 4 = 1.5$ katıdır.

Adım 3. Aynı çarpanı ikinci oranda kullanın. $10 \times 1.5 = 15$, yani gerçek duvar 15 m uzunluğundadır.

Adım 4. Çarpımlarla kontrol edin. $4 \times 15 = 60$ ve $6 \times 10 = 60$.
:::

Bu örnek bir oranın içindeki çarpanı, 1.5'i kullandı. Oran tablosu ise iki oran arasındaki çarpanı, 8'i kullanmıştı. İkisi de işe yarar. Doğal sayı olan ya da kolay bir ondalık gösterim olan çarpanı seçin.

::: pitfall pit:eqr-places (Nicelikleri yerlerinde tutun)
Leo, Mai'nin kâsesini $3 : 5 = 40 : ?$ diye yazıyor. Bu, suyu şurubun yerine koyar ve yaklaşık 66.7 bardak olan cevabı yanlıştır. Bir orantı yazmadan önce niceliklerin adlarını sırayla söyleyin: “şurubun suya oranı, şurubun suya oranına eşittir”. Sonra her sayıyı yerine koyun.
:::

::: check chk:eqr-proportion
1. $5 : 7$ ve $15 : 21$ oranları bir orantı oluşturur mu? Çarpım testini kullanın.
2. $4 : 9$ ve $6 : 13$ oranları bir orantı oluşturur mu?
3. Eksik terimi bulun: $2 : 5 = ? : 35$.
4. Bir tarif her 2 yumurta için 250 g un kullanıyor. 7 yumurta için ne kadar un gerekir?
:::
