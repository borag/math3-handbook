---
title: Çözümler
source: content/P5-information-theory/09-channel-coding/solutions.md
source_hash: "64c6d30b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ccth-opening
1. $3 \cdot 0.2^2 \cdot 0.8 + 0.2^3 = 0.104$.
2. Yalnızca bütün $n$ kopya kaybolursa; bunun olasılığı $\alpha^n$'dir. $\alpha = 0.1$ ve $n = 3$ için bu 0.001'dir. O zaman alıcı tahmin eder, bu yüzden hata 0.0005'tir. Simetrik kanalda 0.028'di. Alıcının görebildiği bir kayıp, bir ters çevirmeden daha az zarar verir.
3. İki kopya da 0.01 olasılıkla yanlıştır. İki çıktı $2 \cdot 0.1 \cdot 0.9 = 0.18$ olasılıkla farklıdır ve o zaman tahminlerin yarısı yanlıştır. Toplam $0.01 + 0.09 = 0.1$'dir.
:::

::: answer chk:ccth-joint
1. Bütün kelimeler tipiktir ve çift için $p(x^n, y^n) > 0$ gerekir. Demek ki her $\varepsilon$ için ortak tipik olan çiftler $x^n = y^n$ olan çiftlerdir, başkaları değildir. Burada $I(X; Y) = 1$'dir ve gerçek çift her zaman kümededir. Madde 3, $2^{-n (1 + 3 \varepsilon)}$ ile $2^{-n (1 - 3 \varepsilon)}$ arasında bir olasılık verir. Kesin olasılık $2^{-n}$'dir.
2. Burada $I(X; Y) = 0$'dır. Üst sınır $2^{3 n \varepsilon} \ge 1$'dir ve hiçbir şey söylemez. Gerçekte iki kelime çiftinin dağılımı aynıdır, bu yüzden ikisinin olasılığı da aynıdır.
3. @ex:ccth-joint-bsc örneğini ve $x^n = y^n$ alın. Her kelime kendi başına tipiktir. Ama $t = 0$'dır ve üçüncü sayı $0.1 \cdot \log 9 = 0.317 > 0.01$'dir.
4. @eq:ccth-pointwise içinde. $p(x^n, y^n) = 0$ ve $p(x^n) q(y^n) > 0$ olan bir çift için sağdaki eşitsizlik yanlıştır. Böyle çiftler bağımsız kelimeler için olasılığa katkı yapabilir ve onları hiçbir şey sınırlamaz.
:::

::: answer chk:ccth-coding
1. İkinci olayda: $Y^n$, $X^n(m)$'ye ve gürültüye bağlıdır ve $X^n(m')$'den bağımsız olmalıdır. Yalnızca kelime çiftleri ortaya çıkar. Birleşim sınırı daha fazlasını istemez.
2. $\lceil \frac72 \rceil = 4$ mesajı tutar ve en çok 0.1 olan bir en büyük hata vaat eder.
3. Bütün $R < 0.3$ oranlarına. İspat yalnızca $R$ ile $I(p, W)$ arasına bir $R'$ konabilmesini kullanır.
4. Evet. Çözücü uyan mesajlardan birini seçerse bazen doğru cevap verir, oysa 0 cevabı her zaman yanlıştır. Ortalama hata için bu yalnızca yararlı olabilir. İspatın buna ihtiyacı yoktur.
:::

::: answer chk:ccth-one-shot
1. Yoğunluk 1 olasılıkla $\log k$'dir ve $t = \log \frac{k - 1}2$'dir. Demek ki sınır $\frac{k - 1}{2k}$'dir; büyük $k$ için neredeyse $\frac12$'dir. En iyi hata 0'dır. Rastgele tablolar üzerindeki ortalama burada kötüdür, çünkü harfler tekrarlanır.
2. Bit ulaşırsa $i(X; Y) = \log \frac{1 - \alpha}{(1 - \alpha)/2} = 1$'dir. Kaybolursa $i(X; Y) = \log \frac\alpha\alpha = 0$'dır. Demek ki $V = \alpha (1 - \alpha)$'dır.
3. En az $0.02 \cdot 13^n$ mesajı ve en çok 0.01 ortalama hatası olan bir kod. Harfleri birer atlayarak kullanan kodun $13^n$ kelimesi vardır ve hatası yoktur.
4. $\frac{0.214}{0.5} = 0.43$, yani tablonun sınırına güvenirsek $\%43$.
:::

::: answer chk:ccth-exponent
1. 0 ve 1 çıktılarının her biri $(\frac12 \sqrt{1/2})^2 = \frac18$, kayıp işareti ise $\frac12$ verir. Demek ki $E_0(1) = - \log \frac34 = 0.415$'tir.
2. Kodlar üzerinden ortalama alınan adımda. $u \mapsto u^\rho$ fonksiyonu yalnızca $\rho \le 1$ için konkavdır.
3. Tablodaki değerin daha çok basamağı $E_r(0.25) = 0.08196$ verir. $n \cdot 0.08196 \ge \log 10^6 = 19.93$ olmalıdır, demek ki $n = 244$ yeterlidir.
4. $W$'nin bütün satırları eşittir, bu yüzden iç toplam $W(y \mid x)^{1/(1 + \rho)}$'dir ve $E_0(\rho, p) = - \log 1 = 0$'dır. Sınır $(M - 1)^\rho \ge 1$'dir ve hiçbir şey söylemez.
:::

::: answer chk:ccth-linear
1. Birinci satır 0 olmamalıdır; bunun olasılığı $\frac78$'dir. İkinci satır 0 ya da birinci satır olmamalıdır; bunun olasılığı $\frac68$'dir. Çarpım $\frac{21}{32} = 0.656$'dır.
2. $c \ne c'$ kod kelimeleri, ancak ve ancak $c + c'$ toplamında 1 bulunan yerlerde farklıdır. Bu toplam bir kod kelimesidir ve 0 değildir. Tersine, her $c \ne 0$ kod kelimesindeki birlerin sayısı, onun 0 kod kelimesine uzaklığı kadardır.
3. İki yerde. $v_n$ ile kaydırma hiçbir hatayı değiştirmez, çünkü ters çevirmeler girdiye bağlı değildir. Ters çevirme kelimesinin bir lider olması olayının olasılığı da her mesaj için aynıdır.
:::

::: answer chk:ccth-polar
1. Burada $a = (u_1 + u_2, u_3 + u_4)$ ve $b = (u_2, u_4)$'tür. Demek ki 2 modülünde $T_2(u) = (u_1 + u_2 + u_3 + u_4, \; u_3 + u_4, \; u_2 + u_4, \; u_4)$ olur.
2. Yalnızca $z = 0$ ve $z = 1$ için. 0 ile 1 arasındaki bir sayı her adımda yukarı ya da aşağı hareket eder. Demek ki sayılar yalnızca iki uçta durabilir.
3. $u_2$ biti yalnızca $u_1$'i bilen bir alıcı için $z^2$ olasılığına sahiptir. $u_1$ bilinmeden $x_1$ çıktısı $u_2$ hakkında hiçbir şey söylemez ve $u_2 = x_2$, $z$ olasılıkla kaybolur.
4. Önce bir kayıp: $(10 - 1) \cdot 4 = 36$. Kayıp en sonda: $10 \cdot 4 - 1 = 39$.
:::

::: answer chk:ccth-separation
1. Entropi $H = 1.75$ bittir. İkili simetrik bir kanal için $C \le 1$'dir, bu yüzden bir kullanım yeterli değildir. @exr:ccth-kappa gereğince harf başına üç kullanım $3 (1 - h(p))$ bit taşır. Bu, $h(p) < 0.4167$ için, yani $p < 0.0842$ ya da $p > 0.9158$ için 1.75'ten fazladır.
2. Sınır $0.4 - \frac1n$'dir. $n = 5$ için 0.2'dir ve 0.4'e yakınsar.
3. Kaynağın kelimeleri eşit olasılıklı değildir. Ortalama hatası küçük olan bir kodun birkaç kötü mesajı olabilir ve kaynak bunları ötekilerden daha sık kullanabilir.
4. $k = 2$ için iki kullanım da başarılı olmalıdır. Demek ki ortalama $2 (1 - 0.81) = 0.38$ bit kaybolur. Kodsuz ise $2 \cdot 0.1 = 0.2$ bit kaybolur.
:::

## Alıştırmalar

::: solution exr:ccth-small-table
Marjinaller $p(0) = \frac34$, $p(1) = \frac14$ ve $q(0) = q(1) = \frac12$'dir. Entropiler $H(X) = 0.811$, $H(Y) = 1$ ve $H(X, Y) = 1.5$'tir.

1. Her $y^2$ kelimesi için $\frac12 \log \frac1{q(y^2)} = 1$'dir, bu yüzden ikinci koşul her zaman geçerlidir. Hiç 1 içermeyen, bir tane 1 içeren ve iki tane 1 içeren $x^2$ için birinci sayı sırasıyla 0.415, 1.208 ve 2'dir. 0.811'e uzaklıklar 0.396, 0.396 ve 1.189'dur, bu yüzden $x^2 = 11$ dışarıda kalır. Çift için $s$, $(0, 0)$ olan yerlerin sayısı olsun. Böyle bir yer 1 bit, öteki olası yerlerin her biri 2 bit ekler. Demek ki üçüncü sayı $s = 2, 1, 0$ için 1, 1.5 ya da 2'dir ve yalnızca $s = 1$'e izin vardır. Kümede dört çift vardır: $(00, 01)$, $(00, 10)$, $(01, 01)$ ve $(10, 10)$.
2. Dört çiftin her birinin olasılığı $\frac12 \cdot \frac14 = \frac18$, toplamı $\frac12$'dir. Bağımsız kelimeler için ilk ikisinin olasılığı $\frac9{16} \cdot \frac14$, son ikisininki $\frac3{16} \cdot \frac14$'tür. Toplam $\frac{24}{64} = 0.375$'tir.
3. Madde 1 burada hiçbir şey söylemez, çünkü $\frac{0.471 + 0 + 0.25}{2 \cdot 0.16} = 2.25$, 1'den büyüktür. Madde 2, $2^{2 \cdot 1.9} = 13.9$ çifte izin verir ve 4 çift vardır. Burada $I(X; Y) = 0.311$'dir ve madde 3, $\frac12 \cdot 2^{-2 \cdot 1.511} = 0.062$ ve $2^{2 \cdot 0.889} = 3.43$ sınırlarını verir. 0.375 sayısı bunların arasındadır. Bu kadar kısa bir kelime için üst sınır hiçbir şey söylemez.
:::

::: solution exr:ccth-table-size
1. Tablonun 60 bitlik $2^{30}$ satırı vardır. Bunlar $6.44 \cdot 10^{10}$ bit, yani 8.05 gigabayttır. Çözücü 1.07 saniye okur.
2. Tablonun her biri 16 baytlık $2^{64}$ satırı vardır, bu yüzden $2.95 \cdot 10^{20}$ bayt, yani 295 milyar gigabayttır. Çözücü $1.84 \cdot 10^{10}$ saniye okur; bu 585 yıldır.
3. $64 \cdot 128 = 8192$ bit, yani 1024 bayt.
:::

::: solution exr:ccth-polar-four
1. Bir adım $2 \cdot 0.3 - 0.09 = 0.51$ ve 0.09 verir. İkinci adım önce $1.02 - 0.2601 = 0.7599$, sonra 0.2601, sonra $0.18 - 0.0081 = 0.1719$ ve 0.0081 verir. Toplam 1.2'dir, demek ki ortalama 0.3'tür.
2. En iyi yerler 3 ve 4'tür ve $u_1 = u_2 = 0$'dır. @eq:ccth-polar-halves gereğince $a = (0, u_3 + u_4)$ ve $b = (0, u_4)$ olur. Demek ki kod kelimesi $(u_3 + u_4, u_3 + u_4, u_4, u_4)$'tür. Alıcının ilk iki bitten birine ve son iki bitten birine ihtiyacı vardır. Bunun olasılığı $(1 - 0.09)^2 = 0.8281$'dir, bu yüzden hata 0.1719'dur. Sınır $0.1719 + 0.0081 = 0.18$'dir.
:::

::: solution exr:ccth-bsc-rate
1. $C = 1 - h(0.2) = 0.278$'dir. Demek ki $\frac15$ ve $\frac14$ ulaşılabilirdir, $\frac3{10}$ değildir.
2. Oran $\frac13$'tür. Ortalama hata en az $1 - 3 \cdot 0.27807 - \frac1{1000} = 0.1648$'dir.
3. Yeni kanal, gürültüsü 0.104 olan simetrik bir kanaldır ve kapasitesi $1 - h(0.104) = 0.518$'dir. Bir eski kullanım bunun üçte birini, 0.173'ü taşır. Demek ki yeni kanal için kodlar 0.173'ün altındaki her orana ulaşır, üstündeki hiçbir orana ulaşmaz. Eski kanal 0.278'e izin verir. Çoğunluk, oylamanın 3'e 0 mı yoksa 2'ye 1 mi olduğunu unutur ve bu bilgi kaybolur.
:::

::: solution exr:ccth-nearest-word
1. Gönderilen kelimenin çıktıya uzaklığı $t$'dir. Öteki $M - 1$ kelime çıktıdan ve birbirinden bağımsızdır. Çözücü yalnızca bunların hiçbiri daha yakın değilse doğru cevap verebilir. Bunlardan tam olarak $s$ tanesinin uzaklığı da $t$ ise $\frac1{s + 1}$ olasılıkla doğru cevap verir. Demek ki olasılık şudur:
$$ \sum_{s=0}^{M-1} \binom{M-1}s a^s b^{M-1-s} \frac1{s + 1} = \frac1{Ma} \sum_{s=0}^{M-1} \binom M{s + 1} a^{s+1} b^{M-1-s} = \frac{(a + b)^M - b^M}{Ma} , $$
çünkü $\frac1{s + 1} \binom{M-1}s = \frac1M \binom M{s+1}$'dir. Son adım, $b^M$ terimi olmadan binom teoremidir.

2. $M = 2$ için olasılık $\frac{(a + b)^2 - b^2}{2a} = b + \frac a2$'dir. $t = 0, 1, 2, 3$ için $a = \frac18, \frac38, \frac38, \frac18$ ve $b = \frac78, \frac12, \frac18, 0$'dır, bu yüzden olasılıklar $\frac{15}{16}, \frac{11}{16}, \frac5{16}, \frac1{16}$'dır. Gürültünün ağırlıkları 0.729, 0.243, 0.027 ve 0.001'dir. Ortalama 0.859, hata 0.141'dir.

3. $p < \beta < \frac12$ ve $h(\beta) < 1 - R$ olan bir $\beta$ seçin. $t \le \beta n$ ise bir hata için uzaklığı en çok $t$ olan yanlış bir kelime gerekir. @cor:aepr-ball gereğince rastgele bir kelime bu özelliğe en çok $2^{-n} \, 2^{n h(\beta)}$ olasılıkla sahiptir. $M - 1 \le 2^{nR}$ yanlış kelime vardır, bu yüzden hata en çok $2^{-n (1 - R - h(\beta))}$'dır. Bu 0'a yakınsar. $t > \beta n$ olasılığı @thm:hoeffding gereğince 0'a yakınsar. Demek ki kodlar üzerindeki ortalama hata 0'a yakınsar ve her $n$ için bir kod ortalamadan daha kötü değildir.
:::

::: solution exr:ccth-feinstein
1. $B_x$'teki $y$ için $q(y) = W(y \mid x) \, 2^{-i(x; y)} < W(y \mid x) \, \frac{2^{-\gamma}}M$'dir. Bunu $B_x$ üzerinden toplayın. $W(y \mid x)$'in toplamı en çok 1'dir.
2. İşlemin $k < M$ kelimeyle durduğunu varsayalım. $D$, $D_1, \ldots, D_k$'nin birleşimi olsun. Her $x$ girdisi için, $B_x$'ten $D$ çıkarılınca kalan kümenin $W_x$ altındaki olasılığı $1 - \varepsilon$'un altındadır. $p$ dağılımıyla $x$ üzerinden ortalama alın. Demek ki
$$ \mathbb{P}(Y \in B_X) < 1 - \varepsilon + \mathbb{P}(Y \in D) . $$
Her $D_j$, $B_{x_j}$'nin bir parçasıdır. Madde 1 gereğince $\mathbb{P}(Y \in D) = q(D) \le \frac kM 2^{-\gamma} < 2^{-\gamma}$ olur. Demek ki $\mathbb{P}(Y \in B_X) < 1 - \varepsilon + 2^{-\gamma} = 1 - \mathbb{P}(i(X; Y) \le \log M + \gamma)$ olur. Ama $Y \in B_X$, $i(X; Y) > \log M + \gamma$ demektir, bu yüzden iki taraf eşittir. Bu bir çelişkidir.

   Çözücü $D_m$'deki $y$ için $m$ cevabını, $y$ kümelerin hiçbirinde değilse 0 cevabını verir. $x_m$'nin seçimi gereğince $m$ mesajının hatası en çok $\varepsilon$'dur.
3. Sınır aynı sayıdır, ama şimdi her mesaj için geçerlidir. Rastgele kodlamada kelimelerin yarısını atmamız ve sınırı iki katına çıkarmamız gerekiyordu. 0.11 gürültüsü, $n = 1000$ ve $\log M = 390$ için $\gamma = 13$ seçimi $\varepsilon = 0.00088$ verir. Demek ki 0.390 oranı, 0.001'in altında bir en büyük hatayla mümkündür.
:::

::: solution exr:ccth-erasure-exponent
1. 0 çıktısının iç toplamı $\frac12 (1 - \alpha)^{1/(1 + \rho)}$, bunun kuvveti $2^{-1 - \rho} (1 - \alpha)$'dır. 1 çıktısı aynısını verir. Kayıp işaretinin iç toplamı $\alpha^{1/(1 + \rho)}$, kuvveti $\alpha$'dır. Üçünün toplamı $(1 - \alpha) 2^{-\rho} + \alpha$'dır.
2. Türev şudur:
$$ E_0'(\rho) = \frac{(1 - \alpha) \, 2^{-\rho}}{(1 - \alpha) \, 2^{-\rho} + \alpha} . $$
Bu, $\rho = 0$'daki $1 - \alpha$'dan $\rho = 1$'deki $\frac{1 - \alpha}{1 + \alpha}$'ya azalır. $E_0(\rho) - \rho R$ fonksiyonunun maksimumu, ancak ve ancak oradaki türevi en az 0 ise, yani $R \le \frac{1 - \alpha}{1 + \alpha}$ ise $\rho = 1$'dedir.
3. Şimdi maksimum $E_0'(\rho) = R$ olan noktadadır. $A = (1 - \alpha) \, 2^{-\rho} + \alpha$ olsun. O zaman $\frac\alpha A = 1 - R$ ve $\frac{(1 - \alpha) \, 2^{-\rho}}A = R$ olur. Demek ki $- \log A = \log \frac{1 - R}\alpha$ ve $- \rho = \log \frac R{1 - \alpha} + \log A$'dır. Buradan
$$ E(R) = - \log A - \rho R = (1 - R) \log \frac{1 - R}\alpha + R \log \frac R{1 - \alpha} = d(1 - R \,\Vert\, \alpha) . $$
@lem:aepr-type-class gereğince bu, bütün harflerin $1 - R$ payının kaybolması olasılığının üssüdür. O zaman yalnızca $nR$ harf ulaşır. Daha da azı ulaşırsa hiçbir kod tahmin yapmadan $nR$ bit iletemez. Demek ki rastgele bir kod, yaklaşık olarak her kodun başarısız olmak zorunda olduğu sıklıkta başarısız olur.
4. Sınır $\frac13$'tür. $R = 0.25$ için en iyi $\rho$ 1'dir ve $E(0.25) = 0.415 - 0.25 = 0.165$'tir. $R = 0.4$ için $E(0.4) = d(0.6 \,\Vert\, 0.5) = 1 - h(0.6) = 0.02905$ elde ederiz. $n \ge \frac{19.93}{0.02905}$ olmalıdır ve $n = 687$ yeterlidir.
:::

::: solution exr:ccth-two-words
1. $x$ gönderilsin ve $x'$ öteki kelime olsun. En iyi çözücü yalnızca $W^n(y \mid x') \ge W^n(y \mid x)$ olan çıktılar için yanılır. Bunlar için $1 \le \sqrt{W^n(y \mid x') / W^n(y \mid x)}$'dir, bu yüzden hata en çok $\sum_y \sqrt{W^n(y \mid x) W^n(y \mid x')}$'dir. Bu, yerler üzerinden bir çarpımdır. Kelimelerin aynı olduğu bir yer $p + (1 - p) = 1$, farklı olduğu bir yer $2 \sqrt{p (1 - p)} = r$ verir.
2. Her yer, bağımsız olarak, $\frac12$ olasılıkla farklıdır. Demek ki $r^D$'nin ortalaması $(\frac{1 + r}2)^n$'dir. Öte yandan $2^{-E_0(1)} = \frac12 (\sqrt p + \sqrt{1 - p})^2 = \frac12 (1 + r)$'dir.
3. Burada $r = 0.6$'dır. Ortalamanın üssü $- \log 0.8 = 0.322$'dir. $D = \frac n2$ için üs $- \frac12 \log 0.6 = 0.368$, $D = n$ için 0.737'dir.
4. Ortalama $\sum_d \binom nd 2^{-n} r^d$'dir. Terimler, olasılığı $\frac r{1 + r} = 0.375$ olan bir binom dağılımıyla orantılıdır. Demek ki ortalamayı $0.375 n$ yakınındaki uzaklıklar belirler, oysa bu kadar yakın çiftler seyrektir. Birkaç şanssız kod ortalamayı tipik bir koddan daha kötü yapar. 0'a yakın oranlarda, ötekilere çok yakın olan kelimeleri çıkarmak işe yarar.
:::

::: solution exr:ccth-one-type
1. $n$ uzunluğu için en çok $(n + 1)^{|\mathcal{X}|}$ tip vardır, bakınız @sec:aepr-types. Demek ki bir tip en az $\frac M{(n + 1)^{|\mathcal{X}|}}$ mesaja aittir. Bunları tutun. Çözücü, eski cevap başka bir mesajsa 0 cevabını verir. Tutulan mesajların hataları değişmez.
2. İki harf için tipi birlerin sayısı belirler, bu yüzden $n + 1 = 1001$ tip vardır. Kayıp, 500 bitin en çok $\log 1001 = 9.97$ bitidir.
3. $m$ mesajı düzgün dağılsın ve $X^n$ onun kod kelimesi olsun. $p_i$, $X_i$'nin dağılımı olsun. Her kod kelimesinin tipi $P$'dir, bu yüzden $p_1, \ldots, p_n$'nin ortalaması $P$'dir. @thm:mutu-data-processing, @thm:cpty-n-letters ve @thm:mutu-concave-convex, madde 1 gereğince
$$ I(m; Y^n) \le \sum_{i=1}^n I(p_i, W) \le n \, I(P, W) . $$
@thm:cnvs-fano gereğince $H(m \mid Y^n) \le 1 + e \log M$'dir. İkisinin toplamı en az $\log M$'dir. Demek ki $(1 - e) \log M \le n I(P, W) + 1$ olur.
:::

::: solution exr:ccth-linear-distance
1. $u \ne 0$ için $uG$ kelimesi, @lem:ccth-linear-pairs ispatındaki gibi düzgün dağılır. @cor:aepr-ball gereğince en çok $2^{-n} \, 2^{n h(a)}$ olasılıkla en çok $an$ tane bir içerir. $u \ne 0$ olan kelimelerin sayısı $2^k$'den azdır. İddiayı birleşim sınırı verir.
2. $k - n (1 - h(a)) \le 1 - n (1 - R - h(a))$'dır. Demek ki $h(a) < 1 - R$ ise sınır 1'e yakınsar. $R = \frac12$ için bu $a < 0.110$, $R = \frac14$ için $a < 0.215$ demektir; ikisi de yuvarlanmıştır.
3. $d \ge an$, $M \ge 2^{nR}$ kelimesi olan bir kodun en küçük uzaklığı ve $e = \lceil \frac{an}2 \rceil - 1$ olsun. O zaman $2e < an \le d$ olduğundan $2e + 1 \le d$'dir. @thm:ms-packing-bound gereğince $M \binom ne \le 2^n$ olur. @lem:aepr-type-class gereğince $\binom ne \ge \frac{2^{n h(e/n)}}{(n + 1)^2}$ olur. Demek ki $R + h(\frac en) \le 1 + \frac2n \log (n + 1)$'dir. $n \to \infty$ için $\frac en \to \frac a2$'dir ve $h$ süreklidir. Demek ki istenildiği kadar büyük $n$ için böyle kodlar varsa $h(\frac a2) \le 1 - R$'dir. Bu, varsayım gereğince yanlıştır. Sınırlar madde 2'deki sayıların iki katıdır: $R = \frac12$ için 0.220, $R = \frac14$ için 0.429. Rastgele bir matris, paketleme sınırının izin verdiğinin yarısına ulaşır.
4. $0.055 n$'den az ters çevirme içeren her örüntüyü düzeltir, çünkü uzaklığı $d$ olan iki kelimenin $\frac{d - 1}2$ yarıçaplı yuvarları ayrıktır. @thm:ccth-linear gereğince $h(p) < \frac12$, yani $p < 0.110$ olan her gürültü için oranı $\frac12$ olan iyi kodlar vardır. Orada kanal yaklaşık $0.11 n$ bite kadar ters çevirir. Demek ki iyi bir kod, garanti verebildiği yarıçapın çok ötesindeki örüntülerin çoğunu düzeltir.
:::

::: solution exr:ccth-kappa
1. $H + \varepsilon < \kappa R$ olan $\varepsilon > 0$ ve $R < C$ seçin. $T$, @thm:ccth-separation ispatındaki gibi tipik kelimelerin kümesi olsun. En çok $2^{n (H + \varepsilon)}$ kelimesi vardır. $N = \lfloor \kappa n \rfloor$ kullanım için, en az $2^{NR}$ mesajı olan ve en büyük hataları 0'a yakınsayan kodlar vardır. Burada büyük $n$ için $NR \ge (\kappa n - 1) R \ge n (H + \varepsilon)$ olur. Demek ki $T$'nin her kelimesinin bir kod kelimesi vardır ve kelime hatası en çok $\mathbb{P}(V^n \notin T) + \mu_N \to 0$'dır.
2. @eq:ccth-separation-chain içinde kanal şimdi en çok $NC \le \kappa n C$ bit taşır. Demek ki kelime hatası en az $\frac{\overline H - \kappa C}{\log |\mathcal{V}|} - \frac1{n \log |\mathcal{V}|}$'dir.
3. Entropi 1.75 ve $C = 0.531$'dir. $\kappa_0 = \frac{1.75}C$ olsun; bu yaklaşık 3.296'dır. Bütün $\kappa > \kappa_0$ değerleri yeterlidir ve $\kappa < \kappa_0$ için kelime hatası 0'dan uzak kalır.
:::

::: solution exr:ccth-exact-match
1. Bit hatası $p$'dir. Bir kelime $(1 - p)^n$ olasılıkla doğrudur, bu yüzden kelime hatası $1 - (1 - p)^n$'dir ve 1'e yakınsar.
2. Böyle bir kod $n$ hilesiz biti $n$ kullanımla gönderir, bu yüzden oranı 1'dir. @prop:cnvs-bit-error gereğince $b$ bit hatası $1 - h(b) \le C = 1 - h(p)$ eşitsizliğini sağlar, demek ki $h(b) \ge h(p)$'dir. $h$, $[0, \frac12]$ üzerinde arttığından ve $p < \frac12$ olduğundan $b \ge p$ elde ederiz.
3. Birinci bit 0.028 olasılıkla, öteki bitlerin her biri $\frac12$ olasılıkla yanlıştır. Ortalama $\frac{0.028 + 1}3 = 0.343$'tür, 0.1'den çok fazladır. Soru yanlış bitlerin payı ise kaynak ile bu kanal kodsuz olarak birbirine uyar ve hiçbir gecikme gerekmez.
:::

::: solution exr:ccth-own-inverse
Bütün toplamlar 2 modülündedir.

1. $T_1(u) = (u_0 + u_1, u_1)$ ve $T_2(u) = (u_0 + u_1 + u_2 + u_3, \; u_2 + u_3, \; u_1 + u_3, \; u_3)$'tür. $x = T_2(u)$ olsun. O zaman $x_0 + x_1 + x_2 + x_3 = u_0 + 2 u_1 + 2 u_2 + 4 u_3 = u_0$ olur. Aynı biçimde $x_2 + x_3 = u_1$, $x_1 + x_3 = u_2$ ve $x_3 = u_3$'tür.
2. $n$ üzerinden tümevarım kullanıyoruz. $n = 1$ için 0 yerinde $u_0 + u_1$, 1 yerinde $u_1$ vardır, demek ki $x_{i_1}$, $i_1 \le j_1$ olan $u_{j_1}$'lerin toplamıdır. $n \ge 2$ olsun. $i_1$ basamağı, $x_i$'nin $T_{n-1}(a)$'da mı yoksa $T_{n-1}(b)$'de mi olduğunu söyler. $l$, basamakları $l_1, \ldots, l_{n-1}$ olan bir yer olsun. $a_l$ biti, $j_1 = l_1, \ldots, j_{n-1} = l_{n-1}$ ve $j_n \ge 0$ olan iki $u_j$'nin toplamıdır. $b_l$ biti, $j_n \ge 1$ ile aynı toplamdır. İki kural da $i_1 \le j_n$ der. Tümevarım varsayımı gereğince $x_i$, $i_2 \le l_{n-1}, \ldots, i_n \le l_1$ olan $a_l$'lerin ya da $b_l$'lerin toplamıdır. İddia budur.
3. $w = T_n(T_n(u))$ olsun. Madde 2 gereğince $w_l$, $u_j$ terimlerinin bir toplamıdır ve $u_j$, aşağıdakini sağlayan her $i$ yeri için bir kez geçer:
$$ l_{n + 1 - k} \le i_k \le j_{n + 1 - k} \qquad \text{şu değerler için: } k = 1, \ldots, n . $$
$i$'nin basamakları birer birer seçilebilir. $l$ ile $j$'nin $n + 1 - k$ numaralı basamağı aynıysa $i_k$ için bir seçim vardır. Bu basamak $l$'de 0, $j$'de 1 ise iki seçim vardır; $l$'de 1, $j$'de 0 ise hiç seçim yoktur. Demek ki $i$ yerlerinin sayısı yalnızca $j = l$ için tek sayıdır ve o zaman 1'dir. Buradan $w_l = u_l$ olur.
:::

::: solution exr:ccth-concave-exponent
1. $a = \sum_i a_i$ ve $b = \sum_i b_i$ olsun. $a = 0$ ya da $b = 0$ ise bütün çarpımlar 0'dır. Aksi durumda $s, t \ge 0$ için $s^\lambda t^{1 - \lambda} \le \lambda s + (1 - \lambda) t$'dir, çünkü logaritma konkavdır. $s = \frac{a_i}a$ ve $t = \frac{b_i}b$ alın ve $i$ üzerinden toplayın. Bu $\sum_i (\frac{a_i}a)^\lambda (\frac{b_i}b)^{1 - \lambda} \le \lambda + (1 - \lambda) = 1$ verir.
2. $1 + \rho = \lambda (1 + \rho_1) + (1 - \lambda)(1 + \rho_2)$'dir. Demek ki $1 - \theta = \frac{(1 - \lambda)(1 + \rho_2)}{1 + \rho}$ olur ve sağ taraf $\frac\lambda{1 + \rho} + \frac{1 - \lambda}{1 + \rho}$'dur.
3. $0 < \lambda < 1$, dolayısıyla $0 < \theta < 1$ olsun. Madde 2 gereğince $p(x) W(y \mid x)^{1/(1 + \rho)}$, $\big( p(x) W(y \mid x)^{1/(1 + \rho_1)} \big)^\theta$ ile $\big( p(x) W(y \mid x)^{1/(1 + \rho_2)} \big)^{1 - \theta}$'nın çarpımıdır. $\theta$ ile madde 1, $A_y(\rho) \le A_y(\rho_1)^\theta A_y(\rho_2)^{1 - \theta}$ verir. Bunun $1 + \rho$ kuvveti, $A_y$ için olan iddiadır. Bunu $y$ üzerinden toplayın ve $A_y(\rho_1)^{1 + \rho_1}$ ile $A_y(\rho_2)^{1 + \rho_2}$ sayıları için madde 1'i $\lambda$ ile kullanın. Demek ki
$$ 2^{-E_0(\rho, p)} \le \big( 2^{-E_0(\rho_1, p)} \big)^\lambda \big( 2^{-E_0(\rho_2, p)} \big)^{1 - \lambda} , $$
yani $E_0(\rho, p) \ge \lambda E_0(\rho_1, p) + (1 - \lambda) E_0(\rho_2, p)$ olur.
4. @prop:ccth-exponent-positive gereğince fonksiyon 0'da, $I(p, W)$ türeviyle başlar. Konkav bir fonksiyon teğetinin altında kalır. Demek ki $R \ge I(p, W)$ için $E_0(\rho, p) - \rho R$ üssü her $\rho$ için en çok 0'dır ve sınır 0'a yakınsamaz. $R < I(p, W)$ için yararlıdır.
:::

::: solution exr:ccth-compound
$p \mapsto \min_j I(p, W_j)$ fonksiyonu kapalı ve sınırlı bir küme üzerinde süreklidir, bu yüzden maksimum vardır.

1. $M \ge 2$ olan ve ortalama hatası iki kanal için de en çok $e < 1$ olan bir $(n, M)$ kodu alın. Mesaj düzgün dağılır. $p_i$, kod kelimesinin $i$ harfinin dağılımı, $\bar p$ de $p_1, \ldots, p_n$'nin ortalaması olsun. Bu dağılımlar kanala bağlı değildir. @exr:ccth-one-type içindeki gibi, $j = 1, 2$ için
$$ (1 - e) \log M \le 1 + \sum_{i=1}^n I(p_i, W_j) \le 1 + n \, I(\bar p, W_j) . $$
Bunu $I(\bar p, W_j)$ değeri daha küçük olan $j$ için kullanın. Demek ki $(1 - e) \log M \le 1 + n C^*$ olur. $R > C^*$ ile $M \ge 2^{nR}$ ise $e \ge 1 - \frac{C^*}R - \frac1{nR}$ olur ve $e$, 0'a yakınsamaz.
2. $0 \le R < R' < C^*$, $p$ maksimuma ulaşan bir dağılım ve $R' < \tau < C^*$ olsun. Harfleri $p$'den bağımsız olarak gelen $M = \lceil 2^{nR'} \rceil$ kelime çekin. $i_j(x^n; y^n)$, $W_j^n$ ve onun $q_j^n$ çıktı dağılımı için yoğunluk olsun. $i_1(x^n(m); y^n) > n \tau$ ya da $i_2(x^n(m); y^n) > n \tau$ ise $m$ kelimesi $y^n$'ye uyar. Çözücü uyan en küçük $m$'yi alır, uyan yoksa 0 cevabını verir.

   *Doğru kelime.* Kanal $W_1$ olsun. Doğru kelime en çok $\mathbb{P}(i_1(X^n; Y^n) \le n \tau)$ olasılıkla başarısız olur. Yoğunluk, ortalaması $I(p, W_1) \ge C^* > \tau$ olan $n$ bağımsız terimin toplamıdır, bu yüzden zayıf yasa gereğince bu 0'a yakınsar.

   *Yanlış bir kelime.* $Y^n$'den bağımsızdır. Bu yüzden $y^n$'yi sabitleyin. $q_j^n(y^n) > 0$ olan $j = 1, 2$ için $p$'den gelen rastgele bir $\tilde X^n$ kelimesi şunu sağlar:
$$ \mathbb{P}\big( i_j(\tilde X^n; y^n) > n \tau \big) \le \sum_{x^n} p(x^n) \, 2^{-n \tau} \, \frac{W_j^n(y^n \mid x^n)}{q_j^n(y^n)} = 2^{-n \tau} . $$
$q_j^n(y^n) = 0$ için olasılık 0'dır. Demek ki $y^n$'yi hangi kanal üretmiş olursa olsun yanlış bir kelime en çok $2 \cdot 2^{-n \tau}$ olasılıkla uyar. Bütün yanlış kelimeler birlikte en çok $2 \cdot 2^{-n (\tau - R')}$ verir.

   *İkisi için aynı kod.* Demek ki ortalama hatanın kodlar üzerindeki ortalaması $W_1$ için, aynı biçimde $W_2$ için de 0'a yakınsar. İkisinin toplamının ortalaması da 0'a yakınsar. Her $n$ için, bu toplamın, $a_n$'nin, ortalamasından büyük olmadığı bir kod alın. $m$ mesajının $\lambda_m^1$ ve $\lambda_m^2$ olmak üzere iki hatası vardır ve $a_n$, $\lambda_m^1 + \lambda_m^2$'nin ortalamasıdır. Mesajların yarısından çoğu için toplam en çok $2 a_n$'dir. Ayıklamadaki gibi, bunlardan $\lceil \frac M2 \rceil$ tanesini tutun. Büyük $n$ için bunlar en az $2^{nR}$ tanedir.
3. $g(s)$, 1 harfinin olasılığı $s$ ise $W_1$ üzerinden geçen bilgi olsun. Simetri gereğince $W_2$, $g(1 - s)$ verir. $g$ fonksiyonu @thm:mutu-concave-convex gereğince konkavdır, bu yüzden $\min(g(s), g(1 - s)) \le \frac12 (g(s) + g(1 - s)) \le g(\frac12)$ olur. Demek ki $C^* = g(\frac12) = h(\frac14) - \frac12 = 0.311$'dir. Her kanalın tek başına kapasitesi $C = \log \frac54 = 0.322$'dir; bu, Z kanalının değeridir. Bunun için $W_1$'de $s = \frac25$, $W_2$'de $\frac35$ gerekir. Kanalı bilmemenin bedeli burada 0.011 bittir.
:::

::: solution exr:ccth-polar-gap
1. @eq:ccth-polar-f gereğince bir adım $f(z)$'yi ortalamada $g(u) = \sqrt{u + u^2}$ olmak üzere $\frac12 (g(z) + g(1 - z))$ ile çarpar. $g$ fonksiyonu $[0, 1]$ üzerinde konkavdır ve $g(0) = 0$, $g(1) = \sqrt2$'dir. Demek ki kirişinin üstünde kalır: $g(u) \ge \sqrt2 \, u$. Toplam en az $\sqrt2 (z + 1 - z)$'dir ve çarpan en az $\frac{\sqrt2}2 = \frac1{\sqrt2}$'dir. $n$ adımdan sonra $\mathbb{E} f(Z_n) \ge 2^{-n/2} f(\alpha) = \sqrt{\frac{\alpha (1 - \alpha)}N}$ olur.
2. $Z_n$'nin ortalaması $\alpha$'dır, bu yüzden bütün yerler üzerinden $\sum_i (1 - Z_n(i)) = N (1 - \alpha)$ olur. Dolayısıyla
$$ N (1 - \alpha - R) = \sum_i (1 - Z_n(i)) - K = \sum_{i \notin S} (1 - Z_n(i)) - \sum_{i \in S} Z_n(i) . $$
$\varphi(z) = z (1 - z) = f(z)^2$ olsun. Bu en çok $1 - z$ ve en çok $z$'dir. Demek ki bütün $\varphi(Z_n(i))$'lerin toplamı en çok $\sum_{i \notin S} (1 - Z_n(i)) + \sum_{i \in S} Z_n(i) \le N (1 - \alpha - R) + 2 \delta$'dır. Bu şu demektir:
$$ 1 - \alpha - R \ge \mathbb{E} \varphi(Z_n) - \frac{2 \delta}N . $$
Bir karenin ortalaması en az ortalamanın karesidir, bu yüzden madde 1 gereğince $\mathbb{E} \varphi(Z_n) \ge (\mathbb{E} f(Z_n))^2 \ge \frac{\alpha (1 - \alpha)}N$ olur.
3. Şunu hesaplarız:
$$ \varphi(z^2) + \varphi(2z - z^2) = z^2 (1 - z^2) + (2z - z^2)(1 - z)^2 = z (1 - z) \big( z + z^2 + (2 - z)(1 - z) \big) . $$
Parantez $2 - 2z + 2z^2 = 2 (1 - \varphi(z))$'dir. Demek ki iki değerin ortalaması $\varphi(z)(1 - \varphi(z))$'dir. $\varphi(z) \le \frac14$ olduğundan bir adım ortalamayı en az $\frac34$ ile çarpar. Demek ki $\mathbb{E} \varphi(Z_n) \ge (\frac34)^n \, \alpha (1 - \alpha)$ olur. $N = 2^n$ ile $(\frac34)^n = N^{- \log (4/3)}$ ve $\log \frac43 = 0.41504 < 0.416$'dır. Bunu madde 2'deki eşitsizlikte yerine koyun.
4. Silinti kanalı için $V = \alpha (1 - \alpha)$'dır. Demek ki @cor:ccth-dispersion kodlarının aralığı en çok yaklaşık $\sqrt{\frac{\alpha (1 - \alpha)}N} \, Q^{-1}(\delta)$'dır, yani $N^{-0.5}$ mertebesindedir. Bir kutupsal kodun aralığı en az $N^{-0.416}$ mertebesindedir ve bu, uzun kelimeler için daha büyüktür. Küçük bir $g$ aralığı için bir kutupsal kod en az $g^{-2.40}$ mertebesinde bir uzunluk gerektirir, çünkü $\frac1{0.416} = 2.40$'tır. @cor:ccth-dispersion kodları için $g^{-2}$ mertebesi yeterlidir.

   Sınır, @sec:ccth-polar kısmının, $Z$'lerin toplamıyla seçilen kodları için geçerlidir. Gerçek $e$ blok hatası hakkında da bir şey söyler. $S$'deki bir yer kaybolursa çözücü durur, bu yüzden $S$'deki her $i$ için $Z_n(i) \le e$ ve $\delta \le RN e$ olur. O zaman aralık en az $\alpha (1 - \alpha) N^{-0.416} - 2 R e$'dir; bu, $e$ sayısı $N^{-0.416}$'dan çok daha küçükse işe yarar. Sınır, daha iyi bir çözücü ya da başka bir matris hakkında hiçbir şey söylemez. Keskin de değildir: $\alpha = \frac12$, $n = 20$ ve $\delta = 0.001$ için 0.00078 verir, @ex:ccth-polar-speed içindeki tabloda ise aralık 0.042'dir. Yöntem ve $\frac34$ çarpanı @hassani2014 kaynağındadır. Makale, $\varphi$ yerine daha yüksek dereceli polinomlarla, 0.416 yerine $\frac1{3.579} = 0.279$ üssünü elde eder.
:::

::: solution exr:ccth-polar-program
`examples/P5/coding2/polar.go` programında `Erasures`, `Best` ve `LostBlocks` fonksiyonları vardır. Üreteç, `math/rand/v2` paketinin PCG üretecidir. Her $K$ için 9 ve 11 tohumlarıyla başlar ve $2^{20} = 1\,048\,576$ blok kullanırız.

| $K$ | $Z$'lerin toplamı | en büyük $Z$ | kaybolan blokların payı |
| --- | --- | --- | --- |
| 300 | 0.000428 | 0.0000359 | 0.000434 |
| 350 | 0.0227 | 0.00161 | 0.0218 |
| 400 | 0.421 | 0.0195 | 0.309 |

1. Toplamlar ikinci sütundadır.
2. $K = 300$ için 455 kayıp blok sayarız; bu 0.000434'lük bir paydır. 0.000428 toplamı kesin hata için bir üst sınırdır, ölçülen pay için değildir. Bu payın yaklaşık $\sqrt{0.0004 / 2^{20}} = 0.00002$'lik bir rastgele hatası vardır ve iki sayı bu hata içinde birbirine uyar.
3. Birleşim sınırı, iki yeri kaybolan bir bloğu iki kez sayar. Küçük bir toplam için bu seyrektir ve toplam iyi bir tahmindir. $K = 400$ için birkaç yer sık sık birlikte kaybolur ve sınır yaklaşık üçte bir oranında fazla büyüktür.
:::

::: solution exr:ccth-lean-step
$\varphi = z (1 - z)$, $s$ ve $t$ de iki kök olsun. O zaman $s^2 + t^2 = 2 - 2 \varphi$ ve $s^2 t^2 = z (1 - z)(1 + z)(2 - z) = \varphi (2 + \varphi)$ olur. $s t \le \frac12 + \varphi$ olduğunu iddia ediyoruz. Bunun karesi $2 \varphi + \varphi^2 \le \frac14 + \varphi + \varphi^2$, yani $\varphi \le \frac14$'tür. Demek ki $(s + t)^2 \le 2 - 2 \varphi + 1 + 2 \varphi = 3$ olur.

```lean
import Mathlib.Analysis.Real.Sqrt
import Mathlib.Tactic

theorem polar_step (z : ℝ) (h0 : 0 ≤ z) (h1 : z ≤ 1) :
    √(z + z ^ 2) + √((1 - z) + (1 - z) ^ 2) ≤ √3 := by
  have hA : 0 ≤ z + z ^ 2 := by positivity
  have hB : 0 ≤ (1 - z) + (1 - z) ^ 2 := by nlinarith
  have hAB : √(z + z ^ 2) * √((1 - z) + (1 - z) ^ 2) ≤ 1 / 2 + z * (1 - z) := by
    rw [← Real.sqrt_mul hA]
    apply Real.sqrt_le_iff.mpr
    constructor
    · nlinarith
    · nlinarith [sq_nonneg (2 * z - 1)]
  apply Real.le_sqrt_of_sq_le
  nlinarith [Real.sq_sqrt hA, Real.sq_sqrt hB]
```

Basit eşitsizlik $(s + t)^2 \le 4 - 4 \varphi$ verir, demek ki $s + t \le 2$'dir. O zaman bir adımın çarpanı yalnızca 1 ile sınırlanır ve 2. adımın ispatı başarısız olur.
:::
