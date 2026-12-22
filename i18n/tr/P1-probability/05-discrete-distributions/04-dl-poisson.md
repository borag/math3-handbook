---
title: Poisson
source: content/P1-probability/05-discrete-distributions/04-dl-poisson.md
source_hash: "d989ba49"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kitap sayfasında yaklaşık 2000 karakter vardır. Dizgicinin her karakteri diğerlerinden bağımsız olarak 0.001 olasılıkla yanlış yazdığını varsayın. O zaman sayfadaki hata sayısının dağılımı $\operatorname{Bin}(2000, 0.001)$ olur. $\binom{2000}{k} 0.001^k \, 0.999^{2000-k}$ değerini elle hesaplamak zahmetlidir. Ama cevap neredeyse yalnızca $2000 \cdot 0.001 = 2$ olan ortalamaya bağlıdır ve daha basit bir formül onu verir. Bu kısım o formülü bulur.

## Poisson dağılımı

::: definition def:poisson (Poisson dağılımı)
$\lambda > 0$ olsun. Değerlerini $\{0, 1, 2, \ldots\}$ kümesinden alan bir $X$ rastgele değişkeni şu eşitliği sağlasın:
$$ \mathbb{P}(X = k) = e^{-\lambda} \frac{\lambda^k}{k!} , \qquad k = 0, 1, 2, \ldots $$
O zaman $X$ rastgele değişkeni $\lambda$ parametreli **Poisson dağılımı**na (Poisson distribution) sahiptir deriz. Bunu $X \sim \operatorname{Poisson}(\lambda)$ diye yazarız.
:::

::: lean def:poisson
:::

Sayılar pozitiftir ve üstel seri gereği toplamları $e^{-\lambda} e^{\lambda} = 1$ eder. Demek ki tanım bir olasılık kütle fonksiyonu verir. Siméon Denis Poisson bu dağılımı 1837'de, binom dağılımının bir limiti olarak buldu [@poisson1837].

::: theorem thm:poisson-mean-variance (Poisson dağılımının beklenen değeri ve varyansı)
$X \sim \operatorname{Poisson}(\lambda)$ olsun. O zaman $\mathbb{E}[X] = \lambda$ ve $\operatorname{Var}(X) = \lambda$ olur.
:::

::: proof
Beklenen değer toplamında $k = 0$ terimi 0'dır. $k \ge 1$ için $k / k! = 1 / (k-1)!$ olur. Böylece şu bulunur:
$$ \mathbb{E}[X] = \sum_{k=1}^{\infty} k \, e^{-\lambda} \frac{\lambda^k}{k!} = \lambda \sum_{k=1}^{\infty} e^{-\lambda} \frac{\lambda^{k-1}}{(k-1)!} = \lambda \sum_{j=0}^{\infty} e^{-\lambda} \frac{\lambda^{j}}{j!} = \lambda . $$
Aynı biçimde $\mathbb{E}[X(X-1)]$ toplamında $k = 0$ ve $k = 1$ terimleri 0'dır ve $k \ge 2$ için $k(k-1)/k! = 1/(k-2)!$ olur. Böylece @thm:lotus ile $\mathbb{E}[X(X-1)] = \lambda^2$ bulunur. Sonra $\mathbb{E}[X^2] = \lambda^2 + \lambda$ olur ve @prop:variance-formula ile $\operatorname{Var}(X) = \lambda^2 + \lambda - \lambda^2 = \lambda$ elde edilir.
:::

::: lean thm:poisson-mean-variance
:::

Beklenen değer ile varyans eşittir. Bu, sayım verileri için bir testtir: örneklem ortalaması ile örneklem varyansı birbirinden çok uzaksa Poisson dağılımı uymaz. Sonraki kısım bu testi at tekmelerine uygular.

Şekil, birbirine komşu iki olasılığın oranından çıkar. $p(k) = \mathbb{P}(X = k)$ olsun. O zaman şu eşitlik geçerlidir:
$$ \frac{p(k)}{p(k - 1)} = \frac{\lambda}{k} , \qquad k \ge 1 . $$
Böylece $k < \lambda$ iken $p$ artar, $k > \lambda$ iken azalır. Tepe değer $\lambda$'nın tam kısmıdır. $\lambda$ bir tam sayıysa $p(\lambda - 1) = p(\lambda)$ olur ve iki tepe değer vardır. @fig:dl-poisson-shapes üç durumu gösteriyor.

::: figure fig:dl-poisson-shapes {fig=p1-poisson-shapes width=1}
Üç ortalama için Poisson dağılımı. (a) $\lambda = 1$: tepe değerler 0 ve 1'dir. (b) $\lambda = 4$: tepe değerler 3 ve 4'tür. (c) $\lambda = 10$: tepe değerler 9 ve 10'dur ve şekil neredeyse simetriktir. Kesikli çizgi ortalamayı gösterir.
:::

## Seyrek olaylar yasası

Sonraki teorem, Poisson dağılımının her yerde karşımıza çıkmasının nedenidir. Her biri küçük bir şansa sahip, birbirinden bağımsız çok sayıda denemenin sayımı, Poisson dağılımına yakındır.

::: theorem thm:poisson-limit (Poisson limit teoremi)
$\lambda > 0$ olsun ve $p_n \in [0, 1]$ sayıları $n \to \infty$ iken $n p_n \to \lambda$ koşulunu sağlasın. $X_n \sim \operatorname{Bin}(n, p_n)$ olsun. O zaman her $k = 0, 1, 2, \ldots$ için şu eşitlik geçerlidir:
$$ \lim_{n \to \infty} \mathbb{P}(X_n = k) = e^{-\lambda} \frac{\lambda^k}{k!} . $$
:::

::: proof
$k$'yi sabitleyin ve $n > k$ alın. $p_n \to 0$ olduğundan $n$'yi ayrıca $p_n \le \frac12$ olacak kadar büyük de alabiliriz. Binom olasılığını dört çarpanın çarpımı olarak yazın:
$$ \binom{n}{k} p_n^k (1 - p_n)^{n-k} = \frac{n (n-1) \cdots (n - k + 1)}{n^k} \cdot \frac{(n p_n)^k}{k!} \cdot (1 - p_n)^{n} \cdot (1 - p_n)^{-k} . $$
Birinci çarpan, her biri 1'e giden $k$ tane $(n - i)/n$ oranının çarpımıdır. İkinci çarpan $\lambda^k / k!$ değerine gider. Son çarpan 1'e gider, çünkü $p_n \to 0$ ve $k$ sabittir. Geriye $(1 - p_n)^n \to e^{-\lambda}$ olduğunu göstermek kalır.

Logaritma içbükey olduğundan $y > 0$ için $\log y \le y - 1$ olur. $y = 1 - x$ ve $y = 1/(1 - x)$ alınca, $0 \le x \le \frac12$ için şu bulunur:
$$ -x - 2x^2 \le -\frac{x}{1 - x} \le \log(1 - x) \le -x . $$
Soldaki eşitsizlik, $\frac{x}{1-x} = x + \frac{x^2}{1 - x}$ ve $\frac{1}{1-x} \le 2$ olduğu için geçerlidir. $x = p_n$ koyun ve $n$ ile çarpın:
$$ -n p_n - 2 (n p_n) p_n \le n \log(1 - p_n) \le -n p_n . $$
$n p_n \to \lambda$ ve $p_n \to 0$ olduğundan iki sınır da $-\lambda$'ya gider. Böylece $n \log(1 - p_n) \to -\lambda$ olur. Üstel fonksiyon sürekli olduğundan $(1 - p_n)^n = e^{n \log(1 - p_n)} \to e^{-\lambda}$ olur.
:::

::: lean thm:poisson-limit
:::

$p_n = \lambda / n$ için $(1 - \lambda/n)^n \to e^{-\lambda}$ limiti, analiz dersindeki $(1 + x/n)^n \to e^x$ limitidir (@prop:elem-exp-limit). Yukarıdaki ispat, $n p_n \to \lambda$ olan her dizi için geçerlidir. @fig:dl-poisson-limit binom dağılımlarının limite ne kadar hızlı yaklaştığını gösteriyor.

::: figure fig:dl-poisson-limit {fig=p1-poisson-limit width=1}
$\operatorname{Bin}(n, 2/n)$ binom dağılımları $\operatorname{Poisson}(2)$ dağılımına yaklaşır. (a) $k = 0, \ldots, 7$ için olasılıklar: $\operatorname{Poisson}(2)$ (çubuklar) ve $n = 10$ ile $n = 50$ için $\operatorname{Bin}(n, 2/n)$ (noktalar). (b) $\frac12 \sum_k |\mathbb{P}(X_n = k) - \mathbb{P}(X = k)|$ uzaklığının $n$'ye göre değişimi, logaritmik ölçeklerle. Uzaklık $1/n$ gibi azalır.
:::

(b) panelindeki uzaklık $n = 10$ için 0.052, $n = 50$ için 0.0093 ve $n = 500$ için 0.0009'dur. 1960'ta Lucien Le Cam her $n$ için geçerli bir sınır ispatladı: uzaklık en çok $n p_n^2$'dir [@lecam1960]. Bunu burada ispatlamıyoruz.

::: example ex:dl-typos (Örnek: bir sayfadaki hatalar)
2000 karakterlik sayfada hata sayısı $X$, $\operatorname{Bin}(2000, 0.001)$ dağılımına sahiptir ve $\operatorname{Poisson}(2)$ iyi bir yaklaşımdır. $k = 0, 1, 2, 3, 4, 5$ için Poisson olasılıkları şunlardır:
$$ 0.1353, \quad 0.2707, \quad 0.2707, \quad 0.1804, \quad 0.0902, \quad 0.0361 . $$
Yani bir sayfada hiç hata olmama olasılığı yaklaşık $e^{-2} \approx 0.135$'tir ve tam binom değeri $0.999^{2000} \approx 0.1352$'dir. Sayfada en çok 2 hata olma olasılığı $e^{-2}(1 + 2 + 2) \approx 0.677$, en az bir hata olma olasılığı ise $1 - e^{-2} \approx 0.865$'tir.
:::

Bu örnekte karakterlerin tam sayısına ya da bir hatanın tam şansına ihtiyacımız olmadı. Çok sayıda karakteri ve ortalama 2 hatası olan her sayfa neredeyse aynı dağılımı verir. Poisson dağılımının, yalnızca ortalamayı bildiğimizde de verilere uymasının nedeni budur.

::: pitfall pit:dl-poisson-clusters (Gruplar hâlinde gelen seyrek olaylar)
Limit, her biri küçük bir şansa sahip bağımsız denemeler ister. Trafik kazalarındaki yaralanmalar bunu sağlamaz: tek bir kaza aynı anda birçok kişiyi yaralayabilir. Bir yolda bir ayda olan kaza sayısı Poisson'a yakın olabilir ama yaralı sayısı daha geniş yayılır. Örneklem varyansının örneklem ortalamasının çok üstünde olması, bu tür grupların işaretidir.
:::

::: check chk:dl-poisson
1. Bir yardım masası dakikada ortalama 3 çağrı alıyor ve bir dakikadaki çağrı sayısı $\operatorname{Poisson}(3)$ dağılımına sahip. Bir dakikada hiç çağrı olmama olasılığını ve en az 2 çağrı olma olasılığını bulun.
2. $X \sim \operatorname{Poisson}(\lambda)$ ve $\mathbb{P}(X = 1) = \mathbb{P}(X = 2)$ olsun. $\lambda$ ve $\operatorname{Var}(X)$ değerlerini bulun.
3. $X \sim \operatorname{Bin}(1000, 0.003)$ için $\mathbb{P}(X \le 1)$ değerini Poisson dağılımıyla yaklaşık olarak hesaplayın.
:::
