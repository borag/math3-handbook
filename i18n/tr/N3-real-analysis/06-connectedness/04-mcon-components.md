---
title: Bileşenler
source: content/N3-real-analysis/06-connectedness/04-mcon-components.md
source_hash: "4f0978e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ayrışımı olan bir uzay parçalara ayrılır. Bu kısımda en büyük bağlantılı parçaları buluruz, sonra bunların bir programın hesaplayabileceği daha kaba bir biçimini buluruz.

## Bileşenler ve özellikleri

::: definition def:mcon-component (Bileşen)
$X$ bir metrik uzay olsun ve $x \in X$ olsun. $x$'i içeren, $X$'in bütün bağlantılı alt kümelerinin birleşimi olan $C(x)$ kümesine $x$'in **bileşen**i (component) denir.
:::

::: lean def:mcon-component
:::

::: theorem thm:mcon-components (Bileşenler)
$X$ bir metrik uzay olsun.

1. Her $C(x)$ bileşeni bağlantılıdır ve $x$'i içeren her bağlantılı küme $C(x)$ içinde yer alır.
2. İki bileşen eşittir ya da ayrıktır, bu yüzden bileşenler $X$'in bir bölüntüsünü oluşturur.
3. $X$'in her bağlantılı alt kümesi tek bir bileşen içinde yer alır.
4. Her bileşen kapalıdır. Bileşenlerin sayısı sonluysa, her biri aynı zamanda açıktır.
:::

::: proof
*Madde 1.* $\{ x \}$ kümesi bağlantılıdır, bu yüzden $C(x)$, $x$ ortak noktasına sahip bağlantılı kümelerin birleşimidir. @prop:mcon-unions gereğince bağlantılıdır. İkinci iddia tanımın kendisidir.

*Madde 2.* $z \in C(x) \cap C(y)$ olsun. @prop:mcon-unions gereğince $C(x) \cup C(y)$ kümesi bağlantılıdır. Bu küme $x$'i içerir, bu yüzden madde 1 gereğince $C(x)$ içinde yer alır ve $C(y) \subseteq C(x)$ olur. Aynı biçimde $C(x) \subseteq C(y)$ olur. Her $x$ noktası kendi bileşeninde yer alır, bu yüzden bileşenler $X$'i örter.

*Madde 3.* Bir $x$ noktasını içeren bağlantılı bir $A$ kümesi, madde 1 gereğince $C(x)$ içinde yer alır.

*Madde 4.* $C(x)$'in kapanışı @prop:mcon-closure gereğince bağlantılıdır ve $x$'i içerir. Bu yüzden $C(x)$ içinde yer alır ve $C(x)$ kapalıdır. Bileşenlerin sayısı sonluysa, bunlardan birinin tümleyeni diğerlerinin birleşimidir. Bu, kapalı kümelerin sonlu bir birleşimidir, dolayısıyla kapalıdır. Böylece bileşen açıktır.
:::

::: lean thm:mcon-components
:::

@fig:mcon-components içindeki resim üç bileşenli bir küme gösterir.

::: figure fig:mcon-components {fig=n3-mcon-components width=0.75}
Üç bileşenli bir küme: bir $C_1$ bölgesi, bir $C_2$ çemberi ve bir $C_3$ doğru parçası. Her biri bağlantılı bir kümedir ve kümenin hiçbir bağlantılı alt kümesi bunlardan ikisiyle kesişmez.
:::

Bir uzay, ancak ve ancak en çok bir bileşeni varsa bağlantılıdır. Bileşenler, “bağlantılı bir küme hem $x$'i hem $y$'yi içerir” bağıntısının sınıflarıdır. Madde 1 ve 2 gereğince bu bağıntı bir denklik bağıntısıdır.

::: example ex:mcon-open-line (Doğrunun açık kümeleri)
$U \subseteq \mathbb{R}$ açık olsun. $x \in U$ noktasının $C(x)$ bileşeni bağlantılıdır, bu yüzden @thm:mcon-intervals gereğince bir aralıktır. Bu aralık açıktır: $y \in C(x)$ için $(y - r, y + r) \subseteq U$ olacak şekilde bir $r > 0$ vardır ve bu aralık $C(x)$ ile kesişir, bu yüzden @prop:mcon-unions ve madde 1 gereğince $C(x)$ içinde yer alır. Böylece $U$, açık aralıkların ayrık bir birleşimidir. Bunların her biri bir rasyonel sayı içerir ve farklı aralıklar farklı rasyonel sayılar içerir. Dolayısıyla bu aralıklar sayılabilir çokluktadır.
:::

@thm:mcon-components teoreminin son maddesi bileşenlerin sayısının sonlu olmasını ister. Bir sonraki örnekte her bileşen bir noktadır ve hiçbir nokta açık küme değildir.

## Tümüyle bağlantısız uzaylar

::: definition def:mcon-totally-disconnected (Tümüyle bağlantısız uzay)
Bir metrik uzayın her bileşeni tek bir noktaysa, bu uzaya **tümüyle bağlantısız** (totally disconnected) denir.
:::

::: lean def:mcon-totally-disconnected
:::

Denk olarak, iki ya da daha fazla noktası olan hiçbir bağlantılı alt küme yoktur. $Y \subseteq X$ alt uzayının bağlantılı bir $A$ alt kümesi, aynı metriği taşıdığı için $X$'in alt kümesi olarak da bağlantılıdır. Bunu örneklerde kullanırız.

::: example ex:mcon-totally-disconnected (Tümüyle bağlantısız uzaylar)
1. $\mathbb{Q}$ uzayı tümüyle bağlantısızdır. Bağlantılı bir $A \subseteq \mathbb{Q}$ kümesi $\mathbb{R}$'nin bağlantılı bir alt kümesidir, bu yüzden bir aralıktır. İki noktası $x < y$ olsaydı, aralarındaki irrasyonel sayıları da içerirdi.
2. Cantor kümesi $C$ tümüyle bağlantısızdır. $C$'nin bağlantılı bir alt kümesi bir aralıktır ve @thm:cpt-cantor-set gereğince $C$ pozitif uzunlukta hiçbir aralık içermez.
3. @def:cmpl-p-adic-numbers tanımındaki $\mathbb{Q}_p$ gibi ultrametrikli bir uzay tümüyle bağlantısızdır. $A$, $x \ne y$ olan iki nokta içersin ve $r = d(x, y)$ olsun. @thm:ms-ultrametric-balls gereğince $B = B(x, r)$ açık yuvarının her noktası onun bir merkezidir. Bu yüzden böyle iki yuvar eşittir ya da ayrıktır ve $B$'nin tümleyeni, yarıçapı $r$ olan açık yuvarların birleşimidir. Böylece $B$ hem açık hem kapalıdır, $x$'i içerir ama $y$'yi içermez. Dolayısıyla $(A \cap B, A \setminus B)$, $A$'nın bir ayrışımıdır.
4. @ex:mcon-not-connected örneğinde görüldüğü gibi, ayrık metrikli bir uzay tümüyle bağlantısızdır.
:::

$\mathbb{Q}$ içinde ve Cantor kümesinde bileşenler açık değildir. Yani tümüyle bağlantısız bir uzayın yalıtılmış olmayan noktaları olabilir. Cantor kümesi kompakttır, yalıtılmış noktası yoktur ve tümüyle bağlantısızdır. Brouwer'in bir teoremi, bu üç özelliğe sahip boş olmayan her kompakt metrik uzayın Cantor kümesine homeomorf olduğunu söyler. Bu kitap bunu ispatlamaz.

## Küçük adımlardan oluşan zincirler

Bir uzayı bölmenin ikinci bir yolu, parçaların birbirinden ne kadar uzak olduğuna bakar.

::: definition def:mcon-epsilon-chain (ε-zinciri)
$\varepsilon > 0$ olsun. Bir $X$ metrik uzayında $x$'ten $y$'ye bir **ε-zinciri** (ε-chain), $k = 1, \dots, m$ için $d(x_{k-1}, x_k) < \varepsilon$ olan, $X$'in $x = x_0, x_1, \dots, x_m = y$ noktalarından oluşan sonlu bir listedir.
:::

Bir ε-zinciri $x$'i $y$'ye birleştiriyorsa $x \sim_\varepsilon y$ yazın. Bu bir denklik bağıntısıdır: bir zinciri ters çevirebiliriz ve iki zinciri art arda koyabiliriz. Sınıfları $X$'in [ε-bileşenleri]{.idx} olur.

::: proposition prop:mcon-epsilon-chain (Bağlantılı uzayda zincirler)
$\varepsilon > 0$ olsun. Bir $X$ metrik uzayının her ε-bileşeni hem açık hem kapalıdır. $X$ bağlantılıysa, herhangi iki noktasını bir ε-zinciri birleştirir.
:::

::: proof
$E$, $x$'in ε-bileşeni olsun. $y \in E$ ve $d(y, z) < \varepsilon$ ise, $x$'ten $y$'ye bir zincirin ardına $z$'yi eklemek $x$'ten $z$'ye bir zincir verir. Bu yüzden $B(y, \varepsilon) \subseteq E$ olur ve $E$ açıktır. $E$'nin tümleyeni diğer ε-bileşenlerin birleşimidir, bu yüzden açıktır ve $E$ kapalıdır. $X$ bağlantılıysa @prop:mcon-two-values gereğince $E = X$ olur.
:::

@thm:mcon-components teoreminin 1. maddesi gereğince her bileşen bağlantılıdır, bu yüzden önerme gereğince tek bir ε-bileşen içinde yer alır. Önermenin karşıtı geçersizdir. $\mathbb{Q}$'nun herhangi iki noktasını, her $\varepsilon$ için, uzunluğu $\varepsilon$'dan küçük rasyonel adımlarla bir ε-zinciri birleştirir, ama $\mathbb{Q}$ bağlantılı değildir. Kompakt uzaylar için karşıt geçerlidir (@exr:mcon-epsilon-chains).

Bir program, sonlu bir nokta kümesinin ε-bileşenlerini hesaplayabilir. Küme, uzaklığı $\varepsilon$'dan küçük olan iki noktanın komşu olduğu bir çizgedir ve ε-bileşenler bu çizgenin bağlantılı parçalarıdır. Bir birleştir-bul ormanı, şimdiye kadar bulunan sınıfları tutar. Her sınıf bir ağaçtır ve kökü onu adlandırır.

::: algorithm alg:mcon-epsilon-chains (Sonlu bir kümenin ε-bileşenleri)
1. girdi: bir metrik uzayın $p_1, \dots, p_n$ noktaları ve $\varepsilon > 0$
2. $\{ p_1 \}, \dots, \{ p_n \}$ olmak üzere $n$ sınıf oluşturun ve $c = n$ olsun
3. her $i < j$ çifti için:
4. | $d(p_i, p_j) < \varepsilon$ ise ve $p_i$, $p_j$ farklı sınıflardaysa:
5. | | iki sınıfı birleştirin ve $c$'yi $1$ azaltın
6. sınıfları ve sayıları olan $c$'yi döndürün
:::

Bütün çiftlerden sonra iki nokta, ancak ve ancak onları komşu noktalardan oluşan bir zincir birleştiriyorsa aynı sınıftadır. Bu yüzden sınıflar ε-bileşenlerdir. Go programı çiftleri aşağıdaki gibi izler. `f.union(i, j)` çağrısı $i$ ve $j$'nin sınıflarını birleştirir ve sınıfların farklı olup olmadığını bildirir.

```go file=examples/N3/components/components.go region=chains
for j := i + 1; j < len(pts); j++ {
    if Dist(pts[i], pts[j]) < eps && f.union(i, j) {
        count-- // two ε-components merge into one
    }
}
```

Program bütün çiftleri inceler, bu yüzden işi $n^2$ ile büyür. Doğrunun artan sırayla dizilmiş noktaları için komşuları karşılaştırmak yeterlidir ve testler iki yöntemin $300$ rastgele noktada aynı sonucu verdiğini kontrol eder.

Testler ayrıca programı, @sec:cpt-cantor-set kısmındaki Cantor yapısının $10$. adımındaki aralıkların $2^{11}$ uç noktası üzerinde çalıştırır. $j$. adımın iki aralığı birbirinden en az $3^{-j}$ uzaktadır. Bu yüzden $j < 10$ olmak üzere $3^{-(j+1)} < \varepsilon \le 3^{-j}$ için, uzunluğu $3^{-j}$ ya da daha fazla olan boşluklar açık kalır, daha küçük boşluklar kapanır ve $2^j$ ε-bileşen oluşur. $\varepsilon \to 0$ iken sayı sınırsız büyür ve bu, Cantor kümesinin tümüyle bağlantısız olmasıyla uyumludur. @exr:mcon-epsilon-components-compute alıştırmasında program başka kümelerden alınan örneklemlere uygulanır.

::: check chk:mcon-components
1. $\{ x \in \mathbb{R} : \sin x \ne 0 \}$ kümesinin bileşenlerini bulun.
2. $\mathbb{Z}$'nin bileşenleri nelerdir? $\mathbb{R} \setminus \mathbb{Z}$'nin bileşenleri nelerdir?
3. $\{ 0, 1, 3, 7 \} \subseteq \mathbb{R}$ kümesinin ε-bileşenlerini $\varepsilon = 1.5$, $2.5$ ve $5$ için bulun.
:::
