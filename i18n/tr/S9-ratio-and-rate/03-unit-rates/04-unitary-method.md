---
title: Önce bire, sonra çoğa
source: content/S9-ratio-and-rate/03-unit-rates/04-unitary-method.md
source_hash: "47d32e50"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai'nin ablası bir fırında yardım ediyor. Cumartesi günü 5 saat çalışıyor ve 60 lira alıyor. Pazar günü aynı saat ücretiyle 8 saat çalışıyor. Pazar günü ne kadar alır? 8 saatin ücreti hikâyede yok. Ama 1 saatin ücreti iki günü birbirine bağlar. @fig:urt-to-one içinde saatler ve ücret, alt alta iki sayı doğrusunda gösteriliyor.

::: figure fig:urt-to-one {fig=s9-urt-to-one width=1}
Çift sayı doğrusunda saatler ve ücret. 5 saatin ücreti 60 liradır. 1 saate dönün, ücret 12 lira olur. Sonra 8 saate gidin, ücret 96 lira olur.
:::

5 saatin ücreti 60 liradır. 5'e bölün: 1 saatin ücreti 12 lira. 8 ile çarpın: 8 saatin ücreti 96 lira. Mai'nin ablası pazar günü 96 lira alır. Bölüm 5 çift sayı doğrularını ayrıntılı olarak kullanır. Burada onları yalnızca 1'den geçen yolu göstermek için kullanıyoruz.

## Yöntem

::: definition def:urt-unitary-method (Birime indirgeme yöntemi) {lean="none: school language for a way to solve a problem with a steady rate, not a statement"}
**Birime indirgeme yöntemi**, sabit bir birimli oranı olan bir problemi iki adımda çözer. Önce 1 birimin miktarı bulunur, bölmeyle. Sonra istenen birimlerin miktarı bulunur, çarpmayla.
:::

İlk adım, @sec:unit-rate kısmındaki gibi birim oranı bulur. İkinci adım @prop:urt-times-amount sonucunu kullanır. Bu yüzden yöntem her sabit birimli oran için doğrudur.

::: proposition prop:urt-unitary (Birime indirgeme yöntemi doğru miktarı verir)
Sabit bir birimli oranda birinci niceliğin $a$ birimi, ikinci niceliğin $b$ birimine karşılık gelir. O zaman ikinci niceliğin $n$ birimi, birinci niceliğin $(a \div b) \times n$ birimine karşılık gelir.
:::

::: proof
$b$ birimi, 1 birimlik $b$ parçaya bölün. @prop:urt-steady sonucuna göre, 1 birimlik her parça birinci niceliğin $a \div b$ birimine karşılık gelir. Bu, birim orandır. Şimdi ikinci niceliğin $n$ birimi, 1 birimlik $n$ gruptur. @prop:urt-times-amount sonucuna göre bunlar, $a \div b$ miktarındaki $n$ gruba karşılık gelir, bu da $(a \div b) \times n$ eder.
:::

## Yöntemi tabloda göstermek

Bir oran tablosu iki adımı sırayla gösterir. Birimli oranı ilk sütuna, birim oranı ikinci sütuna, cevabı üçüncü sütuna yazın. @fig:urt-paint-table boya için bir tablo gösteriyor.

::: figure fig:urt-paint-table {fig=s9-urt-paint-table width=1}
4 L boya 30 m$^2$ duvarı kaplar. 4'e bölün: 1 L boya 7.5 m$^2$ kaplar. Sonra 10 ile çarpın: 10 L boya 75 m$^2$ kaplar.
:::

::: example ex:urt-paint (Duvar için boya)
4 L boya 30 m$^2$ duvarı kaplıyor. 10 L boya kaç metrekare kaplar?

Adım 1. Birimli oranı tabloya yazın, @fig:urt-paint-table içindeki gibi: 4 L ve 30 m$^2$.

Adım 2. Önce 1 birimi bulun. İki sayıyı da 4'e bölün: 1 L boya $30 \div 4 = 7.5$ m$^2$ kaplar.

Adım 3. Sonra istenen miktarı bulun. İki sayıyı da 10 ile çarpın: 10 L boya $7.5 \times 10 = 75$ m$^2$ kaplar.

Adım 4. Kontrol edin: 10 L, 4 L'nin 2.5 katıdır ve $30 \times 2.5 = 75$. Cevap 75 m$^2$'dir.
:::

Her zaman tam olarak 1'e gitmeniz gerekmez. Uygun herhangi bir miktar ara adım olabilir. Bir araba her 100 km için 6 L yakıt kullanıyor. 350 km için ne kadar yakıt kullanır? 100 ve 350 sayılarının ikisi de 50'ye bölünür, bu yüzden @fig:urt-fuel içindeki gibi önce 50 km'ye gidin.

::: figure fig:urt-fuel {fig=s9-urt-fuel width=1}
Bir araba 100 km'de 6 L kullanır. 2'ye bölün: 50 km için 3 L. Sonra 7 ile çarpın: 350 km için 21 L.
:::

100 km'de 6 L harcanır. 2'ye bölün: 50 km'de 3 L. 7 ile çarpın: 350 km'de 21 L. Araba 21 L kullanır. Bunun yerine 1 km'ye giderseniz km başına $6 \div 100 = 0.06$ L ve $0.06 \times 350 = 21$ L bulursunuz. Cevap aynıdır ama ara sayı küçük bir ondalık gösterimdir. Uygun bir ara adım hesabı kolaylaştırır.

## Günlük hayatta birimli oranlar

Birime indirgeme yöntemi her sabit birimli oran için işe yarar. Bunlar her gün karşılaşabileceğiniz birimli oranlardır.

::: example ex:urt-daily (Günlük hayatta birimli oranlar)
- Saat başına ücret. Bir işçi saatte 15 lira alıyor. 6 saat için ücret $6 \times 15 = 90$ liradır.
- Yakıt tüketimi. Bir otobüs 100 km'de 30 L kullanıyor. 250 km için $30 \div 100 \times 250 = 75$ L kullanır.
- Yazma hızı. Leo dakikada 32 sözcük yazıyor. 5 dakikada $5 \times 32 = 160$ sözcük yazar.
- Kalp atışları. Bir kalp 15 saniyede 18 kez atıyor. Bu saniyede $18 \div 15 = 1.2$ atış eder, yani dakikada $60 \times 1.2 = 72$ atış.
- Akış. Bir hortum dakikada 12 L veriyor. 900 L'lik bir havuz $900 \div 12 = 75$ dakikada dolar.
:::

Saatte 60 km gibi bir hız da bu türden bir birimli orandır. Bölüm 4 hız, yol ve zaman hakkındadır ve aynı iki adımı kullanır.

## Yöntemin işe yaramadığı durumlar

Yöntem sabit bir birimli oran ister. Bazı fiyatlar sabit değildir: sabit bir kısmı ve artan bir kısmı vardır. @fig:urt-taxi bir taksi yolculuğunun fiyatını gösteriyor.

::: figure fig:urt-taxi {fig=s9-urt-taxi width=1}
Bir taksinin açılış ücreti 3 liradır, sonra her kilometre için 2 lira tutar. 3 km'lik yolculuk 9 lira tutar ama 6 km'lik yolculuk $2 \times 9 = 18$ lira değil, 15 lira tutar.
:::

::: pitfall pit:urt-not-steady (Sabit olmayan bir birimli oran)
3 km'lik bir taksi yolculuğu 9 lira tutuyor. Leo, 6 km'lik yolculuğun $2 \times 9 = 18$ lira tutacağını söylüyor. Ama taksinin açılış ücreti 3 liradır, sonra her kilometre için 2 lira tutar, @fig:urt-taxi içindeki gibi. 6 km'lik yolculuk $3 + 6 \times 2 = 15$ lira tutar. Taksinin fiyatı sabit bir birimli oran değildir: yolu iki katına çıkarmak fiyatı iki katına çıkarmaz. Birime indirgeme yöntemini kullanmadan önce sorun: her birim aynı miktara karşılık geliyor mu?
:::

Başka hikâyeler de aynı şekilde yanıltır. 10 kalemlik bir paket, 10 tek kalemden daha ucuz olabilir. Bir telefon tarifesinin her ay sabit bir ücreti olabilir. Her durumda önce sabit kısmı bulun ya da birimli oran kullanmayın.

::: check chk:urt-unitary
1. 6 m kumaş 48 lira tutuyor. Birime indirgeme yöntemiyle 11 m kumaşın fiyatını bulun.
2. Bir makine 9 dakikada 450 şişe dolduruyor. 20 dakikada kaç şişe doldurur?
3. Bir araba 100 km'de 8 L kullanıyor. 225 km için ne kadar yakıt kullanır?
4. Bir spor salonunun üyelik ücreti 20 lira, her girişin ücreti 5 lira. 10 girişin fiyatını 2 girişin fiyatından birime indirgeme yöntemiyle bulabilir misiniz?
:::
