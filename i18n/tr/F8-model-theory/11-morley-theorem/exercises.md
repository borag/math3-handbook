---
title: "Alıştırmalar"
source: content/F8-model-theory/11-morley-theorem/exercises.md
source_hash: "36cfee65"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mcat-which-pairs {level=1}
Bu teorilerin hangilerinin bir Vaught çifti vardır? Bir çift ya da bir neden verin.

1. Sonsuz kümeler.
2. Uç noktasız yoğun doğrusal sıralamalar.
3. Hepsi sonsuz olan sonsuz sayıda sınıflı bir denklik bağıntısı.
4. $\operatorname{ACF}_0$.
5. $(\mathbb{Z}/4)^{(\omega)}$ grubunun teorisi.
:::

::: exercise exr:mcat-two-classes-count {level=1}
1. $T$, ikisi de sonsuz olan tam olarak iki sınıflı bir denklik bağıntısının teorisi olsun. $\aleph_1$ büyüklüğündeki ve $\aleph_3$ büyüklüğündeki modelleri izomorfizma farkıyla listeleyin.
2. Aynısını $\aleph_1$ büyüklüğü ve hepsi sonsuz olan tam olarak üç sınıf için yapın.
:::

::: exercise exr:mcat-two-sides {level=1}
Sayılabilir bir dilde, $\aleph_0$-kategorik olan ve hiçbir sayılamaz $\kappa$ için $\kappa$-kategorik olmayan tam bir teori verin. Ancak ve ancak $\kappa$ sayılamaz ise $\kappa$-kategorik olan bir tane verin. Bu bölümün hangi teoremi, $\aleph_1$-kategorik olan ama $\aleph_2$-kategorik olmayan hiçbir tam teori bulunmadığını söyler?
:::

::: exercise exr:mcat-vector-prime {level=1}
$T$, $\mathbb{Q}$ üzerindeki $V \neq 0$ vektör uzaylarının teorisi ve $A \subseteq V$ olsun. $A$ üzerindeki asal modeli bulun. $\mathbb{F}_2$ üzerindeki sonsuz vektör uzayları için ne değişir?
:::

::: exercise exr:mcat-skolem-rationals {level=2}
$(\mathbb{Q}, <)$'nun bir Skolem zenginleştirmesinde $f$, $x < y$ formülü için olan fonksiyon olsun; böylece bütün $x$'ler için $x < f(x)$ olur.

1. $f(x) = x + 1$'in izin verilen bir seçim olduğunu ve grafiğinin $(\mathbb{Q}, <)$ içinde parametresiz tanımlanabilir olmadığını gösterin.
2. $S \subseteq \mathbb{Q}$ herhangi bir küme olsun. $x, y$ değişkenlerindeki $y = y$ formülü için, $S$ parametrelerle tanımlanabilir olacak biçimde bir Skolem fonksiyonu seçin. $(\mathbb{Q}, <)$'nun bir Skolem zenginleştirmesinin $\mathbb{Q}$'nun verilen her alt kümesini tanımlayabileceği sonucunu çıkarın.
:::

::: exercise exr:mcat-continuum-types {level=2}
$\mathfrak{M}$, uç noktasız yoğun doğrusal sıralamaların teorisi için, $(\mathbb{R}, <)$ sıralı kümesi üzerinde, $b_0 < b_1 < b_2 < \cdots$ olan bir diziden elde edilen ayırt edilemez diziyle kurulan Ehrenfeucht-Mostowski modeli olsun. $\mathfrak{M}$, $A$ üzerinde $2^{\aleph_0}$ tip gerçekleyecek biçimde sayılabilir bir $A \subseteq M$ kümesi bulun. Bu neden @thm:mcat-few-types ile çelişmez?
:::

::: exercise exr:mcat-definable-size {level=2}
$T$ sayılamaz kardinallerde kategorik olsun.

1. $T$'nin sayılamaz bir $\mathfrak{M}$ modelindeki her sonsuz tanımlanabilir kümenin büyüklüğünün $\lvert M \rvert$ olduğunu gösterin.
2. Tersine, $T$ sayılabilir bir dilde, her sayılamaz modelinde her sonsuz tanımlanabilir kümenin büyüklüğü modelinkine eşit olan ω-kararlı bir teori olsun. $T$'nin sayılamaz kardinallerde kategorik olduğunu gösterin.
:::

::: exercise exr:mcat-indiscernible-prime {level=2}
$(a_i)_{i \in \mathbb{N}}$, karakteristiği $0$ olan cebirsel kapalı bir $K$ cisminde, birbirinden farklı elemanlardan oluşan bir ayırt edilemez dizi olsun. $a_i$'lerin cebirsel bağımsız olduğunu gösterin. $\{a_i : i \in \mathbb{N}\}$ üzerindeki asal modeli betimleyin ve bu cismin aşkınlık derecesini bulun.
:::

::: exercise exr:mcat-successor {level=2}
$S$ ardıl fonksiyonu olmak üzere $T = \operatorname{Th}(\mathbb{Z}, S)$ olsun.

1. $T$'nin modellerini betimleyin. Kaç tane sayılabilir model, $\aleph_1$ büyüklüğünde kaç model vardır?
2. Asal model hangisidir? Bir modelin elemanlarından oluşan bir $A$ kümesi üzerindeki asal modeli bulun.
:::

::: exercise exr:mcat-chain-classes {level=2}
$\mathcal{L}$'de ikili bir $E$ bağıntısı ve tekli bir $S$ fonksiyonu bulunsun. $T$ şunu söylesin: $E$ sonsuz sayıda sınıfı olan bir denklik bağıntısıdır, $S$ sonlu döngüsü olmayan birebir örten bir dönüşümdür ve bütün $x$'ler için $S(x) \mathrel{E} x$ olur.

1. $T$'nin modellerini betimleyin. $T$'nin tam ve ω-kararlı olduğunu gösterin.
2. $T$'nin izomorfizma farkıyla $2^{\aleph_0}$ sayılabilir modeli olduğunu gösterin.
3. $T$ için bir Vaught çifti bulun.

*İpucu.* Tamlık için sayılabilir bir modeli, her birinde $\aleph_0$ zincir bulunan $\aleph_0$ sınıflı bir modele genişletin.
:::

::: exercise exr:mcat-finite-classes {level=2}
$\mathfrak{M}$, her $n \geq 1$ için $n$ büyüklüğünde tam olarak bir sınıfı olan ve başka sınıfı olmayan bir $E$ denklik bağıntısıyla bir küme ve $T = \operatorname{Th}(\mathfrak{M})$ olsun.

1. Hiçbir $\chi(y)$ formülünün $T$'nin bütün modellerinde “$y$'nin sınıfı sonsuzdur” demediğini gösterin.
2. $T$ için bir Vaught çifti bulun.
:::

::: exercise exr:mcat-one-predicate {level=2}
$\mathcal{L}$'de tekli bir $P$ yüklemi bulunsun ve başka sembol bulunmasın. Sonsuz modelleri olan bütün tam $\mathcal{L}$-teorilerini ve her biri için kategorik olduğu sonsuz büyüklükleri bulun. Her birinin $\aleph_1$ büyüklüğünde kaç modeli vardır?
:::

::: exercise exr:mcat-not-complete {level=2}
$T$, sayılabilir bir dilde sonsuz bir modeli olan ve tam olması gerekmeyen bir teori olsun. $T$'nin en az bir sayılamaz $\kappa$ için $\kappa$-kategorik olduğunu varsayalım.

1. $T$'nin her sayılamaz $\lambda$ için $\lambda$-kategorik olduğunu gösterin.
2. Sonlu modelleri olan bir örnek verin. $T$ tam mıdır?
:::

::: exercise exr:mcat-atomic {level=3}
$T$ sayılabilir bir dilde ω-kararlı bir teori ve $\mathfrak{M}$, $A$ üzerinde, kurulmuş olması gerekmeyen herhangi bir asal model olsun.

1. $M$ içindeki her sonlu $b$ sıralısı için $\operatorname{tp}(b / A)$'nın yalıtılmış olduğunu gösterin.
2. $A$ sayılabilir olsun ve $\mathfrak{N}$, $A$'nın özdeşliği $\mathfrak{M}$'den $\mathfrak{N}$'ye bir kısmi elemanter dönüşüm olacak biçimde, $A$ üzerinde ikinci bir asal model olsun. $\mathfrak{M}$'den $\mathfrak{N}$'ye, $A$'nın her elemanını sabit bırakan bir izomorfizma olduğunu gösterin.
:::

::: exercise exr:mcat-rank-two {level=3}
$\mathfrak{N}$, $(\mathbb{Z}/4)^{(\omega)}$'nın teorisinin bir modeli ve $N_2 = \{x : 2x = 0\}$ olsun. @ex:morr-components gereğince grubun rankı $2$, derecesi $1$'dir. $N$'nin bir alt kümesinin, ancak ve ancak $N_2$'nin bir yan kümesinden sonlu sayıda elemanla ayrılıyorsa güçlü minimal olduğunu gösterin.
:::

::: exercise exr:mcat-lindstrom {level=3 source=lindstrom1964}
$T$, bir $\mathcal{L}$ dilinde, bütün aksiyomları, $\chi$ niceleyicisiz ve $x, y$ sıralılar olmak üzere, $\forall x \, \exists y \, \chi(x, y)$ biçiminde olan bir teori olsun. $T$'nin sonlu modeli olmasın ve $T$ en az bir $\kappa \geq \lvert \mathcal{L} \rvert$ için $\kappa$-kategorik olsun. $T$'nin model tam olduğunu ispatlayın.

*İpucu.* Önce $\kappa$ büyüklüğündeki modelin varlıksal kapalı olduğunu gösterin. Bir $\mathfrak{K}$ modeli daha büyük bir modelde varlıksal kapalı değilse, küçük modelinin büyüklüğü $\kappa$ olan böyle bir çift yapın.
:::

::: exercise exr:mcat-infinitely-many {level=4}
$T$ sayılamaz kardinallerde kategorik olsun ve $\aleph_0$-kategorik olmasın. Tek değişkenli, parametresiz, güçlü minimal bir $\varphi(x)$ formülü olduğunu varsayalım. $D(\mathfrak{M}) = \varphi(\mathfrak{M})$ ve $\emptyset$ üzerindeki bir tabanın büyüklüğü için $\dim \mathfrak{M}$ yazarız. $T$'nin sonsuz sayıda sayılabilir modeli olduğunu adım adım gösterin.

1. Sayılabilir iki modelin ancak ve ancak boyutları aynıysa izomorf olduğunu gösterin.
2. En az bir sayılabilir modelin boyutunun $\aleph_0$, en az bir sayılabilir modelin boyutunun da sonlu olduğunu gösterin. Modellerin boyutlarının en küçüğü $m$ olsun.
3. $\mathfrak{M}$'nin boyutu $m$ olsun. $D(\mathfrak{M})$'nin, $m$ elemanlı bir tabanın $D(\mathfrak{M})$ içindeki kapanışı olduğunu ve sonsuz olduğunu gösterin.
4. $n \geq m$ ve $B$, bir $\mathfrak{N}$ modeli için $D(\mathfrak{N})$ içinde $n$ elemanlı bağımsız bir küme olsun. $q$, $\varphi$'nin $\mathfrak{N}$'nin elemanter genişlemelerindeki, $B$ üzerinde cebirsel olmayan çözümlerinin $B$ üzerindeki tipi olsun. $q$'nun yalıtılmış olmadığını gösterin.
5. $B$ üzerindeki asal modelin boyutunun $n$ olduğu sonucunu çıkarın.
:::

::: exercise exr:mcat-lean {level=2 lean=true}
Lean'de Mathlib ile çalışın. `b : Module.Basis ι K V` ve `b' : Module.Basis ι' K V'`, bir `K` cismi üzerindeki iki vektör uzayının tabanları olsun. `e : ι ≃ ι'` indis tiplerinin birebir örten bir dönüşümü olsun. Bütün `i`'ler için `f (b i) = b' (e i)` olan bir `f : V ≃ₗ[K] V'` doğrusal denkliği olduğunu ispatlayın. Bu, @lem:mcat-dimension-decides ispatının hangi adımıdır?

*İpucu.* `Module.Basis.equiv`'i arayın.
:::

## Konuşalım

- *Öğretin.* Karakteristiği $0$ olan ve büyüklükleri aynı olan iki sayılamaz cebirsel kapalı cismin neden izomorf olduğunu bir arkadaşınıza açıklayın. Sonra Morley teoreminin bu akıl yürütmenin hangi kısmını her sayılamaz kardinallerde kategorik teori için koruduğunu açıklayın.
- Teorem, sayma hakkında bir ifade gibi görünür. İspatı size, sayımın söylemediği neyi söyler?
- Bir sınıf arkadaşınız şöyle diyor: “ω-kararlı bir teorinin az tipi vardır, dolayısıyla az modeli vardır.” Ona bu bölümün hangi teorilerini gösterirdiniz?
