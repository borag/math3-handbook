---
title: Wilcoxon işaretli rank testi
source: content/P2-statistics/08-rank-permutation-tests/03-perm-signed-rank.md
source_hash: "ac946811"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İşaret testi değerlerin büyüklüklerini atar. Dağılım simetrik olduğunda büyüklüklerin rankları da bilgi taşır ve bir test, düzeyi üzerinde aynı kesin denetimle bu rankları kullanabilir. Bu kısım, bu testin sıfır dağılımını bir [[probability-generating-function|üreten fonksiyonla]] hesaplar ve ondan bir kestirici türetir.

## İstatistik ve sıfır dağılımı

$X_1, \dots, X_n$, $\theta$ etrafında simetrik olan sürekli bir dağılımdan alınmış b.a.d. bir örneklem olsun ve $H_0 : \theta = 0$ hipotezini test edin. $|X_1|, \dots, |X_n|$ büyüklüklerini sıralayın ve $|X_i|$'nin rankı $R_i^+$ olsun.

::: definition def:perm-signed-rank (İşaretli rank istatistiği)
İşaretli rank istatistiği, pozitif değerlerin büyüklüklerinin ranklarının toplamıdır:
$$ W^+ = \sum_{i : X_i > 0} R_i^+ . $$
$H_0 : \theta = 0$ için **Wilcoxon işaretli rank testi** (Wilcoxon signed-rank test), $W^+$ değeri $\frac{n(n+1)}{4}$'ten uzak olduğunda reddeder.
:::

::: lean def:perm-signed-rank
:::

::: theorem thm:perm-signed-rank-null (İşaretli rank istatistiğinin sıfır dağılımı)
$H_0$ altında $W^+$, $\sum_{k=1}^n k B_k$ ile aynı dağılıma sahiptir; burada $B_1, \dots, B_n$, parametresi $\frac12$ olan bağımsız Bernoulli değişkenleridir. Olasılık üreten fonksiyonu şudur:
$$ E z^{W^+} = 2^{-n} \prod_{k=1}^n (1 + z^k) , $$
ve dağılımı $\frac{n(n+1)}{4}$ etrafında simetriktir.
:::

::: proof
$X$, 0 etrafında simetrik sürekli bir dağılıma sahip olsun ve $t \ge 0$ olsun. Simetri $P(0 < X \le t) = P(-t \le X < 0)$ verir ve $P(X = 0) = 0$ olduğundan $P(X > 0, |X| \le t) = \frac12 P(|X| \le t)$ olur. Böylece $X$'in işareti $|X|$'ten bağımsızdır ve $\frac12$ olasılıkla pozitiftir. Örneklem için de işaretler, birbirinden ve büyüklükler vektöründen bağımsız hilesiz para atışlarıdır.

Büyüklüğünün rankı $k$ olan değerin indisi $D_k$ olsun ve $X_{D_k} > 0$ olduğunda $B_k = 1$ olsun. $D_k$ indisleri yalnızca büyüklüklere bağlıdır, bu yüzden büyüklükler verildiğinde $B_1, \dots, B_n$ bağımsız hilesiz para atışlarıdır. Bu dağılım büyüklüklere bağlı olmadığından, koşulsuz olarak da bağımsız hilesiz para atışlarıdır. Şimdi $W^+ = \sum_k k B_k$ olur. $k B_k$'nin üreten fonksiyonu $\frac{1 + z^k}{2}$'dir ve bağımsız terimlerin toplamının üreten fonksiyonu çarpımdır (@thm:pgf-sum-independent). Her $B_k$ yerine $1 - B_k$ koymak dağılımı korur ve $W^+$'yı $\frac{n(n+1)}{2} - W^+$'ya götürür; bu da simetriyi verir.
:::

::: lean thm:perm-signed-rank-null
:::

Dağılım, verinin simetrik dağılımından bağımsızdır. Çarpımı açmak onu verir: $z^w$'nin katsayısı $\{1, \dots, n\}$ kümesinin toplamı $w$ olan alt kümelerini sayar. $n = 3$ için $(1 + z)(1 + z^2)(1 + z^3) = 1 + z + z^2 + 2z^3 + z^4 + z^5 + z^6$ olur, dolayısıyla $P(W^+ = 3) = \frac{2}{8}$.

::: proposition prop:perm-signed-rank-moments (Ortalama ve varyans)
$H_0$ altında $E W^+ = \frac{n(n+1)}{4}$ ve $\operatorname{Var} W^+ = \frac{n(n+1)(2n+1)}{24}$ olur.
:::

::: proof
@thm:perm-signed-rank-null gereğince $E W^+ = \sum_k \frac k2 = \frac{n(n+1)}{4}$ olur ve bağımsızlıktan $\operatorname{Var} W^+ = \sum_k \frac{k^2}{4} = \frac{n(n+1)(2n+1)}{24}$ bulunur.
:::

::: lean prop:perm-signed-rank-moments
:::

Daha büyük $n$ için $W^+$, bu momentlerle normal dağılıma yakındır. Çarpım biçimi kesin bir algoritma verir: bu algoritma $1 + z^k$ çarpanlarını birer birer çarpar.

::: algorithm alg:perm-signed-rank-null ($W^+$'nın kesin sıfır dağılımı)
1. $c(0) = 1$ olsun ve $w = 1, \dots, \frac{n(n+1)}{2}$ için $c(w) = 0$ olsun.
2. $k = 1, \dots, n$ için ve $\frac{k(k+1)}{2}$'den $k$'ye doğru azalan her $w$ için: $c(w) \leftarrow c(w) + c(w - k)$ yapın.
3. $P(W^+ = w) = 2^{-n} c(w)$ döndürün.
:::

$w$ üzerindeki döngü aşağı doğru işler; böylece her $c(w - k)$ hâlâ $k$ rankı girmeden önceki sayıdır. İş miktarı $n^3$ mertebesindedir. Go ile:

```go file=examples/P2/rank/rank.go region=signed-rank-null
c := make([]float64, n*(n+1)/2+1) // c[w] = number of sign patterns with W+ = w
c[0] = 1
for k := 1; k <= n; k++ { // give rank k a sign
    for w := k * (k + 1) / 2; w >= k; w-- {
        c[w] += c[w-k] // rank k positive adds k to W+
    }
}
scale := math.Pow(2, -float64(n))
for w := range c {
    c[w] *= scale
}
return c
```

$n = 10$ için algoritma $P(W^+ \le 8) = \frac{25}{1024} = 0.024$ ve $P(W^+ \le 10) = \frac{43}{1024} = 0.042$ verir. 0.05 düzeyinde tek yönlü bir test $W^+ \le 10$ olduğunda reddeder, 0.05 düzeyinde iki yönlü bir test ise $W^+ \le 8$ ya da $W^+ \ge 47$ olduğunda reddeder. @fig:perm-signed-rank-null içindeki resim kesin dağılımı normal yaklaşımla karşılaştırıyor.

::: figure fig:perm-signed-rank-null {fig=p2-perm-signed-rank-null width=0.68}
$n = 10$ için $W^+$'nın kesin sıfır dağılımı (çubuklar) ve ortalaması 27.5, varyansı 96.25 olan normal yoğunluk (eğri).
:::

::: example ex:perm-darwin (Darwin'in mısırı)
Darwin saksılarda 15 çift mısır bitkisi yetiştirdi; her çiftin bir bitkisi çapraz döllenmiş bir tohumdan, öteki kendi kendine döllenmiş bir tohumdan geliyordu. Sonra bitkilerin boylarını ölçtü. Fisher farkları (çapraz eksi kendi) inçin sekizde biri cinsinden inceledi [@fisher1935, Kısım 21]:
$$ 49, \; -67, \; 8, \; 16, \; 6, \; 23, \; 28, \; 41, \; 14, \; 29, \; 56, \; 24, \; 75, \; 60, \; -48 . $$
Değerler, R'nin HistData paketindeki ZeaMays veri kümesinin değerleridir. İki fark negatiftir. Bunların 67 ve 48 büyüklükleri, 15 büyüklük arasında 14 ve 10 ranklarındadır; dolayısıyla $W^- = 24$ ve $W^+ = 120 - 24 = 96$ olur. @alg:perm-signed-rank-null algoritmasıyla $P(W^+ \ge 96) = P(W^+ \le 24) = \frac{676}{32768} = 0.021$ bulunur ve iki yönlü p-değeri 0.041'dir. Ortalaması 60, standart sapması 17.61 olan normal yaklaşım tek taraf için $\Phi\bigl(\frac{24.5 - 60}{17.61}\bigr) = 0.022$ verir. $t$ testi $t = 2.15$ ve iki yönlü 0.050 p-değerini verir.
:::

## Hodges-Lehmann kestiricisi

Bir test bir kestirici verir: testin en kabul edilebilir bulduğu $\theta$ değerini alın. İşaretli rank testi için bu, $W^+$'nın ikinci bir betimlemesini gerektirir. Örneklemin Walsh ortalamaları, $i \le j$ olmak üzere $\frac{X_i + X_j}{2}$ biçimindeki $\frac{n(n+1)}{2}$ ortalamadır.

::: lemma lem:perm-walsh (İşaretli rank istatistiği Walsh ortalamalarını sayar)
Büyüklükler arasında eşitlik yoksa $W^+$, pozitif Walsh ortalamalarının sayısıdır.
:::

::: proof
Bir $\frac{X_i + X_j}{2}$ Walsh ortalaması, büyüklüğü daha büyük olan değer pozitif olduğunda pozitiftir. Büyüklüğünün rankı $r$ olan pozitif bir $X_j$, $i = j$ çiftini de sayarak, tam olarak $r$ tane $\{i, j\}$ çiftinde büyüklükçe daha büyük olandır. Pozitif değerler üzerinden toplamak $W^+$'yı verir.
:::

::: lean lem:perm-walsh
:::

Böylece $H_0 : \theta = \theta_0$ testi, $\theta_0$'ın üstündeki Walsh ortalamalarının sayısını kullanır. Hipotez altında bu sayının merkezi ortalamaların sayısının yarısındadır. Walsh ortalamalarının yarısını bir yanda, yarısını öteki yanda bırakan $\theta_0$ değeri onların ortancasıdır.

::: definition def:perm-hodges-lehmann (Hodges-Lehmann kestiricisi)
Simetrik bir dağılımın $\theta$ merkezinin **Hodges-Lehmann kestiricisi** (Hodges-Lehmann estimator), $1 \le i \le j \le n$ için $\frac{X_i + X_j}{2}$ Walsh ortalamalarının ortancasıdır.
:::

::: lean def:perm-hodges-lehmann
:::

Darwin'in verisinde 120 Walsh ortalamasının ortancası inçin sekizde biri cinsinden 25'tir, yani 3.1 inçtir (@fig:perm-walsh). Ortalama 20.9, ortanca 24'tür. 25 kestirimi ikisinin de biraz üstündedir. Kestirici, ortanca gibi birkaç aşırı değere dayanıklıdır, ortalama gibi bütün veriyi kullanır. Hodges ve Lehmann onu 1963'te önerdi [@hodges1963].

::: figure fig:perm-walsh {fig=p2-perm-walsh width=0.82}
Darwin'in 15 farkı (üst satır) ve 120 Walsh ortalaması (aşağıdaki noktalar, genişliği 4 olan aralıklarda üst üste). Kesikli çizgi Walsh ortalamalarının ortancası olan 25'tir, yani Hodges-Lehmann kestirimi.
:::

Testi aynı biçimde tersine çevirmek, $\theta$ için Walsh ortalamalarının iki sıra istatistiği arasında bir güven aralığı verir. $n = 15$ ve $P(W^+ \le 25) = 0.024$ ile, 26. en küçük Walsh ortalamasından 26. en büyük Walsh ortalamasına uzanan aralığın güveni $1 - 2 \cdot 0.024 = 0.952$'dir. Darwin'in verisi için bu aralık inçin sekizde biri cinsinden $[4.0, 41.5]$'tir.

::: check chk:perm-signed-rank
1. $n = 2$ için $W^+$'nın sıfır dağılımını bulun.
2. $-1.5, 0.4, 2.2, 3.1$ örneklemi için $W^+$ değerini ve $-1.5$'i içeren dört Walsh ortalamasını bulun.
3. İşaret testi simetrik bir dağılım gerektirmezken işaretli rank testi neden gerektirir?
:::
