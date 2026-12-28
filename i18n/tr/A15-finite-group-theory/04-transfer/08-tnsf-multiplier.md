---
title: Merkezî genişlemeler ve Schur çarpanı
source: content/A15-finite-group-theory/04-transfer/08-tnsf-multiplier.md
source_hash: "2138495f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathrm{SL}_2(5)$ grubunun mertebesi 120, merkezi $\{1, -1\}$'dir. Bölüm grubunun mertebesi 60'tır ve bunun $A_5$ olduğunu göreceğiz. Demek ki $\mathrm{SL}_2(5)$, $A_5$'in “üzerinde”, onun iki katı büyüklükte bir gruptur, ama $A_5 \times \mathbb{Z}/2$ direkt çarpımı değildir. $A_5$'in değişmeli bir grupla direkt çarpımları istediğimiz kadar büyük olabilir. Ama $A_5$ üzerindeki bir grubun çekirdeğinin merkezî olduğunu ve 1'den başka değişmeli bölüm grubu olmadığını varsayın. Böyle bir grup $A_5$'in üç katı, ya da yüz katı büyüklükte olabilir mi? Transfer böyle grupları sınırlar.

## Komütatör alt grubunun içindeki merkezî alt gruplar

::: definition def:tnsf-central-extension (Merkezî genişleme) {lean="none: Mathlib has group extensions as GroupExtension, without a name for central ones"}
Çekirdeği $E$'nin merkezinin içinde olan örten bir $\pi : E \to G$ homomorfizmasına bir $G$ grubunun **merkezî genişleme**si (central extension) denir.
:::

Her değişmeli $Z$ grubu için $G \times Z \to G$ izdüşümü bir merkezî genişlemedir. Bize $G$ hakkında yeni bir şey söylemez. Bir direkt çarpımda $Z$, $(G \times Z)' = G' \times 1$ komütatör alt grubuyla yalnızca 1'de kesişir. İlginç durum bunun tersidir: çekirdeğin $E'$'nin içinde olması.

::: theorem thm:tnsf-stem (Komütatör alt grubundaki merkezî alt gruplar) {lean="none: not in Mathlib"}
$E$ sonlu bir grup, $Z \le Z(E) \cap E'$ ve $P$, $E$'nin bir Sylow $p$-alt grubu olsun. O zaman $Z \cap P \le P'$ olur. Özel olarak $P$ değişmeliyse $p$, $|Z|$'yi bölmez.
:::

::: proof
$V : E \to P/P'$ transfer ve $z \in Z \cap P$ olsun. $z \in E'$ olduğundan $V(z) = P'$ olur. Öte yandan $z$, $E$'de merkezîdir. Demek ki @lem:tnsf-evaluation formülündeki her $s_j^{-1}z^{r_j}s_j$ çarpanı $z^{r_j}$'dir ve $V(z) = z^{|E : P|}P'$ olur. Böylece $z^{|E : P|} \in P'$ olur. $|E : P|$ sayısı $p$ ile aralarında asaldır, dolayısıyla $z$, $z^{|E:P|}$'nin bir kuvvetidir ve $P'$'dedir.

$Z$, $E$'de normal olduğundan $Z \cap P$ grubu $Z$'nin Sylow $p$-alt grubudur. $P' = 1$ ise bu grup aşikârdır.
:::

$E = \mathrm{SL}_2(5)$ için Sylow 2-alt grubu $Q_8$'dir ve teoremin gerektirdiği gibi $Q_8' = \{1, -1\}$ merkezi içerir.

## Mükemmel gruplar

::: definition def:tnsf-perfect (Mükemmel grup) {lean="none: Mathlib has it as Group.IsPerfect"}
Bir $G$ grubuna, $G = G'$ ise **mükemmel grup** (perfect group) denir.
:::

Değişmeli olmayan her basit grup mükemmeldir. Çözülebilir bir grup ancak aşikârsa mükemmeldir. Mükemmel bir gruptan değişmeli bir gruba bir homomorfizma aşikârdır ve bu, mükemmel gruplardan çıkan homomorfizmaları katı kılar: yalnızca merkezî elemanlar kadar farklı olan iki homomorfizma eşittir. Bu argümanı birkaç kez kullanıyoruz, bu yüzden onu yazıyoruz.

::: lemma lem:tnsf-perfect (Mükemmel gruplar üzerine iki olgu) {lean="none: two short facts, not in Mathlib in this form"}
$\pi : E \to G$ bir merkezî genişleme olsun.

1. $D$ mükemmel bir grup ve $\varphi, \psi : D \to E$, $\pi\varphi = \pi\psi$ olan homomorfizmalar olsun. O zaman $\varphi = \psi$ olur.
2. $G$ mükemmel ve $D \le E$, $\pi(D) = G$ olan bir alt grup olsun. O zaman $E' = D'$ olur ve bu grup, $\pi(E') = G$ olan mükemmel bir gruptur. $E$ mükemmelse $D = E$ olur.
:::

::: proof
*Madde 1.* Her $x \in D$ için $\chi(x) = \varphi(x)\psi(x)^{-1}$ elemanı merkezî $\ker \pi$ alt grubundadır. Demek ki $\chi(xy) = \varphi(x)\,\chi(y)\,\psi(x)^{-1} = \chi(x)\chi(y)$ olur ve $\chi$, $D$'den değişmeli bir gruba bir homomorfizmadır. $D$ mükemmel olduğundan $\chi$ aşikârdır.

*Madde 2.* $A = \ker \pi$ merkezî olmak üzere $E = DA$ olur. Bir komütatörü oluşturan iki eleman merkezî elemanlarla çarpılırsa komütatör değişmez, dolayısıyla $E' = D'$ olur. Bu, $\pi(D) = G$ olan her $D$ alt grubu için geçerlidir. Şimdi $\pi(E') = G' = G$'dir, dolayısıyla $D = E'$ alabilir ve $E' = E''$ elde ederiz. Demek ki $E'$ mükemmeldir. $E = E'$ ise $E = D' \le D$ olur.
:::

## Evrensel genişleme

::: definition def:tnsf-universal (Evrensel merkezî genişleme ve Schur çarpanı) {lean="none: not in Mathlib"}
$G$'nin bir **evrensel merkezî genişleme**si (universal central extension), her $\varepsilon : E \to G$ merkezî genişlemesi için $\varepsilon\varphi = \pi$ olan tam olarak bir $\varphi : \hat G \to E$ homomorfizması bulunan bir $\pi : \hat G \to G$ merkezî genişlemesidir. Mükemmel bir $G$ grubu için $M(G)$ **Schur çarpanı** (Schur multiplier), $G$'nin evrensel merkezî genişlemesinin çekirdeğidir.
:::

Böyle bir tanımda her zaman olduğu gibi, $G$'nin iki evrensel merkezî genişlemesi, $G$ üzerinde, yani $G$'ye giden iki dönüşümle uyumlu olan, tam olarak bir izomorfizmayla izomorftur. Demek ki $M(G)$ izomorfizma farkıyla belirlidir. Var olduğu ise bir teoremdir.

::: theorem thm:tnsf-universal (Mükemmel bir grubun evrensel merkezî genişlemesi) {lean="none: not in Mathlib"}
$G$ mükemmel bir grup olsun ve $F$ serbest bir grup, $R$ de $F$'nin bir normal alt grubu olmak üzere $G \cong F/R$ olsun. O zaman:

1. $F'/[F, R] \to G$, $G$'nin bir evrensel merkezî genişlemesidir ve grubu mükemmeldir. Demek ki $M(G) \cong (R \cap F')/[F, R]$ olur.
2. $\varepsilon : E \to G$, $E$'si mükemmel olan bir merkezî genişleme ise $\hat G \to E$ homomorfizması örtendir ve $\ker \varepsilon$, $M(G)$'nin bir bölüm grubudur.
3. $G$ sonluysa $\hat G$ ve $M(G)$ sonludur. Bir $p$ asalı, $|M(G)|$'yi ancak $G$'nin Sylow $p$-alt grupları devirli değilse böler.
:::

::: proof
*Madde 1.* $\rho : F \to G$, çekirdeği $R$ olan verilmiş homomorfizma olsun. $E_0 = F/[F, R]$ grubu, $R/[F, R]$ çekirdeğiyle $G$ üzerine gider. Bu çekirdek $E_0$'da merkezîdir, çünkü $F$ ile $R$'nin bütün komütatörleri aşikâr olmuştur. Demek ki $E_0 \to G$ bir merkezî genişlemedir. @lem:tnsf-perfect gereğince $\hat G = E_0' = F'/[F, R]$ grubu mükemmeldir ve $G$ üzerine gider. Çekirdek $(R \cap F')/[F, R]$'dir.

$\varepsilon : E \to G$ bir merkezî genişleme olsun. $F$ serbest olduğundan her $x$ serbest üreteci için $E$'de $\rho(x)$'in üzerinde bir görüntü seçebiliriz. @thm:pres-universal gereğince bu, $\varepsilon\theta = \rho$ olan bir $\theta : F \to E$ homomorfizması verir. $\theta$, $R$'yi merkezî $\ker \varepsilon$ alt grubunun içine gönderir, dolayısıyla $\theta([F, R]) = 1$ olur. Böylece $\theta$, $G$ üzerinde bir $E_0 \to E$ homomorfizması tanımlar. Bunun $\hat G$'ye kısıtlaması, gereken $\varphi$ homomorfizmasıdır. @lem:tnsf-perfect lemmasının 1. maddesi gereğince böyle yalnızca bir tane vardır.

*Madde 2.* $D = \varphi(\hat G)$ görüntüsü $\varepsilon(D) = G$ eşitliğini sağlar. Lemmanın 2. maddesi gereğince $D = E$ olur. $\hat G$'nin bir elemanı, ancak ve ancak $E$'deki görüntüsü $1 \in G$'nin üzerindeyse $1$'in üzerindedir. Demek ki $\varphi$, $M(G)$'yi $\ker \varepsilon$ üzerine gönderir.

*Madde 3.* $M(G)$ çekirdeği merkezîdir ve $\hat G$'deki indeksi sonlu $|G|$'dir. @thm:tnsf-schur gereğince $\hat G$'nin komütatör alt grubu sonludur. Ama $\hat G$ mükemmeldir, dolayısıyla $\hat G$ sonludur. $\hat P$, $\hat G$'nin bir Sylow $p$-alt grubu olsun ve $G$'nin Sylow $p$-alt grubunun devirli olduğunu varsayın. Bu grup $\hat P/(\hat P \cap M(G))$ görüntüsüdür. Merkezî bir alt gruba göre bölüm grubunun devirli olması, $\hat P$'nin değişmeli olması demektir. Şimdi $M(G) \le \hat G'$'dir ve @thm:tnsf-stem, $p$'nin $|M(G)|$'yi bölmediğini söyler.
:::

@fig:tnsf-cover resminin sağ yanı evrensel özelliği bir diyagram olarak gösterir. $(R \cap F')/[F, R]$ formülü her $G$ grubu için anlamlıdır. Bu, $H_2(G, \mathbb{Z})$ homoloji grubu için Hopf formülüdür, @eq:grss-hopf, ve $G$ mükemmel değilse bu grup $G$'nin Schur çarpanı olarak alınır. Özel olarak grup, $F$ ve $R$'nin seçimine bağlı değildir.

::: figure fig:tnsf-cover {fig=a15-tnsf-cover width=0.95}
Sol: $\mathrm{SL}_2(5) \to A_5$ genişlemesi. $A_5$'in her elemanının üzerinde $M$ ve $-M$ olmak üzere iki matris vardır. Mertebesi 1, 2, 3 ve 5 olan birer eleman için sayılar, elemanın ve iki matrisinin mertebeleridir. Sağ: evrensel özellik. Her $E$ merkezî genişlemesi için üçgeni değişmeli kılan tam olarak bir kesikli ok vardır.
:::

## $A_5$'in çarpanı

::: proposition prop:tnsf-a5-cover (Beş nokta üzerindeki alterne grubun evrensel merkezî genişlemesi) {lean="none: not in Mathlib"}
$\mathrm{SL}_2(5)$ grubu mükemmeldir, $\mathrm{SL}_2(5)/\{1, -1\} \cong A_5$'tir ve $\mathrm{SL}_2(5) \to A_5$, $A_5$'in evrensel merkezî genişlemesidir. Demek ki $M(A_5)$'in mertebesi 2'dir.
:::

::: proof
*$\mathrm{SL}_2(5)$ mükemmeldir.* $x \in \mathbb{F}_5$ için $u(x) = \begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix}$ olsun ve $u^-(x)$ bunun devriği olsun. Bu matrisler $\mathrm{SL}_2(5)$'i üretir. Gerçekten de bunlarla soldan çarpma, bir satırın bir katını öbür satıra ekler. Birinci sütunu $(a, c)$ olan bir matris alın. $c = 0$ ise $a \ne 0$'dır ve birinci satırı ikinciye ekleriz. Bu yüzden $c \ne 0$ olsun. İkinci satırın bir katı $a = 1$ yapar, sonra birinci satırın bir katı $c = 0$ yapar. Determinant 1'dir, dolayısıyla matris şimdi bir $u(x)$'tir.

$h$, elemanları $2$ ve $2^{-1} = 3$ olan köşegen matris olsun. O zaman $hu(x)h^{-1} = u(4x)$ ve $[h, u(x)] = u(4x)\,u(x)^{-1} = u(3x)$ komütatörü elde edilir. Demek ki bütün $u(x)$'ler komütatördür. Aynı biçimde, $\mathbb{F}_5$'te $3 \cdot 3 = 4$ olduğundan $hu^-(x)h^{-1} = u^-(4x)$ ve $[h, u^-(x)] = u^-(3x)$ olur. Demek ki bütün üreteçler komütatördür ve grup mükemmeldir.

*Bölüm grubu.* @prop:syl-gl-order gereğince $\mathrm{SL}_2(5)$ grubunun mertebesi $480/4 = 120$'dir. Grup, $\mathbb{F}_5^2$'de 0'dan geçen altı doğru üzerinde etki eder. Her doğruyu kendisine gönderen bir matris bir skaler matristir ve $\mathrm{SL}_2(5)$'te bunlar $1$ ve $-1$'dir. Demek ki $\bar G = \mathrm{SL}_2(5)/\{1, -1\}$, $S_6$'nın mertebesi 60 olan bir alt grubuna izomorftur. Mükemmel bir grubun bölüm grubu olarak mükemmeldir, dolayısıyla işaret onun üzerinde aşikârdır ve $A_6$'nın içindedir. Oradaki indeksi 6'dır. $A_6$, $\bar G$'nin altı yan kümesi üzerinde etki etsin. @thm:alt-an-simple gereğince $A_6$ grubu basittir, dolayısıyla bu $A_6 \to S_6$ homomorfizması birebirdir. Görüntüsünün $S_6$'daki indeksi 2'dir, dolayısıyla normaldir ve @cor:alt-normal-sn gereğince $A_6$'dır. $\bar G$ alt grubu, $\bar G$ yan kümesinin sabitleyenidir, dolayısıyla $\bar G \cong A_5$ olur.

*Çarpanın mertebesi en çok 2'dir.* $\hat G$, $A_5$'in evrensel merkezî genişlemesi ve $M$ onun çekirdeği olsun. $A_5$'in 3 ve 5 için Sylow alt grupları devirlidir, dolayısıyla @thm:tnsf-universal gereğince $M$ bir 2-grubudur. Böylece $M$, $\hat G$'nin bir $\hat P$ Sylow 2-alt grubunun içindedir ve $\hat P/M \cong V_4$ olur. @thm:tnsf-stem gereğince $M \le \hat P'$ olur ve $V_4$ değişmeli olduğundan $M = \hat P'$ olur. Demek ki $\hat P$'deki bütün komütatörler merkezîdir. O zaman $[xx', y] = [x, y][x', y]$ olur ve ikinci yer için de benzeri geçerlidir. $x$ ve $y$, $\hat P$'yi $M$ modülünde üretsin. Bundan, $\hat P'$'yi $c = [x, y]$'nin ürettiği çıkar. Üstelik $x^2 \in M$ merkezî olduğundan $c^2 = [x^2, y] = 1$ olur. Demek ki $|M| \le 2$ olur.

*Sonuç.* @thm:tnsf-universal teoreminin 2. maddesi gereğince $A_5$ üzerinde örten bir $\hat G \to \mathrm{SL}_2(5)$ homomorfizması vardır. $|\hat G| = 60\,|M| \le 120$ olduğundan bu bir izomorfizmadır.
:::

Demek ki baştaki sorunun cevabı hayırdır: sınır, iki kat büyüklüktür. $E \to A_5$, $E$'si mükemmel olan bir merkezî genişleme ise $E$, $A_5$ ya da $\mathrm{SL}_2(5)$'tir. $E$'si mükemmel olmayan bir merkezî genişleme, @lem:tnsf-perfect gereğince bu iki gruptan birini $E'$ olarak içerir ve $E'$ ile merkezî bir alt grubun çarpımıdır.

::: check chk:tnsf-multiplier
1. $\mathrm{SL}_2(5) \times \mathbb{Z}/3$ mükemmel midir? $\hat G = \mathrm{SL}_2(5)$'ten ona giden, $A_5$ üzerindeki homomorfizmayı betimleyin.
2. $G$, mertebesi $p^2$'ye bölünmeyen sonlu bir mükemmel grup olsun. $p$, $|M(G)|$'yi bölebilir mi?
3. $\mathrm{SL}_2(5)$'in hangi elemanının mertebesi 2'dir? $A_5$'te ayrık iki transpozisyonun bir çarpımının üzerindeki elemanların mertebeleri nelerdir?
:::
