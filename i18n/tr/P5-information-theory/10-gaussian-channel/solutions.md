---
title: Çözümler
source: content/P5-information-theory/10-gaussian-channel/solutions.md
source_hash: "4954da36"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gchn-opening
1. $\frac12 \log 16 = 2$ bit.
2. Bitleri, noktadan sonraki ikili basamaklar olarak alın. Gürültü olmadan alıcı hepsini okur. Demek ki sınır gürültüden gelir.
3. Hat 30 898 bit taşıyordu. İki kat güçle $6200 \cdot \frac12 \log 2001 = 33\,996$ bittir. Kazanç bir saniyede 3098 bit, yaklaşık $\%10$'dur.
:::

::: answer chk:gchn-entropy
1. $h(X) = \log 1 = 0$. Yuvarlanmış sayıda yaklaşık $0 + 10 = 10$ bit vardır. Burada bu kesindir, çünkü $2^{10}$ hücrenin hepsinin olasılığı aynıdır.
2. @eq:gchn-normal-entropy, $\frac12 \log(8 \pi e) = 3.047$ verir. Öte yandan standart normal bir $U$ ile $X = 2U$'dur, demek ki $h(X) = 2.047 + \log 2 = 3.047$'dir.
3. Evet, $\frac14$ mm'lik bir aralık üzerindeki düzgün dağılımın değeri budur. Mikrometre cinsinden sayılar 1000 katına çıkar, bu yüzden $h$, $-2 + \log 1000 = 7.966$'dır.
4. Üçüncüsünü: $\int_1^\infty x^2 \cdot \frac1{x^2} \, dx$ sonsuzdur. Yoğunluk 1 ile sınırlıdır ve yalnızca bir sıçraması vardır.
:::

::: answer chk:gchn-maximum
1. $\frac12 \log \big( 2 \pi e \cdot \frac14 \big) = 1.047$.
2. @eq:gchn-normal-divergence içinde $\mu = s = t = 1$ alın. Sonuç $\frac{\log e}2 = 0.721$'dir.
3. $\mathcal{N}(0, \sigma^2)$'nin $g$ yoğunluğu için $-\log g(x)$'te bir sabit ve $x^2$ içeren bir terim vardır, ama $x$ içeren bir terim yoktur.
4. Evet. $\log g$, bir sabit ile $|x|$'in bir katının toplamı olmalıdır. Demek ki $g(x) = \frac12 e^{-|x|}$'tir ve en büyük değer $\log 2 + \log e = 2.443$'tür.
:::

::: answer chk:gchn-channel
1. Karelerin toplamı en çok 4 olabilir. İlk iki kelimenin toplamı 4'tür ve bunlara izin vardır. Üçüncüsünün toplamı 5'tir ve ona izin yoktur.
2. $\frac PN = 100$. Gürültünün yarısıyla oran 200'dür ve $C$, 3.329'dan $\frac12 \log 201 = 3.826$'ya, neredeyse yarım bit büyür.
3. Bütün değerler 1000 katına çıkar. @prop:gchn-scaling gereğince iki entropi de $\log 1000$ kadar artar ve fark aynı kalır.
4. $P = \frac14 (9 + 1 + 1 + 9) = 5$ ve $C = \frac12 \log 6 = 1.292$'dir.
:::

::: answer chk:gchn-coding
1. $(1 + 3)^{50} = 2^{100}$.
2. Karelerin toplamının ortalaması, kareler ortalamasının $n$ katıdır. $P$ kareler ortalamasıyla bu, $nP$ sınırının kendisidir ve çekilen kelimelerin büyük bir payı kısıtı bozardı. $P - \delta$ ile bu pay 0'a yakınsar.
3. Girdi alfabesi sonsuz olurdu. @cor:ccth-real-output, kelime tablolarının sonlu bir küme oluşturduğu sonlu bir girdi alfabesi içindir.
4. Chebyshev eşitsizliğinin iki kullanımında. $J$, $\varepsilon$, $v$ ve $s$ sayıları düzeylere bağlıdır. Bunlar sabit olduğundan $\frac v{n \varepsilon^2}$ ve $\frac s{n \delta^2}$ 0'a yakınsar.
:::

::: answer chk:gchn-converse
1. $R - C - \delta = 0.1$. Sınır $2^{-1000} + \frac{0.7805}{10\,000 \cdot 0.01}$'dir ve bu 0.0079'dan küçüktür.
2. $P = N$ için $\frac{(\log e)^2}2 \cdot \frac34 = 0.781$'dir. $\frac PN \to 0$ için 0'a yakınsar.
3. Bütün ıraksamalar 0'dır, demek ki $(1 - e) \log M \le 1$ ve $e \ge 1 - \frac1{\log M}$ olur. Çıktı mesaj hakkında hiçbir şey söylemez ve gerçek en küçük hata $1 - \frac1M$'dir. Demek ki sınır doğrudur, ama keskin değildir.
4. $S$'nin ortalamasında ve varyansında. İki sınır da $m$ mesajının kelimesi için $\sum_i x_i^2 \le nP$'yi kullanır. Gücü daha fazla olan bir kelime için $S$'nin ortalaması $nC$'nin üstünde olabilir.
:::

::: answer chk:gchn-parallel
1. Bir ıslak kanalla $\nu = 1 + 2 = 3$'tür ve bu 4'ün altındadır. Demek ki paylar 2 ve 0'dır. İkinci kanal, düzey 4'ün üstündeyse, yani 3'ün üstündeki her bütçe için güç alır.
2. $\nu \le \min_j N_j$ için bütün $\max(\nu - N_j, 0)$ terimleri 0'dır, ama bütçe pozitiftir.
3. $0.5 < 0.693$. Demek ki bu modelde hiçbir oran ve hiçbir bant için hata 0'a yakınsayamaz.
4. $\frac P{N_0 W}$ oranı aynı kalır, bu yüzden $C_W$ iki katına çıkar.
:::

::: answer chk:gchn-epi
1. $X + Y$'nin dağılımı $\mathcal{N}(0, 2)$'dir. @eq:gchn-sum içindeki sayılar $\frac12 \log(4 \pi e) = 2.547$ ve 2.047'dir. @eq:gchn-epi içinde iki taraf da $4 \pi e = 34.16$'dır.
2. Sınırlar 1 ve $\frac12 \log(4 + 1) = 1.161$'dir.
3. $f_S$ bir aralıkta 0 olabilir ya da hızla 0'a düşebilir ve o zaman $f_X(s - y) \, |\log f_S(s)|$'nin integralini hiçbir şey sınırlamaz. $g$ yoğunluğu pozitiftir ve $|\log g|$ en çok $a + b s^2$'dir.
4. $X + Y = 0$'ın yoğunluğu yoktur, bu yüzden $h(X + Y)$ yoktur. Değişkenler bağımsız değildir.
:::

## Alıştırmalar

::: solution exr:gchn-triangle
**1.** Simetri gereğince ve $t = \frac{c - |x|}c$ ile $T = \frac{c - |X|}c$ değişkeninin $[0, 1]$ üzerindeki yoğunluğu $2t$'dir. Ayrıca $f = \frac tc$'dir. Demek ki $h(X) = \log c - \mathbb{E} \log T$ olur. Burada $\mathbb{E} \ln T = \int_0^1 2t \ln t \, dt = \big[ t^2 \ln t - \frac{t^2}2 \big]_0^1 = -\frac12$'dir. Buradan $h(X) = \log c + \frac12 \log e$ olur.

**2.** Düzgün dağılımın değeri $\log(2c) = \log c + 1$'dir. Üçgeninki $\log c + 0.721$'dir. Bu, aynı aralık üzerindeki bir dağılım için olması gerektiği gibi daha küçüktür (@exr:gchn-interval).
:::

::: solution exr:gchn-units
**1.** @prop:gchn-scaling gereğince değerler sırasıyla $1.5 + 1 = 2.5$, 1.5 ve $1.5 - 2 = -0.5$'tir.

**2.** $1.5 + \log \frac95 = 2.348$.

**3.** Bir aralık üzerinde sürekli olan bir yoğunluk için @thm:gchn-quantization gereğince, Celsius derecesi cinsinden $\Delta = 2^{-8}$ ile yaklaşık $1.5 + 8 = 9.5$ bittir. Fahrenheit değerleri 8 ikili basamakla saklanırsa 10.3 bittir. Nedeni, o zaman hücrelerin daha ince olmasıdır. Aynı hücreler için bitler birime bağlı değildir.
:::

::: solution exr:gchn-ratios
**1.** $\frac PN = 2^{2C} - 1$'dir, demek ki oranlar 1, 3, 15 ve 63'tür.

**2.** 3'ten 63'e, yani 21 katına.

**3.** Bir bit fazlası $1 + \frac PN$'yi 4 çarpanıyla değiştirir. Yüksek bir oran için 1'in önemi yoktur, bu yüzden $\frac PN$ neredeyse 4 katına çıkar; bu da $10 \log_{10} 4 = 6.02$ dB'dir.
:::

::: solution exr:gchn-equal-channels
**1.** $2(\nu - 1) = 6$, demek ki $\nu = 4$'tür. Her kanal 3 alır ve toplam $2 \cdot \frac12 \log 4 = 2$ bittir. Bütün gücü alan bir kanal $\frac12 \log 7 = 1.404$ verir.

**2.** Düzey $N + \frac Pk$, toplam $\frac k2 \log \big( 1 + \frac P{kN} \big)$'dir. $t \to 0$ için $\frac{\ln(1 + t)}t \to 1$ olduğundan limit $\frac P{2N} \log e$'dir. Bu, @cor:gchn-band içindeki hesaptır.
:::

::: solution exr:gchn-infinite-value
**1.** $f$, 0'ın yakınında sınırlı değildir ve orada sağdan sonlu bir limiti yoktur. Demek ki koşul 2 ve 1 bozulur, 3 ise geçerlidir. $X = U^2$ değişkeni için $\mathbb{P}(X \le x) = \sqrt x$'tir, demek ki yoğunluğu $f$'dir. $-\ln f(x) = \ln 2 + \frac12 \ln x$ ve $\mathbb{E} \ln X = 2 \, \mathbb{E} \ln U = -2$'dir. $f \, |\ln x|$'in integrali 2'dir, bu yüzden $h(X)$ vardır. Değeri $\log 2 + \frac12 (-2) \log e = 1 - \log e = -0.443$'tür.

**2.** $-\frac1{\ln x}$ fonksiyonunun türevi $f(x)$'tir. Bu fonksiyon $\frac1e$'de 1'dir ve $x \to 0$ için 0'a yakınsar. Demek ki $\int f = 1$'dir. $u = -\ln x$ koyun. O zaman $\ln f = u - 2 \ln u$'dur; bu $u \ge 1$ için pozitiftir ve
$$ \int f \ln f \, dx = \int_1^\infty \frac{u - 2 \ln u}{u^2} \, du = \infty , $$
çünkü $\int \frac{du}u$ ıraksar ve $\int \frac{\ln u}{u^2} \, du$ yakınsar. Demek ki sınırlı bir aralıktaki bir değişkenin entropisi $-\infty$ olabilir. $f$ sınırlı olmadığından bu değişken bu kitabın sınıfında değildir.
:::

::: solution exr:gchn-interval
**1.** $[a, b]$ üzerinde $g = \frac1{b - a}$ olsun. @lem:gchn-divergence gereğince $0 \le D(f \,\Vert\, g) = -h(X) + \log(b - a)$ olur. Eşitlik, ikisinin de sürekli olduğu her yerde $f = g$ demektir.

**2.** İki parçanın her birinde sabit olan bir yoğunluk deneyin: $[a, c]$ üzerinde $g = \frac\theta{c - a}$ ve $(c, b]$ üzerinde $g = \frac{1 - \theta}{b - c}$. İzin verilen her $f$ için
$$ -\int f \log g = \theta \log \frac{c - a}\theta + (1 - \theta) \log \frac{b - c}{1 - \theta} . $$
Bu sayı $f$'ye bağlı değildir ve $g$'nin kendisine de izin vardır. @lem:gchn-divergence gereğince bu sayı en az $h(X)$'tir ve eşitlik yalnızca $g$'nin dağılımı için geçerlidir. Demek ki en büyük entropi budur.
:::

::: solution exr:gchn-exponential
**1.** $x \ge 0$ için $g(x) = \frac1m e^{-x/m}$, $x < 0$ için 0 olsun. $X$'in $f$ yoğunluğu, $x < 0$ için sürekli olduğu bütün yerlerde 0'dır ve onu öteki yerlerde değiştirebiliriz. O zaman $-\int f \log g = \log m + \frac{\mathbb{E} X}m \log e = \log(em)$ olur. @lem:gchn-divergence gereğince bu en az $h(X)$'tir ve eşitlik ancak ve ancak $X$'in yoğunluğu $g$ ise geçerlidir.

**2.** $\frac X\Delta$'nın tam kısmı, $q = 1 - e^{-\Delta}$ olmak üzere, $q (1 - q)^k$ olasılıkla $k$'dir. Ortalaması $\frac{1 - q}q$'dur, bu yüzden
$$ H = -\log q - \frac{1 - q}q \log(1 - q) . $$
$\Delta = 1$ için bu 1.501, buna karşılık $\log e = 1.443$'tür. $\Delta = 0.1$ için 4.7652, buna karşılık $\log(10 e) = 4.7646$'dır.
:::

::: solution exr:gchn-two-antennas
**1.** Ortalama $x + \frac12 (Z_1 + Z_2)$'dir ve normal gürültüsünün varyansı $\frac N2$'dir. @thm:gchn-coding gereğince $C_2 = \frac12 \log(1 + \frac{2P}N)$'nin altındaki her orana ulaşır.

**2.** $U = \frac{Y_1 + Y_2}{\sqrt 2} = \sqrt 2 \, x + \frac{Z_1 + Z_2}{\sqrt 2}$ ve $V = \frac{Y_1 - Y_2}{\sqrt 2} = \frac{Z_1 - Z_2}{\sqrt 2}$ alın. Alıcı $(Y_1, Y_2)$'den $(U, V)$'yi ve $(U, V)$'den $(Y_1, Y_2)$'yi hesaplayabilir.

İki yeni gürültünün bağımsız olduğunu ve dağılımlarının $\mathcal{N}(0, N)$ olduğunu gösteriyoruz. Bunu $N = 1$ için yapmak yeterlidir. $A = \frac{Z_1 + Z_2}{\sqrt 2}$ ve $B = \frac{Z_1 - Z_2}{\sqrt 2}$ olsun. @prop:jd-bivariate-normal, madde 3 gereğince $(Z_1, A)$ çiftinin yoğunluğu $\rho = \frac1{\sqrt 2}$ ile $f_\rho$'dur. Özellikle madde 2 gereğince $A$ standart normaldir. Yoğunluk iki değişkenine göre simetriktir, demek ki $(A, Z_1)$'in yoğunluğu da odur. Şimdi $G$ standart normal ve $A$'dan bağımsız olsun. Aynı madde 3 gereğince $\big( A, \frac{A + G}{\sqrt 2} \big)$ çiftinin yoğunluğu da $f_\rho$'dur. Demek ki $(A, Z_1)$ ile bu çiftin dağılımı aynıdır. $B = \sqrt 2 \, Z_1 - A$'dır ve aynı formül ikinci çifti $\sqrt 2 \cdot \frac{A + G}{\sqrt 2} - A = G$'ye dönüştürür. Buradan $(A, B)$'nin dağılımı $(A, G)$'ninkidir, yani bağımsız iki standart normal değişkenin dağılımıdır. Farklı kullanımların çiftleri bağımsızdır, bu yüzden bir kelimenin $2n$ gürültüsünün hepsi bağımsızdır.

Demek ki uzunluğu $n$ olan bir kodun, gürültüsü $N$ olan $2n$ yeri vardır. @lem:gchn-product-bound sonucunu $U$'nun yerleri için $\mathcal{N}(0, 2P + N)$, $V$'nin yerleri için $\mathcal{N}(0, N)$ ile kullanın. $V$ için ıraksamalar 0'dır. $U$ için $\sqrt 2 \, x_i$ harflerinin karelerinin toplamı en çok $2nP$'dir, bu yüzden @eq:gchn-normal-divergence gereğince toplam en çok $n C_2$'dir. Buradan $(1 - e) \log M - 1 \le n C_2$ olur ve $R > C_2$ oranı için hata en az $1 - \frac{C_2}R - \frac1{nR}$'dir.

**3.** $\big( 1 + \frac PN \big)^2 = 1 + \frac{2P}N + \frac{P^2}{N^2} > 1 + \frac{2P}N$. Küçük $\frac PN$ için son terimin önemi yoktur ve ikinci anten oranı neredeyse iki katına çıkarır. Büyük $\frac PN$ için yaklaşık yarım bit ekler.
:::

::: solution exr:gchn-normal-pair
**1.** Ortalamaları çıkarırsak entropi değişmez, bu yüzden ortalamalar 0 olsun. @def:bivariate-normal tanımındaki yoğunluk şunu verir:
$$ -\ln f(x, y) = \ln \big( 2 \pi \sigma_1 \sigma_2 \sqrt{1 - \rho^2} \big) + \frac1{2 (1 - \rho^2)} \Big( \frac{x^2}{\sigma_1^2} - \frac{2 \rho x y}{\sigma_1 \sigma_2} + \frac{y^2}{\sigma_2^2} \Big) . $$
Parantezin ortalaması $1 - 2 \rho^2 + 1 = 2 (1 - \rho^2)$'dir. Demek ki son terimin ortalaması 1'dir ve $\log e$ bu çarpanla girer.

**2.** $h(X) + h(Y) = \log(2 \pi e \, \sigma_1 \sigma_2)$. Fark $-\log \sqrt{1 - \rho^2}$'dir.

**3.** $X$'in dağılımı $\mathcal{N}(0, P)$ ve $Y = X + Z$ olsun. Kovaryans $P$'dir, demek ki $\rho^2 = \frac{P^2}{P (P + N)} = \frac P{P + N}$ ve $1 - \rho^2 = \frac N{P + N}$'dir. Bu $\frac12 \log \frac{P + N}N = C$ verir. Normal girdi için bu aynı zamanda $h(Y) - h(Z)$'dir. Demek ki bu çift için madde 2'nin formülü @eq:gchn-information ile uyuşur.
:::

::: solution exr:gchn-bit-energy
**1.** $r < W \log(1 + \frac P{N_0 W})$, $2^\rho < 1 + \frac P{N_0 W}$ demektir. Ayrıca $P = E_b r$'dir, demek ki $\frac P{N_0 W} = \rho \, \frac{E_b}{N_0}$ olur.

**2.** $\frac{2^\rho - 1}\rho = \ln 2 \int_0^1 2^{\rho s} \, ds$. İntegral $\rho$'ya göre kesin artandır ve 1'e yakınsar.

**3.** Sayılar $\frac{63}6 = 10.5$, 1.5, 1 ve 0.718'dir. Desibel cinsinden 10.21, 1.76, 0 ve $-1.44$'tür.

**4.** 3 dB, 1.995 çarpanıdır. $\frac{2^\rho - 1}\rho = 1.995$ denkleminin çözümü, bir aralığı yarılayarak bulunan $\rho = 2.65$'tir. Madde 2 gereğince yalnızca daha küçük $\rho$ değerleri olanaklıdır.
:::

::: solution exr:gchn-uniform-noise
**1.** $X + Z$'nin $[-2, 2]$ üzerinde parçalı sabit bir yoğunluğu vardır. @exr:gchn-interval gereğince entropisi en çok $\log 4 = 2$'dir ve $h(Z) = \log 2 = 1$'dir. $X$ eşit olasılıkla $1$ ya da $-1$ ise $X + Z$, $[-2, 2]$ üzerinde düzgün dağılır ve fark 1'dir.

**2.** Harfleri $1$ ve $-1$ olan $2^n$ kelimenin hepsini alın. $1$ için çıktı $[0, 2]$ içinde, $-1$ için $[-2, 0]$ içindedir. Çıktının işareti harfi verir ve 0 çıktısının olasılığı 0'dır.

**3.** Çıktı kelimesinin yoğunluğu en çok $2^{-n}$'dir ve $[-2, 2]^n$'nin dışında 0'dır. $Q$, $[-2, 2]^n$ üzerindeki, yoğunluğu $4^{-n}$ olan düzgün dağılım olsun. @sec:gchn-converse kısmındaki olgu 2 gereğince $m$ için başarı olasılığı en çok $2^n Q(D_m)$'dir. $Q(D_m)$ sayılarının toplamı en çok 1'dir, bu yüzden ortalama en çok $\frac{2^n}M$'dir.

**4.** Şimdi $X + Z$, $[-A - 1, A + 1]$ içindedir, bu yüzden fark en çok $\log(2A + 2) - 1 = \log(A + 1)$'dir. Eşitlik, eşit olasılıklı $A + 1$ düzey $-A, -A + 2, \ldots, A$ için geçerlidir, çünkü çıktıların aralıkları boşluksuz birleşir. Bu düzeylerden oluşan bütün kelimeler, oranı $\log(A + 1)$ olan hatasız bir koddur.
:::

::: solution exr:gchn-large-power
**1.** $\overline N$, $N_j$'lerin ortalaması ve $\nu = \overline N + \frac Pk$ olsun. Koşul $P \ge k \max_i N_i - k \overline N$, yani $\nu \ge \max_i N_i$ der. Demek ki bütün $\nu - N_j$ terimleri en az 0'dır ve toplamları $k \nu - k \overline N = P$'dir. Buradan $P_j = \frac Pk + \overline N - N_j$ olur.

**2.** Burada $\overline N = \frac83$'tür ve koşul $P \ge 7$'dir. $P = 13$ için düzey 7, paylar 6, 5 ve 2'dir. Toplam $\frac12 \log \big( 7 \cdot \frac72 \cdot \frac75 \big) = 2.550$'dir. Eşit paylar 2.489 verir.

**3.** Büyük $P$ için fark $\sum_j \frac12 \log \frac{\overline N + P/k}{N_j + P/k}$'dir. Her oran 1'e yakınsar.
:::

::: solution exr:gchn-worst-noise
**1.** $T$, $f(Z) > 0$ olan yerde tanımlıdır ve bunun olasılığı 1'dir. $(Z, Y)$ çiftinin ortak yoğunluğu $f(z) \, \varphi_P(y - z)$'dir. İntegrali alınan fonksiyon negatif değildir, bu yüzden önce $z$ üzerinden integral alabiliriz:
$$ \mathbb{E} T \le \int \frac{q(y)}{\varphi_{P + N}(y)} \Big( \int \varphi_N(z) \, \varphi_P(y - z) \, dz \Big) dy = \int q(y) \, dy = 1 . $$
@ex:jd-normal-sum gereğince iç integral $\varphi_{P + N}(y)$'dir. $\le$ işaretinin nedeni, $f(z) = 0$ olan yerlerin dışarıda bırakılmasıdır.

**2.** $q$ ve $f$ yoğunlukları uysaldır, bu yüzden $\ln T$'nin ortalaması sonludur ve $\mathbb{E} \ln T \le \mathbb{E} T - 1 \le 0$ olur. Şimdi $\mathbb{E} Z^2 = N$ ve $\mathbb{E} Y^2 = P + N$'dir, demek ki $\frac{Z^2}{2N}$ ve $\frac{Y^2}{2(P + N)}$ kısımlarının ikisinin de ortalaması $\frac12$'dir ve bunlar birbirini götürür:
$$ \mathbb{E} \ln \frac{\varphi_N(Z)}{\varphi_{P + N}(Y)} = \frac12 \ln \frac{P + N}N . $$
Buradan $\mathbb{E} \log q(Y) - \mathbb{E} \log f(Z) + \frac12 \log \frac{P + N}N \le 0$ olur; iddia budur.

**3.** Normal gürültü eşitlik verir, demek ki en kötüsü odur. Entropi gücü eşitsizliği $h(Y) - h(Z) \ge \frac12 \log \big( 1 + 2 \pi e P \, 2^{-2h(Z)} \big)$ verir. $2^{2h(Z)} \le 2 \pi e N$ olduğundan bu en az madde 2'deki sınır kadardır. Gürültü normal değilse daha büyüktür.
:::

::: solution exr:gchn-counting-questions
**1.** $U$, $[0, 1]$ üzerinde düzgün dağılsın ve $K$'den bağımsız olsun. $K + U$'nun $(k, k + 1)$ aralığındaki yoğunluğu $\mathbb{P}(K = k)$'dir. Demek ki $h(K + U) = H(K)$'dir. Varyans $\operatorname{Var} K + \frac1{12}$'dir. Şimdi @thm:gchn-gaussian-maximum teoremini varyans için olan biçimiyle kullanın.

**2.** Varyans $\frac14$'tür. Sol taraf 1, sağ taraf $\frac12 \log \frac{2 \pi e}3 = 1.255$'tir.

**3.** Paralar hilesiz ve bağımsız olsun. Bu olası dağılımlardan biridir ve yöntem $2^k$ durumun hepsi için işlemelidir. Paraların entropisi $k$'dir. $K_1, \ldots, K_s$ cevapları onları belirler, demek ki $k \le H(K_1, \ldots, K_s) \le \sum_i H(K_i)$ olur. $i$ kümesinde $m$ para varsa $\operatorname{Var} K_i = \frac m4 \le \frac k4$'tür. Demek ki her terim en çok $\frac12 \log \big( 2 \pi e (\frac k4 + \frac1{12}) \big)$'dir.

**4.** $k = 100$ için bir cevapta en çok 4.371 bit vardır ve $\frac{100}{4.371} = 22.9$'dur. Demek ki en az 23 küme gerekir. $\log 101 = 6.658$ ile yalnızca $15.02$, yani en az 16 elde ederiz.
:::

::: solution exr:gchn-time-slots
**1.** Yalnızca $\frac n2$ kullanım sayılır ve ötekilerin çıktısı hiçbir şey söylemez. Bir kelimenin yararlı yerlerdeki harflerinin karelerinin toplamı en çok $nP = \frac n2 \cdot 2P$'dir. Demek ki bir kod, uzunluğu $\frac n2$ ve güç kısıtı $2P$ olan bir kodla aynıdır. Bunun sınırı @cor:gchn-capacity gereğince her yararlı yer için $\frac12 \log(1 + \frac{2P}N)$, $n$ kullanımın her biri için bunun yarısıdır.

**2.** 1000 için sayılar 2.742 ve 4.984'tür, demek ki kapatma neredeyse yarıya mal olur. 0.01 için 0.00714 ve 0.00718'dir. Yüksek bir oranda kullanımların sayısı önemlidir. Düşük bir oranda enerji önemlidir ve o kaybolmaz.

**3.** $\frac P\theta$ güç kısıtıyla $\lfloor \theta n \rfloor$ yer kullanın ve ötekilerde 0 gönderin. Karelerin toplamı en çok $nP$'dir. @thm:gchn-coding gereğince bu yerlerde $\frac12 \log(1 + \frac P{\theta N})$'nin altındaki her oran olanaklıdır ve bu yerlerin payı $\theta$'ya yakınsar. $t = \frac P{\theta N}$ olsun. $\theta \ln(1 + \frac P{\theta N})$'nin türevi $\ln(1 + t) - \frac t{1 + t}$'dir. Bu $t > 0$ için pozitiftir, çünkü $t = 0$'da 0'dır ve türevi $\frac t{(1 + t)^2}$'dir.

**4.** Her göndericinin sınırı madde 1'deki $\frac14 \log(1 + \frac{2P}N)$'dir. Toplam $\frac12 \log(1 + \frac{2P}N)$'dir; bu, güç kısıtı $2P$ olan bir göndericinin sınırına kesin olarak eşittir. Demek ki ikisi de gücünü kendi sırası için saklarsa sırayla göndermek toplamda hiçbir şey kaybettirmez.
:::

::: solution exr:gchn-two-levels
**1.** Burada $q(y) = \frac12 \varphi_1(y - a) + \frac12 \varphi_1(y + a) = \varphi_1(y) \, e^{-a^2/2} \cosh(ay)$'dir. $x = \pm a$ için $\varphi_1(y - x) = \varphi_1(y) \, e^{xy - a^2/2}$'dir. Demek ki $\ln \frac{\varphi_1(y - x)}{q(y)} = xy - \ln \cosh(ay)$ ve $\mathbb{E} XY = \mathbb{E} X^2 = a^2$'dir. @eq:gchn-mean-divergence ile iddia budur.

**2.** $\cosh t = \sum_k \frac{t^{2k}}{(2k)!}$ ve $e^{t^2/2} = \sum_k \frac{t^{2k}}{2^k k!}$'dir. Ayrıca $(2k)! \ge 2^k k!$'dir, çünkü $(2k)!$, $k!$ ile $k$ tane $k + 1, \ldots, 2k$ çarpanının çarpımıdır ve bu çarpanlar $k \ge 1$ için en az 2'dir.

**3.** Girdiyi ve çıktıyı $\sqrt N$'ye bölün. Bu ne $I$'yı ne de $C$'yi değiştirir, bu yüzden gürültü gücü 1 ve $a^2 = u$ olsun. Madde 2 gereğince $\ln \cosh(aY) \le \frac{a^2 Y^2}2$'dir ve $\mathbb{E} Y^2 = 1 + a^2$'dir. Demek ki
$$ I(X; Y) \ge \Big( u - \frac{u (1 + u)}2 \Big) \log e = \Big( \frac u2 - \frac{u^2}2 \Big) \log e . $$
Ayrıca $C = \frac12 \ln(1 + u) \log e \le \frac u2 \log e$'dir. Soldaki eşitsizlik @thm:gchn-capacity-formula sonucudur.

**4.** Şimdi $u = \frac P{N_0 W}$'dir ve bu düzeylerden oluşan her kelimenin gücü tam olarak $P$'dir. Sabit bir $W$ için @cor:ccth-real-output sonucunun rastgele kodu, @thm:gchn-coding ispatındaki gibi, örnek başına $I$'nın altındaki her orana ulaşır. Bir saniyede bu, $2W I \ge \frac P{N_0} \log e \cdot (1 - \frac P{N_0 W})$'nin altındaki her orandır. Demek ki her $r < \frac P{N_0} \log e$ için yeterince geniş bir bant vardır. İki düzey $-1.59$ dB sınırına istediğimiz kadar yaklaşır.
:::

::: solution exr:gchn-mean-power
**1.** $M' = \lceil 2^{nR} \rceil$ olsun. $R < C(2P)$ olduğundan @thm:gchn-coding gereğince $M'$ kelimesi, $2P$ güç kısıtı ve $\lambda_n \to 0$ olan en büyük hataları olan kodlar vardır. $M'$ mesaj daha ekleyin ve her birine 0 kelimesini verin. Güçlerin ortalaması en çok $\frac12 \cdot 2P = P$'dir. Çözücü olduğu gibi kalır. Yeni mesajlar kaybolabilir, bu yüzden ortalama hata en çok $\frac12 (\lambda_n + 1)$'dir ve bu $\frac12$'ye yakınsar.

@thm:gchn-strong-converse her kelimenin gücünün en çok $P$ olmasını ister. Burada kelimelerin yarısının gücü $2P$ olabilir. Böyle bir kelime için $S$'nin ortalaması $nC(P)$'nin üstünde olabilir ve ispat başarısız olur.

**2.** $R > 0$ alabiliriz. $C$ fonksiyonu süreklidir, bu yüzden $0 < \varepsilon' < \varepsilon$ ve $R < C\big( \frac P{1 - \varepsilon'} \big)$ olan bir $\varepsilon'$ vardır. $M' = \lceil 2^{nR} \rceil$ kelimesi, $\frac P{1 - \varepsilon'}$ güç kısıtı ve $\lambda_n \to 0$ olan en büyük hataları olan kodlar alın. Kelimesi 0 olan $s = \big\lceil \frac{\varepsilon'}{1 - \varepsilon'} M' \big\rceil$ mesaj ekleyin. O zaman $M' + s \ge \frac{M'}{1 - \varepsilon'}$'dür, bu yüzden güçlerin ortalaması en çok $\frac{M'}{M' + s} \cdot \frac P{1 - \varepsilon'} \le P$'dir. Ortalama hata en çok $\lambda_n + \frac s{M' + s}$'dir. $M' \to \infty$ olduğundan ikinci terim $\varepsilon'$'ne yakınsar. Demek ki toplam bütün büyük $n$ için $\varepsilon$'un altındadır.

**3.** $0.6 < \frac12 \log \big( 1 + \frac1{1 - \varepsilon} \big)$ koşulu $\frac1{1 - \varepsilon} > 2^{1.2} - 1 = 1.297$ demektir. Demek ki her $\varepsilon > 0.2293$ işe yarar. @eq:gchn-weak sınırı $1 - \frac{0.5}{0.6} = 0.167$'ye yakınsar ve yalnızca daha küçük hataları yasaklar. Tezdeki teorem bu boşluğu kapatır: gerçek sınır 0.229'dur.

**4.** $R > C(p)$ olan bir $p > P$ sayısı alın. @eq:gchn-mean-power sınırına uyan bir kodda, kelimesinin gücü $p$'nin üstünde olan mesajların sayısı $\frac Pp M$'den azdır, çünkü aksi durumda ortalama $P$'nin üstünde olurdu. Demek ki $(1 - \frac Pp) M$'den çok mesajın kelimesinin gücü en çok $p$'dir. Yalnızca bunları tutun. Bunlar, güç kısıtı $p$ ve $a = -\log(1 - \frac Pp)$ olmak üzere oranı en az $R - \frac an$ olan bir koddur. Büyük $n$ için bu oran, $C(p)$'den büyük olan sabit bir sayının üstündedir. @thm:gchn-strong-converse gereğince tutulan mesajların ortalama hatası 1'e yakınsar. Bütün kodun en büyük hatası daha küçük değildir.

Demek ki ortalama hata, mesajların kaybolan bir payını bağışlar, en büyük hata ise bağışlamaz.
:::

::: solution exr:gchn-many-levels
**1.** $d_k = x_j - x_k$ olsun. O zaman $J_j(z) = -\ln \frac1m \sum_k e^{-d_k^2/2 - d_k z}$'dir. $k = j$ terimi 1'dir, bu yüzden $J_j \le \ln m$'dir. Her üs $\frac{z^2}2 - \frac{(d_k + z)^2}2 \le \frac{z^2}2$'dir, bu yüzden $J_j \ge -\frac{z^2}2$'dir. $w_k$'ler, toplamın terimlerinin toplamın kendisine bölünmüş hâli olsun. Bu ağırlıklar düzeyler üzerinde bir dağılımdır. $J_j'$ türevi, $d_k$'nin bu ağırlıklar altındaki ortalamasıdır ve $|d_k| \le 2A$'dır. $J_j''$ ise $d_k$'nin bu ağırlıklar altındaki varyansının eksi işaretli değeridir. $d_k$'ler $2A$ uzunluğunda bir aralıktadır, bu yüzden varyans en çok $A^2$'dir.

**2.** Üç sınır $J$ ortalaması için de geçerlidir. $\varphi_1' = -z \varphi_1$ ve $\varphi_1'' = (z^2 - 1) \varphi_1$ ile $G'' = \varphi_1'' J + 2 \varphi_1' J' + \varphi_1 J''$'dür. İntegraller şunlardır:
$$ \int |\varphi_1''| \, dz = 4 \varphi_1(1) < 1 , \quad \int |\varphi_1''| \, \frac{z^2}2 \, dz \le \frac12 (3 + 1) = 2 , \quad \int |\varphi_1'| \, dz = 2 \varphi_1(0) < 0.8 . $$
$|J| \le \ln m + \frac{z^2}2$ ile toplam en çok $\ln m + 2 + 2 \cdot 0.8 \cdot 2A + A^2$'dir.

**3.** Bir $[b, b + s]$ hücresi üzerinde iki kez kısmi integrasyon yapın:
$$ \frac s2 \big( G(b) + G(b + s) \big) - \int_b^{b + s} G \, dz = \int_b^{b + s} \frac{(z - b)(b + s - z)}2 \, G''(z) \, dz . $$
Çarpan en çok $\frac{s^2}8$'dir. Bütün hücreler üzerinden toplayın.

**4.** @sec:gchn-channel kısmındaki program 10 dB'de, $C = 1.730$ iken, şu değerleri verir.

| düzey sayısı | 2 | 4 | 8 | 16 | 32 | 64 |
| --- | --- | --- | --- | --- | --- | --- |
| bit | 0.997 | 1.582 | 1.634 | 1.642 | 1.644 | 1.644 |

$m = 64$ için $A = 5.39$'dur. $s = 0.001$ ile hata 0.00001 bitten azdır. Toplamın $[-10, 10]$ dışındaki kısmı $10^{-18}$'den küçüktür.

Değerler $C$'ye yakınsamaz. Çok sayıda düzey için girdi $[-\sqrt{3P}, \sqrt{3P}]$ üzerindeki düzgün dağılıma yaklaşır ve @thm:gchn-capacity-formula gereğince $C$'ye yalnızca normal dağılım ulaşır. @ex:gchn-uniform-input gereğince düzgün girdinin kaybı 0.255 bitten azdır. Burada 0.086 bittir. @lem:gchn-levels içindeki işaret toplamlarının böyle bir kaybı yoktur, çünkü dağılımları düz değildir.
:::

::: solution exr:gchn-lean-water
@thm:gchn-water-filling ispatındaki gibi, iki kanalın her biri için $\ln \frac{N + P}\nu \le \frac{N + P}\nu - 1$'dir. $N_1 + P_1 + N_2 + P_2 \le 2 \nu$ olduğundan sağ tarafların toplamı en çok 0'dır.

```lean
import Mathlib.Analysis.SpecialFunctions.Log.Basic
import Mathlib.Tactic

theorem water_two (N₁ N₂ ν P₁ P₂ : ℝ) (h₁ : 0 < N₁) (h₂ : 0 < N₂)
    (hν₁ : N₁ ≤ ν) (hP₁ : 0 ≤ P₁) (hP₂ : 0 ≤ P₂)
    (hsum : P₁ + P₂ ≤ (ν - N₁) + (ν - N₂)) :
    Real.log (1 + P₁ / N₁) + Real.log (1 + P₂ / N₂)
      ≤ Real.log (ν / N₁) + Real.log (ν / N₂) := by
  have hν : 0 < ν := by linarith
  have step : ∀ N P : ℝ, 0 < N → 0 ≤ P →
      Real.log (1 + P / N) ≤ Real.log (ν / N) + ((N + P) / ν - 1) := by
    intro N P hN hP
    have h := Real.log_le_sub_one_of_pos (show 0 < (N + P) / ν by positivity)
    have e : 1 + P / N = ν / N * ((N + P) / ν) := by field_simp
    rw [e, Real.log_mul (by positivity) (by positivity)]
    linarith
  have a := step N₁ P₁ h₁ hP₁
  have b := step N₂ P₂ h₂ hP₂
  have c : (N₁ + P₁) / ν + (N₂ + P₂) / ν ≤ 2 := by
    rw [← add_div, div_le_iff₀ hν]
    linarith
  linarith
```

İspat yalnızca $\nu > 0$'ı ve payların toplamını kullanır. $N_2 > \nu$ ise $\ln \frac\nu{N_2}$ negatiftir ve toplam üzerindeki varsayım $P_1 < \nu - N_1$ olmasını ister. Demek ki eşitsizlik doğru kalır, ama sağ tarafına artık izin verilen paylarla ulaşılmaz.
:::
