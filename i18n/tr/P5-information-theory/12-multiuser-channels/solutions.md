---
title: Çözümler
source: content/P5-information-theory/12-multiuser-channels/solutions.md
source_hash: "42c5314a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mbch-opening
1. 12 görür. Birinci toplam 1, ikincisi 2'dir. Bir 2, ikinci adımda ikisinin de 1 gönderdiği anlamına gelir. Demek ki Anna'nın kelimesi 00 değil, 11'dir. Onu çıkarın, geriye Eren'in 01 kelimesi kalır.
2. Hayır. (00, 11) ve (11, 00) çiftlerinin ikisi de 11 toplamını verir.
3. Bir bit. Toplam 1 ya da 2'dir ve Anna'nın bitini gösterir.
:::

::: answer chk:mbch-mac
1. $R_2 = 0$'dır. Alıcı Eren'in kelimesini bilir, onu çıkarır ve Anna'nın bitini okur. Demek ki $R_1$, 1 olabilir; daha fazlası olamaz, çünkü Anna'nın $n$ uzunluğunda yalnızca $2^n$ kelimesi vardır.
2. $c \le a + b$ sınırı. $I(X_2; Y) \le I(X_2; Y \mid X_1)$ eşitsizliğini kullanır. Öteki iki sınır, @eq:mbch-corner-chain gereğince, bütün dağılımlar için geçerlidir.
3. $(0, 0)$, $(0.6, 0)$, $(0.6, 0.1)$, $(0.3, 0.4)$ ve $(0, 0.4)$.
4. $a = b = 0$ ve $c = 1$'dir. Demek ki $c > a + b$'dir. Girdiler bağımsız değildir. Birbirinin mesajını bilmeyen iki gönderici bu dağılımı kullanamaz.
:::

::: answer chk:mbch-mac-coding
1. Yanlış bir $X_1^n(m_1)$ kelimesi, $\big( X_2^n(1), Y^n \big)$ çiftinden yalnızca iki kod kitabı bağımsız olduğu için bağımsızdır. $I(X_1; X_2, Y) = I(X_1; Y \mid X_2)$ adımı aynı olguyu bir harf için kullanır.
2. $(1, \frac12)$'de üsler $1 - 1 = 0$, $1 - \frac12 = \frac12$ ve $1.5 - 1.5 = 0$'dır. Demek ki birincisi ve üçüncüsü 0'dır.
3. $\lfloor \frac{100}3 \rfloor = 33$ ve $\lfloor \frac{200}3 \rfloor = 66$ yer. Bir yer artar.
4. Olasılık en çok $2^{-n (H(X) - 4 \varepsilon)}$'dur. Bu, $\varepsilon$ farkıyla, bağımsız bir kelimenin verilen tipik bir $y^n$ kelimesine eşit olması olasılığıdır.
:::

::: answer chk:mbch-mac-converse
1. $H(Y_i \mid Y^{i-1}, m_1, m_2) = H(Y_i \mid X_{1i}, X_{2i})$ eşitliğinde. İki girdi harfi verildiğinde bir çıktı önceki çıktılara bağlı değildir.
2. $0.99 \cdot 2 \cdot 100 \, R_1 - 1 \le 100$, demek ki $R_1 \le \frac{101}{198} < 0.511$'dir.
3. “Bunlar $m_1$'in ve $m_2$'nin fonksiyonlarıdır.” Geri beslemeyle iki harf de $Y^{i-1}$'e, dolayısıyla iki mesaja da bağlıdır. Bağımsız olmaları gerekmez.
4. 0, 1, 2 toplamlarının olasılıkları 0.81, 0.18, 0.01'dir ve $H(Y) = 0.758$'dir. Burada $r = 0.1$ ve $s = 0.18$'dir, demek ki $2 h(r) - s = 0.938 - 0.18 = 0.758$'dir. $\alpha = \beta$ için Gibbs eşitsizliğindeki iki dağılım aynıdır ve eşitlik geçerlidir.
:::

::: answer chk:mbch-gaussian-mac
1. $a = C(3) = 1$, $b = C(12) = 1.850$ ve $c = C(15) = 2$'dir. Köşeler $(1, 1)$ ve $(0.150, 1.850)$'dir.
2. Kısıt, bütün kelime üzerinden toplam içindir. Telefon adımların öteki yarısında 0 gönderir, demek ki bu gücü biriktirmiştir.
3. Sabit $m_2$ için $m_1$ mesajı hâlâ düzgün dağılır, bu yüzden @lem:gchn-product-bound, $e(m_2)$ ortalama hatasıyla uygulanır. Ayrıca iki sinyalin toplamının varyansı, varyansların toplamıdır.
4. $\lambda = \frac3{15} = 0.2$. Oranlar $0.2 \cdot C(15) = 0.4$ ve $0.8 \cdot C(15) = 1.6$'dır.
:::

::: answer chk:mbch-broadcast
1. Birleşim sınırı gereğince. Ayrıca $e \ge \max(e_1, e_2) \ge \frac12 (e_1 + e_2)$'dir, demek ki $e$ toplamın en az yarısıdır. İki alıcı her zaman aynı anda yanılıyorsa tam yarısına eşittir.
2. Evet. $V$, harfini kopyalayan kanaldır.
3. $q = \frac{0.26 - 0.1}{0.8} = 0.2$.
4. $W_1(y \mid x)$ yalnızca $x'$'ye bağlıdır. Demek ki @eq:mbch-degraded eşitliğinin sağ tarafı da öyledir. Ama $z = x''$, $x''$'ye bağlıdır.
:::

::: answer chk:mbch-superposition
1. Hiçbir şey. Yalnızca bulutu bulur.
2. $\beta * p_1 = 0.32$ ve $\beta * p_2 = 0.38$'dir. Oranlar $h(0.32) - h(0.05) = 0.618$ ve $1 - h(0.38) = 0.042$'dir.
3. @eq:mbch-cloud-exponent içindeki $I(U; Y) \ge I(U; Z)$ eşitsizliği. Güçlü alıcının doğru bulutu bulmasını sağlar.
4. Güçlü alıcı için $h(0.11) - 0 = 0.500$, zayıf alıcı için $1 - h(0.1958) = 0.287$.
:::

::: answer chk:mbch-degraded-converse
1. $\log M_1 = H(m_1 \mid m_2)$ eşitliğinde.
2. Noktalı virgülün önüne daha çok değişken koymak bilgiyi azaltmaz. Demek ki $I(m_2; Z_i \mid Z^{i-1}) \le I(m_2, Z^{i-1}; Z_i) \le I(m_2, Z^{i-1}, Y^{i-1}; Z_i)$'dir ve son sayı $I(U_i; Z_i)$'dir.
3. $f_{0.2}(0.469) = h(0.1 * 0.2) = h(0.26) = 0.827$.
4. İki sınırın toplamı her $\beta$ için $1 - h(p_1)$'dir. Demek ki küme, @ex:mbch-same-receiver içindeki üçgendir.
:::

::: answer chk:mbch-open
1. Yakındaki alıcı için $C(5) = 1.292$, uzaktaki için $C(\frac5{10}) = 0.292$.
2. $V$'nin yalnızca sonlu sayıda değeri vardır. Demek ki $V + B$'nin yoğunluğu, sonlu sayıda kaydırılmış normal yoğunluğun bir ortalamasıdır.
3. Toplamı 0 ya da 2 olan her yerde iki biti de bilir. Toplamı 1 olan yerlerde bitlerin farklı olduğunu bilir. Bu yerlerin her biri için bir bit eksiktir.
4. Hayır. Kaynağıyla birlikte ifade edilmiştir.
:::

## Alıştırmalar

::: solution exr:mbch-loud-adder
$a = H(Y \mid X_2) = h(0.9) = 0.469$'dur ve $b$ aynıdır. 0, 1, 2 toplamlarının olasılıkları 0.01, 0.18, 0.81'dir, demek ki $c = 0.758$'dir. Köşeler $(0.469, 0.289)$ ve $(0.289, 0.469)$'dur. Bunların hepsi hilesiz bitlerin beşgenindedir, demek ki hiçbir şey eklemez.
:::

::: solution exr:mbch-both-letters
Çıktı iki harfi de gösterir. Demek ki $a = H(X_1)$, $b = H(X_2)$ ve $c = H(X_1) + H(X_2)$'dir. İki üst köşenin ikisi de $(H(X_1), H(X_2))$'dir. En büyük değerler, düzgün dağılımlı harfler için, 2 ve 1'dir. Bölge $0 \le R_1 \le 2$, $0 \le R_2 \le 1$ dikdörtgenidir.
:::

::: solution exr:mbch-star
1. $0.1 \cdot 0.9 + 0.9 \cdot 0.1 = 0.18$. Sonra $0.05 \cdot 0.8 + 0.95 \cdot 0.2 = 0.23$. Sonra $0.25 \cdot 0.7 + 0.75 \cdot 0.3 = 0.4$.
2. @eq:mutu-star gereğince $0.8 \, (1 - 2q) = 0.32$'dir, demek ki $q = 0.3$'tür.
:::

::: solution exr:mbch-erasure-degraded
Evet. $V$, silinti sembolünü korur ve öteki her harfi $v$ olasılıkla siler. O zaman bir harf $Z$'ye $0.7 \, (1 - v)$ olasılıkla ulaşır. Bu, $v = \frac27$ için 0.5'tir.
:::

::: solution exr:mbch-xor
Çıktı bir bittir, demek ki $c \le H(Y) \le 1$'dir ve her beşgende $r_1 + r_2 \le 1$'dir. Hilesiz bitler için $a = H(X_1) = 1$, $b = 1$ ve $c = H(Y) = 1$'dir. Bu tek beşgen bütün üçgendir. Demek ki bölge $R_1 + R_2 \le 1$'dir ve rastgele kodlar ona zaman paylaşımı olmadan ulaşır.
:::

::: solution exr:mbch-equal-rates
Kapasiteler $C_1 = 0.7136$ ve $C_2 = 0.2781$'dir. Güçlü alıcının payı $\lambda$ ise oranlar $\lambda C_1$ ve $(1 - \lambda) C_2$'dir. $\lambda = \frac{C_2}{C_1 + C_2} = 0.280$ için eşittirler ve ortak oran $\frac{C_1 C_2}{C_1 + C_2} = 0.200$'dür.

$\beta = 0.064$ için $\beta * 0.05 = 0.1076$ ve $\beta * 0.2 = 0.2384$ elde ederiz. Oranlar $h(0.1076) - h(0.05) = 0.206$ ve $1 - h(0.2384) = 0.208$'dir. Demek ki iki alıcı da en az 0.206 alır; bu, sırayla konuşmaktakinden yaklaşık $\%3$ fazladır.
:::

::: solution exr:mbch-three-senders
1. Birinci mesaj, öteki iki sinyal gürültüyken, ikincisi, üçüncüsü gürültüyken bulunur:
$$ C\Big( \frac{P_1}{P_2 + P_3 + N} \Big) , \qquad C\Big( \frac{P_2}{P_3 + N} \Big) , \qquad C\Big( \frac{P_3}N \Big) . $$
$1 + \frac s t = \frac{s + t}t$ olduğundan logaritmanın altındaki üç çarpan $\frac{P_1 + P_2 + P_3 + N}{P_2 + P_3 + N}$, $\frac{P_2 + P_3 + N}{P_3 + N}$ ve $\frac{P_3 + N}N$'dir. Çarpımları $1 + \frac{P_1 + P_2 + P_3}N$'dir.
2. $C(\frac{10}{21}) = 0.281$, $C(\frac{10}{11}) = 0.466$ ve $C(10) = 1.730$. Toplam $C(30) = 2.477$'dir.
:::

::: solution exr:mbch-many-senders
1. $m_1, \ldots, m_k$ bağımsız mesajlar ve $v_{ji}$, gönderici $j$'nin $i$ yerindeki harfinin varyansı olsun. Kelimelerin $M_1 \cdots M_k$ toplamının hepsi için @lem:gchn-product-bound lemmasını kullanın ve $Q_i$, ortalaması ve varyansı $Y_i$'ninki olan normal dağılım olsun. Varyans $N + \sum_j v_{ji}$'dir, çünkü mesajlar bağımsızdır. @eq:mbch-gaussian-sum içindeki gibi
$$ (1 - e) \log(M_1 \cdots M_k) - 1 \le \sum_{i=1}^n C\Big( \frac1N \sum_{j=1}^k v_{ji} \Big) \le n \, C\Big( \frac{kP}N \Big) , $$
olur, çünkü $\sum_i \sum_j v_{ji} \le nkP$'dir. Sırayla konuşmada her gönderici zamanın $\frac1k$ parçasını alır ve o sırada gücü $kP$'dir. Demek ki her biri $\frac1k C(\frac{kP}N)$ oranına yaklaşabilir ve toplam $C(\frac{kP}N)$'dir.
2. $k = 10$ için toplam $C(100) = 3.329$'dur ve bir göndericinin payı 0.333'tür. $k = 100$ için toplam $C(1000) = 4.984$'tür ve bir göndericinin payı 0.050'dir. Toplam sınırsızdır, ama yalnızca $\frac12 \log k$ gibi büyür. Bir göndericinin oranı 0'a yakınsar.
:::

::: solution exr:mbch-erasure-receivers
Kanal, @exr:mbch-erasure-degraded içindeki gibi, bozunmuştur. $U \to X \to Y \to Z$ olsun. $E$ biti, $Z$'nin silinip silinmediğini söylesin. $(U, X)$'ten bağımsızdır ve $Z$'den okunabilir. Hiçbir şey silinmemişse $Z = X$'tir. Demek ki
$$ I(U; Z) = I(U; E) + I(U; Z \mid E) = (1 - \alpha_2) \, I(U; X) . $$
Aynı biçimde $I(X; Y \mid U) = (1 - \alpha_1) \, H(X \mid U)$'dur. Buradan $\mathcal{D}$'deki her çift şunu sağlar:
$$ \frac{r_1}{1 - \alpha_1} + \frac{r_2}{1 - \alpha_2} \le H(X \mid U) + I(U; X) = H(X) \le 1 . $$
Üçgen kapalıdır, demek ki @thm:mbch-degraded-converse gereğince bölge onun içindedir. $1 - \alpha_1$ ve $1 - \alpha_2$ iki kapasitesi arasında sırayla konuşmak üçgenin hepsine ulaşır.
:::

::: solution exr:mbch-common-message
Üçlü ulaşılabilir olsun. Alıcı 2 için mesaj olarak $(m_0, m_2)$'yi alın. Alıcı 2 ikisini de bulur. Alıcı 1, $m_1$'i bulur. Hata daha büyük değildir ve oranlar $R_1$ ile en az $R_0 + R_2$'dir. Demek ki $(R_1, R_0 + R_2)$ ulaşılabilirdir. Kapanışlara geçiş bir limittir.

Şimdi $(R_1, R_0 + R_2)$ bölgede olsun. O zaman $\mathcal{D}$'nin kapanışındadır. Demek ki ona istediğimiz kadar yakın $(r_1, r_2) \in \mathcal{D}$ noktaları vardır ve $r_1, r_2 > 0$ alabiliriz. $0 < t < 1$ olsun. $t r_2 = \rho_0 + \rho_2$'yi $R_0$'ın $R_2$'ye oranıyla bölün. @thm:mbch-degraded-coding içindeki süperpozisyon kodunu, her $(m_0, m_2)$ çifti için bir tane olmak üzere $\lceil 2^{n \rho_0} \rceil \cdot \lceil 2^{n \rho_2} \rceil$ bulutla kullanın. Bu sayı en çok $4 \cdot 2^{n t r_2}$'dir ve 4 çarpanı ispattaki limitleri değiştirmez. İki alıcı da bulutu bulur, demek ki ikisi de $m_0$'ı bilir. Buradan $(\rho_0, t r_1, \rho_2)$ ulaşılabilirdir. $t \to 1$ ve $(r_1, r_2) \to (R_1, R_0 + R_2)$ için bu üçlüler $(R_0, R_1, R_2)$'ye yakınsar.
:::

::: solution exr:mbch-feedback-degraded
1. Zincir kuralı gereğince $I(m_1; Y^n, Z^n \mid m_2) = \sum_i I(m_1; Y_i, Z_i \mid U_i)$'dir. $X_i$ verildiğinde $(Y_i, Z_i)$ çifti mesajlara ve önceki çıktılara bağlı değildir. Demek ki her terim en çok $I(X_i; Y_i, Z_i \mid U_i)$'dir. Bu, $I(X_i; Y_i \mid U_i) + I(X_i; Z_i \mid U_i, Y_i)$'dir ve son terim 0'dır, çünkü $Z_i$, $Y_i$'den ayrı bir gürültüyle yapılır.
2. $I(m_2; Z_i \mid Z^{i-1}) \le I(m_2, Z^{i-1}, Y^{i-1}; Z_i) = I(U_i; Z_i)$'dir. Bunları bütün $i$'ler için toplayın.
3. Alıcı 1'in elinde yalnızca $Y^n$ vardır ve $H(m_1 \mid Y^n, Z^n, m_2) \le H(m_1 \mid Y^n) \le 1 + e \log M_1$'dir. Demek ki madde 1, $(1 - e) \log M_1 - 1 \le \sum_i I(X_i; Y_i \mid U_i)$ verir ve madde 2, $(1 - e) \log M_2 - 1 \le \sum_i I(U_i; Z_i)$ verir. Ayrıca $U_i \to X_i \to Y_i \to Z_i$'dir. @thm:mbch-degraded-converse ispatının geri kalanı değişmez. Geri beslemeli oranlar $\mathcal{D}$'nin kapanışındadır ve bu, geri beslemesiz bölgedir.
:::

::: solution exr:mbch-adder-zero-error
1. $n = 1$ için bir kelime bir bittir. Hatasız olması için bir göndericinin kelimeleri farklı olmalıdır, demek ki $M_1, M_2 \le 2$'dir. $M_1 = M_2 = 2$ için iki gönderici de iki biti kullanır ve $(0, 1)$ ile $(1, 0)$ çiftlerinin toplamı aynıdır. Demek ki $M_1 M_2 \le 2$'dir.
2. $\frac n2$ turda Anna'nın $2^{n/2}$, Eren'in $3^{n/2}$ mesajı vardır. Demek ki çift $(\frac12, \frac12 \log 3) = (0.5, 0.792)$'dir ve toplamı 1.292'dir. Beşgenin içinde, $R_1 + R_2 = 1.5$ kenarının altındadır.
:::

::: solution exr:mbch-power-target
$t = 1$ için $C(t) = \frac12$'dir. Demek ki $10 (1 - \alpha) = 10 \alpha + 5$, yani $\alpha = \frac14$'tür. Yakındaki telefon $C(2.5) = 0.904$ alır. Sırayla konuşmada uzaktaki telefon zamanın $0.5 / C(2) = 0.631$ parçasını gerektirir. Yakındaki telefon $0.369 \cdot C(10) = 0.638$ alır.
:::

::: solution exr:mbch-slepian-wolf
**1.** Ortak tipik bir çift için
$$ p(u^n \mid v^n) = \frac{p(u^n, v^n)}{p(v^n)} \ge \frac{2^{-n (H(U, V) + \varepsilon)}}{2^{-n (H(V) - \varepsilon)}} = 2^{-n (H(U \mid V) + 2 \varepsilon)} . $$
Sabit $v^n$ için bu sayıların toplamı en çok 1'dir. Bu, sınırı verir.

**2.** Alıcı, verilen iki sayıya sahip tek ortak tipik $(u^n, v^n)$ çiftini alır. Böyle bir çift yoksa ya da birden fazlaysa vazgeçer. Gerçek çift 1'e yakınsayan bir olasılıkla tipiktir. Bir hatanın üç nedeni daha vardır.

*Yalnızca $u^n$ yanlıştır.* Bir $u^n \ne U^n$ kelimesi, $(U^n, V^n)$'den bağımsız olarak, $\frac1{M_1}$ olasılıkla $U^n$ ile aynı sayıyı alır. Madde 1 gereğince bütün yanlış kelimeler birlikte en çok $2^{n (H(U \mid V) + 2 \varepsilon)} / M_1$ ekler. *Yalnızca $v^n$ yanlıştır.* Bu en çok $2^{n (H(V \mid U) + 2 \varepsilon)} / M_2$ ekler. *İkisi de yanlıştır.* En çok $2^{n (H(U, V) + \varepsilon)}$ tipik çift vardır, çünkü her birinin olasılığı en az $2^{-n (H(U, V) + \varepsilon)}$'dur. Bunların her biri $\frac1{M_1 M_2}$ olasılıkla doğru iki sayıya sahiptir.

Küçük $\varepsilon$ için üç sınır da 0'a yakınsar. Demek ki her $n$ için, hatası ortalamanın üstünde olmayan $f_1$ ve $f_2$ fonksiyonları vardır ve bu hata 0'a yakınsar.

**3.** $F_1 = f_1(U^n)$ ve $F_2 = f_2(V^n)$ olsun, hata da $e$ olsun. Fano eşitsizliği gereğince, $\delta_n = \frac1n + e \log(|\mathcal{U}| |\mathcal{V}|) \to 0$ ile, $H(U^n, V^n \mid F_1, F_2) \le n \delta_n$'dir. Şimdi $F_1$, $U^n$'nin; $F_2$, $V^n$'nin bir fonksiyonudur. Demek ki
$$ \log M_1 \ge H(F_1 \mid V^n) = H(U^n \mid V^n) - H(U^n \mid F_1, V^n) \ge n H(U \mid V) - n \delta_n . $$
$M_2$ için sınır aynıdır. Ayrıca
$$ \log(M_1 M_2) \ge H(F_1, F_2) = H(U^n, V^n) - H(U^n, V^n \mid F_1, F_2) \ge n H(U, V) - n \delta_n . $$
$n$'ye bölün. $\log M_j \le n R_j + 1$ olduğundan $n \to \infty$ için üç sınır çıkar.

**4.** $V = 0$ ise $U = 0$'dır. Olasılığı $\frac23$ olan $V = 1$ durumunda $U$ hilesiz bir bittir. Demek ki $H(U \mid V) = \frac23$'tür ve aynı biçimde $H(V \mid U) = \frac23$'tür. Sınırlar $R_1, R_2 \ge 0.667$ ve $R_1 + R_2 \ge \log 3 = 1.585$'tir.
:::

::: solution exr:mbch-source-pair
1. İkisi de bitlerini olduğu gibi gönderir. Toplam $(0, 0)$ için 0, $(0, 1)$ için 1, $(1, 1)$ için 2'dir. $(1, 0)$ çifti ortaya çıkmaz, demek ki toplam çifti gösterir.
2. Sayılar, @exr:mbch-slepian-wolf, madde 3 gereğince, $R_1 + R_2 \ge 1.585$ gerektirir. Toplayıcının bölgesinde ise @ex:mbch-adder-region gereğince $R_1 + R_2 \le 1.5$'tir.
3. Teorem bağımsız mesajlar hakkındadır. Burada $U^n$ ve $V^n$ bağımlıdır, iki girdi harfi de öyledir. Toplamın dağılımı 0, 1, 2 üzerinde düzgün olabilir. Bağımsız girdiler için toplamın en çok 1.5 biti vardır. Bu örnek Cover, El Gamal ve Salehi'nindir [@covergamalsalehi1980].
:::

::: solution exr:mbch-gerber-words
1. Daha çok koşul entropiyi azaltır, demek ki $H(Z_i \mid Z^{i-1}, U) \ge H(Z_i \mid Y^{i-1}, Z^{i-1}, U)$'dur. $(Y^{i-1}, U)$ verildiğinde $Z^{i-1}$ kelimesi yalnızca $B^{i-1}$'e bağlıdır ve bu bitler $(U, Y^n, B_i)$'den bağımsızdır. Demek ki sağ taraf $H(Z_i \mid Y^{i-1}, U)$'dur.
2. $Y_i$ biti için @lem:mbch-gerber, madde 2'yi, $U$'nun yerine $(Y^{i-1}, U)$ ile kullanın. $B_i$ gürültüsü bütün bu değişkenlerden bağımsızdır. Madde 1 ile birlikte bu şunu verir:
$$ H(Z^n \mid U) \ge \sum_{i=1}^n H(Z_i \mid Y^{i-1}, U) \ge \sum_{i=1}^n f_q\big( H(Y_i \mid Y^{i-1}, U) \big) . $$
$f_q$ fonksiyonu dışbükeydir. @prop:jensen-finite gereğince toplam, $f_q$'nun, bağımsız değişkenlerinin ortalamasındaki değerinin en az $n$ katıdır; zincir kuralı gereğince bu ortalama $\frac1n H(Y^n \mid U)$'dur.
3. $Y_i$'ler $\mathbb{P}(Y_i = 1) = w \le \frac12$ ile bağımsız olsun. O zaman $\frac1n H(Y^n) = h(w)$'dir ve $Z_i$'ler, $\frac1n H(Z^n) = h(w * q) = f_q(h(w))$ ile bağımsızdır. $w$, 0'dan $\frac12$'ye giderken $h(w)$ değeri $[0, 1]$'i dolaşır.
:::

::: solution exr:mbch-z-search
**1.** $V$, 0 ve 1 harfleri için $v_0$ ve $v_1$ olasılıkla 1 çıktısını versin. 0 girdisi her zaman $Y = 0$ verir, demek ki $v_0 = 0.1$'dir. 1 girdisi $e \cdot 0.1 + (1 - e) v_1 = 0.9$ vermelidir. $e = 1$ için bu olanaksızdır. $e < 1$ için $v_1 = \frac{0.9 - 0.1 e}{1 - e}$ demektir. Bu negatif değildir ve ancak ve ancak $0.9 - 0.1 e \le 1 - e$, yani $e \le \frac19$ ise en çok 1'dir.

**2.** Bir bulutta 1 harfinin olasılığı $x$ olsun. O zaman bu bulutun içinde $I(X; Y)$, $h(x (1 - e)) - x h(e)$'dir. Aşağıdaki fonksiyon iki bulutun parçalarını toplar.

```go file=examples/P5/networks/networks.go region=search
// Search returns the hull of the rates of superposition codes with two
// clouds. The strong channel loses a 1 with the chance e, and the weak one is
// binary symmetric with the noise p. In the two clouds the letter 1 has the
// chances s and t, and the second cloud has the weight u/m.
func Search(e, p float64, m int) []Point {
    strong := make([]float64, m+1) // I(X;Y) if 1 has the chance i/m
    for i := range strong {
        x := float64(i) / float64(m)
        strong[i] = H(x*(1-e)) - x*H(e)
    }
    all := []Point{{0, 0}}
    for i := range m + 1 {
        for j := i; j <= m; j++ {
            s, t := float64(i)/float64(m), float64(j)/float64(m)
            for k := range m + 1 {
                u := float64(k) / float64(m)
                r1 := (1-u)*strong[i] + u*strong[j]
                r2 := H(Star((1-u)*s+u*t, p)) - (1-u)*H(Star(s, p)) - u*H(Star(t, p))
                all = append(all, Point{r1, r2}, Point{0, r2})
            }
        }
    }
    return Hull(all)
}
```

**3.** $m = 100$ ile arama, güçlü alıcı için şu oranları verir:

| $R_2$ | bulutlarla $R_1$ | sırayla konuşmayla $R_1$ |
| --- | --- | --- |
| 0.1 | 0.6379 | 0.6192 |
| 0.2 | 0.5102 | 0.4755 |
| 0.3 | 0.3781 | 0.3319 |
| 0.4 | 0.2375 | 0.1882 |

Sırayla konuşma 0.7628 ve 0.5310 kapasitelerini kullanır. Aramanın bütün çiftleri @thm:mbch-degraded-coding gereğince bölgededir ve bölge dışbükeydir. Demek ki örtü, bilgisayarın yuvarlaması dışında, bölge için bir alt sınırdır. Daha fazlasının olanaklı olmadığını ispatlamaz. Aramada yalnızca bir ızgara ve $U$'nun yalnızca iki değeri vardır, ifade edilen sınır ise üç değere kadar izin verir.
:::

::: solution exr:mbch-lean-star
Birinci iddianın iki tarafı da polinomdur ve `ring` onları karşılaştırır. İkinci iddia için $a * b - a = b (1 - 2a)$, $a * b - b = a (1 - 2b)$ ve $\frac12 - a * b = \frac12 (1 - 2a)(1 - 2b)$ kullanın. Üçü de negatif olmayan sayıların çarpımıdır.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic

def bstar (a b : ℝ) : ℝ := a * (1 - b) + (1 - a) * b

theorem bstar_assoc (a b p : ℝ) : bstar a (bstar b p) = bstar (bstar a b) p := by
  unfold bstar
  ring

theorem bstar_bounds (a b : ℝ) (ha₀ : 0 ≤ a) (ha : a ≤ 1 / 2)
    (hb₀ : 0 ≤ b) (hb : b ≤ 1 / 2) :
    max a b ≤ bstar a b ∧ bstar a b ≤ 1 / 2 := by
  have h₁ : 0 ≤ b * (1 - 2 * a) := mul_nonneg hb₀ (by linarith)
  have h₂ : 0 ≤ a * (1 - 2 * b) := mul_nonneg ha₀ (by linarith)
  have h₃ : 0 ≤ (1 - 2 * a) * (1 - 2 * b) :=
    mul_nonneg (by linarith) (by linarith)
  unfold bstar
  exact ⟨max_le (by nlinarith) (by nlinarith), by nlinarith⟩
```
:::
