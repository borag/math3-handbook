---
title: "İçerideki Abel kategorisi"
source: content/A10-homological-algebra/12-derived-categories/03-dcat-ext.md
source_hash: "b904b16a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## 0 derecesindeki nesneler

$\mathcal{A}$'nın her $A$ nesnesi, $0$ derecesinde tek bir $A$ terimi olan bir komplekstir. Yeni kategori böyle nesneler arasındaki morfizmaları değiştirmez.

::: theorem thm:dcat-embedding (0 derecesindeki Abel kategorisi)
Bir nesneyi $0$ derecesine koyan $\mathcal{A} \to \mathsf{D}(\mathcal{A})$ funktörü tam sadıktır. Bir $X$ kompleksi ancak ve ancak her $i \neq 0$ için $H^i(X) = 0$ ise görüntüsünün bir nesnesine izomorftur ve o zaman $X \cong H^0(X)$'tir.
:::

::: proof
$H^0$ funktörü, $\mathcal{A}$'daki $f\colon A \to B$ için $Q(f)$'yi $f$'ye gönderir. Dolayısıyla funktör sadıktır. Gerisi için $A \xleftarrow{s} W \xrightarrow{g} B$ bir çatı olsun. $i > 0$ için $H^i(W) \cong H^i(A) = 0$ olduğundan $\tau^{\le 0}W \to W$ içermesi bir kuazi izomorfizmadır ve $W$ yerine $\tau^{\le 0}W$ koyabiliriz. Bu yüzden $i > 0$ için $W^i = 0$ olsun. $W$'den $0$ derecesindeki bir nesneye bir morfizma, $d^{-1}$'in görüntüsü üzerinde $0$ olan bir $W^0 \to B$ morfizmasıdır. Dolayısıyla kanonik $c\colon W \to W^0/\operatorname{im} d^{-1} = H^0(W)$ morfizması üzerinden çarpanlara ayrılır. $s = \bar{s}c$ ve $g = \bar{g}c$ olsun. O zaman $\bar{s} = H^0(s)$, $\mathcal{A}$'nın bir izomorfizmasıdır ve $c$ bir kuazi izomorfizmadır. Dolayısıyla $Q(g)Q(s)^{-1} = Q(\bar{g}\bar{s}^{-1})$'dir ve funktör tamdır.

$i \neq 0$ için $H^i(X) = 0$ ise $X \leftarrow \tau^{\le 0}X \to H^0(X)$, @prop:chcx-truncation gereğince kuazi izomorfizmalardır.
:::

::: lean thm:dcat-embedding
:::

Bu yüzden bir nesne için de onun kompleksi için de $A$ yazarız. $A$ ile kaydırılmış bir $B[n]$ nesnesi arasında yeni morfizmalar olabilir ve onları tanıyoruz.

## Morfizmalar olarak Ext

::: theorem thm:dcat-ext (Ext bir morfizma grubudur)
$\mathcal{A}$'nın yeterince injektif nesnesi ya da yeterince projektif nesnesi olsun, $A$ ve $B$ de nesneler olsun.

1. Her $n$ için, $A$'da ve $B$'de doğal olan şu izomorfizma vardır:
$$ \operatorname{Ext}^n(A, B) \cong \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(A, B[n]) , $$ {#eq:dcat-ext}
burada sol taraf $n < 0$ için $0$'dır. $\varepsilon\colon P \to A$ bir projektif çözülüm ise $h\colon P \to B[n]$'nin sınıfı $Q(h)Q(\varepsilon)^{-1}$'e gider. $\eta\colon B \to I$ bir injektif çözülüm ise $g\colon A \to I[n]$'nin sınıfı $Q(\eta[n])^{-1}Q(g)$'ye gider.
2. $\alpha \in \operatorname{Ext}^p(A, B)$ ile $\beta \in \operatorname{Ext}^q(B, C)$'nin Yoneda çarpımı $A \xrightarrow{\alpha} B[p] \xrightarrow{\beta[p]} C[p + q]$ bileşkesine gider.
3. $\xi\colon 0 \to B \to E \to A \to 0$ tam olsun ve sınıfı, Bölüm 5'teki $c(\xi)$ olsun. Onun @eq:dcat-triangle üçgeninin $h\colon A \to B[1]$ morfizması $-c(\xi)$'dir.
:::

::: proof
*Madde 1.* $P \to A$ bir projektif çözülüm olsun. @cor:resl-complex-projective gereğince $P$'den asiklik bir komplekse her morfizma $0$'a homotoptur. Dolayısıyla @prop:dcat-hom uygulanır ve @thm:exto-ext-balance ile şu bulunur:
$$ \operatorname{Ext}^n(A, B) \cong \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(P, B[n]) \cong \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(P, B[n]) \cong \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(A, B[n]) . $$
Son izomorfizma $Q(\varepsilon)^{-1}$ ile bileşkedir. Bir injektif çözülümle, @lem:resl-acyclic-maps lemmasını ve $\operatorname{Ext}^n(A, B) = \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(A, I[n])$'yi aynı biçimde kullanırız. İki çözülüm de varsa denge, $g\varepsilon$, $\eta[n]h$'ye homotop olduğunda $h$ ile $g$'yi özdeşleştirir. O zaman $Q(\eta[n])^{-1}Q(g) = Q(h)Q(\varepsilon)^{-1}$'dir, dolayısıyla iki kural da aynı izomorfizmayı verir. Bu izomorfizma doğaldır, çünkü $\varepsilon$ ve $\eta$ homotopi farkıyla doğaldır.

*Madde 2.* $P \to A$ ve $P' \to B$ projektif çözülümler olsun. Çarpım, $\alpha$ üzerindeki bir $\tilde{\alpha}\colon P \to P'[p]$ morfizması ve $\beta\colon P' \to C[q]$ ile, $\beta[p]\tilde{\alpha}$'nın sınıfı olarak tanımlanır. $\mathsf{D}(\mathcal{A})$'da çözülümler izomorfizmadır ve $\tilde{\alpha}$, $\alpha$ olur. $\mathcal{A}$'nın yalnızca yeterince injektif nesnesi varsa çarpım dual biçimde tanımlanır. $B$'nin $J$ ve $C$'nin $I$ injektif çözülümlerini, bir $\alpha\colon A \to J[p]$ morfizmasını ve $\beta$ üzerindeki bir $\tilde{\beta}\colon J \to I[q]$ morfizmasını alın. Çarpım $\tilde{\beta}[p]\alpha$'nın sınıfıdır ve akıl yürütme aynıdır.

*Madde 3.* $\varepsilon\colon P \to A$ bir projektif çözülüm, $i\colon B \to E$ içerme olsun, $\lambda\colon P_0 \to E$ ve $k\colon P_1 \to B$ de @lem:exto-class içindeki gibi olsun, dolayısıyla $ik = \lambda d_1$ ve $c(\xi) = -[k]$'dir. $(k, \lambda)$ çifti bir $P \to \operatorname{cone}(i)$ morfizmasıdır. $\varphi\colon \operatorname{cone}(i) \to A$ ile bileşkesi $\varepsilon$, $\pi\colon \operatorname{cone}(i) \to B[1]$ ile bileşkesi $k$'dir. Dolayısıyla $h = Q(\pi)Q(\varphi)^{-1} = Q(k)Q(\varepsilon)^{-1}$'dir; bu da $[k] = -c(\xi)$'dir.

Şimdi $\mathcal{A}$'nın yalnızca yeterince injektif nesnesi olsun. $\eta\colon B \to I$ ve $\eta'\colon A \to K$ injektif çözülümler, $p$ de $E \to A$ morfizması olsun. @thm:resl-horseshoe gereğince $E$'nin, terimleri $I^j \oplus K^j$, diferansiyeli $d(x, y) = (dx + \tau y, dy)$ ve birinci morfizması, $\mu i = \eta$ olmak üzere, $e \mapsto (\mu e, \eta'pe)$ olan bir çözülümü vardır. O zaman $d\mu + \tau\eta'p = 0$'dır. $1_A$'nın $(0, \eta')$ kaldırmasının kosınırı $\tau\eta'$'dür, dolayısıyla $c(\xi) = \delta(1_A) = -[g]$'dir; burada $g\colon A \to I^1$, $gp = d\mu$ eşitliğini sağlar. $\operatorname{cone}(i)$ üzerindeki $m(b, e) = \mu e$ dönüşümleri $dm + md = \eta[1]\pi - g\varphi$ eşitliğini sağlar, çünkü $d$'nin $I[1]$'deki işareti $-1$'dir. Dolayısıyla $Q(\eta[1])h = Q(g)$'dir ve $h$, $[g] = -c(\xi)$'dir.
:::

::: lean thm:dcat-ext
:::

Madde 3'teki işaret, konideki terimlerin sırasından gelir. Her genişleme için $-1$'dir, bu yüzden çoğu zaman yazılmaz. Bu ciltte yerinde kalır ve kompleksler için $H^i(h) = -\delta$ ile uyuşur.

::: example ex:dcat-extension (Mertebesi dört olan genişleme)
$P$, $\varepsilon\colon P \to \mathbb{Z}/2$ kuazi izomorfizmasıyla birlikte, @eq:dcat-four içindeki $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ kompleksi olsun; $k\colon P \to \mathbb{Z}/2[1]$ de $-1$ derecesinde $2$ modülünde indirgeme olsun. Şu çatı,
$$ \mathbb{Z}/2 \xleftarrow{\ \varepsilon\ } P \xrightarrow{\ k\ } \mathbb{Z}/2[1] $$ {#eq:dcat-roof-z4}
$0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ genişlemesinin $h$ morfizmasıdır. Burada $\lambda\colon \mathbb{Z} \to \mathbb{Z}/4$ indirgemedir ve $\lambda(2) = 2$, $1$'in görüntüsüdür. $k$'den $0$'a bir homotopi, işaret farkıyla $2s = k$ olan bir $s\colon \mathbb{Z} \to \mathbb{Z}/2$ homomorfizması olurdu; bu olanaksızdır. Dolayısıyla @prop:dcat-hom gereğince $h \neq 0$'dır. Ama $\mathbb{Z}/2$ ve $\mathbb{Z}/2[1]$'in kohomolojileri farklı derecelerdedir, dolayısıyla $h$ kohomolojide $0$'dır. Konisi $\mathbb{Z}/4[1]$'dir, sıfır morfizmasının konisi ise $(\mathbb{Z}/2 \oplus \mathbb{Z}/2)[1]$'dir (@fig:dcat-extension).
:::

::: figure fig:dcat-extension {fig=a10-dcat-extension width=0.95}
$1$ dereceli bir morfizma olarak bir genişleme. Üst satırdaki üç terim tam dizidir ve $\mathbb{Z}/2$'den $\mathbb{Z}/2[1]$'e giden ok üçgeni kapatır. Aşağıda, bu ok olan çatı, $0$ ve $-1$ derecelerinde $2$ modülünde indirgemeyle.
:::

$\mathbb{Z}/2$'nin kaydırmaları arasında bunlardan başka morfizma yoktur. $\operatorname{Hom}_{\mathsf{D}(\mathsf{Ab})}(\mathbb{Z}/2, \mathbb{Z}/2[n])$'nin mertebesi $n = 0$ ve $n = 1$ için $2$'dir ve öteki bütün $n$'ler için bu grup $0$'dır. Özel olarak $\operatorname{Ext}^2_{\mathbb{Z}} = 0$ olduğundan $h[1]h = 0$'dır. $\mathbb{Z}/4$ halkası üzerinde $\operatorname{Ext}^n(\mathbb{Z}/2, \mathbb{Z}/2)$ grubunun mertebesi her $n \geq 0$ için $2$'dir ve $h[1]h \neq 0$'dır (@ex:dcat-z4-complex).

Daha uzun bir $0 \to B \to X_{n-1} \to \cdots \to X_0 \to A \to 0$ tam dizisi de bir $A \leftarrow X' \to B[n]$ çatısı verir; burada $X'$, $X_0$'ın $0$ derecesinde olduğu $B \to X_{n-1} \to \cdots \to X_0$ kompleksidir. @lem:exto-yoneda-class gereğince bu, $\varepsilon_n = (-1)^{n(n+1)/2}$ ile $\varepsilon_n c(X)$'tir. Üçgenler için yalnızca $\varepsilon_1 = -1$ işareti gerekir.

## Makineyle morfizmalar

$A$, sonlu üreteçli serbest grupların sınırlı bir kompleksi, $B$ de herhangi bir kompleks olsun. @prop:dcat-hom ve @thm:chcx-hom-cohomology gereğince
$$ \operatorname{Hom}_{\mathsf{D}(\mathsf{Ab})}(A, B[n]) = H^n \operatorname{Hom}^\bullet(A, B) . $$ {#eq:dcat-hom-machine}

::: algorithm alg:dcat-hom (Serbest grup kompleksleri arasındaki morfizmalar)
Girdi: matrisleriyle verilen, sonlu üreteçli serbest grupların sınırlı $A$ ve $B$ kompleksleri ve isteğe bağlı olarak bir $\ell$ asalı. Çıktı: her $n$ için $\mathsf{D}(\mathsf{Ab})$'deki $A \to B[n]$ morfizmalarının grubu ya da $\ell$ modülündeki kompleksler için bu grubun $\mathsf{D}(\mathbb{F}_\ell)$'deki boyutu.

1. $df = d_Bf - (-1)^nfd_A$'dan $\operatorname{Hom}^\bullet(A, B)$'nin matrislerini kurun.
2. $\mathbb{Z}$ üzerinde, $n$ derecesinin yanındaki iki matrisin Smith normal biçimlerini bulun. $H^n$'nin rankı ve burulması, @alg:chcx-cohomology içindeki gibi çıkar.
3. $\mathbb{F}_\ell$ üzerinde, $n$ derecesindeki matris birimlerinin sayısından iki matrisin ranklarını çıkarın.
:::

```go file=examples/A10/dcat/dcat.go region=hom
// Morphisms returns the groups Hom(A, B[n]) of the derived category of
// abelian groups, for the degrees n in which they can be nonzero.
func Morphisms(a, b chcx.Complex) (map[int]chcx.Group, error) {
    return chcx.Cohomology(chcx.Hom(a, b))
}

// Dimensions returns the dimensions of the same spaces for the complexes
// modulo the prime p, in the derived category of the field with p elements.
func Dimensions(a, b chcx.Complex, p int64) map[int]int {
    h, dim := chcx.Hom(a, b), make(map[int]int)
    rank := 0 // of the differential into degree n
    for n := h.Low; n <= h.High(); n++ {
        r := chcx.RankMod(h.D(n), p)
        dim[n] = h.Dim(n) - r - rank
        rank = r
    }
    return dim
}
```

$A = B = P$ için program $0$ ve $1$ derecelerinde $\mathbb{Z}/2$ bulur. Test, sonlu üreteçli grup çiftleri için $\operatorname{Ext}^n(M, N)$'yi bu yolla hesaplar ve Bölüm 5'in formülleriyle karşılaştırır.

::: check chk:dcat-ext
1. $\mathcal{A}$'nın $A$ ve $B$ nesneleri için $\mathsf{D}(\mathcal{A})$'daki her $A \to B[-1]$ morfizması neden $0$'a eşittir?
2. Parçalanan bir genişlemeye hangi $A \to B[1]$ morfizması karşılık gelir?
3. $\mathsf{D}(\mathsf{Ab})$'deki $\mathbb{Z}/6 \to \mathbb{Z}[1]$ morfizmalarının grubunu ve bir üretece karşılık gelen bir genişleme bulun.
:::
