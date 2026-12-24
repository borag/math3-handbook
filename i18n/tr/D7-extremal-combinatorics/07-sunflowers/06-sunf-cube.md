---
title: Küpte ayçiçekleri
source: content/D7-extremal-combinatorics/07-sunflowers/06-sunf-cube.md
source_hash: "b9a60a81"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bütün büyüklükler aynı anda

Şimdi üyelerin büyüklüğü herhangi bir sayı olabilir, ama taban kümesi $[n]$'dir. $r$ taç yapraklı bir ayçiçeği olmadan $[n]$'nin kaç alt kümesini seçebiliriz? $n \ge r - 1$ olduğunda $2^n$ alt kümenin hepsi fazladır, çünkü $\emptyset, \{1\}, \dots, \{r-1\}$ bir ayçiçeği oluşturur. $r = 3$ ve $n = 1, 2, 3, 4$ için en büyük ailelerin 2, 3, 5 ve 8 üyesi vardır; bu, eksiksiz bir aramayla bulunur.

::: example ex:sunf-cube-lower (Bir alt sınır)
$n = 3q$ olsun ve $[n]$'yi üçer noktalı $q$ bloğa bölelim. Her bloğun tam olarak iki noktasını içeren bütün kümeleri alalım. Bir blokta bunlar üç ikilidir ve bu ikililerde üç taç yapraklı bir ayçiçeği yoktur. @prop:sunf-product gereğince $q$ ailenin çarpımında da böyle bir ayçiçeği yoktur. Çarpımın $3^q = 3^{n/3}$ üyesi vardır ve $3^{1/3} = 1.442\ldots$ Demek ki bu $n$ değerleri için en büyük ailenin en az $1.442^n$ üyesi vardır.
:::

P. Erdős ve E. Szemerédi şu sanıyı ortaya attı: her $r \ge 3$ için öyle bir $c_r < 2$ sabiti vardır ki $[n]$'nin alt kümelerinden oluşan ve $r$ taç yapraklı bir ayçiçeği içermeyen bir ailenin, bütün büyük $n$ değerleri için, en çok $c_r^n$ üyesi vardır [@erdosszemeredi1978]. Bunun ayçiçeği sanısından çıkacağını gösterdiler. Sıradaki önerme, bu adımın açık sayılarla verilen bir biçimidir.

::: proposition prop:sunf-cube (Düzgün ailelerden küpe)
$r \ge 2$ ve $C \ge 1$ şöyle olsun: her $w \ge 1$ için, $C^w$'den fazla sayıda farklı $w$-kümeden oluşan her ailede $r$ taç yapraklı bir ayçiçeği vardır. $n \ge 1$ olsun ve $\mathcal{F}$, $[n]$'nin alt kümelerinden oluşan ve $r$ taç yapraklı bir ayçiçeği içermeyen bir aile olsun. O zaman şu geçerlidir:
$$ \lvert \mathcal{F} \rvert \le 4 \cdot 2^{(1-c)n} , \qquad c = \min \Big( \frac{1}{6C}, \; 0.08 \Big) . $$ {#eq:sunf-cube}
:::

::: proof
Plan: ortadaki $a$ büyüklükleri için, bir $A$ üyesi ile $A$'nın $a - w$ noktalı bir alt kümesinden oluşan ikilileri sayarız. Alt kümenin linki, ayçiçeği içermeyen $w$-düzgün bir ailedir, bu yüzden küçüktür. Öbür büyüklükler toplamda az sayıda küme verir.

*Adım 1, orta kısım.* $\frac n3 \le a \le \frac{2n}{3}$ olsun ve $\mathcal{F}_a$, $\mathcal{F}$'nin $a$ noktalı üyelerinin ailesi olsun. $w = \lfloor \frac{n}{6C} \rfloor$ olsun. O zaman $w \le \frac n6 \le a$ olur. Önce $w \ge 1$ olduğunu varsayalım. $S \subseteq A \in \mathcal{F}_a$ ve $\lvert S \rvert = a - w$ koşullarını sağlayan $(S, A)$ ikililerini sayarız. Her $A$, $\binom aw$ ikilide yer alır. Her $S$ için $A \setminus S$ kümeleri, $r$ taç yapraklı bir ayçiçeği içermeyen $w$-düzgün bir aile oluşturur, bu yüzden bunların sayısı en çok $C^w$'dir. Buradan şu çıkar:
$$ \lvert \mathcal{F}_a \rvert \binom aw \le \binom{n}{a-w} \, C^w . $$
Aynı sayım $[n]$ içindeki bütün $a$-kümeler için $\binom na \binom aw = \binom{n}{a-w} \binom{n-a+w}{w}$ verir, çünkü her $S$, $a$ noktalı $\binom{n-a+w}{w}$ kümenin içindedir. Bölersek şunu elde ederiz:
$$ \lvert \mathcal{F}_a \rvert \le \binom na \, \frac{C^w}{\binom{n-a+w}{w}} . $$ {#eq:sunf-cube-level}
Paydadaki binom katsayısı, $\frac{n-a+i}{i}$ sayılarının $i = 1, \dots, w$ için çarpımıdır. En küçük çarpan sonuncusudur ve $n - a \ge \frac n3 \ge 2Cw$ olur. Böylece
$$ \binom{n-a+w}{w} \ge \Big( \frac{n-a+w}{w} \Big)^w \ge (2C)^w , $$
ve $\lvert \mathcal{F}_a \rvert \le 2^{-w} \binom na$ elde edilir. $w = 0$ için de bu geçerlidir. Ortadaki bütün $a$ değerleri üzerinden toplam en çok $2^{n-w}$'dir. $w > \frac{n}{6C} - 1$ olduğundan bu toplam en çok $2 \cdot 2^{(1-c)n}$'dir.

*Adım 2, dıştaki büyüklükler.* $a \le \frac n3$ için $1 \le 2^{n/3 - a}$ olur. Buradan şu çıkar:
$$ \sum_{0 \le a \le n/3} \binom na \le \sum_{a=0}^{n} \binom na \, 2^{n/3 - a} = 2^{n/3} \Big( \frac 32 \Big)^n = 2^{\beta n} , \qquad \beta = \log_2 3 - \frac 23 = 0.9182\ldots $$
$a \ge \frac{2n}{3}$ büyüklükleri de aynısını verir, çünkü $\binom na = \binom{n}{n-a}$. Hepsi birlikte en çok $2 \cdot 2^{\beta n} \le 2 \cdot 2^{(1-c)n}$ küme eder, çünkü $1 - c \ge 0.92 > \beta$. İki adımın toplamı @eq:sunf-cube eşitsizliğidir.
:::

İspat, varsayımı yalnızca bir $w$ için kullanır ve bu $w$ en çok $n$'dir. Bu yüzden elimizdeki sınırı yerine koyabiliriz.

::: corollary cor:sunf-cube-log (Sanı gerektirmeyen bir sınır)
$r \ge 2$ ve $n \ge 1$ olsun. $[n]$'nin alt kümelerinden oluşan ve $r$ taç yapraklı bir ayçiçeği içermeyen bir ailenin üye sayısı en çok şudur:
$$ 4 \cdot 2^{\, n - n / (192 \, r (\lfloor \log_2 n \rfloor + 1))} $$
:::

::: proof
$C = 32 r (\lfloor \log_2 n \rfloor + 1)$ olsun. @thm:sunf-log-bound gereğince, $1 \le w \le n$ için, $C^w$'den fazla sayıda farklı $w$-kümeden oluşan her ailede $r$ taç yapraklı bir ayçiçeği vardır. @prop:sunf-cube için verilen ispat buna yalnızca $w = \lfloor \frac{n}{6C} \rfloor \le n$ için gerek duyar. Burada $\frac{1}{6C} \le \frac{1}{384} < 0.08$, dolayısıyla $c = \frac{1}{6C}$ olur.
:::

Demek ki seçilen kümelerin bütün $2^n$ alt küme içindeki payı, $\frac 1n$'nin her kuvvetinden daha hızlı 0'a yakınsar, ama sınır üstel olarak küçük değildir. Küçük $n$ için bu sınır hiçbir şey söylemez: yalnızca $n > 384 \, r \, (\lfloor \log_2 n \rfloor + 1)$ için $2^n$'den küçüktür ve $r = 3$ için bu koşul bütün $n \le 16\,128$ değerlerinde yanlıştır.

::: pitfall pit:sunf-cube-uniform (Düzgün aileler için bir sınır tek başına yetmez)
$f_r(a) \le C^a$ sınırlarını bütün $a \le n$ büyüklükleri üzerinden toplamak denenebilir. Toplam yaklaşık $C^n$'dir ve $C \ge 2$ için bu, $2^n$'den daha iyi değildir. İspat, sınırı yalnızca linklerin küçük $w$ büyüklüğü için kullanır; orada $C^w$, $\binom{n-a+w}{w}$ ile karşılaştırıldığında küçüktür.
:::

## Üç taç yaprağı ve daha fazlası

Üç taç yaprağı için sanı bir teoremdir. E. Naslund ve W. Sawin 2017'de polinom yöntemiyle, böyle bir ailenin en çok $3(n+1) \sum_{k \le n/3} \binom nk$ üyesi olduğunu ispatladı [@naslundsawin2017]. Bu sayı en çok $(1.89 + o(1))^n$'dir. İspatı Bölüm 9 verir (@thm:capm-naslund-sawin). Bu ispat, bu bölümdeki düzgün aileler için sınırları kullanmaz ve $r \ge 4$ için işe yaramaz.

M. Bucić, F. He ve H. Lee'nin 19 Ekim 2026 tarihli bir ön baskısı, Erdős ve Szemerédi'nin sanısını her $r \ge 3$ için ispatladığını ileri sürüyor [@bucichelee2026]. Bu satırların yazıldığı sırada ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz.

::: check chk:sunf-cube
1. $[2]$'nin üç alt kümesinden oluşan ve üç taç yapraklı bir ayçiçeği içermeyen bir aile bulun ve dört alt kümenin hepsini birlikte almanın işe yaramadığını gösterin.
2. @prop:sunf-cube içinde $C = 10$ olsun. Sınır nedir ve hangi $n$ değerleri için $2^n$'den küçüktür?
3. @prop:sunf-cube için verilen ispatın hangi adımı, söz konusu ailenin bütün kümelerinin aynı büyüklükte olmasını gerektirir?
:::
