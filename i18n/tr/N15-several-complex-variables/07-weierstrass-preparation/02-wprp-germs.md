---
title: "Filizler ve iyi koordinatlar"
source: content/N15-several-complex-variables/07-weierstrass-preparation/02-wprp-germs.md
source_hash: "8ad3221e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önceki kısmın tersinir $u$ çarpanı yalnızca $0$ yakınında holomorftur ve ne kadar yakında olduğu $f$'ye bağlıdır. Her fonksiyon için yeni bir polidiske ad vermek istemiyoruz. Bu yüzden filizlerle çalışırız: iki fonksiyon, noktanın yakınında uyuşuyorsa aynı filizdir.

::: definition def:wprp-germ (Filizler halkası) {lean="none: the ring of germs of analytic functions is not a named object of Mathlib"}
$a \in \mathbb{C}^n$ olsun. Açık bir $U \ni a$ kümesi ve bir $f \in \mathcal{O}(U)$ ile bütün $(U, f)$ ikililerini ele alın. $a$'nın $U \cap V$ içindeki bir komşuluğu üzerinde $f = g$ ise $(U, f)$ ve $(V, g)$ ikilileri $a$'da aynı [[germ|filizi]] tanımlar. $a$'daki filizler, fonksiyonların toplamı ve çarpımıyla, bir $\mathcal{O}_{n, a}$ halkası oluşturur. Bu, $a$'daki **holomorf fonksiyon filizlerinin halkası**dır (ring of germs of holomorphic functions). $\mathcal{O}_{n, 0}$ için $\mathcal{O}_n$ yazarız ve $\mathcal{O}_0 = \mathbb{C}$'dir.
:::

Bir $f$ filizinin $a$ noktasında bir $f(a)$ değeri vardır, ama başka bir noktada değeri yoktur. Bir fonksiyon ve onun filizi için aynı harfi kullanırız; ikisinin birlikte geçtiği yerde $f$'nin $a$'daki filizi için $f_a$ yazarız. $z \mapsto z - a$ dönüşümü $\mathcal{O}_{n, a}$'yı $\mathcal{O}_n$ ile özdeşleştirir, dolayısıyla yalnızca $\mathcal{O}_n$'yi inceleriz. $\mathcal{O}_{n - 1}$'deki bir filiz $z'$'nin bir fonksiyonudur. Aynı zamanda $\mathcal{O}_n$'de, $z_n$'ye bağlı olmayan bir filizdir. Bu yolla $\mathcal{O}_{n - 1} \subseteq \mathcal{O}_n$'dir.

::: proposition prop:wprp-ring (Filizler halkasının ilk özellikleri) {lean="none: rests on def:wprp-germ"}
1. Bir filizi $0$'daki Taylor serisi belirler. Bu, $\mathcal{O}_n$'yi, $0$ merkezli bir polidiskte yakınsayan bütün $\sum c_\nu z^\nu$ kuvvet serilerinin $\mathbb{C}\{z_1, \dots, z_n\}$ halkası yapar.
2. Bir $f$ filizi ancak ve ancak $f(0) \ne 0$ ise $\mathcal{O}_n$'nin tersinir bir elemanıdır.
3. $\mathcal{O}_n$ bir [[local-ring|yerel halkadır]]. Maksimal ideali $\mathfrak{m}_n = \{f : f(0) = 0\}$'dır ve $z_1, \dots, z_n$ ile üretilir. $\mathfrak{m}_n^k$ kuvveti, derecesi $k$'den küçük terimi olmayan serilerden oluşur.
4. $\mathcal{O}_n$ bir tamlık bölgesidir.
:::

::: proof
1. @thm:hsev-taylor gereğince $0$ yakınında holomorf olan bir fonksiyon, bir polidiskte, Taylor serisinin toplamıdır. Demek ki seri filizi belirler. @lem:hsev-termwise gereğince yakınsak bir kuvvet serisinin toplamı holomorf bir fonksiyondur.
2. $fg = 1$ ise $f(0)g(0) = 1$'dir. $f(0) \ne 0$ ise $f$'nin $0$ yakınında sıfırı yoktur ve $1/f$ orada holomorftur.
3. 2\. madde gereğince tersinir olmayan filizler $\mathfrak{m}_n$ idealini oluşturur. Demek ki bu ideal, $\mathcal{O}_n$'den farklı her ideali içerir. $k \ge 1$ olsun ve $f = \sum c_\nu z^\nu$'nün yalnızca derecesi $\ge k$ olan terimleri olsun. $c_\nu \ne 0$ olan her $\nu$ üssünü, $|\mu| = k$ olan bir $\mu \le \nu$ üssüne verin. Bu, $f$'yi sonlu sayıda $z^\mu g_\mu$ toplamına ayırır. $g_\mu$ serisi, $0$ yakınında $f$'nin mutlak yakınsadığı ve hiçbir koordinatı sıfır olmayan her noktada yakınsar, dolayısıyla bir polidiskte yakınsar. Demek ki $f \in \mathfrak{m}_n^k$'dir ve $k = 1$ için $z^\mu$ tek terimlileri koordinatlardır. Öteki yönde, $0$'daki değeri $0$ olan $k$ tane filizin çarpımının, derecesi $k$'den küçük terimi yoktur.
4. Bu, aşağıdaki @eq:wprp-order eşitliğinden çıkar.
:::

$f \ne 0$ bir filiz olsun. Aynı dereceden terimleri toplayın: $f_m$, $m$. dereceden homojen bir polinom olmak üzere $f = \sum_{m \ge 0} f_m$. $f_m \ne 0$ olan en küçük $m$'ye $f$'nin *mertebesi*, $\operatorname{ord} f$, bu $f_m$'ye de $f$'nin *ilk kısmı* denir. $\operatorname{ord} 0 = \infty$ koyarız. $f$ ve $g$'nin ilk kısımları $p$ ve $q$ ise $pq$ çarpımı $0$ değildir, çünkü polinomlar bir tamlık bölgesi oluşturur. Bu çarpım, $fg$'nin en düşük dereceli kısmıdır. Demek ki şu geçerlidir:

$$ \operatorname{ord}(fg) = \operatorname{ord} f + \operatorname{ord} g . $$ {#eq:wprp-order}

Özel olarak, $0$ olmayan iki filizin çarpımı $0$ değildir.

## Bir değişkene göre düzenli

Bir filize, $z'$ bir parametre olmak üzere, son $z_n$ değişkeninin bir fonksiyonu olarak bakmak istiyoruz. $z' = 0$ için bu fonksiyon özdeş olarak sıfır olmamalıdır.

::: definition def:wprp-regular ($k$. mertebeden düzenli) {lean="none: rests on def:wprp-germ"}
$z_n \mapsto f(0, z_n)$ fonksiyonunun $0$'daki sıfırının mertebesi tam olarak $k$ ise $f \in \mathcal{O}_n$ filizine **bir değişkene göre düzenli filiz** (germ regular in a variable), burada $z_n$'ye göre düzenli filiz denir ve $z_n$'ye göre mertebesi $k$'dir. $k = 0$ değeri $f(0) \ne 0$ demektir, dolayısıyla o zaman $f$ tersinirdir.
:::

$e^w - 1 - w + z$'nin filizi $w$'ye göre 2. mertebeden, $z$'ye göre 1. mertebeden düzenlidir. Filiz olarak mertebesi 1'dir. $z_n$'ye göre mertebe hiçbir zaman $\operatorname{ord} f$'den küçük değildir, çünkü $f(0, z_n)$ bir $z_n^k$ terimi içerir. $f = gh$ ise $f(0, z_n) = g(0, z_n)h(0, z_n)$'dir. Demek ki $f$, ancak ve ancak $g$ ve $h$ $z_n$'ye göre düzenliyse $z_n$'ye göre düzenlidir ve mertebeler toplanır.

$zw$ filizi ne $w$'ye ne de $z$'ye göre düzenlidir, çünkü iki eksen üzerinde de sıfırdır. Yeni bir $z^*$ koordinatı ile $z = z^* + w$ koyun. O zaman $zw = z^*w + w^2$'dir ve bu, $w$'ye göre 2. mertebeden düzenlidir. Yeni $w$-ekseni $z^* = 0$, eski $z = w$ doğrusudur ve $zw$ bu doğru üzerinde özdeş olarak $0$ değildir. @fig:wprp-regular bu seçimi gösterir.

::: figure fig:wprp-regular {fig=n15-wprp-regular width=1.0}
Solda: $zw$'nin sıfır kümesi $w$-ekseninin yönünü içerir. $v$ yönü onunla yalnızca $0$'da kesişir. Sağda: $z = w^2$ eğrisi ve $0$'da iki yön. Eğrinin mertebesi 1'dir. $v$ yönünde fonksiyonun 1. mertebeden, teğetin yönünde 2. mertebeden bir sıfırı vardır.
:::

::: lemma lem:wprp-regular (Sonlu sayıda filiz için ortak bir koordinat değişimi) {lean="none: rests on def:wprp-regular"}
$f_1, \dots, f_m \in \mathcal{O}_n$, $0$ olmayan filizler, ilk kısımları da $p_1, \dots, p_m$ olsun. $p = p_1 \cdots p_m$ olsun; bu, $0$ olmayan homojen bir polinomdur.

1. $L$, $\mathbb{C}^n$'nin tersinir bir doğrusal dönüşümü ve $v = L(0, \dots, 0, 1)$ olsun. $p(v) \ne 0$ ise her $f_j \circ L$ filizi $z_n$'ye göre düzenlidir ve mertebesi $\operatorname{ord} f_j$'dir.
2. $b \in \mathbb{C}^{n - 1}$'in $p(b, 1)$ polinomu $0$ değildir. $p(b, 1) \ne 0$ olan her $b$ için $L_b(z', z_n) = (z' + z_nb, z_n)$ dönüşümünün 1. maddedeki özelliği vardır. $0$'ın her komşuluğunda böyle $b$'ler vardır.
:::

::: proof
1. $z_n \mapsto f_j(L(0, z_n)) = f_j(z_nv)$ fonksiyonunun, $f_j$'nin $(f_j)_m$ homojen kısımlarıyla, $\sum_m (f_j)_m(v) \, z_n^m$ açılımı vardır. $m < \operatorname{ord} f_j$ olan terimler $0$'dır. $m = \operatorname{ord} f_j$ için katsayı $p_j(v)$'dir ve $p(v) \ne 0$ olduğundan $0$ değildir.
2. $d$. dereceden homojen bir polinom, $z_n \ne 0$ için, $p(z', z_n) = z_n^d \, p(z'/z_n, 1)$'dir. $p(b, 1)$ bütün $b$'ler için $0$ olsaydı $p$, $z_n \ne 0$ için ve süreklilikle her yerde sıfır olurdu. Burada $L_b(0, 1) = (b, 1)$'dir. @thm:hsev-identity gereğince $0$ olmayan bir polinomun sıfırları, boş olmayan hiçbir açık küme içermez. Demek ki $b$ istediğimiz kadar küçük olabilir.
:::

$f \mapsto f \circ L$ dönüşümü $\mathcal{O}_n$ halkasının bir otomorfizmasıdır ve tersi $f \mapsto f \circ L^{-1}$'dir. Demek ki halka üzerine, doğrusal bir koordinat değişiminden sonra geçerli olan bir ifade ondan önce de geçerlidir.

::: check chk:wprp-germs
1. $\mathcal{O}_2$'deki $z$, $w^3 + zw$, $z + w$, $e^{zw}$ filizlerinden hangileri $w$'ye göre düzenlidir ve mertebeleri nedir?
2. $f = z^2 - w^2$ olsun. $f \circ L_b$ hangi $b$'ler için $w$'ye göre 2. mertebeden düzenlidir?
:::
