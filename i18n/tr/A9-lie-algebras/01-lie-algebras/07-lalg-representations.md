---
title: "Temsiller ve modüller"
source: content/A9-lie-algebras/01-lie-algebras/07-lalg-representations.md
source_hash: "aa76d78a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Temsiller

::: definition def:lalg-representation (Temsil)
Bir $V$ vektör uzayı ve bir $L$ Lie cebiri için, Lie cebirlerinin bir $\rho : L \to \mathfrak{gl}(V)$ homomorfizmasına $L$ **Lie cebirinin temsili** (representation of a Lie algebra) denir; temsil $V$ üzerindedir.
:::

::: lean def:lalg-representation
:::

Demek ki bütün $x, y \in L$ için $\rho([x, y]) = \rho(x)\rho(y) - \rho(y)\rho(x)$'tir. $\mathfrak{sl}_n$, $\mathfrak{so}_n$ ya da $\mathfrak{sp}_{2n}$'nin $\mathfrak{gl}_n$ ya da $\mathfrak{gl}_{2n}$ içine içermesi bir temsildir; buna doğal temsil denir. $\mathfrak{gl}(V)$'nin birim dönüşümü de $V$ üzerinde böyledir. Sıfır dönüşümü aşikâr temsildir.

::: proposition prop:lalg-adjoint (Adjoint temsil)
Her $L$ Lie cebiri için $\operatorname{ad} : L \to \mathfrak{gl}(L)$, $x \mapsto \operatorname{ad} x$ dönüşümü bir temsildir; buna **adjoint temsil** (adjoint representation) denir. Çekirdeği $Z(L)$ merkezidir.
:::

::: proof
Dönüşüm doğrusaldır. Jacobi özdeşliğinin @eq:lalg-jacobi-leibniz biçimi $[x, [y, z]] = [[x, y], z] + [y, [x, z]]$ verir; bu, yeniden düzenlenince şu olur:
$$ (\operatorname{ad}[x, y])(z) = [x, [y, z]] - [y, [x, z]] = (\operatorname{ad} x \operatorname{ad} y - \operatorname{ad} y \operatorname{ad} x)(z) . $$
Demek ki $\operatorname{ad}[x, y] = [\operatorname{ad} x, \operatorname{ad} y]$'dir ve çekirdek, tanım gereğince $Z(L)$'dir.
:::

::: lean prop:lalg-adjoint
:::

::: example ex:lalg-adjoint-sl2 ($\mathfrak{sl}_2$'nin adjoint temsili)
$e, h, f$ tabanında, @eq:lalg-sl2-table gereğince, $\operatorname{ad} e$ sırasıyla $e, h, f$'yi $0, -2e, h$'ye, $\operatorname{ad} f$ ise $-h, 2f, 0$'a gönderir. Demek ki
$$ \operatorname{ad} e = \begin{bmatrix} 0 & -2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}, \qquad \operatorname{ad} h = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -2 \end{bmatrix}, \qquad \operatorname{ad} f = \begin{bmatrix} 0 & 0 & 0 \\ -1 & 0 & 0 \\ 0 & 2 & 0 \end{bmatrix} . $$ {#eq:lalg-ad-sl2}
O zaman $\operatorname{ad} e \operatorname{ad} f - \operatorname{ad} f \operatorname{ad} e = \operatorname{diag}(2, 2, 0) - \operatorname{diag}(0, 2, 2) = \operatorname{ad} h$ olur; @prop:lalg-adjoint, $[e, f] = h$ için bunu vaat eder (@fig:lalg-adjoint).
:::

::: figure fig:lalg-adjoint {fig=a9-lalg-adjoint width=0.95}
@eq:lalg-ad-sl2 matrisleri ve altlarında, $f$, $h$, $e$'nin dizildiği doğru üzerindeki etkileri. Burada $\operatorname{ad} e$ bir adım sağa, $\operatorname{ad} f$ bir adım sola götürür, $\operatorname{ad} h$ ise $-2$, $0$, $2$ ile ölçekler.
:::

$Z(L) = 0$ olduğunda adjoint temsil birebirdir, dolayısıyla $L$ matrislerden oluşan bir Lie cebiridir. Bölüm 5'te ifade edilen Ado teoremi, bunun sonlu boyutlu her Lie cebiri için geçerli olduğunu söyler.

## Modüller

::: definition def:lalg-module (Lie modülü)
Bir $V$ vektör uzayına, bütün $x, y \in L$ ve $v \in V$ için $[x, y] \cdot v = x \cdot (y \cdot v) - y \cdot (x \cdot v)$ olan bir $L \times V \to V$, $(x, v) \mapsto x \cdot v$ çift doğrusal dönüşümüyle birlikte, $L$ Lie cebiri üzerinde bir **Lie modülü** (Lie module) denir.
:::

::: lean def:lalg-module
:::

$L$-modülü de deriz ve $x \cdot v$ yerine $xv$ yazarız. $V$ üzerinde bir $\rho$ temsili ile $V$ üzerinde bir modül, $xv = \rho(x)v$ ile aynı şeydir. $V$'nin bir alt modülü, bütün $x \in L$ için $xW \subseteq W$ olan bir $W$ alt uzayıdır. Bir modül homomorfizması, $\varphi(xv) = x\varphi(v)$ olan bir $\varphi : V \to W$ doğrusal dönüşümüdür.

::: definition def:lalg-irreducible (İndirgenemez Lie modülü)
$L$ üzerinde, sıfırdan farklı olan ve alt modülleri yalnızca $0$ ve $V$ olan bir $V$ Lie modülüne **indirgenemez Lie modülü** (irreducible Lie module) denir.
:::

::: lean def:lalg-irreducible
:::

Adjoint modülün alt modülleri, $[L, I] \subseteq I$ olan $I$ alt uzayları, yani ideallerdir. Demek ki basit bir Lie cebirinin, örneğin @thm:lalg-sl2-simple gereğince $\mathfrak{sl}_2$'nin, adjoint modülü indirgenemezdir. $\mathfrak{sl}_2$'nin $k^2$ doğal modülü her cisim üzerinde indirgenemezdir. Bir $W$ alt modülündeki $v = (a, b) \ne 0$ için $ev = (b, 0)$ ve $fv = (0, a)$, $W$ içindedir, dolayısıyla $W$, $\mathbf{e}_1$'i ya da $\mathbf{e}_2$'yi içerir. $f\mathbf{e}_1 = \mathbf{e}_2$ ve $e\mathbf{e}_2 = \mathbf{e}_1$ olduğundan $W = k^2$'dir. Bölüm 2, $\mathfrak{sl}_2$'nin $\mathbb{C}$ üzerindeki sonlu boyutlu bütün indirgenemez modüllerini, her boyut için yalnız bir tane olmak üzere, bulur.

## Eskilerden yeni modüller

::: proposition prop:lalg-new-modules (Modül kurulumları)
$V$ ve $W$, bir $L$ Lie cebiri üzerinde modüller olsun. Aşağıdakilerin her biri $L$ üzerinde bir modüldür.

1. $V$'nin bir $U$ alt modülü ve $x(v + U) = xv + U$ ile $V/U$ bölüm uzayı.
2. $x(v, w) = (xv, xw)$ ile $V \oplus W$ direkt toplamı.
3. $(x\varphi)(v) = -\varphi(xv)$ ile $V^*$ dual uzayı.
4. $x(v \otimes w) = xv \otimes w + v \otimes xw$ ile $V \otimes W$ tensör çarpımı.
:::

::: proof
Birinci maddede, $xU \subseteq U$ olduğundan $V/U$ üzerindeki etki iyi tanımlıdır. Modül kuralı birinci ve ikinci maddelerde geçerlidir, çünkü $V$'de ve $W$'de geçerlidir.

Üçüncü madde için, etki çift doğrusaldır. $x, y \in L$ ve $v \in V$ için $(x(y\varphi))(v) = -(y\varphi)(xv) = \varphi(yxv)$'dir. Demek ki
$$ (x(y\varphi) - y(x\varphi))(v) = \varphi(yxv - xyv) = -\varphi([x, y]v) = ([x, y]\varphi)(v) . $$

Dördüncü madde için, $(v, w) \mapsto xv \otimes w + v \otimes xw$ dönüşümü çift doğrusaldır, dolayısıyla @thm:tp-universal, $x$'in $V \otimes W$ üzerindeki etkisini verir. $y$'den sonra $x$'i uygulayın:
$$ x(y(v \otimes w)) = xyv \otimes w + yv \otimes xw + xv \otimes yw + v \otimes xyw . $$
$x(y(v \otimes w)) - y(x(v \otimes w))$ içinde ortadaki iki terim birbirini götürür ve geriye $[x, y]v \otimes w + v \otimes [x, y]w = [x, y](v \otimes w)$ kalır. Saf tensörler $V \otimes W$'yi gerer, dolayısıyla kural onun tümünde geçerlidir.
:::

::: lean prop:lalg-new-modules
:::

$V = k^n$ için, dual tabanda, $x$, $(k^n)^*$ üzerinde $-x^{\mathsf T}$ matrisiyle etki eder (@exr:lalg-dual-module).

Bölüm 10, @def:lmod-left-module anlamındaki sol modülleri $L$ üzerindeki Lie modülleri olan bir $U(L)$ birleşmeli cebirini kurar.

::: check chk:lalg-representations
1. $[x, y] = y$ olan cebir için $\operatorname{ad} x$ ve $\operatorname{ad} y$'nin $x, y$ tabanındaki matrislerini yazın.
2. Boyutu $2$ olan aşikâr modül indirgenemez midir?
3. $L$, $V \otimes W$ üzerinde $x(v \otimes w) = xv \otimes xw$ ile etki etsin. Modül kuralının hangi kısmı bozulur?
:::
