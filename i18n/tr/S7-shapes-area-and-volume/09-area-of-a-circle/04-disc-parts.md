---
title: Dairenin parçaları, halkalar ve diğer şekiller
source: content/S7-shapes-area-and-volume/09-area-of-a-circle/04-disc-parts.md
source_hash: "5741360e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yuvarlak nesnelerin çoğu bütün bir daire değildir. Bu kısımda onların alanlarını dairenin kuralıyla bulacaksınız. Bölüm 6'daki gibi parçaları toplarsınız ya da parçaları çıkarırsınız.

## Yarım daireler, çeyrek daireler ve daire dilimleri

[[semicircle|Yarım daire]], bir dairenin yarısıdır, bu yüzden alanı dairenin alanının yarısıdır. Çeyrek dairenin alanı da dairenin alanının dörtte biridir. @fig:disc-parts içindeki resme bakın.

::: figure fig:disc-parts {fig=s7-disc-parts width=0.85}
(a) Yarıçapı 4 cm olan bir yarım daire. (b) Yarıçapı 6 cm olan bir çeyrek daire. (c) Açısı $60^\circ$ ve yarıçapı 6 cm olan bir daire dilimi.
:::

::: example ex:disc-half-quarter (Yarım ve çeyrek)
(a) Yarıçapı 4 cm olan bütün dairenin alanı $3.14 \times 16 = 50.24\ \text{cm}^2$'dir. Yarım dairenin alanı $50.24 \div 2 = 25.12\ \text{cm}^2$'dir. (b) Yarıçapı 6 cm olan bütün dairenin alanı $3.14 \times 36 = 113.04\ \text{cm}^2$'dir. Çeyrek dairenin alanı $113.04 \div 4 = 28.26\ \text{cm}^2$'dir.
:::

Yarım daire, açısı $180^\circ$ olan bir daire dilimidir. Çeyrek daire de açısı $90^\circ$ olan bir daire dilimidir. Her daire dilimi bütün dairenin bir parçasıdır ve açısı hangi parça olduğunu söyler.

::: proposition prop:disc-sector (Bir daire diliminin alanı)
Merkezdeki açısı $a$ derece olan bir daire dilimi, kendi dairesinin $a \div 360$ kadarıdır. Alanı şudur:
$$\text{alan} = \frac{a}{360} \times 3.14 \times r \times r.$$
:::

::: proof (Neden işe yarar)
360'ın $a$'ya bölümü bir $n$ doğal sayısı olsun; örneğin $a = 60$ ve $n = 6$. O zaman dilimin $n$ kopyası, açıları toplamı $360^\circ$, yani bir tam dönüş ettiği için, merkez çevresine boşluk ve çakışma olmadan sığar (Bölüm 1). Kopyaların hepsi aynıdır, bu yüzden her birinin alanı dairenin alanının $1 \div n$ kadarıdır ve $1 \div n = a \div 360$'tır. Diğer açılar için daireyi $1^\circ$'lik dilimlere kesin. Bunlardan 360 tane vardır, hepsi aynıdır ve $a$ derecelik bir dilim bunlardan $a$ tanesinden oluşur.
:::

::: example ex:disc-sixth (Dairenin altıda biri)
@fig:disc-parts içindeki (c) resminde dilimin açısı $60^\circ$'dir ve $60 \div 360 = \frac{1}{6}$'dir. Alanı $113.04 \div 6 = 18.84\ \text{cm}^2$'dir.
:::

## Halkalar

Halka, merkezleri aynı olan iki dairenin arasında kalan kısımdır. Bir rondela, yuvarlak bir havuzun çevresindeki yol ve bir simit halka biçimindedir. Bir halkanın alanını bulmak için küçük daireyi büyük daireden çıkarın. @fig:disc-ring içindeki resme bakın.

::: figure fig:disc-ring {fig=s7-disc-ring width=0.8}
(a) Yarıçapı 4 cm olan bir daire. (b) Ortadan çıkarılan, yarıçapı 2 cm olan bir daire. (c) Geriye kalan halka.
:::

::: example ex:disc-ring (Bir halka)
Büyük dairenin alanı $3.14 \times 4 \times 4 = 50.24\ \text{cm}^2$'dir. Küçük dairenin alanı $3.14 \times 2 \times 2 = 12.56\ \text{cm}^2$'dir. Halkanın alanı $50.24 - 12.56 = 37.68\ \text{cm}^2$'dir.

Daha kısa bir yol var. İki alanda da 3.14 çarpanı var, bu yüzden önce yarıçapların karelerini çıkarın: $16 - 4 = 12$ ve $3.14 \times 12 = 37.68\ \text{cm}^2$.
:::

::: pitfall pit:disc-ring (Önce yarıçapları çıkarmayın)
Kim önce yarıçapları çıkarıyor: $4 - 2 = 2$ ve $3.14 \times 2 \times 2 = 12.56\ \text{cm}^2$. Bu, küçük dairenin alanıdır, halkanın değil. Halka geniştir ve tam bir tur dolanır, bu yüzden alanı çok daha büyüktür. Alanları çıkarın ya da yarıçapların karelerini çıkarın, yarıçapları asla.
:::

## Dikdörtgenlerden ve daire parçalarından oluşan şekiller

Daha basit şekillerden oluşan bir şekle [[composite-shape|bileşik şekil]] denir. Bölüm 6'da dikdörtgenlerden oluşan bileşik şekillerin alanını buldunuz. Şimdi parçalar yarım daireler ve çeyrek daireler de olabilir. @fig:disc-composite içindeki resme bakın.

::: figure fig:disc-composite {fig=s7-disc-composite width=0.9}
(a) Bir spor sahası: uzunluğu 100 m, genişliği 60 m olan bir dikdörtgen ve her iki ucunda birer yarım daire. (b) Bir pencere: genişliği 60 cm, yüksekliği 80 cm olan bir dikdörtgen ve üstünde bir yarım daire. (c) Kenarı 8 cm olan bir kare ve yarıçapı 8 cm olan bir çeyrek dairenin kesilip çıkarılmış hâli.
:::

::: example ex:disc-field (Bir spor sahası)
@fig:disc-composite içindeki (a) resminde saha, her iki ucunda birer yarım daire bulunan bir dikdörtgendir. Her yarım dairenin çapı 60 m'dir, bu yüzden yarıçapı 30 m'dir. İki yarım daire bir bütün daire yapar: $3.14 \times 30 \times 30 = 2826\ \text{m}^2$. Dikdörtgenin alanı $100 \times 60 = 6000\ \text{m}^2$'dir. Sahanın alanı $6000 + 2826 = 8826\ \text{m}^2$'dir, yani 1 hektardan biraz azdır.
:::

::: example ex:disc-window (Bir pencere)
@fig:disc-composite içindeki (b) resminde pencere, $60 \times 80 = 4800\ \text{cm}^2$ alanlı bir dikdörtgen ve üstünde yarıçapı 30 cm olan bir yarım daireden oluşur. Yarım dairenin alanı $3.14 \times 30 \times 30 \div 2 = 1413\ \text{cm}^2$'dir. Cam $4800 + 1413 = 6213\ \text{cm}^2$ alanı kaplar.
:::

::: example ex:disc-corner (Bir parçayı çıkarın)
@fig:disc-composite içindeki (c) resminde şekil, kenarı 8 cm olan bir karenin yarıçapı 8 cm olan bir çeyrek daire çıkarılmış hâlidir. Karenin alanı $64\ \text{cm}^2$'dir. Çeyrek dairenin alanı $3.14 \times 8 \times 8 \div 4 = 50.24\ \text{cm}^2$'dir. Geriye kalan alan $64 - 50.24 = 13.76\ \text{cm}^2$'dir.
:::

Başlamadan önce iki soru sorun. Şekli hangi parçalar oluşturuyor? Her parçayı toplayacak mıyım, yoksa çıkaracak mıyım?

::: check chk:disc-parts
1. Çapı 20 cm olan bir yarım dairenin alanını bulun.
2. Bir halka, yarıçapları 10 cm ve 6 cm olan iki dairenin arasında kalıyor. Alanını bulun.
3. Bir bahçe, kenarları 6 m ve 4 m olan bir dikdörtgendir ve kısa kenarlarından birinde bir yarım daire vardır. Alanını bulun.
4. Bir daire diliminin açısı $90^\circ$ ve yarıçapı 2 cm. Bu, dairenin kaçta kaçıdır? Alanını bulun.
:::
