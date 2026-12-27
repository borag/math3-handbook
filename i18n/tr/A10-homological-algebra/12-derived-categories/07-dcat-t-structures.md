---
title: "Kesmeler ve kalpler"
source: content/A10-homological-algebra/12-derived-categories/07-dcat-t-structures.md
source_hash: "b0bdac2a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üçgenlenmiş bir kategorinin iki yarısı

$\mathcal{A}$ kategorisi, kohomolojisi $0$ derecesinde olan kompleksler olarak $\mathsf{D}(\mathcal{A})$'nın içinde durur. Yalnızca üçgenlenmiş kategori bilinirse o bulunabilir mi? Hangi nesnelerin $0$'ın solunda, hangilerinin sağında olduğunu bilmek gerekir.

::: definition def:dcat-t-structure (t-yapısı)
Üçgenlenmiş bir $\mathcal{T}$ kategorisi üzerinde bir **t-yapısı** (t-structure), izomorfizmalar altında kapalı, $\mathcal{T}^{\le 0}$ ve $\mathcal{T}^{\ge 1}$ tam alt kategorilerinden oluşan ve şu özellikleri taşıyan bir çifttir.

1. $\mathcal{T}^{\le 0}$'daki $X$ ve $\mathcal{T}^{\ge 1}$'deki $Y$ için $\operatorname{Hom}(X, Y) = 0$'dır.
2. $\mathcal{T}^{\le 0}[1] \subseteq \mathcal{T}^{\le 0}$ ve $\mathcal{T}^{\ge 1}[-1] \subseteq \mathcal{T}^{\ge 1}$'dir.
3. Her $X$ nesnesi, $A$, $\mathcal{T}^{\le 0}$'da, $B$ de $\mathcal{T}^{\ge 1}$'de olmak üzere, seçkin bir $A \to X \to B \to A[1]$ üçgeninde bulunur.

$\mathcal{T}^{\ge 0} = \mathcal{T}^{\ge 1}[1]$ yazarız. $\mathcal{T}^{\le 0} \cap \mathcal{T}^{\ge 0}$'a **t-yapısının kalbi** (heart of a t-structure) denir.
:::

::: lean def:dcat-t-structure
:::

$\mathsf{D}(\mathcal{A})$'da, $i > 0$ için $H^i = 0$ olan kompleksleri ve $i < 1$ için $H^i = 0$ olanları alın. Bu, *standart t-yapısıdır* (@exr:dcat-standard). 3\. özellikteki üçgen @eq:dcat-truncation kesme üçgenidir ve kalp, @thm:dcat-embedding gereğince $\mathcal{A}$'dır.

::: theorem thm:dcat-heart (Kalp bir Abel kategorisidir) {lean="none: Mathlib has no the heart of a t-structure as an abelian category"}
$\mathcal{H}$, $\mathcal{T}$ üzerindeki bir t-yapısının kalbi olsun. O zaman $\mathcal{H}$ bir Abel kategorisidir. $\mathcal{H}$'deki bir $0 \to A \to B \to C \to 0$ dizisi ancak ve ancak $A \to B \to C$, $\mathcal{T}$'deki seçkin bir üçgenin ilk iki morfizması ise tamdır.
:::

Bu, Beilinson, Bernstein ve Deligne'in, ispatlamadığımız bir teoremidir [@beilinsonbernsteindeligne1982]. $f\colon A \to B$'nin çekirdeği ve koçekirdeği, $f$'nin konisinde kesmeyle bulunur.

## Aynı kategoride başka bir kalp

Tek bir üçgenlenmiş kategorinin birçok t-yapısı olabilir. $\mathsf{D}(\mathsf{Ab})$ üzerindeki standart olanı tek bir derecede değiştiririz. Her $G$ değişmeli grubunun $tG$ burulma alt grubu vardır ve $G/tG$ burulmasızdır. Bir burulma grubundan burulmasız bir gruba sıfırdan farklı hiçbir homomorfizma yoktur.

::: proposition prop:dcat-tilt (Eğik bir t-yapısı) {lean="none: the statement uses the heart of a t-structure as an abelian category, which Mathlib does not have"}
Şu çift $\mathsf{D}(\mathsf{Ab})$ üzerinde bir t-yapısıdır:

- $\mathcal{T}^{\le 0}$, $i > 0$ için $H^i(X) = 0$ olan ve $H^0(X)$'i bir burulma grubu olan $X$'lerden oluşur;
- $\mathcal{T}^{\ge 1}$, $i < 0$ için $H^i(X) = 0$ olan ve $H^0(X)$'i burulmasız bir grup olan $X$'lerden oluşur.

Kalbi, $H^{-1}(X)$'i burulmasız bir grup, $H^0(X)$'i bir burulma grubu olan ve başka kohomolojisi olmayan $X$'lerden oluşur.
:::

İspat @exr:dcat-tilt alıştırmasıdır. @thm:dcat-hereditary gereğince yeni kalbin her nesnesi, burulmasız bir $F$ grubu ve bir $T$ burulma grubu ile bir $F[1] \oplus T$ toplamıdır. @fig:dcat-t-structure ayrımın nasıl kaydığını gösterir: burulmasız gruplar bir derece kaymış, burulma grupları yerinde kalmıştır.

::: figure fig:dcat-t-structure {fig=a10-dcat-t-structure width=0.95}
$\mathsf{D}(\mathsf{Ab})$ üzerinde iki t-yapısı. Her derecede kohomolojinin bir $t$ burulma parçası ve bir $f$ burulmasız parçası vardır. Standart ayrım iki derecenin arasından geçer. Eğik ayrım $0$ derecesinin ortasından geçer. Çerçeveler iki kalbi gösterir.
:::

::: example ex:dcat-tilt (Yeni kalpteki tam diziler)
$n \geq 1$ için $\mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to \mathbb{Z}[1]$ üçgenini döndürün. $\mathbb{Z}/n$ ve $\mathbb{Z}[1]$ nesneleri kalptedir. Dolayısıyla
$$ 0 \to \mathbb{Z}/n \to \mathbb{Z}[1] \xrightarrow{\ n\ } \mathbb{Z}[1] \to 0 $$ {#eq:dcat-tilt}
orada, $n$ okunun işareti farkıyla, tamdır. $\mathsf{Ab}$'de $\mathbb{Z}$ üzerinde $n$ ile çarpma, koçekirdeği $\mathbb{Z}/n$ olan bir monodur. Yeni kalpte ise $\mathbb{Z}[1]$ üzerinde, çekirdeği $\mathbb{Z}/n$ olan bir epidir. Aynı biçimde $\mathbb{Z} \to \mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$, $0 \to \mathbb{Q}/\mathbb{Z} \to \mathbb{Z}[1] \to \mathbb{Q}[1] \to 0$ tam dizisini verir.
:::

Aynı reçete, bunlar gibi bir sınıf çifti, yani bir *burulma çifti* olan her Abel kategorisi için işler [@happelreitensmalo1996]. Geometride pervers demetler, demetlerin türetilmiş bir kategorisi üzerindeki bir t-yapısının kalbidir [@beilinsonbernsteindeligne1982].

::: check chk:dcat-t-structures
1. Standart t-yapısında, $X$ kalpte ve $X \neq 0$ ise hangi $n$ için $X[n]$ kalptedir?
2. Eğik kalbin hangi nesneleri aynı zamanda $\mathsf{Ab}$'dedir?
3. 3\. özellikteki üçgenin izomorfizma farkıyla biricik olduğunu gösterin. (İpucu: böyle iki üçgen için $\operatorname{Hom}(A, B')$'yü ve $\operatorname{Hom}(A, B'[-1])$'i bulun.)
:::
