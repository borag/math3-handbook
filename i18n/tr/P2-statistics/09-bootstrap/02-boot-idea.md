---
title: Bootstrap fikri
source: content/P2-statistics/09-bootstrap/02-boot-idea.md
source_hash: "26320510"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X_1, \dots, X_n$, $F$'den gelen b.a.d. bir örneklem olsun ve $\hat\theta = s(X_1, \dots, X_n)$ bir istatistik olsun. Örnekleme dağılımı, bilmediğimiz $F$'ye bağlıdır. Standart hatası, yanlılığı ve $\hat\theta - \theta$ farkının kantilleri, hep $F$'nin birer fonksiyonelidir. Bootstrap bunların her birini yerine koyma değeriyle kestirir: aynı nicelik, veriler $F_n$'den geliyormuş gibi hesaplanır (@fig:boot-two-worlds).

::: figure fig:boot-two-worlds {fig=p2-boot-two-worlds width=0.68}
Gerçek dünya (üstte) ve bootstrap dünyası (altta). Gerçek dünyada bilinmeyen bir $F$ dağılımı örneklemi ve $\hat\theta$ kestirimini verir. Bootstrap dünyasında verinin ampirik dağılımı $F_n$, $F$'nin yerini alır. Bootstrap örneklemlerini ve $\hat\theta^*$ kopyalarını verir ve bunlardan istediğimiz kadar çekebiliriz.
:::

## Bootstrap örneklemleri ve bootstrap dağılımı

Bundan sonra $x_1, \dots, x_n$ verileri sabittir. Veriler verilmişken $F_n$'den yapılan bir çekilişin olasılığı, ortalaması ve varyansı için $P^*$, $E^*$ ve $\operatorname{Var}^*$ yazarız.

::: definition def:boot-bootstrap-law (Bootstrap örneklemi ve bootstrap dağılımı)
$F_n$'den b.a.d. olan bir $X_1^*, \dots, X_n^*$ örneklemine **bootstrap örneklemi** (bootstrap sample) denir: her $X_j^* = x_{J_j}$ olur; burada $J_1, \dots, J_n$ bağımsızdır ve $\{1, \dots, n\}$ üzerinde düzgün dağılımlıdır. $\hat\theta^* = s(X_1^*, \dots, X_n^*)$ değeri, $\hat\theta$'nın bir bootstrap kopyasıdır. Bu değerin $P^*$ altındaki dağılımına $\hat\theta$'nın **bootstrap dağılımı** (bootstrap distribution) denir. $\hat\theta$'nın örnekleme dağılımının bir özelliğini bootstrap dağılımının aynı özelliğiyle kestirmeye **bootstrap** denir.
:::

::: lean def:boot-bootstrap-law
:::

Bir bootstrap örneklemine yeniden örneklem de denir. Örneklem, $x_i$'nin kopya sayısı olan $M_i = \#\{j : J_j = i\}$ sayımlarıyla belirlenir. $(M_1, \dots, M_n)$ vektörü, $n$ deneme ve $\frac1n$ olasılıklarıyla multinom dağılımına sahiptir, bu yüzden $m_1, \dots, m_n$ sayımlı bir yeniden örneklemin olasılığı şudur:
$$ \frac{n!}{m_1! \cdots m_n!} \cdot \frac{1}{n^n} . $$ {#eq:boot-multinomial}

::: theorem thm:boot-distinct-resamples (Ayrı yeniden örneklemlerin sayısı)
Aynı sayımlara $(m_1, \dots, m_n)$ sahip iki yeniden örneklemi aynı sayın. O zaman $n$ noktanın $\binom{2n - 1}{n}$ tane ayrı yeniden örneklemi vardır.
:::

::: proof
Bir yeniden örneklem, $m_1 + \dots + m_n = n$ olan $m_i \ge 0$ tam sayılarından oluşan bir vektördür. Onu $n$ yıldız ve $n - 1$ çubuktan oluşan bir sıra olarak yazın: $m_1$ yıldız, bir çubuk, $m_2$ yıldız, bir çubuk ve böyle devam eder. Her vektör $2n - 1$ sembolden oluşan tek bir sıra verir ve $n$ yıldızlı her sıra tek bir vektör verir. Bir sıra, $n$ yıldızının $2n - 1$ yer arasındaki yerleriyle belirlenir, bu yüzden $\binom{2n-1}{n}$ sıra vardır.
:::

::: lean thm:boot-distinct-resamples
:::

$n = 3$ için 10, $n = 10$ için 92 378 ve $n = 20$ için yaklaşık $6.9 \cdot 10^{10}$ ayrı yeniden örneklem vardır. En olası yeniden örneklem, bütün sayımları 1 olan verinin kendisidir, ama onun bile olasılığı küçüktür: $\frac{n!}{n^n}$, yani $n = 10$ için $0.00036$.

::: example ex:boot-three-points (Üç noktanın bütün yeniden örneklemleri)
$\bar x = 3$ ve $\hat\sigma^2 = \frac{4 + 1 + 9}{3} = \frac{14}{3}$ olan 1, 2, 6 verisini alın. @eq:boot-multinomial ile 1, 2, 6 yeniden örnekleminin olasılığı $\frac{3!}{27} = \frac{6}{27}$'dir. Sayımları herhangi bir sırayla 2, 1, 0 olan bir yeniden örneklemin olasılığı $\frac{3}{27}$, aynı değeri üç kez içeren bir yeniden örneklemin olasılığı $\frac{1}{27}$'dir. @fig:boot-exact-n3 on yeniden örneklem ortalamasını gösteriyor. $\bar x^*$'ın bootstrap dağılımının ortalaması şudur:
$$ E^* \bar X^* = \tfrac{1}{27}\big( 1 + 2 + 6 \big) + \tfrac{3}{27}\big( \tfrac43 + \tfrac53 + \tfrac83 + \tfrac{10}{3} + \tfrac{13}{3} + \tfrac{14}{3} \big) + \tfrac{6}{27} \cdot 3 = 3 $$
Varyansı ise $\frac{14}{9} = \frac{\hat\sigma^2}{3}$'tür. Bu bir rastlantı değildir: $X_j^*$ değişkenleri $P^*$ altında ortalaması $\bar x$ ve varyansı $\hat\sigma^2$ olan b.a.d. değişkenlerdir, bu yüzden her veri kümesi için $E^* \bar X^* = \bar x$ ve $\operatorname{Var}^* \bar X^* = \frac{\hat\sigma^2}{n}$ olur.
:::

::: figure fig:boot-exact-n3 {fig=p2-boot-exact-n3 width=0.68}
1, 2, 6 verisinin ortalamasının tam bootstrap dağılımı. Her çubuk, 10 ayrı yeniden örneklemden biridir; değerleriyle etiketlenmiştir, ortalamasındadır ve yüksekliği $27 P^*$'dır.
:::

Demek ki ortalama için bootstrap standart hatası, $\frac{\sigma}{\sqrt n}$'nin yerine koyma değeri olan $\frac{\hat\sigma}{\sqrt n}$'dir (@prop:boot-plug-in-variance). Ortanca gibi bir istatistik için formül yoktur ve $n$ yaklaşık 15'i aştığında yeniden örneklemlerin sayısı hepsini listelemek için çok büyüktür.

## Monte Carlo yaklaşımı

Bootstrap dağılımını, P1'in [[monte-carlo-estimator|Monte Carlo yöntemiyle]] (@def:monte-carlo-estimator) ondan örneklem çekerek yaklaşık olarak buluruz. Bir bilgisayar $B$ bağımsız bootstrap örneklemi çeker ve $\hat\theta_1^*, \dots, \hat\theta_B^*$ kopyalarını hesaplar. Bunların histogramı, @fig:boot-opening içindeki gibi bootstrap dağılımına yaklaşır. Bu bölümün Go paketi, tohumlu bir üreteçle bir yeniden örneklem çeker:

```go file=examples/P2/bootstrap/bootstrap.go region=resample
n := len(x)
xs := make([]float64, n)
for i := range xs {
    xs[i] = x[rng.IntN(n)]
}
return xs
```

`Replicates` fonksiyonu bunu $B$ kez çağırır ve istatistiği uygular. Cevap bu durumda iki hata taşır. İstatistiksel hata, bootstrap dağılımı ile gerçek örnekleme dağılımı arasındaki farktır. $F_n \ne F$ olmasından gelir ve onu yalnızca daha fazla veri azaltır. Monte Carlo hatası, $B$ kopya ile bootstrap dağılımı arasındaki farktır. $B < \infty$ olmasından gelir ve onu daha fazla hesaplama azaltır.

::: proposition prop:boot-mc-error (İki hata)
$x \in \mathbb{R}$ sabit olsun. $G_n(x) = P^*(\hat\theta^* - \hat\theta \le x)$, yani $P(\hat\theta - \theta \le x)$'in bootstrap kestirimi olsun ve $\hat G_B(x) = \frac1B \#\{b : \hat\theta_b^* - \hat\theta \le x\}$ onun Monte Carlo kestirimi olsun. Veriler verilmişken,
$$ E\big(\hat G_B(x) \mid \text{veri}\big) = G_n(x) , \qquad \operatorname{Var}\big(\hat G_B(x) \mid \text{veri}\big) = \frac{G_n(x)(1 - G_n(x))}{B} \le \frac{1}{4B} . $$
Rastgele veriler üzerinde, $\operatorname{Var} \hat G_B(x) = \operatorname{Var} G_n(x) + \frac1B E\big[G_n(x)(1 - G_n(x))\big]$ olur.
:::

::: proof
Veriler verilmişken $\mathbf{1}\{\hat\theta_b^* - \hat\theta \le x\}$ göstergeleri, parametresi $G_n(x)$ olan bağımsız Bernoulli değişkenleridir. Bu yüzden $B \hat G_B(x)$, $B$ denemeli binom dağılımına sahiptir. Bu da koşullu ortalamayı ve varyansı verir ve $p(1 - p) \le \frac14$ olur. Koşullu varyans formülü (@thm:total-variance) şunu verir:
$$ \operatorname{Var} \hat G_B(x) = E\big[\operatorname{Var}(\hat G_B(x) \mid \text{veri})\big] + \operatorname{Var}\big(E(\hat G_B(x) \mid \text{veri})\big) , $$
Bu, son formüldür.
:::

::: lean prop:boot-mc-error
:::

İlk terim $B$'ye bağlı değildir, ikinci terim ise $\frac1B$ gibi azalır. Bu yüzden $B$, $n$'ye göre büyük olduğunda daha fazla yeniden örneklem yardımcı olmaz: istatistiksel hata baskın gelir.

::: pitfall pit:boot-no-new-data (Yeniden örnekleme yeni veri üretmez)
Bootstrap örneklemleri, verilerin ötesinde bilgi içermez. $\hat\theta^*$'nın bootstrap dağılımı $\theta$'nın değil $\hat\theta$'nın çevresinde merkezlenir, bu yüzden kopyaların ortalaması $\theta$ için daha iyi bir kestirim değildir. Bootstrap, $\theta$'nın değerini değil, $\hat\theta - \theta$ hatasının yayılımını ve biçimini kestirir.
:::

::: check chk:boot-idea
1. 4 ayrı değerden oluşan bir örneklemin kaç ayrı yeniden örneklemi vardır? Verinin kendisine eşit olan yeniden örneklemin olasılığı nedir?
2. 10 noktalık bir yeniden örneklemin sayımları $(2, 2, 1, 1, 1, 1, 1, 1, 0, 0)$'dır. Olasılığı nedir?
3. Veriler verilmişken, $\hat G_B(x)$'in Monte Carlo standart sapmasının her $x$ için en çok 0.005 olması için $B$ ne kadar büyük olmalıdır?
:::
