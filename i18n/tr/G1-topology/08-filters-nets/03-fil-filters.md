---
title: Filtreler
source: content/G1-topology/08-filters-nets/03-fil-filters.md
source_hash: "d6fbdca7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ağ, uzayla hiçbir ilgisi olmayan bir indis kümesi taşır. Bir filtre ise limitler için önemli olanı saklar: ağın sonunda içinde bulunduğu kümelerin ailesi. Bu kısımda $X$ bir topolojik uzaydır ve filtreleri $\mathcal{F}$ ve $\mathcal{G}$ gibi el yazısı harflerle yazarız.

F3'ten (@def:club-filter) hatırlayın: bir $X$ kümesi üzerinde filtre, $X$'in alt kümelerinden oluşan ve dört özelliği olan bir $\mathcal{F}$ ailesidir. Bu özellikler şunlardır: $X \in \mathcal{F}$, $\emptyset \notin \mathcal{F}$, bir üyenin üst kümesi bir üyedir ve iki üyenin kesişimi bir üyedir. $A \in \mathcal{F}$ ifadesini “$A$ büyüktür” diye okuyun. Çoğu filtre listelenemeyecek kadar büyüktür ve onları daha küçük bir aile verir.

::: definition def:fil-filter-base (Filtre tabanı)
$X$ üzerinde bir **filtre tabanı** (filter base), $X$'in boş olmayan alt kümelerinden oluşan boş olmayan bir $\mathcal{B}$ ailesidir ve $\mathcal{B}$'nin iki üyesinin kesişimi $\mathcal{B}$'nin bir üyesini içerir. $\mathcal{B}$ tarafından *üretilen* filtre, $\mathcal{B}$'nin bir üyesini içeren $A \subseteq X$ kümelerinin ailesidir.
:::

::: lean def:fil-filter-base
:::

Üretilen aile bir filtredir. $X$'i içerir, $\emptyset$'i içermez, çünkü $\mathcal{B}$'nin üyeleri boş değildir. $B$'yi içeren bir kümenin üst kümesi de $B$'yi içerir. $B, B' \in \mathcal{B}$ için $A \supseteq B$ ve $A' \supseteq B'$ ise $A \cap A'$, $B \cap B'$'yi içerir ve $B \cap B'$ de $\mathcal{B}$'nin bir üyesini içerir. Şunlar filtre tabanlarıdır:

- bir $(x_n)$ dizisi için kuyruklar $T_n = \{ x_m : m \ge n \}$, çünkü $T_n \cap T_m \supseteq T_{\max(n, m)}$;
- $\mathbb{R}$ üzerinde, $\varepsilon > 0$ olmak üzere $(x - \varepsilon, x + \varepsilon)$ açık aralıkları;
- $\mathbb{R}$ üzerinde, bir ışın içeren kümelerin filtresini üreten $(a, \infty)$ ışınları.

## Komşuluk filtresi

::: definition def:fil-neighbourhood-filter (Komşuluk filtresi)
Bir $x$ noktasının **komşuluk filtresi** (neighbourhood filter), $x$'in komşuluklarının ailesi olan $\mathcal{N}(x)$'tir.
:::

::: lean def:fil-neighbourhood-filter
:::

Bu, @def:tsp-neighbourhood tanımındaki $\mathcal{N}(x)$ ailesinin 1'den 3'e kadar olan özellikleri sayesinde bir filtredir: her komşuluk $x$'i içerir, dolayısıyla hiçbiri boş değildir. $x$ etrafındaki açık kümeler, onu üreten bir filtre tabanı oluşturur. Bir metrik uzaydaki $B(x, 1/n)$ yuvarları gibi, $x$ noktasındaki bir komşuluk tabanı da öyledir. @fig:fil-neighbourhood-filter birkaç üyeyi çiziyor.

::: figure fig:fil-neighbourhood-filter {fig=g1-fil-neighbourhood-filter width=0.9}
Düzlemin bir $x$ noktasının komşuluk filtresinin üyeleri. (a) $x$ etrafında üç disk, bir filtre tabanı. (b) $x$ etrafında bir kare. (c) $x$'e ulaşmayan bir yarığı olan bir disk. (d) (b) ve (c) kümelerinin kesişimi. (b)'den (d)'ye kadar her küme $x$ etrafındaki kesikli diski içerir, bu yüzden filtrenin bir üyesidir, ama disk değildir.
:::

::: definition def:fil-filter-limit (Filtrenin limiti)
$X$ üzerinde bir $\mathcal{F}$ filtresi, $\mathcal{N}(x) \subseteq \mathcal{F}$ olduğunda $x$'e **yakınsar** (converges) ve $\mathcal{F} \to x$ yazılır. Her komşuluğu $\mathcal{F}$'nin her üyesiyle kesişen bir $x$ noktasına, yani her $A \in \mathcal{F}$ için $x \in \overline{A}$ olan noktaya, $\mathcal{F}$'nin *kümelenme noktası* denir.
:::

::: lean def:fil-filter-limit
:::

Bir filtre, $x$'in her komşuluğu büyük olduğunda $x$'e yakınsar. Bir $\mathcal{B}$ filtre tabanı, filtresi $x$'e yakınsadığında, yani $x$'in her komşuluğu $\mathcal{B}$'nin bir üyesini içerdiğinde $x$'e yakınsar. Bir dizi ancak ve ancak kuyrukları $x$'e yakınsıyorsa $x$'e yakınsar: ikisi de her komşuluğun bir indisten itibaren bütün terimleri içerdiğini söyler. Tanımdan üç sonuç çıkar.

- $\mathcal{N}(x) \to x$ ve bu, $x$'e yakınsayan en küçük filtredir.
- $\mathcal{F} \to x$ ve $\mathcal{F} \subseteq \mathcal{G}$ ise $\mathcal{G} \to x$. Daha büyük bir filtreye *daha ince* denir.
- $\mathcal{F} \to x$ ise $x$, $\mathcal{F}$'nin bir kümelenme noktasıdır, çünkü bir $N$ komşuluğu ve bir $A$ üyesi ikisi de $\mathcal{F}$ içindedir, dolayısıyla $N \cap A \in \mathcal{F}$ boş değildir.

::: lemma lem:fil-cluster-finer (Kümelenme noktaları ve daha ince filtreler)
Bir $x$ noktası ancak ve ancak bir $\mathcal{G} \supseteq \mathcal{F}$ filtresi $x$'e yakınsıyorsa $\mathcal{F}$ filtresinin bir kümelenme noktasıdır.
:::

::: proof
$x$ bir kümelenme noktası olsun. $N \in \mathcal{N}(x)$ ve $A \in \mathcal{F}$ olmak üzere $N \cap A$ kümeleri boş değildir ve $(N \cap A) \cap (N' \cap A') = (N \cap N') \cap (A \cap A')$ yine bu biçimdedir. Yani bir filtre tabanı oluştururlar. Bu tabanın $\mathcal{G}$ filtresi her $A = X \cap A$ kümesini ve her $N = N \cap X$ kümesini içerir, dolayısıyla $\mathcal{G} \supseteq \mathcal{F}$ ve $\mathcal{G} \to x$. Tersine, $\mathcal{G} \supseteq \mathcal{F}$ filtresi $x$'e yakınsıyorsa $x$, $\mathcal{G}$'nin bir kümelenme noktasıdır, dolayısıyla daha küçük olan $\mathcal{F}$ ailesinin de kümelenme noktasıdır.
:::

::: lean lem:fil-cluster-finer
:::

Bu, @thm:fil-cluster-subnet teoreminin filtre dilindeki hâlidir ve alt ağın yerini daha ince bir filtre alır. İspat daha kısadır, çünkü yeni bir indis kümesi gerektirmez.

Bir dönüşüm bir filtreyi ileri taşır. $f \colon X \to Y$ bir dönüşüm ve $\mathcal{F}$, $X$ üzerinde bir filtre olsun. *Görüntü filtresi* şudur:
$$ f(\mathcal{F}) = \{ B \subseteq Y : f^{-1}(B) \in \mathcal{F} \} . $$ {#eq:fil-image-filter}
Bu bir filtredir: $f^{-1}(Y) = X$, $f^{-1}(\emptyset) = \emptyset$ ve ters görüntüler içermeleri ve kesişimleri korur. $A \in \mathcal{F}$ olmak üzere $f(A)$ kümeleri $f(\mathcal{F})$'nin bir tabanını oluşturur, çünkü $f^{-1}(B) \in \mathcal{F}$ ise $f(f^{-1}(B)) \subseteq B$ olur ve $A \subseteq f^{-1}(f(A))$. Bir $x \colon \mathbb{N} \to X$ dizisi için, $\mathbb{N}$'nin Fréchet filtresinin (@def:club-frechet) görüntüsü kuyrukların filtresidir.

## Kapanış, süreklilik ve limitler

Önceki kısmın üç teoreminin filtre biçimleri vardır ve ispatlar seçim gerektirmez.

::: theorem thm:fil-closure-filters (Filtrelerle kapanış, süreklilik ve limitler)
1. Bir $x$ noktası ancak ve ancak $A$'yı içeren bir filtre $x$'e yakınsıyorsa $\overline{A}$ içindedir.
2. Bir $f \colon X \to Y$ dönüşümü ancak ve ancak $f(\mathcal{N}(x)) \to f(x)$ ise $x$'te süreklidir ve bu durumda $\mathcal{F} \to x$ olan her filtre için $f(\mathcal{F}) \to f(x)$.
3. Bir $X$ uzayı ancak ve ancak $X$ üzerindeki her filtrenin en çok bir limiti varsa Hausdorff uzayıdır.
:::

::: proof
1. $x \in \overline{A}$ olsun. O zaman $x$'in her komşuluğu $A$ ile kesişir, dolayısıyla $x$, $\{ B : B \supseteq A \}$ filtresinin bir kümelenme noktasıdır ve @lem:fil-cluster-finer lemması $A$'yı içeren ve $x$'e yakınsayan bir $\mathcal{G}$ filtresi verir. Tersine, $A \in \mathcal{F}$ ve $\mathcal{F} \to x$ ise $x$'in her $N$ komşuluğu $\mathcal{F}$ içindedir, dolayısıyla $N \cap A \ne \emptyset$.

2. $f$ dönüşümü, her $V \in \mathcal{N}(f(x))$ için $x$'in bir $U$ komşuluğunun $U \subseteq f^{-1}(V)$ sağlaması durumunda, yani $f^{-1}(V) \in \mathcal{N}(x)$ olduğunda $x$'te süreklidir. Bu, $\mathcal{N}(f(x)) \subseteq f(\mathcal{N}(x))$ demektir. $\mathcal{F} \supseteq \mathcal{N}(x)$ ise $f(\mathcal{F}) \supseteq f(\mathcal{N}(x)) \supseteq \mathcal{N}(f(x))$.

3. $X$ bir Hausdorff uzayı olsun ve $\mathcal{F}$, $x$'e ve $y \ne x$ noktasına yakınsasın. $U \ni x$ ve $V \ni y$ ayrık açık kümeleri $\mathcal{F}$ içindedir ve $U \cap V = \emptyset$ de öyledir, bu ise yanlıştır. Tersine, hiçbir ayrık açık küme çifti $x \ne y$ noktalarını ayırmıyorsa, $N \in \mathcal{N}(x)$ ve $M \in \mathcal{N}(y)$ olmak üzere $N \cap M$ kümeleri boş değildir ve bir filtre tabanı oluşturur. Bu tabanın filtresi $\mathcal{N}(x)$ ve $\mathcal{N}(y)$'yi içerir, dolayısıyla iki noktaya da yakınsar.
:::

::: lean thm:fil-closure-filters
:::

## Mathlib'de filtreler

Mathlib her limiti filtrelerle ifade eder [@mathlib2026]. Bir `X` tipi üzerindeki filtre, `Filter X` tipinin bir terimidir. Mathlib $\emptyset \notin \mathcal{F}$ koşulunu kaldırır, dolayısıyla bütün alt kümelerin ailesi de bir filtredir ve `Filter.NeBot` sınıfı $\emptyset$ içermeyen bir filtre ister. Mathlib filtreleri ters içermeye göre sıralar: $\mathcal{F} \le \mathcal{G}$, $\mathcal{G} \subseteq \mathcal{F}$ demektir, yani daha ince bir filtre daha küçüktür. Komşuluk filtresi `nhds x` ile gösterilir, `𝓝 x` diye yazılır ve $\mathcal{F} \to x$ ifadesi `F ≤ 𝓝 x` olur. Görüntü filtresi `Filter.map f F` ile gösterilir.

O zaman tek bir tanım bütün limitleri kapsar. `Filter.Tendsto f F G`, `Filter.map f F ≤ G` demektir: $\mathcal{G}$'nin her üyesinin $f$ altındaki ters görüntüsü $\mathcal{F}$'nin bir üyesidir. Bir $u$ dizisi, `Tendsto u atTop (𝓝 x)` olduğunda $x$'e yakınsar; burada `ℕ` üzerindeki `Filter.atTop`, kuyrukların filtresidir. Herhangi bir yönlendirilmiş küme üzerindeki `atTop` ile aynı biçim, bir ağın limitini verir. Bir $f$ fonksiyonu, `Tendsto f (𝓝 x) (𝓝 (f x))` olduğunda $x$'te süreklidir; bu `ContinuousAt f x` ifadesidir ve @thm:fil-closure-filters teoreminin 2. maddesidir. $t \ne a$ olmak üzere $t \to a$ için $f(t)$'nin limiti, $a$'nın bir $N$ komşuluğu için $N \setminus \{ a \}$ kümesini içeren kümelerin filtresi olan `nhdsWithin a {a}ᶜ` filtresini kullanır. Filtrelerle, `Tendsto` üzerine tek bir lemma dizilere, bir noktadaki fonksiyonlara, sonsuzdaki fonksiyonlara ve sonlu kümeler üzerindeki toplamlara hizmet eder.

::: check chk:fil-filters
1. $\varepsilon > 0$ olmak üzere $[x, x + \varepsilon)$ aralıklarının ailesi $\mathbb{R}$ üzerinde bir filtre tabanı mıdır? Sorgenfrey doğrusunda hangi komşuluk filtresini üretir?
2. $\mathcal{F}$, $\mathbb{R}$'nin bir $(a, \infty)$ ışını içeren alt kümelerinin filtresi olsun. $\mathbb{R}$'de yakınsar mı? Bir kümelenme noktası var mı?
3. $\mathbb{R}$ üzerinde $f(x) = x^2$ olsun. $f(\mathcal{N}(0))$ için bir filtre tabanı bulun.
:::
