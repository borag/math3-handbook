---
title: "Burnside teoremi"
source: content/A8-representations-of-finite-groups/07-burnside-paqb/05-bpq-milestone.md
source_hash: "97db5b65"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A3, Burnside teoremini @thm:solv-burnside olarak ifade etti ve ispatını bu kitaba bıraktı. Bu kısım ispatı verir. Bir adım daha, sınıf lemmasını basitlik için bir teste dönüştürür: büyüklüğü bir asalın $1$'den büyük bir kuvveti olan bir sınıf, grubun basit olmasını olanaksız kılar. Sonra tümevarım ve A3'ten iki Sylow olgusu ispatı bitirir.

## Büyüklüğü asal kuvvet olan sınıflar

::: theorem thm:bpq-prime-power-class (Büyüklüğü asal kuvvet olan sınıflar) {lean="none: Mathlib does not have Burnside's theorem on groups of order p^a q^b, and its proof rests on Burnside's class lemma, which is left to a later pass"}
$p$ bir asal ve $k \ge 1$ olsun. Sonlu bir $G$ grubunun $p^k$ elemanlı bir sınıfı varsa $G$ basit değildir.
:::

::: proof
$G$'nin basit olduğunu varsayın ve $g$, $|C| = p^k$ olan $C$ sınıfında olsun. $|C| > 1$ olduğundan $g \notin Z(G)$ ve $g \ne 1$'dir. Demek ki $G$ değişmeli değildir ve $Z(G)$ normal alt grubu $G$ değildir. $G$ basit olduğundan $Z(G) = 1$ olur.

$\chi \ne 1$ olan bir $\chi \in \operatorname{Irr}(G)$ alın ve $\rho$, karakteri $\chi$ olan bir temsil olsun. Çekirdeği bir normal alt gruptur (@prop:ctab-kernel). Çekirdek $G$ değildir, çünkü $\chi$ indirgenemezdir ve aşikâr değildir. Demek ki $\ker\chi = 1$'dir ve $\rho$ birebirdir.

Şimdi ayrıca $p \nmid \chi(1)$ olsun. O zaman $\gcd(|C|, \chi(1)) = 1$'dir, dolayısıyla @thm:bpq-class-lemma gereğince $\chi(g) = 0$ ya da $|\chi(g)| = \chi(1)$ olur. İkinci durumda @prop:chor-basic önermesinin 4. maddesi gereğince $\rho(g) = cI$'dır. O zaman $\rho(g)$ her $\rho(h)$ ile değişmelidir ve $\rho$ birebir olduğundan $g$ her $h$ ile değişmelidir. Bu, $g \in Z(G) = 1$ verir; bu ise yanlıştır. Demek ki $p \nmid \chi(1)$ olan her $\chi \ne 1$ için $\chi(g) = 0$ olur.

@thm:ctab-column-orthogonality gereğince $1$'in ve $g$'nin sütunları ortogonaldir ve aşikâr karakter $1$ terimini verir. Demek ki
$$ 0 = \sum_{\chi \in \operatorname{Irr}(G)} \chi(1)\chi(g) = 1 + \sum_{\chi \ne 1,\ p \mid \chi(1)} \chi(1)\chi(g) . $$
$p$'ye bölün. O zaman $-1/p$, $\chi(1)/p$ bir tam sayı olmak üzere $(\chi(1)/p)\,\chi(g)$ çarpımlarının bir toplamıdır. Bu, @prop:bpq-character-values ve @thm:bpq-ring gereğince bir cebirsel tam sayıdır. Ama $-1/p$ rasyoneldir ve bir tam sayı değildir; bu, @prop:bpq-rational ile çelişir.
:::

$A_5$ grubu basittir ve teoremin gerektirdiği gibi $15, 20, 12, 12$ sınıf büyüklüklerinin hiçbiri asal kuvvet değildir. $A_4$ grubunun sınıf büyüklükleri $1, 3, 4, 4$'tür ve büyüklüğü $3$ olan sınıf $1$ ile birlikte $V_4$ normal alt grubunu oluşturur.

İspat, normal alt grubun nereden geldiğini de gösterir. $G = S_4$ ve $g = (1\ 2)(3\ 4)$ alın; bunun sınıfında $3$ eleman vardır, dolayısıyla $p = 3$'tür. $3 \nmid \chi(1)$ olan $\chi \ne 1$ karakterleri $\operatorname{sgn}$ ve $\chi_2$'dir. İkisi de $g$'de $\chi(1)$ değerini alır, dolayısıyla $g$ iki temsilde de birim dönüşüm olarak etki eder. Demek ki $g$ çekirdeklerdedir: $\ker \operatorname{sgn} = A_4$ ve $\ker \chi_2 = V_4$. Bunlar $1$'den farklı has normal alt gruplardır. İspattaki sütun bağıntısı şöyledir:
$$ 1 \cdot 1 + 1 \cdot 1 + 2 \cdot 2 + 3 \cdot (-1) + 3 \cdot (-1) = 0 . $$
Burada derecesi $3$ olan iki karakter $-6$, yani $3$'ün bir katını, öteki üçü $6$ verir. Basit bir grupta $3 \nmid \chi(1)$ olan karakterler yalnızca aşikâr karakterin $1$ terimini verir ve $1$, $3$'ün bir katı değildir.

## Teorem

::: theorem thm:bpq-burnside (Burnside'ın $p^a q^b$ teoremi) {lean="none: Mathlib does not have Burnside's theorem on groups of order p^a q^b, and its proof rests on Burnside's class lemma, which is left to a later pass"}
$p$ ve $q$ asal, $a, b \ge 0$ olsun. Mertebesi $p^aq^b$ olan her grup çözülebilirdir.
:::

Bölümün dönüm noktası olan bu teoreme **Burnside'ın $p^a q^b$ teoremi** (Burnside's $p^a q^b$ theorem) denir.

::: proof
$|G|$ üzerinde tümevarım kullanıyoruz. Mertebesi $1$ olan bir grup çözülebilirdir. $|G| = p^aq^b > 1$ olsun ve teorem bu biçimdeki daha küçük bütün mertebeler için geçerli olsun. $G$ değişmeli ise çözülebilirdir. Bu yüzden $G$ değişmeli olmasın. $1 \ne N \ne G$ olan bir $N$ normal alt grubu bulmak yeter. O zaman $N$'nin ve $G/N$'nin mertebeleri $|G|$'den küçük $p^{a'}q^{b'}$ sayılarıdır, dolayısıyla ikisi de tümevarımla çözülebilirdir. O zaman A3, @thm:solv-closure teoreminin 3. maddesi gereğince $G$ çözülebilirdir.

$a = 0$ ya da $b = 0$ ise $G$ bir $p$-grubu ya da bir $q$-grubudur. A3, @prop:act-p-group-center gereğince merkezi $1$ değildir. $G$ değişmeli olmadığından merkez $G$ de değildir. Demek ki $N = Z(G)$ iş görür.

$a, b \ge 1$ olsun. A3, @thm:syl-first gereğince $G$'nin mertebesi $q^b$ olan bir $Q$ alt grubu vardır. Merkezi $1$ değildir, bu yüzden $g \ne 1$ olan bir $g \in Z(Q)$ seçin. $Q$'nun her elemanı $g$ ile değişmelidir, dolayısıyla $Q \le C_G(g)$ olur. $C$, $g$'nin sınıfı olsun. A3, @prop:act-class-size gereğince $|C| = [G : C_G(g)]$'dir ve bu, $[G : Q] = p^a$'yı böler.

$|C| = 1$ ise $g \in Z(G)$ olur. Demek ki $Z(G) \ne 1$'dir ve $N = Z(G)$ önceki gibi iş görür. $k \ge 1$ olmak üzere $|C| = p^k$ ise @thm:bpq-prime-power-class gereğince $G$ basit değildir. $G \ne 1$ olduğundan bu, $1 \ne N \ne G$ olan bir $N$ normal alt grubu verir.
:::

İspatı iki grup üzerinde çalıştıralım. Mertebesi $2^2 \cdot 3$ olan $A_4$ için $q = 3$, $Q = \langle (1\ 2\ 3) \rangle$ ve $g = (1\ 2\ 3)$ alın. O zaman $C_G(g) = Q$ ve $|C| = 12/3 = 4 = 2^2$ olur. Demek ki $A_4$ basit değildir; gerçekten $V_4$ normaldir. Mertebesi $2^3 \cdot 3$ olan $S_4$ için $q = 2$ ve bir $Q \cong D_4$ Sylow $2$-alt grubu alın. Merkezi, iki transpozisyonun, $S_4$'teki sınıfında $3$ eleman bulunan bir çarpımı tarafından üretilir. Demek ki bu adım, @thm:bpq-prime-power-class teoreminden sonraki örnekteki gibi $p = 3$'ü kullanır.

@fig:bpq-proof bölümün sonuçlarının ispatı nasıl beslediğini gösterir. Derecelerin mertebeyi böldüğünü söyleyen teorem bir yan daldır: sınıf lemması onu kullanmaz, ama aynı kısımdaki merkezî karakterleri kullanır. Yalnızca sağdaki grup teorisi A3'ten gelir.

::: figure fig:bpq-proof {fig=a8-bpq-proof width=0.95}
Bölümün, Burnside teoremine götüren sonuçları. Bir ok, bir sonuçtan onu kullanan bir sonuca gider. Resim sade kalsın diye @thm:bpq-ring ile @prop:bpq-rational sonuçlarının sonraki kullanımlarının çoğu çizilmemiştir. Soldaki kutular cebirsel tam sayılar, ortadaki kutular karakterler hakkındadır; sağdaki kutular ise A3'ün merkezler ve Sylow alt grupları hakkındaki olgularıdır.
:::

A3, @lem:solv-simple ile birlikte teorem, değişmeli olmayan bir basit grubun mertebesinin en az üç asal çarpanı olduğunu söyler. Bu, @fig:bpq-orders içindeki ifadedir. $A_5$'in $60 = 2^2 \cdot 3 \cdot 5$ mertebesinin üç asal çarpanı vardır ve A3'ün @thm:alt-a5-simple teoremi üçün yettiğini gösterir.

::: check chk:bpq-milestone
1. @thm:bpq-burnside $72$, $100$, $120$, $200$ ve $360$ mertebelerinden hangilerini kapsar?
2. $S_4$ grubunun sınıf büyüklükleri $1, 6, 3, 8, 6$'dır. Hangi sınıfların büyüklüğü $1$'den büyük bir asal kuvvettir? Bunların her biri hangi normal alt grubu üretir?
3. @thm:bpq-burnside teoreminin ispatında $g$ neden $q$ mertebeli herhangi bir eleman olarak değil de $Q$'nun merkezinden alınır?
:::
