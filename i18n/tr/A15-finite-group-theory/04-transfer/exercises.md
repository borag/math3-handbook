---
title: Alıştırmalar
source: content/A15-finite-group-theory/04-transfer/exercises.md
source_hash: "76ad6fc9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:tnsf-cyclic {level=1}
$G = \langle g \rangle$, mertebesi $n$ olan devirli bir grup ve $n$'nin bir $k$ böleni için $H = \langle g^k \rangle$ olsun. $V_{G \to H}(g)$'yi tanımdan, $1, g, \dots, g^{k-1}$ temsilcileriyle hesaplayın. $V_{G \to H}$'nin görüntüsünü ve çekirdeğini bulun.
:::

::: exercise exr:tnsf-twice-odd {level=1}
$G$, $m$ tek sayı ve $m > 1$ olmak üzere mertebesi $2m$ olan bir grup olsun. $G$'nin basit olmadığını gösterin. Ayrıca mertebesi tek sayı olan elemanların bir alt grup oluşturduğunu ve mertebesi 2 olan bütün elemanların onun dışında olduğunu gösterin.
:::

::: exercise exr:tnsf-84 {level=1}
Hiçbir basit grubun mertebesinin 84 olmadığını gösterin. Sonra mertebesi 84 olan her grubun çözülebilir olduğunu gösterin.
:::

::: exercise exr:tnsf-normal-abelian {level=1}
$A$, $G$'nin sonlu indeksli, normal ve değişmeli bir alt grubu ve $t_1, \dots, t_n$ yan kümelerinin temsilcileri olsun. $a \in A$ için $V_{G \to A}(a) = \prod_i t_i^{-1}at_i$ olduğunu gösterin. $V_{G \to A}$'nın her değerinin $Z(G)$'de olduğunu gösterin. $n \ge 3$ için $D_n$'den dönmeler grubuna transferi bulun.
:::

::: exercise exr:tnsf-steps {level=2}
$K \le H \le G$ gruplar olsun ve $|G : K|$ sonlu olsun. $V_{H \to K}$ transferi $H'$ üzerinde aşikârdır, dolayısıyla bir $\bar V : H/H' \to K/K'$ homomorfizması tanımlar. $V_{G \to K} = \bar V \circ V_{G \to H}$ olduğunu gösterin.
:::

::: exercise exr:tnsf-kernel {level=2}
$G$ sonlu bir grup ve $p$ bir asal olsun. $G$'nin, mertebesi $p$ ile aralarında asal olan bütün elemanlarının ürettiği alt grup için $O^p(G)$ yazın.

1. $O^p(G)$'nin, $G$'nin, bölüm grubu bir $p$-grubu olan en küçük normal alt grubu olduğunu gösterin.
2. $P$ bir Sylow $p$-alt grubu olsun. $G \to P/P'$ transferinin çekirdeğinin $G'O^p(G)$ olduğunu gösterin.
3. $P$ değişmeliyse bu çekirdeğin $O^p(G)$ olduğunu gösterin. $G = D_4$ ve $p = 2$ için iki grubu da bulun.
:::

::: exercise exr:tnsf-pqr {level=2}
$p$, $q$ ve $r$ üç farklı asal olsun. Mertebesi $pqr$ olan her grubun çözülebilir olduğunu gösterin.
:::

::: exercise exr:tnsf-torsion-free {level=2}
Mertebesi sonlu olan tek elemanı 1 olan bir gruba burulmasız denir. $G$, sonlu indeksli merkezî bir $Z \cong \mathbb{Z}$ alt grubu olan burulmasız bir grup olsun. $G \cong \mathbb{Z}$ olduğunu gösterin.
:::

::: exercise exr:tnsf-396 {level=2}
Hiçbir basit grubun mertebesinin $396 = 4 \cdot 9 \cdot 11$ olmadığını gösterin.
:::

::: exercise exr:tnsf-420 {level=2}
Hiçbir basit grubun mertebesinin $420 = 4 \cdot 3 \cdot 5 \cdot 7$ olmadığını gösterin. İpucu: mertebesi 2 olan bir $u$ elemanının bir Sylow 7-alt grubuyla değişmeli olduğunu gösterin. $u$, Sylow 7-alt gruplarını nasıl permüte eder?
:::

::: exercise exr:tnsf-order-four {level=2}
$G$, $P$ Sylow 2-alt grubunun mertebesi 4 olan, sonlu, değişmeli olmayan bir basit grup olsun. $|N_G(P) : C_G(P)| = 3$ olduğunu gösterin. 12'nin $|G|$'yi böldüğü ve $G$'nin mertebesi 2 olan bütün elemanlarının eşlenik olduğu sonucunu çıkarın.
:::

::: exercise exr:tnsf-cyclic-numbers {level=2}
$n \ge 1$ olsun. “Mertebesi $n$ olan her grup devirlidir” ifadesinin, ancak ve ancak $n$ ile $\varphi(n)$'nin ortak asal böleni yoksa doğru olduğunu gösterin. Burada $\varphi$, Euler fonksiyonudur.
:::

::: exercise exr:tnsf-perfect-quotients {level=2}
1. Mükemmel bir grubun her bölüm grubunun mükemmel olduğunu gösterin. Mükemmel bir grubun bir normal alt grubunun mükemmel olmayabileceğini gösterin.
2. $N \trianglelefteq G$ olsun ve $N$ ile $G/N$ mükemmel olsun. $G$'nin mükemmel olduğunu gösterin.
3. 1'den farklı bir mükemmel grubun en küçük mertebesini bulun.
:::

::: exercise exr:tnsf-264 {level=3}
Hiçbir basit grubun mertebesinin $264 = 8 \cdot 3 \cdot 11$ olmadığını gösterin. İpucu: bir Sylow 11-alt grubunun normalleyenini bulun. Sonra mertebesi 2 olan bir elemanın işaretine bakın.
:::

::: exercise exr:tnsf-756 {level=3}
Hiçbir basit grubun mertebesinin $756 = 4 \cdot 27 \cdot 7$ olmadığını gösterin. İpucu: elemanları sayın. Mertebesi 7 olan 216 eleman vardır. İki Sylow 3-alt grubu bir $D \ne 1$ alt grubunda kesişiyorsa $N_G(D)$'yi inceleyin ve mertebesi 6 olan elemanlar bulun.
:::

::: exercise exr:tnsf-stem-cyclic {level=3}
$G$, Sylow alt gruplarının hepsi devirli olan sonlu bir grup ve $\pi : E \to G$, $\ker \pi \le E'$ olan bir merkezî genişleme olsun. $E$'nin sonlu olduğunu varsaymayın. $\pi$'nin bir izomorfizma olduğunu gösterin.
:::

::: exercise exr:tnsf-squarefree-count {level=4 compute=true}
1000'den küçük her karesiz mertebedeki grupların sayısını @thm:tnsf-holder ile hesaplayın.

1. 1 de sayılırsa bu mertebelerden kaç tane vardır? $f$'nin her değeri kaç kez ortaya çıkar?
2. En büyük değer nedir ve hangi mertebeler için ortaya çıkar?
3. Yalnızca 609 ve 903 mertebeleri için ortaya çıkan 3 ve 7 değerlerini, bu mertebelerin asal bölenleriyle açıklayın.
:::

::: exercise exr:tnsf-lean-transfer {level=2 lean=true}
$G$, mertebesi 6 olan değişmeli bir grup ve $H$, mertebesi 2 olan bir alt grup olsun. $G$'den $H$'ye transferin $g \mapsto g^3$ olduğunu ve mertebesi 6 olan bir elemanda aşikâr olmadığını Lean'de ispatlayın. Mathlib'de $H$'ye transfer `MonoidHom.transfer (MonoidHom.id H)` olarak yazılır. `MonoidHom.transfer_eq_pow` teoremine bakın.
:::

## Konuşalım

- *Öğretin.* 1'den 6'ya kadar olan sayıları 7 modülündeki tersinir elemanlar olarak alın ve birine her $\{s, -s\}$ çiftinden bir sayı seçtirin. Seçilen sayıları 3 ile çarpın ve eksi işaretlerini sayın. Parite neden her seçim için aynıdır?
- $G$'den $H$'ye transfer, kapsamaya ters yönde, büyük gruptan küçük gruba gider. Matematikte başka hangi dönüşümler ters yönde gider ve sonlu bir küme üzerinden bir toplam ya da çarpım alır?
- Elek 978 sayıyı eler ve 21 sayı bırakır. Yanlış kalan 16 sayının hangileri için yeni bir test bulmaya çalışırdınız, hangileri için grubun kendisine bakardınız?
- Proje: @sec:tnsf-sieve kısmının programına, @exr:tnsf-264 ve @exr:tnsf-420 alıştırmalarındaki işaret argümanını bir test olarak ekleyin. Bunun için adaylar hakkında hangi bilgi gerekir? 1000'e kadar kaç sayıyı eler?
