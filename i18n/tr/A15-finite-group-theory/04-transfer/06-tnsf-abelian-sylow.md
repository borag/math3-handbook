---
title: Değişmeli Sylow alt grupları
source: content/A15-finite-group-theory/04-transfer/06-tnsf-abelian-sylow.md
source_hash: "d613b652"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Burnside teoreminin varsayımı, $P$'nin $N = N_G(P)$ normalleyeninin merkezinde olmasıdır. Şimdi yalnızca $P$'nin değişmeli olduğunu varsayın. O zaman transfer hâlâ bir şey görür, ama $P$'nin tamamını görmez. Ne kaybolur, geriye ne kalır?

$S_3 \times \mathbb{Z}/3$'te Sylow 3-alt grubu $P = A_3 \times \mathbb{Z}/3$'tür. Mertebesi 2 olan bir eleman birinci çarpanın elemanlarını terslerine gönderir ve ikinci çarpanı sabit bırakır. Birinci çarpan komütatör alt grubunun içindedir, dolayısıyla değişmeli bir gruba giden hiçbir homomorfizma onu görmez. İkinci çarpan, grubun bir bölüm grubudur. Sonraki teorem, her değişmeli Sylow alt grubunun bu iki türün bir çarpımı olduğunu söyler.

::: theorem thm:tnsf-abelian-sylow (Değişmeli bir Sylow alt grubuna transfer) {lean="none: Mathlib has the focal subgroup theorem as Subgroup.commutator_inf_eq_focalSubgroup, not the statement with the normalizer"}
$P$, sonlu bir $G$ grubunun değişmeli bir Sylow $p$-alt grubu, $N = N_G(P)$ ve $V : G \to P$ transfer olsun. O zaman:

1. $P \cap G' = P \cap N' = P \cap \ker V$;
2. $V(G) = P \cap Z(N)$;
3. $P = (P \cap G') \times (P \cap Z(N))$.
:::

::: proof
$k = |G : P|$ olsun; bu sayı $p$ ile aralarında asaldır. $V$'yi $P$ üzerinde @lem:tnsf-evaluation ile hesaplıyoruz. Burnside'ın lemması, $G$'deki eşlemenin yerine $N$'deki bir eşlemeyi koyar.

*$P$ üzerinde transfer, $N'$ modülünde bir kuvvet dönüşümüdür.* $x \in P$ olsun. O zaman $V(x)$, $P$'deki $s_j^{-1}x^{r_j}s_j$ elemanlarının bir çarpımıdır. @lem:tnsf-burnside-fusion gereğince $s_j^{-1}x^{r_j}s_j = u_j^{-1}x^{r_j}u_j$ olan $u_j \in N$ elemanları vardır. Bu eleman $x^{r_j}$'den, $N$'nin elemanlarının bir komütatörü kadar farklıdır ve bu komütatör $P$'dedir. Demek ki
$$
V(x) \in x^k\,(P \cap N') .
$$ {#eq:tnsf-power-mod}

*Madde 1.* $P$ değişmeli olduğundan $G' \le \ker V$ olur. Demek ki $P \cap N' \le P \cap G' \le P \cap \ker V$ kapsamaları vardır. $x \in P$ ve $V(x) = 1$ olsun. @eq:tnsf-power-mod gereğince $x^k \in P \cap N'$ olur. $k$ ile $x$'in mertebesi aralarında asal olduğundan $x$ elemanı $x^k$'nin bir kuvvetidir. Demek ki $x \in P \cap N'$ olur ve üç grup eşittir.

*Görüntü $N$ ile değişmelidir.* $u \in N$ ve $g \in G$ olsun ve $t_i$, $gt_i = t_{i'}h_i$ olan temsilciler olsun. $u$ ile eşleme şunu verir:
$$
ugu^{-1} \cdot ut_iu^{-1} = ut_{i'}u^{-1} \cdot uh_iu^{-1} .
$$
$ut_iu^{-1}$ elemanları, $uPu^{-1} = P$'nin yan kümelerinin temsilcileridir. Demek ki $V(ugu^{-1}) = uV(g)u^{-1}$ olur. Ama $V$ değişmeli bir gruba bir homomorfizmadır, dolayısıyla $V(ugu^{-1}) = V(g)$ olur. Böylece $u$, $V(g)$ ile değişmelidir ve $V(G) \le P \cap Z(N)$ olur.

*Madde 2 ve 3.* $x \in P \cap Z(N)$ olsun. O zaman yukarıdaki $u_j$ elemanları $x$ ile değişmelidir ve $V(x) = x^k$ eşitliği tam olarak sağlanır. Kuvvet dönüşümü $P \cap Z(N)$ üzerinde birebir örtendir. Demek ki $V(P \cap Z(N)) = P \cap Z(N)$ olur; bu, 2. maddeyi ispatlar ve $V(P) = P \cap Z(N)$ olduğunu da verir. Bu ayrıca $P \cap Z(N)$'nin $\ker V$ ile yalnızca 1'de kesiştiğini gösterir. $V$'nin $P$ üzerindeki çekirdeği, 1. madde gereğince $P \cap G'$'dir. Demek ki $|P| = |P \cap G'|\,|P \cap Z(N)|$ olur ve değişmeli $P$ grubunun, kesişimi 1 ve mertebelerinin çarpımı bu olan iki alt grubu 3. maddeyi verir.
:::

$P \cap G'$ grubuna $P$'nin odak alt grubu denir. Bölüm 5 onu bütün Sylow alt grupları için hesaplar. Değişmeli durumda 1. madde, onun normalleyende hesaplanabileceğini söyler ve normalleyen sık sık küçük bir gruptur. @fig:tnsf-abelian, $S_3 \times \mathbb{Z}/3$ için iki çarpanı gösterir.

::: figure fig:tnsf-abelian {fig=a15-tnsf-abelian width=0.8}
Sol: $S_3 \times \mathbb{Z}/3$'ün $P$ Sylow 3-alt grubunun dokuz elemanı. Yatay eksen $P \cap G'$ odak kısmı, düşey eksen $P \cap Z(N)$ merkezî kısımdır. Mertebesi 2 olan bir eleman resmi düşey eksene göre yansıtır. Sağ: $P$'ye $V$ transferi her satırı düşey eksenin bir noktasına gönderir. Bu eksen üzerinde $x \mapsto x^2$'dir, dolayısıyla üst satır ile alt satır yer değiştirir.
:::

$P \le Z(N)$ ise $P \cap G' = 1$ olur ve yeniden @thm:tnsf-burnside teoremini buluruz. Devirli bir $P$ için iki uç durum arasında hiçbir şey yoktur.

::: corollary cor:tnsf-cyclic-either (Devirli Sylow alt grupları) {lean="none: not in Mathlib in this form"}
$G$'nin $P$ Sylow $p$-alt grubu devirli olsun. O zaman $G$'nin bir normal $p$-tümleyeni vardır ya da $P \le G'$ olur.
:::

::: proof
Devirli bir $p$-grubu, 1'den farklı iki alt grubun direkt çarpımı değildir, çünkü ikisi de mertebesi $p$ olan tek alt grubu içerirdi. Demek ki 3. madde gereğince iki çarpandan biri 1'dir. $P \cap G' = 1$ ise $P \le Z(N)$ olur ve @thm:tnsf-burnside uygulanır. $P \cap Z(N) = 1$ ise $P \le G'$ olur.
:::

::: example ex:tnsf-abelian (İki normalleyen)
$G = A_5$ ve $p = 2$ olsun. O zaman $P = V_4$ ve $N = A_4$'tür. Burada $N' = V_4$ ve $Z(N) = 1$'dir. Demek ki $P \le G'$ olur; basit bir grupta böyle olmak zorundadır.

$G$, $P \cong \mathbb{Z}/3 \times \mathbb{Z}/3$ olan bir grup olsun ve $N/C_G(P)$'nin mertebesi 2 olsun. Mertebesi 2 olan eleman $P$ üzerinde, $\mathbb{F}_3$ üzerinde $\tau^2 = 1$ olan bir $\tau$ doğrusal dönüşümü olarak etki eder. $\tau = -1$ ise $P \cap Z(N) = 1$ olur ve $G$'nin mertebesi 3 olan bir bölüm grubu yoktur. $\tau$'nun özdeğerleri 1 ve $-1$ ise $P \cap G'$ ve $P \cap Z(N)$, mertebesi 3 olan iki özuzaydır. Demek ki $G$'nin indeksi 3 olan bir normal alt grubu vardır. $G$ hakkında başka bir şey bilmemize gerek yoktur.
:::

Değişmeli olmayan bir Sylow alt grubu için 1. madde geçerli olmayabilir. $S_4$'te mertebesi 8 olan $P$ grubu kendi normalleyenidir. Demek ki $P \cap N' = P'$'nin mertebesi 2'dir. Ama $P \cap G' = P \cap A_4 = V_4$'ün mertebesi 4'tür. Bu, @ex:tnsf-s4 içinde gördüğümüz kayıptır.

::: check chk:tnsf-abelian-sylow
1. $G = S_5$ ve $p = 5$ olsun. $N$'yi, $N'$'yi ve $P$'nin iki çarpanını bulun.
2. $P$ değişmeli olsun ve $p$ tek sayı iken $N/C_G(P)$'nin mertebesi 2 olsun. Hangi elemanlar $P \cap G'$'dedir?
3. $P$, mertebesi $p^2$ olan devirli bir grup olsun. $P \cap G'$'nin mertebesi $p$ olabilir mi?
:::
