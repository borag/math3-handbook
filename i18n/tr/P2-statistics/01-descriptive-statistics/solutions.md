---
title: Çözümler
source: content/P2-statistics/01-descriptive-statistics/solutions.md
source_hash: "2fa9f575"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:desc-samples
1. Yalnızca kabaca. Öğrenciler rastgele seçilmedi: aynı yaştalar ve aynı okula gidiyorlar. $F$'yi o yaştaki öğrencilerin bölgedeki boy dağılımı olarak alırsak model makul bir ilk tahmindir. Sınıf bölgeden farklıysa hata çubukları gereğinden kısa olur.
2. Hayır. Geri koymadan çekilişte aynı kart iki kez gelemez, bu yüzden çekilişler bağımlıdır. Her tek çekiliş yine de aynı dağılıma sahiptir: 52 kart üzerinde düzgün. Geri koyarak çekilişte 5 değer, bu dağılımdan alınmış b.a.d. bir örneklemdir.
3. Bu, $\mathbf{1}\{X_i = 0\}$ göstergelerinin ortalamasıdır ve $F_{200}(0)$'a eşittir. Değeri $\frac{109}{200} = 0.545$'tir.
:::

::: answer chk:desc-summaries
1. Toplam 53'tür, bu yüzden ortalama $\frac{53}{7} \approx 7.571$'dir. Ortanca dördüncü değerdir, yani 4. $\alpha = 0.2$ için $g = \lfloor 1.4 \rfloor = 1$ olur, bu yüzden 2 ve 30'u çıkarırız ve $\frac{3 + 3 + 4 + 5 + 6}{5} = 4.2$ buluruz.
2. 7.571'den sapmaların kareleri toplamı 597.71'dir, bu yüzden $s^2 = \frac{597.71}{6} \approx 99.62$. Ortanca 4'ten uzaklıklar 2, 1, 1, 0, 1, 2, 26'dır ve bunların ortancası 1'dir. Yani ortanca mutlak sapma 1'dir.
3. Her $x_i + b$ değeri $b$ kadar kayar ve sıra değişmez. Bu yüzden sıralı değerler, ortanca ve kırpılmış her kısım $b$ kadar kayar, ortalamaları da öyle. $x_i - \bar{x}$ ve $x_i - m$ sapmaları değişmez, bu yüzden $s^2$ ve ortanca mutlak sapma değişmez.
:::

::: answer chk:desc-order
1. $\mathbb{P}(X_{(3)} \le \frac12) = (\frac12)^3 = \frac18$. $X_{(2)} \le \frac12$ olayı, üç değerden en az ikisinin en çok $\frac12$ olması demektir, bu yüzden olasılığı $\frac38 + \frac18 = \frac12$'dir.
2. Sıralı veri 1, 2, 3, 4, 5'tir. Tanıma göre $\lceil 5 \cdot 0.2 \rceil = 1$ değeri 1'i, $\lceil 4.5 \rceil = 5$ değeri 5'i verir. Doğrusal kurala göre $h = 4 \cdot 0.2 = 0.8$ değeri 1.8'i, $h = 3.6$ değeri 4.6'yı verir.
3. Beş sayı 2, 3, 4, 6, 30'dur. Çeyrekler açıklığı 3'tür, bu yüzden sınırlar $3 - 4.5 = -1.5$ ve $6 + 4.5 = 10.5$'tir. Yalnızca 30 dışarıda kalır.
:::

::: answer chk:desc-ecdf
1. $F_5(0) = 0$, $F_5(1) = \frac25$, $F_5(3.5) = \frac35$ ve $F_5(5) = 1$.
2. $400 F_{400}(2)$, parametreleri 400 ve 0.3 olan binom dağılımına sahiptir. Bu yüzden $F_{400}(2)$'nin ortalaması 0.3, standart sapması $\sqrt{0.3 \cdot 0.7 / 400} \approx 0.0229$'dur.
3. $\mathbf{1}\{X_i > x\}$ göstergeleri ortalaması $1 - F(x)$ olan b.a.d. değişkenlerdir, bu yüzden onlara güçlü büyük sayılar yasası uygulanır. Ya da: $1 - F_n(x) \to 1 - F(x)$, @thm:desc-ecdf-pointwise teoreminden çıkar.
:::

::: answer chk:desc-glivenko
1. $\ln \frac{2}{0.1} = \ln 20 \approx 2.996$. $n = 50$ için yarı genişlik $\sqrt{2.996 / 100} \approx 0.173$, $n = 5000$ için $0.0173$'tür.
2. $\frac{\ln 200}{2n} \le 0.0025$ olmalıdır, yani $n \ge 1060$.
3. $F$, $t_j$ noktasında sıçrayabilir. $t_{j-1}$ ile $t_j$ arasındaki $x$ için ispat $F_n(x)$'i $F_n(t_j^-)$ ile sınırlar ve $F_n(t_j)$ tam bir sıçrama kadar daha büyük olabilir. Izgara noktalarındaki değerler bunu göremez.
:::

::: answer chk:desc-density
1. Yükseklik $\frac{40}{500 \cdot 0.2} = 0.4$'tür.
2. $\min(2, \frac{2.7}{1.34}) = 2$, bu yüzden $h = 0.9 \cdot 2 \cdot 1000^{-1/5} \approx 0.452$.
3. Her tümsek, alanı 1 olan bir normal yoğunluktur ve $\frac{1}{10}$ ile çarpılmıştır. Alanı $\frac{1}{10}$ olan on tümseğin toplam alanı 1'dir.
:::

::: answer chk:desc-qq
1. Doğrunun dikey ekseni kestiği nokta ortalamayı, eğimi standart sapmayı kestirir. Yani ortalama yaklaşık 3, standart sapma yaklaşık 2'dir.
2. Kareler en az 0'dır ve sağ kuyrukları uzundur. Noktalar solda yatay başlar ve sağda yukarı doğru kıvrılır; bu bir dışbükey eğridir.
3. Konumlar 0.125, 0.375, 0.625, 0.875'tir. Normal kantiller $-1.150$, $-0.319$, $0.319$, $1.150$'dir.
:::

::: answer chk:desc-bivariate
1. $\bar{x} = \bar{y} = 2.5$. Sapma çarpımlarının her biri $0.75$'tir, bu yüzden $s_{xy} = \frac{3}{3} = 1$. İki varyans da $\frac53$'tür, bu yüzden $r = \frac{1}{5/3} = 0.6$.
2. $s_{xy}$, $b$ ile; $s_y$ ise $\lvert b \rvert$ ile çarpılır. Bu yüzden $r$ işaret değiştirir ve büyüklüğünü korur.
3. Kareyi açın: $\bigl( (x_i - \bar{x}) - (y_i - \bar{y}) \bigr)^2 = (x_i - \bar{x})^2 + (y_i - \bar{y})^2 - 2 (x_i - \bar{x})(y_i - \bar{y})$. $i$ üzerinden toplayın ve $n - 1$'e bölün.
:::

## Alıştırmalar

::: solution exr:desc-apples
Sıralı ağırlıklar 148, 149, 152, 155, 158, 160, 163, 171'dir. Toplam 1256'dır, bu yüzden ortalama 157 g'dır. Ortanca $\frac{155 + 158}{2} = 156.5$ g'dır.

157'den sapmalar $-9, -8, -5, -2, 1, 3, 6, 14$'tür ve kareleri toplamı 416'dır. Yani $s^2 = \frac{416}{7} \approx 59.43$ g² ve $s \approx 7.71$ g'dır.

Alt yarı 148, 149, 152, 155'in ortancası $Q_1 = 150.5$ g'dır. Üst yarı 158, 160, 163, 171'in ortancası $Q_3 = 161.5$ g'dır. Çeyrekler açıklığı 11 g'dır.
:::

::: solution exr:desc-sleep-box
Uyku farklarının beş sayısı 0.0, 1.0, 1.3, 1.8, 4.6'dır. Çeyrekler açıklığı 0.8'dir, bu yüzden sınırlar $1.0 - 1.2 = -0.2$ ve $1.8 + 1.2 = 3.0$'dır. Alt bıyık 0.0'da, üst bıyık 2.4'te biter. 4.6 değeri tek bir nokta olarak çizilir.

Birinci sütun sıralanınca $-1.6, -1.2, -0.2, -0.1, 0.0, 0.7, 0.8, 2.0, 3.4, 3.7$ olur. Beş sayısı $-1.6$, $-0.2$, 0.35, 2.0, 3.7'dir. Çeyrekler açıklığı 2.2'dir, bu yüzden sınırlar $-3.5$ ve 5.3'tür ve dışarıda değer yoktur. Bıyıklar $-1.6$ ve 3.7'de biter.

Sütunun kutusunun genişliği, farkların kutusunun genişliğinin neredeyse üç katıdır. Hastalar birbirinden çok farklıdır ve fark almak yayılımın bu kısmını ortadan kaldırır.
:::

::: solution exr:desc-horse-ecdf
109 sıfır, en çok 1 olan 174 değer, en çok 2 olan 196 değer ve en çok 3 olan 199 değer vardır. Yani $F_{200}(0) = 0.545$, $F_{200}(1.5) = 0.87$ ve $F_{200}(3) = 0.995$.

$p$ mertebesinden kantil $x_{(\lceil 200p \rceil)}$'dir. $p = 0.5$ için $x_{(100)} = 0$'dır, çünkü 109 sıfır vardır. $p = 0.9$ için $x_{(180)} = 2$'dir, çünkü $174 < 180 \le 196$. $p = 0.99$ için $x_{(198)} = 3$'tür, çünkü $196 < 198 \le 199$.
:::

::: solution exr:desc-median-pairs
1. Üçgen eşitsizliğine göre $\lvert a - c \rvert + \lvert c - b \rvert \ge \lvert a - b \rvert = b - a$. $a \le c \le b$ ise sol taraf $(c - a) + (b - c) = b - a$'dır. $c < a$ ise $(a - c) + (b - c) = b - a + 2(a - c) > b - a$ olur ve $c > b$ durumu da aynıdır.
2. $m = \lfloor \frac{n}{2} \rfloor$ olsun. Her $k \le m$ için madde 1 $\lvert x_{(k)} - c \rvert + \lvert x_{(n+1-k)} - c \rvert \ge x_{(n+1-k)} - x_{(k)}$ verir. $n$ tek sayı ise ortadaki $\lvert x_{(m+1)} - c \rvert$ terimi en az 0'dır. Bunları toplayın:
$$ \sum_i \lvert x_i - c \rvert \ge \sum_{k=1}^{m} \bigl( x_{(n+1-k)} - x_{(k)} \bigr) . $$
Sağ taraf $c$'ye bağlı değildir. Eşitlik ancak ve ancak $c$ her $[x_{(k)}, x_{(n+1-k)}]$ aralığında yer alıyorsa ve ayrıca $n$ tek sayı olduğunda $c = x_{(m+1)}$ ise sağlanır. Bu aralıklar iç içedir, bu yüzden eşitlik için $c$'nin en küçük aralıkta olması gerekir. $n$ tek sayı olduğunda en küçük değere yalnızca ortanca $x_{(m+1)}$ noktasında ulaşılır. $n$ çift sayı olduğunda $[x_{(m)}, x_{(m+1)}]$ aralığının her noktasında ulaşılır.
:::

::: solution exr:desc-maximum
1. @prop:desc-order-statistic-cdf gereğince, $k = n$ ile, $x \ge 0$ için $\mathbb{P}(X_{(n)} \le x) = F(x)^n = (1 - e^{-x})^n$. $n = 5$ için ortanca $(1 - e^{-x})^5 = \frac12$ denklemini çözer, bu yüzden $x = -\ln(1 - 2^{-1/5}) \approx 2.04$.
2. $x \ge 0$ için $\mathbb{P}(X_{(1)} > x) = \mathbb{P}(\text{tüm } X_i > x) = (e^{-x})^n = e^{-nx}$. Bu, hızı $n$ olan bir bekleme süresinin kuyruğudur.
3. $x$'i sabitleyin. $n > e^{-x}$ için $x + \ln n$ noktası pozitiftir ve
$$ \mathbb{P}(X_{(n)} - \ln n \le x) = \bigl( 1 - e^{-x - \ln n} \bigr)^n = \Bigl( 1 - \frac{e^{-x}}{n} \Bigr)^n \to \exp(-e^{-x}) . $$
Maksimum $\ln n$ gibi büyür ve $\ln n$ çevresindeki yayılımı küçülmez.
:::

::: solution exr:desc-ecdf-covariance
1. $A_i = \mathbf{1}\{X_i \le x\}$ ve $B_i = \mathbf{1}\{X_i \le y\}$ yazın. $i \ne j$ için ikililer bağımsızdır, bu yüzden $\operatorname{Cov}(A_i, B_j) = 0$. $x \le y$ olduğundan $A_i B_i = A_i$, bu yüzden $\operatorname{Cov}(A_i, B_i) = F(x) - F(x) F(y)$. O zaman
$$ \operatorname{Cov}(F_n(x), F_n(y)) = \frac{1}{n^2} \sum_{i, j} \operatorname{Cov}(A_i, B_j) = \frac{F(x) (1 - F(y))}{n} . $$
2. Varyanslar $\frac{F(x)(1 - F(x))}{n}$ ve $\frac{F(y)(1 - F(y))}{n}$'dir, ikisi de $\frac{0.16}{n}$'dir. Kovaryans $\frac{0.04}{n}$'dir, bu yüzden korelasyon $\frac{0.04}{0.16} = 0.25$'tir.
3. $y$, $x$'e yakın olduğunda $F_n(x)$ ve $F_n(y)$ neredeyse aynı değerleri sayar. Örneklemde $x$'in altında gereğinden fazla değer varsa, $y$'nin altında da gereğinden fazla değer vardır. $F_n$'nin hataları uzun dalgalar hâlinde gelir, her noktada bağımsız gürültü gibi gelmez.
:::

::: solution exr:desc-variance-of-s2
1. $A = \sum_i X_i^2$ olsun. O zaman $A^2 = \sum_i X_i^4 + \sum_{i \ne j} X_i^2 X_j^2$. İlk toplamın beklenen değeri $n \mu_4$'tür. İkinci toplamda $n(n-1)$ terim vardır ve bağımsızlık nedeniyle her birinin beklenen değeri $\sigma^4$'tür.
2. $(\sum_i X_i)^4$'ü açın. Bir indisi yalnızca bir kez geçen terimin beklenen değeri 0'dır. Geriye $n$ tane $X_i^4$ terimi ve $i \ne j$ için $3n(n-1)$ tane $X_i^2 X_j^2$ terimi kalır. Yani
$$ \mathbb{E}[\overline{X}_n^4] = \frac{n \mu_4 + 3n(n-1)\sigma^4}{n^4} . $$
Aynı biçimde $\mathbb{E}[(\sum_i X_i)^2 \sum_j X_j^2] = n \mu_4 + n(n-1) \sigma^4$, bu yüzden $\mathbb{E}[\overline{X}_n^2 A] = \frac{\mu_4 + (n-1) \sigma^4}{n}$.
3. $Q = (n-1) S_n^2 = A - n \overline{X}_n^2$ olsun. O zaman
$$ \mathbb{E}[Q^2] = \mathbb{E}[A^2] - 2n \, \mathbb{E}[\overline{X}_n^2 A] + n^2 \, \mathbb{E}[\overline{X}_n^4] = \frac{(n-1)^2}{n} \mu_4 + \frac{(n-1)(n^2 - 2n + 3)}{n} \sigma^4 . $$
$(\mathbb{E}Q)^2 = (n-1)^2 \sigma^4$'ü çıkarın ve $(n-1)^2$'ye bölün:
$$ \operatorname{Var}(S_n^2) = \frac{\mu_4}{n} + \frac{(n^2 - 2n + 3) - n(n-1)}{n(n-1)} \sigma^4 = \frac1n \Bigl( \mu_4 - \frac{n-3}{n-1} \sigma^4 \Bigr) . $$
Normal bir örneklem için $\mu_4 = 3\sigma^4$'tür ve parantez $\frac{3(n-1) - (n-3)}{n-1} \sigma^4 = \frac{2n}{n-1} \sigma^4$ olur. Yani $\operatorname{Var}(S_n^2) = \frac{2\sigma^4}{n-1}$.
:::

::: solution exr:desc-reaction-times
1. Toplam 3960'tır, bu yüzden ortalama 396 ms'dir. Sıralı değerler 198, 205, 208, 212, 219, 222, 225, 231, 240, 2000'dir, bu yüzden ortanca 220.5 ms'dir. $\alpha = 0.1$ için 198 ve 2000'i çıkarırız ve 220.25 ms buluruz. $\alpha = 0.2$ için 205 ve 240'ı da çıkarırız ve 219.5 ms buluruz.
2. $s \approx 563.7$ ms'dir. 220.5'ten uzaklıkların ortancası 11.5'tir, bu yüzden $1.4826 \cdot \operatorname{MAD} \approx 17.0$ ms'dir.
3. 2000 olmadan ortalama 217.8 ms, ortanca 219 ms'dir; $\alpha = 0.1$ için kırpılmış ortalama 217.8 ms'dir ($g = 0$), $\alpha = 0.2$ için 217.4 ms'dir. Ayrıca $s \approx 13.3$ ms'dir ve ortanca mutlak sapma 11 olduğundan $1.4826 \cdot \operatorname{MAD} \approx 16.3$ ms'dir. Ortanca, kırpılmış ortalamalar ve ortanca mutlak sapma en çok 3 ms kaydı. Ortalama 178 ms kaydı ve $s$ yaklaşık kırkta birine düştü.
:::

::: solution exr:desc-kde-moments
1. $X^* = x_i$ verildiğinde $x_i + hZ$ değişkeninin yoğunluğu $\frac1h K(\frac{x - x_i}{h})$'dir. Her $i$'nin olasılığı $\frac1n$'dir, bu yüzden $X^* + hZ$'nin yoğunluğu bunların ortalamasıdır, yani $\hat{f}_h$.
2. $\mathbb{E}[X^* + hZ] = \bar{x} + 0$. Bağımsızlık nedeniyle $\operatorname{Var}(X^* + hZ) = \operatorname{Var}(X^*) + h^2$. Veriden rastgele seçilen bir değerin varyansı $\frac1n \sum_i (x_i - \bar{x})^2 = \hat{\sigma}_n^2$'dir.
:::

::: solution exr:desc-welford-run
1. `TestLargeMeanRandom` tohumuyla `TwoPass` ve `Welford`, 0.996 civarında, referansla yaklaşık sekiz basamağa kadar uyuşur. `OnePass` on binler düzeyinde bir değer verir ve hiçbir basamağı doğru değildir.
2. Kareler toplamı yaklaşık $10^5 \cdot 10^{18} = 10^{23}$'tür. Her toplamanın sonucu $2^{24} \approx 1.7 \cdot 10^7$'nin bir katına yuvarlanır, bu yüzden her toplama yaklaşık $8 \cdot 10^6$'lık bir hata yapabilir. $10^5$ toplamadan sonra hatalar yaklaşık $10^9$ ya da daha fazla birikir. $\sum_i x_i^2 - n \bar{x}^2$ farkının gerçek değeri ise yalnızca yaklaşık $10^5$'tir, bu yüzden sonuç $\frac{10^9}{10^5} = 10^4$ büyüklüğünde gürültüdür.
3. Varyans yalnızca $x_i - \bar{x}$ sapmalarına bağlıdır ve her değer $-x_1$ kadar kaydırıldığında bunlar değişmez. Kaydırılmış değerler birkaç birim büyüklüğündedir, bu yüzden kareleri ve toplamları yaklaşık 15 basamağa kadar kesindir. Hata ortadan kalkar.
:::

::: hint exr:desc-gc-continuous
1. $F$ sürekli olduğunda $F(F^{-1}(u)) = u$ olur. Bu yüzden $F(t_j^-) = F(t_j)$ ve $F_n(t_j^-) \le F_n(t_j)$ ile $F_n(t_j^-) \ge F_n(t_{j-1})$ olduğundan $F_n(t_j^-) - F(t_j^-)$ için sınır, $t_j$ noktasındaki sınırdan çıkar.
2. $\delta > 0$ sabitleyin ve $\eta$, $p - F(q - \delta)$ ile $F(q + \delta) - p$ değerlerinden küçüğü olsun. $D_n < \eta$ olunca $F_n(q - \delta) < p$ ve $F_n(q + \delta) > p$ olur. O zaman örneklem kantili $(q - \delta, q + \delta]$ içinde yer alır.
:::

::: hint exr:desc-breakdown
Konum ölçüleri için: ortalama $\frac1n$, ortanca $\frac{\lceil n/2 \rceil}{n}$, kırpılmış ortalama $\frac{g + 1}{n}$. Yayılım için, $s$, $Q_3$ ya da uzaklıkların ortancasını istediğimiz kadar büyütmek için kaç değerin kaydırılması gerektiğini sayın. Standart sapma tek bir değerle bozulur. Çeyrekler açıklığı yaklaşık $\frac14$'te, ortanca mutlak sapma yaklaşık $\frac12$'de bozulur. Bir yayılımı 0 yapmak için değerlerin yarısından fazlasını tek bir sayıya eşitleyin.
:::

::: hint exr:desc-glivenko-free
1. $u$, $[u_{j-1}, u_j]$ içinde olsun. O zaman $G_n(u_{j-1}) - u_j \le G_n(u) - u \le G_n(u_j) - u_{j-1}$.
2. @thm:desc-ecdf-pointwise teoremini $k + 1$ ızgara noktasında kullanın, sonra $k$'yi tam sayılar üzerinden sonsuza götürün.
3. @thm:inverse-transform teoreminin 2. maddesi gereğince $F(X_i)$ düzgündür. $X_i \le x$ ise $F(X_i) \le F(x)$ olur. Karşıtı yalnızca $X_i$, $F$'nin sabit olduğu bir aralıkta yer aldığında bozulabilir ve böyle bir aralığın olasılığı 0'dır.
:::

::: hint exr:desc-cantelli-any
1. Bu, @thm:inverse-transform teoremidir: $F^{-1}(u) \le x$ ancak ve ancak $u \le F(x)$ ise.
2. $U_i \le F(x)$ olan indisleri sayın. $F(x)$ değerleri $[0, 1]$ içindedir, bu yüzden $x$ üzerindeki supremum, tüm $u$ üzerindeki supremumdan büyük olamaz.
3. $(F_n)$ dizisinin dağılımı, $F$'den alınan her b.a.d. dizi için aynıdır. $D_n \to 0$ olayı yalnızca $(X_i)$ dizisine bağlıdır, bu yüzden olasılığı yalnızca dizinin ortak dağılımına bağlıdır.
:::

::: hint exr:desc-dkw-consequences
1. $\sum_n 2 e^{-2n\varepsilon^2}$ bir geometrik seridir. Birinci lemma, $D_n > \varepsilon$ olayının hemen hemen kesin olarak yalnızca sonlu sayıda gerçekleştiğini verir. $m = 1, 2, \ldots$ için $\varepsilon = \frac1m$ alın.
2. $\mathbb{E}[D_n] = \int_0^\infty \mathbb{P}(D_n > t) \, dt \le \int_0^\infty 2 e^{-2nt^2} \, dt$ ve $\int_0^\infty e^{-at^2} \, dt = \frac12 \sqrt{\frac{\pi}{a}}$.
3. Sınırda $\varepsilon = \frac{t}{\sqrt n}$ koyun.
:::
