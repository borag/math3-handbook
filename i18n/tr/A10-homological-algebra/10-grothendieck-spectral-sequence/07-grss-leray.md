---
title: "Sürekli dönüşümler ve açık örtüler"
source: content/A10-homological-algebra/10-grothendieck-spectral-sequence/07-grss-leray.md
source_hash: "6dd3df96"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir dönüşümün spektral dizisi

$f\colon X \to Y$ sürekli bir dönüşüm olsun. $X$ üzerindeki bir $\mathcal{F}$ demetinin $f_\ast\mathcal{F}$ direkt görüntüsü için $f_\ast\mathcal{F}(V) = \mathcal{F}(f^{-1}(V))$'dir. $V = Y$ için bu, $\Gamma(Y, f_\ast\mathcal{F}) = \Gamma(X, \mathcal{F})$ olduğunu söyler. Demek ki yine bir funktör bir bileşkedir.

::: theorem thm:grss-leray (Leray spektral dizisi) {lean="none: the statement uses the derived direct image of sheaves, which Mathlib does not have"}
$\mathcal{F}$, $X$ üzerinde bir değişmeli grup demeti olsun. Şu doğal birinci bölge spektral dizisi vardır:
$$ E_2^{p,q} = H^p(Y, R^qf_\ast\mathcal{F}) \Rightarrow H^{p+q}(X, \mathcal{F}) , $$ {#eq:grss-leray}
ve $R^qf_\ast\mathcal{F}$, $V \mapsto H^q(f^{-1}(V), \mathcal{F})$ ön demetine eşlenen demettir.
:::

::: proof
$f_\ast$ funktörünün, sapları değiştirmediğinden iki yandan tam olan $f^{-1}$ sol adjointi vardır. Demek ki $f_\ast$ soldan tamdır ve injektif demetleri injektif demetlere gönderir (@prop:resl-adjoint). Şimdi @thm:grss-grothendieck kullanın.

$\mathcal{F} \to \mathcal{I}$ bir injektif çözülüm olsun. $f_\ast\mathcal{I}$'nın $R^qf_\ast\mathcal{F}$ kohomoloji demeti, $V$'yi $\mathcal{I}(f^{-1}(V))$'nin $q$ derecesindeki kohomolojisine gönderen ön demete eşlenir. İnjektif demetler gevşektir, dolayısıyla @thm:drvf-flasque gereğince bu, $H^q(f^{-1}(V), \mathcal{F})$'dir.
:::

**Leray spektral dizisi**nde (Leray spectral sequence) $R^qf_\ast\mathcal{F}$'nin $y$'deki sapı, $y$'nin $V$ komşulukları üzerinden $H^q(f^{-1}(V), \mathcal{F})$ gruplarının direkt limitidir. Demek ki o, life yakın kohomolojinin $y$ ile nasıl değiştiğini söyler (@fig:grss-fibers).

::: figure fig:grss-fibers {fig=a10-grss-fibers width=0.95}
Bir küreden bir aralığa yükseklik fonksiyonu; yükseklik soldan sağa çizilmiştir. Bir iç noktanın üzerindeki lif bir çemberdir, bir ucun üzerindeki ise tek bir noktadır. Aşağıda: $f_\ast\mathbb{Z}$ ve $R^1f_\ast\mathbb{Z}$'nin sapları.
:::

::: example ex:grss-maps (Bir küre ve iki katlı bir örtü)
*Yükseklik fonksiyonu.* $f\colon S^2 \to Y = [-1, 1]$ bir noktayı son koordinatına göndersin ve $\mathcal{F} = \mathbb{Z}$ olsun. Küçük bir $V$ aralığı için $f^{-1}(V)$ kümesi, $V$, $Y$'nin bir ucunu içeriyorsa bir disk, aksi hâlde açık bir dairesel halkadır. Cebirsel topolojideki gibi bir diskin kohomolojisinin bir noktanınki, bir dairesel halkanınkinin bir çemberinki olduğunu kullanırız. Demek ki $f_\ast\mathbb{Z} = \mathbb{Z}$'dir. $R^1f_\ast\mathbb{Z}$ demetinin sapı $U = (-1, 1)$ üzerinde $\mathbb{Z}$, iki uçta $0$'dır ve demet, $j\colon U \to Y$ içermesi için $j_!\mathbb{Z}$'dir. Çünkü $U$ üzerinde yerel olarak sabittir, dolayısıyla bu aralık üzerinde sabittir. Öteki $R^qf_\ast\mathbb{Z}$'ler $0$'dır. @thm:drvf-interval gereğince $q = 0$ satırı $p = 0$'da $\mathbb{Z}$'dir. @exr:drvf-extension-by-zero gereğince $q = 1$ satırı $p = 1$'de $\mathbb{Z}$'dir. Demek ki
$$ H^0(S^2, \mathbb{Z}) = \mathbb{Z} , \qquad H^1(S^2, \mathbb{Z}) = 0 , \qquad H^2(S^2, \mathbb{Z}) = \mathbb{Z} . $$

*İki katlı örtü.* $f\colon S^1 \to S^1$, $z \mapsto z^2$ olsun. Küçük bir yayın ters görüntüsü ayrık iki yaydır, dolayısıyla $q > 0$ için $R^qf_\ast\mathbb{Z} = 0$'dır. Buradan $H^n(S^1, f_\ast\mathbb{Z}) \cong H^n(S^1, \mathbb{Z})$ çıkar. $f_\ast\mathbb{Z}$'nin sapları $\mathbb{Z}^2$'dir, ama global kesitlerinin grubu $\mathbb{Z}$ olduğundan demet, $\mathbb{Z}^2$ sabit demeti değildir. Çember üzerinde bir tur iki yayın yerini değiştirir.
:::

## Čech kompleksi

Şimdi $\mathcal{U} = (U_i)_{i \in S}$, $X$'in, $S$ indis kümesi tam sıralı olan bir açık örtüsü olsun. $U_{i_0 \dots i_p} = U_{i_0} \cap \dots \cap U_{i_p}$ yazarız. Bir $\mathcal{G}$ ön demetinde değerli, $\mathcal{U}$'ya ait **açık örtünün Čech kompleksi** (Čech complex of an open cover) şudur:
$$ \check{C}^p(\mathcal{U}, \mathcal{G}) = \prod_{i_0 < \dots < i_p} \mathcal{G}(U_{i_0 \dots i_p}) , \qquad (dc)_{i_0 \dots i_{p+1}} = \sum_{k=0}^{p+1} (-1)^k \, c_{i_0 \dots \widehat{i_k} \dots i_{p+1}} \big|_{U_{i_0 \dots i_{p+1}}} . $$ {#eq:grss-cech}
Şapka, indisin atlandığı anlamına gelir. Bu kompleksin kohomolojisi $\check{H}^p(\mathcal{U}, \mathcal{G})$'dir. Bir $\mathcal{F}$ demeti için yapıştırma aksiyomu $\check{H}^0(\mathcal{U}, \mathcal{F}) = \mathcal{F}(X)$ olduğunu söyler. $\mathcal{H}^q(\mathcal{F})$, $V \mapsto H^q(V, \mathcal{F})$ ön demeti olsun.

::: theorem thm:grss-cech (Čech'ten türetilmiş funktörlere) {lean="none: Mathlib has no the comparison of Čech cohomology with sheaf cohomology"}
$\mathcal{F}$, $X$ üzerinde bir değişmeli grup demeti ve $\mathcal{U}$ bir açık örtü olsun.

1. $\mathcal{F}$ gevşekse $p > 0$ için $\check{H}^p(\mathcal{U}, \mathcal{F}) = 0$'dır.
2. Şu doğal birinci bölge spektral dizisi vardır:
$$ E_2^{p,q} = \check{H}^p(\mathcal{U}, \mathcal{H}^q(\mathcal{F})) \Rightarrow H^{p+q}(X, \mathcal{F}) . $$ {#eq:grss-cech-spectral}
:::

::: proof
*Madde 1.* $V \subseteq X$ açık kümesi için $\mathcal{C}^p(V)$, $V$'nin $U_i \cap V$ kümeleriyle örtüsü için $\check{C}^p$ grubu olsun. O zaman $\mathcal{C}^p$ bir demettir ve $\mathcal{F}|_{U_{i_0 \dots i_p}}$ demetlerinin direkt görüntülerinin çarpımıdır. $\mathcal{F}$ gevşekse her çarpan, dolayısıyla $\mathcal{C}^p$ de öyledir.

$0 \to \mathcal{F} \to \mathcal{C}^0 \to \mathcal{C}^1 \to \cdots$'in tam olduğunu gösteriyoruz. Bir $j$ için $V \subseteq U_j$ olsun. $c$, alterne bir fonksiyon olarak bütün indis dizilerine genişletilmiş olmak üzere $(hc)_{i_0 \dots i_{p-1}} = c_{j i_0 \dots i_{p-1}}$ koyun. $V \cap U_j = V$ olduğundan bu anlamlıdır. Doğrudan bir hesap, $h\colon \mathcal{C}^0(V) \to \mathcal{F}(V)$, $c_j$ bileşeni olmak üzere, $V$ üzerindeki kesitlerde $dh + hd = 1$ verir. Demek ki dizi böyle her $V$ üzerinde tamdır. Bu kümeler topolojinin bir tabanıdır, dolayısıyla demetlerin dizisi tamdır.

@thm:drvf-flasque gereğince $\mathcal{C}(X)$ kompleksinin kohomolojisi $H^p(X, \mathcal{F})$'dir ve bu, $p > 0$ için $0$'dır.

*Madde 2.* $\mathcal{F} \to \mathcal{I}$ bir injektif çözülüm olsun ve $K^{p,q} = \check{C}^p(\mathcal{U}, \mathcal{I}^q)$ çift kompleksini ele alın. 1\. madde gereğince satırlarının yalnızca $p = 0$'da kohomolojisi vardır ve orada bu, $\mathcal{I}^q(X)$'tir. Demek ki @thm:dbcx-double içindeki iki spektral diziden birinin yalnızca bir satırı vardır ve $H^n(\operatorname{Tot}(K)) \cong H^n(X, \mathcal{F})$'dir. Öteki için önce sütunların kohomolojisini alırız. Değişmeli grupların çarpımları tamlığı korur, dolayısıyla $p$ sütununun kohomolojisi $\prod H^q(U_{i_0 \dots i_p}, \mathcal{F}) = \check{C}^p(\mathcal{U}, \mathcal{H}^q(\mathcal{F}))$'dir. Sıradaki adım $\check{H}^p(\mathcal{U}, \mathcal{H}^q(\mathcal{F}))$ verir.
:::

Buna **Čech'ten türetilmişe spektral dizi** (Čech-to-derived spectral sequence) denir. En iyi durumu, kohomolojisi olmayan kümelerle bir örtüdür.

::: corollary cor:grss-leray-cover (Kohomolojisi olmayan örtüler) {lean="none: the statement uses the comparison of Čech cohomology with sheaf cohomology, which Mathlib does not have"}
Her $q > 0$ ve her $i_0 < \dots < i_p$ için $H^q(U_{i_0 \dots i_p}, \mathcal{F}) = 0$ olsun. O zaman her $p$ için $\check{H}^p(\mathcal{U}, \mathcal{F}) \cong H^p(X, \mathcal{F})$'dir.
:::

İki kümeyle bir örtü için sayfanın $0$ ve $1$ sütunları vardır ve @thm:drvf-mayer-vietoris teoreminin Mayer-Vietoris dizisini elde ederiz.

::: example ex:grss-three-arcs (Üç yay)
$S^1$'i, her ikisi tek bir yayda kesişen ve üçünün ortak noktası olmayan üç açık yayla örtün (@fig:grss-cover). @thm:drvf-interval gereğince yayların pozitif derecelerde kohomolojisi yoktur. Demek ki $\mathbb{Z}$ sabit demetinin Čech kompleksi $H^\ast(S^1, \mathbb{Z})$'yi hesaplar. Bu, $01$, $02$, $12$ koordinatlarıyla şudur:
$$ \mathbb{Z}^3 \to \mathbb{Z}^3 , \qquad (c_0, c_1, c_2) \mapsto (c_1 - c_0,\ c_2 - c_0,\ c_2 - c_1) $$
Çekirdek $\mathbb{Z}$'dir. Görüntü, $u - v + w = 0$ olan bütün $(u, v, w)$'ların kümesidir, dolayısıyla koçekirdek $\mathbb{Z}$'dir. Bu, yine @prop:drvf-circle önermesidir. Kompleks, içi olmayan bir üçgenin kozincir kompleksidir.
:::

::: figure fig:grss-cover {fig=a10-grss-cover width=0.95}
Sol: bir çemberi örten üç yay. Sağ: her yay bir üçgenin bir köşesi, her örtüşme bir kenardır. Üç yayın ortak noktası yoktur, dolayısıyla üçgenin içi dolu değildir.
:::

Boş olmayan bütün kesişimler bağlantılıysa sabit bir demetin Čech kompleksi yalnızca boş olmayan kesişimlerin listesine, örtünün *sinir*ine bağlıdır. `Nerve` fonksiyonu bu kompleksi maksimal kesişimlerden kurar.

```go file=examples/A10/grss/cech.go region=nerve
func Nerve(n int, facets []uint) chcx.Complex {
    basis := make([][]uint, n) // basis[p]: the sets of p+1 indices
    number := map[uint]int{}
    for s := uint(1); s < 1<<n; s++ {
        for _, f := range facets {
            if s&^f == 0 {
                p := bits.OnesCount(s) - 1
                number[s] = len(basis[p])
                basis[p] = append(basis[p], s)
                break
            }
        }
    }
    c := chcx.Complex{Dims: []int{len(basis[0])}}
    for p := 1; p < n && len(basis[p]) > 0; p++ {
        d := chcx.Zero(len(basis[p]), len(basis[p-1]))
        for row, s := range basis[p] {
            sign := int64(1)
            for rest := s; rest != 0; rest &= rest - 1 {
                i := rest & -rest // the next index of s
                d[row][number[s&^i]] = sign
                sign = -sign
            }
        }
        c.Dims = append(c.Dims, len(basis[p]))
        c.Diff = append(c.Diff, d)
    }
    return c
}
```

$S^2$'nin, bir dörtyüzlünün yüzleri gibi kesişen dört kümelik bir örtüsü için döndürdüğü kompleksin kohomolojisi $\mathbb{Z}$, $0$, $\mathbb{Z}$'dir.

## Birinci kohomoloji grubu

Tek bir örtünün Čech grupları gereğinden küçük olabilir. Bir $\mathcal{F}$ demeti için @eq:grss-cech-spectral dizisinin beş terimi şöyle başlar:
$$ 0 \to \check{H}^1(\mathcal{U}, \mathcal{F}) \to H^1(X, \mathcal{F}) \to \check{H}^0(\mathcal{U}, \mathcal{H}^1(\mathcal{F})) \subseteq \prod_i H^1(U_i, \mathcal{F}) . $$ {#eq:grss-cech-h1}
Demek ki $\check{H}^1(\mathcal{U}, \mathcal{F})$, her $U_i$ üzerinde $0$ olan sınıflardan oluşur.

::: proposition prop:grss-cech-h1 (Birinci derecede Čech sınıfları) {lean="none: the statement uses the comparison of Čech cohomology with sheaf cohomology, which Mathlib does not have"}
$H^1(X, \mathcal{F})$, bütün $\mathcal{U}$ açık örtüleri üzerinden $\check{H}^1(\mathcal{U}, \mathcal{F})$ alt gruplarının birleşimidir. Örtülerin inceltilmesi altında bu grupların direkt limitidir.
:::

İspat @exr:grss-cech-h1 alıştırmasıdır. Daha yüksek derecelerde direkt limit $H^n(X, \mathcal{F})$'den farklı olabilir, ama parakompakt Hausdorff uzayları için ikisi bütün derecelerde uyuşur [@godement1958].

::: check chk:grss-leray
1. $Y$ tek bir nokta olsun. @eq:grss-leray ne söyler?
2. $i\colon Z \to X$ kapalı bir alt kümenin içermesi olsun. $q > 0$ için $R^qi_\ast = 0$ olduğunu gösterin. Bölüm 4'ün hangi ifadesi çıkar?
3. Örtü tek bir kümeden, $U_0 = X$'ten oluşsun. $\check{H}^p(\mathcal{U}, \mathcal{F})$ ve @eq:grss-cech-spectral nedir?
:::
