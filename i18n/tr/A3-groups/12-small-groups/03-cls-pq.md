---
title: 2p ve pq mertebeleri
source: content/A3-groups/12-small-groups/03-cls-pq.md
source_hash: "fc7c3801"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mertebesi 6 olan bir $G$ grubu alın. Cauchy teoremine göre bu grubun mertebesi 3 olan bir $r$ elemanı ve mertebesi 2 olan bir $s$ elemanı vardır. $\langle r \rangle$ alt grubunun indeksi 2'dir, bu yüzden normaldir ve $s r s^{-1}$, $r$ ya da $r^2$'dir. $s r s^{-1} = r$ ise $r$ ile $s$ değişmelidir ve $rs$'nin mertebesi 6 olur, yani $G$ devirlidir. $s r s^{-1} = r^2 = r^{-1}$ ise $r$ ile $s$, bir üçgenin simetrileri olan $D_3$'ün bağıntılarını sağlar. Demek ki mertebesi 6 olan iki grup vardır. Bu kısım aynı işi her $2p$ mertebesi için, sonra da iki asalın her $pq$ çarpımı için yapar.

## 2p mertebeleri

::: proposition prop:cls-2p (2p mertebeli gruplar)
$p$ tek sayı olan bir asal olsun. Mertebesi $2p$ olan her grup, $\mathbb{Z}/2p$ ve dihedral grup $D_p$ gruplarından tek biriyle izomorftur.
:::

::: proof
$|G| = 2p$ olsun. @thm:act-cauchy gereğince $G$'nin mertebesi $p$ olan bir $r$ elemanı ve mertebesi 2 olan bir $s$ elemanı vardır. $N = \langle r \rangle$ olsun. $N$'nin indeksi 2'dir, bu yüzden normaldir (@prop:hom-index-two). $N$'nin $e$ dışındaki elemanlarının mertebesi $p$ olduğundan $s \notin N$'dir. Böylece $G = N \cup N s$ olur ve her eleman $0 \leq i < p$ için $r^i$ ya da $r^i s$ biçimindedir.

$N$ normal olduğundan bir $k$ için $s r s^{-1} = r^k$ olur. $s$ ile iki kez eşleme, $s^2 = e$ ile eşlemedir. Bu yüzden $r = s^2 r s^{-2} = r^{k^2}$ olur ve $p$, $k^2 - 1 = (k - 1)(k + 1)$ ifadesini böler. $p$ asal olduğundan $k \equiv 1$ ya da $k \equiv -1 \pmod p$ olur.

$k \equiv 1$ ise $s r = r s$ olur, yani $G$ değişmelidir. $rs$ elemanı için $(rs)^j = r^j s^j$ olur ve bu yalnızca $p \mid j$ ve $2 \mid j$ olduğunda $e$ olur. Demek ki $rs$'nin mertebesi $2p$'dir ve $G \cong \mathbb{Z}/2p$ olur.

$k \equiv -1$ ise $s r s^{-1} = r^{-1}$ olur. $s^{-1} = s$ kullanarak $(sr)^2 = (s r s^{-1}) r = e$ buluruz. Böylece $r$ ile $s$, $D_p$'nin bir sunumu olan $\langle r, s \mid r^p, s^2, (sr)^2 \rangle$ sunumunun bağıntı sözcüklerini sağlar (@prop:pres-dihedral). Von Dyck teoremine (@thm:pres-dyck) göre, üreteçleri $r$ ve $s$'ye götüren, $D_p$'den $G$'ye bir homomorfizma vardır. $r$ ve $s$, $G$'yi ürettiği için bu homomorfizma örtendir. İki grubun da $2p$ elemanı olduğundan bu bir izomorfizmadır.

$\mathbb{Z}/2p$ değişmeli, $D_p$ değişmeli olmadığı için bu iki grup izomorf değildir.
:::

İspat listeden fazlasını verir. Mertebesi $2p$ olan bir grubun, $s r s^{-1} = r^k$ koşulunu sağlayan tek bir sayıyla, yani $k$ ile belirlendiğini ve $k$'nin $p$ modülünde 1'in bir karekökü olması gerektiğini gösterir. $1$ ve $-1$ karekökleri iki grubu verir. 15'e kadar olan mertebelerde bu, $6 = 2 \cdot 3$, $10 = 2 \cdot 5$ ve $14 = 2 \cdot 7$ mertebelerini kapsar. Mertebe profilleri şöyledir:

| grup | profil | grup | profil |
| --- | --- | --- | --- |
| $\mathbb{Z}/6$ | $1{:}1 \ 2{:}1 \ 3{:}2 \ 6{:}2$ | $D_3$ | $1{:}1 \ 2{:}3 \ 3{:}2$ |
| $\mathbb{Z}/10$ | $1{:}1 \ 2{:}1 \ 5{:}4 \ 10{:}4$ | $D_5$ | $1{:}1 \ 2{:}5 \ 5{:}4$ |
| $\mathbb{Z}/14$ | $1{:}1 \ 2{:}1 \ 7{:}6 \ 14{:}6$ | $D_7$ | $1{:}1 \ 2{:}7 \ 7{:}6$ |

$S_3$, değişmeli olmayan, mertebesi 6 olan bir grup olduğundan $D_3 \cong S_3$ olur.

## pq mertebeleri

Tek sayı olan iki asal için aynı fikir yarı direkt çarpımlarla işler. Asıl işi Bölüm 5 ve 7 yaptı.

::: theorem thm:cls-pq (pq mertebeli gruplar)
$p < q$ asal sayılar olsun.

1. $p \nmid q - 1$ ise mertebesi $pq$ olan her grup devirlidir.
2. $p \mid q - 1$ ise izomorfizma farkıyla mertebesi $pq$ olan tam iki grup vardır: $\mathbb{Z}/pq$ ve $\varphi_1(x) = bx$ ile $\mathbb{Z}/q \rtimes_\varphi \mathbb{Z}/p$. Burada $b$, $U(q)$ içinde mertebesi $p$ olan herhangi bir elemandır. İkincisi değişmeli değildir.
:::

::: proof
1\. madde @prop:syl-order-pq-cyclic, 2. madde @prop:sdp-order-pq ile gelir.
:::

::: lean thm:cls-pq
:::

$p = 2$ durumu @prop:cls-2p ile aynıdır, çünkü $U(q)$ içinde mertebesi 2 olan eleman $-1$'dir. 2. maddedeki $b$ elemanı $\mathbb{Z}/q$ üzerinde çarpmayla etki eder ve @fig:cls-order-pq bu etkiyi $q = 7$ için çizer. $2$ ile çarpma, $x \neq 0$ olan altı elemanı uzunluğu 3 olan iki devirde hareket ettirir, çünkü $U(7)$ içinde $2^3 = 8 = 1$ olur. Bu, mertebesi 21 olan grubu kurar. $-1$ ile çarpma $x$ ile $-x$'in yerini değiştirir, yani 7 noktanın bir yansımasıdır ve $D_7$'yi kurar.

::: figure fig:cls-order-pq {fig=a3-cls-order-pq width=0.9}
$\mathbb{Z}/7$'nin yedi elemanı üzerinde çizilen iki otomorfizma. (a) $x \mapsto 2x$, $U(7)$ içinde mertebesi 3 olan bir elemandır ve devirleri $(1\ 2\ 4)$ ile $(3\ 6\ 5)$'tir. Mertebesi 21 olan $\mathbb{Z}/7 \rtimes \mathbb{Z}/3$ grubunu verir. (b) $x \mapsto -x$ elemanının mertebesi 2'dir ve devirleri $(1\ 6)$, $(2\ 5)$ ile $(3\ 4)$'tür. $D_7$'yi verir.
:::

Bu bölümün kapsamında, tek sayı olan iki asalın çarpımı olan yalnızca bir $pq$ mertebesi vardır: $15 = 3 \cdot 5$. Burada $3 \nmid 4$ olduğundan mertebesi 15 olan her grup devirlidir ve profili $1{:}1 \ 3{:}2 \ 5{:}4 \ 15{:}8$'dir. Değişmeli olmayan bir grubun bulunduğu, tek sayı olan ilk mertebe $21 = 3 \cdot 7$'dir, çünkü $3 \mid 6$.

::: check chk:cls-pq
1. 15, 21, 33, 35, 39 ve 55 mertebelerinden hangilerinin değişmeli olmayan bir grubu vardır?
2. $D_5$ içinde $r$ mertebesi 5 olan bir dönüş, $s$ bir yansıma olsun. $s r s^{-1} = r^k$ koşulunu sağlayan $k$'yi bulun.
3. $U(11)$ içinde mertebesi 2 olan ve mertebesi 5 olan elemanları bulun.
:::
