---
title: n uzunluklu adımlar
source: content/P1-probability/12-markov/02-markov-n-step.md
source_hash: "214a1d5b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Geçiş matrisi tek bir adımın dağılımını verir. Bugün güneşliyse üç gün sonra yağmur olasılığı nedir? Cevap, güneşliden yağmurluya giden 3 uzunluklu yolların üzerinden alınan bir toplamdır. Bu kısım böyle toplamları düzenler.

$n \ge 0$ için $P^n(i, j)$ sayılarını şöyle tanımlayın:
$$ P^0(i, j) = \begin{cases} 1 & i = j , \\ 0 & i \ne j , \end{cases} \qquad P^{n+1}(i, j) = \sum_{k \in S} P^n(i, k) \, P(k, j) . $$ {#eq:markov-n-step}
Yani $P^1 = P$. $S$ sayılabilir olduğunda toplamlar, negatif olmayan terimlerden oluşan serilerdir. Tümevarımla bunlar en çok 1'dir ve $P^n$'nin her satırının toplamı 1'dir: $\sum_j P^{n+1}(i, j) = \sum_k P^n(i, k) \sum_j P(k, j) = \sum_k P^n(i, k) = 1$. Bütün terimler negatif olmadığı için iki toplamın sırası değişebilir. Böylece $P^n$ bir geçiş matrisidir.

Özyinelemeyi açarsak $P^n(i, j)$ yürüyüşler üzerinden bir toplam olur:
$$ P^n(i, j) = \sum_{k_1, \dots, k_{n-1} \in S} P(i, k_1) P(k_1, k_2) \cdots P(k_{n-1}, j) . $$ {#eq:markov-paths}
Her terim, geçiş çizgesinde $i$'den $j$'ye giden $n$ uzunluklu bir yürüyüşün ağırlığıdır. Olmayan bir oku kullanan yürüyüşün ağırlığı 0'dır.

::: theorem thm:chapman-kolmogorov (Chapman-Kolmogorov denklemleri)
$(X_n)$, başlangıç dağılımı $\mu$ ve geçiş matrisi $P$ olan bir Markov zinciri olsun.

1. Bütün $m, n \ge 0$ için ve $\mathbb{P}(X_m = i) > 0$ olan $i, j$ durumları için $\mathbb{P}(X_{m+n} = j \mid X_m = i) = P^n(i, j)$.
2. $X_n$'nin dağılımı $\mu P^n$'dir: $\mathbb{P}(X_n = j) = \sum_{i} \mu(i) P^n(i, j)$.
3. Bütün $m, n \ge 0$ için ve bütün $i, j$ durumları için,
$$ P^{m+n}(i, j) = \sum_{k \in S} P^m(i, k) \, P^n(k, j) . $$ {#eq:markov-ck}
:::

::: proof
Madde 2. $\{X_n = j\}$ olayı, bütün $i, k_1, \dots, k_{n-1}$ üzerinden $\{X_0 = i, X_1 = k_1, \dots, X_{n-1} = k_{n-1}, X_n = j\}$ olaylarının ayrık birleşimidir. Olasılıklarını @eq:markov-path ile toplayın ve @eq:markov-paths kullanın:
$$ \mathbb{P}(X_n = j) = \sum_i \mu(i) \sum_{k_1, \dots, k_{n-1}} P(i, k_1) \cdots P(k_{n-1}, j) = \sum_i \mu(i) P^n(i, j) . $$

Madde 1. $A = \{X_m = i\}$ ile @prop:markov-restart gereğince, $m$ anından sonraki zincir $i$'de başlayan zincirdir. Madde 2'yi bu zincire, $\mu$ yerine $i$'deki nokta kütlesiyle uygularsak $\mathbb{P}(X_{m+n} = j \mid X_m = i) = \mathbb{P}_i(X_n = j) = P^n(i, j)$ bulunur.

Madde 3. @eq:markov-paths içinde $i$'den $j$'ye giden $m + n$ uzunluklu her yürüyüşü, $m$ adım sonraki $k$ durumunda ikiye bölün. Belirli bir $k$ için yürüyüşler, ilk $m$ adım üzerindeki toplamın, yani $P^m(i, k)$'nin ve son $n$ adım üzerindeki toplamın, yani $P^n(k, j)$'nin çarpımını katar.
:::

::: lean thm:chapman-kolmogorov
:::

Sydney Chapman 1928'de parçacıkların hareketi için bu biçimde denklemler yazdı ve Andrey Kolmogorov 1931'de bunları Markov süreçleri teorisinin temeli yaptı. Sözle, @eq:markov-ck şunu söyler: $i$'den $j$'ye $m + n$ adımda gitmek için $m$ anında bir yerde bulunun.

::: example ex:markov-weather-two (İki gün sonrası)
Hava zincirinde durumları güneşli 0, bulutlu 1, yağmurlu 2 diye numaralandırın. $P^2$'nin güneşli satırı şudur:
$$ P^2(0, j) = \sum_k P(0, k) P(k, j) = 0.7 \, P(0, j) + 0.2 \, P(1, j) + 0.1 \, P(2, j) . $$
$j = 0, 1, 2$ için bu satırın elemanları şunlardır:
$$ 0.49 + 0.06 + 0.02 = 0.57 , \qquad 0.14 + 0.08 + 0.03 = 0.25 , \qquad 0.07 + 0.06 + 0.05 = 0.18 . $$
Güneşli bir günden iki gün sonra yağmur olasılığı 0.18'dir. Ertesi gün için bu olasılık 0.1'dir. Bir adım daha atınca $P^3$'ün $(0.510, 0.268, 0.222)$ satırı bulunur ve 5 adım sonra satır $(0.46848, 0.2794, 0.25212)$ olur. @fig:n-step içindeki resim bu dağılımları gösteriyor. Dağılımlar $\left(\frac{21}{46}, \frac{13}{46}, \frac{12}{46}\right) \approx (0.4565, 0.2826, 0.2609)$ dağılımına yaklaşır ve 20 adım sonra onunla 6 ondalık basamağa kadar aynıdır. Bu limiti Kısım 6 ve 7 açıklar.
:::

::: figure fig:n-step {fig=p1-n-step width=1}
Güneşli bir 0. günden başlayarak $n$ gün sonra havanın dağılımı, $n = 1, 2, 5, 20$ için: $P^n$'nin güneşli satırı. S, C, R sırasıyla güneşli, bulutlu, yağmurlu demektir. Kesik çizgiler $\frac{1}{46}(21, 13, 12)$ dağılımını gösterir. Çubuklar kesik çizgilere doğru ilerler ve $n = 20$ için en büyük fark $10^{-6}$'nın altındadır.
:::

Teoremin 2. maddesi, $X_n$'nin dağılımını bilgisayarda hesaplamanın yoludur. $P^n$'yi oluşturmayın. Dağılımı her seferinde bir adım ilerletin: $\mu P^{n+1} = (\mu P^n) P$. Her adım matris üzerinde tek bir geçişe mal olur. Go paketinin `Forward` yöntemi bir adım atar.

::: pitfall pit:markov-power-entry
$P^n(i, j)$ elemanı, $P(i, j)^n$ kuvveti değildir. Hava zincirinde $P(0, 2)^2 = 0.01$ ama $P^2(0, 2) = 0.18$'dir. $P(i, j)^n$ kuvveti tek bir yolun, yani $i \to j$ okunda kalan yolun olasılığıdır. Bu yalnızca $i = j$ için, $P(i, i)^n$ olarak, yani $n$ adım boyunca $i$'de kalma olasılığı olarak anlamlıdır. $P^n(i, j)$ elemanı bütün yolları toplar.
:::

## Matris olarak geçiş matrisi {#sec:markov-matrix-link link=A1}

Bu kısım A1'deki matrisleri kullanır ve bölümün geri kalanı ona bağlı değildir. Sonlu bir $S = \{1, \dots, m\}$ durum uzayı için $P(i, j)$ sayıları $m \times m$ boyutlu bir $P$ [[matrix|matrisi]] oluşturur. @eq:markov-n-step özyinelemesi [[matrix-product|matris çarpımıdır]]: $P^{n+1} = P^n P$, yani $P^n$, $P$'nin $n$'inci kuvvetidir ve @eq:markov-ck, $P^{m+n} = P^m P^n$ kuralıdır. Bir $\mu$ dağılımı bir satır vektörüdür ve $X_n$'nin dağılımı $\mu P^n$ satır vektörüdür.

A1 bir Markov zincirini sütunlarla yazar: onun [[stochastic-matrix|stokastik matrisinin]] (@def:stochastic-matrix) sütunlarının toplamı 1'dir ve durum vektörü bir sütundur: $\mathbf{x}_{n+1} = A \mathbf{x}_n$. İki biçim birbirinin devriğidir: $A = P^{\mathsf T}$. Olasılık kitapları burada olduğu gibi satır kullanır, çünkü bir yol soldan sağa okunur.

A1'in iki olgusu @fig:n-step içindeki resimde görülen limiti açıklar. Birincisi, her stokastik matrisin bir özdeğeri 1'dir (@thm:stochastic-eigenvalue). Satır biçiminde, bütün elemanları 1 olan $\mathbf{1}$ vektörü $P \mathbf{1} = \mathbf{1}$ eşitliğini sağlar, çünkü $P \mathbf{1}$'in $i$ numaralı elemanı $\sum_j P(i, j) = 1$ satır toplamıdır. İkincisi, $P$'nin özvektörlerden oluşan bir tabanı varsa $P^n$ kuvvetleri, sabit matrislerle $\lambda^n$ çarpımlarının toplamıdır. Hava matrisinin özdeğerleri şunlardır:
$$ 1 , \qquad \lambda_2 = \frac{3 + \sqrt 3}{10} \approx 0.4732 , \qquad \lambda_3 = \frac{3 - \sqrt 3}{10} \approx 0.1268 . $$
Böylece $P^n$, özdeğeri 1 olan kısmın matrisine yakınsar ve hata $0.4732^n$ gibi azalır. Limitin her satırı, $\pi P = \pi$ eşitliğini sağlayan ve elemanlarının toplamı 1 olan sol özvektör $\pi$'dir. Kısım 6 bu vektörü matris kullanmadan bulur ve Kısım 7 limiti özdeğer kullanmadan ispatlar. Matrisle ispat $P$'nin özdeğerlerine ihtiyaç duyar. Bağlaşım ile ispat ise sonlu, indirgenemez ve aperiyodik her zincir için işler.

::: check chk:markov-n-step
1. @ex:markov-three örneğindeki zincirde $j = 1, 2, 3$ için $P^2(1, j)$ değerlerini hesaplayın.
2. Hava zincirinde yağmurdan iki gün sonra güneşli olma olasılığı olan $P^2(2, 0)$'ı bulun.
3. @eq:markov-ck ile, bütün $i, j$ durumları için neden $P^{2n}(i, i) \ge P^n(i, j) P^n(j, i)$ olduğunu açıklayın.
:::
