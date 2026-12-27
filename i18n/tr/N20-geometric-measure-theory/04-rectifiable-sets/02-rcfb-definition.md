---
title: Doğrultulabilir kümeler
source: content/N20-geometric-measure-theory/04-rectifiable-sets/02-rcfb-definition.md
source_hash: "09d4cf5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün bölüm boyunca $m$ ve $n$, $1 \le m \le n$ koşulunu sağlayan tam sayılardır. Bir küme $\mathcal{H}^m$-ölçülebilir ise ona ölçülebilir deriz.

::: definition def:rcfb-rectifiable (Doğrultulabilir küme)
Ölçülebilir bir $E \subset \mathbb{R}^n$ kümesine şu durumda $m$-**doğrultulabilir küme** (rectifiable set) denir: sayılabilir çoklukta öyle $f_i \colon \mathbb{R}^m \to \mathbb{R}^n$ Lipschitz dönüşümleri vardır ki
$$ \mathcal{H}^m \Big( E \setminus \bigcup_i f_i(\mathbb{R}^m) \Big) = 0 . $$ {#eq:rcfb-rectifiable}
:::

Bazı kitaplar “sayılabilir $m$-doğrultulabilir” der. $m = 0$ için aynı sözler sayılabilir kümeleri verirdi ve bu durumu dışarıda bırakıyoruz. @thm:lipf-kirszbraun gereğince her $f_i$'nin $\mathbb{R}^m$'nin bir alt kümesi üzerinde tanımlı olması yeterlidir.

Tanım, “yüzey” sözcüğünün akla getirmediği iki şeye izin verir. $\mathcal{H}^m(E) = 0$ olan her $E$ kümesi $m$-doğrultulabilirdir. Ayrıca $E$'nin ölçüsü sonsuz olabilir: $\mathbb{R}^m$'nin tamamı $m$-doğrultulabilirdir. Ama $f_i$, $B(0, k)$ yuvarını ölçüsü en çok $\operatorname{Lip}(f_i)^m \omega_m k^m$ olan bir kümeye gönderir. Dolayısıyla doğrultulabilir bir küme, sonlu ölçülü kümelerin sayılabilir bir birleşimidir: ölçüsü *σ-sonlu*dur.

::: pitfall pit:rcfb-null (Bir sıfır kümesi çok düzensiz olabilir)
Doğrultulabilir olmak bir sıfır kümesi için hiçbir şey ifade etmez. Düzlemde boyutu $\frac12$ olan bir Cantor kümesi $1$-doğrultulabilirdir, çünkü uzunluğu $0$'dır. Doğrultulabilir kümelerle ilgili bir önermeyi her zaman “$\mathcal{H}^m$ ölçüsü sıfır olan bir küme farkıyla” diye okuyun.
:::

::: example ex:rcfb-dense (Sonlu uzunluklu yoğun bir küme)
$q_1, q_2, \dots$ noktaları $\mathbb{Q}^2$'nin noktaları olsun. $S_j$ de uzunluğu $2^{-j}$, merkezi $q_j$ olan, herhangi bir doğrultuda bir doğru parçası olsun. $E = \bigcup_j S_j$ kümesi $1$-doğrultulabilirdir ve $\mathcal{H}^1(E) \le \sum_j 2^{-j} = 1$ olur. Bu küme, @fig:rcfb-dense ile sezilebileceği gibi, düzlemde yoğundur. $E$'nin kapanışının alanı sonsuzdur, bu yüzden kapanış $E$ hakkında hiçbir şey söylemez. Buna rağmen $E$'nin hemen her noktasında bir teğet doğru bulunduğunu göreceğiz, çünkü böyle bir noktanın yakınındaki öbür doğru parçalarının toplam uzunluğu küçüktür.
:::

::: figure fig:rcfb-dense {fig=n20-rcfb-dense width=0.9}
(a) @ex:rcfb-dense içindeki gibi bir kümenin bir kare içindeki ilk $60$ doğru parçası. Daha çoğunu görebilmeniz için uzunluklar burada $2^{-j}$'den daha yavaş azalır. (b) (a)'daki küçük karenin büyütülmüş hâli. İçindeki uzunluğun büyük kısmı bir doğru parçasından gelir.
:::

## Kompakt parçalar

Ölçü teorisinden iki olgu sürekli kullanılır. $E$ ölçülebilir ve $\mathcal{H}^m(E) < \infty$ olsun. O zaman $\mathcal{H}^m \llcorner E$ ölçüsü bir Radon ölçüsüdür (@sec:hcov-densities) ve içten düzenlidir (@prop:rmk-inner-finite). Dolayısıyla $E$, $\mathcal{H}^m(E \setminus \bigcup_i K_i) = 0$ olacak şekilde ayrık kompakt $K_1, K_2, \dots$ kümelerini içerir. σ-sonlu ölçü için bunu sayılabilir çoklukta parçaya uygularız. Özel olarak, σ-sonlu ölçülü ölçülebilir bir küme, bir sıfır kümesi farkıyla bir Borel kümesidir.

$M \subset \mathbb{R}^n$ olsun ve her $x \in M$ noktasının öyle bir açık $W$ komşuluğu bulunduğunu varsayalım ki $M \cap W$, $C^1$ sınıfından bir $\varphi \colon U \to T^\perp$ fonksiyonunun grafiği olsun. Burada $T \in \mathbf{G}(n, m)$'dir ve $U \subset T$ açıktır. O zaman $M$, $m$ boyutlu *$C^1$ sınıfından bir altmanifold*dur. $T_xM$ *teğet uzayı*, $D\varphi$'nin $x$'in altındaki noktada grafiğidir. $T = T_xM$ alabiliriz, sonra da verilen bir $\varepsilon > 0$ için üzerinde $|D\varphi| \le \varepsilon$ olan daha küçük bir $U$ alabiliriz.

::: theorem thm:rcfb-c1 (Doğrultulabilir kümeler ve $C^1$ sınıfından yüzeyler)
Ölçülebilir bir $E \subset \mathbb{R}^n$ kümesi, ancak ve ancak $m$ boyutlu, $C^1$ sınıfından ve $\mathcal{H}^m(E \setminus \bigcup_i M_i) = 0$ koşulunu sağlayan sayılabilir çoklukta $M_i$ altmanifoldu varsa $m$-doğrultulabilirdir.
:::

::: proof
Önce böyle $M_i$'lerin var olduğunu varsayalım. Merkezleri ve yarıçapları rasyonel olan yuvarlar, açık kümelerin sayılabilir bir tabanıdır. Dolayısıyla her $M_i$, bir $U$ yuvarı üzerinde $|D\varphi| \le 1$ koşulunu sağlayan $\varphi \colon U \to T^\perp$ fonksiyonlarının grafiklerinin sayılabilir bir birleşimidir. $u \mapsto u + \varphi(u)$ dönüşümü $U$ üzerinde Lipschitz'dir ve @thm:lipf-kirszbraun gereğince $T \cong \mathbb{R}^m$'ye genişler. Dolayısıyla $E$ doğrultulabilirdir.

Karşıtı için, bir $f$ Lipschitz dönüşümü verildiğinde $f(\mathbb{R}^m)$'yi bir sıfır kümesi farkıyla örtmek yeterlidir. @thm:lipf-lusin gereğince $C^1$ sınıfından, $|\{f \ne g_j\}| < \frac1j$ koşulunu sağlayan $g_j$ dönüşümleri vardır. $Z = \bigcap_j \{f \ne g_j\}$ kümesi bir sıfır kümesidir, dolayısıyla $\mathcal{H}^m(f(Z)) = 0$ olur ve şu içerme geçerlidir:
$$ f(\mathbb{R}^m) \subset f(Z) \cup \bigcup_j g_j(\mathbb{R}^m) . $$
$g$, $g_j$'lerden biri olsun. $g$ bir yuvar üzerinde Lipschitz'dir, bu yüzden @sec:arco-area orada uygulanabilir. Alan formülü (@thm:arco-area) gereğince $Dg$'nin birebir olmadığı noktaların görüntüsünün ölçüsü en çok $\int 0 \, dx = 0$'dır.

$Dg(u)$ birebir olsun, $T$ onun görüntüsü, $P$ de $T$ üzerine ortogonal izdüşüm olsun. $P \circ g$ dönüşümünün $u$ noktasındaki türevi tersinirdir. Ters fonksiyon teoremi (@thm:bder-inverse-function) gereğince bu dönüşüm, $u$'nun açık bir $U$ komşuluğunu $T$'nin açık bir kümesine, $C^1$ sınıfından bir $\psi$ tersi olacak şekilde gönderir. Dolayısıyla $g(U)$, $(I - P) \circ g \circ \psi$'nin grafiğidir, yani bir altmanifolddur. Böyle $U$'lardan sayılabilir çoklukta alınarak bütün bu $u$ noktaları örtülür.
:::

Sıradaki lemma, ispatların çoğunun ihtiyaç duyduğu biçimdedir: grafiklerin küçük sabitli kompakt parçaları.

::: lemma lem:rcfb-pieces (Neredeyse düz parçalar)
$E \subset \mathbb{R}^n$ kümesi $m$-doğrultulabilir ve $\varepsilon > 0$ olsun. $\mathcal{H}^m(E \setminus \bigcup_i K_i) = 0$ koşulunu sağlayan öyle ayrık kompakt $K_1, K_2, \dots \subset E$ kümeleri vardır ki her $i$ için şu geçerlidir. $K_i$ kümesi, Lipschitz sabiti $\varepsilon$ olan ve bir $T_i \in \mathbf{G}(n, m)$'nin açık bir $U_i$ yuvarı üzerinde tanımlı olan bir $\varphi_i \colon U_i \to T_i^\perp$ $C^1$ fonksiyonunun $G_i$ grafiği içindedir.
:::

::: proof
@thm:rcfb-c1 içindeki her $M_i$'yi yukarıdaki gibi, bir yuvar üzerinde $|D\varphi| \le \varepsilon$ olan sayılabilir çoklukta grafikle örtün. Bu, sonlu ölçülü $G_1, G_2, \dots$ grafiklerini verir. $E_i = E \cap G_i \setminus (G_1 \cup \dots \cup G_{i-1})$ kümeleri ölçülebilir ve ayrıktır ve $E$'nin hemen hemen tamamını örter. Her $E_i$ içinde, onu bir sıfır kümesi farkıyla dolduran ayrık kompakt kümeler seçin ve hepsini bir dizi hâlinde numaralayın.
:::

$g_i(u) = u + \varphi_i(u)$ grafik dönüşümü için, $T_i \cong \mathbb{R}^m$ olmak üzere, şu eşitsizlikler geçerlidir:
$$ |u - v| \le |g_i(u) - g_i(v)| \le \sqrt{1 + \varepsilon^2} \, |u - v| . $$ {#eq:rcfb-graph-map}
Demek ki doğrultulabilir bir küme, bir sıfır kümesi farkıyla kompakt parçalardan oluşur ve her parça, uzaklıkları neredeyse hiç değişmemiş hâliyle $\mathbb{R}^m$'nin kompakt bir alt kümesidir.

::: check chk:rcfb-definition
1. $\mathbb{Q}^2$ düzlemin $1$-doğrultulabilir bir alt kümesi midir? Düzlemin kendisi $1$-doğrultulabilir midir?
2. $\mathbb{R}^n$'nin hangi ölçülebilir kümeleri $n$-doğrultulabilirdir?
3. @thm:rcfb-c1 için verilen ispat, $f$'nin yalnızca sürekli değil, Lipschitz olduğunu nerede kullanır?
:::
