---
title: "Ters çevirme ve ağlar"
source: content/P4-stochastic-processes/06-chains-queues/08-ctq-networks.md
source_hash: "7cf5f9a8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ters çevrilmiş zaman, bir kuyruğun ayrılışlarının dağılımını gösterir: bir ayrılış, tersine oynatılan filmde bir varıştır.

## Ters zincirler {#sec:ctq-reversal}

::: definition def:ctq-reversal (Zamanda ters çevirme)
$Q$ indirgenemez ve pozitif kalıcı olsun, durağan dağılımı $\pi$ olsun. Ters Q-matrisinin elemanları şunlardır:
$$ \hat q(x, y) = \frac{\pi(y) \, q(y, x)}{\pi(x)} \quad (x, y \in S) . $$
$X_0 \sim \pi$ ve $T > 0$ olsun. $[0, T]$ üzerinde **zincirin zamanda tersi** (time reversal of the chain), $0 \le t < T$ için $\hat X_t = \lim_{s \uparrow T - t} X_s$ ve $\hat X_T = X_0$ olan süreçtir.
:::

::: lean def:ctq-reversal
:::

Sol limitler $\hat X$'in yolunu sağdan sürekli yapar. Sabit tutulan bir $t$ anında hiçbir şeyi değiştirmezler, çünkü sabit tutulan bir anda sıçrama olasılığı $0$'dır.

::: proposition prop:ctq-reversal (Ters zincir) {lean="none: this library has only the rates, not the law of the reversed process"}
$\hat Q$ matrisi, $\hat q(x) = q(x)$ ve $\pi \hat Q = 0$ olan indirgenemez bir Q-matrisidir ve patlamasızdır. $\hat X$ süreci, $[0, T]$ üzerinde, Q-matrisi $\hat Q$ ve başlangıç dağılımı $\pi$ olan minimal zincirdir. Özel olarak, bütün $x \ne y$'ler için $\pi(x) q(x, y) = \pi(y) q(y, x)$ [[detailed-balance|ayrıntılı dengesi]] geçerliyse, $[0, T]$ üzerinde $\hat X$'in dağılımı $X$'in dağılımıyla aynıdır.
:::

::: proof
@eq:ctq-balance denge denklemi $\sum_{y \ne x} \hat q(x, y) = \sum_{y \ne x} \pi(y) q(y, x) / \pi(x) = q(x)$ verir ve bu $-\hat q(x, x)$'tir. Demek ki $\hat Q$, $\hat q(x) = q(x)$ olan bir Q-matrisidir. Ayrıca $\sum_x \pi(x) \hat q(x, y) = \pi(y) \sum_x q(y, x) = 0$'dır. $Q$ için hızları pozitif olan bir yol, ters yönde $\hat Q$ için de böyle bir yoldur, dolayısıyla $\hat Q$ indirgenemezdir.

$y_0, \ldots, y_n$ durumlarını ve $0 = t_0 < t_1 < \cdots < t_n < t_{n+1} = T$ zamanlarını alın. @eq:ctq-path-weight içindeki gibi, $X$'in bu durumları ziyaret eden ve $t_1, \ldots, t_n$'de sıçrayan yolunun yoğunluğu şudur:
$$ \pi(y_0) \prod_{k=1}^{n} q(y_{k-1}, y_k) \, \exp\Big( -\sum_{k=0}^{n} q(y_k) (t_{k+1} - t_k) \Big) . $$
$\hat X$'in yolu o zaman $y_n, \ldots, y_0$'ı, $T - t_n < \cdots < T - t_1$'deki sıçramalarla ziyaret eder. Matrisi $\hat Q$ olan ve $\pi$ dağılımından başlayan zincir, bu ters yola, $\pi(y_0) \prod_k q(y_{k-1}, y_k)$ yerine $\pi(y_n) \prod_k \hat q(y_k, y_{k-1})$ içeren ve, $\hat q(x) = q(x)$ olduğundan, üstel çarpanı aynı olan yoğunluğu verir. Tanım gereğince $\pi(y_k) \hat q(y_k, y_{k-1}) = \pi(y_{k-1}) q(y_{k-1}, y_k)$'dir. Bunu $k = n, n - 1, \ldots, 1$ için kullanırız ve iki yoğunluk eşit olur. Demek ki $\hat X$ ve matrisi $\hat Q$ olan zincir, $T$'ye kadar sonlu sayıda sıçraması olan her olaya aynı olasılığı verir. $X$ patlamadığından $\hat X$ için bu olasılıkların toplamı $1$'dir. Dolayısıyla öteki zincir için de toplamları $1$'dir ve o zincir $\pi$ dağılımından başlayarak $T$'den önce patlamaz. Burada $\pi > 0$'dır ve $T$ keyfîdir, dolayısıyla $\hat Q$ patlamasızdır.
:::

Durağan dağılımı olan bir doğum-ölüm zinciri ayrıntılı dengeyi sağlar (@eq:mkv-detailed-balance). Demek ki durağan bir M/M/c kuyruğu zamanın iki yönünde de aynı görünür. @fig:ctq-reversal bunu tek sunucu için gösterir.

::: figure fig:ctq-reversal {fig=p4-ctq-reversal width=1.0 panels=2}
(a) $\lambda = 2$ ve $\mu = 3$ olan durağan M/M/1 kuyruğunun $[0, 10]$ üzerindeki bir yolu, numpy tohumu $5$ ile; ayrılışları eksende işaretlenmiştir. (b) Aynı yol ters çevrilmiş zamanda. İşaretler artık varışlardır.
:::

## Burke teoremi {#sec:ctq-burke}

::: lemma lem:ctq-arrivals (Bir kuyruktaki varışlar) {lean="none: the proof needs the fact that Poisson arrivals see time averages in continuous time, which is not in Lean yet"}
$X$, patlamayan ve bütün durumlarda aynı $\lambda_k = \lambda > 0$ doğum hızı olan bir doğum-ölüm zinciri olsun. O zaman yukarı sıçramalarının zamanları, hızı $\lambda$ olan ve $X_0$'dan bağımsız olan bir Poisson süreci oluşturur.
:::

::: proof
Zinciri iki tür saatle kurun. Bir saat doğumlar için, dağılımı $\operatorname{Exp}(\lambda)$ olan bağımsız boşluklarla çalar ve $X_0$'a bağlı değildir. Zincir bir $k \ge 1$ durumuna girdiğinde, bir ölüm için $\operatorname{Exp}(\mu_k)$ dağılımlı yeni bir saat başlar. Zincir, ikisinden ilki çaldığında sıçrar. Belleksizlik özelliği gereğince, her sıçrama zamanında doğum saatinden geriye kalan sürenin dağılımı $\operatorname{Exp}(\lambda)$'dır ve bu süre geçmişten bağımsızdır. Demek ki $k$'deki kalma süresi, dağılımları $\operatorname{Exp}(\lambda)$ ve $\operatorname{Exp}(\mu_k)$ olan bağımsız değişkenlerin minimumudur. Bu sürenin $s$'yi aşması ve sonra bir doğumla bitmesi olasılığı $\int_s^\infty \lambda e^{-(\lambda + \mu_k) u} \, du = e^{-(\lambda + \mu_k) s} \frac{\lambda}{\lambda + \mu_k}$'dir. Demek ki kalma süresinin dağılımı $\operatorname{Exp}(\lambda + \mu_k)$'dir ve bu süre sıçramanın yönünden bağımsızdır. Bunlar minimal zincirin kurallarıdır. Doğumlar, bir Poisson süreci olan (@thm:mkv-poisson-increments) doğum saatinden gelir.
:::

::: theorem thm:ctq-burke (Burke teoremi) {lean="none: the proof needs the Markov property of the minimal chain, which is not in Lean yet"}
$X$, varış hızı $\lambda$ olan durağan bir M/M/c kuyruğu olsun; burada $\rho < 1$ ya da $c = \infty$'dur. $D_t$, $(0, t]$'deki ayrılışların sayısı olsun. O zaman $(D_t)$, hızı $\lambda$ olan bir Poisson sürecidir ve her $t$ için, $t$'ye kadarki $(D_s)_{s \le t}$ ayrılışları $X_t$'den bağımsızdır.
:::

::: proof
$T$'yi sabitleyin. @prop:ctq-reversal ve ayrıntılı denge gereğince, $[0, T]$ üzerinde $\hat X$'in dağılımı aynı durağan kuyruğun dağılımıdır. $X$'in $s$ anındaki bir ayrılışı, $\hat X$'in $T - s$ anındaki bir yukarı sıçramasıdır. @lem:ctq-arrivals gereğince $\hat X$'in yukarı sıçramaları $[0, T]$ üzerinde, hızı $\lambda$ olan ve $\hat X_0$'dan bağımsız bir Poisson süreci oluşturur. Zamanı ters çevirmek, ayrık aralıklardaki nokta sayılarını bağımsız ve Poisson dağılımlı bırakır, dolayısıyla $D$, $[0, T]$ üzerinde bir Poisson sürecidir. Sıfır olasılıklı bir olay dışında $\hat X_0 = X_T$'dir. Dolayısıyla $(D_s)_{s \le T}$, $X_T$'den bağımsızdır. $T$ keyfî olduğundan teorem çıkar.
:::

Buna **Burke teoremi** (Burke's theorem) deriz. Ayrılışların hızı $\mu$'ye bağlı değildir.

::: pitfall pit:ctq-burke (Gelecekteki değil, geçmişteki ayrılışlar)
$t$'den sonraki ayrılışlar $X_t$'den bağımsız değildir: boş bir kuyruktan bir sonraki ayrılış daha geç gelir. $\lambda = 2$ ve $\mu = 3$ olan M/M/1 kuyruğunun $1$ tohumlu bir simülasyonunda, uzunluğu $5$ olan yaklaşık $80\,000$ aralıktaki ayrılışları saydık. Sayının, aralığın sonundaki durumla korelasyonu $0.0002$ oldu. Başındaki durumla ise $0.516$ oldu.
:::

Şimdi durağan bir kuyruğun ayrılışları, kendi bağımsız hizmetleri olan ikinci bir kuyruğa gitsin. Burke teoremi gereğince ikinci kuyruğun, hızı $\lambda$ olan Poisson varışları vardır. @exr:ctq-series gereğince iki kuyruktaki, aynı ana ait sayılar bağımsızdır; oysa ikinci kuyruğun her müşterisi birinciden gelmiştir.

## Jackson ağları {#sec:ctq-jackson}

Bir ağda (@fig:ctq-jackson) müşteriler daha önceki bir istasyona geri de gelebilir. Burke teoremi bunu kapsamaz, ama çarpım biçimi ayakta kalır.

::: definition def:ctq-jackson (Jackson ağı)
Bir **Jackson ağı**nın (Jackson network) $1, \ldots, N$ istasyonları vardır. $i$ istasyonunun, hizmet hızı $\mu_i$ olan $c_i$ sunucusu vardır ve bu istasyona dışarıdan, hızı $\alpha_i \ge 0$ olan bir Poisson süreci olarak müşteri gelir. $i$'de işi biten bir müşteri $r_{ij}$ olasılıkla $j \ne i$ istasyonuna gider ve $r_{i0} = 1 - \sum_j r_{ij}$ olasılıkla ağdan ayrılır. Bütün varışlar, hizmetler ve güzergâhlar bağımsızdır. Bir müşteri her istasyondan, belki birkaç hareketten sonra, ağdan ayrılabiliyorsa ağ açıktır.
:::

::: lean def:ctq-jackson
:::

Durum $x = (x_1, \ldots, x_N)$'dir, yani istasyonlardaki müşterilerin sayılarıdır. $r_{ii} = 0$ alırız ve $\mu_i(k) = \mu_i \min(k, c_i)$, $i$-inci birim vektör için de $e_i$ yazarız. Hızlar şunlardır:
$$ q(x, x + e_i) = \alpha_i, \quad q(x, x - e_i + e_j) = \mu_i(x_i) r_{ij}, \quad q(x, x - e_i) = \mu_i(x_i) r_{i0} . $$ {#eq:ctq-jackson-rates}
Ağ dengedeyse müşteriler $i$ istasyonundan, şu eşitlikleri sağlayan bir $\lambda_i$ hızıyla geçer:
$$ \lambda_j = \alpha_j + \sum_{i=1}^{N} \lambda_i r_{ij} \quad (j = 1, \ldots, N) . $$ {#eq:ctq-traffic}
Bunlar trafik denklemleridir. Açık bir ağda bunların yalnız bir çözümü vardır. Gerçekten de $R = (r_{ij})$ olsun. Her istasyondan başlayan bir müşteri, $N$ hareketten sonra pozitif olasılıkla ayrılmıştır. Dolayısıyla $R^N$'nin satır toplamları $1$'in altındadır ve geometrik hızla $R^n \to 0$'dır. O zaman $I - R$ tersinirdir ve $\lambda = \alpha (I - R)^{-1} = \alpha \sum_n R^n \ge 0$'dır.

::: proposition prop:ctq-jackson (Çarpım biçimi) {lean="none: the product form needs the traffic equations and a long check of the balance equations, which are not in Lean yet"}
Bir Jackson ağı açık olsun ve @eq:ctq-traffic denklemlerinin çözümü her $i$ için $0 < \lambda_i < c_i \mu_i$ koşulunu sağlasın. O zaman hızları @eq:ctq-jackson-rates ile verilen zincir indirgenemez, patlamasız ve pozitif kalıcıdır. Durağan dağılımı şudur:
$$ \pi(x) = \prod_{i=1}^{N} \pi_i(x_i) , $$
burada $\pi_i$, varış hızı $\lambda_i$ ve hizmet hızı $\mu_i$ olan M/M/$c_i$ kuyruğunun durağan dağılımıdır.
:::

::: proof
Hızlar en çok $\sum_i (\alpha_i + c_i \mu_i)$'dir, dolayısıyla patlama yoktur. Ağ her durumdan boşalabilir, çünkü müşteriler birbiri ardınca ayrılabilir. Boş durumdan her $x$'e ulaşabilir: $\lambda_i > 0$ olduğundan dışarıdan gelen bir müşteri $i$ istasyonuna ulaşabilir ve müşteriler birbiri ardınca içeri getirilebilir. Demek ki zincir indirgenemezdir. @thm:ctq-invariant gereğince geriye $\pi Q = 0$ olduğunu göstermek kalır.

Ters zinciri tahmin ederiz. $\hat q$, aynı istasyonları olan ve $\hat \alpha_i = \lambda_i r_{i0}$, $\hat r_{ij} = \lambda_j r_{ji} / \lambda_i$ ve $\hat r_{i0} = \alpha_i / \lambda_i$ olan ağın @eq:ctq-jackson-rates hızları olsun. @eq:ctq-traffic gereğince $\hat r_{i0} + \sum_j \hat r_{ij} = 1$'dir. Bütün $x \ne y$'ler için şunu kontrol ederiz:
$$ \pi(x) q(x, y) = \pi(y) \hat q(y, x) . $$ {#eq:ctq-kelly}
@eq:ctq-mmc-law gereğince $k \ge 1$ için $\pi_i(k) \mu_i(k) = \lambda_i \pi_i(k - 1)$'dir. Dolayısıyla bir $w$ durumu için $\pi(w + e_i) \, \mu_i(w_i + 1) = \lambda_i \pi(w)$'dir. Üç tür sıçrama vardır.

- $w$'den $w + e_i$'ye: sol taraf $\pi(w) \alpha_i$, sağ taraf $\pi(w + e_i) \mu_i(w_i + 1) \hat r_{i0} = \lambda_i \pi(w) \alpha_i / \lambda_i$'dir.
- $w + e_i$'den $w$'ye: sol taraf $\lambda_i \pi(w) r_{i0}$, sağ taraf $\pi(w) \hat \alpha_i$'dir.
- $w + e_i$'den $w + e_j$'ye: sol taraf $\lambda_i \pi(w) r_{ij}$, sağ taraf $\lambda_j \pi(w) \hat r_{ji} = \pi(w) \lambda_i r_{ij}$'dir.

$x$'ten çıkan toplam hızlar da uyuşur. Bunlar $q$ için $\sum_i \alpha_i + \sum_i \mu_i(x_i)$, $\hat q$ için $\sum_i \lambda_i r_{i0} + \sum_i \mu_i(x_i)$'dir ve @eq:ctq-traffic denklemlerinin $j$ üzerinden toplamı $\sum_i \lambda_i r_{i0} = \sum_i \alpha_i$ verir. @eq:ctq-kelly eşitliğinin $x \ne y$ üzerinden toplamı $\sum_{x \ne y} \pi(x) q(x, y) = \pi(y) \hat q(y) = \pi(y) q(y)$ verir ve bu, $\pi Q = 0$'dır.
:::

::: algorithm alg:ctq-jackson (Trafik denklemleri ve çarpım biçimi) {lean="none: the proof that the solver is correct needs the traffic equations and matrix inverses, which are not in Lean yet"}
```go file=examples/P4/queues/queues.go region=jackson
// Traffic solves the traffic equations l[j] = alpha[j] + sum over i of l[i] r[i][j] of an open network by iteration.
func Traffic(alpha []float64, r [][]float64) []float64 {
    l := append([]float64(nil), alpha...)
    for change := 1.0; change > 1e-14; {
        change = 0
        for j := range l {
            v := alpha[j]
            for i := range l {
                v += l[i] * r[i][j]
            }
            change = max(change, math.Abs(v-l[j])/(1+v))
            l[j] = v
        }
    }
    return l
}

// ProductForm is the stationary probability of the state x of the network with the rates l, mu and c servers.
func ProductForm(l, mu []float64, c, x []int) float64 {
    p := 1.0
    for i := range x {
        p *= MMC(c[i], l[i]/mu[i], x[i])
    }
    return p
}
```
:::

`Traffic` fonksiyonu $\alpha$'dan başlar ve @eq:ctq-traffic denklemlerini tekrarlar; `MMC` ise @eq:ctq-mmc-law dağılımını verir. İlk fonksiyon, birincisine dışarıdan $3$ hızıyla müşteri gelen, seri bağlı iki istasyonda her ikisi için de $3$ döndürür.

::: figure fig:ctq-jackson {fig=p4-ctq-jackson width=1.0}
Üç istasyonlu bir ağ; hızlar saat başınadır. Oklar istasyonlar arasındaki, dışarıdan gelen ve ağdan çıkan akışları gösterir.
:::

::: example ex:ctq-jackson (İki istasyonu daha olan bir destek hattı)
@fig:ctq-jackson içindeki ağda saat başına dış hızlar $\alpha = (36, 0, 3)$'tür ve $r_{12} = \frac14$, $r_{23} = \frac12$, $r_{31} = \frac12$'dir. Trafik denklemlerinin çözümü $\lambda = (40, 10, 8)$'dir. $1$ istasyonu, saatte $20$ hızıyla çalışan üç temsilcili destek hattıdır. Öteki istasyonların birer temsilcisi vardır; hızları saatte $15$ ve $16$'dır. Demek ki sunulan yükler $2$, $\frac23$ ve $\frac12$'dir ve hepsi temsilci sayılarının altındadır. Ağda kimsenin olmaması olasılığı $\frac19 \cdot \frac13 \cdot \frac12 = \frac{1}{54}$'tür. $1$ istasyonundaki ortalama sayı, meşgul temsilcilerin ortalama sayısı ile bekleyen arayanlarınkinin toplamıdır: $a + C(3, a) \frac{\rho}{1 - \rho} = 2 + \frac89 = \frac{26}{9}$. Öteki ikisinde $2$ ve $1$'dir.

Go kodu ağı `Run` ile $10\,000$ saat boyunca, $1$ tohumuyla çalıştırır. Ortalama sayılar $2.89$, $2.07$ ve $1.01$ oldu. $1$ istasyonunun bütün temsilcilerinin meşgul olduğu ve $2$ istasyonunun boş olmadığı zamanın oranı $0.301$ oldu. Çarpım biçimi $\frac49 \cdot \frac23 \approx 0.2963$ verir.
:::

Bağımsızlık, @exr:ctq-series alıştırmasındaki gibi, yalnızca aynı andaki sayılar için geçerlidir.

::: check chk:ctq-networks
1. Üç durumlu bir zincirin hızları $q(1, 2) = q(2, 3) = q(3, 1) = 1$'dir ve başka hızı yoktur. $\pi$'yi ve $\hat Q$'yu bulun.
2. Durağan bir M/M/2 kuyruğunda $\lambda = 3$ ve $\mu = 2$'dir. Uzunluğu $1$ olan bir sürede kimsenin ayrılmaması olasılığı nedir?
3. @ex:ctq-jackson örneğinde $2$ istasyonu saatte $10$ hızıyla hizmet verir. Ne değişir?
:::
