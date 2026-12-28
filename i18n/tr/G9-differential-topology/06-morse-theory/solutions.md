---
title: Çözümler
source: content/G9-differential-topology/06-morse-theory/solutions.md
source_hash: "f083deb0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mrse-opening
1. Kürenin en alçak noktası ile çukurun dibi minimumdur ve her birinde bir nokta gelir. Çukurun kenarında genel olarak bir en alçak ve bir en yüksek nokta vardır. Kenarın en alçak noktasında gölün suyu dışarıdaki suyla buluşur ve bir doğru parçası gelir. En yüksek noktada bir disk gelir. Toplam $1 + 1 - 1 + 1 = 2 = \chi(S^2)$ olur. Kenar yatay bir çemberse bütün noktaları kritiktir ve liste uygulanamaz.
2. Aynı şeyler aynı sırayla: bir nokta, iki doğru parçası ve bir disk. Eski en yüksek nokta şimdi en alçak noktadır ve deliğin iki noktası yer değiştirir.
3. $\chi = 1 - k + 1 = 2 - k$.
:::

::: answer chk:mrse-lemma
1. $(3x^2 - 3, 2y)$ türevi $(\pm 1, 0)$ noktalarında sıfır olur ve Hesse matrisi $\operatorname{diag}(6x, 2)$'dir. O hâlde $(1, 0)$ noktasının indeksi $0$, $(-1, 0)$ noktasının indeksi $1$'dir. $-f$ için indeksler $2$ ve $1$'dir.
2. Yozlaşmamış olabilir: $x^2 - y^2$, eyer noktasından geçen $x = y$ doğrusu üzerinde $0$'dır. Eğrinin her noktası kritikse $p$ yalıtılmış değildir ve @cor:mrse-isolated gereğince yozlaşmıştır.
3. İspat $Q^T H_0 = H_0 Q$ eşitliğine ihtiyaç duyar ve bu, $B$'nin bir kuvvet serisi için geçerlidir. $B$'nin başka karekökleri bu özelliği taşımaz. $H = H_0 = I$ için $B$ matrisi $I$'dır ve $Q = \begin{pmatrix} 1 & 1 \\ 0 & -1 \end{pmatrix}$ matrisi $Q^2 = I$ eşitliğini sağlar, ama $Q^TQ \neq I$ olur.
:::

::: answer chk:mrse-existence
1. $x$ koordinatında fonksiyon $ax + bx^2$'dir. $b \neq 0$ için bir kritik noktası vardır ve orada ikinci türev $2b \neq 0$'dır. $b = 0$ ve $a \neq 0$ için kritik noktası yoktur. O hâlde her $(a, b) \neq (0, 0)$ için bir Morse fonksiyonudur.
2. $\mathbf{a} \neq \mathbf{0}$ olmak üzere $l_{\mathbf{a}}$ fonksiyonunun iki kritik noktası $\pm\mathbf{a}/|\mathbf{a}|$'dır. Bunlar bir maksimum ve bir minimumdur ve her ikisi de yozlaşmamıştır. Yalnızca $\mathbf{a} = \mathbf{0}$ başarısız olur. Halka için, ekseni üzerindeki bir vektörün bütün katları da başarısız olur.
3. Fonksiyonun $V$ üzerinde sabit $0$ değerini, $V'$ üzerinde sabit $1$ değerini alması ve $\partial X$ yakınında kritik noktasının olmaması gerekir. Genel olarak $l_{\mathbf{a}}$, $V$ üzerinde sabit değildir, bu yüzden $g + l_{\mathbf{a}}$ orada $0$ değildir. Ayrıca $l_{\mathbf{a}}$ yalnızca iç bölgenin bir gömmesinden gelir ve $\partial X$ yakınında sınırsız olabilir.
:::

::: answer chk:mrse-regular
1. Eksi işaretli koordinat $y$'dir, bu yüzden $\xi = (x, -y)$ olur. Gradyan $(2x, -2y)$'dir. Orijindeki türevinin özdeğerleri $\pm 2$'dir. Gradyan benzeri bir alanın orada, kendi Morse haritasında ve dolayısıyla her haritada özdeğerleri $\pm 1$'dir. O hâlde gradyan, aynı akış çizgilerine sahip olsa da bizim anlamımızda gradyan benzeri değildir.
2. $M_{-1}$, $x \leq -1$ yarı düzlemidir. $M_1$, bir noktası çıkarılmış $x \leq 1$ yarı düzlemidir ve temel grubu $\mathbb{Z}$'dir. O hâlde bunlar difeomorf değildir. Aralarında hiçbir kritik nokta yoktur, ama $f^{-1}([-1, 1])$ kompakt değildir.
3. $u$ ve $v$'nin ortogonal koordinatlar olduğu metriğin gradyanını kritik noktaların yakınında değiştirerek alın; düzey olarak da bir alttaki kritik düzeyin biraz üstünde bir düzey alın. Minimum için disk noktanın kendisidir. $-R + r$ yüksekliğindeki nokta için disk, $v = \pi$ çemberinin $u = \pi$'nin iki yanındaki bir parçasıdır ve uçları minimuma yaklaşır. $R - r$ yüksekliğindeki nokta için disk, $u = \pi$ iç çemberinin $v = 0$'ın iki yanındaki bir parçasıdır ve uçları öbür eyer noktasına yaklaşır. Maksimum için disk, simidin bu düzeyin üstündeki bütün kısmıdır.
:::

::: answer chk:mrse-cells
1. $M_a$, uçlarından üç doğru parçası yapıştırılmış bir noktaya, yani üç çemberden oluşan bir bukete homotopi denktir.
2. $\mu(0) > \varepsilon$ olduğundan yeni değer $F(p_i) = c - \mu(0)$, $c - \varepsilon$'un altındadır. O hâlde $F$'nin $[c - \varepsilon, c + \varepsilon]$ içinde kritik değeri yoktur. $\mu' > -1$ olduğundan $-1 - \mu'$ türevi negatiftir, bu yüzden $F$'nin yeni kritik noktası yoktur.
3. $a < 0$ için birinci uzay $X_a \cup D_-(0) = \{ 0 \}$'dır, çünkü $X_a$ boştur. İkincisi yine $\{ 0 \}$, üçüncüsü $[-\sqrt\varepsilon, \sqrt\varepsilon]$, dördüncüsü $[-\sqrt b, \sqrt b]$'dir.
:::

::: answer chk:mrse-inequalities
1. @cor:mrse-lacunary gereğince $H_0 \cong \mathbb{Z}$, $H_2 \cong \mathbb{Z}^3$ ve $H_4 \cong \mathbb{Z}$'dir, diğerlerinin hepsi $0$'dır. O hâlde $\chi(M) = 5$ olur.
2. Üç olanaksızdır, çünkü $\sum b_k = 4$'tür. Beş de olanaksızdır: $c_0 - c_1 + c_2 = 0$ olduğundan kritik noktaların sayısı $2c_1$'dir ve bu çifttir.
3. $k = 1$ için güçlü eşitsizlik $c_1 - 2 \geq b_1 - 1$'dir, bu yüzden $c_1 \geq b_1 + 1 \geq 1$ olur. @chk:mrse-opening içindeki çukurlu kürede böyle tek bir nokta vardır.
4. Zayıf eşitsizlik gereğince, her $F$ cismi için $H_k(M; F) = 0$ olduğunu söyler.
:::

::: answer chk:mrse-examples
1. $p_k$'nin indeksi, daha küçük katsayıların sayısının iki katıdır. Katsayılar $5, -1, 2$'dir, bu yüzden indeksler $4, 0, 2$'dir.
2. $D = I$ için kritik noktalar $SO(3)$ içindeki simetrik matrislerdir. Bunlar $I$ ile, $u$ bir birim vektör olmak üzere $2uu^T - I$ yarım dönüşleridir. Yarım dönüşler $\mathbb{R}P^2$'nin bir kopyasını oluşturur. Yalıtılmış değildirler, bu yüzden $\operatorname{tr} X$ bir Morse fonksiyonu değildir.
3. Toplam $(-1)^0 + (-1)^4 + (-1)^3 + (-1)^7 = 0$'dır. @thm:oint-poincare-hopf gereğince gradyan benzeri bir $\xi$ alanının ve $-\xi$ alanının her ikisinin de indis toplamı $\chi$'dir. $7$ boyutta her indis işaret değiştirir, bu yüzden $\chi = -\chi = 0$ olur.
:::

::: answer chk:mrse-affine
1. Burada $n = 2$'dir ve $H_2(S^2) \cong \mathbb{Z}$ serbesttir, $k > 2$ için de $H_k(S^2) = 0$'dır. $z = x + iy$ için denklem $|x|^2 - |y|^2 = 1$ ve $x \cdot y = 0$ der. O hâlde $|z|^2 = 1 + 2|y|^2$ olur. Bunun kritik noktaları $y = \mathbf{0}$ gerçek küresinin noktalarıdır: $y \neq \mathbf{0}$ için $V$ içindeki $t \mapsto \bigl( \sqrt{1 + t^2|y|^2} \; x/|x|, \, ty \bigr)$ eğrisi boyunca $|z|^2$, $0$ olmayan bir türevle değişir. Kritik noktalar yalıtılmış değildir, bu yüzden $p = \mathbf{0}$, sıfır ölçülü istisnalardan biridir.
2. $V$ kompakt ve $n \geq 1$ olsun. @thm:pdual-closed gereğince $H_{2n}(V; \mathbb{Z}/2)$ homolojisi $0$ değildir. Ama $V$, boyutu en çok $n < 2n$ olan bir komplekse homotopi denktir.
3. $B(v, v')$, $w \mapsto dg_w(v')$ dönüşümünün $v$ yönündeki türevidir. $B(v, iv') = iB(v, v')$ eşitliğini elde etmek için $\mathbf{0}$ yakınındaki bütün $w$'ler için $dg_w(iv') = i\,dg_w(v')$ olmasına ihtiyacımız var. $w = \mathbf{0}$ için bu yalnızca $0 = 0$ der.
:::

::: answer chk:mrse-computing
1. O zaman $T$ dönüşümünün bir büzülme dönüşümü olması gerekmez. Kare iki kritik nokta içerebilir ve yineleme bunlardan birini ya da dışarıda bir noktayı bulur. Ayrıca $|T(m) - m| > \frac32 R$ testi, kritik nokta içeren bir kareyi eleyebilir.
2. Köşeler devirli sırayla $v_1, \dots, v_n$ olsun ve $e_i$, $v_i$'den bir sonraki köşeye giden ayrıt olsun. $i < n$ için $(v_i, e_i)$ çiftleri, kritik hücreleri $v_n$ ve $e_n$ olan bir ayrık gradyandır. Kritik bir köşe olmasaydı @thm:mrse-discrete gereğince $H_0$, $0$ olurdu ve bu yanlıştır.
3. Algoritma yalnızca değerlerin sırasını kullanır. Köşeleri numaralayın ve aynı yükseklikteki iki köşeden numarası büyük olanın daha yüksek olduğunu söyleyin.
:::

::: answer chk:mrse-g29-link
1. $4x^3 + 2ax + b$ türevinin bir, iki ya da üç gerçek sıfırı vardır. İki sıfır varsa bunlardan biri çift katlı sıfırdır ve bu kritik nokta yozlaşmıştır. Hepsi yozlaşmamışsa ya bir kritik nokta, bir minimum vardır ya da üç kritik nokta, iki minimum ile aralarında bir maksimum vardır, çünkü iki yanda da $f \to \infty$ olur.
:::

## Alıştırmalar

::: solution exr:mrse-cosines
1. $-\sin x$ ve $-\sin y$ türevleri dört noktada sıfır olur. Hesse matrisi $\operatorname{diag}(-\cos x, -\cos y)$'dir. O hâlde $(0, 0)$ noktasının değeri $2$, indeksi $2$'dir; $(\pi, 0)$ ve $(0, \pi)$ noktalarının değeri $0$, indeksi $1$'dir; $(\pi, \pi)$ noktasının değeri $-2$, indeksi $0$'dır. $1 - 2 + 1 = 0$ toplamı simidin $\chi$ değeridir.
2. $-2$ ile $-1$ arasında kritik değer yoktur, bu yüzden $M_{-1}$ minimumdaki küçük bir alt düzey kümesine, yani bir diske difeomorftur. Aynı şekilde $\{ f \geq 1 \}$ maksimumun çevresinde bir disktir. O hâlde $M_1$, bir açık diski çıkarılmış simittir. $0$ düzeyinde $1$ boyutlu iki hücre aynı anda yapıştırılır. Homotopi farkıyla $M_1$, iki çemberden oluşan bir bukettir.
:::

::: solution exr:mrse-cusp
1. Orijin bir kritik noktadır ve oradaki Hesse matrisi $\operatorname{diag}(2, 0)$'dır. Bu matris tersinir değildir.
2. Gradyan $(2x, 3y^2 - \varepsilon)$, Hesse matrisi $\operatorname{diag}(2, 6y)$'dir. $\varepsilon > 0$ için $(0, \sqrt{\varepsilon/3})$ noktasında bir minimum, $(0, -\sqrt{\varepsilon/3})$ noktasında $1$ indeksli bir nokta vardır. $\varepsilon < 0$ için kritik nokta yoktur.
3. Birinci durumda $1 - 1 = 0$, ikinci durumda $0$'dır. O hâlde iki kritik nokta bir araya gelip yok olur ve alterne toplam aynı kalır.
:::

::: solution exr:mrse-genus
1. @prop:cell-surfaces gereğince $M_g$'nin Betti sayıları $1, 2g, 1$'dir. O hâlde en az $2g + 2$ kritik nokta vardır.
2. $\mathbb{Q}$ üzerinde $N_h$'nin Betti sayıları $1, h - 1, 0$'dır ve sınır $h$'dir. $\mathbb{Z}/2$ üzerinde $H_1(N_h) \cong \mathbb{Z}^{h-1} \oplus \mathbb{Z}/2$ ve @thm:coh-uct-homology kullanılarak $1, h, 1$ sayılarını elde ederiz, çünkü $\mathbb{Z}/2$ toplananı $1$ ve $2$ derecelerinde sayılır. O hâlde en az $h + 2$ kritik nokta vardır. $\mathbb{Z}/2$ cismi daha iyi sınırı verir.
:::

::: solution exr:mrse-negative
1. $\operatorname{Hess}_p(-f) = -\operatorname{Hess}_p f$. Pozitif yönler negatif olur, bu yüzden indeks $n - \lambda$'dır.
2. $d(\varphi \circ f) = \varphi'(f) \, df$ olduğundan kritik noktalar aynıdır. Bir kritik noktada $\varphi''$ içeren terim $df_p = 0$ çarpanını içerir. O hâlde Hessiyen $\varphi'(f(p)) \operatorname{Hess}_p f$'dir, yani pozitif bir kattır. $\varphi \circ f$ fonksiyonu aynı indekslere sahip bir Morse fonksiyonudur.
3. $d(f^2) = 2f \, df$'dir ve $f$'nin sıfırı olmadığından kritik noktalar aynıdır. $p$'deki Hessiyen $2f(p) \operatorname{Hess}_p f$'dir. O hâlde $f^2$ bir Morse fonksiyonudur; indeksi $f(p) > 0$ olan yerde $\lambda$, $f(p) < 0$ olan yerde $n - \lambda$'dır. $f$'nin bir $q$ sıfırında $d(f^2)_q = 0$ da geçerlidir, bu yüzden $f$'nin bütün sıfırları $f^2$'nin kritik noktalarıdır ve oradaki Hessiyen $2 \, df_q(v) \, df_q(w)$'dir. Bu formun rankı en çok $1$'dir. $n \geq 2$ için dejeneredir. $n = 1$ için ancak ve ancak $df_q \neq 0$ ise dejenere değildir. $n = 0$ için her fonksiyonda bütün noktalar kritiktir ve yozlaşmamıştır.
:::

::: solution exr:mrse-one-variable
1. @lem:mrse-hadamard içindeki gibi kısmi integrasyon $f(x) = x^2 g(x)$ verir. $g$ fonksiyonu pürüzsüzdür ve $g(0) = \frac12 f''(0) > 0$'dır. O hâlde $\sqrt g$, $0$ yakınında pürüzsüzdür ve $y = x\sqrt{g(x)}$ fonksiyonunun $0$'daki türevi $\sqrt{g(0)} \neq 0$'dır.
2. $z$, $0$ yakınında $z^2 = f = y^2$ olan bir koordinat olsun. O zaman $z(0) = 0$ ve her noktada $z = \pm y$ olur. $0$'ın her bir yanında ne $y$'nin ne de $z$'nin sıfırı vardır, bu yüzden işaret orada sabittir. İki yandaki işaretler farklı olsaydı $z$, $|y|$ ya da $-|y|$ olurdu ve bunun $0$'da türevi yoktur. O hâlde $z = y$ ya da $z = -y$'dir.
3. $1 - \cos x = 2\sin^2(x/2)$ eşitliği $y = \sqrt2 \sin(x/2)$ verir. Bunun $\cos(x/2)/\sqrt2$ türevinin $0$ çevresinde pozitif olduğu aralık tam olarak $(-\pi, \pi)$'dir ve $f$'nin sonraki kritik noktaları $\pm\pi$'dedir. Aynı şekilde $\cosh x - 1 = 2\sinh^2(x/2)$ eşitliği $y = \sqrt2 \sinh(x/2)$ verir ve bu, $\mathbb{R}$'nin tamamı üzerinde bir koordinattır.
:::

::: solution exr:mrse-odd
1. @exr:mrse-negative gereğince $c_k(-f) = c_{n-k}(f)$'dir. @eq:mrse-euler eşitliğini her iki fonksiyona uygulayın:
$$ \chi(M) = \sum_k (-1)^k c_{n-k}(f) = (-1)^n \sum_k (-1)^k c_k(f) = (-1)^n \chi(M) . $$
Tek $n$ için bu, $\chi(M) = 0$ verir.
2. $\sum c_k$ sayısının paritesi $\sum (-1)^k c_k = 0$ sayısınınkiyle aynıdır.
3. Sayının paritesi $\chi(M)$'ninkiyle aynıdır. Bağlantılı bir yüzey için bu sayı ancak ve ancak $M$, $h$ tek olmak üzere bir $N_h$ ise tektir, çünkü $\chi(M_g) = 2 - 2g$ ve $\chi(N_h) = 2 - h$'dir. Daha çok bileşeni olan bir yüzey için ancak ve ancak bu tür bileşenlerin sayısı tek ise tektir.
:::

::: solution exr:mrse-product
1. $dh = (df, dg)$, $(x, y)$ noktasında ancak ve ancak $x$ ve $y$ kritik ise sıfır olur. Çarpım koordinatlarında Hesse matrisinin blokları iki Hesse matrisidir ve öbür yerlerde $0$ vardır. O hâlde matris tersinirdir ve indeksler toplanır. Bu, formülü verir. $\chi$ için çarpımı açın:
$$ \sum_k (-1)^k c_k(h) = \Bigl( \sum_i (-1)^i c_i(f) \Bigr) \Bigl( \sum_j (-1)^j c_j(g) \Bigr) . $$
2. @thm:mrse-cw gereğince $M$ ve $N$ sonlu CW komplekslerine homotopi denktir. O hâlde @thm:cup-kunneth, $\dim H^k(M \times N; F) = \sum_{i+j=k} \dim H^i(M; F) \dim H^j(N; F)$ verir. Bir cisim üzerinde homoloji ile kohomolojinin boyutları aynıdır (@thm:coh-uct). O hâlde Betti sayıları $c_k$'lerle aynı formülü sağlar ve $h$ mükemmeldir.
3. $S^1$ üzerindeki $\cos x$ fonksiyonunun sayıları $1, 1$'dir, bu yüzden mükemmeldir. Madde 2 gereğince $\cos x_1 + \dots + \cos x_n$ fonksiyonu $T^n$ üzerinde mükemmeldir ve $c_k = b_k = \binom{n}{k}$'dir. O hâlde her Morse fonksiyonunun en az $\sum_k b_k = 2^n$ kritik noktası vardır ve bu fonksiyonun kritik noktalarının sayısı tam bu kadardır.
:::

::: solution exr:mrse-spheres
1. $S^p$ üzerindeki $x_0$ fonksiyonunun kritik noktaları $\pm\mathbf{e}_0$'dır. Bunların yakınında, diğer $x'$ koordinatlarıyla $x_0 = \pm\sqrt{1 - |x'|^2}$ olur. O hâlde $\mathbf{e}_0$, $p$ indeksli yozlaşmamış bir maksimumdur ve $-\mathbf{e}_0$, $0$ indeksli bir minimumdur. @exr:mrse-product gereğince $f$'nin dört kritik noktası vardır.

| $(x_0, y_0)$ | $(-1, -1)$ | $(1, -1)$ | $(-1, 1)$ | $(1, 1)$ |
| --- | --- | --- | --- | --- |
| Değer | $-3$ | $-1$ | $1$ | $3$ |
| İndeks | $0$ | $p$ | $q$ | $p + q$ |

2. İndekslerin farkları $p$, $q$, $|p - q|$ ve $p + q$'dur. O hâlde $p \geq 2$, $q \geq 2$ ve $|p - q| \neq 1$ olmasına ihtiyacımız var.
3. $S^p$'nin $x \mapsto (x, y_0)$ içermesinin ardından $S^p$'ye izdüşüm uygulanınca özdeşlik elde edilir. O hâlde $H_p(S^p \times S^q) \to H_p(S^p) \cong \mathbb{Z}$ örtendir ve aynı şekilde $H_q(S^p \times S^q) \to H_q(S^q)$ de örtendir. $p = q$ için iki izdüşüm birlikte $\mathbb{Z}^2$'ye örten bir dönüşüm verir, çünkü bir çarpanın içermesinin ardından öbür çarpana izdüşüm uygulanınca sabit bir dönüşüm elde edilir. O hâlde $\mathbb{Q}$ üzerinde $b_p \geq 1$ ve $b_q \geq 1$'dir, $p = q$ için de $b_p \geq 2$'dir. Ayrıca $b_0 = 1$'dir, çünkü çarpım bağlantılıdır. Bu sınırlar $c_0$, $c_p$ ve $c_q$ sayılarıdır, bu yüzden zayıf eşitsizlikler gereğince eşitlik vardır. $c_k$ ve $b_k$ sayılarının alterne toplamı aynıdır, bu yüzden $b_{p+q} = c_{p+q} = 1$ de geçerlidir.

O hâlde $f$, $\mathbb{Q}$ üzerinde mükemmeldir ve bütün hücresel sınır dönüşümlerinin rankı $0$'dır. Bunlar tam sayı matrisleridir, bu yüzden $0$'dırlar. Dolayısıyla $H_k(S^p \times S^q; \mathbb{Z})$, rankı $c_k$ olan serbest bir gruptur: $0$, $p$, $q$ ve $p + q$ derecelerinin her biri için bir $\mathbb{Z}$ toplananı vardır ve $p = q$ ise $p$ derecesinde $\mathbb{Z}^2$ vardır.
:::

::: solution exr:mrse-three
1. Her bileşen üzerinde $f$'nin bir minimumu ve bir maksimumu vardır. Bunlar farklı noktalardır, çünkü bir yüzey üzerindeki sabit bir fonksiyonun yalnızca yozlaşmış kritik noktaları vardır. O hâlde her bileşende en az iki kritik nokta vardır ve yalnız bir bileşen vardır.
2. $0$ indeksli bir nokta ve $2$ indeksli bir nokta vardır. $k = 1$ için @eq:mrse-strong gereğince $c_1 \geq c_0 - 1 + b_1 \geq c_0 - 1$ olur ve $-f$ için bu, $c_1 \geq c_2 - 1$ der. Üçüncü indeks $0$ ya da $2$ olsaydı $c_1 = 0$ ve $c_0 = 2$ ya da $c_2 = 2$ olurdu, bu bir çelişkidir. O hâlde üçüncü indeks $1$'dir.
3. Şimdi $\chi(M) = 1 - 1 + 1 = 1$'dir. @thm:cw-rado ve @lem:cw-one-polygon gereğince $M$, bir kelimenin yüzeyine homeomorftur ve @thm:cw-classification bu yüzeyleri listeler. $S^2$ ve $M_g$'nin Euler karakteristiği çifttir, $N_h$'ninki ise $2 - h$'dir. O hâlde $M$, $N_1 = \mathbb{R}P^2$'ye homeomorftur. @ex:mrse-rpn içindeki $x_1^2 + 2x_2^2$ fonksiyonunun $n = 2$ için üç kritik noktası vardır.
:::

::: solution exr:mrse-focal
1. $L_p$'nin $w \in T_xM$ yönündeki türevi $2\langle x - p, w \rangle$'dir. Bu, ancak ve ancak $p - x \perp T_xM$ ise bütün $w$'ler için sıfır olur.
2. $x(u)$, $M$'nin noktanın yakınındaki bir parametrizasyonu, $x_i$ ve $x_{ij}$ kısmi türevleri olsun ve $v = p - x$ olsun. $L_p$'nin Hessiyeni şu eşitlikle verilir:
$$ \tfrac12 \operatorname{Hess}(x_i, x_j) = \langle x_i, x_j \rangle - \langle x_{ij}, v \rangle . $$
$\nu_M$ içinde $(x, v)$'den geçen ve $\dot x = w = \sum_i a_i x_i$ olan bir $(x(t), v(t))$ eğrisi alın. $\langle x_j(x(t)), v(t) \rangle = 0$ eşitliğinin türevini alarak $\langle x_j, \dot v \rangle = -\sum_i a_i \langle x_{ij}, v \rangle$ elde edin. Dolayısıyla şunlar geçerlidir:
$$ \langle x_j, \dot x + \dot v \rangle = \tfrac12 \operatorname{Hess}(w, x_j) , \qquad dE(\dot x, \dot v) = \dot x + \dot v . $$
$dE$'nin $(\dot x, \dot v) \neq 0$ üzerinde sıfır olduğunu varsayalım. $w = \mathbf{0}$ ise $\dot x + \dot v = \dot v \neq \mathbf{0}$ olur, bu bir çelişkidir. O hâlde $w \neq \mathbf{0}$ ve $\operatorname{Hess}(w, \cdot) = 0$'dır ve kritik nokta yozlaşmıştır.

Tersine $w \neq \mathbf{0}$ ve $\operatorname{Hess}(w, \cdot) = 0$ olsun. O zaman $m = \dot x + \dot v$, $\dot x = w$ olan her eğri için $T_xM$'ye ortogonaldir. $(\mathbf{0}, m)$ vektörü $\nu_M$'nin $(x, v)$'deki lifine teğettir ve bu yüzden $(w, \dot v - m)$, $\nu_M$'nin bir teğet vektörüdür. Bu vektör $0$ değildir ve $dE$ onu $\mathbf{0}$'a gönderir. $\nu_M$ ile $\mathbb{R}^N$'nin boyutları eşittir, bu yüzden $(x, v)$, $E$'nin bir kritik noktasıdır.

O hâlde $L_p$ ancak ve ancak $p$, $E$'nin bir regüler değeri ise bir Morse fonksiyonudur. @thm:msrd-morse-sard gereğince hemen her $p$ böyledir.

3. $p = x(s) + \rho n(s)$ için, madde 2'deki formül $|x'| = 1$ ve $\langle x'', p - x \rangle = \rho\kappa$ ile $\operatorname{Hess}(x', x') = 2(1 - \rho\kappa)$ verir. Nokta ancak ve ancak $\rho = 1/\kappa$ ise yozlaşmıştır; o zaman $p$ eğrilik merkezidir. $\rho\kappa > 1$ için, yani $p$ eğrilik merkezinin ötesindeyken indeks $1$'dir. Diğer bütün $\rho \neq 1/\kappa$ değerleri için $0$'dır.
4. $x$ koordinatında $L_p = x^2 + (x^2 - t)^2$ olur; birinci türev $2x(1 + 2x^2 - 2t)$, ikincisi $2 + 12x^2 - 4t$'dir. $t < \frac12$ için yalnız bir kritik nokta vardır: $x = 0$, indeksi $0$. $t > \frac12$ için $x = 0$ noktasının indeksi $1$'dir ve iki nokta daha vardır: $x = \pm\sqrt{t - \frac12}$, ikinci türevi $8t - 4 > 0$ ve indeksi $0$. $t = \frac12$ için $x = 0$ noktası yozlaşmıştır ve $(0, \frac12)$ tepe noktasındaki eğrilik merkezidir.
:::

::: solution exr:mrse-strong
$s_k = \sum_{i \leq k} (-1)^{k-i}(c_i - b_i)$ ve $s_{-1} = 0$ olsun. O zaman bütün $k \geq 0$ için $s_k + s_{k-1} = c_k - b_k$ olur ve güçlü eşitsizlikler $s_k \geq 0$ der.

1. $s_k \geq 0$ ile $s_{k-1} \geq 0$'ın toplamı $c_k - b_k \geq 0$'dır. $k = n + 1$ için $s_{n+1} = -s_n$ olur, çünkü $c_{n+1} = b_{n+1} = 0$'dır. Her ikisi de en az $0$'dır, bu yüzden $s_n = 0$'dır. Bu, alterne toplamlar için olan formüldür.
2. Güçlü eşitsizlikler geçerliyse madde 1 gereğince bütün $k \geq n$ için $s_k = 0$'dır. $r_k = s_k$ koyun. $(1 + t)\sum r_kt^k$ içinde $t^k$'nin katsayısı $r_k + r_{k-1} = c_k - b_k$'dir ve bu, @eq:mrse-polynomial eşitliğidir. Tersine @eq:mrse-polynomial eşitliği $r_k \geq 0$ ile geçerli olsun. O zaman $r_{-1} = 0$ olmak üzere $r_k + r_{k-1} = c_k - b_k$ olur. Tümevarımla $r_k = s_k$ olur, bu yüzden $s_k \geq 0$'dır.
3. $0 = c_{k-1} \geq b_{k-1} \geq 0$'dan $r_{k-1} + r_{k-2} = 0$ elde ederiz, bu yüzden $r_{k-1} = 0$'dır. Aynı şekilde $r_{k+1} + r_k = 0$, $r_k = 0$ verir. O hâlde $c_k - b_k = r_k + r_{k-1} = 0$ olur.
4. $k = 1$ için güçlü eşitsizlik $c_1 - c_0 \geq b_1 - b_0$'dır ve burada $b_0 = 1$ ve $b_1 \geq 0$'dır.
:::

::: solution exr:mrse-grassmannian
1. $e^{tY}S$ üzerine izdüşüm $e^{tY}P_Se^{-tY}$'dir, çünkü $e^{tY}$ üniterdir. $P = P_S$ ile $f$'nin türevi şudur:
$$ \operatorname{tr}\bigl( D(YP - PY) \bigr) = \operatorname{tr}\bigl( Y(PD - DP) \bigr) . $$
$Z = PD - DP$ matrisi ters Hermitseldir. Bir kritik noktada türev $Y = Z$ için sıfır olur. Ama $\operatorname{tr}(Z^2) = -\operatorname{tr}(ZZ^*)$, $Z$'nin elemanlarının mutlak değerlerinin kareleri toplamının eksi işaretlisidir. O hâlde $Z = 0$'dır ve $P$, $D$ ile değişmelidir. $D$'nin köşegen elemanları birbirinden farklıdır, bu yüzden $P$ köşegendir ve elemanları $0$ ile $1$'dir. O hâlde $S$, $\mathbf{e}_i$ vektörlerinden ikisinin germesidir ve böyle $\binom42 = 6$ uzay vardır.
2. Tabanı önce $I$ gelecek şekilde sıralayın. $B = \begin{pmatrix} 1 \\ A \end{pmatrix}$ matrisinin sütunları $S$'nin bir tabanıdır ve $P_S = B(B^*B)^{-1}B^*$'dır. $D_I$ ve $D_J$, $D$'nin blokları olsun. O zaman şu geçerlidir:
$$ f(S) = \operatorname{tr}\bigl( (1 + A^*A)^{-1}(D_I + A^*D_JA) \bigr) = \operatorname{tr} D_I + \operatorname{tr}(A^*D_JA) - \operatorname{tr}(A^*A D_I) + O(|A|^4) . $$
İkinci mertebeden iki iz $\sum j|a_{ji}|^2$ ve $\sum i|a_{ji}|^2$'dir. Bu, iddiayı verir. Özel olarak altı noktanın hepsi kritiktir ve yozlaşmamıştır.
3. $j < i$ olan her $(i, j)$ çifti iki negatif yön verir: $a_{ji}$'nin gerçek ve sanal kısmı. O hâlde $I$ için germenin indeksi, $j < i$ olan $i \in I$, $j \in J$ çiftlerinin sayısının iki katıdır.

| $I$ | $1, 2$ | $1, 3$ | $1, 4$ | $2, 3$ | $2, 4$ | $3, 4$ |
| --- | --- | --- | --- | --- | --- | --- |
| Değer | $3$ | $4$ | $5$ | $5$ | $6$ | $7$ |
| İndeks | $0$ | $2$ | $4$ | $4$ | $6$ | $8$ |

Bütün indeksler çifttir. @cor:mrse-lacunary gereğince $H_k(X; \mathbb{Z})$, $k = 0, 2, 6, 8$ için $\mathbb{Z}$, $k = 4$ için $\mathbb{Z}^2$, diğer bütün derecelerde $0$'dır. O hâlde $\chi(X) = 6$ olur.

4. Ters simetrik $Y$ ve gerçek $A$ ile aynı hesap geçerlidir ve her çift bir negatif yön verir. O hâlde indeksler $0, 1, 2, 2, 3, 4$'tür ve $\chi(X') = 1 - 1 + 2 - 1 + 1 = 2$ olur. Her cisim üzerindeki Betti sayıları en çok $1, 1, 2, 1, 1$'dir. Boşluk ilkesi uygulanamaz ve homolojiyi bulmak için sınır dönüşümlerini incelememiz gerekirdi.
:::

::: solution exr:mrse-orthogonal
1. $\operatorname{tr}(U\Sigma VX) = \operatorname{tr}(\Sigma \cdot VXU)$ olur ve $X \mapsto VXU$, $O(3)$'ün bir difeomorfizmasıdır. Kritik noktaları kritik noktalara gönderir ve Hessiyenleri korur. İki bileşenin yerini değiştirebilir.
2. $D = \Sigma$ olsun. @ex:mrse-so3 içindeki gibi $X$ ancak ve ancak $S = \Sigma X$ simetrik ise kritiktir ve köşegen bir $X = \operatorname{diag}(e_1, e_2, e_3)$ kritik noktasında Hessiyen, $d_i = \sigma_i$ ile @eq:mrse-so3 eşitliğinden elde edilir.

Bir $i \neq j$ için $\sigma_i = \sigma_j$ ise $e_i = 1$ ve $e_j = -1$ olan köşegen bir $X$ alın. Bu $X$ kritiktir ve $a_{ij}^2$'nin katsayısı $0$'dır. O hâlde $f$ bir Morse fonksiyonu değildir.

$\sigma_i$'ler birbirinden farklı olsun. $S = \Sigma X$ simetrikse $S^2 = SS^T = \Sigma^2$ olur, bu yüzden $S$, $\Sigma^2$ ile değişmelidir ve köşegendir. $\Sigma X$'in $i$ numaralı satırı, $\sigma_i$ ile $X$'in $i$ numaralı satırının çarpımıdır. O hâlde $\sigma_i > 0$ için $X$'in $i$ numaralı satırı $\pm\mathbf{e}_i$'dir. $\sigma_i$'lerden en çok biri $0$'dır. Ona ait olan satır, öbür ikisine ortogonal bir birim vektördür, bu yüzden o da $\pm\mathbf{e}_i$'dir. Dolayısıyla $X$ köşegendir. $i < j$ için $\sigma_ie_i + \sigma_je_j$ sayısının işareti $e_j$'ninkiyle aynıdır, çünkü $\sigma_j > \sigma_i \geq 0$'dır. O hâlde Hessiyenin bütün katsayıları $0$'dan farklıdır ve $f$ bir Morse fonksiyonudur.

3. Kritik noktalar sekiz $\operatorname{diag}(e_1, e_2, e_3)$ matrisidir. İndeks, $e_j = 1$ olan $i < j$ çiftlerinin sayısıdır, bu yüzden $e_2 = 1$ indekse $1$, $e_3 = 1$ ise $2$ katar. $e_1$ işaretinin indeks için önemi yoktur. $e_2$ ve $e_3$'ün her seçimi için $e_1$'i determinant belirler. O hâlde her bileşen üzerinde $0, 1, 2, 3$ indekslerinin her biri için tek bir kritik nokta vardır.
4. Birbirinden farklı $\sigma_1 < \dots < \sigma_n$ tekil değerleri için $D = \Sigma$ durumunda kritik noktalar $\operatorname{diag}(e_1, \dots, e_n)$ matrisleridir ve indeks, $e_j = 1$ olan bütün $j - 1$'lerin toplamıdır. İspat aynıdır. Her bileşen üzerinde $e_1$ işaretini öbürleri belirler. O hâlde $c_k$ sayıları şu polinomun katsayılarıdır:
$$ (1 + t)(1 + t^2) \cdots (1 + t^{n-1}) . $$
$n = 4$ için bu, $1 + t + t^2 + 2t^3 + t^4 + t^5 + t^6$'dır. O hâlde $SO(4)$'ün $3$ indeksli iki kritik noktası, $0$ ile $6$ arasındaki diğer her indeksten de bir kritik noktası vardır.
:::

::: solution exr:mrse-fundamental-group
1. @thm:mrse-cw gereğince $M$, $k$ boyutlu $c_k$ hücresi olan sonlu bir $K$ CW kompleksine homotopi denktir. $K$ bağlantılıdır ve $1$-iskeleti de bağlantılıdır, çünkü boyutu en az $2$ olan bir hücrenin sınırının görüntüsü bağlantılıdır. $T$, $1$-iskelette bir maksimal ağaç olsun. $T$ bütün $c_0$ köşeyi içerir, bu yüzden $c_0 - 1$ ayrıtı vardır. @prop:cw-presentation gereğince $\pi_1(K)$'nin, diğer $c_1 - c_0 + 1$ ayrıtın her biri için bir üreteci ve $2$ boyutlu $c_2$ hücrenin her biri için bir bağıntısı vardır.
2. Yerel minimumlar $0$ indeksli kritik noktalardır, bu yüzden $c_0 = 1$ ve $c_1 = 0$'dır. O hâlde hiç üreteç yoktur.
3. Burada $c_0 = c_3 = 1$'dir. @prop:pdual-odd-euler gereğince $0 = \chi(M) = c_0 - c_1 + c_2 - c_3$ olur, bu yüzden $c_1 = c_2$'dir. Madde 1'deki sunumun $c_1$ üreteci ve $c_2$ bağıntısı vardır.
:::

::: solution exr:mrse-hypersurface
1. $V$'nin karmaşık boyutu $n = 2$'dir. @thm:mrse-affine-varieties gereğince homolojisi bütün $k > 2$ derecelerinde sıfırdır ve $H_2$ serbesttir.
2. $G = w\,g(z_1, z_2) - 1$ olsun. $V = \{ G = 0 \}$ üzerinde $\partial G/\partial w = g \neq 0$ olur, bu yüzden $V$ tekil olmayan bir afin hiperyüzeydir. $U$'dan $V$'ye giden $(z_1, z_2) \mapsto (z_1, z_2, 1/g(z_1, z_2))$ dönüşümü pürüzsüzdür ve izdüşüm onun pürüzsüz tersidir. O hâlde $k \geq 3$ için $H_k(U; \mathbb{Z}) = 0$'dır ve $H_2(U; \mathbb{Z})$ sonlu ranklı serbest bir gruptur.
3. $g = z_1z_2$ için $U = (\mathbb{C} \setminus \{ 0 \})^2$ elde ederiz ve bu, $S^1 \times S^1$ simidine homotopi denktir. O hâlde $H_2(U) \cong \mathbb{Z}$'dir. $\mathbb{C}^2 \setminus \{ \mathbf{0} \}$ uzayı $S^3$'e homotopi denktir ve $H_3 \cong \mathbb{Z}$'dir. O hâlde bu uzay, sabit olmayan bir polinom için $U$ değildir. Sabit bir $g$ için $U$ kümesi boştur ya da $\mathbb{C}^2$'dir.
4. Bu adım @eq:mrse-minus eşitliğidir. Gerçek bir teğet uzayda $i$ ile çarpma yoktur ve $B(v, v)$ kuadratik formu bütün $v$'ler için aynı işareti taşıyabilir. Küre üzerinde her $p \neq \mathbf{0}$ için $L_p$'nin $2$ indeksli bir maksimumu vardır.
:::

::: solution exr:mrse-lefschetz
1. $\{ x \in V : L_p(x) < a \}$ kümesi $V$ içinde açıktır ve $V$, $W$ içinde açıktır. O hâlde tümleyeni $W_a$ kapalıdır. $\{ x \in V : L_p(x) \leq a \}$ kümesi kompakttır, çünkü $L_p$ hastır. O hâlde bu kümenin $W$ içindeki tümleyeni açıktır. Bu tümleyen $A$'yı içerir ve $W_a$'nın içinde kalır. $O$, $A$'nın açık bir komşuluğu olsun. O zaman $W \setminus O$, $V$'nin kompakt bir alt kümesidir, bu yüzden büyük $a$ için onun üzerinde $L_p < a$ olur ve o zaman $W_a \subseteq O$'dur.
2. @prop:mrse-half-index gereğince $L_p$'nin bir kritik noktasının indeksi $\lambda \leq n$'dir. $-L_p$ için indeksi $2n - \lambda \geq n$'dir. @prop:mrse-finite gereğince sonlu sayıda kritik nokta vardır. $V^s = \{ x \in V : L_p(x) \geq s \}$ olsun; bu, $-L_p$'nin bir alt düzey kümesidir. İki düzey arasındaki kümeler kompakttır. O hâlde @thm:mrse-regular-interval ve @thm:mrse-cell, $-L_p$'ye uygulanır ve aralarında en çok bir kritik değer olan $s < s'$ için $V^s$, boyutu en az $n$ olan hücreler yapıştırılmış $V^{s'}$'ye homotopi denktir. @thm:mrse-cell içindeki denklik bir içermedir, bu yüzden $k < n$ için $H_k(V^s, V^{s'}) = 0$'dır. $s' = a$'dan sonlu sayıda adımda, $V^s = V$ olan bir $s < 0$ düzeyine inin. Üçlülerin tam dizileri $k < n$ için $H_k(V, V^a) = 0$ verir.

Madde 1 gereğince kapalı $A$ kümesi $W_a$'nın içinin içinde kalır. O hâlde @thm:exc-excision, $Z = A$ ile şunu verir:
$$ H_k(W, W_a) \cong H_k(W \setminus A, W_a \setminus A) = H_k(V, V^a) = 0 \qquad \text{şu değerler için: } k < n . $$

3. $a$ bütün kritik değerlerden büyük olsun. $W_a$'nın içi $A$'nın bir komşuluğudur, bu yüzden @thm:tubn-tubular onun içinde $A$'nın bir tüpünü verir. $A$ kompakt olduğundan $T$ olarak küçük yarıçaplı kapalı bir tüp alabiliriz. $T$, lifler boyunca $A$'ya büzülür, bu yüzden $A \to T$ bir homotopi denkliğidir. Madde 1 gereğince $W_{a'} \subseteq T$ olan bir $a' > a$ vardır.

@thm:mrse-regular-interval teoreminin 1 numaralı maddesi $-L_p$'ye uygulanınca, $V^a$'nın $V^{a'}$ üzerine, $V^{a'}$'nün noktalarını hareket ettirmeyen bir deformasyonu vardır. Onu $A$ üzerinde özdeşlikle devam ettirin. $W_a$, kapalı $W_{a'}$ ve $\{ x \in V : a \leq L_p(x) \leq a' \}$ kümelerinin birleşimidir ve deformasyon her ikisi üzerinde süreklidir. O hâlde $W_{a'} \to W_a$ bir homotopi denkliğidir.

$H_k(A) \to H_k(W_{a'}) \to H_k(T) \to H_k(W_a)$ dizisinde dönüşümler $\alpha$, $\beta$ ve $\gamma$ olsun. $\beta\alpha$ ve $\gamma\beta$'nın izomorfizma olduğunu biliyoruz. O hâlde $\beta$ örten ve birebirdir, dolayısıyla bir izomorfizmadır. O zaman $\alpha$ ve $\gamma$ da izomorfizmadır ve $\gamma\beta\alpha$ da öyledir.

4. Madde 3 gereğince bütün $k$'ler için $H_k(W_a, A) = 0$'dır. O zaman $(W, W_a, A)$ üçlüsünün tam dizisi $H_k(W, A) \cong H_k(W, W_a)$ verir ve bu, $k < n$ için $0$'dır. $H_k(A) \to H_k(W)$ hakkındaki önerme, çiftin tam dizisidir (@prop:exc-pair-sequence).

$W = \mathbb{C}P^n$ için $A$ kümesi onun içinde bir $\mathbb{C}P^{n-1}$ hiperdüzlemidir. İçerme, $k \leq 2n - 2$ için izomorfizmalar verir ve bu, teoremin söylediğinden fazladır. Yüzey için $z_0 = z_3$ düzlemini alın. $A$ koniği $z_0^2 = z_1z_2$'dir ve $\mathbb{C}P^1$'e difeomorftur. Teorem, $H_0(A) \to H_0(W)$'nin bir izomorfizma olduğunu ve $H_1(A) = 0 \to H_1(W)$'nin örten olduğunu söyler. @exr:mrse-spheres gereğince, olması gerektiği gibi $H_1(W) = 0$'dır ve $H_2(W) \cong \mathbb{Z}^2$'dir. O hâlde $H_2(A) \cong \mathbb{Z} \to H_2(W)$ örten değildir ve $k$ için sınır daha büyük olamaz.
:::

::: solution exr:mrse-random
Aşağıdaki sayılar, sabit bir tohumla, `examples/G9/morse` içindeki `TestRandomPolynomials` testinden gelir.

1. Arama $200$ fonksiyonun hepsi için sona erer. Her durumda $c_0 - c_1 + c_2 = 0$, $c_0 \geq 1$ ve $c_1 \geq c_0 + 1$ olur. Sonuncusu $k = 1$ için güçlü eşitsizliktir, çünkü $b_1 - b_0 = 1$'dir.
2. Kritik noktaların sayıları şöyledir.

| Kritik noktalar | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30 | 32 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Fonksiyonlar | 2 | 1 | 2 | 17 | 31 | 50 | 31 | 32 | 13 | 11 | 3 | 4 | 3 |

$c_1 = c_0 + c_2$ eşitliğinden sayının $2c_1$ olduğunu görürüz, bu yüzden sayı çifttir. Olanaklı en küçük sayı olan $4$ burada ortaya çıkmaz.

3. $200$ fonksiyonun $971$ minimumu, $1953$ eyer noktası ve $982$ maksimumu vardır, yani her fonksiyon için yaklaşık $4.9$, $9.8$ ve $4.9$. Eyer noktalarının sayısı, öbür iki sayının kesin toplamıdır. $a_{jk}$ yerine $-a_{jk}$ koyarsak dağılım değişmez ve $f$, $-f$ olur. O hâlde minimumların ve maksimumların beklenen sayıları eşittir ve deneydeki fark rastlantıdan kaynaklanır.
:::

::: solution exr:mrse-lean
Birinci teorem, $k(0) = 0$ olan pürüzsüz bir fonksiyonu $x$'e böler; bölüm $\int_0^1 k'(xt) \, dt$ integralidir. Onu iki kez kullanır ve $f(x) = x^2q(x)$ elde ederiz. $0$'daki ikinci türev $2q(0)$'dır, bu yüzden $q(0) > 0$'dır ve $y = x\sqrt{q(x)}$ aradığımız fonksiyondur.

```lean
import Mathlib.Analysis.Calculus.ContDiff.Deriv
import Mathlib.Analysis.Calculus.ParametricIntervalIntegral
import Mathlib.Analysis.SpecialFunctions.Sqrt
import Mathlib.MeasureTheory.Integral.IntervalIntegral.FundThmCalculus

open scoped ContDiff Topology

/-- A smooth function that vanishes at `0` is `x` times a smooth function. -/
theorem exists_eq_mul (k : ℝ → ℝ) (hk : ContDiff ℝ ∞ k) (h0 : k 0 = 0) :
    ∃ g : ℝ → ℝ, ContDiff ℝ ∞ g ∧ ∀ x, k x = x * g x := by
  have hd : ContDiff ℝ ∞ (deriv k) := (contDiff_infty_iff_deriv.1 hk).2
  refine ⟨fun x ↦ ∫ t in (0 : ℝ)..1, deriv k (x * t), ?_, fun x ↦ ?_⟩
  · exact ContDiff.parametric_intervalIntegral (f := fun p : ℝ × ℝ ↦ deriv k (p.1 * p.2))
      (hd.comp (contDiff_fst.mul contDiff_snd))
  · have h (t : ℝ) : HasDerivAt (fun t ↦ k (x * t)) (x * deriv k (x * t)) t := by
      have h1 : HasDerivAt (fun t : ℝ ↦ x * t) x t := by
        simpa using (hasDerivAt_id t).const_mul x
      have h2 := (hk.differentiable (by simp) (x * t)).hasDerivAt
      rw [mul_comm]
      exact h2.comp t h1
    have hc : Continuous fun t ↦ x * deriv k (x * t) := by
      have := hd.continuous
      fun_prop
    have h3 := intervalIntegral.integral_eq_sub_of_hasDerivAt (a := 0) (b := 1)
      (fun t _ ↦ h t) (hc.intervalIntegrable _ _)
    rw [intervalIntegral.integral_const_mul] at h3
    simpa [h0] using h3.symm

/-- The product rule for `x * g x`. -/
theorem hasDerivAt_mul_self {g : ℝ → ℝ} {g' x : ℝ} (h : HasDerivAt g g' x) :
    HasDerivAt (fun t ↦ t * g t) (g x + x * g') x := by
  simpa using (hasDerivAt_id' x).fun_mul h

example (f : ℝ → ℝ) (hf : ContDiff ℝ ∞ f) (h0 : f 0 = 0) (h1 : deriv f 0 = 0)
    (h2 : 0 < deriv (deriv f) 0) :
    ∃ y : ℝ → ℝ, ContDiffAt ℝ ∞ y 0 ∧ y 0 = 0 ∧ 0 < deriv y 0 ∧
      ∀ᶠ x in 𝓝 0, f x = y x ^ 2 := by
  obtain ⟨g, hg, hfg⟩ := exists_eq_mul f hf h0
  have dg (x : ℝ) : HasDerivAt g (deriv g x) x := (hg.differentiable (by simp) x).hasDerivAt
  have df : deriv f = fun x ↦ g x + x * deriv g x := by
    funext x
    rw [show f = fun x ↦ x * g x from funext hfg]
    exact (hasDerivAt_mul_self (dg x)).deriv
  have g0 : g 0 = 0 := by simpa [df] using h1
  obtain ⟨q, hq, hgq⟩ := exists_eq_mul g hg g0
  have dq (x : ℝ) : HasDerivAt q (deriv q x) x := (hq.differentiable (by simp) x).hasDerivAt
  have hg' : ContDiff ℝ ∞ (deriv g) := (contDiff_infty_iff_deriv.1 hg).2
  have g1 : deriv g 0 = q 0 := by
    rw [show g = fun x ↦ x * q x from funext hgq]
    simpa using (hasDerivAt_mul_self (dq 0)).deriv
  have q0 : 0 < q 0 := by
    have h3 := (dg 0).fun_add
      (hasDerivAt_mul_self (hg'.differentiable (by simp) 0).hasDerivAt)
    have h4 : deriv (deriv f) 0 = q 0 + q 0 := by
      rw [df]
      simpa [g1] using h3.deriv
    linarith
  have hs : ContDiffAt ℝ ∞ (fun x ↦ √(q x)) 0 := hq.contDiffAt.sqrt q0.ne'
  refine ⟨fun x ↦ x * √(q x), contDiffAt_id.mul hs, by simp, ?_, ?_⟩
  · rw [(hasDerivAt_mul_self (hs.differentiableAt (by simp)).hasDerivAt).deriv]
    simpa using q0
  · filter_upwards [hq.continuous.continuousAt.eventually (lt_mem_nhds q0)] with x hx
    rw [mul_pow, Real.sq_sqrt hx.le, hfg, hgq]
    ring
```
:::
