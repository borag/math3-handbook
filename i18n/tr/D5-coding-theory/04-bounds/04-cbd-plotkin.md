---
title: "Plotkin sınırı"
source: content/D5-coding-theory/04-bounds/04-cbd-plotkin.md
source_hash: "e92f529c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kodun uzaklıklarının hepsi birden ortalama uzaklıktan büyük olamaz. En küçük uzaklık büyükse bu, güçlü bir sınır verir. Şöyle yazın:
$$ \theta = 1 - \frac{1}{q} . $$ {#eq:cbd-theta}
Rastgele iki harf $\theta$ olasılıkla farklıdır, dolayısıyla uzunluğu $n$ olan rastgele iki kelimenin ortalama uzaklığı $\theta n$'dir. İkili kodlar için $\theta n = n/2$'dir.

::: theorem thm:cbd-plotkin (Plotkin sınırı)
$C$, $q$ harfli bir alfabe üzerinde, uzunluğu $n$ olan $M \ge 1$ kelimeden oluşan bir küme olsun. $C$'nin farklı herhangi iki kelimesinin uzaklığının en az $d$ olduğunu ve $d > \theta n$ olduğunu varsayın. O zaman
$$ M \le \left\lfloor \frac{d}{d - \theta n} \right\rfloor . $$ {#eq:cbd-plotkin}
Buna **Plotkin sınırı** (Plotkin bound) denir.
:::

::: proof
$S$, $C$'nin kelimelerinin bütün sıralı ikilileri üzerinden $d(x, y)$'nin toplamı olsun. $x \ne y$ olan $M(M - 1)$ ikili vardır, dolayısıyla $S \ge M(M - 1) d$.

Şimdi $S$'yi koordinatlara göre sayın (@fig:cbd-plotkin). Bir koordinatı sabitleyin ve $m_a$, orada $a$ harfi olan kod kelimelerinin sayısı olsun. O zaman $\sum_a m_a = M$'dir ve bu koordinatta farklı olan sıralı ikililerin sayısı $M^2 - \sum_a m_a^2$'dir.
$$ 0 \le \sum_a \Bigl( m_a - \frac{M}{q} \Bigr)^2 = \sum_a m_a^2 - \frac{M^2}{q} $$
eşitsizliğinden, bu sayının en çok $M^2 - M^2/q = \theta M^2$ olduğunu görürüz. $n$ koordinat üzerinden $S \le \theta n M^2$ olur.

Demek ki $M(M - 1) d \le \theta n M^2$. $M$ ile bölerek $M(d - \theta n) \le d$ elde edin. $d - \theta n > 0$ olduğu için $M \le d/(d - \theta n)$'dir. $M$ bir tam sayı olduğundan sağ tarafı aşağı yuvarlayabiliriz.
:::

::: lean thm:cbd-plotkin
:::

::: figure fig:cbd-plotkin {fig=d5-cbd-plotkin width=0.85}
Uzunluğu 6 olan ve bütün uzaklıkları 4 olan dört kelime. Her sütunda iki sıfır ve iki bir vardır, dolayısıyla her sütun $2 \cdot 2 = 4$ satır ikilisini ayırır. 6 sütun üzerinden toplam 24'tür ve 6 uzaklığın toplamı da 24'tür.
:::

Resimdeki kod için $n/2 = 3$'tür ve sınır $4/(4 - 3) = 4$'tür. Demek ki kod olabildiğince büyüktür. Taban fonksiyonunu ancak sonunda, bütün sayılar yerindeyken kullanabiliriz. Uzunluğu değiştirmenin işe yarayabilmesinin nedeni de budur.

::: example ex:cbd-plotkin-ten (Bir parite bitiyle daha iyi)
$n = 9$ ve $d = 5$ için teorem $5/(5 - 4.5) = 10$ verir. @lem:cbd-change-length gereğince $A_2(9, 5) = A_2(10, 6)$'dır ve teorem şimdi $6/(6 - 5) = 6$ verir. Bu gerçek değerdir. $n = 10$ ve $d = 5$ için teorem uygulanamaz, çünkü $d = n/2$'dir. Sonraki önerme bu durumu kapsar ve 18 yerine $A_2(10, 5) \le 12$ verir; 12 gerçek değerdir.
:::

::: proposition prop:cbd-plotkin-2d (Uzunluğun yarısı olan uzaklık) {lean="none: rests on lem:cbd-change-length"}
Her $d \ge 1$ için $A_2(2d, d) \le 4d$'dir. $d$ tek sayıysa $A_2(2d, d) \le 2d + 2$'dir.
:::

::: proof
$d = 1$ ise $A_2(2, 1) = 4$'tür ve iki sınır da geçerlidir. $d \ge 2$ olsun. @lem:cbd-change-length lemmasının 2. maddesi gereğince $A_2(2d, d) \le 2 A_2(2d - 1, d)$'dir. $2d - 1$ uzunluğu için $d - \theta n = d - (2d - 1)/2 = 1/2$'dir, dolayısıyla $A_2(2d - 1, d) \le 2d$'dir. Bu, birinci iddiayı, tek ya da çift, bütün $d$ sayıları için ispatlar.

$d$ tek sayı olsun. Lemmanın 3. maddesi $A_2(2d, d) = A_2(2d + 1, d + 1)$ verir. Burada $(d + 1) - (2d + 1)/2 = 1/2$'dir, dolayısıyla teorem en çok $2(d + 1)$ kelime verir.
:::

$d = 3$ için ikinci sınır 8'dir ve $A_2(6, 3) = 8$'dir. $d = 4$ için birinci sınır 16'dır ve $A_2(8, 4) = 16$'dır. $d \ge 3$ tek sayıları için hiçbir kod $4d$'ye ulaşmaz, çünkü $2d + 2 < 4d$'dir.

::: example ex:cbd-plotkin-equality (Eşitliği sağlayan kodlar, Bölüm 3 ve 9'dan)
Bölüm 3'ün simpleks kodunun uzunluğu $n = (q^r - 1)/(q - 1)$'dir, $q^r$ kelimesi vardır ve farklı herhangi iki kelimesinin uzaklığı $d = q^{r-1}$'dir. Burada $\theta n = (q^r - 1)/q = d - 1/q$'dur, dolayısıyla Plotkin sınırı $d q = q^r$'dir. $q = 2$ ve $r = 3$ için bu, $[7, 3, 4]$ kodudur. Bölüm 9'da Hadamard matrisleri, birçok çift $d$ sayısı için $A_2(2d, d) = 4d$ olan ikili kodlar verir.
:::

## Daha küçük uzaklıklar

$d \le \theta n$ için teorem kodun bütünü hakkında hiçbir şey söylemez. Ama bazı koordinatları sabitleyebilir ve teoremi daha kısa bir koda uygulayabiliriz.

::: proposition prop:cbd-plotkin-asymptotic (Uzun kodlar için Plotkin sınırı) {lean="none: rests on lem:cbd-change-length"}
$(d - 1)/\theta \le n$ koşuluyla $1 \le d \le n$ olsun ve $m = \lfloor (d - 1)/\theta \rfloor$ yazın. O zaman
$$ A_q(n, d) \le d \, q^{n - m} . $$ {#eq:cbd-plotkin-short}
Demek ki uzunluğu $n$ ve göreli uzaklığı $\delta \le \theta$ olan bir kodun oranı şu eşitsizliği sağlar:
$$ R \le 1 - \frac{\delta}{\theta} + \frac{\log_q n + 3}{n} . $$ {#eq:cbd-plotkin-rate}
:::

::: proof
$C$, $A_q(n, d)$ kelimeli bir kod olsun. Uzunluğu $n - m$ olan $q^{n - m}$ olası son vardır, dolayısıyla en az $|C|/q^{n - m}$ kod kelimesinin sonu aynıdır. Bu sonu silin. Uzunluğu $m$ olan, bütün uzaklıkları en az $d$ olan kelimelerden bir küme elde ederiz. $\theta m \le d - 1 < d$ olduğu için @thm:cbd-plotkin uygulanır ve kümede en çok $d/(d - \theta m) \le d$ kelime vardır. $m = 0$ için yalnızca boş kelime vardır ve $1 \le d$ sınırı yine geçerlidir. Bu, @eq:cbd-plotkin-short eşitsizliğini ispatlar.

$\delta \le \theta$ olmak üzere $d = \delta n$ olsun. O zaman $(d - 1)/\theta \le n$'dir. $m > (d - 1)/\theta - 1$, $1/\theta \le 2$ ve $d \le n$'dir. Demek ki
$$ \log_q A_q(n, d) \le n - \frac{\delta n}{\theta} + \frac{1}{\theta} + 1 + \log_q d \le n - \frac{\delta n}{\theta} + 3 + \log_q n . $$
$n$ ile bölün.
:::

$\delta > \theta$ için teorem $M \le \delta/(\delta - \theta)$ verir; bu sınır $n$'ye bağlı değildir. Demek ki sabit bir $\delta > \theta$ ile uzun kodların oranı 0'a yakınsar. Oran ve uzaklık düzlemi bu yüzden yalnızca $\delta < \theta$ için ilginçtir.

::: check chk:cbd-plotkin
1. $A_3(4, 3)$ için Plotkin sınırını hesaplayın. Hangi kod ona ulaşır?
2. Uzunluğu 20 ve en küçük uzaklığı 12 olan bir ikili kodun 7 kelimesi olabilir mi?
3. @thm:cbd-plotkin teoreminin ispatı $d > \theta n$'yi nerede kullanır?
:::
