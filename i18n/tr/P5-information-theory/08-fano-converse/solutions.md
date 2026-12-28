---
title: Çözümler
source: content/P5-information-theory/08-fano-converse/solutions.md
source_hash: "7a9ca187"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cnvs-opening
1. Kapasite $1 - 0.4 = 0.6$'dır, bu yüzden 1000 kullanım mesaj hakkında en çok 600 bit taşır. Geriye en az $700 - 600 = 100$ bit kalır.
2. Her zaman $00 \ldots 0$ cevabını veren bir çözücü de bu testi geçer. Bir kodun hatası bütün mesajlar hakkında bir önermedir, örneğin eşit olasılıklı mesajlar üzerinden ortalamadır.
3. Hiçbir şey. 0.5 oranı 0.531'in altındadır ve teoremler yalnızca kapasitenin üstündeki oranlardan söz eder. Bu kodun iyi olduğuna söz vermezler.
:::

::: answer chk:cnvs-inequality
1. $1 - \frac{2 + 1}{\log 32} = 1 - \frac35 = 0.4$.
2. $\log (2 - 1) = 0$ olduğundan en çok $h(\frac14) = 0.811$. Bitin $\frac14$ olasılıkla yanlış olan bir kopyası buna ulaşır.
3. Tahminin iyi bir tahmin olması gerekmez. Rastgele bir tahminden daha sık yanlış olabilir. $k = 2$ için öteki harfi söyleyin; o zaman hata $1 - e < \frac12$'dir.
4. Dağılımlar iki yerde $\frac12$ kadar farklıdır, bu yüzden $t = \frac12$'dir. Sınır $h(\frac12) + \frac12 \log 2 = 1.5$'tir. İki entropi de 1'dir, bu yüzden farkları 0'dır. Birbirinden uzak dağılımların entropisi aynı olabilir.
:::

::: answer chk:cnvs-codes
1. $M = 2^{10} = 1024$.
2. İlk üç bit $a = b = c = 1$'dir. O zaman $a + b$ ve $a + c$, 2 modülünde 0'dır, ama son iki bit 1'dir. İki denetim de bozulur, bu yüzden çözücü $a$'yı ters çevirir ve $(0, 1, 1)$ cevabını verir.
3. Hataların toplamı $100 \cdot 0.01 = 1$'dir. Demek ki bir mesaj her zaman yanlış, ötekilerin hepsi her zaman doğruysa en büyük hata 1 olabilir.
4. Şimdi çözücü yalnızca hiçbir bit yanlış değilse doğru cevap verir, bu yüzden hata $1 - 0.9^5 = 0.410$'dur. Değişen bitlerin deseni öteki 7 kod kelimesinden biriyse cevap yanlış bir mesajdır. Bunların ağırlıkları 2, 2, 3, 3, 3, 3, 4'tür. Olasılık $2 \cdot 0.1^2 \cdot 0.9^3 + 4 \cdot 0.1^3 \cdot 0.9^2 + 0.1^4 \cdot 0.9 = 0.018$'dir.
:::

::: answer chk:cnvs-converse
1. $1 - \frac{0.5}{0.8} = 0.375$.
2. $M = 2$ için sınır $1 - 0 - 1 = 0$'dır, bu yüzden hiçbir şey söylemez. $M = 1024$ için $1 - \frac1{10} = 0.9$'dur. Kanalın bütün satırları eşittir, bu yüzden çıktı mesaja bağlı değildir. O zaman her çözücü en iyi durumda $\frac1M$ ortalama olasılıkla doğru cevap verir ve en küçük hata $1 - \frac1M$'dir. Bu, 0.5 ve 0.999'dur.
3. $I(X^n; Y^n) \le nC$ adımında. @ex:cpty-one-noise içinde bu bozulur: tek bir kullanım için $C = 0$'dır, ama bir kelime $n - 1$ bit taşıyabilir.
4. Önerme $2C (1 - h(b)) \le C$ verir, bu yüzden $h(b) \ge \frac12$'dir. $h(0.11) = 0.49992 < \frac12$'dir. $h$ fonksiyonu $\frac12$'ye kadar artar, bu yüzden $b > 0.11$'dir.
:::

::: answer chk:cnvs-feedback
1. Şimdi $Y_1 = X_1$ ve $Y_2 = X_2 = Y_1$'dir, bu yüzden $I(X^2; Y^2) = H(Y^2) = 1$ ve $2C = 2$'dir. Gönderici ikinci kullanımı boşa harcar, çünkü bu kullanım alıcının bildiğini tekrarlar.
2. Hayır. Bütün satırlar eşittir, bu yüzden $C = 0$'dır ve geri beslemeyle de sınır $1 - \frac1{nR}$'dir. Çıktı kelimesi mesaja hiç bağlı değildir.
3. İlk üçü kaybolursa üçten çok kullanım gerekir. Olasılık $0.4^3 = 0.064$'tür.
4. Evet. $f_i$ fonksiyonları son çıktıları göz ardı edebilir, bu yüzden geç geri besleme özel bir durumdur.
:::

::: answer chk:cnvs-strong-converse
1. Başarı en çok $\frac{13^{10}}M = 2^{-10 \cdot 0.5} = \frac1{32}$'dir.
2. $Q(D_m)$ sayılarının toplamının en çok 1 olduğu adım. Listeler için bu toplam $L$ kadar büyük olabilir.
3. Sınır $2^{-10\,000 \cdot 0.1} + \frac1{10\,000 \cdot 0.01}$'dir ve bu, çok küçük bir sayı farkıyla 0.01'dir.
4. Hayır, ortalamadan söz eder. Her zaman 1 cevabını veren bir çözücü, 1 mesajı için her zaman doğru cevap verir. Ama mesajların yalnızca küçük bir payının başarı olasılığı büyük olabilir.
:::

::: answer chk:cnvs-minimax
1. Burada $s = 0.1$ ve $\log M = 10$'dur, bu yüzden sınır $0.1 \cdot (1 - \frac5{10}) = 0.05$'tir.
2. O zaman $I = 0$'dır ve sınır $s (1 - \frac1{\log M})$'dir. Veri, indis hakkında hiçbir şey söylemez. $T(Z)$ ne olursa olsun, $M$ noktadan en çok birine $s$'den daha yakın olabilir. Demek ki en çok biri dışında bütün $j$'ler için uzaklık en az $s$'dir; bu, sabit bir kestirici için de böyledir.
3. $\frac1{128} \cdot \frac d{\sqrt n}$ sınırında $n$ sayısı $4n$ olur. Demek ki sınır yarıya iner.
:::

## Alıştırmalar

::: solution exr:cnvs-fair-bit
1. $k = 2$ ile @thm:cnvs-fano gereğince $H(X \mid Y) \le h(0.1) = 0.469$'dur. Demek ki $I(X; Y) \ge 1 - 0.469 = 0.531$'dir.
2. Gürültüsü 0.1 olan ikili simetrik kanalın çıktısı. En iyi tahmin $Y$'nin kendisidir ve $H(X \mid Y) = h(0.1)$'dir.
3. Bit kaybolursa tahmin $\frac12$ olasılıkla yanlıştır. Demek ki hata $\frac\alpha2$'dir ve $\alpha = 0.2$'dir. O zaman $H(X \mid Y) = 0.2$'dir ve bu, 0.469'un çok altındadır. Burada alıcı hangi tahminlerin belirsiz olduğunu bilir.
:::

::: solution exr:cnvs-hundred-words
1. $R = \frac{\log 100}{20} = \frac{6.644}{20} = 0.332$.
2. $2^{10} = 1024$.
3. $\frac{\log 100}n \ge \frac12$ olmalıdır, bu yüzden $n \le 13.29$'dur. En büyük uzunluk 13'tür.
:::

::: solution exr:cnvs-table-decoder
1. @prop:cnvs-ml gereğince her sütundaki en büyük elemanı alın. $a$ için bu 0.5 ile mesaj 1, $b$ için 0.5 ile mesaj 2, $c$ için 0.4 ile mesaj 3'tür. Başarı $\frac13 (0.5 + 0.5 + 0.4) = 0.467$ ve hata 0.533'tür.
2. Şimdi mesajın olasılığı ile elemanın çarpımlarını karşılaştırın. $a$ için bunlar 0.30, 0.04, 0.06'dır. $b$ için 0.18, 0.10, 0.06 ve $c$ için 0.12, 0.06, 0.08'dir. Her seferinde mesaj 1 kazanır. En iyi çözücü çıktıyı göz ardı eder ve 0.6 olasılıkla doğru cevap verir.
:::

::: solution exr:cnvs-erasure-bound
1. $C = 0.6$'dır, bu yüzden sınır $1 - \frac{0.6}{0.75} - \frac1{750} = 0.1987$'dir.
2. Burada $M = 2^{10}$ ve $R = 1$'dir, sınır da $1 - 0.6 - 0.1 = 0.3$'tür. Kesin değer: ulaşan bir bit doğrudur ve kaybolan bir bit $\frac12$ olasılıkla doğru tahmin edilir. Demek ki her bit $1 - \frac\alpha2 = 0.8$ olasılıkla, blok ise $0.8^{10} = 0.107$ olasılıkla doğrudur. Hata 0.893'tür.
:::

::: solution exr:cnvs-equality
1. @thm:cnvs-fano teoreminin ispatında iki kestirim vardır. Birincisi $H(E \mid \hat X) \le H(E)$'dir. Bu, ancak ve ancak $E$ ve $\hat X$ bağımsızsa (@thm:entr-conditioning), yani pozitif olasılıklı her $\hat x$ için $\hat X = \hat x$ verildiğinde hata $e$ ise bir eşitliktir. $0 < e$ olduğundan, o zaman böyle her $\hat x$ için $E = 1$ olayının olasılığı pozitiftir. İkinci kestirim, ancak ve ancak böyle her $\hat x$ için, $E = 1$ ve $\hat X = \hat x$ verildiğinde $X$'in dağılımının entropisi $\log (k - 1)$ ise bir eşitliktir. @thm:entr-bounds gereğince o zaman bu dağılım öteki $k - 1$ harf üzerinde düzgündür. İki koşul birlikte iddiadır.
2. $Y$, $1 - e$ olasılıkla $X$ değerini, öteki harflerin her birini $\frac e{k - 1}$ olasılıkla alsın ve $\hat X = Y$ olsun. O zaman $H(X \mid Y) = H(X \mid \hat X)$'tir. $X$ de $Y$ de düzgün dağılır, bu yüzden $Y = y$ verildiğinde $X$'in dağılımı aynı türden bir satırdır ve madde 1 uygulanır.
:::

::: solution exr:cnvs-list
1. @thm:mutu-data-processing gereğince $H(X \mid Y) \le H(X \mid \Lambda)$'dır. $X \notin \Lambda$ ise $E = 1$, değilse $E = 0$ olsun. Metindeki gibi $H(X \mid \Lambda) = H(E \mid \Lambda) + H(X \mid E, \Lambda)$ ve $H(E \mid \Lambda) \le h(e)$'dir. $E = 0$ ise $X$, listedeki $L$ harften biridir. $E = 1$ ise öteki $k - L$ harften biridir. Demek ki $H(X \mid E, \Lambda) \le (1 - e) \log L + e \log (k - L)$'dir.
2. $h(e) \le 1$ ve $k - L \le M$ eşitsizliklerini kullanırız. O zaman $\log M - I(X; Y) \le 1 + \log L + e (\log M - \log L)$'dir. $e$ için çözün.
3. $1 - \frac{3 + 1}{\log 100} = 1 - \frac4{6.644} = 0.398$.
:::

::: solution exr:cnvs-best-error
1. Pozitif olasılıklı bir $y$ değeri sabitleyin ve $\mu$, $Y = y$ verildiğinde bir harfin en büyük olasılığı olsun. Pozitif olasılıklı her harf için $\log \frac1{p(x \mid y)} \ge \log \frac1\mu$'dür, bu yüzden $H(X \mid Y = y) \ge \log \frac1\mu$'dür. $-\ln \mu \ge 1 - \mu$ olduğundan $\log \frac1\mu \ge (1 - \mu) \log e$'dir. Burada $1 - \mu$, bu $y$ için en iyi tahminin hatasıdır. $y$ üzerinden ortalama $H(X \mid Y) \ge e^* \log e$ verir. İspat harfleri hiçbir zaman saymaz. Sayılabilir sonsuz bir alfabe için de en büyük $\mu$ olasılığı vardır, çünkü herhangi bir pozitif sayının üstünde olasılığı olan ancak sonlu sayıda harf bulunabilir.
2. $X_1 = 0$ olsun. $n \ge 2$ için $X_n$, $1 - \frac1n$ olasılıkla 0 olsun, aksi hâlde $\{1, \ldots, 2^{n^2}\}$ üzerinde düzgün dağılsın. 0 tahmininin hatası $\frac1n$'dir. 0 dışındaki harflerin entropiye katkısı $\frac1n \log (n \, 2^{n^2}) \ge \frac1n \cdot n^2 = n$'dir. Demek ki $H(X_n) \ge n$'dir.
3. Teoremin sınırı $\log (k - 1)$'i içerir ve burada $k = 2^{n^2} + 1$, $n$ ile büyür. $X_n$'nin dağılımının, kesin 0 harfinin dağılımından uzaklığı $\frac1n$'dir. Demek ki sonsuz bir alfabede dağılımlar toplam varyasyona göre yakınsarken entropileri $\infty$'a gidebilir.
:::

::: solution exr:cnvs-average-maximal
1. $a = 0$ ise bütün hatalar 0'dır ve herhangi $\lceil \frac M2 \rceil$ mesajı tutarız. $a > 0$ olsun. $M'$ mesajın hatası $2a$'nın üstündeyse hataların toplamı $Ma \ge M' \cdot 2a$'dır ve $M' > 0$ ise eşitsizlik kesindir. Demek ki $M' < \frac M2$'dir ve $\frac M2$'den çok mesajın hatası en çok $2a$'dır. Bunların $\lceil \frac M2 \rceil$ tanesini kod kelimeleriyle birlikte tutun. Eski çözücü çıkarılmış bir mesajın adını verirse yenisi 0 cevabını verir. Tuttuğumuz mesajların hataları değişmez.
2. $M_n \ge 2^{nR}$ olan $(n, M_n)$ kodlarının ortalama hataları $a_n \to 0$ ve $0 \le R' < R$ olsun. Madde 1 gereğince, en az $2^{nR - 1}$ mesajlı ve en büyük hataları en çok $2a_n \to 0$ olan kodlar vardır. $n \ge \frac1{R - R'}$ için $nR - 1 \ge nR'$'dür. Sonlu sayıdaki daha küçük $n$ için yeterince mesajı olan herhangi bir kod alın. Demek ki $R'$ ulaşılabilirdir. Tersine, ulaşılabilir bir oranın ortalama hataları 0'a yakınsar, çünkü ortalama en çok maksimum kadardır.
:::

::: solution exr:cnvs-source
1. $F$ dosya olsun. Tahmin $F$'den elde edilir, bu yüzden $X^n \to F \to \hat X^n$ bir Markov üçlüsüdür. $X^n$'nin alfabesinin $k^n$ harfi vardır. @thm:cnvs-fano gereğince $H(X^n \mid F) \le 1 + e \, n \log k$'dir. Ayrıca $H(X^n) = nH$ ve $I(X^n; F) \le H(F) \le nR$'dir. Demek ki $nH \le nR + 1 + e \, n \log k$'dir.
2. $h(0.11) = 0.4999$ ve $\log k = 1$'dir. Sınır $0.4999 - 0.4 - 0.001 = 0.0989$'dur.
:::

::: solution exr:cnvs-erasure-feedback
1. $S_k$, parametresi $1 - \alpha$ olan $k$ bağımsız geometrik değişkenin toplamıdır. Bunlardan birinin ortalaması $\frac1{1 - \alpha}$, varyansı $\frac\alpha{(1 - \alpha)^2}$'dir. Demek ki ortalama $\frac k{1 - \alpha}$ ve varyans $\frac{k \alpha}{(1 - \alpha)^2}$'dir.
2. Hata, $S_k > n$ demektir. Ortalamadan uzaklık $n - \frac k{1 - \alpha} \ge \frac{n (1 - \alpha - R)}{1 - \alpha} > 0$'dan büyüktür. @thm:chebyshev-inequality gereğince olasılık en çok şudur:
$$ \frac{k \alpha}{(1 - \alpha)^2} \cdot \frac{(1 - \alpha)^2}{n^2 (1 - \alpha - R)^2} \le \frac{\alpha R}{n (1 - \alpha - R)^2} . $$
Demek ki $1 - \alpha$ kapasitesinin altındaki bütün oranlar, geri beslemeyle, bu basit planla ulaşılabilirdir.
3. Sınır $\frac{0.4 \cdot 0.5}{1000 \cdot 0.01} = 0.02$'dir. $R = 0.7 > C = 0.6$ için her geri beslemeli kodun hatası en az $1 - \frac{0.6}{0.7} - \frac1{700} = 0.141$'dir.
:::

::: solution exr:cnvs-uniform-gap
1. $D(p \,\Vert\, u) = \sum_x p(x) \log (k \, p(x)) = \log k - H(p)$. Alt sınır @thm:mutu-pinsker teoremidir. $H(u) = \log k$ olduğundan üst sınır @thm:cnvs-continuity teoremidir.
2. @exr:mutu-chi-square alıştırmasının 2. maddesinde $q = u$ ve $q_0 = \frac1k$ alın.
3. Alt sınır $\frac{0.0002}{\ln 2} = 0.00029$'dur. Üst sınırlar $h(0.01) + 0.01 \log 3 = 0.0966$ ve $\frac{8 \cdot 0.0001}{\ln 2} = 0.00115$'tir. Düzgün dağılımın yakınında ikincisi çok daha iyidir, çünkü entropi en büyük değerinde yassıdır. Süreklilik sınırı ise, entropinin dik olduğu, kesin bir harfe yakın dağılımlara da hizmet etmek zorundadır.
:::

::: solution exr:cnvs-noisy-scale
1. $m$ mesajı ağır paranın numarasıdır, dolayısıyla $M = N$'dir. Hangi paraların hangi kefede durduğuna plan ve önceki sonuçlar karar verir. Demek ki bunlar $m$ ile birlikte gerçek cevabı belirler: “sol”, “sağ” ya da “eşit”. Bu, $x_i = f_i(m, y^{i-1})$ girdi harfidir. Çıktı harfi, terazinin gösterdiğidir.
2. Kanalın üç harfi vardır ve her satırın elemanları bir sırayla $1 - \varepsilon, \frac\varepsilon2, \frac\varepsilon2$'dir. Satır entropisi $h(\varepsilon) + \varepsilon$'dur. Kanal simetriktir, bu yüzden @thm:cpty-symmetric gereğince $C = \log 3 - h(\varepsilon) - \varepsilon$'dur. $\varepsilon = 0.1$ için bu $1.585 - 0.469 - 0.1 = 1.016$'dır.
3. @thm:cnvs-feedback gereğince $0.1 \ge 1 - \frac{nC + 1}{\log 1000}$'dir. Demek ki $n \ge \frac{0.9 \cdot 9.966 - 1}{1.016} = 7.84$'tür ve en az 8 tartma gerekir. Terazi hatasızsa $n$ sonuç en çok $3^n$ parayı birbirinden ayırt edebilir ve $3^6 = 729 < 1000$'dir. Demek ki cevabın her zaman doğru olması gerekiyorsa en az 7 tartma gerekir.
:::

::: solution exr:cnvs-good-bits
1. $j$ numaralı bit yanlışsa blok yanlıştır, bu yüzden $b_j \le e$'dir ve ortalama $b \le e$ sağlar. @thm:union-bound gereğince $e \le \sum_j b_j = kb$'dir.
2. $e = 1 - 0.999^{1000} = 0.632$. $kb$ sınırı 1'dir.
3. Bit hatası $b$ olarak kalır, çünkü her parçada yanlış bitlerin ortalama payı aynıdır. Parçalar kanalı bağımsız olarak kullanır, bu yüzden hepsi $(1 - e)^N$ olasılıkla doğrudur. Blok hatası $1 - (1 - e)^N$'dir ve $e > 0$ ise 1'e yakınsar. Demek ki evet. 1'e yakın bir blok hatası, yalnızca uzun mesajlarda birkaç yanlış bit olduğu anlamına gelebilir. Kapasitenin üstündeki oran için @prop:cnvs-bit-error daha fazlasını söyler, çünkü orada bitlerin kendileri kötüdür.
:::

::: solution exr:cnvs-strong-feedback
$m$ mesajını sabitleyin. O zaman $X_i = f_i(m, Y^{i-1})$ önceki çıktıların bir fonksiyonudur ve çıktı kelimesinin dağılımı @eq:cnvs-feedback-law içindeki $P(y^n \mid m)$'dir. $g$, $y^{i-1}$'in herhangi bir fonksiyonu olsun. $Y^{i-1} = y^{i-1}$ verildiğinde $x = X_i$ harfi sabittir ve $Y_i$'nin dağılımı $W_x$'tir, bu yüzden
$$ \mathbb{E}[g(Y^{i-1}) U_i] = \sum_{y^{i-1}} \mathbb{P}(Y^{i-1} = y^{i-1}) \, g(y^{i-1}) \sum_y W(y \mid x) \big( i(x; y) - D(W_x \,\Vert\, q^*) \big) = 0 , $$
çünkü iç toplam, $i(x; Y)$'nin ortalaması eksi kendisidir. $W(y \mid x) = 0$ olan terimler dışarıda bırakılır. $g = 1$ için bu $\mathbb{E}[U_i] = 0$ der. $j < i$ için $U_j$ değişkeni $Y^{i-1}$'in bir fonksiyonudur, bu yüzden $g = U_j$ bize $\mathbb{E}[U_j U_i] = 0$ verir. Kareyle alınan aynı toplam $\mathbb{E}[U_i^2] \le V$ verir. Demek ki $U_1 + \cdots + U_n$'nin ortalaması 0, varyansı en çok $nV$'dir.

$B_m$, $P(y^n \mid m) > 2^{n (C + \delta)} Q(y^n)$ olan kelimelerin kümesi olsun. Bu küme üzerinde $\sum_i i(X_i; Y_i) > n (C + \delta)$'dır. Her $i$ için $D(W_{X_i} \,\Vert\, q^*) \le C$ olduğundan bu, $\sum_i U_i > n \delta$ olmasını zorunlu kılar. @thm:chebyshev-inequality gereğince $B_m$'nin olasılığı en çok $\frac V{n \delta^2}$'dir. $B_m$'nin dışında eski akıl yürütme işler: $D_m$ üzerinden toplam en çok $2^{n (C + \delta)} Q(D_m)$'dir ve $Q(D_m)$ sayılarının toplamı en çok 1'dir.
:::

::: solution exr:cnvs-exponent
1. @thm:cnvs-strong-converse teoreminin ispatında $i(x_i; Y_i)$ değişkenleri bağımsızdır ve her biri uzunluğu $c$ olan bir aralıktadır. @thm:hoeffding gereğince toplamlarının, ortalamasının en az $n \delta$ üstünde olma olasılığı en çok $e^{-2 (n \delta)^2 / (n c^2)} = e^{-2 n \delta^2 / c^2}$'dir. Bu, Chebyshev sınırının yerine geçer ve başka hiçbir şey değişmez.
2. $0 < \delta < R - C$ olan herhangi bir $\delta$ alın ve $E$, $R - C - \delta$ ile $\frac{2 \delta^2 \log e}{c^2}$'den küçük olanı olsun. İkisi de pozitiftir. 0.1 gürültüsü için $i$'nin iki değerinin farkı $c = \log 9 = 3.170$'tir. $R = 0.75$ için aralık $R - C = 0.219$'dur. İki sayı $\delta = 0.2067$ için eşittir ve o zaman $E = 0.01227$'dir. $n = 1000$ için sınır $2 \cdot 2^{-12.27} = 0.00041$'dir. Metindeki tabloda 0.0214 vardır ve bu, yaklaşık 50 kat büyüktür.
3. Kodun $M_0 = 2^{n R_0}$ mesajı olsun. $M = 2^{nR}$ mesaj olana kadar (bir tam sayıya yukarı yuvarlanmış olarak ve $R$ kesin oran olmak üzere) herhangi kod kelimeleriyle mesajlar ekleyin. Çözücü aynı kalır ve hiçbir zaman yeni bir mesajın adını vermez. Eski mesajların her birinin başarısı en az $\frac12$'dir. Demek ki ortalama başarı en az $\frac{M_0}M \cdot \frac12 = \frac12 \cdot 2^{-n (R - R_0)}$'dır. Bölüm 9, her $R_0 < C$ ve bütün büyük $n$'ler için böyle kodlar verir.
:::

::: solution exr:cnvs-state-feedback
1. $m$ mesajı düzgün dağılsın ve $X_i$, $i$ numaralı girdi harfi olsun. $\lambda_i$, $X_i$'nin 0 ya da 1 olma olasılığı olsun. Durumun $A$ olduğunu varsayalım. Çıktı, girdi kelimesinin bir fonksiyonudur ve $I(m; Y^n) \le H(Y^n) \le \sum_i H(Y_i)$'dir. $Y_i$ harfi $1 - \lambda_i$ olasılıkla ?'dir, aksi hâlde iki harften biridir, bu yüzden $H(Y_i) \le h(\lambda_i) + \lambda_i$'dir. $B$ durumunda aynı şekilde $h(\lambda_i) + 1 - \lambda_i$ elde ederiz. Kod duruma bağlı değildir, bu yüzden $\lambda_i$'ler aynıdır. $I_A$ ve $I_B$ iki $I(m; Y^n)$ sayısı olsun. O zaman
$$ \frac{I_A + I_B}2 \le \sum_{i=1}^n \Big( h(\lambda_i) + \frac12 \Big) \le \frac32 n . $$
$e_A$ ve $e_B$ iki durumdaki ortalama hatalar olsun. Her durumda @cor:cnvs-uniform-guess gereğince ortalama hata $\frac12 (e_A + e_B) \ge 1 - \frac{3n/2 + 1}{nR}$ sağlar. $R > \frac32$ için bu 0'a yakınsamaz.
2. $n$ çift sayı olsun. 0, 1 harfleri için $\frac n2$ yeri ve 2, 3 harfleri için $\frac n2$ yeri olan bir desen seçin. $\frac n2$ bitlik bir $w$ kelimesi de seçin. $w$'yi birinci tür yerlerde 0 ve 1 olarak, aynı $w$'yi ikinci tür yerlerde 2 ve 3 olarak gönderin. Her durumda alıcı hangi yerlerin kaybolduğunu görür, bu yüzden desen bilinir ve $w$ öteki yerlerde ulaşır. Hata yoktur. Mesajların sayısı $\binom n{n/2} 2^{n/2}$'dir. $n + 1$ binom katsayısının en büyüğü en az $\frac{2^n}{n + 1}$'dir, bu yüzden oran en az $\frac32 - \frac1n \log (n + 1)$'dir. $n$ tek sayıysa son harfi kullanmayın. Demek ki $\frac32$'nin altındaki her oran ulaşılabilirdir. (Küçük $n$ için yeterince mesajı olan herhangi bir kod alın.)
3. *Bir kod.* Önce 0 harfini gönderin. Geri besleme $A$ durumunda 0, $B$ durumunda ?'dir, bu yüzden bundan sonra iki taraf da durumu bilir. $A$ durumunda 0, 1, 2 harfleri 0, 1, ? çıktılarını, $B$ durumunda 2, 3, 0 harfleri 2, 3, ? çıktılarını verir. Bunlar hatasız üç harftir. Demek ki $3^{n - 1}$ mesaj mümkündür ve oran $\frac{n - 1}n \log 3$'tür. *Sınır.* Her durumda çıktının her kullanım için yalnızca üç mümkün harfi vardır, bu yüzden geri beslemeyle de $I(m; Y^n) \le H(Y^n) \le n \log 3$'tür. Her durumda @cor:cnvs-uniform-guess, $\log 3$'ün üstündeki hiçbir oranın ulaşılabilir olmadığını gösterir.

Geri beslemesiz bir gönderici için üçüncü harf olan ? işe yaramaz hâle gelir, çünkü gönderici onu hangi harflerin ürettiğini bilmez.
:::

::: solution exr:cnvs-random-codes
Go'nun `math/rand/v2` paketindeki PCG üretecini, her $M$ için yeniden başlatarak, $(8, 10)$ tohumuyla kullanıyoruz. Sayılar `examples/P5/converse/` içinde kontrol edilir.

1. Oranlar 0.5, 0.6 ve 0.8'dir. Tabloda ortalama hatalar ve alt sınırlar vardır.

| $M$ | ortalama hata | @cor:cnvs-bsc sınırı |
| --- | --- | --- |
| 32 | 0.256 | $-0.262$ |
| 64 | 0.358 | $-0.052$ |
| 256 | 0.581 | 0.211 |

2. Sınır yalnızca son oran için bir şey söyler ve orada gerçek hatanın çok altındadır. Bu kadar kısa bir kod için $\frac1{nR}$ terimi fazla pahalıya gelir.
3. 10 uzunluğu kısadır. İki ya da daha çok bitin değişme olasılığı $1 - 0.9^{10} - 10 \cdot 0.1 \cdot 0.9^9 = 0.264$'tür. $M = 32$ için bir $D_m$ kümesinde ortalama 32 kelime vardır. Bir kod kelimesinden 1 uzaklıkta 10, 2 uzaklıkta 45 kelime vardır. Kod kelimesini ve bu 10 kelimeyi içeren 32 kelimelik bir kümede, 45 kelimeden en çok 21'ine yer vardır. Kapasite uzun kodlar hakkında bir önermedir.
:::

::: solution exr:cnvs-lean-converse
Üç varsayım $nR \le 1 + e \, nR + nC$ verir. $nR > 0$'a böleriz.

```lean
import Mathlib.Tactic

theorem weak_converse_arith (n R C H I e : ℝ) (hn : 0 < n) (hR : 0 < R)
    (hsplit : n * R ≤ H + I) (hfano : H ≤ 1 + e * (n * R))
    (hinfo : I ≤ n * C) : 1 - C / R - 1 / (n * R) ≤ e := by
  have hnR : 0 < n * R := mul_pos hn hR
  have h : 1 - C / R - 1 / (n * R) = (n * R - n * C - 1) / (n * R) := by
    field_simp
  rw [h, div_le_iff₀ hnR]
  linarith
```
:::
