---
title: Doğrular, düzlemler ve hiperdüzlemler
source: content/N2-multivariable-calculus/01-rn/05-rn-hyperplanes.md
source_hash: "9ee3012f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'de $f(x) = x^2$ fonksiyonunun grafiğine $(1, 1)$ noktasında çizilen teğet doğru $y = 1 + 2(x - 1)$ doğrusudur. Düzlemde okunduğunda bu doğrunun iki tanımı vardır. Gerçek $t$ değerleri için $(1, 1) + t(1, 2)$ noktalarının kümesidir: bir nokta ve bir yön. Aynı zamanda $2x - y = 1$ denkleminin çözümlerinin kümesidir: tek bir doğrusal denklem. Katsayılarının oluşturduğu $(2, -1)$ vektörü, $(1, 2)$ yönüne ortogonaldir. Sonraki bölümlerde eğrilere teğet doğrularla, yüzeylere teğet düzlemlerle ve çok değişkenli fonksiyonların düzey kümeleriyle karşılaşacağız. Bunların her biri bu türden düz bir nesnedir. Bu kısım onları bir araya getirir.

## Yönü olan doğrular ve düzlemler

A1, $\mathbf{p}$ noktasından geçen ve $\mathbf{d} \ne \mathbf{0}$ yönündeki doğruyu $\mathbf{p} + t\mathbf{d}$ noktalarının kümesi olarak tanımlar (@def:line). $t \mapsto \mathbf{p} + t\mathbf{d}$ dönüşümü, Bölüm 3'teki anlamıyla bir eğrinin ilk örneğidir: doğru boyunca sabit $\mathbf{d}$ hızıyla hareket eder. Aynı şekilde, birbirinin katı olmayan $\mathbf{u}$ ve $\mathbf{v}$ vektörleri için
$$ \mathbf{p} + s\mathbf{u} + t\mathbf{v} , \qquad s, t \in \mathbb{R} , $$
noktaları, $n \ge 2$ olan her $\mathbb{R}^n$ içinde $\mathbf{p}$ noktasından geçen bir düzlem oluşturur. Bölüm 14 bir yüzeyi bu biçimde, $s$ ve $t$ parametreleriyle yazar. $k$ boyutlu bir $V$ alt uzayı için $\mathbf{p} + V$ kümesi, $k$ boyutlu bir [afin alt uzay]{.idx}dır: $k = 0$ için bir nokta, $k = 1$ için bir doğru, $k = 2$ için bir düzlemdir.

## Hiperdüzlemler

$\mathbb{R}^3$ içinde tek bir $ax + by + cz = d$ doğrusal denklemi bir düzlem verir (@def:plane). $\mathbb{R}^n$ içinde tek bir denklem, boyutu $n - 1$ olan bir küme verir.

::: definition def:hyperplane (Hiperdüzlem)
$\mathbf{a}$, $\mathbb{R}^n$'nin sıfırdan farklı bir vektörü ve $b$ bir sayı olsun. Şu kümeye $\mathbb{R}^n$'nin normal vektörü $\mathbf{a}$ olan bir **hiperdüzlem** (hyperplane) denir:
$$ H = \{ \mathbf{x} \in \mathbb{R}^n : \mathbf{a} \cdot \mathbf{x} = b \} $$
:::

::: lean def:hyperplane
:::

$\mathbb{R}^2$ içindeki bir hiperdüzlem bir doğru, $\mathbb{R}^3$ içindeki bir hiperdüzlem bir düzlemdir. $\mathbf{p}$, $H$ kümesinin bir noktasıysa $\mathbf{a} \cdot \mathbf{p} = b$ olur ve $H$'nin denklemi şu hâle gelir:
$$ \mathbf{a} \cdot (\mathbf{x} - \mathbf{p}) = 0 . $$ {#eq:rn-hyperplane-point}
Yani $H$, $\mathbf{x} - \mathbf{p}$ vektörünün $\mathbf{a}$'ya ortogonal olduğu $\mathbf{x}$ noktalarının kümesidir; @fig:rn-hyperplane-normal içindeki resme bakın. Bu vektörler, $1 \times n$ boyutlu $\mathbf{a}^{\mathsf T}$ matrisinin sıfır uzayını oluşturur. A1'in rank-sıfırlık teoremine göre (@thm:rank-nullity-maps) bu, boyutu $n - 1$ olan bir alt uzaydır. A1 böyle bir alt uzaya da hiperdüzlem der (@exr:hyperplanes). Bu ciltte ise bir hiperdüzlemin orijinden geçmesi gerekmez; $b = 0$ olduğunda orijinden geçer.

::: figure fig:rn-hyperplane-normal {fig=n2-hyperplane-normal width=0.65}
$\mathbb{R}^3$ içinde $x + 2y + 2z = 6$ düzlemi. Normal vektörü $\mathbf{a} = (1, 2, 2)$ olan bu hiperdüzlem, $\mathbf{p} = (2, 1, 1)$ noktasında çizilmiştir. Düzlemin her $\mathbf{x}$ noktası için $\mathbf{x} - \mathbf{p}$ vektörü düzlemin içindedir ve $\mathbf{a}$'ya ortogonaldir.
:::

$\{\mathbf{a} \cdot \mathbf{x} < b\}$ ve $\{\mathbf{a} \cdot \mathbf{x} > b\}$ kümeleri, $H$'nin iki yanındaki açık [yarı uzay]{.idx}lardır. Normal vektör ikincisinin içine doğru gösterir: $\mathbf{x} = \mathbf{p} + t\mathbf{a}$ için $\mathbf{a} \cdot \mathbf{x} = b + t \lVert \mathbf{a} \rVert^2$ olur ve bu, $t > 0$ için $b$'den büyüktür. $\mathbf{a} \cdot \mathbf{q} - b$ ifadesinin işareti, $\mathbf{q}$ noktasının $H$'nin hangi yanında olduğunu söyler.

::: example ex:rn-graph-hyperplane (Bir afin fonksiyonun grafiği)
$\mathbf{m}$ bir vektör, $c$ bir sayı ve $\ell(\mathbf{x}) = c + \mathbf{m} \cdot \mathbf{x}$, $\mathbb{R}^n$ üzerinde bir [afin fonksiyon]{.idx} olsun. Grafiği, $\mathbb{R}^{n + 1}$'in $z = c + \mathbf{m} \cdot \mathbf{x}$ koşulunu sağlayan $(\mathbf{x}, z)$ noktalarının kümesidir, yani şu denklemin çözümlerinin kümesidir:
$$ m_1 x_1 + \dots + m_n x_n - z = -c . $$
Bu, $\mathbb{R}^{n + 1}$'in normal vektörü $(m_1, \dots, m_n, -1)$ olan bir hiperdüzlemidir. $n = 1$ için, yukarıdaki teğet doğruda olduğu gibi, düzlemde eğimi $m_1$ ve normal vektörü $(m_1, -1)$ olan bir doğrudur. $n = 2$ için uzayda bir düzlemdir. Bölüm 4, $f(x, y)$ grafiğinin teğet düzlemini, bir noktanın yakınında $f$'ye en iyi yaklaşan afin fonksiyonun grafiği olarak tanımlar.
:::

## Bir noktanın bir hiperdüzleme uzaklığı

A1, $\mathbb{R}^3$ içinde bir noktanın bir düzleme uzaklığını izdüşümle buldu (@prop:point-plane-distance). $\mathbb{R}^n$ içinde Cauchy-Schwarz eşitsizliği aynı formülü tek satırda verir.

::: proposition prop:rn-distance-hyperplane (Bir noktanın bir hiperdüzleme uzaklığı)
$H$, $\mathbb{R}^n$ içindeki $\mathbf{a} \cdot \mathbf{x} = b$ hiperdüzlemi ve $\mathbf{q}$, $\mathbb{R}^n$ içinde bir nokta olsun. Şu vektörü alalım:
$$ \mathbf{f} = \mathbf{q} - \frac{\mathbf{a} \cdot \mathbf{q} - b}{\lVert \mathbf{a} \rVert^2} \, \mathbf{a} . $$
O zaman $\mathbf{f}$, $H$'nin bir noktasıdır ve $H$'nin her $\mathbf{x}$ noktası için şu eşitsizlik geçerlidir:
$$ \lVert \mathbf{q} - \mathbf{x} \rVert \ge \frac{|\mathbf{a} \cdot \mathbf{q} - b|}{\lVert \mathbf{a} \rVert} = \lVert \mathbf{q} - \mathbf{f} \rVert . $$ {#eq:rn-distance-hyperplane}
Eşitlik yalnızca $\mathbf{x} = \mathbf{f}$ için geçerlidir.
:::

::: proof
$s = (\mathbf{a} \cdot \mathbf{q} - b) / \lVert \mathbf{a} \rVert^2$ olsun. O zaman $\mathbf{a} \cdot \mathbf{f} = \mathbf{a} \cdot \mathbf{q} - s \lVert \mathbf{a} \rVert^2 = b$ olur, yani $\mathbf{f}$, $H$ içindedir. Ayrıca $\lVert \mathbf{q} - \mathbf{f} \rVert = |s| \, \lVert \mathbf{a} \rVert$ olur ve bu, @eq:rn-distance-hyperplane eşitsizliğinin ortadaki terimidir. $\mathbf{x}$, $H$ içinde olsun. O zaman $\mathbf{a} \cdot \mathbf{q} - b = \mathbf{a} \cdot (\mathbf{q} - \mathbf{x})$ olur ve Cauchy-Schwarz eşitsizliği şunu verir:
$$ |\mathbf{a} \cdot \mathbf{q} - b| = |\mathbf{a} \cdot (\mathbf{q} - \mathbf{x})| \le \lVert \mathbf{a} \rVert \, \lVert \mathbf{q} - \mathbf{x} \rVert . $$
$\lVert \mathbf{a} \rVert$ ile bölmek eşitsizliği verir. Eşitlik varsa ve $\mathbf{q} \notin H$ ise, eşitlik durumu gereğince $\mathbf{q} - \mathbf{x}$, $\mathbf{a}$'nın bir $t\mathbf{a}$ katıdır ve $\mathbf{a} \cdot (\mathbf{q} - t\mathbf{a}) = b$ koşulu $t = s$ olmasını zorunlu kılar, yani $\mathbf{x} = \mathbf{f}$ olur. $\mathbf{q} \in H$ ise iki taraf yalnızca $\mathbf{x} = \mathbf{q} = \mathbf{f}$ için 0'dır.
:::

::: lean prop:rn-distance-hyperplane
:::

$\mathbf{f}$ noktası, $\mathbf{q}$ noktasından $H$'ye inen dikmenin [ayak]{.idx} noktasıdır. $|\mathbf{a} \cdot \mathbf{q} - b| / \lVert \mathbf{a} \rVert$ sayısı da $\mathbf{q}$ noktasının $H$'ye uzaklığıdır. @fig:rn-distance-point-plane içindeki resim düzlemdeki durumu gösterir. $\mathbf{a}$ birim vektörse uzaklık doğrudan $|\mathbf{a} \cdot \mathbf{q} - b|$ olur.

::: figure fig:rn-distance-point-plane {fig=n2-distance-point-plane width=0.7}
Normal vektörü $\mathbf{a} = (3, 4)$ olan $H \colon 3x + 4y = 12$ doğrusu ve $\mathbf{q} = (4, 3)$ noktası. Dikmenin ayak noktası $\mathbf{f} = (2.56, 1.08)$ noktasıdır ve uzaklık $|12 + 12 - 12| / 5 = 2.4$ olur. $H$'nin diğer her $\mathbf{x}$ noktası $\mathbf{q}$'ya daha uzaktır.
:::

::: example ex:rn-distance-r4 ($\mathbb{R}^4$ içinde bir uzaklık)
$H$, $\mathbb{R}^4$ içindeki $x_1 + x_2 + x_3 + x_4 = 2$ hiperdüzlemi olsun. Burada $\mathbf{a} = (1, 1, 1, 1)$ ve $\lVert \mathbf{a} \rVert = 2$ olur. Orijinin $H$'ye uzaklığı $|0 - 2| / 2 = 1$'dir ve ayak noktası $\mathbf{0} + \tfrac24 \mathbf{a} = (\tfrac12, \tfrac12, \tfrac12, \tfrac12)$ olur. $\mathbf{q} = (1, 2, 3, 4)$ için $\mathbf{a} \cdot \mathbf{q} - 2 = 8$ olduğundan uzaklık $8/2 = 4$ ve ayak noktası $\mathbf{q} - 2\mathbf{a} = (-1, 0, 1, 2)$ olur. $-2 < 0 < 8$ olduğu için iki nokta $H$'nin karşıt yanlarındadır.
:::

::: check chk:rn-hyperplanes
1. $\mathbb{R}^4$ içindeki $2x_1 - x_3 + x_4 = 4$ hiperdüzleminin bir normal vektörünü ve bir noktasını verin.
2. $(1, 0, 0)$, $(0, 1, 0)$ ve $(0, 0, 1)$ noktalarından geçen düzlemi bir normal denklemle ve iki yönle yazın.
3. $(1, 1, 1)$ noktasının $x + 2y + 2z = 6$ düzlemine uzaklığını ve dikmenin ayak noktasını bulun.
:::
