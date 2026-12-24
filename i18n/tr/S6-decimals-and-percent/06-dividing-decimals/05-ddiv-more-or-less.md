---
title: Fazla mı, az mı? Tahmin edin ve kontrol edin
source: content/S6-decimals-and-percent/06-dividing-decimals/05-ddiv-more-or-less.md
source_hash: "efd73dc2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hesap makinesi hızlı böler. Ama yanlış bir tuşa basarsanız, yanlış cevabı da aynı hızla verir. Bu kısımda, bölmeden önce cevabın yaklaşık ne kadar büyük olacağını söylemeyi öğreneceksiniz.

## Cevap büyük mü, küçük mü?

@fig:ddiv-shrink içindeki resme bakın. Resim, 3'ün beş farklı sayıya bölünmesini gösteriyor.

::: figure fig:ddiv-shrink {fig=s6-ddiv-shrink width=0.85}
$3 \div 3$, $3 \div 1.5$, $3 \div 1$, $3 \div 0.5$ ve $3 \div 0.25$ işlemlerinin cevapları sütun olarak. Kesikli çizgi 3'tedir. Son iki çubuk 3'ten daha uzundur.
:::

3'ü 1'e böldüğümüzde cevap 3 olur. 1'den büyük bir sayıya böldüğümüzde cevap 3'ten küçük olur. 1'den küçük bir sayıya böldüğümüzde cevap 3'ten büyük olur.

::: proposition prop:ddiv-more-or-less (Fazla ya da az)
$a$ ve $b$, 0'dan büyük sayılar olsun.

- $b$ 1'den büyükse $a \div b$, $a$'dan küçüktür.
- $b$ 1 ise $a \div b$, $a$'ya eşittir.
- $b$ 1'den küçükse $a \div b$, $a$'dan büyüktür.
:::

::: proof (Neden işe yarar)
$q = a \div b$ olsun. O zaman $q \times b = a$ olur. $q$, $a$'dan küçük olmasaydı ve $b$ 1'den büyük olsaydı, $q \times b$ sayısı $a \times 1 = a$ sayısından büyük olurdu. Bu mümkün değildir, bu yüzden $q$, $a$'dan küçüktür. $b$'nin 1'den küçük olduğu durum, “büyük” ve “küçük” sözcüklerinin yerleri değiştirilerek aynı biçimde gösterilir. @fig:ddiv-shrink içinde, 1'den kısa olan $b$ uzunluğundaki bir sıçrama, 3'ün içine 3 kereden fazla sığar.
:::

## Önce tahmin edin

Bir bölmeyi tahmin etmek için sayıları kolay bölünen sayılara yuvarlayın. Sonra cevabınızı tahminle karşılaştırın.

::: example ex:ddiv-estimate (Bir bölümü tahmin edin)
$38.4 \div 7.8$ işleminin sonucunu tahmin edin. $40 \div 8 = 5$ olarak yuvarlayın. Kesin cevap $384 \div 78 = 4.923\ldots$ olur ve 5'e yakındır. 0.49 ya da 49 bulduysanız ondalık nokta yanlış yerdedir.
:::

::: example ex:ddiv-estimate-small (Küçük bir bölen)
$6.3 \div 0.29$ işleminin sonucunu tahmin edin. 0.29'u 0.3'e yuvarlayın. O zaman $6.3 \div 0.3 = 63 \div 3 = 21$ olur. Bölen 1'den küçüktür, bu yüzden cevap 6.3'ten büyüktür. Kesin cevap $630 \div 29$ işleminin sonucudur ve yaklaşık 21.7'dir.
:::

Bir bölmeyi her zaman bir çarpmayla da kontrol edin. $a \div b = q$ ise $q \times b$ sayısı $a$ olmalıdır.

::: pitfall pit:ddiv-wrong-question (Hangi bölme?)
Bir hikâye $a \div b$ işlemini de isteyebilir, $b \div a$ işlemini de. “1.5 L meyve suyu, 0.25 L'lik bardaklara” sorusu, 1.5'in içine kaç tane 0.25 sığdığını sorar, yani $1.5 \div 0.25 = 6$ olur. Bazı öğrenciler büyük sayıyı küçük sayıya bölmek istedikleri için $0.25 \div 1.5$ işlemini yapar. Şunu sorun: bir grup nedir ve neyi gruplara ayırıyoruz?
:::

## Oyun: Fazla mı, az mı?

İki oyunculu bir oyun. 12 kart yapın. Her karta $8 \div 0.5$ ya da $0.9 \div 3$ gibi ondalık gösterim içeren bir bölme yazın. @fig:ddiv-game-cards altı kartı gösteriyor.

::: figure fig:ddiv-game-cards {fig=s6-ddiv-game-cards width=1}
Oyun için altı kart. Boyalı kartlarda cevap ilk sayıdan büyüktür. Beyaz kartlarda cevap ilk sayıdan küçüktür ya da ona eşittir.
:::

1. Kartları yüzü aşağı bakacak biçimde bir deste yapın.
2. Sıra size gelince bir kart çekin. Cevap ilk sayıdan büyükse “fazla”, küçükse ya da eşitse “az” deyin. Nedenini söyleyin: “0.5, 1'den küçük, bu yüzden cevap fazla.”
3. Sonra cevabı bulun. Arkadaşınız cevabı bir çarpmayla kontrol eder.
4. “Fazla” ya da “az” kararını doğru nedenle söylerseniz 1 puan, doğru cevabı bulursanız 1 puan alırsınız.
5. Her oyuncu 6 tur oynadıktan sonra daha çok puan alan kazanır.

Oyunu zorlaştırmak için $1.2 \div 0.04$ gibi iki ondalık basamaklı bölenler kullanın.

::: check chk:ddiv-more-or-less
1. Her cevap için “12'den büyük” ya da “12'den küçük” deyin, sonra cevabı bulun: $12 \div 0.4$, $12 \div 1.5$, $12 \div 0.75$.
2. $47.6 \div 6.8$ işleminin sonucunu tahmin edin. Sonra kesin cevabı bulun.
3. 2.4 kg'lık bir un paketi 0.3 kg'lık torbaları dolduruyor. Bölmeyi yazın ve paketin kaç torbayı doldurduğunu bulun.
:::
