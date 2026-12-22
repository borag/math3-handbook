---
title: Kesikli dağılımlar tablosu
source: content/P1-probability/05-discrete-distributions/06-dl-table.md
source_hash: "011ece61"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümdeki altı dağılım tek bir modelden gelir: başarı ya da başarısızlıkla sonuçlanan bir deneme dizisi. Bu kısım formüllerini tek bir tabloda toplar ve dağılımların birbiriyle nasıl ilişkili olduğunu gösterir. Bir problemde dağılım seçmek için bir kılavuzla biter.

## Tablo

Tabloda $0 < p < 1$ başarı olasılığıdır, $q = 1 - p$ ve $\lambda > 0$'dır. Hipergeometrik dağılım için $p = K/N$'dir.

| dağılım | değerler $k$ | $\mathbb{P}(X = k)$ | $\mathbb{E}[X]$ | $\operatorname{Var}(X)$ |
|---|---|---|---|---|
| $\operatorname{Ber}(p)$ | $0, 1$ | $p^k q^{1-k}$ | $p$ | $pq$ |
| $\operatorname{Bin}(n, p)$ | $0, \ldots, n$ | $\binom{n}{k} p^k q^{n-k}$ | $np$ | $npq$ |
| $\operatorname{Geom}(p)$ | $1, 2, \ldots$ | $q^{k-1} p$ | $1/p$ | $q/p^2$ |
| $\operatorname{NegBin}(r, p)$ | $r, r+1, \ldots$ | $\binom{k-1}{r-1} p^r q^{k-r}$ | $r/p$ | $rq/p^2$ |
| $\operatorname{Hyp}(N, K, n)$ | $0, \ldots, n$ | $\binom{K}{k}\binom{N-K}{n-k} / \binom{N}{n}$ | $np$ | $npq \frac{N-n}{N-1}$ |
| $\operatorname{Poisson}(\lambda)$ | $0, 1, 2, \ldots$ | $e^{-\lambda} \lambda^k / k!$ | $\lambda$ | $\lambda$ |

Ortalamalar ve varyanslar @thm:binomial-mean-variance, @prop:dl-geometric-mean-variance, @prop:dl-negative-binomial-sum, @prop:dl-hypergeometric-mean-variance ve @thm:poisson-mean-variance sonuçlarından gelir. Negatif binom dağılımının $rq/p^2$ varyansı için bağımsız değişkenlerin toplamının varyansı gerekir. Bunu Bölüm 7 ispatlar. Bölüm 9 bir sütun ekler: her dağılımın üreten fonksiyonu, ki bütün momentleri bir anda verir.

## Dağılımlar birbiriyle nasıl ilişkilidir

@fig:dl-law-table altı dağılımı ve aralarındaki bağları çizer.

::: figure fig:dl-law-table {fig=p1-law-table width=1}
Altı klasik kesikli dağılım. Bir dağılımdan ötekine giden düz ok, “birincinin bağımsız kopyalarının toplamı ikinciye uyar” anlamına gelir. Kesik çizgili ok, “birinci dağılım bir limitte ikinciye yakınsar” anlamına gelir. Eşit işareti özel bir durumu gösterir.
:::

1. Bernoulli değişkeni, binom dağılımının $n = 1$ durumudur: $\operatorname{Ber}(p) = \operatorname{Bin}(1, p)$. $n$ tane bağımsız $\operatorname{Ber}(p)$ değişkeninin toplamı $\operatorname{Bin}(n, p)$ olur.
2. Geometrik dağılım, negatif binom dağılımının $r = 1$ durumudur: $\operatorname{Geom}(p) = \operatorname{NegBin}(1, p)$. Başarılar arasındaki aralıklar bağımsızdır ve geometriktir. Bu yüzden $r$'inci başarının zamanı, $r$ tane bağımsız $\operatorname{Geom}(p)$ değişkeninin toplamıdır.
3. Binom ve negatif binom dağılımları aynı denemeleri iki yönden anlatır. $X_n$, $n$ denemedeki başarı sayısı ve $T_r$, $r$'inci başarının zamanı olsun. O zaman $\{X_n \ge r\}$ ve $\{T_r \le n\}$ olayları eşittir.
4. Torba büyüdüğünde ve $K/N \to p$ olduğunda hipergeometrik dağılım binom dağılımına yakınsar (@prop:hypergeometric-binomial-limit).
5. $n \to \infty$ ve $np \to \lambda$ olduğunda binom dağılımı Poisson dağılımına yakınsar (@thm:poisson-limit).
6. Bağımsız Poisson değişkenlerinin toplamı yine Poisson'dur ve ortalaması, ortalamaların toplamıdır. @exr:dl-poisson-sum bunu ispatlar.

Madde 3, beklemeyle ilgili bir soruyu saymayla ilgili bir soruya çevirir. Örneğin bir zarın üçüncü altısı ancak ve ancak on atışta en az üç altı geldiyse onuncu atışa kadar gelir. Yani $X_{10} \sim \operatorname{Bin}(10, 1/6)$ için $\mathbb{P}(T_3 \le 10) = \mathbb{P}(X_{10} \ge 3)$ olur ve bu yaklaşık 0.225'tir.

## Dağılım seçmek

Bir problemde deney hakkında üç soru sorun.

1. Deneme sayısı sabit mi, yoksa bir başarıyı mı bekliyoruz? Sabit sayıda deneme binom dağılımını düşündürür. Bekleme ise geometrik ya da negatif binom dağılımını düşündürür.
2. Denemeler aynı şansla bağımsız mı? Küçük bir anakütleden geri koymadan çekmeler bağımsız değildir ve hipergeometrik dağılımı verir.
3. Denemeler çok, başarılar seyrek mi ve yalnızca ortalama biliniyor mu? O zaman Poisson dağılımını kullanın.

::: pitfall pit:dl-wrong-law (Bir dağılımı modelinin dışında kullanmak)
Tablodaki her dağılım bir model hakkında bir teoremdir, verinin bir tarifi değildir. 4 çocuklu ailelerde erkek çocuk sayısı tam olarak $\operatorname{Bin}(4, 1/2)$ değildir: erkek çocuk şansı 0.51'e yakındır ve aileden aileye değişebilir. Bir dağılımı kullanmadan önce modelinin deneye uyup uymadığını kontrol edin.
:::

::: check chk:dl-table
1. Her sayımı hangi dağılım anlatır? (a) Bir zarın ilk altıya kadar atılış sayısı. (b) 5 kartlık bir elde kupa sayısı. (c) 300 sayfalık bir kitaptaki baskı hatası sayısı. (d) Bir madenî paranın 20 atışındaki tura sayısı.
2. Yukarıdaki listenin 3. maddesini kullanarak, hilesiz bir madenî paranın ikinci turasının zamanı $T_2$ için $\mathbb{P}(T_2 > 5)$ değerini bir binom olasılığı olarak yazın ve hesaplayın.
3. Bir değişkenin ortalaması 4, varyansı 4'tür. Tablodaki hangi dağılımlara sahip olabilir?
:::
