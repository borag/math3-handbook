---
title: "Hızdan alınan yol"
source: content/S24-precalculus/10-area-rectangles/04-are-distance.md
source_hash: "d7207737"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir arabanın hız göstergesi her an sürati gösterir, yol sayacı da alınan yolu toplar. Sayaç, süratlerden yolu nasıl bilir? S9'da, sabit $v$ süratiyle $t$ süre giden bir cismin $vt$ kadar yol aldığını gördük. Süratin zamana göre grafiğinde $vt$, yüksekliği $v$ ve genişliği $t$ olan bir dikdörtgenin alanıdır. Bu kısım, sürat değiştiğinde de aynısının geçerli olduğunu gösterir: alınan yol, sürat grafiğinin altındaki alandır.

## Sabit parçalar

Gerçek bir sürat sıçramaz. Sürekli değişir. Ama kısa bir zaman aralığında az değişir ve o aralıkta hemen hemen sabittir. Sürat, $\Delta t$ süresi boyunca en az $m$ ve en çok $M$ ise, alınan yol $m\,\Delta t$ ile $M\,\Delta t$ arasındadır. Hareket hakkında kullandığımız tek bilgi budur.

::: example ex:are-car (Hızlanan bir araba)
Bir araba durgun hâlden harekete geçiyor ve bir yolcu her 10 saniyede bir hız göstergesini okuyor:

| $t$ (s) | 0 | 10 | 20 | 30 | 40 | 50 | 60 |
|---|---:|---:|---:|---:|---:|---:|---:|
| $v$ (m/s) | 0 | 8 | 14 | 19 | 23 | 26 | 28 |

Sürat sürekli arttığı için her 10 saniyelik aralıkta sürat, iki uçtaki okumaların arasındadır. Bu yüzden ilk dakikada alınan yol, sol ve sağ toplamların arasındadır:
$$ L_6 = 10(0 + 8 + 14 + 19 + 23 + 26) = 900, \qquad R_6 = 10(8 + 14 + 19 + 23 + 26 + 28) = 1180. $$
$T_6 = \frac{900 + 1180}{2} = 1040$ yamuk toplamı daha iyi bir tahmindir: araba yaklaşık bir kilometre yol aldı. $R_6 - L_6 = 10 \cdot 28 = 280$ farkı, @fig:are-slivers içindeki tek sütundur. Farkı daraltmak için yolcunun hız göstergesini daha sık okuması gerekir.
:::

Örnekteki akıl yürütme, @prop:are-between ispatının alan yerine hareketle söylenmiş hâlidir. Genel kuralı verir.

::: proposition prop:are-distance (Yol, sürat grafiğinin altındaki alandır)
Bir cisim bir doğru üzerinde, $[a, b]$ zaman aralığında artan ya da azalan bir $v(t) \ge 0$ süratiyle hareket etsin. O hâlde cismin $a$ anından $b$ anına kadar aldığı yol, her $n$ için $v$'nin sol ve sağ toplamlarının arasındadır. Yani yol, $v$ grafiğinin altında $a$ ile $b$ arasında kalan alana eşittir.
:::

::: proof
$v$ artan olsun ve $[a, b]$ aralığını uzunluğu $\Delta t$ olan $n$ aralığa bölelim. $k$. aralıkta sürat $v(t_{k-1})$ ile $v(t_k)$ arasındadır, bu yüzden o aralıkta alınan yol $v(t_{k-1})\,\Delta t$ ile $v(t_k)\,\Delta t$ arasındadır. $n$ aralık üzerinden toplayınca $D$ yolu $L_n \le D \le R_n$ eşitsizliklerini sağlar. $v$'nin altındaki $A$ alanı da @prop:are-between gereğince aynı eşitsizlikleri sağlar. Böylece her $n$ için $|D - A| \le R_n - L_n = \frac{(v(b) - v(a))(b - a)}{n}$ olur. Sağ taraf 0'a yakınsar, bu yüzden $|D - A|$ her pozitif sayıdan küçüktür ve $D = A$ olur. Azalan bir sürat için $L_n$ ile $R_n$'nin yerini değiştirin.
:::

::: example ex:are-galileo (Düşen bir taş)
Hava direncini yok sayarsak, durgun hâlden bırakılan bir taşın $t$ saniye sonraki sürati saniyede $v(t) = 9.8\,t$ metredir. $v$'nin grafiği orijinden geçen bir doğrudur ve altında, 0 ile $t$ arasında kalan bölge, tabanı $t$ ve yüksekliği $9.8\,t$ olan bir üçgendir. Bu yüzden taşın $t$ saniyede düştüğü yol şudur:
$$ \frac12 \cdot t \cdot 9.8\,t = 4.9\,t^2 \ \text{metre}. $$
1, 2 ve 3 saniyede 4.9, 19.6 ve 44.1 metre düşer. Yollar, Galileo'nun eğik bir düzlemde top yuvarlayarak bulduğu gibi, sürelerin karesi gibi büyür.
:::

## Hız ve işaretli alan

Sürat hiçbir zaman negatif değildir. Ama bir doğru üzerindeki cisim ileri ya da geri gidebilir ve *hız* bunu bir işaretle kaydeder: cisim ileri giderken pozitif, geri giderken negatiftir. Yukarı atılan bir topun hızı çıkarken pozitif, inerken negatiftir. Konumdaki değişim, ileri alınan yoldan geri alınan yolun çıkarılmasıdır.

Sol ve sağ toplamlar bu çıkarmayı kendiliğinden yapar. $v(t_k) < 0$ ise $v(t_k)\,\Delta t$ terimi negatiftir ve geri hareketi eksi işaretiyle sayar. Bu terimlerin dikdörtgenleri eksenin altında kalır. Bu, şu tanıma götürür.

::: definition def:are-signed (İşaretli alan)
$f$, grafiği kısmen $x$ ekseninin üstünde, kısmen altında kalan, $[a, b]$ üzerinde tanımlı bir fonksiyon olsun. $f$ grafiğiyle $x$ ekseni arasında $a$'dan $b$'ye kalan **işaretli alan**, eksenin üstündeki parçaların alanından eksenin altındaki parçaların alanının çıkarılmasıdır.
:::

$f \ge 0$ için işaretli alan, $f$'nin altındaki alandır. $f \le 0$ için grafikle eksen arasındaki alanın eksi işaretlisidir. $f$'nin negatif olduğu yerlerde negatif terimleri olan sol, sağ, orta nokta ve yamuk toplamları işaretli alana yakınsar. Önceki kısımların ispatları, $f$'nin işaretini koruduğu her parça için geçerlidir.

@fig:are-velocity içindeki resim, işaret değiştiren bir hızı gösteriyor.

::: figure fig:are-velocity {fig=s24-are-velocity width=0.48}
$0 \le t \le 5$ için saniyede metre cinsinden $v(t) = 6 - 2t$ hızı. Eksenin üstündeki üçgenin alanı 9'dur: cisim 9 m ileri gider. Alttaki üçgenin alanı 4'tür ve $-4$ sayılır: cisim 4 m geri gider. İşaretli alan 5'tir.
:::

::: example ex:are-back-and-forth (İleri ve geri)
Bir cisim $0 \le t \le 5$ için $v(t) = 6 - 2t$ hızıyla hareket ediyor. Hız $t = 3$'e kadar pozitif, ondan sonra negatiftir. $t = 0$'dan $3$'e kadar cisim, üstteki üçgenin alanı kadar, $\frac12 \cdot 3 \cdot 6 = 9$ metre ileri gider. $t = 3$'ten $5$'e kadar alttaki üçgenin alanı kadar, $\frac12 \cdot 2 \cdot 4 = 4$ metre geri gider. Böylece:

1. konumu işaretli alan kadar, $9 - 4 = 5$ metre değişir ve başladığı yerin 5 metre ilerisinde biter;
2. bir yol sayacının sayacağı gibi aldığı yol, toplam alan olan $9 + 4 = 13$ metredir.

Toplamlar uyuşuyor. 1 saniyelik $n = 5$ şeritle $L_5 = 6 + 4 + 2 + 0 - 2 = 10$ ve $R_5 = 4 + 2 + 0 - 2 - 4 = 0$ olur. Yamuk toplamı $T_5 = 5$'tir. Doğrunun iki parçasına ayrı ayrı uygulanan @prop:are-lines gereğince bu, tam değerdir.
:::

::: proposition prop:are-net (Konumdaki değişim ve alınan yol)
Bir cisim bir doğru üzerinde $a$ anından $b$ anına kadar $v(t)$ hızıyla hareket ediyorsa:

1. konumdaki değişim, $v$ grafiği ile $t$ ekseni arasındaki işaretli alandır;
2. alınan yol, $v$ grafiği ile eksen arasındaki alanın hepsinin pozitif sayılmasıdır, yani $|v(t)|$ süratinin altındaki alandır.
:::

Önerme, cismin yalnızca ileri ya da yalnızca geri gittiği her aralığa uygulanan @prop:are-distance sonucundan çıkar.

::: pitfall pit:are-net-total (İşaretli alan toplam yol değildir)
Düz bir yolda 200 metre koşup geri dönen bir koşucunun konumundaki değişim 0'dır, ama koşucu 400 metre koşmuştur. Hızının altındaki işaretli alan 0'dır, süratinin altındaki alan ise 400'dür. Bir alanı hesaplamadan önce sorunun hangisini istediğini sorun. Bir toplamda eksi işaretli terimlere bakın: işaretli alanda pozitif terimlerin bir kısmını götürürler, toplam yolda ise eklenirler.
:::

## Başka hızlar

Bir nicelik bilinen bir hızla büyüdüğünde aynı akıl yürütme işe yarar. Bir depoya dakikada $r(t)$ litre su akıyorsa, $a$ anından $b$ anına kadar akan hacim $r$ grafiğinin altındaki alandır. Bir evde kilovat cinsinden $P(t)$ elektrik gücü kullanılıyorsa, kullanılan enerji, kilovat saat cinsinden, $P$'nin saat cinsinden zamana göre grafiğinin altındaki alandır.

::: check chk:are-distance
1. Bir araba 30 s boyunca 20 m/s, sonra 40 s boyunca 25 m/s hızla gidiyor. Ne kadar yol alır? Süratinin grafiğini çizin.
2. Bir bisikletin sürati artıyor ve $t = 0, 5, 10, 15$ s anlarındaki okumalar $v = 2, 3, 5, 6$ m/s. $t = 0$'dan $t = 15$'e kadar alınan yol için bir alt ve bir üst sınır verin.
3. Bir cisim $0 \le t \le 6$ için $v(t) = t - 2$ hızıyla hareket ediyor. Konumundaki değişimi ve aldığı yolu bulun.
4. Bir top yukarı doğru $v(t) = 20 - 10t$ m/s hızıyla atılıyor. Ne kadar yükselir ve $t = 4$ anında nerededir?
:::
