---
title: "Odak alt grubu"
source: content/A15-finite-group-theory/05-fusion/03-fusn-focal.md
source_hash: "0f905bf4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 4.6 değişmeli bir $P$ Sylow alt grubu için $P \cap G'$ grubunu hesapladı. $G = S_4$ için yöntem başarısız oldu: $P \cap G' = V$'nin mertebesi 4'tür, $N_G(P) = P$ normalleyeni ise yalnızca mertebesi 2 olan $P'$'yi verir. Aradaki fark, $P$'nin dışından gelen füzyondur. Bu kısımda her $P$ için $P \cap G'$ grubunu füzyondan hesaplayacağız.

## Üreteçler

$y = gxg^{-1}$ ise $x^{-1}y = x^{-1}gxg^{-1} = [x^{-1}, g]$ olur. Demek ki $P$'nin kaynaşık $x, y$ elemanları için $x^{-1}y$ oranı $G$'nin bir komütatörüdür ve $P \cap G'$'nin içindedir.

::: definition def:fusn-focal (Odak alt grubu) {lean="none: Mathlib has it as Subgroup.focalSubgroup, and the tie is not made yet"}
$P$'nin $G$ içindeki **odak alt grubu** (focal subgroup) şudur:
$$
\operatorname{Foc}_G(P) = \langle x^{-1}y : x, y \in P \text{ are fused in } G \rangle .
$$ {#eq:fusn-focal}
:::

Yukarıda $\operatorname{Foc}_G(P) \le P \cap G'$ olduğunu gördük. Odak alt grubu $P'$'yi içerir. Gerçekten de $u, v \in P$ için $x = u^{-1}$ ve $y = vu^{-1}v^{-1}$ elemanları kaynaşıktır ve $x^{-1}y = uvu^{-1}v^{-1} = [u, v]$'dir.

::: example ex:fusn-focal-five (Açılıştaki beş grup)
Kısım 5.1'in gösterimiyle $P = D_4$ alın; demek ki $P' = \{1, r^2\}$'dir. $r$ ve $r^{-1}$ elemanları kaynaşıktır ve oranları $r^{-2} = r^2$'dir. Öteki üreteçler mertebesi 2 olan elemanlardan gelir.

1. $D_4$ içinde $s^{-1}r^2s = r^2$ ve $(rs)^{-1}r^3s = r^2$ oranlarını elde ederiz. Odak alt grubu, mertebesi 2 olan $\{1, r^2\}$'dir.
2. $S_4$ ve $S_5$ içinde $r^2$ elemanı $rs$ ile de kaynaşıktır ve oranları $r^{-2}rs = r^3s$'dir. Odak alt grubu, mertebesi 4 olan $V$'dir.
3. $\mathrm{GL}_3(2)$ ve $A_6$ içinde beş elemanın hepsi kaynaşıktır. $r^3s$ ve $r^{-2}s = r^2s$ oranları $P$'yi üretir. Odak alt grubu, mertebesi 8 olan $P$'dir.

@fig:fusn-focal üç durumu gösterir.
:::

::: figure fig:fusn-focal {fig=a15-fusn-focal width=0.95}
Kısım 5.1'deki beş grupta $P = D_4$'ün odak alt grubu (dolu çemberler). Her panelin altındaki sayı onun mertebesidir. $P/\operatorname{Foc}_G(P)$ bölüm grubunun mertebesi 4, 2 ya da 1'dir.
:::

## Teorem

::: theorem thm:fusn-focal (Odak alt grubu teoremi) {lean="none: Mathlib has it as Subgroup.commutator_inf_eq_focalSubgroup, and the tie is not made yet"}
$P$, sonlu bir $G$ grubunun bir Sylow $p$-alt grubu olsun. O zaman $P \cap G' = \operatorname{Foc}_G(P)$'dir.
:::

::: proof
$F = \operatorname{Foc}_G(P)$ alın. $F \le P \cap G'$ ve $P' \le F$ olduğunu biliyoruz. Demek ki $F$, $P$'de normaldir ve $P/F$ değişmelidir. $G$ üzerinde, $P/F$ üzerindeki birim dönüşüm kadar iyi bir homomorfizma gerekir. Bunu [[transfer-homomorphism|transfer]] yapar.

$W : G \to P/F$, @def:tnsf-transfer tanımındaki $G \to P/P'$ transferi ile onu izleyen $P/P' \to P/F$ izdüşümünün bileşkesi olsun. $x \in P$ olsun. @lem:tnsf-evaluation gereğince
$$
W(x) = \prod_j s_j^{-1}x^{r_j}s_j\,F, \qquad \sum_j r_j = |G : P| .
$$
olur. Hem $x^{r_j}$ hem de $s_j^{-1}x^{r_j}s_j$, $P$'nin içindedir ve bunlar kaynaşıktır. Demek ki $F$ modülünde aynı yan kümededirler. Bu yüzden
$$
W(x) = \prod_j x^{r_j}F = x^{|G : P|}F \qquad (x \in P) .
$$ {#eq:fusn-transfer-power}
olur. Şimdi $x \in P \cap G'$ olsun. $P/F$ grubu değişmelidir, dolayısıyla $W(x) = F$'dir. @eq:fusn-transfer-power eşitliğinden $x^{|G : P|} \in F$ çıkar. $xF$'nin $P/F$ içindeki mertebesi $|G : P|$'yi böler ve $p$'nin bir kuvvetidir. Ama $|G : P|$, $p$ ile aralarında asaldır. Demek ki $x \in F$'dir.
:::

## En büyük değişmeli p-bölüm grubu

::: corollary cor:fusn-abelian-quotient (Füzyondan değişmeli bölüm grupları) {lean="none: not in Mathlib in this form"}
$G$'nin değişmeli bir $p$-grubu olan en büyük bölüm grubu $P/\operatorname{Foc}_G(P)$'ye izomorftur. Özel olarak $G$'nin, ancak ve ancak $\operatorname{Foc}_G(P) \ne P$ ise indeksi $p$ olan bir normal alt grubu vardır.
:::

::: proof
$W$, son ispattaki dönüşüm olsun. @eq:fusn-transfer-power gereğince ve $|G : P|$, $p$ ile aralarında asal olduğundan $W$, $P$'yi $P/F$'nin üzerine götürür. Demek ki $P/F$, $G$'nin bir bölüm grubudur.

$N$, $G/N$ değişmeli bir $p$-grubu olacak biçimde $G$'nin bir normal alt grubu olsun. $PN/N$'nin $G/N$ içindeki indeksi $|G : P|$'yi böler ve $p$'nin bir kuvvetidir, dolayısıyla $PN = G$'dir. $G/N$ değişmeli olduğundan $F \le G' \le N$'dir. Demek ki $|G/N| = |P : P \cap N| \le |P/F|$ olur.

$M$, $W$'nin çekirdeği olsun. $G/(M \cap N)$ grubu $G/M \times G/N$ içine gömülür, dolayısıyla o da değişmeli bir $p$-grubudur. Sınır gereğince mertebesi en çok $|P/F| = |G/M|$'dir. Demek ki $M \cap N = M$ ve $M \le N$'dir. Böylece $G/M \cong P/F$ en büyük bölüm grubudur.

$P \ne F$ ise değişmeli $G/M$ $p$-grubunun indeksi $p$ olan bir alt grubu vardır ve bunun $G$'deki ters görüntüsü normaldir ve indeksi $p$'dir. $P = F$ ise mertebesi $p$ olan hiçbir bölüm grubu yoktur.
:::

Beş grup için en büyük değişmeli 2-bölüm gruplarının mertebeleri 4, 2, 2, 1 ve 1'dir. $S_4$ ve $S_5$ için mertebesi 2 olan bölüm grubunu işaret verir.

Bir alt grup füzyonu denetliyorsa @eq:fusn-focal içindeki üreteçleri aynıdır. Bu, Grün'ün ikinci bir teoremini verir.

::: corollary cor:fusn-controlled-focal (Füzyonun denetimi ve komütatör alt grubu) {lean="none: not in Mathlib"}
$H$, $P$'de füzyonu denetliyorsa $P \cap G' = P \cap H'$'dir. Özel olarak:

1. $P$ değişmeli ise $P \cap G' = P \cap N_G(P)'$ olur;
2. $Z(P)$, $P$'de zayıf kapalı ise $P \cap G' = P \cap N_G(Z(P))'$ olur.
:::

::: proof
$P$ grubu $H$'nin bir Sylow $p$-alt grubudur. $P$'nin iki elemanı ancak ve ancak $H$ içinde kaynaşık ise $G$ içinde kaynaşıktır. Demek ki $\operatorname{Foc}_G(P) = \operatorname{Foc}_H(P)$'dir ve iddiayı, $G$ ve $H$ için @thm:fusn-focal verir. İki durum @thm:fusn-abelian ve @thm:fusn-grun teoremleridir.
:::

Madde 1, @thm:tnsf-abelian-sylow teoreminin bir parçasıdır. O teoremin geri kalanı, yani $P = (P \cap G') \times (P \cap Z(N))$ ayrışımı, bütün $P$'ler için geçerli değildir. $S_4$ içinde $N = P$'dir ve $P \cap Z(N) = \{1, r^2\}$, $P \cap G' = V$'nin içindedir.

::: example ex:fusn-focal-quaternion (Küçük bir alt gruptan bir odak alt grubu)
@ex:fusn-quaternion örneğindeki gibi $G = \mathbb{F}_5^2 \rtimes \mathrm{SL}_2(3)$ ve $p = 2$ olsun. $H = \mathrm{SL}_2(3)$ alt grubu $P = Q_8$'de füzyonu denetler. Mertebesi 3 olan bir eleman, $P$'nin mertebesi 4 olan üç alt grubunu döngüsel olarak permüte eder. Demek ki $H'$, mertebesi 4 olan farklı iki alt grubun elemanlarını içerir ve $H' \ge Q_8$'dir. $H/Q_8$ bölüm grubunun mertebesi 3'tür, dolayısıyla $H' = Q_8$ ve $P \cap G' = P \cap H' = P$'dir. Demek ki $G$'nin indeksi 2 olan hiçbir normal alt grubu yoktur.
:::

::: check chk:fusn-focal
1. $G = A_4$ ve $p = 2$ için, sonra $G = A_4$ ve $p = 3$ için $\operatorname{Foc}_G(P)$'yi hesaplayın.
2. $G$, $G = G'$ olan sonlu bir grup olsun. $\operatorname{Foc}_G(P)$ nedir?
3. @thm:fusn-focal teoreminin ispatı, $P$'nin bir Sylow alt grubu olduğunu nerede kullanır?
:::
