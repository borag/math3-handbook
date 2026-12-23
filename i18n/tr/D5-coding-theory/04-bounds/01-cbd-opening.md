---
title: "Bir kod ne kadar büyük olabilir?"
source: content/D5-coding-theory/04-bounds/01-cbd-opening.md
source_hash: "5248acc8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tasarımcı $n$ uzunluğunu ve düzeltilecek hataların sayısını belirler. Bu, kodun ihtiyaç duyduğu en küçük $d$ uzaklığını belirler ve soru, kaç kod kelimesinin sığdığıdır.

::: definition def:cbd-aqnd (Bir kodun en büyük büyüklüğü)
$q \ge 2$ ve $1 \le d \le n$ olsun ve $Q$, $q$ harfli bir alfabe olsun. $A_q(n, d)$, farklı herhangi iki kelimesinin uzaklığı en az $d$ olan bir $C \subseteq Q^n$ kümesindeki kelimelerin en büyük sayısıdır.
:::

::: lean def:cbd-aqnd
:::

$\{aa \dots a : a \in Q\}$ kümesinde aralarındaki uzaklık $n$ olan $q$ kelime vardır, dolayısıyla $A_q(n, d) \ge q$. Büyüklüğü $A_q(n, d)$ olan bir kodun en küçük uzaklığı $d$'den büyük olabilir. Ama o zaman, aynı büyüklükte olup en küçük uzaklığı tam olarak $d$ olan bir kod da vardır (@exr:cbd-exact-distance). Demek ki $A_q(n, d)$ aynı zamanda, bir $(n, M, d)_q$ kodunun var olduğu en büyük $M$'dir.

İki durum kolaydır. $d = 1$ için bütün kelimelere izin vardır ve $A_q(n, 1) = q^n$'dir. $d = n$ için kelimeler birinci koordinatta farklı olmalıdır, dolayısıyla $A_q(n, n) = q$'dur.

::: example ex:cbd-search (3 uzaklığı)
Bir bilgisayar araması $n = 3, 4, 5, 6, 7$ için $A_2(n, 3) = 2, 2, 4, 8, 16$ verir. Bütün kod kelimelerine sabit bir kelime ekleyebiliriz, dolayısıyla $0$'ın kodda olduğunu varsayabiliriz. Öteki kod kelimelerinin ağırlığı en az 3'tür ve bunların herhangi ikisinin uzaklığı en az 3'tür. Ağırlığı en az 3 olan iki kelimeyi, uzaklıkları en az 3 olduğunda bir ayrıtla birleştirin. Bir kod artık, herhangi ikisi birleştirilmiş köşelerden oluşan bir küme ile $0$'dır. $n = 7$ için çizgenin 99 köşesi vardır ve `examples/D5/bounds` içindeki `LargestCode` böyle kümelerin en büyüğünü bulur.

$n = 7$ için 16 kelimelik kod A1'in Hamming kodudur. $n = 8$ için çizgenin 219 köşesi vardır. Bu aramayı bitirmedik ve @fig:cbd-opening içindeki 20 üst sınırı, [@best1978] içindeki $A_2(9, 4) \le 20$ ispatından gelir. Programımız 20 kelimelik bir kodu kontrol eder.
:::

$2^n$ kelimenin alt kümeleri üzerinde bir arama, büyük $n$ için umutsuzdur. $q = 2$ tablosunda bile kısa sürede boşluklar olur. Bu yüzden sınırlar ararız. Uzunluğun üç basit değişimi işe yarar.

::: lemma lem:cbd-change-length (Uzunluğu değiştirmek) {lean="none: several inequalities from shortened and punctured codes with case splits; the proof is long"}
$q \ge 2$ ve $n \ge 2$ olsun.

1. $2 \le d \le n$ ise $A_q(n, d) \le A_q(n - 1, d - 1)$.
2. $1 \le d \le n - 1$ ise $A_q(n, d) \le q \, A_q(n - 1, d)$.
3. $d$ tek sayıysa ve $1 \le d \le n$ ise $A_2(n, d) = A_2(n + 1, d + 1)$.
:::

::: proof
$C$'nin, bütün uzaklıkları en az $d$ olan $A_q(n, d)$ kelimesi olsun.

1. Her kod kelimesinin son koordinatını silin. Her uzaklık en çok 1 azalır, dolayısıyla hâlâ en az $d - 1 \ge 1$'dir. Demek ki yeni kelimeler birbirinden farklıdır ve sayıları öncekiyle aynıdır.
2. Bir $a$ harfi, en az $|C|/q$ kod kelimesinin son harfidir. Bu kod kelimelerini alın ve son $a$ harflerini silin. Uzaklıkları değişmez, dolayısıyla $|C|/q \le A_q(n - 1, d)$.
3. Birinci madde $A_2(n + 1, d + 1) \le A_2(n, d)$ verir. Öteki yön için $C$'nin her kelimesine, ağırlığını çift sayı yapan bir bit ekleyin. Ağırlığı çift sayı olan iki kelimenin uzaklığı, @exr:chan-weight-parity alıştırmasındaki $\operatorname{wt}(x + y) = \operatorname{wt}(x) + \operatorname{wt}(y) - 2 \operatorname{wt}(x \wedge y)$ formülü gereğince çift sayıdır. Yeni uzaklıklar en az $d$'dir ve çift sayıdır, $d$ ise tek sayıdır, dolayısıyla en az $d + 1$'dir.
:::

Üçüncü madde gereğince, @fig:cbd-opening içindeki $d = 4$ satırı, bir adım kaydırılmış $d = 3$ satırıdır. İkinci madde $A_2(9, 3) \le 2 \cdot 20 = 40$ verir, dolayısıyla 40 ve $A_2(9, 4) = 20$ değerleri, $A_2(8, 3) = 20$'den ve 40 kelimelik bir koddan elde edilir. Programımız böyle bir kodu kontrol eder.

## Oran ve uzaklık düzlemi

Uzunluğu $n$ olan $M$ kelimelik bir kodun oranı $R = \frac{1}{n} \log_q M$, göreli uzaklığı $\delta = d/n$'dir. Bölüm 1'de onu birim karenin $(\delta, R)$ noktası olarak çizdik (@sec:chan-limits). $A_q(n, d)$ için her üst sınır bu karenin bir bölgesini yasaklar, her alt sınır ise bir bölgede kodlar olduğunu güvence altına alır. Kısım 4.2-4.4 üç üst sınır, @sec:cbd-gv bir alt sınır ispatlar ve @sec:cbd-asymptotic bunların hepsini büyük $n$ için çizer.

::: check chk:cbd-opening
1. $A_3(2, 2)$ ve $A_2(3, 2)$'yi bulun.
2. Resmi ve @lem:cbd-change-length lemmasını kullanarak $A_2(10, 4)$ ve $A_2(10, 6)$'yı bulun.
3. $A_2(n, d)$'yi ararken neden $0$'ın bir kod kelimesi olduğunu varsayabiliriz?
:::
