---
title: Bernoulli ve binom
source: content/P1-probability/05-discrete-distributions/01-dl-binomial.md
source_hash: "75fdca01"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sınavda 10 soru var, her sorunun dört şıkkı var ve şıklardan tam olarak biri doğru. Hiçbir şey bilmeyen bir öğrenci her soruda rastgele bir şık seçiyor. Geçme notu 5. Öğrencinin geçme şansı nedir? Her soru, sonucu doğru ya da yanlış olan iki sonuçlu bir denemedir ve doğru cevap olasılığı, öbür sorularda ne olduğundan bağımsız olarak, her seferinde $\frac14$'tür. Doğru cevap sayısı, bu tür 10 denemenin toplamıdır. Bu kısım onun dağılımını verir.

## Bir deneme

En basit rastgele değişken iki değer alır. Deney ne olursa olsun, 1 değerine başarı, 0 değerine başarısızlık deriz.

::: definition def:bernoulli (Bernoulli dağılımı)
$0 \le p \le 1$ olsun. $\mathbb{P}(X = 1) = p$ ve $\mathbb{P}(X = 0) = 1 - p$ ise $X$ rastgele değişkeni $p$ parametreli **Bernoulli dağılımı**na (Bernoulli distribution) sahiptir deriz. Bunu $X \sim \operatorname{Ber}(p)$ diye yazarız.
:::

::: lean def:bernoulli
:::

$\mathbb{P}(A) = p$ olan bir $A$ olayının $\mathbf{1}_A$ göstergesi $\operatorname{Ber}(p)$ dağılımına sahiptir ve her Bernoulli değişkeni, $\{X = 1\}$ olayının göstergesidir. Bölüm 4, $\mathbb{E}[\mathbf{1}_A] = p$ ve $\operatorname{Var}(\mathbf{1}_A) = p(1 - p)$ sonuçlarını hesapladı (@ex:exp-variance-examples). Tura gelme olasılığı $p$ olan bir madenî paranın atışı, kız olan bir yenidoğan ve ilk yılında bozulan bir lamba örnek olarak verilebilir. Hangi sonucun başarı olduğunu söylediğimiz anda her biri bir Bernoulli denemesidir.

## Çok sayıda deneme

Şimdi denemeyi $n$ kez, bağımsız olarak tekrarlayın. Bölüm 2 bunun için bir olasılık uzayı kurdu: @thm:cp-coin-tossing teoremindeki modelde “$i$'inci denemede başarı” olayları olan $H_1, H_2, \ldots$ olayları karşılıklı bağımsızdır ve her birinin olasılığı $p$'dir. $X$, ilk $n$ denemedeki başarı sayısı olsun.

::: definition def:binomial (Binom dağılımı)
$n \ge 1$ bir tam sayı ve $0 \le p \le 1$ olsun. $X$ rastgele değişkeni şu eşitliği sağlasın:
$$ \mathbb{P}(X = k) = \binom{n}{k} p^k (1 - p)^{n - k}, \qquad k = 0, 1, \ldots, n . $$
O zaman $X$ rastgele değişkeni $n$ ve $p$ parametreli **binom dağılımı**na (binomial distribution) sahiptir deriz. Bunu $X \sim \operatorname{Bin}(n, p)$ diye yazarız.
:::

::: lean def:binomial
:::

Her birinin başarı olasılığı $p$ olan $n$ bağımsız denemedeki başarı sayısı bu dağılıma sahiptir. Tam olarak $k$ başarılı olan bir deneme dizisi, $k$ tane bir içeren $n$ harflik bir kelimedir. Bağımsızlık gereği böyle her kelimenin olasılığı $p^k (1 - p)^{n-k}$'dir ve başarıların yerlerinin her seçimi için bir tane olmak üzere $\binom{n}{k}$ tane böyle kelime vardır. Binom teoremi, olasılıkların toplamının $(p + 1 - p)^n = 1$ olduğunu gösterir, yani tanım bir olasılık kütle fonksiyonu verir. $\operatorname{Bin}(1, p)$ dağılımı $\operatorname{Ber}(p)$'dir.

::: example ex:dl-quiz (Çözümlü bir örnek: sınav)
$X \sim \operatorname{Bin}(10, \frac14)$, tahminle cevaplayan öğrencinin doğru cevap sayısı olsun. O zaman şu bulunur:
$$ \mathbb{P}(X = 2) = \binom{10}{2} \Big(\frac14\Big)^2 \Big(\frac34\Big)^8 = 45 \cdot \frac{3^8}{4^{10}} \approx 0.282 . $$
Geçme şansı $\mathbb{P}(X \ge 5) = \sum_{k=5}^{10} \binom{10}{k} 4^{-k} (\frac34)^{10-k} \approx 0.078$'dir. Yani tahminle cevaplayan bir öğrenci yaklaşık on üç denemede bir geçer. En olası puan 2'dir ve ortalama puan, aşağıdaki @thm:binomial-mean-variance gereğince, $10 \cdot \frac14 = 2.5$'tir.
:::

Örnek olmayan bir durum: 52 kartlık bir desteden birbiri ardına ve geri koymadan 10 kart çekin ve kupaları sayın. Her kart $\frac14$ olasılıkla kupadır ama çekilişler bağımsız değildir: üç kupadan sonra gelen kart $\frac{13}{49}$ değil, $\frac{10}{49}$ olasılıkla kupadır. Bu yüzden kupa sayısı binom dağılımlı değildir. Dağılımı hipergeometriktir ve @sec:dl-hypergeometric, deste büyük olduğunda bu dağılımın $\operatorname{Bin}(10, \frac14)$'e yakın olduğunu gösterir.

## Ortalama ve varyans

Binom sayısı, her deneme için bir tane olmak üzere $n$ göstergenin toplamıdır. Doğrusallık, Bölüm 4'ün gösterdiği gibi, ortalamayı hemen verir: $np$. Burada ortalamayı ve varyansı olasılıklardan hesaplıyoruz. Yöntem binom katsayılarının bir özdeşliğini kullanır ve başka dağılımlar için de işe yarar.

::: theorem thm:binomial-mean-variance (Binom dağılımının ortalaması ve varyansı)
$X \sim \operatorname{Bin}(n, p)$ ise $\mathbb{E}[X] = np$ ve $\operatorname{Var}(X) = np(1 - p)$'dir.
:::

::: proof
$1 \le k \le n$ için $k \binom{n}{k} = n \binom{n-1}{k-1}$ olur, çünkü iki taraf da $n$ kişiden $k$ kişilik bir takım ve takımda bir kaptan seçmenin yollarını sayar. Böylece $j = k - 1$ ile şu bulunur:
$$ \mathbb{E}[X] = \sum_{k=1}^{n} n \binom{n-1}{k-1} p^k (1-p)^{n-k} = np \sum_{j=0}^{n-1} \binom{n-1}{j} p^j (1-p)^{n-1-j} = np , $$
çünkü son toplam $\operatorname{Bin}(n - 1, p)$ olasılıklarının toplamıdır. Aynı biçimde $2 \le k \le n$ için $k(k-1) \binom{n}{k} = n(n-1) \binom{n-2}{k-2}$ olur ve aynı adımlar $\mathbb{E}[X(X-1)] = n(n-1) p^2$ sonucunu verir. ($n = 1$ için iki taraf da 0'dır.) Böylece @prop:variance-formula gereğince şu bulunur:
$$ \operatorname{Var}(X) = \mathbb{E}[X(X - 1)] + \mathbb{E}[X] - \mathbb{E}[X]^2 = n(n-1)p^2 + np - n^2 p^2 = np(1 - p) . $$
:::

::: lean thm:binomial-mean-variance
:::

$\sqrt{np(1-p)}$ standart sapması $\sqrt{n}$ gibi büyür, ortalama ise $n$ gibi büyür. Bu yüzden başarıların $X/n$ oranının ortalaması $p$, standart sapması $\sqrt{p(1-p)/n}$'dir ve bu 0'a yakınsar. Bu, Bölüm 10'daki büyük sayılar yasasının ilk işaretidir.

## Şekil

@fig:dl-binomial-shapes binom olasılık kütle fonksiyonlarını gösteriyor. $p = \frac12$ için çubuklar, $\binom{n}{k} = \binom{n}{n-k}$ olduğundan, $\frac{n}{2}$ etrafında simetriktir. Küçük $p$ için kütle 0'ın yakınında toplanır ve sağ taraf uzundur. $n$ büyüdükçe çubuklar $\sqrt{n}$ gibi yayılır ve çan biçimini alır. Çanı Bölüm 11 açıklar.

::: figure fig:dl-binomial-shapes {fig=p1-binomial-shapes width=1}
Binom olasılık kütle fonksiyonları. (a) $n = 10$ ve $p = 0.1$, $0.5$, $0.8$: $p$ büyüdükçe kütle sağa kayar ve tepe değer $\lfloor (n+1)p \rfloor$'dir. (b) $p = 0.3$ ve $n = 10$, $30$, $100$, çizgilerle birleştirilmiş noktalar olarak: olasılıklar yayılır ve $np$ etrafında çan biçimini alır.
:::

::: proposition prop:dl-binomial-mode (Binom olasılıkları önce artar, sonra azalır)
$0 < p < 1$ olmak üzere $X \sim \operatorname{Bin}(n, p)$ olsun ve $b(k) = \mathbb{P}(X = k)$ diyelim. O zaman $k < (n + 1)p - 1$ iken $b(k + 1) > b(k)$, $k > (n + 1)p - 1$ iken $b(k+1) < b(k)$ olur. Böylece $b$, $k = \lfloor (n + 1) p \rfloor$ noktasında en büyüktür; $(n+1)p$ bir tam sayı ise $(n+1)p - 1$ noktasında da en büyüktür.
:::

::: proof
$0 \le k < n$ için şu eşitlik geçerlidir:
$$ \frac{b(k + 1)}{b(k)} = \frac{\binom{n}{k+1}}{\binom{n}{k}} \cdot \frac{p}{1 - p} = \frac{(n - k) \, p}{(k + 1)(1 - p)} . $$
Bu oran ancak ve ancak $(n - k) p > (k + 1)(1 - p)$, yani $k < (n+1)p - 1$ ise 1'den büyüktür. Böylece değerler $k < (n+1)p - 1$ iken artar, sonra azalır. En büyük değer, $k \ge (n+1)p - 1$ olan ilk $k$ noktasındadır ve bu nokta $\lceil (n+1)p - 1 \rceil$'dir. $(n+1)p$ bir tam sayı değilse bu, $\lfloor (n+1)p \rfloor$'ye eşittir. Tam sayı ise $k = (n+1)p - 1$ noktasında oran 1'dir ve hem $k$ hem de $k + 1$ en büyük değeri verir.
:::

::: lean prop:dl-binomial-mode
:::

Sınav için $(n + 1)p = \frac{11}{4}$ olduğundan tepe değer 2'dir, @ex:dl-quiz bunu bulmuştu.

::: pitfall pit:dl-binomial-conditions (İki koşulu kontrol edin)
Bir sayım ancak denemeler bağımsızsa ve başarı olasılığı her denemede aynıysa binomdur. Bir haftadaki yağmurlu gün sayısı birinci koşulu sağlamaz, çünkü yağmur sürme eğilimindedir. 10 farklı madenî paranın atışlarındaki tura sayısı, paraların yanlılıkları farklıysa ikinci koşulu sağlamaz. Göstergelerden oluşan bir toplamın ortalaması, doğrusallık gereği, yine ortalamaların toplamıdır ama olasılıklar ve varyans değişir.
:::

::: check chk:dl-binomial
1. Hilesiz bir zar 6 kez atılıyor. Tam olarak iki kez altı gelme olasılığını ve gelen altıların ortalama sayısını bulun.
2. Hangisi daha olasıdır: bir zarın 4 atışında en az bir altı gelmesi mi, yoksa iki zarın 24 atışında en az bir çift altı gelmesi mi?
3. $X \sim \operatorname{Bin}(n, p)$ olsun. $n - X \sim \operatorname{Bin}(n, 1 - p)$ olduğunu gösterin.
:::
