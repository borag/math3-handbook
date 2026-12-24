---
title: İndirimler
source: content/S6-decimals-and-percent/10-percent-of-amount/03-pcof-discounts.md
source_hash: "0085d3e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dükkânda indirim var. Bir tabelada “%20 indirim” yazıyor. Şimdi ne kadar ödersiniz?

## İndirim ve ödenecek fiyat

İndirim, dükkânın fiyattan düştüğü paydır. “%20 indirim” tabelası, indirimin fiyatın %20'si olduğunu söyler. Ödenecek fiyatı bulmak için önce indirimi bulun, sonra onu fiyattan çıkarın.

Kim, fiyatı 80 lira olan bir palto istiyor. Paltoda %20 indirim var. @fig:pcof-discount içindeki resme bakın.

::: figure fig:pcof-discount {fig=s6-pcof-discount width=0.95}
Paltonun fiyatını gösteren şerit, 80 lira, her biri 16 lira olan 5 eşit parçaya bölünmüş, çünkü %20 beşte birdir. Dört parça boyalı: Kim 64 lira öder, bu da fiyatın %80'idir. Bir parça taralı: 16 liralık indirim, yani %20.
:::

%20, $\frac{1}{5}$ eder, bu yüzden indirim $80 \div 5 = 16$ liradır. Kim $80 - 16 = 64$ lira öder.

Şerit ikinci bir yolu da gösterir. Fiyat %100'dür. İndirim %20 olduğundan Kim, @prop:pcent-parts-add gereğince fiyatın geri kalan $\%(100 - 20) = \%80$'ini öder. %80, 5 parçanın 4'üdür, bu yüzden $4 \times 16 = 64$ lira öder. İki yol da 64 verir. Cevabı bulmak için bir yolu, kontrol etmek için öbür yolu kullanabilirsiniz.

@fig:pcof-tags bir indirimdeki dört fiyat etiketini gösteriyor.

::: figure fig:pcof-tags {fig=s6-pcof-tags width=0.95}
Dört fiyat etiketi. A: 60 lira, %50 indirim. B: 80 lira, %25 indirim. C: 120 lira, %10 indirim. D: 250 lira, %20 indirim.
:::

::: example ex:pcof-tags (Bir indirim)
@fig:pcof-tags içindeki her etiket için indirimi ve ödenecek fiyatı bulun.

*Cevap.* A: 60'ın %50'si 60'ın yarısıdır, yani 30. $60 - 30 = 30$ lira ödersiniz. B: 80'in %25'i 80'in dörtte biridir, yani 20. $80 - 20 = 60$ lira ödersiniz. C: 120'nin %10'u 12'dir. $120 - 12 = 108$ lira ödersiniz. D: 250'nin %20'si $250 \div 5 = 50$'dir. $250 - 50 = 200$ lira ödersiniz.
:::

## Aynı yüzde, farklı indirim

30 liralık bir fiyatta %10 indirim 3 liradır. 300 liralık bir fiyatta %10 indirim 30 liradır. Yüzde aynıdır ama indirim aynı değildir. Yüzde, kendi bütününün bir parçasıdır ve burada bütün fiyattır.

::: pitfall pit:pcof-not-minus (%20 indirim, 20 lira eksik demek değildir)
Eren, fiyatı 150 lira olan ve %20 indirimli bir çanta görüyor. “$150 - 20 = 130$ lira öderim” diyor. Ama 20 bir yüzdedir, bir para miktarı değil. İndirim 150'nin %20'sidir, yani $150 \div 5 = 30$ lira. Eren $150 - 30 = 120$ lira öder.
:::

::: example ex:pcof-two-shops (İki dükkân)
A dükkânı bir topu 60 liralık fiyattan %25 indirimle satıyor. B dükkânı aynı topu 50 liralık fiyattan %10 indirimle satıyor. Top nerede daha ucuz?

*Cevap.* A dükkânında indirim 60'ın %25'idir, yani 15 lira. Topun yeni fiyatı $60 - 15 = 45$ liradır. B dükkânında indirim 50'nin %10'udur, yani 5 lira. Topun yeni fiyatı $50 - 5 = 45$ liradır. İki fiyat aynıdır. Büyük yüzde her zaman daha düşük fiyat vermez, çünkü indirimden önceki fiyatlar aynı değildir.
:::

## Oyun: İndirim günü

Oyuncu sayısı: 2'den 4'e kadar. 20, 40, 60, 80, 100 ve 200 yazan 6 fiyat kartına ve %10, %20, %25, %50 ve %75 yazan 5 yüzde kartına ihtiyacınız var. Her birinden iki takım yapın ve fiyat kartlarını ve yüzde kartlarını iki destede tutun.

1. Her desteyi karıştırın ve yüzü aşağı bakacak biçimde koyun.
2. Her turda her oyuncu bir fiyat kartı ve bir yüzde kartı alır.
3. Her oyuncu indirimi bulur: fiyatın o yüzdesi. Nasıl bulduğunuzu söyleyin.
4. Diğer oyuncular kontrol eder. En büyük indirimi bulan oyuncu 1 puan alır. Beraberlik varsa bu oyuncuların her biri 1 puan alır.
5. Kartları geri koyun, desteleri karıştırın ve yeniden oynayın. 5 puana ilk ulaşan oyuncu kazanır.

@fig:pcof-game bir turu gösteriyor.

::: figure fig:pcof-game {fig=s6-pcof-game width=0.75}
İndirim günü oyunundan bir tur. Eren'de 80 fiyat kartı ve %25 yüzde kartı var. Canan'da 200 fiyat kartı ve %10 yüzde kartı var.
:::

Eren'in indirimi 80'in dörtte biridir, yani 20. Canan'ın indirimi 200'ün %10'udur, bu da 20'dir. Berabere kaldılar ve ikisi de bir puan alır.

Oyun hakkında konuşun. Küçük bir fiyatta %75, büyük bir fiyatta %10'dan daha mı iyidir? Hangi kart çiftleri en büyük indirimi verir?

::: check chk:pcof-discounts
1. Fiyatı 40 lira olan bir oyunda %25 indirim var. İndirimi ve ödenecek fiyatı bulun.
2. Fiyatı 200 lira olan bir bisiklette %10 indirim var. Fiyatın yüzde kaçını ödersiniz? Bu ne kadar eder?
3. Canan, fiyatı 90 lira olan ve %10 indirimli bir gömlek için 80 lira ödeneceğini söylüyor. Haklı mı? Nedenini söyleyin.
:::
