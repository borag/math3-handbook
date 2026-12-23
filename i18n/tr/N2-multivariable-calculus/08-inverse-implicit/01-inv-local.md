---
title: Yerel tersinirlik
source: content/N2-multivariable-calculus/08-inverse-implicit/01-inv-local.md
source_hash: "28d9c31c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Cevabın tam olduğu doğrusal dönüşümlerle başlıyoruz. $T \colon \mathbb{R}^n \to \mathbb{R}^n$ doğrusal olsun ve matrisi $A$ olsun. A1'deki tersinir matris teoremine (@thm:invertible-matrix) göre şu ifadeler denktir: $T$ birebirdir, $T$ örtendir, $A$ tersinirdir, $\det A \ne 0$. Bu durumda ters dönüşüm doğrusaldır ve matrisi $A^{-1}$'dir. $\mathbf{x} \mapsto \mathbf{c} + A\mathbf{x}$ biçimindeki bir afin dönüşüm de aynı koşulda tersinirdir ve tersi $\mathbf{y} \mapsto A^{-1}(\mathbf{y} - \mathbf{c})$'dir.

Doğrusal bir dönüşüm için koşul globaldir: $A$ tersinirse $T$, bütün $\mathbb{R}^n$ uzayını kendisine götüren birebir örten bir dönüşümdür. Yalnızca türevlenebilir olan bir dönüşüm bir noktanın yakınında doğrusal bir dönüşüme yakındır ve ancak o noktanın yakınında bir ters bekleyebiliriz. Bu kısım böyle bir yerel tersin adını koyar ve onun için gereken bir koşulu bulur.

## Difeomorfizmalar

Türevlenebilir bir dönüşümün tersi türevlenebilir olmak zorunda değildir. $x \mapsto x^3$ fonksiyonu $\mathbb{R}$'yi $\mathbb{R}$ üzerine götüren birebir örten bir dönüşümdür ama tersi olan $y \mapsto y^{1/3}$ fonksiyonunun $0$'da türevi yoktur. Dönüşümün kendisi kadar iyi tersler istiyoruz.

::: definition def:local-diffeomorphism (Yerel difeomorfizma)
$V$ ve $W$, $\mathbb{R}^n$'nin açık kümeleri olsun. Bir $\mathbf{f} \colon V \to W$ dönüşümü birebir örtense, $C^1$ sınıfındaysa ve $\mathbf{f}^{-1} \colon W \to V$ ters dönüşümü de $C^1$ sınıfındaysa, $\mathbf{f}$'ye $V$'nin $W$ üzerine bir difeomorfizması denir.

$U \subseteq \mathbb{R}^n$ açık olsun, $\mathbf{f} \colon U \to \mathbb{R}^n$ $C^1$ sınıfında olsun ve $\mathbf{a} \in U$ olsun. $\mathbf{a} \in V$ ve $\mathbf{f}(\mathbf{a}) \in W$ olacak biçimde $V \subseteq U$ ve $W$ açık kümeleri varsa ve $\mathbf{f}$'nin $V$'ye kısıtlaması $V$'nin $W$ üzerine bir difeomorfizması ise, $\mathbf{f}$ dönüşümü $\mathbf{a}$ noktasında bir **yerel difeomorfizma**dır (local diffeomorphism).
:::

::: lean def:local-diffeomorphism
:::

$\mathbf{f}$'nin $V$'ye kısıtlamasının tersi, $\mathbf{f}$'nin $\mathbf{a}$ yakınındaki bir yerel tersidir. $\mathbb{R}^n$'nin tersinir bir afin dönüşümü, $\mathbb{R}^n$'nin kendi üzerine bir difeomorfizmasıdır, çünkü hem dönüşümün hem de tersinin Jacobi matrisleri sabittir. $x^3$ fonksiyonu $C^1$ sınıfında birebir örten bir dönüşümdür ama $\mathbb{R}$'nin kendi üzerine bir difeomorfizması değildir ve $0$'da yerel difeomorfizma da değildir.

## Zincir kuralından bir koşul

$\mathbf{f}$'nin türevlenebilir bir tersi $\mathbf{g}$ varsa $\mathbf{g} \circ \mathbf{f}$ birim dönüşümdür ve zincir kuralı bunu Jacobi matrisleri için bir denkleme çevirir. Bu, N1'deki $(f^{-1})'(f(a)) = 1/f'(a)$ kuralının (@thm:inverse-derivative) matrislerle yazılışıdır.

::: proposition prop:inverse-derivative-rn (Bir tersin türevi)
$V$ ve $W$, $\mathbb{R}^n$'nin açık kümeleri olsun ve $\mathbf{f} \colon V \to W$, tersi $\mathbf{g} \colon W \to V$ olan birebir örten bir dönüşüm olsun. $\mathbf{a} \in V$ ve $\mathbf{b} = \mathbf{f}(\mathbf{a})$ olsun. $\mathbf{f}$ dönüşümü $\mathbf{a}$ noktasında ve $\mathbf{g}$ dönüşümü $\mathbf{b}$ noktasında türevlenebilirse $D\mathbf{f}(\mathbf{a})$ matrisi tersinirdir ve
$$ D\mathbf{g}(\mathbf{b}) = D\mathbf{f}(\mathbf{a})^{-1} . $$ {#eq:inv-inverse-derivative}
:::

::: proof
$V$ içindeki bütün $\mathbf{x}$ için $\mathbf{g}(\mathbf{f}(\mathbf{x})) = \mathbf{x}$ olur. $\mathbf{f}$, $\mathbf{a}$ noktasında ve $\mathbf{g}$, $\mathbf{f}(\mathbf{a})$ noktasında türevlenebilirdir, bu yüzden zincir kuralı (@thm:chain-rule-rn) $D\mathbf{g}(\mathbf{b}) \, D\mathbf{f}(\mathbf{a}) = I$ eşitliğini verir; burada $I$, birim dönüşümün Jacobi matrisidir. Aynı biçimde $W$ üzerinde $\mathbf{f}(\mathbf{g}(\mathbf{y})) = \mathbf{y}$ eşitliği $D\mathbf{f}(\mathbf{a}) \, D\mathbf{g}(\mathbf{b}) = I$ verir. Böylece iki kare matris birbirinin tersidir.
:::

::: lean prop:inverse-derivative-rn
:::

Demek ki bir dönüşümün $\mathbf{a}$ yakınında türevlenebilir bir yerel tersi yalnızca $\det D\mathbf{f}(\mathbf{a}) \ne 0$ ise olabilir. Bu determinant, Bölüm 5'teki Jacobi determinantıdır. $x^3$ için $0$ noktasında türev $0$'dır ve ters $0$'da türevlenebilir olamaz. Önerme, koşulun yeterli olduğunu söylemez. @sec:inv-inverse kısmındaki ters fonksiyon teoremi, koşulun $C^1$ sınıfındaki dönüşümler için yeterli olduğunu söyler.

## Düzlemde örnekler

Sıradaki örnekler determinantın neyi söylediğini ve neyi söylemediğini gösterir.

::: example ex:inv-square-map (Kare dönüşümü)
$\mathbf{f}(x, y) = (x^2 - y^2, \ 2xy)$ olsun. $z = x + iy$ ile bu, $z \mapsto z^2$ dönüşümüdür, çünkü $(x + iy)^2 = x^2 - y^2 + 2ixy$. Jacobi matrisi ve determinantı şunlardır:
$$ D\mathbf{f}(x, y) = \begin{bmatrix} 2x & -2y \\ 2y & 2x \end{bmatrix}, \qquad \det D\mathbf{f}(x, y) = 4(x^2 + y^2) . $$
Determinant yalnızca orijinde sıfırdır. Diğer her noktanın yakınında bir yerel ters vardır; @fig:inv-local-inverse içindeki resim bunu gösterir. $\mathbf{a} = (1, 0.5)$ çevresindeki küçük bir $V$ karesi, $\mathbf{f}(\mathbf{a}) = (0.75, 1)$ çevresindeki eğri bir $W$ bölgesi üzerine birebir gider. Ama $\mathbf{f}(-x, -y) = \mathbf{f}(x, y)$ olduğundan $-V$ karesi de aynı $W$ bölgesi üzerine gider. $\mathbf{f}$ düzlemde birebir değildir ve global bir tersi yoktur. $(0.75, 1)$ yakınında iki yerel tersi vardır: bir karmaşık sayının iki karekökü.
:::

::: figure fig:inv-local-inverse {fig=n2-local-inverse width=0.95}
$\mathbf{f}(x, y) = (x^2 - y^2, 2xy)$ kare dönüşümü. (a) $\mathbf{a} = (1, 0.5)$ çevresinde küçük bir $V$ karesi ve karşısındaki $-V$ karesi. (b) Dönüşüm her birini, $\mathbf{f}(\mathbf{a}) = (0.75, 1)$ çevresindeki aynı eğri $W$ bölgesi üzerine birebir gönderir. Böylece $\mathbf{f}$'nin $\mathbf{a}$ yakınında bir yerel tersi vardır ama düzlemde bir tersi yoktur.
:::

Bölüm 5'teki $\mathbf{P}(r, \theta) = (r\cos\theta, r\sin\theta)$ kutupsal dönüşümü (@def:polar-map) de aynı biçimde davranır. Jacobi determinantı $r > 0$'dır ama $\mathbf{P}(r, \theta + 2\pi) = \mathbf{P}(r, \theta)$ olduğundan birebir değildir.

::: example ex:inv-fold (Katlanma)
$\mathbf{f}(x, y) = (x^2, y)$ olsun. Jacobi determinantı $2x$'tir ve $x = 0$ doğrusu üzerinde sıfırdır. $x > 0$ olan bir noktanın yakınında dönüşümün yerel tersi $(u, v) \mapsto (\sqrt{u}, v)$, $x < 0$ olan bir noktanın yakınında ise $(u, v) \mapsto (-\sqrt{u}, v)$'dir. Doğrunun bir $(0, b)$ noktasının yakınında yerel ters yoktur: $(0, b)$ çevresindeki her disk, küçük $t > 0$ için $(\pm t, b)$ noktalarını içerir ve $\mathbf{f}$ ikisini de $(t^2, b)$ noktasına gönderir. @fig:inv-fold-map içindeki resim, $\mathbf{f}$'nin düzlemi $x = 0$ doğrusu boyunca $u \ge 0$ yarı düzlemi üzerine nasıl katladığını gösterir.
:::

::: figure fig:inv-fold-map {fig=n2-fold-map width=0.9}
$\mathbf{f}(x, y) = (x^2, y)$ katlanması. (a) Düzlem ve $\det D\mathbf{f} = 2x$ değerinin sıfır olduğu $x = 0$ doğrusu (kesikli). (b) Görüntü, $u \ge 0$ yarı düzlemidir. $x = \pm\tfrac12$ doğrularının ikisi de $u = \tfrac14$ doğrusuna, $x = \pm 1$ doğrularının ikisi de $u = 1$ doğrusuna gider ve $x = 0$ doğrusu $u = 0$ kenarına gider.
:::

Sıfır determinant her zaman yerel tersin olmadığı anlamına gelmez. $(x, y) \mapsto (x^3, y)$ dönüşümü düzlemin birebir örten bir dönüşümüdür ve sürekli tersi $(u, v) \mapsto (u^{1/3}, v)$'dir, ama Jacobi determinantı $3x^2$, $x = 0$ doğrusu üzerinde sıfırdır. @prop:inverse-derivative-rn gereğince ters, bu doğrunun noktalarında türevlenebilir değildir.

::: pitfall pit:inv-local-global
Her noktada sıfırdan farklı bir Jacobi determinantı, dönüşümü birebir yapmaz. Orijin çıkarılmış kare dönüşümü, kutupsal dönüşüm ve @exr:inv-exp-map alıştırmasındaki $(x, y) \mapsto (e^x \cos y, e^x \sin y)$ dönüşümü, tanım kümelerinin her noktasında yerel difeomorfizmadır ve hiçbiri birebir değildir. Determinant yerel bilgi verir. Bir dönüşümün büyük bir küme üzerinde birebir olduğunu ispatlamak için başka bir argüman gerekir; örneğin tersin hesaplanması ya da @exr:inv-global-lipschitz alıştırmasındaki dışbükeylik argümanı. @exr:inv-one-variable alıştırmasının gösterdiği gibi, tek değişkende durum farklıdır.
:::

::: check chk:inv-local
1. $\mathbf{f}(x, y) = (x + y, \ xy)$ dönüşümünün Jacobi determinantının sıfır olduğu noktaları bulun. $\mathbf{f}(x, y) = \mathbf{f}(y, x)$ olduğunu gösterin ve $\mathbf{f}$'nin $y = x$ doğrusunun bir noktası yakınında neden yerel tersi olmadığını açıklayın.
2. $\mathbf{f}$, $V$'nin $W$ üzerine birebir örten bir dönüşümüdür, $\mathbf{a}$ noktasında türevlenebilirdir ve $D\mathbf{f}(\mathbf{a}) = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ olur. Tersi $\mathbf{g}$ de $\mathbf{f}(\mathbf{a})$ noktasında türevlenebilirdir. $D\mathbf{g}(\mathbf{f}(\mathbf{a}))$'yı bulun.
:::
