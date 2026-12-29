---
title: Çözümler
source: content/P5-information-theory/11-rate-distortion/solutions.md
source_hash: "0b719df3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ratd-opening
1. Simetri gereğince her yer aynı olasılıkla yanlıştır. Öteki dört bitten en az 3'ü $x_1$'den farklıysa karar $x_1$'e karşı çıkar. Bunun olasılığı $\frac{4 + 1}{16} = 0.3125$'tir. Birinci planın payı $\frac{4}{5} \cdot \frac12 = 0.4$'tür.
2. En iyi tahmin her zaman yazıdır. 0.1 olasılıkla yanlıştır.
3. $V_0 = \frac14$ ve $V_1 = \frac34$'tür. Toplam $(\frac34)^2 + (\frac14)^2 = \frac{10}{16} = 0.625$ yanlış bittir.
:::

::: answer chk:ratd-function
1. En yakın cevapların bozulmaları 0, 1, 0'dır, demek ki $D_{\min} = \frac13$'tür. 1 cevabının ortalaması $\frac{0 + 1 + 4}3 = \frac53$'tür ve 3 cevabının ortalaması aynıdır. Demek ki $D_{\max} = \frac53$'tür.
2. $D_{\min} = D_{\max} = 0$'dır, demek ki bütün $D \ge 0$ için $R(D) = 0$'dır.
3. $2 d(p, W) \le D$ koşulu $d(p, W) \le \frac D2$'dir. Demek ki $R_{\text{yeni}}(D) = R(\frac D2)$'dir.
4. Sabit $\hat x$ cevabının ortalama bozulması $\sum_x p(x) \min_a d(x, a) = D_{\min}$'dir. $D_{\min}$ için ona izin vardır ve $X$ hakkında hiçbir bilgi içermez.
:::

::: answer chk:ratd-examples
1. $p = \frac12$ için $1 - h(\frac14) = 0.189$'dur. $p = \frac14$ için $D = p$'dir, demek ki $R = 0$'dır.
2. $r = p$ ve gürültü 0'dır, demek ki $\hat X = X$'tir. Bilgi $h(p)$'dir.
3. $m = 4$ ile @eq:ratd-uniform gereğince $2 - 1 - \frac12 \log 3 = 0.208$ bit.
4. Hayır. Her yuvarda $1 + 5 = 6$ kelime vardır ve $3 \cdot 6 = 18 < 32$'dir.
:::

::: answer chk:ratd-converse
1. Oran 0.5'tir, demek ki en küçük $D$ payı $\log 6 - h(D) - D \log 5 = 0.5$ denklemini çözer.
2. İlk gösterimin ikinci eşitliğinde: $H(X^n) = \sum_i H(X_i)$. $X_1 = X_2$ tek bir hilesiz bit ve $\hat X = (X_1, X_1)$ olsun. O zaman $I(X^2; \hat X^2) = 1$'dir, ama tek tek iki bilginin toplamı 2'dir.
3. Hayır. $R(D_{\max}) = 0$'dır.
:::

::: answer chk:ratd-coding
1. $I + 3 \varepsilon < R$ olan bir $\varepsilon > 0$'ın seçiminde. O zaman $bM$, $2^{n (R - I - 3 \varepsilon)}$ gibi büyür ve neredeyse her zaman bir satır uyar.
2. Sol taraf $(\frac34)^2 = 0.5625$'tir. Sağ taraf $\frac12 + e^{-1} = 0.868$'dir.
3. Hiçbir şey kötüleşmez. Her tablo ve her kaynak kelimesi için en küçük bozulma, uyan ilk satırın bozulmasını aşmaz. Demek ki aynı sınır geçerlidir.
4. Satırlar en iyi test kanalının çıktısı gibi görünmelidir. $p = 0.2$ olan para ve $D = 0.1$ için en iyi satırlarda birlerin payı $\%20$ değil $\%12.5$'tir. Ayrıca cevaplar kaynak harflerinden başka harfler olabilir.
:::

::: answer chk:ratd-gaussian
1. $\frac12 \log \frac{64}1 = 3$ bit.
2. $D$ 4'e bölünür, demek ki kökü yarıya iner.
3. $a = \frac34$'tür ve $V$ normaldir, varyansı $a \sigma^2 = \frac34$'tür.
4. @thm:ratd-coding yalnızca sonlu alfabeler için ispatlanmıştır. Yuvarlama sonlu bir kaynak ve sonlu sayıda cevap verir; @eq:ratd-gaussian-distortion da hatanın istediğimiz kadar az değiştiğini gösterir.
:::

::: answer chk:ratd-computing
1. $z = \frac19$ ile $Z_r(0) = 0.875 + \frac{0.125}9 = \frac89$ ve $Z_r(1) = \frac{0.875}9 + 0.125 = \frac29$'dur. Demek ki $c_r(0) = 0.8 \cdot \frac98 + 0.2 \cdot \frac19 \cdot \frac92 = 0.9 + 0.1 = 1$ ve $c_r(1) = 0.8 \cdot \frac19 \cdot \frac98 + 0.2 \cdot \frac92 = 0.1 + 0.9 = 1$'dir.
2. @eq:ratd-stop gereğince $0.8132 - \log 1.0007 = 0.8122$ ile 0.8132 arasındadır.
3. $\frac{\log 256}t \le 0.01$, $t \ge 800$ için geçerlidir. Uygulamada @eq:ratd-stop bir çalışmayı genellikle daha erken bitirir.
4. Şimdi $1 + z^2$ ile $2z$'yi karşılaştırırız. $s > 0$ için fark $(1 - z)^2 > 0$'dır. Demek ki “?” işaretinin çarpanı bitlerin çarpanından küçüktür ve bir $s > 0$ eğimi için en iyi dağılım “?” işaretini hiçbir zaman kullanmaz.
:::

::: answer chk:ratd-quantizers
1. $H_\Delta \approx h(X) + \log \frac1\Delta = 2.047 + 3.322 = 5.37$ bit.
2. Hücreler $[0, \frac14)$ ve $[\frac14, 1]$'dir, ortalamaları $\frac18$ ve $\frac58$'dir. İki nokta da $\frac18$ kadar yer değiştirir, demek ki @eq:ratd-lloyd gereğince hata $\frac1{64}$ kadar düşer.
3. $X$'i ve ızgarayı $\sigma$'ya bölün. Hücre numaraları değişmez, bu yüzden entropi aynıdır. Karesel hata $\sigma^2$'ye bölünür ve $\frac{\sigma^2}{D_\Delta}$ değişmez.
:::

::: answer chk:ratd-separation
1. $R(0.1) = 0.531 > 0.5$'tir, demek ki 0.1 her uzunluk için olanaksızdır. $R(0.12) = 0.471 < 0.5$'tir. Süreklilik gereğince 0.12'nin biraz altındaki bir $D$ için de $R(D) < \frac12$'dir ve $\delta = 0.12 - D$ ile madde 1, uzun kelimeler için 0.12 payını verir.
2. $R(D) < 2C$. Madde 1'de kanal kodunun $2n$ kullanımı vardır ve madde 2'de son sınır $2nC$'dir.
3. Kaynak kodu bazı numaraları ötekilerden daha sık verir. Yalnızca bütün numaralar üzerinden ortalama hata küçükse sık görülen numaralar kötü olanlar olabilir.
:::

## Alıştırmalar

::: solution exr:ratd-quarter
1. Oran $\frac12$'dir. Atışların yarısı doğrudur, ötekiler $\frac12$ olasılıkla yanlıştır. Demek ki pay $\frac14$'tür.
2. $R(\frac14) = 1 - h(\frac14) = 0.1887$'dir, demek ki bir milyon atış için, oranda istendiği kadar küçük bir fazlalık dışında, yaklaşık 188 700 bit yeterlidir. Madde 1'in planı 500 000 bit kullanır. Bunların $\%38$'ine ihtiyacımız vardır.
3. @eq:ratd-backward gereğince $r = \frac12$'dir, demek ki $\hat X$ hilesiz bir bittir ve $\mathbb{P}(Z = 1) = \frac14$ ile $X = \hat X \oplus Z$'dir. İleriye doğru okununca bu, her biti $\frac14$ olasılıkla ters çeviren simetrik kanaldır. Bilgisi $H(X) - H(X \mid \hat X) = 1 - h(\frac14)$'tür.
:::

::: solution exr:ratd-dmin
1. Satırların en küçük elemanları 1, 1, 0'dır. Demek ki $D_{\min} = \frac12 + \frac14 = \frac34$'tür. Üç sabit cevabın ortalamaları $\frac12 + \frac34 + \frac24 = \frac74$, $1 + \frac14 + \frac34 = 2$ ve $2 + \frac14 + 0 = \frac94$'tür. Demek ki $D_{\max} = \frac74$'tür.
2. Her test kanalı için $d(p, W) = d'(p, W) + \sum_x p(x) \min_a d(x, a) = d'(p, W) + D_{\min}$'dir. Demek ki $d(p, W) \le D$ ile $d'(p, W) \le D - D_{\min}$ aynı koşuldur ve iki minimum eşittir.
:::

::: solution exr:ratd-zero
1. $\mathbb{E} \, d(X, \hat X) = \mathbb{P}(\hat X \ne X) = 0$, 1 olasılıkla $\hat X = X$ demektir. Demek ki izin verilen her kanal için $I(X; \hat X) = H(X)$'tir.
2. Cevaplar $a$ ve $b$ olsun; $d(1, a) = d(2, a) = d(3, b) = 0$ ve öteki bütün elemanlar 1 olsun. Hasarsız cevap, $X = 3$ olup olmadığını söyler. Demek ki $R(0) = h(\frac13) = 0.918 < \log 3 = 1.585$'tir.
3. Koşul şudur: hiçbir cevabın bozulması iki farklı harf için 0 değildir. Koşul geçerliyse ve $D = 0$ ise cevap harfi belirler, demek ki $H(X \mid \hat X) = 0$ ve $R(0) = H(X)$'tir. Geçerli değilse $a$ cevabı $x_1$ ve $x_2$ için bedelsiz olsun. İkisini de $a$'ya, öteki her harfi hasarsız bir cevaba gönderin. O zaman $H(X \mid \hat X) > 0$ ve $R(0) \le I(X; \hat X) < H(X)$ olur.
:::

::: solution exr:ratd-hamming
1. Tam bir tane 1 içeren kelimeler sütunlar arasındadır, bu yüzden $H$'nin $r$ satırı bağımsızdır. Demek ki $Hx = 0$'ın çözümlerinin boyutu $n - r$'dir. $x$ herhangi bir kelime olsun. $Hx = 0$ ise $x$, $K$'dedir. Aksi durumda bir $i$ için $Hx$, $i$ numaralı sütundur. $x$'in $i$ bitini ters çevirin; yeni kelime $K$'dedir. $K$'nin, $x$'e uzaklığı en çok 1 olan iki kelimesi olsaydı bunların toplamı, $Hz = 0$ olan ve en çok iki tane 1 içeren bir $z \ne 0$ olurdu. O zaman bir sütun sıfırdır ya da iki sütun eşittir. İkisi de yanlıştır.
2. Oran $\frac{n - r}n$'dir. Bir yuvardaki $n + 1$ kelimeden $n$'sinin bir biti yanlış olur. Hataların payı $\frac1n \cdot \frac n{n+1} = \frac1{n + 1} = 2^{-r}$'dir.
3. Fazlalık $n - r - n (1 - h(2^{-r})) = n h(2^{-r}) - r$'dir. $N = 2^r = n + 1$ yazın. O zaman
$$ n h \Big( \frac1N \Big) = \frac nN \log N + \frac{n^2}N \log \frac Nn = r - \frac rN + \frac nN \cdot n \log \Big( 1 + \frac1n \Big) . $$
Demek ki fazlalık, bütün bir blok için $\log e = 1.443$ bite yakınsar. $r = 3$ için 0.805, $r = 10$ için 1.431'dir.
:::

::: solution exr:ratd-erasure-sign
1. $\hat X = x$ ise harf bilinir. Demek ki $H(X \mid \hat X) = \mathbb{P}(\hat X = {?}) \, H(X \mid \hat X = {?}) \le D \log m$ ve $I(X; \hat X) \ge (1 - D) \log m$'dir. Eşitlik için her harfi, ne olursa olsun, $D$ olasılıkla gizleyin. “?” verildiğinde harf hâlâ düzgün dağılır.
2. “?” verildiğinde entropi en çok 1'dir. Demek ki $I \ge h(0.2) - 0.4 = 0.3219$'dur. Eşitlik için “?” verildiğinde harf hilesiz olmalıdır. Bir 1'i her zaman, bir 0'ı ise $\frac14$ olasılıkla gizleyin. O zaman “?” işaretinin olasılığı $0.2 + 0.2 = 0.4$'tür ve iki harfin bundaki payları eşittir. Öteki bedel $0.6 \cdot 0.7219 = 0.4332$'dir. Hangi atışların gizleneceğini seçmek daha ucuzdur.
:::

::: solution exr:ratd-shift
1. $D_{\min} = \min g$'dir ve $g$ değeri en küçük olan sabit bir cevap ona ulaşır. Demek ki bütün $D \ge \min g$ için $R(D) = 0$'dır.
2. Her test kanalı için, $G = \sum_x p(x) g(x)$ ile, $d'(p, W) = d(p, W) + G$'dir. Demek ki $D \ge D_{\min} + G$ için $R'(D) = R(D - G)$'dir.
3. Yeni tablonun satırları $(0, 2)$ ve $(1, 1)$'dir. İki harf için de 0 cevabı en yakın cevaplardan biridir. Demek ki $D_{\min} = \frac12$'dir ve sabit 0 cevabı ona ulaşır. Buradan bütün $D \ge \frac12$ için $R(D) = 0$'dır, eski fonksiyonun ise $[0, \frac12)$ üzerindeki değerleri pozitiftir. Hiçbir kaydırma birini ötekine dönüştürmez.
:::

::: solution exr:ratd-dmax
$D \ge D_{\max}$ ise sabit bir cevaba izin vardır ve $R(D) = 0$'dır. Tersine, $R(D) = 0$ olsun. Minimum vardır, demek ki $d(p, W) \le D$ olan bir $W$ için $I(p, W) = 0$'dır. O zaman @thm:mutu-nonnegative ve @def:mutu-information gereğince $X$ ve $\hat X$ bağımsızdır. $r$, $\hat X$'in dağılımı olsun. Demek ki
$$ D \ge \mathbb{E} \, d(X, \hat X) = \sum_{\hat x} r(\hat x) \sum_x p(x) d(x, \hat x) \ge D_{\max} . $$
Buradan $R$ ancak ve ancak $D_{\max} = D_{\min}$ ise her yerde sıfırdır. Bu, bir $\hat x$ cevabı için $\sum_x p(x) \big( d(x, \hat x) - \min_a d(x, a) \big) = 0$ demektir. Bütün terimler negatif olmayan sayılardır. Demek ki aynı cevap, $p(x) > 0$ olan her harf için en yakın cevaplardan biri olmalıdır.
:::

::: solution exr:ratd-two-sources
1. $W$, cevapları $\hat X_1, \hat X_2$ olan, çift için bir test kanalı ve $D_i = \mathbb{E} \, d_i(X_i, \hat X_i)$ olsun, demek ki $D_1 + D_2 \le D$'dir. @lem:ratd-words içindeki gibi, $X_1$ ve $X_2$'nin bağımsızlığı $I(X_1, X_2; \hat X_1, \hat X_2) \ge I(X_1; \hat X_1) + I(X_2; \hat X_2) \ge R_1(D_1) + R_2(D_2)$ verir. $R_1$ artmadığından $D_1$'i, toplam $D$ olana kadar büyütebiliriz. Öteki yön için $D_1$ ve $D_2$'nin en iyi kanallarını yan yana ve birbirinden bağımsız olarak kullanın. Bilgileri toplanır. Minimum vardır, çünkü $R_1$ ve $R_2$ süreklidir ve $D_1$ kapalı bir aralığı dolaşır.
2. $D = 0.3$ için önce $D_1 \le \frac12$ ve $D_2 \le 0.2$ olsun. Toplam $1 + h(0.2) - h(D_1) - h(D_2)$'dir. $h$ fonksiyonu içbükeydir, demek ki $h(D_1) + h(D_2) \le 2 h(0.15)$'tir ve $D_1 = D_2 = 0.15$ için eşitlik geçerlidir. $D_2 > 0.2$ ise $R_2 = 0$ ve $D_1 < 0.1$'dir, toplam da $1 - h(0.1) = 0.531$'den fazladır. Demek ki $R(0.3) = 1 + h(0.2) - 2 h(0.15) = 0.5022$'dir ve iki para aynı payı alır.

$D = 0.5$ için $D_2 \le 0.2$ ile eşit paylar olanaklı değildir. $D_2 \le 0.2$ için $D_2 < D_1 = 0.5 - D_2$'dir. $h'$ azaldığından $D_2$ büyürse $h(D_2) + h(0.5 - D_2)$ büyür. Demek ki orada $D_2 = 0.2$ en iyisidir. Daha büyük bir $D_2$, $R_2 = 0$'ı azaltmaz, ama $R_1$'i artırır. Demek ki $D_2 = 0.2$, $D_1 = 0.3$ ve $R(0.5) = 1 - h(0.3) = 0.1187$'dir. İkinci para hiç bit almaz.
:::

::: solution exr:ratd-lower-bound
1. $f_c$, $\mathcal{N}(c, D)$'nin yoğunluğu olsun ve $f(x) > 0$ olan yerde $s(x, c) = \log \frac{f_c(x)}{f(x)}$ koyun. O zaman $\mathbb{E} \, 2^{s(X_1, c)} = \int_{f > 0} f_c \le 1$'dir. Teoremdeki gibi, $M$ kelime üzerinden $2^{S(X, c)}$'nin $Y$ toplamının ortalaması en çok $M$'dir. Logaritmanın $M$'deki teğeti $\mathbb{E} \, S(X, c(X)) \le \log M$ verir. Burada
$$ s(x, c) = \log \frac1{f(x)} - \frac12 \log (2 \pi D) - \frac{\log e}{2D} (x - c)^2 . $$
$D' \le D$ hata kareler ortalaması olsun. Demek ki $S$'nin ortalaması şudur:
$$ n h(X_1) - \frac n2 \log (2 \pi D) - \frac{n \log e}2 \cdot \frac{D'}D \ge n h(X_1) - \frac n2 \log (2 \pi e D) . $$
2. Burada $h(X_1) = 0$'dır. Orta noktalarla hata $D = \frac1{12 k^2}$, oran $\log k$'dir. Sınır $\frac12 \log \frac{12 k^2}{2 \pi e} = \log k - \frac12 \log \frac{2 \pi e}{12}$'dir. Demek ki uzaklık *her* $k$ için 0.2546 bittir; bu, @prop:ratd-quarter-bit içindeki sayıdır.
:::

::: solution exr:ratd-uniform-cells
1. Hücrelerin genişlikleri, toplamları 1 olan $w_1, \ldots, w_k$ olsun. $w$ genişliğindeki bir hücre için $(x - c)^2$'nin integrali orta nokta için en küçüktür ve o zaman $\frac{w^3}{12}$'dir. $w^3$ fonksiyonu $[0, 1]$ üzerinde kesin dışbükeydir, bu yüzden bütün $w_i$'ler eşit olmadıkça @prop:jensen-finite eşitsizliği kesindir. $w_i^3$ sayılarının ortalaması en az $\frac1{k^3}$'tür, demek ki hata en az $\frac k{12} \cdot \frac1{k^3} = \frac1{12 k^2}$'dir. Eşitlik ancak ve ancak bütün genişlikler $\frac1k$ ve bütün noktalar orta nokta ise geçerlidir.
2. Noktalar $\frac t2$ ve $\frac{1 + t}2$'dir. Aralarındaki orta $t' = \frac{1 + 2t}4$'tür, demek ki $t' - \frac12 = \frac12 (t - \frac12)$'dir. Her tur $\frac12$'ye olan uzaklığı yarıya indirir. Demek ki yöntem, $0 < t < 1$ olan her başlangıçtan iki hücreli en iyi niceleyiciye gider.
:::

::: solution exr:ratd-laplace
1. $\mathbb{E} \lvert X \rvert = 2 \int_0^\infty \frac x{2b} e^{-x/b} \, dx = b$'dir. $f_c(x) = \frac1{2D} e^{-\lvert x - c \rvert / D}$ olsun. Bu bir yoğunluktur, demek ki $s(x, c) = \log \frac{f_c(x)}{f(x)}$ için $\mathbb{E} \, 2^{s(X, c)} = 1$'dir. Teoremin ispatı $\mathbb{E} \, S(X, c(X)) \le \log M$ verir. Burada $s(x, c) = \log \frac bD + \big( \frac{\lvert x \rvert}b - \frac{\lvert x - c \rvert}D \big) \log e$'dir. $D' \le D$ ortalama mutlak hatasıyla sol taraf $n \log \frac bD + n (1 - \frac{D'}D) \log e \ge n \log \frac bD$'dir.
2. $g$, ölçekleri $b$ ve $D$ olan iki bağımsız Laplace değişkeninin toplamının yoğunluğu olsun. $x \ge 0$ için @thm:convolution-density, $g(x) = \frac1{4bD} \int e^{-\lvert v \rvert / b - \lvert x - v \rvert / D} \, dv$ verir. İntegrali 0'da ve $x$'te böleriz. $A = e^{-x/b}$ ve $B = e^{-x/D}$ ile üç parça şunlardır:
$$ \frac{bD}{b + D} B , \qquad \frac{bD}{b - D} (A - B) , \qquad \frac{bD}{b + D} A . $$
Demek ki $g(x) = \frac14 \Big( \frac{2b}{b^2 - D^2} A - \frac{2D}{b^2 - D^2} B \Big) = \frac{b A - D B}{2 (b^2 - D^2)}$'dir. $V + Z$'nin $x$'teki yoğunluğu şudur:
$$ \frac{D^2}{b^2} \cdot \frac1{2D} B + \Big( 1 - \frac{D^2}{b^2} \Big) g(x) = \frac{D B}{2 b^2} + \frac{b A - D B}{2 b^2} = \frac1{2b} e^{-x/b} . $$
Simetri gereğince bu, negatif $x$ için de geçerlidir. Bu çift geriye doğru kanalın yerini alır: $V$ cevaptır, $X = V + Z$ kaynak harfidir ve $\mathbb{E} \lvert X - V \rvert = \mathbb{E} \lvert Z \rvert = D$'dir.
:::

::: solution exr:ratd-iteration
1. İki $x$ için de $Z_{r_1}(x) = \frac12 (1 + \frac14) = \frac58$'dir. Çarpanlar $\frac85 (\frac23 + \frac13 \cdot \frac14) = \frac65$ ve $\frac85 (\frac23 \cdot \frac14 + \frac13) = \frac45$'tir. Demek ki $r_2 = (\frac35, \frac25)$'tir. Ayrıca $F(r_1) = \log \frac85 = 0.6781$ ve alt sınır $\log \frac85 - \log \frac65 = \log \frac43 = 0.4150$'dir.
2. $Z_{r_2}(0) = 0.6 + 0.1 = 0.7$ ve $Z_{r_2}(1) = 0.15 + 0.4 = 0.55$'tir. Demek ki $F(r_2) = - \frac23 \log 0.7 - \frac13 \log 0.55 = 0.6305$'tir.
3. $h(p) - h(D)$'nin eğimi $- \log \frac{1 - D}D$'dir. $D = \frac15$ için bu $-2$'dir. O zaman @eq:ratd-backward, $r(1) = \frac{1/3 - 1/5}{3/5} = \frac29$ ağırlığını verir. $r = (\frac79, \frac29)$ için $Z_r(0) = \frac79 + \frac1{18} = \frac56$ ve $Z_r(1) = \frac7{36} + \frac29 = \frac5{12}$ elde ederiz. Çarpanlar $\frac23 \cdot \frac65 + \frac13 \cdot \frac14 \cdot \frac{12}5 = 0.8 + 0.2 = 1$ ve $\frac23 \cdot \frac14 \cdot \frac65 + \frac13 \cdot \frac{12}5 = 0.2 + 0.8 = 1$'dir. Demek ki $r$ en iyisidir. Değer $A(2) = \frac23 \log \frac65 + \frac13 \log \frac{12}5 = 0.5964$'tür. Bu aynı zamanda $h(\frac13) - h(\frac15) + 2 \cdot \frac15$'tir.
:::

::: solution exr:ratd-over-erasure
1. $C = 0.7$'dir. $1 - h(D^*) = 0.7$ denklemi $D^* = 0.0532$ verir.
2. Pay $0.3 \cdot \frac12 = 0.15$'tir. @ex:ccth-uncoded içinde kaybolan bir bitin maliyeti 1'dir, yanlış bir bit yasaktır ve silinti kanalı bu hasar için en iyi test kanalıdır. Hataların payı için en iyi test kanalı, küçük hataları bütün bitlere yayar. Silinti kanalı bütün hasarı bitlerin $\%30$'una yükler ve orada tahminin değeri yoktur.
3. Şimdi iki kullanım $1.4 \ge 1 = R(0)$ bite kadar taşır. Demek ki her $\delta > 0$ için uzun kodlar en çok $\delta$ olan bir paya ulaşır. İki kopyalı plan bir biti 0.09 olasılıkla kaybeder, demek ki payı 0.045'tir.
:::

::: solution exr:ratd-water
1. Üs $\frac{\log e}{2 \theta} (2xc - c^2)$'dir. Normal bir değişken için kareye tamamlayarak $\mathbb{E} \, e^{tX} = e^{\sigma^2 t^2 / 2}$ bulunur. $t = \frac c\theta$ ile $\mathbb{E} \, 2^{s(X, c)} = \exp \big( \frac{\sigma^2 c^2}{2 \theta^2} - \frac{c^2}{2 \theta} \big) \le 1$ elde ederiz, çünkü $\sigma^2 \le \theta$'dır.
2. $\sigma_i^2 > \theta$ ise $i$ numaralı sayıya *etkin* deyin. Etkin bir sayı için, @eq:ratd-gaussian-score içindeki $s_i(x, c) = \frac12 \log \frac{\sigma_i^2}\theta + \frac{\log e}2 \big( \frac{x^2}{\sigma_i^2} - \frac{(x - c)^2}\theta \big)$ fonksiyonunu alın; bunun için $\mathbb{E} \, 2^{s_i} = 1$'dir. Ötekiler için madde 1'in fonksiyonunu alın. $S$, $kn$ sayının hepsi üzerinden toplam olsun. Bütün sayılar bağımsızdır, demek ki tablonun her $c$ kelimesi için $\mathbb{E} \, 2^{S(X, c)} \le 1$'dir. @thm:ratd-gaussian içindeki gibi bu, $\mathbb{E} \, S(X, c(X)) \le \log M$ verir.

$E_i$, $i$ numaralı sayının karesel hatasının turlar üzerinden ortalaması olsun, demek ki $\sum_i E_i = E$'dir. $s_i$'nin turlar üzerinden ortalaması etkin bir sayı için $\frac12 \log \frac{\sigma_i^2}\theta + \frac{\log e}{2 \theta} (\theta - E_i)$, ötekiler için $\frac{\log e}{2 \theta} (\sigma_i^2 - E_i)$'dir. İki durumda da bu $\frac12 \log \frac{\sigma_i^2}{D_i} + \frac{\log e}{2 \theta} (D_i - E_i)$'dir. $i$ üzerinden toplayın. $\sum_i D_i = E = \sum_i E_i$ olduğundan son terimler birbirini götürür ve $\frac{\log M}n \ge \sum_i \frac12 \log \frac{\sigma_i^2}{D_i}$ olur.

3. Her etkin sayıya, oranların toplamı en çok verilen oran olacak biçimde, $\frac12 \log \frac{\sigma_i^2}\theta$'nın biraz üstünde bir oran verin. @thm:ratd-gaussian gereğince bütün büyük $n$'ler için hatası $\theta = D_i$ olan kodlar vardır. Ötekiler için, $\sigma_i^2 = D_i$ hatasıyla ve hiç bit kullanmadan, 0 cevabını verin. Her sayının $n$ değerini kendi koduyla saklayın. Hataların toplamı en çok $E$'dir.
4. $\frac12 + \frac12 + \frac14 = \frac54$ olduğundan $\theta = \frac12$'dir. Birinci sayı $\frac12 \log 8 = 1.5$ bit, ikincisi $\frac12 \log 2 = 0.5$ bit alır, üçüncüsü hiçbir şey almaz. Hepsi birlikte her tur için 2 bittir.
:::

::: solution exr:ratd-two-steps
*Birinci sayı.* $R(D_1) = 1 - h(D_1)$ ve $D_1 > 0 = D_{\min}$'dir. Demek ki @cor:ratd-achievable, bir $m$ uzunluğu ve en çok $m (1 - h(D_1) + \delta)$ biti olan, hatalarının ortalama payı en çok $D_1$ olan bir kod verir. $c(X^m)$ onun cevabı olsun.

*Hataların kelimesi.* $Z^m = X^m \oplus c(X^m)$ olsun. $p_i = \mathbb{P}(Z_i = 1)$ ve $\bar p = \frac1m \sum_i p_i \le D_1$ olsun. $\bar p \le D_2$ ise birinci sayı iki iddia için de yeterlidir. Bu yüzden $\bar p > D_2$ olsun.

*Blok için bir test kanalı.* $Z^m$'yi $2^m$ değerli bir harf olarak ele alırız ve hasar olarak yanlış bitlerin payını alırız. $W$, olasılığı $\bar p \le \frac12$ olan para ve $D_2$ bozulması için @thm:ratd-binary teoremindeki en iyi test kanalı olsun. $Z^m$'nin $m$ bitini $W$'nin $m$ bağımsız kullanımından geçirin. $i$ yeri için ortalama bozulma, $p_i$'nin doğrusal bir fonksiyonudur. Demek ki yerler üzerinden ortalama, $\bar p$ için olan ortalama bozulmadır, yani $D_2$'dir. @thm:cpty-n-letters gereğince ve bilgi, girdi dağılımına göre içbükey olduğundan (@thm:mutu-concave-convex),
$$ I(Z^m; \hat Z^m) \le \sum_{i=1}^m I(p_i, W) \le m \, I(\bar p, W) = m (h(\bar p) - h(D_2)) \le m (h(D_1) - h(D_2)) . $$
Son adım $\bar p \le D_1 \le \frac12$ olmasını kullanır. Demek ki blok harfinin oran-bozulma fonksiyonunun $D_2$'deki değeri en çok $m (h(D_1) - h(D_2))$'dir.

*İkinci sayı.* $N$ blok alın. Bunların hata kelimeleri bağımsızdır ve aynı dağılıma sahiptir. @thm:ratd-coding gereğince büyük $N$ için, en çok $Nm (h(D_1) - h(D_2) + \delta)$ biti olan ve $Z$ ile $\hat Z$ cevabı arasındaki ortalama hata payı en çok $D_2 + \delta$ olan bir kod vardır. Birinci sayı şimdi birinci kodun $N$ numarasının listesidir. İki sayıya da sahip olan çözücü $c(X) \oplus \hat Z$ cevabını verir. Bu kelime $X$'ten tam olarak $\hat Z$'nin $Z$'den farklı olduğu yerlerde farklıdır. Demek ki hatalarının payı en çok $D_2 + \delta$'dır. Uzunluk $n = Nm$'dir.

*Maliyet.* İki oranın toplamı $1 - h(D_2) + 2 \delta$'dır. Bu, $2 \delta$ farkıyla $R(D_2)$'dir. Demek ki dolaşmanın limitte hiçbir maliyeti yoktur. $D_1 = \frac14$ ve $D_2 = 0.1$ için oranlar $0.189 + 0.342 = 0.531$'dir.
:::

::: solution exr:ratd-linear
Bu alıştırmayı bu bölüm için hazırladık, bir kitaptan almadık.

1. $a$ ve $a'$, $k$ bitlik, sıfırdan farklı iki farklı kelime olsun ve $aG$, $a_i = 1$ olan $g_i$'lerin toplamı olsun. O zaman $aG$ düzgün dağılır. İki kelimenin yerlerini değiştirebiliriz, bu yüzden bir $i$ için $a_i = 0$ ve $a'_i = 1$ olsun. O zaman öteki bütün $g_j$'lerin her sabit değeri için $a'G$ düzgün dağılır ve $aG$ yalnızca bunlara bağlıdır. Demek ki $aG$ ve $a'G$ bağımsızdır. $N$, $aG$'nin $x$'e uzaklığının en çok $Dn$ olduğu $a \ne 0$ kelimelerinin sayısı olsun. Bu, ikişer ikişer bağımsız olan ve her birinin ortalaması $V$ olan $2^k - 1$ göstergenin toplamıdır. Demek ki $\mathbb{E} N = \mu$ ve $\operatorname{Var} N \le \mu$'dür. @thm:chebyshev-inequality gereğince $\mathbb{P}(N = 0) \le \frac{\operatorname{Var} N}{\mu^2} \le \frac1\mu$'dür.
2. $t = \lfloor Dn \rfloor$ ve $k = \lfloor nR \rfloor$ olsun. @lem:aepr-type-class gereğince $V \ge \frac{2^{n h(t/n) - n}}{(n + 1)^2}$'dir. $\frac tn \to D$ ve $h$ sürekli olduğundan $\mu \ge \frac12 \cdot 2^{k} V$ sınırsız büyür. Her $x$ kelimesi için en yakın kod kelimesinin hata payı, $N > 0$ ise en çok $D$, aksi durumda en çok 1'dir. Demek ki kod ve $x$ üzerinden ortalama pay en çok $D + \frac1\mu$'dür. En az bir kod ortalamanın üstünde değildir.
3. $U$, yakın bir kod kelimesi olmayan kelimelerin kümesi olsun. Yeni kod $K \cup (K + g)$'dir. Bir $y$ kelimesi ancak ve ancak $y + g$, $K$'ye yakınsa $K + g$'ye yakındır. Demek ki $y$ yeni kod için ancak ve ancak $y \in U$ ve $y + g \in U$ ise kötüdür. Düzgün dağılımlı bir $g$ için $y + g$ kelimesi düzgün dağılır. Demek ki yeni payın ortalaması $2^{-n} \sum_{y \in U} Q = Q^2$'dir.
4. $j$, $2^j > n$ olan en küçük tam sayı olsun ve önce $k_0 = \lfloor nR \rfloor - j$ rastgele kelime kullanın. $j \le \log n + 1$ olduğundan $\mu$ sayısı yine sınırsız büyür. Madde 1 gereğince $Q$'nun ortalaması bütün büyük $n$'ler için en çok $\frac1\mu \le \frac12$'dir. Demek ki bir kod için $Q \le \frac12$'dir. Madde 3 gereğince, yeni pay en çok $Q^2$ olacak biçimde bir üreteç ekleyebiliriz. Böyle $j$ adımdan sonra pay en çok $2^{-2^j} < 2^{-n}$'dir. Pay $2^{-n}$'nin bir katıdır, demek ki 0'dır.
5. $k_0 = 506$ için $\mu \approx 2^{1.5} = 2.8$'dir, demek ki $Q \le 0.37$ olabilir. $2^{10} = 1024 > 1000$ olduğundan on üreteç daha yeterlidir. Demek ki 516 üreteç, $2^{1000}$ kelimenin her birine en çok 110 biti yanlış olan bir kod kelimesi verir. Karşıt gereğince bu özelliği olan hiçbir kodun biti $1000 (1 - h(0.11)) = 500.1$'den az değildir.
:::

::: solution exr:ratd-die
1. 3 ve 4 cevaplarının ortalaması $\frac{2 + 1 + 0 + 1 + 2 + 3}6 = 1.5$'tir. 2 ve 5 cevaplarınınki $\frac{11}6$, 1 ve 6 cevaplarınınki $\frac{15}6$'dır. Demek ki $D_{\max} = 1.5$'tir.
2. $A(s)$ için iki sınırın farkı en çok $10^{-7}$ olduğunda dururuz. $(D, R)$ noktaları $(1.4142, 0.0213)$, $(1.0000, 0.3333)$ ve $(0.4222, 1.1419)$'dur. $-1$ eğimi için dağılım yavaş yakınsar ve $D$ ile $R$ sayıları $A(s)$'den daha az kesindir. Yaklaşık üç basamağa kadar doğrudurlar. $-\frac12$ eğimi için yalnızca 3 ve 4 cevapları ortaya çıkar.
3. $r = (0, \frac13, \frac16, \frac16, \frac13, 0)$ ve $2^{-s} = \frac12$ olsun. $x = 1$ için $Z_r = \frac16 + \frac1{24} + \frac1{48} + \frac1{48} = \frac14$, $x = 2$ için $\frac13 + \frac1{12} + \frac1{24} + \frac1{24} = \frac12$, $x = 3$ için $\frac16 + \frac16 + \frac1{12} + \frac1{12} = \frac12$ elde ederiz. Öteki üç değer simetriden çıkar. Çarpanlar şunlardır:
$$ \begin{aligned} c_r(1) &= \frac16 \Big( 4 + 1 + \frac12 + \frac14 + \frac18 + \frac18 \Big) = 1 , \\ c_r(2) &= \frac16 \Big( 2 + 2 + 1 + \frac12 + \frac14 + \frac14 \Big) = 1 , \\ c_r(3) &= \frac16 \Big( 1 + 1 + 2 + 1 + \frac12 + \frac12 \Big) = 1 . \end{aligned} $$
Simetri gereğince bütün çarpanlar 1'dir, demek ki $r$ en iyisidir (@thm:ratd-kkt). O zaman $A(1) = \frac{2 \cdot 2 + 4 \cdot 1}6 = \frac43$'tür. $W^r$ kanalının ortalama bozulmaları $x = 1, 2, 3$ için $\frac{19}{12}$, $\frac7{12}$, $\frac56$'dır. Bu üçünün ortalaması 1'dir. Demek ki $R(1) = \frac43 - 1 = \frac13$'tür.
:::

::: solution exr:ratd-lean
$(1 - ab)^m \le 1 - a + a (1 - b)^m$ eşitsizliğini tümevarımla gösteririz. Adım için $t = (1 - b)^m \in [0, 1]$ olsun ve $1 - ab \ge 0$ ile çarpın. Yeni sağ taraf olan $1 - a + a t (1 - b)$ en az $(1 - ab)(1 - a + at)$ çarpımı kadardır, çünkü fark $ab (1 - a)(1 - t) \ge 0$'dır.

```lean
import Mathlib.Analysis.SpecialFunctions.Exp
import Mathlib.Tactic

theorem many_trials (a b : ℝ) (ha0 : 0 ≤ a) (ha1 : a ≤ 1)
    (hb0 : 0 ≤ b) (hb1 : b ≤ 1) (M : ℕ) :
    (1 - a * b) ^ M ≤ 1 - a + Real.exp (-b * M) := by
  have hb : 0 ≤ 1 - b := by linarith
  have hab : 0 ≤ 1 - a * b := by nlinarith
  have line : ∀ m : ℕ, (1 - a * b) ^ m ≤ 1 - a + a * (1 - b) ^ m := by
    intro m
    induction m with
    | zero => simp
    | succ m ih =>
      have ht : (1 - b) ^ m ≤ 1 := pow_le_one₀ hb (by linarith)
      have hc : 0 ≤ a * b * (1 - a) :=
        mul_nonneg (mul_nonneg ha0 hb0) (by linarith)
      have h1 := mul_le_mul_of_nonneg_right ih hab
      rw [pow_succ, pow_succ]
      nlinarith [mul_nonneg hc (sub_nonneg.mpr ht)]
  have tail : (1 - b) ^ M ≤ Real.exp (-b * M) := by
    calc (1 - b) ^ M ≤ Real.exp (-b) ^ M :=
          pow_le_pow_left₀ hb (Real.one_sub_le_exp_neg b) M
      _ = Real.exp (-b * M) := by rw [← Real.exp_nat_mul, mul_comm]
  have h0 : 0 ≤ (1 - b) ^ M := pow_nonneg hb M
  nlinarith [line M, mul_nonneg (sub_nonneg.mpr ha1) h0]
```

$M = 0$ için $1 \le 1 - a + 1$ der ve bu doğrudur. İspat $M \ge 1$ koşulunu gerektirmez.
:::
