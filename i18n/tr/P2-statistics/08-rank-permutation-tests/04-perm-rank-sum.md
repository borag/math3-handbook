---
title: Rank toplamı testi
source: content/P2-statistics/08-rank-permutation-tests/04-perm-rank-sum.md
source_hash: "a1713031"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi iki örneklem var: sürekli bir $F$ dağılımından $X_1, \dots, X_m$ ve sürekli bir $G$ dağılımından $Y_1, \dots, Y_n$; hepsi bağımsız. Hipotez $H_0 : F = G$'dir. Bu hipotez altında $N = m + n$ değer tek bir b.a.d. örneklem oluşturur ve @thm:perm-ranks-uniform gereğince $1, \dots, N$ ranklarının iki gruba her bölünüşü eşit olasılıklıdır.

## Bir istatistiğin iki biçimi

::: definition def:perm-rank-sum (Rank toplamı istatistiği)
Birleştirilmiş örneklemin $N$ değerini sıralayın. $W$ rank toplamı istatistiği, $Y_1, \dots, Y_n$ değerlerinin ranklarının toplamıdır. Mann-Whitney istatistiği, $Y$'nin daha büyük olduğu çiftlerin sayısıdır:
$$ U = \#\{(i, j) : X_i < Y_j\} . $$
**Rank toplamı testi** (rank-sum test), ya da Wilcoxon-Mann-Whitney testi, $W$ ortalaması olan $\frac{n(N+1)}{2}$ değerinden uzak olduğunda $H_0$'ı reddeder.
:::

::: lean def:perm-rank-sum
:::

@fig:perm-rank-sum içindeki resim iki örneklemin ranklarını tek bir doğru üzerinde, @fig:perm-u-grid içindeki resim ise $U$'nun saydığı çiftleri gösteriyor.

::: proposition prop:perm-u-pairs (Rank toplamı ve çiftler)
Eşitlik yoksa $W = U + \frac{n(n+1)}{2}$ olur.
:::

::: proof
$Y$ değerlerinin $j$'inci en küçüğü $Y_{(j)}$ olsun. Birleştirilmiş örneklemde onun altında $Y$'nin $j - 1$ değeri ve $X_i < Y_{(j)}$ koşulunu sağlayan $X_i$ değerleri bulunur; bu yüzden rankı $j + \#\{i : X_i < Y_{(j)}\}$ olur. $j$ üzerinden toplamak $W = \frac{n(n+1)}{2} + U$ verir.
:::

::: lean prop:perm-u-pairs
:::

İki biçim farklı ihtiyaçlara yanıt verir. Rank toplamı elle hızlı hesaplanır. $U$ sayısının ise bir anlamı vardır: $\frac{U}{mn}$, $X < Y$ olan çiftlerin oranıdır ve $E \, 1\{X_i < Y_j\} = P(X < Y)$ olduğundan $P(X < Y)$ olasılığının bir [[unbiased-estimator|yansız kestiricisidir]]. $H_0$ altında bu olasılık $\frac12$'dir.

::: figure fig:perm-rank-sum {fig=p2-perm-rank-sum width=0.82}
Canan'ın (12 değer, içi boş) ve Minh'in (15 değer, içi dolu) otobüs bekleme süreleri, 10 dakikalık birimlerle tek bir doğru üzerinde, birleştirilmiş örneklemdeki ranklarıyla. Yüksek rankların çoğu Minh'in değerlerindedir.
:::

::: proposition prop:perm-rank-sum-moments (Rank toplamının ortalaması ve varyansı)
$H_0$ altında $E W = \frac{n(N+1)}{2}$ ve $\operatorname{Var} W = \frac{mn(N+1)}{12}$ olur.
:::

::: proof
@thm:perm-ranks-uniform gereğince her $R_i$ rankı $\{1, \dots, N\}$ üzerinde düzgündür; ortalaması $\frac{N+1}{2}$, varyansı $\frac{N^2-1}{12}$'dir. $i \ne j$ olan bütün $R_i, R_j$ çiftleri aynı $c$ kovaryansına sahiptir. $N$ rankın toplamı $\frac{N(N+1)}{2}$ sabitidir, dolayısıyla şu eşitlik geçerlidir:
$$ 0 = \operatorname{Var} \sum_{i=1}^N R_i = N \frac{N^2 - 1}{12} + N(N-1) c , $$
ve $c = -\frac{N+1}{12}$ bulunur. $W$, $n$ rankın toplamı olduğundan $E W = \frac{n(N+1)}{2}$ olur ve şu bulunur:
$$ \operatorname{Var} W = n \frac{N^2-1}{12} - n(n-1) \frac{N+1}{12} = \frac{n(N+1)}{12} \bigl((N - 1) - (n - 1)\bigr) = \frac{mn(N+1)}{12} . $$
:::

::: lean prop:perm-rank-sum-moments
:::

## Kesin sıfır dağılımı

$U$'nun $H_0$ altındaki dağılımı bir sayımdır. $m$ tane $x$ harfinin ve $n$ tane $y$ harfinin eşit olasılıklı $\binom{N}{n}$ dizilişinden kaç tanesinde bir $x$'in bir $y$'den önce geldiği tam olarak $u$ çift vardır? En büyük değere bakın. Bu bir $y$ ise $m$ tane $x$ değerinin hepsinden sonra gelir ve $m$ çift ekler. Bir $x$ ise hiç çift eklemez.

::: algorithm alg:perm-rank-sum-null ($U$'nun kesin sıfır dağılımı)
1. $c(i, j, u)$, $i$ tane $x$ ve $j$ tane $y$ harfinin, $x$'in $y$'den önce geldiği $u$ çift içeren dizilişlerinin sayısı olsun. $c(i, 0, 0) = c(0, j, 0) = 1$ olsun.
2. $i = 1, \dots, m$ ve $j = 1, \dots, n$ için: $c(i, j, u) = c(i, j-1, u-i) + c(i-1, j, u)$ olsun; $u$'su aralık dışında kalan bir terim 0'dır.
3. $u = 0, \dots, mn$ için $P(U = u) = c(m, n, u) / \binom{N}{n}$ döndürün.
:::

```go file=examples/P2/rank/rank.go region=rank-sum-null
// c[i][j][u] counts the orders of i x's and j y's with u pairs x < y.
// The largest value is a y, which beats all i x's, or an x, which beats none.
c := make([][][]float64, m+1)
for i := range c {
    c[i] = make([][]float64, n+1)
    for j := range c[i] {
        c[i][j] = make([]float64, i*j+1)
        if i == 0 || j == 0 {
            c[i][j][0] = 1
            continue
        }
        for u := range c[i][j] {
            if u >= i {
                c[i][j][u] += c[i][j-1][u-i]
            }
            if u < len(c[i-1][j]) {
                c[i][j][u] += c[i-1][j][u]
            }
        }
    }
}
total := 0.0
for _, v := range c[m][n] {
    total += v
}
p := c[m][n]
for u := range p {
    p[u] /= total
}
return p
```

Mann ve Whitney bu özyinelemeyi ve 8'e kadar örneklemler için dağılımın tablolarını verdi [@mann1947].

::: example ex:perm-bus-rank-sum (Otobüs beklemeleri)
Bölüm 9, Canan'ın $m = 12$ değerlik ve Minh'in $n = 15$ değerlik otobüs bekleme sürelerini karşılaştırdı (@ex:boot-two-sample). 27 değer arasında eşitlik yoktur. Minh'in ranklarının toplamı $W = 252$'dir ve 180 çiftin $U = 132$ tanesinde Canan'ın beklemesi daha kısadır; bu yüzden $\frac{U}{mn} = 0.733$, $P(X < Y)$ olasılığını kestirir. $H_0$ altında $E W = 210$ ve $\operatorname{Var} W = \frac{12 \cdot 15 \cdot 28}{12} = 420$ olur; standart sapma 20.49'dur. @alg:perm-rank-sum-null algoritmasıyla bulunan kesin dağılım iki yönlü $2 P(U \ge 132) = 0.041$ p-değerini verir. Süreklilik düzeltmeli normal yaklaşım $z = \frac{251.5 - 210}{20.49} = 2.03$ ve 0.043 p-değerini verir.
:::

Rank toplamı testi yalnızca değerlerin sırasını kullanır; bu yüzden Minh'in 6.39'luk uzun beklemesi en yüksek rank olarak sayılır, fazlası değil. Bölüm 9'un bu veri üzerinde ortalamalara dayanan testleri 0.051 ve 0.088 p-değerlerini verdi.

::: figure fig:perm-u-grid {fig=p2-perm-u-grid width=0.68}
Otobüs beklemeleri için $(x_i, y_j)$ çiftlerinin $12 \times 15$ ızgarası; iki örneklem de sıralanmış. $x_i < y_j$ olduğunda hücre gölgelidir; 180 hücrenin 132'si gölgelidir. $H_0$ altında yaklaşık yarısı gölgeli olurdu.
:::

## Eşitlikler

Yuvarlanmış verilerde eşitlikler bulunur. Eşit değerlere ortalama ranklarını verin (@def:perm-rank) ve $U$'da bir eşitliği yarım sayın. $H_0$ altında birleştirilmiş değerler yine değiştirilebilirdir; bu yüzden verilen ortalama rankların iki gruba her bölünüşü eşit olasılıklıdır. Kesin test bu durumda ortalama rankların bölünüşlerini sayar, bunu bir program doğrudan yapar ve testin düzeyi kesin kalır. Yalnızca varyans formülü değişir: birbirine eşit $t$ değerden oluşan her grup $\operatorname{Var} W$'yi $\frac{mn(t^3 - t)}{12 N(N-1)}$ kadar azaltır.

::: pitfall pit:perm-rank-sum-shape (Rank toplamı testi bir ortancalar testi değildir)
Rank toplamı testi $P(X < Y) \ne \frac12$ durumunu yakalar. $F$ ile $G$ yalnızca bir kaydırmayla ayrılıyorsa bu, ortancaların bir farkıdır. Biçimleri farklıysa, aynı ortancaya sahip iki dağılım için $P(X < Y)$ olasılığı $\frac12$'den çok uzak olabilir ve farklı ortancalara sahip iki dağılım için $P(X < Y) = \frac12$ olabilir. Testin p-değerini ortancalar hakkında bir ifade olarak okumadan önce testin hangi soruyu yanıtladığını söyleyin.
:::

::: check chk:perm-rank-sum
1. $x = (3.1, 5.4)$ ve $y = (2.0, 4.2, 6.6)$ örneklemleri verilsin. $W$ ve $U$ değerlerini bulun ve @prop:perm-u-pairs önermesini doğrulayın.
2. $m = n = 10$ için $H_0$ altında $W$'nin ortalamasını ve standart sapmasını bulun.
3. 2 tane $x$ ve 2 tane $y$ harfinin kaç dizilişinde $U = 2$ olur?
:::
