---
title: "Sonsuza dek süren ödemeler"
source: content/S20-sequences-and-series/11-infinite-geometric-series/05-igs-money.md
source_hash: "a679e206"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5'te $n$ eşit ödemenin bugünkü değerini bulduk (@thm:gsm-present). Şimdi ödemeler hiç durmuyor.

## Sürekli anüitenin bugünkü değeri

::: definition def:igs-perpetuity (Sürekli anüite)
Her dönemin sonunda sonsuza dek yapılan $P$ tutarındaki ödemeye **sürekli anüite** denir.
:::

::: theorem thm:igs-perpetuity (Sürekli anüitenin değeri)
Bir dönem için $i > 0$ faiz oranında, her dönem $P$ ödeyen bir sürekli anüitenin bugünkü değeri $\frac{P}{i}$'dir.
:::

::: proof
$k$. dönemin sonundaki ödemenin bugünkü değeri $P(1 + i)^{-k}$'dır (@def:gsm-present-value). Bu bugünkü değerler, ilk terimi $\frac{P}{1 + i}$ ve oranı $\frac{1}{1 + i}$ olan bir geometrik seri oluşturur. Oran 0 ile 1 arasındadır. @thm:igs-sum gereğince toplam şudur:
$$ \frac{P/(1 + i)}{1 - \frac{1}{1 + i}} = \frac{P/(1 + i)}{i/(1 + i)} = \frac{P}{i}. $$
:::

İlk $n$ ödemenin bugünkü değeri $\frac{P}{i}\left(1 - (1 + i)^{-n}\right)$'dir (@thm:gsm-present). Bu değer $\frac{P}{i}$'den küçüktür ve istediğimiz kadar ona yaklaşır. Uzaktaki ödemeler hemen hemen hiçbir şey katmaz, çünkü bugünkü değerleri çok küçüktür (@fig:igs-perpetuity).

::: figure fig:igs-perpetuity {fig=s20-igs-perpetuity width=0.95}
Yıllık $\%5$ faizle her yıl 100 lira ödeyen bir sürekli anüite. (a) 1. yıldan 40. yıla kadar ödemelerin bugünkü değerleri, sütunlar olarak. Her yıl $\frac{1}{1.05}$ çarpanıyla küçülürler. (b) Sütunların toplamları: 40 yıl sonra yaklaşık 1716 liraya ulaşırlar ve 2000 liradaki kesikli çizgiye yaklaşırlar.
:::

$\frac{P}{i}$ değerini görmenin ikinci bir yolu var. $\frac{P}{i}$ tutarını $i$ faiz oranıyla bir fona koyun. Bir dönem sonra faiz $\frac{P}{i} \cdot i = P$ olur. Bunu ödeyin, fonda yine $\frac{P}{i}$ kalır. Böylece fon her dönem sonsuza kadar $P$ öder ve hiç küçülmez.

::: example ex:igs-prize (Sonsuza kadar bir ödül)
Bir okul, sonsuza kadar her yıl 6000 lira tutarında bir ödül vermek istiyor. Yıllık $\%4$ faizle okulun $\frac{6000}{0.04} = 150\,000$ lira tutarında bir fona ihtiyacı vardır. Yalnızca 30 yıllık bir ödül için $6000 \cdot \frac{1 - 1.04^{-30}}{0.04} \approx 103\,752$ lira gerekir, yani bunun yaklaşık üçte ikisi.
:::

Ödemeler her dönem $1 + g$ çarpanıyla artarsa serinin oranı $\frac{1 + g}{1 + i}$ olur. $g < i$ için bu oran 1'den küçüktür ve @thm:igs-sum bugünkü değeri $\frac{P}{i - g}$ olarak verir (@exr:igs-growing). $g \ge i$ için oran en az 1'dir ve serinin toplamı yoktur.

## Vadesi olmayan tahviller

Bir devlet tahville borçlanabilir. Alıcı şimdi öder, devlet de her yıl sabit bir faiz öder. Çoğu tahvilin, devletin borcu geri ödediği bir tarihi vardır ama bazılarının yoktur. Britanya'da bu tür vadesiz tahvillere “consol” denirdi. $\%4$'lük Konsolide Borç ilk kez 1927'de, kısmen Birinci Dünya Savaşı tahvillerini ödemek için çıkarıldı. 2014'te hâlâ dolaşımda olan sekiz vadesiz devlet tahvilinden biriydi ve bunların en eskisi ilk kez 1752'de çıkarılan tahvillere uzanıyordu [@hmtreasury2014]. Devlet $\%4$'lük borcu 2015'te [@hmtreasury2014], son vadesiz tahvilleri de 5 Temmuz 2015'te geri ödedi [@dmo2015].

::: example ex:igs-consol (Vadesiz bir tahvilin fiyatı)
Bir tahvil, nominal değerinin her 100 lirası için sonsuza kadar her yıl 4 lira öder. Alıcılar başka yerde yıllık $\%5$ elde edebiliyorsa tahvilin değeri $\frac{4}{0.05} = 80$ liradır. Oran $\%3$'e düşerse değeri $\frac{4}{0.03} \approx 133.33$ lira olur. Oranlar yükselince tahvilin fiyatı düşer.
:::

Model tahvili bir sürekli anüite olarak ele alır. Gerçek bir vadesiz tahvil geri ödenebilirdi, bu yüzden fiyatı geri ödeme olasılığına da bağlıydı.

## Çarpan

Bir kasaba yol yapmak için 10 000 000 lira harcıyor ve bunu ücret olarak ödüyor. İşçiler yeni gelirlerinin bir kısmını yerel dükkânlarda harcar, dükkân sahipleri yeni gelirlerinin bir kısmını harcar ve böyle sürer. Herkesin yeni gelirinin aynı $c$ kesrini harcadığını varsayalım; burada $0 < c < 1$ olur.

::: proposition prop:igs-multiplier (Çarpan)
İlk $X$ harcaması harcama turlarını başlatır ve her tur bir önceki turun $c$ katıdır; burada $0 < c < 1$ olur. O zaman bütün turların toplamı $\frac{X}{1 - c}$ olur. $k = \frac{1}{1 - c}$ sayısı çarpandır.
:::

::: proof
Turlar $X, cX, c^2X, \dots$ olup oranı $c$ olan bir geometrik seridir. @thm:igs-sum gereğince toplam $\frac{X}{1 - c}$'dir. @fig:igs-multiplier içindeki resim, $X = 10\,000\,000$ ve $c = 0.8$ için turları gösteriyor.
:::

::: figure fig:igs-multiplier {fig=s20-igs-multiplier width=0.9}
$X = 10\,000\,000$ ve $c = 0.8$ için harcama turları, birim yüz bin lira. (a) Her tur bir sütundur ve bir önceki sütunun 0.8 katıdır. (b) Sütunlar üst üste yığılmış. On turdan sonra yaklaşık 44 600 000 liraya ulaşırlar ve bütün yığın 50 000 000 liraya yaklaşır.
:::

$c = 0.8$ için çarpan $\frac{1}{0.2} = 5$'tir ve yol toplam 50 000 000 liralık bir harcamayı başlatır. $c = 0.5$ için çarpan yalnızca 2'dir. Keynes 1936'da çarpanın iktisat teorisine ilk kez R. F. Kahn tarafından getirildiğini yazdı [@keynes1936, Bölüm 10]. Bu, Kahn'ın 1931 tarihli bir makalesindedir [@kahn1931]. Keynes'in gösteriminde $1 - \frac1k$ harcanan kesirdir, yani burada $c$'dir [@keynes1936, Bölüm 10]. Model basittir: gerçek bir kasabada insanlar tasarruf da eder, vergi öder ve dışarıdan mal alır, bu yüzden her tur daha küçüktür ve turlar zaman alır.

## Geriye ve ileriye bakış

Bu, kitabın son bölümüdür. @fig:igs-map içindeki resim, bölümlerin birbirinin üzerine nasıl kurulduğunu gösteriyor. Bölüm 1, 2 ve 3, örüntülerden Gauss'un toplamına kadar diziler ve toplamlar için kurallar buldu. Bölüm 4 ve 5, büyüme, birikim ve krediler için toplamak yerine çarptı. Bölüm 6, 7, 8 ve 9, toplam sembolü, indirgeme bağıntısı ve tümevarım araçlarını verdi ve bunları kuvvetlerin toplamları için kullandı. Bölüm 10 ve 11, terim sayısının sınırsız artmasına izin verdi.

::: figure fig:igs-map {fig=s20-igs-map width=1}
Kitabın on bir bölümü kutular olarak. Bir bölümden, onu kullanan sonraki bir bölüme ok gider. Yolların çoğu Bölüm 11'de buluşur.
:::

Fikirler sonraki kitaplarda sürer. S21 Sayma ve Olasılık, olasılıklarla çalışır ve geometrik seriler bunlardan bazılarını şimdiden bulur. İki oyuncu sırayla para atar ve yazıyı ilk getiren kazanır. İlk oyuncu 1., 3., 5., ... atışta kazanır, yani olasılığı $\frac12 + \frac18 + \frac{1}{32} + \dots = \frac{1/2}{3/4} = \frac23$'tür. S23 Vektörler ve Karmaşık Sayılar, birim köklerin toplamının 0 olduğunu göstermek için Bölüm 5'teki gibi bir toplamı oranıyla çarpar. N1 Analiz, her türlü dizinin ve serinin limitlerini inceler, Arşimet'in yaptığı gibi eğrilerin altındaki alanları bulur ve $1 + x + x^2 + \dots = \frac{1}{1 - x}$ ifadesini $x$'in bir fonksiyonu olarak ele alır.

::: check chk:igs-money
1. Yıllık $\%4$ faizle, sonsuza dek her yıl ödenen 250 liranın bugünkü değerini bulun.
2. Yıllık $\%6$ faizli bir sürekli anüitenin bugünkü değeri 5000 liradır. Yıllık ödemeyi bulun.
3. $c = 0.75$ ile çarpanı ve 40 000 liralık ilk harcamadan doğan toplam harcamayı bulun.
:::
