---
title: Yay uzunluğuyla yeniden parametrizasyon
source: content/N2-multivariable-calculus/03-curves/03-cur-arc-parameter.md
source_hash: "5f2b0a78"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yolun şekli, onun üzerinde ne kadar hızlı gittiğimize bağlı değildir. Bir eğrinin hız vektörü ise bu hıza bağlıdır. Bu kısımda ikisini birbirinden ayırırız: parametreyi hız 1 olacak biçimde değiştiririz ve parametre eğri boyunca alınan uzaklık olur.

::: definition def:reparametrization (Yeniden parametrizasyon)
$\boldsymbol{\gamma} \colon I \to \mathbb{R}^n$, $C^1$ sınıfından bir eğri olsun. $\varphi \colon J \to I$ de iki aralık arasında $C^1$ sınıfından birebir örten bir fonksiyon olsun ve her $u \in J$ için $\varphi'(u) \ne 0$ olsun. $\boldsymbol{\delta} = \boldsymbol{\gamma} \circ \varphi \colon J \to \mathbb{R}^n$ eğrisine $\boldsymbol{\gamma}$ eğrisinin bir **yeniden parametrizasyon**u (reparametrization) denir. Bu yeniden parametrizasyon $\varphi' > 0$ ise yönü korur, $\varphi' < 0$ ise yönü tersine çevirir.
:::

::: lean def:reparametrization
:::

İki eğrinin izi aynıdır. Zincir kuralına göre $\boldsymbol{\delta}$ eğrisinin hız vektörü $\boldsymbol{\delta}'(u) = \varphi'(u) \, \boldsymbol{\gamma}'(\varphi(u))$ olur; bu, $\boldsymbol{\gamma}$ eğrisinin aynı noktadaki hız vektörünün bir katıdır. Bu yüzden teğet doğrusu değişmez ve regüler bir eğrinin yeniden parametrizasyonu da regülerdir. $\varphi'$ sürekli olduğundan ve hiçbir yerde 0 olmadığından, ara değer teoremine göre $J$ üzerinde işareti değişmez.

::: proposition prop:cur-length-invariant (Uzunluk parametreye bağlı değildir)
Kapalı bir aralık üzerinde tanımlı, $C^1$ sınıfından bir $\boldsymbol{\gamma}$ eğrisinin her $\boldsymbol{\delta} = \boldsymbol{\gamma} \circ \varphi$ yeniden parametrizasyonunun uzunluğu $\boldsymbol{\gamma}$ eğrisinin uzunluğuna eşittir.
:::

::: proof
$\varphi \colon [c, d] \to [a, b]$ yönü korusun; yani $\varphi' > 0$, $\varphi(c) = a$ ve $\varphi(d) = b$ olsun. @thm:arc-length-integral ve N1'deki değişken değiştirme kuralı (@thm:substitution) gereğince
$$ L(\boldsymbol{\delta}) = \int_c^d \lVert \boldsymbol{\gamma}'(\varphi(u)) \rVert \, \varphi'(u) \, du = \int_a^b \lVert \boldsymbol{\gamma}'(t) \rVert \, dt = L(\boldsymbol{\gamma}) . $$
$\varphi' < 0$ ise $|\varphi'| = -\varphi'$ olur, uçlar yer değiştirir ve aynı hesap aynı sonucu verir.
:::

::: lean prop:cur-length-invariant
:::

## Yay uzunluğu fonksiyonu

$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ regüler bir eğri olsun. Eğrinin **yay uzunluğu fonksiyonu** (arc length function), eğri boyunca başlangıçtan itibaren alınan yolu ölçer:
$$ s(t) = \int_a^t \lVert \boldsymbol{\gamma}'(u) \rVert \, du , \qquad a \le t \le b . $$ {#eq:cur-arc-length-function}
@thm:arc-length-integral gereğince $s(t)$, $\boldsymbol{\gamma}$ eğrisinin $[a, t]$ üzerindeki uzunluğudur. N1'deki birinci temel teorem (@thm:ftc-first) $s'(t) = \lVert \boldsymbol{\gamma}'(t) \rVert$ verir ve eğri regüler olduğundan bu pozitiftir. Böylece $s$, $s(a) = 0$ değerinden eğrinin uzunluğu olan $s(b) = L$ değerine kadar artar.

::: definition def:unit-speed (Birim hız)
$C^1$ sınıfından bir $\boldsymbol{\beta}$ eğrisi için her $s$ değerinde $\lVert \boldsymbol{\beta}'(s) \rVert = 1$ ise eğriye **birim hız**lı (unit speed) ya da yay uzunluğuyla parametrize edilmiş eğri denir.
:::

::: lean def:unit-speed
:::

$[0, L]$ üzerinde birim hızlı bir eğride, $s_0$ ile $s_1$ arasındaki parçanın uzunluğu $\int_{s_0}^{s_1} 1 \, ds = s_1 - s_0$ olur. Bu durumda parametre, bir yol boyunca dikilmiş kilometre taşları gibi, eğri boyunca alınan uzaklıktır.

::: theorem thm:arc-length-parametrization (Yay uzunluğuyla yeniden parametrizasyon) {lean="none: the proof needs a C^1 inverse of the arc length function, and it is long"}
$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$, uzunluğu $L$ olan regüler bir eğri ve $s$ onun yay uzunluğu fonksiyonu olsun. O zaman $s$, $[a, b]$ aralığından $[0, L]$ aralığına birebir örten bir fonksiyondur, $t = s^{-1}$ tersi $C^1$ sınıfındandır ve
$$ \boldsymbol{\beta}(\sigma) = \boldsymbol{\gamma}(t(\sigma)) , \qquad 0 \le \sigma \le L , $$
yeniden parametrizasyonu birim hızlıdır.
:::

::: proof
$s$ fonksiyonu süreklidir ve $s' > 0$ olduğundan artandır, dolayısıyla $[a, b]$ aralığından $[0, L]$ aralığına birebir örtendir. Ters fonksiyonun türevi üzerine teorem (@thm:inverse-derivative) gereğince $t$ tersi türevlenebilirdir ve türevi şudur:
$$ t'(\sigma) = \frac{1}{s'(t(\sigma))} = \frac{1}{\lVert \boldsymbol{\gamma}'(t(\sigma)) \rVert} , $$
bu da sürekli fonksiyonların bileşkesi olarak süreklidir. Yani $t$ fonksiyonu $C^1$ sınıfındandır ve $t' > 0$ olur; dolayısıyla $\boldsymbol{\beta}$ yönü koruyan bir yeniden parametrizasyondur. Zincir kuralına göre şu eşitlik geçerlidir:
$$ \lVert \boldsymbol{\beta}'(\sigma) \rVert = \lVert \boldsymbol{\gamma}'(t(\sigma)) \rVert \, t'(\sigma) = 1 . $$
:::

Yeni parametre $\sigma$, başlangıçtan alınan uzaklık olan $s(t)$ değeridir ve bundan sonra onu da $s$ ile yazarız. Regüler bir eğrinin, her başlangıç ve yön seçimi için yay uzunluğuyla tek bir parametrizasyonu vardır: @exr:cur-unit-speed-unique alıştırması, aynı eğrinin birim hızlı iki parametrizasyonunun birbirinden bir $s \mapsto \pm s + c$ dönüşümüyle elde edildiğini gösterir.

::: example ex:cur-arc-length-examples (Yay uzunluğuyla eğriler)
1. $(r\cos t, r\sin t)$ çemberinin hızı $r$'dir, bu yüzden $s = rt$ ve $\boldsymbol{\beta}(s) = (r\cos(s/r), r\sin(s/r))$ olur.
2. $(r\cos t, r\sin t, ct)$ helisinin hızı $w = \sqrt{r^2 + c^2}$'dir, bu yüzden $s = wt$ ve $\boldsymbol{\beta}(s) = \big( r\cos(s/w), \, r\sin(s/w), \, cs/w \big)$ olur.
3. $\boldsymbol{\gamma}(t) = (e^t\cos t, e^t\sin t)$ spiralinin hızı $\sqrt{2} \, e^t$'dir, bu yüzden $t = 0$'dan başlayarak $s(t) = \sqrt{2}(e^t - 1)$ olur. Tersi $t = \ln(1 + s/\sqrt{2})$'dir ve $\boldsymbol{\beta}(s) = (1 + s/\sqrt{2}) \big( \cos\ln(1 + s/\sqrt{2}), \, \sin\ln(1 + s/\sqrt{2}) \big)$ olur.
:::

::: pitfall pit:cur-arc-length-explicit (Yay uzunluğu parametresi nadiren açık biçimde yazılır)
$(t, t^2)$ parabolü için yay uzunluğu fonksiyonu $s(t) = \tfrac{1}{2} t\sqrt{1 + 4t^2} + \tfrac{1}{4}\ln\big(2t + \sqrt{1 + 4t^2}\big)$'dir ve onun tersini veren, temel fonksiyonlardan oluşan bir formül yoktur. Elips için $s$ fonksiyonunun kendisi bile temel fonksiyonlarla ifade edilemez. Bu yüzden örneklerde verilen parametreyle hesap yaparız, yay uzunluğu parametresini ise tanımlarda ve ispatlarda kullanırız. Bir sonraki kısım eğriliği yay uzunluğu parametresiyle tanımlar, sonra herhangi bir parametre için formüller verir.
:::

::: remark rem:cur-regular-needed (Eğri neden regüler olmalıdır)
$[-1, 1]$ üzerinde $\boldsymbol{\gamma}(t) = (t^3, t^3)$ eğrisi köşegenin bir parçasını çizer ve $(3t^2, 3t^2)$ hız vektörü $t = 0$ anında $\mathbf{0}$ olur. $t = 0$'dan başlayan yay uzunluğu fonksiyonu $s = \sqrt{2} \, t^3$'tür, yani $t = (s/\sqrt{2})^{1/3}$ olur ve bu fonksiyonun $s = 0$ noktasında türevi yoktur. Birim hızlı $(s/\sqrt{2}, s/\sqrt{2})$ parametrizasyonu burada yine de vardır, ama @def:reparametrization anlamında bir yeniden parametrizasyon değildir. Sivri uçlarında duran sikloitte birim teğet orada sıçrar ve bir sivri ucun yakınında $C^1$ sınıfından hiçbir birim hızlı parametrizasyon yoktur.
:::

::: check chk:cur-arc-parameter
1. $(3\cos t, 3\sin t, 4t)$ eğrisinin $t = 0$'dan başlayan yay uzunluğu fonksiyonunu ve yay uzunluğuyla parametrizasyonunu bulun.
2. $t \ge 0$ için $\boldsymbol{\gamma}(t) = (\cos t^2, \sin t^2)$ eğrisi, $u \ge 0$ için $(\cos u, \sin u)$ çemberinin bir yeniden parametrizasyonu mudur? Regüler midir?
:::
