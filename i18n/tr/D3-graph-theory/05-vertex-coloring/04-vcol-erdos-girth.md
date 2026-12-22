---
title: Büyük çevre ve büyük kromatik sayı
source: content/D3-graph-theory/05-vertex-coloring/04-vcol-erdos-girth.md
source_hash: "ffe45321"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çevresi büyük olan bir çizge, her köşenin yakınında bir ağaca benzer: çevre $2r + 1$'den büyükse, bir köşenin etrafındaki $r$ yarıçaplı top bir ağaçtır. Ağaçlar iki renk ister. 1959'da P. Erdős, bir çizgenin her köşenin yakınında bir ağaca benzeyip yine de çok renk gerektirebileceğini ispatladı [@erdos1959]. Onun ispatı, D1, Bölüm 13'ün notlarındaki sözü tutar. İspat bir rastgele çizge ve yalnızca D1, Bölüm 15'teki sonlu olasılığı kullanır.

::: theorem thm:vcol-erdos-girth (Erdős'ün çevre ve kromatik sayı teoremi) {lean="none: Mathlib has the random graph G(V, p), but not the bounds on short cycles and independent sets in it"}
$k \ge 1$ ve $g \ge 3$ olan her $k$ ve $g$ tam sayısı için, çevresi $g$'den büyük ve kromatik sayısı $k$'den büyük bir çizge vardır.
:::

## Rastgele çizge

$n$ sayısını ve $0 < p < 1$ olan bir $p$ sayısını sabitleyin. $N = \binom{n}{2}$ olsun. $\mathcal{G}(n, p)$ uzayı, $\{1, \dots, n\}$ köşe kümesi üzerindeki bütün $2^N$ çizgeden oluşur ve $m$ ayrıtlı bir çizgenin ağırlığı şudur:
$$ p^m (1 - p)^{N - m} . $$
Her köşe ikilisi için bir kez atılan ve ikiliyi $p$ olasılıkla bir ayrıt yapan bir madenî para düşünün. Binom teoremine göre ağırlıkların toplamı $(p + (1 - p))^N = 1$ olur, yani bu, D1'deki gibi bir sonlu olasılık uzayıdır.

::: lemma lem:vcol-random-pairs (Rastgele çizgede sabit ikililer) {lean="none: Mathlib has the random graph G(V, p) and the probability of one graph, but not the probability that all pairs of a set are edges"}
$F$, $f$ tane köşe ikilisinden oluşan bir küme olsun. $\mathcal{G}(n, p)$ içinde $F$'nin bütün ikililerinin ayrıt olma olasılığı $p^f$, $F$'nin hiçbir ikilisinin ayrıt olmama olasılığı $(1 - p)^f$'dir.
:::

::: proof
$F$'nin bütün ikililerini içeren bir çizge, $F$ ile diğer $N - f$ ikiliden oluşan bir $E'$ kümesinin birleşimidir. Ağırlığı $p^f \cdot p^{\lvert E' \rvert} (1 - p)^{N - f - \lvert E' \rvert}$ olur. Bütün $E'$ kümeleri üzerinden toplam $p^f (p + 1 - p)^{N - f} = p^f$ eder. İkinci iddia aynı biçimde çıkar.
:::

## İspat

Fikir iki adımdan oluşur. Önce, uygun $p$ ile seçilen bir rastgele çizgenin, pozitif bir olasılıkla az sayıda kısa döngüsü olur ve büyük bir bağımsız kümesi olmaz. Sonra her kısa döngüden bir köşe çıkarırız. Buna [silme yöntemi]{.idx} denir. @fig:vcol-girth ikinci adımı küçük bir örnekte gösteriyor.

::: figure fig:vcol-girth {fig=d3-vcol-girth width=1.0}
14 köşeli ve $p = 0.2$ olan bir rastgele çizgede silme yöntemi. (a) Kalın ayrıtlar 3 ve 4 uzunluğundaki döngüleri oluşturur ve her birinden içi boş bir köşe seçilmiştir. (b) İçi boş köşeler olmadan çizgenin çevresi 5 olur.
:::

::: proof
$0 < \theta < 1/g$ olan bir $\theta$ sayısını sabitleyin ve $p = n^{\theta - 1}$ olsun. $n$'yi büyük alırız ve her adımda ne kadar büyük olması gerektiğini söyleriz.

*Kısa döngüler.* $X$, rastgele çizgedeki uzunluğu en çok $g$ olan döngülerin sayısı olsun. $K_n$ içinde $i$ uzunluğunda bir döngü, birbirinden farklı $i$ köşeden oluşan bir diziyle verilir, bu yüzden $K_n$ içinde bunlardan en çok $n^i$ tane vardır. @lem:vcol-random-pairs ile her biri rastgele çizgede $p^i$ olasılıkla bulunur. Beklenen değerin doğrusallığına göre (@thm:linearity-expectation-finite, @eq:dp-count-mean biçiminde),
$$ \mathbb{E}[X] \le \sum_{i=3}^{g} n^i p^i = \sum_{i=3}^{g} n^{\theta i} \le g \, n^{\theta g} . $$
Markov eşitsizliğine göre (@prop:dp-markov),
$$ \mathbb{P}\left( X \ge \frac{n}{2} \right) \le \frac{2 \, \mathbb{E}[X]}{n} \le 2 g \, n^{\theta g - 1} . $$
$\theta g < 1$ olduğundan sağ taraf 0'a yakınsar. Bu yüzden büyük $n$ için $1/2$'den küçüktür.

*Bağımsız kümeler.* $a = \lceil 3 \ln n / p \rceil$ olsun ve $Y$, $a$ büyüklüğündeki bağımsız kümelerin sayısı olsun. $a$ köşeli bir küme, $\binom{a}{2}$ ikilisinin hiçbiri ayrıt olmadığında bağımsızdır. @lem:vcol-random-pairs, $\binom{n}{a} \le n^a$ ve $1 - p \le e^{-p}$ ile,
$$ \mathbb{E}[Y] = \binom{n}{a} (1 - p)^{\binom{a}{2}} \le n^a e^{-p a (a - 1)/2} = \left( n \, e^{-p (a - 1)/2} \right)^a . $$
Burada $p(a - 1)/2 \ge (3 \ln n - p)/2 \ge \tfrac{3}{2} \ln n - \tfrac{1}{2}$ olur, bu yüzden taban en çok $e^{1/2} n^{-1/2}$'dir. $n \ge 3$ için taban 1'den küçüktür, dolayısıyla $\mathbb{E}[Y] \le e^{1/2} n^{-1/2}$ olur ve bu değer büyük $n$ için $1/2$'den küçüktür. Markov eşitsizliğine göre $\mathbb{P}(\alpha \ge a) = \mathbb{P}(Y \ge 1) \le \mathbb{E}[Y] < 1/2$.

*Silme.* İki kötü olayın her birinin olasılığı $1/2$'den küçüktür, bu yüzden pozitif bir olasılıkla ikisi de gerçekleşmez. $X < n/2$ ve $\alpha(G) < a$ olan bir $G$ çizgesi seçin. Uzunluğu en çok $g$ olan her döngüden bir köşe çıkarın. Geriye kalan $G'$ çizgesinin $n/2$'den çok köşesi vardır ve uzunluğu en çok $g$ olan hiçbir döngüsü yoktur. $G'$ içindeki bir bağımsız küme $G$ içinde de bağımsızdır, bu yüzden $\alpha(G') < a$ olur. @eq:vcol-bounds ile,
$$ \chi(G') \ge \frac{\lvert V(G') \rvert}{\alpha(G')} > \frac{n/2}{a} \ge \frac{n}{2 (3 n^{1 - \theta} \ln n + 1)} \ge \frac{n^\theta}{8 \ln n} , $$
burada son adım $n \ge 3$ için geçerlidir. Sağ taraf sonsuza ıraksar, bu yüzden büyük $n$ için $k$'den büyüktür. O zaman $G'$ çizgesinin çevresi $g$'den büyüktür ve $\chi(G') > k$ olur.
:::

Büyük $n$ için $\mathcal{G}(n, p)$ içindeki çizgelerin çoğu iyi bir $G'$ verir, ama ispat böyle bir çizgenin nasıl kurulacağını söylemez.

::: remark rem:vcol-local-global (Boyama yerel bir özellik değildir)
Çevresi $2r + 1$'den büyük bir çizgede, $r$ yarıçaplı her top bir ağaçtır ve 2 renkle boyanabilir. Yine de @thm:vcol-erdos-girth gereğince bütün çizge $k$'den fazla renk isteyebilir. Yani hiçbir yerel bilgi kromatik sayıyı belirlemez.
:::

::: check chk:vcol-erdos-girth
1. İspat $\theta < 1/g$ koşulunu nerede kullanıyor?
2. İspat neden ayrıtları değil köşeleri çıkarıyor? Ayrıtlarda ne ters gidebilir?
3. İspattaki iki olayın her birinin olasılığı neden 1'den değil $1/2$'den küçük olacak biçimde sınırlanıyor?
:::
