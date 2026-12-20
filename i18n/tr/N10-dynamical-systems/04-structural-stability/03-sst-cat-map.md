---
title: Kedi dönüşümü
source: content/N10-dynamical-systems/04-structural-stability/03-sst-cat-map.md
source_hash: "aa767845"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:sst-persistence kısmındaki dönüşümlerin sonlu sayıda periyodik noktası vardır ve kararlılıkları bu noktalar hakkında bir ifadedir. Sonsuz sayıda periyodik noktası olan ve bu noktaların hepsi hiperbolik olup yoğun bir küme oluşturan bir dönüşüm de kararlı olabilir. İlk örnek, simidin doğrusal bir dönüşümüdür: her noktada bir yönde uzatır, başka bir yönde kısaltır. Arnold ve Avez onun etkisini bir kedi resmi üzerinde çizdiler ve dönüşüm o zamandan beri kedi dönüşümü diye anılır.

## Simidin doğrusal bir dönüşümü

$T^2 = \mathbb{R}^2/\mathbb{Z}^2$ simidi, karşılıklı kenarları yapıştırılmış birim karedir (@fig:spq-torus). Elemanları tam sayı olan bir $A$ matrisi $\mathbb{Z}^2$'yi kendi içine gönderir, yani $m \in \mathbb{Z}^2$ için $A(x + m) = Ax + Am$ ve $Am \in \mathbb{Z}^2$ olur. Böylece $A$, simit üzerinde bir dönüşüm tanımlar.

::: definition def:sst-cat-map (Hiperbolik tor otomorfizması)
$A$, $\det A = \pm 1$ olan ve modülü $1$ olan özdeğeri bulunmayan $2 \times 2$ tam sayı matrisi olsun. $f_A \colon T^2 \to T^2$, $f_A(x + \mathbb{Z}^2) = Ax + \mathbb{Z}^2$ dönüşümüne **hiperbolik tor otomorfizması** (hyperbolic toral automorphism) denir. Şu $A$ için $f_A$ dönüşümüne **kedi dönüşümü** (cat map) denir:
$$ A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} , \qquad A^{-1} = \begin{pmatrix} 1 & -1 \\ -1 & 2 \end{pmatrix} . $$ {#eq:sst-cat-matrix}
:::

$\det A = \pm 1$ olduğundan $A^{-1}$ matrisinin elemanları da tam sayıdır, bu yüzden $f_A$, simidin bir difeomorfizmasıdır ve tersi $f_{A^{-1}}$'dir. Yükseltmesi $A$ doğrusal dönüşümüdür ve her noktadaki türevi $A$'dır. Kedi dönüşümü için iz $3$, determinant $1$'dir, dolayısıyla özdeğerler şunlardır:
$$ \lambda = \frac{3 + \sqrt5}{2} = 2.618 , \qquad \lambda^{-1} = \frac{3 - \sqrt5}{2} = 0.382 , $$
özvektörler de $s = (\sqrt5 - 1)/2 = 0.618$ olmak üzere $e_u = (1, s)$ ve $e_s = (1, -1/s)$'dir. Yani her nokta, türevin $e_u$'yu $\lambda$ kadar genişletmesi ve $e_s$'yi $\lambda^{-1}$ kadar daraltması anlamında hiperboliktir. @fig:sst-cat-map içindeki resim, $A$'nın kare üzerinde nasıl etki ettiğini gösterir: $A$, kareyi bir kayma ile alanı $1$ olan bir paralelkenara dönüştürür, yapıştırma da bu paralelkenarı parçalara ayırıp yerine koyar.

::: figure fig:sst-cat-map {fig=n10-sst-cat-map panels=2 width=1.0}
Kedi dönüşümü. (a) Birim kare (gri) ve $A$ altındaki görüntüsü, köşeleri $(0, 0)$, $(2, 1)$, $(3, 2)$ ve $(1, 1)$ olan paralelkenar. (b) $x = 1$, $x = 2$ ve $y = 1$ doğruları paralelkenarı dört parçaya keser. Bu parçalar tam sayı vektörleriyle geri kaydırılınca kareyi yeniden döşer. Bu, $T^2$ üzerinde $f_A$'dır.
:::

## Periyodik noktalar

$f_A$'nın bir periyodik noktası, $\mathbb{Z}^2$ modülünde $A^k x \equiv x$ denkleminin bir çözümüdür. Çözümleri saymak kafesler hakkında bir sorudur.

::: lemma lem:sst-lattice-count (Determinantla sayma)
$B$, $\det B \ne 0$ olan $2 \times 2$ tam sayı matrisi olsun. $Bx \in \mathbb{Z}^2$ koşulunu sağlayan $x \in T^2$ noktalarının sayısı $|\det B|$'dir.
:::

::: proof
$x \mapsto Bx$ dönüşümü, $x \in \mathbb{R}^2$ çözümlerinin kümesinden $\mathbb{Z}^2$'ye bire bir örten bir dönüşümdür ve $\mathbb{Z}^2$'yi $B\mathbb{Z}^2$ üzerine gönderir. Böylece $T^2$ içindeki çözümler, $B\mathbb{Z}^2$'nin $\mathbb{Z}^2$ içindeki yan kümelerine karşılık gelir. $U$ determinantı $\pm 1$ olan bir tam sayı matrisi olmak üzere $B$ yerine $BU$ almak, ne $B\mathbb{Z}^2 = BU\mathbb{Z}^2$ kümesini ne de $|\det B|$ değerini değiştirir. “İki sütunun yerini değiştirmek”, “bir sütunun işaretini değiştirmek” ve “bir sütunun bir tam sayı katını öbür sütuna eklemek” sütun işlemleri bu türdendir. İlk satıra uygulanan Öklid algoritmasıyla bu işlemler $B$'yi şu biçime getirir:
$$ \begin{pmatrix} a & 0 \\ c & d \end{pmatrix} , \qquad a, d > 0 . $$
Şimdi her $(i, j) \in \mathbb{Z}^2$, $0 \le i' < a$ ve $0 \le j' < d$ koşullarını sağlayan tek bir $(i', j')$ noktasından, $B\mathbb{Z}^2$'nin bir $k(a, c) + l(0, d)$ elemanı kadar farklıdır. Önce $k$ değeri $0 \le i - ka < a$ ile, sonra $l$ değeri $0 \le j - kc - ld < d$ ile belirlenir. Dolayısıyla $ad = |\det B|$ tane yan küme vardır.
:::

::: proposition prop:sst-cat-periodic (Kedi dönüşümünün periyodik noktaları)
Kedi dönüşümünün periyodik noktaları, $T^2$ içinde koordinatları rasyonel olan noktalardır, dolayısıyla yoğundur. $f_A^k$'nın sabit noktalarının sayısı şudur:
$$ |\det(A^k - I)| = \lambda^k + \lambda^{-k} - 2 , $$ {#eq:sst-cat-count}
bu sayı $k = 1, \ldots, 5$ için $1, 5, 16, 45, 121$'dir. Her periyodik nokta hiperboliktir.
:::

::: proof
$x = (a/N, b/N)$ olsun; burada $a, b$ tam sayı ve $N \ge 1$'dir. $T^2$'nin $(i/N, j/N)$ noktalarından oluşan sonlu $G_N$ kümesi, $f_A$ ve $f_A^{-1}$ tarafından kendi içine gönderilir, yani $f_A$ onu permüte eder. Bire bir örten bir dönüşümün permüte ettiği sonlu kümenin her noktası periyodiktir. Tersine, $f_A^k(x) = x$ ise bir $m \in \mathbb{Z}^2$ için $(A^k - I)x = m$ olur. $A^k$'nın $\lambda^k$ ve $\lambda^{-k}$ özdeğerleri $1$'den farklıdır, dolayısıyla $A^k - I$ tersinir bir tam sayı matrisidir ve $x = (A^k - I)^{-1} m$ noktasının koordinatları Cramer kuralıyla rasyoneldir.

@lem:sst-lattice-count, $B = A^k - I$ ile uygulanırsa $f_A^k$'nın sabit noktalarının sayısı $|\det(A^k - I)| = |(\lambda^k - 1)(\lambda^{-k} - 1)| = \lambda^k + \lambda^{-k} - 2$ olur. $A^k$'nın izi $t_k = \lambda^k + \lambda^{-k}$, $t_0 = 2$, $t_1 = 3$ ve $t_{k+1} = 3t_k - t_{k-1}$ eşitliklerini sağlar, çünkü $\lambda$ ve $\lambda^{-1}$ sayıları $z^2 = 3z - 1$ denkleminin kökleridir. Bundan $t_k = 3, 7, 18, 47, 123$ bulunur. $f_A^k$'nın türevi hiperbolik olan $A^k$ matrisidir.
:::

$k = 1$ için tek sabit nokta $0$'dır. $k = 2$ için asal periyodu $2$ olan dört nokta iki yörünge oluşturur (@exr:sst-cat-period-two). Sayı $\lambda^k$ gibi büyür. Dolayısıyla $f_A$'nın büyük periyotlu periyodik noktalarının sayısı üstel olarak büyür; @thm:sst-interval teoremindeki dönüşümlerde durum bunun tersidir.

$G_N$ ızgarası simidin sonlu bir resmidir. $N \times N$ piksellik sayısal bir görüntü $f_A$ ile hareket ettirilince karışır ve $f_A$'nın $G_N$ üzerindeki periyodundan, yani $N$ modülünde $A^k \equiv I$ olan en küçük $k$ değerinden sonra geri döner. $A$ matrisi, $M = \left(\begin{smallmatrix} 1 & 1 \\ 1 & 0 \end{smallmatrix}\right)$ matrisinin karesidir ve $M$'nin kuvvetleri şunlardır:
$$ M^k = \begin{pmatrix} F_{k+1} & F_k \\ F_k & F_{k-1} \end{pmatrix} $$
Burada $F_0 = 0$, $F_1 = 1$, $F_{k+1} = F_k + F_{k-1}$ Fibonacci sayılarıdır. Dolayısıyla $N$ modülünde $M^k \equiv I$ olur ancak ve ancak $F_k \equiv 0$ ve $F_{k+1} \equiv 1$ ise; $M$'nin $N$ modülündeki mertebesi de Fibonacci sayılarının $N$ modülündeki periyodu $\pi(N)$, yani Pisano periyodudur. $A = M^2$'nin mertebesi, $\pi(N)$ çiftse $\pi(N)/2$, değilse $\pi(N)$'dir. @alg:sst-cat-period algoritması ızgaradaki yörüngeleri izler; sonuç @fig:sst-cat-periods içindeki resimde çizilmiştir.

::: algorithm alg:sst-cat-period (Kedi dönüşümünün bir ızgaradaki periyodu)
1. girdi: $N \ge 1$
2. $\{0, \ldots, N - 1\}^2$ kümesinin henüz görülmemiş her $(i, j)$ noktası için: $(i, j) \mapsto (2i + j, \, i + j) \bmod N$ altındaki yörüngesini geri dönene kadar izleyin, noktalarını görülmüş diye işaretleyin ve uzunluğu olan $k$'yi kaydedin
3. kaydedilen uzunlukların en küçük ortak katını ve her uzunluktaki yörünge sayısını döndürün
:::

```go file=examples/N10/torus/torus.go region=period
seen := make([]bool, n*n)
lengths := map[int]int{}
period := 1
for s := 0; s < n*n; s++ {
    if seen[s] {
        continue
    }
    i, j, k := s/n, s%n, 0
    for {
        seen[i*n+j] = true
        i, j = Cat(i, j, n)
        k++
        if i*n+j == s {
            break
        }
    }
    lengths[k]++
    period = period / gcd(period, k) * k
}
```

`torus` paketi $A$'nın $N$ modülündeki mertebesini ve Pisano periyodunu da hesaplar; testleri, $3 \le N \le 120$ için bu üç değerin aynı olduğunu kontrol eder. $5 \times 5$ noktalık ızgarada $0$ sabit noktası bir yörüngedir, diğer $24$ nokta uzunluğu $2$ olan iki yörünge ve uzunluğu $10$ olan iki yörünge oluşturur, yani periyot $10$'dur. $101 \times 101$ piksellik bir resim $25$ adımda geri döner, $100 \times 100$ piksellik bir resim ise ancak $150$ adımdan sonra geri döner.

::: figure fig:sst-cat-periods {fig=n10-sst-cat-periods width=0.7}
Kedi dönüşümünün $N \times N$ noktalık ızgaradaki periyodu, @alg:sst-cat-period algoritmasıyla $N = 2, \ldots, 120$ için hesaplanmış ve $3N$ doğrusuyla (kesik çizgi) birlikte çizilmiştir. Periyot hiçbir zaman $3N$'yi aşmaz ve yalnızca $N = 10$ ve $N = 50$ için $3N$'ye eşittir. Çok daha küçük olabilir: $N = 101$ için $25$, $N = 144$ için $12$.
:::

## Yoğun kararlı ve kararsız doğrular

$0$'dan geçen ve $e_u$ yönünde olan doğru, $A$ tarafından kendi üzerine gönderilir ve $A$ onu $\lambda$ kadar uzatır. Simitteki görüntüsü, $f_A$ altındaki geri yörüngeleri $0$'a yaklaşan noktalardan oluşur, dolayısıyla $0$ sabit noktasının kararsız kümesi içindedir. Benzer biçimde $e_s$ yönündeki doğrunun görüntüsü kararlı kümenin içindedir. Bu doğruların eğimleri irrasyoneldir ve simit üzerinde kapanmadan dolanırlar (@fig:sst-cat-lines).

::: proposition prop:sst-cat-dense-lines (Doğrular yoğundur)
$\{ t e_u : t \ge 0 \}$ ve $\{ t e_s : t \ge 0 \}$ doğrularının $T^2$ içindeki görüntüleri $T^2$ içinde yoğundur.
:::

::: proof
Eğimi irrasyonel $s = (\sqrt5 - 1)/2$ sayısı olan kararsız doğruyu alın. $(a, b) \in [0, 1)^2$ ve $\varepsilon > 0$ olsun. Her $n \ge 0$ tam sayısı için doğru $(a + n)e_u = (a + n, \, (a + n)s)$ noktasını içerir; bu nokta $T^2$ içinde $(a, \, as + ns)$'dir. $ns$ sayılarının mod $1$ değerleri, $R_s$ dönmesi altında $0$'ın yörüngesini oluşturur ve bu yörünge @thm:orb-irrational-rotation gereğince çemberde yoğundur. Dolayısıyla $as + ns$ değerinin mod $1$ olarak $b$'ye $\varepsilon$'dan yakın olduğu bir $n$ vardır ve doğru $(a, b)$ noktasına $\varepsilon$'dan yakın geçer. Kararlı doğrunun eğimi $-1/s = -(1 + s)$ de irrasyoneldir ve aynı ispat geçerlidir.
:::

::: figure fig:sst-cat-lines {fig=n10-sst-cat-lines panels=2 width=1.0}
Kedi dönüşümünün $0$'dan geçen $t e_u$ kararsız doğrusu (vurgulu) ve $t e_s$ kararlı doğrusu (kesik çizgi), simit üzerine sarılmış olarak. (a) $0 \le t \le 3$ için birkaç parça; karenin bazı noktaları kararsız parçadan $0.2$'den uzaktadır. (b) $0 \le t \le 30$ için karenin $20 \times 20$ ızgarasının her noktası kararsız parçaya $0.03$'ten yakındır. Kararlı doğru (a)'da $0 \le t \le 1.2$, (b)'de $0 \le t \le 6$ için çizilmiştir.
:::

$0$'ın kararlı ve kararsız kümeleri yoğun bir nokta kümesinde birbirini keser (@exr:sst-homoclinic-dense). $0$'dan farklı her kesişim, Bölüm 3 anlamında $0$'ın bir homoklinik noktasıdır ve $e_u$ ile $e_s$ paralel olmadığı için kesişimler transversaldir.

## Yapısal kararlılık

Bölüm 2'deki Hartman-Grobman teoreminin ispatı, $\mathbb{R}^n$'nin hiperbolik bir $A$ doğrusal dönüşümünü, $F$ sınırlı ve Lipschitz sabiti küçük olmak üzere $A + F$ pertürbasyonuyla karşılaştırmıştı. $f_A$'ya yakın bir simit dönüşümünün yükseltmesi tam da bu biçimdedir ve bu $F$ periyodiktir. Aynı büzülme eşlenikliği kurar ve o da periyodiktir.

::: theorem thm:sst-cat-map (Kedi dönüşümü yapısal kararlıdır)
Her hiperbolik tor otomorfizması $f_A$ yapısal kararlıdır. Daha açık söylersek, şu özelliği taşıyan bir $\varepsilon > 0$ vardır: $T^2$'nin $d_1(f_A, g) < \varepsilon$ koşulunu sağlayan her $C^1$ difeomorfizması $g$, $T^2$'nin $h \circ g = f_A \circ h$ eşitliğini sağlayan bir $h$ homeomorfizmasıyla $f_A$'ya eşleniktir. $h$ eşlenikliğinin yükseltmesi, $u$ sınırlı ve periyodik olmak üzere $I + u$ biçimindedir.
:::

::: proof
$A$ için @thm:hgr-adapted-norm teoremindeki uyarlanmış normu kullanın ve $\delta_0$, @lem:hgr-unique lemmasındaki sabit olsun. $\mathbb{R}^2$ üzerindeki bütün normlar denk olduğundan öyle bir $\varepsilon > 0$ vardır ki Öklid normunda $\sup \lVert D\Phi \rVert < \varepsilon$ olan her $\Phi$ dönüşümünün uyarlanmış normdaki Lipschitz sabiti en çok $\delta_0$ olur. $g$, $d_1(f_A, g) < \varepsilon$ olan bir difeomorfizma olsun. Onun $G = A + \Phi$ biçiminde bir yükseltmesi vardır; burada $\Phi$ periyodiktir, yani $m \in \mathbb{Z}^2$ için $\Phi(x + m) = \Phi(x)$. Dolayısıyla $\Phi$ sınırlıdır ve Lipschitz sabiti en çok $\delta_0$'dır.

$P \subseteq C_b$, $C_b$ içindeki periyodik dönüşümlerin kümesi olsun; bu kapalı bir alt uzaydır. @lem:hgr-unique lemmasını $f = G$ ve $g = A$ için, pertürbasyonlar $\Phi$ ve $0$ olmak üzere uygulayın. Lemmanın @eq:hgr-operator ile verilen $T$ operatörü $P$'yi $P$ içine gönderir. Gerçekten, $u \in P$ ise $\Phi(x) - 0$ periyodiktir ve $G(x + m) = G(x) + Am$ eşitliğinden $G^{-1}(y + m) = G^{-1}(y) + A^{-1}m$ elde edilir; burada $A^{-1}m \in \mathbb{Z}^2$. Dolayısıyla $u \circ G$, $u \circ G^{-1}$ ve $\Phi \circ G^{-1}$ periyodiktir. $T$ büzülmesinin sabit noktası, $T^k(0) \in P$ yinelemelerinin limitidir, bu yüzden $P$ içindedir. Böylece $u$ periyodik olmak üzere $H = I + u$, $H \circ G = A \circ H$ eşitliğini sağlar. $H(x + m) = H(x) + m$ olduğundan $H$, $T^2$'nin $h \circ g = f_A \circ h$ eşitliğini sağlayan sürekli bir $h$ dönüşümü tanımlar.

Aynı biçimde, $f = A$ ve $g = G$ için @lem:hgr-unique, $v$ periyodik olmak üzere $K \circ A = G \circ K$ eşitliğini sağlayan bir $K = I + v$ verir. $H \circ K = I + v + u \circ K$ bileşkesi, $I$ artı sınırlı bir dönüşümdür ve $H \circ K \circ A = H \circ G \circ K = A \circ H \circ K$ olur. Birim dönüşüm de bu denklemi sağlar. Dolayısıyla, iki pertürbasyon da $0$ iken @lem:hgr-unique lemmasındaki teklikten $H \circ K = I$ bulunur. Aynı şekilde $K \circ H \circ G = K \circ A \circ H = G \circ K \circ H$ olur ve iki pertürbasyon da $\Phi$ iken teklik $K \circ H = I$ verir. Böylece $h$, $T^2$'nin, tersi $K$ tarafından tanımlanan bir homeomorfizmasıdır.
:::

Eşleniklik birim dönüşüme yakındır: $\kappa < 1$ büzülme sabiti olmak üzere $\lVert u \rVert_\infty \le \lVert T(0) \rVert_\infty / (1 - \kappa)$ olur ve $T(0)$ yalnızca $\Phi$'den kurulur, dolayısıyla $g \to f_A$ iken $u \to 0$. İspatta kedi dönüşümü hakkında, $A$'nın hiperbolikliğinden ve $A$ ile $A^{-1}$ matrislerinin elemanlarının tam sayı olmasından başka hiçbir şey kullanılmadı.

Birim dönüşüme yakın bir eşleniklik tektir; bunun nedeni ayrıca ele almaya değer. Simidin farklı noktaları, kedi dönüşümü tarafından ileri ya da geri zamanda birbirinden uzaklaştırılır.

::: definition def:sst-expansive (Ekspansif dönüşüm)
Kompakt bir $X$ metrik uzayının bir $f$ homeomorfizması için, $X$'in $x \ne y$ olan her iki noktası için $d(f^n(x), f^n(y)) > c$ koşulunu sağlayan bir $n \in \mathbb{Z}$ bulunacak biçimde bir $c > 0$ varsa $f$'ye **ekspansif dönüşüm** (expansive map) denir. $c$ sayısı $f$'nin bir ekspansiflik sabitidir.
:::

::: proposition prop:sst-expansive (Kedi dönüşümü ekspansiftir)
$\tilde x$ ve $\tilde y$ herhangi birer yükseltme ve $|\cdot|$ Öklid normu olmak üzere $T^2$ üzerinde $d(x, y) = \min_{m \in \mathbb{Z}^2} |\tilde x - \tilde y - m|$ uzaklığı alınırsa, kedi dönüşümü $c = \frac14$ sabitiyle ekspansiftir.
:::

::: proof
Her $n \in \mathbb{Z}$ için $d(f_A^n(x), f_A^n(y)) \le \frac14$ olsun. Her $n$ için $f_A^n(x) - f_A^n(y)$'yi temsil eden ve $|v_n| \le \frac14$ olan bir $v_n \in \mathbb{R}^2$ vektörü vardır. $Av_n$, $f_A^{n+1}(x) - f_A^{n+1}(y)$'yi temsil ettiğinden $Av_n - v_{n+1}$ vektörü $\mathbb{Z}^2$ içindedir. $A$ matrisi simetriktir, dolayısıyla Öklid normu $\lambda$'dır ve $|Av_n - v_{n+1}| \le \frac{\lambda}{4} + \frac14 = 0.905 < 1$ olur. Normu $1$'den küçük tek tam sayı vektörü $0$'dır, bu yüzden her $n$ için $v_{n+1} = Av_n$ ve $v_n = A^n v_0$ olur. $v_0 = a e_u + b e_s$ yazın. O zaman $A^n v_0 = a \lambda^n e_u + b \lambda^{-n} e_s$ vektörü $n \to \infty$ iken yalnızca $a = 0$ ise, $n \to -\infty$ iken de yalnızca $b = 0$ ise sınırlı kalır. Dolayısıyla $v_0 = 0$ ve $x = y$ olur.
:::

Şimdi $h_1$ ve $h_2$ ikisi de $h_i \circ g = f_A \circ h_i$ eşitliğini sağlasın ve her $z$ için $d(h_1(z), h_2(z)) \le \frac14$ olsun. Her $z$ ve her $n \in \mathbb{Z}$ için $f_A^n(h_i(z)) = h_i(g^n(z))$ olur. Böylece $h_1(z)$ ve $h_2(z)$ noktalarının yörüngeleri birbirinden en çok $\frac14$ uzakta kalır ve @prop:sst-expansive gereğince $h_1(z) = h_2(z)$ olur.

::: check chk:sst-cat-map
1. Kedi dönüşümü için $f_A(0.3, 0.9)$ ve $f_A^{-1}(0.3, 0.9)$ değerlerini hesaplayın.
2. $A^3$'ten $\det(A^3 - I)$ değerini bulun ve @eq:sst-cat-count eşitliğini $k = 3$ için kontrol edin.
3. $\left(\begin{smallmatrix} 1 & 1 \\ 0 & 1 \end{smallmatrix}\right)$ ile verilen simit dönüşümü bir hiperbolik tor otomorfizması mıdır? Hangi noktaları periyodiktir?
:::
