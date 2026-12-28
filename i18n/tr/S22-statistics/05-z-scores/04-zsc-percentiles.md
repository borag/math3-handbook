---
title: "Yüzdelikler"
source: content/S22-statistics/05-z-scores/04-zsc-percentiles.md
source_hash: "837c2e7e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sınav sonuçları çoğu zaman “Canan 90. yüzdelikte” biçiminde verilir. Bu, Canan'ın puanların yüzde kaçını aldığını değil, sınıfın yüzde kaçının Canan'ın altında olduğunu söyler. Bu kısımda bir liste için ve bir normal eğri için yüzdelikleri tanımlıyoruz. Normal eğri için yüzdelikleri, $\Phi$ tablosunu tersten kullanarak buluruz.

## Bir listenin yüzdelikleri

::: definition def:zsc-rank (Yüzdelik sıra)
Bir listede $x$ değerinin **yüzdelik sıra**sı, listedeki değerlerin $x$'ten küçük olanlarının yüzdesidir.
:::

::: definition def:zsc-percentile (Bir listenin yüzdeliği)
$0 < p < 100$ olsun. Değerlerin en az $\%p$'si $\le c$ ve en az $\%(100 - p)$'si $\ge c$ olacak biçimdeki bir $c$ sayısı, listenin $p$. **yüzdelik**lerinden biridir.
:::

::: example ex:zsc-ranks (Canan'ın sıraları)
@fig:zsc-opening içindeki matematik sınavında 20 puanın 16'sı 70'ten küçüktür. Bu yüzden Canan'ın matematikteki yüzdelik sırası $\frac{16}{20} = \%80$'dir, kısaca 80. İngilizcede 20 puanın 18'i 80'den küçüktür, bu yüzden yüzdelik sıra 90'dır. Sıralar, @ex:zsc-lan örneğindeki z puanlarıyla uyuşur: İngilizce sonucu daha iyidir.
:::

::: example ex:zsc-height-percentiles (20 boyun yüzdelikleri)
@ex:nor-heights örneğindeki 20 boy, sıralı olarak 156, 160, 162, 164, 165, 166, 167, 168, 169, 170, 170, 171, 172, 173, 174, 176, 178, 180, 184, 185 cm'dir.

90\. yüzdelik için en az 18 değer $\le c$ ve en az 2 değer $\ge c$ olmalıdır. 180 ile 184 arasındaki her $c$ sayısı (180 ve 184 dâhil) uygundur, başka hiçbir sayı uygun değildir. 50. yüzdelik için en az 10 değer $\le c$ ve en az 10 değer $\ge c$ olmalıdır. Yalnızca $c = 170$ uygundur ve 170 ortancadır.

S13'teki çeyrekler $Q_1 = 165.5$ ve $Q_3 = 175$'tir. Beş değer $\le 165.5$, on beş değer $\ge 165.5$ olduğundan $Q_1$ bir 25. yüzdeliktir. Aynı biçimde $Q_3$ bir 75. yüzdeliktir.
:::

Örneğin gösterdiği gibi, kısa bir listenin birçok $p$. yüzdeliği olabilir. Kitaplar ve bilgisayarlar bunlardan birini seçmek için farklı kurallar kullanır, bu yüzden cevapları biraz farklı olabilir. Uzun bir listede farklar küçüktür.

Bir liste normale yakınsa, normal eğri yüzdelik sıraları da tahmin eder. $x$'in sırası yaklaşık $100\,\Phi(z)$'dir. Burada $z$, $x$'in z puanıdır (@prop:zsc-areas).

::: example ex:zsc-rank-normal (Eğriden bir sıra)
@ex:zsc-height-percentiles örneğindeki 20 boyda 15 değer 176 cm'den küçüktür, bu yüzden 176'nın yüzdelik sırası 75'tir. Normal eğri bir tahmin verir. z puanı $\frac{176 - 170.5}{7.41} = 0.74$'tür. Tablo $\Phi(0.7) = 0.7580$ ve $\Phi(0.8) = 0.7881$ verir, bu yüzden $\Phi(0.74) \approx 0.7580 + 0.4 \cdot 0.0301 = 0.770$ olur. Tahmin 77'dir ve gerçek sıra olan 75'e yakındır.
:::

::: pitfall pit:zsc-rank-percent (Sıra, puan değildir)
80 yüzdelik sırası, Canan'ın puanların %80'ini aldığını söylemez. Canan matematikte 100 puanın 70'ini almıştır ve sınıfın %80'i daha azını almıştır. Puanların yüzdesi ile sınıfın yüzdesi farklı şeylerdir.
:::

## Bir normal eğrinin yüzdelikleri

::: definition def:zsc-normal-percentile (Bir normal eğrinin yüzdeliği)
$0 < p < 100$ olsun. Bir normal eğrinin altında $c$'nin solunda kalan alan $\frac{p}{100}$ ise $c$ sayısı bu **normal eğrinin yüzdeliği**dir, yani eğrinin $p$. yüzdeliğidir.
:::

Bunu bulmak için $\Phi$ tablosunu tersten kullanın: tablonun içinde $\frac{p}{100}$ alanını arayın ve yanındaki $z$ değerini okuyun.

::: example ex:zsc-ninety (Standart eğrinin 90. yüzdeliği)
$\Phi(z) = 0.90$ olan $z$ değerini bulun. Tabloda $\Phi(1.2) = 0.8849$ ve $\Phi(1.3) = 0.9032$'dir. 0.90 sayısı bu ikisinin arasındadır ve yolun $\frac{0.90 - 0.8849}{0.9032 - 0.8849} = 0.83$ kadarındadır. Bu yüzden $z$ yaklaşık $1.2 + 0.083 = 1.28$'dir (@fig:zsc-backwards). Bir bilgisayar 1.2816 verir.
:::

::: figure fig:zsc-backwards {fig=s22-zsc-backwards width=0.9}
Tablonun tersten kullanımı. $z = 1.28$'in solundaki alan 0.90'dır, bu yüzden 1.28, standart normal eğrinin 90. yüzdeliğidir.
:::

Standart normal eğrinin $p$. yüzdeliğine $z_p$ deyin, öyle ki $\Phi(z_p) = \frac{p}{100}$ olsun. En çok kullandığımız değerler aşağıdadır.

| $p$ | 50 | 75 | 80 | 90 | 95 | 97.5 | 99 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $z_p$ | 0 | 0.674 | 0.842 | 1.282 | 1.645 | 1.960 | 2.326 |

::: proposition prop:zsc-normal-percentile (Herhangi bir normal eğrinin yüzdelikleri)
$0 < p < 100$ olsun ve $z_p$, $\Phi(z_p) = \frac{p}{100}$ koşulunu sağlasın. O zaman:

1. $\mu + z_p \sigma$, ortalaması $\mu$ ve standart sapması $\sigma$ olan normal eğrinin $p$. yüzdeliğidir ve solunda $\frac{p}{100}$ alanı bulunan başka hiçbir sayı yoktur;
2. $z_{100 - p} = -z_p$.
:::

::: proof
1. $c = \mu + z_p \sigma$ sayısının z puanı $z_p$'dir. @prop:zsc-areas gereğince $c$'nin solundaki alan $\Phi(z_p) = \frac{p}{100}$'dür. $c' > c$ olsun. $c'$ sayısının solundaki alan, $c$'nin solundaki alan ile $c$ ve $c'$ arasındaki alanın toplamıdır. Her $t$ için $e^t > 0$ olduğundan eğri eksenin üstündedir. Bu yüzden $c$ ile $c'$ arasındaki alan pozitiftir ve $c'$ sayısının solundaki alan $\frac{p}{100}$'den fazladır. Aynı biçimde, her $c' < c$ için solundaki alan daha azdır.

2. @prop:nor-rules gereğince $\Phi(-z_p) = 1 - \Phi(z_p) = 1 - \frac{p}{100} = \frac{100 - p}{100}$'dür. $\mu = 0$ ve $\sigma = 1$ ile 1. madde gereğince solunda bu alan bulunan tek sayı $z_{100 - p}$'dir. Demek ki $z_{100 - p} = -z_p$.
:::

::: example ex:zsc-tall (En uzun onda bir)
@ex:zsc-heights örneğindeki boylar için, ortalama 158 cm ve standart sapma 6 cm iken, en uzun %10'a giren bir kadın ne kadar uzundur? 90. yüzdelik $158 + 1.282 \cdot 6 = 165.7$ cm'dir. Yani en uzun %10, yaklaşık 165.7 cm'den uzundur.
:::

## Bir normal eğrinin çeyrekleri

Bir normal eğrinin 25. ve 75. yüzdelikleri onun çeyrekleridir. Tablo ve @prop:zsc-normal-percentile gereğince bunlar $\mu - 0.674\sigma$ ve $\mu + 0.674\sigma$'dır. Ortanca $\mu$ ile birlikte alanı 0.25'lik dört parçaya ayırırlar (@fig:zsc-quartiles).

::: proposition prop:zsc-normal-box (Bir normal eğrinin kutu grafiği)
Standart sapması $\sigma$ olan bir normal eğri için:

1. çeyrekler açıklığı, üç ondalık basamağa kadar $1.349\sigma$'dır;
2. S13'teki $1.5 \times \text{çeyrekler açıklığı}$ kuralının sınırları $\mu \pm 2.698\sigma$ noktalarındadır ve bunların dışında kalan alan 0.0070'tir.
:::

::: proof
1. Daha hassas $z_{75} = 0.6745$ değeriyle çeyrekler açıklığı $(\mu + 0.6745\sigma) - (\mu - 0.6745\sigma) = 1.349\sigma$'dır.

2. Üst sınır $Q_3 + 1.5 \cdot \text{çeyrekler açıklığı} = \mu + (0.6745 + 1.5 \cdot 1.349)\sigma = \mu + 2.698\sigma$'dır ve alt sınır aynı biçimde $\mu - 2.698\sigma$'dır. @prop:nor-rules gereğince iki sınırın da dışında kalan alan $2\big(1 - \Phi(2.698)\big)$'dir. Bir bilgisayar $\Phi(2.698) = 0.9965$ verir, bu yüzden alan 0.0070'tir.
:::

::: figure fig:zsc-quartiles {fig=s22-zsc-quartiles width=0.95}
$\mu \pm 0.674\sigma$ çeyrekleri ve $\mu$ ortancası, bir normal eğrinin altındaki alanı 0.25'lik dört parçaya ayırır. Aşağıda eğrinin kutu grafiği vardır; $\mu \pm 2.698\sigma$ sınırları kesikli çizgilerle işaretlenmiştir.
:::

Böylece S13'teki kural, büyük bir normal listenin 1000 değerinden yaklaşık 7'sini aykırı değer olarak işaretler. 20 değerli normal bir listede bu kurala göre bir aykırı değer nadirdir. Birkaç aykırı değeri olan bir liste büyük olasılıkla normal değildir.

::: check chk:zsc-percentiles
Büyük bir sınavdaki puanlar, ortalaması 500 ve standart sapması 100 olan bir normal eğriyi izliyor (örnek veri). (a) 95. ve 5. yüzdelikleri bulun. (b) Çeyrekleri ve çeyrekler açıklığını bulun.
:::
