---
title: "Dualitenin sonuçları"
source: content/G5-algebraic-topology/11-poincare-duality/06-pdual-consequences.md
source_hash: "dd01b762"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım @thm:pdual-closed teoreminin sonuçlarını çıkarır. Kup çarpımı, tümler derecelerdeki kohomolojiyi eşleştirir ve bu eşleşme mükemmeldir. Betti sayılarının simetrisini, boyutu tek sayı olan manifoldların Euler karakteristiğini, kesişim formunu ve $\mathbb{C}P^n$'nin halkasını verir.

$M$ kapalı bir $n$-manifold olsun. Her kompakt manifoldun homolojisi sonlu üreteçlidir [@hatcher2002, Sonuç A.8 ve A.9]. Demek ki @def:shom-betti tanımındaki $b_k = b_k(M)$ Betti sayıları tanımlıdır ve her $F$ cismi için $H_k(M; F)$'nin boyutu sonludur.

## Eşleşme

@prop:pdual-cap-cup önermesinin 2. maddesi gereğince $\langle a \smile b, [M] \rangle = \langle b, a \frown [M] \rangle$'dir. Demek ki kup çarpımlarının eşleşmesi, dualite dönüşümü ve ardından değerlendirmedir.

::: theorem thm:pdual-pairing (Kup çarpımı eşleşmesi) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$M$, kapalı ve $R$-yönlendirilmiş bir $n$-manifold olsun ve şunu ele alın:
$$ H^k(M; R) \times H^{n-k}(M; R) \to R , \qquad (a, b) \mapsto \langle a \smile b, [M] \rangle . $$ {#eq:pdual-pairing}

1. $R$ bir cisim ise eşleşme dejenere değildir. Her $a \ne 0$ için $\langle a \smile b, [M] \rangle \ne 0$ olan bir $b$ ve her $b \ne 0$ için aynı özelliği taşıyan bir $a$ vardır.
2. $R = \mathbb{Z}$ ise $\mathcal{T}^k$, $H^k(M)$'nin burulma alt grubu olsun. O zaman eşleşme, $H^k(M) / \mathcal{T}^k$ ile $H^{n-k}(M) / \mathcal{T}^{n-k}$'nin bir eşleşmesini indükler. Bunun herhangi iki tabandaki matrisi, determinantı $\pm 1$ olan bir kare matristir.
:::

::: proof
1. $a \ne 0$ olsun. O zaman @thm:pdual-closed gereğince $D a = a \frown [M] \ne 0$'dır. $\operatorname{Hom}(C_k(M), R)$ kozincirleri, $C_k(M; R)$ üzerindeki $R$-doğrusal dönüşümlerdir ve vektör uzaylarının bir tam dizisinin duali tamdır. Demek ki $H^{n-k}(M; R) \to \operatorname{Hom}_R(H_{n-k}(M; R), R)$ değerlendirmesi bir izomorfizmadır ve bir $b$ için $\langle b, D a \rangle \ne 0$'dır. Öteki yan için @thm:cup-commutative gereğince $a \smile b = \pm b \smile a$'dır ve aynı argüman $b$'ye uygulanır.
2. Bir burulma sınıfının bir çevrim üzerindeki değeri $\mathbb{Z}$'nin bir burulma elemanıdır, dolayısıyla $0$'dır. Demek ki eşleşme bölüm gruplarına geçer. @eq:coh-uct-z gereğince değerlendirme bir $H^{n-k}(M) / \mathcal{T}^{n-k} \cong \operatorname{Hom}(H_{n-k}(M), \mathbb{Z})$ izomorfizması verir. $\mathbb{Z}$'ye giden her homomorfizma $H_{n-k}(M)$'nin burulmasını $0$'a gönderir. @thm:pdual-closed gereğince $D$, bir $H^k(M) / \mathcal{T}^k \cong H_{n-k}(M) / \text{burulma}$ izomorfizması indükler. Bunlar birlikte, $H^{n-k}(M) / \mathcal{T}^{n-k}$'den $\operatorname{Hom}(H^k(M) / \mathcal{T}^k, \mathbb{Z})$'ye bir $b \mapsto (a \mapsto \langle b, D a \rangle)$ izomorfizması verir. İki grup da aynı ranklı ve serbesttir. Tabanlarda, bu dönüşümün matrisi eşleşmenin matrisidir ve $\mathbb{Z}^r$'nin bir izomorfizmasını veren bir tam sayı matrisinin determinantı $\pm 1$'dir.
:::

$F = \mathbb{Z}/2$ ile madde 1 her kapalı manifold için geçerlidir. $\mathbb{R}P^2$ üzerinde $H^1 \times H^1 \to \mathbb{Z}/2$ eşleşmesi $(1)$ matrisidir, dolayısıyla, @ex:cup-rp2 ile uyumlu olarak, $\alpha \smile \alpha \ne 0$'dır.

## Betti sayıları ve Euler karakteristiği

::: corollary cor:pdual-betti-symmetry (Betti sayılarının simetrisi) {lean="none: the proof needs Poincaré duality, which Mathlib does not have"}
$M$ kapalı, bağlantılı ve yönlendirilebilir bir $n$-manifold olsun. O zaman her $k$ için $b_k = b_{n-k}$'dir ve $H_k(M)$ ile $H_{n-k-1}(M)$'nin burulma alt grupları izomorftur. Kapalı her $M$ için $\dim H_k(M; \mathbb{Z}/2) = \dim H_{n-k}(M; \mathbb{Z}/2)$'dir.
:::

::: proof
$T_j$, $H_j(M)$'nin burulma alt grubu olsun. @thm:pdual-closed ve @eq:coh-uct-z gereğince
$$ H_k(M) \cong H^{n-k}(M) \cong \mathbb{Z}^{b_{n-k}} \oplus T_{n-k-1} . $$
Sonlu üreteçli bir değişmeli grup, burulma alt grubu ile serbest bir grubun toplamıdır ve ikisi de izomorfizma farkıyla belirlidir. Demek ki $b_k = b_{n-k}$ ve $T_k \cong T_{n-k-1}$'dir. Son ifade, $\mathbb{Z}/2$ ile @thm:pdual-closed teoreminden ve @thm:pdual-pairing ispatının cisim durumundan çıkar.
:::

Kapalı, bağlantılı ve yönlendirilebilir bir $3$-manifold için bu, $H_3 \cong \mathbb{Z}$, serbest olan $H_2 \cong \mathbb{Z}^{b_1}$ ve $H_0 \cong \mathbb{Z}$ verir. Bütün burulma $H_1$'dedir. $L(m, r)$ mercek uzayı için $H_\bullet = \mathbb{Z}, \mathbb{Z}/m, 0, \mathbb{Z}$'dir. $\mathbb{R}P^2$ için $\mathbb{Z}, \mathbb{Z}/2, 0$ gruplarının bu simetrisi yoktur, ama $\mathbb{Z}/2$ üzerindeki $1, 1, 1$ boyutlarının vardır.

::: example ex:pdual-three-torus (Boyutu 3 olan simit)
@prop:cup-tn gereğince $H^*(T^3)$'ün tabanı, $\alpha_{jk} = \alpha_j \alpha_k$ olmak üzere, $1$; $\alpha_1, \alpha_2, \alpha_3$; $\alpha_{23}, \alpha_{13}, \alpha_{12}$; $\alpha_{123}$'tür. Demek ki $H^3(T^3) \cong \mathbb{Z}$'dir. @eq:coh-uct-z gereğince $H^3(T^3)$, $\mathbb{Z}^{b_3}$ ile $H_2(T^3)$'ün burulma alt grubunun toplamıdır. Demek ki $b_3 = 1$'dir ve @thm:pdual-top-homology teoreminin 2. maddesi gereğince $T^3$ yönlendirilebilirdir. $\langle \alpha_{123}, [T^3] \rangle = 1$ olan yönlendirmeyi seçin.

Betti sayıları, @cor:pdual-betti-symmetry sonucunun gerektirdiği gibi, $1, 3, 3, 1$'dir. @thm:pdual-pairing teoremindeki $H^1 \times H^2 \to \mathbb{Z}$ eşleşmesi $(a, b)$'yi $\langle a \smile b, [T^3] \rangle$'e gönderir. İki indis eşit iken, $\alpha_i^2 = 0$ olduğundan, bir $\alpha_i \alpha_j \alpha_k$ çarpımı $0$'dır. Öteki durumlarda $\pm \alpha_{123}$'tür ve iki komşunun her yer değiştirmesi işareti değiştirir. Demek ki
$$ \alpha_1 \alpha_{23} = \alpha_{123} , \qquad \alpha_2 \alpha_{13} = - \alpha_{123} , \qquad \alpha_3 \alpha_{12} = \alpha_{123} . $$
$\alpha_1, \alpha_2, \alpha_3$ ve $\alpha_{23}, \alpha_{13}, \alpha_{12}$ tabanlarında eşleşmenin matrisi, elemanları $1, -1, 1$ olan köşegen matristir. Determinantı $-1$'dir, dolayısıyla @thm:pdual-pairing teoreminin söylediği gibi eşleşme unimodülerdir. Dualite dönüşümü, $H^2$'nin $\alpha_{23}, \alpha_{13}, \alpha_{12}$ tabanını $H_1(T^3)$'ün bir tabanına, $H^1$'in $\alpha_1, \alpha_2, \alpha_3$ tabanını ise $H_2(T^3)$'ün bir tabanına gönderir.
:::

Kapalı bir manifoldun [[euler-characteristic-cw|Euler karakteristiği]] $\chi(M) = \sum_k (-1)^k b_k$'dir. @thm:cell-euler-invariance gereğince, $M$ sonlu bir CW kompleksi iken bu, @def:cell-euler tanımındaki sayıdır.

::: proposition prop:pdual-odd-euler (Boyut tek sayı iken) {lean="none: the proof needs Poincaré duality, which Mathlib does not have"}
$M$ kapalı bir $n$-manifold olsun. O zaman $\chi(M) = \sum_k (-1)^k \dim H_k(M; \mathbb{Z}/2)$'dir. $n$ tek sayı ise $\chi(M) = 0$'dır.
:::

::: proof
$t_k$, $H_k(M)$'nin mertebesi çift sayı olan devirli toplam terimlerinin sayısı olsun. @thm:coh-uct-homology gereğince $H_k(M; \mathbb{Z}/2)$, boyutu $b_k + t_k$ olan $H_k(M) \otimes \mathbb{Z}/2$ ile boyutu $t_{k-1}$ olan $\operatorname{Tor}(H_{k-1}(M), \mathbb{Z}/2)$'nin toplamıdır. Alterne toplamda her $t_k$ bir kez $(-1)^k$ işaretiyle, bir kez $(-1)^{k+1}$ işaretiyle geçer, dolayısıyla $t_k$'ler birbirini götürür. Şimdi $n$ tek sayı ve $d_k = \dim H_k(M; \mathbb{Z}/2)$ olsun. O zaman @cor:pdual-betti-symmetry gereğince $d_k = d_{n-k}$'dir ve $(-1)^{n-k} = - (-1)^k$'dir. Demek ki $k$ ve $n - k$ terimleri birbirini götürür ve toplam $0$'dır.
:::

İspat hiçbir yönlendirme gerektirmez. Örneğin $\mathbb{R}P^3$ için $b_\bullet = 1, 0, 0, 1$ ve $\chi = 0$'dır ve kapalı her $3$-manifold için $\chi = 0$'dır. Çift boyutlarda böyle bir kural yoktur: $\chi(S^2) = 2$ ve $\chi(T) = 0$'dır.

## Kesişim formu

$M$, çift $n = 2m$ boyutlu, kapalı ve yönlendirilmiş bir manifold olsun ve $\mathcal{T}^m$, $H^m(M)$'nin burulma alt grubu olsun.

::: definition def:pdual-intersection-form (Kesişim formu) {lean="none: the definition uses singular cohomology, which Mathlib does not have"}
$M$'nin **kesişim formu** (intersection form) şu çift doğrusal formdur:
$$ Q_M \colon H^m(M) / \mathcal{T}^m \times H^m(M) / \mathcal{T}^m \to \mathbb{Z} , \qquad Q_M(a, b) = \langle a \smile b, [M] \rangle . $$ {#eq:pdual-intersection-form}
:::

@thm:cup-commutative gereğince $Q_M(b, a) = (-1)^{m^2} Q_M(a, b) = (-1)^m Q_M(a, b)$'dir. Demek ki $m$ çift iken $Q_M$ simetriktir. $m$ tek sayı iken $2 \, Q_M(a, a) = 0$'dır, dolayısıyla $Q_M$ alternedir (@def:form-alternating). @thm:pdual-pairing gereğince matrisinin determinantı $\pm 1$'dir: form unimodülerdir. Yönlendirmeyi değiştirmek $Q_M$'nin işaretini değiştirir. $m$ çift iken $Q_M$'nin $\mathbb{R}$ üzerindeki [[signature|imzası]] (@def:form-signature), $M$'nin $\sigma(M)$ imzasıdır.

Ad eğrilerden gelir. Simit üzerinde $\alpha$ ve $\beta$, $a$ ve $b$ ilmeklerinin dualidir. @prop:cup-surfaces gereğince $Q_T(\alpha, \beta) = 1$'dir, dolayısıyla
$$ Q_T = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} . $$
@fig:pdual-intersection-torus ve @fig:cup-intersection içindeki gibi, iki eğri bir kez kesişir. Genel olarak $Q_M(a, b)$, $a$ ve $b$'nin duali olan iki çevrimin kesiştiği noktaları işaretleriyle sayar, ama bu bölüm bunu ispatlamaz.

::: figure fig:pdual-intersection-torus {fig=g5-pdual-intersection-torus width=0.75}
Karşılıklı kenarları özdeşleştirilmiş bir kare olarak simit. $a$ ve $b$ eğrileri bir kez kesişir. $Q_T$'nin, $a$ ve $b$'nin duali olan $\alpha$, $\beta$ tabanındaki matrisinin determinantı $1$'dir.
:::

$M_g$ yüzeyi için @prop:cup-surfaces, köşegeninde $g$ tane $Q_T$ bloğu olan blok matrisi verir. $a_i$ ve $b_i$ eğrileri bir kez kesişir ve farklı kulpların eğrileri kesişmez (@fig:pdual-genus-two-form). Bir cisim üzerinde @thm:form-symplectic-basis, dejenere olmayan her alterne formun bu biçimde bir matrisi olduğunu söyler. $\mathbb{C}P^2$ için aşağıdaki @prop:pdual-cpn, $x^2$'nin $H^4$'ü ürettiğini gösterir, dolayısıyla $\langle x^2, [\mathbb{C}P^2] \rangle = 1$ olan yönlendirme için $Q_{\mathbb{C}P^2} = (1)$'dir ve o zaman $\sigma(\mathbb{C}P^2) = 1$'dir.

::: figure fig:pdual-genus-two-form {fig=g5-pdual-genus-two-form width=0.85}
$a_1$, $b_1$, $a_2$, $b_2$ eğrileriyle, cinsi $2$ olan yüzey. Her $a_i$, $b_i$ ile bir kez kesişir ve öteki ikililer kesişmez. Kesişim formunun matrisinin iki bloğu vardır.
:::

::: algorithm alg:pdual-pairing (Eşleşmenin matrisi)
1. girdi: sıralı bir simpleksel kompleks olarak verilmiş kapalı bir yüzey ve bir $\ell$ modülü; $\mathbb{Z}$ için $\ell = 0$
2. @alg:pdual-orient ile bir $z$ temel sınıfı bulun; $\ell = 0$ ise ve üçgenler uyumlu yönlendirilemiyorsa durun
3. sınıfları $H^1$'in bir tabanını oluşturan $1$ dereceli $\alpha_1, \ldots, \alpha_r$ koçevrimlerini hesaplayın
4. her $(i, j)$ ikilisi için $\alpha_i \smile \alpha_j$'yi @alg:cup-aw ile hesaplayın ve $\ell$ modülünde indirgenmiş olarak $t_{i j} = (\alpha_i \smile \alpha_j)(z)$ alın
5. $(t_{i j})$ matrisini ve determinantını döndürün
:::

`examples/G5/duality/duality.go` dosyasındaki `Pairing` ve `Det` fonksiyonları algoritmayı izler. $7$ köşeli simit üzerinde, $\alpha$, $\beta$'dan başka bir tabanda, determinantı $1$ olan $\left( \begin{smallmatrix} 0 & -1 \\ 1 & 0 \end{smallmatrix} \right)$'ı verirler. $11$ köşeli, cinsi $2$ olan bir yüzey üzerinde $4 \times 4$ matrisin determinantı $1$'dir. $6$ köşeli $\mathbb{R}P^2$ üzerinde program $\ell = 0$ için durur ve $\ell = 2$ için $(1)$ verir.

## Projektif uzayların halkası

::: proposition prop:pdual-cpn (Dualiteyle projektif uzayların halkaları) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
1. $x$, $H^2(\mathbb{C}P^n)$'nin bir üreteci olmak üzere $H^*(\mathbb{C}P^n) \cong \mathbb{Z}[x] / (x^{n+1})$'dir.
2. $\alpha$, $H^1(\mathbb{R}P^n; \mathbb{Z}/2)$'nin üreteci olmak üzere $H^*(\mathbb{R}P^n; \mathbb{Z}/2) \cong \mathbb{Z}/2[\alpha] / (\alpha^{n+1})$'dir.
:::

::: proof
*Madde 1.* $\mathbb{C}P^n$ uzayı kompakt ve Hausdorff'tur ve $\{ z_i \ne 0 \}$ kümeleri açıktır ve $\mathbb{C}^n$'ye homeomorftur. Demek ki $\mathbb{C}P^n$ kapalı bir $2n$-manifolddur. @prop:cell-cpn gereğince $2n$'ye kadar her çift boyutta bir hücresi vardır ve $2$-iskeleti $\mathbb{C}P^1 = S^2$'dir. Öteki hücrelerin boyutu en az $4$'tür, dolayısıyla @prop:svk-higher-cells gereğince $\pi_1(\mathbb{C}P^n) \cong \pi_1(S^2) = 1$'dir. O zaman @prop:pdual-orientation-cover, $\mathbb{C}P^n$'nin yönlendirilebilir olduğunu gösterir. @prop:cell-cpn ve @prop:coh-free-case gereğince $0 \le k \le n$ için $H^{2k}(\mathbb{C}P^n) \cong \mathbb{Z}$'dir ve öteki gruplar $0$'dır.

$n$ üzerinde tümevarımla, $k \le n$ için $x^k$'nin $H^{2k}(\mathbb{C}P^n)$'yi ürettiğini gösteriyoruz. $n = 1$ için bu geçerlidir. $n \ge 2$ olsun ve $i \colon \mathbb{C}P^{n-1} \to \mathbb{C}P^n$ içerme dönüşümü olsun. En üstteki dışında bütün hücreleri içerir, dolayısıyla $\mathbb{C}P^{n-1}$, $\mathbb{C}P^n$'nin $(2n-1)$-iskeletidir. @lem:cell-skeleta lemmasının 1. maddesi gereğince $H_j(\mathbb{C}P^n, \mathbb{C}P^{n-1})$, $j = 2n$ için $\mathbb{Z}$, öteki durumlarda $0$'dır. Demek ki, serbest $C_\bullet(\mathbb{C}P^n, \mathbb{C}P^{n-1})$ kompleksine uygulanan @thm:coh-uct, $j < 2n$ için $H^j(\mathbb{C}P^n, \mathbb{C}P^{n-1}) = 0$ verir. Çiftin tam dizisi gereğince $i^*$, $2n - 2$'ye kadar olan derecelerde bir izomorfizmadır. Kup çarpımlarını korur, dolayısıyla tümevarımla, $k \le n - 1$ için $x^k$, $H^{2k}(\mathbb{C}P^n)$'yi üretir. Şimdi $H^2$ ve $H^{2n-2}$, burulması olmayan $\mathbb{Z}$'dir ve @thm:pdual-pairing teoreminin 2. maddesi, bunların eşleşmesinin, determinantı $\pm 1$ olan bir $1 \times 1$ matrisi olduğunu söyler. Demek ki $\langle x \smile x^{n-1}, [\mathbb{C}P^n] \rangle = \pm 1$'dir ve $x^n$, $H^{2n}$'yi üretir. Demek ki bütün $k \le n$ için $x^k$, $H^{2k}$'yi üretir ve $H^{2n+2} = 0$ olduğundan $x^{n+1} = 0$'dır.

*Madde 2.* $\mathbb{C}P^n$ için olduğu gibi, $\mathbb{R}P^n$ uzayı kompakt ve Hausdorff'tur ve $\{ x_i \ne 0 \}$ kümeleri açıktır ve $\mathbb{R}^n$'ye homeomorftur, dolayısıyla $\mathbb{R}P^n$ kapalı bir $n$-manifolddur. Aynı tümevarım, $\mathbb{R}P^{n-1} \subset \mathbb{R}P^n$ ile, $0$'dan $n$'ye kadar olan derecelerde @prop:coh-rpn önermesindeki $\mathbb{Z}/2$ gruplarıyla ve $\mathbb{Z}/2$ ile @thm:pdual-pairing teoreminin 1. maddesiyle işler. $\mathbb{R}P^n$ uzayının yönlendirilebilir olması gerekmez, ama $\mathbb{Z}/2$ temel sınıfı @thm:pdual-fundamental-class gereğince vardır. $H^1 = \{ 0, \alpha \}$ ve $\alpha^{n-1} \ne 0$ olduğundan, eşleşmenin dejenere olmaması $\alpha^{n-1} \smile \alpha \ne 0$ verir.
:::

Bu ispat yalnızca kup çarpımını ve dualiteyi kullanır, Kısım 10.5'teki @thm:cup-projective teoreminin geometrisini kullanmaz.

::: proposition prop:pdual-wedge (Manifold olmayan bir kama toplamı) {lean="none: the proof needs the cup product, which Mathlib does not have"}
$\mathbb{C}P^2$, $S^2 \vee S^4$'e homotopi denk değildir. Daha genel olarak, $S^2 \vee S^4$ hiçbir kapalı $4$-manifolda homotopi denk değildir.
:::

::: proof
$X = S^2 \vee S^4$ olsun. Grupları, $\mathbb{C}P^2$ için olanlarla aynı olan $\mathbb{Z}$, $0$, $\mathbb{Z}$, $0$, $\mathbb{Z}$'dir. @prop:cup-wedge gereğince her $a \in H^2(X)$ sınıfının karesi, bir $c \in H^2(S^2)$ için $r^* (c \smile c)$'dir ve $c \smile c \in H^4(S^2) = 0$'dır. Demek ki $2$ dereceli iki sınıfın her çarpımı $0$'dır. $X$'in kapalı bir $M$ $4$-manifolduna homotopi denk olduğunu varsayın. O zaman $M$ bağlantılıdır ve $H_4(M) \cong \mathbb{Z}$'dir, dolayısıyla @thm:pdual-top-homology gereğince $M$ yönlendirilebilirdir. O zaman $H^2(M) \times H^2(M) \to \mathbb{Z}$ eşleşmesi $\mathbb{Z} \times \mathbb{Z}$ üzerinde $0$'dır, ama @thm:pdual-pairing gereğince determinantı $\pm 1$ olmalıdır. Bu bir çelişkidir. Özel olarak $M = \mathbb{C}P^2$ olanaksızdır.
:::

::: check chk:pdual-consequences
1. $b_1 = 1$ ve $b_2 = 3$ olan kapalı, bağlantılı ve yönlendirilebilir bir $M$ $4$-manifoldunun bütün Betti sayılarını bulun ve $\chi(M)$'yi bulun.
2. $Q_{M_2}$'nin matrisini yazın ve determinantını hesaplayın.
3. $n = 2$ için @prop:pdual-cpn ispatında, $x^2$'nin $H^4(\mathbb{C}P^2)$'yi ürettiğini hangi eşleşme gösterir?
:::
