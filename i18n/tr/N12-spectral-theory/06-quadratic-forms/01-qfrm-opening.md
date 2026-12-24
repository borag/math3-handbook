---
title: "Köşesi olan bir davul"
source: content/N12-spectral-theory/06-quadratic-forms/01-qfrm-opening.md
source_hash: "f46aeee4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$U = (-1, 1)^2 \setminus ([0, 1] \times [-1, 0])$, üç birim kareden oluşan L biçimli bölge olsun. Orijinin yakınında bu bölge $0 < \theta < 3\pi/2$ dilimidir. $w(r, \theta) = r^{2/3} \sin(2\theta/3)$ fonksiyonu $z^{2/3}$'ün sanal kısmıdır, dolayısıyla dilimde harmoniktir ve dilimin iki kenarında $0$'dır. $\chi$ pürüzsüz, $|x| \le 1/4$ için $1$ ve $|x| \ge 1/2$ için $0$ olsun ve $v = \chi w$ olsun. O zaman $U$'nun sınırında $v = 0$'dır ve $\Delta v = w \Delta \chi + 2 \nabla \chi \cdot \nabla w$, orijinin yakınında $0$ olduğundan sınırlıdır.

Ama $v$, $H^2(U)$'da değildir. $f(z) = z^{2/3}$ ile $|\nabla w| = |f'(z)| = \frac{2}{3} r^{-1/3}$'tür ve $w = \operatorname{Im} f$'nin ikinci türevleri $\pm \operatorname{Re} f''$ ve $\pm \operatorname{Im} f''$'dür, dolayısıyla karelerinin toplamı $2 |f''|^2 = \frac{8}{81} r^{-8/3}$'tür. $r \, dr \, d\theta$ alan elemanında şunlar geçerlidir:
$$ r |\nabla w|^2 = \tfrac{4}{9} r^{1/3} , \qquad r \sum_{j, k} |\partial_j \partial_k w|^2 = \tfrac{8}{81} r^{-5/3} . $$
Birincisi $r = 0$ yakınında integrallenebilirdir, ikincisi değildir (@fig:qfrm-corner).

::: figure fig:qfrm-corner {fig=n12-qfrm-corner width=0.95}
(a) $0 < \theta < 3\pi/2$ diliminde $w = r^{2/3} \sin(2\theta/3)$'ün düzey eğrileri. (b) $r |\nabla w|^2 = \frac49 r^{1/3}$ ve $r |D^2 w|^2 = \frac{8}{81} r^{-5/3}$ yoğunlukları $r$'ye karşı, logaritmik eksenlerde.
:::

Demek ki $U$ üzerindeki Dirichlet tanım kümesi $H^2(U)$'nun içinde değildir. Ama enerji önceden bilinir ve birinci özdeğer, birim vektörlerin enerjilerinin en küçüğü olmalıdır:
$$ \lambda_1 = \min \Big\{ \int_U |\nabla u|^2 : \int_U |u|^2 = 1 \Big\} . $$
L biçimli bölge için bu, @fig:qfrm-opening içindeki fonksiyonda, yaklaşık $9.6397238440$'tır [@foxhenricimoler1967]. Bir enerji nasıl öz-eşlenik bir operatör tanımlar?
