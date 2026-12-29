---
title: Karşıt ve sonsuz beklenen değer
source: content/P3-probability-theory/04-strong-law/06-slaw-converse.md
source_hash: "f48a3c2e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:slaw-iid-truncation ile verilen güçlü yasa, sonlu bir ortalama ister. Bu kısım, bu koşulun atılamayacağını gösterir. Önce koşul olmadığında ne olduğuna bakalım.

::: example ex:slaw-cauchy-means (Cauchy değişkenlerinin birikimli ortalamaları)
Standart Cauchy dağılımının yoğunluğu $1 / (\pi (1 + x^2))$ ifadesidir. Dağılım $0$ etrafında simetriktir, ama $|x| / (1 + x^2)$ integrallenebilir olmadığı için $\mathbb{E}[|X|] = \infty$ olur. Program bu dağılımdan, $U$ düzgün olmak üzere $\tan(\pi (U - \frac12))$ ile örnek alır ve üç tohum için $S_n / n$ birikimli ortalamalarını yazdırır:

| tohum | $n = 10$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
| --- | --- | --- | --- | --- | --- | --- |
| $7$ | $1.931$ | $-2.005$ | $-0.179$ | $-1.404$ | $-7.801$ | $-5.350$ |
| $8$ | $0.570$ | $1.083$ | $-0.248$ | $-0.475$ | $0.299$ | $-0.105$ |
| $9$ | $2.463$ | $521.477$ | $61.459$ | $5.996$ | $1.132$ | $-12.360$ |

Aynı tohumlarla standart normal değişkenlerin birikimli ortalamaları, $n = 10^6$ için $-0.0005$, $0.0011$ ve $-0.0002$'dir. Cauchy ortalamaları yerleşmez. $9$ tohumunda ilk $100$ değer arasındaki $5 \cdot 10^4$ civarındaki tek bir değer ortalamayı $521$'e taşır ve sonraki değerler onu ancak yavaşça geri çeker. @fig:slaw-cauchy iki türlü birikimli ortalamayı çizer.
:::

::: figure fig:slaw-cauchy {fig=p3-slaw-cauchy width=1.0 panels=2}
$n$ en çok $10^5$ olmak üzere $S_n / n$ birikimli ortalamaları, $\log_{10} n$'ye karşı çizilmiştir; her panelde tohumlanmış beş yol vardır. (a) Standart normal değişkenler: yollar $0$'a yaklaşır. (b) Standart Cauchy değişkenler: yollar tek büyük değerlerde sıçrar ve yaklaşmaz. (b) panelinin dikey ölçeği $\pm 10$'da kesilmiştir.
:::

$9$ tohumlu yolun davranışı bir rastlantı değil, kuraldır. Bölüm 6, karakteristik fonksiyonlarla her $n$ için $S_n / n$'nin dağılımının standart Cauchy dağılımı olduğunu gösterir. Yani bir milyon Cauchy değerinin ortalamasını almak, $0$ merkezi için tek bir değerden daha iyi bir kestirim vermez.

## Güçlü yasanın karşıtı

::: theorem thm:slaw-converse (Güçlü yasanın karşıtı)
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun ve $\mathbb{E}[|X_1|] = \infty$ olsun. O zaman şu geçerlidir:
$$ \limsup_{n \to \infty} \frac{|S_n|}{n} = \infty \quad \text{hemen hemen kesin olarak.} $$
:::

::: proof
$C > 0$ sabitleyin ve $Y = |X_1| / C$ alın, böylece $\mathbb{E}[Y] = \infty$ olur. @prop:fub-tail-formula gereğince şu geçerlidir:
$$ \infty = \mathbb{E}[Y] = \int_0^\infty \mathbb{P}(Y > t) \, dt \le \sum_{n \ge 0} \mathbb{P}(Y > n) , $$
çünkü $n \le t < n + 1$ için $\mathbb{P}(Y > t) \le \mathbb{P}(Y > n)$ olur. $A_n = \{|X_n| > C n\}$ olaylarında $\mathbb{P}(A_n) = \mathbb{P}(Y > n)$ olduğundan ve yukarıdaki toplamın $n = 0$ terimi en çok $1$ olduğundan $\sum_{n \ge 1} \mathbb{P}(A_n) = \infty$ bulunur. Bu olaylar bağımsızdır, bu yüzden @thm:borel-cantelli-second gereğince, hemen hemen kesin olarak sonsuz sayıda tanesi gerçekleşir.

Şimdi $X_n = S_n - S_{n-1}$ olduğundan $|X_n| \le |S_n| + |S_{n-1}|$ olur. $A_n$ üzerinde iki terimden biri $C n / 2$'den büyüktür. Yani $|S_n| / n > C/2$ olur, ya da $n \ge 2$ ve $|S_{n-1}| / (n-1) > |S_{n-1}| / n > C/2$ olur, çünkü $S_0 = 0$'dır. Dolayısıyla hemen hemen kesin olarak $\limsup_n |S_n| / n \ge C/2$ olur. $C = 1, 2, 3, \ldots$ alın ve olasılığı $1$ olan sayılabilir sayıda olayın kesişimini alın.
:::

::: lean thm:slaw-converse
:::

@prop:slaw-iid-truncation ile birlikte bu teorem, bağımsız ve aynı dağılımlı diziler için eksiksiz bir cevap verir. $S_n / n$ hemen hemen kesin olarak sonlu bir $c$ limitine yakınsıyorsa $\mathbb{E}[|X_1|] < \infty$ olur ve bu durumda $c = \mathbb{E}[X_1]$ olur. Cauchy dağılımı bu koşulu sağlamaz ve birikimli ortalamaları @ex:slaw-cauchy-means örneğindeki gibi davranır.

::: pitfall pit:slaw-symmetric-centre (Simetrik bir dağılımın ortalaması olmayabilir)
Simetrik bir dağılımın merkezi $0$'dır ve merkezi örneklem ortalamasıyla kestirmek çekicidir. Cauchy dağılımı için bu yöntem @thm:slaw-converse gereğince bozulur. @exr:slaw-cauchy-median alıştırmasının gösterdiği gibi, Cauchy dağılımı için örneklem ortancası ise merkeze yakınsar. Güçlü yasa simetrik bir dağılım değil, sonlu bir ortalama ister.
:::

## Ortalaması sonsuz olan negatif olmayan değişkenler

Negatif olmayan bir dizide sonsuz ortalamanın etkisi daha basittir: birikimli ortalamalar sonsuza ıraksar.

::: proposition prop:slaw-infinite-mean (Sonsuz ortalamalar)
$X_1, X_2, \ldots$ bağımsız, aynı dağılımlı ve negatif olmayan olsun ve $\mathbb{E}[X_1] = \infty$ olsun. O zaman hemen hemen kesin olarak $S_n / n \to \infty$ olur.
:::

::: proof
$M > 0$ sabitleyin. $\min(X_k, M)$ değişkenleri bağımsız, aynı dağılımlı ve sınırlıdır, bu yüzden @prop:slaw-iid-truncation gereğince şu geçerlidir:
$$ \liminf_{n \to \infty} \frac{S_n}{n} \ge \lim_{n \to \infty} \frac1n \sum_{k \le n} \min(X_k, M) = \mathbb{E}[\min(X_1, M)] \quad \text{hemen hemen kesin olarak.} $$
$M = 1, 2, 3, \ldots$ büyüdükçe $\min(X_1, M)$ artarak $X_1$'e yakınsar, bu yüzden @thm:mct-monotone gereğince $\mathbb{E}[\min(X_1, M)] \to \infty$ olur. Sayılabilir çoklukta olayın kesişimini alın.
:::

::: lean prop:slaw-infinite-mean
:::

::: example ex:slaw-pareto-infinite (Ortalaması sonsuz bir Pareto dağılımı)
$x \ge 1$ için $\mathbb{P}(X > x) = x^{-0.8}$ olsun. O zaman $\mathbb{E}[X] = \infty$ olur. Program üç tohum için birikimli ortalamaları yazdırır:

| tohum | $n = 10$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
| --- | --- | --- | --- | --- | --- | --- |
| $17$ | $3.304$ | $5.826$ | $39.401$ | $107.920$ | $129.920$ | $206.998$ |
| $18$ | $58.744$ | $36.377$ | $17.397$ | $66.976$ | $46.179$ | $392.754$ |
| $19$ | $20.680$ | $11.569$ | $29.513$ | $47.366$ | $39.307$ | $125.254$ |

Ortalamalar artar, ama düzenli artmaz: büyük bir değer gelmediği sürece ortalama düşer, geldiğinde sıçrar. Böyle $n$ değerin en büyüğü yaklaşık $n^{1/0.8} = n^{1.25}$ kadardır, bu yüzden ortalama $n^{0.25}$ gibi büyür. $n = 10^2$'den $n = 10^6$'ya $n^{0.25}$ çarpanı $10$ katına çıkar ve üç ortalama sırasıyla $35.5$, $10.8$ ve $10.8$ katına çıkar.
:::

::: check chk:slaw-converse
1. $X$, $k = 1, 2, \ldots$ için $2^k$ değerini $2^{-k}$ olasılıkla alsın (St. Petersburg oyunu). @prop:slaw-infinite-mean birikimli ortalamalar hakkında ne söyler?
2. $X$ simetrik olsun ve $x \ge 1$ için $\mathbb{P}(|X| > x) = 1/x$ olsun. $S_n / n$ hemen hemen kesin yakınsar mı?
3. @thm:slaw-converse ispatında bağımsızlık nerede kullanılır?
:::
