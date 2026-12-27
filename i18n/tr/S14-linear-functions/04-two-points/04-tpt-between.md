---
title: İki nokta arasında ve ötesinde
source: content/S14-linear-functions/04-two-points/04-tpt-between.md
source_hash: "3ee9ef41"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai, bir fen projesi için bir fasulye fidesinin boyunu ölçüyor. 4. günde fide 12 cm, 8. günde 20 cm boyunda. 5. günde hasta olduğu için ölçüm yapmadı. 5. gün için hangi boyu yazmalı? Gerçek boyu bilemez. Ama iyi bir tahmin yapabilir: fidenin iki ölçüm arasında sabit bir hızla büyüdüğünü varsayar. O zaman 4., 5. ve 8. günlerin noktaları aynı doğru üzerinde olur ve bilinen iki noktadan geçen doğru eksik değeri verir. Bu kısımda bu türden tahminleri inceliyoruz.

## İki değerin arasını okumak

::: definition def:tpt-interpolation (Doğrusal interpolasyon) {lean="none: the school name for the value at x of the line through two known points, used as an estimate; it is the affine combination of the two values with the weights of x between x1 and x2"}
$(x_1, y_1)$ ve $(x_2, y_2)$, $x_1 < x_2$ olacak şekilde bilinen iki nokta olsun ve $x$, $x_1$ ile $x_2$ arasında bir sayı olsun. **Doğrusal interpolasyon**, $x$ noktasındaki değeri, bilinen iki noktadan geçen doğrunun $x$ noktasındaki değeriyle tahmin eder.
:::

“İnter” Latincede “arasında” demektir. Doğrusal interpolasyon bir tahmin verir, bir gerçek vermez. Hikâye doğrusal olduğunda tam sonucu verir. Hikâye iki nokta arasında doğrusala yakın olduğunda ise sonuca yakındır.

::: example ex:tpt-plant (Eksik gün)
Mai'nin fidesinin 5. gündeki boyunu tahmin edin. @fig:tpt-between iki ölçümü ve doğruyu gösteriyor.

Adım 1. Bilinen noktalar $(4, 12)$ ve $(8, 20)$'dir.

Adım 2. Eğim $\frac{20 - 12}{8 - 4} = \frac{8}{4} = 2$'dir. Fide her gün 2 cm büyümüştür.

Adım 3. 4. günden 5. güne 1 gün vardır, bu yüzden boy $2 \times 1 = 2$ cm artar.

Adım 4. 5. gün için tahmin $12 + 2 = 14$ cm'dir.
:::

::: figure fig:tpt-between {fig=s14-tpt-between width=0.6}
Mai'nin iki ölçümü, 4. günde 12 cm ve 8. günde 20 cm, ve bunlardan geçen doğru. 5. gün için tahmin, doğrunun 5. gündeki yüksekliğidir, yani 14 cm. Doğrunun iki ölçüm arasındaki parçası kesiksiz çizgiyle, kalanı kesikli çizgiyle gösterilmiştir.
:::

Adım 3'te bilinen $(4, 12)$ noktasından eğimle yürüdük. Bu, Kısım 1'deki nokta-eğim biçiminin sözcüklerle anlatılmasıdır: $y - 12 = 2(x - 4)$, bu yüzden $x = 5$ için $y = 12 + 2 \times 1 = 14$ buluruz.

## Yolun payı

Tahmini görmenin ikinci bir yolu vardır. 5. gün, 4. günden 8. güne kadar olan 4 günün 1 günüdür. Yani yolun $\tfrac{1}{4}$ kadarıdır. Boy toplamda 8 cm artmıştır ve bunun $\tfrac{1}{4}$ kadarı 2 cm'dir. Böylece tahmin yine $12 + 2 = 14$ cm olur. Sıradaki önerme bunun her zaman işe yaradığını söyler.

::: proposition prop:tpt-share (Yolun payı)
$(x_1, y_1)$ ve $(x_2, y_2)$, $x_1 \neq x_2$ olan iki nokta olsun ve $x$ herhangi bir sayı olsun. Şunu alın:
$$t = \frac{x - x_1}{x_2 - x_1}.$$
O zaman iki noktadan geçen doğrunun $x$ noktasındaki değeri $y_1 + t \times (y_2 - y_1)$'dir.
:::

::: proof
@thm:tpt-two-points gereği doğrunun eğimi $m = \frac{y_2 - y_1}{x_2 - x_1}$'dir ve doğru $(x_1, y_1)$ noktasından geçer. @thm:tpt-point-slope gereği doğrunun $x$ noktasındaki değeri şudur:
$$y = y_1 + m(x - x_1) = y_1 + \frac{y_2 - y_1}{x_2 - x_1} \times (x - x_1) = y_1 + \frac{x - x_1}{x_2 - x_1} \times (y_2 - y_1) = y_1 + t \times (y_2 - y_1).$$
:::

$t$ sayısı, $x$'in $x_1$'den $x_2$'ye giden yolda ne kadar ilerlediğini söyler. $x_1$'de 0, $x_2$'de 1'dir ve bu ikisinin arasındaki $x$ için 0 ile 1 arasındadır. Buradan hemen iki sonuç çıkar.

::: proposition prop:tpt-middle (Orta nokta ve değer aralığı)
$x_1 < x_2$ olsun ve $y$, $(x_1, y_1)$ ile $(x_2, y_2)$ noktalarından geçen doğrunun $x$ noktasındaki değeri olsun.

1. Orta noktada, yani $x = \frac{x_1 + x_2}{2}$ için, değer $\frac{y_1 + y_2}{2}$ aritmetik ortalamasıdır.
2. $x_1$ ile $x_2$ arasındaki $x$ için $y$ değeri $y_1$ ile $y_2$ arasındadır.
:::

::: proof
1. Orta noktada $x - x_1 = \frac{x_2 - x_1}{2}$ olur, bu yüzden $t = \tfrac{1}{2}$'dir. @prop:tpt-share gereği $y = y_1 + \tfrac{1}{2}(y_2 - y_1) = \tfrac{1}{2}y_1 + \tfrac{1}{2}y_2 = \frac{y_1 + y_2}{2}$ olur.

2. $x_1 \leq x \leq x_2$ için $0 \leq x - x_1 \leq x_2 - x_1$ olur ve dolayısıyla $0 \leq t \leq 1$'dir. Yani $y - y_1 = t \times (y_2 - y_1)$, bütün değişim $y_2 - y_1$'in aynı işaretli bir parçasıdır. $y_2 \geq y_1$ ise $0 \leq y - y_1 \leq y_2 - y_1$ olur, bu yüzden $y_1 \leq y \leq y_2$'dir. $y_2 < y_1$ ise aynı adımlar, eşitsizliklerin yönü değiştirilerek $y_2 \leq y \leq y_1$ verir.
:::

İkinci madde, doğrusal interpolasyonla yapılan bir tahminin bilinen iki değerin aralığından asla çıkmadığını söyler. Bu iyi bir kontroldür. 5. gün için tahmininiz 8. günün 20 cm'sinden büyük olan 25 cm olsaydı, bir hata yaptığınızı bilirdiniz.

## Hikâye doğrusal olmadığında

Doğrusal interpolasyon, iki nokta arasında değişim oranının sabit olduğunu varsayar. Bu oran değiştiğinde tahmin yalnızca bir tahmindir.

::: example ex:tpt-square (Örnek olmayan bir durum)
Kenarı 2 cm olan bir karenin alanı 4 santimetrekare, kenarı 4 cm olan bir karenin alanı 16 santimetrekaredir. Doğrusal interpolasyon, @prop:tpt-middle gereği, kenarı 3 cm olan karenin alanını $\frac{4 + 16}{2} = 10$ santimetrekare olarak tahmin eder. Gerçek alan $3 \times 3 = 9$ santimetrekaredir. Alan, kenarın doğrusal bir fonksiyonu değildir, bu yüzden tahmin 1 kadar şaşar. Tahmin yine de doğru aralıktadır, 4 ile 16 arasındadır.
:::

## İki noktanın ötesinde

İki noktadan geçen doğru her iki yönde sonsuza gider. Bu yüzden onu bilinen iki noktanın dışında da kullanabiliriz. Buna ekstrapolasyon denir. Adı, “dışında” anlamına gelen Latince “extra” sözcüğünden gelir. İnterpolasyondan çok daha risklidir.

::: example ex:tpt-child (Sonsuza dek büyüyen çocuk)
Bir çocuk 2 yaşında 86 cm, 6 yaşında 114 cm boyundadır. $(2, 86)$ ve $(6, 114)$ noktalarından geçen doğrunun eğimi yılda $\frac{28}{4} = 7$ cm'dir. 8 yaşı için $114 + 7 \times 2 = 128$ cm verir, bu makul bir tahmindir. 30 yaşı için $86 + 7 \times 28 = 282$ cm verir. @fig:tpt-beyond bu doğruyu gösteriyor. Hiçbir insan 282 cm boyunda değildir. Çocuklar önce hızlı, sonra yavaş büyür, sonra büyümeyi bırakır. Yılda 7 cm'lik hız yalnızca birkaç yıl için geçerlidir.
:::

::: figure fig:tpt-beyond {fig=s14-tpt-beyond width=0.7}
2 yaşında 86 cm ve 6 yaşında 114 cm boylarından geçen doğru. İki ölçümün yakınında makul tahminler verir. Onların çok ötesinde 30 yaşı için imkânsız olan 282 cm verir. Bir insanın gerçek büyümesi, noktalı çizgiyle gösterilen yaklaşık 170 cm düzeyinde durur.
:::

::: pitfall pit:tpt-far (Verinin çok dışında)
Minh iki bilgiden bir doğru geçirir ve onu bu bilgilerin çok dışında kullanır. Doğrunun kendisinde hata yoktur ama hikâyedeki değişim oranı, iki bilginin dışında farklı olabilir. Kısım 3'teki yay ağır bir yük altında kopar ve bir çocuk büyümeyi bırakır. Verinizin dışındaki bir tahmine güvenmeden önce, sabit değişim oranının orada hâlâ anlamlı olup olmadığını sorun. Verinin içinde doğrusal interpolasyon genellikle güvenlidir. Çok dışında saçma olabilir.
:::

::: check chk:tpt-between
1. Bir arabada yolculuğun 100. kilometresinde 40 litre, 250. kilometresinde 25 litre yakıt var. 160. kilometredeki yakıtı tahmin edin.
2. $(2, 7)$ ve $(8, 1)$ noktalarından geçen doğrunun $x = 5$ noktasındaki değerini yolun payıyla bulun.
3. Bir kasabada 2000 yılında 4000 kişi, 2010 yılında 5000 kişi vardı. 2005 yılındaki sayıyı tahmin edin. Tahmininiz bir gerçek midir?
4. Soru 3'teki doğruyla 2200 yılındaki sayıyı tahmin edin. Bu tahmin neden şüphelidir?
:::
