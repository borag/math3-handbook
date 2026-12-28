---
title: Doğrular ve düzlemler
source: content/A1-linear-algebra/01-vectors/05-lines-and-planes.md
source_hash: "65621d90"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tekne $\mathbf{p} = (1, 3)$ noktasından başlar ve her saatte $\mathbf{d} = (2, -1)$ kadar ilerler. $t$ saat sonra $\mathbf{p} + t\mathbf{d} = (1 + 2t, 3 - t)$ noktasındadır. $t$ negatif olunca teknenin başlangıçtan önce nerede olduğunu görürüz. @fig:line-parametric, $t = -1, 0, 1, 2, 3$ için yerleri işaretliyor. Hepsi aynı doğru üzerindedir.

::: figure fig:line-parametric {fig=a1-line-parametric width=0.7}
$\mathbf{p} = (1, 3)$ noktasından geçen ve $\mathbf{d} = (2, -1)$ yönündeki doğru. Noktalar, $t = -1, 0, 1, 2, 3$ için $\mathbf{p} + t\mathbf{d}$ noktalarıdır. Aynı doğru, $x + 2y = 7$ denkleminin çözüm kümesidir.
:::

::: definition def:line (Doğru)
$\mathbf{p}$ ve $\mathbf{d}$, $\mathbb{R}^n$ içinde $\mathbf{d} \neq \mathbf{0}$ olan vektörler olsun. $\mathbf{p}$ noktasından geçen ve $\mathbf{d}$ yönündeki **doğru** (line), şu kümedir:
$$ \{\, \mathbf{p} + t\mathbf{d} : t \in \mathbb{R} \,\} . $$
$\mathbf{x} = \mathbf{p} + t\mathbf{d}$ formülü, doğrunun bir [parametrik denklem]{.idx}idir ve $t$ bu denklemin [parametre]{.idx}sidir.
:::

::: lean def:line
:::

Orijinden geçen ve $\mathbf{d}$ yönündeki doğru, @sec:linear-combinations kısmındaki gibi $\operatorname{span}(\mathbf{d})$ kümesidir. Diğer her doğru, $\mathbf{p}$ kadar orijinden uzağa taşınmış bir germedir. Bir doğrunun birçok parametrik denklemi vardır: doğrunun her noktası $\mathbf{p}$ olarak, $\mathbf{d}$'nin sıfırdan farklı her katı da yön olarak kullanılabilir.

Tekne doğrusunun okul biçimi tek bir denklemdir. $(x, y) = (1 + 2t, 3 - t)$ noktası her $t$ için $x + 2y = 1 + 2t + 6 - 2t = 7$ denklemini sağlar. Sol tarafı bir iç çarpım olarak okuyun: $x + 2y = (1, 2) \cdot (x, y)$. $(1, 2)$ vektörü $(2, -1)$ yönüne ortogonaldir, çünkü $2 - 2 = 0$. Demek ki denklem, doğrunun $(1, 2) \cdot \mathbf{x} = 7$ olan $\mathbf{x}$ noktalarının kümesi olduğunu söyler.

## Bir düzlemin normal denklemi

Uzayda bu türden bir denklem bir düzlem verir. Bir masa tablasını ve üzerinde dik duran bir kalemi düşünün. Masa tablasında yatan her ok kaleme ortogonaldir. Bu yüzden bir $\mathbf{x}$ noktası, ancak ve ancak $\mathbf{n} \cdot (\mathbf{x} - \mathbf{p}) = 0$ ise $\mathbf{p}$ noktasından geçen düzlemin üzerindedir. Burada $\mathbf{n}$ kalemin yönüdür. Bu, $c = \mathbf{n} \cdot \mathbf{p}$ sayısıyla $\mathbf{n} \cdot \mathbf{x} = c$ denklemidir.

::: definition def:plane (Düzlem)
$\mathbf{n}$, $\mathbb{R}^3$ içinde $\mathbf{n} \neq \mathbf{0}$ olan bir vektör ve $c$ bir gerçek sayı olsun. $\mathbf{n} \cdot \mathbf{x} = c$ denklemiyle verilen **düzlem** (plane), şu kümedir:
$$ \{\, \mathbf{x} \in \mathbb{R}^3 : \mathbf{n} \cdot \mathbf{x} = c \,\} . $$
$\mathbf{n}$ vektörü düzlemin bir **normal vektör**ü (normal vector) ve $\mathbf{n} \cdot \mathbf{x} = c$ düzlemin bir [normal denklem]{.idx}idir.
:::

::: lean def:plane
:::

Koordinatlarla, $\mathbf{n} = (a, b, d)$ için denklem $ax + by + dz = c$ biçiminde okunur. Düzlemin iki noktası $\mathbf{x}$ ve $\mathbf{y}$ için $\mathbf{n} \cdot (\mathbf{x} - \mathbf{y}) = c - c = 0$ olur: düzlemin iki noktası arasındaki her ok $\mathbf{n}$'ye ortogonaldir.

::: example ex:plane-three-points (Üç noktadan geçen düzlem)
$P = (3, 0, 0)$, $Q = (0, 2, 0)$ ve $R = (0, 0, 1)$ noktalarından geçen düzlemi bulun. $Q - P = (-3, 2, 0)$ ve $R - P = (-3, 0, 1)$ okları düzlemin içinde yattığı için bir normal vektör $\mathbf{n} = (a, b, d)$ şunları sağlamalıdır:
$$ -3a + 2b = 0, \qquad -3a + d = 0 . $$
$a = 2$ seçin. O zaman $b = 3$ ve $d = 6$ olur, yani $\mathbf{n} = (2, 3, 6)$. $c$ sayısı $\mathbf{n} \cdot P = 6$'dır. Düzlem, @fig:plane-normal içinde çizilen $2x + 3y + 6z = 6$ düzlemidir. Kontrol edin: $Q$ için $6$, $R$ için $6$ çıkar.
:::

::: figure fig:plane-normal {fig=a1-plane-normal width=0.65}
$P = (3, 0, 0)$, $Q = (0, 2, 0)$ ve $R = (0, 0, 1)$ noktalarından geçen $2x + 3y + 6z = 6$ düzlemi ve normal vektörü $\mathbf{n} = (2, 3, 6)$. Normal vektör, $P$'den $Q$'ya ve $P$'den $R$'ye giden oklara ortogonaldir.
:::

Bir düzlemin parametrik biçimi de vardır. @ex:plane-three-points içinde düzlemin her noktası, $s$ ve $t$ gerçek sayıları için $P + s(Q - P) + t(R - P)$ biçimindedir. Genel olarak, $\mathbf{p}$ noktasından geçen ve $\mathbf{a}$ ile $\mathbf{b}$ yönlerini içeren düzlem (ikisinden hiçbiri ötekinin katı değilken), $\mathbf{p} + s\mathbf{a} + t\mathbf{b}$ noktalarının kümesidir. Parametrik biçimden normal biçime geçmek için hem $\mathbf{a}$'ya hem $\mathbf{b}$'ye ortogonal bir vektöre ihtiyacımız var. @sec:cross-product bunun için bir formül verir.

$\mathbb{R}^3$ içinde $x$, $y$, $z$ cinsinden tek bir denklem, bir harf eksik olsa bile bir düzlemi anlatır. $\mathbb{R}^3$ içindeki $x + 2y = 7$ denklemi, normal vektörü $(1, 2, 0)$ olan düzlemdir: @fig:line-parametric içindeki doğrunun üzerinde dik durur ve $z$ her değeri alabilir.

## Bir noktanın bir düzleme uzaklığı

$\mathbf{q} = (1, 1, 1)$ noktası $2x + 3y + 6z = 6$ düzlemine ne kadar uzaktır? Düzlemin en yakın noktası, $\mathbf{q}$'dan inen dikmenin ayağıdır. Bu yüzden $\mathbf{q}$'dan başlayıp düzleme varana kadar normal vektör boyunca yürürüz. @fig:point-plane-distance içinde uzaklık, düzlemin bir $\mathbf{p}$ noktası için, $\mathbf{q} - \mathbf{p}$ vektörünün normal vektör üzerindeki gölgesinin uzunluğuna da eşittir.

::: proposition prop:point-plane-distance (Bir noktanın bir düzleme uzaklığı)
$H$, $\mathbb{R}^3$ içinde $\mathbf{n} \neq \mathbf{0}$ olan $\mathbf{n} \cdot \mathbf{x} = c$ düzlemi ve $\mathbf{q}$, $\mathbb{R}^3$ içinde bir vektör olsun. Şunu tanımlayın:
$$ \mathbf{f} = \mathbf{q} - \frac{\mathbf{n} \cdot \mathbf{q} - c}{\lVert \mathbf{n} \rVert^2} \, \mathbf{n} . $$
O zaman $\mathbf{f}$, $H$ içindedir ve $H$'nin her $\mathbf{x}$ noktası için
$$ \lVert \mathbf{q} - \mathbf{x} \rVert \geq \lVert \mathbf{q} - \mathbf{f} \rVert = \frac{|\mathbf{n} \cdot \mathbf{q} - c|}{\lVert \mathbf{n} \rVert} . $$
:::

::: proof
$s = (\mathbf{n} \cdot \mathbf{q} - c) / \lVert \mathbf{n} \rVert^2$ olsun, böylece $\mathbf{f} = \mathbf{q} - s\mathbf{n}$ olur. O zaman $\mathbf{n} \cdot \mathbf{f} = \mathbf{n} \cdot \mathbf{q} - s\, \mathbf{n} \cdot \mathbf{n} = \mathbf{n} \cdot \mathbf{q} - (\mathbf{n} \cdot \mathbf{q} - c) = c$ olur, yani $\mathbf{f}$, $H$ içindedir. $\mathbf{x}$, $H$ içinde olsun. O zaman $\mathbf{n} \cdot (\mathbf{f} - \mathbf{x}) = c - c = 0$ olur, dolayısıyla $\mathbf{q} - \mathbf{f} = s\mathbf{n}$, $\mathbf{f} - \mathbf{x}$ vektörüne ortogonaldir. @prop:pythagoras gereğince
$$ \lVert \mathbf{q} - \mathbf{x} \rVert^2 = \lVert \mathbf{q} - \mathbf{f} \rVert^2 + \lVert \mathbf{f} - \mathbf{x} \rVert^2 \geq \lVert \mathbf{q} - \mathbf{f} \rVert^2 . $$
Son olarak @prop:length-rules gereğince $\lVert \mathbf{q} - \mathbf{f} \rVert = |s| \, \lVert \mathbf{n} \rVert = |\mathbf{n} \cdot \mathbf{q} - c| / \lVert \mathbf{n} \rVert$ olur.
:::

$|\mathbf{n} \cdot \mathbf{q} - c| / \lVert \mathbf{n} \rVert$ sayısı, [noktanın düzleme uzaklığı]{.idx}dır ve $\mathbf{f}$ [dikme ayağı]{.idx}dır. İspat, $\mathbf{f}$'nin tek en yakın nokta olduğunu gösterir: eşitsizlik ancak $\mathbf{f} - \mathbf{x} = \mathbf{0}$ iken eşitliğe dönüşür.

::: example ex:point-plane-distance (Bir uzaklık)
$\mathbf{q} = (1, 1, 1)$ ve $2x + 3y + 6z = 6$ düzlemi için $\mathbf{n} \cdot \mathbf{q} = 11$ ve $\lVert \mathbf{n} \rVert = \sqrt{4 + 9 + 36} = 7$ olur, yani uzaklık $|11 - 6| / 7 = \tfrac57$'dir. Dikme ayağı
$$ \mathbf{f} = (1, 1, 1) - \tfrac{5}{49}(2, 3, 6) = \left( \tfrac{39}{49}, \tfrac{34}{49}, \tfrac{19}{49} \right) , $$
noktasıdır ve gerçekten $2 \cdot 39 + 3 \cdot 34 + 6 \cdot 19 = 294 = 6 \cdot 49$ olur. Orijinin aynı düzleme uzaklığı $|0 - 6| / 7 = \tfrac67$'dir.
:::

::: figure fig:point-plane-distance {fig=a1-point-plane-distance width=0.65}
$\mathbf{q} = (1, 1, 1)$ noktasının $2x + 3y + 6z = 6$ düzlemine uzaklığı $\tfrac57$. $\mathbf{q}$'dan dikme ayağına giden doğru parçası $\mathbf{n}$'ye paraleldir. Uzunluğu, düzlemin $\mathbf{p} = P$ noktası için $\mathbf{q} - \mathbf{p}$ vektörünün $\mathbf{n}$ üzerindeki gölgesinin uzunluğudur.
:::

::: lean prop:point-plane-distance
:::

::: pitfall
Bir normal denklemdeki sayılar, düzlemin bir noktasının koordinatları değildir. $2x + 3y + 6z = 6$ düzlemi $(2, 3, 6)$ noktasını içermez: bu vektör $4 + 9 + 36 = 49$ verir. Katsayılar bir yön, yani normal vektörü verir.
:::

::: pitfall
$\lVert \mathbf{n} \rVert$ sayısına bölmeyi unutmayın. Denklemi 2 ile çarparsanız $|\mathbf{n} \cdot \mathbf{q} - c|$ sayısı değişir ama uzaklık değişmez.
:::

::: check chk:lines-and-planes
1. $(1, 0, 2)$ ve $(3, 1, 0)$ noktalarından geçen doğrunun bir parametrik denklemini yazın.
2. $(1, 1, 1)$ noktası $x - 2y + z = 0$ düzleminin üzerinde mi? Bu düzlemin bir normal vektörünü yazın.
3. Orijinin $x + 2y + 2z = 9$ düzlemine uzaklığını bulun.
:::
