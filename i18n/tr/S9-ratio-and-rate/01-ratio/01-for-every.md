---
title: Her 2 için 3
source: content/S9-ratio-and-rate/01-ratio/01-for-every.md
source_hash: "a76f3ac6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Leo bir hediye için boncuk dizisi yapıyor. Önce 3 koyu boncuk, sonra 2 açık boncuk, sonra yine 3 koyu boncuk ve 2 açık boncuk diziyor ve bu böyle sürüyor. @fig:rat-beads dört turdan sonra diziyi gösteriyor.

::: figure fig:rat-beads {fig=s9-rat-beads width=1}
3 koyu, 2 açık örüntüsüyle bir boncuk dizisi. Her küme ayracı örüntünün bir turunu gösterir. Dört turdan sonra 12 koyu boncuk ve 8 açık boncuk vardır.
:::

12 koyu boncuk ve 8 açık boncuk var. Ama 12 ve 8 sayıları örüntüyü gizler. Örüntü daha fazlasını söyler: her turda her 2 açık boncuk için 3 koyu boncuk vardır. Leo on tur yaparsa dizide 30 koyu boncuk ve 20 açık boncuk olur ve örüntü aynıdır. “Her ... için” kalıbı, dizi uzayınca değişmeyen bir karşılaştırmayı anlatır.

## Oran nedir

::: definition def:rat-ratio (Oran) {lean="none: school language for a pair of quantities that come in groups; the hidden layer states the facts about the numbers"}
Birinci niceliğin her $a$ birimi için ikinci niceliğin $b$ birimi varsa iki nicelik $a : b$ **oran**ındadır. Burada $a$ ve $b$, 0'dan büyük sayılardır. $a : b$ ifadesini “$a$'nın $b$'ye oranı” diye okuruz. $a$ ve $b$ sayılarına oranın terimleri denir.
:::

Demek ki koyu boncukların açık boncuklara oranı $3 : 2$'dir ve “3'ün 2'ye oranı” diye okunur. @fig:rat-opening içindeki un ve yumurtalar da $3 : 2$ oranındadır: her 2 yumurta için 3 su bardağı un. İki oranın sayıları aynıdır ama konuları farklıdır. Bir oran her zaman, adları belli iki niceliğe ve sabit bir sıraya bağlıdır: koyu boncuklar ile açık boncuklar ya da su bardağı un ile yumurta.

Tanımda neden “birim” sözü geçiyor? Çünkü oran, ölçtüğünüz ya da saydığınız miktarları karşılaştırır. Un su bardağıyla ölçülür, yumurtalar tek tek sayılır. Boncuklarda her niceliğin birimi bir boncuktur.

::: example ex:rat-read-ratios (Günlük hayatta oranlar)
- Bir sınıfta her 25 öğrenci için 2 öğretmen var. Öğretmenlerin öğrencilere oranı $2 : 25$'tir.
- Çay, her 2 su bardağı su için 1 kaşık çayla demlenir. Kaşık çayın su bardağı suya oranı $1 : 2$'dir.
- Bir bisikletin ön dişlisinde 48, arka dişlisinde 16 diş var. Ön dişlerin arka dişlere oranı $48 : 16$'dır.
- Bir haritada kâğıt üzerinde 1 cm, yerde 500 m'ye karşılık gelir. Bu, 1 cm'nin 500 m'ye oranıdır. Bunu tek birimle nasıl yazacağınızı @sec:order-and-units kısmında görürsünüz.
:::

## Tekrar eden gruplar

Oranın ana fikri, tekrar eden bir gruptur. Tarifin bir seferliği, 3 su bardağı ve 2 yumurtadan oluşan gruptur. Bir boncuk turu, 3 koyu ve 2 açık boncuktan oluşan gruptur. Grup tekrar edince iki nicelik de büyür ve aynı çarpanla büyür.

::: proposition prop:rat-groups (Tekrar eden gruplar)
İki nicelik $a : b$ oranındadır. $n$ tam grup varsa birinci niceliğin $n \times a$ birimi ve ikinci niceliğin $n \times b$ birimi vardır. Yani iki nicelik de oranın terimlerinin $n$ katıdır.
:::

::: proof
Her grupta birinci niceliğin $a$ birimi vardır. $n$ grupla, $a$ birimlik $n$ grup vardır ve $a$'nın $n$ grubu $n \times a$ eder. Aynı biçimde ikinci niceliğin $b$ birimlik $n$ grubu vardır ve bu $n \times b$ eder. İki toplam da aynı $n$ grup sayısından gelir, bu yüzden iki nicelik de terimlerin $n$ katıdır.
:::

“Her ... için” kalıbının çarpmayla ilgili olmasının nedeni budur. Tarif 3 kez yapılınca hem un hem yumurta 3 ile çarpılır. Miktarlar aynı sayı kadar artmaz: un 6 su bardağı, yumurta 4 artar. İkisi aynı çarpanla artar.

Şerit modeli grupları iyi gösterir. @fig:rat-bars içinde her nicelik eşit kutulardan oluşan bir şerittir: un için 3 kutu, yumurta için 2 kutu. Bütün kutuların boyu aynıdır. (a) resminde her kutu 1'dir, bu bir seferlik tarif içindir. (b) resminde her kutu 3'tür, bu üç seferlik tarif içindir.

::: figure fig:rat-bars {fig=s9-rat-bars width=1}
$3 : 2$ oranı, eşit kutulardan oluşan şeritler olarak. (a) Bir seferlik tarif için her kutu 1'dir, bu yüzden şeritler 3 su bardağı ve 2 yumurtadır. (b) Üç seferlik tarif için her kutu 3'tür, bu yüzden şeritler 9 su bardağı ve 6 yumurtadır. Kutu sayısı aynı kalır.
:::

::: example ex:rat-scale-batches (Mai'nin krepleri)
Mai'nin tarifi her 2 yumurta için 3 su bardağı un kullanıyor. Mai'nin 10 yumurtası var. Ne kadar una ihtiyacı var?

Adım 1. Grup sayısını bulun. Bir grupta 2 yumurta var ve $10 \div 2 = 5$, yani 10 yumurta 5 grup eder.

Adım 2. Öbür terimi grup sayısıyla çarpın. Her grupta 3 su bardağı var ve $5 \times 3 = 15$.

Adım 3. Cevap ve kontrol. Mai'nin 15 su bardağı una ihtiyacı var. Kontrol edin: 5 seferlik tarifte $5 \times 3 = 15$ su bardağı ve $5 \times 2 = 10$ yumurta var.
:::

## Oran mı, fark mı?

İki sayıyı iki yolla karşılaştırabilirsiniz. Bir ağaç 12 m, bir direk 4 m yüksekliğinde. Ağacın direkten 8 m daha uzun olduğunu söyleyebilirsiniz. Bu, çıkarmayla yapılan bir fark karşılaştırmasıdır: $12 - 4 = 8$. Ya da ağacın direğin üç katı uzunlukta olduğunu söyleyebilirsiniz. Bu, bölmeyle yapılan bir oran karşılaştırmasıdır: $12 \div 4 = 3$. Yüksekliklerin oranı $12 : 4$'tür ve bu $3 : 1$ ile aynı karşılaştırmadır. @fig:rat-compare iki karşılaştırmayı da gösteriyor.

::: figure fig:rat-compare {fig=s9-rat-compare width=1}
12 m'lik bir ağacı 4 m'lik bir direkle karşılaştırmanın iki yolu. (a) Farkla: kesik çizgili kutu, ağacın fazla olan 8 m'sidir. (b) Oranla: ağaç boyunca üç direk sığar.
:::

İki karşılaştırma da doğrudur. Hangisinin gerektiğini hikâye söyler. “Ne kadar fazla” ya da “ne kadar uzun” soran bir soru fark ister. “Her ... için”, “kaç katı” ya da “kaçta kaçı” ifadeleriyle gelen bir soru oran ister. Bir tarif her zaman oran ister, çünkü tarif kaç kez yapılırsa yapılsın işe yaramalıdır.

::: example ex:rat-not-a-ratio (Oran olmayan bir fark)
Mai 12 yaşında, kardeşi 4 yaşında. Mai diyor ki: “Ben senin üç katın yaşındayım.” Bu bugün doğrudur. 4 yıl sonra Mai 16, kardeşi 8 yaşında olur ve yaşlarının oranı $16 : 8$'dir, bu da $2 : 1$ ile aynıdır. Yaşların oranı yıldan yıla değişir. Fark değişmez: Mai her zaman 8 yaş büyüktür. Yani yaşlarda aynı kalan karşılaştırma farktır. Yaşlar, aynı kalan bir oran için bir karşı örnektir: tekrar eden gruplar hâlinde gelmezler.
:::

::: pitfall pit:rat-add-same (Çarpmak gereken yerde toplamak)
Leo aynı örüntüyle daha uzun bir boncuk dizisi istiyor. 3 koyu ve 2 açık boncuklu bir dizisi var ve her renkten 4 boncuk ekliyor. Şimdi 7 koyu ve 6 açık boncuğu var. Bu “her 2 için 3” örüntüsü değildir. Örüntüde koyu boncuklar, açık boncukların bir buçuk katıdır: $2 \times 1.5 = 3$. Ama $6 \times 1.5 = 9$ ve Leo'nun 9 değil, 7 koyu boncuğu var. Bir oranı korumak için iki terimi de aynı sayıyla çarpın. Bir değişikliği denemek için şunu sorun: yeni miktar doğal sayıda gruptan oluşuyor mu?
:::

::: check chk:rat-for-every
1. Bir meyve kâsesinde her 3 armut için 4 elma var. Elmaların armutlara oranını yazın.
2. Bir pilav tarifi her su bardağı pirinç için 2 su bardağı su kullanıyor. 4 su bardağı pirinç için ne kadar suya ihtiyacınız var?
3. Bir boncuk dizisinde her 2 açık boncuk için 3 koyu boncuk var. Dizide 18 koyu boncuk var. Kaç açık boncuk var?
4. Mai diyor ki: “Çantam Leo'nun çantasından 2 kg daha ağır.” Bu oranla mı, farkla mı yapılan bir karşılaştırma?
:::
