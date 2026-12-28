---
title: "W²ᵖ'de çözümler"
source: content/N11-elliptic-equations/07-lp-estimates/06-ecz-solvability.md
source_hash: "f5111cd9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Varlık ve teklik

@sec:ecz-variable kısmının kestirimi ve Bölüm 4'ün pürüzsüz teorisi, $L^p(U)$'daki her sağ taraf için çözümler verir. Sağ tarafın sınırlı olması gerekmez ve $p < 2$ için $L^2$'de olması da gerekmez. O zaman en küçük yapılacak bir enerji olmayabilir. Çözüm, pürüzsüz çözümlerin bir limiti olarak gelir.

::: theorem thm:ecz-solvability ($W^{2,p}$'de Dirichlet problemi)
$U$ sınırlı ve sınırı $C^\infty$ sınıfından olsun ve $1 < p < \infty$ olsun.

1. Her $f \in L^p(U)$ için, $U$'da hemen her yerde $-\Delta u = f$ olan yalnız bir $u \in W^{2,p}(U) \cap W_0^{1,p}(U)$ vardır. Bu çözüm şunu sağlar:
$$ \lVert u \rVert_{W^{2,p}(U)} \le C \, \lVert f \rVert_{L^p(U)} , $$ {#eq:ecz-solvability}
burada $C$ yalnızca $U$ ve $p$'ye bağlıdır.
2. $w \in H_0^1(U)$, bütün $\varphi \in C_c^\infty(U)$ için $\int_U \nabla w \cdot \nabla \varphi \, dx = \int_U f \varphi \, dx$'i sağlıyorsa $w$ bu $u$ fonksiyonudur.
:::

::: proof
*Test fonksiyonları.* $\varphi \in C_c^\infty(U)$ olsun. @cor:edq-classical gereğince $U$'da $-\Delta \eta = \varphi$ ve $\partial U$ üzerinde $\eta = 0$ olan bir $\eta \in C^\infty(\bar U)$ vardır. Teoremdeki gibi $u$ ve $w$ için şunu gösteriyoruz:
$$ \int_U u \, \varphi \, dx = \int_U f \eta \, dx = \int_U w \, \varphi \, dx . $$ {#eq:ecz-duality}
$u$ için @cor:esb-green sonucunu iki kez kullanın. $u$ ve $\eta$'nın izi $0$ olduğundan $\partial U$ üzerindeki integraller $0$'dır. $w$ için $\int_U w \varphi \, dx = \int_U \nabla w \cdot \nabla \eta \, dx$'tir. $(\eta - \frac1k)_+ - (\eta + \frac1k)_-$ fonksiyonlarının desteği kompakttır. $H^1(U)$'da ve düzgün olarak $\eta$'ya yakınsarlar. Bir yumuşatmadan sonra $C_c^\infty(U)$'dadırlar, dolayısıyla $w$ için denklem, test fonksiyonu olarak $\eta$ ile geçerlidir.

*Teklik ve 2. madde.* @eq:ecz-duality gereğince $\int_U u \varphi \, dx$ integralleri yalnızca $f$'ye bağlıdır. Demek ki iki çözüm eşittir ve $u$ varsa $w = u$'dur.

*Varlık.* $f = 0$ için teklik ve @cor:ecz-uniqueness gereğince, uzaydaki bütün $u$'lar için @eq:ecz-solvability elimizdedir. $L^p(U)$'da $f_k \to f$ olan $f_k \in C_c^\infty(U)$'lar alın ve $u_k \in C^\infty(\bar U)$, $f_k$ için @cor:edq-classical ile bulunan çözümler olsun. $u_k - u_l$ için @eq:ecz-solvability gereğince bunlar $W^{2,p}(U)$'da bir Cauchy dizisidir. $u$ limiti $W^{2,p}(U) \cap W_0^{1,p}(U)$'dadır ve $-\Delta u = f$'yi sağlar.
:::

Demek ki $-\Delta$, $W^{2,p}(U) \cap W_0^{1,p}(U)$'dan $L^p(U)$'nun üzerine bir izomorfizmadır. $G \in W^{2,p}(U)$ sınır değerleri için, sağ tarafı $f + \Delta G$ alarak, $u - G$ için çözün.

$p < 2$ için teklik boş bir söz değildir. $H_0^1(U)$'da olmayan bir çözüm, enerji akıl yürütmesinden kaçabilirdi.

## Tırmanmak

Teorem, Bölüm 2'nin gömmeleriyle birlikte, $f$'nin integrallenebilirliğini $u$'nun düzenliliğine dönüştürür. $p < \frac n2$ için çözüm, $\frac1q = \frac1p - \frac2n$ ile $L^q$'dadır. $p > n$ için @thm:esm-embedding gereğince $\bar U$ üzerinde $\gamma = 1 - \frac np$ ile $C^{1,\gamma}$ sınıfındandır (@exr:ecz-gradient-continuous).

::: example ex:ecz-climb (Üç boyutta kübik bir denklem)
$U \subset \mathbb{R}^3$ teoremdeki gibi olsun ve $u \in H_0^1(U)$, $-\Delta u = u^3$'ün bir zayıf çözümü olsun. @thm:esm-sobolev gereğince $u \in L^6(U)$'dur, dolayısıyla sağ taraf $L^2$'dedir ve $u \in W^{2,2}(U)$'dur. $2 > \frac n2$ olduğundan bu uzay $C(\bar U)$'nun içindedir. Demek ki $u^3$ sınırlıdır ve bütün $p < \infty$ için $u \in W^{2,p}(U)$'dur. O zaman bütün $\gamma < 1$ için $u \in C^{1,\gamma}(\bar U)$'dır ve $u^3$ de bu sınıftandır. @thm:esc-solvability gereğince $U$'da $-\Delta v = u^3$ ve $\partial U$ üzerinde $v = 0$ olan bir $v \in C^{2,\gamma}(\bar U)$ vardır. @thm:ecz-solvability teoremindeki teklik gereğince $v = u$'dur. Artık @thm:esc-higher teoremini tekrar tekrar kullanabiliriz, dolayısıyla $u \in C^\infty(\bar U)$'dur.

$-\Delta u = |u|^{q-1} u$ için aynı adımlar $q < 5$ olduğu sürece düzenlilik kazandırır. $q = 5$'te birinci adım $u^5 \in L^{6/5}$ ve $u \in W^{2,6/5}(U) \subset L^6(U)$ verir ve hiçbir şey kazanmamış oluruz.
:::

::: example ex:ecz-corner (Bir köşe pürüzsüz değildir)
$U$, düzlemde, $\pi < \beta < 2\pi$ olan $\{ 0 < r < 1, \ 0 < \theta < \beta \}$ dilimi olsun. $u = r^{\pi/\beta} \sin \frac{\pi\theta}{\beta}$ fonksiyonu harmoniktir, iki düz kenar üzerinde de $0$'dır ve $|D^2 u|$'nun büyüklüğü $r^{\pi/\beta - 2}$'dir. Demek ki $0$'ın yakınında, ancak ve ancak $p < \frac{2}{2 - \pi/\beta}$ ise $D^2 u \in L^p$'dir. Bu sayı $2$'den küçüktür. $\beta = \frac{3\pi}{2}$ için $\frac32$'dir. Bir kesme fonksiyonuyla çarptıktan sonra, $C^\infty$'da bir sağ tarafımız ve $W^{2,3/2}(U)$'da olmayan bir çözümümüz olur. Teorem, biraz pürüzsüzlüğü olan bir sınır gerektirir.
:::

::: check chk:ecz-solvability
1. $U = B_1 \subset \mathbb{R}^3$ ve $f = |x|^{-2}$ olsun. Hangi $p$ için $f \in L^p(U)$'dur? $u$'yu bulun.
2. @ex:ecz-corner örneğindeki ikinci türevler, $0$'dan ve kenarlardan uzakta, neden @thm:ecz-interior ile kestirilebilir?
3. @ex:ecz-climb örneğinde $q = 4$ ile $-\Delta u = |u|^{q-1}u$ olsun. Birinci adımdan sonra $u$'yu hangi uzay içerir?
:::
