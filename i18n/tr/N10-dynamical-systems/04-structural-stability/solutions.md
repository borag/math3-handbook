---
title: Çözümler
source: content/N10-dynamical-systems/04-structural-stability/solutions.md
source_hash: "fd2f685d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sst-idea
1. $g(x) - f(x) = 0.1x$ ifadesinin $[0, 1]$ üzerinde supremumu $0.1$'dir ve türevi $0.1$'dir. Böylece $d_1(f, g) = 0.1 + 0.1 = 0.2$.
2. Evet. $\alpha = \log 3 / \log 2$ ve $h(x) = \operatorname{sign}(x) |x|^\alpha$ olsun; $h$, $\mathbb{R}$'nin bir homeomorfizmasıdır. O zaman $h(2x) = 2^\alpha h(x) = 3h(x)$ olur, yani $f(x) = 2x$ ve $g(x) = 3x$ için $h \circ f = g \circ h$ geçerlidir. Çelişki yoktur: $h'(0) = 0$ olduğundan $h$'nin tersi $0$ sabit noktasında türevlenebilir değildir ve $h$ pürüzsüz bir eşleniklik değildir.
3. $\varepsilon > 0$ olsun. $\alpha$ rasyonel ise $|\alpha - \beta| < \varepsilon$ olacak şekilde irrasyonel bir $\beta$ seçin, $\alpha$ irrasyonel ise rasyonel bir $\beta$ seçin. O zaman $d_1(R_\alpha, R_\beta) = |\alpha - \beta| < \varepsilon$ olur. İki dönmeden birinin periyodik noktaları vardır, ötekinin yoktur. Bir eşleniklik periyodik noktaları periyodik noktalara götürür, bu yüzden dönmeler eşlenik değildir.
:::

::: answer chk:sst-persistence
1. Burada $p = 0$, $A = 2$ ve $L = (2 - 1)^{-1} = 1$. $r$ yarıçaplı bir yuvar üzerinde $d_1(f, g) = \delta \sup |\cos x| + \delta \sup |\sin x| = \delta(1 + \sin r)$ olur, böylece @eq:sst-move bize $|p_g| \le 2\delta(1 + \sin r)$ verir. $\Phi$'nin $0$'dan bir adımı $\Phi(0) = -L(g(0) - 0) = -\delta$ verir. Sabit nokta $x = -\delta \cos x$ denklemini çözer, yani $-\delta + O(\delta^3)$'tür. Sınır, gerçek uzaklığın yaklaşık iki katıdır.
2. $0.2 < 0.385$ olduğundan üç sabit nokta vardır; bunlar $x^3 - x - 0.2 = 0$ denkleminin kökleridir: $-0.879$, $-0.209$ ve $1.088$. Dıştaki ikisinde $3p^2 > 1$ olur ve bunlar çeker; ortadaki iter.
3. $J_i$ aralığının $(0, 1)$ içinde kalan bir $p_i \pm r$ uç noktasında, ortalama değer teoremi ve $J_i$ üzerinde $|f' - 1| \ge c_1$ olması $|f(x) - x| \ge c_1 r$ verir. $\varepsilon \le c_1 r$ ile $|g(x) - f(x)| < \varepsilon$ değişimi bu işareti tersine çeviremez. Böylece $g(x) - x$ hâlâ $J_i$ boyunca işaret değiştirir ve orada bir sıfırı vardır. $\varepsilon \le c_1$ sınırı tek başına $g' - 1$'i $J_i$ üzerinde $0$'dan uzak tutar; bu en çok bir sıfır verir ama bir sıfırın var olduğunu vermez.
:::

::: answer chk:sst-cat-map
1. $A(0.3, 0.9) = (1.5, 1.2)$, yani $f_A(0.3, 0.9) = (0.5, 0.2)$. $A^{-1}(0.3, 0.9) = (-0.6, 1.5)$, yani $f_A^{-1}(0.3, 0.9) = (0.4, 0.5)$.
2. $A^2 = \left(\begin{smallmatrix} 5 & 3 \\ 3 & 2 \end{smallmatrix}\right)$ ve $A^3 = \left(\begin{smallmatrix} 13 & 8 \\ 8 & 5 \end{smallmatrix}\right)$, yani $\det(A^3 - I) = 12 \cdot 4 - 8 \cdot 8 = -16$. $A^3$'ün izi $18 = \lambda^3 + \lambda^{-3}$ ve $18 - 2 = 16$'dır; @eq:sst-cat-count de bunu söyler.
3. Hayır. Tek özdeğeri $1$'dir ve modülü $1$'dir. Dönüşüm $(x, y) \mapsto (x + y, y)$ olduğundan $f^k(x, y) = (x + ky, y)$ olur. Bir nokta, ancak ve ancak bir $k \ge 1$ için $ky \in \mathbb{Z}$ ise, yani $y$ rasyonel ise periyodiktir. $x$ keyfîdir.
:::

::: answer chk:sst-expanding
1. Evet. $F(x) = 3x + 0.1 \sin 2\pi x$ yükseltmesi için $F'(x) = 3 + 0.2\pi \cos 2\pi x \ge 3 - 0.2\pi = 2.37 > 1$ ve $F(x + 1) - F(x) = 3$ olur, yani derece $3$'tür.
2. Burada $c = \frac12$. Yörünge $x_0 = 0.3$, $x_1 = 0.6 + 0.12 \sin 0.6\pi = 0.7141$ ve $F(x_1) = 1.3113$ olduğundan $x_2 = 0.3113$ olur. Böylece $b_0 = 0$, $b_1 = 1$ ve $b_2 = 0$ ve $h(0.3)$, $[\frac14, \frac38)$ içinde yer alır. Tam değer $h(0.3) = 0.3353$'tür.
3. @eq:sst-expanding-equation eşitliğinde $x = 0$ alınırsa $H(0) = H(F(0)) = 2H(0)$ bulunur, yani $H(0) = 0$. Daha genel olarak $f(p) = p$ ise $h(p) = h(f(p)) = E_2(h(p))$ olur, yani $h(p)$, $E_2$'nin bir sabit noktasıdır ve tek sabit nokta $0$'dır.
:::

::: answer chk:sst-peixoto
1. $\gamma(0) = 2\arctan 1 = \frac{\pi}{2}$. $x = 0$ doğrusu $t = 0$'dır ve orada $\cosh t = 1$ olur. Böylece kararsız dal $y = 0.15 \cdot \frac{\pi}{2} = 0.236$ noktasında, kararlı dal $y = -0.15(\pi - \frac{\pi}{2}) = -0.236$ noktasında keser.
2. $0$ dışındaki her yörünge iki sistemde de aynı yönde dolanan bir çemberdir; periyot birincide $2\pi$, ikincide $\pi$'dir. Bir eşleniklik periyotları korur, bu yüzden sistemler eşlenik değildir. Birim dönüşüm birincinin her yörüngesini ikincinin aynı yöne sahip bir yörüngesi üzerine götürür, yani sistemler topolojik denktir.
3. Denge noktaları $(0, 0)$ ve $(\pm 1, 0)$'dır ve doğrusallaştırmaları $\operatorname{diag}(1, -1)$ ve $\operatorname{diag}(-2, -1)$'dir. Böylece $(0, 0)$ hiperbolik bir eyerdir, $(\pm 1, 0)$ hiperbolik çukurlardır. $y = y_0 e^{-t}$ olduğundan $y_0 \ne 0$ olan bir yörünge kapalı değildir ve $y = 0$ üzerinde denge noktaları dışında kapalı yörünge yoktur. Tek eyer $(0, 0)$'dır. Ondan çıkan yörüngeler, $x$-ekseninin çukurlara yönelen $0 < x < 1$ ve $-1 < x < 0$ parçalarıdır. Yani eyer bağlantısı yoktur ve 1. ve 2. koşullar sağlanır. Karenin sınırında alan içeri doğru bakar, çünkü $x = \pm 2$ için $x' = \mp 6$ ve $y = \pm 2$ için $y' = \mp 2$.
:::

::: answer chk:sst-morse-smale
1. $\partial_x V = -2\pi \sin 2\pi x$ ve $\partial_y V = 0$, yani kritik noktalar $x = 0$ ve $x = \frac12$ çemberlerini oluşturur. Hesse matrisi $\operatorname{diag}(-4\pi^2 \cos 2\pi x, 0)$ tekildir, yani kritik noktalar dejeneredir. Ayrıca kritik noktalar yalıtılmış da değildir.
2. Yörüngeler $\tan \pi y = k \tan \pi x$ eğrileridir ve $(\frac14, \frac14)$, $k = 1$ yani $y = x$ köşegenini verir. $0 < x < \frac12$ üzerinde $x' = 2\pi \sin 2\pi x > 0$ olduğundan yörünge, $t \to -\infty$ iken $(0, 0)$ maksimumundan başlar ve $(\frac12, \frac12)$ minimumunda biter.
3. @def:sst-saddle-connection gereğince bir eyer bağlantısının her iki ucunda bir eyer vardır. Bir kaynaktan bir çukura giden yörünge, kaynağın açık kararsız kümesi ile çukurun açık çekim havzasında yer alır. Bunların kesişimi açıktır, bu yüzden yakın sistemlerde de böyle yörüngeler vardır ve bozulacak bir şey yoktur.
:::

::: solution exr:sst-c1-distance
1. $g - f = 0.01 \sin 10x$ ifadesinin $[0, 1]$ üzerinde supremumu $0.01$'dir. Türevi $0.1 \cos 10x$'in supremumu $x = 0$ noktasında $0.1$'dir. Böylece $d_1(f, g) = 0.11$.
2. $g - f = \delta x^2 (1 - x)$ ifadesinin maksimumu $x = \frac23$ noktasında $\frac{4}{27}\delta$'dır. Türevi $\delta(2x - 3x^2)$, $x = 1$ noktasındaki $-\delta$ ile $x = \frac13$ noktasındaki $\frac13 \delta$ arasındadır. Böylece $d_1(f, g) = \frac{4}{27}\delta + \delta = \frac{31}{27}\delta$.
3. Farkı periyodik olan yükseltmeler $F$ ve tam sayılar $k$ için $G - k$'dir; $G - 1 - F = 0.05 \sin 2\pi x$ en küçük değeri verir. Bunun supremumu $0.05$'dir, türevi $0.1\pi \cos 2\pi x$'inki $0.1\pi$'dir. Böylece $d_1(f, g) = 0.05 + 0.1\pi = 0.364$.
:::

::: solution exr:sst-cat-fixed
$A - I = \left(\begin{smallmatrix} 1 & 1 \\ 1 & 0 \end{smallmatrix}\right)$, yani $(A - I)(x, y) = (x + y, x)$. İki koordinat da tam sayıysa $x \in \mathbb{Z}$ olur, dolayısıyla $[0, 1)$ içinde $x = 0$ ve sonra $y \in \mathbb{Z}$ olduğundan $y = 0$ olur. Tek sabit nokta $0$'dır ve $|\det(A - I)| = |0 - 1| = 1$'dir; @lem:sst-lattice-count de bunu söyler.
:::

::: solution exr:sst-cat-fifth
$(5x, 5y)$ koordinatlarında dönüşüm $(i, j) \mapsto (2i + j, i + j) \bmod 5$ olur. $(1, 0)$'dan başlayan yörünge şudur:
$$ (1, 0), (2, 1), (0, 3), (3, 3), (4, 1), (4, 0), (3, 4), (0, 2), (2, 2), (1, 4) , $$
ardından yeniden $(1, 0)$ gelir. Yani asal periyot $10$'dur ve $G_5$'in $25$ noktasından $10$'u bu yörüngededir. Beş adım sonra yörünge $(\frac45, 0) = -(\frac15, 0)$ noktasındadır. Gerçekten $5$ modülünde $A^5 = M^{10} \equiv F_4^2 I = 9I \equiv -I$ olduğundan $G_5$'in tamamında $f_A^5(x) = -x$ olur.
:::

::: solution exr:sst-linear-line
1. $f'(x) = 1 + a(1 - 2x)$ ifadesi $1 - |a|$ ile $1 + |a|$ arasındadır, yani $f' > 0$. $f(0) = 0$ ve $f(1) = 1$ ile $f$, $[0, 1]$'in artan bir difeomorfizmasıdır. Sabit noktaları $a x(1 - x) = 0$ denklemini çözer; bunlar $0$ ve $1$'dir ve çarpanları $f'(0) = 1 + a$ ve $f'(1) = 1 - a$'dır.
2. İki çarpan da $1$'den farklıdır, yani iki sabit nokta da hiperbolik olur ve @thm:sst-interval uygulanır. $a > 0$ için $(0, 1)$ üzerinde $f(x) > x$ olur, yani içerideki her yörünge, $f'(1) = 1 - a < 1$ olan çeken $1$ sabit noktasına doğru artar.
3. $a = 0$ için $f$ birim dönüşümdür. Her nokta $1$ çarpanıyla sabittir, bu yüzden teorem uygulanmaz ve birim dönüşüm yapısal kararlı değildir: madde 1'deki dönüşümler ona istenildiği kadar yakındır ve yalnızca iki sabit noktası vardır.
:::

::: solution exr:sst-cat-period-two
1. $A^2 - I = \left(\begin{smallmatrix} 4 & 3 \\ 3 & 1 \end{smallmatrix}\right)$ ve determinantı $4 - 9 = -5$'tir.
2. $4x + 3y \in \mathbb{Z}$ ve $3x + y \in \mathbb{Z}$ olmalıdır. İkincinin üç katını birinciden çıkarmak $-5x \in \mathbb{Z}$ verir, yani $x = i/5$ ve sonra $y \equiv -3x$. Beş çözüm $0$, $(\frac15, \frac25)$, $(\frac25, \frac45)$, $(\frac35, \frac15)$ ve $(\frac45, \frac35)$'tir.
3. $f_A(\frac15, \frac25) = (\frac45, \frac35)$ ve $f_A(\frac45, \frac35) = (\frac{11}{5}, \frac75) \equiv (\frac15, \frac25)$. Ayrıca $f_A(\frac25, \frac45) = (\frac85, \frac65) \equiv (\frac35, \frac15)$ ve $f_A(\frac35, \frac15) = (\frac75, \frac45) \equiv (\frac25, \frac45)$. Dördünün hiçbiri sabit değildir, çünkü tek sabit nokta $0$'dır (@exr:sst-cat-fixed); yani asal periyodu $2$ olan iki yörünge oluştururlar.
:::

::: solution exr:sst-cubic
1. $g_\varepsilon - f = -\varepsilon x$ ifadesinin $[-1, 1]$ üzerinde supremumu $|\varepsilon|$'dur ve türevi $-\varepsilon$'dur. Böylece $d_1(f, g_\varepsilon) = 2|\varepsilon|$.
2. Sabit noktalar $x^3 = \varepsilon x$ denklemini çözer, yani $0$ ve $\pm\sqrt\varepsilon$'dir. $g_\varepsilon'(x) = 1 + 3x^2 - \varepsilon$ olduğundan çarpanlar $g_\varepsilon'(0) = 1 - \varepsilon \in (0, 1)$ ve $g_\varepsilon'(\pm\sqrt\varepsilon) = 1 + 2\varepsilon > 1$'dir. Üçü de hiperboliktir; $0$ çeker, $\pm\sqrt\varepsilon$ iter.
3. $\varepsilon < 0$ için $x(x^2 - \varepsilon) = 0$ denkleminin yalnızca $0$ kökü vardır, çünkü $x^2 - \varepsilon > 0$. Böylece $g_\varepsilon$ dönüşümleri $f$'ye istenildiği kadar yakındır; $\varepsilon < 0$ için $0$ yakınında bir sabit nokta, $\varepsilon > 0$ için $0$ merkezli, yarıçapı $\sqrt\varepsilon$'dan büyük her yuvarda üç sabit nokta vardır. @thm:sst-persistence teoremindeki hiçbir $r$ ve $\varepsilon$ seçimi bunların hepsi için yuvarda tek bir sabit nokta veremez. Hiperbolik olmayan bir sabit nokta yakınındaki sabit nokta sayısı kararlı değildir.
:::

::: solution exr:sst-pendulum-connection
1. Bir çözüm boyunca $\varepsilon = 0$ için $\frac{d}{dt} E = y y' + \sin x \cdot x' = y(-\sin x) + y \sin x = 0$. $(\pm\pi, 0)$ eyerlerinde $E = 1$ olur ve $E = 1$, $y^2 = 2(1 + \cos x) = 4\cos^2(x/2)$ demektir. $-\pi < x < \pi$ üzerinde seviye kümesi, denge noktası içermeyen $y = \pm 2\cos(x/2)$ eğrilerinden oluşur, yani her biri bir yörüngedir. Üst eğri üzerinde $x' = y > 0$ olduğundan $x$, $-\pi$'den $\pi$'ye artar: yörünge $(-\pi, 0)$'dan $(\pi, 0)$'a gider. Alt eğri üzerinde geri döner. İkisi de eyer bağlantısıdır.
2. $\frac{d}{dt} E = y(-\sin x - \varepsilon y) + y \sin x = -\varepsilon y^2$. Denge noktası olmayan bir yörünge boyunca $y$ yalnızca yalıtılmış zamanlarda sıfır olur, çünkü bir aralıkta $y \equiv 0$ olması $\sin x = 0$ gerektirir. Böylece $E$ kesin olarak azalır. $(-\pi, 0)$'dan $(\pi, 0)$'a giden bir yörüngede iki uçta da $E \to 1$ olurdu, bu imkânsızdır; geri dönen yörünge için de aynısı geçerlidir.
3. Hayır. Sönümlü alanlar, $[-\pi, \pi] \times [-2, 2]$ bölgesinde sönümsüz alana $d_1 \le 3\varepsilon$ kadar yakındır, eyer bağlantıları yoktur ve bir denklik eyer bağlantılarını eyer bağlantılarına götürür. $0$ noktasındaki merkez de, @prop:sst-center önermesindeki gibi bozulur.
:::

::: solution exr:sst-doubling-first-order
1. Eşleniklik denklemi $F_\varepsilon(x) + u_\varepsilon(F_\varepsilon(x)) = 2x + 2u_\varepsilon(x)$'tir. $u_\varepsilon = \varepsilon u_1 + O(\varepsilon^2)$ ve $F_\varepsilon(x) = 2x + O(\varepsilon)$ koyup $\varepsilon$ mertebesindeki terimleri karşılaştırmak $\sin 2\pi x + u_1(2x) = 2u_1(x)$ verir. Bu biçimsel bir hesaptır: $u_1(F_\varepsilon(x)) = u_1(2x) + o(1)$ olduğunu varsayar ve $u_1$ sürekli olduğundan bu doğrudur.
2. Terimlerin sınırları $2^{-k-1}$'dir, bu yüzden seri Weierstrass testiyle düzgün yakınsar ve $u_1$ sürekli ve periyodiktir. O zaman
$$ 2u_1(x) - u_1(2x) = \sum_{k \ge 0} 2^{-k} \sin(2^{k+1}\pi x) - \sum_{k \ge 0} 2^{-k-1} \sin(2^{k+2}\pi x) = \sin 2\pi x , $$
çünkü ikinci toplam, birincinin $k = 0$ terimi çıkarılmış hâlidir. $P$ içindeki çözüm tektir, çünkü denklem $u \mapsto \frac12(\sin 2\pi x + u(2x))$ büzülmesinin sabit nokta denklemidir.
3. $0.12 \cdot 0.665 = 0.080$, gerçek değer ise $0.0635$'tir. $\varepsilon = 0.12$ küçük değildir ve yüksek mertebeden terimler birinci mertebe değerini yaklaşık $\%20$ düşürür. $u_1$'in $k$ numaralı teriminin türevi her $k$ için $\pi$ büyüklüğündedir, yani türevlerin serisi ıraksar. @fig:sst-expanding içindeki $h - x$'in pürüzlülüğü budur.
:::

::: solution exr:sst-gradient-torus
1. $\nabla V = (-2\pi \sin 2\pi x, \, -4\pi \sin 4\pi y)$, $x \in \{0, \frac12\}$ ve $y \in \{0, \frac14, \frac12, \frac34\}$ için sıfır olur. Hesse matrisi $\operatorname{diag}(-4\pi^2 \cos 2\pi x, \, -16\pi^2 \cos 4\pi y)$'dir. Maksimumlar $V = 2$ olan $(0, 0)$ ve $(0, \frac12)$, minimumlar $V = -2$ olan $(\frac12, \frac14)$ ve $(\frac12, \frac34)$, eyerler $V = 0$ olan $(\frac12, 0)$, $(\frac12, \frac12)$, $(0, \frac14)$ ve $(0, \frac34)$'tür. Sekizinin hiçbiri dejenere değildir.
2. Akış $x' = 2\pi \sin 2\pi x$, $y' = 4\pi \sin 4\pi y$'dir ve kritik noktalardan geçen $x = \text{sabit}$ ve $y = \text{sabit}$ çemberleri değişmezdir. $(\frac12, 0)$ ve $(\frac12, \frac12)$ noktalarında $x$ yönü büzülür, $y$ yönü genişler. Kararsız manifoldları, $x = \frac12$ doğrusunun iki yandaki minimumlarda biten parçalarıdır; kararlı manifoldları maksimumlar çıkarılmış $y = 0$ ve $y = \frac12$ çemberleridir. $(0, \frac14)$ ve $(0, \frac34)$ noktalarında roller yer değiştirir: kararsız manifoldlar minimumlar çıkarılmış $y = \frac14$ ve $y = \frac34$ çemberleridir, kararlı manifoldlar $x = 0$ doğrusunun maksimumlar arasındaki parçalarıdır.
3. Kritik noktalar dejenere değildir ve periyodik yörünge yoktur, yani 1. koşul sağlanır. Bir eyerin kararsız manifoldu $x = \frac12$ ya da $y = \frac14, \frac34$ üzerindedir; eyerlerin kararlı manifoldları ise $y = 0, \frac12$ ya da $x = 0$ üzerindedir. Bu doğrular yalnızca eyerlerde kesişir, yani bir eyerin kararsız manifoldu başka bir eyerin kararlı manifoldunu hiçbir yerde kesmez. Öteki bütün kesişimler bir minimumun açık çekim havzası ya da bir maksimumun açık kararsız kümesiyle olur ve transversaldir. Böylece akış Morse-Smale'dir.
:::

::: solution exr:sst-persistence-family
1. $D_x f_\mu(p) - 1 = 0.2(1 - 3p^2)$ ve $\partial_\mu f_\mu = 0.2$, yani @eq:sst-branch bize $p'(\mu) = -0.2/(0.2(1 - 3p^2)) = 1/(3p^2 - 1)$ verir. $\mu = p^3 - p$ türevlenirse $1 = (3p^2 - 1)p'$ bulunur, aynı sonuç.
2. $f_0'(1) = 0.6$, yani $L = -2.5$. $f_0$'dan $f_{0.01}$'e değişim $0.002$ sabitidir, yani $d_1 = 0.002$ ve @eq:sst-move bize $|p_g - 1| \le 2 \cdot 2.5 \cdot 0.002 = 0.01$ verir. İspatın sabitleri $\eta = 0.1$, $r = 0.08$ ve $\varepsilon = 0.016$'dır, yani teorem uygulanır. Doğrusal tahmin $p'(0) \cdot 0.01 = 0.005$'tir ve gerçek sabit nokta $1.00496$'dır.
3. $f_\mu'(p) = 1.2 - 0.6p^2$. Bu ifade ancak ve ancak $p^2 > \frac13$ ise $1$'den küçüktür, ancak ve ancak $p^2 < \frac{11}{3}$ ise $-1$'den büyüktür.
:::

::: solution exr:sst-periodic-persistence
1. Zincir kuralına göre $D(g^k)(x) = Dg(g^{k-1}(x)) \cdots Dg(x)$ ve $f$ için de aynısı geçerlidir. $K_j = f^j(K)$ olsun ve $W$, $U$ içinde $K_0 \cup \cdots \cup K_{k-1}$'in kompakt bir komşuluğu olsun. $j$ üzerinden tümevarımla, $W$ üzerinde $d_1(f, g) \to 0$ iken $K$ üzerinde $g^j \to f^j$ düzgün olarak yakınsar: $g^j(x)$, $f^j(x)$'e yakınsa $g^{j+1}(x) - f^{j+1}(x) = (g - f)(g^j(x)) + f(g^j(x)) - f(f^j(x))$ olur ve iki terim de $f$'nin $W$ üzerinde düzgün sürekli olması nedeniyle küçüktür. $Df$'nin $W$ üzerinde düzgün sürekliliğiyle aynı argüman, her $Dg(g^j(x))$ çarpanının $Df(f^j(x))$'e yakın olduğunu gösterir ve $k$ sınırlı çarpanın çarpımı onlara sürekli olarak bağlıdır.
2. @thm:sst-persistence teoremini $f^k$ ve onun hiperbolik $p$ sabit noktasına uygulayın. Yörünge yakınında $f$'ye yeterince yakın $g$ için madde 1, $p$ merkezli bir yuvar üzerinde $d_1(f^k, g^k)$ uzaklığını küçük yapar; böylece $g^k$'nin bu yuvarda tek bir $q$ sabit noktası vardır ve bu nokta hiperboliktir. $g^j(q)$ noktaları $j < k$ için birbirinden farklı $f^j(p)$ noktalarının yakınındadır, yani birbirinden farklıdır ve $q$'nun asal periyodu $k$'dir.
:::

::: solution exr:sst-homoclinic-dense
1. $a(m) e_u = m - b(m) e_s$ ifadesi, $\mathbb{Z}^2$ modülünde kararlı doğrunun $-b(m) e_s$ noktasıdır. İki doğru üzerinde birden bulunan bir noktanın ileri yörüngesi ve geri yörüngesi $0$'a yakınsar, yani $0$ değilse homoklinik bir noktadır. Kararsız doğrunun eğimi irrasyoneldir, bu yüzden doğru $\mathbb{Z}^2$'yi yalnızca $0$'da keser ve $m \ne 0$ için $T^2$ içinde $a(m) e_u \ne 0$ olur.
2. $m_1 = a + b$ ve $m_2 = as - b/s$ ifadelerinden $a(m) = (m_1 + s m_2)/(1 + s^2)$ bulunur, yani $\alpha = 1/(1 + s^2)$ ve $\beta = s/(1 + s^2)$ olur ve $\alpha/\beta = 1/s$ irrasyoneldir. $m_1 + s m_2$ sayıları $\mathbb{R}$ içinde yoğundur: herhangi bir $t$ için, @thm:orb-irrational-rotation gereğince $s m_2 \bmod 1$ sayısı $t \bmod 1$'e en çok $\varepsilon$ uzaklıkta olacak biçimde bir $m_2$ seçin, sonra tam kısmı ayarlamak için $m_1$'i seçin. Böylece $a(m)$ sayıları yoğundur.
3. $\mathbb{R}$'den $T^2$'ye $t \mapsto t e_u$ dönüşümü süreklidir, yani yoğun $\{a(m)\}$ kümesini doğrunun görüntüsünün yoğun bir alt kümesine götürür. Bu görüntü @prop:sst-cat-dense-lines gereğince $T^2$ içinde yoğundur. Böylece homoklinik noktalar $T^2$ içinde yoğundur.
:::

::: solution exr:sst-expanding-reversing
1. Şimdi $F(x + 1) = F(x) + d$ ve $d \le -2$ olur ve $S(u)(x) = (F(x) - dx + u(F(x)))/d$, $P$'yi eskisi gibi $P$'ye götürür. $\lVert S(u) - S(v) \rVert_\infty \le \lVert u - v \rVert_\infty / |d|$ olduğundan $S$ bir büzülmedir.
2. $F^n$, çift $n$ için artan, tek $n$ için azalandır ve $d^n$ de öyledir. Böylece her $n$ için $H_n = F^n/d^n$ artandır ve $H_n(x + 1) = (F^n(x) + d^n)/d^n = H_n(x) + 1$ olur. @thm:sst-expanding ispatının geri kalanı değişmez. $H$ azalmayandır. $[x, y]$ üzerinde sabit olsaydı, uzunluğu en az $\mu^n(y - x)$ olan $F^n$ görüntü aralığı üzerinde sabit olurdu. Böylece $H$ bir homeomorfizmadır ve $H \circ F = d H$ olur.
3. $F$, $F(0) = 0$ noktasından azaldığı için $F(c) = -1$ koşulunu sağlayan tek bir $c \in (0, 1)$ vardır. O zaman $H(c) = H(-1)/(-2) = (H(0) - 1)/(-2) = \frac12$ olur. Yani yaylar $[0, c)$ ve $[c, 1)$'dir; $h$ bunları $[0, \frac12)$ ve $[\frac12, 1)$ üzerine götürür ve $E_{-2}$ bu iki yayın her birini çember üzerine götürür.
:::

::: solution exr:sst-upright-torus
1. $\partial_\theta V = (R + r\cos\varphi)\cos\theta$ ve $\partial_\varphi V = -r \sin\varphi \sin\theta$. $R + r\cos\varphi > 0$ olduğundan bir kritik noktada $\theta = \pm\frac\pi2$ olur ve sonra $\sin\varphi = 0$ olur. Dört kritik nokta şunlardır: $V = R + r$ olan maksimum $(\frac\pi2, 0)$; $V = R - r$ olan eyer $(\frac\pi2, \pi)$; $V = -(R - r)$ olan eyer $(-\frac\pi2, \pi)$; $V = -(R + r)$ olan minimum $(-\frac\pi2, 0)$. Her birinde karışık türev sıfırdır ve Hesse matrisi $\operatorname{diag}(-(R + r\cos\varphi)\sin\theta, \, -r\cos\varphi\sin\theta)$'dır; işaretleri sırasıyla $(-, -)$, $(-, +)$, $(+, -)$ ve $(+, +)$'dır.
2. $\varphi' = r\sin\varphi\sin\theta$, $\varphi = \pi$ üzerinde sıfırdır, yani çember değişmezdir ve üzerinde $\theta' = -(R - r)\cos\theta$ olur. $-\frac\pi2 < \theta < \frac\pi2$ üzerinde $\theta$, $\frac\pi2$'den $-\frac\pi2$'ye azalır. $\frac\pi2 < \theta < \frac{3\pi}2$ üzerinde $\frac\pi2$'den, $-\frac\pi2$ olan $\frac{3\pi}2$'ye artar. Böylece çember iki eyerden ve üst eyerden alt eyere giden iki yörüngeden oluşur; ikisi de eyer bağlantısıdır.
3. $\partial_\theta V_\delta = \partial_\theta V$, yani yine $\theta = \pm\frac\pi2$ olur ve sonra $\partial_\varphi V_\delta = \mp r\sin\varphi + \delta\cos\varphi = 0$, yani $\tan\varphi = \pm\delta/r$. Bunun her işaret için $\varphi$ cinsinden iki çözümü vardır: eskilerin yakınında dört kritik nokta bulunur ve Hesse matrisi $O(\delta)$ kadar değiştiğinden bunlar küçük $\delta$ için dejenere değildir. Ama $\varphi = \pi$ üzerinde $\varphi' = -\partial_\varphi V_\delta = \delta$ olduğundan çember artık değişmez değildir. Eyerler üst tarafta $\varphi = \pi + \arctan(\delta/r)$, alt tarafta $\varphi = \pi - \arctan(\delta/r)$ noktasına kayar. Sayısal olarak, $R = 2$, $r = 1$ ve $\delta = 0.1$ için üst eyerin kararsız manifoldunun iki dalı da minimuma gider ve alt eyere $0.78$'den fazla yaklaşmaz.
:::

::: solution exr:sst-anosov
1. Kapalı bir manifoldun bir $f$ difeomorfizması, her noktada teğet uzay $E^s_x \oplus E^u_x$ olarak sürekli biçimde ayrışıyorsa, ayrışım $Df$ altında değişmezse ve bir $\lambda < 1$ için $E^s$ üzerinde $\lVert Df^n v \rVert \le C\lambda^n \lVert v \rVert$, $E^u$ üzerinde $\lVert Df^{-n} v \rVert \le C\lambda^n \lVert v \rVert$ ise bir U-sistemidir. Bir akış için ayrışımın üçüncü bir toplam terimi vardır: alanın yönü. Kedi dönüşümü için $E^s_x$ ve $E^u_x$ her noktada $e_s$ ve $e_u$ boyunca geçen doğrulardır; $C = 1$ ve $\lambda = (3 - \sqrt5)/2$.
2. Kesit eğrilikleri negatif olan kapalı bir Riemann manifoldunun jeodezik akışının bir U-sistemi olduğunu ispatlar. Negatif eğrilik, bir jeodeziğe ortogonal Jacobi alanlarının üstel olarak büyümesini ya da azalmasını sağlar ve bunlar kararlı ve kararsız yönleri verir.
3. @thm:sst-cat-map ispatında pertürbasyonlar düzlemin $\mathbb{Z}^2$-periyodik dönüşümleridir; periyodiklik onları sınırlı yapar ve supremum normuyla tek bir Banach uzayına yerleştirir. Genel bir kapalı manifoldun doğrusal bir uzay olan örtüsü yoktur. Anosov, üstel dönüşüm aracılığıyla yerel haritalarda yazılmış, yörüngeler boyunca sürekli kesitlerle çalışır ve manifoldun kompaktlığı, periyodikliğin verdiği düzgün sınırları sağlar. Ayrışımın sürekliliği ve düzgün $C$ ve $\lambda$ sabitleri, $A$'nın sabit özdoğrularının yerini alır. Ayrıca bu jeodezik akışların ergodik olduğunu da ispatlar; bu, Hopf'un yüzeyler üzerindeki çalışmasını genişletir. Okur kesin ifadeleri monografiyle karşılaştırarak kontrol etmelidir.
:::

::: solution exr:sst-peixoto-paper
1. Kompakt yönlendirilebilir bir yüzey üzerindeki bir $C^1$ vektör alanı, ancak ve ancak üç koşul sağlanıyorsa yapısal kararlıdır. Sonlu sayıda tekil noktası ve sonlu sayıda kapalı yörüngesi vardır ve hepsi jeneriktir (hiperbolik). Hiçbir yörünge iki eyer noktasını birleştirmez ve her yörüngenin $\alpha$- ve $\omega$-limit kümeleri tekil noktalar ya da kapalı yörüngelerdir. Bu, 3. koşulu limit kümeleriyle yazılmış hâliyle @thm:sst-peixoto teoremidir.
2. Vektör alanları uzayında $C^1$ topolojisini kullanır: iki alan, alanlar ve birinci türevleri düzgün olarak yakınsa yakındır. Bu, haritalarda okunan @def:sst-c1-distance tanımındaki $C^1$ uzaklığının topolojisidir.
3. Bir eyer bağlantısı, bağlantının bir noktası çevresindeki küçük bir kutuda alanın küçük bir döndürülmesiyle kaldırılır. Döndürme, @prop:sst-saddle-connection önermesinde $\varepsilon$'un yaptığı gibi, kararsız ayırıcı eğriyi kararlı olanın bir yanına kaydırır ve yeni bağlantılar oluşturmaz. Okur ayrıntıları makalede kontrol etmelidir.
:::

::: solution exr:sst-compute-periods
1. Paketin `GridPeriod`, `Order` ve `Pisano` fonksiyonları aynı sonucu verir ve periyot $3 \le N \le 200$ için $\pi(N)/2$'ye eşittir ($N \ge 3$ için $\pi(N)$ çifttir). En büyük periyot $N = 150$ için $300$'dür ve periyot yalnızca $N = 10$ ve $N = 50$ için $3N$'ye eşittir.
2. $F_{m+1} = F_m + F_{m-1} \equiv F_{m-1}$ olduğundan Cassini özdeşliği $F_m$ modülünde $F_{m-1}^2 \equiv (-1)^m$ verir. O zaman $M^m = \left(\begin{smallmatrix} F_{m+1} & F_m \\ F_m & F_{m-1} \end{smallmatrix}\right) \equiv F_{m-1} I$ ve $A^m = M^{2m} \equiv F_{m-1}^2 I \equiv (-1)^m I$ olur. Çift $m$ için bu $I$'dır, yani periyot $m$'yi böler. Tek $m$ için $A^{2m} \equiv I$ olur, yani periyot $2m$'yi böler.
3. $F_{10} = 55$ için $10$, $F_{11} = 89$ için $22$, $F_{12} = 144$ için $12$, $F_{13} = 233$ için $26$ ve $F_{14} = 377$ için $14$ bulunur. Her durumda periyot $m$ ya da $2m$'nin kendisidir.
:::

::: solution exr:sst-lean
`!![a, b; c, d]` biçiminde yazılmış bir matris için `Matrix.det_fin_two_of` lemması determinantı hesaplar. `Matrix.mul_fin_two` lemması bu tür iki matrisi çarpar ve `Matrix.one_fin_two` birim matrisi aynı biçimde yazar. `norm_num` aritmetiği bitirir ve iki açık matrisin farkı eleman eleman hesaplanır. Aşağıdaki dosya, gösterilen dar içe aktarmalarla Mathlib ile derlenir.

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.LinearAlgebra.Matrix.Notation
import Mathlib.Tactic.FinCases
import Mathlib.Tactic.NormNum

/-- The matrix of the cat map. -/
def catA : Matrix (Fin 2) (Fin 2) ℤ := !![2, 1; 1, 1]

/-- The cat map preserves area: det A = 1. -/
theorem catA_det : catA.det = 1 := by
  rw [catA, Matrix.det_fin_two_of]
  norm_num

/-- A² = [[5, 3], [3, 2]]. -/
theorem catA_sq : catA * catA = !![5, 3; 3, 2] := by
  rw [catA, Matrix.mul_fin_two]
  norm_num

/-- det(A² - I) = -5, so f_A has five points of period dividing 2. -/
theorem catA_sq_sub_one_det : (catA * catA - 1).det = -5 := by
  rw [catA_sq, Matrix.one_fin_two]
  have : (!![5, 3; 3, 2] - !![1, 0; 0, 1] : Matrix (Fin 2) (Fin 2) ℤ) = !![4, 3; 3, 1] := by
    ext i j
    fin_cases i <;> fin_cases j <;> rfl
  rw [this, Matrix.det_fin_two_of]
  norm_num
```
:::
