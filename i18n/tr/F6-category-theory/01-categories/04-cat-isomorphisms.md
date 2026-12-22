---
title: İzomorfizmalar ve grupoitler
source: content/F6-category-theory/01-categories/04-cat-isomorphisms.md
source_hash: "c24b22d8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kitapların her birinin kendine ait bir “aynılık” kavramı vardı: kümelerin birebir örten fonksiyonu, grupların izomorfizması, doğrusal izomorfizma, homeomorfizma. Her biri, aynı türden bir ters dönüşümü olan bir dönüşümdü. Bu kısım o kavramı yalnızca oklarla bir kez ifade eder, sonra her okun tersinir olduğu kategorilere bakar.

## İzomorfizmalar

::: definition def:cat-isomorphism (İzomorfizma)
$\mathcal{C}$ bir kategori olsun. $g \circ f = 1_X$ ve $f \circ g = 1_Y$ olacak biçimde bir $g \colon Y \to X$ morfizması varsa $f \colon X \to Y$ morfizmasına *izomorfizma* denir. Böyle bir $g$, $f$'nin *tersidir*. Aralarında bir $X \to Y$ izomorfizması bulunan iki $X$ ve $Y$ nesnesine, yani bir **kategoride izomorfizma** ile birbirine bağlanan nesnelere, izomorf nesneler (isomorphic objects) denir ve $X \cong Y$ yazarız.
:::

::: lean def:cat-isomorphism
:::

İki denklem, bir üçgen çiftinin değişmeli olduğunu söyler: biri $X$'te, biri $Y$'de. İkisine de ihtiyaç vardır. $\mathsf{Set}$ içinde $f \colon \{0\} \to \{0, 1\}$ içerme dönüşümü ile $g \colon \{0, 1\} \to \{0\}$ sabit dönüşümü $g \circ f = 1_{\{0\}}$ eşitliğini sağlar, ama $f \circ g$ birim değildir.

::: proposition prop:cat-inverse-unique (Tersler tektir)
Bir $f \colon X \to Y$ izomorfizmasının tek bir tersi vardır. Bunu $f^{-1}$ ile gösteririz.
:::

::: proof
$g$ ve $g'$, $f$'nin tersleri olsun. O zaman
$$ g = g \circ 1_Y = g \circ (f \circ g') = (g \circ f) \circ g' = 1_X \circ g' = g' . $$
:::

::: lean prop:cat-inverse-unique
:::

İspat yalnızca aksiyomları kullanır, bu yüzden her kategoride geçerlidir. A3'teki, bir grup elemanının tek bir tersi olduğunu gösteren ispat, $\mathsf{B}G$ durumudur. Aynı türden bir hesap bileşkeler için kuralları verir.

::: proposition prop:cat-iso-compose (İzomorfizmaların bileşkeleri)
$f \colon X \to Y$ ve $g \colon Y \to Z$ izomorfizma olsun. O zaman $1_X$ bir izomorfizmadır, $f^{-1}$ tersi $f$ olan bir izomorfizmadır ve $g \circ f$ tersi $f^{-1} \circ g^{-1}$ olan bir izomorfizmadır. Dolayısıyla $\cong$, $\mathcal{C}$'nin nesneleri üzerinde bir denklik bağıntısıdır.
:::

::: proof
Birim kendi tersidir, çünkü $1_X \circ 1_X = 1_X$. $f^{-1}$ için denklemler, $f$ için denklemlerin öbür yönden okunmasıdır. Bileşke için,
$$ (f^{-1} \circ g^{-1}) \circ (g \circ f) = f^{-1} \circ (g^{-1} \circ g) \circ f = f^{-1} \circ f = 1_X , $$
ve aynı biçimde $(g \circ f) \circ (f^{-1} \circ g^{-1}) = 1_Z$.
:::

::: lean prop:cat-iso-compose
:::

## Önceki kitapların kategorilerinde izomorfizmalar

::: example ex:cat-iso-concrete (Yapılı kümelerin izomorfizmaları)
1. $\mathsf{Set}$ içinde izomorfizmalar birebir örten fonksiyonlardır, çünkü bir fonksiyonun ters fonksiyonu ancak ve ancak fonksiyon birebir örten ise vardır (F1).
2. $\mathsf{Grp}$ içinde izomorfizmalar birebir örten homomorfizmalardır. Birebir örten bir $f$ homomorfizmasının ters fonksiyonu yine bir homomorfizmadır (A3): $f^{-1}(ab) = f^{-1}(f(f^{-1}(a)) f(f^{-1}(b))) = f^{-1}(a) f^{-1}(b)$. Aynısı $\mathsf{Ring}$, $\mathsf{Vect}_K$ ve $\mathsf{Mod}_R$ içinde de geçerlidir.
3. $\mathsf{Top}$ içinde izomorfizmalar homeomorfizmalardır (G1, @def:tmap-homeomorphism).
4. $\mathrm{Mat}_K$ içinde izomorfizmalar tersinir kare matrislerdir. Tersi olan bir $A \colon m \to n$ matrisinde $m = n$ olur, çünkü bu matris bir $K^m \to K^n$ doğrusal izomorfizması verir. Yani $m \cong n$ yalnızca $m = n$ olduğunda geçerlidir.
5. $\mathsf{B}M$ içinde izomorfizmalar $M$ monoidinin tersinir elemanlarıdır. $\mathsf{B}(\mathbb{N}, +)$ içinde yalnızca $0$ bir izomorfizmadır, $\mathsf{B}(\mathbb{Z}, \cdot)$ içinde ise yalnızca $1$ ve $-1$.
:::

Madde 1 ve 2 bir farkı gizler. $\mathsf{Grp}$ içinde bir morfizma ancak ve ancak birebir örten ise izomorfizmadır. $\mathsf{Top}$ içinde bu geçerli değildir.

::: pitfall pit:cat-bijective-not-iso (Birebir örten bir morfizma izomorfizma olmak zorunda değildir)
$\mathsf{Top}$ içinde $[0, 1)$ aralığından $S^1$ çemberine giden $w(t) = (\cos 2\pi t, \sin 2\pi t)$ dönüşümü sürekli ve birebir örtendir, ama tersi sürekli değildir (G1, @ex:tmap-wrap). Dolayısıyla $w$, $\mathsf{Top}$'un bir izomorfizması değildir. $\mathsf{Pos}$ içinde, yalnızca $0 \le 0$ ve $1 \le 1$ bağıntılarının olduğu $\{0, 1\}$ kümesinden $0 < 1$ zincirine giden birim dönüşüm monoton ve birebir örtendir, ama tersi monoton değildir. İzomorfizma olmak, morfizmanın kendi kategorisindeki bir özelliğidir. Altta yatan fonksiyonun bir özelliği değildir.
:::

İnce bir kategoride, geri dönen bir ok varsa ters kendiliğinden gelir.

::: proposition prop:cat-poset-iso (Bir ön sıralamada izomorfizmalar)
Bir ön sıralamanın kategorisinde ancak ve ancak $x \le y$ ve $y \le x$ ise $x \cong y$ olur. Bir kısmi sıralamanın kategorisinde tek izomorfizmalar birimlerdir.
:::

::: proof
$x \le y$ ve $y \le x$ ise iki okun bileşkeleri $x \to x$ ve $y \to y$ okları olur. İnce bir kategoride bunlar birimdir, dolayısıyla oklar birbirinin tersidir. Tersine, bir $x \to y$ izomorfizması ve tersi $x \le y$ ile $y \le x$ sonucunu verir. Bir kısmi sıralamada bu iki bağıntı ters simetri ile $x = y$ verir ve $x \to x$ yönündeki tek ok $1_x$'tir.
:::

::: lean prop:cat-poset-iso
:::

Böylece $12$'nin bölenlerinde tek izomorfizmalar $6$ birimdir. `TestDivisorsOf12` testi bunu `fincat` paketinin `Inverse` fonksiyonuyla kontrol eder. Bu fonksiyon ters yöndeki hom-kümesinde, @def:cat-isomorphism içindeki iki denklemi de sağlayan bir morfizma arar. $\mathbb{Z}$ üzerindeki bölünebilirlik ön sıralamasında $n$ ve $-n$ nesneleri izomorf nesnelerdir ve eşit değildir.

## Grupoitler

::: definition def:cat-groupoid (Grupoit)
Her morfizmasının bir izomorfizma olduğu kategoriye **grupoit** (groupoid) denir.
:::

::: lean def:cat-groupoid
:::

::: example ex:cat-groupoids (Grupoitler)
1. Bir $G$ grubu için $\mathsf{B}G$ kategorisi bir grupoittir, çünkü her elemanın bir tersi vardır. Tersine, $\mathsf{B}M$ bir grupoitse $M$ monoidi bir gruptur. Tek nesnesi olan bir grupoit bir gruptur.
2. Her ayrık kategori bir grupoittir, çünkü birimler izomorfizmadır.
3. Bir küme üzerindeki $\sim$ denklik bağıntısı bir ön sıralamadır ve $x \sim y$ ifadesi $y \sim x$ sonucunu verdiği için kategorisi, @prop:cat-poset-iso gereğince, bir grupoittir.
4. Sonlu kümeler ve aralarındaki birebir örten fonksiyonlar bir grupoit oluşturur. Bu grupoitte iki sonlu küme ancak ve ancak eleman sayıları aynı ise izomorf nesnelerdir, dolayısıyla izomorf nesne sınıfları doğal sayılardır.
5. Herhangi bir $\mathcal{C}$ kategorisi için, $\mathcal{C}$'nin nesneleri ve izomorfizmaları, @prop:cat-iso-compose gereğince, bir grupoit oluşturur. Buna $\mathcal{C}$'nin *çekirdeği* (core) denir. Madde 4'teki grupoit, sonlu kümeler kategorisinin çekirdeğidir.
:::

`TestCyclicGroup` testi, @fig:cat-monoid içindeki $\mathsf{B}(\mathbb{Z}/3)$ kategorisini kurar ve üç morfizmasının her biri için bir ters bulur.

Grupoit, birçok nesnesi olan bir gruptur. Bir grupoitte her $X$ nesnesinin, kendisine giden izomorfizmalarından oluşan $\mathcal{C}(X, X)$ grubu vardır. Buna *otomorfizma grubu* denir. $f \colon X \to Y$ bir izomorfizma ise $g \mapsto f \circ g \circ f^{-1}$ dönüşümü, $\mathcal{C}(X, X)$ grubundan $\mathcal{C}(Y, Y)$ grubuna bir grup izomorfizmasıdır. Dolayısıyla bütün nesnelerin izomorf olduğu bir grupoitte, bir grubun eşlenik alt gruplarında olduğu gibi, bütün otomorfizma grupları izomorftur.

Grupoitler topolojide ortaya çıkar. Bir uzayın noktaları ve aralarındaki yollar, homotopi farkıyla alındığında (G1, @def:fsp-homotopy), temel grupoit denen bir grupoit oluşturur. Bir noktanın otomorfizma grubu, o noktadaki temel gruptur.

::: check chk:cat-isomorphisms
1. $\mathbb{Z}/6$'nın çarpımsal monoidinin kategorisi olan $\mathsf{B}(\mathbb{Z}/6, \cdot)$ içinde hangi morfizmalar izomorfizmadır?
2. $x \mapsto x^3$ dönüşümü $\mathbb{R}$'den $\mathbb{R}$'ye $\mathsf{Set}$'in bir izomorfizması mıdır? $\mathsf{Top}$'un? $\mathsf{Vect}_{\mathbb{R}}$'nin?
3. $\mathsf{B}\,\mathsf{Set}(\mathbb{N}, \mathbb{N})$ içinde $g \circ f = 1$ ama $f \circ g \neq 1$ olan bir $f$ morfizması ile bir $g$ morfizması verin.
:::
