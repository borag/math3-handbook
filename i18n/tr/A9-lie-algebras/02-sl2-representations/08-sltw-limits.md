---
title: "Teorinin durduğu yer"
source: content/A9-lie-algebras/02-sl2-representations/08-sltw-limits.md
source_hash: "a09ba97a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İspatlar üç olgu kullandı: $\dim V$ sonludur, $h$'nin bir özvektörü vardır ve hiçbir $k \ge 1$ tam sayısı cisimde $0$ değildir.

## Karakteristik 3

$K$, karakteristiği $3$ olan bir cisim olsun. @eq:sltw-operators operatörleri $K$ üzerinde de anlamlıdır ve derecesi $3$ olan polinomları $\mathfrak{sl}_2(K)$ üzerinde bir modül yapar. @eq:sltw-on-monomials formülleri, tam sayılar $K$ içinde okunmak üzere, geçerlidir. Merdivendeki katsayıların ikisi şimdi $0$'dır:
$$ f(x^3) = 3x^2y = 0, \qquad e(y^3) = 3xy^2 = 0 . $$
Ayrıca $e(x^3) = 0$, $f(y^3) = 0$ ve $h(x^3) = 3x^3 = 0$, $h(y^3) = -3y^3 = 0$'dır. Demek ki üçü de $T = \langle x^3, y^3 \rangle$ germesini sıfırlar ve $T$, boyutu $2$ olan bir alt modüldür (@fig:sltw-char-three). Kübik polinomların modülü indirgenemez değildir.

::: figure fig:sltw-char-three {fig=a9-sltw-char-three width=0.95}
Karakteristiği $3$ olan bir cisim üzerinde derecesi $3$ olan polinomlar. Önceden $3$ olan katsayılar $0$'dır, dolayısıyla $x^3$'ten ya da $y^3$'ten hiçbir ok çıkmaz. Gölgeli tek terimliler $T$ alt modülünü gerer.
:::

$T$'nin içine giden oklar kalır: $e(x^2y) = x^3$ ve $f(xy^2) = y^3$. $T$'ye göre bölüm modülünde $x^2y$ ve $xy^2$'nin sınıflarının $h$ için özdeğerleri $1$ ve $-1$'dir ve $f(x^2y) = 2xy^2$ ve $e(xy^2) = 2x^2y$'dir. Bu katsayılar $K$'de $0$ değildir. Bölüm modülü $K^2$ doğal modülüdür: $x^2y$'yi $\mathbf{e}_1$'e, $xy^2$'yi $2\mathbf{e}_2$'ye gönderin ve $K$'de $2 \cdot 2 = 1$ olduğunu kullanın. Demek ki kübik polinomların, bölüm modülleri $T$ ve $K^2$ olan bir zinciri vardır. @exr:sltw-char-three, $T$'nin tümleyeni olmadığını gösterir, dolayısıyla modül yarı basit değildir.

İki ispat burada durur. @prop:sltw-primitive-exists önermesinin ispatında $\lambda, \lambda + 2, \lambda + 4, \lambda + 6 = \lambda$ sayıları yinelenir. @thm:sltw-classification teoreminin ispatında $v_i = f^iv_0/i!$ vektörünün $i \ge 3$ için anlamı yoktur. Go fonksiyonu `Generated`, $\mathbb{F}_p$ üzerinde bir polinomun ürettiği alt modülü bulur. $\mathbb{F}_3$ üzerinde $x^3$ boyut $1$, $x^2y$ boyut $4$ üretir; $\mathbb{F}_5$ üzerinde ise $x^3$ polinomu $4$ boyutun hepsini üretir.

## Sonsuz boyut

Yeniden $\mathbb{C}$ üzerinde, @eq:sltw-action formülleri her $\lambda \in \mathbb{C}$ için anlamlıdır ve vektörlerin bir yerde durması gerekmez.

::: proposition prop:sltw-infinite (Sonsuz boyutlu indirgenemez modüller) {lean="none: a construction of modules of infinite dimension in an explicit basis; Mathlib has no such modules"}
$\lambda \in \mathbb{C}$ ve $M$, tabanı $v_0, v_1, v_2, \dots$ olan karmaşık vektör uzayı olsun. $v_{-1} = 0$ koyun ve $e$, $h$, $f$, @eq:sltw-action ile etki etsin. O zaman $M$, $\mathfrak{sl}_2$ üzerinde bir modüldür. $\lambda$ bir $\ge 0$ tam sayısı değilse $M$ indirgenemezdir.
:::

::: proof
Parantezleri $v_i$ üzerinde kontrol ederiz. Önce,
$$ (ef - fe)v_i = (i + 1)(\lambda - i)v_i - i(\lambda - i + 1)v_i = (\lambda - 2i)v_i = hv_i . $$
Bu, $i = 0$ için de geçerlidir, çünkü o zaman ikinci terim $0$'dır. $ev_i$ vektörü, $h$ için özdeğeri $2$ daha büyük olan $v_{i-1}$'in bir katıdır, dolayısıyla $(he - eh)v_i = 2ev_i$'dir. Aynı biçimde $(hf - fh)v_i = -2fv_i$'dir. Demek ki $M$ bir modüldür.

$\lambda$ bir $\ge 0$ tam sayısı olmasın ve $W \ne 0$ bir alt modül olsun. $a_N \ne 0$ olan bir $w = a_0v_0 + \dots + a_Nv_N \in W$ alın. @eq:sltw-climb içindeki gibi $e^Nw = a_N\lambda(\lambda - 1) \cdots (\lambda - N + 1)v_0$'dır. Hiçbir çarpan $0$ değildir, dolayısıyla $v_0 \in W$'dir. O zaman bütün $i$ için $f^iv_0 = i!\, v_i \in W$'dir ve $W = M$'dir.
:::

$\lambda = m$ bir $\ge 0$ tam sayısı ise zincir kopar. $ev_{m+1} = (m - m)v_m = 0$ olduğundan $v_{m+1}, v_{m+2}, \dots$ vektörleri bir alt modül gerer ve ona göre bölüm modülü $V(m)$'dir. @exr:sltw-verma bu alt modülün tümleyeni olmadığını gösterir, dolayısıyla @prop:sltw-complete-reducibility sonsuz boyutta da geçersiz olur. Bölüm 11, $M$'ye Verma modülü der.

## Karakteristiği 0 olan başka cisimler

$K$, karakteristiği $0$ olan bir cisim, örneğin $\mathbb{Q}$ ya da $\mathbb{R}$, $V \ne 0$ da $\mathfrak{sl}_2(K)$ üzerinde sonlu boyutlu bir modül olsun. Skalerleri, $K$'yi içeren cebirsel kapalı bir $\overline{K}$ cismine genişletin. Bu bölümün bütün ispatları $\mathbb{C}$'nin yerinde $\overline{K}$ için geçerlidir. Demek ki $h$'nin karakteristik polinomunun yalnızca tam sayı kökleri vardır. Bu kökler $K$ içindedir, dolayısıyla $h$'nin $V$'nin kendisinde bir özvektörü vardır ve ispatlar, Schur lemmasının yerinde @exr:sltw-c-scalar olmak üzere, $K$ üzerinde yürür. Demek ki $\mathfrak{sl}_2(\mathbb{R})$'nin indirgenemez modülleri, gerçek katsayılarla, aynı $V(m)$'lerdir.

Bu argüman, $K$ üzerindeki cebirdeki $e$, $h$, $f$ elemanlarını kullandı. Bir gerçek Lie cebirinde, $\mathbb{C}$ üzerinde $\mathfrak{sl}_2$ olsa bile, bu elemanlar bulunmayabilir. @prop:lalg-so4 gereğince $\mathfrak{so}_3(\mathbb{C}) \cong \mathfrak{sl}_2(\mathbb{C})$'dir. $\mathfrak{so}_3(\mathbb{R})$ gerçek cebirinde @prop:lalg-so3-cross gereğince, $u = \hat{\mathbf{u}}$ için $\operatorname{ad} u$, $\mathbb{R}^3$'ün $w \mapsto \mathbf{u} \times w$ dönüşümüdür. $\mu$ gerçek ve $w \ne 0$ olmak üzere $\mathbf{u} \times w = \mu w$ ise
$$ \mu\, (w \cdot w) = (\mathbf{u} \times w) \cdot w = 0 , $$
dolayısıyla $\mu = 0$'dır. Hiçbir $\operatorname{ad} u$'nun $0$'dan farklı bir gerçek özdeğeri yoktur. $\mathbb{R}$ üzerinde aynı @eq:sltw-triple kurallarıyla tanımlanan bir $(x, t, y)$ sl2-üçlüsünde $\operatorname{ad} t$ dönüşümünün $2$ özdeğeri vardır. Demek ki $\mathfrak{so}_3(\mathbb{R})$ hiçbir sl2-üçlüsü içermez ve gerçek özvektörlerden oluşan bir merdiven yoktur. $\mathbb{R}^3$ adjoint modülü indirgenemezdir: içinde bir $w \ne 0$ olan bir alt modül, $w$'yi ve $w^\perp$ düzlemini dolduran bütün $\mathbf{u} \times w$'leri içerir, dolayısıyla $\mathbb{R}^3$'tür. Yalnızca $\mathbb{C}$ üzerinde $V(2)$ olur.

::: check chk:sltw-limits
1. Karakteristik $5$'te, derecesi $5$ olan polinomların merdivenindeki hangi katsayılar $0$'dır?
2. @prop:sltw-infinite önermesindeki $M$ modülü $\lambda = -2$ için indirgenemez midir? Onun üzerinde $c$ hangi skalerdir?
3. $\mathfrak{so}_3(\mathbb{C})$'nin $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{R}^3$ modülünde, @prop:lalg-so4 içindeki gibi $e' = L_1 + iL_2$ ve $h' = 2iL_3$ ile, bir ilkel vektör bulun.
:::
