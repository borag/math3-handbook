---
title: Çözümler
source: content/P1-probability/12-markov/solutions.md
source_hash: "c501ed59"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:markov-property
1. $P(2, 3) P(3, 2) P(2, 1) = \frac12 \cdot \frac13 \cdot \frac12 = \frac{1}{12}$.
2. İki güneşli gün daha ve ardından güneşli olmayan bir gün: $0.7 \cdot 0.7 \cdot 0.3 = 0.147$.
3. Durumlar 0, 1, 2'dir. Satırlar $P(0, 1) = 1$; $P(1, 0) = P(1, 2) = \frac12$; $P(2, 1) = 1$ biçimindedir. Diğer bütün elemanlar 0'dır.
:::

::: answer chk:markov-n-step
1. $P^2(1, j) = \sum_k P(1, k) P(k, j) = P(2, j)$, çünkü $P(1, 2) = 1$. Böylece satır $\left(\frac12, 0, \frac12\right)$ olur.
2. $P^2(2, 0) = 0.2 \cdot 0.7 + 0.3 \cdot 0.3 + 0.5 \cdot 0.2 = 0.14 + 0.09 + 0.10 = 0.33$.
3. $m = n$ için @eq:markov-ck ile $P^{2n}(i, i) = \sum_k P^n(i, k) P^n(k, i)$ olur. Bütün terimler negatif değildir, bu yüzden toplam, $k = j$ terimine eşit ya da ondan büyüktür.
:::

::: answer chk:markov-classes
1. $0 < p < 1$ için sınıflar $\{0\}$, $\{1, 2, 3\}$ ve $\{4\}$'tür. $\{0\}$ ve $\{4\}$ sınıfları kapalıdır; $\{1, 2, 3\}$ kapalı değildir, çünkü zincir 1'den 0'a gider.
2. $1 \to 2 \to 3 \to 1$ yürüyüşü bütün durumların haberleştiğini gösterir, bu yüzden zincir indirgenemezdir. $P(3, 3) = \frac13 > 0$ olduğundan $d(3) = 1$ olur ve @prop:markov-period-class ile bütün durumların periyodu 1'dir.
3. 5 köşeli döngü, uzunluğu tek sayı olan bir döngüdür, bu yüzden iki parçalı değildir ve @ex:markov-graph-period gereğince periyot 1'dir. 6 köşeli döngü iki parçalıdır ve periyot 2'dir.
:::

::: answer chk:markov-hitting
1. Denklemler $r_1 = \frac12 r_2 + \frac12$, $r_2 = \frac12 r_1 + \frac12 r_3$, $r_3 = \frac12 r_2$ biçimindedir. Ortadaki denklem, $r_0 = 1$ ve $r_4 = 0$ ile $r_1, r_2, r_3$ sayılarının bir aritmetik dizi olduğunu söyler, bu yüzden $r_1 = \frac34$ olur. Uzunluk için $k_1 = 1 + \frac12 k_2$, $k_3 = 1 + \frac12 k_2$ ve $k_2 = 1 + \frac12 (k_1 + k_3) = 2 + \frac12 k_2$ olur, yani $k_2 = 4$.
2. Durum, son atışlardaki kesintisiz tura sayısı olsun. O zaman $k_0 = 1 + \frac12 k_1 + \frac12 k_0$, $k_1 = 1 + \frac12 k_2 + \frac12 k_0$, $k_2 = 1 + \frac12 k_0$ ve $k_3 = 0$ olur. Çözüm $k_0 = 14$'tür.
3. $A = \{\text{güneşli}\}$ olsun. O zaman $k_C = 1 + 0.4 k_C + 0.3 k_R$ ve $k_R = 1 + 0.3 k_C + 0.5 k_R$ olur. İkincisi $k_R = 2 + 0.6 k_C$ verir, sonra birincisi $0.42 k_C = 1.6$ verir, yani $k_C = \frac{80}{21} \approx 3.81$ gündür. Kontrol olarak, güneşliye ortalama dönüş süresi $1 + 0.2 k_C + 0.1 k_R = 1 + \frac{16}{21} + \frac{9}{21} = \frac{46}{21}$'dir ve @eq:markov-kac de bunu söyler.
:::

::: answer chk:markov-recurrence
1. $P^{2n}(0, 0) = a_n$ olur ve @lem:markov-central-binomial lemmasındaki üst sınır iddiayı verir. $P^4(0, 0) = \binom42 2^{-4} = \frac{6}{16} = \frac38$, bu da $\frac{1}{\sqrt5} \approx 0.447$'nin altındadır.
2. 0 ve 3 durumları yutucudur, bu yüzden kalıcıdır. 1 ve 2 durumları kapalı olmayan bir sınıf oluşturur, bu yüzden geçicidir.
3. @prop:markov-returns-geometric ile ortalama dönüş sayısı $\frac{3/4}{1/4} = 3$'tür. @thm:recurrence-criterion ile $\sum_{n \ge 0} P^n(i, i) = \frac{1}{1 - 3/4} = 4$ olur: 0 anındaki ziyaret ve 3 dönüş.
:::

::: answer chk:markov-stationary
1. Denklemler $\pi_1 = \frac12 \pi_2 + \frac13 \pi_3$, $\pi_2 = \pi_1 + \frac13 \pi_3$, $\pi_3 = \frac12 \pi_2 + \frac13 \pi_3$ biçimindedir. Sonuncusu $\pi_3 = \frac34 \pi_2$ verir, birincisi de $\pi_1 = \frac34 \pi_2$ verir. Böylece $\pi = \frac{1}{10}(3, 4, 3)$ olur ve 1'e ortalama dönüş süresi $\frac{10}{3}$'tür.
2. $\pi = \left(\frac{b}{a + b}, \frac{a}{a + b}\right)$. Kontrol: $\pi(0) a = \pi(1) b$, yani iki durum arasındaki akışlar dengelenir.
3. $\pi(1) = \frac38$, bu yüzden ortalama dönüş süresi $\frac83$'tür.
:::

::: answer chk:markov-convergence
1. $\frac12 (0.3 + 0 + 0.3) = 0.3$, ilk durum olan $\{1\}$ olayıyla elde edilir.
2. $\frac12 \sum_j |P(0, j) - \pi(j)|$. İlk durum için $0.7 - \frac{21}{46} = \frac{11.2}{46}$ olur ve $P(0, j) > \pi(j)$ olan tek durum odur. @prop:markov-tv-formula ile uzaklık $\frac{11.2}{46} \approx 0.2435$'tir.
3. 6 köşeli döngü iki parçalıdır. Köşelerini siyah ve beyaz renkle boyayın; komşuların renkleri farklıdır. Her adım iki kopyanın da rengini değiştirir, bu yüzden iki kopya her zaman farklı renktedir ve asla aynı köşede olmaz.
:::

::: answer chk:markov-ergodic
1. Her köşenin derecesi 2'dir, bu yüzden durağan dağılım düzgündür, her köşede $\frac17$, ve ortalama dönüş süresi 7'dir.
2. $P(3, 1) = \frac13 > 0$ ama $P(1, 3) = 0$. Ayrıntılı denge $\pi(3) \cdot \frac13 = \pi(1) \cdot 0$ gerektirirdi, yani $\pi(3) = 0$ olurdu. Oysa durağan dağılım $\frac{1}{10}(3, 4, 3)$'tür ve $\pi(3) > 0$'dır, üstelik tek durağan dağılım odur.
3. Her karenin derecesi 14'tür, bu yüzden durağan dağılım düzgündür ve ortalama dönüş süresi 64 hamledir.
:::

## Alıştırmalar

::: solution exr:markov-weather-paths
1. $P(S, C) P(C, C) P(C, R) = 0.2 \cdot 0.4 \cdot 0.3 = 0.024$.
2. $P^3(0, 2) = 0.57 \cdot 0.1 + 0.25 \cdot 0.3 + 0.18 \cdot 0.5 = 0.057 + 0.075 + 0.09 = 0.222$.
3. Yalnızca güneşli ve bulutlu durumlarını tutun. $(1, 0)$ ile başlayın ve satırların bu durumlara kısıtlanmış hâliyle çarpın: $(0.7, 0.2)$, sonra $(0.7 \cdot 0.7 + 0.2 \cdot 0.3, \ 0.7 \cdot 0.2 + 0.2 \cdot 0.4) = (0.55, 0.22)$, sonra $(0.451, 0.198)$. Olasılık $0.451 + 0.198 = 0.649$'dur.
:::

::: solution exr:markov-two-state
1. $n = 0$ için formül 1 verir. @eq:markov-n-step ile $P^{n+1}(0, 0) = P^n(0, 0)(1 - a) + (1 - P^n(0, 0)) b = b + (1 - a - b) P^n(0, 0)$ olur. $n$ için formülü sağ tarafa koyun: $b + (1 - a - b)\frac{b}{a + b} = \frac{b}{a + b}$ ve ikinci terim bir $1 - a - b$ çarpanı kazanır.
2. Durağan dağılım $\left(\frac{b}{a + b}, \frac{a}{a + b}\right)$'dir. $|1 - a - b| < 1$ olduğundan $P^n(0, 0) \to \frac{b}{a + b} = \pi(0)$ olur, hızı $|1 - a - b|^n$'dir.
3. $a = b = 1$ için zincir 0 ile 1 arasında gidip gelir. Formül yine geçerlidir ve $P^n(0, 0) = \frac12 (1 + (-1)^n)$ verir, bunun limiti yoktur: zincirin periyodu 2'dir.
:::

::: solution exr:markov-doubly-stochastic
Düzgün dağılım $u(i) = \frac{1}{|S|}$ için $\sum_i u(i) P(i, j) = \frac{1}{|S|} \sum_i P(i, j) = \frac{1}{|S|}$ olur, çünkü $j$ sütununun toplamı 1'dir. Deste için, $q(\rho)$ karıştırmanın $\rho$ permütasyonunu uygulama olasılığı olsun. $\sigma$ sıralamasından $\tau$ sıralamasına gitme olasılığı, $\sigma$'yı $\tau$'ya götüren tek $\rho$ permütasyonu için $q(\rho)$'dur. Sabit bir $\tau$ için her $\rho$ tam olarak bir $\sigma$'dan gelir, bu yüzden $\tau$ sütununun toplamı $\sum_\rho q(\rho) = 1$ olur. Matris çift stokastiktir ve düzgün dağılım durağandır.
:::

::: solution exr:markov-classes-find
$1 \to 2 \to 1$ ve $3 \to 4 \to 5 \to 3$ yürüyüşleri $\{1, 2\}$ ve $\{3, 4, 5\}$ sınıflarını verir ve 6 yutucudur. Diğer durumlardan 1'e ya da 2'ye giren ok yoktur ve 6'dan çıkan ok yoktur. Kapalı sınıf $\{6\}$'dır. $\{1, 2\}$ sınıfı kapalı değildir ($2 \to 3$) ve $\{3, 4, 5\}$ kapalı değildir ($5 \to 6$). 1 ve 2 durumlarının periyodu 2'dir. 3, 4 ya da 5'e dönüş $3 \to 4 \to 5 \to 3$ döngüsünden geçer, bu yüzden bu durumların periyodu 3'tür.
:::

::: solution exr:markov-roulette
Burada $\rho = \frac{19}{18}$'dir. İflas olasılığı $\frac{\rho^{10} - \rho^{20}}{1 - \rho^{20}} \approx 0.632$'dir ve ortalama bahis sayısı $\frac{10}{q - p} - \frac{20}{q - p} \cdot \frac{1 - \rho^{10}}{1 - \rho^{20}} \approx 97.7$'dir, burada $q - p = \frac{1}{37}$. Adil bir oyunda iflas olasılığı $\frac12$ ve ortalama $10 \cdot 10 = 100$ bahistir. Bahis başına $\frac{1}{37}$'lik küçük üstünlük iflas olasılığını $0.13$ artırır.
:::

::: solution exr:markov-function
$Y_0 = a$ ve $Y_1 = a$ verilmişse zincir $X_0 = 1$ ve $X_1 = 2$ durumlarındaydı, çünkü $2 \to 3$ geçişi $Y_1 = b$ yapardı. O zaman $X_2 = 3$ ve $Y_2 = b$ olur. Yani $\mathbb{P}(Y_2 = a \mid Y_1 = a, Y_0 = a) = 0$. $Y_0 = b$ ve $Y_1 = a$ verilmişse zincir $X_0 = 3$, $X_1 = 1$ durumlarındaydı, dolayısıyla $X_2 = 2$ ve $Y_2 = a$ olur: koşullu olasılık 1'dir. İki koşulun da olasılığı pozitiftir, $\frac13$. Geçmiş verildiğinde $Y_2$'nin dağılımı yalnızca $Y_1$'e değil daha fazlasına bağlıdır, bu yüzden $(Y_n)$ bir Markov zinciri değildir. $a$ durumu, zincirin 1'de mi 2'de mi olduğunu gizler.
:::

::: solution exr:markov-patterns
1. Durum 0 (ilerleme yok) ya da 1 (son atış turaydı) olsun. 0'dayken gelen bir tura 1'e götürür. 1'deyken gelen bir tura durumu 1'de tutar, bir yazı ise beklemeyi bitirir. Böylece $k_0 = 1 + \frac12 k_1 + \frac12 k_0$ ve $k_1 = 1 + \frac12 k_1$ olur. Sonra $k_1 = 2$ ve $k_0 = 2 + k_1 = 4$ bulunur.
2. @chk:markov-hitting içindeki denklemler $k_0 = 2 + k_1$, $k_1 = \frac32 + \frac34 k_0$ verir, yani $k_0 = \frac72 + \frac34 k_0$ ve $k_0 = 14$ olur.
3. Her örüntü, verilen bir atış çiftinde $\frac14$ olasılıkla görülür, bu yüzden uzun vadede her biri ortalama olarak 4 çiftte bir görülür. TT görülmeleri üst üste binebilir: TTT atışları bunlardan ikisini içerir. Yani TT öbekler hâlinde gelir ve öbekler arasındaki boşluklar ortalama olarak 4'ten uzundur. TY görülmeleri üst üste binemez. Zincirde, 1 durumunda TY'nin başarısızlığı bir turadır ve bu yürüyüşü 1'de tutar. TT'nin 1 durumundaki başarısızlığı ise bir yazıdır ve onu 0'a geri gönderir.
:::

::: solution exr:markov-reflecting-walk
@thm:first-step-analysis ile $k_N = 0$, $k_0 = 1 + k_1$ ve $0 < i < N$ için $k_i = 1 + \frac12 (k_{i-1} + k_{i+1})$ olur. $N^2 - i^2$ dizisi bunları sağlar: $1 + \frac12 (2N^2 - (i - 1)^2 - (i + 1)^2) = 1 + N^2 - i^2 - 1$ ve $1 + N^2 - 1 = N^2$. Denklemler çözümü belirler: $k_0$ ve ilk denklem $k_1$'i verir, ortadaki denklemler de her $k_{i+1}$'i $k_i$ ve $k_{i-1}$'den verir. Böylece $k_N$, $k_0$'ın doğrusal bir fonksiyonudur ve $k_N = 0$ koşulu $k_0$'ı belirler. Çözüm sonludur, bu yüzden en küçük çözümdür ve $k_i = N^2 - i^2$ olur.
:::

::: solution exr:markov-period-gcd
Dönüş süreleri, $a, b \ge 0$ ve $a + b \ge 1$ olmak üzere $3a + 5b$ toplamlarıdır. 3 ile 5'in en büyük ortak böleni 1'dir, bu yüzden periyot 1'dir. Küme $R(i) = \{3, 5, 6, 8, 9, 10, 11, \dots\}$ biçimindedir: 1, 2, 4 ve 7 sayıları eksiktir ve $8 = 3 + 5$, $9 = 3 \cdot 3$, $10 = 2 \cdot 5$ üç ardışık üye verir, bu yüzden her $n \ge 8$ bir üyedir. En küçük $N$ 8'dir. @exr:markov-large-returns alıştırmasındaki yöntemde $1 = 2 \cdot 3 - 5$ eşitliği $p = 6$ ve $q = 5$ verir ve $q^2 = 25$ sınırı 8'den çok daha büyüktür. Aralarında asal iki sayı $a$ ve $b$ için kesin değer olan $ab - a - b + 1$, Sylvester'in bir teoremidir.
:::

::: solution exr:markov-biased-walk
1. $2n$ adımda bir dönüşte $n$ adım yukarı ve $n$ adım aşağı vardır, bu yüzden $P^{2n}(0, 0) = \binom{2n}{n} p^n q^n$ olur. $\binom{2n}{n} \le 2^{2n}$ olduğundan bu en fazla $(4pq)^n$'dir. Ayrıca $1 - 4pq = (p + q)^2 - 4pq = (p - q)^2 > 0$.
2. $\sum_n (4pq)^n$ serisi yakınsar, bu yüzden $\sum_n P^n(0, 0) < \infty$ olur ve 0 geçicidir. Yürüyüş indirgenemezdir, bu yüzden bütün durumlar geçicidir.
3. $X_n$, ortalaması $p - q \ne 0$ olan bağımsız adımların toplamıdır. Güçlü yasa gereğince 1 olasılıkla $\frac{X_n}{n} \to p - q$ olur, bu yüzden $|X_n| \to \infty$ olur ve yürüyüş 0'ı yalnızca sonlu kez ziyaret eder.
:::

::: solution exr:markov-king
Şahın yürüyüşü bir çizge üzerindeki rastgele yürüyüştür, bu yüzden @ex:markov-graph-walk ile $\pi(u) = \frac{\deg u}{2|E|}$ olur. Tahtada derecesi 3 olan 4 köşe karesi, derecesi 5 olan 24 kenar karesi ve derecesi 8 olan 36 iç kare vardır. Dereceler toplamı $12 + 120 + 288 = 420$'dir. Bir köşe karesinin $\pi = \frac{3}{420} = \frac{1}{140}$ olur, bu yüzden @eq:markov-kac ile ortalama dönüş süresi 140 hamledir.
:::

::: solution exr:markov-restart
$A$ olayı, $B$ yolları kümesindeki her yol için bir tane olmak üzere, $i_m = i$ olan $\{X_0 = i_0, \dots, X_m = i_m\}$ olaylarının ayrık birleşimidir. @eq:markov-path eşitliğini bu yollar üzerinden toplayın:
$$ \mathbb{P}(A \cap \{X_{m+1} = j_1, \dots, X_{m+n} = j_n\}) = \sum_{(i_0, \dots, i_m) \in B} \mu(i_0) P(i_0, i_1) \cdots P(i_{m-1}, i) \cdot P(i, j_1) P(j_1, j_2) \cdots P(j_{n-1}, j_n) . $$
İlk çarpanların toplamı $\mathbb{P}(A)$'dır ve son çarpanlar yola bağlı değildir. Böylece sol taraf $\mathbb{P}(A) \, P(i, j_1) \cdots P(j_{n-1}, j_n)$ olur. $\mathbb{P}(A)$'ya bölün ve $i$'den başlayan zincir için @eq:markov-path eşitliğini kullanın.
:::

::: solution exr:markov-large-returns
@def:period sonrasındaki açıklamaya göre, $A$'nın $a_1, \dots, a_r$ gibi sonlu sayıda elemanının en büyük ortak böleni 1'dir. Önce, $r$ üzerinden tümevarımla, $c_1 a_1 + \dots + c_r a_r = 1$ olacak şekilde $c_1, \dots, c_r$ tam sayılarını buluruz. $r = 1$ için $a_1 = 1$ ve $c_1 = 1$'dir. $r \ge 2$ için $g$, $a_1, \dots, a_{r-1}$ sayılarının en büyük ortak böleni olsun. Tümevarımla $g$, $a_1, \dots, a_{r-1}$ sayılarının bir tam sayı bileşimidir. $g$ ile $a_r$'nin her ortak böleni $a_1, \dots, a_r$ sayılarının hepsini böler, bu yüzden $\gcd(g, a_r) = 1$ olur ve @thm:bezout $x g + y a_r = 1$ verir. $g$ için bileşimi bu denkleme koyun.

Şimdi $p$, $c_k > 0$ olan $c_k a_k$ terimlerinin toplamı olsun ve $q$, $c_k < 0$ olan terimlerin toplamının eksilisi olsun. O zaman $p - q = 1$ olur ve $A$ toplamaya göre kapalı olduğundan $p \in A$'dır. $q = 0$ ise $p = 1 \in A$ olur ve her $n \ge 1$ birlerin toplamıdır, bu yüzden $N = 1$ işe yarar. Aksi hâlde $q \in A$ da olur. $N = q^2$ ve $n \ge N$ olsun. Bölün: $0 \le b < q$ olmak üzere $n = aq + b$, bu yüzden $a \ge q > b$. O zaman şu eşitlik vardır:
$$ n = aq + b(p - q) = (a - b) q + b p , $$
bu da $a - b \ge 1$ tane $q$ ile $b \ge 0$ tane $p$'nin toplamıdır. Yani $n \in A$.
:::

::: solution exr:markov-mean-time-eq
Kuyruk formülü (@prop:tail-formula) ile $k_i = \sum_{m \ge 1} \mathbb{P}_i(H_A \ge m)$ olur; bu, $H_A$ değeri $\infty$ olabildiğinde de geçerlidir, iki taraf da $\infty$ olur. $i \notin A$ için $\mathbb{P}_i(H_A \ge 1) = 1$ olur ve birinci adım argümanı $\mathbb{P}_i(H_A \ge m + 1) = \sum_j P(i, j) \mathbb{P}_j(H_A \ge m)$ verir. $j \in A$ ve $m \ge 1$ için son çarpan 0'dır, bu yüzden yalnızca $j \notin A$ olanlar sayılır. $m \ge 1$ üzerinden toplayın:
$$ k_i = 1 + \sum_{m \ge 1} \sum_{j \notin A} P(i, j) \, \mathbb{P}_j(H_A \ge m) = 1 + \sum_{j \notin A} P(i, j) \, k_j . $$
Bütün terimler negatif değildir, bu yüzden toplamların sırası değişebilir. En küçüklük için, değerleri $[0, \infty]$ içinde olan $(x_i)$ dizisi @eq:markov-time-eq eşitliğini sağlasın. 1. maddenin ispatındaki tümevarımın aynısı, her $n$ için $x_i \ge \sum_{m=1}^{n} \mathbb{P}_i(H_A \ge m)$ olduğunu gösterir: $i \notin A$ için
$$ x_i = 1 + \sum_{j \notin A} P(i, j) \, x_j \ge 1 + \sum_{j \notin A} P(i, j) \sum_{m=1}^{n} \mathbb{P}_j(H_A \ge m) = \sum_{m=1}^{n+1} \mathbb{P}_i(H_A \ge m) . $$
$n \to \infty$ alın.
:::

::: solution exr:markov-central-binomial
$\binom{2n}{n} = \binom{2n-2}{n-1} \frac{(2n)(2n-1)}{n^2}$ eşitliğinden $a_n = a_{n-1} \frac{2n - 1}{2n}$ elde ederiz ve $a_1 = \frac12$'dir. Yani $a_n = \prod_{k=1}^{n} \frac{2k - 1}{2k}$. Üst sınır için, $(2k - 1)^2 \le (2k - 1)(2k + 1)$ eşitsizliği $\left(\frac{2k - 1}{2k}\right)^2 \le \frac{2k - 1}{2k + 1}$ verir ve bu kesirlerin $k = 1, \dots, n$ üzerinden çarpımı teleskopik olarak $\frac{1}{2n + 1}$ olur. Alt sınır için, $(2k - 1)^2 \ge (2k - 2) \cdot 2k$ eşitsizliği $k \ge 2$ için $\left(\frac{2k - 1}{2k}\right)^2 \ge \frac{k - 1}{k}$ verir ve şu eşitsizlik elde edilir:
$$ a_n^2 = \frac14 \prod_{k=2}^{n} \left(\frac{2k - 1}{2k}\right)^2 \ge \frac14 \prod_{k=2}^{n} \frac{k - 1}{k} = \frac{1}{4n} . $$
:::

::: solution exr:markov-geometric-tail
Her $i$ için $P^{m_i}(i, k) > 0$ olacak şekilde $m_i$ seçin. $m$, $m_i$ sayılarının en büyüğü olsun, en az 1, ve $\varepsilon$ en küçük $P^{m_i}(i, k)$ olsun. O zaman her $i$ için $\mathbb{P}_i(H_k \le m) \ge \mathbb{P}_i(X_{m_i} = k) \ge \varepsilon$ olur. Şimdi $t$ üzerinden tümevarım yapın. $\{H_k > tm\}$ olayı, $A_l = \{H_k > tm, X_{tm} = l\}$ olaylarının ayrık birleşimidir ve her $A_l$ yalnızca $X_0, \dots, X_{tm}$ değerlerine bağlıdır. $A_l$ verildiğinde zincir @prop:markov-restart ile $l$'den yeniden başlar ve $m$ adım daha $k$'dan kaçınma olasılığı en fazla $1 - \varepsilon$'dur. Böylece şu eşitsizlik vardır:
$$ \mathbb{P}_i(H_k > (t + 1) m) \le \sum_l \mathbb{P}_i(A_l) (1 - \varepsilon) = \mathbb{P}_i(H_k > tm) (1 - \varepsilon) . $$
Kuyruk formülü ile $\mathbb{E}_i[H_k] = \sum_{s \ge 0} \mathbb{P}_i(H_k > s)$ olur. $s$ değerlerini $m$'lik bloklar hâlinde toplayın: $tm \le s < (t + 1) m$ bloğu en fazla $m (1 - \varepsilon)^t$ ekler ve geometrik seri (@prop:ser-geometric) $\frac{m}{\varepsilon}$ sınırını verir. Son olarak, birinci adım analiziyle $\mathbb{E}_k[T_k] = 1 + \sum_j P(k, j) \mathbb{E}_j[H_k] \le 1 + \frac{m}{\varepsilon}$ olur.
:::

::: solution exr:markov-tv-formula
$B$ bir olay olsun. $B$'nin $B^*$ dışındaki noktalarında $\mu(i) - \nu(i) \le 0$ olur ve $B^*$'ın $B$ dışındaki noktalarında $\mu(i) - \nu(i) > 0$ olur. Böylece şu eşitsizlikler vardır:
$$ \mu(B) - \nu(B) \le \sum_{i \in B \cap B^*} (\mu(i) - \nu(i)) \le \sum_{i \in B^*} (\mu(i) - \nu(i)) = \mu(B^*) - \nu(B^*) . $$
$\mu$ ile $\nu$'nün rolleri değiştirilmiş aynı argüman, $B^*$'ın tümleyeni $C$ için $\nu(B) - \mu(B) \le \nu(C) - \mu(C)$ verir. İki dağılımın da toplam kütlesi 1'dir, bu yüzden $\nu(C) - \mu(C) = \mu(B^*) - \nu(B^*)$ olur. Bu, ilk eşitliği ispatlar ve $B^*$ olayı maksimuma ulaşır. İkincisi için, $\sum_i |\mu(i) - \nu(i)|$ toplamı, $B^*$ üzerindeki $\mu(i) - \nu(i)$ toplamı ile $C$ üzerindeki $\nu(i) - \mu(i)$ toplamının toplamıdır ve bu iki toplam eşittir.
:::

::: solution exr:markov-lean
`rowStochastic ℝ n` kümesi bir alt monoiddir, bu yüzden çarpımlar ve kuvvetler altında kapalıdır. Alt monoidler için genel `mul_mem` ve `pow_mem` lemmaları işi görür:

```lean
open Matrix

example {n : Type*} [Fintype n] [DecidableEq n] (P Q : Matrix n n ℝ)
    (hP : P ∈ rowStochastic ℝ n) (hQ : Q ∈ rowStochastic ℝ n) :
    P * Q ∈ rowStochastic ℝ n :=
  mul_mem hP hQ

example {n : Type*} [Fintype n] [DecidableEq n] (P : Matrix n n ℝ)
    (hP : P ∈ rowStochastic ℝ n) (k : ℕ) :
    P ^ k ∈ rowStochastic ℝ n :=
  pow_mem hP k
```

İkinci örnek, @eq:markov-n-step sonrasında gösterildiği gibi $P^k$ matrisinin bir geçiş matrisi olduğunu söyler. Mathlib bunu $k$ üzerinden tümevarımla ispatlar: $P^0$ birim matristir ve satır stokastiktir, $P^{k+1} = P^k P$ ise iki satır stokastik matrisin çarpımıdır, bu da birinci örnektir. Birinci örneğin ispatı, @eq:markov-n-step sonrasındaki $\sum_j \sum_l P(i, l) Q(l, j) = \sum_l P(i, l) = 1$ hesabıdır.
:::

::: solution exr:markov-pagerank-compute
Go paketinin `TestPageRankDamping` testi şu sonuçları verir.

| $d$ | adım | 0'dan 5'e kadar olan sayfaların PageRank değeri |
| --- | --- | ------ |
| $0.5$ | 25 | $0.2389, 0.1532, 0.2502, 0.1220, 0.1138, 0.1220$ |
| $0.85$ | 52 | $0.3347, 0.1747, 0.3381, 0.0526, 0.0473, 0.0526$ |
| $0.99$ | 73 | $0.3949, 0.1978, 0.3951, 0.0042, 0.0038, 0.0042$ |

3, 4 ve 5 numaralı sayfalar, 0, 1 ve 2 numaralı sayfalardan bağlantı almaz. Gezgin onlara yalnızca bir sıçramayla ulaşır ve sonra çok geçmeden bağlantıları izleyerek 0 ve 2'ye geri döner. $d$ büyüdükçe sıçramalar seyrekleşir ve bu sayfaların payı $0.358$'den $0.012$'ye düşer. Adım sayısı $d$ ile artar ama @exr:markov-pagerank-rate ile verilen $d^n$ sınırının düşündürdüğünden daha yavaş artar: bu web için $G$'nin ikinci en büyük özdeğerinin modülü yaklaşık $0.71 d$'dir.
:::

::: solution exr:markov-return-compute
`TestReturnFraction` testinin tohumlarıyla oranlar $d = 1, 2, 3$ için $0.9919$, $0.7351$ ve $0.3388$'dir. Başka tohumlar yaklaşık $0.01$ içinde başka değerler verir. $d = 3$ için oran $0.3405$'e yakındır: uzayda geri dönen bir yürüyüş genellikle erken döner ve $10^4$ adımdan sonra ilk dönüş olasılığı küçüktür. $d = 2$ için oran 1'in çok altındadır, çünkü $n$ anına kadar hiç dönmeme olasılığı yalnızca $\frac{\pi}{\ln n}$ gibi azalır. $d = 1$ için, $2m$ adımlık bir yürüyüşün hiç dönmeme olasılığı $a_m$'dir (yöntem için @exr:markov-biased-walk alıştırmasına bakın). $m = 5000$ ile $a_{5000} \approx \frac{1}{\sqrt{5000 \pi}} \approx 0.0080$ olur ve simülasyon $1 - 0.9919 = 0.0081$ verir.
:::

::: solution exr:markov-excursions
$r$ üzerinden tümevarım. $r = 1$ için iddia $\mathbb{P}_k(\tau_1 = l_1) = \mathbb{P}_k(T_k = l_1)$ eşitliğidir ve bu tanımdır. $m = l_1 + \dots + l_r$ olsun ve $A$ olayı $\{L_1 = l_1, \dots, L_r = l_r\}$ olsun. Bu olay yalnızca $X_0, \dots, X_m$ değerlerine bağlıdır ve $A \subset \{X_m = k\}$'dır. $\mathbb{P}_k(A) > 0$ ise @prop:markov-restart ile $m$ anından sonraki zincir $k$'dan başlayan zincirdir, bu yüzden $\mathbb{P}_k(L_{r+1} = l \mid A) = \mathbb{P}_k(T_k = l)$ olur. $\mathbb{P}_k(A)$ ile çarpın ve tümevarım hipotezini kullanın. $\mathbb{P}_k(A) = 0$ ise $r + 1$ için iddianın iki tarafı da 0'dır.
:::

::: solution exr:markov-coupling-glue
1. $Z_0 = Y_0$, çünkü $T = 0$ olması $X_0 = Y_0$ demektir, bu yüzden $Z_0 \sim \nu$. İkilinin $n$ anına kadar olan sabit bir $h$ geçmişini alın. Bu geçmiş $T \le n$ olup olmadığını belirler. $T \le n$ ise $Z_n = X_n$ ve $Z_{n+1} = X_{n+1}$ olur ve $h$ verildiğinde bunun dağılımı $P(X_n, \cdot)$'dir. $T > n$ ise $Z_n = Y_n$ ve $Z_{n+1} = Y_{n+1}$ olur: $T = n + 1$ ise zaten $X_{n+1} = Y_{n+1}$'dir. $h$ verildiğinde $Y_{n+1}$'in dağılımı $P(Y_n, \cdot)$'dir. Yani her iki durumda da $\mathbb{P}(Z_{n+1} = z \mid h) = P(Z_n, z)$ olur. $Z$ için $z_0, \dots, z_n$ yolunu veren geçmişler üzerinden toplayın: $\mathbb{P}(Z_0 = z_0, \dots, Z_{n+1} = z_{n+1}) = \mathbb{P}(Z_0 = z_0, \dots, Z_n = z_n) P(z_n, z_{n+1})$. Tümevarımla bu @eq:markov-path eşitliğidir ve @prop:markov-path ile $Z$, $\nu$'dan başlayan bir zincirdir.
2. $(X_n, Z_n)$ ikilisi $\mu P^n$ ve $\nu P^n$ için bir bağlaşımdır ve $X_n \ne Z_n$ olması yalnızca $n < T$ ise mümkündür. @lem:coupling-inequality ile $d_{TV}(\mu P^n, \nu P^n) \le \mathbb{P}(T > n)$ olur.
:::

::: solution exr:markov-pagerank-rate
1. Her $\mu$ dağılımı için $\mu U(j) = \sum_i \mu(i) \frac1m = \frac1m$ olur. Yani $\mu U = \nu U$ ve $\mu G - \nu G = (1 - d)(\mu U - \nu U) + d (\mu - \nu) Q = d (\mu - \nu) Q$. Bağlantısı olmayan sayfaların $G$ satırları düzgündür ve $Q$'nun düzgün bir satırıyla bu biçime uyar.
2. Üçgen eşitsizliği ve $Q$'nun satır toplamları ile $\sum_j \left|\sum_i (\mu(i) - \nu(i)) Q(i, j)\right| \le \sum_j \sum_i |\mu(i) - \nu(i)| Q(i, j) = \sum_i |\mu(i) - \nu(i)|$ olur.
3. 1\. ve 2. maddeler gereğince $\sum_j |\mu G(j) - \nu G(j)| \le d \sum_i |\mu(i) - \nu(i)|$ olur. Bunu $\nu = \pi$, $\pi G = \pi$ için $n$ kez uygulayın: $d_{TV}(\mu G^n, \pi) \le d^n \, d_{TV}(\mu, \pi) \le d^n$.
:::

::: solution exr:markov-tree-reversible
Bir $r$ kökü seçin ve $\pi(r) = 1$ alın. $v \ne r$ köşesi için $u$, $r$'den $v$'ye giden tek yolda $v$'den önceki köşe olsun ve $\pi(v) = \pi(u) \frac{P(u, v)}{P(v, u)}$ alın, bu pozitiftir. O zaman kurulum gereğince @eq:markov-detailed-balance ağacın her ayrıtı için geçerlidir. Ayrıt olmayan $i \ne j$ çifti için $P(i, j) = P(j, i) = 0$ olur ve iki taraf da 0'dır. $i = j$ için iki taraf eşittir. Bir dağılım elde etmek için $\sum_v \pi(v)$'ye bölün. Bu dağılım ayrıntılı dengeyi sağlar, bu yüzden zincir tersinirdir. Kumarbazın iflası zinciri ve Ehrenfest zinciri buna örnektir: çizgeleri bir yoldur ve yol bir ağaçtır.
:::

::: solution exr:markov-polya-three
1. $(i - 1, j + 1, k)$ terimi bölü $(i, j, k)$ terimi $\frac{i}{j + 1}$'dir ve bu, $i \ge j + 2$ ise 1'den büyüktür. Yani en büyük terimin üç sayısı birbirinden en fazla 1 farklıdır.
2. Önce $n = 3m$ alın. Stirling formülü ile $\frac{(3m)!}{(m!)^3} 3^{-3m} \sim \frac{\sqrt{2\pi \cdot 3m}}{(2\pi m)^{3/2}} = \frac{\sqrt3}{2\pi m}$ olur, bu yüzden $n = 3m$ boyunca $n Q_n \to \frac{3\sqrt3}{2\pi}$. $n = 3m + 1$ için en büyük terim $(m + 1, m, m)$ noktasındadır ve $3m$ terimi çarpı $\frac{3m + 1}{3(m + 1)}$'dir. $n = 3m + 2$ için $(m + 1, m + 1, m)$ noktasındadır ve $3m$ terimi çarpı $\frac{(3m + 1)(3m + 2)}{9 (m + 1)^2}$'dir. İki çarpan da 1'e yakınsar. Böylece $n Q_n$, $n$'nin 3'e göre her sınıfı boyunca yakınsar ve sınırlıdır: $Q_n \le \frac{c}{n}$.
3. $P^{2n}(0, 0) \le a_n Q_n \le \frac{1}{\sqrt{2n + 1}} \cdot \frac{c}{n} \le \frac{c}{n^{3/2}}$ olur ve $\sum n^{-3/2}$ yakınsar (@prop:p-series).
4. $\mathbb{Z}^4$ üzerinde $P^{2n}(0, 0) = \sum_{i+j+k+l=n} \frac{(2n)!}{(i! j! k! l!)^2} 8^{-2n} = a_n \sum \left(\frac{n!}{i! j! k! l!} 4^{-n}\right)^2$ olur. Dört kutu dağılımının en büyük terimi aynı argümanla $n^{-3/2}$ mertebesindedir, bu yüzden $P^{2n}(0, 0) \le c \, n^{-2}$ olur ve seri yakınsar.
:::
