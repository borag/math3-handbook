---
title: Hikâyelerden sistemler
source: content/S14-linear-functions/06-two-conditions/04-tcs-stories.md
source_hash: "c95f2fde"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çiftlikte tavuklar ve tavşanlar var. Hepsinin toplam 12 kafası ve 34 bacağı var. Her türden kaç hayvan var? Her tavuğun bir kafası ve iki bacağı, her tavşanın bir kafası ve dört bacağı vardır. İki bilinmeyenle ilgili iki bilgi bir sistem verir. Bu kısımda hikâyeleri sistemlere dönüştüreceğiz, denklemleri çözmeden önce daha basit hâle getireceğiz ve cevabı hikâyede kontrol edeceğiz.

## Daha basit denklemler

Bacaklar $2x + 4y = 34$ denklemini verir. Bu denklemdeki bütün sayılar çifttir, bu yüzden denklemi 2'ye bölmek isteriz. Sıradaki önerme bunun çözümleri değiştirmediğini söyler.

::: proposition prop:tcs-multiply (Bir denklemi çarpmak)
$k$, $k \neq 0$ olan bir sayı olsun. Bir sistemin bir denkleminin iki tarafını da $k$ ile çarpın. Yeni sistemin çözümleri eskisinin çözümleriyle aynıdır.
:::

::: proof
Denklem $px + qy = r$ olsun, yeni denklem de $kpx + kqy = kr$ olsun. Diğer denklem değişmez. Bir $(x, y)$ ikilisinin $px + qy = r$ denklemini doğru yaptığını varsayalım. O zaman $k(px + qy) = kr$ olur, yani $kpx + kqy = kr$. Tersine, $kpx + kqy = kr$ olduğunu varsayalım. İki tarafı da $k$'ya böleriz. $k \neq 0$ olduğu için bunu yapabiliriz. Bu, $px + qy = r$ verir. Demek ki bir ikili, ancak ve ancak bir denklemin çözümüyse öbürünün de çözümüdür ve iki sistemin çözümleri aynıdır.
:::

Önerme, S11'deki denk denklemler kuralının bir sistemde kullanılmasıdır. Grafikler de aynı şeyi gösterir: $px + qy = r$ ve $kpx + kqy = kr$ denklemlerinin doğrusu aynıdır. $k = 0$ olursa kural bozulur, çünkü her denklem $0 = 0$ olur.

## Hikâyeden sisteme

İki bilinmeyenli bir hikâyeyi çözmek için dört adımı izleyin.

1. İki bilinmeyene birimleriyle birlikte ad verin.
2. Hikâyenin her bilgisi için bir denklem yazın.
3. Denklemleri daha basit hâle getirin ve sistemi bir tabloyla, bir grafikle ya da @prop:tcs-steps ile çözün.
4. Cevabı yalnızca denklemlerde değil, hikâyede de kontrol edin.

::: example ex:tcs-chickens (Tavuklar ve tavşanlar)
Bir çiftlikte tavuklar ve tavşanlar var. Toplam 12 kafa ve 34 bacak var. Her türden kaç hayvan olduğunu bulun.

Adım 1. $x$ tavuk sayısı, $y$ tavşan sayısı olsun.

Adım 2. Kafalar $x + y = 12$ verir. Bacaklar $2x + 4y = 34$ verir.

Adım 3. @prop:tcs-multiply izin verdiği için ikinci denklemi 2'ye bölün: $x + 2y = 17$. Sonra @prop:tcs-steps önermesini $a = 1$, $b = 2$, $c = 17$ ve $s = 12$ ile kullanın: $x = \frac{17 - 2 \times 12}{1 - 2} = \frac{-7}{-1} = 7$ ve $y = 12 - 7 = 5$. @fig:tcs-chickens iki doğruyu ve kesiştikleri noktayı gösteriyor.

Adım 4. Hikâyede kontrol edin: 7 tavuk ve 5 tavşanın $7 + 5 = 12$ kafası ve $7 \times 2 + 5 \times 4 = 14 + 20 = 34$ bacağı vardır. Çiftlikte 7 tavuk ve 5 tavşan var.
:::

::: figure fig:tcs-chickens {fig=s14-tcs-chickens width=0.55}
Kafalar $x + y = 12$ doğrusunu, bacaklar $x + 2y = 17$ doğrusunu verir. Doğrular $(7, 5)$ noktasında kesişir: 7 tavuk ve 5 tavşan.
:::

4\. adım denklemlerden fazlasını ister. Bir hikâyede bilinmeyenlerin çoğu zaman doğal sayı olması ya da negatif olmaması gerekir. Bir sistemin, hikâyenin izin vermediği bir çözümü olabilir.

::: example ex:tcs-impossible (Örnek olmayan bir durum: cevabı olmayan bir hikâye)
Bir çiftlikte tavuklar ve tavşanlar var. 10 kafa ve 25 bacak var. Sistem $x + y = 10$, $2x + 4y = 25$ olur. @prop:tcs-steps önermesine göre $x = \frac{25 - 40}{2 - 4} = \tfrac{15}{2}$ ve $y = \tfrac{5}{2}$ bulunur. Sistemin bir çözümü var ama hikâyenin yok: yarım tavuk olmaz. Her hayvanın bacak sayısı çifttir, bu yüzden 25 bacak olamaz.
:::

Bir hikâye iki farklı bilgi ister. Bir dikdörtgenin çevre uzunluğunun 30 m olduğunu ve çevre uzunluğunun yarısının 15 m olduğunu varsayalım. Genişlik $x$ m ve uzunluk $y$ m olsun. Bilgiler $2x + 2y = 30$ ve $x + y = 15$ denklemlerini verir. @prop:tcs-multiply önermesine göre bu iki denklemin çözümleri aynıdır, bu yüzden ikinci bilgi yeni bir şey söylemez. Sistemin sonsuz çoklukta çözümü vardır ve hikâye dikdörtgeni belirlemez.

::: pitfall pit:tcs-units (Bir hikâyede iki birim)
35 km'lik bir yolculuk 2 saat sürüyor: $x$ saat yürüyerek, saatte 5 km hızla; $y$ saat otobüsle, saatte 30 km hızla. Bao, süre için dakika cinsinden $x + y = 120$ ve saatle $5x + 30y = 35$ yazıyor. Onun iki denklemi aynı bilinmeyenler için farklı birimler kullanıyor, bu yüzden sistem yanlış. Saat cinsinden $x + y = 2$ olur ve @prop:tcs-steps $x = \frac{35 - 60}{5 - 30} = 1$ ve $y = 1$ verir. Her bilinmeyen için bir birim seçin ve onu her denklemde koruyun.
:::

::: check chk:tcs-stories
1. İki sayının toplamı 25 ve biri öbürünün 4 katı. Bir sistem yazın ve sayıları bulun.
2. Bir çiftlikte tavuklar ve inekler var. 5 kafa ve 16 bacak var. Her türden kaç hayvan var?
3. $3x + 6y = 21$ denklemini @prop:tcs-multiply ile daha basit hâle getirin. $(1, 3)$ iki biçimin de çözümü müdür?
4. Bir dükkân kalemleri tanesi 3'e, defterleri tanesi 5'e satıyor. Hoa 8 ürünü 30'a alıyor. Kaç kalem ve kaç defter alıyor?
:::
