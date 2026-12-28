---
title: "İyi huylu dışbükey olmayan problemler"
source: content/C4-optimization/12-nonconvex/06-ncvx-benign.md
source_hash: "9beb9fdb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:ncvx-escape kısmının teoremleri ikinci mertebeden durağan noktalar bulur. Dışbükey olmayan bazı problemler için bu yeterlidir, çünkü ikinci mertebeden her durağan nokta global bir minimum noktasıdır. Bu kısım bu özelliğe ad verir ve onu en eski örnek olan baskın özvektör için ispatlar.

## İyi huylu fonksiyonlar

::: definition def:ncvx-benign (İyi huylu fonksiyon)
$f$'nin her yerel minimum noktası global minimum noktasıysa ve $f$'nin öteki her kritik noktası bir kesin eyer noktasıysa, $C^2$ sınıfından $f \colon \mathbb{R}^n \to \mathbb{R}$ fonksiyonuna **iyi huylu fonksiyon** (benign function) denir.
:::

::: lean def:ncvx-benign
:::

Kritik noktaları yalıtılmış olan iyi huylu bir fonksiyonda @thm:ncvx-saddle-measure-zero, rastgele bir başlangıçtan gradyan inişinin, yakınsarsa, $1$ olasılıkla global bir minimum noktasına yakınsadığını söyler. @eq:ncvx-saddle fonksiyonu iyi huyludur. $C^2$ sınıfından ve minimum noktası olan her dışbükey fonksiyon da öyledir, çünkü bütün kritik noktaları global minimum noktalarıdır. $x^4 - x^2$ fonksiyonu iyi huyludur, çünkü $f''(0) = -2$, onun $0$ yerel maksimum noktasını @def:ncvx-strict-saddle anlamında bir kesin eyer noktası yapar. $x^3$ fonksiyonu iyi huylu değildir, çünkü $0$ kritik noktası ne bir minimum noktası ne de bir kesin eyer noktasıdır.

## Baskın özvektör

$A$ simetrik bir $n \times n$ matris olsun. $S^{n-1} = \{ x : \lVert x \rVert = 1 \}$ birim küresi üzerindeki [[rayleigh-quotient|Rayleigh bölümü]] $R(x) = x^{\mathsf T} A x$'tir. @thm:rayleigh gereğince maksimumu en büyük özdeğerdir ve bir birim özvektörde alınır. Küre dışbükey değildir, yine de problem iyi huyludur.

$R$'nin, küre üzerinde $x$'ten geçen her eğri boyunca türevi $x$'te $0$ ise, kürenin $x$ noktası $R$'nin küre üzerindeki bir kritik noktasıdır. $x$'teki teğet vektörler $\langle d, x \rangle = 0$ olan $d$'lerdir ve $d$ boyunca türev $\langle 2Ax, d \rangle$'dir. Dolayısıyla $x$ ancak ve ancak $2Ax$, $x$'in bir katı ise, yani $x$ bir [[eigenvector|özvektör]] ise kritiktir. $2Ax$'in küreye teğet olan kısmı,
$$ \nabla_S R(x) = 2 \big( Ax - R(x) x \big) , $$ {#eq:ncvx-sphere-gradient}
$R$'nin küre üzerindeki gradyanıdır. İkinci mertebeyi büyük çemberler boyunca test ederiz: $x$'ten geçen bir büyük çember boyunca $R$'nin $x$'teki ikinci türevi pozitifse, $x$ kritik noktası maksimizasyonun bir kesin eyer noktasıdır.

::: theorem thm:ncvx-rayleigh-landscape (Rayleigh bölümü iyi huyludur) {lean="none: the critical points on the sphere need Lagrange multipliers and the spectral theorem in a form that is long to use"}
$A$ simetrik, özdeğerleri birbirinden farklı $\lambda_1 > \lambda_2 > \dots > \lambda_n$ ve birim özvektörleri $v_1, \dots, v_n$ olsun. Birim küre üzerinde:

1. $R(x) = x^{\mathsf T} A x$'in kritik noktaları $2n$ tane $\pm v_i$ noktasıdır;
2. $\pm v_1$ noktaları global maksimum noktaları, $\pm v_n$ global minimum noktalarıdır;
3. $i > 1$ için $\cos \theta \, v_i + \sin \theta \, v_1$ büyük çemberi boyunca $R$'nin $\theta = 0$'daki ikinci türevi $2(\lambda_1 - \lambda_i) > 0$'dır, dolayısıyla $\pm v_i$ maksimizasyonun bir kesin eyer noktasıdır ve yerel maksimum noktası değildir.

Dolayısıyla $R$'nin küre üzerindeki her yerel maksimum noktası globaldir.
:::

İspatın planı şöyledir; ayrıntılar @exr:ncvx-rayleigh-landscape-proof alıştırmasında istenir.

1. @eq:ncvx-sphere-gradient gereğince kritik noktalar birim özvektörlerdir. Özdeğerler farklıdır, dolayısıyla her özuzay, küreyi iki noktada kesen bir doğrudur.
2. Madde 2, @thm:rayleigh teoremidir.
3. $u$, $u \perp v_i$ olan bir birim vektör olsun ve $\gamma(\theta) = \cos \theta \, v_i + \sin \theta \, u$ alın. $v_i^{\mathsf T} A u = \lambda_i v_i^{\mathsf T} u = 0$ olduğundan
$$ R(\gamma(\theta)) = \lambda_i \cos^2 \theta + (u^{\mathsf T} A u) \sin^2 \theta = \lambda_i + (u^{\mathsf T} A u - \lambda_i) \sin^2 \theta . $$
$0$'daki ikinci türev $2(u^{\mathsf T} A u - \lambda_i)$'dir. $u = v_1$ ile bu $2(\lambda_1 - \lambda_i)$ olur.

$u = v_n$ ile aynı hesap, $i < n$ için $\pm v_i$'nin yerel minimum noktası olmadığını gösterir. $R$'nin minimizasyonunda $v_1$ ile $v_n$'nin rolleri yer değiştirir ve o problem de iyi huyludur. @fig:ncvx-rayleigh içindeki resim $n = 3$ durumunu gösterir.

::: figure fig:ncvx-rayleigh {fig=c4-ncvx-rayleigh width=1}
Satırları $(2, 1, 0)$, $(1, 3, 1)$ ve $(0, 1, 4)$ olan $A$ matrisinin birim küre üzerindeki Rayleigh bölümü, iki karşıt taraftan görünüş. Özdeğerler $3 + \sqrt3$, $3$ ve $3 - \sqrt3$'tür. Düzey eğrileri, $\pm v_1$ maksimum noktalarının ve $\pm v_3$ minimum noktalarının çevresindeki kapalı eğrilerdir. $R = 3$ düzeyi, $\pm v_2$ eyer noktalarında kesişen iki büyük çemberden oluşur.
:::

## Gradyan çıkışı olarak kuvvet yöntemi

Küre üzerinde izdüşümlü gradyan çıkışı @eq:ncvx-sphere-gradient boyunca $t$ adımını atar ve küreye döner: $y = x + 2t(Ax - R(x)x)$ ile $x \leftarrow y/\lVert y \rVert$. $R(x) > 0$ olsun ve $t = 1/(2R(x))$ adımını alın. O zaman $y = Ax/R(x)$'tir ve adım $x \leftarrow Ax/\lVert Ax \rVert$, yani kuvvet yöntemidir.

::: algorithm alg:ncvx-power (Kuvvet yöntemi) {lean="none: the routine works with floating point numbers and a tolerance, and Mathlib has no specification for its output"}
Girdi: simetrik bir $A$ matrisi, bir $x_0 \ne 0$ başlangıç noktası ve bir $\varepsilon > 0$ toleransı.
1. $x = x_0/\lVert x_0 \rVert$ olsun
2. tekrarlayın:
3. | $y = Ax$ ve $R = x^{\mathsf T} y$ olsun
4. | $\lVert y - R x \rVert \le \varepsilon$ ise $R$ ve $x$ döndürün
5. | $x = y/\lVert y \rVert$ olsun
:::

Satır 4'teki testin baktığı sayı, @eq:ncvx-sphere-gradient gradyanının normunun yarısıdır. `Power` fonksiyonu 3 ile 5 arasındaki satırları yürütür:

```go file=examples/C4/nonconvex/nonconvex.go region=power
y := mul(A, x)
r := proximal.Dot(x, y)
res := 0.0
for i := range y {
    res += (y[i] - r*x[i]) * (y[i] - r*x[i])
}
if math.Sqrt(res) <= tol {
    return r, x, k
}
x = unit(y)
```

@fig:ncvx-rayleigh içindeki matris için baskın özvektör $(1, 1 + \sqrt3, 2 + \sqrt3)$ yönündedir. $\varepsilon = 10^{-12}$ ile $x_0 = (1, 0, 0)$'dan başlayan kuvvet yöntemi $65$ adımdan sonra $R = 4.732050807569$ ile durur, sabit $t = 0.1$ adımlı gradyan çıkışı ise $71$ adımdan sonra durur (`TestPower`). İkisi de özvektörle $10^{-10}$ hatayla uyuşur. Kuvvet yöntemi $v_i$ boyunca olan kısmı her adımda $\lambda_i/\lambda_1$ çarpanıyla küçültür; bu çarpan burada en kötü durumda $3/(3 + \sqrt3) \approx 0.634$'tür.

Eyer noktalarının kararlı manifoldları vardır. $\langle x_0, v_1 \rangle = 0$ olan bir başlangıç $\langle x, v_1 \rangle = 0$ eşitliğini korur ve ayrıca $\langle x_0, v_2 \rangle \ne 0$ ise kuvvet yöntemi $\pm v_2$'ye yakınsar. Bu küme küre üzerinde sıfır ölçülüdür, dolayısıyla rastgele bir başlangıç ondan kaçınır.

## Temel bileşenler analizi

$y_1, \dots, y_m \in \mathbb{R}^n$, ortalaması $\bar y$ olan veriler ve $S$ onların [[sample-covariance|örneklem kovaryans matrisi]] olsun. Birinci [[principal-direction|temel doğrultu]], izdüşürülen verinin $u^{\mathsf T} S u$ varyansını en büyük yapan bir $u$ birim vektörüdür. Bu, $A = S$ ile @thm:ncvx-rayleigh-landscape teoreminin problemidir. Demek ki temel bileşenler analizi, $S$'nin özdeğerleri birbirinden farklı olduğunda iyi huylu olan, dışbükey olmayan bir problemdir ve kuvvet yöntemi onu hemen hemen her başlangıçtan çözer.

## Düşük ranklı çarpanlara ayırma

$M$ bir $m \times n$ matris ve $r \ge 1$ olsun. Rankı en çok $r$ olan bir matrisi, $U$ $m \times r$ ve $V$ $n \times r$ boyutunda olmak üzere $UV^{\mathsf T}$ olarak yazın ve şunu minimize edin:
$$ f(U, V) = \lVert U V^{\mathsf T} - M \rVert_F^2 . $$ {#eq:ncvx-factorization}
Eckart-Young-Mirsky teoremi minimumu verir: kesilmiş $M_r = \sum_{i \le r} \sigma_i u_i v_i^{\mathsf T}$ tekil değer ayrışımı. $f$ fonksiyonu dışbükey değildir ve minimum noktaları yalıtılmış değildir: $(UG, VG^{-\mathsf T})$, tersinir her $r \times r$ $G$ matrisi için aynı değeri verir.

::: proposition prop:ncvx-baldi-hornik (Baldi ve Hornik) {lean="none: Mathlib has no results on the landscape of matrix factorization, and the proof needs the singular value decomposition"}
$M$'nin sıfırdan farklı tekil değerleri birbirinden farklı olsun ve $r$ en çok $M$'nin rankı olsun. @eq:ncvx-factorization fonksiyonunun her $(U, V)$ yerel minimum noktası, $UV^{\mathsf T} = M_r$ olan bir global minimum noktasıdır. Öteki her kritik noktada, $\{1, \dots, r\}$'den farklı ve en çok $r$ indisli bir $I$ kümesi için $UV^{\mathsf T} = \sum_{i \in I} \sigma_i u_i v_i^{\mathsf T}$'dir ve nokta bir eyer noktasıdır.
:::

P. Baldi ve K. Hornik bunu 1989'da, dejenere olmama koşulları altında, $r$ doğrusal birimden oluşan bir gizli katmanı olan ve en küçük karelerle eğitilen bir sinir ağı için ispatladı [@baldi1989]. Ağ, bir $z$ girdisini $UV^{\mathsf T} z$'ye götürür. Örneklem kovaryansı birim matris olan girdilerle hatası, $M$ çıktıların ve girdilerin çapraz kovaryansı olmak üzere, bir sabit farkıyla @eq:ncvx-factorization fonksiyonudur. $m = n = r = 1$ durumu yapıyı gösterir. $f(u, v) = (uv - 1)^2$ fonksiyonunun gradyanı $2(uv - 1)(v, u)$'dur, dolayısıyla kritik noktaları, hepsi global minimum noktası olan $uv = 1$ hiperbolü ve orijindir. Orijindeki Hesse matrisinin satırları $(0, -2)$ ve $(-2, 0)$, özdeğerleri $2$ ve $-2$'dir, dolayısıyla orijin bir kesin eyer noktasıdır. $u = -v$ doğrusu üzerinde gradyan doğru boyuncadır ve küçük adımlar için yineleme orijine doğru gider: bu doğru kararlı manifolddur. @fig:ncvx-factorization içindeki resim yolları gösterir.

::: figure fig:ncvx-factorization {fig=c4-ncvx-factorization width=0.8}
$[-2.2, 2.2]^2$ karesinde $f(u, v) = (uv - 1)^2$ fonksiyonu. Kalın $uv = 1$ hiperbolü global minimum noktalarının kümesidir. İnce eğriler $k = -2$, $-0.75$, $0.25$, $2$ ve $3.5$ için $uv = k$ düzey eğrileridir ve eksenler, orijindeki kesin eyer noktasından geçen $f = 1$ düzeyinin parçasıdır. $[-2, 2]^2$ içindeki on iki rastgele başlangıçtan, $7$ tohumuyla, $0.05$ adımlı gradyan inişinin yollarının hepsi hiperbol üzerinde biter. Yalnızca $u = -v$ doğrusu üzerindeki başlangıçlar eyer noktasına gider.
:::

## Başka iyi huylu problemler

Sinyal işlemenin ve istatistiğin birkaç problemi, veriler rastgele ve bol olduğunda yüksek olasılıkla iyi huyludur. Faz geri kazanımında bir $x \in \mathbb{C}^n$ vektörü, $m$ ölçümün $\lvert a_j^* x \rvert^2$ kare büyüklüklerinden geri kazanılmak istenir. J. Sun, Q. Qu ve J. Wright 2018'de, karmaşık Gauss dağılımlı $a_j$'ler ve $n \log^3 n$ mertebesinde $m$ için en küçük kareler fonksiyonunun yüksek olasılıkla iyi huylu olduğunu ve global minimum noktalarının $x e^{i\phi}$ olduğunu ispatladı [@sun2018]. R. Ge, J. D. Lee ve T. Ma 2016'da, çarpanlara ayrılmış biçimdeki matris tamamlamanın, matris ve örneklem üzerindeki koşullar altında, kötü yerel minimum noktası olmadığını ispatladı [@ge2016]. Doğrusal olmayan birimleri olan bir sinir ağının kaybının genelde kötü yerel minimum noktaları vardır ve gradyan yöntemlerinin büyük ağları neden iyi eğittiği açık bir sorudur.

::: check chk:ncvx-benign
$A = \operatorname{diag}(3, 2, 1)$ olsun. $R$'nin birim küre üzerindeki kritik noktalarını ve $v_2 = (0, 1, 0)$'da $v_1$'e ve $v_3$'e doğru giden büyük çemberler boyunca $R$'nin ikinci türevlerini bulun. $x_0 = (1, 1, 1)/\sqrt3$'ten kuvvet yönteminin bir adımını çalıştırın. $v_2$ boyunca olan kısım, $v_1$ boyunca olan kısma göre, hangi çarpanla küçülür?
:::
