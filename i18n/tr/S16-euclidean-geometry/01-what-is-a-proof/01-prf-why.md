---
title: Neden ispatlıyoruz?
source: content/S16-euclidean-geometry/01-what-is-a-proof/01-prf-why.md
source_hash: "32e34615"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün girişinde bir örüntü verilmişti: 1, 2, 4, 8, 16. Her sayı kendinden öncekinin iki katıdır ve 6 nokta için 32 bölge tahmini güvenli görünür. @fig:prf-six-points içindeki resimde 6 noktalı iki çizim var.

::: figure fig:prf-six-points {fig=s16-prf-six-points width=0.68}
Çember üzerinde altı nokta. (a) Genel konumdaki noktalar 31 bölge verir. (b) Düzgün altıgenin köşelerinde üç doğru merkezde kesişir ve yalnızca 30 bölge vardır.
:::

\(a) çiziminde hiçbir üç doğru aynı noktadan geçmez ve 31 bölge vardır. (b) çiziminde üç uzun doğru merkezden geçer ve ortadaki küçük bir bölge kaybolur: 30 bölge. İki çizim de 32 vermez. Genel konumdaki 7 nokta için 57 bölge vardır, bu da 64'ten çok uzaktır. Gerçek kural @exr:prf-regions-formula alıştırmasında bulunur.

Bu örnek iki şey öğretir. Birincisi, beş durumda doğru olan bir örüntü altıncı durumda yanlış çıkabilir. İkincisi, bir çizim, biz fark etmeden özel bir durumu gösterebilir. (b) çizimindeki altıgen güzel bir seçim gibi görünür, oysa farklı sonuç veren özel seçimlerden biridir.

::: example ex:prf-euler-primes (40 durumda tutan ama yanlış çıkan bir örüntü)
$n = 0, 1, 2, 3, \dots$ için $n^2 + n + 41$ ifadesini hesaplayın. Değerler 41, 43, 47, 53, 61, 71 diye gider. Bunların her biri bir asal sayıdır ve bu durum $n = 39$'a kadar sürer; orada değer 1601'dir ve o da asaldır. Art arda kırk durum uyuyor. Ama $n = 40$ için şunu buluruz:
$$ 40^2 + 40 + 41 = 40 \cdot 40 + 40 + 41 = 40 \cdot 41 + 41 = 41 \cdot 41, $$
ve bu sayı asal değildir. “$n^2 + n + 41$ her zaman asaldır” önermesinin yanlış olduğunu göstermek için tek bir durum yeter. S11, Bölüm 4'teki gibi, böyle bir duruma karşı örnek denir.
:::

## Ölçmek ispatlamak değildir

S7'de kâğıttan üçgenlerin açılarını ölçmüş ve toplamlarının yaklaşık $180^\circ$ olduğunu bulmuştunuz. Açıölçer yaklaşık yarım derece duyarlıkla okunur, bu yüzden $179^\circ$ ya da $181^\circ$ gibi bir toplam hata payının içindedir. Ölçme, $180^\circ$ ile $180.01^\circ$ arasındaki farkı gösteremez. Çizmediğimiz üçgenler hakkında da hiçbir şey söylemez: bir kilometrelik üçgenler, bir açısı $0.001^\circ$ olan üçgenler. Sonsuz sayıda üçgen vardır ve biz yalnızca birkaçını ölçebiliriz.

Öte yandan bir ölçme, yanlış bir iddiayı doğruymuş gibi gösterebilir. @exr:prf-pattern-fails alıştırmasında, iyi bilinen bir tahmin dört durumda kontrol edilir ve sonra yanlış çıkar. Geometride de aynısı olur: özenle yapılmış bir çizim bazı noktaların bir doğru üzerinde olduğunu düşündürür, daha iyi bir çizim ise noktaların yalnızca neredeyse doğrusal olduğunu gösterir.

## İspat nedir

Bu kitapta bir önermenin *ispatı*, önermelerden oluşan bir listedir. Sonuncusu istediğimiz önermedir. Listedeki her önermenin bir gerekçesi vardır ve gerekçe şunlardan biridir:

- problemin verileri, yani önermenin varsaydığı şeyler;
- bir aksiyom: ispatsız kabul ettiğimiz bir önerme;
- bir tanım;
- daha önce ispatladığımız bir teorem;
- listenin önceki önermeleri ve bir mantık ya da cebir kuralı.

*Teorem*, ispatı olan bir önermedir. Bazı teoremlerin başka adları vardır. Lemma, esas olarak başka bir teoremin ispatında kullanmak için ispatladığımız bir teoremdir. Sonuç (corollary), kendinden önceki teoremden birkaç satırda çıkan bir teoremdir.

Aksiyomlar, her gerekçe zincirinin başlangıcıdır. Onlar olmasaydı her önermeyi daha önceki önermelerden, onları da daha da öncekilerden ispatlamamız gerekirdi ve bunun sonu gelmezdi. Bu yüzden birkaç önerme seçer, onlara aksiyom der ve kabul ederiz. Bu, yaklaşık 2300 yıl önce Öklid'in *Elemanlar* adlı kitabındaki fikirdi [@heath1908]. Bu kitap sekiz aksiyom kullanır. İlk dördü bu bölümde, diğerleri Bölüm 2, 3, 10 ve 11'de gelir.

Bir ispat bir şekle bağlı değildir. Şekli ispatı bulmak ve izlemek için çizeriz. Ama her adım yukarıdaki gerekçeler listesinden gelmelidir ve “şekilde görülüyor” bu listede yoktur. O zaman ispat, verilere uyan her şekil için doğrudur: sayfadaki üçgen için olduğu kadar uzun ince bir üçgen için de.

::: remark rem:prf-why-bother (Herkesin inandığı şeyi neden ispatlayalım?)
Bu kitabın bazı teoremlerine, örneğin üçgenin iç açıları toplamına, zaten inanıyorsunuz. İspatlar yine de üç nedenle önemlidir. İspat, önermenin yalnızca çizdiğiniz şekiller için değil, bütün şekiller için doğru olduğunu söyler. İspat, önermenin neden doğru olduğunu gösterir ve aynı fikir çoğu zaman başka önermeleri de ispatlar. Ayrıca ispat, önermenin hangi aksiyomlara ihtiyaç duyduğunu gösterir. Bölüm 3'te iç açılar toplamının paralel doğrularla ilgili tek bir aksiyoma ihtiyaç duyduğunu ve bu aksiyomun olmadığı, iç açılar toplamının $180^\circ$'den küçük olduğu geometrilerin bulunduğunu göreceğiz.
:::

::: check chk:prf-why
1. Çember üzerinde 5 nokta çizin, doğrulardan hiçbir üçü aynı noktadan geçmesin, ve bölgeleri sayın. 16 buluyor musunuz?
2. $n = 41$ için $n^2 + n + 41$ ifadesini hesaplayın. Bir asal sayı mı?
3. “Ölçtüm” bir ispatta gerekçe midir? “Orta noktanın tanımı budur” gerekçe midir?
:::
