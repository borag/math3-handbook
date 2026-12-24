---
title: Dikdörtgenlerden oluşan şekiller
source: content/S7-shapes-area-and-volume/06-area-of-rectangles/04-arect-composite.md
source_hash: "e6311766"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok zemin, bahçe ve duvar dikdörtgen değildir. Ama çoğu zaman onları dikdörtgenlere ayırabiliriz. Bu kısımda bu şekillerin alanlarını iki yolla bulacaksınız: parçaları toplayarak ve bir parçayı çıkararak.

## Parçaları toplayın

Dikdörtgenler gibi daha basit şekillerden oluşan şekle **bileşik şekil** denir. @fig:arect-composite içindeki L, bir bileşik şekildir. Bütün köşeleri dik açıdır. S3'te bir L'yi iki dikdörtgene ayırmış ve alanlarını toplamıştınız. Burada bunu sayılabilen karelerle değil, uzunluklarla yapacağız.

::: figure fig:arect-composite {fig=s7-arect-composite width=0.95}
Aynı L'nin alanını bulmanın üç yolu. (a) Yatay kesin. (b) Düşey kesin. (c) Kesik çizgili köşeyi büyük dikdörtgenden çıkarın.
:::

\(a) resminde yatay bir kesim, altta 9 m'ye 3 m'lik bir dikdörtgen ve üstte 4 m'ye 4 m'lik bir dikdörtgen verir. Üst parçanın yan kenarındaki 4 m nereden geliyor? L'nin yüksekliği 7 m, alt parçanın yüksekliği 3 m'dir, bu yüzden üst parçanın yüksekliği $7 - 3 = 4$ m'dir. Alan $9 \times 3 + 4 \times 4 = 27 + 16 = 43\ \text{m}^2$ olur.

\(b) resminde düşey bir kesim, 4 m'ye 7 m'lik bir dikdörtgen ve 5 m'ye 3 m'lik bir dikdörtgen verir. 5 m, $9 - 4$ işleminden gelir. Alan $28 + 15 = 43\ \text{m}^2$ olur. İki kesim de aynı alanı verir. Böyle olması gerekir, çünkü şekil aynıdır.

## Bir parçayı çıkarın

\(c) resminde L'yi kesmeyiz. Onu, bir köşesi çıkarılmış 9 m'ye 7 m'lik büyük bir dikdörtgen olarak görürüz. Köşenin genişliği $9 - 4 = 5$ m, yüksekliği $7 - 3 = 4$ m'dir. Bu durumda L'nin alanı $9 \times 7 - 5 \times 4 = 63 - 20 = 43\ \text{m}^2$ olur. Yine 43 buluruz.

::: proposition prop:arect-take-away (Bir parçayı çıkarın)
Bir şekil, bir parçası çıkarılmış daha büyük bir şekilse, alanı, büyük şeklin alanı eksi parçanın alanıdır.
:::

::: proof (Neden işe yarar)
Parçayı yerine koyun. Şekil ile parça üst üste binmez ve birlikte büyük şekli oluşturur. Bu yüzden S3'teki parçaları toplama kuralına göre şeklin alanı ile parçanın alanının toplamı büyük şeklin alanıdır. Bu toplamın iki yanından parçanın alanını çıkarırsanız kuralı elde edersiniz.
:::

Çıkarmak çoğu zaman toplamaktan daha hızlıdır. Sonraki örnekteki gibi şeklin içinde bir boşluk varsa en iyi yol budur.

::: example ex:arect-path (Bir çimenliğin çevresindeki yol)
Bir çimenlik 8 m uzunluğunda ve 5 m genişliğindedir. @fig:arect-frame içindeki gibi, 1 m genişliğinde bir yol çimenliği çepeçevre sarar. Yolun alanı nedir? Yolun dış kenarı $8 + 1 + 1 = 10$ m uzunluğunda ve $5 + 1 + 1 = 7$ m genişliğindedir. Büyük dikdörtgen $10 \times 7 = 70\ \text{m}^2$, çimenlik $8 \times 5 = 40\ \text{m}^2$ eder. Yol $70 - 40 = 30\ \text{m}^2$ olur.
:::

::: figure fig:arect-frame {fig=s7-arect-frame width=0.5}
8 m'ye 5 m'lik bir çimenlik ve onu çepeçevre saran 1 m genişliğinde bir yol.
:::

::: pitfall pit:arect-path-corners (Köşeleri unutmayın)
Eren yolun alanını başka biçimde buluyor: 8 m'ye 1 m'lik iki uzun parça ve 5 m'ye 1 m'lik iki kısa parça, toplam $8 + 8 + 5 + 5 = 26\ \text{m}^2$ eder. Eren, yolun her biri 1 m'ye 1 m olan dört köşesini unutmuş. Onlarla birlikte alan $26 + 4 = 30\ \text{m}^2$ olur. Parçaları resmin üzerine çizin. Böylece bütün yolu boşluksuz ve üst üste binmeden kapladıklarından emin olursunuz.
:::

## Eksik uzunluklar

Bir plan çoğu zaman uzunlukların yalnızca bir kısmını verir ve diğerlerini onlardan bulursunuz. @fig:arect-missing-lengths içindeki resme bakın. Bahçe tarhının bütün köşeleri dik açıdır.

::: figure fig:arect-missing-lengths {fig=s7-arect-missing-lengths width=0.5}
U biçiminde bir bahçe tarhı. Uzunluklarından ikisi eksik.
:::

Üst kenar üç parçadan oluşur: 3 m, girinti ve 3 m. Üçü birlikte alt kenar kadar, yani 10 m uzunluğundadır. Bu yüzden girintinin genişliği $10 - 3 - 3 = 4$ m'dir. Sağ kenar sol kenar kadar, yani 6 m yüksekliğindedir, çünkü üstteki parçalar aynı yüksekliktedir. Şimdi girintiyi büyük dikdörtgenden çıkarın: alan $10 \times 6 - 4 \times 2 = 60 - 8 = 52\ \text{m}^2$ olur.

::: example ex:arect-plan (Bir kat planı)
@fig:arect-plan içindeki resim, Eren'in evinin planıdır. Ev 10 m uzunluğunda ve 7 m genişliğindedir, bu yüzden zemini $70\ \text{m}^2$'dir. Odalar şunlardır: oturma odası $6 \times 4 = 24\ \text{m}^2$, mutfak $4 \times 4 = 16\ \text{m}^2$, yatak odası $5 \times 3 = 15\ \text{m}^2$, hol $3 \times 3 = 9\ \text{m}^2$ ve banyo $2 \times 3 = 6\ \text{m}^2$. Toplayın: $24 + 16 + 15 + 9 + 6 = 70\ \text{m}^2$. Odaların toplamı bütün zemine eşittir. Bu iyi bir kontroldür.
:::

::: figure fig:arect-plan {fig=s7-arect-plan width=0.55}
Eren'in evinin planı, beş odasıyla.
:::

::: check chk:arect-composite
1. @fig:arect-composite içindeki L'yi üç parçaya ayırın: 4 m'ye 4 m'lik bir kare, 4 m'ye 3 m'lik bir dikdörtgen ve 5 m'ye 3 m'lik bir dikdörtgen. Alanını yeniden bulun.
2. 15 cm'ye 10 cm'lik bir fotoğraf, çepeçevre 2 cm genişliğinde bir çerçevenin içindedir. Çerçevenin alanını bulun.
3. @fig:arect-plan içindeki yatak odasına yeni halı döşeniyor. Halının metrekaresi 20 madenî paradır. Halı kaç paraya mal olur?
:::
