---
title: "Thompson teoremi"
source: content/A15-finite-group-theory/05-fusion/07-fusn-thompson.md
source_hash: "1d8a58eb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Frobenius teoremini kullanmak için birçok alt grubun normalleyenlerini bilmek gerekir. Thompson, tek sayı olan $p$ için iki alt grubun yettiğini buldu: $J(P)$'nin normalleyeni ve $Z(P)$'nin merkezleyeni. Burada $J(P)$, $P$'nin en büyük mertebeli değişmeli alt gruplarının ürettiği alt gruptur (@def:pgrp-thompson-subgroup). $p = 2$ için bu yanlıştır.

::: example ex:fusn-s4-fails (2 asalında $S_4$ grubu)
$G = S_4$ ve $P = D_4$ olsun. $P$'nin en büyük değişmeli alt gruplarının mertebesi 4'tür ve bunlardan üç tane vardır: $V$, $U$ ve $\langle r \rangle$. Bunlar $J(P) = P$'yi üretir ve $N_G(P) = P$'dir. $P$'nin merkezi $\langle r^2 \rangle$'dir ve $C_G(r^2) = P$'dir. Demek ki iki alt grup da 2-grubudur, dolayısıyla 2-nilpotenttir. Ama $S_4$, 2-nilpotent değildir.
:::

2'de özel olan nedir? Aşağıdaki ispat, $S_4$'e benzeyen bir gruba indirger. Orada küçük bir grup $V$ üzerinde etki eder ve birçok vektörü sabit bırakır. Tek sayı olan $p$ için bir etki hiçbir zaman bu kadar çok vektörü sabit bırakmaz. Bu sayımla başlayalım.

## Sabit vektörleri sayma

::: lemma lem:fusn-fixed-vectors (Sabit vektörler) {lean="none: not in Mathlib"}
$p \ne q$ asal olsun. $E$ bir elemanter değişmeli $q$-grubu, $A \ne 1$ de $E$ üzerinde otomorfizmalarla sadık olarak etki eden değişmeli bir $p$-grubu olsun. $E \rtimes A$ yarı direkt çarpımı değişmeli bir $V$ $p$-grubu üzerinde, $E$'nin $V$ üzerindeki etkisi sadık olacak biçimde otomorfizmalarla etki etsin. O zaman
$$
|V : C_V(A)| \ge |A| ,
$$ {#eq:fusn-count}
olur ve tek sayı olan $p$ için eşitsizlik kesindir.
:::

Plan şudur: $E$'nin, $A$'nın üzerinde indirgenemez olarak etki ettiği bir $E_1$ parçasını seçeriz. $E_1$'i merkezleyen elemanlara göre $A/A_1$ bölüm grubu o zaman mertebesi $p^k$ olan devirli bir gruptur. $A_1$'in sabit bıraktığı vektörleri $A$'nın sabit bıraktıklarıyla karşılaştırırız. $E_1$ grubu bunları özuzaylara ayırır, $A/A_1$ ise bu uzayları, uzunluğu $p^k$ olan yörüngeler halinde permüte eder. Sabit bir vektörü, $p^k$ parçasından biri belirler, dolayısıyla az sayıda vektör sabittir. Bir tümevarım $A_1$'i ele alır.

::: proof
*Adım 1. $B \le A$ ve $x \in C_E(B)$ olsun. $x$, $C_V(B)$'nin her elemanını sabit bırakıyorsa $x = 1$'dir.* $\langle x \rangle$ grubunun mertebesi 1 ya da $q$'dur, dolayısıyla $V$ üzerindeki etkisi aralarında asal bir etkidir. @cor:schz-abelian-split gereğince $V = [V, x] \times C_V(x)$'tir. Burada $[V, x]$, $v^{-1}\,{}^xv$ elemanlarının ürettiği alt gruptur. $x$, $B$ ile değişmeli olduğundan $B$ grubu $[V, x]$'i kendi içine götürür. Oradaki sabit noktaları $C_V(B) \le C_V(x)$'in içindedir ve $[V, x] \cap C_V(x) = 1$'dir. Demek ki $B$ $p$-grubunun $[V, x]$ $p$-grubu üzerinde yalnızca bir sabit noktası vardır. @prop:act-fixed-points-mod-p gereğince $[V, x]$'in mertebesi $p$ ile aralarında asaldır, dolayısıyla $[V, x] = 1$'dir. Demek ki $x$, $V$'yi sabit bırakır. $E$ sadık olarak etki ettiğinden $x = 1$'dir.

*Adım 2. $E_1$'in seçimi.* $E$'yi, $A$'nın $\mathbb{F}_q$ üzerindeki bir temsili olarak görürüz. $q$, $|A|$'yı bölmediğinden @thm:msk-maschke, indirgenemez alt temsillere bir $E = E_1 \oplus \dots \oplus E_m$ ayrışımı verir. $A$'nın etkisi sadıktır ve $A \ne 1$'dir, dolayısıyla $A$ bunların birinin, diyelim $E_1$'in, üzerinde aşikâr olmayan biçimde etki eder. $A_1 = C_A(E_1)$ olsun; demek ki $A_1 < A$'dır.

$E_1$'in $A$'dan gelen endomorfizmaları sonlu ve değişmeli bir $R$ halkası üretir. $f \in R$ ve $f \ne 0$ ise $\ker f$, $E_1$'den farklı bir alt temsildir, dolayısıyla $\ker f = 0$'dır. Demek ki $f$ bir birebir eşlemedir ve $f$'nin bir kuvveti 1'dir. Bu yüzden $R$ bir cisimdir. $A/A_1$ grubu $R^\times$ içine gömülür ve @prop:fab-field-cyclic gereğince devirlidir. Mertebesi $p^k$ olsun, $k \ge 1$.

*Adım 3. $E_1$'in üzerinde sadık olarak etki ettiği bir uzay.* $A_1$ grubunu $A$ normaller, $E_1$ merkezler. Demek ki $A$ ve $E_1$, $C_V(A_1)$'i ve ayrıca şu kümeyi kendi içine götürür:
$$
W = \{ v \in C_V(A_1) : v^p = 1 \} .
$$
Bu, $\mathbb{F}_p$ üzerinde bir vektör uzayıdır. $E_1$'in onun üzerinde sadık olarak etki ettiğini iddia ediyoruz. $x \in E_1$, $W$'yi sabit bıraksın ve $Y = C_V(A_1)$ alın. Yine $Y = [Y, x] \times C_Y(x)$'tir. $[Y, x] \ne 1$ ise bu grup mertebesi $p$ olan bir eleman içerir. Bu eleman $W$'nin içindedir, ama $x$ onu sabit bırakmaz; bu bir çelişkidir. Demek ki $x$, $Y = C_V(A_1)$'i sabit bırakır ve $B = A_1$ ile Adım 1, $x = 1$ verir.

*Adım 4. Özuzaylar.* $F$, $\mathbb{F}_p$'yi ve $1 + T + \cdots + T^{q-1}$'in bir $\zeta$ kökünü içeren bir cisim olsun (@cor:rquo-root-exists). $F$'de $q \ne 0$ olduğundan $\zeta \ne 1$'dir, dolayısıyla $\zeta$'nın mertebesi $q$'dur. $W_F = F \otimes W$ olsun. $A$'nın sabit bıraktığı vektörler, katsayıları $\mathbb{F}_p$'de olan bir doğrusal denklem sisteminin çözümleridir. Demek ki bu uzayın boyutu, $\mathbb{F}_p$ üzerindeki $W$ için ve $F$ üzerindeki $W_F$ için aynıdır. $E_1$'in elemanları birbiriyle değişmelidir ve $x^q = 1$ koşulunu sağlar. $T^q - 1$ polinomunun $F$'de $q$ farklı kökü vardır, dolayısıyla her $x \in E_1$, $W_F$ üzerinde köşegenleştirilebilirdir. @thm:inv-simultaneous-diagonal teoremindeki gibi $W_F$, şu ortak özuzayların direkt toplamıdır:
$$
W_\chi = \{ w \in W_F : xw = \chi(x)w \text{ şunların her biri için: } x \in E_1 \}, \qquad \chi : E_1 \to F^\times \text{ bir homomorfizma} .
$$
$E_1 \ne 1$ sadık olarak etki ettiğinden $W_\chi \ne 0$ olan bir $\chi \ne 1$ vardır. Bir $a \in A$ elemanı, $\chi'(x) = \chi(a^{-1}xa)$ olmak üzere $W_\chi$'yi $W_{\chi'}$'nün üzerine götürür.

$a$'nın $\chi$'yi sabit bıraktığını varsayın. O zaman $\chi$, $\{x^{-1} \cdot axa^{-1} : x \in E_1\}$ kümesi üzerinde aşikârdır. $A$ değişmeli olduğundan bu küme $E_1$'in bir alt temsilidir. $\chi \ne 1$ olduğundan $E_1$ değildir, dolayısıyla 1'dir. Bu, $a \in A_1$ demektir. Demek ki $\chi$'nin $A/A_1$ altındaki yörüngesi $p^k$ homomorfizmadan oluşur.

$X$, bu yörüngedeki $p^k$ tane $W_{\chi'}$ uzayının toplamı ve $d = \dim W_\chi \ge 1$ olsun. $A/A_1$ grubu $X$'in toplananlarını geçişli olarak permüte eder. $X$'in, $A$'nın sabit bıraktığı bir vektörünü $W_\chi$'deki bileşeni belirler. Demek ki $X$'teki sabit vektörler, boyutu en çok $d$ olan bir uzay oluşturur ve $\dim X = p^kd$'dir. Öteki özuzaylar, $X$'in, $A$'nın kendi içine götürdüğü bir tümleyenini oluşturur. Demek ki şu geçerlidir:
$$
\dim W - \dim C_W(A) \ge p^kd - d \ge p^k - 1 .
$$

*Adım 5. Sayım.* $W/C_W(A)$ grubu $C_V(A_1)/C_V(A)$ içine gömülür. Demek ki
$$
|C_V(A_1) : C_V(A)| \ge p^{\,p^k - 1} \ge p^k .
$$ {#eq:fusn-orbit-count}
olur. Burada $p^k - 1 \ge k$'dir ve eşitlik yalnızca $p^k = 2$ için geçerlidir. Tek sayı olan $p$ için eşitsizlik kesindir.

$|A|$ üzerinden tümevarımla bitirelim. $A_1 = 1$ ise $|A| = p^k$ ve $C_V(A_1) = V$'dir, dolayısıyla iddia @eq:fusn-orbit-count eşitsizliğidir. $A_1 \ne 1$ ise $E \rtimes A_1$ varsayımları sağlar ve tümevarım gereğince $|V : C_V(A_1)| \ge |A_1|$'dir. @eq:fusn-orbit-count ile çarparız ve $|V : C_V(A)| \ge |A_1|\,p^k = |A|$ elde ederiz; tek sayı olan $p$ için eşitsizlik kesindir.
:::

::: example ex:fusn-count ($p = 2$ için eşitlik)
$S_3 = \mathrm{GL}_2(2)$, $V = \mathbb{F}_2^2$ üzerinde etki etsin. Burada $E = A_3$ ve $q = 3$'tür, $A$'nın mertebesi ise 2'dir. Mertebesi 2 olan bir eleman dört vektörden ikisini sabit bırakır. Demek ki $|V : C_V(A)| = 2 = |A|$'dır ve @eq:fusn-count içinde eşitlik geçerlidir.

$p = 3$ için $E$, elemanları $\pm 1$ ve determinantı 1 olan, büyüklüğü 3 olan köşegen matrislerin grubu olsun. Mertebesi 3 olan $A$ grubu, $V = \mathbb{F}_3^3$'ün koordinatlarını döngüsel olarak permüte eder. Sabit vektörler $(t, t, t)$'dir. Demek ki $|V : C_V(A)| = 9 > 3$'tür. Bu, @eq:fusn-orbit-count eşitsizliğinin izin verdiği en küçük değerdir: $3^{3 - 1}$.
:::

## Teorem

::: theorem thm:fusn-thompson (Thompson'ın normal p-tümleyen teoremi) {lean="none: not in Mathlib"}
$p$ tek sayı olan bir asal ve $P$, sonlu bir $G$ grubunun bir Sylow $p$-alt grubu olsun. $N_G(J(P))$ ve $C_G(Z(P))$, $p$-nilpotent ise $G$, $p$-nilpotenttir.
:::

Plan şudur: mertebesi en küçük olan bir $G$ karşı örneği alırız. O zaman $P$'yi içeren bütün has alt gruplar $p$-nilpotenttir, en büyük normal $p$-alt grubu olan $Q$'ya göre bölüm grubu da öyledir. Buradan $G$'nin yapısını buluruz: bu grup, $P$ ile bir başka $K$ normal alt grubunun çarpımıdır ve $K/Q$ bir elemanter değişmeli $q$-grubudur. $P$'nin en büyük mertebeli, $Q$'nun içinde olmayan bir $A$ değişmeli alt grubu $Z(Q)$ üzerinde etki eder. $A$'nın mertebesinin en büyük olması $Z(Q)$'nun birçok elemanını sabit bıraktığını, @lem:fusn-fixed-vectors ise azını sabit bıraktığını söyler. @fig:fusn-thompson adımları gösterir.

::: figure fig:fusn-thompson {fig=a15-fusn-thompson width=1.0}
İspattaki indirgeme. Solda: $Q = O_p(G)$ ve $V = Z(Q)$ ile, en küçük karşı örneğin bir normal serisi. Sağda: $C_V(A)$'nın $V$ içindeki indeksi için iki kestirim. Tek sayı olan $p$ için birbiriyle çelişirler, $S_4$ ve $p = 2$ için uyuşurlar.
:::

::: proof
$P = 1$ için $G$ grubu kendi normal $p$-tümleyenidir. $G$, mertebesi en küçük olan bir karşı örnek olsun. O zaman $P \ne 1$'dir, dolayısıyla $J(P) \ne 1$ ve $Z(P) \ne 1$'dir. @lem:fusn-inherit lemmasını anmadan kullanacağız.

*Adım 1. $P \le H < G$ ise $H$, $p$-nilpotenttir.* $N_H(J(P))$ ve $C_H(Z(P))$ grupları $p$-nilpotent grupların alt gruplarıdır. Demek ki $H$ varsayımları sağlar ve $G$'den küçüktür.

*Adım 2. $O_p(G) \ne 1$'dir.* @thm:fusn-frobenius gereğince $N = N_G(Q_1)$, $p$-nilpotent olmayacak biçimde bir $Q_1 \ne 1$ $p$-alt grubu vardır. Böyle bütün alt gruplar arasından $Q_1$'i, $|N|$'deki $p$ kuvveti olabildiğince büyük olacak biçimde seçeriz. @lem:fusn-fully-normalized gereğince $Q_1$'in yerine, $P$'nin içinde olan ve tam normallenmiş bir eşleniğini koyabiliriz. Demek ki $S = N_P(Q_1)$, $N$'nin bir Sylow $p$-alt grubudur ve $S \ge Q_1$, 1 değildir.

$S = P$ ise $P \le N$'dir. Adım 1 gereğince $N = G$'dir, dolayısıyla $Q_1$, $G$'de normaldir ve iş biter.

$S < P$ olduğunu varsayın. O zaman $N \ne G$'dir. Normalleyenler büyür, dolayısıyla $N_P(S) > S$'dir. $J(S)$ ve $Z(S)$ grupları $S$'de karakteristiktir ve 1 değildir. Demek ki $N_P(S)$, $N_G(J(S))$'nin ve $N_G(Z(S))$'nin içindedir. Bu iki normalleyenin mertebeleri, $|N|$'dekinden büyük bir $p$ kuvvetiyle bölünür. $Q_1$'in seçimi gereğince bunlar $p$-nilpotenttir. Demek ki $N_N(J(S))$ ve $C_N(Z(S))$, $p$-nilpotenttir. $N$ grubu $G$'den küçüktür ve $S$ Sylow alt grubuyla teoremin varsayımlarını sağlar. Demek ki $N$, $p$-nilpotenttir; bu bir çelişkidir.

*Adım 3. $O_{p'}(G) = 1$'dir.* $M = O_{p'}(G)$ olsun ve $\bar G = G/M$ yazın. $P \to \bar P$ dönüşümü bir izomorfizmadır. Demek ki $J(P)$'yi $J(\bar P)$'ye, $Z(P)$'yi $Z(\bar P)$'ye gönderir.

$Y$, $N_{\bar G}(J(\bar P))$'nin ters görüntüsü olsun. $J(\bar P)$ görüntüsü $J(P)M/M$'dir. Demek ki $J(P)M$, $Y$'de normaldir ve $J(P)$ onun bir Sylow $p$-alt grubudur. Frattini argümanı $Y = M\,N_Y(J(P))$ verir. Demek ki $N_{\bar G}(J(\bar P))$, $N_G(J(P))$'nin bir alt grubunun görüntüsüdür ve $p$-nilpotenttir.

Şimdi $Y$, $C_{\bar G}(Z(\bar P))$'nin ters görüntüsü olsun. $Z(P)M$ grubu $Y$'de normaldir ve aynı biçimde $Y = M\,N_Y(Z(P))$'dir. $g \in N_Y(Z(P))$ ve $z \in Z(P)$ için $[g, z]$ komütatörü $M \cap Z(P) = 1$'in içindedir. Demek ki $N_Y(Z(P)) \le C_G(Z(P))$'dir ve $C_{\bar G}(Z(\bar P))$, $p$-nilpotenttir.

$M \ne 1$ ise $\bar G$, $G$'den küçüktür, dolayısıyla bir $L/M$ normal $p$-tümleyeni vardır. $L$'nin mertebesi $p$ ile aralarında asaldır ve $L$, $G$'nin bir normal $p$-tümleyenidir. Bu bir çelişkidir.

*Adım 4. $Q = O_p(G)$'ye göre bölüm grubu $p$-nilpotenttir ve $Q < P$'dir.* $Q = P$ ise $J(P)$, $P$ normal alt grubunda karakteristiktir. Demek ki $G = N_G(J(P))$, $p$-nilpotenttir; bu bir çelişkidir. Demek ki $Q < P$'dir.

$\bar G = G/Q$ ve $\bar P = P/Q \ne 1$ alın. $J_1$ ve $Z_1$, $J(\bar P)$'nin ve $Z(\bar P)$'nin $P$'deki ters görüntüleri olsun. Bunlar $P$'de normaldir ve $Q = O_p(G)$'den büyüktür. Demek ki $G$'de normal değildirler ve Adım 1 gereğince $G$ içindeki normalleyenleri $p$-nilpotenttir. Şimdi $N_{\bar G}(J(\bar P)) = N_G(J_1)/Q$'dur ve $C_{\bar G}(Z(\bar P))$, $N_G(Z_1)/Q$'nun bir alt grubudur. Demek ki $\bar G$ varsayımları sağlar. Adım 2 gereğince $G$'den küçüktür, dolayısıyla $p$-nilpotenttir.

$K/Q$, $G/Q$'nun normal $p$-tümleyeni olsun. O zaman $G = KP$ ve $K \cap P = Q$'dur. Ayrıca $K \ne Q$'dur, çünkü $G$ bir $p$-grubu değildir.

*Adım 5. $C_G(Q) \le Q$'dur.* $C = C_G(Q)$ olsun. $Q$ grubu $K$'nin bir Sylow $p$-alt grubudur ve $C \cap K$, $K$'de normaldir. Demek ki $Q \cap C = Z(Q)$, $C \cap K$'nin bir Sylow $p$-alt grubudur. $C \cap K$'de merkezîdir. @thm:schz-abelian gereğince bir $L$ tümleyeni vardır ve $C \cap K = Z(Q) \times L$'dir. Burada $L$, $C \cap K$'nin mertebesi $p$ ile aralarında asal olan elemanlarının kümesidir. Demek ki $L$, $C \cap K$'de karakteristik ve $G$'de normaldir. Adım 3 gereğince $L = 1$'dir. Böylece $C \cap K = Z(Q)$ bir $p$-grubudur. $C/(C \cap K)$ bölüm grubu $G/K$ $p$-grubunun içine gömülür. Demek ki $C$, $G$'nin normal bir $p$-alt grubudur ve $C \le Q$'dur.

*Adım 6. $P$, $Q < X \le K$ olan bir $X$ alt grubunu normallerse $X = K$'dir.* $PX$ çarpımı bir alt gruptur. $PX < G$ olduğunu varsayın. Adım 1 gereğince bir $L$ normal $p$-tümleyeni vardır. $L$ de $Q$ da $PX$'te normaldir ve $L \cap Q = 1$'dir. Demek ki $L \le C_G(Q) \le Q$ ve $L = 1$'dir. O zaman $PX$ bir $p$-grubudur. Ama $|X : Q|$, $p$ ile aralarında asaldır ve 1'den büyüktür; bu bir çelişkidir. Demek ki $PX = G$'dir. Dedekind özdeşliği (@lem:schz-dedekind) gereğince $K = X(P \cap K) = XQ = X$ olur.

*Adım 7. $K/Q$, bir $q \ne p$ asalı için bir elemanter değişmeli $q$-grubudur.* $P$ $p$-grubu $K/Q$ üzerinde eşlemeyle etki eder. Bu etki aralarında asal bir etkidir ve bir $p$-grubu çözülebilirdir. $q$, $|K/Q|$'nun bir asal böleni olsun. @thm:schz-coprime-action gereğince $K/Q$'nun, $P$'nin normallediği bir $X/Q$ Sylow $q$-alt grubu vardır. Adım 6 gereğince $X = K$'dir, dolayısıyla $K/Q$ bir $q$-grubudur. Onun merkezinin $x^q = 1$ olan $x$ elemanları, 1'den farklı bir karakteristik alt grup oluşturur. Yine Adım 6 gereğince bu alt grup $K/Q$'dur.

*Adım 8. $V = Z(Q)$ alın. O zaman $C_K(V) = Q$'dur.* $C_K(V)$ grubu $G$'de normaldir ve $Q$'yu içerir. Adım 6 gereğince $Q$ ya da $K$'dir. $K$ olduğunu varsayın. Adım 5 gereğince $Z(P) \le C_G(Q) \le Q$'dur, dolayısıyla $Z(P) \le V$'dir. O zaman $K$, $Z(P)$'yi merkezler, $P$ de merkezler. Demek ki $G = KP = C_G(Z(P))$, $p$-nilpotenttir; bu bir çelişkidir.

*Adım 9. $A$ alt grubu.* $\mathcal{A}(P)$'nin bütün üyelerinin $Q$'nun içinde olduğunu varsayın. O zaman $J(P) \le Q$'dur ve @prop:pgrp-thompson gereğince $J(P) = J(Q)$'dur. Demek ki $J(P)$, $Q$'da karakteristik ve $G$'de normaldir, $G = N_G(J(P))$ de $p$-nilpotenttir. Bu bir çelişkidir. Demek ki $A \not\le Q$ olan bir $A \in \mathcal{A}(P)$ seçebiliriz.

$V$ grubu $Q$'yu merkezler. Demek ki $(A \cap Q)V$, $P$'nin değişmeli bir alt grubudur ve mertebesi en çok $|A|$'dır. $A \cap V = C_V(A)$'dır: $A$ grubu değişmelidir ve $P$'nin, $A$'yı merkezleyen bir elemanı $A$'nın içindedir (@prop:pgrp-thompson). Demek ki
$$
\frac{|A \cap Q|\,|V|}{|C_V(A)|} = |(A \cap Q)V| \le |A|, \qquad \text{dolayısıyla} \qquad |V : C_V(A)| \le |A : A \cap Q| .
$$ {#eq:fusn-many-fixed}

*Adım 10. Çelişki.* $E = K/Q$ ve $\bar A = AQ/Q \cong A/(A \cap Q)$ alın. Bu, 1'den farklı değişmeli bir $p$-grubudur. $E$ üzerinde sadık olarak etki eder. Bunu görmek için $D/Q$, $P/Q$'nun $K/Q$'yu merkezleyen bütün elemanlarının grubu olsun. O zaman $K$ ve $P$, $D$'yi normaller. Demek ki $D$, $G = KP$'nin normal bir $p$-alt grubudur ve $D = Q$'dur.

$E\bar A = KA/Q$ grubu bir yarı direkt çarpımdır. $Q$, $V$'yi merkezlediğinden $V$ üzerinde eşlemeyle etki eder ve Adım 8 gereğince $E$'nin etkisi sadıktır. @lem:fusn-fixed-vectors lemmasının bütün varsayımları geçerlidir. $p$ tek sayı olduğundan $|V : C_V(A)| > |\bar A| = |A : A \cap Q|$'dur. Bu, @eq:fusn-many-fixed ile çelişir.
:::

Karşı örneğin en küçük olması Adım 1-4'te kullanılır ve sonraki adımlar bu dördünü kullanır. $p$'nin tek sayı olması yalnızca son satırlarda kullanılır. $G = S_4$ ve $p = 2$ için on adımın hepsi o noktaya kadar doğrudur.

::: corollary cor:fusn-characteristic (Karakteristik alt gruplar) {lean="none: not in Mathlib"}
$p$ tek sayı ve $P \ne 1$, $G$'nin bir Sylow $p$-alt grubu olsun. $P$'nin her $T \ne 1$ karakteristik alt grubu için $N_G(T)$, $p$-nilpotent ise $G$, $p$-nilpotenttir.
:::

::: proof
$J(P)$ ve $Z(P)$ alt grupları karakteristiktir ve 1 değildir; $C_G(Z(P)) \le N_G(Z(P))$'dir.
:::

Thompson bu türden bir ölçütü 1959'da ispatladı [@thompson1959]. İki alt gruplu kısa ispat 1964'ten kalmadır [@thompson1964] ve oradaki $J(P)$ bizimkinden biraz farklıdır. Bölüm 6'da bu teorem, belirli bir otomorfizması olan bir grubun nilpotent olduğunu gösterir.

::: check chk:fusn-thompson
1. $P$ değişmeli olsun. @thm:fusn-thompson teoreminin iki koşulu ne söyler ve Bölüm 4'ün hangi teoremini elde edersiniz?
2. $S_3$ grubu 3-nilpotent değildir. Teoremin hangi koşulu bozulur?
3. @ex:fusn-count örneğinde $A$'nın mertebesi 5 olsun ve bu grup $E$ üzerinde indirgenemez olarak etki etsin. $|V : C_V(A)|$ en az ne kadardır?
:::
