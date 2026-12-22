---
title: Stokes aracılığıyla Gauss-Bonnet
source: content/G4-manifolds/09-integration-stokes/08-stk-link-g3.md
source_hash: "d1688a3d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

G3, yerel Gauss-Bonnet teoremini bir haritanın tanım kümesinde Green teoremiyle, global teoremi ise yüzeyi üçgenlere keserek ispatladı. Bu kısım, Green teoremiyle atılan adımı yüzey üzerindeki bir $1$-form için Stokes teoremi olarak okur ve global teoremin formlar hakkında ne söylediğini gösterir.

## Bağlantı formu {#sec:stk-link-g3-connection link=G3}

$S$, birim normali $\mathbf{N}$ olan, $\mathbb{R}^3$ içinde yönlendirilmiş bir yüzey olsun. $\mathbf{e}_1, \mathbf{e}_2$, $U \subseteq S$ açık kümesi üzerinde pozitif bir ortonormal çatı olsun ve $\mathbf{e}_2 = \mathbf{N} \times \mathbf{e}_1$ olsun. Çatı, $U$ üzerinde bir $1$-form $\theta$ verir: bir $v$ teğet vektörü için $\theta(v) = d\mathbf{e}_1(v) \cdot \mathbf{e}_2$ olur. Bu, $v$ boyunca ilerlediğimizde $\mathbf{e}_1$'in $\mathbf{e}_2$'ye doğru dönme hızıdır. Pozitif bir $\mathbf{x}$ haritasının $\mathbf{e}_1 = \mathbf{x}_u / \sqrt{E}$ çatısı için (@eq:lgb-frame) geri çekme $\mathbf{x}^*\theta$, @eq:lgb-connection içindeki fonksiyonlarla $a \, du + b \, dv$ biçimindedir. @lem:lgb-frame, $b_u - a_v = -K\sqrt{EG - F^2}$ olduğunu söyler. $\sqrt{EG - F^2} \, du \wedge dv$ haritada alan formu $dA$ olduğundan (@lem:stk-dictionary) bu eşitlik şudur:
$$ d\theta = -K \, dA . $$ {#eq:stk-connection-curvature}
Aynı sonuç her pozitif ortonormal çatı için geçerlidir. Bir noktanın yakınında ikinci bir çatı, pürüzsüz bir $\psi$ açısı için $\mathbf{e}_1' = \cos\psi \, \mathbf{e}_1 + \sin\psi \, \mathbf{e}_2$ biçimindedir. $d\mathbf{e}_1 \cdot \mathbf{e}_1 = 0$ ile yapılan kısa bir hesap $\theta' = \theta + d\psi$ verir. Dolayısıyla $d\theta' = d\theta$ olur.

@thm:lgb-gauss-bonnet ispatında Green teoremi $\oint a \, du + b \, dv$ integralini $-\iint_R K \, dA$ integraline çevirdi. Bu bölümün diliyle bu, $R$ bölgesi üzerinde $\theta$ için @thm:stk-stokes ile @eq:stk-connection-curvature eşitliğidir:
$$ \int_{\partial R} \theta = \int_R d\theta = -\int_R K \, dA . $$
Basit bir bölgenin sınırında köşeler vardır, bu yüzden bu, @sec:stk-stokes içindeki köşeli manifoldlar için olan sürümdür. Üst yarım küre için @prop:lgb-hemisphere, formülün gerektirdiği gibi $\oint a \, du + b \, dv = -2\pi$ ve $\iint_R K \, dA = 2\pi$ buldu. @fig:stk-gauss-bonnet aynı adımı bir üçgen için gösterir.

::: figure fig:stk-gauss-bonnet {fig=g4-stk-gauss-bonnet width=1.0}
Yerel Gauss-Bonnet teoreminin Stokes adımı. (a) $S^2$'nin ilk oktantındaki jeodezik üçgen: üç dik açısı ve $\pi/2$ alanı vardır. Kenarları boyunca haritanın $\mathbf{e}_1$ çatısı çizilmiştir. (b) Sınır boyunca bir kez dolaşıldığında, kenarlarda teğetin açısının $\mathbf{e}_1$'e göre değişimi $\varphi$ ve $\theta$ integrali, yay uzunluğunun fonksiyonları olarak. Toplamları $\int \kappa_g \, ds = 0$ olur. Açı $\pi/2$ kadar değişir ve $\theta$ integrali $-\pi/2$'de biter; bu da $-\int_R K \, dA$ değeridir.
:::

## Eğrilik formu {#sec:stk-link-g3-global link=G3}

$\theta$ formu çatıya bağlıdır ama $d\theta = -K \, dA$ bağlı değildir. Bu yüzden $K \, dA$, $S$'nin tamamında bir $2$-formdur. Bir yüzey üzerindeki her $2$-form gibi kapalıdır. Kompakt yönlendirilmiş bir yüzeyde @thm:ggb-gauss-bonnet şunu verir:
$$ \int_S K \, dA = 2\pi \chi(S) . $$
$S$ üzerinde hiçbir sıfırı olmayan bir $X$ vektör alanı varsa $\mathbf{e}_1 = X / |X|$ çatısı $S$'nin tamamında tanımlıdır, $\theta$ da öyle. O zaman $K \, dA = -d\theta$ tamdır ve @prop:stk-exact-zero, $\chi(S) = 0$ verir. Küre için $\chi(S^2) = 2$ olduğundan $S^2$ üzerindeki her vektör alanının bir sıfırı vardır ve $K \, dA$ alan formudur; bu form tam değildir. Simit için $\chi = 0$ olur ve açı haritasının $\partial_u$ alanının sıfırı yoktur.

$S$'nin $\mathbb{R}^3$ içindeki iki gömmesi ya da $S$ üzerindeki iki metrik, integrali aynı olan, yani $2\pi\chi(S)$ olan iki $K \, dA$ formu verir. Bölüm 10, kompakt bağlantılı yönlendirilmiş bir yüzeyde integralleri aynı olan iki kapalı $2$-formun farkının bir tam form olduğunu gösterir. Böylece $K \, dA$'nın tam formlara göre sınıfı yalnızca $S$'nin topolojisine bağlıdır. Bu, Bölüm 10'daki de Rham kohomolojisinin ilk örneğidir. G8, global teoremi, $\mathbb{R}^3$ içine bir gömme olmadan, kompakt bir yüzey üzerindeki her metrik için ispatlar. G11'deki Gauss, Bonnet ve Chern teoremi onu çift boyutlara genişletir.
