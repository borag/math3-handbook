---
title: Hilbert teoremi
source: content/G3-curves-and-surfaces/12-constant-curvature/05-ccs-hilbert.md
source_hash: "a6f1021e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:ccs-revolution kısmındaki $K = -1$ olan yüzeylerin hepsinin bir kenarı vardır. Hilbert 1901'de bunun her zaman böyle olduğunu ispatladı [@hilbert1901]: kenarı olmayan hiperbolik düzlem, uzayda bir yüzey değildir. Bu sonuca **Hilbert teoremi** (Hilbert's theorem) denir. Bu kısım tam yüzeyleri tanımlar. $K = -1$ olan bir yüzeyin asimptotik eğrilerinin, açısı sine-Gordon denklemini sağlayan eşkenar dörtgenlerden oluşan bir ağ oluşturduğunu gösterir. Sonra teoremi, eşkenar dörtgenlerin alanları için bir sınırdan ispatlar. Tam yüzeyler hakkında iki olgu ispatsız verilir.

## Tam yüzeyler

::: definition def:ccs-complete (Tam yüzey)
Birim hızlı her $\gamma \colon (a, b) \to S$ jeodeziği tüm $\mathbb{R}$ üzerinde tanımlı bir jeodeziğin kısıtlaması olan bağlantılı bir regüler $S$ yüzeyine ya da bağlantılı bir soyut yüzeye **tam yüzey** (complete surface) denir.
:::

::: lean def:ccs-complete
:::

Düzlem, küre ve silindir tamdır. @thm:ccs-hyperbolic-geodesics gereğince hiperbolik düzlem de tamdır. Orijini çıkarılmış düzlem tam değildir: $t \mapsto (t, 0)$, $t < 0$ jeodeziği $t = 0$ noktasının ötesine sürdürülemez. Psödoküre tam değildir, çünkü bir meridyen sonlu bir uzunluktan sonra kenara ulaşır. Bağlantılı bir yüzeyin iki noktası $p$ ve $q$ için [içsel uzaklık]{.idx} $d(p, q)$, $S$ üzerinde $p$'den $q$'ya giden parçalı regüler eğrilerin uzunluklarının en büyük alt sınırıdır. Bu uzaklık $S$'yi bir metrik uzay yapar.

::: theorem thm:ccs-hopf-rinow (Hopf ve Rinow)
Bağlantılı bir regüler ya da soyut $S$ yüzeyi için aşağıdakiler denktir.

1. $S$ tamdır.
2. İçsel uzaklıkla birlikte $S$ tam bir metrik uzaydır.
3. Bir $p$ noktası için $\exp_p$, $T_pS$'nin tamamında tanımlıdır.
4. $(S, d)$'nin her kapalı ve sınırlı kümesi kompakttır.

Bunlar sağlandığında, $S$'nin herhangi iki noktası $p$ ve $q$, uzunluğu $d(p, q)$ olan bir jeodezikle birleştirilir.
:::

Teoremi ispatlamıyoruz [@docarmo2016, Kısım 5-3]. Teorem geniş bir örnek sınıfı verir. $\mathbb{R}^3$'ün kapalı bir alt kümesi olan her regüler $S$ yüzeyi tamdır. Gerçekten, $\lVert p - q \rVert \le d(p, q)$ olduğundan $d$ için bir Cauchy dizisi $\mathbb{R}^3$'te de bir Cauchy dizisidir. $S$ kapalı olduğu için dizi $S$'nin bir noktasına yakınsar ve bu noktanın yakınında $d$ ile $\mathbb{R}^3$'ün uzaklığı aynı yakınsak dizileri verir. Dolayısıyla her kompakt yüzey, tüm düzlem üzerindeki her grafik ve bir regüler değerin her seviye kümesi tamdır.

İkinci olgu, $K \le 0$ iken üstel dönüşümle ilgilidir. Kürede $\exp_p$, $T_pS$ içindeki $\pi$ yarıçaplı çemberi $p$'nin antipoduna gönderir, bu yüzden orada yerel difeomorfizma değildir. $K \le 0$ olduğunda $p$'den çıkan jeodezikler hiçbir zaman bu biçimde odaklanmaz.

::: theorem thm:ccs-hadamard ($K \le 0$ için üstel dönüşüm)
$S$, $K \le 0$ olan tam bir yüzey olsun ve $p \in S$ olsun. O zaman $\exp_p \colon T_pS \to S$, $T_pS$'nin her noktasında bir yerel difeomorfizmadır.
:::

Bunu da ispatlamıyoruz [@docarmo2016, Kısım 5-6]. İspat, @eq:ccs-jacobi ve $K \le 0$ gereğince kutupsal koordinatlarda $\sqrt{G}$'nin $\rho > 0$ için hiçbir zaman sıfır olmadığını gösterir. Hadamard daha fazlasını ispatladı: $\exp_p$ bir örtü dönüşümüdür ve $S$ basit bağlantılı ise bir difeomorfizmadır.

## Asimptotik ağ

$K < 0$ olan bir noktada iki asimptotik doğrultu vardır (@def:gmap-asymptotic) ve @lem:ccs-special-charts gereğince koordinat eğrileri asimptotik eğriler olan bir harita vardır. $K = -1$ olan bir yüzeyde bu haritanın, dokunmuş bir kumaşın da sahip olduğu bir özelliği vardır.

::: definition def:ccs-chebyshev-net (Chebyshev ağı)
Bir $\mathbf{x}$ haritasının koordinat eğrileri $E_v = 0$ ve $G_u = 0$ ise bu eğrilere **Chebyshev ağı** (Chebyshev net) denir.
:::

::: lean def:ccs-chebyshev-net
:::

$\mathbf{x}(u_1, v)$'den $\mathbf{x}(u_2, v)$'ye giden koordinat eğrisinin uzunluğu $\int_{u_1}^{u_2} \sqrt{E}\,du$'dur ve bir Chebyshev ağında $v$'ye bağlı değildir. Böylece her koordinat dörtgeninin karşılıklı kenarları aynı uzunluktadır, tıpkı bir balık ağında ya da esnemeyen ipliklerden bir kumaşta olduğu gibi. Yeni parametreler $\bar u = \int \sqrt{E}\,du$ ve $\bar v = \int \sqrt{G}\,dv$ koordinat eğrileri üzerinde yay uzunluğunu ölçer. Bu parametrelerde şu eşitlikler geçerlidir:
$$ E = G = 1 , \qquad F = \cos\theta , \qquad EG - F^2 = \sin^2\theta , $$ {#eq:ccs-chebyshev-metric}
burada $0 < \theta < \pi$ koordinat eğrileri arasındaki açıdır. Eğri bir yüzeydeki kumaş, ipliklerinin uzunluklarını korur ve aralarındaki açıları değiştirir. Chebyshev 1878'de bu tür ağları giysi kesimi için inceledi [@chebyshev1878].

::: theorem thm:ccs-chebyshev (Asimptotik eğriler bir Chebyshev ağı oluşturur)
$S$ için $K = -1$ olsun. O zaman $S$'nin her noktasının yakınında, @eq:ccs-chebyshev-metric katsayılarına sahip, koordinat eğrileri asimptotik eğriler olan ve iki birim normalden biri için $e = g = 0$ ve $f = \sin\theta$ olan bir harita vardır.
:::

::: proof
@lem:ccs-special-charts lemmasındaki gibi $e = g = 0$ olan bir harita alalım ve $D = EG - F^2$ diyelim. O zaman $-1 = K = -f^2/D$ olduğundan $f^2 = D$ olur. $f$'nin işareti bağlantılı bir harita üzerinde değişmez ve normali $f = \sqrt{D}$ olacak biçimde seçeriz.

Önce, $(\log\sqrt{D})_u = \Gamma^1_{11} + \Gamma^2_{12}$ ve $(\log\sqrt{D})_v = \Gamma^1_{12} + \Gamma^2_{22}$ olduğunu gösterelim. $\mathbf{n} = \mathbf{x}_u \times \mathbf{x}_v$ olsun, yani $\lVert \mathbf{n} \rVert^2 = D$. $\mathbf{n}_u = \mathbf{x}_{uu} \times \mathbf{x}_v + \mathbf{x}_u \times \mathbf{x}_{uv}$ ifadesinde $\mathbf{x}_{uu} = \Gamma^1_{11}\mathbf{x}_u + \Gamma^2_{11}\mathbf{x}_v + e\mathbf{N}$ ve $\mathbf{x}_{uv} = \Gamma^1_{12}\mathbf{x}_u + \Gamma^2_{12}\mathbf{x}_v + f\mathbf{N}$ yazalım. $\mathbf{N}$ içeren terimler $S$'ye teğettir, bu yüzden $\mathbf{n}$'ye ortogonaldir ve $\mathbf{n}_u \cdot \mathbf{n} = (\Gamma^1_{11} + \Gamma^2_{12})D$ olur. Böylece $D_u = 2(\Gamma^1_{11} + \Gamma^2_{12})D$ elde edilir ve $v$'ye göre türev de aynıdır.

Codazzi-Mainardi denklemleri (@thm:egr-codazzi) şunlardır:
$$ e_v - f_u = e\Gamma^1_{12} + f(\Gamma^2_{12} - \Gamma^1_{11}) - g\Gamma^2_{11} , \qquad f_v - g_u = e\Gamma^1_{22} + f(\Gamma^2_{22} - \Gamma^1_{12}) - g\Gamma^2_{12} . $$
$e = g = 0$ ve $f = \sqrt{D} > 0$ ile bunlar şu hâle gelir:
$$ -\frac{f_u}{f} = \Gamma^2_{12} - \Gamma^1_{11} , \qquad \frac{f_v}{f} = \Gamma^2_{22} - \Gamma^1_{12} . $$
İlk adıma göre $f_u/f = \Gamma^1_{11} + \Gamma^2_{12}$ ve $f_v/f = \Gamma^1_{12} + \Gamma^2_{22}$ olur. Birinci çifti toplayın ve ikinci çifti çıkarın. Bu, $\Gamma^2_{12} = 0$ ve $\Gamma^1_{12} = 0$ verir. Böylece $\mathbf{x}_{uv} = f\mathbf{N}$, $S$'ye normaldir ve $E_v = 2\mathbf{x}_u \cdot \mathbf{x}_{uv} = 0$, $G_u = 2\mathbf{x}_v \cdot \mathbf{x}_{uv} = 0$ olur. Yeni $\bar u$ ve $\bar v$ parametreleri @eq:ccs-chebyshev-metric katsayılarını verir. Bu parametreler $\mathbf{x}_u$ ve $\mathbf{x}_v$'yi pozitif çarpanlarla değiştirir, bu yüzden koordinat eğrileri asimptotik kalır, $e = g = 0$ olur ve $f > 0$ ile $f^2 = D = \sin^2\theta$ sağlanır.
:::

## Sine-Gordon denklemi

::: theorem thm:ccs-sine-gordon (Sine-Gordon denklemi)
@eq:ccs-chebyshev-metric katsayılarına sahip bir haritada şu eşitlik geçerlidir:
$$ K = -\frac{\theta_{uv}}{\sin\theta} . $$
Dolayısıyla @thm:ccs-chebyshev teoremindeki haritanın $\theta$ açısı, **sine-Gordon denklemi** (sine-Gordon equation) denen şu denklemi sağlar:
$$ \theta_{uv} = \sin\theta . $$ {#eq:ccs-sine-gordon}
:::

::: proof
Brioschi formülünü (@thm:egr-brioschi) kullanırız. $E$ ve $G$ sabit olduğundan türevlerinin hepsi sıfırdır. $c = \cos\theta$ ve $s = \sin\theta$ olsun. O zaman $F_u = -s\,\theta_u$, $F_v = -s\,\theta_v$ ve $F_{uv} = -c\,\theta_u\theta_v - s\,\theta_{uv}$ olur. Formüldeki ikinci determinantın ilk satırı $(0, E_v/2, G_u/2) = (0, 0, 0)$'dır, bu yüzden determinant $0$'dır. Birincisi şudur:
$$ \begin{vmatrix} F_{uv} & 0 & F_u \\ F_v & 1 & c \\ 0 & c & 1 \end{vmatrix} = F_{uv}(1 - c^2) + F_u\,c\,F_v = -s^3\theta_{uv} - c\,s^2\theta_u\theta_v + c\,s^2\theta_u\theta_v = -s^3\theta_{uv} . $$
$(EG - F^2)^2 = s^4$'e bölün.
:::

::: lean thm:ccs-sine-gordon
:::

$x = u + v$ ve $t = u - v$ değişkenlerinde denklem $\theta_{xx} - \theta_{tt} = \sin\theta$ olur. $\sin\theta$ yerine $\theta$ olsaydı bu, fizikteki Klein-Gordon denklemi olurdu ve ad buna yapılmış bir şakadır. Denklem örneğin bükülmüş bir tel üzerindeki bir sarkaç dizisini betimler.

Karşıtı da doğrudur. $\theta$, basit bağlantılı bir açık küme üzerinde $0 < \theta < \pi$ olacak biçimde @eq:ccs-sine-gordon denklemini sağlasın. $e = g = 0$ ve $f = \sin\theta$ ile @eq:ccs-chebyshev-metric katsayılarını alın. Gauss denklemi sağlanır, çünkü iki tarafı da $-1$'dir. Codazzi-Mainardi denklemleri de @thm:ccs-chebyshev teoreminin ispatındaki hesabın tersten okunmasıyla sağlanır. O zaman Bonnet teoremi (@thm:egr-bonnet) bu katsayılara sahip bir yüzey verir ve bu yüzeyin eğriliği $-1$'dir. Dolayısıyla $K = -1$ olan yüzeyler ile $0 < \theta < \pi$ olan sine-Gordon çözümleri, rijit hareketler farkıyla birbirine karşılık gelir.

::: example ex:ccs-kink (Kink ve psödoküre)
$w = u + v$ ve $\theta = 4\arctan e^w$ olsun. $t = \tan(\theta/4) = e^w$ ile yarım açı formülleri $\sin(\theta/2) = 2t/(1 + t^2) = \operatorname{sech} w$ ve $\cos(\theta/2) = (1 - t^2)/(1 + t^2) = -\tanh w$ verir. Böylece şu bulunur:
$$ \sin\theta = 2\sin\frac{\theta}{2}\cos\frac{\theta}{2} = -2\operatorname{sech} w\tanh w = \frac{d}{dw}\big( 2\operatorname{sech} w \big) = \frac{d^2\theta}{dw^2} = \theta_{uv} . $$
Demek ki $\theta$, @eq:ccs-sine-gordon denklemini sağlar ve $w < 0$ yarı düzleminde $0 < \theta < \pi$ olur. $w = 0$ doğrusu üzerinde $\theta$, $\pi$'ye ulaşır. Bu çözümün yüzeyi psödoküredir ve $w = 0$ doğrusu onun kenarına gider (@exr:ccs-pseudosphere-net).
:::

@fig:ccs-chebyshev içindeki resim psödoküre üzerindeki asimptotik eğrileri gösteriyor.

::: figure fig:ccs-chebyshev {fig=g3-ccs-chebyshev width=1.0}
Solda: psödoküre üzerindeki iki asimptotik eğri ailesi ve ağın gölgelenmiş bir dörtgeni. Sağda: aynı ağ, @ex:ccs-pseudosphere-map örneğindeki yarı düzlem resminde; eğriler $u = c \pm \operatorname{arcosh} v$'dir. Her dörtgenin karşılıklı kenarları aynı uzunluktadır.
:::

## Bir dörtgenin alanı

::: proposition prop:ccs-net-area (Ağın dörtgenleri) {lean="none: Lean shows only that the area element is the sine of the angle and that the four angles give a sum less than 2 pi, not the area formula of the quadrilateral"}
$\mathbf{x}$, @thm:ccs-chebyshev teoremindeki gibi bir harita olsun ve $R = [u_1, u_2] \times [v_1, v_2]$ onun tanım kümesinde yer alsın. O zaman $\mathbf{x}(R)$'nin alanı şudur:
$$ A = \theta(u_2, v_2) - \theta(u_1, v_2) - \theta(u_2, v_1) + \theta(u_1, v_1) , $$
ve $A < 2\pi$ olur.
:::

::: proof
Alan elemanı, @eq:ccs-sine-gordon gereğince $\sqrt{EG - F^2} = \sin\theta = \theta_{uv}$'dir. Böylece şu bulunur:
$$ A = \int_{v_1}^{v_2} \int_{u_1}^{u_2} \theta_{uv}\,du\,dv = \int_{v_1}^{v_2} \big( \theta_v(u_2, v) - \theta_v(u_1, v) \big)\,dv , $$
ve bu, verilen toplamdır. $\theta$'nın her değeri $(0, \pi)$ içindedir, bu yüzden $\theta(u_2, v_2) + \theta(u_1, v_1) < 2\pi$ ve $\theta(u_1, v_2) + \theta(u_2, v_1) > 0$ olur. Dolayısıyla $A < 2\pi$.
:::

Sınır, $R$'nin büyüklüğüne bağlı değildir. Ağın büyük bir karesinin alanı $2\pi$'den küçüktür. Oysa hiperbolik düzlemde $r$ yarıçaplı bir diskin alanı, @eq:ccs-polar-metric gereğince $2\pi(\cosh r - 1)$'dir. @fig:ccs-net-area içindeki resim ikisini karşılaştırıyor. Hilbert'in ispatı bunu bir çelişkiye dönüştürür.

::: figure fig:ccs-net-area {fig=g3-ccs-net-area width=0.8}
Kink'in ağında $[-L, 0]^2$ karesinin alanı, $\pi - 8\arctan e^{-L} + 4\arctan e^{-2L}$, $\pi$'nin altında ve @prop:ccs-net-area önermesindeki $2\pi$ sınırının altında kalır. $r$ yarıçaplı bir hiperbolik diskin alanı $2\pi(\cosh r - 1)$, $r = \operatorname{arcosh} 2 \approx 1.32$ noktasında $2\pi$'yi aşar.
:::

## Teorem

İspat bir olguya daha ihtiyaç duyar ve biz bunu ispatsız veriyoruz. Olgu, uzayda $K = -1$ olan tam bir düzlemin asimptotik eğrilerinin tek bir global harita oluşturduğunu söyler.

::: lemma lem:ccs-global-net (Global asimptotik ağ)
$S'$, $K = -1$ eğrilikli tam bir metriğe sahip $\mathbb{R}^2$ düzlemi olsun ve $\boldsymbol{\psi} \colon S' \to \mathbb{R}^3$ pürüzsüz olsun ve her noktanın yakınında görüntüsü üzerine bir yerel izometri olsun. O zaman $\boldsymbol{\psi} \circ \mathbf{x}$'in @eq:ccs-chebyshev-metric katsayılarına ve $e = g = 0$ değerine sahip olduğu bir $\mathbf{x} \colon \mathbb{R}^2 \to S'$ difeomorfizması vardır.
:::

İspatın fikri şudur: bir noktadan başlayın, bir asimptotik eğri boyunca $u$ uzunluğu kadar, sonra öbür asimptotik eğri boyunca $v$ uzunluğu kadar ilerleyin. Chebyshev özelliği ve tamlık bunu $\mathbb{R}^2$'nin iyi tanımlı bir yerel difeomorfizması yapar ve bir örtü akıl yürütmesi bunun birebir olduğunu gösterir [@docarmo2016, Kısım 5-11].

::: theorem thm:ccs-hilbert (Hilbert)
$\mathbb{R}^3$ içinde sabit $K = -1$ eğrilikli tam bir regüler yüzey yoktur.
:::

::: proof
$S$'nin böyle bir yüzey olduğunu varsayalım ve $p \in S$ olsun.

*Adım 1.* @thm:ccs-hadamard gereğince $\exp_p \colon T_pS \to S$ bir yerel difeomorfizmadır. $T_pS$ düzlemine $\langle \mathbf{a}, \mathbf{b} \rangle_q = \langle d(\exp_p)_q\mathbf{a}, d(\exp_p)_q\mathbf{b} \rangle$ birinci temel formunu verin ve bu soyut yüzeye $S'$ deyin. O zaman $\exp_p$, $S'$'nün $S$ içine yerel bir izometrisidir, bu yüzden Theorema Egregium gereğince $S'$ için $K = -1$ olur. $\mathbf{0}$'dan geçen $t \mapsto t\mathbf{w}$ doğruları $S$'nin jeodeziklerine gider, yani $S'$'nün jeodezikleridir ve her $t$ için tanımlıdır. @thm:ccs-hopf-rinow teoremindeki Koşul 3 gereğince $S'$ tamdır.

*Adım 2.* $S'$'nün $\mathbf{0}$ noktasındaki üstel dönüşümü düzlemin birim dönüşümüdür, bu yüzden $T_pS$ üzerindeki kutupsal koordinatlar, her $\rho > 0$ için $S'$'nün jeodezik kutupsal koordinatlarıdır. @eq:ccs-polar-metric gereğince $\sqrt{G} = \sinh\rho$ olur ve $\rho < r$ diskinin alanı şudur:
$$ \int_0^{2\pi} \int_0^r \sinh\rho\,d\rho\,d\theta = 2\pi(\cosh r - 1) . $$
Bu, $r > \operatorname{arcosh} 2$ için $2\pi$'den büyüktür.

*Adım 3.* $\boldsymbol{\psi} = \exp_p \colon S' \to S \subseteq \mathbb{R}^3$ dönüşümü @lem:ccs-global-net lemmasının hipotezlerini sağlar. Dolayısıyla, açısı $\theta$ tüm $\mathbb{R}^2$ üzerinde $0 < \theta < \pi$ ile @eq:ccs-sine-gordon denklemini sağlayan bir $\mathbf{x} \colon \mathbb{R}^2 \to S'$ difeomorfizması vardır.

*Adım 4.* $r > \operatorname{arcosh} 2$ olsun. $\rho \le r$ kapalı diski kompakttır, bu yüzden $\mathbf{x}$ altındaki ters görüntüsü kompakttır ve bir $R = [-n, n]^2$ karesinin içinde kalır. O zaman $\mathbf{x}(R)$'nin alanı $2\pi$'den büyüktür ve bu, @prop:ccs-net-area ile çelişir.
:::

İspat $S$'yi yalnızca Adım 3'teki $\boldsymbol{\psi}$ dönüşümü aracılığıyla kullanır. Dolayısıyla tüm hiperbolik düzlemden $\mathbb{R}^3$ içine giden ve bir eğriliği olacak kadar pürüzsüz olan hiçbir dönüşüm birinci temel formu korumaz. Uzayda $K = -1$ olan hiçbir yüzey tam değildir ve psödoküre ile @fig:ccs-sine-gordon içindeki resimdeki yüzeyler tamlığın nerede bozulduğunu gösterir. Ağın açısı bir eğri üzerinde $0$ ya da $\pi$ değerine ulaşır ve orada yüzeyin bir kenarı vardır.

## Bilgisayarla yüzeyler

@thm:ccs-sine-gordon teoreminin karşıtı gereğince @eq:ccs-sine-gordon denkleminin bir çözümü $K = -1$ olan bir yüzey verir. Denklem, bir dikdörtgen üzerinde $\theta$'yı iki kenardaki $\theta(u, v_0)$ ve $\theta(u_0, v)$ değerlerinden belirler; buna Goursat problemi denir. $h$ adımlı bir ızgara, her hücreyi üç köşesinden kapatır.

::: algorithm alg:ccs-goursat (Bir ızgarada sine-Gordon denklemi)
Girdi: $0 \le i, j \le n$ için $a_i = \theta(u_0 + ih, v_0)$ ve $b_j = \theta(u_0, v_0 + jh)$ değerleri; $a_0 = b_0$.

1. $\theta_{i0} = a_i$ ve $\theta_{0j} = b_j$ alın.
2. $i$ ve $j$ için $0$'dan $n - 1$'e kadar, $\theta_{i+1, j+1}$ değerini $\theta_{i+1, j+1} = \theta_{i+1, j} + \theta_{i, j+1} - \theta_{ij} + h^2\sin m$ eşitliğinden bulun; burada $m$ dört köşenin aritmetik ortalamasıdır. Bunu üç adımlık sabit nokta yinelemesiyle çözün.
3. $\theta_{ij}$ ızgarasını döndürün.
:::

::: lean alg:ccs-goursat
:::

Sol taraf eksi sağ taraf, $h^2$'ye bölündüğünde $\theta_{uv} - \sin\theta$ ifadesinin hücre merkezindeki bir fark bölümüdür, bu yüzden yöntemin hatası $h^2$ mertebesindedir.

```go file=examples/G3/sinegordon/sinegordon.go region=goursat
// Goursat solves theta_uv = sin theta on the grid of (n+1) x (n+1) points (u0 + i h, v0 + j h), from the
// values a[i] = theta(u0 + i h, v0) and b[j] = theta(u0, v0 + j h), with a[0] = b[0]. Each cell is closed by
// t = theta(i+1, j) + theta(i, j+1) - theta(i, j) + h^2 sin m, where m is the mean of the four corners of the
// cell; three fixed-point steps solve this for the new corner t. The error is of order h^2.
func Goursat(a, b []float64, h float64) [][]float64 {
    n := len(a) - 1
    th := make([][]float64, n+1)
    for i := range th {
        th[i] = make([]float64, n+1)
        th[i][0] = a[i]
    }
    for j := 0; j <= n; j++ {
        th[0][j] = b[j]
    }
    for i := 0; i < n; i++ {
        for j := 0; j < n; j++ {
            base := th[i+1][j] + th[i][j+1] - th[i][j]
            t := base
            for k := 0; k < 3; k++ {
                m := (th[i][j] + th[i+1][j] + th[i][j+1] + t) / 4
                t = base + h*h*math.Sin(m)
            }
            th[i+1][j+1] = t
        }
    }
    return th
}
```

Yüzey, ızgara boyunca $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$ çatısından elde edilir. @eq:ccs-chebyshev-metric, $e = g = 0$ ve $f = \sin\theta$ ile Christoffel sembolleri $\Gamma^1_{11} = \theta_u\cot\theta$, $\Gamma^2_{11} = -\theta_u/\sin\theta$, $\Gamma^1_{22} = -\theta_v/\sin\theta$, $\Gamma^2_{22} = \theta_v\cot\theta$ ve $\Gamma^1_{12} = \Gamma^2_{12} = 0$ olur. Gauss ve Weingarten denklemleri şu hâle gelir:
$$ \mathbf{x}_{uu} = \theta_u\Big( \cot\theta\,\mathbf{x}_u - \frac{\mathbf{x}_v}{\sin\theta} \Big) , \quad \mathbf{x}_{uv} = \sin\theta\,\mathbf{N} , \quad \mathbf{N}_u = \cot\theta\,\mathbf{x}_u - \frac{\mathbf{x}_v}{\sin\theta} , $$ {#eq:ccs-frame}
ve $u$ ile $v$, $\mathbf{x}_u$ ile $\mathbf{x}_v$ yer değiştirince aynı denklemler elde edilir.

::: algorithm alg:ccs-surface (Sine-Gordon denkleminin bir çözümünün yüzeyi)
Girdi: $h$ adımlı ve $0 < \theta_{ij} < \pi$ olan bir $\theta_{ij}$ ızgarası.

1. Köşede $\mathbf{x} = \mathbf{0}$, $\mathbf{x}_u = \mathbf{e}_1$, $\mathbf{x}_v = (\cos\theta_{00}, \sin\theta_{00}, 0)$ ve $\mathbf{N} = \mathbf{e}_3$ ile başlayın.
2. Çatıyı ilk satır boyunca @eq:ccs-frame ve orta nokta yöntemiyle integre edin; her adımın ortasındaki $\theta$ ve $\theta_u$ değerlerini ızgaradan alın.
3. İlk satırın her noktasından, çatıyı aynı biçimde $v$ yönünde sütun boyunca yukarı integre edin.
4. $\mathbf{x}_{ij}$ noktalarını döndürün.
:::

::: lean alg:ccs-surface
:::

```go file=examples/G3/sinegordon/sinegordon.go region=surface
// Surface builds the points x(u0 + i h, v0 + j h) of a surface whose coordinate curves are asymptotic curves
// parametrized by arc length at the angle th[i][j], with 0 < th < pi. It starts from the frame x = 0,
// x_u = e1, x_v = (cos t, sin t, 0), N = e3 at the corner, integrates the frame along the first row in u and
// then up each column in v, by the midpoint method with the angle and its derivative at the middle of each
// step taken from the grid.
func Surface(th [][]float64, h float64) [][]Vec {
    n := len(th) - 1
    t0 := th[0][0]
    start := frame{Vec{}, Vec{1, 0, 0}, Vec{math.Cos(t0), math.Sin(t0), 0}, Vec{0, 0, 1}}
    x := make([][]Vec, n+1)
    row := make([]frame, n+1)
    row[0] = start
    for i := 0; i < n; i++ {
        tm, tu := (th[i][0]+th[i+1][0])/2, (th[i+1][0]-th[i][0])/h
        half := row[i].add(alongU(row[i], th[i][0], tu), h/2)
        row[i+1] = row[i].add(alongU(half, tm, tu), h)
    }
    for i := 0; i <= n; i++ {
        x[i] = make([]Vec, n+1)
        f := row[i]
        x[i][0] = f.X
        for j := 0; j < n; j++ {
            tm, tv := (th[i][j]+th[i][j+1])/2, (th[i][j+1]-th[i][j])/h
            half := f.add(alongV(f, th[i][j], tv), h/2)
            f = f.add(alongV(half, tm, tv), h)
            x[i][j+1] = f.X
        }
    }
    return x
}
```

Paketin testleri iki algoritmayı $n = 200$ ile $[-2.2, -0.2]^2$ karesinde, kink'in değerlerinden başlayarak çalıştırır. $\theta$'nın kink'e göre en büyük hatası $3.7 \cdot 10^{-5}$'tir. Hesaplanan yüzeyde merkezî farklar $\lvert K + 1 \rvert \le 3.9 \cdot 10^{-4}$ verir; $\lvert E - 1 \rvert$ ve $\lvert G - 1 \rvert$ en çok $1.4 \cdot 10^{-4}$, $\lvert F - \cos\theta \rvert \le 1.2 \cdot 10^{-4}$ olur. Her $u + v = \text{sabit}$ doğrusu boyunca komşular arasındaki kirişler $2 \cdot 10^{-7}$ doğrulukla uyuşur, yani bu doğrular, psödoküredeki gibi, tek bir eksen etrafında çemberlerdir. @fig:ccs-sine-gordon içindeki resim çözümü, yüzeyi ve iki kink'li bir çözümden gelen Kuen yüzeyini gösteriyor.

::: figure fig:ccs-sine-gordon {fig=g3-ccs-sine-gordon width=1.0}
Solda: $v = 0$ doğrusu boyunca $\theta = 4\arctan e^{u + v}$ kink'i. Ortada: @alg:ccs-surface algoritmasının bundan $[-2.2, -0.2]^2$ üzerinde kurduğu yüzey; asimptotik ağıyla birlikte psödokürenin bir parçası. Sağda: Kuen yüzeyi, iki kink'li bir çözümden gelen, $K = -1$ olan bir yüzey.
:::

::: check chk:ccs-hilbert
1. @thm:ccs-hopf-rinow koşullarından hangisi orijini çıkarılmış düzlem için sağlanmaz?
2. @thm:ccs-chebyshev teoremindeki gibi bir haritanın $\theta$ açısı neden sabit olamaz?
3. @thm:ccs-hilbert ispatındaki Adım 4'te, diskin ters görüntüsü neden bir $[-n, n]^2$ karesinin içinde kalır?
:::
