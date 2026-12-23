---
title: Skolem-Noether teoremi
source: content/A6-modules/13-central-simple-algebras/03-csa-skolem-noether.md
source_hash: "8c092e10"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $A$ cebirinin bir $u$ tersinir elemanı için $x \mapsto uxu^{-1}$ dönüşümü $A$'nın bir otomorfizmasıdır, yani bir iç otomorfizmadır. Merkezî basit bir cebirde her otomorfizma iç otomorfizmadır. Bu kısımda bunu ispatlıyoruz ve $M_n(k)$ ile $\mathbb{H}$'nin otomorfizmalarını buluyoruz.

## Teorem

::: theorem thm:csa-skolem-noether (Skolem-Noether teoremi) {lean="none: the Skolem-Noether theorem is not in Mathlib"}
$A$, $k$ üzerinde merkezî basit bir cebir olsun, $B$, $k$ üzerinde sonlu boyutlu basit bir cebir olsun ve $f, g : B \to A$ cebir homomorfizmaları olsun. Öyle bir $u \in A$ tersinir elemanı vardır ki her $b \in B$ için $g(b) = u f(b) u^{-1}$ olur. Özel olarak, $A$'nın $k$ üzerindeki her otomorfizması iç otomorfizmadır.
:::

Skolem bunu 1927'de ispatladı [@skolem1927], Noether ise 1933'te [@noether1933], aşağıdaki ispatın kullandığı modül diliyle yeniden verdi. Bu teoreme **Skolem-Noether teoremi** (Skolem-Noether theorem) denir.

::: proof
$R = B \otimes A^{\mathrm{op}}$ olsun. $b \otimes a \mapsto a \otimes b$ dönüşümü $R \cong A^{\mathrm{op}} \otimes B$ izomorfizmasıdır, dolayısıyla @thm:csa-tensor gereğince $R$ basittir. $R$ sonlu boyutludur.

$M_f$, $A$ uzayı olsun ve etki $(b \otimes a) \cdot x = f(b)\, x\, a$ ile verilsin. Bu bir sol $R$-modüldür: $x \mapsto f(b)x$ ve $x \mapsto xa$ dönüşümleri birbiriyle değişmelidir ve @lem:csa-commuting, @prop:csa-opposite ispatındaki gibi bir $R \to \operatorname{End}_k(A)$ homomorfizması verir. $M_g$ modülünü aynı biçimde $g$ ile tanımlayın. İki modülün de boyutu $\dim_k A$'dır. @eq:csa-dim-mnd sonrasındaki modül argümanı yalnızca $R$'nin sonlu boyutlu basit olmasını kullanır: Wedderburn gereğince $R \cong M_m(D')$ olur ve her $R$-modül, tek basit modülünün kopyalarının direkt toplamıdır. Bu yüzden bir $\varphi : M_f \to M_g$ $R$-modül izomorfizması vardır.

$1 \otimes a$ etkisi $\varphi(xa) = \varphi(x)a$ verir, dolayısıyla $u = \varphi(1)$ için $\varphi(x) = \varphi(1)x = ux$ olur. $b \otimes 1$ etkisi $\varphi(f(b)x) = g(b)\varphi(x)$ verir ve $x = 1$ için bu $uf(b) = g(b)u$ demektir. $\varphi$ örten olduğundan bir $x \in A$ için $ux = 1$ olur. O zaman $x \mapsto ux$ dönüşümü $A$'nın bir birebir örten dönüşümüdür ve $u(xu) = u = u \cdot 1$ eşitliği $xu = 1$ verir. Yani $u$ tersinirdir ve $g(b) = uf(b)u^{-1}$ olur. $A$'nın bir $g$ otomorfizması için $B = A$ ve $f = \mathrm{id}$ alın.
:::

Varsayımlar olmadan teorem geçersizdir. $k \times k$ (basit değil, merkezî değil) ve $\mathbb{R}$ üzerinde $\mathbb{C}$ (basit, merkezî değil) değişmeli cebirlerinde her iç otomorfizma birim dönüşümdür. Bu yüzden $(x, y) \mapsto (y, x)$ yer değiştirmesi ve $z \mapsto \bar z$ iç otomorfizma değildir.

## Bir matris halkasının otomorfizmaları

@thm:csa-skolem-noether gereğince, $M_n(k)$'nin $k$ üzerindeki her otomorfizması, bir $U \in \mathrm{GL}_n(k)$ için $X \mapsto UXU^{-1}$ biçimindedir. $U$ ve $U'$ matrisleri, ancak ve ancak $U^{-1}U'$ her matrisle değişmeliyse, yani $c \in k^\times$ için $U' = cU$ ise aynı otomorfizmayı verir. Dolayısıyla şu izomorfizma vardır:
$$ \operatorname{Aut}_k M_n(k) \cong \mathrm{GL}_n(k)/k^\times . $$

::: example ex:csa-swap ($M_2(k)$ içinde bir yer değiştirme)
$k$ içinde $1 + 1 \neq 0$ olsun ve şu matrisleri alın:
$$ I' = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}, \qquad J' = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} . $$
O zaman $I'^2 = J'^2 = 1$ ve $J'I' = -I'J'$ olur. @ex:csa-one-b içindeki gibi, $i \mapsto I'$, $j \mapsto J'$ dönüşümü $(1, 1)_k \cong M_2(k)$ verir. Böylece $J', I'$ ikilisi için @lem:csa-quaternion-maps, basit $M_2(k)$ halkasının $I'$ ile $J'$'nin yerlerini değiştiren bir $\sigma$ otomorfizmasını verir. Teorem, $\sigma$'nın bir eşleme olduğunu söyler. Gerçekten de $U = I' + J'$ için $UI' = 1 + J'I' = J'U$ ve $UJ' = I'U$ olur; bu matris ve determinantı şöyledir:
$$ U = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}, \qquad \det U = -2 \neq 0 . $$
:::

$B$ bir cisim olduğunda teorem şunu söyler: minimal polinomu aynı indirgenemez $m$ polinomu olan $x, y \in A$ elemanları eşleniktir, çünkü $k[x] \cong k[t]/(m) \cong k[y]$ olur. Örneğin $(a, b)_k$ içinde $jij^{-1} = -i$ olur ($a$, $k$ içinde bir kare değilse; doğrudan hesap bunu her durumda verir).

## Kuaterniyonların otomorfizmaları

$P = \{ v \in \mathbb{H} : \bar v = -v \} = \mathbb{R}i + \mathbb{R}j + \mathbb{R}ij$ saf kuaterniyonlar uzayı olsun ve $i, j, ij$ tabanıyla $\mathbb{R}^3$ ile özdeşleştirilsin. $P$ üzerinde norm, uzunluğun karesidir ve @fig:csa-quaternion-table tablosu $a = b = -1$ için, $v, v' \in P$ olmak üzere şunu verir:
$$ vv' = -\langle v, v' \rangle + v \times v' , $$ {#eq:csa-pure-product}
burada $\langle\,,\rangle$ standart iç çarpım ve $\times$, $\mathbb{R}^3$'ün vektörel çarpımıdır. $S^3 = \{ u \in \mathbb{H} : N(u) = 1 \}$ olsun. Bu, çarpıma göre bir gruptur ve $u^{-1} = \bar u$ olur.

::: proposition prop:csa-rotations (Kuaterniyonların otomorfizmaları dönmelerdir) {lean="none: the proof needs the action of the unit quaternions on the pure quaternions and the rotation angle formula, which are not in Lean yet"}
$u \in S^3$ için $c_u(v) = uv\bar u$ dönüşümü $P$'yi $P$'ye götürür ve bir dönmedir. $N(w) = 1$ olan bir $w \in P$ alın ve $u = \cos(\theta/2) + \sin(\theta/2)\, w$ olsun. O zaman $c_u$, $w$ ekseni etrafında $\theta$ açısı kadar dönmedir. $u \mapsto c_u$ dönüşümü, çekirdeği $\{\pm 1\}$ olan, $S^3 \to \mathrm{SO}(3)$ örten bir homomorfizmadır ve
$$ \operatorname{Aut}_{\mathbb{R}} \mathbb{H} \cong S^3/\{\pm 1\} \cong \mathrm{SO}(3) . $$
:::

::: proof
**Formül.** $N(w') = 1$ ve $\langle w, w' \rangle = 0$ olan bir $w' \in P$ seçin. @eq:csa-pure-product gereğince $w^2 = -1$, $w'w = -ww'$ olur ve $w, w', ww' = w \times w'$, $P$'nin pozitif yönlü bir ortonormal tabanıdır. $c = \cos(\theta/2)$ ve $s = \sin(\theta/2)$ yazın. O zaman $u$, $w$ ile değişmelidir, dolayısıyla $c_u(w) = wu\bar u = w$ olur. Sonra $w'\bar u = w'(c - sw) = (c + sw)w' = uw'$, yani
$$ c_u(w') = u^2 w' = (c^2 - s^2 + 2cs\, w)\, w' = \cos\theta\; w' + \sin\theta\; ww' . $$
$c_u$, $\mathbb{H}$'nin bir otomorfizması olduğundan $c_u(ww') = c_u(w)c_u(w') = \cos\theta\; ww' - \sin\theta\; w'$ olur. $w, w', ww'$ tabanında $c_u$'nun matrisi, $w$ etrafında $\theta$ kadar dönmedir.

**Homomorfizma.** Her $u \in S^3$ elemanı, $v \in P$ ve $u_0^2 + N(v) = 1$ olmak üzere $u_0 + v$ biçimindedir. $v = 0$ ise $u = \pm 1$ ve $c_u = \mathrm{id}$ olur. Değilse $w = v/\sqrt{N(v)}$ ve $\cos(\theta/2) = u_0$ olacak şekilde $\theta \in (0, 2\pi)$ alın. Böylece her $c_u$ bir dönmedir ve $c_{uu'} = c_u c_{u'}$ olur. $c_u$ birim dönüşümse $u$, $i$ ve $j$ ile değişmelidir, dolayısıyla @prop:csa-quaternion-simple gereğince $u \in \mathbb{R}$ ve $u = \pm 1$ olur.

**Örtenlik.** $R \in \mathrm{SO}(3)$ olsun. O zaman $\det(R - I) = \det(R - RR^{\mathsf{T}}) = \det R \det(I - R^{\mathsf{T}}) = \det(I - R) = -\det(R - I)$ olur; son adım, $R$'nin boyutu tek sayı olan $3$ olduğu için geçerlidir. Demek ki $R$'nin $Rw = w$ olan bir $w$ birim vektörü vardır. $R$, $w^\perp$ düzlemini kendisine determinant $1$ ile götürür, yani $w^\perp$ düzlemini bir $\theta$ açısı kadar döndürür. O zaman $u = \cos(\theta/2) + \sin(\theta/2)w$ için $R = c_u$ olur.

**Otomorfizmalar.** @thm:csa-skolem-noether gereğince $\mathbb{H}$'nin bir otomorfizması, bir $u$ tersinir elemanı için $x \mapsto uxu^{-1}$ biçimindedir. $u$ yerine $u/\sqrt{N(u)}$ almak bunu değiştirmez, dolayısıyla $u \in S^3$ ve $u^{-1} = \bar u$ olur. Bir otomorfizma $1$'i sabit bırakır, bu yüzden $P$ üzerindeki etkisiyle belirlenir.
:::

::: example ex:csa-rotation (Mertebesi üç olan bir dönme)
$u = \frac{1}{2}(1 + i + j + ij)$ olsun. O zaman $N(u) = 1$, $u_0 = \frac{1}{2} = \cos(\pi/3)$ ve $\sqrt{N(v)} = \frac{\sqrt 3}{2}$ olur. Böylece $c_u$, $w = \frac{1}{\sqrt 3}(i + j + ij)$ ekseni etrafında $2\pi/3$ kadar dönmedir. Bu dönme $i \mapsto j \mapsto ij \mapsto i$ yapar. Örneğin $ui = \frac{1}{2}(-1 + i + j - ij) = ju$, dolayısıyla $c_u(i) = uiu^{-1} = j$ olur. @fig:csa-rotation bu dönmeyi gösterir.
:::

::: figure fig:csa-rotation {fig=a6-csa-rotation width=0.8}
$u = \frac{1}{2}(1 + i + j + ij)$ birim kuaterniyonu saf kuaterniyonlara $v \mapsto uv\bar u$ ile etki eder. Bu, $w = \frac{1}{\sqrt 3}(i + j + ij)$ ekseni etrafında $2\pi/3$ kadar dönmedir. Yaylar, üç uç noktadan geçen çember üzerinde $i \mapsto j \mapsto ij \mapsto i$ dönüşümünü gösterir.
:::

::: check chk:csa-skolem-noether
1. $\mathbb{H}$ içinde $uiu^{-1} = j$ olan bir $u$ tersinir elemanı bulun.
2. $X \mapsto X^{\mathsf{T}}$ devrik alma dönüşümü $M_2(k)$'nin bir otomorfizması mıdır?
3. $u = j$ için $c_u$ hangi dönmedir?
:::
