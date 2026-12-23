---
title: Hacim ve Hodge yıldızı
source: content/A2-advanced-linear-algebra/12-exterior-algebra/06-wedge-volume.md
source_hash: "dc8249b8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda $V$, A1'deki gibi, sonlu $n$ boyutlu gerçek bir iç çarpım uzayıdır. Vektörlerin iç çarpımı $k$-vektörlerin bir iç çarpımını verir; bu iç çarpımda $v_1 \wedge \dots \wedge v_k$'nın uzunluğu, $v_i$'ler üzerine kurulan kutunun $k$ boyutlu hacmidir.

::: proposition prop:wedge-inner ($k$-vektörlerin iç çarpımı) {lean="none: Mathlib has the bilinear form on exterior powers from a bilinear form, but not the orthonormal basis e_S for an inner product"}
$\Lambda^k V$ üzerinde, şu koşulu her $u_1, \dots, u_k, v_1, \dots, v_k \in V$ için sağlayan tek bir iç çarpım vardır:
$$ \langle u_1 \wedge \dots \wedge u_k , \, v_1 \wedge \dots \wedge v_k \rangle = \det \big[ \langle u_i, v_j \rangle \big]_{i, j = 1}^{k} $$ {#eq:wedge-inner}
$e_1, \dots, e_n$, $V$'nin bir ortonormal tabanı ise $e_S$'ler $\Lambda^k V$'nin bir ortonormal tabanını oluşturur.
:::

::: proof
@eq:wedge-inner eşitliğinin sağ tarafı, satırları dolduran $u_i$'lerde ve sütunları dolduran $v_j$'lerde çok doğrusal ve alternedir. @prop:wedge-product-exists önermesindeki gibi iki kez kullanılan evrensel özellik, bu değerleri alan tek bir çift doğrusal $B$ formu verir. $S \ne T$ kümeleri için $[\langle e_{s_i}, e_{t_j} \rangle]$ matrisinin bir sıfır satırı vardır, $S = T$ için ise bu matris birim matristir. Dolayısıyla $e_S$'ler $B$'ye göre ortonormaldir ve $B$ bir iç çarpımdır. Ayrıntılar @exr:wedge-inner-proof alıştırmasında isteniyor.
:::

Demek ki bir $k$-vektörün $|\alpha|$ normu, bir $e_S$ ortonormal tabanındaki katsayılarının listesinin uzunluğudur.

::: theorem thm:wedge-gram-volume (Bir kama çarpımından hacim) {lean="none: the proof needs the inner product of k-vectors and the Cauchy-Binet formula, which Mathlib does not have"}
$v_1, \dots, v_k \in V$ olsun; $G = [\langle v_i, v_j \rangle]$ bunların Gram matrisi, $A$ da bunların bir ortonormal tabandaki koordinatlarından oluşan $n \times k$ matris olsun. Bu durumda şu geçerlidir:
$$ |v_1 \wedge \dots \wedge v_k|^2 = \det G = \sum_{S} \det(A_S)^2 , $$ {#eq:wedge-gram-volume}
burada $S$, $\{1, \dots, n\}$ kümesinin $k$ elemanlı alt kümeleri üzerinde değişir. $v_i$'ler bağımsızsa $|v_1 \wedge \dots \wedge v_k|$, ayrıtları $v_1, \dots, v_k$ olan paralelotopun $k$ boyutlu hacmidir. Bağımlılarsa üç taraf da 0'dır.
:::

::: proof
İlk eşitlik, @eq:wedge-inner eşitliğinde $u_i = v_i$ alınarak elde edilir. İkincisi için @eq:wedge-coords, kama çarpımının @prop:wedge-inner önermesindeki $e_S$ ortonormal tabanında $\det(A_S)$ katsayılarını verir ve normun karesi bunların karelerinin toplamıdır. Koordinatlarla $G = A^{\mathsf T} A$ olur, bu yüzden bağımsız $v_i$'ler için hacimle ilgili ifade @prop:lsq-gram-determinant önermesidir. Bağımlı $v_i$'ler için @thm:wedge-independence gereğince kama çarpımı 0'dır.
:::

İkinci eşitlik aynı zamanda $A^{\mathsf T} A$ için @eq:wedge-cauchy-binet Cauchy-Binet formülüdür. Sözle: $k$ boyutlu bir hacmin karesi, onun $k$ boyutlu koordinat düzlemleri üzerindeki gölgelerinin hacimlerinin karelerinin toplamıdır. $k = 1$ için bu, Pisagor teoremidir: $|v|^2 = \sum_i v_i^2$; $k = 2$ için de Lagrange özdeşliğidir:
$$ |u|^2 |v|^2 - \langle u, v \rangle^2 = \sum_{i < j} (u_i v_j - u_j v_i)^2 . $$ {#eq:wedge-lagrange}
$\theta$, $u$ ile $v$ arasındaki açı olmak üzere sol taraf $|u|^2 |v|^2 (1 - \cos^2 \theta) = (|u|\, |v| \sin \theta)^2$'dir; bu da @fig:wedge-gram içindeki resimde olduğu gibi tabanın yükseklikle çarpımının karesidir.

::: figure fig:wedge-gram {fig=a2-wedge-gram width=0.55}
$u = (2.2, 0)$ ve $v = (0.9, 1.3)$ üzerine kurulan paralelkenar, iki vektörün düzleminde çizilmiş. $u$ üzerindeki yüksekliği $h = |v| \sin \theta = 1.3$, alanı $|u|\, h = 2.86$'dır. Gram determinantı $|u|^2 |v|^2 - \langle u, v \rangle^2 = 4.84 \cdot 2.5 - 1.98^2 = 8.1796 = 2.86^2$'dir.
:::

## Yönelim ve hacim elemanı

0'ı çıkarılmış $\Lambda^n V$ doğrusunun iki yarısı vardır ve $V$'nin bir yönelimi bu yarılardan birinin seçimidir. Sıralı bir taban, kama çarpımı seçilen yarıdaysa pozitiftir. $\mathbb{R}^n$ için standart tabanın bulunduğu yarıyı seçeriz. @prop:wedge-subspace gereğince başka bir taban ancak ve ancak taban değiştirmenin determinantı pozitif ise pozitiftir.

İki pozitif ortonormal taban birbirinden determinantı 1 olan bir ortogonal matrisle ayrılır, bu yüzden @prop:wedge-subspace önermesinin 1. maddesi gereğince kama çarpımları aynıdır. Dolayısıyla yönelimli bir iç çarpım uzayının tek bir
$$ \mathrm{vol} = e_1 \wedge \dots \wedge e_n , \quad e_1, \dots, e_n \text{ herhangi bir pozitif ortonormal taban} , $$
elemanı vardır; buna hacim elemanı denir. Normu 1'dir ve $v_1 \wedge \dots \wedge v_n$, kutunun işaretli hacmi ile $\mathrm{vol}$'ün çarpımıdır.

## Hodge yıldızı

@thm:wedge-basis gereğince $\Lambda^k V$ ile $\Lambda^{n - k} V$'nin boyutları aynıdır. Bir iç çarpım ve bir yönelim, bunlar arasında bir izomorfizma verir. $k$ elemanlı bir $S \subseteq \{1, \dots, n\}$ kümesi için tümleyenini $S'$ ile, şu eşitliği sağlayan işareti de $\varepsilon(S) = \pm 1$ ile gösterelim:
$$ e_S \wedge e_{S'} = \varepsilon(S) \, \mathrm{vol} . $$
@prop:wedge-product-rules önermesinin 4. maddesi gereğince $\varepsilon(S) = (-1)^m$'dir; burada $m$, $s > t$ olan $s \in S$, $t \in S'$ ikililerinin sayısıdır.

::: proposition prop:wedge-hodge-exists (Hodge yıldızının varlığı) {lean="none: Mathlib has a Hodge star on exterior powers, but not the identity alpha wedge star beta equals the inner product of alpha and beta times vol"}
$V$, $n$ boyutlu yönelimli bir gerçek iç çarpım uzayı ve $0 \le k \le n$ olsun. Şu koşulu sağlayan tek bir $\star : \Lambda^k V \to \Lambda^{n - k} V$ doğrusal dönüşümü vardır:
$$ \alpha \wedge \star \beta = \langle \alpha, \beta \rangle \, \mathrm{vol} \quad \text{şu elemanların her biri için: } \alpha, \beta \in \Lambda^k V . $$ {#eq:wedge-hodge}
Pozitif bir ortonormal tabanda bu dönüşüm $\star e_S = \varepsilon(S)\, e_{S'}$ ile verilir.
:::

::: proof
$\star$'ı taban üzerinde $\star e_T = \varepsilon(T)\, e_{T'}$ ile tanımlayın. @eq:wedge-hodge eşitliğinin iki tarafı da çift doğrusaldır, bu yüzden $\alpha = e_S$ ve $\beta = e_T$ almak yeterlidir. $S \ne T$ ise $S$, $T'$ ile kesişir, dolayısıyla $e_S \wedge e_{T'} = 0 = \langle e_S, e_T \rangle$ olur. $S = T$ ise iki taraf da $\mathrm{vol}$'dür. Teklik için: iki değerin $\gamma$ farkı her $S$ için $e_S \wedge \gamma = 0$ sağlar ve bu, $\gamma$'nın her katsayısının 0 olmasını gerektirir (@exr:wedge-hodge-unique).
:::

::: definition def:wedge-hodge-star (Hodge yıldızı) {lean="none: the definition is the map of the statement on the existence of the Hodge star, which needs an identity that Mathlib does not have"}
@prop:wedge-hodge-exists önermesindeki $\star$ dönüşümüne $V$'nin **Hodge yıldızı** (Hodge star) denir.
:::

Tabandaki formül, $\star$'ın $e_S$ ortonormal tabanını işaretler farkıyla $e_{S'}$ ortonormal tabanına götürdüğünü gösterir, bu yüzden $\star$ iç çarpımı korur. İki uç için $\star 1 = \mathrm{vol}$ ve $\star \mathrm{vol} = 1$ olur. İki kez uygulanınca $\star \star e_S = \varepsilon(S)\, \varepsilon(S')\, e_S$ olur ve @prop:wedge-product-rules önermesinin 2. maddesi gereğince $e_{S'} \wedge e_S = (-1)^{k(n - k)} e_S \wedge e_{S'}$'dir, bu yüzden şu elde edilir:
$$ \star \star \alpha = (-1)^{k (n - k)} \alpha \quad \text{şu elemanlar için: } \alpha \in \Lambda^k V . $$

::: example ex:wedge-cross (Vektörel çarpım)
$V = \mathbb{R}^3$ olsun. Bu durumda $\star e_1 = e_2 \wedge e_3$, $\star e_2 = -e_1 \wedge e_3$, $\star e_3 = e_1 \wedge e_2$ olur ve $\Lambda^2 \mathbb{R}^3$ üzerinde şu geçerlidir:
$$ \star (e_1 \wedge e_2) = e_3 , \qquad \star (e_1 \wedge e_3) = -e_2 , \qquad \star (e_2 \wedge e_3) = e_1 . $$
$p_{ij} = u_i v_j - u_j v_i$ olmak üzere $u \wedge v = p_{12}\, e_1 \wedge e_2 + p_{13}\, e_1 \wedge e_3 + p_{23}\, e_2 \wedge e_3$ için bu şunu verir:
$$ \star (u \wedge v) = (p_{23}, -p_{13}, p_{12}) = (u_2 v_3 - u_3 v_2, \; u_3 v_1 - u_1 v_3, \; u_1 v_2 - u_2 v_1) = u \times v , $$
yani @def:cross-product tanımındaki vektörel çarpım. $\star$ normu koruduğu için uzunluğu $|u \wedge v|$, yani paralelkenarın alanıdır. Burada $\star \star = 1$ olduğundan @eq:wedge-hodge eşitliği $w \wedge u \wedge v = \langle w, u \times v \rangle \, \mathrm{vol}$ verir. Sol taraf $w = u$ ve $w = v$ için 0'dır, bu yüzden $u \times v$, $u$'ya ve $v$'ye ortogonaldir.
:::

@fig:wedge-hodge içindeki resim, uzaydaki bir paralelkenarın Hodge yıldızını gösteriyor.

::: figure fig:wedge-hodge {fig=a2-wedge-hodge width=0.55}
$\mathbb{R}^3$ içinde Hodge yıldızı. $u = (1.2, 0.2, 0)$ ve $v = (0.3, 1, 0.4)$ üzerine kurulan paralelkenar için $u \wedge v = 1.14\, e_1 \wedge e_2 + 0.48\, e_1 \wedge e_3 + 0.08\, e_2 \wedge e_3$ ve $\star (u \wedge v) = (0.08, -0.48, 1.14) = u \times v$ olur. Bu vektör paralelkenara ortogonaldir ve uzunluğu paralelkenarın alanıdır.
:::

::: pitfall pit:wedge-cross-only-3 (Vektörel çarpım yalnızca 3 boyutta vardır)
$\mathbb{R}^n$ içinde $u \wedge v$'nin yıldızı $\Lambda^{n - 2} \mathbb{R}^n$ içindedir; bu uzay yalnızca $n = 3$ için vektörlerden oluşan bir uzaydır. $\mathbb{R}^4$ içinde $\star (e_1 \wedge e_2) = e_3 \wedge e_4$ bir vektör değil, bir düzlemdir. Bütün $n$'ler için geçerli kalan şey, uzunluğu ve düzlemiyle birlikte $u \wedge v$ kama çarpımının kendisidir.
:::

`examples/A2/exterior` içinde `Hodge` fonksiyonu $\star e_S = \varepsilon(S)\, e_{S'}$ kuralını terim terim uygular; işareti @sec:wedge-algebra kısmındaki `merge` fonksiyonundan alır.

::: check chk:wedge-volume
1. $(1, 1, 1)$ ve $(1, 0, -1)$ üzerine kurulan paralelkenarın alanını iki yolla bulun: Gram determinantıyla ve kama çarpımının katsayılarıyla.
2. $\mathbb{R}^4$ içinde $\star e_1$'i ve $\star (e_1 \wedge e_3)$'ü bulun.
3. $\star \star$, $\Lambda^1 \mathbb{R}^4$ üzerinde nedir? $\Lambda^2 \mathbb{R}^4$ üzerinde nedir?
:::
