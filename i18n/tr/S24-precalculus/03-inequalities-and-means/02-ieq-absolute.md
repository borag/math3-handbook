---
title: "Mutlak değerli eşitsizlikler"
source: content/S24-precalculus/03-inequalities-and-means/02-ieq-absolute.md
source_hash: "319d1784"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$|u|$ mutlak değeri, $u$ sayısının sayı doğrusu üzerinde 0'a olan uzaklığıdır ve $|x - a|$, $x$ ile $a$ arasındaki uzaklıktır. Bu yüzden $|x - 5| < 3$ gibi bir eşitsizlik uzaklıklar hakkında bir ifadedir: $x$'in 5'e uzaklığı 3'ten küçüktür. Eşitsizliği böyle okumak cevabı bir bakışta verir: $2 < x < 8$.

## İçeride ve dışarıda

::: definition def:ieq-abs-inequality (Mutlak değerli eşitsizlik)
Bilinmeyenin bir mutlak değerin içinde göründüğü eşitsizliğe **mutlak değerli eşitsizlik** denir. Örnekler: $|2x - 3| \le 5$ ya da $|x - 1| < |x + 3|$.
:::

En basitleri, bir mutlak değeri bir sayıyla karşılaştırır. Bunların çözümleri mutlak değerin durumlarından gelir.

::: proposition prop:ieq-abs-interval (Tek bir mutlak değer)
$r > 0$ olsun ve $u$ bir gerçek sayı olsun. O zaman:

1. ancak ve ancak $-r < u < r$ ise $|u| < r$ olur;
2. ancak ve ancak $u < -r$ ya da $u > r$ ise $|u| > r$ olur.

$<$ ve $>$ yerine $\le$ ve $\ge$ alınsa da aynısı geçerlidir.
:::

::: proof
$u \ge 0$ ise $|u| = u$ olur ve $|u| < r$ demek $u < r$ demektir. $u \ge 0 > -r$ olduğundan, böyle $u$ için bu, $-r < u < r$ ile aynıdır. $u < 0$ ise $|u| = -u$ olur ve $|u| < r$ demek $-u < r$, yani $u > -r$ demektir. $u < 0 < r$ olduğundan bu yine $-r < u < r$ olur. Böylece iki durumda da ancak ve ancak $-r < u < r$ ise $|u| < r$ olur. İkinci ifade, birincinin $\le$ ile olan hâlinin değilidir: ancak ve ancak $|u| \le r$, yani $-r \le u \le r$ ise $|u| > r$ sağlanmaz.
:::

$u = x - a$ alınırsa birinci kısım şunu söyler: $|x - a| < r$ eşitsizliğinin çözümü, $a - r$ ile $a + r$ arasındaki açık aralıktır. $a$ sayısı aralığın merkezi, $r$ ise yarıçapıdır. Sınırlı her aralık bu biçimde yazılabilir: merkez orta noktadır, yarıçap ise uzunluğun yarısıdır.

::: example ex:ieq-milestone (Kitap sonu değerlendirmesinden bir soru)
$|2x - 3| \le 5$ eşitsizliğini çözün. $u = 2x - 3$ alıp @prop:ieq-abs-interval önermesini uygulayınca şu eşitsizlik elde edilir:
$$ -5 \le 2x - 3 \le 5. $$
Üç kısma da 3 ekleyin: $-2 \le 2x \le 8$. 2'ye bölün: $-1 \le x \le 4$. Uçları kontrol edin: $|2 \cdot (-1) - 3| = |-5| = 5$ ve $|2 \cdot 4 - 3| = 5$.

Cevap uzaklıklardan da çıkar. 2'ye bölün: $|2x - 3| = 2 \left|x - \frac{3}{2}\right|$ olduğundan eşitsizlik $\left|x - \frac{3}{2}\right| \le \frac{5}{2}$ der. $\frac{3}{2}$'ye uzaklığı $\frac{5}{2}$'den küçük ya da ona eşit olan sayılar $-1$'den 4'e kadar uzanır.
:::

@fig:ieq-abs-band aynı çözümü bir grafik üzerinde gösteriyor. $y = |2x - 3|$ grafiği, tepesi $\left(\frac{3}{2}, 0\right)$ noktasında olan bir V'dir ve $y = 5$ doğrusunun altındaki bantta tam olarak $x = -1$ ile $x = 4$ arasında kalır.

::: figure fig:ieq-abs-band {fig=s24-ieq-abs-band width=0.85}
$y = |2x - 3|$ grafiği ve $y = 5$ doğrusu. Grafik, ancak ve ancak $-1 \le x \le 4$ ise doğrunun yukarısına geçmez. Bu, $x$ ekseni üzerindeki kalın kapalı aralıktır.
:::

::: example ex:ieq-tolerance (Bir tolerans)
Bir fabrika 20 mm uzunluğunda olması gereken cıvatalar üretiyor ve uzunluğu $L$ olan bir cıvatayı, en fazla 0.05 mm sapma varsa kabul ediyor. Kural $|L - 20| \le 0.05$, yani $19.95 \le L \le 20.05$ olur. Ters yönde, $T$ sıcaklığını 19 ile 23 derece arasında tutan bir termostat, sıcaklığı merkezi 21 ve yarıçapı 2 olan aralıkta tutar. Yani $|T - 21| \le 2$ olur.
:::

@prop:ieq-abs-interval önermesinin ikinci kısmı dışarıyla ilgilidir. $|x + 1| > 2$ eşitsizliğinin çözümü, $-1$'e uzaklığı 2'den fazla olan sayıların kümesidir: ya $x + 1 < -2$, yani $x < -3$, ya da $x + 1 > 2$, yani $x > 1$. Cevap iki parçalıdır ve tek bir eşitsizlik zinciri olarak yazılamaz.

::: pitfall pit:ieq-abs-or (İki parça tek bir zincir değildir)
$|x + 1| > 2$ eşitsizliğinin cevabı “$x < -3$ ya da $x > 1$” olur. Bunu $-3 > x > 1$ diye yazmak yanlıştır: bu zincir, $x$'in aynı anda hem $-3$'ten küçük hem de 1'den büyük olduğunu söyler ve bunu sağlayan hiçbir sayı yoktur. Aynı şekilde $|x + 1| > 2$ eşitsizliği $-2 > x + 1 > 2$ olmaz. “Ya da” sözcüğünü kullanın ya da iki aralığın birleşimini yazın.
:::

## İki mutlak değer

İki tarafta da mutlak değer varsa uzaklıklar yine işe yarar. $|x - 1| < |x + 3|$ eşitsizliği, $x$'in 1'e $-3$'ten daha yakın olduğunu söyler. 1 ile $-3$'ün orta noktası $-1$'dir ve 1'e daha yakın sayılar onun sağındakilerdir: $x > -1$.

::: example ex:ieq-two-abs (İki mutlak değerin karesini almak)
$|x - 1| < |x + 3|$ eşitsizliğinin cevabını cebirle ispatlamak için iki tarafın da negatif olmadığına dikkat edin. @prop:ieq-squares gereğince eşitsizlik ancak ve ancak şu eşitsizlikler sağlanırsa geçerlidir:
$$ (x - 1)^2 < (x + 3)^2, \qquad x^2 - 2x + 1 < x^2 + 6x + 9, \qquad -8 < 8x, $$
yani ancak ve ancak $x > -1$ ise. Bu, S17'deki [[equivalent-inequalities|denk eşitsizlikler]] yöntemidir: iki taraf da mutlak değer olduğu için karesini almak güvenlidir.
:::

İki uzaklığın toplamı için durumlara ayırmak gerekir. Şu eşitsizliği ele alın:
$$ |x - 1| + |x + 3| \le 6. $$
Sol taraf, $x$'ten 1'e olan uzaklık ile $x$'ten $-3$'e olan uzaklığın toplamıdır. $x$, $-3$ ile 1 arasındaysa iki uzaklık toplamı, $-3$'ten 1'e olan uzaklığı, yani 4'ü verir. $x$ dışarıdaysa toplam daha büyüktür. @fig:ieq-sum-distances sol tarafın grafiğini gösteriyor: $-3$ ile 1 arasında 4 yüksekliğinde düz bir taban ve iki yanda eğimi $\pm 2$ olan doğrular.

::: figure fig:ieq-sum-distances {fig=s24-ieq-sum-distances width=0.85}
$y = |x - 1| + |x + 3|$ grafiği. $-3$ ile 1 arasında değer 4'tür. Dışarıda solda $-2$, sağda 2 eğimiyle uzanır ve $x = -4$ ile $x = 2$ noktalarında 6'ya ulaşır. Bu yüzden $|x - 1| + |x + 3| \le 6$ eşitsizliği ancak ve ancak $-4 \le x \le 2$ ise sağlanır.
:::

::: example ex:ieq-sum-cases (İki uzaklığın toplamı)
$|x - 1| + |x + 3| \le 6$ eşitsizliğini çözün. $-3$ ve 1 sayıları doğruyu üç parçaya böler.

1. $x < -3$ için hem $x - 1$ hem $x + 3$ negatiftir. Sol taraf $-(x - 1) - (x + 3) = -2x - 2$ olur ve $-2x - 2 \le 6$ eşitsizliği $x \ge -4$ verir. Yani $-4 \le x < -3$.
2. $-3 \le x \le 1$ için sol taraf $-(x - 1) + (x + 3) = 4 \le 6$ olur. Bu $x$ değerlerinin hepsi çözümdür.
3. $x > 1$ için sol taraf $(x - 1) + (x + 3) = 2x + 2$ olur ve $2x + 2 \le 6$ eşitsizliği $x \le 2$ verir. Yani $1 < x \le 2$.

@fig:ieq-sum-distances içindeki resimde görüldüğü gibi, birlikte cevap $-4 \le x \le 2$ olur. Düzlemde, iki sabit noktaya olan uzaklıklarının toplamı sabit olan noktalar bir elips oluşturur. Bölüm 4 bu bilgiden başlar.
:::

::: check chk:ieq-absolute
1. $|3x + 2| < 7$ eşitsizliğini çözün ve cevabı bir aralık olarak yazın.
2. $-4 \le x \le 10$ aralığını $|x - c| \le r$ biçiminde yazın.
3. $|x - 2| \ge 5$ eşitsizliğini çözün.
4. $|x - 4| \le |x|$ eşitsizliğini çözün.
:::
