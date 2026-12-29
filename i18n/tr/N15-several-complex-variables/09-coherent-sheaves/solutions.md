---
title: "Çözümler"
source: content/N15-several-complex-variables/09-coherent-sheaves/solutions.md
source_hash: "513dbac1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ochr-opening
1. İki bağıntı $(w, -z, 0)$ ve $(1, 1, -1)$'dir. $(a, b, e)$ bir noktada bir bağıntı olsun. O zaman $(a, b, e) + e \cdot (1, 1, -1) = (a + e, b + e, 0)$ bir bağıntıdır, dolayısıyla $(a + e, b + e)$, $(z, w)$ ikilisinin bir bağıntısıdır. @eq:ochr-pair gereğince $(w, -z)$'nin bir katıdır.
2. $x \ne 0$ için $\psi(x) = 0$, süreklilik gereğince de $\psi(0) = 0$ elde ederiz. Demek ki yalnızca $\psi = 0$ bir çözümdür. $x$ fonksiyonunun bir sıfırı vardır, @ex:ochr-smooth içindeki $\varphi$ fonksiyonu ise bir yarı doğru üzerinde $0$'dır ve orada $\psi$ serbesttir.
:::

::: answer chk:ochr-coherent
1. Hayır, çünkü $x \ne 0$ için $\mathcal{F}_x = \mathcal{O}_x \ne 0$'dır. Lemma sonlu tipli demetler için geçerlidir, $\mathcal{F}$ ise sonlu tipli değildir.
2. $0$'daki sap $\mathcal{O}_0/(z) \cong \mathbb{C}$'dir. $x \ne 0$'da $z$ fonksiyonu tersinirdir, dolayısıyla sap $0$'dır. $1$'in $s$ sınıfı bir üreteçtir ve $\mathcal{R}(s) = z\mathcal{O}$'dur.
:::

::: answer chk:ochr-oka
1. $W_2(1, w) = w^2 - w$ fonksiyonunun $w = 0$'da basit bir sıfırı vardır. Demek ki $W' = w$, $W'' = w - z$ ve $k' = 1$'dir. $a = B = (w, -z - w)$ için $a_1 = w = 1 \cdot W' + 0$'dır, dolayısıyla $q_1 = 1$ ve $r_1 = 0$'dır. $T = (w - z)B$ olduğundan $b = B - \frac{1}{w - z} \, T = 0$ elde ederiz. $W''b$ bağıntısı $0$'dır ve $c$ yakınında aşikâr bağıntı yeterlidir.
2. $b_qW''$'nin derecesi için üst sınırda. @eq:ochr-last eşitliğinin sağ tarafı $r_iW_i$ çarpımlarını içerir. Bunların derecesinin en çok $(k' - 1) + k$ olması, ancak her $W_i$'nin derecesi en çok $k$ ise güvence altındadır.
:::

::: answer chk:ochr-calculus
1. $N = 0$ için $(z^2w)$'dir. $N \ge 1$ için $(z^2)$'dir: $w^Ns \in (z^2w)$ olan bir $s$ fonksiyonu $z^2$'nin bir katıdır ve $w \cdot z^2 \in (z^2w)$'dir. $0$ yakınında $N_0 = 1$'dir. $(0, 1)$ yakınında $w$ fonksiyonu tersinirdir, dolayısıyla $\mathcal{F} = (z^2)$ ve $N_0 = 0$'dır.
2. $\dim \mathcal{F}(x)$ sayısı, $x$'in $0$ olan koordinatlarının sayısıdır. $zw \ne 0$ için $0$, eksenler üzerinde, $0$ dışında, $1$ ve $0$'da $2$'dir. Demek ki destek $\{zw = 0\}$'dır. $\mathcal{F} = \mathcal{O}/(z) \oplus \mathcal{O}/(w)$'dir ve sıfırlayan $(z) \cap (w) = (zw)$'dir.
:::

::: answer chk:ochr-cartan
1. Burada $d = 1$ ve $n = 2$'dir, dolayısıyla yalnızca $W_2 = w^2 - z^3$ polinomu vardır. $N$ için olan toplam boştur, dolayısıyla $N = 0$'dır. O zaman @eq:ochr-colon, @thm:aset-hypersurface teoremindeki gibi, $\mathcal{I}_A = \mathcal{F} = (w^2 - z^3)$ olduğunu söyler.
2. @eq:ochr-curve-equations gereğince $\delta z_3 - Q_3 = 4z_1^3(z_3 - z_1z_2)$'dir. Demek ki $z_1 \ne 0$ olan yerde $z_3 - z_1z_2 = \dfrac{1}{4z_1^3} \, (\delta z_3 - Q_3)$'tür.
:::

::: answer chk:ochr-spaces
1. İdeal $g = zw$ ile üretilir ve $n - d = 1$'dir. $(w, z)$ türevlerinin rankı, $0$ dışındaki her noktada 1'dir. Demek ki tekil nokta yalnızca $0$'dır. @eq:ochr-singular-union ile: $z = 0$ ve $w = 0$ doğrularının tekil noktası yoktur ve bunlar $0$'da kesişir.
2. Üç sıfır kümesi de $z = 0$ doğrusudur. $w \ne 0$ olan $(0, w)$'de $(z^2, zw)$ ideali $(z)$'dir, dolayısıyla birinci ve üçüncü model orada aynıdır. $0$'da farklıdırlar. $z$ ve $zw$, $z^2$'nin katı olmadığından $(z^2)$'nin modeli doğrunun her noktasında ikisinden de farklıdır. Yalnızca $(z)$ indirgenmiş bir uzay verir. Öteki ikisinde $z$'nin sınıfı orijinde $0$ değildir, karesi ise $0$'dır.
:::

::: answer chk:ochr-finite
1. Kapalı birim diskin ters görüntüsü $\Delta$'dır ve $\Delta$ kompakt değildir. Demek ki içerme dönüşümü has değildir. $1$'deki $M$ sapı, $V$, $1$'in bir komşuluğu olmak üzere, $V \cap \Delta$ kümeleri üzerindeki holomorf fonksiyonlardan oluşur. Bunların ikisi, bu türden daha küçük bir küme üzerinde uyuşuyorsa eşittir. $z - 1$ fonksiyonunun $\Delta$'da sıfırı yoktur, dolayısıyla $(z - 1)M = M$'dir. $M$, $\mathcal{O}_1$ üzerinde sonlu üreteçli olsaydı @thm:jrad-nakayama gereğince $M = 0$ olurdu. Ama $M$'de $1 \ne 0$'dır.
2. Sivri uçlu eğri için, $W = w^2 - z^3$ ile @lem:ochr-projection, tabanı $1, w$ olan serbest bir direkt görüntü verir. Demek ki her yerde $\nu = 2$'dir. İkinci uzay için önce $y \ne 0$ olsun. O zaman $z$ tersinirdir, dolayısıyla $w = 0$ ve $\nu(y) = 1$'dir. $y = 0$ üzerinde halka $\mathbb{C}\{w\}/(w^2)$'dir, dolayısıyla $\nu(0) = 2$'dir.
:::

::: answer chk:ochr-syzygies
1. $f$ ile çarpma birebirdir, dolayısıyla $0 \to \mathcal{O}_n \xrightarrow{\,f\,} \mathcal{O}_n \to \mathcal{O}_n/(f) \to 0$ bir çözülümdür. Biricik elemanı olan $f$, $\mathfrak{m}_n$'dedir. Demek ki $p_0 = p_1 = 1$'dir ve öteki $p_i$'ler $0$'dır.
2. $\mathcal{O}_1$'deki her $f \ne 0$ filizi, $z^m$ ile tersinir bir elemanın çarpımıdır. Demek ki $\mathcal{O}_1$ bir esas ideal bölgesidir ve böyle bir halka üzerinde sonlu ranklı serbest bir modülün her alt modülü serbesttir.
:::

::: answer chk:ochr-grauert
1. $\mathcal{F}$, $X$ üzerinde koherent olsun. Sonlu sayıda $\mathcal{F}_x$ sapıyla verilir ve bunlar sonlu boyutlu vektör uzaylarıdır. $H^0(X, \mathcal{F})$ uzayı bunların toplamıdır ve $q \ge 1$ için $H^q(X, \mathcal{F}) = 0$'dır. Demek ki ikinci teorem, sonlu boyutlu uzayların sonlu bir toplamının sonlu boyutlu olduğunu söyler. Birincisi, $F : X \to Y$ için, $y$'deki sapı $\bigoplus_{F(x) = y} \mathcal{F}_x$ olan demetin $Y$ üzerinde koherent olduğunu söyler.
2. $f \mapsto f(0, x)$ dönüşümü $(F_\ast\mathcal{O})_0$ sapını $\mathcal{O}(\mathbb{C})$ üzerine gönderir, çünkü $x$'in her fonksiyonu $(y, x)$'in de bir fonksiyonudur. $\mathfrak{m}_0(F_\ast\mathcal{O})_0$'ı $0$'a gönderir. Demek ki $(F_\ast\mathcal{O})(0)$ lifi sonsuz boyutludur. Sonlu tipli bir demetin ise her lifi sonlu boyutludur.
:::

## Alıştırmalar

::: solution exr:ochr-powers-of-z
$(a, b)$, $z$ ve $z^2$'nin bir noktadaki bir bağıntısı olsun. O zaman $z(a + bz) = 0$'dır. $\mathcal{O}_x$ halkalarının sıfır böleni yoktur, dolayısıyla $a = -bz$ ve $(a, b) = b \cdot (-z, 1)$'dir. $(-z, 1)$ bağıntısı $\mathcal{R}(z, z^2)$'yi üretir.

İkinci ikili $(z - 1)z$ ve $(z - 1)(z + 1)$'dir. Demek ki $(a, b)$, ancak ve ancak $az + b(z + 1) = 0$ ise bir bağıntıdır. O zaman $b(z + 1) = -az$ ve $az = -b(z + 1)$'dir. $h = a + b$ ile şunu elde ederiz:
$$ h(z + 1) = az + a + b(z + 1) = a , \qquad -hz = -az - bz = b(z + 1) - bz = b . $$
Demek ki $(a, b) = h \cdot (z + 1, -z)$'dir ve $(z + 1, -z)$ bağıntılar demetini üretir.
:::

::: solution exr:ochr-four-sheaves
1. Evet. $1$ kesiti onu $0$ yakınında üretir, öteki noktaların yakınında ise boş liste üretir.
2. Evet. $z^{-2}$ kesiti onu $\mathbb{C}$ üzerinde üretir: $f$'nin $0$'da mertebesi en çok 2 olan bir kutbu varsa $z^2f$ holomorftur.
3. Hayır. $0$ yakınındaki sonlu sayıda kesitin $0$'daki kutuplarının mertebesi, bir $m$ için, en çok $m$'dir. Bileşimlerinin kutuplarının mertebesi de en çok $m$'dir. Demek ki $z^{-m - 1}$'i üretmezler.
4. Hayır. $0$ yakınında, sıfırları $\frac1m$'ler olan bir fonksiyon $0$ yakınında $0$'dır, dolayısıyla $0$'daki sap $0$'dır. Bir $x \ne 0$ noktasında sap $0$ değildir: $\mathcal{O}_x$'tir ya da $x = \frac1m$ için $(z - \frac1m)$ idealidir. @lem:ochr-near lemmasının 2. maddesi gereğince demet sonlu tipli değildir.
:::

::: solution exr:ochr-line-and-point
Demet, $M = (z^2, zw)$ satırının koçekirdeğidir. Bunun rankı $z = 0$ için $0$, $z \ne 0$ için $1$'dir. @prop:ochr-support gereğince $\dim \mathcal{F}(x)$, $z = 0$ doğrusu üzerinde $1$, dışında $0$'dır ve destek bu doğrudur. Bir fonksiyon $\mathcal{O}/\mathcal{I}$'yı ancak ve ancak $1$'in sınıfını sıfırlıyorsa sıfırlar, dolayısıyla sıfırlayan $(z^2, zw)$'dir.

$\dim \mathcal{F}(x)$'in en küçük değeri $r = 0$'dır. @prop:ochr-free gereğince demet ancak ve ancak $z \ne 0$ olan noktalarda yerel serbesttir ve orada $0$'dır. Sayılar, orijinin özel olduğunu görmez. Saplar görür: $w \ne 0$ için $(0, w)$'deki sap $\mathcal{O}_x/(z)$, orijindeki ise $\mathcal{O}_x/(z^2, zw)$'dir.
:::

::: solution exr:ochr-row
*Satır.* Burada $p = 1$'dir ve rank orijinin dışında $1$, orijinde $0$'dır. Demek ki $\dim \mathcal{F}(x)$, $x \ne 0$ için $0$, $x = 0$ için $1$'dir.

*Sütun.* Burada $p = 2$'dir ve ranklar aynıdır. Demek ki $\dim \mathcal{F}(x)$, $x \ne 0$ için $1$, $x = 0$ için $2$'dir.

*İdeal.* $\mathcal{I} = (z, w)$, orijinin ideal demeti olsun. $e_1 \mapsto w$ ve $e_2 \mapsto -z$ olan $\mathcal{O}^2 \to \mathcal{I}$ homomorfizması örtendir. Çekirdeği $aw - bz = 0$ olan $(a, b)$'lerden oluşur. $z$ ve $w$'nin $(-b, a)$ bağıntısına uygulanan @eq:ochr-pair gereğince $(-b, a) = h \cdot (w, -z)$'dir, dolayısıyla $(a, b) = -h \cdot (z, w)$'dir. Demek ki çekirdek sütunun görüntüsüdür ve sütunun koçekirdeği $\mathcal{I}$'ya izomorftur.
:::

::: solution exr:ochr-one-variable
$a$ yakınında $\mathcal{F}$ demeti, @eq:ochr-presentation gereğince, $p \times q$ boyutlu bir $M$ matrisinin koçekirdeğidir. $a$'daki her $f \ne 0$ filizi, $(z - a)^m$ ile tersinir bir elemanın çarpımıdır. Demek ki $a$'daki filizlerin $\mathcal{O}_a$ halkası bir esas ideal bölgesidir. @thm:snf-smith gereğince $\mathcal{O}_a$ üzerinde, $PMQ = D$'nin köşegen dışındaki elemanları $0$ olacak biçimde, tersinir $P$ ve $Q$ matrisleri vardır.

$P$, $Q$, $P^{-1}$, $Q^{-1}$ ve $D$'nin elemanları $a$ yakınında holomorftur ve $PMQ = D$ denklemi $a$ yakınında geçerlidir. Demek ki $a$ yakınında $M$'nin koçekirdeği $D$'nin koçekirdeğine izomorftur. Bu, $D$'nin her satırı için bir tane olmak üzere $p$ demetin toplamıdır. Yalnızca sıfırlardan oluşan bir satır için bu demet $\mathcal{O}$'dur. $u$ tersinir olmak üzere $u(z - a)^m$ elemanı olan bir satır için $\mathcal{O}/((z - a)^m)$'dir. $m = 0$ için bu $0$'dır ve onu dışarıda bırakırız.
:::

::: solution exr:ochr-agree
@cor:ochr-calculus sonucunun 3. maddesi gereğince $\mathcal{F} + \mathcal{G}$ ve $\mathcal{F} \cap \mathcal{G}$ koherenttir. 2\. madde gereğince $\mathcal{Q} = (\mathcal{F} + \mathcal{G})/(\mathcal{F} \cap \mathcal{G})$ bölüm demeti koherenttir. Ancak ve ancak $\mathcal{F}_x + \mathcal{G}_x = \mathcal{F}_x \cap \mathcal{G}_x$ ise, yani ancak ve ancak $\mathcal{F}_x = \mathcal{G}_x$ ise $\mathcal{Q}_x = 0$'dır. Demek ki küme, $\mathcal{Q}$'nun desteğidir ve @prop:ochr-support gereğince analitiktir. Analitik bir küme kapalıdır. Demek ki $a$ bu kümede değilse $a$'nın bir komşuluğu onunla kesişmez.
:::

::: solution exr:ochr-real-line
$x$ gerçek olsun. $x$ yakınında, $x$ yakınındaki gerçek noktalarda sıfır olan bir fonksiyon $x$ yakınında $0$'dır, çünkü sıfırları yalıtılmış değildir. Demek ki $x$'teki sap $0$'dır. $x$ gerçek değilse $x$ yakınında hiçbir koşul yoktur ve sap $\mathcal{O}_x$'tir.

Demet, @lem:ochr-near lemmasının 2. maddesi gereğince sonlu tipli değildir: $0$'daki sapı $0$'dır, ama demet $0$ yakınında $0$ değildir. Demek ki koherent değildir. Bu, teoremle çelişmez, çünkü gerçek doğru $\mathbb{C}$'de analitik bir küme değildir. $0$ yakınında yalnızca $0$ fonksiyonu onun üzerinde sıfırdır ve $0$ fonksiyonunun sıfır kümesi daha büyüktür.
:::

::: solution exr:ochr-dual
$\varphi : \mathcal{I}|_U \to \mathcal{O}|_U$ bir homomorfizma, $g_1 = \varphi(z)$ ve $g_2 = \varphi(w)$ olsun. O zaman $wg_1 = \varphi(zw) = zg_2$'dir. Demek ki $(-g_2, g_1)$, $z$ ve $w$'nin bir bağıntısıdır. @eq:ochr-pair gereğince her noktanın yakınında $(-g_2, g_1) = -h \cdot (w, -z)$, yani $g_1 = hz$ ve $g_2 = hw$ olan bir $h$ fonksiyonu vardır. $h$ fonksiyonu orijinin dışında $g_1/z$ ya da $g_2/w$'dir, dolayısıyla $h$ tek türlü belirlidir. Yerel $h$ fonksiyonları uyuşur ve bir $h \in \mathcal{O}(U)$ verir. $z$ ve $w$, $\mathcal{I}$'yı ürettiğinden bütün $f$'ler için $\varphi(f) = hf$'dir. Tersine, her $h \in \mathcal{O}(U)$ bir homomorfizma verir.

*$\mathbb{C}$'deki orijin.* Burada $\mathcal{I} = (z)$, üreteci $z$ olan serbest bir demettir. Demek ki $\varphi(z) = g$ herhangi bir holomorf fonksiyon olabilir ve $\varphi$, $g/z$ ile çarpmadır. Bu fonksiyonun $0$'da basit bir kutbu olabilir. $g = 1$ için homomorfizma, holomorf bir fonksiyonla çarpma değildir. $\mathcal{H}om(\mathcal{I}, \mathcal{O})$ demeti yine $\mathcal{O}$'ya izomorftur, ama bu kez $\varphi \mapsto \varphi(z)$ ile.
:::

::: solution exr:ochr-closed-bidisc
*Madde 1.* $\mathcal{O}(\bar D)$'nin bir $f \ne 0$ elemanının $\bar D$'de yalnızca sonlu sayıda sıfırı vardır. Demek ki $f = pu$'dur; burada $p$, bütün sıfırları $\bar D$'de olan monik bir polinomdur ve $u$'nun $\bar D$'de sıfırı yoktur. O zaman $u$, $\mathcal{O}(\bar D)$'nin bir tersinir elemanıdır. Böyle iki elemanın çarpımı $0$ değildir, dolayısıyla halka bir tamlık bölgesidir.

$I \ne 0$ bir ideal olsun. Bu ayrışım gereğince $I$, bütün sıfırları $\bar D$'de olan monik polinomlar içerir. $p$, bunların en küçük dereceli olanlarından biri olsun. $g = p_1u_1$, $I$'nın $0$'dan farklı herhangi bir elemanı olsun. $p$ ve $p_1$'in monik en büyük ortak böleni $p_2$, $p$ ile $p_1$'in, katsayıları polinom olan bir bileşimidir. Demek ki $p_2 \in I$'dır. $p_2$, $p$'yi böler, dolayısıyla sıfırları $\bar D$'dedir. $p$'nin seçimi gereğince $p_2 = p$'dir. Demek ki $p$, $p_1$'i ve $g$'yi böler ve $I = (p)$'dir.

*Madde 2.* $0$ yakınında $f_i = 0$ ise $e_i$ bir bağıntıdır ve öteki bileşenler öteki fonksiyonların bir bağıntısını oluşturur. Demek ki hiçbir $f_i$'nin $0$ yakınında $0$ olmadığını varsayabiliriz.

*Fonksiyonların biçimi.* $z$'nin en büyük kuvvetini dışarı alır ve $g_i(0, w) \not\equiv 0$ olan $f_i = z^{m_i}g_i$ elde ederiz. Bağıntıları değiştirmeden bütün $f_i$'leri $z$'nin aynı kuvvetine bölebiliriz. Demek ki $q$ son numara olmak üzere $m_q = 0$ varsayabiliriz. $g_i$'ler $w$'ye göre düzenlidir. @thm:wprp-preparation gereğince $0$ yakınında $g_i = u_iW_i$'dir; burada $u_i$'nin sıfırı yoktur ve $W_i$, $w$'ye göre derecesi $k_i$ olan bir Weierstrass polinomudur. $(a_i) \mapsto (u_ia_i)$ dönüşümü bağıntı modülleri arasında bir izomorfizmadır, dolayısıyla $f_i = z^{m_i}W_i$ ve $f_q = W_q$ varsayabiliriz. $k$, $k_i$'lerin en büyüğü olsun.

*Bidisk.* @lem:wprp-good gereğince öyle bir $\rho_0$ vardır ki her $\rho \le \rho_0$ için şu özelliği taşıyan bir $\delta > 0$ vardır. $|z| \le \delta$ için $W_i(z, \cdot)$'nin $k_i$ sıfırının hepsi $D = \{|w| < \rho\}$'dadır. $\rho < \rho_0$'ı istediğimiz kadar küçük alırız ve $K'$, merkezi $0$ ve yarıçapı $\delta$'dan küçük olan kapalı bir disk olmak üzere, $K = K' \times \bar D$ koyarız.

*Bölme.* $a \in \mathcal{O}(K)^q$ bir bağıntı olsun. Bileşenleri $U' \times D_1$ üzerinde holomorftur; burada $U'$, $K'$'den biraz daha büyük bir disk, $D_1$ ise $\bar D$'den biraz daha büyük bir disktir. $z \in U'$ için $W_q(z, \cdot)$'nin bütün sıfırları $D$'dedir, dolayısıyla $U' \times D_1$, $W_q$ için iyidir. @thm:wprp-division gereğince $W_q$'ya bölerek $i < q$ için $U' \times D_1$ üzerinde $a_i = q_iW_q + r_i$ elde ederiz. Burada $r_i$, $w$'ye göre derecesi $k_q$'dan küçük olan ve katsayıları $\mathcal{O}(U')$'de olan bir polinomdur. Şu vektörler bağıntıdır:
$$ T_i = W_qe_i - z^{m_i}W_ie_q \qquad (i < q) $$
Demek ki $b = a - \sum_{i < q} q_iT_i$ de, $i < q$ için $b_i = r_i$ olan bir bağıntıdır. Son bileşen için şu geçerlidir:
$$ b_qW_q = -\sum_{i < q} r_iz^{m_i}W_i . $$
Sağ taraf, $w$'ye göre derecesi en çok $k_q - 1 + k$ olan bir polinomdur. @cor:wprp-polynomial-quotient gereğince ya da polinomların bölünmesiyle $b_q$, $\mathcal{O}(U')$ üzerinde $w$'ye göre derecesi en çok $k - 1$ olan bir polinomdur.

*Kalanlar.* $\mathcal{O}(K)^q$'daki, bileşenleri $\mathcal{O}(K')$ üzerinde $w$'ye göre derecesi $k$'den küçük polinomlar olan bağıntılar bir $N$ $\mathcal{O}(K')$-modülü oluşturur. Bu, $\mathcal{O}(K')$ üzerinde $kq$ ranklı serbest bir modülün alt modülüdür. 1\. madde ve @prop:noeth-pid gereğince $\mathcal{O}(K')$ halkası Noether halkasıdır. @prop:noeth-fg-module gereğince $N$'nin sonlu sayıda $B_1, \dots, B_t$ üreteci vardır. $a$'nın, $T_1, \dots, T_{q - 1}, B_1, \dots, B_t$'nin, katsayıları $\mathcal{O}(K)$'de olan bir bileşimi olduğunu gösterdik. Bu bağıntılar $a$'ya bağlı değildir, dolayısıyla bütün bağıntıların modülü sonlu üreteçlidir.
:::

::: solution exr:ochr-torsion
$x \in X$ ve $M = \mathcal{F}_x$ olsun. İki kez uygulanan @cor:ochr-calculus sonucunun 5. maddesi gereğince iki katlı $\mathcal{H}om$'un $x$'teki sapı $\operatorname{Hom}(\operatorname{Hom}(M, \mathcal{O}_x), \mathcal{O}_x)$ modülüdür. Demek ki $s \in M$ için şunu göstermeliyiz: ancak ve ancak bütün $\varphi \in \operatorname{Hom}(M, \mathcal{O}_x)$'ler için $\varphi(s) = 0$ ise $hs = 0$ olan bir $h \ne 0$ vardır.

*$hs = 0$'dan $\varphi(s) = 0$'a.* $hs = 0$'dan $h\varphi(s) = 0$ elde ederiz. $\mathcal{O}_x$'in sıfır böleni olmadığından $\varphi(s) = 0$'dır.

*Karşıt yön.* Bütün $h \ne 0$'lar için $hs \ne 0$ olsun. $Q$, $\mathcal{O}_x$'in kesirler cismi olsun. $M \to M \otimes Q$'nun çekirdeği, bir $h \ne 0$ tarafından sıfırlanan elemanlardan oluşur. Demek ki $s$'nin $M \otimes Q$ vektör uzayındaki görüntüsü $0$ değildir ve $\lambda(s) \ne 0$ olan bir $\lambda : M \otimes Q \to Q$ doğrusal formu vardır. $s_1, \dots, s_p$, $M$'yi üretsin ve $h \ne 0$, $\lambda(s_i)$'lerin ortak bir paydası olsun. O zaman $\varphi = h\lambda$, $M$'yi $\mathcal{O}_x$'in içine gönderir ve $\varphi(s) = h\lambda(s) \ne 0$'dır.

Bir kesit, ancak ve ancak bütün filizleri saplar üzerindeki dönüşümlerin çekirdeklerindeyse çekirdektedir. Demek ki çekirdek $\mathcal{T}(\mathcal{F})$'dir. İki katlı $\mathcal{H}om$, @cor:ochr-calculus sonucunun 5. maddesi gereğince, çekirdek de 2. maddesi gereğince koherenttir.
:::

::: solution exr:ochr-no-zeros
*Madde 1.* $x \in X$ olsun. En az bir $f_i$ için $f_i(x) \ne 0$'dır. Demek ki $f_i$, $\mathcal{O}_x$'te tersinirdir ve sapı üretir.

*Madde 2.* Hayır. $\mathbb{C}^2 \setminus \{0\}$ üzerinde $z$ ve $w$ fonksiyonlarının ortak sıfırı yoktur. $g_1, g_2 \in \mathcal{O}(\mathbb{C}^2 \setminus \{0\})$ ile $g_1z + g_2w = 1$ olduğunu varsayalım. @thm:aset-riemann teoreminin 2. maddesi gereğince $g_1$ ve $g_2$, $\mathbb{C}^2$'ye genişler. Süreklilik gereğince denklem $0$'da da geçerlidir. Ama orada $0 = 1$ der.

Demek ki elemanları $z$ ve $w$ olan $\mathcal{O}^2 \to \mathcal{O}$ homomorfizması, $\mathbb{C}^2 \setminus \{0\}$ üzerinde demet morfizması olarak örtendir, global kesitler üzerinde ise örten değildir.
:::

::: solution exr:ochr-double-line
*Madde 1.* $\mathcal{O}_2$'deki bir filizin kuvvet serisini $z$'nin kuvvetlerine göre sıralarız. Seri, tam olarak bir $g$, bir $h$ ve bir $k$ ile, $g(w) + z \, h(w) + z^2k(z, w)$'dir. $z^2$'nin bir katı için $g = h = 0$'dır. Demek ki $(z^2)$ modülündeki sınıflar $(g, h)$ ikilileriyle verilir. Çarpım şudur:
$$ (g_1 + zh_1)(g_2 + zh_2) = g_1g_2 + z \, (g_1h_2 + g_2h_1) . $$

*Madde 2.* $F$ dönüşümü $z = 0$ doğrusundan $\mathbb{C}$'ye bir homeomorfizmadır, dolayısıyla sonludur. 1\. madde gereğince, doğrunun her noktasında, $F_\ast\mathcal{O}_L = \mathcal{O} \oplus z\mathcal{O}$'dur. Bu, 2 ranklı serbest bir demettir, dolayısıyla her yerde $\nu = 2$'dir. Her nokta üzerindeki lif, @ex:ochr-double-point içindeki gibi bir çift noktadır.

*Madde 3.* $(0, w)$ noktasındaki değer $g(w)$'dir. Demek ki bütün değerler ancak ve ancak $g = 0$ ise $0$'dır ve $h$ keyfîdir. $L$ üzerindeki $z$ fonksiyonunun her noktadaki değeri $0$'dır, ama kendisi $0$ değildir.
:::

::: solution exr:ochr-fiber-program
*Madde 1.* $\mathfrak{m} = \mathfrak{m}_n$ yazarız. $I + \mathfrak{m}^{N + 1} \subseteq I + \mathfrak{m}^N$ ideallerinin koboyutları sonludur: $c_{N + 1}$ ve $c_N$. Bunlar eşitse idealler de eşittir, dolayısıyla $\mathfrak{m}^N \subseteq I + \mathfrak{m} \cdot \mathfrak{m}^N$'dir. Sonlu üreteçli $E = (I + \mathfrak{m}^N)/I$ modülü için bu, $E = \mathfrak{m}E$ der. @thm:jrad-nakayama gereğince $E = 0$, yani $\mathfrak{m}^N \subseteq I$'dır. Demek ki $\mathcal{O}_n/I = \mathcal{O}_n/(I + \mathfrak{m}^N)$'nin boyutu $c_N$'dir.

*Madde 2.* $g_1, \dots, g_m$, $I$'yı üreten polinomlar olsun. $\mathcal{O}_n/\mathfrak{m}^N$ uzayının bir tabanı, derecesi $N$'den küçük olan tek terimlilerdir. Bu uzayda $I$'nın görüntüsünü, derecesi en az $N$ olan bütün terimlerin atıldığı, $|\alpha| < N$ olan $z^\alpha g_j$ çarpımları gerer. Demek ki $c_N$, tek terimlilerin sayısından bu vektörlerin rankının çıkarılmasıyla elde edilir. $\mathbb{Q}$ üzerindeki rank, $\mathbb{C}$ üzerindeki ranktır da. Program, rank için `Space` türünü kullanır:

```go file=examples/N15/syzygies/syzygies.go region=quotient
// Quotient is the dimension c_N of the germs in n variables modulo the ideal
// of the polynomials g and modulo all monomials of degree N.
func Quotient(n int, g []Vec, N int) int {
    s, count := &Space{}, 0
    for d := 0; d < N; d++ {
        for _, m := range Monomials(n, d) {
            count++
            for _, f := range g {
                v := f.Times(m)
                for k := range v {
                    if k.Degree() >= N {
                        delete(v, k)
                    }
                }
                s.Add(v, Vec{})
            }
        }
    }
    return count - len(s.pivot)
}
```

Aynı dosyadaki `Dimension` fonksiyonu bunu $N = 1, 2, \dots$ için, $c_N = c_{N + 1}$ olana kadar çağırır.

*Madde 3.* $\nu(y)$ sayısı, lifin bütün noktaları üzerinden bir toplamdır. Program her seferinde bir noktayı ele alır ve bu noktanın önce $0$'a taşınması gerekir.

- $(z^2, w^2)$: $0$ üzerindeki lif $0$ noktasıdır. Program $N = 1, 2, 3, 4$ için $c_N = 1, 3, 4, 4$ verir, dolayısıyla $\nu(0) = 4$'tür.
- $0$ üzerinde $(z^2 - w, w^2 - z)$: $0$ noktasında program $1$ boyutunu verir. Ama lifin dört noktası vardır: $w = z^2$ ile $z^4 = z$'nin çözümleri. Türevin $4zw - 1$ determinantı $4z^3 - 1$'dir, dolayısıyla $-1$ ya da $3$'tür. @thm:hsev-inverse gereğince dört noktanın hepsi basittir ve $\nu(0) = 4$'tür.
- $(z^2 - w^3, zw)$: $zw = 0$ ve $z^2 = w^3$'ten $z = w = 0$ elde ederiz, dolayısıyla $0$ üzerindeki lif bir noktadır. Program $\nu(0) = 5$ verir. Halkanın bir tabanı $1, z, w, w^2, w^3$'tür, çünkü $z^2 = w^3$, $zw = 0$ ve $w^4 = wz^2 = 0$'dır.
- $(-\frac14, -\frac14)$ üzerinde $(z^2 - w, w^2 - z)$: @ex:ochr-fibers gereğince lifin noktaları $z = \frac12$ ve $z = -\frac12 \pm i$ olan noktalardır. $(\frac12, \frac12)$'de $z, w$ yerine $z + \frac12, w + \frac12$ koyar ve $z^2 + z - w$ ile $w^2 + w - z$'yi elde ederiz. Program $2$ verir. Öteki iki noktada $w = z^2 + \frac14 = -\frac12 \mp i$'dir, dolayısıyla $zw = \frac54$ ve $4zw - 1 = 4 \ne 0$'dır. Bunlar basittir. Demek ki $\nu(-\frac14, -\frac14) = 2 + 1 + 1 = 4$'tür.

İkinci dönüşüm için iki toplam da, olması gerektiği gibi, $4$'tür, çünkü direkt görüntüsü 4 ranklı serbest bir demettir.
:::

::: solution exr:ochr-maximal-powers
$i = 0, \dots, m$ için $g_i = z^{m - i}w^i$ olsun. Şu $m$ bağıntı
$$ r_i = w \, e_{i - 1} - z \, e_i \qquad (i = 1, \dots, m) $$
geçerlidir, çünkü $wz^{m - i + 1}w^{i - 1} = z \cdot z^{m - i}w^i$'dir.

*Bütün bağıntıları üretirler.* $m$ üzerinden tümevarım kullanırız. $m = 0$ için bir üreteç, $1$, ve yalnızca $0$ bağıntısı vardır. $m \ge 1$ ve $\sum_i a_ig_i = 0$ olsun. $i < m$ olan bütün $g_i$'ler $z$'nin katlarıdır, dolayısıyla $z$, $a_mw^m$'yi böler ve bir $h$ filizi için $a_m = -hz$'dir. $a - hr_m$ bağıntısının son bileşeni $0$'dır. Denklemini $z$'ye böler ve $m - 1$ için olan üreteçlerin bir bağıntısını elde ederiz. Tümevarım gereğince bu, $r_1, \dots, r_{m - 1}$'in bir bileşimidir.

*Kendi bağıntıları yoktur.* $\sum_i h_ir_i = 0$ olsun. $0$ numaralı bileşen $h_1w = 0$'dır, dolayısıyla $h_1 = 0$'dır. O zaman $1$ numaralı bileşen $h_2w = 0$'dır ve bu böyle devam eder. Demek ki bütün $h_i$'ler $0$'dır. Çözülüm şudur:
$$ 0 \longrightarrow \mathcal{O}_2^m \longrightarrow \mathcal{O}_2^{m + 1} \longrightarrow \mathcal{O}_2 \longrightarrow \mathcal{O}_2/I \longrightarrow 0 . $$
Matrislerinin bütün elemanları $\mathfrak{m}_2$'dedir. Demek ki $\otimes \, \mathbb{C}$'den sonra bütün diferansiyeller $0$'dır ve $p_0 = 1$, $p_1 = m + 1$, $p_2 = m$'dir. $m = 1$ için bu @eq:ochr-koszul-two dizisidir.
:::

::: solution exr:ochr-real-umbrella
*Madde 1.* $g \in \mathcal{J}_0$ olsun. $g$'nin $0$'daki kuvvet serisi küçük karmaşık $x, y, z$ için de yakınsar. $G$, $0 \in \mathbb{C}^3$ yakınındaki bu holomorf fonksiyon olsun. $s$ ve $y$ gerçek olmak üzere $(sy, y, s^2)$ noktaları $A$'dadır, dolayısıyla küçük gerçek $s$ ve $y$ için $G(sy, y, s^2) = 0$'dır. O zaman $(s, y)$'nin bu fonksiyonunun kuvvet serisinin bütün katsayıları $0$'dır ve denklem bütün küçük karmaşık $s$ ve $y$ için geçerlidir.

$(x, y, z)$, $0$ yakınında $x^2 = y^2z$ olan karmaşık bir nokta olsun. $y \ne 0$ için $s = x/y$ koyun. O zaman $s^2 = z$'dir, dolayısıyla $s$ küçüktür ve nokta $(sy, y, s^2)$'dir. $y = 0$ için $x = 0$'dır ve nokta, $z$'nin bir $s$ köküyle, $(sy, y, s^2)$'dir. Demek ki $0$ yakınında karmaşık şemsiye üzerinde $G = 0$'dır. $f$, $0$'da indirgenemez olduğundan (@ex:aset-umbrella) @thm:aset-hypersurface, holomorf bir $H$ ile $G = Hf$ verir.

$H$'nin bütün katsayılarının yerine karmaşık eşleniklerini koyun ve sonuca $H^\ast$ deyin. $G$ ve $f$'nin katsayıları gerçek olduğundan $G = H^\ast f$'dir. Demek ki $H^\ast = H$'dir ve $H$'nin katsayıları gerçektir. Buna göre $g \in (f)$'dir. Öteki kapsama geçerlidir, çünkü $A$ üzerinde $f = 0$'dır.

*Madde 2.* $a$ yakınında $z < 0$'dır. Demek ki $x^2 = y^2z$ yalnızca $x = y = 0$ için geçerlidir ve $A$, $z$-eksenidir. $x$, $y$ ve $z - c$'ye göre, $x = y = 0$ için $0$ olan bir kuvvet serisinin her teriminde bir $x$ ya da $y$ çarpanı vardır. Demek ki $\mathcal{J}_a = (x, y)$'dir.

*Madde 3.* $\mathcal{J}$'nin sonlu tipli olduğunu varsayalım. Her halka demeti için geçerli olan @lem:ochr-near lemmasının 1. maddesi gereğince $f$, $\mathcal{J}$'yi $0$ yakınında üretir. Demek ki mutlak değerce küçük bir $c < 0$ ile $a = (0, 0, c)$ için $\mathcal{J}_a$'yı üretir. Ama $x \in \mathcal{J}_a$'dır ve $f$'nin bütün katları $(x, y)^2$'dedir. Bu bir çelişkidir.

Karmaşık noktalar için böyle bir $a$ yoktur: $(0, 0, c)$ yakınında karmaşık şemsiye iki yüzeyden oluşur.
:::

::: solution exr:ochr-normalization
*Madde 1.* $A$'nın her noktasının tam olarak bir ters görüntüsü vardır: orijin için $0$, öteki noktalar için $w/z$. $K \subseteq A$ kompaktsa $t^2$, $F^{-1}(K)$ üzerinde sınırlıdır, dolayısıyla bu kapalı küme kompakttır. Buna göre $F$, $\mathbb{C}^2$'ye bir dönüşüm olarak da sonludur. @eq:ochr-finite-stalk gereğince $F_\ast\mathcal{O}_{\mathbb{C}}$'nin $F(t_0)$'daki sapı $\mathcal{O}_{\mathbb{C}, t_0}$'dır ve $A$'nın dışında $0$'dır.

$\theta : \mathcal{O}^2 \to F_\ast\mathcal{O}_{\mathbb{C}}$, $\theta(e_1) = 1$ ve $\theta(e_2) = -t$ olan homomorfizma, yani şu olsun:
$$ \theta(a, b) = a(t^2, t^3) - t \, b(t^2, t^3) . $$
@ex:ochr-support içinde $M$'nin $(w, z)$ ve $(z^2, w)$ sütunlarının çekirdekte olduğunu gördük. Her noktada $\theta$'nın örten olduğunu ve sütunların $\theta$'nın çekirdeğini ürettiğini gösterelim.

*$A$'nın dışında.* Orada $\det M$ tersinirdir, dolayısıyla sütunlar $\mathcal{O}^2$'yi üretir ve direkt görüntü $0$'dır.

*$0$'da.* $t$'ye göre bir kuvvet serisi $g(t^2) + t \, h(t^2)$'dir, dolayısıyla $\theta$ örtendir. $\theta(a, b) = 0$ olsun. $w^2 - z^3 = \det M$ olduğundan $(w^2 - z^3) \, e_i$ vektörleri sütunların bileşimleridir. Demek ki @thm:wprp-division gereğince sütunların bileşimlerini çıkarabilir ve $a = a_0(z) + a_1(z)w$ ile $b = b_0(z) + b_1(z)w$ elde ederiz. O zaman şu geçerlidir:
$$ a_0(t^2) + t^3a_1(t^2) - t \, b_0(t^2) - t^4b_1(t^2) = 0 . $$
Çift kısım $a_0(z) = z^2b_1(z)$, tek kısım $b_0(z) = za_1(z)$ verir. Demek ki şu geçerlidir:
$$ (a, b) = (a_1w + b_1z^2, \; a_1z + b_1w) = a_1 \cdot (w, z) + b_1 \cdot (z^2, w) . $$

*$t_0 \ne 0$ olan $F(t_0)$'da.* Orada $z$ tersinirdir. Birinci sütun gereğince $e_2$, sütunlar modülünde $-\frac{w}{z} \, e_1$'dir. O zaman ikinci sütun $\bigl(z^2 - \frac{w^2}{z}\bigr)e_1$'dir, yani tersinir bir eleman ile $(w^2 - z^3) \, e_1$'in çarpımıdır. Demek ki $M$'nin koçekirdeği, $e_1$ üreteciyle, $\mathcal{O}_x/(w^2 - z^3)$'tür. Bunun üzerinde $\theta$, $g \mapsto g(t^2, t^3)$ dönüşümüdür. Bu dönüşüm birebirdir, çünkü @thm:aset-hypersurface gereğince $A$ üzerinde sıfır olan bir filiz $w^2 - z^3$'ün bir katıdır. Örtendir: $A$ üzerinde $t = w/z$'dir, dolayısıyla $t_0$'daki bir $k(t)$ filizi $k(w/z)$'nin görüntüsüdür.

*Madde 2.* @thm:aset-hypersurface gereğince $\mathcal{O}_A = \mathcal{O}/(w^2 - z^3)$'tür. $t_0 \ne 0$ olan $F(t_0)$ noktalarında $\mathcal{O}_A \to F_\ast\mathcal{O}_{\mathbb{C}}$'nin örten olduğunu gördük. $0$'da görüntü $1$, $t^{2i}$ ve $t^{2i + 3} = (t^2)^i \, t^3$ kuvvetlerini ve bunlara göre bütün serileri içerir. Bunlar, $t$ terimi olmayan bütün serilerdir. Demek ki koçekirdeği $t$'nin sınıfı gerer. Bu sınıf $0$ değildir, çünkü $t^2$ ve $t^3$'e göre hiçbir seri $t$ terimini içermez. Sap $\mathbb{C}$'dir ve $f$ onun üzerinde $f(0)$ ile etki eder.
:::

::: solution exr:ochr-noetherian
$R$'nin iki elemanı, $K$'yi içeren ortak bir açık bidisk üzerinde holomorftur. Demek ki $R$, @thm:hsev-identity gereğince bir tamlık bölgesidir. $x \in K$ ve $R$'nin bir $I$ ideali için $I\mathcal{O}_x$, $\mathcal{O}_x$'in, $I$'nın elemanlarının filizleriyle üretilen ideali olsun.

*Madde 1.* $R$ bir Noether halkası değilse, sonlu üreteçli ideallerin bir $I_1 \subsetneq I_2 \subsetneq \cdots$ zinciri vardır. Bu yüzden sonlu üreteçli ideallerin her $I_1 \subseteq I_2 \subseteq \dots$ zincirinin sonunda sabit olduğunu gösteriyoruz.

$k_0$ alıştırmadaki gibi olsun ve $s_1, \dots, s_m$, $I_{k_0}$'ı üretsin. Bunlar $K$ yakınında bir $\mathcal{J}$ ideal demeti üretir ve bu, @cor:ochr-calculus gereğince koherenttir. $k \ge k_0$ ve $g \in I_k$ olsun. Her $x \in K$'de $g \in I_k\mathcal{O}_x = \mathcal{J}_x$'tir. Demek ki $g$, $K$'nin her noktasının yakınında, dolayısıyla $K$ yakınında, $\mathcal{J}$'nin bir kesitidir. Kullanabileceğimiz sonuç gereğince, $c_i \in R$ ile, $g = \sum_i c_is_i$'dir. Demek ki $g \in I_{k_0}$'dır ve $I_k = I_{k_0}$'dır.

Bütün $I_k$'ler $0$ ise ispatlanacak bir şey yoktur. Aksi hâlde ilk idealleri dışarıda bırakır ve $I_1 \ne 0$ varsayarız.

*Madde 2.* $U$, $K$'yi içeren ve üzerinde $f$'nin holomorf olduğu açık bir bidisk olsun. $f$'nin $K$'de sıfırı yoksa bütün $x \in K$'ler için $I_1\mathcal{O}_x = \mathcal{O}_x$'tir ve $k_0 = 1$ alabiliriz. Aksi hâlde $A = \{f = 0\}$'ın boyutu her noktasında 1'dir. @thm:ochr-singular gereğince $\operatorname{Sing} A$, $U$'da $0$ boyutlu analitik bir kümedir. $r = 0$ ile @thm:aset-dimension teoreminin 4. maddesi gereğince noktaları yalıtılmıştır. $U$'da kapalıdır, dolayısıyla $E = K \cap \operatorname{Sing} A$, yalıtılmış noktalardan oluşan kompakt bir kümedir ve sonludur.

*Bir noktaya indirgeme.* Her $p \in A \cap K$ noktasının, $(A \cap K \cap N_p) \setminus E$, $(A \cap K) \setminus E$'nin sonlu sayıda bağlantılı alt kümesinin bir birleşimi tarafından içerilecek biçimde bir $N_p$ komşuluğu olduğunu göstermek yeterlidir. O zaman sonlu sayıda $N_p$ kompakt $A \cap K$ kümesini örter. Demek ki $(A \cap K) \setminus E$, sonlu sayıda bağlantılı kümenin birleşimidir ve yalnızca sonlu sayıda bileşeni vardır.

*Dallar.* Doğrusal bir koordinat değişiminden sonra $f$, $p$'de ikinci koordinata göre düzenlidir. Demek ki $p$ yakınında $A$ kümesi, sonlu sayıda indirgenemez Weierstrass polinomunun sıfır kümelerinin birleşimidir. @thm:wprp-puiseux gereğince bunların her biri $p$ yakınında, bir $|t| < \varepsilon$ diskinden $U$'ya giden, $\gamma(0) = p$ ve $t \ne 0$ için $\gamma(t) \ne p$ olan holomorf bir $\gamma$ dönüşümünün görüntüsüdür. Küçük $\varepsilon$ için, $t \ne 0$ ise $\gamma(t) \notin E$'dir. Küçük $\varepsilon$ için şu kümenin
$$ S = \{t : 0 < |t| < \varepsilon , \; \gamma(t) \in K\} $$
sonlu sayıda bağlantılı kümenin birleşimi olduğunu göstermek yeterlidir. Bunların $\gamma$ altındaki görüntüleri $(A \cap K) \setminus E$'nin bağlantılı alt kümeleridir. Geriye kalan başka nokta yalnızca $p$'dir ve bir nokta bağlantılı bir kümedir.

*Koşullar.* $i = 1, 2$ için $x_i(t)$, $\gamma(t)$'nin $z_i$ koordinatı olsun. $|x_i(0)| \le r_i$'dir. $|x_i(0)| < r_i$ ise ya da $x_i$ sabitse bütün küçük $t$'ler için $|x_i(t)| \le r_i$ geçerlidir. Öteki durumlarda, sabit olmayan ve $\varphi_i(0) = 0$ olan holomorf bir $\varphi_i$ ile, $x_i(t) = x_i(0) \, e^{\varphi_i(t)}$'dir. Koşul $\operatorname{Re} \varphi_i(t) \le 0$'dır.

*Yaylar.* $c \ne 0$ ve $e \ge 1$ ile $\varphi = \varphi_i = ct^e + \cdots$ olsun. $t = \sigma e^{i\theta}$ kutupsal koordinatlarında şu geçerlidir:
$$ \operatorname{Re} \varphi(\sigma e^{i\theta}) = \sigma^e \, G(\sigma, \theta) , \qquad G(0, \theta) = \operatorname{Re}(ce^{ie\theta}) . $$
Burada $G(\sigma, \theta) = \frac{1}{2\sigma^e}\bigl(\varphi(\sigma e^{i\theta}) + \varphi^\ast(\sigma e^{-i\theta})\bigr)$'dır ve $\varphi^\ast$'ın katsayıları karmaşık eşleniklerdir. Bu fonksiyon, $0$ yakınındaki karmaşık $\sigma$ ve gerçek doğrunun yakınındaki karmaşık $\theta$ için de holomorftur. Bir çember üzerinde $G(0, \cdot)$'nin $2e$ sıfırı vardır ve türevi bu sıfırlarda $0$ değildir.

@thm:hsev-inverse teoreminin 2. maddesi gereğince $G$'nin böyle bir $\theta_0$ sıfırının yakınındaki sıfırları, holomorf bir $\theta(\sigma)$ fonksiyonuyla, $(\sigma, \theta(\sigma))$ noktalarıdır. Gerçek $\sigma$ için $\theta(\sigma)$ sayısı gerçektir: karmaşık eşleniği de bir sıfırdır ve yalnızca bir sıfır vardır. $2e$ sıfırın komşuluklarının dışında $|G(0, \cdot)|$'nin çember üzerinde pozitif bir alt sınırı vardır. Demek ki küçük $\sigma$ için başka sıfır yoktur. Buna göre $\{\operatorname{Re} \varphi_i = 0\}$, $0 < \sigma < \varepsilon$ için, $2e$ tane $\theta = \theta(\sigma)$ yayından oluşur.

*Açı dilimleri.* $i = 1$ ve $i = 2$ için olan yayları birlikte alırız. $\theta(\sigma)$ fonksiyonlarının ikisinin farkı $\sigma = 0$ yakınında holomorftur, dolayısıyla $0$'dır ya da, $\varepsilon$ küçükse, $0 < \sigma < \varepsilon$ için sıfırı yoktur. Demek ki iki yay eşit ya da ayrıktır. Birbirinden farklı sonlu sayıda yay, $0 < |t| < \varepsilon$ kümesini, komşu yaylar arasında kalan sonlu sayıda açık açı dilimine ayırır. Açı dilimleri ve yaylar bağlantılıdır. Bunların her biri üzerinde her $\operatorname{Re} \varphi_i$ fonksiyonu ya özdeş olarak $0$'dır ya da sıfırı yoktur ve işareti değişmez. Demek ki her açı dilimi ve her yay ya $S$'nin içindedir ya da $S$ ile kesişmez. Hiç yay yoksa bütün $0 < |t| < \varepsilon$ kümesi, var olan biricik açı dilimidir. Bu, 2. maddeyi ispatlar.

*Madde 3.* $x \in (A \cap K) \setminus E$ olsun. $x$ yakınında $A$ kümesi 1 boyutlu bir altmanifolddur. Demek ki $x$ yakınında, $x = (0, 0)$ ve $A = \{t = 0\}$ olan $(t, s)$ koordinatları vardır.

*$f$'nin filizi.* $t$, $u$'yu bölmemek üzere $f = t^Mu$ yazarız. $u(x) = 0$ ise $u$'nun indirgenemez bir $p$ çarpanı vardır. Bu yalnızca $A$ üzerinde sıfırdır, dolayısıyla $\{p = 0\}$ üzerinde $t = 0$'dır ve @thm:aset-hypersurface gereğince $p$, $t$'yi böler. $t$ asal olduğundan $p$, $t$ ile tersinir bir elemanın çarpımıdır ve $t$, $u$'yu böler. Bu yanlıştır. Demek ki $u$ tersinirdir.

*İdeal.* $m = m_k(x)$, $t^m$ kuvvetinin $I_k\mathcal{O}_x$'in bütün elemanlarını böldüğü en büyük sayı olsun. $f \in I_k$ olduğundan $m \le M$'dir. $I_k\mathcal{O}_x = t^m\mathfrak{a}$ olsun. O zaman $\mathfrak{a}$, $t^{M - m}$'yi ve $t$'nin bölmediği bir $h$ elemanını içerir. Demek ki $h(0, s) \ne 0$'dır ve, bir $e \ge 0$ ve tersinir bir $v$ ile, $h = s^ev + tb$'dir. Buna göre $s^e \in \mathfrak{a} + (t)$ ve $s^{e(M - m)} \in \mathfrak{a} + (t^{M - m}) = \mathfrak{a}$'dır. Demek ki $\mathfrak{a}$, $t$'nin bir kuvvetini ve $s$'nin bir kuvvetini içerir. $e = 0$ ya da $M = m$ için $\mathcal{O}_x$'tir, aksi hâlde koboyutu sonludur.

*Sayı yerel sabittir.* $h_1, \dots, h_l$, $I_k$'yi üretsin. $x$ yakınında $h_i = t^mh'_i$'dir ve en az bir $h'_j$'nin $x$'teki filizini $t$ bölmez. Demek ki $h'_j(0, s)$, $s = 0$ yakınında özdeş olarak $0$ değildir. Özdeşlik teoremi gereğince küçük $s_0$ için $(0, s_0)$'daki filizi $0$ değildir. Demek ki $A$'nın $x$ yakınındaki noktalarında $m_k = m$'dir. Yerel sabit bir fonksiyon her bağlantılı bileşen üzerinde sabittir.

*Madde 4.* $I_k \subseteq I_{k + 1}$'den $m_{k + 1}(x) \le m_k(x)$ elde ederiz. 2\. ve 3. maddeler gereğince $m_k$ fonksiyonlarının tanımlı olduğu bileşenlerin sayısı sonludur ve bu fonksiyonlar her bileşen üzerinde sabittir. $\ge 0$ tam sayılarının azalan bir dizisi sonunda sabit olur. Demek ki bütün $k \ge k_1$'ler için $(A \cap K) \setminus E$ üzerinde $m_k = m_{k_1}$ olan bir $k_1$ vardır.

*Kötü noktalar.* $\mathcal{J}$, $I_{k_1}$'in üreteçlerinin, $K \subseteq U_1 \subseteq U$ olan açık bir $U_1$ bidiski üzerinde ürettiği koherent ideal demeti olsun. @prop:ochr-free gereğince $\mathcal{J}$'nin yerel serbest olmadığı noktalar $U_1$'de analitik bir $Z$ kümesi oluşturur. $A$'nın dışında $\mathcal{J} = \mathcal{O}$ olduğundan $Z \subseteq A$'dır. Bir $x \in A \setminus \operatorname{Sing} A$ noktasında $\mathcal{J}_x = t^m\mathfrak{a}$'dır ve $\mathfrak{a}$, $t$ ve $s$'nin kuvvetlerini içerir. Demek ki $x$ yakınında ve $x$ dışında $\mathfrak{a}$'daki fonksiyonlar $\mathcal{O}$'yu üretir ve $\mathcal{J} = (t^m)$ serbesttir. Buna göre $Z \setminus \operatorname{Sing} A$'nın noktaları $Z$'de yalıtılmıştır. $\operatorname{Sing} A$'nın noktaları da yalıtılmıştır. $Z$'nin bir noktadaki boyutu $\ge 1$ olsaydı $Z$, boyutu $\ge 1$ olan bir altmanifold içerirdi. Bunun, $\operatorname{Sing} A$'nın dışında, $Z$'de yalıtılmış olmayan bir noktası vardır. Demek ki $Z$'nin boyutu $0$'dır ve $Z \cap K$ sonludur.

*Öteki noktalar.* $x \in (A \cap K) \setminus (E \cup Z)$ olsun. O zaman $\mathcal{J}_x = t^m\mathfrak{a}$ serbesttir, dolayısıyla bir $b$ için $\mathfrak{a} = (b)$'dir. Bu $b$, $t^{M - m}$'yi ve $t$'nin bölmediği $h$ elemanını böler. Demek ki $b$ tersinirdir ve $I_{k_1}\mathcal{O}_x = (t^m)$'dir. $k \ge k_1$ için şunu elde ederiz:
$$ (t^m) = I_{k_1}\mathcal{O}_x \subseteq I_k\mathcal{O}_x \subseteq (t^{m_k(x)}) = (t^m) . $$
Demek ki $I_k\mathcal{O}_x$ idealleri $k \ge k_1$ için eşittir. $x \in K \setminus A$ için bütün $I_k\mathcal{O}_x$'ler $\mathcal{O}_x$'tir. Geriye $E \cup (Z \cap K)$'nin sonlu sayıda noktası kalır. $\mathcal{O}_x$ bir Noether halkası olduğundan (@thm:wprp-noetherian) bunların her birinde $I_k\mathcal{O}_x$ zinciri sonunda sabit olur. Demek ki 1. maddedeki gibi bir $k_0 \ge k_1$ vardır ve $R$ bir Noether halkasıdır.
:::

::: solution exr:ochr-lean
$f : M \to N$ doğrusal, $M$ ve $N$ koherent olsun.

*Çekirdek sonlu üreteçlidir.* $R^n$'den $M$ üzerine doğrusal bir $g$ dönüşümü alın. $N$ koherent olduğundan $f \circ g$'nin çekirdeği sonlu üreteçlidir. Bunun $g$ altındaki görüntüsü $\ker f$'dir: $\ker f$'nin bir elemanı, bir $a$ için, $g(a)$'dır ve $f(g(a)) = 0$'dır.

*Bağıntılar.* $h : R^n \to \ker f$ doğrusal olsun. $\ker f \to M$ içermesi birebirdir. Demek ki $h$'nin çekirdeği, $R^n \to M$ bileşkesinin de çekirdeğidir ve $M$ koherent olduğundan bu, sonlu üreteçlidir.

```lean
import Mathlib.RingTheory.Finiteness.Basic
import Mathlib.RingTheory.Finiteness.Cardinality
import Mathlib.LinearAlgebra.Pi

/-- A coherent module: finitely generated, with finitely generated relations. -/
def IsCoh (R M : Type*) [CommRing R] [AddCommGroup M] [Module R M] : Prop :=
  Module.Finite R M ∧ ∀ (n : ℕ) (f : (Fin n → R) →ₗ[R] M), (LinearMap.ker f).FG

theorem IsCoh.ker {R M N : Type*} [CommRing R] [AddCommGroup M] [AddCommGroup N]
    [Module R M] [Module R N] (hM : IsCoh R M) (hN : IsCoh R N) (f : M →ₗ[R] N) :
    IsCoh R (LinearMap.ker f) := by
  have := hM.1
  refine ⟨?_, fun n h => ?_⟩
  · -- the generators `g` of `M` and the relations of their images
    obtain ⟨n, g, hg⟩ := Module.Finite.exists_fin' R M
    have h := (hN.2 n (f ∘ₗ g)).map g
    rw [LinearMap.ker_comp, Submodule.map_comap_eq_of_surjective hg] at h
    exact Module.Finite.iff_fg.mpr h
  · -- sections of the kernel have the same relations in `M`
    have h' := hM.2 n ((LinearMap.ker f).subtype ∘ₗ h)
    rwa [LinearMap.ker_comp_of_ker_eq_bot _ (Submodule.ker_subtype _)] at h'
```

Bu, @thm:ochr-serre teoreminin, demetler yerine modüller için, (a) durumudur. Teoremde $\beta$ örtendir. Burada $f$'nin örten olması gerekmez, çünkü ispat yalnızca $N$'nin sonlu sayıda elemanının bağıntılarını kullanır.
:::
