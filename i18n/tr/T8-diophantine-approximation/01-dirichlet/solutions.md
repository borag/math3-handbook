---
title: Çözümler
source: content/T8-diophantine-approximation/01-dirichlet/solutions.md
source_hash: "f9d95de3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dgeo-opening
1. $12\sqrt2 = 16.970\ldots$ ve $12\sqrt3 = 20.784\ldots$ olduğundan $E(12) = 0.215\ldots$ olur. Bu, $E(7) = 0.124\ldots$ değerinden büyüktür.
2. $q = 1, \dots, 6$ için hatalar $\frac12, \frac13, \frac12, \frac13, \frac12, 0$ olur. Demek ki en iyi paydalar $1$, $2$ ve $6$'dır.
3. $a$ ve $b$, sırasıyla $x$ ve $y$'ye en yakın tam sayılar olsun. O zaman $\lVert x + y \rVert \leq |x + y - a - b| \leq \lVert x \rVert + \lVert y \rVert$ olur. Ayrıca $\lVert kx \rVert \leq |kx - ka| = |k| \, \lVert x \rVert$ olur.
:::

::: answer chk:dgeo-systems
1. Öyle $q \in \mathbb{Z}^3$, $q \neq 0$, ve $p \in \mathbb{Z}^2$ vardır ki $|q|_\infty \leq 8$ ve $|Aq - p|_\infty < 8^{-3/2} = 0.044\ldots$ olur.
2. Değeri $\infty$'dur, çünkü $3 \cdot \sqrt2 - 1 \cdot 3\sqrt2 = 0$ bir bağıntıdır.
3. Bu sayı $q = 12$'dir ve $\lVert 12\sqrt2 \rVert = 0.029\ldots$ olur. $q < 12$ için en küçük değer $\lVert 5\sqrt2 \rVert = 0.071\ldots$ olur. Teorem $Q = 20$ ile $q \leq 20$ verir.
:::

::: answer chk:dgeo-bad
1. Bütün koordinatlar rasyonelse ve ortak paydaları $d$ ise $\max_i\lVert d\alpha_i \rVert = 0$ olur. Bu, en az $cd^{-1/n}$ değildir.
2. $\sqrt2$'nin öbür eşleniği $-\sqrt2$'dir, bu yüzden $C = 1 + 2\sqrt2$ olur. $d = 1$ ve $n = 1$ ile $c = \frac1{1 + 2\sqrt2} = 0.261\ldots$ buluruz.
3. Hayır. $q = (1, 1)$ için formun değeri $1$'dir, bu yüzden en yakın tam sayıya uzaklığı $0$ olur.
:::

::: answer chk:dgeo-minima
1. Kafes, $x - y$ farkı $3$ ile bölünebilen bütün $(x, y) \in \mathbb{Z}^2$ noktalarının kümesidir. Bu kafeste $|(x, y)|_\infty = 1$ olan noktalar $\pm(1, 1)$'dir. $(2, -1)$ ile ikinci bir yön elde ederiz. Demek ki $\lambda_1 = 1$ ve $\lambda_2 = 2$ olur.
2. Evet. Eşkenar üçgenlerin $\mathbb{Z}(1, 0) + \mathbb{Z}(\frac12, \frac{\sqrt3}2)$ kafesinde her iki minimum da $1$'dir.
3. $(\pm\frac12, \pm\frac12, \pm\frac12)$ vektörleri kafestedir ve uzunlukları $\frac{\sqrt3}2 < 1$ olur. Bunlardan üçü bağımsızdır, örneğin birinci ya da ikinci yerde olmak üzere en çok bir eksi işareti bulunanlar. Sıfırdan farklı bütün öbür vektörler daha uzundur. Demek ki üç minimumun hepsi $\frac{\sqrt3}2$'dir.
:::

::: answer chk:dgeo-second
1. Burada $\lambda_1 = \frac1s$ ve $\lambda_2 = s$ olduğundan $\lambda_1\lambda_2\operatorname{vol} K = \pi$ olur. Sınırlar $2$ ve $4$'tür.
2. $\delta^{n-1}\lambda_n2^n \leq \lambda_1 \cdots \lambda_n\operatorname{vol} K \leq C_n$ eşitsizliklerinden $\lambda_n \leq C_n/(2^n\delta^{n-1})$ elde ederiz.
3. $i = n$ için hesap $|Sx|_2 \geq |x|_2/\lambda_n$ verir. Bu, yalnızca $|x|_2 \geq \lambda_n$ ise en az $1$'dir ve $v_1$ gibi daha kısa vektörler bu koşulu sağlamaz.
:::

::: answer chk:dgeo-transference
1. Elips $SB$'dir; burada $B$ birim disk, $S$ de elemanları $2$ ve $1$ olan köşegen matristir. Demek ki $K^* = S^{-1}B$, $4x^2 + y^2 \leq 1$ elipsidir.
2. $\Lambda^*$'ın $(y_1, y_2)$ noktaları $2y_1 \in \mathbb{Z}$ ve $y_1 + y_2 \in \mathbb{Z}$ koşullarını sağlar. Bir taban $(\frac12, -\frac12), (0, 1)$'dir ve eş hacim $\frac12$'dir.
3. $\frac35 \leq \lambda(\alpha) \leq 1$ elde ederiz.
:::

::: answer chk:dgeo-kronecker
1. Bir $a$ tam sayısı için $\frac34a \in \mathbb{Z}$, ancak ve ancak $4$ sayısı $a$'yı bölüyorsa doğrudur. Bu yüzden @cor:dgeo-kronecker-relations gereğince bunlar $4\beta \in \mathbb{Z}$ olan $\beta$'lardır.
2. $a_1\sqrt2 + 2a_2\sqrt2 \in \mathbb{Z}$ koşulu $a_1 = -2a_2$ demektir. Demek ki bunlar $2\beta_1 - \beta_2 \in \mathbb{Z}$ olan noktalardır.
3. Adım 1'de. $\lVert a \cdot \alpha \rVert$ sayısı yalnızca $a \cdot \alpha$ bir tam sayı değilse pozitiftir. $\alpha_1, \dots, \alpha_n$ sayılarının bağımsızlığı yalnızca $0$ tam sayısını dışlardı.
:::

::: answer chk:dgeo-lll
1. Hayır. Burada $\mu_{21} = \frac12$ ve $\hat b_2 = (0, 1)$ olur. Koşul 2, $1 \geq (\frac34 - \frac14) \cdot 4 = 2$ olmasını ister ve bu yanlıştır.
2. Çarpan $\sqrt2$'dir.
3. Bunlar bağıntının $a_1, \dots, a_n$ katsayılarıdır. Vektör kısaysa bunlar küçüktür.
:::

::: answer chk:dgeo-link-lattices
1. Burada $\Lambda_A = \mathbb{Z}^2$ olur ve $g_t(1, 0) = (e^{-t}, 0)$, $0$'a yakınsar. Bu, @thm:dgeo-dani ile uyumludur, çünkü $0$ kötü yaklaşılabilir değildir.
2. Bu, $A$ ve $A^{\mathsf T}$ için @thm:dgeo-dani ile birlikte @cor:dgeo-bad-transpose sonucudur.
:::

## Alıştırmalar

::: solution exr:dgeo-sqrt2-sqrt5
$q = 1, 3, 5, 12, 17$ için hatalar $0.4142\ldots$, $0.2917\ldots$, $0.1803\ldots$, $0.1671\ldots$ ve $0.0416\ldots$ olur. Öbür her $q \leq 50$ için, ondan önceki hatalardan biri en çok onunki kadar büyüktür. Demek ki en iyi paydalar bu beş sayıdır. $q = 17$ için $17\sqrt2 = 24.041\ldots$ ve $17\sqrt5 = 38.013\ldots$ olur ve kesirler $\frac{24}{17}$ ve $\frac{38}{17}$'dir.
:::

::: solution exr:dgeo-ellipse
Burada $|(x, y)|_K^2 = \frac{x^2}9 + 4y^2$ olur. $\mathbb{Z}^2$'nin sıfırdan farklı bir noktasındaki en küçük değer $\pm(1, 0)$'da $\frac19$'dir, bu yüzden $\lambda_1 = \frac13$ olur. Birinci eksenin dışındaki bir nokta için $y \neq 0$'dır ve değer en az $4$'tür; $(0, 1)$'deki değer de $4$'tür. Demek ki $\lambda_2 = 2$ olur. $K$'nin yarı eksenleri $3$ ve $\frac12$'dir, bu yüzden $\operatorname{vol} K = \frac{3\pi}2$ ve $\lambda_1\lambda_2\operatorname{vol} K = \pi$ olur. Sınırlar $\frac{2^2}{2!} = 2$ ve $2^2 = 4$'tür.
:::

::: solution exr:dgeo-square-polar
$x_1y_1 + x_2y_2$ ifadesinin $|x|_\infty \leq 1$ için en büyük değeri, $x_i = \pm1$ alınarak $|y_1| + |y_2|$ olur. Demek ki kutupsal cisim $|y_1| + |y_2| \leq 1$ karesidir.

$y$'nin fonksiyonu olarak $x_1y_1 + x_2y_2$ bu karede en çok $\max(|x_1|, |x_2|)$ değerini alır ve bu değeri $\pm e_1, \pm e_2$ köşelerinden birinde alır. Demek ki sonucun kutupsal cismi ilk kare olan $|x|_\infty \leq 1$'dir.
:::

::: solution exr:dgeo-independent
$a, b, c$ rasyonel olmak üzere $a + b\sqrt2 + c\sqrt3 = 0$ olsun. O zaman $(a + b\sqrt2)^2 = 3c^2$ olur, bu yüzden $a^2 + 2b^2 + 2ab\sqrt2$ rasyoneldir. $\sqrt2$ irrasyonel olduğundan $ab = 0$ olur. $b = 0$ ise $a = -c\sqrt3$ olur, bu yüzden $c = 0$ ve $a = 0$'dır. $a = 0$ ise $2b = -c\sqrt6$ olur. $\sqrt6$ sayısı irrasyoneldir, bu yüzden $c = 0$ ve $b = 0$ olur.
:::

::: solution exr:dgeo-pigeonhole
Koordinatları $0$'dan $M$'ye kadar olan $(M + 1)^m$ tane $q' \in \mathbb{Z}^m$ noktası vardır. Bunların her biri için $Aq'$'nün koordinatlarını modulo $1$ olarak $[0, 1)$ aralığına indirgeyin. $[0, 1)^n$ küpünü, yarı açık kenarlarının uzunluğu $\frac1k$ olan $k^n$ küpe bölün. $(M + 1)^m > k^n$ olduğundan, birbirinden farklı iki $q'$ ve $q''$ noktası aynı küçük küpü verir. $q = q' - q''$ olsun, $p$ de $Aq'$ ile $Aq''$'nün tam kısımlarının farkı olsun. O zaman $q \neq 0$, $|q|_\infty \leq M$ ve $|Aq - p|_\infty < \frac1k$ olur.
:::

::: solution exr:dgeo-plane-basis
@prop:dgeo-minima-rules içindeki kural 2 gereğince $K$'nin birim disk olduğunu varsayabiliriz. $x \in \Lambda$ olsun ve $s, t$ gerçek olmak üzere $x = sv_1 + tv_2$ yazalım. $x$'ten $v_1$ ve $v_2$'nin tam sayı katlarını çıkardıktan sonra $|s| \leq \frac12$ ve $|t| \leq \frac12$ olur. $x = 0$ olduğunu gösterelim.

$t \neq 0$ olduğunu varsayalım. $s = 0$ ise $|x|_2 = |t|\lambda_2 < \lambda_2$ olur. $s \neq 0$ ise $sv_1$ ve $tv_2$ paralel değildir, bu yüzden $|x|_2 < |s|\lambda_1 + |t|\lambda_2 \leq \lambda_2$ olur. Ama $v_1$ ve $x$ bağımsızdır, bu yüzden $\max(\lambda_1, |x|_2) \geq \lambda_2$ olur. $\lambda_1 < \lambda_2$ için bu, $|x|_2 \geq \lambda_2$ verir. $\lambda_1 = \lambda_2$ için de aynısı doğrudur, çünkü $x \neq 0$'dır. Bu bir çelişkidir. Demek ki $t = 0$ ve $|x|_2 = |s|\lambda_1 \leq \frac12\lambda_1$ olur. Bu yüzden $x = 0$ ve $\Lambda = \mathbb{Z}v_1 + \mathbb{Z}v_2$ olur.

$K$, $|x| + |y| \leq 1$ karesi ve $h = (\frac12, \frac12)$ olsun. $|x| + |y|$ normu $\mathbb{Z}^2$'nin sıfırdan farklı her noktasında en az $1$'dir; her iki koordinatın mutlak değerce en az $\frac12$ olduğu $\mathbb{Z}^2 + h$ üzerinde de öyledir. Demek ki $\lambda_1 = \lambda_2 = 1$ olur. $e_1, e_2$ vektörleri minimumlara ulaşır ve $h$'yi içermeyen $\mathbb{Z}^2$'yi üretir. Disk için verilen ispat burada geçmez, çünkü bu norm için üçgen eşitsizliği, paralel olmayan vektörlerde bir eşitlik olabilir.
:::

::: solution exr:dgeo-four
$h = (\frac12, \frac12, \frac12, \frac12)$ olsun. $\mathbb{Z}^4$'ün sıfırdan farklı bir vektörünün uzunluğu en az $1$'dir. $\mathbb{Z}^4 + h$'nin bir vektörünün uzunluğu en az $(4 \cdot \frac14)^{1/2} = 1$'dir. Demek ki bütün minimumlar $1$'dir. $e_1, e_2, e_3, e_4$ vektörleri bunlara ulaşır, ama $\Lambda$ içindeki indeksi $2$ olan $\mathbb{Z}^4$'ü üretir. $h, e_1, e_2, e_3$ vektörlerinin uzunluğu da $1$'dir. Bunlar $e_4 = 2h - e_1 - e_2 - e_3$ vektörünü üretir, bu yüzden $\Lambda$'nın bir tabanıdır.
:::

::: solution exr:dgeo-double-dual
$\Lambda = B\mathbb{Z}^n$ olsun. @eq:dgeo-dual-lattice gereğince $\Lambda^*$'ın matrisi $(B^{\mathsf T})^{-1}$'dir. Bu matris için aynı adım $B$ matrisini verir, bu yüzden $(\Lambda^*)^* = \Lambda$ olur.

$x \cdot y$ bütün $x \in \Lambda$ için bir tam sayıysa, bütün $x \in \Lambda'$ için de bir tam sayıdır. Demek ki $\Lambda^* \subseteq \Lambda'^*$ olur. Bir alt kafesin indeksi, eş hacimlerin oranıdır (T2, @prop:geon-index). Bu yüzden $\operatorname{covol}(\Lambda') = k\operatorname{covol}(\Lambda)$ olur ve $\Lambda^*$'ın $\Lambda'^*$ içindeki indeksi şudur:
$$ \frac{\operatorname{covol}(\Lambda^*)}{\operatorname{covol}(\Lambda'^*)} = \frac{\operatorname{covol}(\Lambda')}{\operatorname{covol}(\Lambda)} = k . $$
:::

::: solution exr:dgeo-box
$e_1, \dots, e_i$ vektörleri $\frac1{c_i}K$ içindedir, çünkü $j \leq i$ için $\frac{c_j}{c_i} \geq 1$ olur. Demek ki $\lambda_i \leq \frac1{c_i}$ olur. $t < \frac1{c_i}$ olsun. $tK$ içindeki bir $x$ tam sayı noktası $j \geq i$ için $|x_j| \leq tc_j \leq tc_i < 1$ koşulunu sağlar, bu yüzden bu koordinatlar $0$'dır. Demek ki $tK$ içinde en çok $i - 1$ bağımsız tam sayı noktası vardır ve $\lambda_i = \frac1{c_i}$ olur. Çarpım $\frac{1}{c_1 \cdots c_n} \cdot 2^nc_1 \cdots c_n = 2^n$ olur.
:::

::: solution exr:dgeo-digits
$\alpha = (\log_{10}2, \log_{10}3)$ olsun. $a, b, c$ tam sayıları için $a\log_{10}2 + b\log_{10}3 = c$ olduğunu varsayalım. O zaman $2^a3^b = 10^c = 2^c5^c$ olur. Çarpanlara ayırmanın biricikliği gereğince $c = 0$, sonra da $a = 0$ ve $b = 0$ olur. Demek ki $1, \log_{10}2, \log_{10}3$ bağımsızdır.

İki koşul, modulo $1$ olarak $k\log_{10}2$'nin $[\log_{10}3.1, \log_{10}3.2)$ içinde ve modulo $1$ olarak $k\log_{10}3$'ün $[\log_{10}2.7, \log_{10}2.8)$ içinde olduğunu söyler. $\beta$ orta noktaların ikilisi, $\varepsilon$ da kısa olan aralığın uzunluğunun yarısı olsun. @thm:dgeo-kronecker gereğince her sınırın üstünde böyle $k$'ler vardır. Kesin tam sayılarla yapılan bir arama ilkini $k = 3390$'da bulur; burada $2^{3390} = 3102\ldots$ ve $3^{3390} = 2760\ldots$ olur.
:::

::: solution exr:dgeo-line
$a \cdot \alpha = (a_1 - a_2)\sqrt2 + a_2$ olur. Bu, ancak ve ancak $a_1 = a_2$ ise bir tam sayıdır. @cor:dgeo-kronecker-relations gereğince yaklaşılan noktalar, bütün $k \in \mathbb{Z}$ için $k(\beta_1 + \beta_2) \in \mathbb{Z}$ olanlar, yani $\beta_1 + \beta_2 \in \mathbb{Z}$ olanlardır.
:::

::: solution exr:dgeo-equality
$K$, hacmi $\frac{2^n}{n!}$ olan $|x_1| + \dots + |x_n| \leq 1$ sekizyüzlüsü olsun. Sıfırdan farklı bir $x \in \mathbb{Z}^n$ için $|x|_K = |x_1| + \dots + |x_n| \geq 1$ olur ve bütün $i$'ler için $|e_i|_K = 1$'dir. Demek ki bütün minimumlar $1$'dir ve çarpım $\frac{2^n}{n!}$ olur.
:::

::: solution exr:dgeo-lambda-one
*Bağımsızlık.* $a, b, c$ rasyonel olmak üzere $a + b\sqrt2 + c\beta = 0$ olsun. $\beta$ sayısı aşkındır (A5, @cor:aclo-liouville-transcendental), bu yüzden $c = 0$ olur. O zaman $a = b = 0$ olur, çünkü $\sqrt2$ irrasyoneldir.

*$\omega$ üssü.* $w \geq 1$ olsun. Her $k \geq w + 1$ tam sayısı için öyle $p$ ve $q \geq 2$ vardır ki $|\beta - \frac pq| < q^{-k}$ olur, bu yüzden $\lVert q\beta \rVert < q^{1-k} \leq q^{-w}$ olur. $q$'yu sabit tutalım: $\lVert q\beta \rVert$ sayısı pozitiftir ve $k \to \infty$ için $q^{1-k} \to 0$ olur. Demek ki sonsuz sayıda farklı $q$ ortaya çıkar. $(0, q)$ vektörleri her $w$ için $\omega(\alpha) \geq w$ olduğunu gösterir.

*$\lambda$ üssü.* @thm:dgeo-khinchin-transference gereğince $n = 2$ ve $\omega = \infty$ ile $\lambda(\alpha) \geq 1$ elde ederiz. Sonsuz sayıda $q$ için $\max(\lVert q\sqrt2 \rVert, \lVert q\beta \rVert) \leq q^{-l}$ ise sonsuz sayıda $q$ için $\lVert q\sqrt2 \rVert \leq q^{-l}$ olur. Demek ki $\lambda(\alpha) \leq \lambda(\sqrt2) = 1$ olur.
:::

::: solution exr:dgeo-plane-second
$K$'nin yerine $\lambda_1K$ koyarsak çarpım değişmez ve birinci minimum $1$ olur. Bir doğrusal dönüşüm $v_1$'i $e_1 = (1, 0)$'a götürür. Bu yüzden $\lambda_1 = 1 = |e_1|_K$ ve $s = \lambda_2 \geq 1$ olsun.

*Yeni cisim.* $K$'nin $y$ yükseklikleri $|y| \leq H$ olanlar olsun. $K$, $y$ yüksekliğinde, merkezi $c(y)$ ve yarı uzunluğu $m(y)$ olan bir doğru parçasıdır. Her iki fonksiyon da süreklidir, çünkü iki uç nokta $y$'nin bir dışbükey ve bir içbükey fonksiyonudur ve $K$ kompakttır. Simetri gereğince $c(-y) = -c(y)$ ve $m(-y) = m(y)$ olur. Dışbükeylik gereğince $m(0) \geq \frac12(m(y) + m(-y)) = m(y)$ olur. $|e_1|_K = 1$ olduğundan $m(0) = 1$'dir, bu yüzden bütün $y$'ler için $m(y) \leq 1$ olur. Şu kümeyi alalım:
$$ M = \{ (x, sy) : |y| \leq H, \ |x - s\,c(y)| \leq m(y) \} . $$
Bu, iki grafik arasında kalan kompakt bir kümedir, bu yüzden bir hacmi vardır. Simetriktir ve alanı $s\operatorname{vol} K$'dir. $sK$ içinde kalır: $M$'nin bir $(x, sy)$ noktası için $\frac xs$'nin $c(y)$'ye uzaklığı en çok $\frac1sm(y) \leq m(y)$ olur, bu yüzden $(\frac xs, y) \in K$'dir.

*Çelişki.* $s\operatorname{vol} K > 4\operatorname{covol}(\Lambda)$ olduğunu varsayalım. $\frac{t^2}4s\operatorname{vol} K > \operatorname{covol}(\Lambda)$ olacak şekilde bir $t < 1$ seçelim. $\frac t2M$ kümesi için Blichfeldt lemması gereğince $\frac t2M$'nin, $z - z' \in \Lambda$ olan birbirinden farklı iki $z, z'$ noktası vardır. Her ikisi de dışbükey simetrik $\frac{ts}2K$ cismindedir, bu yüzden $|z - z'|_K \leq ts < \lambda_2$ olur. @prop:dgeo-minima-attained gereğince $z - z'$, $e_1$'in bir katıdır. Demek ki $z$ ve $z'$ aynı ikinci koordinata, $\frac t2sy$'ye sahiptir. Her ikisi de $\frac t2M$'nin bu yükseklikteki doğru parçası üzerindedir ve bu parçanın uzunluğu $t\,m(y) \leq t$'dir. Demek ki $|z - z'|_K \leq t < 1 = \lambda_1$ olur. Bu, $\Lambda$'nın sıfırdan farklı bir vektörü için olanaksızdır.
:::

::: solution exr:dgeo-quantitative
$N = n + 1$ olsun ve $\Lambda$, @eq:dgeo-two-lattices ile verilen kafes olsun. $T \geq 1$ için $K_T$, hacmi $2^N$ olan $|x_0| \leq T^n$, $|x_i| \leq \frac1T$, $i = 1, \dots, n$, kutusu olsun. $\alpha$ sütunu için @lem:dgeo-bad-box gereğince öyle bir $\delta > 0$ vardır ki bütün $T \geq 1$ için $\lambda_1(K_T, \Lambda) \geq \delta$ olur. @cor:dgeo-second-general gereğince şu sağlanır:
$$ \lambda_N(K_T, \Lambda) \leq M , \qquad M = \frac{C_N}{2^N\delta^n} . $$
$\kappa = \max(1, \frac N2M)$ olsun. $(2\kappa T^n, \beta)$ noktası için @lem:dgeo-round gereğince öyle $q$ ve $p$ vardır ki şu sağlanır:
$$ |2\kappa T^n - q| \leq \kappa T^n , \qquad |\beta - q\alpha + p|_\infty \leq \frac\kappa T . $$
Demek ki $\kappa T^n \leq q \leq 3\kappa T^n$ olur. En az $1$ olan $T = \frac\kappa\varepsilon$ değerini alalım. O zaman $q \geq 1$ olur, hatalar en çok $\varepsilon$'dur ve $C = 3\kappa^{n+1}$ ile $q \leq C\varepsilon^{-n}$ olur. Bu sabit yalnızca $n$ ve $\delta$'ya bağlıdır.
:::

::: solution exr:dgeo-khinchin-ends
*Madde 1.* $\alpha = (\sqrt[3]2, \sqrt[3]4)$ için @thm:dgeo-perron gereğince $\omega = 2$ ve @cor:dgeo-bad-transpose gereğince $\lambda = \frac12$ olur. Her iki uç da $\frac12$'dir.

$\omega = \infty$ için sol uç $1$'dir. $\beta$ bir Liouville sayısı olmak üzere $(\sqrt2, \beta)$ noktası için $\lambda = 1$ olur (@exr:dgeo-lambda-one).

Sağ uç $\infty$'dur. Rasyonel bir nokta bu değeri alır, ama $1, \alpha_1, \alpha_2$ bağımsız olacak şekilde noktalar da vardır. $\alpha_1$, $10^{-k!}$ sayılarının bütün $k \geq 1$ üzerinden toplamı, $\alpha_2$ de bütün çift $k$'ler üzerinden toplamı olsun. $q = 10^{K!}$ için $q\alpha_1$ ve $q\alpha_2$'nin $k \leq K$ olan terimlerden sonraki parçaları en çok $2 \cdot 10^{K!-(K+1)!} = 2q^{-K}$ olur ve öbür terimler tam sayıdır. Demek ki $\lambda = \infty$ olur, sonra da sağdaki eşitsizlik gereğince $\omega = \infty$ olur.

Şimdi $a, b, c$ tam sayıları için $a + b\alpha_1 + c\alpha_2 = 0$ olsun. $10^{K!}$ ile çarpalım ve $\eta_K$ ile $\eta'_K$ yukarıdaki iki parça olsun. O zaman $b\eta_K + c\eta'_K$ bir tam sayıdır ve $0$'a yakınsar. Demek ki yeterince büyük bütün $K$'ler için $0$'dır. $K$ çift olsun. O zaman $\eta_K \geq 10^{K!-(K+1)!}$ ve $\eta'_K \leq 2 \cdot 10^{K!-(K+2)!}$ olur, bu yüzden $\eta'_K/\eta_K \to 0$ olur. Bu, $b = 0$ verir. $\eta'_K > 0$ olduğundan $c = 0$ da olur, sonra da $a = 0$ olur.

*Madde 2, $\alpha_1$ sayısı.* $a_1 = 2$ olsun ve yakınsayanların $q_k$ paydaları için $a_{k+1} = \lceil q_k^{w-1} \rceil$ olsun. O zaman $q_k^w \leq q_{k+1} \leq (q_k^{w-1} + 1)q_k + q_{k-1} \leq 3q_k^w$ olur. Hata formülü (T1, @thm:cfr-error) gereğince şu sağlanır:
$$ \frac{1}{6q_k^w} \leq \frac{1}{2q_{k+1}} \leq \lVert q_k\alpha_1 \rVert \leq \frac{1}{q_{k+1}} \leq \frac{1}{q_k^w} . $$
$k \geq 1$ olmak üzere $q_k \leq q < q_{k+1}$ olsun. Yakınsayanlar en iyi yaklaşımlar olduğundan (T1, @thm:cfr-best-approximation) $\lVert q\alpha_1 \rVert \geq \lVert q_k\alpha_1 \rVert$ olur. Demek ki şu sağlanır:
$$ \lVert q\alpha_1 \rVert \geq \tfrac16q^{-w} \quad \text{her sayı için: } q \geq 1 . $$
$q = 1$ için bu doğrudur, çünkü $\alpha_1$, $\frac13$ ile $\frac12$ arasındadır.

*$\omega$ üssü.* $(q_k, 0)$ vektörleri her $\alpha_2$ için $\omega(\alpha) \geq w$ olduğunu gösterir. $w' > w$ olsun. Son sınır gereğince sonlu sayıda $a = (a_1, 0)$ için $\lVert a \cdot \alpha \rVert \leq |a|_\infty^{-w'}$ olur. $a_2 \neq 0$ ve $h = |a|_\infty$ olsun. $\lVert a_1\alpha_1 + a_2\alpha_2 \rVert \leq h^{-w'}$ olan bütün $\alpha_2 \in [0, 1]$ sayılarının kümesinin ölçüsü en çok $2h^{-w'}$'dür. $|a|_\infty = h$ olan en çok $8h$ tane $a$ vektörü vardır ve $16h^{1-w'}$ sayılarının $h$ üzerinden toplamı yakınsar, çünkü $w' > 2$'dir. Borel ve Cantelli lemması (N6, @prop:mct-borel-cantelli) gereğince hemen her $\alpha_2$ eşitsizliklerin sonlu tanesini sağlar. $j = 1, 2, \dots$ için $w' = w + \frac1j$ alalım. Demek ki hemen her $\alpha_2$ için $\omega(\alpha) = w$ olur.

*$\lambda$ üssü.* $\frac w{w+2} < l < 1$ olsun. $j \geq 1$ olmak üzere $H = 2^j$ için $N(H)$, $H \leq q < 2H$ ve $\lVert q\alpha_1 \rVert \leq H^{-l}$ olan bütün $q$'ların sayısı olsun. Böyle bir $q$ için $\max_i\lVert q\alpha_i \rVert \leq q^{-l}$ ise $q$ sayılır ve $\lVert q\alpha_2 \rVert \leq H^{-l}$ olur. Bunun gerçekleştiği bütün $\alpha_2 \in [0, 1]$ sayılarının kümesinin ölçüsü en çok $2N(H)H^{-l}$'dir. $N(H)H^{-l}$ sayılarının bütün $H$'ler üzerinden toplamının yakınsadığını gösterelim. O zaman Borel ve Cantelli lemması hemen her $\alpha_2$ için $\lambda(\alpha) \leq l$ verir.

$\Lambda$, düzlemdeki bütün $(q, q\alpha_1 - p)$ noktalarının kafesi, $K$ de alanı $8H^{1-l}$ olan $|x| \leq 2H$, $|y| \leq H^{-l}$ kutusu olsun. O zaman $N(H)$ en çok $\Lambda$'nın $K$ içindeki noktalarının sayısı kadardır. Alan $4$'ten büyük olduğundan $\lambda_1 \leq 1$ olur. $v_1, v_2$ minimumlara ulaşsın.

- $\lambda_2 > 1$ ise $\Lambda$'nın $K$ içindeki bütün noktaları $v_1$'in tam sayı katlarıdır. Bunların sayısı en çok $1 + 2/\lambda_1$'dir.
- $\lambda_2 \leq 1$ ise $r$, $\Lambda' = \mathbb{Z}v_1 + \mathbb{Z}v_2$'nin $\Lambda$ içindeki indeksi olsun. $0 \leq s, t < 1$ olan bütün $sv_1 + tv_2$ noktalarının paralelkenarının alanı $r$'dir ve $2K$ içinde kalır. Bu paralelkenarın, $\Lambda'$'nün bir yan kümesinin $K$ içindeki noktalarıyla ötelemeleri ayrıktır ve $3K$ içinde kalır. Demek ki bir yan kümenin $K$ içinde en çok $\frac9r\operatorname{vol} K$ noktası vardır ve $r$ yan kümenin hepsinin birlikte en çok $72H^{1-l}$ noktası vardır.

Geriye $\lambda_1$'i alttan sınırlamak kalır. $v_1 = (q, y)$ olsun. $q = 0$ ise $|y| \geq 1 > H^{-l}$ olur ve bu $\lambda_1 \leq 1$ ile çelişir. Demek ki $q \neq 0$ ve $|y| \geq \frac16|q|^{-w}$ olur. O zaman $\lambda_1 \geq \frac{|q|}{2H}$ ve $\lambda_1 \geq \frac16H^l|q|^{-w}$ olur. Birinci sınırın $w$ kuvvetini ikincisiyle çarpalım. Bu, $\lambda_1^{w+1} \geq cH^{l-w}$ verir; burada $c > 0$ yalnızca $w$'ye bağlıdır. Demek ki yalnızca $w$'ye bağlı öyle bir $C$ sayısı vardır ki şu sağlanır:
$$ N(H)H^{-l} \leq C\bigl(H^{-l} + H^{(w-l)/(w+1) - l} + H^{1-2l}\bigr) . $$
İkinci üs $\frac{w - l(w+2)}{w+1} < 0$'dır. Üçüncüsü negatiftir, çünkü $l > \frac w{w+2} > \frac12$ olur. Demek ki bütün $H = 2^j$ üzerinden toplam yakınsar.

Limiti $\frac w{w+2}$ olan böyle $l$'lerden bir dizi alalım. Hemen her $\alpha_2$ için $\omega(\alpha) = w$ ve $\lambda(\alpha) \leq \frac w{w+2}$ elde ederiz. @thm:dgeo-khinchin-transference gereğince eşitlik sağlanır. Sonlu bir $\omega > 2$ ile sağ uç için Jarník'in makalesine başvurun.
:::

::: solution exr:dgeo-cube-roots
`examples/T8/lattices` içindeki program şu listeyi bulur.

| $q$ | $1$ | $3$ | $7$ | $12$ | $46$ | $177$ | $681$ | $858$ | $2620$ | $5921$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| hata | $0.4126$ | $0.2378$ | $0.1806$ | $0.1191$ | $0.0436$ | $0.0300$ | $0.0201$ | $0.0123$ | $0.0092$ | $0.0075$ |
| $\sqrt q \cdot \text{hata}$ | $0.413$ | $0.412$ | $0.478$ | $0.412$ | $0.296$ | $0.399$ | $0.525$ | $0.359$ | $0.473$ | $0.574$ |

En küçük çarpım $q = 46$'da $0.2959\ldots$ olur. @cor:dgeo-bad-transpose gereğince bütün $q$'ların çarpımları ortak bir pozitif sınırın üstündedir.
:::

::: solution exr:dgeo-lean
$t$'nin ondalık noktadan sonraki parçası için `Int.fract t` yazın. Karenin numarası, $N$ ile bu parçanın çarpımlarının tam kısımlarından oluşan ikilidir. `box_lt` lemması böyle bir sayının $N$'nin altında olduğunu söyler. `close` lemması, kutusu aynı olan iki sayının farkının, $\frac1N$'den küçük bir hata farkıyla bir tam sayı olduğunu söyler. $k$'nin $N^2 + 1$ değeri $N^2$ kareye gider, bu yüzden bunlardan ikisi aynı kareyi paylaşır. Bunların farkı $q$'dur.

```lean
import Mathlib.Combinatorics.Pigeonhole
import Mathlib.Algebra.Order.Archimedean.Real.Basic
import Mathlib.Data.Finset.Prod
import Mathlib.Tactic

theorem box_lt {N : ℕ} (hN : 0 < N) (t : ℝ) :
    ⌊(N : ℝ) * Int.fract t⌋₊ < N := by
  have hN' : (0 : ℝ) < N := by exact_mod_cast hN
  have h0 := Int.fract_nonneg t
  rw [Nat.floor_lt (by positivity)]
  nlinarith [Int.fract_lt_one t]

theorem close {N : ℕ} (hN : 0 < N) (s t : ℝ)
    (h : ⌊(N : ℝ) * Int.fract s⌋₊ = ⌊(N : ℝ) * Int.fract t⌋₊) :
    |t - s - ((⌊t⌋ - ⌊s⌋ : ℤ) : ℝ)| < 1 / N := by
  have hN' : (0 : ℝ) < N := by exact_mod_cast hN
  have a := Nat.floor_le (mul_nonneg hN'.le (Int.fract_nonneg s))
  have b := Nat.lt_floor_add_one ((N : ℝ) * Int.fract s)
  have c := Nat.floor_le (mul_nonneg hN'.le (Int.fract_nonneg t))
  have d := Nat.lt_floor_add_one ((N : ℝ) * Int.fract t)
  rw [h] at a b
  have e : t - s - ((⌊t⌋ - ⌊s⌋ : ℤ) : ℝ) = Int.fract t - Int.fract s := by
    push_cast [Int.fract]; ring
  rw [e, abs_lt, neg_lt, lt_div_iff₀ hN', lt_div_iff₀ hN']
  constructor <;> linarith

theorem dirichlet_two (x y : ℝ) (N : ℕ) (hN : 0 < N) :
    ∃ q : ℕ, ∃ a b : ℤ, 0 < q ∧ q ≤ N ^ 2 ∧
      |q * x - a| < 1 / N ∧ |q * y - b| < 1 / N := by
  let f : ℕ → ℕ × ℕ := fun k =>
    (⌊(N : ℝ) * Int.fract (k * x)⌋₊, ⌊(N : ℝ) * Int.fract (k * y)⌋₊)
  have hc : (Finset.range N ×ˢ Finset.range N).card
      < (Finset.range (N ^ 2 + 1)).card := by
    simp [Finset.card_product, sq]
  have hm : ∀ k ∈ Finset.range (N ^ 2 + 1),
      f k ∈ Finset.range N ×ˢ Finset.range N := fun k _ => by
    simp only [f, Finset.mem_product, Finset.mem_range]
    exact ⟨box_lt hN _, box_lt hN _⟩
  obtain ⟨k, hk, l, hl, hne, he⟩ :=
    Finset.exists_ne_map_eq_of_card_lt_of_maps_to hc hm
  wlog hkl : k < l generalizing k l
  · exact this l hl k hk hne.symm he.symm (by omega)
  have h1 := close hN _ _ (congrArg Prod.fst he)
  have h2 := close hN _ _ (congrArg Prod.snd he)
  have hq : ((l - k : ℕ) : ℝ) = l - k := by
    rw [Nat.cast_sub hkl.le]
  have hl' := Finset.mem_range.mp hl
  refine ⟨l - k, ⌊(l : ℝ) * x⌋ - ⌊(k : ℝ) * x⌋,
    ⌊(l : ℝ) * y⌋ - ⌊(k : ℝ) * y⌋, by omega, by omega, ?_, ?_⟩
  · rw [hq, sub_mul]; exact h1
  · rw [hq, sub_mul]; exact h2
```
:::
