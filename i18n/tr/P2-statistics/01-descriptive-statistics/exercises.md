---
title: Alıştırmalar
source: content/P2-statistics/01-descriptive-statistics/exercises.md
source_hash: "024e7db2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:desc-apples {level=1}
Canan aynı ağaçtan sekiz elmayı gram olarak tartıyor: 152, 160, 148, 171, 155, 163, 149, 158. Ortalamayı, ortancayı, $s^2$ örneklem varyansını, $s$ örneklem standart sapmasını, S13'teki kurala göre çeyrekleri ve çeyrekler açıklığını bulun.
:::

::: exercise exr:desc-sleep-box {level=1}
@ex:desc-sleep-data örneğindeki uyku verilerinin kutu grafiğini çizin. Beş sayı özetini, iki sınırı ve bıyıkların uçlarını yazın. Sonra @ex:desc-sleep-pairs örneğindeki ilk sütunun kutu grafiğini çizin ve ikisini karşılaştırın.
:::

::: exercise exr:desc-horse-ecdf {level=1}
@ex:desc-horse-kicks örneğindeki at tepmesi verileri için $F_{200}(0)$, $F_{200}(1.5)$ ve $F_{200}(3)$ değerlerini bulun. $0.5$, $0.9$ ve $0.99$ mertebesinden örneklem kantillerini bulun.
:::

::: exercise exr:desc-median-pairs {level=2}
Bu alıştırma @prop:desc-median-minimizes için ikinci bir ispat verir.

1. $a \le b$ için $\lvert a - c \rvert + \lvert b - c \rvert \ge b - a$ olduğunu ve eşitliğin ancak ve ancak $a \le c \le b$ olduğunda sağlandığını gösterin.
2. $x_{(1)}$ ile $x_{(n)}$'yi, $x_{(2)}$ ile $x_{(n-1)}$'i ve böyle devam ederek eşleyin. Her çift için madde 1'i kullanarak $\sum_i \lvert x_i - c \rvert$ toplamının en küçük değerini ve bu değere ulaşıldığı noktalar kümesini bulun.
:::

::: exercise exr:desc-maximum {level=2}
$X_1, \ldots, X_n$, hızı 1 olan b.a.d. bekleme süreleri olsun; yani $x \ge 0$ için $F(x) = 1 - e^{-x}$ olsun.

1. $X_{(n)}$'nin dağılım fonksiyonunu ve $n = 5$ için ortancasını bulun.
2. Minimum $X_{(1)}$'in hızı $n$ olan bir bekleme süresi olduğunu gösterin.
3. $n \to \infty$ iken her gerçek $x$ için $\mathbb{P}(X_{(n)} - \ln n \le x) \to \exp(-e^{-x})$ olduğunu gösterin.
:::

::: exercise exr:desc-ecdf-covariance {level=2}
$X_1, \ldots, X_n$, $F$'den alınmış b.a.d. bir örneklem olsun ve $x \le y$ olsun.

1. $\operatorname{Cov}(F_n(x), F_n(y)) = \frac{F(x) (1 - F(y))}{n}$ olduğunu gösterin.
2. $F(x) = 0.2$ ve $F(y) = 0.8$ iken $F_n(x)$ ile $F_n(y)$'nin korelasyonunu bulun.
3. $F_n$'nin birbirine yakın iki noktadaki hataları arasında neden güçlü bir korelasyon olduğunu sözle açıklayın.
:::

::: exercise exr:desc-variance-of-s2 {level=2}
$X_1, \ldots, X_n$, ortalaması $\mu$, varyansı $\sigma^2$ ve dördüncü merkezî momenti $\mu_4 = \mathbb{E}[(X - \mu)^4] < \infty$ olan bir b.a.d. örneklem olsun. Hiçbir şeyi değiştirmediği için $\mu = 0$ alın.

1. $(n - 1) S_n^2 = \sum_i X_i^2 - n \overline{X}_n^2$ yazın ve $\mathbb{E}[(\sum_i X_i^2)^2] = n \mu_4 + n(n-1) \sigma^4$ olduğunu gösterin.
2. $\mathbb{E}[\overline{X}_n^4]$ ve $\mathbb{E}[\overline{X}_n^2 \sum_i X_i^2]$ değerlerini aynı yolla bulun.
3. $\operatorname{Var}(S_n^2) = \frac1n \bigl( \mu_4 - \frac{n-3}{n-1} \sigma^4 \bigr)$ olduğunu ve normal bir örneklem için $\operatorname{Var}(S_n^2) = \frac{2\sigma^4}{n - 1}$ olduğunu çıkarın.
:::

::: exercise exr:desc-reaction-times {level=2}
Tom tepki süresini on kez ölçüyor, milisaniye olarak: 212, 198, 225, 240, 205, 219, 2000, 231, 208, 222. Bir denemede başka yöne bakmış.

1. Ortalamayı, ortancayı ve $\alpha = 0.1$ ile $\alpha = 0.2$ düzeylerindeki kırpılmış ortalamaları bulun.
2. $s$ ve $1.4826 \cdot \operatorname{MAD}$ değerlerini bulun.
3. 2000 değerini çıkarın ve geriye kalan dokuz değer için aynı özetleri bulun. Hangi özetler en az değişti?
:::

::: exercise exr:desc-kde-moments {level=2}
$\hat{f}_h$, $x_1, \ldots, x_n$ verisinin normal çekirdekle çekirdek kestirimi olsun.

1. $\hat{f}_h$'nin $X^* + hZ$ rastgele değişkeninin yoğunluğu olduğunu gösterin. Burada $X^*$ veriden rastgele seçilmiş bir değerdir, $Z$ standart normaldir ve $X^*$ ile $Z$ bağımsızdır.
2. Yoğunluğu $\hat{f}_h$ olan dağılımın ortalamasının $\bar{x}$, varyansının $\hat{\sigma}_n^2 + h^2$ olduğunu çıkarın.
:::

::: exercise exr:desc-welford-run {level=2 compute=true}
Bu alıştırma `examples/P2/describe` paketini kullanır.

1. Sabit bir tohum değeriyle, $Z$ standart normal olmak üzere $10^5$ tane $10^9 + Z$ değeri çekin. Varyansı `OnePass`, `TwoPass` ve `Welford` ile hesaplayın. Karşılaştırma için her değerden $10^9$ çıkarın ve `TwoPass` kullanın.
2. $10^{23}$ civarındaki float64 sayıları birbirinden $2^{24}$ uzaklıktadır. Bunu kullanarak `OnePass` hatasının büyüklüğünü açıklayın.
3. `OnePass`'tan önce her değerden ilk değer $x_1$'i çıkarın. Varyansın kesin aritmetikte neden değişmediğini açıklayın ve hatanın kaybolduğunu kontrol edin.
:::

::: exercise exr:desc-gc-continuous {level=3}
$F$ sürekli olsun.

1. $t_j = F^{-1}(\frac{j}{k})$ noktalarının $F(t_j) = \frac{j}{k}$ koşulunu sağladığını gösterin ve @thm:desc-glivenko-cantelli ispatını yalnızca $F_n(t_j)$ ile yazın.
2. $F$ sürekli olsun ve $q = F^{-1}(p)$ noktasında kesin artan olsun; yani her $\delta > 0$ için $F(q - \delta) < p < F(q + \delta)$ olsun. Teoremi kullanarak $p$ mertebesinden örneklem kantilinin hemen hemen kesin olarak $q$'ya yakınsadığını gösterin.
:::

::: exercise exr:desc-breakdown {level=3}
Bir özetin kırılma noktası, $n$ değerin, değiştirildiğinde özeti istediğimiz kadar uzağa götürebilen en küçük payıdır. Bunu $n$'nin fonksiyonu olarak ortalama, ortanca, $\alpha$ düzeyindeki kırpılmış ortalama, örneklem standart sapması, S13'ün çeyrekler açıklığı ve MAD için bulun. Hangi yayılım ölçüleri değerlerin yaklaşık yarısı değiştirilerek 0 yapılabilir?
:::

::: exercise exr:desc-glivenko-free {level=4 source=glivenko1933}
Glivenko, @thm:desc-glivenko-cantelli teoremini 1933'te sürekli bir $F$ için ispatladı. Bu alıştırma, düzgün dağılım üzerinden giden bir yolu izler. $G_n$, $(0, 1)$ aralığında düzgün dağılan $n$ b.a.d. değerin ampirik dağılım fonksiyonu olsun.

1. $u_j = \frac{j}{k}$ ızgarasını ve $G_n$'nin monotonluğunu kullanarak $\sup_u \lvert G_n(u) - u \rvert \le \max_j \lvert G_n(u_j) - u_j \rvert + \frac1k$ olduğunu gösterin.
2. Hemen hemen kesin olarak $\sup_u \lvert G_n(u) - u \rvert \to 0$ olduğunu çıkarın.
3. $F$ sürekli olsun ve $U_i = F(X_i)$ olsun. $U_i$'lerin b.a.d. düzgün olduğunu ve olasılığı 0 olan bir olayın dışında, her $x$ için $F_n(x) = G_n(F(x))$ olduğunu gösterin; burada $G_n$ artık $U_i$'lere aittir. Hemen hemen kesin olarak $D_n \to 0$ olduğu sonucuna varın.
:::

::: exercise exr:desc-cantelli-any {level=4 source=cantelli1933}
Cantelli aynı yıl teoremi her $F$'ye genişletti. Düzgün durum üzerinden kısa bir yol şudur. $U_1, U_2, \ldots$, $(0, 1)$ üzerinde b.a.d. düzgün olsun ve $X_i = F^{-1}(U_i)$ olsun; burada $F$ herhangi bir dağılım fonksiyonudur.

1. $X_1, X_2, \ldots$ dizisinin $F$'den b.a.d. olduğunu ve $\{X_i \le x\} = \{U_i \le F(x)\}$ olduğunu gösterin.
2. $F_n(x) = G_n(F(x))$ olduğunu ve $D_n \le \sup_u \lvert G_n(u) - u \rvert$ olduğunu çıkarın; burada $G_n$, $U_i$'lerin ampirik dağılım fonksiyonudur.
3. Düzgün dağılım için teoremin, her $F$ için teoremi gerektirdiği sonucuna varın. Bu, neden yalnızca düzgün değerlerden yapılmış örneklemler için değil, $F$'den alınan her b.a.d. örneklem için teoremi ispatlar?
:::

::: exercise exr:desc-dkw-consequences {level=4 source=massart1990}
@thm:desc-dkw teoremini Massart sabitiyle kullanın.

1. Her $\varepsilon > 0$ için $\sum_n \mathbb{P}(D_n > \varepsilon) < \infty$ olduğunu gösterin ve Borel ile Cantelli'nin birinci lemması olan @thm:borel-cantelli-first ile @thm:desc-glivenko-cantelli teoremini çıkarın.
2. $\mathbb{E}[D_n] \le \sqrt{\frac{\pi}{2n}}$ olduğunu gösterin.
3. Her $t > 0$ için $\mathbb{P}(\sqrt{n} D_n > t) \le 2e^{-2t^2}$ olduğunu gösterin; böylece $\sqrt{n} D_n$ olasılıkta sınırlı kalır.
:::

## Konuşalım

- Bir arkadaşınız şöyle diyor: “Örneklem büyükse ortalama ile ortanca aynı çıkar, bu yüzden ortanca işe yaramaz.” Bu ne zaman doğru, ne zaman yanlıştır?
- Kutu grafiği neden ortalamadan iki standart sapmadan uzak değerleri değil de sınırların ötesindeki değerleri işaretler?
- Glivenko-Cantelli teoremi $F$ hakkında hiçbir varsayım istemez. Bu teorem, 30 değeri olan bir bilim insanına neyi söylemez?
- Bir program aynı verinin 10 grup aralıklı bir histogramını ve 50 grup aralıklı başka bir histogramını çiziyor ve ikisi farklı görünüyor. Hangisi doğrudur?
- İki değişken arasındaki 0.8'lik bir korelasyon, ne zaman birinin ötekine neden olduğunu düşünmek için bir gerekçedir?
