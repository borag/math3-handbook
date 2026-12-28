---
title: "Grafiksiz en iyi değerler"
source: content/S24-precalculus/03-inequalities-and-means/05-ieq-optimize.md
source_hash: "23c89bfe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S15, bir çitin en büyük alanını tam kareye tamamlayarak buldu. Bu kitabın sonraki bölümleri en büyük ve en küçük değerleri eğimlerle bulacak. Ortalamalar eşitsizliği üçüncü bir yol verir ve çoğu zaman en kısa yol budur. Bir nicelik, terimlerinin çarpımı sabit olan bir toplamsa ya da terimlerinin toplamı sabit olan bir çarpımsa bu yol işe yarar.

## Sabit toplam, sabit çarpım

::: proposition prop:ieq-fixed (Sabit toplam ve sabit çarpım)
$a \ge 0$ ve $b \ge 0$ olsun.

1. $a + b = s$ ise $ab \le \frac{s^2}{4}$ olur. Eşitlik ancak ve ancak $a = b = \frac{s}{2}$ ise sağlanır.
2. $ab = p$ ise $a + b \ge 2\sqrt{p}$ olur. Eşitlik ancak ve ancak $a = b = \sqrt{p}$ ise sağlanır.
:::

::: proof
İki kısım da @thm:ieq-mean teoreminden çıkar. Birincisinde $\sqrt{ab} \le \frac{s}{2}$ olur ve karesini almak $ab \le \frac{s^2}{4}$ verir. İkincisinde $\frac{a + b}{2} \ge \sqrt{p}$ olur. İkisinde de eşitlik ancak ve ancak $a = b$ ise sağlanır.
:::

Bu, baştaki soruyu cevaplar. Çevresi 20 olan bir dikdörtgenin kenarları $a$ ve $b$ ise $a + b = 10$ olur. Bu yüzden alanı en çok $\frac{10^2}{4} = 25$ olur ve buna yalnızca kenarı 5 olan kare ulaşır. Hiçbir tablo bunu ispatlayamaz ama bir satırlık cebir ispatlar.

::: example ex:ieq-area-36 (Kitap sonu değerlendirmesinden bir soru)
Bir dikdörtgenin alanı 36'dır. Kenarları $a$ ve $b$ için $ab = 36$ olur. O hâlde @prop:ieq-fixed gereğince $a + b \ge 2\sqrt{36} = 12$ olur ve çevre $2(a + b)$ en az 24 olur. Çevre yalnızca kenarı 6 olan karede 24'e eşittir.
:::

@fig:ieq-fixed-area bu örneği gösteriyor. Alanı 36 olan dikdörtgenlerin uzak köşeleri $xy = 36$ eğrisi üzerindedir. Çevreleri $2\left(x + \frac{36}{x}\right)$ ise en alçak noktası karede olan bir vadi çizer.

::: figure fig:ieq-fixed-area {fig=s24-ieq-fixed-area width=0.95}
Alanı 36 olan dikdörtgenler. Solda: $4 \times 9$, $6 \times 6$ ve $9 \times 4$ boyutlarındaki dikdörtgenler ve uzak köşelerinin $xy = 36$ eğrisi üzerinde olduğu görülüyor. Sağda: $P = 2\left(x + \frac{36}{x}\right)$ çevresi $x$ kenarına göre çizilmiş. En küçük değeri olan 24'e karede ulaşır.
:::

Aynı akıl yürütme, her $x > 0$ için $x + \frac{1}{x} \ge 2$ olduğunu ve eşitliğin yalnızca $x = 1$'de sağlandığını gösterir. $x$ ve $\frac{1}{x}$ terimlerinin çarpımı sabit olarak 1'dir. @sec:nfo-sums-products bu eşitsizliği bir hesapla ispatlamıştı.

## Bir terimi bölmek

Ortalamalar eşitsizliği, bir toplam için alt sınırı yalnızca terimlerin çarpımı sabit olduğunda verir. Bazen çarpımı sabit yapmak için önce bir terimi bölmemiz gerekir.

::: example ex:ieq-split (Bir terimi bölmek)
$x > 0$ için $x^2 + \frac{2}{x}$ ifadesinin en küçük değerini bulun. İki terimin çarpımı $2x$'tir ve sabit değildir. İkinci terimi iki eşit yarıya bölün:
$$ x^2 + \frac{2}{x} = x^2 + \frac{1}{x} + \frac{1}{x} \ge 3\sqrt[3]{x^2 \cdot \frac{1}{x} \cdot \frac{1}{x}} = 3, $$
burada @thm:ieq-mean-three teoremini kullandık. Eşitlik için $x^2 = \frac{1}{x}$ gerekir, yani $x = 1$ olur ve değer $1 + 2 = 3$ çıkar. Demek ki en küçük değer, $x = 1$'de 3'tür.
:::

::: pitfall pit:ieq-not-constant (Sınır bir sabit olmalıdır)
$x^2 + \frac{2}{x}$ için iki terimli eşitsizlik $x^2 + \frac{2}{x} \ge 2\sqrt{2x}$ verir. Bu doğrudur ama sağ taraf $x$ ile değişir. Bu yüzden bütün $x$ değerleri için aynı anda bir alt sınır değildir. Alt sınır sabit bir sayı olmalıdır. İkinci bir kontrol: sınıra ulaşılmalıdır. Eşitlik mümkün değilse sınır en küçük değer değildir.
:::

## Açık kutu

Kenarı 12 cm olan kare bir karton, @fig:ieq-box içindeki gibi açık bir kutuya dönüşür: her köşeden kenarı $x$ olan bir kare kesilir ve dört kanat yukarı katlanır. Taban kenarı $12 - 2x$ olan bir karedir ve yükseklik $x$'tir. Hacim şöyledir:
$$ V = x(12 - 2x)^2, \qquad 0 < x < 6. $$

::: figure fig:ieq-box {fig=s24-ieq-box width=0.95}
Kenarı 12 olan bir kartondan açık kutu. Solda: her köşesinden kenarı $x = 2$ olan bir kare kesilmiş karton ve kesik çizgilerle gösterilen katlama çizgileri. Sağda: $V = x(12 - 2x)^2$ hacmi, kesilen $x$ kenarına göre çizilmiş. En büyük değeri olan 128'e $x = 2$'de ulaşır.
:::

::: example ex:ieq-box (En büyük kutu)
$x$, $12 - 2x$ ve $12 - 2x$ çarpanlarının toplamı sabit değildir: toplamları $24 - 3x$'tir. Ama $4x$, $12 - 2x$ ve $12 - 2x$ çarpanlarının toplamı her $x$ için 24'tür. @thm:ieq-mean-three gereğince şu eşitsizlik geçerlidir:
$$ 4x(12 - 2x)^2 \le \left(\frac{4x + (12 - 2x) + (12 - 2x)}{3}\right)^3 = 8^3 = 512. $$
Böylece $V = \frac{1}{4} \cdot 4x(12 - 2x)^2 \le 128$ olur. Eşitlik için $4x = 12 - 2x$ gerekir, yani $x = 2$ olur. En büyük kutunun yüksekliği 2 cm, tabanı 8 cm'ye 8 cm ve hacmi 128 cm$^3$'tür.
:::

4 çarpanı, toplamda $x$ terimleri birbirini götürsün diye seçildi: $4x - 2x - 2x = 0$. Böyle bir çarpanı bulmak bu yöntemin ustalığıdır.

## En ucuz konserve kutusu

Bir konserve kutusu, yarıçapı $r$ ve yüksekliği $h$ olan kapalı bir silindirdir ve 1 litre almalıdır, yani $\pi r^2 h = 1000$ cm$^3$ olmalıdır. Kutunun metali, iki kapağın ve yanal yüzeyin alanı kadardır:
$$ S = 2\pi r^2 + 2\pi r h = 2\pi r^2 + \frac{2000}{r}, $$
çünkü $h = \frac{1000}{\pi r^2}$ olur. Hangi yarıçap en az metal ister?

::: example ex:ieq-can (En az metal)
$2\pi r^2$ ve $\frac{2000}{r}$ terimlerinin çarpımı sabit değildir. İkincisini bölün:
$$ S = 2\pi r^2 + \frac{1000}{r} + \frac{1000}{r} \ge 3\sqrt[3]{2\pi r^2 \cdot \frac{1000}{r} \cdot \frac{1000}{r}} = 3\sqrt[3]{2\pi \cdot 10^6} \approx 553.6. $$
Eşitlik için $2\pi r^2 = \frac{1000}{r}$ gerekir, yani $r^3 = \frac{1000}{2\pi}$ ve $r \approx 5.42$ cm olur. O zaman $h = \frac{1000}{\pi r^2} = 2r \approx 10.84$ cm olur. En az metal isteyen kutunun yüksekliği genişliğine eşittir.
:::

@fig:ieq-can, $S$ alanını yarıçapa göre ve iki parçasıyla birlikte gösteriyor. İnce bir kutu yanal yüzeyde metal harcar, basık bir kutu ise kapaklarda harcar. Gerçek kutular çoğu zaman bundan daha uzundur, çünkü kapakların metali daha kalındır ve dikişler de metal harcar.

::: figure fig:ieq-can {fig=s24-ieq-can width=0.85}
1 litrelik bir kutunun $S = 2\pi r^2 + \frac{2000}{r}$ yüzey alanı, $r$ yarıçapına göre (düz çizgi). Kapaklar $2\pi r^2$ ve yanal yüzey $\frac{2000}{r}$ kesikli çizgiyle gösterilmiş. En küçük alan yaklaşık 553.6 cm$^2$'dir ve $r \approx 5.42$ cm'de elde edilir.
:::

::: check chk:ieq-optimize
1. Negatif olmayan iki sayının toplamı 14'tür. Çarpımlarının en büyük değeri kaçtır?
2. $x > 0$ için $4x + \frac{9}{x}$ ifadesinin en küçük değerini ve bu değere ulaşıldığı $x$ değerini bulun.
3. Alanı 800 m$^2$ olan dikdörtgen biçimli bir tarla bir nehrin kıyısındadır ve çit yalnızca öbür üç kenar boyunca gider. En kısa çit kaç metredir?
4. $x > 0$ için $x + \frac{4}{x^2}$ ifadesinin en küçük değerini bulun.
:::
