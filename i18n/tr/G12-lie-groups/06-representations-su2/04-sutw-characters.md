---
title: "SU(2)'nin karakterleri"
source: content/G12-lie-groups/06-representations-su2/04-sutw-characters.md
source_hash: "fe94655e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:sutw-torus-action gereğince $V_m$'nin $\chi_m$ karakteri, $d(t) = \operatorname{diag}(e^{it}, e^{-it})$ köşegen matrisi üzerinde bir geometrik toplamdır:
$$ \chi_m(d(t)) = \sum_{j=0}^m e^{i(m - 2j)t} = \frac{\sin((m + 1)t)}{\sin t} , $$ {#eq:sutw-character}
burada kesir $\sin t \ne 0$ olmasını gerektirir. $t = 0$'daki değer $m + 1$, $t = \pi$'deki değer $(-1)^m(m + 1)$'dir. $d(t)$ matrisi $\theta = 2t$ açılı dönmedir (@fig:sutw-characters). Demek ki $V_{2l}$'nin $\theta$ açılı bir dönmedeki karakteri şudur:
$$ \chi_{2l} = \frac{\sin\big( (2l + 1)\theta/2 \big)}{\sin(\theta/2)} = 1 + 2\cos\theta + 2\cos 2\theta + \dots + 2\cos l\theta . $$ {#eq:sutw-character-so3}

::: figure fig:sutw-characters {fig=g12-sutw-characters width=0.95}
$0 \le t \le \pi$ için $d(t)$ üzerinde $\chi_0, \dots, \chi_5$ karakterleri. $t = 0$'daki değer $m + 1$ boyutudur ve $\chi_m$'nin $m$ sıfırı vardır.
:::

::: example ex:sutw-dimension-seven ($90^\circ$ açılı dönme)
Boyutu $7$ olan $V_6$ uzayı üzerinde $\theta = 90^\circ$ açılı dönme için $t = 45^\circ$'dir. Karakteri $1 + 2 \cdot 0 + 2 \cdot (-1) + 2 \cdot 0 = -1$'dir.
:::

## Bir sınıf fonksiyonunun integrali

::: theorem thm:sutw-integration (Sınıf fonksiyonlarının integrali) {lean="none: the proof needs the Haar measure of SU(2) in coordinates, which this library has not stated yet"}
$SU(2)$'nin her elemanı yalnız bir $t \in [0, \pi]$ için $d(t)$'ye eşleniktir. $F$, $SU(2)$ üzerinde sürekli bir sınıf fonksiyonu ve $f(t) = F(d(t))$ olsun. O zaman
$$ \int_{SU(2)} F(g) \, dg = \frac2\pi \int_0^\pi f(t)\sin^2 t \, dt . $$ {#eq:sutw-integration}
:::

::: proof
Birim kuaterniyon olarak $SU(2)$'nin bir elemanı, $t \in [0, \pi]$ ve bir $\mathbf{n}$ birim vektörüyle $q = \cos t + \sin t\,\mathbf{n}$'dir. $SU(2)$ ile eşleme $\mathbf{n}$'nin bütün dönmelerini verir, dolayısıyla $q$, $\cos t + \sin t\,i$'ye eşleniktir ve bu $d(t)$'dir. $d(t)$'nin izi $2\cos t$'dir. Demek ki farklı $t \in [0, \pi]$ değerleri eşlenik olmayan elemanlar verir.

Haar ölçüsü, $S^3$'ün $\sigma$ yüzey ölçüsüyle $\sigma/(2\pi^2)$'dir (@ex:lhaa-three-groups). Parametresi $t$ olan noktalar, yarıçapı $\sin t$ ve alanı $4\pi\sin^2 t$ olan bir küre oluşturur. Demek ki $dg$ altında $t$ parametresinin yoğunluğu $[0, \pi]$ üzerinde $4\pi\sin^2 t/(2\pi^2) = \frac2\pi\sin^2 t$'dir (@ex:lhaa-angle). $F(g) = f(t)$ yalnızca $t$'ye bağlı olduğundan bu, @eq:sutw-integration eşitliğini verir.
:::

$SO(3)$ üzerindeki bir sınıf fonksiyonu için $t = \theta/2$ ve $t = \pi - \theta/2$ parametreleri aynı $\theta$ açısını verir. Demek ki @eq:sutw-integration, @eq:lhaa-angle içindeki $(1 - \cos\theta)/\pi$ yoğunluğuna dönüşür.

## Ortonormal ve tam

::: theorem thm:sutw-complete ($SU(2)$'nin karakterleri) {lean="none: the statement uses the characters of the representations V_m, which this library has not defined yet"}
1. $m = n$ ise $\displaystyle\int_{SU(2)} \chi_m\chi_n \, dg = 1$'dir, $m \ne n$ ise $0$'dır.
2. $F$, $SU(2)$ üzerinde, bütün $m \ge 0$ için $\displaystyle\int_{SU(2)} F\chi_m \, dg = 0$ olan sürekli bir sınıf fonksiyonu olsun. O zaman $F = 0$'dır.
:::

::: proof
@eq:sutw-character ve @eq:sutw-integration gereğince
$$ \int_{SU(2)} F\chi_m \, dg = \frac2\pi \int_0^\pi f(t)\sin t \, \sin((m + 1)t) \, dt . $$ {#eq:sutw-sine-coefficient}
$F = \chi_n$ için bu $\frac2\pi\int_0^\pi \sin((n + 1)t)\sin((m + 1)t) \, dt$'dir; bu da $m = n$ için $1$, değilse $0$'dır. Bu, 1. maddedir.

2\. madde için $f(t) = F(d(t))$'yi bütün gerçek $t$'ler için tanımlayın. Bu fonksiyon süreklidir ve periyodu $2\pi$'dir. $d(t)$ ve $d(-t)$ matrisleri $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ ile eşleniktir, dolayısıyla $f$ çift fonksiyondur. O zaman $h(t) = f(t)\sin t$ tek fonksiyondur ve bütün $k \ge 0$ için $\cos kt$ ile çarpımının bir periyot üzerindeki integrali $0$'dır. $\sin kt$ ile çarpımının integrali, $[0, \pi]$ üzerindeki integralin iki katıdır. @eq:sutw-sine-coefficient gereğince bu, bütün $k \ge 1$ için $0$'dır. Demek ki her $q$ trigonometrik polinomu için $\int_{-\pi}^\pi h\,q \, dt = 0$'dır. @cor:sw-trigonometric gereğince $\bar h$'ye düzgün yakınsayan böyle $q$'lar vardır. O hâlde $\int_{-\pi}^\pi |h|^2 dt = 0$ ve $h = 0$'dır. Demek ki $\sin t \ne 0$ ise $f(t) = 0$'dır, süreklilikle de her yerde $0$'dır. Her eleman bir $d(t)$'ye eşleniktir, dolayısıyla $F = 0$'dır.
:::

::: corollary cor:sutw-multiplicity (Karakter temsili bilir) {lean="none: the statement uses the characters of the representations V_m, which this library has not defined yet"}
$V \cong \bigoplus_m a_mV_m$, $SU(2)$'nin sonlu boyutlu bir temsili olsun. O zaman
$$ a_m = \int_{SU(2)} \chi_V\chi_m \, dg , \qquad \int_{SU(2)} |\chi_V|^2 dg = \sum_m a_m^2 . $$ {#eq:sutw-multiplicity}
Demek ki karakterleri aynı olan iki temsil izomorftur ve $V$ ancak ve ancak ikinci integral $1$ ise indirgenemezdir.
:::

::: proof
$\chi_V = \sum_m a_m\chi_m$'dir ve $\chi_m$'ler gerçek ve ortonormaldir.
:::

$a_m$ için integral gerekmez. $n_k$, ağırlığı $k$ olan bağımsız ağırlık vektörlerinin sayısı olmak üzere $\chi_V(d(t)) = \sum_k n_ke^{ikt}$ yazın. $V_m$'de $m, m - 2, \dots, -m$ ağırlıklarının her biri bir kez bulunur, dolayısıyla $m \ge 0$ için $n_m = a_m + a_{m+2} + \dots$'dir ve
$$ a_m = n_m - n_{m+2} . $$ {#eq:sutw-count}
Bu, grupların dilinde @eq:sltw-multiplicity eşitliğidir.

::: example ex:sutw-forms (Kuadratik ve kübik formlar)
$\mathbb{R}^3$ üzerindeki karmaşık katsayılı kuadratik formların uzayı $\operatorname{Sym}^2 V_2$'dir, çünkü $V_2$ doğrusal fonksiyonların uzayıdır. Ağırlıkları $2, 0, -2$ olan ağırlık vektörlerinden ikişerinin çarpımlarının ağırlıkları $4, 2, 0, 0, -2, -4$'tür. Demek ki uzay $V_4 \oplus V_0$'dır ve @prop:sutw-five önermesindeki gibi $6 = 5 + 1$'dir. Kübik formlar için $6, 4, 2, 0$ ağırlıkları $1, 1, 2, 2$ kez bulunur. Demek ki uzay $V_6 \oplus V_2$'dir ve $10 = 7 + 3$'tür.
:::

::: check chk:sutw-characters
1. $\chi_4$'ü $90^\circ$, $120^\circ$ ve $180^\circ$ açılı dönmelerde hesaplayın.
2. $SU(2)$'nin bir temsilinin $d(t)$ üzerindeki karakteri $4\cos^2 t$'dir. Bu hangi temsildir?
3. $F(g) = \operatorname{tr}(g^3)$ fonksiyonu $SU(2)$'nin bir temsilinin karakteri midir?
:::
