---
title: "Kurulumlar"
source: content/A8-representations-of-finite-groups/01-representations-modules/05-rgal-constructions.md
source_hash: "4b2fb74c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğrusal cebirin kurulumları eski temsillerden yenilerini yapar. $(V, \rho)$ ve $(W, \sigma)$, $G$'nin $k$ üzerinde temsilleri olsun. @sec:rgal-modules kısmındaki $V \oplus W$ direkt toplamı ilk kurulumdur.

## Dual

::: definition def:rgal-dual (Dual temsil)
$V^{*} = \operatorname{Hom}(V, k)$ dual uzayına, $(\rho^{*}(g)\alpha)(v) = \alpha(\rho(g^{-1})v)$ ile birlikte, $V$'nin **dual temsil**i (dual representation) denir.
:::

::: lean def:rgal-dual
:::

Ters eleman, çarpımların sırası için gereklidir: $\rho^{*}(g)\rho^{*}(h)\alpha$, $v$'yi $\alpha(\rho(h^{-1})\rho(g^{-1})v) = \alpha(\rho((gh)^{-1})v)$'ye gönderir, dolayısıyla $\rho^{*}(g)\rho^{*}(h) = \rho^{*}(gh)$ olur. $V^{*}$, bir vektör uzayı olarak, A6, @def:hadj-dual-module tanımındaki dual modülün $k$ cismi üzerindeki hâlidir. $e_1^{*}, \dots, e_n^{*}$ dual tabanında $\rho^{*}(g)$'nin matrisi $\rho(g^{-1})^{\mathsf{T}}$'dir. Gerçekten, $(\rho^{*}(g)e_j^{*})(e_i) = e_j^{*}(\rho(g^{-1})e_i)$, $\rho(g^{-1})$'in $(j, i)$ elemanıdır.

$C_3$'ün $g \mapsto \omega$ temsilinin duali $g \mapsto \omega^{-1} = \omega^2$'dir ve bu ona denk değildir (@fig:rgal-dual). $120^\circ$'lik dönmenin gerçek düzlemi kendi dualine eşittir, çünkü bir $R$ dönme matrisi için $(R^{-1})^{\mathsf{T}} = R$ olur.

::: figure fig:rgal-dual {fig=a8-rgal-dual width=0.95}
$C_3$'ün bir temsili ve duali. Solda üreteç $\mathbb{C}$ üzerinde $\omega$ ile etki eder ve oklar $1, \omega, \omega^2$'den saat yönünün tersine geçer. Sağda $\omega^2 = \omega^{-1}$ ile etki eder ve oklar saat yönünde ilerler.
:::

## Tensör çarpımı

::: definition def:rgal-tensor (Temsillerin tensör çarpımı)
$g(v \otimes w) = \rho(g)v \otimes \sigma(g)w$ ile birlikte $V \otimes W$ uzayına **temsillerin tensör çarpımı** (tensor product of representations) denir. Tabanlar cinsinden $g$'nin matrisi, $\rho(g) \otimes \sigma(g)$ Kronecker çarpımıdır (A2, @def:tp-kronecker).
:::

::: lean def:rgal-tensor
:::

Bu bir temsildir, çünkü $(A \otimes B)(C \otimes D) = AC \otimes BD$. Derecesi $\dim V \cdot \dim W$'dir. $A \otimes B$'nin köşegen blokları $a_{ii}B$ olduğundan $g$'deki izi $\operatorname{tr}\rho(g) \cdot \operatorname{tr}\sigma(g)$'dir. Örneğin $S_3$'ün işaret temsilinin üçgenin düzlemiyle tensör çarpımının matrisleri $\operatorname{sgn}(g)\rho(g)$'dir.

## Doğrusal dönüşümler

$\operatorname{Hom}(V, W)$ **Hom uzayı üzerinde temsil** (representation on a Hom space), $(gf)(v) = \sigma(g)f(\rho(g^{-1})v)$, yani $gf = \sigma(g) f \rho(g)^{-1}$ ile verilir. Bunun bir temsil olduğu, dual için yapılan hesapla görülür; dual, $W = k$'nin aşikâr etkiyle alındığı durumdur.

::: proposition prop:rgal-dual-tensor-hom (Tensör çarpımı olarak Hom)
$\Phi(\alpha \otimes w)(v) = \alpha(v)w$ olan $\Phi: V^{*} \otimes W \to \operatorname{Hom}(V, W)$ dönüşümü temsillerin bir denkliğidir.
:::

::: proof
A2, @thm:tp-hom gereğince $\Phi$ doğrusal bir izomorfizmadır. Geriye onun bir örgüleyen dönüşüm olduğunu göstermek kalır ve bunu $V^{*} \otimes W$'yi geren $\alpha \otimes w$ tensörleri üzerinde kontrol etmek yeterlidir. $v \in V$ için
$$ \Phi\bigl(g(\alpha \otimes w)\bigr)(v) = \alpha(\rho(g^{-1})v)\,\sigma(g)w = \sigma(g)\bigl(\Phi(\alpha \otimes w)(\rho(g^{-1})v)\bigr) = \bigl(g\Phi(\alpha \otimes w)\bigr)(v). $$
:::

::: lean prop:rgal-dual-tensor-hom
:::

## İki kare

$V \otimes V$ üzerinde $\tau(u \otimes v) = v \otimes u$ yer değiştirme dönüşümü her $\rho(g) \otimes \rho(g)$ ile değişmelidir. Demek ki @prop:rgal-kernel-image gereğince $\mathrm{Sym} = \ker(\tau - 1)$ ve $\mathrm{Alt} = \ker(\tau + 1)$ alt temsillerdir ve $k$'de $1 + 1 \ne 0$ ise $V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$ olur (A2, @prop:wedge-tensor-square ve @exr:rgal-tensor-square). Üçgenin $V$ düzlemi için $\mathrm{Alt}$, $e_1 \otimes e_2 - e_2 \otimes e_1$'in gerdiği doğrudur ve $g$ bunun üzerinde $\det\rho(g)$ ile etki eder. Bu, dönmelerde $1$, yansımalarda $-1$'dir; dolayısıyla $\mathrm{Alt}$ işaret temsilidir. $V \otimes V$'nin $1$, $r$ ve $s_1$'deki izleri $4 = 3 + 1$, $1 = 0 + 1$ ve $0 = 1 + (-1)$'dir; toplamlar $\mathrm{Sym}$ ile $\mathrm{Alt}$'ın paylarını gösterir.

## Kısıtlama ve yükseltme

$H$, $G$'nin bir alt grubu ise $\rho$'nun $H$'ye kısıtlaması, $H$'nin bir $\operatorname{Res}^G_H V$ temsilidir. $N$ bir normal alt grup ve $\bar\rho$, $G/N$'nin bir temsili ise $\rho(g) = \bar\rho(gN)$, $G$'nin çekirdeği $N$'yi içeren bir temsilidir; buna $\bar\rho$'nun yükseltmesi denir. Örneğin $S_4$, $\{1, 2, 3, 4\}$ kümesini iki ikiliye ayırmanın üç yolunu permüte eder. Bu, $S_3$ üzerine örten bir homomorfizmadır, çünkü $(1\ 2)$ bu ayırmaların ikisinin yerlerini değiştirir, $(1\ 2\ 3)$ ise onları bir devir hâlinde permüte eder. Çekirdeği $V_4 = \{1, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$ alt grubunu içerir ve mertebesi $24/6 = 4$'tür, dolayısıyla $V_4$'tür. Üçgenin düzlemi, $S_4$'ün derecesi $2$ olan bir temsiline yükselir (@exr:rgal-lift-s4).

::: check chk:rgal-constructions
1. $C_4$'ün $g \mapsto \operatorname{diag}(i, -i)$ temsilinin dualinin matrisini yazın.
2. Üçgenin $V$ düzlemi için $V \otimes V \otimes V$'nin derecesini ve $r$'deki izini bulun.
3. $V$'nin birim dönüşümünün $\operatorname{Hom}(V, V)$'nin değişmez bir elemanı olduğunu gösterin.
:::
