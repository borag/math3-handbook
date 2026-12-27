---
title: Hangi sınır, ne zaman?
source: content/D7-extremal-combinatorics/07-sunflowers/04-sunf-history.md
source_hash: "acdb1e81"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kesin karşılaştırma

$r$ taç yaprağı ve $w$ noktalı kümeler için iki sınırımız var:
$$ w! \, (r - 1)^w \quad \text{ve} \quad \Big( 32 \, r \, \big( \lfloor \log_2 w \rfloor + 1 \big) \Big)^w . $$
Bunların $w$. dereceden köklerini karşılaştırıyoruz:
$$ a_r(w) = (r - 1) \, (w!)^{1/w} \quad \text{ve} \quad b_r(w) = 32 \, r \, \big( \lfloor \log_2 w \rfloor + 1 \big) . $$ {#eq:sunf-roots}
Birincisi, Stirling formülüne göre yaklaşık olarak $(r-1) \frac{w}{e}$ gibi büyür. İkincisi, $w$ sayısı $2^j$ ile $2^{j+1} - 1$ arasında ilerlerken sabittir, sonra $32r$ kadar sıçrar. Bu yüzden ikinci sınır bütün büyük $w$ değerleri için daha iyidir.

::: example ex:sunf-crossing (Hangi $w$ değerinden başlayarak)
$r = 3$ için iki ondalık basamağa yuvarlanmış değerler şunlardır:

| $w$ | 10 | 100 | 1000 | 1430 | 1431 | 2048 | 10000 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $a_3(w)$ | 9.06 | 75.99 | 738.98 | 1055.49 | 1056.23 | 1510.32 | 7361.65 |
| $b_3(w)$ | 384 | 672 | 960 | 1056 | 1056 | 1152 | 1344 |

Yeni sınır ilk kez $w = 1431$ iken daha iyidir ve aşağıda gösterdiğimiz gibi daha büyük bütün $w$ değerleri için daha iyi kalır.

$r = 10$ için ilk kez $w = 963$ değerinde daha iyi olur; burada $a_{10}(963) = 3202.86$ ve $b_{10} = 3200$ olur. Ama $w = 1024$ değerinde sağ taraf 3520'ye sıçrar ve $a_{10}(1024) = 3404.93$ daha küçüktür. Bu yüzden 1024 ile 1058 arasındaki $w$ değerleri için eski sınır yeniden daha iyidir. $w = 1059$ değerinden başlayarak yeni sınır daha iyidir; burada $a_{10}(1059) = 3520.86$ olur. @fig:sunf-bounds her ikisini de gösterir.
:::

::: figure fig:sunf-bounds {fig=d7-sunf-bounds width=1}
@eq:sunf-roots ile verilen köklerin 2 tabanındaki logaritmaları. (a) $r = 3$. Eğri $a_3(w)$, basamaklar $b_3(w)$ değerleridir. $w = 1430$ ile $w = 1431$ arasında kesişirler. (b) $r = 10$ ve 940 ile 1080 arasındaki $w$ değerleri. Eğri, $w = 963$ değerinden $w = 1023$ değerine kadar basamağın üstünde, $w = 1058$ değerine kadar altında, $w = 1059$ değerinden başlayarak üstündedir.
:::

Örnekteki yerler, $w! (r-1)^w$ ve $b_r(w)^w$ tam sayılarını kesin olarak karşılaştıran bir programdan gelir (@sec:sunf-computing). Program 4096'ya kadar bütün $w$ değerlerini denetler. Daha büyük $w$ için bir argümana ihtiyacımız var.

::: proposition prop:sunf-crossing (Yeni sınır daha iyi kalır)
$r = 3$ için yeni sınır, ancak ve ancak $w \ge 1431$ ise Erdős ve Rado'nun sınırından küçüktür. $r = 10$ için bu, ancak ve ancak $963 \le w \le 1023$ veya $w \ge 1059$ ise geçerlidir.
:::

::: proof
$w \le 4096$ için program tam sayıları karşılaştırır. $w \ge 2^{12}$ olsun ve $j \ge 12$ sayısını $2^j \le w < 2^{j+1}$ olacak şekilde seçelim. $e^w = \sum_i \frac{w^i}{i!} > \frac{w^w}{w!}$ ifadesinden $(w!)^{1/w} > \frac we \ge \frac{2^j}{e}$ elde ederiz. Böylece şu geçerlidir:
$$ \frac{a_r(w)}{b_r(w)} > \frac{r-1}{32 \, r \, e} \cdot \frac{2^j}{j + 1} . $$
$j$ sayısı 1 artarsa $\frac{2^j}{j+1}$ çarpanı $\frac{2(j+1)}{j+2} > 1$ ile çarpılır. Bu yüzden $j = 12$ durumuna bakmak yeterlidir; burada $\frac{2^{12}}{13} > 315$ olur. $r = 3$ için sağ taraf $\frac{2 \cdot 315}{96 \cdot 2.72} > 2.4$ ifadesinin sol yanından büyüktür. $r = 10$ için $\frac{9 \cdot 315}{320 \cdot 2.72} > 3.2$ ifadesinin sol yanından büyüktür.
:::

## Sınırların altmış yılı

2019'dan önce bilinen bütün sınırlar, sabit $r$ için, $w!$ sayısının kendisi gibi $w^{(1 + o(1)) w}$ biçimindeydi. 2019'da R. Alweiss, S. Lovett, K. Wu ve J. Zhang, $w \ge 3$ için, $C$ bir sabit olmak üzere, $(C r^3 \log w \log \log w)^w$ kümenin yeterli olduğunu ispatladı [@alweiss2021]. Bir aileden yayılmış bir linke geçiş adımını kullandılar ve rastgele bir parçanın, yayılmış bir ailenin bir üyesini 1'e yakın olasılıkla içerdiğini gösterdiler. @cor:kkc-fknp için Frankston, Kahn, Narayanan ve Park'ın verdiği ispat bu çalışmadan doğdu [@frankston2021].

A. Rao, argümanı kodlama teorisinden gelen fikirlerle sadeleştirdi ve $(C r \log(rw))^w$ sınırını elde etti [@rao2020]. T. Bell, S. Chueluecha ve L. Warnke, iki katı sayıda parça varsa bir parçanın yalnızca $\frac 12$ olasılıkla iyi olmasının yeterli olduğunu gördü [@bellchueluecha2021]. Bu, ispatımızdaki $2r$ parçalı yöntemdir. $w \ge 2$ için $(C r \log w)^w$ sınırını verir ve @thm:sunf-log-bound içindeki açık sabit, D4'teki açık sabit 16'dan gelir.

::: pitfall pit:sunf-spread-limit (Yayılmış aileler logaritmayı kaldıramaz)
@eq:sunf-fknp sınırı, daha büyük bir sabitle bile, logaritma olmadan yanlıştır. Her biri $m$ noktalı $w$ bloktan oluşan blok ailesinde yayılma parametresi $\frac 1m$ olur. Yoğunluğu $p$ olan rastgele bir küme, $w$ bloğun hepsiyle $(1 - (1-p)^m)^w$ olasılıkla kesişir ve $pm$ en az yaklaşık $\log w$ kadar olmadıkça bu olasılık küçüktür. Sanının bir ispatı, yayılmış bir ailenin ayrık üyelerini bulmak için başka bir yol gerektirir.
:::

OpenAI'ın 24 Kasım 2026 tarihli bir ön baskısı, ayçiçeği sanısının bir ispatını, büyüklüğü tam olarak $w$ olan kümeler hakkındaki önerme için Lean'de biçimsel bir ispatla birlikte verdiğini iddia eder [@openai2026b]. Bu satırların yazıldığı sırada hakem denetiminden geçmemiştir ve bu bölüm onu kullanmaz.

::: check chk:sunf-history
1. $r = 3$ için $b_3(w)$ değerini $w = 2047$ ve $w = 2048$ için hesaplayın. @eq:sunf-log-bound sınırının kendisi hangi çarpanla değişir?
2. $a_r(w)$ neden $w$'ye göre artandır?
3. @thm:sunf-log-bound, her biri 100 noktalı $2^{700}$ kümeden oluşan bir ailede üç taç yapraklı bir ayçiçeği verir mi? Erdős ve Rado'nun sınırı verir mi?
:::
