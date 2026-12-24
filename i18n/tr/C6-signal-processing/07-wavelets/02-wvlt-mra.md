---
title: "Ayrıntı uzayları"
source: content/C6-signal-processing/07-wavelets/02-wvlt-mra.md
source_hash: "0dc21825"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V_j$, $L^2(\mathbb{R})$'de her $[k 2^{-j}, (k + 1) 2^{-j})$ aralığı üzerinde sabit olan fonksiyonların uzayı olsun. $V_j$ üzerine ortogonal izdüşüm, bu aralıklar üzerinden ortalama değerler alır. $j$, $1$ arttığında uzay büyür ve $V_j$'den $V_{j + 1}$'e adım bir ölçeğin ayrıntılarını ekler (@fig:wvlt-spaces). Mallat ve Meyer, bu uzayların birkaç özelliğinin bir teori için yettiğini gördü.

::: definition def:wvlt-mra (Çok çözünürlüklü analiz) {lean="none: Mathlib has no dilation and translation operators on L^2 of the line as maps on the closed subspaces, so a multiresolution analysis has no short definition there"}
Şu dört özelliği olan, $j \in \mathbb{Z}$ ile indislenmiş $V_j \subseteq L^2(\mathbb{R})$ kapalı alt uzaylarının bir ailesine **çok çözünürlüklü analiz** (multiresolution analysis) denir.

1. Her $j$ için $V_j \subseteq V_{j + 1}$'dir.
2. $f(x)$, ancak ve ancak $f(2x)$, $V_{j + 1}$'deyse $V_j$'dedir.
3. $\bigcap_j V_j = \{0\}$'dır ve $\bigcup_j V_j$, $L^2(\mathbb{R})$'de yoğundur.
4. $k \in \mathbb{Z}$ olmak üzere $\varphi(x - k)$ fonksiyonları $V_0$'ın bir ortonormal tabanı olacak biçimde bir $\varphi \in V_0$ vardır.

$\varphi$ fonksiyonuna ailenin bir **ölçekleme fonksiyonu** (scaling function) denir.
:::

2\. özellik gereğince, $k \in \mathbb{Z}$ olmak üzere $\varphi_{j, k}$ fonksiyonları $V_j$'nin bir ortonormal tabanıdır. $V_j$ üzerine ortogonal izdüşüm için $P_j$ yazarız.

::: figure fig:wvlt-spaces {fig=c6-wvlt-spaces width=0.95}
$[0, 1]$ üzerinde bir fonksiyon (ince) ve Haar ölçekleme fonksiyonu için $V_2$, $V_3$, $V_4$ ve $V_5$ üzerine izdüşümleri (kalın). Her izdüşüm, fonksiyonun $2^{-j}$ uzunluğundaki aralıklar üzerindeki ortalama değerlerini alır. Sıçramanın yakınında hata, her ölçeğin tek bir aralığında büyük kalır.
:::

::: example ex:wvlt-shannon-spaces (İki aile)
1. $\varphi = \mathbf{1}_{[0, 1)}$ ile yukarıdaki basamak fonksiyonları. Bu, Haar'ın çok çözünürlüklü analizidir.
2. $V_j$, hemen her $|\xi| > 2^{j - 1}$ için $\hat f(\xi) = 0$ olan $f \in L^2(\mathbb{R})$ fonksiyonlarının uzayı olsun. @thm:smpl-orthonormal gereğince $\operatorname{sinc}(x - k)$ fonksiyonları $V_0$'ın bir ortonormal tabanıdır. Demek ki $\varphi = \operatorname{sinc}$ bir ölçekleme fonksiyonudur ve bu, Shannon'ın çok çözünürlüklü analizidir. $P_j$ izdüşümü, $2^j$ hızıyla örneklemeden önceki ideal filtredir.
:::

## İnceltme denklemi

$\varphi \in V_0 \subseteq V_1$ olduğundan $\varphi$ fonksiyonu, $V_1$'in $\varphi_{1, n}(x) = \sqrt2 \, \varphi(2x - n)$ tabanının bir bileşimidir. Demek ki şu koşulu sağlayan bir $h \in \ell^2(\mathbb{Z})$ vardır:
$$ \varphi(x) = \sqrt2 \sum_{n \in \mathbb{Z}} h[n] \, \varphi(2x - n) , \qquad h[n] = \langle \varphi_{1, n}, \varphi \rangle . $$ {#eq:wvlt-refinement}
Buna **inceltme denklemi** (refinement equation) denir. Denklem, $\varphi$'nin kendisinin daha küçük kopyalarından oluştuğunu söyler. Haar için $h[0] = h[1] = \frac{1}{\sqrt2}$'dir, çünkü bir kutu iki yarım kutudur. $h$ dizisi bir filtredir ve biz onun frekans yanıtını $\frac{1}{\sqrt2}$ çarpanıyla kullanırız:
$$ m_0(\omega) = \frac{1}{\sqrt2} \, \hat h(\omega) = \frac{1}{\sqrt2} \sum_n h[n] \, e^{-in\omega} . $$ {#eq:wvlt-m0}
Ötelemeler ve ölçek değişiklikleri için olan kurallar gereğince (@prop:ftr-rules) $\varphi(2x - n)$'nin dönüşümü $\frac12 e^{-i\pi n \xi} \hat\varphi(\frac\xi2)$'dir. Kurallar $L^2(\mathbb{R})$ üzerinde de geçerlidir, çünkü @eq:plch-rules için olduğu gibi, iki taraf da $L^2$'de $\varphi$'ye sürekli olarak bağlıdır. Demek ki @eq:wvlt-refinement bir çarpım olur:
$$ \hat\varphi(\xi) = m_0(\pi\xi) \, \hat\varphi\big( \tfrac\xi2 \big) . $$ {#eq:wvlt-refinement-hat}

::: proposition prop:wvlt-refinement (Ortonormal ötelemeler) {lean="none: the orthonormal translates and the refinement equation need the periodization of the Fourier transform on L^2 and the dilation operator, which Mathlib does not have"}
$\varphi \in L^2(\mathbb{R})$ olsun.

1. $k \in \mathbb{Z}$ olmak üzere $\varphi(x - k)$ ötelemeleri ancak ve ancak şu koşulda ortonormaldir:
$$ \sum_{k \in \mathbb{Z}} |\hat\varphi(\xi + k)|^2 = 1 \quad \text{hemen her değer için: } \xi . $$ {#eq:wvlt-orthonormal}
2. Bunlar ortonormalse ve $\varphi$, bir $h \in \ell^2(\mathbb{Z})$ ile @eq:wvlt-refinement denklemini sağlıyorsa şu geçerlidir:
$$ |m_0(\omega)|^2 + |m_0(\omega + \pi)|^2 = 1 \quad \text{hemen her değer için: } \omega . $$ {#eq:wvlt-cmf}
3. Ayrıca $\varphi \in L^1(\mathbb{R})$ ve $|\hat\varphi(0)| = 1$ ise, $k \in \mathbb{Z}$ olmak üzere $\varphi_{j, k}$'lerin kapalı germeleri $V_j$, ölçekleme fonksiyonu $\varphi$ olan bir çok çözünürlüklü analizdir.
:::

::: proof
*Madde 1.* $\varphi(x - k)$ ötelemesinin dönüşümü $e^{-2\pi i k \xi} \hat\varphi(\xi)$'dir. Plancherel teoremi gereğince şu geçerlidir:
$$ \int_{\mathbb{R}} \overline{\varphi(x)} \, \varphi(x - k) \, dx = \int_{\mathbb{R}} |\hat\varphi(\xi)|^2 e^{-2\pi i k\xi} \, d\xi = \int_0^1 F(\xi) \, e^{-2\pi i k \xi} \, d\xi , \qquad F(\xi) = \sum_l |\hat\varphi(\xi + l)|^2 . $$
$F$ fonksiyonunun periyodu $1$'dir ve $F$, $[0, 1]$ üzerinde integrallenebilirdir. Ötelemeler ancak ve ancak $F$'nin $k$ indisli Fourier katsayısı $k = 0$ için $1$ ve $k \ne 0$ için $0$ ise ortonormaldir. @thm:fser-uniqueness gereğince bu, hemen her yerde $F = 1$ demektir.

*Madde 2.* $F$'ye $2\xi$ koyun ve @eq:wvlt-refinement-hat eşitliğini kullanın. $m_0$ fonksiyonunun periyodu $2\pi$'dir, dolayısıyla $l$'si çift sayı olan terimlerin çarpanı $|m_0(2\pi\xi)|^2$, $l$'si tek sayı olanların çarpanı $|m_0(2\pi\xi + \pi)|^2$'dir:
$$ 1 = F(2\xi) = \sum_l \big| m_0(2\pi\xi + \pi l) \big|^2 \, \big| \hat\varphi\big( \xi + \tfrac l2 \big) \big|^2 = |m_0(2\pi\xi)|^2 F(\xi) + |m_0(2\pi\xi + \pi)|^2 F\big( \xi + \tfrac12 \big) . $$
$F$'nin sağdaki iki değeri de $1$'dir.

*Madde 3.* $\varphi_{j, k}$ fonksiyonları $V_j$'nin bir ortonormal tabanıdır, dolayısıyla 2 ve 4 numaralı özellikler sağlanır. @eq:wvlt-refinement gereğince $\varphi_{j, k} = \sum_n h[n] \, \varphi_{j + 1, 2k + n}$'dir, dolayısıyla 1 numaralı özellik sağlanır. 3 numaralı özellik için, yoğun bir kümedeki bütün $f$'ler için $j \to \infty$ iken $P_j f \to f$ ve $j \to -\infty$ iken $P_j f \to 0$ olduğunu göstermek yeter, çünkü $\lVert P_j \rVert \le 1$'dir. O zaman bütün $V_j$'lerde bulunan bir $f$ fonksiyonu için $f = P_j f \to 0$ olur.

Önce $\hat f$ sınırlı olsun, $|\xi| > R$ için $\hat f(\xi) = 0$ olsun ve $2^j \ge 2R$ olsun. Plancherel teoremi gereğince şu geçerlidir:
$$ \langle \varphi_{j, k}, f \rangle = 2^{-j/2} \int_{|\xi| \le 2^{j - 1}} \overline{\hat\varphi(2^{-j} \xi)} \, \hat f(\xi) \, e^{2\pi i k 2^{-j} \xi} \, d\xi . $$
Bunlar, uzunluğu $2^j$ olan bir aralık üzerindeki bir fonksiyonun Fourier katsayılarıdır. Demek ki Parseval özdeşliği şunu verir:
$$ \lVert P_j f \rVert^2 = \sum_k |\langle \varphi_{j, k}, f \rangle|^2 = \int_{\mathbb{R}} |\hat\varphi(2^{-j} \xi)|^2 \, |\hat f(\xi)|^2 \, d\xi . $$ {#eq:wvlt-projection}
Burada 1. madde gereğince $|\hat\varphi| \le 1$'dir ve $\hat\varphi$ süreklidir, $|\hat\varphi(0)| = 1$'dir. Baskın yakınsaklık gereğince $j \to \infty$ iken $\lVert P_j f \rVert^2 \to \lVert f \rVert^2$ olur, dolayısıyla $\lVert f - P_j f \rVert^2 = \lVert f \rVert^2 - \lVert P_j f \rVert^2 \to 0$'dır.

Şimdi $f$, $[-R, R]$ dışında $0$ olsun ve $2^j R < \frac12$ olsun. Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ \lVert P_j f \rVert^2 \le \lVert f \rVert^2 \sum_k \int_{-R}^R |\varphi_{j, k}(x)|^2 \, dx = \lVert f \rVert^2 \sum_k \int_{-2^j R}^{2^j R} |\varphi(y - k)|^2 \, dy . $$
Toplam, $|\varphi|^2$'nin, $\mathbb{Z}$'ye uzaklığı en çok $2^j R$ olan noktalar üzerinden integralidir. Baskın yakınsaklık gereğince $j \to -\infty$ iken $0$'a yakınsar.
:::

3\. maddedeki iki fonksiyon sınıfı da $L^2(\mathbb{R})$'de yoğundur. @eq:wvlt-cmf eşitliği yalnızca filtre üzerinde bir koşuldur. Böyle filtreleri mühendisler dalgacıklardan önce biliyordu.

::: definition def:wvlt-conjugate-mirror (Eşlenik ayna filtresi)
$m_0 = \frac{1}{\sqrt2} \hat h$, @eq:wvlt-cmf eşitliğini sağlıyorsa bir $h \in \ell^2(\mathbb{Z})$ dizisine **eşlenik ayna filtresi** (conjugate mirror filter) denir.
:::

::: lean def:wvlt-conjugate-mirror
:::

Filtre katsayıları cinsinden @eq:wvlt-cmf, $h$'nin, çift sayılar kadar ötelemelerine ortogonal olduğunu söyler:
$$ \sum_n \overline{h[n]} \, h[n + 2k] = \begin{cases} 1 & k = 0 , \\ 0 & k \ne 0 . \end{cases} $$ {#eq:wvlt-cmf-taps}
Gerçekten sol taraf, indisin işareti dışında, $|\hat h|^2$'nin $2k$ indisli Fourier katsayısıdır. $|\hat h(\omega)|^2 + |\hat h(\omega + \pi)|^2$ toplamı tam olarak indisi çift sayı olan katsayıları tutar ve onları ikiyle çarpar.

$h$, sonlu sayıda katsayısı olan bir eşlenik ayna filtresiyse ve $\hat\varphi$ sürekli ve $\hat\varphi(0) \ne 0$ ise, $\xi = 0$'da @eq:wvlt-refinement-hat şunu verir:
$$ m_0(0) = 1 , \qquad \sum_n h[n] = \sqrt2 , \qquad m_0(\pi) = 0 , $$ {#eq:wvlt-sum}
burada son değer @eq:wvlt-cmf eşitliğinden gelir. Demek ki $h$ yavaş sinyalleri geçirir ve $\pi$ frekansını durdurur. Bir alçak geçiren filtredir.

::: example ex:wvlt-hat (Şapka fonksiyonu)
$\varphi(x) = \max(0, 1 - |x - 1|)$, yani $[0, 2]$ üzerinde bir şapka olsun. Bir çizim, bunun, genişliği yarısı kadar olan üç şapkadan oluştuğunu gösterir:
$$ \varphi(x) = \tfrac12 \varphi(2x) + \varphi(2x - 1) + \tfrac12 \varphi(2x - 2) , \qquad h = \tfrac{1}{2\sqrt2} \, (1, 2, 1) . $$
Demek ki $\varphi$, $m_0(\omega) = \big( \frac{1 + e^{-i\omega}}{2} \big)^2$ ile bir inceltme denklemi sağlar. Ama
$$ |m_0(\omega)|^2 + |m_0(\omega + \pi)|^2 = \cos^4 \tfrac\omega2 + \sin^4 \tfrac\omega2 = 1 - \tfrac12 \sin^2 \omega , $$
olduğundan ötelemeler ortonormal değildir. Gerçekten $\lVert \varphi \rVert^2 = \frac23$ ve $\int \varphi(x) \varphi(x - 1) \, dx = \frac16$'dır. $F(\xi) = \frac23 + \frac13 \cos 2\pi\xi$ toplamı $\frac13$ ile $1$ arasındadır. Dönüşümü $\hat\varphi/\sqrt F$ olan fonksiyonun ötelemeleri 1. madde gereğince ortonormaldir, ama bu fonksiyonun, dışında $0$ olduğu sınırlı bir aralık yoktur.
:::

::: check chk:wvlt-mra
1. Haar ailesinde $\mathbf{1}_{[1/4, 1)}$ hangi $j$'ler için $V_j$'dedir?
2. $\operatorname{sinc}$ ölçekleme fonksiyonu için $m_0$ ve $h$ nedir?
3. $h = (\frac12, \frac12, \frac12, -\frac12)$ bir eşlenik ayna filtresi midir? $\sum_n h[n] = \sqrt2$ midir?
:::
