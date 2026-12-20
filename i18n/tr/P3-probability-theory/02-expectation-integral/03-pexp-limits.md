---
title: Limitler ve beklenen değerler
source: content/P3-probability-theory/02-expectation-integral/03-pexp-limits.md
source_hash: "bb590b04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılış örneğinde $X_n$ hemen hemen kesin olarak $0$'a yakınsıyordu ve her $n$ için $\mathbb{E}[X_n] = 1$ idi. Çok sayıda yolla yapılan bir simülasyon bu iki olguyu aynı anda gösterir. Üçüncü bir olguyu da gösterir: ortalamalar yakınsar, ama limitin ortalaması olan $0$'a değil, $1$'e yakınsar. Limitte kütle kaybolur, ama kütle kazanılmaz.

::: example ex:pexp-spike-paths (Birçok yol üzerindeki sivri uçlar)
Tohum $20$ ile $U$'nun $20\,000$ değerini çekin ve her yol üzerinde $X_n = n \, \mathbf{1}\{U < 1/n\}$ sivri ucuna bakın. Tablo; $X_n > \frac12$ olan yolların oranını, $X_n$'nin örneklem ortalamasını ve $n$ ile $4n$ arasındaki her $k$ için $X_k = 0$ olan yolların oranını verir.

| $n$ | $\mathbb{P}(X_n > \frac12)$ | $X_n$'nin ortalaması | $[n, 4n]$ üzerinde $X_k = 0$ |
| --- | --- | --- | --- |
| $16$ | $0.0652$ | $1.0432$ | $0.9348$ |
| $64$ | $0.0151$ | $0.9664$ | $0.9849$ |
| $256$ | $0.0037$ | $0.9600$ | $0.9962$ |

İlk sütun $1/n$ gibi azalır, son sütun $1$'e doğru artar. Yani hemen hemen her yol bir indeksten itibaren $0$'dır. Örneklem ortalaması $1$ civarında kalır. $X_n \neq 0$ olan az sayıdaki yol, $n$ gibi büyük bir değerle bütün ortalamayı taşır.
:::

## Üç yakınsaklık teoremi

N6, bir limitle bir integralin yerini değiştiren üç teoremi ispatlar. Bir olasılık uzayında bunlar şöyle okunur. $X_1, X_2, \ldots$ ve $X$ rastgele değişkenler olsun.

- Monoton yakınsaklık (@thm:mct-monotone). $0 \le X_1 \le X_2 \le \cdots$ ise ve $X_n$ hemen hemen kesin olarak $X$'e yakınsıyorsa, $[0, \infty]$ içinde $\mathbb{E}[X_n] \to \mathbb{E}[X]$ olur.
- Fatou lemması (@thm:mct-fatou). $X_n \ge 0$ ise $\mathbb{E}[\liminf_n X_n] \le \liminf_n \mathbb{E}[X_n]$ olur.
- Baskın yakınsaklık (@thm:mct-dominated). $X_n$ hemen hemen kesin olarak $X$'e yakınsıyorsa ve her $n$ için $|X_n| \le Y$ ile $\mathbb{E}[Y] < \infty$ ise $\mathbb{E}|X_n - X| \to 0$ olur, dolayısıyla $\mathbb{E}[X_n] \to \mathbb{E}[X]$ olur.

Fatou lemması, @ex:pexp-spike-paths örneğindeki üçüncü olguyu açıklar. $X_n \ge 0$ için ve $X_n$ hemen hemen kesin olarak $X$'e yakınsıyorsa, limitin ortalaması ortalamaların alt limitinden büyük olamaz. Kütle limitte kaçabilir, ama ortaya çıkamaz. Sivri uçlar için sonlu ortalamalı bir baskın $Y$ yoktur: en küçük aday $\sup_n X_n$'dir, bu da yaklaşık $1/U$'dur ve $\mathbb{E}[1/U] = \infty$'dur.

Monoton yakınsaklık, negatif olmayan terimlerden oluşan bir serinin beklenen değerini verir: $\mathbb{E}\big[\sum_n X_n\big] = \sum_n \mathbb{E}[X_n]$ (N6, @prop:mct-series). Bununla P1'deki Wald özdeşliğinin (@thm:wald-identity) güçlü bir biçimini ispatlayabiliriz. Yeni biçim $N$'nin hiçbir momentini istemez. Terimlerin de $N$'den bağımsız olması gerekmez, yalnızca kullanılıp kullanılmadıklarını belirleyen olaydan bağımsız olmaları yeter.

::: proposition prop:pexp-random-sum (Negatif olmayan terimler için Wald özdeşliği)
$X_1, X_2, \ldots \ge 0$, ortak bir $\mu \in [0, \infty]$ ortalamasına sahip rastgele değişkenler olsun. $N$ de $\{0, 1, 2, \ldots\}$ içinde değer alan bir rastgele değişken olsun. Her $i \ge 1$ için $X_i$'nin $\{N \ge i\}$ olayından bağımsız olduğunu varsayın. O zaman şu eşitlik geçerlidir:
$$ \mathbb{E}\Big[\sum_{i=1}^N X_i\Big] = \mu \, \mathbb{E}[N] \quad \text{şu kümede: } [0, \infty] , $$
burada $0 \cdot \infty = 0$ kuralı kullanılır.
:::

::: proof
Rastgele toplamı negatif olmayan terimlerden oluşan bir seri olarak yazın: $\sum_{i=1}^N X_i = \sum_{i \ge 1} X_i \mathbf{1}\{N \ge i\}$. Seriler için monoton yakınsaklıkla ve bağımsızlıkla (@thm:expectation-product-independent, negatif olmayan değişkenler için olan biçimiyle) şunu elde ederiz:
$$ \mathbb{E}\Big[\sum_{i=1}^N X_i\Big] = \sum_{i \ge 1} \mathbb{E}\big[X_i \mathbf{1}\{N \ge i\}\big] = \mu \sum_{i \ge 1} \mathbb{P}(N \ge i) = \mu \, \mathbb{E}[N] , $$
Burada son adım, tam sayı değerli bir değişken için kuyruk formülüdür (@prop:tail-formula).
:::

Koşul, P1'deki gibi $N$ bütün diziden bağımsız olduğunda geçerlidir. $X_i$'ler bağımsız olduğunda ve $X_i$ terimini kullanmak anlamına gelen $N \ge i$ kararı yalnızca $X_1, \ldots, X_{i-1}$'e bağlı olduğunda da geçerlidir. O zaman $N$ bir durma zamanıdır; bu, Bölüm 10'un konusudur. Ortalaması $3$ olan Poisson $N$ ve ortalaması $1$ olan üstel $X_i$ için, tohum $6$ ile yapılan $200\,000$ çalıştırma rastgele toplamın ortalamasını $2.9996$ verir. Kesin değer $3$'tür.

## Ne kadar kütle kaçar

Sivri uçlar limitte bütün ortalamalarını kaybeder. Sıradaki önerme kaybı her dizi için ölçer. $X_n$'yi bir $K$ düzeyinde, baskın yakınsaklığın denetlediği sınırlı bir parçaya ve $K$'nin üstündeki parçaya ayırır.

::: proposition prop:pexp-escape (Kaçan kütle)
$X_n \ge 0$ olsun ve $X_n$ hemen hemen kesin olarak $X$'e yakınsasın; ayrıca $\mathbb{E}[X] < \infty$ olsun. O zaman $[0, \infty]$ içinde şu eşitlik geçerlidir:
$$ \limsup_{n \to \infty} \mathbb{E}[X_n] - \mathbb{E}[X] = \lim_{K \to \infty} \limsup_{n \to \infty} \mathbb{E}\big[(X_n - K)^+\big] , $$
$K$ üzerindeki limit vardır, çünkü ifade $K$'ye göre artmayandır. Özel olarak, ancak ve ancak sağ taraf $0$ ise $\mathbb{E}[X_n] \to \mathbb{E}[X]$ olur.
:::

::: proof
Her $K > 0$ için $X_n = \min(X_n, K) + (X_n - K)^+$ olur. Sınırlı parça hemen hemen kesin olarak $\min(X, K)$'ye yakınsar ve $K$ sabitiyle baskındır, bu yüzden $\mathbb{E}[\min(X_n, K)] \to \mathbb{E}[\min(X, K)]$ olur. Buradan şu eşitlik elde edilir:
$$ \limsup_n \mathbb{E}[X_n] = \mathbb{E}[\min(X, K)] + \limsup_n \mathbb{E}\big[(X_n - K)^+\big] . $$
$K \to \infty$ iken monoton yakınsaklıkla $\mathbb{E}[\min(X, K)] \uparrow \mathbb{E}[X]$ olur ve $\mathbb{E}[X] < \infty$'dur. Bu yüzden ikinci terim $\limsup_n \mathbb{E}[X_n] - \mathbb{E}[X]$'e yakınsar ve $(x - K)^+$ da $K$'ye göre artmayan olduğu için $K$'ye göre artmayandır. Sol taraf Fatou lemmasına göre $\ge 0$'dır. Sağ taraf $0$ ise yine Fatou lemmasına göre $\limsup_n \mathbb{E}[X_n] = \mathbb{E}[X] \le \liminf_n \mathbb{E}[X_n]$ olur, yani ortalamalar yakınsar.
:::

Sivri uçlar için ve $n > K$ iken $\mathbb{E}[(X_n - K)^+] = (n - K)/n \to 1$ olur. Yani kaçan kütle her $K$ için $1$'dir; bu da $\limsup \mathbb{E}[X_n] - \mathbb{E}[X] = 1 - 0$ demektir. $x \ge 0$ için $x \mathbf{1}\{x > 2K\} \le 2 (x - K)^+ \le 2x \mathbf{1}\{x > K\}$ olduğundan, kaçış ancak ve ancak büyük $K$ ve büyük $n$ için $\mathbb{E}[X_n \mathbf{1}\{X_n > K\}]$ kuyruk ortalamaları küçük olduğunda $0$'dır. Sonraki kısım bunu bir ailenin özelliğine, düzgün integrallenebilirliğe dönüştürür.

::: pitfall pit:pexp-fatou-direction (Fatou eşitsizliğinin tek bir yönü vardır)
Fatou lemması $X_n \ge 0$ ister ya da tek bir integrallenebilir değişkenle bir alt sınır ister. $X_n = -n \, \mathbf{1}\{U < 1/n\}$ için hemen hemen kesin olarak $\liminf_n X_n = 0$ olur, dolayısıyla $\mathbb{E}[\liminf_n X_n] = 0 > -1 = \liminf_n \mathbb{E}[X_n]$ olur. $-\infty$'a kaçan kütle eşitsizliğin bozulmasına yol açar.
:::

::: check chk:pexp-limits
1. $X_n = n^2 \, \mathbf{1}\{U < 1/n\}$ olsun. Hemen hemen kesin limiti ve $\mathbb{E}[X_n]$'yi bulun. Hangi yakınsaklık teoremi uygulanamaz ve neden?
2. $N$, $\{1, 2, \ldots\}$ üzerinde ortalaması $4$ olan geometrik dağılımlı bir değişken olsun; her $X_i$ de $N$'den bağımsız ve $[0, 1]$ üzerinde düzgün olsun. $X_1 + \cdots + X_N$'nin ortalamasını bulun.
3. Sivri uçlar için $n > K$ ve $n \le K$ durumlarında $\mathbb{E}[X_n \mathbf{1}\{X_n > K\}]$ değerini hesaplayın.
:::
