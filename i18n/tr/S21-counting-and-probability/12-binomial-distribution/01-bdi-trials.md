---
title: "İki sonuçlu denemeler"
source: content/S21-counting-and-probability/12-binomial-distribution/01-bdi-trials.md
source_hash: "447f18db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir madenî para atın ve tura gelip gelmediğini sorun. Bir zar atın ve altı gelip gelmediğini sorun. Bir fabrikadan çıkan bir ampulü kontrol edin ve çalışıp çalışmadığını sorun. Bu deneylerin her birinin pek çok ayrıntısı vardır ama biz yalnızca cevabı evet ya da hayır olan tek bir soruya bakarız. Bu kısım böyle bir deneye bir ad verir, onu tekrarlar ve cevapların her dizisinin olasılığını bulur.

## Bernoulli denemeleri

::: definition def:bdi-trial (Bernoulli denemesi) {lean="none: the school name for one draw from PMF.bernoulli; Mathlib has the distribution, not a separate notion of a trial"}
İki sonucu olan, bu sonuçlara başarı ve başarısızlık denen bir deneye **Bernoulli denemesi** denir. Başarının olasılığı $0 \le p \le 1$ olan bir $p$ sayısıdır ve başarısızlığın olasılığı $q = 1 - p$'dir.
:::

Başarı ve başarısızlık sözcükleri yalnızca birer addır. Ampullerin kontrolünde bozuk bir ampul başarı olabilir, çünkü saydığımız sonuç odur. Bir madenî para ve tura sonucu için $p = \frac{1}{2}$'dir. Bir zar ve altı sonucu için $p = \frac{1}{6}$ ve $q = \frac{5}{6}$ olur. Açılış sorusundaki oyuncu için $p = 0.7$ ve $q = 0.3$'tür.

Bir Bernoulli denemesini $n$ kez tekrarlarız ve tekrarlardan üç şey isteriz:

1. $n$ deneme sayısı başlamadan önce belirlenmiştir;
2. her denemenin başarı olasılığı aynı $p$'dir;
3. denemeler bağımsızdır: bir denemenin sonucu, diğerlerinin sonuçlarının olasılıklarını değiştirmez.

Bölüm 9'da [[independent-trials|bağımsız denemeler]], her sonuç dizisinin olasılığının tek tek sonuçların olasılıklarının çarpımı olduğu denemelerdir. Bu üç özelliği taşıyan denemelere, 1713 tarihli kitabında onları inceleyen Jacob Bernoulli'nin adıyla Bernoulli denemeleri denir [@bernoulli1713]. $n$ denemenin bir sonucu, her başarı için bir $1$ ve her başarısızlık için bir $0$ içeren $1001$ gibi bir dizidir. Çarpma yoluyla sayma ilkesine göre böyle $2^n$ dizi vardır.

::: example ex:bdi-which (Bernoulli denemesi olanlar ve olmayanlar)
(a) On madenî para atılıyor ve tura başarı sayılıyor. Bunlar $p = \frac{1}{2}$ olan 10 Bernoulli denemesidir.

(b) Bir desteden üç kart çekiliyor ve her kart geri konup deste karıştırıldıktan sonra bir sonraki kart çekiliyor. Kupa başarı sayılıyor. Bunlar $p = \frac{1}{4}$ olan 3 Bernoulli denemesidir.

(c) Üç kart geri konmadan çekiliyor. Şimdi denemeler bağımsız değildir. İlk kart kupaysa ikinci kartın kupa olma olasılığı $\frac{13}{51}$ değil, $\frac{12}{51}$'dir.

(d) İlk altı gelene kadar bir zar atılıyor. Burada deneme sayısı belirli değildir, bu yüzden bunlar belirli bir $n$ için $n$ Bernoulli denemesi değildir.
:::

## Tek bir dizinin olasılığı

::: theorem thm:bdi-sequence (Tek bir sonuç dizisi)
Başarı olasılığı $p$ olan $n$ Bernoulli denemesinde, $k$ başarı ve $n - k$ başarısızlık içeren her sonuç dizisinin olasılığı şudur:
$$ p^k q^{n-k}, \qquad q = 1 - p. $$
:::

::: proof
Denemeler bağımsızdır, bu yüzden dizinin olasılığı, $n$ sonucunun olasılıklarının çarpımıdır. Çarpımda her $1$ için bir $p$ çarpanı ve her $0$ için bir $q$ çarpanı vardır. Böylece çarpanların sırası ne olursa olsun çarpım $p^k q^{n-k}$ olur.
:::

Olasılık yalnızca başarıların sayısına bağlıdır, yerlerine bağlı değildir. $k$ başarı içeren her dizinin olasılığı aynıdır.

::: example ex:bdi-sequence (Dört atışta iki altı)
Bir zarı 4 kez atın ve altıyı başarı sayın. $1001$ dizisi “altı, altı değil, altı değil, altı” sonucudur. Olasılığı şudur:
$$ \frac{1}{6} \cdot \frac{5}{6} \cdot \frac{5}{6} \cdot \frac{1}{6} = \left(\frac{1}{6}\right)^2 \left(\frac{5}{6}\right)^2 = \frac{25}{1296}. $$
$1100$ ve $0101$ dizilerinin olasılığı da aynıdır: $\frac{25}{1296}$.
:::

::: example ex:bdi-all (Hepsi ve hiçbiri)
Açılış sorusundaki oyuncu 10 serbest atışın hepsini $0.7^{10} \approx 0.028$ olasılıkla sayıya çevirir. On atışın hepsini $0.3^{10} \approx 0.000006$ olasılıkla kaçırır. Tümleyen kuralına göre en az bir atışı $1 - 0.3^{10} \approx 0.999994$ olasılıkla sayıya çevirir.
:::

::: pitfall pit:bdi-not-back (Torbayı değiştiren çekilişler)
Bir torbadan çekilişler, ancak her bilye bir sonraki çekilişten önce geri konursa Bernoulli denemeleridir. Bilye geri konmazsa başarı olasılığı çekilişten çekilişe değişir, @ex:bdi-which örneğinin (c) maddesinde olduğu gibi. Büyük bir evren ve küçük bir örneklem için değişim küçüktür. Bir ülkede 1000 kişiyle yapılan anketler buna dayanır. Ama küçük bir torba için değişim önemlidir.
:::

::: check chk:bdi-trials
1. Hangileri Bernoulli denemeleridir? (a) Büyük bir kentten rastgele seçilen 20 kişiye solak olup olmadıkları soruluyor. (b) İki zar 5 kez atılıyor ve iki zarın aynı sayıyı göstermesi başarı sayılıyor. (c) Bir desteden 4 as tek tek alınıyor ve kupa asının gelmesi başarı sayılıyor.
2. Bir madenî para 6 kez atılıyor. $TTYTYY$ dizisinin ve $TTTTTT$ dizisinin olasılığını bulun.
3. Bir zar 3 kez atılıyor. İlk iki atışın altı, üçüncü atışın altı olmama olasılığını bulun.
4. $p = 0.2$ olan 5 Bernoulli denemesinde $10100$ dizisinin olasılığını bulun. Kaç dizinin olasılığı aynıdır?
:::
