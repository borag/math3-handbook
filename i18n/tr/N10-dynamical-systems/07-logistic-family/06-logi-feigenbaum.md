---
title: Feigenbaum ölçeklenmesi
source: content/N10-dynamical-systems/07-logistic-family/06-logi-feigenbaum.md
source_hash: "cc196102"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çağlayanın $\mu_n$ parametreleri arasındaki farklar her adımda $4.67$'ye yakın bir çarpanla küçülür. 1975'te Feigenbaum aynı çarpanı, $\mu \sin(\pi x)$ gibi tek maksimumlu başka dönüşüm ailelerinde de buldu ve bunu açıkladı [@feigenbaum1978]. Bu kısım çarpanı çok basamağa kadar hesaplar ve onun hakkında bilinenleri söyler.

## Süperkararlı çevrimler

$\mu_n$ parametrelerini hesaplamak zordur, çünkü $\mu_n$ değerinde bir çevrimin çarpanı $-1$ olur ve yörüngeler ona yavaş yaklaşır (@pit:logi-near-flip). Daha iyi bir dizi var. $f_\mu$ dönüşümünün bir $\{ q_0, \ldots, q_{m-1} \}$ çevriminin çarpanı $f_\mu'(q_0) \cdots f_\mu'(q_{m-1})$, $0$ ise bu çevrime **süperkararlı çevrim** (superstable cycle) denir.

::: proposition prop:logi-superstable (Süperkararlı çevrimler)
$1 < \mu \le 4$ olsun.

1. $f_\mu$ dönüşümünün bir çevrimi ancak ve ancak $\frac12$ noktasını içeriyorsa süperkararlıdır. Böyle bir çevrim çeker ve $f_\mu$ dönüşümünün tek çeken çevrimidir.
2. Her $m \ge 1$ için $f_\mu^m(\frac12) - \frac12$ sayısı, $\mu$ cinsinden $2^m - 1$ dereceli bir polinomdur. Bu yüzden $\frac12$ noktasının periyodu $m$'yi bölen bir çevrim üzerinde bulunduğu en çok $2^m - 1$ tane $\mu$ parametresi vardır.
:::

::: proof
$f_\mu'(q_0) \cdots f_\mu'(q_{m-1})$ çarpımı ancak ve ancak bir $j$ için $f_\mu'(q_j) = \mu (1 - 2 q_j)$ sıfırsa, yani $q_j = \frac12$ ise sıfır olur. $0$ çarpanı $(-1, 1)$ aralığındadır, bu yüzden çevrim @prop:orb-cycle-derivative gereğince çeker ve @cor:logi-one-cycle başka hiçbir çevrimin çekmediğini gösterir.

İkinci madde için $x_0 = \frac12$ ve $x_{k+1} = \mu x_k (1 - x_k)$ alın. O zaman $x_1 = \frac{\mu}{4}$, $\mu$ cinsinden $1$ derecelidir. $x_k$'nin derecesi $d_k$ ve baş katsayısı $c_k$ ise, $\mu x_k - \mu x_k^2$ ifadesinin derecesi $2 d_k + 1$ ve baş katsayısı $-c_k^2 \ne 0$ olur. Böylece $d_{k+1} = 2 d_k + 1$ ve $d_m = 2^m - 1$ bulunur. Sıfırdan farklı $2^m - 1$ dereceli bir polinomun en çok $2^m - 1$ kökü vardır.
:::

Çağlayan boyunca $2^n$ periyotlu çevrim, $\mu_n$ değerinde, geldiği çevrimin $-1$ çarpanının karesi olan $1$ çarpanıyla doğar. $\mu_{n+1}$ değerinde $-1$ çarpanıyla ölür. Bu ikisinin arasında çarpan $0$'dan geçer ve orada çevrim $\frac12$ noktasını içerir. Bu parametreye $s_n$ deriz. Yani $s_0 = 2$ olur ve burada $p_2 = \frac12$'dir. @exr:logi-superstable-two ise $s_1 = 1 + \sqrt5$ olduğunu gösterir. $n \ge 1$ için bu parametreler çağlayanla iç içe geçer, $\mu_n < s_n < \mu_{n+1}$, ve limitleri aynıdır: $\mu_\infty$.

## Süperkararlı parametrelerin hesaplanması

$s_n$ parametresi, $m = 2^n$ için $G(\mu) = f_\mu^m(\frac12) - \frac12$ fonksiyonunun bir köküdür. Newton yöntemi, yakın bir noktadan başlarsa onu hızla bulur. $G$'nin türevi yörünge boyunca zincir kuralından gelir: $x_k = f_\mu^k(\frac12)$ ve $x_k'$ onun $\mu$'ye göre türeviyse şu eşitlikler geçerlidir:
$$ x_{k+1} = \mu x_k (1 - x_k) , \qquad x_{k+1}' = x_k (1 - x_k) + \mu (1 - 2 x_k) \, x_k' , $$ {#eq:logi-parameter-derivative}
burada $x_0 = \frac12$ ve $x_0' = 0$'dır. Başlangıç noktası için farkların küçülmesinin kendisini kullanırız. Farkların bir sonraki oranı sonuncusuna, $\delta_{n-2}$'ye yakınsa, bir sonraki fark yaklaşık $(s_{n-1} - s_{n-2})/\delta_{n-2}$ olmalıdır.

::: algorithm alg:logi-superstable (Süperkararlı parametreler)
1. girdi: bir $k \ge 1$ sayısı
2. $s_0 \leftarrow 2$; $s_1 \leftarrow 1 + \sqrt5$; $\delta \leftarrow 4$
3. $n = 2, \ldots, k$ için:
4. $\quad m \leftarrow 2^n$; $\mu \leftarrow s_{n-1} + (s_{n-1} - s_{n-2})/\delta$
5. $\quad$ tekrarlayın: @eq:logi-parameter-derivative ile $x_m$ ve $x_m'$ değerlerini hesaplayın; $\mu \leftarrow \mu - (x_m - \frac12)/x_m'$; adım $10^{-15} \mu$ değerinin altına inene kadar
6. $\quad s_n \leftarrow \mu$; $\delta \leftarrow (s_{n-1} - s_{n-2})/(s_n - s_{n-1})$
7. $s_0, \ldots, s_k$ değerlerini döndürün
:::

Başlangıç noktası önemlidir. $G$ polinomunun derecesi $2^m - 1$'dir ve $\mu_\infty$'un ötesinde hızla salınır, kökleri pencerelerin süperkararlı parametrelerindedir. Kötü bir başlangıçtan Newton yöntemi bunlardan birine düşebilir. `logistic` paketinin `Superstable` fonksiyonu algoritmayı izler.

```go file=examples/N10/logistic/logistic.go region=superstable
s := []float64{2, 1 + math.Sqrt(5)}
delta := 4.0
for n := 2; n <= k; n++ {
    gap := s[n-1] - s[n-2]
    mu, err := Newton(s[n-1]+gap/delta, 1<<n)
    if err != nil {
        return s, err
    }
    s = append(s, mu)
    delta = gap / (mu - s[n-1])
}
return s[:k+1], nil
```

Testler $s_0, \ldots, s_7$ değerlerini yayımlanmış değerlerle $10^{-10}$ hassasiyetle karşılaştırır ve $s_n$ değerinde $\frac12$ noktasının asal periyodunun $2^n$ olduğunu kontrol eder. Aşağıdaki değerleri verirler.

| $n$ | $s_n$ | $\delta_n = \dfrac{s_n - s_{n-1}}{s_{n+1} - s_n}$ |
| --- | --- | --- |
| $0$ | $2$ | |
| $1$ | $3.2360679775$ | $4.708943$ |
| $2$ | $3.4985616993$ | $4.680771$ |
| $3$ | $3.5546408628$ | $4.662960$ |
| $4$ | $3.5666673799$ | $4.668404$ |
| $5$ | $3.5692435316$ | $4.668954$ |
| $6$ | $3.5697952937$ | $4.669157$ |
| $7$ | $3.5699134654$ | $4.669191$ |
| $8$ | $3.5699387742$ | $4.669199$ |
| $9$ | $3.5699441946$ | |

Oranlar, @fig:logi-feigenbaum içindeki resimde görüldüğü gibi $4.6692$'de durulur. Farklar belli bir yerden sonra $\delta$ çarpanıyla küçülürse, $s_n$'den sonra kalan farkların toplamı $(s_n - s_{n-1})/(\delta - 1)$ olur. $n = 9$ ile bu, $\mu_\infty \approx 3.56994567$ verir ve @eq:logi-mu-infinity ile uyuşur.

::: figure fig:logi-feigenbaum {fig=n10-logi-feigenbaum panels=2 width=1.0}
Süperkararlı parametreler. (a) $n = 1, \ldots, 9$ için $s_n - s_{n-1}$ farkları, logaritmik ölçekte. Eğimi $-\log_{10} \delta$ olan bir doğru üzerinde yer alırlar. (b) Ardışık farkların $\delta_n$ oranları, $\delta = 4.6692$ değerinde (kesikli çizgi) düzleşir.
:::

## Feigenbaum teoremi

Resimde ikinci bir sayı görünür. $s_n$ değerinde kritik nokta $\frac12$, $2^n$ periyotlu çevrim üzerindedir. $d_n = f_{s_n}^{2^{n-1}}(\frac12) - \frac12$, $\frac12$ noktasının çevrimin yarım tur ötesindeki noktasına uzaklığı olsun. Değerler $0.30902$, $-0.11640$, $0.045975$, $-0.018326$, $0.0073184$'tür ve $d_n/d_{n+1}$ oranları $-2.6547$, $-2.5318$, $-2.5087$, $-2.5041$, $-2.5032$, $-2.5030$ ve $n = 7$'den başlayarak $-2.5029$'dur. Her adımda $\frac12$ civarındaki resim yaklaşık $2.5$ çarpanıyla küçülür ve ters döner.

::: theorem thm:logi-feigenbaum (Feigenbaum ölçeklenmesi)
Öyle sabitler vardır ki
$$ \delta = 4.6692016091\ldots , \qquad \alpha = 2.5029078750\ldots $$ {#eq:logi-feigenbaum}
lojistik aile için şu yakınsamalar geçerlidir:
$$ \frac{s_n - s_{n-1}}{s_{n+1} - s_n} \to \delta , \qquad \frac{d_n}{d_{n+1}} \to -\alpha , $$
aynısı $s_n$ yerine $\mu_n$ için de geçerlidir. Limitler, ikinci dereceden tek bir maksimumu olan ve aynı biçimde bir periyot ikilenmesi çağlayanından geçen pürüzsüz dönüşümlerin her tek parametreli ailesi için aynıdır; $\mu \sin(\pi x)$ buna bir örnektir.
:::

$\delta$ sayısına **Feigenbaum sabiti** (Feigenbaum constant) denir. Teoremi ispatlamıyoruz ama sabitlerin nereden geldiğini söyleyebiliriz. @fig:logi-self-similar içindeki resim nedeni gösteriyor: $\mu_\infty$ yakınında çatallanma diyagramı kendini daha küçük bir ölçekte tekrarlar. $\frac12$ çevresinde uygun bir aralıkla kısıtlandığında $f_\mu^2$ dönüşümünün $\frac12$'de bir minimum olan tek bir dönüm noktası vardır. Ters çevrilip tam boyuta ölçeklendiğinde, $f_\mu$ gibi tek maksimumlu bir dönüşüm olur. $\mu$, $s_n$'den $s_{n+1}$'e giderken, $f_\mu$'nün $s_{n-1}$'den $s_n$'e giderken geçirdiği sürece kabaca eşdeğer bir süreçten geçer. Bu adım dönüşümler üzerinde bir operatör tanımlar, *yeniden normalleştirme* operatörünü:
$$ (\mathcal{R} g)(x) = -\alpha \, g\bigl( g(-x/\alpha) \bigr) , $$ {#eq:logi-renormalization}
bu operatör $[-1, 1]$ aralığında $g(0) = 1$ maksimumlu çift $g$ dönüşümleri için yazılmıştır ve $\alpha = -1/g(1)$'dir. Feigenbaum, $\mathcal{R}$ operatörünün şu sabit noktası olduğunu ve $\mathcal{R}$'nin $g^*$ noktasındaki türevinin birim çemberin dışında tek bir özdeğeri olduğunu gözlemledi:
$$ g^*(x) = 1 - 1.5276330 \, x^2 + 0.1048152 \, x^4 + \cdots , $$
Bu özdeğer $\delta$'dır ve $\alpha = -1/g^*(1)$'dir. İki sayı da aileye bağlı değildir. Bir çağlayandan geçen aile, $g^*$'nin kararlı manifoldunu keser ve $s_n$ parametreleri kesişime $\delta$'nın belirlediği hızla yaklaşır.

Lanford, bilgisayar yardımıyla $g^*$'nin var olduğunu ve türevin belirtilen özdeğerlere sahip olduğunu ispatladı [@lanford1982]. Bilgisayar kullanmayan ve teoremdeki her aile için geçerli bir ispat, 1990'larda Sullivan, McMullen ve Lyubich'in karmaşık analiz kullanan çalışmalarından geldi. Akışkan konveksiyonunda ve elektrik devrelerinde çağlayanların ölçümleri $\delta$'ya yakın oranlar verir.

::: figure fig:logi-self-similar {fig=n10-logi-self-similar panels=2 width=1.0}
$\mu_\infty$ yakınında ölçeklenme. (a) $3 \le \mu \le \mu_\infty$ ve $0.2 \le x \le 0.95$ için çatallanma diyagramı. (b) $x = \frac12$ çevresinde $\mu_\infty - (\mu_\infty - 3)/\delta \le \mu \le \mu_\infty$ için diyagram; yatayda $\delta$, düşeyde $\alpha$ çarpanıyla gerilmiş ve ters çevrilmiş. İki resim neredeyse aynıdır.
:::

::: check chk:logi-feigenbaum
1. $\mu_3 = 3.544090$, $\mu_4 = 3.564407$ ve $\delta \approx 4.669$ değerlerini kullanarak $\mu_5$'i tahmin edin.
2. $s_2$, $s_3$ ve $\delta$ değerlerinden $\mu_\infty$'u tahmin edin.
3. $\mu = s_2$ değerinde $4$-çevriminin çarpanı nedir ve $f_{s_2}$ dönüşümünün ikinci bir çeken çevrimi olabilir mi?
:::
