---
title: Alıştırmalar
source: content/G17-geometric-group-theory/11-cube-complexes/exercises.md
source_hash: "8da37394"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:spcc-triangle {level=1}
$\Gamma$'nın bir üçgen olduğu durumda ve $\Gamma$'nın ayrıtsız üç köşeden oluştuğu durumda $A_\Gamma$ ile $S_\Gamma$'yı betimleyin. Her iki durumda $\chi(S_\Gamma)$'yı hesaplayın.
:::

::: exercise exr:spcc-euler {level=1}
$\Gamma$ beş köşeli bir döngü olsun. $S_\Gamma$'nın Euler karakteristiğini ve $\mathbb{Z}^m \leq A_\Gamma$ olan en büyük $m$'yi hesaplayın.
:::

::: exercise exr:spcc-reduce {level=1}
$\Gamma$, $a, b, c, d$ yolu olsun. $b\,a\,c\,a^{-1}b^{-1}c^{-1}$, $c\,a\,b\,d\,a^{-1}c^{-1}$ ve $d\,a\,c\,b\,c^{-1}a^{-1}d^{-1}$ kelimelerinin her biri için indirgenmiş bir kelime bulun. Bunlardan hangisi tek harfli bir kelimeye eşleniktir?
:::

::: exercise exr:spcc-corner {level=1}
Bir köşenin linkini $[0, 1]^3$ dolu küpünde, bu küpün yüzeyinde ve küpün bir köşedeki üç yüzünün birleşiminde (bu son durumda o köşe için) bulun. Hangi linkler bayrak kompleksidir?
:::

::: exercise exr:spcc-abelian {level=2}
$A_\Gamma$'nın ancak ve ancak $\Gamma$'nın herhangi iki köşesi birleştirilmişse değişmeli olduğunu gösterin.
:::

::: exercise exr:spcc-abelianization {level=2}
$A_\Gamma$'nın değişmelileştirmesinin $\mathbb{Z}^{|V|}$ olduğunu gösterin. Demek ki izomorf $A_\Gamma$, $A_{\Gamma'}$ gruplarının çizgelerinin köşe sayıları aynıdır. Ayrıca aşikâr olmayan her $A_\Gamma$'nın $\mathbb{Z}$ üzerine örten bir homomorfizması olduğunu gösterin.
:::

::: exercise exr:spcc-centre {level=2}
$A_\Gamma$'nın merkezinin, diğer bütün köşelerle birleştirilmiş olan köşeler tarafından üretildiğini gösterin. Merkezdeki bir $g$ ve bir $u$ köşesi için $u^kw$ ve $w\,u^k$ kelimelerini karşılaştırın; burada $w$, $g$'nin indirgenmiş bir kelimesidir ve $k$ büyüktür.
:::

::: exercise exr:spcc-tree {level=2}
Sonlu bir ağaçta her hiperdüzlemin bir nokta olduğunu gösterin. $X$, her hiperdüzlemi bir nokta olan basit bağlantılı bir küp kompleksi olsun. $X$'in bir ağaç olduğunu gösterin.
:::

::: exercise exr:spcc-powers {level=3}
$u$ ve $v$, $\Gamma$'nın birleştirilmemiş iki köşesi ve $m, n \geq 1$ olsun. $u^m$ ve $v^n$'nin rankı $2$ olan bir serbest grup $H$ ürettiğini ve $H$'nin $A_\Gamma$ içinde ayrılabilir olduğunu gösterin. Hangi $m, n$ için $H$'nin $\langle u, v \rangle$ içindeki indeksi sonludur?
:::

::: exercise exr:spcc-free-product {level=3}
$A_\Gamma$'nın ancak ve ancak $\Gamma$ bağlantılı değilse aşikâr olmayan iki grubun serbest çarpımı olduğunu gösterin. Bir ayrıtı olan bağlantılı bir $\Gamma$ için, $uv$ bir ayrıt olmak üzere, Cayley çizgesindeki $g\langle u, v \rangle$ düzlemlerine bakın ve uçları sayın.
:::

::: exercise exr:spcc-retract {level=3}
$G$ rezidüel sonlu olsun, $H \leq G$ olsun ve $\rho \colon G \to H$, bütün $h \in H$ için $\rho(h) = h$ olan bir homomorfizma olsun. $H$'nin ayrılabilir olduğunu gösterin. Buradan, her $\Delta$ dolu alt çizgesi için $A_\Delta$'nın $A_\Gamma$ içinde ayrılabilir olduğu sonucunu çıkarın.
:::

::: exercise exr:spcc-coxeter {level=4 source=davisjanuszkiewicz2000}
Dik açılı bir Coxeter grubu, mertebesi $2$ olan üreteçlerle ve bu üreteçlerin bazı ikililerinin değişmeli olduğunu söyleyen bağıntılarla verilir. $A_\Gamma$'nın, dik açılı bir Coxeter grubunun sonlu indeksli bir alt grubuna izomorf olduğunu gösterin. $A_\Gamma$'nın bir köşeyi tersine çeviren otomorfizmalarını kullanın.
:::

::: exercise exr:spcc-least-index {level=2 compute=true}
$H = \langle a^2, b \rangle \leq F_2$ olsun. En çok $5$ harfli olan ve $H$'de bulunmayan her indirgenmiş $w$ kelimesi için, $w \notin K$ olan $K \geq H$ alt gruplarının indekslerinin en küçüğünü bulun. Her indeks kaç kez ortaya çıkar?
:::

::: exercise exr:spcc-lean-extend {level=2 lean=true}
Lean'de ispatlayın: sonlu bir tipin bir parçasından bu tipe giden birebir bir dönüşüm bir permütasyona genişler. Bu, @thm:spcc-completion teoreminin bir harf için olan hâlidir.
:::

## Konuşalım

1. Arkadaşlar bir sırada duruyor ve ikisi ancak ve ancak birbirini tanıyorsa yer değiştirebiliyor. Bunun bir normal biçimle ne ilgisi var?
2. Bir şehrin haritası, sokaklarının yalnızca bazılarını gösteriyor. Her kavşak aynı görünecek şekilde nasıl sokak ekleyebilirsiniz ve bu, iki yürüyüşün farklı yerlerde bittiğini göstermeye neden yardım eder?
