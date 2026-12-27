---
title: "Teorem"
source: content/G5-algebraic-topology/03-van-kampen/03-svk-theorem.md
source_hash: "fd66965e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bir birleşimin grubunu parçaların gruplarından hesaplayan teoremi ispatlar ve kama toplamlarına uygular. İlk test sekiz şeklidir ve @fig:svk-cover onun için kullandığımız iki açık kümeyi gösterir.

::: figure fig:svk-cover {fig=g5-svk-cover width=0.9}
İki açık kümenin birleşimi olarak sekiz şekli. (a) $U$ kümesi, sağ çemberin açık bir yayıyla birlikte sol çemberdir; sol çember üzerine bir deformasyon retraksiyonu vardır. (b) $V$ kümesi, sol çemberin açık bir yayıyla birlikte sağ çemberdir. (c) $U \cap V$ kesişimi, $x_0$'da dört açık yaydan oluşan bir çarpı işaretidir ve büzülebilirdir.
:::

## Teoremin ifadesi

$X$, her biri $x_0$ taban noktasını içeren $U_\alpha$, $\alpha \in A$, açık kümelerinin birleşimi olsun. $\pi_1(U, x_0)$ yerine $\pi_1(U)$ yazın. $U_\alpha \to X$ içerme dönüşümü bir $j_\alpha \colon \pi_1(U_\alpha) \to \pi_1(X)$ homomorfizmasını (@def:fgrp-induced), $U_\alpha \cap U_\beta \to U_\alpha$ içerme dönüşümü de $i_{\alpha\beta} \colon \pi_1(U_\alpha \cap U_\beta) \to \pi_1(U_\alpha)$ homomorfizmasını indükler. @thm:svk-free-product-universal gereğince $j_\alpha$'lar şu homomorfizmayı verir:
$$ \Phi \colon \mathop{\ast}_{\alpha} \pi_1(U_\alpha) \to \pi_1(X) . $$
$\omega \in \pi_1(U_\alpha \cap U_\beta)$ için, $\omega$'yı temsil eden ilmek, onu ister $U_\alpha$'da ister $U_\beta$'da görelim, $X$'te aynı sınıfı verir. Demek ki $j_\alpha i_{\alpha\beta} = j_\beta i_{\beta\alpha}$ olur ve $\Phi$ her $i_{\alpha\beta}(\omega)\, i_{\beta\alpha}(\omega)^{-1}$ elemanını birim elemana gönderir.

::: theorem thm:svk-van-kampen (Seifert ve van Kampen) {lean="none: Mathlib has no theorem of Seifert and van Kampen"}
$X$, yol bağlantılı olan ve $x_0$'ı içeren $U_\alpha$ açık kümelerinin birleşimi olsun.

1. Her $U_\alpha \cap U_\beta$ yol bağlantılıysa $\Phi$ örtendir.
2. Ayrıca her $U_\alpha \cap U_\beta \cap U_\gamma$ yol bağlantılıysa, $\Phi$'nin çekirdeği, bütün $\alpha$, $\beta$ ve $\omega \in \pi_1(U_\alpha \cap U_\beta)$ için $i_{\alpha\beta}(\omega)\, i_{\beta\alpha}(\omega)^{-1}$ elemanlarının $N$ normal kapanışıdır. Demek ki $\Phi$, bir $\bigl( \mathop{\ast}_{\alpha} \pi_1(U_\alpha) \bigr) / N \cong \pi_1(X)$ izomorfizması indükler.

Özel olarak, $U$, $V$ açık olmak üzere $X = U \cup V$ olsun ve $U$, $V$ ve $U \cap V$ yol bağlantılı olsun ve $x_0$'ı içersin. O zaman içerme dönüşümleri şu izomorfizmayı indükler:
$$ \pi_1(U) \ast_{\pi_1(U \cap V)} \pi_1(V) \cong \pi_1(X) . $$
:::

Son cümle iki küme durumudur: üçlü kesişimler $U$, $V$ ya da $U \cap V$'dir ve normal kapanış, $i_{UV}$ ve $i_{VU}$ dönüşümleri için @def:svk-amalgam tanımındaki $N$'dir. Demek ki **Seifert-van Kampen teoremi** iki şey söyler. $\pi_1(X)$'in her elemanı, parçalardaki ilmeklerin sınıflarının bir çarpımıdır. Böyle çarpımlar arasındaki bağıntılar yalnızca açıkça görülenlerdir; bunlar kesişimlerdeki ilmeklerden gelir.

## Örtenlik, Lebesgue sayısıyla

Madde 1, $X$'teki her ilmeğin parçalardaki ilmeklerin bir çarpımı olduğunu söyler. İspat, @fig:svk-factorization içindeki gibi ilmeği kısa parçalara böler.

::: figure fig:svk-factorization {fig=g5-svk-factorization width=0.9}
$U \cup V$'de $x_0$'daki bir $f$ ilmeği; $f(s_1)$, $f(s_2)$ ve $f(s_3)$ noktalarında, her biri $U$'da ya da $V$'de olan dört parçaya bölünmüştür. Kesikli $g_i$ yolları $U \cap V$'de $x_0$'dan $f(s_i)$'ye gider. Her parça, her ucundaki kesikli yolla birlikte, bir kümede $x_0$'da bir ilmektir.
:::

::: proof
Önce 1. maddeyi ispatlarız. $f$, $X$'te $x_0$'da bir ilmek olsun. $f^{-1}(U_\alpha)$ kümeleri kompakt $I$ aralığının bir açık örtüsünü oluşturur. Lebesgue sayısı lemması (@thm:cpt-lebesgue-number) gereğince öyle bir $0 = s_0 < s_1 < \dots < s_m = 1$ bölüntüsü vardır ki her $f([s_{i-1}, s_i])$ bir kümenin içindedir; bu kümeye $U_i$ deriz. $f_i$, $[s_{i-1}, s_i]$ üzerindeki $f$ yolunun tanım kümesi $I$ olacak biçimde ölçeklenmiş hâli olsun. O zaman $f$, $f_1 \cdot f_2 \cdots f_m$'nin bir yeniden parametrizasyonudur, dolayısıyla Kısım 2.2'deki gibi iki ilmek homotoptur.

$f(s_i)$ noktası, yol bağlantılı olan ve $x_0$'ı içeren $U_i \cap U_{i+1}$'dedir. Bu yüzden $0 < i < m$ için, @fig:svk-factorization içindeki gibi, $U_i \cap U_{i+1}$'de $x_0$'dan $f(s_i)$'ye bir $g_i$ yolu vardır. $g_0$ ve $g_m$, $x_0$'daki sabit yol olsun. Her $f(s_i)$ noktasında, sabit yola homotop olan $\bar{g}_i \cdot g_i$'yi araya koyun:
$$ f \simeq (g_0 \cdot f_1 \cdot \bar{g}_1) \cdot (g_1 \cdot f_2 \cdot \bar{g}_2) \cdots (g_{m-1} \cdot f_m \cdot \bar{g}_m) . $$
$i$. çarpan olan $h_i = g_{i-1} \cdot f_i \cdot \bar{g}_i$, $U_i$'de $x_0$'da bir ilmektir. Demek ki $[f] = j_{U_1}[h_1] \cdots j_{U_m}[h_m]$, $\Phi$'nin görüntüsündedir.
:::

## Çekirdek, bir ızgarayla

Madde 2, parçalardaki ilmekler arasındaki her bağıntının kesişimlerden geldiğini söyler. Bir bağıntı bir homotopidir. Bu yüzden ispat, 1. maddenin bir ilmeği böldüğü gibi, bir homotopiyi küçük parçalara böler. Bir $[f] \in \pi_1(X)$ sınıfının *çarpanlara ayrılışı*, biçimsel bir $[h_1] \cdots [h_k]$ çarpımıdır; burada her $h_i$, bir $U_{\alpha_i}$'de $x_0$'da bir ilmektir, $[h_i] \in \pi_1(U_{\alpha_i})$ onun oradaki sınıfıdır ve $X$'te $h_1 \cdots h_k \simeq f$'dir. Demek ki bir çarpanlara ayrılış, serbest çarpımda, $\Phi$ altındaki görüntüsü $[f]$ olan bir kelimedir. İki çarpanlara ayrılıştan biri ötekine, şu iki hamlenin ve terslerinin sonlu bir dizisiyle geçiyorsa bunlara *denk* deyin:

(a) ikisi de aynı $\pi_1(U_\alpha)$'da olduğunda, komşu iki $[h_i][h_{i+1}]$ teriminin yerine $[h_i \cdot h_{i+1}]$ koymak;

(b) $h_i$ ilmeği $U_\alpha \cap U_\beta$'da olduğunda, bir $[h_i] \in \pi_1(U_\alpha)$ terimini $\pi_1(U_\beta)$'nın bir elemanı olarak görmek.

\(a) hamlesi serbest çarpımın elemanını değiştirmez. (b) hamlesi, elemanın $Q = \bigl( \mathop{\ast}_{\alpha} \pi_1(U_\alpha) \bigr) / N$ bölüm grubundaki görüntüsünü değiştirmez, çünkü $i_{\alpha\beta}(\omega)$'nın yerine $i_{\beta\alpha}(\omega)$'yı koyar; burada $\omega$, $h_i$'nin $\pi_1(U_\alpha \cap U_\beta)$'daki sınıfıdır. Demek ki denk çarpanlara ayrılışların $Q$'daki görüntüsü aynıdır. İspatın özü, bir sınıfın herhangi iki çarpanlara ayrılışının denk olduğu iddiasıdır. Madde 2 bundan çıkar. Bir $w$ kelimesi için $\Phi(w) = 1$ ise, $w$ ile boş kelime aşikâr sınıfın iki çarpanlara ayrılışıdır, dolayısıyla $Q$'daki görüntüleri aynıdır. Yani $w \in N$ olur. İddianın ispatının dört adımı vardır.

1. Homotopiyi Lebesgue sayısıyla, her biri bir $U_\alpha$ kümesine giden küçük dikdörtgenlere bölün. Satırları, her köşe en çok üç dikdörtgende olacak biçimde kaydırın (@fig:svk-homotopy-grid).
2. $x_0$'ı her köşenin görüntüsüne, o köşedeki dikdörtgenlerin kümelerinin kesişiminde bir yolla bağlayın.
3. Karenin alt kenarından üst kenarına, her seferinde bir dikdörtgen geçerek ilerleyin ve her yola bir çarpanlara ayrılış bağlayın.
4. Bir dikdörtgenin üzerinden geçen bir adımın çarpanlara ayrılışı yalnızca hamlelerle değiştirdiğini ve ilk ve son çarpanlara ayrılışların verilen iki çarpanlara ayrılışa denk olduğunu kontrol edin.

::: figure fig:svk-homotopy-grid {fig=g5-svk-homotopy-grid width=0.85}
Bir $F$ homotopisinin $I \times I$ karesi, satırları tuğlalar gibi kaydırılmış dikdörtgenlere bölünmüştür; böylece her köşe en çok üç dikdörtgendedir. İlk dokuz dikdörtgen gölgelidir. Kalın $\gamma_9$ yolu sol kenardan sağ kenara gider ve onları geri kalanından ayırır. $\gamma_9$'u $R_{10}$ dikdörtgeninin üzerinden itmek $\gamma_{10}$'u verir.
:::

::: proof
Şimdi iddiayı ispatlarız. $[h_1] \cdots [h_k]$ ve $[h'_1] \cdots [h'_l]$, $[f]$'nin iki çarpanlara ayrılışı olsun. O zaman $h_1 \cdots h_k$'den $h'_1 \cdots h'_l$'ye, her $t$ için $F(0, t) = F(1, t) = x_0$ olan bir $F \colon I \times I \to X$ yol homotopisi vardır.

Adım 1. $F^{-1}(U_\alpha)$ kümeleri kompakt karenin bir açık örtüsünü oluşturur. $\delta > 0$ bu örtünün bir Lebesgue sayısı olsun (@thm:cpt-lebesgue-number); böylece çapı $\delta$'dan küçük her alt küme bir kümenin içine gider. Adımları $\delta / 4$'ten küçük olan $0 = s_0 < \dots < s_m = 1$ ve $0 = t_0 < \dots < t_n = 1$ bölüntülerini alın; $n$ tek sayı olsun ve iki çarpımın bölme noktaları $s_i$'ler arasında olsun. $2, 4, \dots, n - 1$ numaralı satırlarda, içteki her dikey kenarı, @fig:svk-homotopy-grid içindeki gibi en küçük adımın dörtte birinden daha az sağa kaydırın. En alt ve en üst satırlar hareket etmez. Artık her dikdörtgenin çapı $\delta$'dan küçüktür, bu yüzden her dikdörtgen bir kümenin içine gider ve her köşe en çok üç dikdörtgendedir. Dikdörtgenleri en alttan başlayarak satır satır, her satırda soldan sağa $R_1, \dots, R_{mn}$ diye numaralayın. $U_r$, $F(R_r)$'yi içeren bir küme olsun.

Adım 2. $F(v) = x_0$ olan her $v$ köşesi için $g_v$ sabit yol olsun. Öteki her $v$ köşesi için, $x_0$'dan $F(v)$'ye giden ve $v$'yi içeren dikdörtgenlerin $U_r$ kümelerinin kesişiminde kalan bir $g_v$ yolu seçin. Bu kesişimde en çok üç küme vardır, dolayısıyla kesişim yol bağlantılıdır. Alt kenardaki bir $v$ köşesi için daha fazlasını isteriz. Bu köşe bir ya da iki dikdörtgendedir ve bir $h_i$ çarpanının tanım aralığındadır; $g_v$'yi bunların kümeleriyle $U_{\alpha_i}$'nin kesişiminde alırız. Bu, en çok üç kümenin kesişimidir, dolayısıyla yol vardır. Üst kenar ve $h'_i$ çarpanları için aynısını yaparız.

Adım 3. $0 \le r \le mn$ için $\gamma_r$, karenin sol kenarından sağ kenarına dikdörtgenlerin kenarları boyunca giden ve $R_1, \dots, R_r$'yi öteki dikdörtgenlerden ayıran yol olsun. Demek ki $\gamma_0$ alt kenar, $\gamma_{mn}$ üst kenardır. $F$ dönüşümü sol ve sağ kenarları $x_0$'a gönderir, dolayısıyla $F \gamma_r$, $x_0$'da bir ilmektir. Dikdörtgenlerin bir kenarlar dizisi boyunca gider. Yol üzerindeki her $v$ köşesinde $\bar{g}_v \cdot g_v$'yi araya koyun. Bu, $F \gamma_r$'yi, homotopi farkıyla, $v$'den $w$'ye giden her $e$ kenarı için bir tane olmak üzere $g_v \cdot F e \cdot \bar{g}_w$ ilmeklerinin bir çarpımı olarak yazar. $g$ yollarının seçimi gereğince, böyle her ilmek, $e$ kenarına sahip her dikdörtgenin kümesindedir. Her kenar için bu kümelerden birini seçin. Bu, $[F \gamma_r]$'nin bir çarpanlara ayrılışını verir. Ayrıca $[F \gamma_r] = [f]$ olur. Dışbükey karede $\gamma_r$, uçları sabit tutarak, sol kenardan aşağı, $\gamma_0$ boyunca ve sağ kenardan yukarı giden yola homotoptur. $F$ dönüşümü iki dikey doğru parçasını $x_0$'a gönderir, dolayısıyla $F \gamma_r \simeq F \gamma_0 = h_1 \cdots h_k \simeq f$ olur. Kümelerin başka bir seçimi, (b) hamlesiyle denk bir çarpanlara ayrılış verir.

Adım 4. $\gamma_r$ ve $\gamma_{r+1}$ yolları $R_{r+1}$'in kenarları dışında aynıdır. $\gamma_r$'nin ve $\gamma_{r+1}$'in $R_{r+1}$'deki her kenarı için küme olarak $U_{r+1}$'i kullanın. (a) hamlesiyle bu kenarların terimleri, her yol için tek bir terimde birleşir. Birleştirilmiş iki ilmek, $F$'nin $R_{r+1}$'e kısıtlamasıyla $U_{r+1}$'de homotoptur, dolayısıyla iki terim $\pi_1(U_{r+1})$'de eşittir. Böylece $\gamma_r$ ve $\gamma_{r+1}$'in çarpanlara ayrılışları denktir.

Alt kenarda, $h_i$'nin tanım aralığındaki köşelerin yolları $U_{\alpha_i}$'dedir. Demek ki bu aralıktaki kenarların terimleri $U_{\alpha_i}$'dedir ve (b) hamlesi onları orada görür. (a) hamlesiyle bunlar, $v$ ve $w$, $h_i$'nin tanım aralığının uçları olmak üzere, $g_v \cdot h_i \cdot \bar{g}_w$'nin sınıfında birleşir. Bunlar bölme noktalarıdır, bu yüzden $F(v) = F(w) = x_0$ olur ve $g_v$, $g_w$ sabittir. Demek ki $\gamma_0$'ın çarpanlara ayrılışı $[h_1] \cdots [h_k]$'ye denktir. Aynı biçimde $\gamma_{mn}$'nin çarpanlara ayrılışı $[h'_1] \cdots [h'_l]$'ye denktir. 4. adım gereğince aradaki bütün çarpanlara ayrılışlar denktir ve iddia elde edilir.
:::

## Kama toplamları

İlk kullanım, uzayların kama toplamıdır (@def:spq-wedge). $X_\alpha$, $x_\alpha$ noktaları olan uzaylar olsun ve her $x_\alpha$'nın, $X_\alpha$'da, $x_\alpha$ üzerine bir deformasyon retraksiyonu olan bir $W_\alpha$ açık komşuluğu bulunduğunu varsayın. Örneğin bir çemberin bir noktası çevresindeki açık bir yayının ya da bir küredeki açık bir yuvarın bu özelliği vardır.

::: proposition prop:svk-wedge (Bir kama toplamının grubu) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
Her $X_\alpha$ yol bağlantılı olsun ve $x_\alpha$'nın yukarıdaki gibi bir $W_\alpha$ komşuluğu bulunsun. O zaman $X_\alpha \to \bigvee_\beta X_\beta$ içerme dönüşümleri şu izomorfizmayı indükler:
$$ \mathop{\ast}_{\alpha} \pi_1(X_\alpha, x_\alpha) \cong \pi_1 \Bigl( \bigvee_\beta X_\beta, x_0 \Bigr) , $$
burada $x_0$, kama toplamının $x_\alpha$'lardan gelen noktasıdır.
:::

::: proof
$U_\alpha$, $X_\alpha$'nın ve $\beta \neq \alpha$ için $W_\beta$'ların kama toplamındaki görüntüsü olsun. Ayrık birleşimdeki ters görüntüsü $X_\alpha \sqcup \bigsqcup_{\beta \neq \alpha} W_\beta$'dır; bu açıktır, dolayısıyla $U_\alpha$ açıktır. $W_\beta$'ların deformasyon retraksiyonları, $X_\alpha$ üzerindeki birim dönüşümle birlikte, ayrık birleşim üzerinde yapıştırmaya uyan bir homotopi oluşturur. @ex:htpy-punctured-torus örneğindeki gibi, bir bölüm dönüşümünün açık ve doymuş bir kümeye kısıtlaması, görüntüsü üzerine bir bölüm dönüşümüdür. Demek ki @cor:htpy-quotient-homotopy gereğince homotopi, $U_\alpha$'nın $X_\alpha$ üzerine bir deformasyon retraksiyonu olarak kama toplamına geçer. Böylece $U_\alpha$ yol bağlantılıdır ve içerme dönüşümü bir $\pi_1(X_\alpha) \cong \pi_1(U_\alpha)$ izomorfizması indükler (@lem:htpy-deformation-equivalence, @thm:fgrp-homotopy-invariance). $\alpha \neq \beta$ için $U_\alpha \cap U_\beta$ kesişimi ve farklı kümelerin her üçlü kesişimi, $W_\gamma$'ların kama toplamıdır. Bunun, aynı biçimde $x_0$ üzerine bir deformasyon retraksiyonu vardır, dolayısıyla yol bağlantılıdır ve grubu aşikârdır. Şimdi @thm:svk-van-kampen uygulanır ve $N$ aşikârdır.
:::

Bir $J$ kümesiyle indekslenmiş çemberlerin kama toplamında, $W_j$ komşulukları taban noktası çevresindeki açık yaylardır. Her çemberin grubu, bir kez dolanan ilmeğin ürettiği $\mathbb{Z}$'dir (@thm:fgrp-circle). @ex:svk-free-group gereğince $\mathbb{Z}$'nin kopyalarının serbest çarpımı bir serbest gruptur.

::: example ex:svk-figure-eight (Sekiz şekli)
$\pi_1(S^1 \vee S^1, x_0)$ grubu, $[a]$ ve $[b]$ üzerindeki serbest gruptur. $a b$ ve $b a$ indirgenmiş kelimeleri farklıdır, bu yüzden $[a][b] \neq [b][a]$ olur ve @fig:svk-opening içindeki $a \cdot b$ ve $b \cdot a$ ilmekleri homotop değildir. Bu, @sec:svk-examples kısmının sorusunu yanıtlar. @prop:svk-wedge ispatı @fig:svk-cover içindeki $U$ ve $V$ kümelerini kullanır. $\Theta$ teta çizgesinin ve bir noktası çıkarılmış simidin homotopi tipi sekiz şeklininkidir (@prop:htpy-theta, @ex:htpy-punctured-torus), dolayısıyla grupları aynı $F_2$'dir (@thm:fgrp-homotopy-invariance). $p = (-1, 0)$ ve $q = (1, 0)$ noktaları çıkarılmış düzlem, $U = \{ x < \tfrac12 \} \setminus \{ p \}$ ile $V = \{ x > -\tfrac12 \} \setminus \{ q \}$'nun birleşimidir. Her biri, bir noktası çıkarılmış dışbükey bir kümedir ve o noktadan çıkan ışınlar boyunca, onun çevresindeki küçük bir çember üzerine bir deformasyon retraksiyonu vardır, dolayısıyla grubu $\mathbb{Z}$'dir. Kesişim bir şerittir ve dışbükeydir. Demek ki iki küme durumu yine $\mathbb{Z} \ast \mathbb{Z} = F_2$ grubunu verir. F6, Kısım 5.3 bu sonucu sekiz şekli için ifade etmişti.
:::

Daha genel olarak, $n$ çemberin kama toplamının grubu $F_n$'dir. $F_n$'nin değişmelileştirmesi $\mathbb{Z}^n$ olduğundan, farklı $n$ sayıları için $n$ çemberin kama toplamlarının homotopi tipleri farklıdır.

Teoremin varsayımları gereklidir. Çember, her biri büzülebilir olan ve kesişimlerinin iki yol bileşeni bulunan iki açık $U$ ve $V$ yayının birleşimidir. Teorem uygulanabilseydi $\pi_1(S^1)$ aşikâr olurdu, oysa $\mathbb{Z}$'dir. @exr:svk-arcs-circle bu durumu inceler ve bölümün sonundaki bağlantı kısmı bunun daha çok taban noktasıyla nasıl onarılacağını açıklar.

::: check chk:svk-theorem
1. $N$ ve $S$ kutuplar olmak üzere $X = S^2$, $U = S^2 \setminus \{ N \}$ ile $V = S^2 \setminus \{ S \}$'nin birleşimi olsun. @thm:svk-van-kampen $\pi_1(S^2)$ için ne verir?
2. $a$, $b$, $c$ ilmekleriyle $X = S^1 \vee S^1 \vee S^1$ olsun. $a \cdot b \cdot \bar{a} \cdot \bar{b} \cdot c$ ilmeği sıfıra homotop mudur?
3. Madde 1 ispatında $g_i$ yolu neden yalnızca $U_i$'de alınamaz?
:::
