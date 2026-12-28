---
title: Konform dönüşümler
source: content/N5-complex-analysis/09-conformal/01-conf-conformal.md
source_hash: "d3f44aa9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\gamma_1$ ve $\gamma_2$, $a$ noktasından geçen iki eğri olsun. $\gamma_1(0) = \gamma_2(0) = a$ olsun ve $v_1 = \gamma_1'(0)$ ile $v_2 = \gamma_2'(0)$ hız vektörleri sıfırdan farklı olsun. $a$ noktasında $\gamma_1$'den $\gamma_2$'ye açı, $v_1$'den $v_2$'ye açıdır, yani $\frac{v_2}{v_1}$ sayısının bir argümanıdır. Bu açı $2\pi$ modülüne göre bir sayıdır ve işareti vardır: $\gamma_2$'den $\gamma_1$'e açı, onun negatifidir.

## Açıları koruyan dönüşümler

$U \subseteq \mathbb{C}$ açık olsun ve $f \colon U \to \mathbb{C}$, $a$ noktasında $\mathbb{R}^2$'nin bir dönüşümü olarak türevlenebilir olsun. Türevi, matrisi [[jacobian-matrix]] olan gerçek bir doğrusal dönüşüm $Df(a)$'dır. Zincir kuralına göre $f \circ \gamma_j$ eğrisinin $f(a)$ noktasındaki hız vektörü $Df(a) v_j$'dir. Bu yüzden $Df(a)$ doğrusal dönüşümü vektörler arasındaki açıları koruyorsa, $a$ noktasındaki açılar korunur.

::: definition def:conf-conformal (Konform dönüşüm)
$U \subseteq \mathbb{C}$ açık olsun. Bir $f \colon U \to \mathbb{C}$ fonksiyonu $a \in U$ noktasında $\mathbb{R}^2$'nin bir dönüşümü olarak türevlenebilir ve $Df(a)$ doğrusal dönüşümü tersinir olsun. Ayrıca sıfırdan farklı bütün $v_1, v_2 \in \mathbb{C}$ için $Df(a) v_1$'den $Df(a) v_2$'ye açı, $v_1$'den $v_2$'ye açıya eşit olsun. Bu durumda $f$ fonksiyonuna $a$ noktasında *konform* denir. $U$'nun her noktasında konform olan bir fonksiyona $U$ üzerinde bir **konform dönüşüm** (conformal map) denir.
:::

::: lean def:conf-conformal
:::

Tanımdaki açının bir işareti vardır. Her açının büyüklüğünü koruyup işaretini değiştiren bir dönüşüm, örneğin $z \mapsto \bar z$, bu anlamda konform değildir. Bazı kitaplar bu tür dönüşümlere antikonform der.

::: theorem thm:conf-holomorphic-conformal (Holomorf dönüşümler konformdur) {lean="none: the statement uses conformal maps that keep the oriented angles, which this library has not defined yet"}
$U$ açık olsun, $f \colon U \to \mathbb{C}$, $a \in U$ noktasında $\mathbb{R}^2$'nin bir dönüşümü olarak türevlenebilir olsun ve $Df(a)$ tersinir olsun. O zaman $f$ ancak ve ancak $a$ noktasında karmaşık türevlenebilir ise $a$ noktasında konformdur. Bu durumda $f'(a) \ne 0$'dır ve $Df(a)$, $f'(a)$ ile çarpmadır: $\arg f'(a)$ kadar bir dönme ve ardından $|f'(a)|$ kadar bir ölçeklemedir.
:::

::: proof
$L = Df(a)$ yazalım. $f$, $a$ noktasında karmaşık türevlenebilir ise her $v$ için $L v = f'(a) v$ olur (@thm:hol-cauchy-riemann) ve $L$ tersinir olduğundan $f'(a) \ne 0$'dır. O zaman $\frac{L v_2}{L v_1} = \frac{v_2}{v_1}$ olur, yani açılar korunur.

Tersine, $L$ açıları korusun ve $w = L(1) \ne 0$ alalım. $1$'den $i$'ye açı $\frac{\pi}{2}$'dir, bu yüzden $\frac{L(i)}{w}$ sayısının argümanı $\frac{\pi}{2}$'dir ve bir $t > 0$ için $L(i) = t i w$ olur. $1$'den $1 + i$'ye açı $\frac{\pi}{4}$'tür. $L(1 + i) = w (1 + ti)$ olduğundan $1 + ti$ sayısının argümanı $\frac{\pi}{4}$'tür, yani $t = 1$'dir. O zaman gerçek $x$ ve $y$ için $L(x + iy) = x w + y i w = w (x + iy)$ olur. Böylece $L$, $w$ ile çarpmadır ve $f$, $a$ noktasında karmaşık türevlenebilirdir ve $f'(a) = w$'dir (@def:hol-complex-differentiable).
:::

Demek ki bir [[holomorphic-function]], türevinin $0$ olmadığı her noktada konformdur. @fig:conf-angles, $z \mapsto z^2$ dönüşümünü $a = 1 + 0.5i$ yakınında gösteriyor. $a$'dan geçen iki doğru, $a^2$'den geçen iki parabole gider ve parabollerin kesişme açısı doğruların kesişme açısıyla aynıdır.

::: figure fig:conf-angles {fig=n5-conf-angles width=0.66 panels=2}
(a) $a = 1 + 0.5i$ noktasından geçen yatay doğru ve $a$'dan $\frac{\pi}{3}$ açısıyla geçen doğru. (b) Bunların $z \mapsto z^2$ altındaki görüntüleri, yani $a^2 = 0.75 + i$ noktasından geçen parabollerdir. Parabollerin $a^2$ noktasındaki teğetlerinin yönleri $\arg f'(a) = 0.464$ ve $0.464 + \frac{\pi}{3}$'tür, bu yüzden $\frac{\pi}{3}$ açısıyla kesişirler.
:::

$f'$ türevinin bir sıfırında açılar korunmaz. $f(z) - f(a)$ fonksiyonunun $a$ noktasında $m \ge 2$ mertebesinde bir sıfırı varsa, $g(a) \ne 0$ olmak üzere $f(z) - f(a) = (z - a)^m g(z)$ olur (@prop:cif-factor). $a$ noktasından $v$ yönünde çıkan bir eğri, $f(a)$ noktasından $g(a) v^m$ yönünde çıkan bir eğriye gider ve $a$ noktasındaki her açı $m$ ile çarpılır. $z \mapsto z^2$ dönüşümünde $0$ noktasında iki eksen arasındaki $\frac{\pi}{2}$ açısı, pozitif ve negatif gerçek eksenler arasındaki $\pi$ açısına dönüşür.

## Konform denklik

Konform bir dönüşümün birebir olması gerekmez: üstel fonksiyon $\mathbb{C}$ üzerinde konformdur ve $2\pi i$ periyodu vardır. İki bölgeyi karşılaştırmak için ayrıca birebir örten olan bir dönüşüm isteriz.

::: definition def:conf-equivalent (Konform denklik)
$U$ ve $V$ iki bölge olsun. Her $z \in U$ için $f'(z) \ne 0$ olan, birebir örten holomorf bir $f \colon U \to V$ dönüşümü varsa bu iki bölge **konform denk**tir (conformally equivalent). Böyle bir dönüşüm, $U$'nun $V$ üzerine bir konform dönüşümüdür. $U$'nun kendi üzerine bir konform dönüşümü, $U$'nun bir *otomorfizma*sıdır.
:::

::: lean def:conf-equivalent
:::

Bölüm 7, birebir holomorf bir fonksiyonun türevinin sıfırının olmadığını ispatlar, bu yüzden $f' \ne 0$ koşulu diğerlerinden çıkar. Burada onu tanımda tutarız.

::: proposition prop:conf-inverse (Ters dönüşüm holomorftur)
$f \colon U \to V$, $U$'nun $V$ üzerine bir konform dönüşümü olsun. O zaman $f^{-1} \colon V \to U$ holomorftur ve $(f^{-1})'(f(z)) = \frac{1}{f'(z)}$'dir. Bu yüzden konform denklik simetriktir ve konform dönüşümlerin bileşkeleri konform olduğundan geçişkendir.
:::

::: proof
$b = f(a)$ olsun. $f'$ türevi süreklidir (@cor:cif-smooth), bu yüzden $f$, $\mathbb{R}^2$'nin bir dönüşümü olarak $C^1$ sınıfındandır ve $Df(a)$, tersinir olan $f'(a) \ne 0$ ile çarpmadır. Ters fonksiyon teoremine (@thm:inverse-function) göre $f$'nin $b$ yakınında $C^1$ bir tersi vardır. $f$ birebir olduğundan bu ters $f^{-1}$'dir. Onun $b$ noktasındaki türevi, $Df(a)$'nın tersidir, yani $\frac{1}{f'(a)}$ ile çarpmadır. Bir karmaşık sayı ile çarpma olan gerçek bir doğrusal dönüşüm Cauchy-Riemann denklemlerini sağlar, bu yüzden $f^{-1}$, $b$ noktasında karmaşık türevlenebilirdir ve türevi $\frac{1}{f'(a)}$'dir.
:::

::: lean prop:conf-inverse
:::

::: example ex:conf-plane-disc (Düzlem ve disk)
$\mathbb{C}$ düzlemi ile $\mathbb{D}$ birim diski konform denk değildir. Holomorf bir $f \colon \mathbb{C} \to \mathbb{D}$ dönüşümü sınırlı bir tam fonksiyondur, bu yüzden Liouville teoremine (@thm:cif-liouville) göre sabittir ve birebir örten değildir. Yine de $z \mapsto \frac{z}{1 - |z|}$, $\mathbb{D}$'nin $\mathbb{C}$ üzerine bir homeomorfizmasıdır.
:::

Bu bölüm, yarı düzlemlerin, şeritlerin, dilimlerin, yarım disklerin ve çokgenlerin disk üzerine açıkça yazılabilen dönüşümlerini bulur. Bölüm 10, Riemann dönüşüm teoremini ispatlar: $\mathbb{C}$'den farklı her basit bağlantılı bölge $\mathbb{D}$'ye konform denktir.

::: check chk:conf-conformal
1. $f(z) = z^3 - 3z$ nerede konformdur? Konform olmadığı bir noktada açıları hangi çarpanla çarpar?
2. $f(z) = z |z|^2$, $1$ noktasında konform mudur? $\mathbb{R}^2$'nin bir dönüşümü olarak türevini kullanın.
3. @prop:cps-exp-strip ile $\{ z : 0 < \operatorname{Im} z < \pi \}$ şeridinin ve üst yarı düzlemin konform denk olduğunu gösterin.
:::
