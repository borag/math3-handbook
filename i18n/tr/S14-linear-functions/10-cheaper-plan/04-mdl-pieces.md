---
title: Parçalı modeller ve bir modelin sınırları
source: content/S14-linear-functions/10-cheaper-plan/04-mdl-pieces.md
source_hash: "25805aa7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir elektrik şirketi bir ayda ilk 100 kilovatsaatin her biri için 2 lira, 100'ün üstündeki her kilovatsaat için 3 lira alıyor. Bir aile 160 kilovatsaat kullanıyor. Fatura ne kadar? İlk 100 kilovatsaat $2 \times 100 = 200$ lira tutar, kalan 60 kilovatsaat ise $3 \times 60 = 180$ lira tutar. Demek ki fatura 380 liradır. Değişim oranı 100'de değiştiği için tek bir doğru faturanın tamamını anlatmaz.

## Birleşen iki değişim oranı

$x \leq 100$ için fatura $y = 2x$ olur. $x \geq 100$ için ilk 100 birim 200 lira tutar, kalan $x - 100$ birimin her biri 3 lira tutar: $y = 200 + 3(x - 100) = 3x - 100$. İki kural da $x = 100$ için 200 verir. @fig:mdl-pieces faturayı, $(100, 200)$ noktasında birleşen iki doğru parçası olarak gösteriyor.

::: figure fig:mdl-pieces {fig=s14-mdl-pieces width=0.65}
Elektrik faturası: 0 ile 100 kilovatsaat arasında $y = 2x$ doğrusunun parçası ve 100'den sonra daha dik olan $y = 3x - 100$ doğrusunun parçası. Parçalar $(100, 200)$ noktasında birleşir. Kesikli çizgi ilk parçayı sürdürür ve 100 kilovatsaatten fazla kullanımda faturanın altında kalır.
:::

::: proposition prop:mdl-pieces (Birleşen iki değişim oranı)
Bir tarife $k$ birime kadar her birim için $a$ lira, $k$ birimin üstündeki her birim için $b$ lira alıyor. O zaman $x$ birimin tutarı $0 \leq x \leq k$ için $y = ax$, $x \geq k$ için
$$y = bx - (b - a)k$$
olur. İki kural da $x = k$ için $ak$ verir.
:::

::: proof
$x \leq k$ için $x$ birimin her biri $a$ lira tutar, bu yüzden $y = ax$ olur. $x \geq k$ için ilk $k$ birim $ak$ lira tutar, kalan $x - k$ birimin her biri $b$ lira tutar. Böylece $y = ak + b(x - k) = bx - bk + ak = bx - (b - a)k$ bulunur. $x = k$ için bu $bk - bk + ak = ak$ verir, bu da ilk kuraldan gelen $ak$ ile aynıdır.
:::

Yani faturada $k$ noktasında bir sıçrama yoktur. Her parça, kendi girdileri olan bir doğrusal modeldir. Modeli kullanmak için önce hangi parçanın geçerli olduğuna karar verin.

::: example ex:mdl-bill (290 liralık bir fatura)
Bir aile bir ayda elektrik için 290 lira ödüyor. Kaç kilovatsaat kullanmıştır?

Adım 1. Parçaya karar verin. İlk parça en çok $2 \times 100 = 200$ lira verir. 290 liralık fatura 200 liradan fazladır, bu yüzden aile 100 kilovatsaatten fazla kullanmıştır ve ikinci parça geçerlidir.

Adım 2. $3x - 100 = 290$ denklemini çözün. Bu $3x = 390$ ve $x = 130$ verir.

Adım 3. Kontrol edin: ilk 100 kilovatsaat 200 lira, kalan 30 kilovatsaat 90 lira tutar. Toplam 290 liradır. Aile 130 kilovatsaat kullanmıştır.
:::

::: example ex:mdl-one-line (Örnek olmayan bir durum: fatura için tek doğru)
Mai'nin iki faturası var: 50 kilovatsaat için 100 lira ve 160 kilovatsaat için 380 lira. $(50, 100)$ ve $(160, 380)$ noktalarından geçen doğruyu çiziyor. Bu doğrunun eğimi $\frac{280}{110} = \frac{28}{11}$'dir ve şirketin değişim oranlarından biri değildir. 100 kilovatsaatte Mai'nin doğrusu yaklaşık 227 lira verir ama fatura 200 liradır. Faturanın değişim oranı 100'de değiştiği için hiçbir tek doğru ona uymaz. Bölüm 1'deki adım testiyle de görülür: 0'dan 100'e fatura 200 lira artar, ama 100'den 200'e 300 lira artar.
:::

## Bir modelin sınırları

Bir model, bir fonksiyon ile bir hikâyenin birleşimidir. Bir modeli kullanmadan önce üç soru sorarız.

- Hangi girdiler anlamlıdır? Afiş sayısı bir doğal sayıdır ve depoda yalnızca ilk 24 dakika boyunca su vardır.
- Değişim oranı bu girdilerin hepsi için aynı mı? Elektrikte olduğu gibi değişiyorsa parçalara ihtiyacımız var.
- Girdinin birimi, değişim oranının birimi mi? Saatlik bir değişim oranı için süre saat cinsinden olmalıdır.

Son soru, hataların en sık kaynağıdır.

::: pitfall pit:mdl-units (Saat yerine dakika)
Bir bisiklet kiralama yeri başlangıçta 5 lira, her saat için 12 lira alıyor: $x$ saat cinsinden olmak üzere $y = 12x + 5$. Bao bir bisikleti 45 dakika kiralıyor ve $12 \times 45 + 5 = 545$ lira hesaplıyor. Ama 45 dakika bir saatin $\frac{3}{4}$'üdür, bu yüzden ücret $12 \times \frac{3}{4} + 5 = 14$ lira olur. Önce girdiyi değişim oranının birimine çevirin. $t$ dakika için model $y = 12 \times \frac{t}{60} + 5 = \frac{t}{5} + 5$ olur.
:::

::: check chk:mdl-pieces
1. Bu kısımdaki elektrik tarifesiyle 80 kilovatsaat ve 120 kilovatsaat için faturayı bulun.
2. Bir aile elektrik için 350 lira ödüyor. Kaç kilovatsaat kullanmıştır?
3. Bir su şirketi bir ayda ilk 10 metreküpün her biri için 6 lira, 10'un üstündeki her metreküp için 9 lira alıyor. $x \geq 10$ için faturayı @prop:mdl-pieces ile yazın ve iki kuralın 10'da uyuştuğunu kontrol edin.
4. Bir tekne gezisinin ücreti için bir model $y = 20x + 10$'dur ve $x$ saat cinsindendir. 30 dakikalık bir gezi ne kadar tutar?
:::
