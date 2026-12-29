---
title: Üç seri teoremi
source: content/P3-probability-theory/04-strong-law/04-slaw-three-series.md
source_hash: "69f5da99"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir serinin terimlerinin varyanslarının toplamı sonsuz olsa da seri yakınsayabilir. @chk:slaw-random-series içinde $X_k$ terimi $2^{-k}$ olasılıkla $\pm 2^k$, aksi hâlde $0$ değerini alır. O zaman $\operatorname{Var}(X_k) = 2^k$ olur, ama $\sum_k \mathbb{P}(X_k \ne 0) = 1$ olduğundan Borel ve Cantelli'nin birinci lemmasına göre yalnızca sonlu sayıda terim $0$'dan farklıdır ve seri yakınsar. Büyük değerler nadirdir ve önemli değildir. Yöntem, onları kesmektir.

::: definition def:slaw-truncation (Kesme)
$X$ bir rastgele değişken ve $c > 0$ olsun. $X$'in $c$ düzeyindeki kesmesi $Y = X \mathbf{1}\{|X| \le c\}$ ile tanımlanır. $Y$, $c$ ile sınırlıdır, bu yüzden bütün momentlere sahiptir ve $\{|X| \le c\}$ olayında $Y = X$ olur.
:::

::: lean def:slaw-truncation
:::

$\sum_n X_n$ serisi ve $c$ düzeyi için, üç sayı serisi serinin yakınsamamasının üç yolunu ölçer. @fig:slaw-truncation içindeki resim bunları tek bir terim için gösterir: düzeyin ötesindeki kütle, kesmenin ortalaması ve kesmenin yayılımı.

::: figure fig:slaw-truncation {fig=p3-slaw-truncation width=0.8}
Ağır kuyruklu bir dağılımın, bir buçuk serbestlik dereceli bir Student dağılımının, $c = 2$ düzeyinde kesilmiş yoğunluğu. $\pm c$ ötesindeki iki gölgeli kuyruk, birinci seri olan $\mathbb{P}(|X| > c)$ değerini verir. $Y$ kesmesi $[-c, c]$ içinde değer alır. Ortalaması (işaretli nokta) ve varyansı (bir standart sapmalık çubuk) ikinci ve üçüncü seriyi verir.
:::

## Teorem

::: theorem thm:slaw-three-series (Kolmogorov'un üç seri teoremi) {lean="none: this library has only one direction, that the sum converges almost surely when the three series converge, not the converse"}
$X_1, X_2, \ldots$ bağımsız olsun, $c > 0$ olsun ve $Y_n = X_n \mathbf{1}\{|X_n| \le c\}$ olsun. O zaman ancak ve ancak şu üç serinin
$$ \text{(i)} \ \sum_n \mathbb{P}(|X_n| > c) , \qquad \text{(ii)} \ \sum_n \mathbb{E}[Y_n] , \qquad \text{(iii)} \ \sum_n \operatorname{Var}(Y_n) $$
hepsi yakınsıyorsa $\sum_n X_n$ hemen hemen kesin yakınsar. Bunlardan biri ıraksarsa $\sum_n X_n$ hemen hemen kesin ıraksar.
:::

Son cümle 0-1 yasasından gelir: seri $0$ ya da $1$ olasılıkla yakınsar ve teorem bu olasılığın $1$ olmadığını söyler. Koşul düzeye bağlı olmadığından, üç seri bir düzey için yakınsıyorsa her $c > 0$ için yakınsar. Bu ifadeye **üç seri teoremi** (three series theorem) denir.

::: proof
Yeterlilik. Üç serinin yakınsadığını varsayalım. (iii) ve $Y_n - \mathbb{E}[Y_n]$ için uygulanan @thm:slaw-variance-series gereğince $\sum_n (Y_n - \mathbb{E}[Y_n])$ serisi hemen hemen kesin yakınsar. (ii) ile birlikte $\sum_n Y_n$ hemen hemen kesin yakınsar. (i) ve Borel ile Cantelli'nin birinci lemması (@thm:borel-cantelli-first) gereğince hemen hemen kesin olarak yalnızca sonlu sayıda $n$ için $|X_n| > c$ olur. Yani yeterince büyük her $n$ için $X_n = Y_n$ olur ve $\sum_n X_n$ hemen hemen kesin yakınsar.

Gereklilik. $\sum_n X_n$ serisinin hemen hemen kesin yakınsadığını varsayalım. O zaman $X_n \to 0$ hemen hemen kesin olur, bu yüzden $\{|X_n| > c \text{ koşulunu sağlayan sonsuz sayıda } n \text{ vardır}\}$ olayının olasılığı $0$ olur. $\{|X_n| > c\}$ olayları bağımsızdır, bu yüzden Borel ve Cantelli'nin ikinci lemması (@thm:borel-cantelli-second) gereğince (i) serisi yakınsar. Yeterlilik kısmındaki gibi, yeterince büyük her $n$ için $X_n = Y_n$ olur, dolayısıyla $\sum_n Y_n$ hemen hemen kesin yakınsar.

\(iii) için ortalamaları bir kopya ile $0$ yaparız. N6'nın çarpım uzayı $(\Omega \times \Omega, \mathbb{P} \otimes \mathbb{P})$ üzerinde (@def:fub-product-measure) $Y_n(\omega, \omega') = Y_n(\omega)$ ve $Y'_n(\omega, \omega') = Y_n(\omega')$ alalım ve $Z_n = Y_n - Y'_n$ olsun. $Z_n$'ler bağımsızdır: sonlu sayıda $k$ ve $A_k, B_k \in \sigma(X_k)$ için $\bigcap_k (A_k \times B_k)$ kümesinin $\mathbb{P} \otimes \mathbb{P}$ ölçüsü $\prod_k \mathbb{P}(A_k) \, \mathbb{P}(B_k)$ olur ve bu dikdörtgenler $\sigma(X_k) \otimes \sigma(X_k)$'yı üreten π-sistemleridir (@thm:indep-pi-system). Ortalamaları $0$'dır, $|Z_n| \le 2c$ sınırı sağlanır ve $\operatorname{Var}(Z_n) = 2 \operatorname{Var}(Y_n)$ olur. $\sum_n Y_n$ ve $\sum_n Y'_n$ serilerinin ikisi de hemen hemen kesin yakınsar, bu yüzden $\sum_n Z_n$ hemen hemen kesin yakınsar ve kısmi toplamları $T_n$ sınırlıdır. $\mathbb{P}(\sup_n |T_n| \le \lambda) \ge \frac12$ olacak biçimde bir $\lambda$ seçelim. @lem:slaw-lower-maximal gereğince, $\sum_{k \le n} \operatorname{Var}(Y_k) > 0$ olan her $n$ için şu geçerlidir:
$$ \frac12 \le \mathbb{P}\Big( \max_{k \le n} |T_k| \le \lambda \Big) \le \frac{(\lambda + 2c)^2}{2 \sum_{k \le n} \operatorname{Var}(Y_k)} . $$
Böylece $\sum_k \operatorname{Var}(Y_k) \le (\lambda + 2c)^2$ olur ve (iii) yakınsar.

\(ii) için, $\sum_n (Y_n - \mathbb{E}[Y_n])$ serisi (iii) ve @thm:slaw-variance-series gereğince hemen hemen kesin yakınsar. $\sum_n Y_n$ serisi de hemen hemen kesin yakınsar. Bu yüzden ikisinin de yakınsadığı bir sonuç vardır ve bu sonuçta farkları olan $\sum_n \mathbb{E}[Y_n]$ sayı serisi yakınsar.
:::

$Y'_n$ kopyası bir simetrileştirmedir: $Z_n = Y_n - Y'_n$ simetriktir ve $Y_n$'lerin ortalamaları ne olursa olsun ortalaması $0$'dır. Rastgele seriler üzerindeki birçok ispat bu hileyi kullanır.

## Çözümlü seriler

::: example ex:slaw-random-exponents (Rastgele üsler)
$U_n$, $[0, 1]$ üzerinde düzgün olsun, $\varepsilon_n$ hilesiz işaretler olsun, hepsi bağımsız olsun ve $X_n = \varepsilon_n n^{-1/2 - U_n}$ olsun. Her terimin büyüklüğü $n^{-3/2}$ ile $n^{-1/2}$ arasındadır; bunlar @ex:slaw-power-signs örneğindeki, biri yakınsak biri ıraksak iki serinin terimleridir.

$c = 1$ alın. O zaman $|X_n| \le 1$ olur, bu yüzden (i) $0$'dır. $X_n$'in dağılımı simetriktir, bu yüzden $\mathbb{E}[Y_n] = 0$ ve (ii) $0$'dır. (iii) için şu geçerlidir:
$$ \operatorname{Var}(Y_n) = \mathbb{E}[n^{-1 - 2U_n}] = \int_0^1 n^{-1-2u} \, du = \frac{1 - n^{-2}}{2 n \log n} \quad (n \ge 2) , $$
ve $\sum_n 1/(n \log n) = \infty$'dur. Yani seri hemen hemen kesin ıraksar.

Program varyansları toplar: $N = 10^3$'e kadar $2.2447$, $N = 10^6$'ya kadar $2.5912$. Toplam $\frac12 \log \log N$ gibi büyür ve bu, $10^3$'ten $10^6$'ya $0.35$ artar. $10^6$ terime kadar bir yol yakınsak bir seri gibi görünür ve ıraksadığını yalnızca teorem gösterir.
:::

::: example ex:slaw-rare-terms (Nadir büyük terimler)
@chk:slaw-random-series içindeki seri için $c = 1$ alın. O zaman (i) $\sum_k 2^{-k} = 1$ olur ve her $k$ için $Y_k = 0$ olur, bu yüzden (ii) ve (iii) $0$'dır. Teorem, varyansların toplamı sonsuz olsa da serinin hemen hemen kesin yakınsadığını doğrular.
:::

::: example ex:slaw-positive-terms (Negatif olmayan terimli seriler)
$X_n \ge 0$ bağımsız olsun. $c = 1$ alın. $0 \le Y_n \le 1$ olduğundan $Y_n$'in varyansı en çok $\mathbb{E}[Y_n^2] \le \mathbb{E}[Y_n]$ olur. Bu yüzden (ii) yakınsayınca (iii) de yakınsar. $\min(X_n, 1) = \mathbf{1}\{X_n > 1\} + X_n \mathbf{1}\{X_n \le 1\}$ olduğundan (i) ve (ii) serilerinin toplamı şudur:
$$ \sum_n \Big( \mathbb{P}(X_n > 1) + \mathbb{E}[X_n \mathbf{1}\{X_n \le 1\}] \Big) = \sum_n \mathbb{E}[\min(X_n, 1)] . $$
Kısacası, ancak ve ancak $\sum_n \mathbb{E}[\min(X_n, 1)] < \infty$ ise hemen hemen kesin olarak $\sum_n X_n < \infty$ olur.
:::

::: algorithm alg:slaw-three-series (Kesikli bir dağılımın üç serisi) {lean="none: checked by the Go tests"}
Her $n$ için değerleri ve olasılıklarıyla verilen bir dağılım için program, @thm:slaw-three-series içindeki üç seriyi $c$ düzeyinde $N$'ye kadar toplar. Her terim kesindir, bu yüzden tek hata $N$'nin ötesindeki kuyruktur. Test bunu, ilk iki serinin $0$, üçüncünün $\sum_n n^{-2} = \pi^2/6$ olduğu $\pm 1/n$ terimleri üzerinde kontrol eder.

```go file=examples/P3/series/series.go region=three
for n := 1; n <= N; n++ {
    vals, probs := law(n)
    e1, e2 := 0.0, 0.0
    for i, x := range vals {
        if math.Abs(x) > c {
            p += probs[i] // the first series: a value beyond the level
            continue
        }
        e1 += probs[i] * x // the truncated mean and second moment
        e2 += probs[i] * x * x
    }
    m += e1
    v += e2 - e1*e1
}
return p, m, v
```
:::

::: check chk:slaw-three-series
1. $X_n$, ortalaması $1/n^2$ olan üstel dağılımlı ve bağımsız olsun. $\sum_n X_n$ hemen hemen kesin yakınsar mı? $c = 1$ ile üç seriyi kullanın ve doğrudan bir akıl yürütme de kullanın.
2. Üç serinin $c = 1$ için yakınsadığını varsayın. (i) serisinin $c = 2$ için de yakınsadığını doğrudan gösterin.
3. $X_n$, $1/n^2$ olasılıkla $\varepsilon_n$, aksi hâlde $0$ olsun. $\sum_n X_n$ serisinin yakınsamasını teorem ve Borel ile Cantelli lemması ile belirleyin.
:::
