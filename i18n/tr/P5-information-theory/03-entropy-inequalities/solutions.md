---
title: Çözümler
source: content/P5-information-theory/03-entropy-inequalities/solutions.md
source_hash: "c71ba5b0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:shea-opening
1. $\sqrt{5 \cdot 5 \cdot 5} = 11.18$, bu yüzden kümenin en çok 11 noktası vardır.
2. $(0, 0, 0)$ noktasını ve altı $(\pm 1, 0, 0)$, $(0, \pm 1, 0)$, $(0, 0, \pm 1)$ noktasını alın. Her gölge 5 noktalı düz bir artı işaretidir.
3. $A$'nın bütün noktalarının $x$'i ve $y$'si aynıdır. Demek ki bir nokta $z$ yüksekliğiyle belirlenir ve öteki iki gölgenin ikisinin de $|A|$ noktası vardır. Sınır $\sqrt{1 \cdot |A| \cdot |A|} = |A|$'dır ve kesindir.
:::

::: answer chk:shea-submodular
1. $H(X_\emptyset) = 0$'dır, bir elemanlı üç kümenin entropisi 1, çiftlerin ve üçlünün entropisi 2'dir. İki farklı çift için fark $2 + 2 - 2 - 1 = 1$'dir. $\{i\}$ ile öteki ikisinin çifti için $1 + 2 - 2 - 0 = 1$'dir. Bir elemanlı iki farklı küme için $1 + 1 - 2 - 0 = 0$'dır. Diğer bütün durumlarda kümelerden biri ötekini içerir ve fark 0'dır.
2. Madde 2'yi $S = \{1, 2\}$ ve $T = \{2, 3\}$ için kullanın.
3. Evet, indisi $T \setminus S$'de olan değişkenler $X_S$'nin fonksiyonları ise. Bir örnek, $S = \{1\}$ ve $T = \{1, 2\}$ ile $X_1 = X_2$'dir.
:::

::: answer chk:shea-han
1. $3 H(X_1, \ldots, X_4) \le 4 \cdot 3$ olur, bu yüzden entropi en çok 4'tür. Dört bağımsız hilesiz bitin entropisi budur.
2. Her değişkenin entropisi 1'dir. Çiftlerinki 1, 2 ve 2, üçlününki 2'dir. Dolayısıyla $h_1 = 1$, $h_2 = \frac12 \cdot \frac53 = \frac56$ ve $h_3 = \frac23$ olur. Öteki yandan $H(X_1 \mid X_2, X_3) = H(X_2 \mid X_1, X_3) = 0$ ve $H(X_3 \mid X_1, X_2) = 1$'dir, bu yüzden $g_1 = \frac13$ olur. Üçüncü değişken verildiğinde bir çiftin entropisi üç durumda da $2 - 1 = 1$'dir, bu yüzden $g_2 = \frac12$ olur. Son olarak $g_3 = \frac23$'tür.
3. $h_1 = h_n$, $\sum_i H(X_i) = H(X_1, \ldots, X_n)$ demektir. @cor:entr-subadditivity gereğince değişkenler bağımsızdır.
:::

::: answer chk:shea-shearer
1. Bir indis kümelerin $t$'den fazlasında bulunuyorsa kullanılır. $\{1, 2\}$, $\{1\}$ ve $t = 1$ için 1 indisi iki kez bulunur. Sınır $H(X_1, X_2) + H(X_1)$'dir ve gereğinden $H(X_1)$ kadar büyüktür.
2. Her indis 2 kümede bulunur. Dolayısıyla $|A|^2 \le 4^5$ ve $|A| \le 32$ olur. $\{0, 1\}^5$ kümesinin 32 noktası vardır ve iki koordinat üzerine her izdüşümünün 4 noktası vardır.
3. 3 indisinin toplam ağırlığı $w_{13} + w_{23} = 0 < 1$'dir. $(X_1, X_2)$ çifti $X_3$ hakkında hiçbir şey söylemez.
:::

::: answer chk:shea-triangles
1. Üçgenin, fazladan ayrıt üzerindeki köşesi 1 olsun. Fazladan ayrıtın öteki ucu yalnızca bu ayrıt üzerinde bulunur, bu yüzden ayrıtın 1 ağırlığına ihtiyacı vardır. Üçgenin 2 ve 3 köşelerinin üçgenin ayrıtlarından toplam en az 1'e ihtiyacı vardır, çünkü koşullarının toplamı $2 w_{23} + w_{12} + w_{13} \ge 2$ olur ve böylece $w_{12} + w_{13} + w_{23} \ge 1$'dir. Bu ikisinin arasındaki ayrıtta 1 ağırlığı yeter. Buradan $\rho = 2$ elde edilir ve sınır $(2m)^2$ olur.
2. Hiçbir ayrıt üzerinde olmayan bir köşe $G$'nin her köşesine gidebilir. O zaman homomorfizmaların sayısı $G$'nin köşe sayısına bağlıdır ve $m$ bu sayıyı sınırlamaz. Ayrıca hiçbir örtü yoktur.
3. 2 tane vardır. İlk köşenin görüntüsü 2 yolla seçilebilir, sonra ötekiler dönüşümlü olarak belirlenir. Sınır $(2 \cdot 1)^2 = 4$'tür.
:::

::: answer chk:shea-kahn
1. $d = 1$ için çizge $\frac N2$ ayrı ayrıttan oluşur. Her ayrıtın 3 bağımsız kümesi vardır, bu yüzden $i(G) = 3^{N/2}$ olur ve bu, sınırdır.
2. Her $v \in B$ için $N(v) = A$'dır. $I \cap A$ kümesi $2^{d+1} - 1$ bağımsız kümenin $2^d$ tanesi için boştur, bu yüzden $q_v = \frac{2^d}{2^{d+1} - 1}$ olur. Bu, Gibbs eşitsizliğindeki inançtır. Bütün $N(v)$ kümeleri $A$'ya eşittir, bu yüzden Shearer eşitsizliği bir eşitliktir. $I \cap A$ boş değilse, öteki $2^d - 1$ alt küme üzerinde düzgün dağılır. Boşsa $I \cap B$'nin $d$ biti hilesiz ve bağımsızdır.
3. $H(I \cap A) \le \sum_{a \in A} H(\text{şu bit: } a \in I) \le \frac N2$ verirdi. $H(I \cap B \mid I \cap A) \le \frac N2$ ile birlikte yalnızca $i(G) \le 2^N$ elde ederiz ve bu yeni bir şey değildir.
:::

::: answer chk:shea-bregman
1. Sınır $6^{1/3} \cdot 2^{1/2} \cdot 1 = 2.57$'dir. 3. satır 3 numaralı sütunu almak zorundadır; 1. ve 2. satırlar ise 1 ve 2 numaralı sütunları iki biçimde paylaşır. Demek ki 2 mükemmel eşleme vardır.
2. $\sigma(i)$ sütunu $i$ satırına komşudur ve $i$'den önceki hiçbir satır onu almamıştır.
3. Sabit bir $\tau$ için ilk satırda her zaman $N_i = r_i$ olur. Demek ki $N_i$ genel olarak düzgün dağılımlı değildir. Düzgün dağılım, sabit bir $\sigma$ için, rastgele sıralamadan gelir.
:::

::: answer chk:shea-sums
1. $\{0, 4\}$ kümesi 8 modülüne göre bir alt gruptur, bu yüzden $d(X, X) = 0$ olur. Tam sayılarda fark, $-4, 0, 4$ değerlerini $\frac14, \frac12, \frac14$ olasılıklarıyla alır. Dolayısıyla $d(X, X) = 1.5 - 1 = 0.5$ olur.
2. $X - Y$'nin entropisi $X$'inkidir ve $H(Y) = 0$'dır. Dolayısıyla $d(X, Y) = \frac12 H(X)$ olur.
3. $H(U, V) = H(X, Z) + H(Y)$ adımı. $Y$, $(X, Z)$'ye bağlıysa üçlünün entropisi daha küçüktür.
:::

::: answer chk:shea-beyond
1. $a = 1$, $b = 2$, $c = 2.5$. Dolayısıyla $H(U) = c - b = 0.5$, $H(V) = c - a = 1.5$ ve $H(W) = a + b - c = 0.5$ olur. $U$ için $h(p) = 0.5$ olan bir madenî para, $W$ için böyle başka bir para, $V$ için ise hilesiz bir bit ile birlikte böyle üçüncü bir para alın.
2. Evet. İki taraf da $f$ değerlerinin sabit çarpanlarla toplamıdır, bu yüzden ikisi de 2'ye bölünür ve $1 \le \frac12$ yanlıştır.
3. Eşitsizlik $f$ için geçerlidir, çünkü $f$ altmodülerdir. Demek ki bu, Zhang ve Yeung eşitsizliği ya da $f$'nin bozduğu herhangi bir eşitsizlik olamaz.
:::

## Alıştırmalar

::: solution exr:shea-ball
*Madde 1.* $R^2 = 2$ için noktaların 0'dan farklı en çok iki koordinatı vardır ve bunların değerleri $\pm 1$'dir. $1 + 6 + 12 = 19$ nokta vardır. Bir gölge, $x^2 + y^2 \le 2$ olan $(x, y)$ noktalarından oluşur ve bunlar 9 tanedir. Sınır $\sqrt{9^3} = 27$'dir. $R^2 = 3$ için 8 $(\pm 1, \pm 1, \pm 1)$ noktası da katılır ve $A$'nın 27 noktası olur. Gölgelerin hâlâ 9 noktası vardır. Şimdi $A$, $\{-1, 0, 1\}^3$ kutusudur ve sınır kesindir.

*Madde 2.* $A$'nın her noktasının çevresine, merkezi o nokta olan 1 kenarlı bir küp koyun. Küpün bir noktasının merkeze uzaklığı en çok $\frac{\sqrt3}2 < 1$'dir. Demek ki küpler $R + 1$ yarıçaplı yuvarın içinde kalır ve $R - 1$ yarıçaplı yuvarı örter. Toplam hacimleri $|A|$'dır. Buradan
$$ \tfrac43 \pi (R - 1)^3 \le |A| \le \tfrac43 \pi (R + 1)^3 , $$
ve $|A| / R^3 \to \frac43 \pi$ elde edilir. Aynı biçimde, düzlemde noktalardan oluşan bir disk olan her gölge için $|A_{12}| / R^2 \to \pi$ olur. Sınırın $R^3$'e oranı $\pi^{3/2}$'ye yakınsar. Oran ise $\frac43 \pi / \pi^{3/2} = \frac4{3 \sqrt \pi} = 0.752$'ye yakınsar.
:::

::: solution exr:shea-equal-bits
*Madde 1.* Boş olmayan bütün listelerin entropisi 1'dir. Han eşitsizliğinin sol tarafı $2 \cdot 1 = 2$, sağ tarafı 3'tür. Dolayısıyla $h_k = \frac1k$, yani $1, \frac12, \frac13$ olur. Bitlerden en az biri biliniyorsa geriye bir şey kalmaz, bu yüzden $g_1 = g_2 = 0$ ve $g_3 = \frac13$ olur.

*Madde 2.* Eşitlik ancak ve ancak değişkenler bağımsız ise geçerlidir. Bağımsızsalar bütün entropiler tek tek entropilerin toplamlarıdır ve iki taraf da $2(H(X_1) + H(X_2) + H(X_3))$ olur. Şimdi eşitlik geçerli olsun. @thm:shea-han teoreminin ispatı her $i$ için bir eşitsizliği toplar, bu yüzden bunların her biri bir eşitliktir. $i = 1$ için bu, $H(X_1, X_2, X_3) = H(X_1) + H(X_2, X_3)$'tür ve $X_1$, $(X_2, X_3)$ çiftinden bağımsızdır. Değişkenleri başka biçimde numaralandırırsak Han eşitsizliği değişmez. Demek ki $X_2$ de $(X_1, X_3)$'ten bağımsızdır. Özel olarak $H(X_2, X_3) = H(X_2) + H(X_3)$ olur ve üçlünün entropisi, tek tek üç entropinin toplamıdır. @cor:entr-subadditivity gereğince değişkenler bağımsızdır.
:::

::: solution exr:shea-family
*Madde 1.* Kümeler $\{1, 2, 3\}$, $\{3, 4, 5\}$, $\{1, 4\}$ ve $\{2, 5\}$'tir. Her indis bunların tam ikisinde bulunur. Dolayısıyla $2 H(X_1, \ldots, X_5) \le 3 + 3 + 2 + 2 = 10$ olur ve entropi en çok 5'tir. Beş bağımsız hilesiz bit bu değere ulaşır.

*Madde 2.* $w_1, w_2, w_3$ sırasıyla $\{1, 2, 3\}$, $\{3, 4, 5\}$ ve $\{1, 4\}$'ün ağırlıkları olsun. 2 indisi yalnızca birinci kümede bulunur, bu yüzden $w_1 \ge 1$'dir. 5 indisi yalnızca ikincisinde bulunur, bu yüzden $w_2 \ge 1$'dir. $w_1 = w_2 = 1$ ve $w_3 = 0$ ile bütün koşullar geçerlidir. Demek ki en iyi sınır $H \le 3 + 3 = 6$'dır. Ona ulaşmak için $X_3$ sabit, $X_1$ ve $X_4$ hilesiz bitler, $X_2$ ve $X_5$ hilesiz bit çiftleri olsun ve hepsi bağımsız olsun. O zaman üç koşul eşitlikle geçerlidir ve toplam 6'dır.
:::

::: solution exr:shea-hundred-edges
Sınır $\frac{\sqrt2}3 \cdot 1000 = 471.4$'tür, bu yüzden en çok 471 üçgen vardır. $K_{14}$ çizgesinin $\binom{14}2 = 91$ ayrıtı ve $\binom{14}3 = 364$ üçgeni vardır. Bir köşe ekleyin ve onu $K_{14}$'ün 9 köşesiyle birleştirin. Şimdi 100 ayrıt vardır. 9 komşunun her çifti yeni bir üçgen verir ve bunlar $\binom92 = 36$ tanedir. Toplam 400 üçgen vardır.
:::

::: solution exr:shea-loomis-whitney
*Madde 1.* $\ell_i = |I_i|$ olsun. $i$ koordinatı atılarak elde edilen izdüşümün $\prod_{j \ne i} \ell_j$ noktası vardır. Bütün $i$'ler üzerinden çarpımda her $\ell_j$, $d - 1$ kez bulunur. Dolayısıyla sağ taraf $(\ell_1 \cdots \ell_d)^{d-1} = |A|^{d-1}$ olur.

*Madde 2.* $A_i$, $A$'nın $i$ koordinatı atılarak elde edilen izdüşümü olsun. $A_i$'nin her noktası, $i$ yönünde olan ve $A$ ile kesişen bir doğruya aittir. $A$'nın bu doğru üzerindeki en yüksek ve en alçak hücresinin $i$ yönünde birer serbest yüzü vardır. Demek ki en az $2 \sum_i |A_i|$ serbest yüz vardır. Logaritma içbükeydir, bu yüzden @prop:jensen-finite gereğince bir ortalamanın logaritması en az logaritmaların ortalaması kadardır:
$$ \frac1d \sum_{i=1}^d |A_i| \ge \left( \prod_{i=1}^d |A_i| \right)^{1/d} \ge |A|^{(d-1)/d} . $$
İkinci adım Loomis ve Whitney eşitsizliğidir. $2d$ ile çarpın.

*Madde 3.* Sınır $6 \cdot 27^{2/3} = 54$'tür. 3 kenarlı küpün $6 \cdot 9 = 54$ serbest yüzü vardır. Demek ki en küçük sayı 54'tür.
:::

::: solution exr:shea-three-sums
*Madde 1.* $T$ seçilen üçlülerin kümesi olsun. Farklı toplamların üçlüleri farklıdır, bu yüzden $|T| = |A + B + C|$ olur. $|T_{12}| \le |A + B|$, $|T_{13}| \le |A + C|$ ve $|T_{23}| \le |B + C|$ olduğunu iddia ediyoruz. O zaman @cor:shea-projections bize $|T|^2 \le |T_{12}| \, |T_{13}| \, |T_{23}|$ eşitsizliğini ve sonucu verir.

Birinci iddia için $(a, b) \mapsto a + b$ dönüşümünün $T_{12}$ üzerinde birebir olduğunu gösteririz. $(a, b, c)$ ve $(a', b', c')$, $T$'de olsun ve $a + b = a' + b'$ olsun. $(a', b', c)$ üçlüsünün toplamı $(a, b, c)$'ninkiyle aynıdır ve $(a, b, c)$ bu toplamı veren ilk üçlüdür. Demek ki $(a, b)$, $(a', b')$'den sonra gelmez. Üçlülerin rollerini değiştirirsek $(a', b')$'nün de $(a, b)$'den sonra gelmediğini görürüz. Buradan çiftlerin eşit olduğu çıkar.

Öteki iki iddianın ispatı aynıdır. $a + c = a' + c'$ ise $(a, b, c)$'yi $(a', b, c')$ ile karşılaştırın. Birinci üçlü ikinciden sonra gelmez, bu yüzden $a$, $a'$'dan sonra gelmez. Simetri gereği $a = a'$ ve o zaman $c = c'$ olur. $b + c = b' + c'$ ise $(a, b, c)$'yi $(a, b', c')$ ile karşılaştırın.

*Madde 2.* $\mathbb{Z}^3$'te çalışın. $A$, $B$ ve $C$'nin 2, 3 ve 4 noktası olsun ve her biri kendi koordinat ekseni üzerinde bulunsun. O zaman $A + B + C$, 24 noktalı bir kutudur ve öteki üç toplamın 6, 8 ve 12 noktası vardır. Bu, @ex:shea-box örneğidir ve $24^2 = 6 \cdot 8 \cdot 12$ olur.
:::

::: solution exr:shea-dual
*Madde 1.* $a_i = H(X_i \mid X_1, \ldots, X_{i-1})$ olsun. $H(X_S \mid X_{[n] \setminus S})$'yi zincir kuralıyla indislerin sırasına göre açın. $i \in S$'nin teriminin koşulu, $X_{S \cap [i-1]}$ ile birlikte $X_{[n] \setminus S}$'dir. Bu koşul $X_{[i-1]}$'in tamamını içerir, bu yüzden terim en çok $a_i$'dir. Bu nedenle
$$ \sum_{j=1}^m H(X_{S_j} \mid X_{[n] \setminus S_j}) \le \sum_{j=1}^m \sum_{i \in S_j} a_i \le t \sum_{i=1}^n a_i = t \, H(X_1, \ldots, X_n) . $$
İkinci adım $a_i \ge 0$ olduğunu ve $i$'nin en çok $t$ kümede bulunduğunu kullanır.

*Madde 2.* Üçlünün entropisi 2, bir değişkenin entropisi 1'dir. Demek ki üçüncü değişken verildiğinde her çiftin entropisi 1'dir ve toplam 3 olur. $t = 2$ ile sağ taraf 4'tür.

*Madde 3.* $k$ elemanlı bütün kümeleri alın. Her $i$ bunların $t = \binom{n-1}{k-1}$ tanesinde bulunur. Sol taraf $k \binom nk g_k$'dir. $k \binom nk = n \binom{n-1}{k-1}$ olduğundan $g_k \le \frac1n H(X_1, \ldots, X_n) = g_n$ elde ederiz.
:::

::: solution exr:shea-cube-boundary
*Madde 1.* $X$, $A$ üzerinde düzgün dağılımlı olsun; o zaman $H(X) = \log |A|$ olur. $i$'yi sabit tutun. $X_{\setminus i}$ biliniyorsa $A$'nın bir ya da iki kelimesi mümkündür. İkisi mümkünse $X_i$ hilesiz bir bittir, biri mümkünse $X_i$ kesindir. Demek ki $H(X_i \mid X_{\setminus i})$, $i$ biti değiştirilen $X$ kelimesinin yine $A$'da olması olasılığıdır. $A$'nın, bunun $A$'da olmadığı kelimeleri, $\partial A$'nın $i$ yönündeki ayrıtlarına karşılık gelir. Bunlardan $b_i$ tane olsun. O zaman
$$ H(X_i \mid X_{\setminus i}) = 1 - \frac{b_i}{|A|} , \qquad \sum_{i=1}^n H(X_i \mid X_{\setminus i}) = n - \frac{|\partial A|}{|A|} . $$
@thm:shea-han-averages içindeki birinci sayı $g_1 \le g_n$ koşulunu sağlar. Bu, toplamın en çok $H(X) = \log |A|$ olduğunu söyler. Dolayısıyla $|\partial A| \ge |A| (n - \log |A|)$ olur.

*Madde 2.* $r$ bit sabitlenmişse $|A| = 2^{n - r}$ olur. $A$'nın bir kelimesi ancak ve ancak sabitlenmiş $r$ bitten biri değişirse $A$'dan çıkar. Dolayısıyla $|\partial A| = r |A|$ ve $\log \frac{2^n}{|A|} = r$ olur.
:::

::: solution exr:shea-triangle-families
*Madde 1.* Bir üçgenin üç köşesinden ikisi aynı parçadadır, bu yüzden her üçgenin $E_0$'da bir ayrıtı vardır. Buradan, bütün $G, G' \in \mathcal{F}$ için $G \cap E_0$ ile $G' \cap E_0$'ın ortak bir elemanı vardır. Demek ki bir $D \subseteq E_0$ kümesi için $D$ ve $E_0 \setminus D$ kümelerinin ikisi birden ortaya çıkmaz. $E_0$'ın $2^{|E_0|}$ alt kümesi böyle $2^{|E_0| - 1}$ çift oluşturur ve her çiftten en çok biri ortaya çıkar.

*Madde 2.* $G$'yi, her köşe çifti için bir bit olmak üzere, $N = \binom n2$ bitlik bir vektör olarak görün. Bütün ayırmalarda $s = |E_0|$ sayısı aynıdır. $M$ ayırma olsun. Simetri gereği her köşe çifti, aynı $t$ sayıda ayırmanın $E_0$ kümesinde bulunur. İki yoldan saymak $t N = M s$ verir. $\mathcal{F}$ boş değilse @cor:shea-projections ve madde 1 şunu verir:
$$ |\mathcal{F}|^t \le \left( 2^{s-1} \right)^M , \qquad \log |\mathcal{F}| \le \frac{M (s - 1)}t = \frac{N (s - 1)}s = N - \frac Ns . $$
$\frac Ns \ge 2$ olduğunu gösterelim. $n = 2k$ için, $k \ge 2$ olmak üzere, $N = k (2k - 1)$ ve $s = 2 \binom k2 = k (k - 1)$'dir, bu yüzden $\frac Ns = 2 + \frac1{k-1}$ olur. $n = 2k + 1$ için $N = k (2k + 1)$ ve $s = \binom k2 + \binom{k+1}2 = k^2$'dir, bu yüzden $\frac Ns = 2 + \frac1k$ olur.

*Madde 3.* Köşeleri 1, 2 ve 3 olan üçgeni içeren bütün çizgeleri alın. Öteki $\binom n2 - 3$ çift serbesttir. Ellis, Filmus ve Friedgut hiçbir ailenin daha büyük olmadığını ispatladı [@galvin2014]. Demek ki madde 2'nin sınırı en büyük değerin en çok 2 katıdır.
:::

::: solution exr:shea-derangements
*Madde 1.* $K_{n,n}$'nin mükemmel eşlemeleri $n!$ birebir örten fonksiyonun hepsidir. Bütün dereceler $n$'dir ve sınır $(n!)^{n/n} = n!$ olur.

*Madde 2.* Köşeleri, çıkarılan çiftler $(i, i)$ olacak biçimde numaralandırın. Geriye kalan çizgenin mükemmel eşlemeleri, sabit noktası olmayan permütasyonlardır. Bunların sayısı, düzensiz sıralamaların $D_n$ sayısıdır (@thm:derangement-count). Bütün dereceler $n - 1$'dir, bu yüzden sınır $((n-1)!)^{n/(n-1)}$ olur. $n = 4$ için $D_4 = 9$'dur ve sınır $6^{4/3} = 10.90$'dır.

*Madde 3.* @prop:ie-derangement-limit gereğince $\frac{D_n}{n!} \to \frac1e$ olur. Sınırın $n!$'e oranı şudur:
$$ \frac{(n-1)! \cdot ((n-1)!)^{1/(n-1)}}{n!} = \frac{((n-1)!)^{1/(n-1)}}n . $$
$k = n - 1$ olsun. $\ln k! = \sum_{j \le k} \ln j$'yi $\ln x$'in integraliyle karşılaştırın. $\ln$ arttığından toplam $k \ln k - k$ ile $k \ln k - k + \ln k + 1$ arasındadır. Dolayısıyla $\frac1k \ln k! - \ln k \to -1$ ve $(k!)^{1/k} / k \to \frac1e$ olur. Ayrıca $\frac k{k+1} \to 1$'dir. Buradan sınırın $n!$'e oranı da $\frac1e$'ye yakınsar ve iki sayının oranı 1'e yakınsar.
:::

::: solution exr:shea-four-cycles
*Madde 1.* $C_4$'ün derecesi 2 olan dört köşesi vardır, bu yüzden @ex:shea-covers gereğince $\rho(C_4) = 2$'dir. Kendisine 8 izomorfizması vardır: ilk köşe 4 yere gidebilir, sonra 2 yön vardır. Demek ki en çok $\frac{(2m)^2}8 = \frac{m^2}2$ kopya vardır.

*Madde 2.* $K_n$'de 4 köşeli her küme 3 döngü taşır, bu yüzden bunlardan $3 \binom n4 = \frac18 n (n-1)(n-2)(n-3)$ tane vardır. $m = \frac12 n (n - 1)$ ile sınır $\frac18 n^2 (n-1)^2$ olur. Oran $\frac{(n-2)(n-3)}{n (n-1)}$'dir ve 1'e yakınsar.

*Madde 3.* Bir 4-döngünün iki karşılıklı ayrıt çifti vardır. Ortak köşesi olmayan $\{a, b\}$ ve $\{c, d\}$ ayrıtları en çok iki 4-döngüde karşılıklıdır: öteki iki ayrıt $bc$ ve $da$ ya da $bd$ ve $ca$'dır. Demek ki 4-döngülerin sayısının iki katı en çok $2 \binom m2$'dir ve bunlardan en çok $\binom m2 = \frac{m (m - 1)}2$ tane vardır.
:::

::: solution exr:shea-sum-entropy
*Madde 1.* Toplam, çiftin bir fonksiyonudur, bu yüzden $H(X + Y) \le H(X, Y) \le H(X) + H(Y)$ olur. İkinci adım ancak ve ancak $X$ ve $Y$ bağımsız ise bir eşitliktir. Birinci adım ancak ve ancak çift, toplamın bir fonksiyonu ise bir eşitliktir (@prop:entr-functions). Demek ki eşitlik ancak ve ancak $X$ ve $Y$ bağımsız ise ve olasılığı pozitif olan değerlerin bütün $x + y$ toplamları farklı ise geçerlidir. Bir örnek $X \in \{0, 1\}$ ve $Y \in \{0, 2\}$'dir.

*Madde 2.* $X$, tam sayılarda hilesiz bir bit ve $Y = -X$ olsun. O zaman $X + Y = 0$ kesindir ve $H(X + Y) = 0 < 1 = H(X)$ olur.

*Madde 3.* $Y = y$ biliniyorsa $X + Y$'nin entropisi $X$'inkidir. Dolayısıyla $H(X + Y \mid Y) = H(X)$ olur ve @thm:entr-conditioning içindeki madde 1 gereğince $H(X + Y) = H(X)$ ancak ve ancak $X + Y$, $Y$'den bağımsız ise geçerlidir. $Y = y$ koşulu altında toplam, $s$ değerini $p(s - y)$ olasılıkla alır. Bağımsızlık, bütün $s$'ler ve $Y$'nin bütün $y, y'$ değerleri için $p(s - y) = p(s - y')$ olduğunu söyler. $x = s - y$ yazın. O zaman $s - y' = x + y - y'$ olur ve bu, alıştırmadaki koşuldur.
:::

::: solution exr:shea-paths
*Madde 1.* Komşu köşelerin $2m$ sıralı çifti vardır. $(X_1, X_2)$ bunların üzerinde düzgün dağılımlı olsun. O zaman $X_1$, $v$ değerini $\deg(v)/(2m)$ olasılıkla alır, $X_2$ de öyle. $X_1$ ve $X_2$ verildiğinde, $X_0$, $X_1$'in düzgün dağılımlı bir komşusu ve $X_3$, $X_2$'nin düzgün dağılımlı bir komşusu olsun; $X_0$ yalnızca $X_1$'e, $X_3$ de yalnızca $X_2$'ye bağlı olsun. $(X_1, X_0)$ çifti $(v, u)$ değerini $\frac{\deg(v)}{2m} \cdot \frac1{\deg(v)} = \frac1{2m}$ olasılıkla alır. Demek ki bu çift $2m$ çift üzerinde düzgün dağılır, $(X_2, X_3)$ de öyle. Buradan
$$ H(X_0 \mid X_1) = \log(2m) - H(X_1) , \qquad H(X_3 \mid X_2) = \log(2m) - H(X_2) . $$
Zincir kuralı şunu verir:
$$ H(X_0, X_1, X_2, X_3) = H(X_1, X_2) + H(X_0 \mid X_1) + H(X_3 \mid X_2) = 3 \log(2m) - H(X_1) - H(X_2) . $$
$H(X_1)$ ve $H(X_2)$'nin ikisi de en çok $\log n$'dir. $(X_0, \ldots, X_3)$ listesi bir yürüyüştür, bu yüzden entropisi en çok yürüyüşlerin sayısının logaritmasıdır. Bu sayı en az $\frac{(2m)^3}{n^2}$'dir.

*Madde 2.* Düzgün dağılımlı bir $(X_0, X_1)$ komşu çiftiyle başlayın ve her sonraki $X_{i+1}$ köşesi, $X_i$'nin düzgün dağılımlı ve yalnızca $X_i$'ye bağlı bir komşusu olsun. Yukarıdaki hesap gereğince her $(X_i, X_{i+1})$ çifti $2m$ çift üzerinde düzgün dağılır. Demek ki yürüyüşün entropisi $k \log(2m) - H(X_1) - \cdots - H(X_{k-1})$'dir ve en az $\frac{(2m)^k}{n^{k-1}}$ yürüyüş vardır. Bütün dereceler $r$ ise $2m = n r$'dir ve sınır $n r^k$ olur. Bu, yürüyüşlerin sayısıdır: $x_0$ için $n$, her adım için $r$ seçenek vardır.

*Madde 3.* Köşelerin dereceleri $1, 2, 2, 1$'dir. Her köşeden başlayan bir adımlı yürüyüşlerin sayısı $1, 2, 2, 1$'dir. İki adımla bu sayılar $2, 3, 3, 2$ olur, çünkü komşuların sayılarını toplarız; üç adımla $3, 5, 5, 3$ olur. Demek ki 3 adımlı 16 yürüyüş vardır. Alt sınır $\frac{8 \cdot 27}{16} = 13.5$'tir. 3 adımlı bir yürüyüş, üç ayrıtlı yoldan bir homomorfizmadır ve @ex:shea-covers gereğince $\rho = 2$'dir. Dolayısıyla üst sınır $6^2 = 36$'dır.
:::

::: solution exr:shea-kahn-weights
Gibbs eşitsizliğini şu biçimde kullanırız: $r$ bir dağılım ve $w > 0$, toplamı $W$ olan ağırlıklar ise $\sum_x r(x) \log \frac{w(x)}{r(x)} \le \log W$ olur. Bu, $\frac wW$ inancıyla @lem:entr-gibbs lemmasıdır. Eşitlik ancak ve ancak $r = \frac wW$ ise geçerlidir.

$Z = \sum_I \lambda^{|I|}$ olsun ve $I$'nın dağılımı $\lambda^{|I|}/Z$ olsun. O zaman $H(I) = \log Z - \mathbb{E}|I| \log \lambda$ olur. $A$, $B$, $N(v)$ ve $q_v$, @thm:shea-kahn teoreminin ispatındaki gibi olsun. Dolayısıyla
$$ \log Z = \left( H(I \cap A) + \mathbb{E}|I \cap A| \log \lambda \right) + \left( H(I \cap B \mid I \cap A) + \mathbb{E}|I \cap B| \log \lambda \right) . $$

*İkinci parantez.* Koşullu alt toplamsallık gereğince bu, en çok $v \in B$ üzerinden bir toplamdır. $v$'nin bir komşusu $I$'daysa $v$, 0 ekler. Değilse, $p$, koşul altında $v \in I$ olasılığı olsun. O zaman $v$, $h(p) + p \log \lambda$ ekler ve bu, $\lambda$ ve 1 ağırlıklarıyla Gibbs eşitsizliği gereğince en çok $\log(1 + \lambda)$'dır. Demek ki ikinci parantez en çok $\sum_{v \in B} q_v \log(1 + \lambda)$'dır.

*Birinci parantez.* Her $a \in A$, $N(v)$ kümelerinin tam $d$ tanesinde bulunur. Dolayısıyla $\mathbb{E}|I \cap A| = \frac1d \sum_v \mathbb{E}|I \cap N(v)|$ olur ve Shearer eşitsizliğiyle birinci parantez en çok şudur:
$$ \frac1d \sum_{v \in B} \left( H(I \cap N(v)) + \mathbb{E}|I \cap N(v)| \log \lambda \right) = \frac1d \sum_{v \in B} \sum_{T \subseteq N(v)} r_v(T) \log \frac{\lambda^{|T|}}{r_v(T)} , $$
Burada $r_v$, $I \cap N(v)$'nin dağılımıdır. $r_v(T) = 0$ olan terimler dışarıda bırakılır.

*Birlikte.* $q_v = r_v(\emptyset)$'dir. $q_v \log(1 + \lambda) = \frac1d q_v \log(1 + \lambda)^d$ terimini $T$ üzerinden toplamın içine alın. O zaman boş kümenin ağırlığı $\lambda^0 = 1$ yerine $(1 + \lambda)^d$ olur ve öteki kümeler $\lambda^{|T|}$ ağırlığını korur. Bütün $T \subseteq N(v)$ kümeleri birlikte $\sum_T \lambda^{|T|} = (1 + \lambda)^d$ verir. Demek ki yeni ağırlıkların toplamı $2 (1 + \lambda)^d - 1$'dir. Gibbs eşitsizliği şunu verir:
$$ \log Z \le \frac1d \cdot \frac N2 \log \left( 2 (1 + \lambda)^d - 1 \right) . $$

*Eşitlik.* $K_{d,d}$'de bir bağımsız küme bir tarafın alt kümesidir, bu yüzden $Z = 2 (1 + \lambda)^d - 1$ olur ve bu, $N = 2d$ için sınırdır. Ayrık birleşimler iki tarafı da çarpar. Demek ki $K_{d,d}$'nin ayrık kopyaları eşitlik verir. $\lambda = 1$ için eşitsizlik @thm:shea-kahn teoremidir.
:::

::: solution exr:shea-latin
*Madde 1.* $0 \le k < n$ olmak üzere ilk $k$ satırın doldurulduğunu varsayalım. Sonraki satır için $n$ sütundan $n$ sayıya birebir örten bir fonksiyona ihtiyacımız vardır ve bir sütun, kendisinde zaten bulunan bir sayıyı alamaz. Bir sütunda $k$ farklı sayı durur, bu yüzden $n - k$ sayıya izin vardır. Birebir örten fonksiyonlar, bir tarafının $n$ köşesinin derecesi $r = n - k$ olan iki parçalı bir çizgenin mükemmel eşlemeleridir. @thm:shea-bregman gereğince, ilk satırlar ne olursa olsun, bunlardan en çok $(r!)^{n/r}$ tane vardır. $k = 0, \ldots, n - 1$ üzerinden çarpın. $n = 4$ için sınır $24 \cdot 6^{4/3} \cdot 2^2 \cdot 1 = 1047$, gerçek sayı 576'dır.

*Madde 2.* $\ln x$'in integrali $\ln r! \le r \ln r - r + \ln r + 1$ verir, çünkü $\ln 1 + \cdots + \ln (r-1) \le \int_1^r \ln x \, dx = r \ln r - r + 1$ olur. Dolayısıyla
$$ \frac{\ln L_n}{n^2} \le \frac1n \sum_{r=1}^n \frac{\ln r!}r \le \frac1n \sum_{r=1}^n \left( \ln r - 1 + \frac{\ln r + 1}r \right) . $$
$\ln r$'nin toplamı $\ln n! \le n \ln n - n + \ln n + 1$'dir. Kesirlerin toplamı en çok $(1 + \ln n) \sum_r \frac1r \le (1 + \ln n)^2$'dir. İkisi birlikte
$$ \frac{\ln L_n}{n^2} \le \ln n - 2 + \delta_n , \qquad \delta_n = \frac{\ln n + 1 + (1 + \ln n)^2}n , $$
ve $\delta_n \to 0$ verir. Başka bir deyişle $L_n \le \left( e^{\delta_n} \frac n{e^2} \right)^{n^2}$ olur.
:::

::: solution exr:shea-zhao
*Madde 1.* Her ayrıt bir $u_1$ kopyasını bir $v_2$ kopyasıyla birleştirir. Demek ki çizge iki parçalıdır ve $2N$ köşesi vardır. $u_1$'in komşuları, $uv$'nin $G$'nin bir ayrıtı olduğu $v_2$'lerdir ve bunlardan $d$ tane vardır. Aynısı $u_2$ için de geçerlidir.

*Madde 2.* $P$ ve $Q \setminus P$'yi alın. İkisi de bağımsız kümelerin alt kümeleridir.

*Madde 3.* $u \in P'$ ve $v \in Q'$ olmak üzere $u_1$ ile $v_2$'nin komşu olduğunu varsayalım. O zaman $uv$, $G$'nin bir ayrıtıdır ve $u, v \in W$ olur. $W_1$ ve $W_2$ kümeleri bağımsızdır, bu yüzden $u$ ve $v$ farklı kümelerdedir. $u \in W_1$ ve $v \in W_2$ ise tanımlar $u \in P$ ve $v \in P$ verir. $u \in W_2$ ve $v \in W_1$ ise $u \in Q$ ve $v \in Q$ verir. İki durum da $P$'nin ya da $Q$'nun bağımsızlığıyla çelişir. Demek ki kopyalar bir bağımsız küme oluşturur.

Şimdi bu küme verilmiş olsun. $P'$ ve $Q'$ kümelerini biliriz ve $P' \cup Q' = P \cup Q = W$ olur. Demek ki $W$'yi, onunla birlikte de sabitlenmiş $W_1, W_2$ ayırmasını biliriz. O zaman $P \cap W_1 = P' \cap W_1$ ve $P \cap W_2 = Q' \cap W_2$ bize $P$'yi verir. Aynı biçimde $Q \cap W_1 = Q' \cap W_1$ ve $Q \cap W_2 = P' \cap W_2$ bize $Q$'yu verir.

*Madde 4.* Madde 3 gereğince $i(G)^2$ tane $(P, Q)$ çiftinden $G \times K_2$'nin bağımsız kümelerine birebir bir dönüşüm vardır. $G \times K_2$'nin $2N$ köşesi için @thm:shea-kahn ile
$$ i(G)^2 \le i(G \times K_2) \le \left( 2^{d+1} - 1 \right)^{2N/(2d)} . $$
olur. Karekök alın. Örneğin $G = K_4$'ün 5 bağımsız kümesi vardır; $K_4 \times K_2$ ise 35 bağımsız kümesi olan küptür ve $25 \le 35$ olur.
:::

::: solution exr:shea-cubic-list
Böyle bir çizgenin her tarafında, $k \le 6$ ve $k \ge 3$ olmak üzere, $k$ köşe vardır. Çizge, her satırında ve her sütununda üç tane 1 bulunan $k \times k$ bitlik bir tablodur. İki tablo, satırların ve sütunların yeni bir sıralamasıyla ve belki satırlarla sütunların yer değiştirmesiyle biri ötekine dönüşüyorsa izomorf çizgelere aittir. Çizgenin birkaç bileşeni varsa, bir bileşenin taraflarının yer değiştirmesi de bir başka olanaktır. $k \le 6$ için yalnızca $K_{3,3}$'ün iki kopyası bağlantılı değildir ve orada bu yer değiştirme hiçbir şeyi değiştirmez.

`examples/P5/shearer` içindeki `Cubic` fonksiyonu tabloları satır satır kurar ve her sınıftan bir tablo tutar. Şunları bulur:

| köşeler | sınıflar | bağımsız küme sayıları | sınır |
| --- | --- | --- | --- |
| 6 | 1 | 15 | 15 |
| 8 | 1 | 35 | 36.99 |
| 10 | 2 | 84, 83 | 91.23 |
| 12 | 6 | 225, 207, 200, 199, 197, 196 | 225 |

Sınır $15^{N/6}$'dır. Ona 6 köşe için $K_{3,3}$, 12 köşe için onun iki kopyası ulaşır. 8 ve 10 köşe için hiçbir çizge $K_{3,3}$ kopyalarının birleşimi değildir ve en büyük sayılar sınırın altında kalır.
:::

::: solution exr:shea-lean-projections
`f`, ilk iki koordinat üzerine izdüşüm ve `T`, $A$'nın noktalarından oluşan ve `f p = f q` olan $(p, q)$ çiftlerinin kümesi olsun. `h1` ve `h2` adımları $A$'yı ve `T`'yi `f`'nin liflerine göre sayar. `h3` içindeki dönüşüm $((x, y, z), (x, y, z'))$'yü $((x, z), (y, z'))$'ye gönderir ve bu, bütün koordinatları belirler.

```lean
import Mathlib.Algebra.Order.Chebyshev
import Mathlib.Data.Finset.Prod
import Mathlib.Tactic

open Finset

theorem card_sq_le_projections {α β γ : Type*} [DecidableEq α] [DecidableEq β]
    [DecidableEq γ] (A : Finset (α × β × γ)) :
    A.card ^ 2 ≤ (A.image fun p => (p.1, p.2.1)).card *
      (A.image fun p => (p.1, p.2.2)).card *
      (A.image fun p => (p.2.1, p.2.2)).card := by
  let f : α × β × γ → α × β := fun p => (p.1, p.2.1)
  let T := (A ×ˢ A).filter fun t => f t.1 = f t.2
  have h1 : A.card = ∑ b ∈ A.image f, (A.filter fun p => f p = b).card :=
    card_eq_sum_card_image f A
  have h2 : ∑ b ∈ A.image f, (A.filter fun p => f p = b).card ^ 2 = T.card := by
    rw [card_eq_sum_card_fiberwise (f := fun t => f t.1) (t := A.image f)]
    · refine sum_congr rfl fun b _ => ?_
      rw [sq, ← card_product]
      congr 1
      ext ⟨p, q⟩
      simp only [T, mem_product, mem_filter]
      constructor
      · rintro ⟨⟨hp, h⟩, hq, h'⟩
        exact ⟨⟨⟨hp, hq⟩, h.trans h'.symm⟩, h⟩
      · rintro ⟨⟨⟨hp, hq⟩, h⟩, h'⟩
        exact ⟨⟨hp, h'⟩, hq, h.symm.trans h'⟩
    · intro t ht
      have ht' := mem_filter.1 (mem_coe.1 ht)
      exact mem_coe.2 (mem_image_of_mem f (mem_product.1 ht'.1).1)
  have h3 : T.card ≤ ((A.image fun p => (p.1, p.2.2)) ×ˢ
      (A.image fun p => (p.2.1, p.2.2))).card := by
    refine card_le_card_of_injOn
      (fun t => ((t.1.1, t.1.2.2), (t.2.2.1, t.2.2.2))) ?_ ?_
    · intro t ht
      have ht' := mem_product.1 (mem_filter.1 (mem_coe.1 ht)).1
      exact mem_coe.2 (mem_product.2
        ⟨mem_image_of_mem _ ht'.1, mem_image_of_mem _ ht'.2⟩)
    · rintro ⟨⟨x, y, z⟩, ⟨x₁, y₁, z₁⟩⟩ ht ⟨⟨u, v, w⟩, ⟨u₁, v₁, w₁⟩⟩ hs h
      have ht' := (mem_filter.1 (mem_coe.1 ht)).2
      have hs' := (mem_filter.1 (mem_coe.1 hs)).2
      simp only [f, Prod.mk.injEq] at ht' hs' h ⊢
      obtain ⟨⟨h1, h2⟩, h3, h4⟩ := h
      obtain ⟨a1, a2⟩ := ht'
      obtain ⟨b1, b2⟩ := hs'
      subst a1 a2 b1 b2 h1 h2 h3 h4
      simp
  calc A.card ^ 2
      = (∑ b ∈ A.image f, (A.filter fun p => f p = b).card) ^ 2 := by rw [← h1]
    _ ≤ (A.image f).card * ∑ b ∈ A.image f, (A.filter fun p => f p = b).card ^ 2 :=
        sq_sum_le_card_mul_sum_sq
    _ = (A.image f).card * T.card := by rw [h2]
    _ ≤ (A.image f).card * ((A.image fun p => (p.1, p.2.2)) ×ˢ
          (A.image fun p => (p.2.1, p.2.2))).card := Nat.mul_le_mul_left _ h3
    _ = _ := by rw [card_product, mul_assoc]
```
:::
