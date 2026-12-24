---
title: Cevap mantıklı mı?
source: content/S2-adding-and-subtracting/07-check-and-estimate/05-sensible-answers.md
source_hash: "aff74462"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı kontroller o kadar hızlıdır ki her seferinde yapabilirsiniz. Cevaba bakar ve şunu sorarsınız: bu mantıklı mı? İşte üç hızlı kontrol.

## Son rakamı kontrol edin

Kim $47 + 26$ işlemini yapıyor ve 63 buluyor. Birliklere bakın: $7 + 6 = 13$. Demek ki toplam 3 ile bitmelidir. Kim'in cevabı 3 ile bitiyor, bu yüzden bu kontrolü geçiyor. Ama son rakam her şeyi anlatmaz, bu yüzden aşağıda ikinci bir kontrol yapıyoruz.

::: proposition prop:est-last-digit (Son rakam)
Bir toplamın birler basamağı yalnızca sayıların birler basamaklarından gelir. İki birler basamağını toplayın. Bu küçük toplamın birler basamağı, büyük toplamın birler basamağıdır.
:::

::: proof (Neden işe yarar)
Alt alta toplarken önce birlikleri toplarsınız ve bu toplamın birler basamağını yazarsınız. Elde onluklara gider, hiçbir zaman birliklere geri dönmez. Sayıların onlukları ve yüzlükleri birler sütununu değiştirmez.
:::

Aynı kontrol bir fark için de işe yarar. $52 - 17$ işleminde cevabın birler basamağı, $12 - 7 = 5$ işleminin birler basamağı olmalıdır. Yani $52 - 17$ işleminin cevabı 5 ile biter. Eren'in cevabı olan 45, 5 ile bitiyor ve kontrolü geçiyor. Ama 45 yanlıştı (@ex:est-find-mistake). Son rakam kontrolü bazı hataları yakalayabilir, hepsini değil.

## Büyüklüğü kontrol edin

Şimdi $47 + 26$ toplamını tahmin edin: $50 + 30 = 80$. Kim'in cevabı olan 63, 80'den çok uzak. Bu bir hata işaretidir. Kim yeniden bakıyor: eldeyi unutmuş. Birlikler: $7 + 6 = 13$, 3 yazın, 1 elde var. Onluklar: $1 + 4 + 2 = 7$. Toplam 73'tür. 3 ile bitiyor ve 80'e yakın. Şimdi iki kontrol de geçiyor.

Büyüklüğü hiç tahmin yapmadan da kontrol edebilirsiniz. İki sayıyı topladığınızda toplam her birinden büyüktür. Bir sayıdan çıkardığınızda cevap, başladığınız sayıdan küçüktür. Eren'in $286 + 315$ için bulduğu 5911 cevabı (bu bölümün başındaki hikâyede) 1000'den büyük. Oysa iki sayı da 400'den küçük, bu yüzden toplam 800'den küçüktür. Cevabı doğru olamaz.

::: example ex:est-catch (Hangi cevaplar mantıklı?)
Üç çocuk toplama yapıyor. Ayşe $58 + 34 = 72$ yazıyor. Son rakam kontrolü: $8 + 4 = 12$, yani toplam 2 ile bitmeli. Bu kontrol geçiyor. Tahmin: $60 + 30 = 90$. 72, 90'dan 18 uzakta. Ama en yakın onluklardan yapılan bir tahmin toplamdan en çok 10 uzaktadır (@prop:est-near). Yani 72 doğru olamaz. Toplam 92'dir. Tom $305 + 190 = 495$ yazıyor. 5 ile bitiyor ve $300 + 200 = 500$ yakın. İki kontrol de geçiyor ve 495 doğrudur. Mai $640 - 270 = 470$ yazıyor. Çıkarmak daha küçük bir sayı verir ve 470, 640'tan küçüktür. Ama $640 - 270$ yaklaşık $600 - 300 = 300$ eder ve 470 bundan çok uzaktır. Cevap 370'tir.
:::

::: pitfall pit:est-checks-pass (Geçen bir kontrol cevabı ispatlamaz)
Hızlı bir kontrol başarısız olursa bir hata vardır. Geçerse cevap yine de yanlış olabilir, Eren'in 45'inde olduğu gibi. Emin olmak için ters işlemi yapın (@sec:undo-to-check). Hızlı kontroller, kolayca görülen hataları bulmanıza yardım eder.
:::

## Oyun: Hızlı tahmin

Bu oyun iki ya da daha fazla oyuncu içindir. 1'den 9'a kadar rakamların yazılı olduğu kartlar kullanın. Dört kart çevirin ve ikişer basamaklı iki sayı yapın. Her oyuncu toplam için bir tahmin söyler ve süre kısadır: beşe kadar sayın. Sonra bütün oyuncular toplamı birlikte hesaplar. Tahmini en yakın olan oyuncu bir puan alır.

@fig:est-game içinde kartlar $46 + 38$ işlemini oluşturuyor. Canan 80, Eren 90 diyor. Toplam 84'tür. Canan 4, Eren 6 uzakta, bu yüzden puanı Canan alır. Yeniden oynayın ve bu kez sayıları birbirinden çıkarın.

::: figure fig:est-game {fig=s2-est-game width=0.9}
Hızlı tahmin oyunu. (a) Kartlar $46 + 38$ işlemini oluşturuyor. (b) Canan 80, Eren 90 diyor. Toplam 84 olduğu için Canan daha yakın.
:::

::: check chk:est-sense
1. $268 + 357$ toplamının son rakamı nedir? Bütün toplamı bulmayın.
2. Eren $72 + 19 = 101$ diyor. Son rakam kontrolü geçiyor. 101'in mantıklı olup olmadığını söylemek için en yakın onluklardan yapılan bir tahmin kullanın.
3. Kim $500 - 123 = 623$ diyor. Hiç işlem yapmadan bunun yanlış olduğunu nasıl anlarsınız?
:::
