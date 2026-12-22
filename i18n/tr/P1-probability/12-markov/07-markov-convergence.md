---
title: Durağan dağılıma yakınsama
source: content/P1-probability/12-markov/07-markov-convergence.md
source_hash: "c11f547d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:n-step içindeki resimde dağılımlar durağan dağılıma yaklaşır, @fig:periodic-chain içindeki resimde ise yaklaşmaz. Bu kısım, sonlu, indirgenemez ve aperiyodik bir zincirin dağılımının her başlangıçtan durağan dağılımına yakınsadığını ispatlar. İspat matris ya da özdeğer kullanmaz. Zincirin iki kopyasını buluşana kadar çalıştırır. Bu fikir Wolfgang Doeblin'e aittir ve 1938 yılındandır [@doeblin1938].

## Dağılımlar arasındaki uzaklık

::: definition def:total-variation (Toplam varyasyon uzaklığı)
$S$ üzerindeki iki $\mu$ ve $\nu$ dağılımı arasındaki **toplam varyasyon uzaklığı** (total variation distance) şudur:
$$ d_{TV}(\mu, \nu) = \max_{B \subseteq S} |\mu(B) - \nu(B)| . $$
:::

::: lean def:total-variation
:::

Uzaklık, iki dağılımın tek bir olaya verdiği olasılıklar arasındaki en büyük farktır. 0 ile 1 arasındadır. Yalnızca $\mu = \nu$ olduğunda 0'dır ve iki dağılım ayrık kümeler üzerinde yaşıyorsa 1'dir. $S$ sonsuz ise maksimum bir supremumdur, ama sonraki önerme bu supremumun bir kümede elde edildiğini gösterir.

::: proposition prop:markov-tv-formula (Uzaklık için bir formül)
$B^* = \{i : \mu(i) > \nu(i)\}$ olsun. O zaman şu eşitlikler vardır:
$$ d_{TV}(\mu, \nu) = \mu(B^*) - \nu(B^*) = \frac12 \sum_{i \in S} |\mu(i) - \nu(i)| . $$ {#eq:markov-tv}
:::

::: proof
İspatı @exr:markov-tv-formula alıştırmasına bırakıyoruz.
:::

::: lean prop:markov-tv-formula
:::

Go paketinin `TV` fonksiyonu @eq:markov-tv ifadesini hesaplar. Hava durumu zincirinde, güneşli ve yağmurlu durumdan bir adım sonraki dağılımlar $(0.7, 0.2, 0.1)$ ve $(0.2, 0.3, 0.5)$'tir. Aralarındaki uzaklık $\frac12 (0.5 + 0.1 + 0.4) = 0.5$ olur ve “güneşli” olayıyla elde edilir.

## Bağlaşım

::: definition def:coupling (Bağlaşım)
$S$ üzerindeki iki $\mu$ ve $\nu$ dağılımının bir **bağlaşım**ı (coupling), aynı olasılık uzayında tanımlı, $X \sim \mu$ ve $Y \sim \nu$ olan bir $(X, Y)$ rastgele değişken çiftidir.
:::

::: lean def:coupling
:::

Her dağılım çiftinin bir bağlaşımı vardır: $X$ ve $Y$'yi bağımsız alın. Başka bağlaşımlar $X$ ile $Y$'yi mümkün olduğunca sık eşit yapar.

::: lemma lem:coupling-inequality (Bağlaşım eşitsizliği)
$(X, Y)$, $\mu$ ve $\nu$ dağılımlarının bir bağlaşımı ise $d_{TV}(\mu, \nu) \le \mathbb{P}(X \ne Y)$ olur.
:::

::: proof
Her $B$ olayı için şu eşitsizlik vardır:
$$ \mu(B) - \nu(B) = \mathbb{P}(X \in B) - \mathbb{P}(Y \in B) \le \mathbb{P}(X \in B, Y \notin B) \le \mathbb{P}(X \ne Y) , $$
çünkü $\{X \in B\}$ olayı, $\{X \in B, Y \notin B\}$ ile $\{Y \in B\}$ olaylarının birleşimi içinde yer alır. Öbür işaret için $X$ ile $Y$'nin yerini değiştirin.
:::

::: lean lem:coupling-inequality
:::

İki dağılım arasındaki uzaklığı sınırlamak için, bu dağılımlara sahip ve yüksek olasılıkla eşit olan iki değişken kurun. Markov zincirlerinde bu değişkenler zincirin iki kopyasıdır.

## Yakınsama teoremi

::: theorem thm:markov-convergence (Yakınsama teoremi)
$P$, sonlu bir $S$ kümesi üzerinde indirgenemez ve aperiyodik bir zincirin geçiş matrisi olsun ve durağan dağılımı $\pi$ olsun. Öyle $C$ ve $\alpha < 1$ sabitleri vardır ki her $\mu$ başlangıç dağılımı ve her $n \ge 0$ için şu eşitsizlik geçerlidir:
$$ d_{TV}(\mu P^n, \pi) \le C \alpha^n $$
Özel olarak, bütün $i$ ve $j$ durumları için $P^n(i, j) \to \pi(j)$ olur.
:::

::: proof
$\nu$, $S$ üzerinde herhangi bir dağılım olsun. $(X_n)$, $\mu$'dan başlayan zincir; $(Y_n)$, $\nu$'dan başlayan ve birincisinden bağımsız zincir olsun. $W_n = (X_n, Y_n)$ çifti, $S \times S$ üzerinde bir Markov zinciridir ve geçiş matrisi şudur:
$$ Q\big((x, y), (x', y')\big) = P(x, x') \, P(y, y') , $$
çünkü @prop:markov-path gereğince çiftin bir yolunun olasılığı, iki parçanın yol olasılıklarının çarpımıdır. Tümevarımla $Q^n((x, y), (x', y')) = P^n(x, x') P^n(y, y')$ bulunur. @prop:markov-positive-power gereğince, $n \ge n_0$ için $P^n$'in her elemanı pozitif olacak biçimde bir $n_0$ vardır. Bu yüzden $Q^{n_0}$ her elemanında pozitiftir ve çift zinciri indirgenemezdir. Bir $k$ durumu seçin ve $T$, $X_n = Y_n$ olan ilk $n$ zamanı olsun. O zaman $T \le H_{(k, k)}$ olur; burada $H_{(k, k)}$, çift zincirinin $(k, k)$ durumuna ulaşma zamanıdır. Çift zinciri için @lem:markov-geometric-tail gereğince $\mathbb{P}(T > tm) \le (1 - \varepsilon)^t$ olacak biçimde $m$ ve $\varepsilon > 0$ vardır.

$T$ zamanında iki kopya aynı durumdadır ve bundan sonra gelecekteki dağılımları aynıdır. Daha kesin olarak: $m \le n$ ve $l, j \in S$ olsun. $\{T = m, X_m = l\}$ olayı yalnızca $W_0, \dots, W_m$'ye bağlıdır ve $\{W_m = (l, l)\}$ olayının içinde yer alır. Bu olay verildiğinde, @prop:markov-restart gereğince çift $(l, l)$'den yeniden başlar. Böylece hem $X_n$ hem $Y_n$, $P^{n-m}(l, j)$ olasılığıyla $j$'ye eşit olur. $m \le n$ ve $l$ üzerinden toplayın:
$$ \mathbb{P}(X_n = j, \ T \le n) = \mathbb{P}(Y_n = j, \ T \le n) . $$
Demek ki $X_n$ ile $Y_n$'nin dağılımları yalnızca $\{T > n\}$ olayı yoluyla farklılaşır:
$$ \sum_j |\mathbb{P}(X_n = j) - \mathbb{P}(Y_n = j)| = \sum_j |\mathbb{P}(X_n = j, T > n) - \mathbb{P}(Y_n = j, T > n)| \le 2 \, \mathbb{P}(T > n) . $$
@prop:markov-tv-formula gereğince $d_{TV}(\mu P^n, \nu P^n) \le \mathbb{P}(T > n)$ olur. Şimdi $\nu = \pi$ alın; böylece $\nu P^n = \pi$ olur. $tm \le n < (t + 1) m$ için şu eşitsizlik vardır:
$$ d_{TV}(\mu P^n, \pi) \le (1 - \varepsilon)^t \le \frac{1}{1 - \varepsilon} \big((1 - \varepsilon)^{1/m}\big)^n , $$
bu da $C = \frac{1}{1 - \varepsilon}$ ve $\alpha = (1 - \varepsilon)^{1/m}$ ile iddianın kendisidir. Lemmadaki $m$ ve $\varepsilon$ sabitleri çift zincirinin her başlangıcı için geçerlidir, bu yüzden $C$ ve $\alpha$, $\mu$'ya bağlı değildir. $\mu$, $i$ noktasındaki nokta kütlesi ise $|P^n(i, j) - \pi(j)| \le d_{TV}(\mu P^n, \pi) \to 0$ olur.
:::

::: lean thm:markov-convergence
:::

İspat yakınsamadan fazlasını verir: herhangi iki başlangıç için $d_{TV}(\mu P^n, \nu P^n) \le \mathbb{P}(T > n)$ olur. @exr:markov-coupling-glue alıştırması, bu eşitsizliği bağlaşım eşitsizliğinden elde etmeye yarayan bağlaşımı kurar. $T$ zamanına kadar $Y$'yi, ondan sonra $X$'i izleyen bir zincir yine $\nu$'dan başlayan bir zincirdir ve $X_n$'den yalnızca $T > n$ olduğunda farklıdır.

Go paketinin `CouplingTime` fonksiyonu iki kopyayı buluşana kadar çalıştırır.

::: example ex:markov-coupling-weather (İki hava durumu zincirinin bağlaşımı)
Hava durumu zincirinin bir kopyasını güneşliden, bir kopyasını yağmurludan başlatın. @fig:coupling içindeki resim, 6 anında buluşan bir çalıştırmayı ve $x \ne y$ olan 6 çift üzerindeki çift zincirinden hesaplanan kesin kuyruk olasılığı $\mathbb{P}(T > n)$'yi gösterir. Ortalama buluşma zamanı $\mathbb{E}[T] = 3.572$ ve $\mathbb{P}(T > 5) = 0.1886$'dır. $n$ adım sonra iki dağılım arasındaki uzaklık $n = 1$'de $0.5$, $n = 2$'de $0.24$ ve $n = 5$'te $0.0256$'dır; bu, $\mathbb{P}(T > 5)$'in çok altındadır. Bağımsız kopyalar kötü bir bağlaşımdır: yalnızca rastlantıyla buluşurlar. Daha iyi bir bağlaşım sınırı keskinleştirir.
:::

::: figure fig:coupling {fig=p1-coupling width=1}
(a) Hava durumu zincirinin güneşliden ve yağmurludan başlayan iki kopyası (S, C, R: güneşli, bulutlu, yağmurlu). İlk kez aynı durumu paylaşana kadar, $T = 6$'ya kadar bağımsız hareket ederler, sonrasında birlikte hareket ederler. (b) Logaritmik ölçekte, buluşma zamanının $\mathbb{P}(T > n)$ kuyruğu (noktalar) ve güneşliden ve yağmurludan $n$ adım sonraki dağılımlar arasındaki $d_n$ uzaklığı (daireler). Bağlaşım eşitsizliği her daireyi kendi noktasının altına koyar. Uzaklık $n = 1$, 2 ve 6'da $0.5$, $0.24$ ve $0.0121$'dir.
:::

@fig:convergence-tv içindeki resim, hava durumu zinciri ve Ehrenfest zinciri için durağan dağılıma uzaklığı gösterir. Güneşliden başlayan hava durumu zincirinde uzaklık $n = 5$'te $0.01196$, $n = 10$'da $2.837 \cdot 10^{-4}$ ve $n = 20$'de $1.597 \cdot 10^{-7}$'dir. Bu değerler her adımda yaklaşık $\lambda_2 = 0.4732$ çarpanıyla, yani Kısım 2'deki ikinci özdeğerle azalır. Bağlaşım ispatı bir $\alpha < 1$ hızı verir, özdeğerler ise en iyi hızı verir.

::: figure fig:convergence-tv {fig=p1-convergence-tv width=1}
Logaritmik ölçekte $d_{TV}(\mu P^n, \pi)$ uzaklığı. (a) Hava durumu zincirinin her bir durumundan başlayan hâli ve kesikli $\lambda_2^n$ doğrusu, $\lambda_2 = 0.4732$. Güneşliden başlayınca uzaklık $n = 5$'te $0.01196$, $n = 20$'de $1.597 \cdot 10^{-7}$'dir. (b) 0 durumundan başlayan, 3 toplu Ehrenfest zinciri (daireler) periyodu 2 olan bir zincirdir ve uzaklığı $n \ge 2$ için $\frac12$'de kalır. Tembel zincir $\frac12 (P + I)$ (noktalar) aperiyodiktir ve uzaklığı $\left(\frac23\right)^n$ gibi azalır; $n = 5$'te $\frac{8}{81}$'dir.
:::

Periyodik Ehrenfest zinciri, teoremin neden aperiyodiklik istediğini gösterir. 0'dan başlayınca her çift zamanda zincir $\{0, 2\}$ kümesindedir. Bu kümenin durağan olasılığı $\frac18 + \frac38 = \frac12$'dir, bu yüzden uzaklık en az $\frac12$'dir. 0'dan ve 1'den başlayan iki kopya hiç buluşmaz: durumlarından biri hep tek, öbürü hep çifttir. Tembel zincir $\frac12$ olasılıkla yerinde kalır, kopyalar buluşabilir ve uzaklık 0'a gider.

Uzaklığı küçültmek için kaç adım gerekir? Karışma zamanı, tüm $\mu$ başlangıçları için $d_{TV}(\mu P^n, \pi) \le \frac14$ olan ilk $n$'dir. Bu, David Levin, Yuval Peres ve Elizabeth Wilmer'in kitabında [@levin2017] anlatılan, Markov zincirlerinin modern teorisinin ana sorusudur. Ünlü bir yanıt şudur: 52 kartlık bir desteyi karıştırmak için desteyi ikiye bölüp iç içe geçirerek yaklaşık 7 kez karıştırmak yeter.

::: pitfall pit:markov-convergence-path
Teorem dağılımlarla ilgilidir, yollarla değil. $X_n$'nin dağılımı $\pi$'ye yakınsar, ama zincirin kendisi hareket etmeyi sürdürür: hava durumu sonsuza kadar değişmeye devam eder ve $X_n$'nin bir limiti yoktur. Yakınsayan şey her durumun olasılığıdır. Ayrıca teoremin hızı zincire bağlıdır. İki durum grubu arasında nadiren geçiş yapan bir zincir, indirgenemez ve aperiyodik olsa bile yavaş karışır.
:::

::: check chk:markov-convergence
1. $\mu = (0.5, 0.3, 0.2)$ ve $\nu = (0.2, 0.3, 0.5)$ için $d_{TV}(\mu, \nu)$ değerini hesaplayın.
2. Hava durumu zinciri için $\pi = \frac{1}{46}(21, 13, 12)$ ile $d_{TV}(P(0, \cdot), \pi)$ değerini hesaplayın.
3. 6 köşeli döngü çizgesi üzerindeki basit rastgele yürüyüşün, komşu köşelerden başlayan iki bağımsız kopyası neden hiç buluşmaz?
:::
