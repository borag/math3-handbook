---
title: CAT(0) grupları
source: content/G17-geometric-group-theory/09-cat-zero-spaces/08-catz-groups.md
source_hash: "b04d6c2f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:catz-group (CAT(0) grubu)
Bir $G$ grubu bir CAT(0) uzayı üzerinde geometrik olarak etki ediyorsa $G$'ye **CAT(0) grubu** (CAT(0) group) denir.
:::

@lem:catz-proper ve @thm:qiso-svarc-milnor gereğince böyle bir grup sonlu üreteçlidir. Sonlu alt gruplarının yalnızca sonlu sayıda eşlenik sınıfı vardır (@cor:catz-finite-subgroups) ve bir $\mathbb{Z}^n$ alt grubu için uzay bir $E^n$ düzlüğü içerir (@cor:catz-flat-planes). $G$ grubu $X$ üzerinde, $H$ grubu da $Y$ üzerinde geometrik olarak etki ediyorsa, $G \times H$ grubu $X \times Y$ üzerinde geometrik olarak etki eder. Buna göre $G \times H$ de bir CAT(0) grubudur ve $G$'nin sonlu indeksli her alt grubu da öyledir.

Bu özellik bir kuazi izometri değişmezi değildir. Cinsi $g \geq 2$ olan kapalı bir yüzeyin birim teğet demetinin temel grubu, bir CAT(0) grubu olan $\pi_1(M_g) \times \mathbb{Z}$ ile kuazi izometriktir. Ama kendisi bir CAT(0) grubu değildir [@bridsonhaefliger1999, Kısım III.$\Gamma$.4]. Her hiperbolik grup bir CAT(0) grubu mudur? Bu soru uzun süredir çözülmemiş durumdadır. OpenAI'ın Eylül 2026 tarihli bir ön baskısı cevabın hayır olduğunu iddia ediyor [@openai2026f]. Bu ön baskı hakem denetiminden geçmemiştir ve ispatı biz de kontrol etmedik.

## Engeller

::: corollary cor:catz-undistorted (Sonsuz mertebeli elemanlar bozulmaz)
$G$, sonlu bir $S$ üreteç kümesi olan bir CAT(0) grubu olsun ve $g \in G$ elemanının mertebesi sonsuz olsun. O zaman öyle bir $\epsilon > 0$ vardır ki şu sağlanır:
$$ |g^n|_S \geq \epsilon |n| \qquad \text{şu değerlerin hepsi için: } n \in \mathbb{Z} . $$
:::

::: proof
$G$, $X$ CAT(0) uzayı üzerinde geometrik olarak etki etsin, $x \in X$ olsun ve $\lambda$, $d(x, sx)$ sayılarının $s \in S$ için en büyüğü olsun. $s_i \in S^{\pm1}$ olmak üzere $h = s_1 \cdots s_k$ ise, $x, s_1x, s_1s_2x, \dots, hx$ noktalarının ardışık uzaklıkları en çok $\lambda$'dır, bu yüzden $d(x, hx) \leq \lambda|h|_S$ olur. @prop:catz-axis ile $\lambda|g^n|_S \geq d(x, g^nx) \geq \ell(g^n) = |n|\,\ell(g)$ elde ederiz. Burada @prop:catz-geometric gereğince $\ell(g) > 0$'dır, dolayısıyla $\lambda > 0$ da sağlanır. $\epsilon = \frac{\ell(g)}{\lambda}$ alalım.
:::

::: proposition prop:catz-not-groups (Uymayan iki grup)
Ne $H$ Heisenberg grubu ne de $BS(1, 2)$ bir CAT(0) grubunun bir alt grubuna izomorftur.
:::

::: proof
$G$, sonlu bir $S$ üreteç kümesi olan bir CAT(0) grubu olsun.

*Heisenberg grubu.* $H \subseteq G$ olduğunu varsayalım. $C$, $H$'nin $x, y$ üreteçlerinin $G$ içindeki kelime uzunluklarının en büyüğü olsun. Merkezî $z = [x, y]$ elemanının mertebesi sonsuzdur ve $z^{n^2}$, en çok $4n$ tane $x^{\pm1}, y^{\pm1}$ çarpanının çarpımıdır (@prop:wmet-heisenberg-centre). Buna göre $|z^{n^2}|_S \leq 4Cn$ olur. @cor:catz-undistorted gereğince bu uzunluk en az $\epsilon n^2$'dir. Bu, $n > \frac{4C}{\epsilon}$ için yanlıştır.

*$BS(1, 2)$ grubu.* $a, t \in G$ elemanlarının $tat^{-1} = a^2$ bağıntısını sağladığını varsayalım. @eq:catz-conjugate ve @prop:catz-axis gereğince $\ell(a) = \ell(tat^{-1}) = \ell(a^2) = 2\ell(a)$ olur. Buna göre $\ell(a) = 0$'dır ve @prop:catz-geometric gereğince $a$'nın mertebesi sonludur. Ama $BS(1, 2)$ içinde $a$ elemanının mertebesi sonsuzdur (@prop:wmet-bs-normal).
:::

İkinci akıl yürütme, $|p| \neq |q|$ olan her $ta^pt^{-1} = a^q$ bağıntısı için işe yarar. @cor:catz-undistorted gereğince bir CAT(0) grubunun bozulmuş devirli alt grubu yoktur (@def:wmet-distortion).

Düz düzlemler, bozulma gerektirmeyen başka bir engel verir.

::: example ex:catz-gersten (Serbest grupların otomorfizmaları)
$F$, $a, b, c$ üzerinde serbest olsun. $\varphi$, $\varphi(a) = a$, $\varphi(b) = ba$ ve $\varphi(c) = ca^2$ olan otomorfizma olsun. $\Gamma = F \rtimes \mathbb{Z}$ olsun; burada $\mathbb{Z}$'nin $t$ üreteci $\varphi$ ile etki eder. $tbt^{-1} = ba$ ve $tct^{-1} = ca^2$ eşitliklerinden şunu elde ederiz:
$$ b^{-1}tb = at , \qquad c^{-1}tc = a^2t . $$
$\Gamma$'nın bir CAT(0) grubunun alt grubu olduğunu varsayalım. O zaman @thm:catz-flat-torus, $\langle a, t \rangle \cong \mathbb{Z}^2$ grubuna uygulanır. $u = \tau(t)$ ve $v = \tau(a) \neq 0$, $\mathbb{R}^2$ içindeki öteleme vektörleri olsun. $t, at, a^2t$ elemanları eşleniktir, bu yüzden $u$, $u + v$, $u + 2v$ vektörlerinin üçü de aynı uzunluktadır. Ama bir doğru ile bir çemberin en çok iki ortak noktası vardır. Demek ki $\Gamma$ bir CAT(0) grubunun alt grubu değildir.

$F$'nin elemanlarıyla yapılan eşlemeler ve $\varphi$'nin kuvvetleri, $\Gamma$'nın bir kopyasını $\operatorname{Aut}(F_3)$ içinde üretir: $k \neq 0$ olan hiçbir $\varphi^k$ kuvveti bir eşleme değildir, çünkü $a$'yı sabit bırakır ve $b$'yi $ba^k$'ye gönderir. $n \geq 3$ için $\operatorname{Aut}(F_n)$ grubu $\operatorname{Aut}(F_3)$ grubunu içerir, bu yüzden bir CAT(0) grubu değildir. Bu, Gersten'in bir teoremidir [@gersten1994].
:::

## Bir tablo

| Grup | CAT(0) grubu mu? | Gerekçe |
|---|---|---|
| sonlu gruplar | evet | bir nokta |
| $\mathbb{Z}^n$ | evet | $E^n$ |
| serbest gruplar $F_n$, $n \geq 1$ | evet | Cayley çizgesinin ağacı |
| $\pi_1(M_g)$, $g \geq 2$ | evet | $\mathbb{H}^2$ (@thm:qiso-octagon) |
| $F_2 \times F_2$ | evet | iki ağacın çarpımı (@exr:catz-two-trees) |
| örgü grubu $B_3$ | evet | bir ağaç ile bir doğrunun çarpımı (@exr:catz-braids) |
| örgü grupları $B_n$, $n \leq 7$ | evet | [@haettelkielakschwer2016; @jeong2023] |
| $H$, $BS(1, 2)$ | hayır | @prop:catz-not-groups |
| $SL(n, \mathbb{Z})$, $n \geq 3$ | hayır | $H$'yi içerir |
| $\operatorname{Aut}(F_2)$ | evet | [@piggottruanewalsh2010] |
| $\operatorname{Aut}(F_n)$, $n \geq 3$ | hayır | @ex:catz-gersten |
| cinsi $g \geq 3$ olan kapalı bir yüzeyin dönüşüm sınıfları grubu | hayır | [@kapovichleeb1996; @bridsonhaefliger1999, Teorem II.7.26] |

::: check chk:catz-groups
1. $G$ bir CAT(0) grubu ve $g \in G$ sonsuz mertebeli bir eleman olsun. $g$, $g^{-1}$ ile eşlenik olabilir mi? $g^3$ ile eşlenik olabilir mi?
2. @ex:catz-gersten içindeki $\Gamma$ grubu neden hiperbolik değildir?
:::
