---
title: "Çözüm olmadığında"
source: content/N9-partial-differential-equations/04-green-poisson/07-pgn-irregular.md
source_hash: "52c191ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek bir nokta

Düzenli olmayan bir sınır noktası bulunan en basit küme, merkezi çıkarılmış bir yuvardır.

::: example ex:pgn-punctured-ball (Delinmiş yuvar)
$U = \{ x \in \mathbb{R}^3 : 0 < |x| < 1 \}$ olsun. Sınırı, birim küre ile $0$ noktasının birleşimidir. Küre üzerinde $g = 0$ ve $g(0) = 1$ olsun. Bu $g$, $\partial U$ üzerinde süreklidir, çünkü $0$, $\partial U$'nun yalıtılmış bir noktasıdır. Perron çözümünü hesaplıyoruz. $0$ sabiti $S_g$'ye aittir, dolayısıyla $u_g \ge 0$'dır.

$v \in S_g$ ve $\varepsilon > 0$ olsun. $q(x) = \varepsilon \big( \frac{1}{|x|} - 1 \big)$ fonksiyonu $U$ üzerinde harmoniktir ve küre üzerinde $0$'dır. $s \le \frac{\varepsilon}{1 + \varepsilon}$ ile $|x| = s$ için en az $1$'dir. $v \le 1$ olduğundan $s < |x| < 1$ kabuğu üzerindeki karşılaştırma orada $v \le q$ verir. Bu, bütün küçük $s$'ler için geçerlidir, dolayısıyla $U$ üzerinde $v \le q$'dur. $\varepsilon \to 0$ olsun. O zaman $v \le 0$'dır.

Demek ki $u_g = 0$'dır ve $u_g(x)$, $g(0) = 1$'e yakınsamaz. $0$ noktası düzenli değildir. @thm:pgn-perron gereğince bu $g$ için Dirichlet probleminin çözümü yoktur.
:::

Fiziksel olarak, tek bir nokta $1$ sıcaklığında tutulup yuvar onunla ısıtılamaz. Küçücük sıcak bir yuvarın verdiği ısı, yarıçapıyla birlikte $0$'a yakınsar. Aynı ispat, $\frac{1}{|x|}$ yerine $\Phi$ ile her $n \ge 2$ boyutunda işler; $n = 2$'yi @exr:pgn-punctured-disc ele alır.

## İnce bir diken

Bir küme, içine doğru uzanan ince bir iğnenin ucunda da düzensiz olabilir. Lebesgue uzayda böyle bir bölge buldu [@lebesgue1912].

::: example ex:pgn-spine (Lebesgue dikeni)
$\mathbb{R}^3$'te $0$'dan $e_1$'e giden doğru parçasına, $0$ noktasında $0$ olan bir yoğunlukla yük koyun:
$$ w(x) = \int_0^1 \frac{t \, dt}{|x - t e_1|} . $$ {#eq:pgn-spine}
Bu fonksiyon doğru parçasının dışında harmonik ve pozitiftir. $0 < t < 1$ olan $t e_1$ noktalarında $\infty$'a ıraksar, çünkü yoğunluk orada pozitiftir. Öbür yanda, $s > 0$ ile $x = -s e_1$'de değer $\int_0^1 \frac{t}{t + s} \, dt < 1$'dir ve $s \to 0$ iken $1$'e yakınsar. Sonsuz değerler ile $1$ değeri $0$'da buluşur ve aralarındaki bütün değerler $0$'ın yakınında ortaya çıkar.

$U$, doğru parçası üzerinde olmayan ve $w(x) < 2$ olan, $|x| < \frac12$ koşulunu sağlayan $x$'lerin kümesi olsun. Yuvardan, ucu $0$'da olan kapalı bir diken çıkarmış olduk (@fig:pgn-spine). $x_1 > 0$ yüksekliğinde dikenin yarıçapı yaklaşık $2\sqrt{x_1(1 - x_1)} \, e^{-(1 + 2x_1)/(2x_1)}$'dir. $x_1 = 0.3$ için bu $0.064$, $x_1 = 0.1$ için $0.0015$'tir.

$0$'ın dışında $\partial U$ üzerinde $g = w$ ve $g(0) = 2$ olsun. Dikenin yüzeyi üzerinde $w = 2$'dir, dolayısıyla $g$ süreklidir. $u$'nun, $U$ ve $g$ için Dirichlet problemini çözdüğünü varsayalım. O zaman $u - w$, $U$ üzerinde harmonik ve sınırlıdır ve $0$ dışındaki bütün sınır noktalarında $0$'a yakınsar. $\varepsilon > 0$ için $\pm(u - w) - \frac{\varepsilon}{|x|}$ fonksiyonlarının bu noktalardaki limitleri en çok $0$'dır ve bu fonksiyonlar $0$'da $-\infty$'a ıraksar. Maksimum ilkesi bunların en çok $0$ olduğunu gösterir. $\varepsilon \to 0$ olsun. O zaman $u = w$'dir. Ama negatif eksen üzerinde $w \to 1$ olur ve $g(0) = 2$'dir. Demek ki çözüm yoktur.
:::

::: figure fig:pgn-spine {fig=n9-pgn-spine width=0.75}
$w \ge 2$ dikeni çıkarılmış, $\frac12$ yarıçaplı yuvarın ekseninden geçen bir kesit. $w = 0.8, 1, 1.2, 1.5$ eğrileri çizilmiştir. $1$ ile $2$ arasındaki seviye kümelerinin hepsi dikenin ucunda biter, dolayısıyla orada $w$'nin limiti yoktur.
:::

Dikenin yerine ucu $0$'da olan bir koni konursa nokta düzenli olur. Diken, ucundaki sıcaklığı tutamayacak kadar incedir. Düzlemde bir dikenin zararı yoktur; bunu @exr:pgn-exterior-cone gösterir.

## Wiener ölçütü

Ne kadar ince, fazla incedir? Wiener bunu 1924'te cevapladı [@wiener1924]. $n \ge 3$ olsun ve $E$ kompakt bir küme olsun. $\operatorname{cap}(E)$ *kapasitesi*, $E$ üzerindeki, potansiyeli her yerde en çok $1$ olan en büyük toplam yüktür. $\rho$ yarıçaplı bir yuvar için yük küre üzerinde durur ve $\operatorname{cap}(\bar B(0, \rho)) = n(n - 2)\omega_n \rho^{n-2}$'dir; bu, $\mathbb{R}^3$'te $4\pi\rho$'dur. Bir noktanın kapasitesi $0$'dır.

::: remark rem:pgn-wiener (Wiener ölçütü)
$n \ge 3$, $U \subset \mathbb{R}^n$ sınırlı ve açık, $x_0 \in \partial U$ olsun. $E_j$, $|y - x_0| \le 2^{-j}$ olan $y \notin U$ noktalarının kümesi olsun. O zaman $x_0$, ancak ve ancak şu koşulla bir düzenli sınır noktasıdır:
$$ \sum_{j=1}^\infty 2^{j(n-2)} \operatorname{cap}(E_j) = \infty . $$ {#eq:pgn-wiener}
Bunu ispatsız veriyoruz. [@gilbargtrudinger2001, Kısım 2.9] onu, bir enerjiyle tanımlanan kapasiteyle ele alır. Bu kitabın sonraki hiçbir sonucu onu kullanmaz.
:::

$U$'nun $x_0$'da bir dış yuvarı varsa $E_j$, bir $c > 0$ sabiti için $c \, 2^{-j}$ yarıçaplı bir yuvar içerir. Demek ki serinin bütün terimleri pozitif bir sabitten küçük değildir ve seri ıraksar. Aynısı bir dış koni için de geçerlidir. Yalıtılmış bir sınır noktası için ileri terimlerin hepsi $0$'dır. Diken için $E_j$, uzunluğu $\ell = 2^{-j}$ ve yarıçapı $e^{-1/(2\ell)}$'ye yakın olan bir iğnedir. İnce bir iğnenin kapasitesi, sabit bir çarpan farkıyla, yaklaşık olarak $\ell$ bölü, uzunluğun yarıçapa oranının logaritmasıdır. Burada bu yaklaşık $\ell^2$'dir. Demek ki terimler yaklaşık $2^j \cdot 4^{-j}$'dir ve seri yakınsar.

::: check chk:pgn-irregular
1. @ex:pgn-punctured-ball örneğinde $g(0) = -1$ olsun. Perron çözümünü bulun.
2. @ex:pgn-punctured-ball örneğindeki $S_g$, en büyük üyesi olan bir aile midir?
3. $\mathbb{R}^3$'ün birim yuvarından, $0$'dan $e_1$'e giden doğru parçasını çıkarın. Bir doğru parçasının kapasitesi $0$ ise doğru parçasının noktaları düzenli olabilir mi?
:::
