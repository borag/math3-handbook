---
title: R-matrisleri
source: content/F14-monoidal-categories/09-representation-categories/07-rphf-r-matrices.md
source_hash: "05f34445"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V \otimes W \to W \otimes V$ takası, yalnızca $\Delta$ kodeğişmeli ise bütün $V$ ve $W$ için bir $A$ bicebiri üzerinde bir modül dönüşümüdür. Kodeğişmeli değilse, takastan önce $A \otimes A$'nın bir elemanıyla etki edebiliriz. Hangi elemanlar bir örgü verir?

## Elemanlardan örgülere

$\tau$, vektör uzaylarının takası olsun. $R = \sum_i a_i \otimes b_i \in A \otimes A$ için şöyle tanımlayalım:
$$ R_{12} = R \otimes 1 , \qquad R_{23} = 1 \otimes R , \qquad R_{13} = \sum_i a_i \otimes 1 \otimes b_i , \qquad R_{21} = \sum_i b_i \otimes a_i . $$
$\Delta^{\mathrm{op}} = \tau \circ \Delta$, *karşıt koçarpım* olsun.

::: definition def:rphf-quasitriangular (Yarı üçgensel bicebir)
$A$, $K$ üzerinde bir bicebir olsun. $A$ için bir **evrensel R-matrisi** (universal R-matrix), $A \otimes A$ cebirinin, aşağıdaki eşitlikleri sağlayan tersinir bir $R$ elemanıdır:
$$ R \, \Delta(a) = \Delta^{\mathrm{op}}(a) \, R \qquad (a \in A) , $$ {#eq:rphf-r-intertwiner}
$$ (\Delta \otimes 1)(R) = R_{13} R_{23} , \qquad (1 \otimes \Delta)(R) = R_{13} R_{12} . $$ {#eq:rphf-r-hexagons}
Bir **yarı üçgensel Hopf cebiri** (quasitriangular Hopf algebra), bir evrensel R-matrisi olan bir Hopf cebiridir. Ayrıca $R_{21} R = 1$ ise *üçgensel*dir.
:::

$A$ kodeğişmeli ise $R = 1 \otimes 1$ bir evrensel R-matrisidir. Birinci eşitlik, $v \otimes w \mapsto \tau(R(v \otimes w))$'nin bir modül dönüşümü olduğunu söyler. Öbür ikisi altıgenlerdir (@fig:rphf-r-matrix).

::: theorem thm:rphf-braidings (Örgüler R-matrisleridir)
$A$, $K$ üzerinde bir bicebir olsun. Şu formül
$$ c_{V, W}(v \otimes w) = \tau(R (v \otimes w)) $$ {#eq:rphf-r-braiding}
$A$ için evrensel R-matrisleri ile bütün sol $A$-modüllerinin $\mathsf{Mod}_A$ monoidal kategorisinin örgüleri arasında bir birebir eşleme verir. Örgü, ancak ve ancak $R_{21} R = 1$ ise bir simetridir.
:::

::: proof
*Bir örgüden $R$'ye.* $c$ bir örgü ve $R = \tau(c_{A, A}(1 \otimes 1)) \in A \otimes A$ olsun. $v \in V$ ve $w \in W$ için $b \mapsto bv$ olan $r_v \colon A \to V$ ve $r_w$ modül dönüşümleridir. Doğallık gereğince
$$ c_{V, W}(v \otimes w) = (r_w \otimes r_v)(c_{A, A}(1 \otimes 1)) = (r_w \otimes r_v)(\tau(R)) = \tau(R (v \otimes w)) . $$
Demek ki $c$, @eq:rphf-r-braiding ile verilir ve $R$, $c$ ile belirlenir.

*Eşitlikler.* $R$, $A \otimes A$'nın herhangi bir elemanı olsun ve $c$'yi @eq:rphf-r-braiding ile tanımlayın. $c$ doğaldır, çünkü modül dönüşümleri $A \otimes A$'nın etkisiyle değişmelidir. Her aksiyomun iki yanını karşılaştırırız.

1. $c_{V, W}$ dönüşümü, ancak ve ancak $\tau(R \, \Delta(a) (v \otimes w)) = \Delta(a) \, \tau(R (v \otimes w))$ ise bir modül dönüşümüdür. Sağ yan $\tau(\Delta^{\mathrm{op}}(a) R (v \otimes w))$'dir. $V = W = A$ ve $v = w = 1$ için @eq:rphf-r-intertwiner eşitliğini elde ederiz ve bu eşitlik bütün $V$ ve $W$ için yeterlidir.
2. $R$ tersinir ise $c_{V, W}$'nin tersi $w \otimes v \mapsto R^{-1} (v \otimes w)$'dir. Tersine, bütün $c_{V, W}$'ler modül izomorfizmaları olsun. Tersleri doğaldır. Demek ki $R' = c_{A, A}^{-1}(1 \otimes 1)$ ile, birinci adımdaki gibi, $c_{V, W}^{-1}(w \otimes v) = R' (v \otimes w)$ elde ederiz. İki bileşkenin $1 \otimes 1$'deki değerleri $R' R = 1$ ve $R R' = 1$ verir.
3. @eq:brcr-hexagons içindeki birinci altıgen $c_{U, V \otimes W} = (1 \otimes c_{U, W}) (c_{U, V} \otimes 1)$'dir. $u \otimes v \otimes w$ alın. Sol yan $(1 \otimes \Delta)(R)$ ile etki eder ve sonra $u$'yu son yere taşır. Sağ yan $R_{12}$ ile etki eder, $u$'yu $v$'nin üzerinden taşır, $u$ ve $w$ çarpanları üzerinde $R$ ile etki eder ve $u$'yu $w$'nin üzerinden taşır. Bütün taşımaları sonda yaparsak bu, $R_{13} R_{12}$'nin etkisi ve ardından gelen aynı taşımadır. $A$ içinde $u = v = w = 1$ için altıgenin $(1 \otimes \Delta)(R) = R_{13} R_{12}$'ye denk olduğunu görürüz.
4. İkinci altıgen $c_{U \otimes V, W} = (c_{U, W} \otimes 1) (1 \otimes c_{V, W})$'dir. Burada önce $R_{23}$, sonra $R_{13}$ etki eder. Demek ki $(\Delta \otimes 1)(R) = R_{13} R_{23}$'e denktir.

Demek ki $c$'nin bir örgü olduğu $R$ elemanları, evrensel R-matrisleridir.

*Simetri.* $c_{W, V}(c_{V, W}(v \otimes w)) = \tau(R \, \tau(R (v \otimes w))) = R_{21} R (v \otimes w)$ olur. Bu, ancak ve ancak $R_{21} R = 1$ ise bütün $V$, $W$, $v$, $w$ için $v \otimes w$'dir.
:::

::: figure fig:rphf-r-matrix {fig=f14-rphf-r-matrix width=0.95}
Solda: $R$'nin etkisi ve ardından gelen vektör uzayları takası olarak örgü. Sağda: $(1 \otimes \Delta)(R) = R_{13} R_{12}$ altıgeni. $U$'nun ipi $V \otimes W$ ile bir kutuyla karşılaşır ya da önce $V$ ile, sonra $W$ ile.
:::

::: corollary cor:rphf-yang-baxter (Yang ve Baxter'ın denklemi)
$R$, bir $A$ bicebiri için bir evrensel R-matrisi olsun. O zaman
$$ R_{12} R_{13} R_{23} = R_{23} R_{13} R_{12} . $$ {#eq:rphf-yang-baxter}
Her $V$ $A$-modülü için $B_n$ grubu $V^{\otimes n}$ üzerinde modül dönüşümleriyle etki eder; burada $s_i$, $i$ ve $i + 1$ numaralı çarpanlar üzerinde $c_{V, V}$ olarak etki eder.
:::

::: proof
@eq:rphf-r-intertwiner ve @eq:rphf-r-hexagons gereğince $R_{12} R_{13} R_{23} = R_{12} (\Delta \otimes 1)(R) = (\Delta^{\mathrm{op}} \otimes 1)(R) R_{12}$ olur. $(\Delta \otimes 1)(R) = R_{13} R_{23}$ içinde ilk iki çarpanın yerlerini değiştirirsek $(\Delta^{\mathrm{op}} \otimes 1)(R) = R_{23} R_{13}$ elde ederiz. İkinci iddia için $c$, @thm:rphf-braidings içindeki örgü olsun. @eq:brcr-braid-relations bağıntılarını kontrol ederiz. Birincisi, $V$'nin üç kopyası için @thm:brcr-yang-baxter teoremidir. $|i - j| \geq 2$ ise $s_i$ ve $s_j$ farklı çarpanlar üzerinde etki eder, dolayısıyla birbiriyle değişmelidir.
:::

Demek ki her yarı üçgensel Hopf cebiri, her $V^{\otimes n}$ üzerinde [[braid-group|örgü grubunun]] bir temsilini verir. $R_{21} R = 1$ ise bu, simetrik grubun bir temsilidir. Drinfeld yarı üçgensel Hopf cebirlerini, kuantum grupları üzerine çalışmasında tanıttı [@etingof2015].

## Örnekler

::: proposition prop:rphf-super (Grup cebirinden süper vektör uzayları)
$K$'nin karakteristiği 2'den farklı olsun. Üreteci $g$ olan $K[\mathbb{Z}/2]$ cebirinin bir evrensel R-matrisi şudur:
$$ R = \tfrac{1}{2} (1 \otimes 1 + 1 \otimes g + g \otimes 1 - g \otimes g) , $$ {#eq:rphf-super}
ve $R_{21} R = 1$'dir. Bu örgüyle $\mathsf{Mod}_{K[\mathbb{Z}/2]}$ kategorisi, [[super-vector-space|süper vektör uzaylarının]] $\mathsf{sVect}_K$ kategorisidir.
:::

::: proof
Bir $V$ modülü, $g$'nin üzerlerinde $1$ ve $-1$ ile etki ettiği $V_0$ ve $V_1$ uzaylarının toplamıdır. Bu, bir süper vektör uzayının derecelenmesidir ve tensör çarpımı dereceleri toplar. $V_i \otimes W_j$ üzerinde $R$ elemanı şu sayıyla etki eder:
$$ \tfrac{1}{2} (1 + (-1)^j + (-1)^i - (-1)^{i + j}) = (-1)^{ij} . $$
Demek ki @eq:rphf-r-braiding, $v \otimes w \mapsto (-1)^{ij} w \otimes v$'dir, yani @def:brcr-super içindeki simetridir. @thm:rphf-braidings gereğince $R$, $R_{21} R = 1$ olan bir evrensel R-matrisidir.
:::

Paritesi tek olan iki doğru için örgü, takasın $-1$ katıdır. Aynı Hopf cebirinin, takası veren $R = 1 \otimes 1$ matrisi de vardır. Demek ki örgü ek bir yapıdır ve cebir onu belirlemez. @exr:rphf-z2-matrices başka bir evrensel R-matrisi olmadığını gösterir.

Bir R-matrisi var olmayabilir. Sonlu bir $G$ grubu için $K^G$'nin böyle bir matrisi varsa bütün $G$-dereceli uzaylar için $V \otimes W \cong W \otimes V$ olur, dolayısıyla $G$ bir Abel grubudur. Sweedler cebiri için @eq:rphf-super elemanı yine bir evrensel R-matrisidir, ama tek evrensel R-matrisi değildir. @exr:rphf-sweedler-r bir parametreli bir aile bulur.

::: check chk:rphf-r-matrices
1. $(\Delta \otimes 1)(R) = R_{13} R_{23}$'ün birinci çarpanına $\varepsilon$'u uygulayın. $(\varepsilon \otimes 1)(R)$ için ne elde edersiniz?
2. $A$, bir evrensel R-matrisi olan değişmeli bir bicebir olsun. $\Delta$ için ne çıkar?
3. $S_2$'nin transpozisyonu, $K[\mathbb{Z}/2]$'nin iki R-matrisinden hangisi için $K_- \otimes K_-$ üzerinde $1$ ile etki eder? Burada $g$, $K_-$ doğrusu üzerinde $-1$ ile etki eder.
:::
