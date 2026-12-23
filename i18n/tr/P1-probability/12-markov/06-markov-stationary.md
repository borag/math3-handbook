---
title: Durağan dağılımlar
source: content/P1-probability/12-markov/06-markov-stationary.md
source_hash: "1d13e2eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:n-step içindeki resimde, $n$ gün sonraki hava durumu dağılımı $\frac{1}{46}(21, 13, 12)$ değerinde sabitleniyor. Zincirin bir kez sahip olduktan sonra koruduğu dağılıma durağan dağılım denir. Bu kısım, sonlu ve indirgenemez bir zincirin tam olarak bir tane durağan dağılımı olduğunu gösterir ve bu dağılımı ortalama dönüş süreleriyle ilişkilendirir.

::: definition def:stationary-distribution (Durağan dağılım)
$S$ üzerindeki bir $\pi$ dağılımı şu koşulu sağlıyorsa, bu dağılıma $P$ geçiş matrisinin **durağan dağılım**ı (stationary distribution) denir:
$$ \sum_{i \in S} \pi(i) \, P(i, j) = \pi(j) \quad \text{şu durumların her biri için: } j \in S . $$ {#eq:markov-stationary}
Satır biçiminde bu, $\pi P = \pi$ demektir.
:::

::: lean def:stationary-distribution
:::

$X_0$ dağılımı $\pi$ ise @thm:chapman-kolmogorov gereğince $X_1$ dağılımı $\pi P = \pi$ olur ve tümevarımla her $X_n$ dağılımı $\pi$ olur. Daha fazlası da doğrudur. @prop:markov-path gereğince $X_1, X_2, \dots$ dizisi, geçiş matrisi $P$ ve başlangıç dağılımı $\pi P = \pi$ olan bir zincirdir. Yani $X_0, X_1, \dots$ ile aynı dağılıma sahiptir: $\pi$'den başlatılan bir zincir, her andan itibaren aynı görünür. Zincir yine de hareket eder; yalnızca dağılımı sabit kalır.

@eq:markov-stationary bir akış dengesidir. $\pi(i)$'yi $i$ noktasındaki kum miktarı olarak düşünün ve her adımda bunun $P(i, j)$ kesrini $j$'ye taşıyın. $j$'ye ulaşan kum $\sum_i \pi(i) P(i, j)$'dir ve bu miktar orada önceden bulunan kuma eşitse dağılım durağandır.

::: example ex:markov-weather-stationary (Hava durumunun durağan dağılımı)
Hava durumu zinciri için @eq:markov-stationary denklemleri şunlardır:
$$ \pi_0 = 0.7 \pi_0 + 0.3 \pi_1 + 0.2 \pi_2 , \quad \pi_1 = 0.2 \pi_0 + 0.4 \pi_1 + 0.3 \pi_2 , \quad \pi_2 = 0.1 \pi_0 + 0.3 \pi_1 + 0.5 \pi_2 . $$
Üç denklemin toplamı $\pi_0 + \pi_1 + \pi_2 = \pi_0 + \pi_1 + \pi_2$ verir, bu yüzden biri diğer ikisinden çıkar. İlk ikisini ve $\pi_0 + \pi_1 + \pi_2 = 1$ koşulunu kullanın. Birincisi $3 \pi_0 = 3 \pi_1 + 2 \pi_2$ verir, ikincisi $6 \pi_1 = 2 \pi_0 + 3 \pi_2$ verir. Çözüm $(21, 13, 12)$ ile orantılıdır, dolayısıyla durağan dağılım şudur:
$$ \pi = \left(\tfrac{21}{46}, \tfrac{13}{46}, \tfrac{12}{46}\right) \approx (0.4565, 0.2826, 0.2609) . $$
Üçüncü denklemi kontrol edin: $0.1 \cdot 21 + 0.3 \cdot 13 + 0.5 \cdot 12 = 2.1 + 3.9 + 6 = 12$.
:::

::: example ex:markov-ehrenfest-stationary (Ehrenfest torbaları)
$M$ toplu Ehrenfest zinciri için $\pi(k) = \binom{M}{k} 2^{-M}$ dağılımı durağandır. Bu, $M$ ve $\frac12$ parametreli [[binomial-distribution|binom dağılımıdır]] (@def:binomial): her top, birbirinden bağımsız olarak $\frac12$ olasılıkla sol torbadadır. @eq:markov-stationary koşulunu kontrol etmek için, $k$ durumuna $k - 1$ ve $k + 1$ durumlarından ulaşılır:
$$ \binom{M}{k - 1} \frac{M - k + 1}{M} + \binom{M}{k + 1} \frac{k + 1}{M} = \binom{M}{k} \frac{k}{M} + \binom{M}{k} \frac{M - k}{M} = \binom{M}{k} , $$
burada $\binom{M}{k-1}(M - k + 1) = \binom{M}{k} k$ ve $\binom{M}{k+1}(k + 1) = \binom{M}{k}(M - k)$ özdeşlikleri kullanılır. $M = 3$ için dağılım $\frac18 (1, 3, 3, 1)$'dir.
:::

## Varlık ve teklik

Sonlu ve indirgenemez bir zincir her duruma çabucak geri döner. Sonraki lemma bunu kesin hâle getirir. Bir $k$ durumu için, Kısım 4'teki $H_k = H_{\{k\}}$ ulaşma zamanını ve Kısım 5'teki $T_k$ dönüş zamanını hatırlayın.

::: lemma lem:markov-geometric-tail (Ulaşma zamanlarının kuyrukları geometriktir)
Zincir sonlu bir $S$ kümesi üzerinde indirgenemez olsun ve $k$ bir durum olsun. Öyle bir $m \ge 1$ tam sayısı ve öyle bir $\varepsilon > 0$ sayısı vardır ki her $i$ durumu ve her $t \ge 0$ için $\mathbb{P}_i(H_k > tm) \le (1 - \varepsilon)^t$ olur. Özel olarak $\mathbb{E}_i[H_k] \le \frac{m}{\varepsilon}$ ve $\mathbb{E}_k[T_k] < \infty$.
:::

::: proof
İspatı @exr:markov-geometric-tail alıştırmasına bırakıyoruz.
:::

::: lean lem:markov-geometric-tail
:::

::: theorem thm:stationary-exists-unique (Durağan dağılımın varlığı ve tekliği)
Sonlu bir $S$ kümesi üzerindeki indirgenemez bir zincirin tam olarak bir tane $\pi$ durağan dağılımı vardır. Her $k$ için $\pi(k) > 0$ olur ve
$$ \pi(k) = \frac{1}{\mathbb{E}_k[T_k]} . $$ {#eq:markov-kac}
:::

::: proof
Varlık. Bir $k$ durumu seçin ve her $j$ için $\nu(j)$, $k$'dan çıkan bir gezintide $0, 1, \dots, T_k - 1$ anlarında $j$'ye yapılan ortalama ziyaret sayısı olsun:
$$ \nu(j) = \sum_{n=0}^{\infty} \mathbb{P}_k(X_n = j, \ n < T_k) . $$
O zaman $\nu(k) = 1$ olur, çünkü $T_k$'dan önce $k$'ya tek ziyaret 0 anındadır. Ayrıca kuyruk formülüyle $\sum_j \nu(j) = \sum_n \mathbb{P}_k(T_k > n) = \mathbb{E}_k[T_k]$ olur ve bu, @lem:markov-geometric-tail gereğince sonludur.

Şimdi $0, \dots, T_k - 1$ yerine $1, \dots, T_k$ anlarındaki ziyaretleri sayın. Zincir 0 ve $T_k$ anlarında $k$'dadır, aradaki hiçbir anda $k$'da değildir, bu yüzden hiçbir $j$ için sayı değişmez:
$$ \nu(j) = \sum_{n=1}^{\infty} \mathbb{P}_k(X_n = j, \ n \le T_k) . $$
$\{n \le T_k\}$ olayı, $X_1, \dots, X_{n-1}$ değerlerinin $k$ olmadığını söyler. Bu yüzden $\{X_{n-1} = i, \ n \le T_k\}$ yalnızca $X_0, \dots, X_{n-1}$'e bağlıdır ve bu olay verildiğinde, @prop:markov-restart gereğince $X_n = j$ olasılığı $P(i, j)$'dir. $X_{n-1}$'in $i$ değerine göre ayırın:
$$ \nu(j) = \sum_{n=1}^{\infty} \sum_i \mathbb{P}_k(X_{n-1} = i, \ n - 1 < T_k) \, P(i, j) = \sum_i \nu(i) \, P(i, j) . $$
Böylece $\pi = \nu / \mathbb{E}_k[T_k]$ bir durağan dağılımdır ve $\pi(k) = \frac{1}{\mathbb{E}_k[T_k]}$ olur.

Teklik. $\pi$ herhangi bir durağan dağılım olsun ve zinciri $X_0 \sim \pi$ ile çalıştırın. $k$'yı sabitleyin. $s \ge 0$ için $b_s = \mathbb{P}_\pi(X_0 \ne k, X_1 \ne k, \dots, X_s \ne k)$ olsun ve $b_{-1} = 1$ alın. $n \ge 1$ için şu eşitlik vardır:
$$ \mathbb{P}_\pi(X_0 = k, X_1 \ne k, \dots, X_{n-1} \ne k) = \mathbb{P}_\pi(X_1 \ne k, \dots, X_{n-1} \ne k) - b_{n-1} = b_{n-2} - b_{n-1} , $$
burada son adımda $X_1, X_2, \dots$ dizisinin $X_0, X_1, \dots$ ile aynı dağılıma sahip olduğu kullanılır. Sol taraf $\pi(k) \mathbb{P}_k(T_k \ge n)$'dir. $n = 1, \dots, N$ üzerinden toplayın; sağ taraf teleskopik olarak sadeleşir:
$$ \pi(k) \sum_{n=1}^{N} \mathbb{P}_k(T_k \ge n) = 1 - b_{N-1} . $$
$N \to \infty$ iken sol taraf, kuyruk formülüyle $\pi(k) \mathbb{E}_k[T_k]$'ya yakınsar. Sağ tarafta $b_{N-1} \le \sum_i \pi(i) \mathbb{P}_i(H_k > N - 1)$'dir ve bu, @lem:markov-geometric-tail gereğince 0'a yakınsar. Böylece her $k$ için $\pi(k) \mathbb{E}_k[T_k] = 1$ olur. Bu, $\pi$'yi belirler; yani durağan dağılım tektir ve varlık kısmındaki dağılımdır.
:::

::: lean thm:stationary-exists-unique
:::

@eq:markov-kac formülü, genel durağan süreçler için 1947'de ispatlayan Mark Kac'ın adıyla anılan Kac lemmasıdır [@kac1947]. Bir dağılımı bir süreye çevirir: durağan olasılığı $\pi(k)$ olan bir durum, ortalama olarak her $\frac{1}{\pi(k)}$ adımda bir ziyaret edilir. Hava durumu zincirinde, yağmurlu bir günü sonraki yağmurlu gün ortalama $\frac{46}{12} \approx 3.83$ gün sonra, güneşli bir günü sonraki güneşli gün ortalama $\frac{46}{21} \approx 2.19$ gün sonra izler.

## Durağan dağılımı hesaplamak

Küçük bir zincir için, @ex:markov-weather-stationary örneğindeki gibi @eq:markov-stationary doğrusal denklemlerini $\sum_i \pi(i) = 1$ koşuluyla çözün. Büyük bir zincir için bir dağılımı değişmeyi bırakana kadar ileri taşıyın. Kısım 7, zincir aperiyodik olduğunda dağılımın yakınsadığını ispatlar.

::: algorithm alg:power-iteration (Kuvvet yinelemesi)
Girdi: $0, \dots, m - 1$ durumları üzerinde bir $P$ geçiş matrisi, bir $\delta > 0$ toleransı, en büyük adım sayısı. Çıktı: durağan dağılımın bir yaklaşımı.

1. $\mu$ düzgün dağılım olsun, $\mu(i) = \frac1m$.
2. Tekrarlayın:
3. | $\mu' = \mu P$ hesaplayın, yani $\mu'(j) = \sum_i \mu(i) P(i, j)$.
4. | $\frac12 \sum_j |\mu'(j) - \mu(j)| < \delta$ ise $\mu'$ değerini döndürün.
5. | $\mu = \mu'$ yapın.
:::

::: lean alg:power-iteration
:::

Algoritmanın 4. adımındaki nicelik, Kısım 7'de tanımlanan, iki dağılım arasındaki uzaklıktır. Go paketinin `PowerIteration` yöntemi bu algoritmadır; 3. adım için `Forward` kullanır.

Hava durumu zincirinde $\delta = 10^{-12}$ ile yöntem 35 adımdan sonra durur ve cevabı $\frac{1}{46}(21, 13, 12)$ ile 11 ondalık basamağa kadar uyuşur. Hata her adımda Kısım 2'deki ikinci özdeğer olan $0.4732$ çarpanıyla küçülür ve $0.4732^{35} \approx 4 \cdot 10^{-12}$'dir.

## Sonsuz durum uzayları

Sonsuz bir $S$ kümesi üzerinde indirgenemez bir zincirin durağan dağılımı olmayabilir. $\mathbb{Z}$ üzerindeki basit rastgele yürüyüşün yoktur. Bu yürüyüş için @eq:markov-stationary denklemi $\pi(j) = \frac12 \pi(j - 1) + \frac12 \pi(j + 1)$ olur, dolayısıyla $\pi(j + 1) - \pi(j) = \pi(j) - \pi(j - 1)$: farklar sabittir ve $\pi(j) = a + bj$ olur. Bir dağılım her $j$ için negatif olmadığından $b = 0$ olur ve o zaman $\sum_j \pi(j)$ ya 0 ya da $\infty$'dur, hiçbir zaman 1 değildir. Genel cevap şudur. Sayılabilir bir küme üzerindeki indirgenemez bir zincirin ancak ve ancak durumları pozitif kalıcı ise bir durağan dağılımı vardır; o zaman dağılım tektir ve @eq:markov-kac ile verilir [@norris1997]. $\mathbb{Z}$ üzerindeki yürüyüş sıfır kalıcıdır (@ex:markov-walk-null) ve durağan dağılımının olmaması bu yüzdendir.

::: pitfall pit:markov-stationary-not-limit
Bir durağan dağılım bir limit olmak zorunda değildir. Ehrenfest zincirinin $M = 3$ için durağan dağılımı $\frac18(1, 3, 3, 1)$'dir. Ama 0 durumundan başlayınca $X_n$'nin dağılımı yakınsamaz: çift anlarda zincir $\{0, 2\}$ içindedir, tek anlarda $\{1, 3\}$ içindedir. Ayrıca indirgenebilir bir zincirin birçok durağan dağılımı olabilir. @ex:markov-classes örneğindeki zincirde 5'teki nokta kütlesi durağandır, $\{3, 4\}$ üzerindeki düzgün dağılım da durağandır.
:::

::: check chk:markov-stationary
1. @ex:markov-three örneğindeki zincirin durağan dağılımını ve 1 durumuna ortalama dönüş süresini bulun.
2. İki durumlu bir zincirde $P(0, 1) = a$ ve $P(1, 0) = b$ olsun, $0 < a, b \le 1$. Durağan dağılımını bulun.
3. $M = 3$ olan Ehrenfest zincirinde 1 durumuna ortalama dönüş süresini bulmak için @eq:markov-kac kullanın.
:::
