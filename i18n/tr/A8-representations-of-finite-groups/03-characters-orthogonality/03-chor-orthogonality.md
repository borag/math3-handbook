---
title: "Ortogonallik bağıntıları"
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/03-chor-orthogonality.md
source_hash: "fa703a9d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_3$'ün indirgenemez karakterleri $1$, $\operatorname{sgn}$ ve düzlemin $2, 0, -1$ karakteridir. Her sınıfı $1, 3, 2$ büyüklüğüyle ağırlıklandırın ve satırların çarpımlarını alın. O zaman $1 \cdot 1 + 3 \cdot (-1) + 2 \cdot 1 = 0$ ve $1 \cdot 2 + 3 \cdot 0 + 2 \cdot (-1) = 0$ olur. Bu kısım, bu sıfırları açıklar.

## İç çarpım

::: definition def:chor-inner-product (Sınıf fonksiyonlarının iç çarpımı)
**Karakterlerin iç çarpımı** (inner product of characters), daha genel olarak $\varphi, \psi \in \mathcal{C}(G)$ sınıf fonksiyonlarının iç çarpımı şudur:
$$ \langle \varphi, \psi \rangle = \frac{1}{|G|}\sum_{g \in G}\varphi(g)\overline{\psi(g)}. $$
:::

::: lean def:chor-inner-product
:::

Bu, $\mathcal{C}(G)$ üzerinde bir Hermitsel iç çarpımdır, çünkü $\varphi \ne 0$ için $\langle \varphi, \varphi \rangle = \frac{1}{|G|}\sum_g |\varphi(g)|^2 > 0$ olur. Birinci değişkende doğrusal, ikinci değişkende eşlenik doğrusaldır. A2, @def:cip-hermitian-inner-product doğrusal değişkeni ikinci sıraya koyar; bu yüzden buradaki $\langle \varphi, \psi \rangle$, oradaki $\langle \psi, \varphi \rangle$'dir. Sınıflar $C_1, \dots, C_r$ ve $C$ üzerindeki değer $\varphi(C)$ ile gösterilirse
$$ \langle \varphi, \psi \rangle = \frac{1}{|G|}\sum_{k=1}^{r}|C_k|\,\varphi(C_k)\overline{\psi(C_k)}. $$
Bir $\psi$ karakteri için @prop:chor-basic gereğince $\overline{\psi(g)} = \psi(g^{-1})$'dir; dolayısıyla $\langle \varphi, \psi \rangle = \frac{1}{|G|}\sum_g \varphi(g)\psi(g^{-1})$ olur ve bu formülde karmaşık eşlenik yoktur.

## Ortonormallik

::: theorem thm:chor-orthogonality (Ortogonallik bağıntıları)
$\chi$ ve $\psi$, $G$'nin indirgenemez $V$ ve $W$ temsillerinin karakterleri olsun. O zaman $\langle \chi, \chi \rangle = 1$ olur; $V$ ile $W$ denk değilse $\langle \chi, \psi \rangle = 0$ olur. Bunlara **ortogonallik bağıntıları** (orthogonality relations) denir.
:::

::: proof
$\rho$ ve $\sigma$, $V$ ve $W$'nin sabit tabanlardaki matrisleri, dereceleri de $n$ ve $m$ olsun. Doğrusal bir $X: V \to W$ dönüşümü için şunu koyalım:
$$ X^{\circ} = \frac{1}{|G|}\sum_{g \in G}\sigma(g)X\rho(g)^{-1}. $$
$h \in G$ için $\sigma(h)X^{\circ}\rho(h)^{-1} = \frac{1}{|G|}\sum_g \sigma(hg)X\rho(hg)^{-1} = X^{\circ}$ olur, çünkü $g$, $G$'yi tararken $hg$ de $G$'yi tarar. Demek ki $X^{\circ}$ bir örgüleyen dönüşümdür. @thm:rgal-modules gereğince $V$ ve $W$ basit $\mathbb{C}[G]$-modülleridir ve $X^{\circ}$ bir modül dönüşümüdür.

$V$ ile $W$'nin denk olmadığını varsayalım. O zaman Schur lemmasından, A6, @thm:ssm-schur gereğince $X^{\circ} = 0$ olur. $X$ olarak, $(k, j)$ yerinde $1$, öteki yerlerde $0$ olan $E_{kj}$ matris birimini alalım. $X^{\circ}$'in $(i, l)$ elemanı şunu verir:
$$ \frac{1}{|G|}\sum_{g}\sigma(g)_{ik}\,\rho(g^{-1})_{jl} = 0 \quad \text{şu indislerin hepsi için: } i, k, j, l. $$
$k = i$ ve $l = j$ koyalım, $i$ ve $j$ üzerinden toplayalım. Sol taraf $\frac{1}{|G|}\sum_g \psi(g)\chi(g^{-1}) = \langle \psi, \chi \rangle$ olur. Demek ki $\langle \psi, \chi \rangle = 0$'dır ve bunun karmaşık eşleniği olan $\langle \chi, \psi \rangle$ de $0$'dır.

Şimdi $W = V$ ve $\sigma = \rho$ olsun. $\mathbb{C}$ cebirsel kapalı olduğundan A6, @prop:ssm-schur-closed gereğince bir $c$ sayısı için $X^{\circ} = cI$ olur. $X^{\circ}$'in her teriminin izi $\operatorname{tr}X$'tir, dolayısıyla $nc = \operatorname{tr}X$ olur. $X = E_{kj}$ için bu $X^{\circ} = \frac{\delta_{kj}}{n}I$ verir ve $(i, l)$ elemanı şöyle okunur:
$$ \frac{1}{|G|}\sum_{g}\rho(g)_{ik}\,\rho(g^{-1})_{jl} = \frac{\delta_{kj}\delta_{il}}{n}. $$
$k = i$ ve $l = j$ koyalım, $i$ ve $j$ üzerinden toplayalım. Sol taraf $\langle \chi, \chi \rangle$, sağ taraf $\sum_{i, j}\delta_{ij}/n = n/n = 1$ olur.
:::

::: lean thm:chor-orthogonality
:::

İspat, teoremden fazlasını verir: matris elemanlarının kendileri ortogonaldir. @fig:chor-orthogonality, teoremi $S_3$ için kontrol eder. Düzlemin karakterinin normu $\frac{1}{6}(1 \cdot 4 + 3 \cdot 0 + 2 \cdot 1) = 1$'dir.

::: figure fig:chor-orthogonality {fig=a8-chor-orthogonality width=0.95}
Solda: $S_3$'ün indirgenemez karakterleri, $1$, $(1\ 2)$ ve $(1\ 2\ 3)$ elemanlarının sınıfları üzerinde satırlar olarak; üstte $1, 3, 2$ sınıf büyüklükleri. Sağda: $\langle \chi_i, \chi_j \rangle$ iç çarpımlarının matrisi; her biri, sınıf büyüklükleriyle ağırlıklandırılmış ve $6$'ya bölünmüş üç çarpımın toplamıdır. Bu, birim matristir.
:::

## Katlılıklar

Aynı ortalama alma, örgüleyen dönüşümlerin bir uzayının boyutunu verir.

::: proposition prop:chor-hom-dim (Örgüleyen dönüşümler uzayının boyutu)
$G$'nin $V$ ve $W$ temsilleri için $\dim \operatorname{Hom}_G(V, W) = \langle \chi_V, \chi_W \rangle = \langle \chi_W, \chi_V \rangle$ olur.
:::

::: proof
Matrisleri $\tau(g)$ olan bir $U$ temsili için $p = \frac{1}{|G|}\sum_g \tau(g)$ olsun. O zaman her $h$ için $\tau(h)p = p$ olur, dolayısıyla $p$, $U$'yu $U^G$'nin içine götürür; $p$ ayrıca $U^G$'nin her vektörünü sabit bırakır. Demek ki $p$, $U^G$ üzerine bir izdüşümdür ve $\dim U^G = \operatorname{tr}p = \frac{1}{|G|}\sum_g \chi_U(g)$ olur; bu, Bölüm 2'nin formülüdür. @thm:rgal-hom-invariants gereğince $\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$'dir. @prop:chor-constructions gereğince $\operatorname{Hom}(V, W)$'nin karakteri $\overline{\chi_V}\chi_W$'dir. Demek ki $\dim \operatorname{Hom}_G(V, W) = \frac{1}{|G|}\sum_g \chi_W(g)\overline{\chi_V(g)} = \langle \chi_W, \chi_V \rangle$ olur. Bu bir gerçek sayıdır, dolayısıyla karmaşık eşleniği olan $\langle \chi_V, \chi_W \rangle$'ye eşittir.
:::

::: lean prop:chor-hom-dim
:::

Maschke teoremi (Bölüm 2) gereğince her $V$ temsili indirgenemez temsillerin direkt toplamıdır. $W_1, \dots, W_k$, karakterleri $\chi_1, \dots, \chi_k$ olan ve hiçbir ikisi denk olmayan indirgenemez temsiller olsun ve $V \cong W_1^{a_1} \oplus \dots \oplus W_k^{a_k}$ olduğunu varsayalım. O zaman @prop:chor-constructions gereğince $\chi_V = a_1\chi_1 + \dots + a_k\chi_k$ olur.

::: corollary cor:chor-multiplicity (Karakterlerden katlılıklar) {lean="none: the proof needs the decomposition of a representation into irreducible ones and the fact that the character determines the representation, which is left to a later pass"}
Bu ayrışımda $a_i = \langle \chi_V, \chi_i \rangle$'dir. Demek ki indirgenemez bir $W$'ye denk olan toplam terimlerinin sayısı, $V$'nin her ayrışımında $\langle \chi_V, \chi_W \rangle$'dir.
:::

::: proof
@thm:chor-orthogonality gereğince $\langle \chi_V, \chi_i \rangle = \sum_j a_j\langle \chi_j, \chi_i \rangle = a_i$ olur. $W_i$'lerin hiçbirine denk olmayan indirgenemez bir $W$ için $\langle \chi_V, \chi_W \rangle = 0$'dır ve $W$, $0$ kez geçer.
:::

Bu sayı, A6, @prop:ssm-isotypic önermesindeki gibi, $W$'nin $V$'deki katlılığıdır. Burada $G$ üzerinden tek bir toplamdan elde edilir.

::: corollary cor:chor-determines (Karakter temsili belirler) {lean="none: the proof needs the decomposition of a representation into irreducible ones and the fact that the character determines the representation, which is left to a later pass"}
$G$'nin aynı karaktere sahip iki temsili denktir.
:::

::: proof
$V$ ve $V'$ temsillerinin karakteri aynı $\chi$ olsun. @cor:chor-multiplicity gereğince her indirgenemez $W$, ikisinde de $\langle \chi, \chi_W \rangle$ katlılığıyla geçer. Demek ki ikisi de indirgenemez temsillerin aynı direkt toplamına denktir.
:::

Bu, Kısım 3.1'in sorusunu yanıtlar. $S_3$'ün izleri aynı olan iki temsili denktir ve $P$ matrisi vardır. Sonuç, $\mathbb{C}$ cismini gerektirir: karakteristiği $p$ olan bir cisim üzerinde $I_p$'nin izi $0$'dır, bu yüzden iz katlılıkları göremez.

::: theorem thm:chor-irreducibility (İndirgenemezlik testi)
Bir $V \ne 0$ temsili ancak ve ancak $\langle \chi_V, \chi_V \rangle = 1$ ise indirgenemezdir.
:::

::: proof
Yukarıdaki ayrışımla $\langle \chi_V, \chi_V \rangle = \sum_{i, j}a_ia_j\langle \chi_i, \chi_j \rangle = a_1^2 + \dots + a_k^2$ olur. $a_i$'ler negatif olmayan tam sayılardır ve en az biri $0$'dan farklıdır. Toplam ancak ve ancak $a_i$'lerden biri $1$, ötekiler $0$ ise, yani $V$ indirgenemez ise $1$'dir.
:::

::: lean thm:chor-irreducibility
:::

Karenin düzleminin karakteri, $D_4$'ün büyüklükleri $1, 1, 2, 2, 2$ olan $1$, $r^2$, $\{r, r^3\}$, $\{s, sr^2\}$ ve $\{sr, sr^3\}$ sınıfları üzerinde $2, -2, 0, 0, 0$'dır. Normu $\frac{1}{8}(4 + 4) = 1$'dir, bu yüzden düzlem indirgenemezdir. $S_4$'ün standart karakterinin normu $\frac{1}{24}(9 + 6 \cdot 1 + 3 \cdot 1 + 0 + 6 \cdot 1) = 1$'dir, bu yüzden o da indirgenemezdir. Genel olarak normun $2$ olması, denk olmayan iki toplam terimi demektir; normun $4$ olması ise hiçbir ikisi denk olmayan dört indirgenemez toplam terimi ya da iki kez geçen bir indirgenemez toplam terimi demektir.

::: check chk:chor-orthogonality
1. $Q_8$'in derecesi $2$ olan karakterinin normunun $1$ olduğunu gösterin.
2. Bir karakterin normu $3$'tür. Temsil hakkında ne söyleyebilirsiniz?
3. $S_3$'ün hangi temsilinin karakteri $4, 0, -2$'dir?
:::
