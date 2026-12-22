---
title: Periyot ikilenmesi
source: content/N10-dynamical-systems/07-logistic-family/02-logi-period-doubling.md
source_hash: "705072f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mu = 3$ değerinde $p_\mu$ sabit noktası kararlılığını yitirir ve @fig:logi-cobwebs içindeki örümcek ağı bunun yerine periyodu $2$ olan bir çevrime oturur. Bu kısım çevrimi doğumundan, sırası gelince onun da kararlılığını yitirdiği ana kadar izler. Sonra bu tür olayların bütün dizisini izler. Bu dizi $\mu_\infty = 3.5699$ değerinde biter.

## 2-çevriminin doğuşu

@ex:orb-logistic-two-cycle, $f_\mu$ dönüşümünün $2$-çevrimini ve çarpanını bulmuştu. Bunun verdiklerini bir araya getiriyoruz.

::: proposition prop:logi-two-cycle (2-çevrimi)
$\mu > 3$ için $f_\mu$ lojistik dönüşümünün, asal periyodu $2$ olan tek bir çevrimi vardır:
$$ q_{1,2} = \frac{(\mu + 1) \mp \sqrt{(\mu + 1)(\mu - 3)}}{2\mu} , $$
ve $0 < q_1 < p_\mu < q_2 < 1$ sağlanır. Çarpanı $4 + 2\mu - \mu^2 = 5 - (\mu - 1)^2$ değeridir. Çevrim $3 < \mu < 1 + \sqrt6$ için çeker, $\mu > 1 + \sqrt6$ için iter ve $\mu \to 3$ iken $q_1, q_2 \to p_3 = \frac23$ olur.
:::

::: proof
$f_\mu^2$ dönüşümünün sabit noktaları dördüncü dereceden bir polinomun kökleridir ve @ex:orb-logistic-two-cycle gereğince bunlar $0$, $p_\mu$, $q_1$ ve $q_2$ değerleridir. $\mu > 3$ için $q_1 < q_2$ sayıları gerçek ve farklıdır. Ayrıca $0$ ve $p_\mu$ değerlerinden farklıdırlar, çünkü $f_\mu$ dönüşümünün bir sabit noktası başka bir noktayla yer değiştirmez. Böylece $\{ q_1, q_2 \}$ tek $2$-çevrimidir. İki nokta da pozitiftir, çünkü toplamları ve çarpımları pozitiftir. $q_2 < 1$ eşitsizliği $\sqrt{(\mu + 1)(\mu - 3)} < \mu - 1$ anlamına gelir. Bu doğrudur, çünkü $(\mu + 1)(\mu - 3) = (\mu - 1)^2 - 4$.

@eq:logi-above-diagonal gereğince $(0, p_\mu)$ üzerinde $f_\mu(x) > x$ ve $(p_\mu, 1)$ üzerinde $f_\mu(x) < x$ olur. $q_1$ ve $q_2$ ikisi de $p_\mu$'den küçük olsaydı $q_2 = f_\mu(q_1) > q_1$ ve $q_1 = f_\mu(q_2) > q_2$ elde ederdik. Bu imkânsızdır. Aynı akıl yürütme ikisinin de $p_\mu$'yü aştığı durumu dışarıda bırakır. Çarpan @ex:orb-logistic-two-cycle örneğinde hesaplanmıştı. Çarpan ancak ve ancak $4 < (\mu - 1)^2 < 6$, yani $3 < \mu < 1 + \sqrt6$ ise $(-1, 1)$ aralığındadır. $\mu > 1 + \sqrt6$ için $-1$'den küçüktür. Son iddia formülden çıkar, çünkü kök $\mu = 3$ değerinde sıfır olur.
:::

@fig:logi-two-cycle doğuşu gösteriyor. $f_\mu^2$ dönüşümünün $p_\mu$ noktasındaki eğimi, @eq:orb-cycle-derivative gereğince, $(2 - \mu)^2$ değeridir. Bu eğim $1 < \mu < 3$ için $1$'den küçük, $\mu > 3$ için $1$'den büyüktür. Eğim $1$'i geçerken $f_\mu^2$ dönüşümünün grafiği $p_\mu$ etrafında döner ve köşegenle iki yeni kesişim, $p_\mu$'nün iki yanında ortaya çıkar. Bunlar $2$-çevriminin noktalarıdır. Sabit nokta kararlılığını çevrime devreder: $\mu = 3$ değerinden sonra iter ve çevrim çeker. Bölüm 5, bu çatallanmayı, yani flip çatallanmasını, keyfî bir dönüşüm ailesinde inceler. Flip, bir çarpan $-1$'den geçtiğinde ortaya çıkar.

::: figure fig:logi-two-cycle {fig=n10-logi-two-cycle panels=2 width=1.0}
$2$-çevriminin doğuşu. (a) $\mu = 2.8$, $3$ ve $3.2$ için $f_\mu^2$ dönüşümünün $p_\mu$ civarındaki grafiği ve köşegen (kesikli). $p_\mu$ noktasındaki eğimi $(2 - \mu)^2$ değeridir. Bu değer $1$'den küçük, $1$'e eşit ve $1$'den büyüktür. $\mu = 3.2$ için grafik köşegeni $q_1 < p_\mu < q_2$ noktalarında keser. (b) $\mu$'ye karşı $p_\mu$ sabit noktası ve $q_1, q_2$ $2$-çevrimi. Çektikleri yerde düz, ittikleri yerde kesikli çizilmiştir. Çentikler $3$ ve $1 + \sqrt6$ değerlerini gösterir.
:::

## Çağlayan

$\mu_2 = 1 + \sqrt6$ değerinde $2$-çevriminin çarpanı $-1$'den geçer ve $f_\mu^2$ için hikâye tekrarlanır. Çevrimin her $q_j$ noktası, çarpanı $-1$'den geçen bir $f_\mu^2$ sabit noktasıdır. $q_j$ yakınında $f_\mu^2$ dönüşümünün grafiği, $f_\mu$ dönüşümünün grafiğinin $p_\mu$ yakınında döndüğü gibi döner ve $q_j$ etrafında $f_\mu^2$ dönüşümünün bir $2$-çevrimi belirir. Bunlar birlikte $f_\mu$ dönüşümünün asal periyodu $4$ olan bir çevrimini oluşturur. Bu çevrim çeker, $2$-çevrimi ise iter. Sayısal olarak $4$-çevrimi $\mu_3 = 3.544090$ değerinde kararlılığını yitirir. Orada periyodu $8$ olan çeken bir çevrim belirir ve böyle sürer.

Bu dizi, lojistik ailenin **periyot ikilenmesi çağlayanı**dır (period-doubling cascade): $\mu_1 < \mu_2 < \mu_3 < \cdots$ parametre dizisi öyledir ki $\mu_n < \mu < \mu_{n+1}$ için $f_\mu$ dönüşümünün periyodu $2^n$ olan çeken bir çevrimi vardır. Bu çevrim $\mu_n$ değerinde, periyodu $2^{n-1}$ olan çevrimden doğar. O çevrimin çarpanı $-1$'den geçtiğinde bu olur. İlk değerler şunlardır:

| $n$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| --- | --- | --- | --- | --- | --- | --- |
| $\mu_n$ | $3$ | $3.449490$ | $3.544090$ | $3.564407$ | $3.568759$ | $3.569692$ |

ve şu değere yakınsarlar:
$$ \mu_\infty = 3.5699456\ldots . $$ {#eq:logi-mu-infinity}
$\mu_{n+1} - \mu_n$ farkları $4.75$, $4.66$, $4.67$, $4.67$ çarpanlarıyla küçülür. @sec:logi-feigenbaum bu çarpanları açıklar. $\mu_\infty$ değerinde dönüşümün her $2^n$ periyodu için bir çevrimi vardır. Hepsi iter ve başka çevrim yoktur. $\mu_\infty$ ötesinde @fig:logi-opening içindeki resimde görülen çekici, aralığın bantlarını doldurur ve $\frac12$ noktasının yörüngesi hiçbir periyot göstermez. Bantları, başka bir periyodun çevriminin çektiği pencereler keser. En geniş pencere, periyodu üç olan pencere, @sec:logi-li-yorke kısmının konusudur.

## Çatallanma diyagramını hesaplamak

N4'teki denklemlerde olduğu gibi çatallanma diyagramı, çekiciyi parametreye karşı çizer. Bir dönüşüm için bunu, tek bir yörüngeyi izleyip başlangıcını atarak ve geriye kalanı kaydederek hesaplarız. Hangi yörünge izlenmeli? @sec:logi-schwarzian, $f_\mu$ dönüşümünün çeken bir çevrimi varsa kritik nokta $\frac12$'nin yörüngesinin ona yakınsadığını ve böyle en çok bir çevrim olduğunu ispatlar. Yani $\frac12$ noktasının yörüngesi yeter.

::: algorithm alg:logi-diagram (Lojistik dönüşümün çekicisi)
1. girdi: bir $\mu$ parametresi, geçici rejimin $T$ uzunluğu, en büyük periyot $P$, $N$ örnek sayısı ve $\varepsilon$ toleransı
2. $x \leftarrow \frac12$; $T$ kez tekrarlayın: $x \leftarrow f_\mu(x)$
3. $y \leftarrow x$; $p = 1, \ldots, P$ için: $y \leftarrow f_\mu(y)$; $|y - x| < \varepsilon$ ise $y, f_\mu(y), \ldots, f_\mu^{p-1}(y)$ olan $p$ noktayı artan sırayla ve $p$ periyodunu döndürün
4. yörüngenin sonraki $N$ noktasını ve $0$ periyodunu döndürün
:::

Adım 3, yörünge çevrimin $\varepsilon$ yakınına geldiğinde çevrimi algılar. Sonra $|f_\mu^p(x) - x| < \varepsilon$ olan en küçük $p$ periyodunu döndürür. Go paketi `logistic` içindeki `Attractor` fonksiyonu algoritmayı izler.

```go file=examples/N10/logistic/logistic.go region=diagram
x := 0.5
for k := 0; k < transient; k++ {
    x = F(mu, x)
}
y := x
for p := 1; p <= maxPeriod; p++ {
    y = F(mu, y)
    if math.Abs(y-x) < tol {
        pts := make([]float64, p)
        for i := range pts {
            pts[i] = y
            y = F(mu, y)
        }
        sort.Float64s(pts)
        return pts, p
    }
}
pts := make([]float64, samples)
for i := range pts {
    x = F(mu, x)
    pts[i] = x
}
return pts, 0
```

Testler algoritmayı $T = 5000$, $P = 64$ ve $\varepsilon = 10^{-9}$ ile çalıştırır. $\mu = 2.5$, $3.2$, $3.5$ ve $3.55$ için $1$, $2$, $4$ ve $8$ periyotlarını, $\mu = 3.83$ ve $3.74$ için $3$ ve $5$ periyotlarını, $\mu = 3.9$ için ise hiçbir periyot bulmazlar. @fig:logi-opening aynı yörüngeleri $\mu$'nün $260$ değerinde, $1000$ uzunluğunda bir geçici rejimle izler. Algılanan bir periyot yerine $5000$ örnek kullanır ve bir ızgaranın hücrelerini, içlerine düşen örnek sayısına göre gölgelendirir.

::: pitfall pit:logi-near-flip
Bir flip çatallanması yakınında, çeken çevrimin çarpanı çatallanmadan önce $-1$'e yakındır ve yeni çevrimin çarpanı çatallanmadan sonra $1$'e yakındır. Bu yüzden yörüngeler çevrime yavaş yaklaşır ve sabit uzunlukta bir geçici rejim yetmeyebilir. $\mu_2$ değerinin biraz üstündeki $\mu = 3.45$ değerinde $4$-çevriminin çarpanı $0.99$ olur. $\frac12$ noktasından $T = 1000$ adım sonra $x$ noktası için $|f_\mu^4(x) - x| = 3 \cdot 10^{-6}$ olur ve bu değer $\varepsilon = 10^{-9}$ değerinin çok üstündedir. O zaman algoritma, çeken bir çevrim olduğu hâlde hiçbir periyot bildirmez. $\mu_n$ yakınında diyagram, çevrimden daha kalın bir dal gösterir.
:::

::: check chk:logi-period-doubling
1. $\mu = 1 + \sqrt5$ için $f_\mu$ dönüşümünün $2$-çevrimini ve çarpanını hesaplayın.
2. $\mu = 1 + \sqrt6$ değerinde $2$-çevriminin çarpanı kaçtır ve çevrime orada ne olur?
3. $\mu = 3.5$ değerinde $\frac12$ noktasının yörüngesi bir $4$-çevrimine yakınsar. $f_{3.5}$ dönüşümünün bir $2$-çevrimi var mı ve çeker mi?
:::
