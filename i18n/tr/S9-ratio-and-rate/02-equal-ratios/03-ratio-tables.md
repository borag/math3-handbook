---
title: Oran tabloları
source: content/S9-ratio-and-rate/02-equal-ratios/03-ratio-tables.md
source_hash: "dad3d4ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'deki krepler her 3 su bardağı un için 2 yumurta kullanır. Mai 2 kişi için, 8 kişi için ve 30 kişilik bir sınıf için pişirmek istiyor. Karışımı aynı tutan yumurta ve un miktarlarının bir listesine ihtiyacı var. Bir tablo bütün bu denk oranları tek bir yerde toplar, böylece Mai her miktarı tablodan okuyabilir.

## Satırlar, sütunlar ve hamleler

::: definition def:eqr-table (Oran tablosu) {lean="none: a layout of equivalent ratios; the propositions of this section give the content"}
**Oran tablosu**, her nicelik için bir tane olmak üzere iki satırlı bir tablodur. Her sütunda bir sayı ikilisi bulunur ve bütün sütunlar aynı orandadır.
:::

@fig:eqr-table krepler için bir oran tablosudur. İşaretli sütun tariftir: $2 : 3$. Diğer her sütun, sıçramaların gösterdiği tek bir hamleyle bu sütundan elde edilir. Tablonun üstünde $\div 2$ hamlesi 1 yumurta ve 1.5 su bardağı verir, $\times 2$ hamlesi 4 yumurta ve 6 su bardağı verir. Bir $\times 2$ daha 8 yumurta ve 12 su bardağı verir. Tablonun altında $\times 5$ hamlesi 10 yumurta ve 15 su bardağı verir.

::: figure fig:eqr-table {fig=s9-eqr-table width=1}
Her 3 su bardağı un için 2 yumurta kullanan bir oran tablosu. İşaretli sütun tariftir. Her sıçrama iki satırı da aynı sayıyla çarpar ya da böler, bu yüzden her sütun $2 : 3$ oranındadır.
:::

Bir sıçrama her zaman bütün sütuna uygulanır. Yumurtayı 2 ile çarptığınızda su bardağı sayısını da 2 ile çarpmanız gerekir. Bu, @prop:eqr-same-mix önermesindeki kuraldır, bu yüzden her yeni sütun eskisiyle aynı orandadır. Sütunların sıralı olması gerekmez ve tablonun tarifle başlaması gerekmez.

Üçüncü bir hamle daha var. 4 yumurtalı ve 6 yumurtalı sütunlara bakın. Birincisi $4 : 6$, ikincisi $6 : 9$'dur. Bunları toplayın: $4 + 6 = 10$ yumurta ve $6 + 9 = 15$ su bardağı. $10 : 15$ sütunu da tablodadır. @fig:eqr-add-columns bu toplamı gösteriyor.

::: figure fig:eqr-add-columns {fig=s9-eqr-add-columns width=0.7}
Bir oran tablosunun iki sütununu toplamak. $4 : 6$ ve $6 : 9$ ikisi de $2 : 3$ oranındadır ve toplamları olan $10 : 15$ de $2 : 3$ oranındadır.
:::

::: proposition prop:eqr-add-columns (İki sütunu toplamak)
Bir oran tablosunun iki sütunu $a : b$ oranındaysa, bunları toplayınca elde ettiğiniz sütun da $a : b$ oranındadır.
:::

::: proof
Birinci sütun $a : b$ oranındadır, yani $a : b$ gruplarından belli bir $s$ tanedir. İki sayısı $s \times a$ ve $s \times b$'dir. Aynı biçimde ikinci sütun $a : b$ gruplarından $t$ tanedir ve sayıları $t \times a$ ve $t \times b$'dir. Bütün grupları bir araya getirin. $a : b$ gruplarından $s + t$ tane vardır, bu yüzden üst satırda $(s + t) \times a$, alt satırda $(s + t) \times b$ bulunur. Bu, iki sütunun toplamıdır ve $a : b$ gruplarından $s + t$ tanedir. Dolayısıyla $a : b$ oranındadır.
:::

Krepte $4 : 6$, $2 : 3$ grubundan 2 tanedir ve $6 : 9$ 3 tanedir. Toplamları 5 gruptur, yani $10 : 15$. İki ayrı seferlik krep hamurunu tek bir kaba dökmek, aynı karışımdan daha büyük bir hamur verir. Aynı biçimde küçük bir sütunu büyük bir sütundan çıkarabilirsiniz: $10 : 15$ eksi $4 : 6$, $6 : 9$ eder.

Böylece bir oran tablosunun üç hamlesi vardır:

- bir sütunun iki sayısını da aynı sayıyla çarpmak;
- bir sütunun iki sayısını da aynı sayıya bölmek;
- iki sütunu toplamak ya da büyük bir sütundan küçük bir sütunu çıkarmak.

## Adım adım ilerleme yöntemi

Eksik bir değeri bulmak için hamleleri kullanabilirsiniz. Bildiğiniz sütundan başlayın ve istediğiniz sayıya doğru ilerleyin.

::: example ex:eqr-build-up (Kalemler)
4 kalem 10 madenî para tutuyor. 14 kalem kaç madenî para tutar?

Adım 1. Bilinen sütunu yazın: 4 kalem ve 10 madenî para. Bütün tabloyu @fig:eqr-build-up gösteriyor.

Adım 2. Kolay toplanan sütunlar oluşturun. $\times 2$ hamlesi 8 kalem ve 20 madenî para verir. Bunu 4'e bölerek 2 kalem ve 5 madenî para bulun.

Adım 3. Kalem sayıları toplamı 14 olan sütunları bulun. $14 = 8 + 4 + 2$.

Adım 4. Bu sütunları toplayın. $20 + 10 + 5 = 35$, yani 14 kalem 35 madenî para tutar.
:::

::: figure fig:eqr-build-up {fig=s9-eqr-build-up width=1}
Adım adım ilerleme yöntemi. 10 madenî paraya 4 kalemden, 20 madenî paraya 8 kalem ve 5 madenî paraya 2 kalem yapın. 14 kalem $8 + 4 + 2$'dir, bu yüzden $20 + 10 + 5 = 35$ madenî para tutar.
:::

14'e ulaşmanın başka yolları da var. $4 : 10$'u 2'ye bölüp 5 madenî paraya 2 kalem bulabilir, sonra 7 ile çarpıp 35 madenî paraya 14 kalem elde edebilirsiniz. İyi bir yol çoğu zaman önce 1'e inmektir: 1 kalem $10 \div 4 = 2.5$ madenî para tutar, bu yüzden 14 kalem $14 \times 2.5 = 35$ madenî para tutar. Bütün yollar aynı cevabı verir, çünkü her hamle oranı korur.

::: example ex:eqr-table-flour (Bir sınıf için krep)
Her 3 su bardağı una 2 yumurta düşerse 30 yumurta için ne kadar un gerekir?

Adım 1. Yumurta sayısı kolay olan bir sütun bulun. @fig:eqr-table içindeki tabloda 10 yumurta ve 15 su bardağı var.

Adım 2. Bu sütunu 3 ile çarpın. $10 \times 3 = 30$ yumurta ve $15 \times 3 = 45$ su bardağı.

Adım 3. Oranı kontrol edin. $30 \div 2 = 15$ ve $45 \div 3 = 15$, yani sütun $2 : 3$ grubundan 15 tanedir. Sınıfın 45 su bardağı una ihtiyacı var.
:::

## Oran tablosu olmayan bir tablo

İki satırlı her tablo bir oran tablosu değildir. Şu tabloya bakın.

| birinci satır | 2 | 4 | 6 | 8 |
| --- | --- | --- | --- | --- |
| ikinci satır | 3 | 5 | 7 | 9 |

Her sütun iki sayıya da 2 ekler. İlk sütun $2 : 3$'tür ama ikinci sütun $4 : 5$, @sec:same-mix kısmında gösterildiği gibi $2 : 3$'e denk değildir. Bu yüzden bu bir oran tablosu değildir. Bir tabloyu sınamak için ikinci satırdaki her sayıyı üstündeki sayıya bölün. Bir oran tablosunda bu bölme sonuçlarının hepsi aynıdır.

::: pitfall pit:eqr-table-add (Hamleler iki satıra birden uygulanır)
Mai'nin 4 yumurta ve 6 su bardaklık bir sütunu var. 5 yumurta istiyor, bu yüzden 1 yumurta ve 1 su bardağı ekleyip 5 ve 7 yazıyor. Bu, @pit:eqr-add-same içindeki toplamsal hatadır. Toplama, ancak tablonun bütün bir sütununu eklediğinizde bir hamledir. Burada 1 yumurta ve 1.5 su bardaklık sütunu ekleyip 5 yumurta ve 7.5 su bardağı bulabilir.
:::

::: check chk:eqr-ratio-tables
1. 3 su bardağı pirince 5 su bardağı su düşen oran tablosunu kopyalayıp tamamlayın: pirinç 3, 6, 9, 1.5, 30; su 5, ?, ?, ?, ?.
2. Bir oran tablosunda $6 : 4$ ve $9 : 6$ sütunları var. Tek bir hamleyle üst satırı 15 olan bir sütun yapın.
3. 6 şişe meyve suyu 15 madenî para tutuyor. Adım adım ilerleme yöntemiyle 10 şişenin fiyatını bulun.
4. Bu bir oran tablosu mu? Üst satır 2, 3, 4; alt satır 6, 9, 13.
:::
