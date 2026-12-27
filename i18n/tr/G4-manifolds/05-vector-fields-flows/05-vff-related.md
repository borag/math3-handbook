---
title: İlişkili alanlar ve ileri itmeler
source: content/G4-manifolds/05-vector-fields-flows/05-vff-related.md
source_hash: "62b8baca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pürüzsüz bir $F \colon M \to N$ dönüşümü, teğet vektörleri diferansiyeliyle ileri taşır. Ama bir vektör alanını her zaman bir vektör alanına taşımaz: aynı görüntüye sahip iki nokta orada iki farklı vektör verebilir ve görüntünün dışındaki noktalar hiç vektör almaz. Bu yüzden $N$ üzerindeki bir alanın $M$ üzerindeki bir alanla ne zaman eşleştiğini sorarız.

::: definition def:vff-related (İlişkili alanlar)
$F \colon M \to N$ pürüzsüz olsun ve $X$ ile $Y$, sırasıyla $M$ ve $N$ üzerinde pürüzsüz vektör alanları olsun. Şu koşul sağlanıyorsa $X$ ile $Y$'ye $F$ ile **ilişkili** (related) ya da $F$-ilişkili alanlar denir:
$$ dF_p(X_p) = Y_{F(p)} \qquad \text{şu değerlerin her biri için: } p \in M . $$ {#eq:vff-related}
:::

::: lean def:vff-related
:::

::: example ex:vff-related-circle (Doğru ve çember)
$F \colon \mathbb{R} \to S^1$, $F(t) = (\cos t, \sin t)$ olsun. Diferansiyel, $t$ noktasındaki $d/dt$ vektörünü $F$'nin $t$ noktasındaki hız vektörüne gönderir. Bu vektör, $F(t)$ noktasında $\partial_\theta$'dır. Böylece $d/dt$ ile @ex:vff-circle içindeki dönme alanı $\partial_\theta$, $F$-ilişkilidir. $t \, d/dt$ alanı $S^1$'in hiçbir alanıyla ilişkili değildir, çünkü $0$ ve $2\pi$ noktalarının görüntüsü aynıdır ama $d F(t\, d/dt)$ birincisinde $0$, ikincisinde $2\pi \, \partial_\theta$'dır.
:::

$\iota \colon S^2 \to \mathbb{R}^3$ içerme dönüşümü ikinci bir örnek verir. @prop:vff-restriction gereğince $\mathbb{R}^3$ üzerindeki $Z = (-y, x, 0)$ alanı $S^2$ üzerinde bir alana kısıtlanır ve @prop:sie-tangent-subspace içindeki özdeşleştirme olarak $d\iota$ alındığında ikisi $\iota$-ilişkilidir.

::: lemma lem:vff-related-functions (Fonksiyonlar üzerinde ilişkili alanlar) {lean="none: this library has not stated it yet"}
$X$ ile $Y$, ancak ve ancak her $f \in C^\infty(N)$ için $X(f \circ F) = (Yf) \circ F$ ise $F$-ilişkilidir.
:::

::: proof
$p$ noktasında sol taraf, @def:tgt-differential gereğince $X_p(f \circ F) = dF_p(X_p) f$ olur, sağ taraf ise $Y_{F(p)} f$ olur. $F(p)$ noktasındaki iki teğet vektör, bütün pürüzsüz fonksiyonlar üzerinde aynı değeri veriyorsa eşittir.
:::

## İleri itmeler

$F$ bir difeomorfizma ise $N$'nin her noktası $M$'nin tek bir noktasının görüntüsüdür ve $M$ üzerindeki her alanın $N$ üzerinde bir eşi vardır.

::: definition def:vff-pushforward (İleri itme)
$F \colon M \to N$ bir difeomorfizma ve $X$, $M$ üzerinde pürüzsüz bir vektör alanı olsun. $N$ üzerinde şu eşitlikle tanımlanan $F_*X$ alanına $X$'in $F$ ile ileri itmesi, kısaca **vektör alanının ileri itmesi** (pushforward of a vector field) denir:
$$ (F_*X)_q = dF_{F^{-1}(q)}\big( X_{F^{-1}(q)} \big) . $$ {#eq:vff-pushforward}
:::

::: lean def:vff-pushforward
:::

$N \to TN$ dönüşümü olarak $F_*X = dF \circ X \circ F^{-1}$ olur. Bu, @prop:tgt-global-differential gereğince pürüzsüz dönüşümlerin bir bileşkesidir. Dolayısıyla $F_*X$ pürüzsüzdür. $N$ üzerinde $X$ ile $F$-ilişkili olan tek alan odur. Fonksiyonlar üzerinde @lem:vff-related-functions, $(F_*X)f = \big( X(f \circ F) \big) \circ F^{-1}$ verir. Haritalarda $F_*X$'in $F(p)$ noktasındaki bileşenleri, $F$'nin yerel temsilcisinin Jacobi matrisinin $X$'in $p$ noktasındaki bileşenlerine uygulanmasıyla bulunur.

## İlişkili alanların ilişkili akışları vardır

::: proposition prop:vff-related-flows (İlişkili akışlar) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
$F \colon M \to N$ pürüzsüz olsun. $M$ üzerindeki $X$ ve $N$ üzerindeki $Y$, $F$-ilişkili olsun ve akışları $\theta$ ile $\psi$ olsun.

1. $\gamma$, $X$'in bir integral eğrisi ise $F \circ \gamma$, $Y$'nin bir integral eğrisidir.
2. Her $t$ için $F(M_t) \subseteq N_t$ ve $M_t$ üzerinde $\psi_t \circ F = F \circ \theta_t$ olur.
3. $F$ bir difeomorfizma ise $F_*X$'in akışı $\psi_t = F \circ \theta_t \circ F^{-1}$'dir.
:::

::: proof
1. @thm:tgt-chain-rule ve @eq:vff-related gereğince $(F \circ \gamma)'(t) = dF\big( \gamma'(t) \big) = dF\big( X_{\gamma(t)} \big) = Y_{F(\gamma(t))}$.
2. $p \in M$ olsun. 1. madde gereğince $F \circ \gamma_p$, $Y$'nin $J_p$ üzerinde tanımlı ve $F(p)$ noktasından başlayan bir integral eğrisidir. @thm:vff-integral-curves gereğince $J_p \subseteq J_{F(p)}$ ve $t \in J_p$ için $F(\gamma_p(t)) = \gamma_{F(p)}(t)$ olur.
3. 2\. maddeyi $F$'ye, $X$ ve $F_*X$ ile uygulayın. Sonra onu $F^{-1}$'e, $F^{-1}$-ilişkili olan $F_*X$ ve $X$ ile uygulayın. İki kapsama $F(M_t) = N_t$ verir.
:::

## Haritada dönme alanı

@eq:smf-stereographic içindeki $\varphi_N(x, y, z) = (x, y)/(1 - z)$ stereografik haritası, $S^2 \setminus \{N\}$ kümesinden $\mathbb{R}^2$ üzerine bir difeomorfizmadır. $z$'yi değiştirmez ve $z$ ekseni etrafındaki dönmelerle değişmelidir:
$$ \varphi_N(R_t \, p) = \frac{1}{1 - z} \begin{pmatrix} x\cos t - y\sin t \\ x\sin t + y\cos t \end{pmatrix} = \rho_t \, \varphi_N(p) , $$
burada $\rho_t$, düzlemin $t$ kadar dönmesidir. @prop:vff-related-flows gereğince $(\varphi_N)_*Z$ alanının akışı $\rho_t$'dir, yani bu alan düzlemin dönme alanıdır:
$$ (\varphi_N)_* Z = -u^2 \, \frac{\partial}{\partial u^1} + u^1 \, \frac{\partial}{\partial u^2} . $$ {#eq:vff-stereographic-rotation}
Doğrudan bir hesap da aynı sonucu verir: $\varphi_N$'nin diferansiyeli $(-y, x, 0)$ vektörünü $(-y, x)/(1 - z) = (-u^2, u^1)$ vektörüne gönderir, çünkü bu vektör boyunca türev $z$'yi değiştirmez. @fig:vff-stereographic-rotation içindeki resim dört enlem çemberini ve onların görüntüleri olan, orijin çevresindeki çemberleri gösterir. Güney yarıküredeki çemberler birim çemberin içine, kuzey yarıküredekiler dışına düşer. $Z$'nin güney kutbundaki sıfırı, düzlem alanının orijindeki sıfırıdır.

::: figure fig:vff-stereographic-rotation {fig=g4-vff-stereographic-rotation width=1.0}
(a) $S^2$ üzerindeki $Z$ dönme alanı, $-50°$, $-20°$, $10°$ ve $35°$ enlemlerindeki dört enlem çemberi boyunca. (b) Bunların $\varphi_N$ haritası altındaki görüntüleri: aynı renklerle, $(-u^2, u^1)$ alanıyla orijin etrafındaki çemberler. $v$ enlemindeki çemberin yarıçapı $\cos v/(1 - \sin v)$'dir.
:::

Aynı hesap, $N$ noktasından geçen ekseni sabit bırakan her dönme için işler ve diğer dönmeler için işlemez. $x$ ekseni etrafındaki dönme alanı için $\varphi_N$ altındaki ileri itme, $(\pm 1, 0)$ noktalarında sıfırları olan bir düzlem alanıdır. Bu noktalar, $(\pm 1, 0, 0)$ sabit noktalarının görüntüleridir. Eğrileri bu sıfırların çevresindeki çemberler ve tek bir doğrudur; @exr:vff-stereographic-x alıştırması bunu göstermenizi ister.

::: check chk:vff-related
1. $\mathbb{R}$ üzerinde $F(x) = 2x$ olsun. $F_*(d/dx)$ ve $F_*(x \, d/dx)$ alanlarını bulun.
2. $F \colon \mathbb{R}^2 \to \mathbb{R}$, $F(x, y) = x$ olsun. $\partial/\partial x + y \, \partial/\partial y$ alanı $d/dx$ ile $F$-ilişkili midir?
3. $S^2$'nin ekvatorunun $\varphi_N$ altındaki görüntüsü nedir?
:::
