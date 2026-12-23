---
title: "Asimptotik görünüm"
source: content/D5-coding-theory/04-bounds/06-cbd-asymptotic.md
source_hash: "17a84c33"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

100 uzunluğu için her sınır bir sayıdır. Uzun kodlar için oranları karşılaştırırız ve her sınır bir eğri olur. $q$'yu ve $0 < \delta < 1$ olan bir $\delta$ göreli uzaklığını sabitleyin ve şöyle yazın:
$$ \alpha_q(\delta) = \limsup_{n \to \infty} \frac{1}{n} \log_q A_q(n, \lceil \delta n \rceil) . $$ {#eq:cbd-alpha}
Bu, göreli uzaklığı en az $\delta$ olan, istenildiği kadar uzun kodların yaklaşabildiği en iyi orandır. Önceki gibi $\theta = 1 - 1/q$'dur ve $h_q$, $q$'lu entropi fonksiyonudur (@def:chan-entropy).

::: theorem thm:cbd-asymptotic (Uzun kodlar için sınırlar) {lean="none: rests on thm:chan-ball-entropy"}
$q \ge 2$ ve $0 < \delta < \theta$ olsun.

1. Her $n \ge 1$ için $A_q(n, \lceil \delta n \rceil) \ge q^{(1 - h_q(\delta)) n}$'dir. $q$ bir asal kuvveti ve $\delta n > 1$ ise $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan bir doğrusal kodun göreli uzaklığı en az $\delta$, oranı en az $1 - h_q(\delta)$'dır.
2. Bu bölümün üst sınırları şunu verir:
$$ \alpha_q(\delta) \le \min \Bigl\{ 1 - \delta , \; 1 - h_q\Bigl( \frac{\delta}{2} \Bigr) , \; 1 - \frac{\delta}{\theta} \Bigr\} . $$ {#eq:cbd-asymptotic-upper}

Demek ki $1 - h_q(\delta) \le \alpha_q(\delta)$'dır ve $\alpha_q(\delta)$, parantez içindeki üç sayının her birinden küçük ya da ona eşittir.
:::

::: proof
$d = \lceil \delta n \rceil$ yazın; böylece $1 \le d \le n$ ve $d - 1 < \delta n \le d$ olur.

*Alt sınır.* $x = (d - 1)/n$ olsun. O zaman $0 \le x < \delta < \theta$'dır. @thm:chan-ball-entropy gereğince ve $h_q$ fonksiyonu $[0, \theta]$ üzerinde arttığı için (@prop:chan-entropy-increasing)
$$ V_q(n, d - 1) \le q^{h_q(x) n} \le q^{h_q(\delta) n} . $$ {#eq:cbd-ball-upper}
Şimdi @thm:cbd-gv birinci iddiayı verir.

Doğrusal kod için $\delta n > 1$ koşulu $d \ge 2$ verir. @thm:cbd-varshamov teoreminin koşulu $k = 1$ için sağlanır, çünkü $d - 2 < n - 1$'dir ve yarıçapı $n - 1$'den küçük olan bir yuvar, uzunluğu $n - 1$ olan kelimelerin bütün uzayı değildir. $k \le n - 1$, koşulun sağlandığı en büyük boyut olsun. O zaman $V_q(n - 1, d - 2) \ge q^{n - k - 1}$'dir. $k < n - 1$ için bunun nedeni koşulun $k + 1$ için bozulmasıdır; $k = n - 1$ için ise sağ taraf 1'dir. Sonra, 0 etrafındaki $d - 1$ yarıçaplı yuvarın kelimelerini son harflerine göre ayırın. Bu harf sıfırdan farklı $q - 1$ harften biriyse, geri kalanın ağırlığı en çok $d - 2$'dir. 0 ise, geri kalanın ağırlığı en çok $d - 1$'dir. Demek ki
$$ V_q(n, d - 1) = V_q(n - 1, d - 1) + (q - 1) V_q(n - 1, d - 2) \ge q \, V_q(n - 1, d - 2) \ge q^{n - k} . $$ {#eq:cbd-ball-split}
@eq:cbd-ball-upper ile $q^k \ge q^n / V_q(n, d - 1) \ge q^{(1 - h_q(\delta)) n}$ elde ederiz.

*Singleton.* @thm:cbd-singleton gereğince $\frac{1}{n} \log_q A_q(n, d) \le 1 - \delta + 1/n$'dir ve $1/n \to 0$ olur.

*Hamming.* $t = \lfloor (d - 1)/2 \rfloor$ olsun. O zaman $t \ge (d - 2)/2 \ge \delta n/2 - 1$ ve $t < n/2 \le \theta n$'dir. $n \ge 2/\delta$ için $0 \le \delta/2 - 1/n \le t/n \le \theta$ olur. @thm:chan-ball-entropy teoremindeki alt kestirim ve $h_q$'nun monotonluğu şunu verir:
$$ V_q(n, t) \ge \frac{1}{n + 1} \, q^{h_q(t/n) n} \ge \frac{1}{n + 1} \, q^{h_q(\delta/2 - 1/n) n} . $$
Demek ki @thm:cbd-hamming gereğince
$$ \frac{1}{n} \log_q A_q(n, d) \le 1 - h_q\Bigl( \frac{\delta}{2} - \frac{1}{n} \Bigr) + \frac{\log_q (n + 1)}{n} . $$ {#eq:cbd-hamming-rate}
$n \to \infty$ iken son terim 0'a yakınsar ve $h_q$ süreklidir, dolayısıyla sağ taraf $1 - h_q(\delta/2)$'ye yakınsar.

*Plotkin.* $(d - 1)/\theta < \delta n/\theta < n$'dir, dolayısıyla @eq:cbd-plotkin-short, $d \ge \delta n$ ve $1/\theta \le 2$ olduğu için, $m > (d - 1)/\theta - 1 \ge \delta n/\theta - 3$ ile geçerlidir. Demek ki $\frac{1}{n} \log_q A_q(n, d) \le 1 - \delta/\theta + (\log_q n + 3)/n$'dir ve son terim 0'a yakınsar.
:::

@fig:cbd-asymptotic, $q = 2$ için sınırları gösterir. Alt sınır her uzunluk için, hata terimi olmadan doğrudur. Üst sınırların hata terimleri vardır, çünkü kısa bir kodun oranı limit eğrisinin üstünde olabilir. $[7, 4, 3]$ kodu için $\delta = 3/7$ ve $R = 4/7 \approx 0.571$'dir, oysa $1 - 2\delta = 1/7$'dir.

::: figure fig:cbd-asymptotic {fig=d5-cbd-asymptotic width=1}
Uzun ikili kodlar için sınırlar. $\alpha_2$'nin eğrisi, kalın eğri ile öteki eğrilerin en alttakisi arasındadır. Gölgeli bölgede kodlar vardır. Kesikli eğri ve noktalı kesikli eğri aşağıda ispatsız olarak ifade edilmiştir.
:::

$q = 2$ için Hamming sınırı küçük $\delta$'larda Plotkin sınırından iyidir ve iki eğri $\delta \approx 0.313$'te kesişir. $\theta < 1$ olduğu için Singleton sınırı her $q$ için Plotkin doğrusunun üstündedir. Büyük $q$ için aradaki fark küçüktür.

## Daha iyi üst sınırlar

Resimde iki üst sınır daha çizilmiştir. Birincisi, Hamming sınırını her $\delta$ için iyileştirir. P. Elias ve L. A. Bassalygo onu birbirinden bağımsız olarak buldu.

::: proposition prop:cbd-elias (Elias-Bassalygo sınırı, ispatsız) {lean="none: rests on prop:ldec-elias-bassalygo"}
$q \ge 2$ ve $0 < \delta < \theta$ olsun. O zaman
$$ \alpha_q(\delta) \le 1 - h_q\bigl( \theta - \sqrt{\theta (\theta - \delta)} \bigr) . $$ {#eq:cbd-elias}
$q = 2$ için parantez içindeki sayı $\frac{1}{2} (1 - \sqrt{1 - 2\delta})$'dır.
:::

Bölüm 13 bunu, bir yuvardaki kod kelimelerinin sayısı için, listeyle çözmeyi de sınırlayan bir sınırdan ispatlar.

::: proposition prop:cbd-mrrw (McEliece, Rodemich, Rumsey ve Welch sınırı, ispatsız) {lean="none: needs the asymptotic behaviour of the zeros of the Krawtchouk polynomials, which Mathlib does not have"}
$0 < \delta < 1/2$ için
$$ \alpha_2(\delta) \le h\Bigl( \frac{1}{2} - \sqrt{\delta (1 - \delta)} \Bigr) . $$ {#eq:cbd-mrrw}
:::

1977'de bulunan bu sınır, Bölüm 10'un polinomlarıyla, doğrusal programlamadan gelir [@mceliece1977]. $\delta > 0.150$ için Elias-Bassalygo sınırının altında, daha küçük $\delta$ için üstündedir. Tablo ikili kodlar için değerleri karşılaştırır.

| $\delta$ | Gilbert-Varshamov | Singleton | Plotkin | Hamming | Elias-Bassalygo | @eq:cbd-mrrw |
|:--|:--|:--|:--|:--|:--|:--|
| $0.1$ | $0.531$ | $0.900$ | $0.800$ | $0.714$ | $0.702$ | $0.722$ |
| $0.2$ | $0.278$ | $0.800$ | $0.600$ | $0.531$ | $0.492$ | $0.469$ |
| $0.3$ | $0.119$ | $0.700$ | $0.400$ | $0.390$ | $0.312$ | $0.250$ |
| $0.4$ | $0.029$ | $0.600$ | $0.200$ | $0.278$ | $0.150$ | $0.081$ |

Sonraki algoritma bu sayıları hesaplar.

::: algorithm alg:cbd-curves (Sınırların eğrileri)
Girdi: $q \ge 2$ ve $0 < \delta < \theta$. Çıktı: $\alpha_q(\delta)$ için alt sınır ve üst sınırlar.

1. $h_q(x)$'i, $0 \log_q 0$ terimleri için 0 değeriyle, @def:chan-entropy ile hesaplayın.
2. Alt sınır olarak $1 - h_q(\delta)$'yı döndürün.
3. Üst sınırlar olarak $1 - \delta$, $1 - h_q(\delta/2)$, $1 - \delta/\theta$'yı, @eq:cbd-elias eşitsizliğinin sağ tarafını ve $q = 2$ için @eq:cbd-mrrw eşitsizliğinin sağ tarafını döndürün.
:::

::: lean alg:cbd-curves
:::

```go file=examples/D5/bounds/bounds.go region=curves
theta := 1 - 1/float64(q)
c := Curves{
    GV:        1 - Entropy(q, delta),
    Singleton: 1 - delta,
    Hamming:   1 - Entropy(q, delta/2),
    Plotkin:   1 - delta/theta,
    Elias:     1 - Entropy(q, theta-math.Sqrt(theta*(theta-delta))),
    MRRW:      math.NaN(),
}
if q == 2 {
    c.MRRW = Entropy(2, 0.5-math.Sqrt(delta*(1-delta)))
}
return c
```

## Asimptotik olarak iyi kodlar

::: definition def:cbd-asymptotically-good (Asimptotik olarak iyi aile)
$C_1, C_2, \dots$, sabit bir alfabe üzerinde, uzunlukları sonsuza ıraksayan kodlar olsun. Her $C_i$'nin oranının en az $R_0$ ve göreli uzaklığının en az $\delta_0$ olduğu, bütün kodlar için ortak $R_0 > 0$ ve $\delta_0 > 0$ sayıları varsa bu kodlara **asimptotik olarak iyi kod ailesi** (asymptotically good family of codes) denir.
:::

::: lean def:cbd-asymptotically-good
:::

Böyle kodlar her uzunlukta sembollerinin sabit bir kesrinde ileti taşır ve konumların sabit bir kesrine kadar hatayı düzeltir. @thm:cbd-asymptotic gereğince her $q$ için vardırlar. Daha fazlasını söyleyebiliriz: doğrusal kodların büyük bölümü böyle aileler oluşturur.

::: proposition prop:cbd-random-good (Rastgele doğrusal kodlar iyidir) {lean="none: rests on prop:cbd-random-linear"}
$q$ bir asal kuvveti, $0 < \delta < \theta$ ve $0 < \varepsilon < 1 - h_q(\delta)$ olsun. $n$, $k = \lfloor (1 - h_q(\delta) - \varepsilon) n \rfloor \ge 1$ olacak kadar büyük olsun. O zaman düzgün dağılımlı rastgele bir $[n, k]_q$ kodunun göreli uzaklığı en az $1 - q^{-\varepsilon n}$ olasılıkla en az $\delta$'dır.
:::

::: proof
$d_0 = \lceil \delta n \rceil$ olsun. Uzaklık bir tam sayıdır, dolayısıyla ancak ve ancak en az $d_0$ ise en az $\delta n$'dir. $k \le n$ olduğu için $(q^k - 1)/(q^n - 1) \le q^{k - n}$'dir. @prop:cbd-random-linear ve @eq:cbd-ball-upper gereğince daha küçük bir uzaklığın olasılığı en çok şudur:
$$ q^{k - n} \, V_q(n, d_0 - 1) \le q^{k - n + h_q(\delta) n} \le q^{-\varepsilon n} . $$
:::

Büyük $n$ için $k/n$ oranı $1 - h_q(\delta) - \varepsilon$'a istediğimiz kadar yakındır, dolayısıyla bu kodlar Gilbert-Varshamov eğrisine yaklaşır. $q = 2$, $\delta = 0.11$ ve $\varepsilon = 0.05$ için oran yaklaşık $0.45$'tir. $n = 1000$ için rastgele bir kod en çok $2^{-50}$ olasılıkla 110 uzaklığına erişemez.

Ama rastgele bir kod hızlı bir çözücü vermez ve Bölüm 2, genel bir doğrusal kodu çözmenin zor olduğunu gösterdi. Çektiğimiz kodun güvence altına alınan uzaklığı taşıdığını kontrol etmek de zordur.

## Büyük alfabeler

Büyük $q$ için sınırlar birbirine yaklaşır. $x \log_q (q - 1) \le x$ ve $h_q(x)$'in geri kalanı $h(x)/\log_2 q$ olduğu için
$$ 1 - \delta - \frac{1}{\log_2 q} \le 1 - h_q(\delta) \le \alpha_q(\delta) \le 1 - \delta . $$ {#eq:cbd-large-q}
Demek ki her sabit $\delta$ için, $q \to \infty$ iken $\alpha_q(\delta)$'nın limiti Singleton doğrusudur (@fig:cbd-qary). Doğruya uzaklık yavaş azalır. $q = 256$ ve $\delta = 1/2$ için alt sınır $0.375$'tir ve doğru $0.5$'tedir.

::: figure fig:cbd-qary {fig=d5-cbd-qary width=1}
Dört alfabe için $1 - h_q(\delta)$ Gilbert-Varshamov eğrileri ve Singleton doğrusu. $q$ büyüdükçe eğriler doğruya doğru yükselir.
:::

::: check chk:cbd-asymptotic
1. $\mathbb{F}_2$ üzerinde uzunluğu 1000, $d = 200$ ve oranı $0.25$ olan kodlar var mıdır? $\delta = 0.2$ ve oranı $0.55$ olan, istenildiği kadar uzun kodlar var mıdır?
2. Uzunluğu $1, 2, 3, \dots$ olan tekrar kodları asimptotik olarak iyi bir aile midir?
3. @thm:cbd-asymptotic teoreminin alt sınırı neden $\delta < \theta$ koşuluna ihtiyaç duyar?
:::
