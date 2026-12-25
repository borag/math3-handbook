---
title: Ters orantı problemlerini çözmek
source: content/S9-ratio-and-rate/11-inverse-proportion/05-inverse-problems.md
source_hash: "57a539e7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir okul kampında 6 kişiye 10 gün yetecek yiyecek var. 2 gün sonra gruba 2 kişi daha katılıyor. Yiyecek kaç gün daha yeter? Bu problemde ortada bir değişiklik var, bu yüzden $y = c \div x$ formülü tek başına yetmez. Ama tek bir fikir bu problemi ve bu kısımdaki bütün öbür problemleri çözer: önce sabit çarpımı bulun.

## Önce sabit çarpımı bulun

Ters orantıda sabit çarpım, hikâyedeki işin, yolun ya da yiyeceğin tamamıdır. Sabit çarpımı bildiğinizde her soru bir bölmeye dönüşür.

::: proposition prop:ivp-total-first (Önce sabit çarpımı bulun)
$x$ ve $y$ ters orantılı olsun ve bir $(x_1, y_1)$ ikilisi bilinsin. O hâlde birinci niceliğin her $x_2$ değeri için ikinci niceliğin karşılık gelen değeri $y_2 = (x_1 \times y_1) \div x_2$ olur.
:::

::: proof
Nicelikler ters orantılıdır, bu yüzden çarpım her ikili için aynıdır: $x_2 \times y_2 = x_1 \times y_1$. İki tarafı 0'dan büyük olan $x_2$'ye bölün. Bu, $y_2 = (x_1 \times y_1) \div x_2$ sonucunu verir.
:::

Yöntemin üç adımı vardır. Önce cevabın daha büyük mü, daha küçük mü olması gerektiğini sorun. Sonra $x_1 \times y_1$ çarpımını bulun ve birimini yazın. Son olarak bu çarpımı yeni değere bölün. “işçi-gün” ya da “kişi-gün” gibi bir birim, çarpımın ne anlama geldiğini görmenize yardım eder.

## İşçiler ve günler

::: example ex:ivp-workers (Bir duvarı ören duvarcılar)
Altı duvarcı bir duvarı 8 günde örüyor. 4 duvarcı kaç günde örer? Bütün duvarcıların her gün aynı [[rate|hızla]] çalıştığını varsayın.

Adım 1. Daha az duvarcı daha çok zaman alır, bu yüzden cevap 8 günden büyüktür.

Adım 2. Toplam iş $6 \times 8 = 48$ duvarcı-gündür. Duvardaki iş budur.

Adım 3. Dört duvarcı bunu paylaşır: $48 \div 4 = 12$ gün.

Adım 4. Kontrol edin: 12, Adım 1'in söylediği gibi 8'den büyüktür ve $4 \times 12 = 48$.
:::

## Hız ve zaman

::: example ex:ivp-train (Daha yavaş bir tren)
Bir tren bir şehirden ötekine 90 km/sa hızla 4 saatte gidiyor. Hatta çalışma olan bir günde yalnızca 60 km/sa hızla gidebiliyor. Yolculuk ne kadar sürer?

Adım 1. Daha yavaş bir tren daha çok zaman alır, bu yüzden cevap 4 saatten büyüktür.

Adım 2. Sabit çarpım, yolun tamamıdır: $90 \times 4 = 360$ km.

Adım 3. 60 km/sa hızla: $360 \div 60 = 6$ saat.

Varsayım, trenin bütün yolculuk boyunca aynı hızla gitmesidir. Gerçek bir tren kalkarken ve dururken daha yavaştır, bu yüzden 6 saat kesin bir süre değil, iyi bir tahmindir.
:::

## Kişiler ve yiyecek günleri

Şimdi kampa dönelim. @fig:ivp-food yiyeceği karelerle gösteriyor: bir kare, bir kişinin bir günlük yiyeceğidir.

::: figure fig:ivp-food {fig=s9-ivp-food width=1}
Kampın yiyeceği karelerle gösteriliyor; bir kare, bir kişinin bir günlük yiyeceğidir. Toplam $6 \times 10 = 60$ kare vardır. İlk 2 günde 6 kişi 12 kare yer. Geriye kalan 48 kare, 8 kişiyi 6 gün doyurur.
:::

::: example ex:ivp-food-steps (Bir kampın yiyeceği)
Bir kampta 6 kişiye 10 gün yetecek yiyecek var. 2 gün sonra 2 kişi daha katılıyor. Yiyecek kaç gün daha yeter?

Adım 1. Toplam yiyeceği bulun: $6 \times 10 = 60$ kişi-gün.

Adım 2. İlk 2 günde 6 kişi $6 \times 2 = 12$ kişi-gün yer.

Adım 3. Geriye kalan yiyecek $60 - 12 = 48$ kişi-gündür.

Adım 4. Şimdi $6 + 2 = 8$ kişi var. Kalan yiyeceği paylaşırlar: $48 \div 8 = 6$ gün.

Yiyecek 6 gün daha yeter. Kamp toplam $2 + 6 = 8$ gün sürer, 10 gün değil. Varsayım, her kişinin her gün aynı miktarda yemesidir.
:::

Burada yanlış yol, $60 \div 8 = 7.5$ gün diye hesaplamaktır. Bu hesap, ötekiler gelmeden önce 6 kişinin yediği yiyeceği unutur. @fig:ivp-food içindeki kareler nedenini gösterir: ilk 2 sütun bitmiştir.

## Karoların boyutu ve sayısı

Bir zeminin karoları başka türden bir sabit çarpım verir: bir alan. Bir boydaki karolar zemini kaplar; daha büyük karolar zemini daha az parçayla kaplar. @fig:ivp-tiles, üç boy karoyla tek bir zemini gösteriyor.

::: figure fig:ivp-tiles {fig=s9-ivp-tiles width=1}
Kare karolarla döşenmiş 120 cm'ye 180 cm'lik bir zemin. (a) Kenarı 20 cm olan karolar: 6'ya 9, yani 54 karo. (b) Kenarı 30 cm olan karolar: 4'e 6, yani 24 karo. (c) Kenarı 60 cm olan karolar: 2'ye 3, yani 6 karo.
:::

::: example ex:ivp-tiles (Zemindeki karolar)
@fig:ivp-tiles içindeki zeminin alanı $120 \times 180 = 21\,600$ santimetrekaredir.

- 20 cm'lik bir karonun alanı $20 \times 20 = 400$ santimetrekaredir ve $21\,600 \div 400 = 54$ karo gerekir.
- 30 cm'lik bir karonun alanı 900 santimetrekaredir ve $21\,600 \div 900 = 24$ karo gerekir.
- 60 cm'lik bir karonun alanı 3600 santimetrekaredir ve $21\,600 \div 3600 = 6$ karo gerekir.

Bir karonun alanı ile karo sayısı ters orantılıdır: $400 \times 54$, $900 \times 24$ ve $3600 \times 6$ çarpımlarının hepsi $21\,600$'dür.
:::

Alan yerine karonun kenarına bakın. 30 cm'den 60 cm'ye geçerken kenar iki katına çıkar, ama karo sayısı 24'ten 6'ya düşer: 2'ye değil, 4'e bölünür. Demek ki karonun kenarı ile karo sayısı ters orantılı değildir. Karo sayısıyla ters orantılı olan nicelik, karonun alanıdır. Varsayım, karoların boşluksuz oturması ve hiçbir karonun kesilmemesidir.

## Varsayımlar

Bu kısımdaki her problem bir varsayıma dayanır. Varsayımı cevapla birlikte yazın.

- İşçiler: bütün işçiler aynı hızla çalışır ve daha çok işçi birbirini engellemez.
- Hız ve zaman: hız bütün yolculuk boyunca aynı kalır.
- Yiyecek: her kişi her gün aynı miktarda yer.
- Karolar: karolar zemine boşluksuz oturur ve hiçbir karo kesilmez.

Bir varsayım yanlışsa cevap yalnızca bir tahmindir. 1000 duvarcı bir duvarı birkaç dakikada öremez, çünkü hepsi duvarın yanına sığmaz.

::: pitfall pit:ivp-wrong-total (Çarpmak yerine toplamak)
Rosa şunu okuyor: “3 musluk bir depoyu 20 dakikada dolduruyor. 5 musluk kaç dakikada doldurur?” $3 + 20 = 23$ ve $23 \div 5 = 4.6$ dakika diye hesaplıyor. Ters orantıda sabit kalan, iki sayının çarpımıdır, toplamı değil. Bütün iş $3 \times 20 = 60$ musluk-dakikadır ve 5 musluk $60 \div 5 = 12$ dakikada doldurur.
:::

::: check chk:ivp-problems
1. Sekiz işçi bir hendeği 15 günde kazıyor. 12 işçi kaç günde kazar? Varsayımınızı söyleyin.
2. Bir otobüs 75 km/sa hızla gidiyor ve 2 saat sürüyor. 1.5 saat sürmesi için ne kadar hızlı gitmelidir?
3. Bir gemide 20 denizciye 30 gün yetecek yiyecek var. 10 gün sonra 4 denizci gemiden ayrılıyor. Yiyecek kaç gün daha yeter?
4. Bir duvar, kenarı 10 cm olan 72 kare karoyla kaplanıyor. Aynı duvarı kenarı 20 cm olan kaç kare karo kaplar?
:::
