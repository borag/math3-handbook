---
title: Alıştırmalar
source: content/N10-dynamical-systems/04-structural-stability/exercises.md
source_hash: "4d32ecf3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sst-c1-distance {level=1}
1. $[0, 1]$ üzerinde $f(x) = \frac x2$ ve $g(x) = \frac x2 + 0.01 \sin 10x$ için $d_1(f, g)$ değerini bulun.
2. $[0, 1]$ üzerinde $f(x) = x^2$ ve $\delta > 0$ olmak üzere $g(x) = x^2 + \delta x^2(1 - x)$ için $d_1(f, g)$ değerini bulun.
3. Yükseltmeleri $F(x) = 2x$ ve $G(x) = 2x + 0.05 \sin 2\pi x + 1$ olan çember dönüşümleri için $d_1(f, g)$ değerini bulun.
:::

::: exercise exr:sst-cat-fixed {level=1}
$x \in [0, 1)^2$ için $(A - I)x \in \mathbb{Z}^2$ denklemini çözerek $0$ noktasının kedi dönüşümünün tek sabit noktası olduğunu gösterin. $|\det(A - I)|$ ile karşılaştırın.
:::

::: exercise exr:sst-cat-fifth {level=1}
$(\frac15, 0)$ noktasının kedi dönüşümü altındaki yörüngesini hesaplayın ve asal periyodunu bulun. $G_5$ ızgarasının kaç noktası bu yörüngenin üzerindedir?
:::

::: exercise exr:sst-linear-line {level=1}
$0 < |a| < 1$ olmak üzere $[0, 1]$ üzerinde $f(x) = x + a x(1 - x)$ olsun.

1. $f$'nin $[0, 1]$ aralığının artan bir difeomorfizması olduğunu gösterin; sabit noktalarını ve çarpanlarını bulun.
2. @thm:sst-interval teoreminden $f$'nin yapısal kararlı olduğunu çıkarın. $a > 0$ olduğunda yörüngeleri hangi uç nokta çeker?
3. $a = 0$ durumu neden dışarıda bırakılmıştır?
:::

::: exercise exr:sst-cat-period-two {level=2}
1. Kedi dönüşümü için $A^2 - I$ matrisini ve determinantını hesaplayın.
2. $[0, 1)^2$ içinde $(A^2 - I)x \in \mathbb{Z}^2$ denkleminin beş çözümünü bulun.
3. $0$'dan farklı dört çözümün asal periyodu $2$ olan iki yörünge oluşturduğunu gösterin.
:::

::: exercise exr:sst-cubic {level=2}
$f(x) = x + x^3$ fonksiyonunun $0$ sabit noktası hiperbolik değildir. $\varepsilon \in \mathbb{R}$ için $g_\varepsilon(x) = x + x^3 - \varepsilon x$ olsun.

1. $[-1, 1]$ üzerinde $d_1(f, g_\varepsilon) = 2|\varepsilon|$ olduğunu gösterin.
2. $0 < \varepsilon < 1$ için $g_\varepsilon$'un $[-1, 1]$ içindeki sabit noktalarını bulun ve bunların hiperbolik olduğunu gösterin. Hangileri çeker?
3. $\varepsilon < 0$ için $0$'ın $g_\varepsilon$'un $[-1, 1]$ içindeki tek sabit noktası olduğunu gösterin. Buradan @thm:sst-persistence teoreminin sonucunun $0$'da bozulduğu sonucunu çıkarın: $0$ yakınındaki sabit nokta sayısı kararlı değildir.
:::

::: exercise exr:sst-pendulum-connection {level=2}
$\varepsilon \ge 0$ için $x' = y$, $y' = -\sin x - \varepsilon y$ olsun ve $E(x, y) = \frac12 y^2 - \cos x$ olsun.

1. $\varepsilon = 0$ için $-\pi < x < \pi$ aralığında $y = \pm 2\cos(x/2)$ eğrilerinin değişmez olduğunu ve $(-\pi, 0)$ ile $(\pi, 0)$ eyerleri arasındaki eyer bağlantıları olduğunu gösterin.
2. $\varepsilon > 0$ için $\frac{d}{dt} E = -\varepsilon y^2$ olduğunu ve $(-\pi, 0)$'dan $(\pi, 0)$'a ya da geri yönde hiçbir yörünge bulunmadığını gösterin.
3. Sönümsüz sarkaç, $[-\pi, \pi] \times [-2, 2]$ kümesini içeren bir bölgede yapısal kararlı mıdır?
:::

::: exercise exr:sst-doubling-first-order {level=2}
Küçük $\varepsilon$ için $F_\varepsilon(x) = 2x + \varepsilon \sin 2\pi x$ olsun ve $H_\varepsilon = I + u_\varepsilon$, @thm:sst-expanding teoremindeki eşleniklik olsun.

1. $u_\varepsilon = \varepsilon u_1 + O(\varepsilon^2)$ yazın ve @eq:sst-expanding-equation denkleminden $2u_1(x) - u_1(2x) = \sin 2\pi x$ olduğunu gösterin.
2. Bu denklemi $u_1(x) = \sum_{k \ge 0} 2^{-k-1} \sin(2^{k+1} \pi x)$ serisiyle çözün ve serinin düzgün yakınsadığını gösterin.
3. $u_1$'in maksimumu yaklaşık $0.665$'tir. $0.12 \cdot 0.665$ değerini, @fig:sst-expanding içindeki $h(x) - x$ fonksiyonunun maksimumu olan $0.0635$ ile karşılaştırın ve farkı açıklayın.
:::

::: exercise exr:sst-gradient-torus {level=2}
Simit üzerinde $V(x, y) = \cos 2\pi x + \cos 4\pi y$ olsun.

1. $V$'nin sekiz kritik noktasını bulun ve bunları maksimum, minimum ve eyer olarak sınıflandırın.
2. Gradyan akışının eyerlerinin kararlı ve kararsız manifoldlarını bulun.
3. Gradyan akışının bir Morse-Smale sistemi olduğunu gösterin.
:::

::: exercise exr:sst-persistence-family {level=2}
@ex:sst-fold-family örneğindeki $f_\mu(x) = x + 0.2(\mu + x - x^3)$ ailesi için:

1. @eq:sst-branch denkleminden $p'(\mu) = 1/(3p^2 - 1)$ eşitliğini türetin ve bunu $\mu = p^3 - p$ eşitliğinin türevini alarak da bulun.
2. $\mu = 0$ için $p = 1$ sabit noktasında $L = (f'(1) - 1)^{-1}$ olur. @eq:sst-move eşitsizliğini kullanarak bu noktanın $\mu = 0.01$ için ne kadar kaydığına bir üst sınır bulun ve $p'(0) \cdot 0.01$ ile karşılaştırın.
3. $f_\mu$'nün bir $p$ sabit noktasının ancak ve ancak $1/\sqrt3 < |p| < \sqrt{11/3}$ ise çeken olduğunu gösterin.
:::

::: exercise exr:sst-periodic-persistence {level=3}
$f$, $\mathbb{R}^n$'nin açık bir $U$ alt kümesinin $C^1$ bir dönüşümü olsun ve asal periyodu $k$ olan hiperbolik bir periyodik $p$ noktası bulunsun.

1. $K \subseteq U$ kompakt olsun ve $j < k$ için $f^j(K) \subseteq U$ olsun. Her $\eta > 0$ için öyle bir $\varepsilon > 0$ bulunduğunu gösterin ki, $K \cup f(K) \cup \cdots \cup f^{k-1}(K)$ kümesinin bir komşuluğunda $d_1(f, g) < \varepsilon$ olması, $K$ üzerinde $d_1(f^k, g^k) < \eta$ olmasını gerektirsin. Zincir kuralını ve $Df$'nin kompakt kümelerde düzgün sürekliliğini kullanın.
2. $p$'nin yörüngesi yakınında $f$'ye $C^1$ anlamında yeterince yakın her $g$ için $p$ yakınında asal periyodu $k$ olan hiperbolik bir periyodik nokta bulunduğunu çıkarın.
:::

::: exercise exr:sst-homoclinic-dense {level=3}
Kedi dönüşümü için her $m \in \mathbb{Z}^2$ vektörünü $m = a(m) e_u + b(m) e_s$ biçiminde yazın.

1. Kararsız doğrunun $a(m) e_u$ noktasının, $\mathbb{Z}^2$ modülünde $0$'dan geçen kararlı doğrunun da bir noktası olduğunu gösterin. Dolayısıyla bu nokta, $T^2$ içinde $0$ olmadıkça, $0$'ın homoklinik noktasıdır.
2. $a(m) = \alpha m_1 + \beta m_2$ olduğunu ve $\alpha/\beta$ oranının irrasyonel olduğunu gösterin; $a(m)$ sayılarının $\mathbb{R}$ içinde yoğun olduğunu çıkarın.
3. @prop:sst-cat-dense-lines önermesini kullanarak $0$'ın homoklinik noktalarının $T^2$ içinde yoğun olduğunu gösterin.
:::

::: exercise exr:sst-expanding-reversing {level=3}
$f$, çemberin $f' < -1$ koşulunu sağlayan ve derecesi $d \le -2$ olan $C^1$ bir dönüşümü olsun.

1. @thm:sst-expanding teoreminin ispatındaki $S$ operatörünün hâlâ bir büzülme olduğunu gösterin.
2. Her $n$ için $H_n = F^n/d^n$ fonksiyonunun artan olduğunu gösterin ve $f$'nin $E_d$'ye eşlenik olduğunun ispatını tamamlayın.
3. $d = -2$ ve $F(0) = 0$ için, @eq:sst-coding eşitliğinde $[0, c)$ ve $[c, 1)$ aralıklarının rolünü oynayan iki yayı bulun.
:::

::: exercise exr:sst-upright-torus {level=3}
Bir simidi dik durdurun. $(\theta, \varphi)$ açılarının simidi üzerinde $V(\theta, \varphi) = (R + r\cos\varphi) \sin\theta$, $R > r > 0$ yüksekliğini alın. Bu koordinatlarda $\theta' = -\partial_\theta V$, $\varphi' = -\partial_\varphi V$ gradyan akışını düşünün.

1. $V$'nin dört kritik noktasını, değerlerini ve türlerini bulun.
2. $\varphi = \pi$ çemberinin değişmez olduğunu ve iki eyerden ve iki eyer bağlantısından oluştuğunu gösterin.
3. Küçük $\delta \ne 0$ için $V_\delta = V + \delta \sin\varphi$ olsun; bu, hafifçe eğilmiş bir yüksekliktir. $V_\delta$'nın hâlâ dejenere olmayan dört kritik noktası olduğunu gösterin ve madde 2'deki argümanın neden artık uygulanamadığını açıklayın.
:::

::: exercise exr:sst-anosov {level=4 source=anosov1967}
Anosov'un monografisi [@anosov1967], bugün onun adıyla anılan sistemlerin yapısal kararlılığını ispatlar.

1. Anosov'un bir difeomorfizma ve bir akış için U-sistemi tanımını yazın ve kedi dönüşümünün bir U-sistemi olduğunu kontrol edin.
2. Onun geodezik akışlar üzerindeki teoremini bulun. Eğrilik için hangi koşulu ister ve bu koşul neden bir U-sistemi verir?
3. Onun yapısal kararlılık ispatını @thm:sst-cat-map teoreminin ispatıyla karşılaştırın. Yükseltmenin periyodikliğinin yerini hangi adım alır?
:::

::: exercise exr:sst-peixoto-paper {level=4 source=peixoto1962}
Peixoto'nun makalesi [@peixoto1962], @thm:sst-peixoto olarak verilen teoremi ispatlar.

1. Onun ana teoremini yazın. Tekil noktalar, kapalı yörüngeler ve ayırıcı eğriler üzerine hangi koşulları koyar?
2. Vektör alanları uzayında hangi topolojiyi kullanır ve bu topoloji $C^1$ uzaklığıyla nasıl karşılaştırılır?
3. Peixoto yoğunluğu alanın küçük değişimleriyle ispatlar. Bir eyer bağlantısını ortadan kaldıran değişimi anlatın ve @prop:sst-saddle-connection önermesiyle karşılaştırın.
:::

::: exercise exr:sst-compute-periods {level=2 compute=true}
Aşağıdakiler için `torus` paketini ya da @alg:sst-cat-period algoritması için yazdığınız kendi programınızı kullanın.

1. $2 \le N \le 200$ için $N \times N$ ızgarası üzerinde kedi dönüşümünün periyodunu hesaplayın. $N \ge 3$ için periyodun Pisano periyodu $\pi(N)$'nin yarısına eşit olduğunu kontrol edin; en büyük periyodu ve bunun oluştuğu $N$ değerini bulun.
2. Cassini özdeşliği $F_{m+1}F_{m-1} - F_m^2 = (-1)^m$ eşitliğinden, $F_m$ modülünde $F_{m-1}^2 \equiv (-1)^m$ olduğunu gösterin. $F_m$ modülünde $M^m \equiv F_{m-1} I$ olduğunu ve $F_m \times F_m$ ızgarası üzerindeki periyodun $m$ çift ise $m$'yi, $m$ tek ise $2m$'yi böldüğünü çıkarın.
3. $N = 55$, $89$, $144$, $233$ ve $377$ için periyotları hesaplayın ve madde 2 ile karşılaştırın.
:::

::: exercise exr:sst-lean {level=2 lean=true}
Lean'de kedi matrisini `Matrix (Fin 2) (Fin 2) ℤ` tipinde `!![2, 1; 1, 1]` olarak tanımlayın. Determinantının $1$ olduğunu `Matrix.det_fin_two_of` ile, karesinin `!![5, 3; 3, 2]` olduğunu `Matrix.mul_fin_two` ile ve $\det(A^2 - I) = -5$ olduğunu ispatlayın.
:::
