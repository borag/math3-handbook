---
title: "Mini yığınlar ve ortalama alma"
source: content/C4-optimization/11-stochastic-gradient/04-sgd-minibatch.md
source_hash: "6ff420ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sabit bir adımın tabanı, stokastik gradyanın varyansıyla orantılıdır. İki yol onu adımı küçültmeden düşürür: her adımda birkaç gradyanın ortalamasını almak ya da yinelemelerin ortalamasını almak.

## Mini yığınlar

::: definition def:sgd-minibatch (Mini yığın)
$\{1, \dots, n\}$ kümesinden alınan bir $i_1, \dots, i_b$ indis listesine, büyüklüğü $b$ olan bir **mini yığın** (mini-batch) denir. İadeli seçimde indisler bağımsız ve düzgün dağılımlıdır. İadesiz seçimde bunlar $b$ farklı indistir ve $b$ farklı indisten oluşan bütün listelerin olasılığı aynıdır. $x$ noktasındaki mini yığın gradyanı şudur:
$$ g = \frac1b \sum_{l=1}^b \nabla f_{i_l}(x) . $$ {#eq:sgd-minibatch}
Mini yığınlı SGD, her adımda yeni bir mini yığınla, $\nabla f_{i_k}(x_k)$ yerine $g$ konmuş @eq:sgd-step yöntemidir.
:::

::: lean def:sgd-minibatch
:::

::: algorithm alg:sgd-minibatch (Mini yığınlı SGD) {lean="none: the routine draws random indices, so its output is random and has no exact value to prove"}
Girdi: $f_1, \dots, f_n$ terimleri, bir $x_0$ başlangıç noktası, $\alpha_k$ adımları, $b$ büyüklüğü, bir $K$ adım sayısı ve iadeli ya da iadesiz seçim tercihi.
1. $x = x_0$ olsun
2. $k = 0, 1, \dots, K - 1$ için:
3. | bir $i_1, \dots, i_b$ mini yığını çekin
4. | $g = \frac1b \sum_{l=1}^b \nabla f_{i_l}(x)$ olsun
5. | $x = x - \alpha_k g$ olsun
6. $x$ döndürün
:::

`examples/C4/stochastic/` içindeki `Minibatch` fonksiyonu, indisleri rastgele bir karıştırmanın ilk $b$ adımıyla iadesiz olarak çeker.

::: proposition prop:sgd-minibatch-variance (Bir mini yığının varyansı) {lean="none: the variance formulas need sums over all mini batches with and without replacement, which are long to prove in Lean"}
@eq:sgd-minibatch mini yığın gradyanı iki durumda da $\mathbb{E}\, g = \nabla f(x)$ eşitliğini sağlar. İadeli seçimde
$$ \mathbb{E} \lVert g - \nabla f(x) \rVert^2 = \frac{\sigma^2(x)}{b} , $$ {#eq:sgd-minibatch-variance}
ve iadesiz seçimde, $b \le n$ için
$$ \mathbb{E} \lVert g - \nabla f(x) \rVert^2 = \frac{\sigma^2(x)}{b} \cdot \frac{n - b}{n - 1} . $$ {#eq:sgd-minibatch-without}
:::

::: proof
İki durumda da her $i_l$ indisi düzgün dağılımlıdır, bu yüzden @prop:sgd-unbiased gereğince @eq:sgd-minibatch içindeki her terimin ortalaması $\frac1b \nabla f(x)$'tir ve doğrusallıktan $\mathbb{E}\, g = \nabla f(x)$ olur. $z_l = \nabla f_{i_l}(x) - \nabla f(x)$ olsun; böylece $g - \nabla f(x) = \frac1b \sum_l z_l$ ve
$$ \Big\lVert \sum_{l=1}^b z_l \Big\rVert^2 = \sum_{l=1}^b \lVert z_l \rVert^2 + \sum_{l \ne m} \langle z_l, z_m \rangle . $$
Her $\mathbb{E} \lVert z_l \rVert^2$ değeri $\sigma^2(x)$'tir. İadeli seçimde $z_l$ ve $z_m$ bağımsızdır ve ortalamaları $0$'dır, bu yüzden her elemana uygulanan @thm:rvr-independent gereğince her çapraz terimin ortalaması $0$'dır. Bu, $b \sigma^2(x)/b^2$ verir. İadesiz seçimde $(i_l, i_m)$ ikilisi, farklı indislerin $n(n-1)$ ikilisi üzerinde düzgün dağılımlıdır. $w_i = \nabla f_i(x) - \nabla f(x)$ yazın; böylece $\sum_i w_i = 0$ olur. O zaman
$$ \mathbb{E} \langle z_l, z_m \rangle = \frac{1}{n(n-1)} \sum_{i \ne j} \langle w_i, w_j \rangle = \frac{1}{n(n-1)} \Big( \Big\lVert \sum_i w_i \Big\rVert^2 - \sum_i \lVert w_i \rVert^2 \Big) = -\frac{\sigma^2(x)}{n - 1} . $$
$b(b-1)$ çapraz terim vardır, bu yüzden $\mathbb{E} \lVert g - \nabla f(x) \rVert^2 = \frac{\sigma^2(x)}{b} \big( 1 - \frac{b - 1}{n - 1} \big)$ olur ve bu @eq:sgd-minibatch-without eşitliğidir.
:::

Büyüklüğü $b$ olan bir mini yığın varyansı $b$'ye böler ve $b$ terim gradyanına mal olur. Gürültülü evrede iki etki birbirini götürür: $b$ gradyanlı ve $\alpha$ adımlı tek bir adım, her biri bir gradyanlı ve $\alpha/b$ adımlı $b$ adım kadar iyidir. İadesiz seçimde varyans biraz daha küçüktür ve $g = \nabla f(x)$ olan $b = n$ için $0$'dır.

Mini yığınların kazancı başka yerdedir. Bir yığının $b$ gradyanı paralel hesaplanabilir, bu yüzden $b$ işlemcili bir makinede bir adım yaklaşık bir gradyanın süresi kadar sürer. Ayrıca daha az gürültülü bir gradyan daha uzun bir adıma, $b = n$ olduğunda gradyan inişinin adımına kadar izin verir.

Ortalama örneğinde bu denge kesin olarak hesaplanır. İşi bir geçişte, yani $n$ terim gradyanında sabitleyin ve büyüklüğü $b$ olan yığınlarla ve $\alpha$ adımıyla $n/b$ adım kullanın. Gürültünün varyansı $\sigma^2/b$'dir, bu yüzden $\sigma^2/b$ ve $k = n/b$ ile @eq:sgd-mean-floor şu hatayı verir:
$$ \mathbb{E}(x - \bar a)^2 = q e_0 + \frac{\alpha \sigma^2}{b (2 - \alpha)} (1 - q) , \qquad q = (1 - \alpha)^{2n/b} . $$ {#eq:sgd-batch-tradeoff}
Başlangıçtan gelen birinci terim $b$ ile büyür, çünkü adım sayısı azalır. Gürültüden gelen ikincisi $1/b$ gibi düşer. @fig:sgd-minibatch içindeki resim, @fig:sgd-mean içindeki sayılar ve $\alpha = 0.1$ için hatayı çizer.

::: figure fig:sgd-minibatch {fig=c4-sgd-minibatch width=1}
$1000$ sayının ortalamasında, $x_0 = 3$ noktasından $0.1$ adımıyla mini yığınlı SGD'nin bir geçişinden sonraki @eq:sgd-batch-tradeoff hatası, $1000$'in bölenleri üzerinde $b$ yığın büyüklüğüne karşı, logaritmik ölçeklerde. Kesikli çizgiler başlangıçtan gelen kısım ile gürültüden gelen kısımdır, çemberler ise $b = 1, 5, 20, 50, 200$ için $1000$ çalıştırma üzerinden ortalamalardır. Hata $b = 1$ için $0.0173$, $b = 1000$ için $7.47$'dir ve en küçük değeri olan $0.00111$'i $b = 20$'de alır.
:::

İadesiz çekilen yığınlarla $b = 20$'deki en iyi hata $0.00109$ olur, çünkü $(n - b)/(n - 1) = 0.98$'dir.

Uygulamada indisler çoğu zaman, dönem (epoch) denen her geçişin başında karıştırılır ve sırayla kullanılır. Bu çoğu zaman bağımsız çekimlerden daha iyi sonuç verir, ama o zaman bir dönemin adımları bağımsız değildir ve çözümleme daha zordur.

## Yinelemelerin ortalamasını alma

En küçük karelerde sabit adımlı SGD ortalamada doğrudur. $H = A^{\mathsf T} A/n$ olmak üzere $\nabla f(x) = H(x - x^*)$ gradyanı $x$'e göre doğrusaldır, bu yüzden @eq:sgd-last-index şunu verir:
$$ \mathbb{E} x_{k+1} - x^* = (I - \alpha H)(\mathbb{E} x_k - x^*) , $$
ve $0 < \alpha < 2/L$ için $\mathbb{E} x_k \to x^*$ olur. Yinelemeler $x^*$ çevresinde rastgele, yanlılık olmadan hareket eder. Zaman üzerinden ortalamaları bu hareketin çoğunu yok eder.

::: definition def:sgd-average (Yinelemelerin ortalamasını alma)
SGD'nin son $x_k$ yinelemesi yerine aşağıdaki ortalamayı döndürmeye **yinelemelerin ortalamasını alma** (iterate averaging) denir:
$$ \bar x_k = \frac1k \sum_{j=1}^k x_j , \qquad \text{şöyle hesaplanır:} \quad \bar x_k = \bar x_{k-1} + \frac1k (x_k - \bar x_{k-1}) . $$ {#eq:sgd-average}
:::

::: lean def:sgd-average
:::

::: algorithm alg:sgd-average (Yinelemelerin ortalamasını alan SGD) {lean="none: the routine draws random indices, so its output is random and has no exact value to prove"}
Girdi: @alg:sgd-basic içindeki gibi.
1. $x = x_0$ ve $\bar x = 0$ olsun
2. $k = 1, \dots, K$ için:
3. | $\{1, \dots, n\}$ kümesinden düzgün dağılımla $i$ çekin
4. | $x = x - \alpha_{k-1} \nabla f_i(x)$ ve $\bar x = \bar x + \frac1k (x - \bar x)$ olsun
5. $\bar x$ döndürün
:::

Ortalama, adım başına bir vektör güncellemesine mal olur ve çalıştırmayı değiştirmez. `examples/C4/stochastic/` içindeki `Average` fonksiyonu hem $x_K$'yi hem $\bar x_K$'yi döndürür.

@fig:sgd-averaging içindeki resim, @fig:sgd-opening içindeki en küçük kareler probleminde $0.1$ sabit adımıyla son yinelemeyi ortalamayla karşılaştırır. Ortalama $k = 10^4$'ten $k = 10^5$'e $26$ kat düşer. Başlangıçta ortalama daha kötüdür, çünkü $x^*$'dan uzaktaki ilk yinelemeleri hâlâ hatırlar; bu kısım $1/k^2$ gibi düşer.

::: figure fig:sgd-averaging {fig=c4-sgd-averaging width=1}
@fig:sgd-opening içindeki en küçük kareler probleminde $0.1$ sabit adımlı SGD'nin $100$ çalıştırması üzerinden ortalama fark, logaritmik ölçeklerde $k$'ye karşı. İki eğri, son $x_k$ yinelemesi ve @eq:sgd-average ile verilen $\bar x_k$ ortalaması içindir. Son yineleme $2 \cdot 10^{-3}$ yakınında kalır ve $k = 10^5$ için $2.13 \cdot 10^{-3}$'tür. Ortalama $k = 10^3$, $10^4$ ve $10^5$ için $9.97 \cdot 10^{-3}$, $1.49 \cdot 10^{-4}$ ve $5.75 \cdot 10^{-6}$'dır. $k = 10^3$ ile $k = 10^4$ arasında son yinelemeyi geçer.
:::

$1/k$'den daha yavaş azalan adımlar için ortalama almak kesin bir anlamda optimaldir. Polyak ve Juditsky bunu pürüzsüzlük koşulları altında, $\frac12 < \gamma < 1$ olmak üzere $\alpha_k = c k^{-\gamma}$ gibi adımlar için ispatladı [@polyak1992]. O zaman $\sqrt{k} (\bar x_k - x^*)$, kovaryansı $H^{-1} S H^{-1}$ olan bir normal dağılıma dağılımda yakınsar. Burada $H = \nabla^2 f(x^*)$'dır ve $S$, stokastik gradyanın $x^*$ noktasındaki kovaryansıdır. $k$ örnek kullanan hiçbir kestirimin asimptotik kovaryansı daha küçük değildir ve yöntem buna $H$'yi ya da $\mu$'yü bilmeden ulaşır.

Uygulamada sabit bir adım çoğu zaman fark düşmeyi bırakana, yani tabanına ulaşana kadar çalıştırılır ve sonra $2$ ya da $10$ gibi bir çarpana bölünür. Her aşama tabanı da aynı çarpana böler.

::: check chk:sgd-minibatch
$\sigma^2(x) = 2$ ve $n = 5$ olsun. $b = 2$ olan bir mini yığın gradyanının varyansını iadeli ve iadesiz seçim için, $b = 5$ olanınkini iadesiz seçim için hesaplayın. $n = 1000$, $\alpha = 0.1$ ve $b = 1000$ ile @eq:sgd-batch-tradeoff içinde $q$'yu hesaplayın ve hatanın neden $0.81 e_0$'a yakın olduğunu açıklayın.
:::
