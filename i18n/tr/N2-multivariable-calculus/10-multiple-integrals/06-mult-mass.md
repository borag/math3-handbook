---
title: Alan, hacim ve kütle
source: content/N2-multivariable-calculus/10-multiple-integrals/06-mult-mass.md
source_hash: "fab94364"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bölge üzerindeki integral, her küçük $R$ kutusu için bir tane olmak üzere, küçük katkıları $f(\mathbf{x}) \, v(R)$ toplar. Küçük parçalardan bu yolla oluşturulan her nicelik bir integraldir. $f = 1$ alınırsa bir düzlem bölgesinin alanı ya da bir cismin hacmi elde edilir. $f$ bir yoğunluk olursa kütle elde edilir.

İnce bir levha düzlemin bir $D$ bölgesini doldursun ve $\rho(x, y) > 0$ onun yoğunluğu, yani birim alan başına kütle olsun. $(x, y)$ noktası çevresindeki küçük bir $R$ dikdörtgeninin kütlesi $\rho(x, y) \, v(R)$ değerine yakındır. Bu kütlelerin toplamı $\rho$ için bir Riemann toplamıdır, bu yüzden levhanın kütlesi $m = \iint_D \rho \, dA$ olur. Aynısı $\mathbb{R}^3$ içindeki bir cisim için de geçerlidir; bu durumda yoğunluk birim hacim başına kütledir.

## Kütle merkezi

Bir levha, iğnenin ucu levhanın kütle merkezinin altındaysa, düşmeden iğnenin ucunda durur. Bir çubuğun $x_1$ ve $x_2$ noktalarındaki iki kütle $m_1$ ve $m_2$ için denge noktası $\bar x$, $m_1 (x_1 - \bar x) + m_2 (x_2 - \bar x) = 0$ koşulunu sağlar, yani $\bar x = (m_1 x_1 + m_2 x_2)/(m_1 + m_2)$ olur. Bir levha için toplam bir integrale dönüşür.

::: definition def:centre-of-mass (Kütle merkezi)
$D \subseteq \mathbb{R}^n$ kümesi $v(D) > 0$ olacak şekilde Jordan ölçülebilir olsun ve $\rho$, $D$'nin kapanışında sürekli ve pozitif olsun. $D$'nin $\rho$ yoğunluğuyla kütlesi $m = \int_D \rho$ değeridir. $D$'nin **kütle merkezi** (centre of mass), koordinatları şunlar olan $\bar{\mathbf{x}}$ noktasıdır:
$$ \bar x_i = \frac{1}{m} \int_D x_i \, \rho(\mathbf{x}) \, d\mathbf{x} , \qquad i = 1, \dots, n . $$
$\rho$ sabit olduğunda $\bar{\mathbf{x}}$, $\rho$'ya bağlı değildir ve $D$'nin ağırlık merkezidir.
:::

::: lean def:centre-of-mass
:::

Tanım, her $i$ için $\int_D (x_i - \bar x_i) \rho(\mathbf{x}) \, d\mathbf{x} = 0$ olduğunu söyler: levha, $\bar{\mathbf{x}}$ noktasından geçen ve bir eksene paralel olan her doğru üzerinde dengede durur. $\int_D x_i \rho$ integrali, levhanın $x_i = 0$ düzlemine göre momentidir. Ağırlık merkezi bir ortalamadır: $\bar x_i$, $x_i$ koordinatının $D$ üzerindeki ortalama değeri olan $\frac{1}{v(D)} \int_D x_i$ sayısıdır.

Simetri işi kolaylaştırır. $D$ ve $\rho$'nun $x_1 \mapsto -x_1$ yansımasında değişmediğini varsayın. O zaman $\mathbf{x}$ noktasının ve ayna noktasının $\int_D x_1 \rho$ integraline katkıları birbirini götürür, bu yüzden $\bar x_1 = 0$ olur. İkinci türden bir bölge için bu, tek fonksiyonların $[-q, q]$ üzerindeki integralinin 0 olması gerçeğinin iç integrale uygulanmasıdır.

::: example ex:mult-half-disc (Yarım diskin merkezi)
$D = \{(x, y) : x^2 + y^2 \le 1, \ y \ge 0\}$ bölgesini sabit 1 yoğunluğuyla alın. Alanı, birim diskin alanının yarısı olan $\pi/2$'dir. $x \mapsto -x$ altında simetriktir, bu yüzden $\bar x = 0$ olur. Bölge, $g = 0$ ve $h(x) = \sqrt{1 - x^2}$ ile birinci türdendir, dolayısıyla
$$ \iint_D y \, dA = \int_{-1}^1 \Big( \int_0^{\sqrt{1 - x^2}} y \, dy \Big) dx = \int_{-1}^1 \frac{1 - x^2}{2} \, dx = \frac23 . $$
Buradan $\bar y = \frac{2/3}{\pi/2} = \frac{4}{3\pi} \approx 0.424$ bulunur. Ağırlık merkezi, yarım diskin orta yüksekliği olan $\frac12$'nin altındadır, çünkü @fig:mult-centre-of-mass ile gösterildiği gibi yarım disk alt kısımda daha geniştir.
:::

::: figure fig:mult-centre-of-mass {fig=n2-centre-of-mass width=0.5}
$x^2 + y^2 \le 1$, $y \ge 0$ yarım diski ve ağırlık merkezi $(0, 4/(3\pi)) \approx (0, 0.424)$. Bu biçimdeki bir levha, kesik çizgi boyunca bir bıçak sırtında dengede durur.
:::

## Eylemsizlik momentleri

Bir eksen etrafında dönen bir cisim, dönme hızının değişmesine direnir. Eksenden $r$ uzaklığındaki $\rho \, v(R)$ kütleli küçük bir parça, cisim $\omega$ açısal hızıyla döndüğünde $r\omega$ hızıyla hareket eder, bu yüzden kinetik enerjisi $\frac12 \rho \, v(R) \, r^2 \omega^2$ olur. Parçalar üzerinden toplamak $\frac12 I \omega^2$ verir; burada $I$ aşağıdaki integraldir.

::: definition def:moment-of-inertia (Eylemsizlik momenti)
$D$ ve $\rho$, @def:centre-of-mass içindeki gibi olsun ve $r(\mathbf{x})$, $\mathbf{x}$ noktasının sabit bir doğruya, yani eksene uzaklığı olsun. $D$'nin eksene göre **eylemsizlik momenti** (moment of inertia) şu integraldir:
$$ I = \int_D r(\mathbf{x})^2 \, \rho(\mathbf{x}) \, d\mathbf{x} . $$
:::

::: lean def:moment-of-inertia
:::

$xy$-düzlemindeki bir levha ve orijinden geçen, levhaya dik eksen için $r^2 = x^2 + y^2$ olur.

::: example ex:mult-rectangle-inertia (Dikdörtgen bir levha)
$D = [-a, a] \times [-b, b]$ bölgesini 1 yoğunluğuyla alın, bu durumda kütle $m = 4ab$ olur. Merkezden geçen ve levhaya dik olan eksene göre şu bulunur:
$$ I = \iint_D (x^2 + y^2) \, dA = 2b \int_{-a}^a x^2 \, dx + 2a \int_{-b}^b y^2 \, dy = \frac{4ab}{3} (a^2 + b^2) = \frac{m}{3} (a^2 + b^2) . $$
$a = b$ olan kare bir levha için $I = \frac23 m a^2$ olur.
:::

::: check chk:mult-mass
1. Köşeleri $(0, 0)$, $(1, 0)$ ve $(0, 1)$ olan üçgenin ağırlık merkezini bulun.
2. $[0, 1]^2$ kare levhasının yoğunluğu $\rho(x, y) = x + y$ olsun. Kütlesini ve kütle merkezini bulun.
:::
