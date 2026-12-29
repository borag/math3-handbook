---
title: Çözümler
source: content/N24-integral-equations/11-index-theorems/solutions.md
source_hash: "92bb9cef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gkrn-opening
1. Eğri $-\frac34$'ün çevresini iki kez dolanır. $z^2 + \frac12 z + \frac34$'ün sıfırları $-0.25 \pm 0.8292i$'dir. Çarpımları $\frac34$'tür, dolayısıyla $|w|^2 = \frac34 < 1$'dir ve ikisi de disktedir.
2. Bileşenlerinin karelerinin toplamı sonsuzdur, dolayısıyla $\ell^2$'de değildir. $-1$ sayısı $a - \frac12$'nin çember üzerindeki bir sıfırıdır ve $|w| = 1$ yetmez.
3. $T(a^*)$ operatörü $T(a)$'nın eşlenik operatörüdür. Tablonun birinci satırı gereğince iki bağımsız sıfır uzayı vektörü vardır ve koşulu yoktur.
:::

::: answer chk:gkrn-atkinson
1. $P$'nin sıfır uzayı $M^\perp$'tir ve görüntüsünün koboyutu $\dim M^\perp$'tir. Demek ki $P$, ancak ve ancak $M^\perp$ sonlu boyutluysa bir Fredholm operatörüdür ve o zaman indeksi 0'dır. Bu durumda $I - P$'nin rankı sonludur ve $[P] = [I]$'dır.
2. Evet. $I - BA^2$ ve $I - A^2 B$ kompakt olsun. O zaman $(BA) A$ ve $A (AB)$, kompakt operatörler farkıyla $I$'ya eşittir. Bu, $B_1 = BA$ ve $B_2 = AB$ ile teoremin 3. koşuludur.
3. Neumann serisi (@prop:cmap-neumann) gereğince $A + K$ tersinirdir, dolayısıyla indeksi 0 olan bir Fredholm operatörüdür. $A = (A + K) - K$ operatörü ondan kompakt bir operatörle farklıdır.
:::

::: answer chk:gkrn-commute
1. $T(z^{-1}) T(z) = I$ ve $T(z) T(z^{-1}) = I - E_0$'dır. Fark $-E_0$'dır. Rankı 1'dir, dolayısıyla kompakttır.
2. $z^2 \cdot z^{-1} = z$ fonksiyonu. $3E_{00}$ terimi kompakttır ve önemi yoktur.
3. Negatiftir. @prop:tplz-product gereğince $T(a)^2 - T(a^2) = -H(a) H(\tilde a)$'dır. Gerçek değerli $a$ için $H(\tilde a)$'nın matrisinin elemanları $a_{-(j+k+1)} = \overline{a_{j+k+1}}$'dir, dolayısıyla $H(\tilde a) = H(a)^*$'dır. Demek ki $\langle f, (T(a)^2 - T(a^2)) f \rangle = -\lVert H(a)^* f \rVert^2 \le 0$'dır.
:::

::: answer chk:gkrn-gohberg-krein
1. $3z + z^{-1} = 3z \big( 1 + \frac{1}{3z^2} \big)$'nin dolanım sayısı 1'dir, dolayısıyla operatörün indeksi $-1$'dir. Aynı biçimde $z + 3z^{-1} = 3z^{-1} \big( 1 + \frac{z^2}{3} \big)$'ün dolanım sayısı $-1$, operatörün indeksi 1'dir.
2. Sembol $2\cos\theta$'dır ve eğrisi $[-2, 2]$ doğru parçasıdır. Demek ki $T(z + z^{-1}) - \lambda$, ancak ve ancak $\lambda \notin [-2, 2]$ ise bir Fredholm operatörüdür. Bir doğru parçası üzerindeki bir eğri, parçanın dışındaki bir noktanın çevresini dolanmaz. Operatörün indeksi 0'dır.
3. Tam olarak sembolünün sıfırı olmayanlar için. Adım 2, $a$'nın sıfırı olmadığını gösterir ve o zaman Adım 1 $B = T(\frac1a)$'yı verir. Demek ki sembolü sürekli olan bir Toeplitz operatörü için, kompakt operatörler farkıyla tek yanlı bir tersin bulunması yeterlidir.
:::

::: answer chk:gkrn-spectrum
1. $T(z + z^{-1})$'in spektrumu $[-2, 2]$ doğru parçasıdır. $T(2z)$'nin spektrumu 2 yarıçaplı kapalı disktir.
2. Spektrum, iki ilmeği de doldurulmuş olarak eğridir. Negatif yönlü ilmekte dolanım sayısı $-1$'dir ve oradaki her nokta bir özdeğerdir. Öteki ilmekte $T(a) - \lambda$ birebirdir ve özdeğer yoktur. Eğrinin dışında $T(a) - \lambda$ tersinirdir. Teorem, eğrinin *üzerindeki* özdeğerler hakkında hiçbir şey söylemez. Böyle özdeğerler olabilir: $a(z) = z^{-1} - z^{-2}$ için $0 = a(1)$ noktası eğri üzerindedir ve $T(a)1 = 0$'dır.
3. Operatör bir Fredholm operatörüdür ve sıfır uzayı 0 değildir. Coburn lemması gereğince $\ker T(a)^* = \{0\}$'dır, dolayısıyla görüntü bütün uzaydır.
:::

::: answer chk:gkrn-trace
1. $T(z^{-3}) T(z^3) = I$'dır, dolayısıyla birinci iz 0'dır. $I - T(z^3) T(z^{-3})$ operatörü $1, z, z^2$'nin gerdiği uzay üzerine izdüşümdür ve izi 3'tür. Operatörün indeksi $0 - 3 = -3$'tür.
2. @eq:gkrn-cycle içinde. @prop:fdet-trace önermesinin $\operatorname{tr} XY = \operatorname{tr} YX$ kuralı iki Hilbert-Schmidt operatörü içindir. Onu $X, YA$ ve $Y, AX$ çiftlerine uygularız. Bunun için hem $X$ hem de $Y$ Hilbert-Schmidt operatörü olmalıdır.
3. İki iz de 0'dır. $a$ ve $\frac1a = \frac{1}{1 - z/2}$ fonksiyonlarının ikisi de $H^\infty$'dadır. Demek ki @prop:tplz-product gereğince $T(\frac1a)$, $T(a)$'nın tam tersidir ve iki hata da 0'dır.
:::

::: answer chk:gkrn-noether
1. $S$ için $a = 0$, $b = 1$'dir ve oran $-1$'dir. Operatörün indeksi 0'dır. $tI$ için oran $\frac tt = 1$, operatörün indeksi 0'dır. $tP_+ + P_-$ için $a + b = t$ ve $a - b = 1$'dir. Oran $t^{-1}$, operatörün indeksi $-1$'dir.
2. $\frac{a-b}{a+b}$ oranı kapalı $\Gamma$ eğrisi üzerinde gerçek değerlidir, süreklidir ve sıfırı yoktur. Demek ki işareti hep aynıdır, dolanım sayısı 0'dır ve operatörün indeksi 0'dır.
3. Oran $\frac{-b}{b} = -1$'dir, dolayısıyla operatörün indeksi 0'dır. Doğrudan: $S^2 = I$'dır ve $b$ ile çarpma tersinirdir. Demek ki $bS$, $\varphi \mapsto S(b^{-1} \varphi)$ tersiyle tersinirdir.
:::

::: answer chk:gkrn-half-line
1. $\omega = i \, \frac{1+z}{1-z}$ ile $\omega^2 + 1 = \frac{-4z}{(1-z)^2}$ ve
$$ a(z) = \frac{(1 + z)^2}{4z} = \frac{1 + \cos\theta}{2} . $$
elde ederiz. Bu fonksiyon, $\omega = 0$'a ait olan $z = -1$'de 0'dır. Demek ki $W_\sigma$ bir Fredholm operatörü değildir.
2. Sembol $a(z) = z^{-2}$'ye aittir. Operatörün indeksi 2'dir. $T(z^{-2})$'nin sıfır uzayı vektörleri $1$ ve $z$'nin doğrusal bileşimleridir, dolayısıyla $W_\sigma$'nınkiler $\Phi 1$ ve $\Phi z$'nin doğrusal bileşimleridir.
3. $u, v \in L^2(0, \infty)$ olsun. $P_{>} u = u$ ve $\mathcal{F}$ üniter olduğundan
$$ \langle u, W_\sigma v \rangle = \langle u, \mathcal{F}^{-1}(\sigma \mathcal{F} v) \rangle = \langle \mathcal{F}u, \sigma \mathcal{F}v \rangle = \langle \overline{\sigma} \mathcal{F}u, \mathcal{F}v \rangle = \langle W_{\overline{\sigma}} u, v \rangle . $$
:::

::: answer chk:gkrn-systems
1. Matris üçgendir ve determinantı $z^2 \cdot z^{-1} = z$'dir. Operatörün indeksi $-1$'dir.
2. $a^{\#}$ kapalı eğrisi 1'den $i$'ye giden doğru parçası üzerinde gider ve geri döner. Doğru parçası 0'ı içermez ve eğri 0'ın çevresini dolanmaz. Demek ki $T(a)$, indeksi 0 olan bir Fredholm operatörüdür. @thm:tplz-hartman-wintner gereğince tersinirdir bile, çünkü 0, 1 ile $i$'nin dışbükey örtüsünde değildir.
3. $N = 1$ için $2N = 2$'dir ve $m^2 \cdot C \big( \frac{7\Lambda}{m} \big)^2$ alanlar toplamı 0'a yakınsamaz. İddia da yanlıştır: $a(z) = z$ için $\hat u$ eğrisi birim çemberin her noktasından geçer.
:::

## Alıştırmalar

::: solution exr:gkrn-cubic
$a(z) = z(z^2 - 8)$'dir. Sıfırları 0 ve $\pm 2\sqrt2$'dir. Çember üzerinde $|a(z)| = |z^2 - 8| \ge 7$'dir, dolayısıyla $a$'nın orada sıfırı yoktur ve @thm:gkrn-gohberg-krein gereğince $T(a)$ bir Fredholm operatörüdür. Argüman ilkesi gereğince bir polinomun dolanım sayısı, diskteki sıfırlarının sayısıdır. Bu sayı 1'dir, dolayısıyla operatörün indeksi $-1$'dir.
:::

::: solution exr:gkrn-null-vector
1. $T(a) f$'nin $z^j$'deki katsayısı $f_{j+1} - \frac12 f_j$'dir. Demek ki her $j \ge 0$ için $f_{j+1} = \frac12 f_j$ ve $f_j = 2^{-j} f_0$'dır. Sıfır uzayı vektörleri, $c \in \mathbb{C}$ ile $f = \frac{c}{1 - z/2}$'dir. Bunlar $H^2$'dedir ve sıfır uzayının boyutu 1'dir.
2. Evet. Eğri, $-\frac12$ merkezli, negatif yönde bir kez dolanılan birim çemberdir. 0'dan geçmez ve 0 içindedir. Demek ki operatörün indeksi 1'dir. @eq:gkrn-both-dimensions gereğince görüntünün koboyutu 0'dır.
:::

::: solution exr:gkrn-shift-spectrum
1. $z$'nin eğrisi birim çemberdir. $|\lambda| < 1$ olan her $\lambda$'nın çevresini bir kez dolanır. @thm:gkrn-spectrum gereğince spektrum kapalı birim disktir. $(z - \lambda) f = 0$ ise hemen hemen her yerde $f = 0$'dır. Demek ki $T(z)$'nin özdeğeri yoktur. Eşlenik operatör $T(z^{-1})$'dir ve $T(z^{-1}) g = \mu g$, $g_{j+1} = \mu g_j$ demektir. $g_0 \ne 0$ için $g_j = \mu^j g_0$ çözümü ancak ve ancak $|\mu| < 1$ ise $\ell^2$'dedir. Demek ki eşlenik operatörün özdeğerleri açık birim diskin noktalarıdır.
2. $z - \lambda$ sembolünün çember üzerinde ancak ve ancak $|\lambda| = 1$ ise bir sıfırı vardır. Demek ki $|\lambda| \ne 1$ için $T(z) - \lambda$ bir Fredholm operatörüdür. İndeksi $|\lambda| < 1$ için $-1$, $|\lambda| > 1$ için 0'dır.
:::

::: solution exr:gkrn-real-symbol
Tersinir bir operatör bir Fredholm operatörüdür. $T(a)$ bir Fredholm operatörüyse @thm:gkrn-gohberg-krein gereğince $a$'nın sıfırı yoktur. Gerçek değerli sürekli $a$ fonksiyonunun sıfırı yoksa işareti hep aynıdır, çünkü çember bağlantılıdır. O zaman eğri, gerçek eksenin bir yarısı üzerindedir ve $\operatorname{wind} a = 0$'dır. Demek ki @thm:gkrn-spectrum gereğince $T(a)$ tersinirdir. Böylece üç ifade denktir.
:::

::: solution exr:gkrn-two-inverses
$K_1 = I - B_1 A$ ve $K_2 = I - A B_2$ olsun.

1. $B_1 A B_2$'yi iki yolla hesaplarız: $B_1 (I - K_2) = B_1 A B_2 = (I - K_1) B_2$. Demek ki $B_1 - B_2 = B_1 K_2 - K_1 B_2$'dir ve bu, @prop:fred-ideal gereğince kompakttır.
2. $I - A B_1 = (I - A B_2) - A(B_1 - B_2)$ ve $I - B_2 A = (I - B_1 A) + (B_1 - B_2) A$'dır. Sağdaki bütün terimler kompakttır.
3. Şimdi $K_1 = K_2 = 0$'dır ve 1. madde $B_1 = B_2$ verir. Aynı operatörün bir sol tersi ile bir sağ tersi eşittir, dolayısıyla $A$ tersinirdir.
:::

::: solution exr:gkrn-polynomial
$p = p_+ \cdot (z - w_1) \cdots (z - w_m)$ yazın; burada $p_+$'nın bütün sıfırları kapalı diskin dışındadır.

1. Bütün çarpanlar $H^\infty$'dadır. Demek ki @prop:tplz-product gereğince
$$ T(p) = T(p_+) \, T(z - w_1) \cdots T(z - w_m) . $$
$\frac{1}{p_+}$ fonksiyonu da $H^\infty$'dadır ve $T(p_+)$, $T(\frac{1}{p_+})$ tersiyle tersinirdir. $|w| < 1$ olsun. $T(z - w)$ operatörü birebirdir, çünkü $(z - w) f = 0$ yalnızca $f = 0$ için olur. Görüntüsünün $\{ g \in H^2 : g(w) = 0 \}$ olduğunu gösteriyoruz. Her $(z - w) f$, $w$'de 0'dır. Tersine, $g(w) = 0$ olsun ve şunu alalım:
$$ h_j = \sum_{l \ge 0} w^l \, g_{j + 1 + l} . $$
O zaman $\lVert h \rVert_2 \le \sum_l |w|^l \, \lVert g \rVert_2 < \infty$'dur. $j \ge 1$ için $(z - w) h$'nin katsayısı $h_{j-1} - w h_j = g_j$'dir. $j = 0$ için $-w h_0 = -(g(w) - g_0) = g_0$'dır. Demek ki $(z - w) h = g$'dir. Görüntü, $H^2$ üzerinde sınırlı ve 0'dan farklı olan $g \mapsto g(w)$ fonksiyonelinin sıfır uzayıdır. Koboyutu 1'dir ve $T(z - w)$'nin indeksi $-1$'dir. @prop:fred-index-product gereğince $T(p)$'nin indeksi $0 - m = -m$'dir.
2. Tam olarak $\frac gp$'si diskte analitik olan $g$'ler: $p$'nin diskteki her sıfırında $g$'nin, katlılığı en az aynı olan bir sıfırı vardır. $f \in H^2$ ile $g = pf$ ise $\frac gp = f$ diskte analitiktir. $g$'nin bu sıfırları varsa sırayla $z - w_1, \dots, z - w_m$'ye bölün. 1\. madde gereğince her oran $H^2$'dedir ve öteki sıfırları hâlâ taşır. Sonunda $p_+$'ya bölün. Demek ki, operatörün indeksiyle uyumlu olarak, $m$ koşul vardır.
:::

::: solution exr:gkrn-winding
1. $a(e^{it}) = 2e^{-it} \big( 1 + \frac12 e^{2it} \big)$'dir. İkinci çarpan, 1 merkezli ve $\frac12$ yarıçaplı diskin içindedir ve dolanım sayısı 0'dır. Birincinin dolanım sayısı $-1$'dir. Demek ki $\operatorname{wind} a = -1$'dir.
2. Operatörün indeksi 1'dir ve @eq:gkrn-both-dimensions gereğince sıfır uzayının boyutu 1'dir. $T(a) f = 0$ denklemi $2f_1 = 0$ ve $j \ge 1$ için $f_{j-1} + 2f_{j+1} = 0$ der. Demek ki indisi tek sayı olan katsayılar 0'dır ve $f = \frac{c}{1 + z^2/2}$'dir.
3. Şimdi $a = 2z \big( 1 + \frac{1}{2z^2} \big)$'dir, dolanım sayısı 1, operatörün indeksi $-1$'dir. Sıfır uzayı vektörü yoktur ve bir koşul vardır. Eşlenik operatörün sembolü 2. maddedeki $z + 2z^{-1}$'dir. Demek ki $T(a) f = g$'nin ancak ve ancak $\sum_{j \ge 0} \big( -\frac12 \big)^j g_{2j} = 0$ ise bir çözümü vardır.
:::

::: solution exr:gkrn-compact-change
1. $K = -E_0$, yani sabitler üzerine izdüşümün eksi işaretlisi. O zaman $(I - E_0) 1 = 0$'dır ve $I - E_0$'ın indeksi $I$'nınkidir, yani 0'dır.
2. $K = -T(a) E_0$. Rankı 1'dir ve $(T(a) + K) 1 = T(a)1 - T(a)1 = 0$'dır.
3. $(T(a) + K) f = 0$ olsun. O zaman $P(af) = -Kf$'dir ve bu genel olarak 0 değildir. Demek ki $af$'nin $n \ge 0$ indisli katsayıları da vardır ve $\overline{af}$, $u \in H^2$ ile $zu$ biçiminde değildir. İspatın birinci adımı geçersiz olur, $g$ için olan adım da aynı biçimde.
:::

::: solution exr:gkrn-essential
1. @thm:gkrn-gohberg-krein gereğince $T(a) + K - \lambda = T(a - \lambda) + K$, ancak ve ancak $\lambda \notin a(\mathbb{T})$ ise bir Fredholm operatörüdür. Demek ki her kompakt $K$ için esas spektrum $a(\mathbb{T})$ eğrisidir.
2. Hiçbirini. Eğrinin bir noktası $T(a) + K$'nin esas spektrumundadır, dolayısıyla spektrumundadır. $\sigma(T(a))$'nın başka herhangi bir $\lambda$ noktası için $\operatorname{wind}(a - \lambda) \ne 0$'dır. O zaman $T(a) + K - \lambda$'nın indeksi her $K$ için 0'dan farklıdır ve operatör tersinir değildir. $\operatorname{wind}(a - \lambda) = 1$ için operatörün indeksi $-1$'dir. $T(a) - \lambda$ operatörünün sıfır uzayı vektörü yoktur, ama görüntüsünün koboyutu 1'dir. Kompakt bir $K$ operatörü sıfır uzayı vektörleri yaratabilir, ama $T(a) + K - \lambda$'nın görüntüsü hiçbir zaman bütün uzay değildir.
:::

::: solution exr:gkrn-direct-sum
$\ker A = \ker A_1 \oplus \ker A_2$ ve $\operatorname{ran} A = \operatorname{ran} A_1 \oplus \operatorname{ran} A_2$'dir. Demek ki $H_1 \oplus H_2$'nin $\operatorname{ran} A$'ya göre bölüm uzayı, $H_1 / \operatorname{ran} A_1$ ve $H_2 / \operatorname{ran} A_2$ bölüm uzaylarının direkt toplamıdır. Böylece sıfır uzaylarının boyutları toplanır, görüntülerin koboyutları da toplanır. İki boyutun toplamı ancak ve ancak ikisi de sonluysa sonludur. Dört sayının hepsi sonluysa farkları $\operatorname{ind} A = \operatorname{ind} A_1 + \operatorname{ind} A_2$ verir.
:::

::: solution exr:gkrn-trace-shift
1. $BA = I$ ve $AB = I - E_{00}$'dır. İzler 0 ve 1'dir. Fark, sağa kaydırmanın indeksi olan $-1$'dir.
2. $E_{01} A$, 1'i önce $z$'ye, sonra 1'e, bütün öteki kuvvetleri 0'a gönderir. Demek ki $E_{01} A = E_{00}$ ve $I - (B + E_{01}) A = -E_{00}$'dır, izi $-1$'dir. $A E_{01}$ operatörü $z$'yi önce 1'e, sonra $z$'ye gönderir, dolayısıyla $A E_{01} = E_{11}$'dir. Demek ki $I - A(B + E_{01}) = E_{00} - E_{11}$'dir, izi 0'dır. Fark yine $-1$'dir.
3. Birinci iz $-\operatorname{tr} FA$ kadar, ikincisi $-\operatorname{tr} AF$ kadar değişir. Sonlu ranklı bir operatör iki Hilbert-Schmidt operatörünün çarpımıdır; örneğin, $\ker F$'nin ortogonal tümleyeni üzerine $P_F$ ortogonal izdüşümüyle $F = F \cdot P_F$'dir. Demek ki @eq:gkrn-cycle $\operatorname{tr} FA = \operatorname{tr} AF$ verir. İki iz de aynı sayı kadar değişir.
:::

::: solution exr:gkrn-rational
1. $\sigma(\infty)$ sonlu ve 0'dan farklı olduğundan payın ve paydanın derecesi aynı $n$ sayısıdır. Demek ki
$$ \sigma(\omega) = \sigma(\infty) \, \prod_{j=1}^n \frac{\omega - w_j}{\omega + i} \, \prod_{j=1}^n \frac{\omega + i}{\omega - p_j} $$
olur; burada $w_j$ sıfırlar, $p_j$ kutuplardır. $w \notin \mathbb{R}$ ile bir $\frac{\omega - w}{\omega + i}$ çarpanının dolanım sayısını buluyoruz. $\omega = i \, \frac{1+z}{1-z}$ ile çarpan şudur:
$$ \frac{\omega - w}{\omega + i} = \frac{(i + w) z + (i - w)}{2i} . $$
Bu polinomun $w \ne -i$ ise $\frac{w - i}{w + i}$ sıfırı vardır ve $w = -i$ için polinom 1 sabitidir. Sıfır, ancak ve ancak $\operatorname{Im} w > 0$ ise birim disktedir. Demek ki dolanım sayısı $\operatorname{Im} w > 0$ için 1, $\operatorname{Im} w < 0$ için 0'dır. Bir çarpımın dolanım sayıları toplanır. Demek ki $\operatorname{wind} \sigma$, üst yarı düzlemdeki sıfırların sayısı eksi kutupların sayısıdır. @thm:gkrn-half-line gereğince operatörün indeksi bunun eksi işaretlisidir.
2. Birinci sembolün üst yarı düzlemde $2i$ ve $3i$ sıfırları vardır ve orada kutbu yoktur. Operatörün indeksi $-2$'dir. İkincisinin orada $2i$ sıfırı ve $i$ kutbu vardır ve operatörün indeksi $1 - 1 = 0$'dır.
:::

::: solution exr:gkrn-scalar-plus-compact
1. $T(a - \lambda) - K = 0$'dır. $q = 1$ ile @lem:gkrn-translates gereğince $\lVert a - \lambda \rVert_2$ normu sıfırların limitidir. Demek ki hemen hemen her yerde $a = \lambda$'dır ve $K = T(a - \lambda) = 0$'dır.
2. @exr:gkrn-essential gereğince $T(a) + K$'nin spektrumu $a(\mathbb{T})$ eğrisini içerir. Eğri, birden çok noktası olan bağlantılı bir kümedir. Demek ki iki eksenden en az birine izdüşümü, uzunluğu pozitif olan bir aralıktır ve eğri sayılamazdır. Kompakt bir operatörün spektrumu 0'dan ve en çok sayılabilir çoklukta özdeğerden oluşur (@thm:fred-spectrum). Demek ki $T(a) + K$ hiçbir zaman kompakt değildir. Bir $\lambda$ sayısı ile kompakt bir $L$ operatörünün toplamı da değildir, çünkü $\sigma(\lambda + L) = \lambda + \sigma(L)$ sayılabilirdir.
:::

::: solution exr:gkrn-only-b
1. $\frac{a - b}{a + b}$ oranı $-1$'dir, dolayısıyla operatörün indeksi 0'dır. $S^2 = I$'dır. Demek ki $A\varphi = tS\varphi = f$'nin çözümü $\varphi = S(t^{-1} f)$'dir ve $A^{-1} f = S(t^{-1} f)$'dir.
2. $k \ge 0$ için $S t^k = t^k$ ve $k < 0$ için $S t^k = -t^k$'dir. $k \ge 0$ için $A$ da $A'$ de $t^{k+1}$ verir. $k \le -2$ için ikisi de $-t^{k+1}$ verir. $k = -1$ için $A t^{-1} = t \cdot (-t^{-1}) = -1$ ve $A' t^{-1} = S1 = 1$ elde ederiz. Demek ki $A - A'$, $t^{-1}$'i $-2$ sabit fonksiyonuna, bütün öteki kuvvetleri 0'a gönderir. Rankı 1'dir. Bu, $a(t) = t$ için @prop:gkrn-semicommutator önermesinin 2. maddesidir.
:::

::: solution exr:gkrn-touching
1. $|s| \le \pi$ ile $z = \tau e^{is}$ olsun. O zaman $|g_n(z)| = \big| \frac{1 + e^{is}}{2} \big|^n = \cos^n \frac s2$'dir. Bu, $|s|$'ye göre azalır. $|s| \ge \delta'$ için en çok $\cos^n \frac{\delta'}{2}$, $|s| \le \frac{\delta'}{2}$ için en az $\cos^n \frac{\delta'}{4}$'tür. Demek ki
$$ \int_{|s| \ge \delta'} |f_n|^2 \, dm \le \frac{\cos^{2n}(\delta'/2)}{\frac{\delta'}{2\pi} \cos^{2n}(\delta'/4)} \longrightarrow 0 , $$
olur, çünkü $\cos \frac{\delta'}{2} < \cos \frac{\delta'}{4}$'tür. $|z - \tau| \ge \delta$ kümesi, bir $\delta' > 0$ için $|s| \ge \delta'$ kümesidir (ya da boştur). $g \in L^2(\mathbb{T})$ olsun. Çemberin iki parçası üzerinde Cauchy-Schwarz eşitsizliği gereğince ve $\lVert f_n \rVert_2 = 1$ ile
$$ |\langle g, f_n \rangle| \le \Big( \int_{|z - \tau| < \delta} |g|^2 \, dm \Big)^{1/2} + \lVert g \rVert_2 \, \Big( \int_{|z - \tau| \ge \delta} |f_n|^2 \, dm \Big)^{1/2} . $$
Birinci terim küçük $\delta$ için küçüktür. Sabit $\delta$ için ikincisi 0'a yakınsar. Demek ki $f_n$ 0'a zayıf yakınsar.
2. $f_n$ fonksiyonu bir polinomdur, dolayısıyla $S f_n = f_n$ ve $A f_n = (a + b) f_n$'dir. $\varepsilon > 0$ olsun ve $|z - \tau| < \delta$ için $|a + b| < \varepsilon$ olan bir $\delta$ seçin. O zaman
$$ \lVert A f_n \rVert_2^2 \le \varepsilon^2 + \lVert a + b \rVert_\infty^2 \int_{|z - \tau| \ge \delta} |f_n|^2 \, dm , $$
olur ve üst limit en çok $\varepsilon^2$'dir. Demek ki $A f_n \to 0$'dır. $A$'nın bir Fredholm operatörü olduğunu varsayın. @thm:gkrn-atkinson gereğince $L$ kompakt olmak üzere $BA = I + L$ olan sınırlı bir $B$ vardır. O zaman norma göre $f_n = B A f_n - L f_n \to 0$'dır, çünkü $f_n$ 0'a zayıf yakınsar. Ama $\lVert f_n \rVert_2 = 1$'dir.
3. $\overline{f_n}$'nin katsayılarının indisleri en çok 0'dır, dolayısıyla $h_n$'nin yalnızca negatif kuvvetleri vardır. Demek ki $S h_n = -h_n$ ve $A h_n = (a - b) h_n$'dir. Ayrıca çember üzerinde $|h_n| = |f_n|$'dir. Demek ki 1. ve 2. maddeler, $a + b$ yerine $a - b$ ile, $h_n$ için geçerlidir. İki durumda da $A$ bir Fredholm operatörü değildir. $a(\tau)^2 = b(\tau)^2$ ise iki durumdan en az biri ortaya çıkar.
:::

::: solution exr:gkrn-triangular
$0 \le s \le 1$ için $a_s$, $a$'nın köşegen elemanlarını ve köşegenin üstündeki elemanlarının $s$ katını taşısın. O zaman $\det a_s = a_{11} \cdots a_{NN}$'nin sıfırı yoktur. Cramer kuralı gereğince $c_s = a_s^{-1}$ sürekli, matris değerli bir semboldür. $T(c_s) T(a_s) - I$'nın ve $T(a_s) T(c_s) - I$'nın elemanları, $f$ ve $g$ sürekli olmak üzere $T(f) T(g) - T(fg)$ operatörlerinin sonlu toplamlarıdır. @prop:gkrn-semicommutator gereğince kompakttırlar. Demek ki @thm:gkrn-atkinson gereğince $T(a_s)$ bir Fredholm operatörüdür.

Yol norma göre süreklidir, çünkü $T(a_s) - T(a_{s'})$, sabit bir sınırlı operatörün $s - s'$ katıdır. @cor:gkrn-calkin sonucunun 3. maddesi gereğince $T(a) = T(a_1)$'in indeksi $T(a_0)$'ınkidir. $a_0$ sembolü köşegendir ve $T(a_0)$, $T(a_{jj})$ operatörlerinin direkt toplamıdır. @exr:gkrn-direct-sum ve @thm:gkrn-gohberg-krein gereğince indeksi $-\sum_j \operatorname{wind} a_{jj}$'dir.
:::

::: solution exr:gkrn-finite-section
$c = \frac1a$ ile $R = T(c)$ ve $B = R^{-1}$ olsun.

1. $c$ fonksiyonu süreklidir, sıfırı yoktur ve $\operatorname{wind} c = -\operatorname{wind} a = 0$'dır. Demek ki @thm:gkrn-spectrum gereğince $R$ tersinirdir. @eq:gkrn-two-errors gereğince $R \, T(a) = I - H(c) H(\tilde a)$'dır. Soldan $B$ ile çarpın: $K = -B H(c) H(\tilde a)$ ile $T(a) = B + K$'dir ve $K$ kompakttır.
2. $Q_n = T(z)^n T(z^{-1})^n$'dir. @prop:tplz-product gereğince $T(z^{-1})^n \, T(c) \, T(z)^n = T(z^{-n} c z^n) = R$'dir. Demek ki
$$ Q_n R Q_n = T(z)^n \big( T(z^{-1})^n R \, T(z)^n \big) T(z^{-1})^n = T(z)^n \, R \, T(z^{-1})^n . $$
$T(z^{-1})^n T(z)^n = I$ olduğundan bu operatörün $T(z)^n B \, T(z^{-1})^n$ ile iki sıradaki çarpımı da $T(z)^n T(z^{-1})^n = Q_n$'dir. Demek ki $T(z)^n B \, T(z^{-1})^n$, $Q_n$'nin görüntüsü üzerinde terstir. Kaydırmaların normu 1'dir, dolayısıyla normu en çok $\lVert B \rVert$'dir.
3. Tersi $Q_n$'nin görüntüsü üzerinde alarak $w = -(Q_n R Q_n)^{-1} Q_n R y$ ve $x = R(y + w)$ olsun. O zaman $Q_n x = Q_n R y + Q_n R Q_n w = 0$'dır, dolayısıyla $x$, $P_n$'nin görüntüsündedir. Ayrıca $Bx = y + w$ ve $P_n B P_n x = P_n (y + w) = y$'dir. Demek ki $P_n B P_n$, $P_n$'nin görüntüsünü kendi üzerine gönderir. Bu uzay sonlu boyutludur, dolayısıyla operatör orada tersinirdir ve $D_n y = x$'tir. 2\. madde gereğince $\lVert w \rVert \le \lVert B \rVert \, \lVert R \rVert \, \lVert y \rVert$'dir. Demek ki
$$ \lVert D_n y \rVert = \lVert x \rVert \le \lVert R \rVert \, \big( 1 + \lVert B \rVert \, \lVert R \rVert \big) \, \lVert y \rVert = M_1 \lVert y \rVert , \qquad M_1 = \lVert R \rVert + \lVert R \rVert^2 \lVert B \rVert . $$
4. $f \in H^2$ ve $g = Rf$ olsun, dolayısıyla $f = Bg$'dir. $D_n P_n B P_n g = P_n g$ olduğundan
$$ \lVert D_n P_n f - P_n g \rVert = \lVert D_n P_n B (g - P_n g) \rVert \le M_1 \lVert B \rVert \, \lVert g - P_n g \rVert \longrightarrow 0 , $$
olur ve $P_n g \to g$'dir. Demek ki $D_n P_n f \to Rf$'dir. $D_n P_n - R$ operatörlerinin normları en çok $M_1 + \lVert R \rVert$'dir ve bunlar her noktada 0'a yakınsar. Demek ki her kompakt küme üzerinde 0'a düzgün yakınsarlar. Birim yuvarın $K$ altındaki görüntüsü kompakt bir kümenin içindedir. Bu, $\lVert (D_n P_n - R) K \rVert \to 0$ verir.
5. $I + RK = R(B + K) = R \, T(a)$ operatörü tersinirdir, çünkü @thm:gkrn-spectrum gereğince $T(a)$ tersinirdir. $E$ onun tersi olsun ve $G_n = I + D_n P_n K$ olsun. 4\. madde gereğince, $n \ge n_0$ için $\lVert G_n - (I + RK) \rVert \le \frac{1}{2 \lVert E \rVert}$ olan bir $n_0$ vardır. Neumann serisi, $G_n$'nin tersinir ve $\lVert G_n^{-1} \rVert \le 2 \lVert E \rVert$ olduğunu gösterir. $n \ge n_0$ olsun, $x$, $P_n$'nin görüntüsünde olsun ve $y = T_n(a) x = P_n B P_n x + P_n K x$ olsun. O zaman $D_n y = x + D_n P_n K x = G_n x$'tir. Demek ki
$$ \lVert x \rVert \le 2 \lVert E \rVert \, \lVert D_n y \rVert \le 2 \lVert E \rVert \, M_1 \, \lVert T_n(a) x \rVert . $$
Böylece $T_n(a)$ birebirdir. Birebir olan bir kare matris tersinirdir ve $\lVert T_n(a)^{-1} \rVert \le M = 2 \lVert E \rVert M_1$'dir.
6. $f = T(a)^{-1} g$ olsun. $n \ge n_0$ için
$$ T_n(a)^{-1} P_n g - P_n f = T_n(a)^{-1} P_n \big( T(a) f - T(a) P_n f \big) , $$
olur ve norm en çok $M \, \lVert T(a) \rVert \, \lVert f - P_n f \rVert \to 0$'dır. $P_n f \to f$ olduğundan iddia çıkar.
:::

::: solution exr:gkrn-counts
$a(z) = z^2 + \frac{3}{2z}$ alıyoruz. $a - \lambda$'nın sıfırları $z^3 - \lambda z + \frac32$ polinomununkilerdir.

1. Eğrinin 0'ın çevresinde negatif yönde dolanılan bir orta kısmı ve pozitif yönde dolanılan üç ilmeği vardır. $n = 120$ sütun ve $\varepsilon = 10^{-3}$ ile program şunları bulur:

| $\lambda$ | eğrinin turları | $T(a) - \lambda$'nın sıfır uzayı vektörleri | eşleniğinkiler | sıfırların mutlak değerleri |
| --- | --- | --- | --- | --- |
| $0$ | $-1$ | 1 | 0 | üç kez $1.145$ |
| $2$ | $1$ | 0 | 1 | iki kez $0.940$ ve $1.698$ |
| $1 + i$ | $0$ | 0 | 0 | $0.768$, $1.329$ ve $1.469$ |

2. $a - \lambda$ fonksiyonunun paydasında $z$'nin birinci kuvveti vardır. Demek ki dolanım sayısı, diskteki sıfırların sayısı eksi 1'dir. Bu, tablodaki gibi $0 - 1$, $2 - 1$ ve $1 - 1$ verir. $\lambda = 0$ için sıfır uzayı vektörü $\frac{1}{1 + 2z^3/3}$'tür.
3. Değişebilir. $n = 60$ sütunla, $\lambda = 2$'de eşlenik operatör için sayım 0'dır. Oradaki sıfır uzayı vektörü $0.940^j$ gibi azalır. 60'ta kesildikten sonra hata $0.940^{60} \approx 0.024$ mertebesindedir ve bu $\varepsilon$'dan büyüktür. $n = 120$ için $0.940^{120} \approx 6 \cdot 10^{-4}$'tür ve sayım doğrudur. Demek ki çembere yakın sıfırlar çok sayıda sütun gerektirir.
4. $\lambda = \frac52 = a(1)$ noktası eğri üzerindedir. Program, $T(a) - \frac52$'nin `Nullity` değeri için şu sayıları verir:

| | $n = 60$ | $n = 120$ | $n = 240$ |
| --- | --- | --- | --- |
| $\varepsilon = 0.1$ | 2 | 5 | 11 |
| $\varepsilon = 0.03$ | 1 | 2 | 4 |
| $\varepsilon = 0.01$ | 0 | 0 | 1 |

Sayım $n$ ile büyür ve $\varepsilon$ küçüldükçe küçülür. Hiçbir zaman durulmaz. Nedeni, $a - \lambda$'nın $z = 1$ yakınında küçük olmasıdır. Demek ki bu noktanın yakınında yoğunlaşan fonksiyonların görüntüsü küçüktür ve $n$ büyüdükçe onlar için daha çok yer olur. Görüntü kapalı değildir. Sayılar sıfır uzayı hakkında hiçbir şey söylemez.
:::

::: solution exr:gkrn-lean-shift
`H` tipi, Mathlib'in $\ell^2(\mathbb{N})$ uzayıdır. $I - VW$ hatası $f$'yi $f_0 e_0$'a gönderir. `error_rank` teoremi, görüntüsünün boyutunun 1 olduğunu söyler. `≈` bağıntısı, iki doğrusal dönüşümün farkının görüntüsünün sonlu boyutlu olduğu anlamına gelir. Demek ki `left_error` ve `right_error`, $W$'nin, sonlu rank farkıyla, $V$'nin bir tersi olduğunu söyler ve bu, Fredholm özelliğini verir. İndeks için $V$'nin görüntüsünü hesaplamayız. $W$ dönüşümü örtendir ve sıfır uzayının boyutu 1'dir, dolayısıyla indeksi 1'dir. $WV = I$'nın indeksi 0'dır ve bir çarpımın indeksleri toplanır.

```lean
import Mathlib.Analysis.Normed.Lp.lpSpace
import Mathlib.Analysis.Normed.Operator.Fredholm.Basic

noncomputable section

open scoped LinearMap.FiniteRangeSetoid

/-- The space of square summable sequences. -/
abbrev H := lp (fun _ : ℕ => ℂ) 2

/-- The exponent of the norm is positive. -/
theorem exponent_pos : 0 < (2 : ENNReal).toReal := by norm_num

/-- The right shift of a sequence. -/
def up (f : ℕ → ℂ) : ℕ → ℂ
  | 0 => 0
  | n + 1 => f n

/-- The right shift does not change the sum of the squares. -/
theorem sum_up (f : H) :
    HasSum (fun n => ‖up f n‖ ^ (2 : ENNReal).toReal) (‖f‖ ^ (2 : ENNReal).toReal) := by
  rw [← hasSum_nat_add_iff' 1]
  simpa [up] using lp.hasSum_norm exponent_pos f

/-- The squares of the left shift have a finite sum. -/
theorem sum_down (f : H) : Summable fun n => ‖f (n + 1)‖ ^ (2 : ENNReal).toReal :=
  (summable_nat_add_iff 1).2 (lp.hasSum_norm exponent_pos f).summable

/-- The right shift. -/
def V : H →L[ℂ] H :=
  LinearMap.mkContinuous
    { toFun := fun f => ⟨up f, memℓp_gen (sum_up f).summable⟩
      map_add' := fun f g => by ext n; cases n; exacts [(add_zero _).symm, rfl]
      map_smul' := fun c f => by ext n; cases n <;> simp [up] } 1 fun f => by
    refine lp.norm_le_of_tsum_le exponent_pos (by positivity) ?_
    rw [one_mul]
    exact (sum_up f).tsum_eq.le

/-- The left shift. -/
def W : H →L[ℂ] H :=
  LinearMap.mkContinuous
    { toFun := fun f => ⟨fun n => f (n + 1), memℓp_gen (sum_down f)⟩
      map_add' := fun f g => by ext n; rfl
      map_smul' := fun c f => by ext n; simp } 1 fun f => by
    refine lp.norm_le_of_tsum_le exponent_pos (by positivity) ?_
    rw [one_mul, lp.norm_rpow_eq_tsum exponent_pos f,
      (lp.hasSum_norm exponent_pos f).summable.tsum_eq_zero_add]
    exact le_add_of_nonneg_left (by positivity)

@[simp] theorem V_zero (f : H) : V f 0 = 0 := rfl
@[simp] theorem V_succ (f : H) (n : ℕ) : V f (n + 1) = f n := rfl
@[simp] theorem W_apply (f : H) (n : ℕ) : W f n = f (n + 1) := rfl

/-- The left shift is a left inverse of the right shift. -/
theorem W_comp_V : W ∘L V = .id ℂ H := by
  ext f n; simp

/-- The first unit vector. -/
def e : H := lp.single 2 0 1

/-- The error `I - V W` keeps only the first entry. -/
theorem error_apply (f : H) : (.id ℂ H - V ∘L W) f = f 0 • e := by
  ext n; cases n <;> simp [e, lp.single_apply]

/-- The range of the error is spanned by the first unit vector. -/
theorem error_range : (ContinuousLinearMap.id ℂ H - V ∘L W).range = Submodule.span ℂ {e} := by
  ext g
  rw [Submodule.mem_span_singleton]
  constructor
  · rintro ⟨f, rfl⟩
    exact ⟨f 0, (error_apply f).symm⟩
  · rintro ⟨c, rfl⟩
    exact ⟨c • e, by
      have := error_apply (c • e)
      simpa [e, lp.single_apply] using this⟩

/-- The error has rank 1. -/
theorem error_rank : Module.finrank ℂ (ContinuousLinearMap.id ℂ H - V ∘L W).range = 1 := by
  rw [error_range]
  refine finrank_span_singleton fun h => ?_
  have := congrArg (fun f : H => f 0) h
  simp [e] at this

/-- The first error has finite rank. -/
theorem left_error : (W : H →ₗ[ℂ] H) ∘ₗ (V : H →ₗ[ℂ] H) ≈ .id := by
  have h : (W : H →ₗ[ℂ] H) ∘ₗ (V : H →ₗ[ℂ] H) = .id :=
    congrArg ContinuousLinearMap.toLinearMap W_comp_V
  rw [h]

/-- The second error has finite rank. -/
theorem right_error : (V : H →ₗ[ℂ] H) ∘ₗ (W : H →ₗ[ℂ] H) ≈ .id := by
  refine Setoid.symm ?_
  rw [LinearMap.FiniteRangeSetoid.equiv_iff_hasFiniteRange]
  have h : (ContinuousLinearMap.id ℂ H - V ∘L W).range.FG := by
    rw [error_range]
    exact Submodule.fg_span_singleton e
  exact h

/-- The right shift is a Fredholm operator. -/
theorem V_isFredholm : V.IsFredholm :=
  ContinuousLinearMap.isFredholm_iff_exists_isQuasiInverse.2 ⟨W, left_error, right_error⟩

/-- The left shift is a Fredholm operator. -/
theorem W_isFredholm : W.IsFredholm :=
  .of_isQuasiInverse ⟨right_error, left_error⟩

/-- The null space of the left shift is the range of the error. -/
theorem W_ker : W.ker = Submodule.span ℂ {e} := by
  rw [← error_range]
  ext f
  constructor
  · intro h
    refine ⟨f, ?_⟩
    have h : W f = 0 := h
    simp [h]
  · rintro ⟨g, rfl⟩
    show W (g - V (W g)) = 0
    ext n; simp

/-- The left shift is onto. -/
theorem W_surjective : Function.Surjective W := fun f =>
  ⟨V f, congrArg (fun A : H →L[ℂ] H => A f) W_comp_V⟩

/-- The left shift has the index 1. -/
theorem W_index : W.index = 1 := by
  have h : W.index = Module.finrank ℂ W.ker :=
    LinearMap.index_of_surjective (f := (W : H →ₗ[ℂ] H)) W_surjective
  rw [h, W_ker, ← error_range, error_rank]
  rfl

/-- The right shift has the index -1. -/
theorem V_index : V.index = -1 := by
  have h := W_isFredholm.index_comp V_isFredholm
  have h0 : (ContinuousLinearMap.id ℂ H).index = 0 :=
    LinearMap.index_of_bijective (f := (.id : H →ₗ[ℂ] H)) Function.bijective_id
  rw [W_comp_V, W_index, h0] at h
  linarith
```
:::
