---
title: Sınırlı bir vektörün kovaryansı
source: content/P8-high-dimensional-probability/11-applications/03-aps-general.md
source_hash: "82b8dc5d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birçok vektörün iyi bir alt Gauss normu yoktur. @ex:rvd-basis içindeki ölçeklenmiş taban vektörü $\sqrt n \, e_J$ izotroptur, ama $K$ değeri $n$ ile birlikte büyür. Böyle vektörler için izdüşümlerin kuyruklarının yerine uzunluk için bir sınır koyarız. $\Sigma$'nın izi $\mathbb{E} \lvert X \rvert^2$'dir ve $r(\Sigma) = \operatorname{tr} \Sigma / \lVert \Sigma \rVert$, @eq:mci-effective-rank ile verilen etkin ranktır.

::: theorem thm:aps-covariance-general (Sınırlı bir vektörün kovaryansı) {lean="none: not in Mathlib"}
$\Sigma \ne 0$ olsun ve bir $K > 0$ sayısı için hemen hemen kesin olarak $\lvert X \rvert^2 \le K^2 \, \mathbb{E} \lvert X \rvert^2$ olduğunu varsayalım. O zaman $r = r(\Sigma) \le n$ olmak üzere şu geçerlidir:
$$ \mathbb{E} \lVert \Sigma_N - \Sigma \rVert \le \Big( \sqrt{\frac{2 K^2 r \log(2n)}{N}} + \frac{K^2 r \log(2n)}{3N} \Big) \lVert \Sigma \rVert . $$ {#eq:aps-covariance-general}
:::

::: proof
Varsayımın beklenen değeri $K \ge 1$ verir. $Y = XX^{\mathsf T} - \Sigma$ olsun. $XX^{\mathsf T}$ matrisi pozitif yarı tanımlıdır ve normu $\lvert X \rvert^2 \le K^2 \operatorname{tr} \Sigma$'dır. Dolayısıyla $-\Sigma \preceq Y \preceq XX^{\mathsf T}$ olur ve şu elde edilir:
$$ \lVert Y \rVert \le \max\big( \lvert X \rvert^2 , \lVert \Sigma \rVert \big) \le K^2 \operatorname{tr} \Sigma = K^2 r \lVert \Sigma \rVert . $$
Varyans için $(XX^{\mathsf T})^2 = \lvert X \rvert^2 XX^{\mathsf T} \preceq K^2 (\operatorname{tr} \Sigma) \, XX^{\mathsf T}$ olur. Buradan şu çıkar:
$$ 0 \preceq \mathbb{E} Y^2 = \mathbb{E} (XX^{\mathsf T})^2 - \Sigma^2 \preceq K^2 (\operatorname{tr} \Sigma) \, \Sigma , $$
ve $\lVert \mathbb{E} Y^2 \rVert \le K^2 r \lVert \Sigma \rVert^2$ olur.

$\Sigma_N - \Sigma$ hatası, $\frac1N Y$'nin $N$ bağımsız kopyasının toplamıdır. Bunların normları en çok $\frac1N K^2 r \lVert \Sigma \rVert$'dir ve karelerinin beklenen değerlerinin toplamının normu en çok $\frac1N K^2 r \lVert \Sigma \rVert^2$'dir. Böylece @cor:mci-expectation, @eq:aps-covariance-general eşitsizliğini verir.
:::

Burada $r$ boyutun yerini alır; boyut yalnızca bir logaritmanın içinde kalır. En kötü durumda $r = n$ olur ve $K^2 n \log n$ mertebesinde bir örneklem yeterlidir. Sıradaki örnek, logaritmanın gerekli olduğunu gösterir.

::: example ex:aps-basis (Ölçeklenmiş taban)
$J$, $\{1, \ldots, n\}$ üzerinde düzgün dağılımlı olmak üzere $X = \sqrt n \, e_J$ olsun. O zaman $\lvert X \rvert^2 = n = \mathbb{E} \lvert X \rvert^2$ olur, dolayısıyla $K = 1$'dir ve $\Sigma = I$ için $r = n$ olur. $j$ değeri örneklemde $N_j$ kez geçiyorsa $\Sigma_N$ köşegendir, elemanları $\frac nN N_j$'dir ve şu geçerlidir:
$$ \lVert \Sigma_N - I \rVert = \max_j \Big\lvert \frac nN N_j - 1 \Big\rvert . $$ {#eq:aps-basis}
Örneklemde geçmeyen bir değer, hatayı en az $1$ yapar. Bütün değerleri görmek kupon toplayıcı problemidir ve yaklaşık $n \log n$ örnek gerektirir (@ex:rmn-coupon). $n = 100$ için bu sayı $461$'dir. $N = 300$ örnekle, programın $10\,000$ çalıştırmasının $\%99.5$'inde en az bir değer eksiktir; bu oran $N = 461$ ile $\%63.9$, $N = 1000$ ile $\%0.4$ olur.
:::

@fig:aps-basis, ölçeklenmiş tabanı aynı $\Sigma$'ya sahip bir Gauss vektörüyle karşılaştırır. $N = 5n$ örnekle tabanın hatası $n$ ile birlikte büyür, Gauss vektörünün hatası ise $1.09$'un altında kalır. @thm:aps-covariance içinde taban vektörü için $K^2 = n/\log(n + 1)$ olur ve sınır $n^2$'den fazla örnek ister.

::: figure fig:aps-basis {fig=p8-aps-basis width=0.75}
$N = 5n$ örnek için $\lVert \Sigma_N - I \rVert$ hatası, $n$'ye karşı, logaritmik ölçekte. Düz çizgi: ölçeklenmiş taban vektörü $\sqrt n \, e_J$. Kesikli çizgi: standart Gauss vektörü, en çok $1000$ olan $n$ değerleri için. Her çizgi, $20$ örneklemin ortalamalarını birleştirir. Noktalı yatay doğrunun yüksekliği $2/\sqrt5 + \frac15 = 1.09$'dur; bu, $2\sqrt{n/N} + n/N$ ifadesinin değeridir.
:::

Uzunluğun sınırı da geçerli olmayabilir. O zaman vektör büyük bir uzunlukta kesilip geri kalanı başka bir yolla kestirilebilir ya da daha çok moment istenebilir (@exr:aps-four-moments).

::: check chk:aps-general
1. Yarıçapı $\sqrt n$ olan küre üzerinde düzgün dağılımlı bir $X$ noktası için hangi teorem daha iyi sınırı verir?
2. $X$ vektörü, bir $v \ne 0$ için $\pm v$ değerlerini alıyor. @eq:aps-covariance-general ne söyler ve gerçek hata nedir?
3. İspat, $\Sigma_N - \Sigma$'nın beklenen değerinin $0$ olduğunu nerede kullanır?
:::
