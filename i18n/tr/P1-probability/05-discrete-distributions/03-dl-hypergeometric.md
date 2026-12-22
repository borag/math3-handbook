---
title: Hipergeometrik
source: content/P1-probability/05-discrete-distributions/03-dl-hypergeometric.md
source_hash: "92c6c20d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fabrika 100 ampulden oluşan kutular gönderiyor. Alıcı her kutudan rastgele seçtiği 10 ampulü deniyor ve 10'u da çalışırsa kutuyu kabul ediyor. Bir kutuda 5 bozuk ampul var. Alıcının kutuyu kabul etme şansı nedir? Denemeler geri koymadan çekilişlerdir: denenmiş bir ampul bir daha denenmez. Bu yüzden çekilişler bağımsız değildir ve örneklemdeki bozuk ampul sayısı binom dağılımına uymaz. Bu kısım onun dağılımını verir ve binom dağılımının ne zaman yine de iyi bir yaklaşım olduğunu gösterir.

## Geri koymadan çekmek

Bir torbada $N$ top var ve bunlardan $K$ tanesi kırmızı. Geri koymadan rastgele $n \le N$ top çekiyoruz; öyle ki $n$ toptan oluşan $\binom{N}{n}$ kümenin her birinin olasılığı aynı olsun. $X$, çekilen kırmızı topların sayısı olsun. Tam olarak $k$ kırmızı top içeren bir küme, $K$ kırmızı topun $k$ tanesinden ve diğer $N - K$ topun $n - k$ tanesinden oluşur. Böyle $\binom{K}{k} \binom{N-K}{n-k}$ küme vardır.

::: definition def:hypergeometric (Hipergeometrik dağılım)
$N \ge 1$, $0 \le K \le N$ ve $1 \le n \le N$ tam sayılar olsun. Bir $X$ rastgele değişkeni şu eşitliği sağlasın:
$$ \mathbb{P}(X = k) = \frac{\binom{K}{k} \binom{N - K}{n - k}}{\binom{N}{n}} , \qquad k = 0, 1, \ldots, n , $$
burada $b > a$ için $\binom{a}{b} = 0$ kabul edilir. O zaman $X$ rastgele değişkeni $N$, $K$ ve $n$ parametreli **hipergeometrik dağılım**a (hypergeometric distribution) sahiptir deriz. Bunu $X \sim \operatorname{Hyp}(N, K, n)$ diye yazarız.
:::

::: lean def:hypergeometric
:::

Bu kabul, $k > K$ olduğunda ya da $n - k > N - K$ olduğunda, yani torbada bir renkten çok az top bulunduğunda olasılığı 0 yapar. Olasılıkların toplamı 1'dir, çünkü $n$ toptan oluşan kümeler kırmızı top sayılarına göre ayrışır. @fig:dl-hypergeometric-urn bir torbayı ve kırmızı top sayısının dağılımını gösteriyor.

::: figure fig:dl-hypergeometric-urn {fig=p1-hypergeometric-urn width=1}
Geri koymadan çekiliş. (a) $N = 20$ toplu bir torba; $K = 8$ tanesi kırmızı (koyu). $n = 5$ toplu bir çekiliş çevrelenmiştir. (b) Çekilen kırmızı topların sayısının $\operatorname{Hyp}(20, 8, 5)$ dağılımı (çubuklar) ve geri koyarak yapılan çekilişlerin $\operatorname{Bin}(5, 0.4)$ dağılımı (noktalar). Hipergeometrik dağılım biraz daha dardır.
:::

::: example ex:dl-lotto (Örnekler: bir piyango ve bir ampul kutusu)
1. Bir piyangoda 1 ile 49 arasındaki sayılardan 6'sı çekiliyor ve bir oyuncu 6 sayı seçmiş. Oyuncunun sayılarından çekilenler arasında bulunanların sayısı $\operatorname{Hyp}(49, 6, 6)$ dağılımına uyar: torbada 49 sayı vardır ve seçilen 6 sayı “kırmızı”dır. Tam olarak 3 sayıyı doğru bilme şansı $\binom63 \binom{43}{3} / \binom{49}{6} \approx 0.0177$, 6 sayının hepsini bilme şansı $1 / 13\,983\,816$'dır.
2. Ampul kutusunda, örneklemdeki bozuk ampul sayısı $\operatorname{Hyp}(100, 5, 10)$ dağılımına uyar. Alıcı kutuyu $\binom{95}{10} / \binom{100}{10} \approx 0.584$ olasılıkla kabul eder. Geri koyarak çekseydik sayı $\operatorname{Bin}(10, 0.05)$ dağılımına uyardı ve hiç bozuk ampul çıkmama şansı $0.95^{10} \approx 0.599$ olurdu.
:::

## Beklenen değer ve varyans

Topları çekiliş sırasına koyalım. O zaman $N (N-1) \cdots (N - n + 1)$ sıralı çekilişin her birinin olasılığı aynıdır. $I_i$, çekilen $i$'inci topun kırmızı olduğunu gösteren gösterge değişkeni olsun; böylece $X = I_1 + \cdots + I_n$. Göstergeler bağımsız değildir ama doğrusallık bağımsızlık gerektirmez.

::: proposition prop:dl-hypergeometric-mean-variance (Hipergeometrik dağılımın beklenen değeri ve varyansı)
$X \sim \operatorname{Hyp}(N, K, n)$ olsun ve $p = K / N$ alalım. O zaman şu eşitlikler geçerlidir:
$$ \mathbb{E}[X] = np \qquad \text{ve} \qquad \operatorname{Var}(X) = np(1 - p) \, \frac{N - n}{N - 1} , $$
burada son çarpan $N = 1$ iken 1 olarak okunur.
:::

::: proof
Simetri gereği, çekilen $i$'inci top $N$ topun her biri olmaya eşit olasılıklıdır: $1$ ve $i$ konumlarının rollerini değiştirmek, sıralı çekilişleri kendi üzerlerine birebir örten biçimde eşler. Bu yüzden $\mathbb{P}(I_i = 1) = K / N = p$ ve @thm:linearity-expectation gereğince $\mathbb{E}[X] = np$ olur. Aynı biçimde, $i \ne j$ için $i$'inci ve $j$'inci topların oluşturduğu ikili, birbirinden farklı topların $N(N-1)$ sıralı ikilisinin her biri olmaya eşit olasılıklıdır. Bu yüzden $\mathbb{E}[I_i I_j] = \mathbb{P}(I_i = I_j = 1) = \frac{K(K-1)}{N(N-1)}$ olur. $I_i^2 = I_i$ olduğundan $X(X - 1) = X^2 - X = \sum_{i \ne j} I_i I_j$ eşitliği geçerlidir. $i \ne j$ koşulunu sağlayan $n(n-1)$ sıralı ikili vardır, dolayısıyla şu bulunur:
$$ \mathbb{E}[X(X-1)] = n(n-1) \frac{K(K-1)}{N(N-1)} = n(n-1) \, p \, \frac{K - 1}{N - 1} . $$
Sonra $\operatorname{Var}(X) = \mathbb{E}[X(X-1)] + np - n^2 p^2$ olur. $np$'yi dışarı alın ve kalanı $N - 1$ paydasına yazın:
$$ \operatorname{Var}(X) = np \Big( \frac{(n - 1)(K - 1) + (N - 1) - np(N - 1)}{N - 1} \Big) . $$
$K = pN$ ile pay $nK - n - K + 1 + N - 1 - npN + np = N - n - K + np = (N - n)(1 - p)$ olur. Bu da formülü verir.
:::

::: lean prop:dl-hypergeometric-mean-variance
:::

Beklenen değer, geri koyarak yapılan çekilişlerdekiyle aynıdır. Varyans ise daha küçüktür: sonlu anakütle düzeltmesi denen $\frac{N - n}{N - 1}$ çarpanıyla çarpılır. Geri koymadan çekince, çekilen her kırmızı top bir sonraki kırmızı topu daha az olası yapar ve sayı daha az yayılır. $N$ topun hepsini çekersek çarpan 0 olur: o zaman kesinlikle $X = K$ olur.

## Torba büyük olduğunda

Torbada bir milyon top varsa ve on tane çekiyorsak, topları geri koyup koymamamız neredeyse fark etmez. Aşağıdaki önerme bunu kesinleştirir.

::: proposition prop:hypergeometric-binomial-limit (Hipergeometrik dağılım binom dağılımına yakınsar)
$n \ge 1$ ve $0 \le k \le n$ sabit olsun. Her $N$ için $X_N \sim \operatorname{Hyp}(N, K_N, n)$ olsun ve $N \to \infty$ iken $K_N / N \to p$ olduğunu varsayalım. O zaman şu eşitlik geçerlidir:
$$ \lim_{N \to \infty} \mathbb{P}(X_N = k) = \binom{n}{k} p^k (1 - p)^{n - k} . $$
:::

::: proof
$j$ çarpanlı azalan çarpım için $(a)_j = a(a-1) \cdots (a - j + 1)$ yazalım. $\binom{a}{j} = (a)_j / j!$ olduğundan şu bulunur:
$$ \mathbb{P}(X_N = k) = \frac{(K_N)_k}{k!} \cdot \frac{(N - K_N)_{n-k}}{(n-k)!} \cdot \frac{n!}{(N)_n} = \binom{n}{k} \frac{(K_N)_k \, (N - K_N)_{n-k}}{(N)_n} . $$
$(N)_n$'yi ilk $k$ çarpanına ve son $n - k$ çarpanına ayırın. O zaman kesir, $n$ oranın çarpımıdır:
$$ \prod_{i=0}^{k-1} \frac{K_N - i}{N - i} \cdot \prod_{j=0}^{n-k-1} \frac{N - K_N - j}{N - k - j} . $$
Sabit $i$ ve $j$ için pay ve paydayı $N$'ye bölün: ilk oranlar $p$'ye, ikinci oranlar $1 - p$'ye yakınsar. Sonlu sayıda yakınsak çarpanın çarpımı, limitlerin çarpımına yakınsar; bu da $p^k (1-p)^{n-k}$'dir.
:::

::: lean prop:hypergeometric-binomial-limit
:::

Ampul kutusu, orta büyüklükteki bir torba için hatanın büyüklüğünü gösterir: 0.584'e karşı 0.599. Uygulamada kullanılan bir kurala göre, örneklem torbanın yaklaşık onda birinden küçükse binom yaklaşımı iyidir.

::: pitfall pit:dl-sampling-independence (Bir anakütleden örneklemler)
Bir kentte 1000 kişiye soran bir anket geri koymadan yapılan bir çekiliştir. Bu yüzden “evet” cevaplarının sayısı binom değil, hipergeometriktir. Bir milyon nüfuslu bir kent için fark, @prop:hypergeometric-binomial-limit gereğince önemsenmeyecek kadar küçüktür. 30 öğrencili bir sınıf ve 10 kişilik bir örneklem için öyle değildir: $\frac{N-n}{N-1} = \frac{20}{29}$ çarpanı varyansı neredeyse üçte bir oranında azaltır.
:::

::: check chk:dl-hypergeometric
1. 6 kadın ve 4 erkek arasından rastgele 4 kişilik bir komite seçiliyor. Komitede tam olarak 2 kadın olma olasılığını ve kadın sayısının beklenen değerini bulun.
2. 52 kartlık bir desteden 13 kartlık bir el dağıtılıyor. As sayısının beklenen değerini ve varyansını bulun.
3. $\operatorname{Hyp}(N, K, N)$ dağılımının neden bir sabitin dağılımı olduğunu hesap yapmadan açıklayın.
:::
