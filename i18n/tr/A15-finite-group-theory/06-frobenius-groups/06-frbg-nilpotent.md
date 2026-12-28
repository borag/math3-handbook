---
title: "Frobenius çekirdekleri nilpotenttir"
source: content/A15-finite-group-theory/06-frobenius-groups/06-frbg-nilpotent.md
source_hash: "f3da13de"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 6.5, $|H|$ çift sayı ise çekirdeğin değişmeli olduğunu gösterdi. @ex:frbg-heisenberg gereğince çekirdek, değişmeli olmayan bir $p$-grubu da olabilir. $S_3$ ya da $A_4$ gibi bir grup olabilir mi? Thompson 1959'da olamayacağını ispatladı [@thompson1959a]. Bu kısımda vektör uzayları üzerine bir lemma çözülebilir durumu ele alır, bir normal $p$-tümleyeni de geri kalanı dışlar.

## Sabit bir vektör

::: lemma lem:frbg-fixed-vector (Tümleyenin sabit bıraktığı bir vektör) {lean="none: Frobenius groups are not in Mathlib"}
$U$, çekirdeği $M$ ve tümleyeni $K$ olan bir Frobenius grubu olsun. $V$, karakteristiği $|M|$'yi bölmeyen bir $F$ cismi üzerinde bir vektör uzayı olsun ve $U$, $V$ üzerinde doğrusal olarak etki etsin. $V$'nin $K$ tarafından sabit bırakılan tek vektörü 0 ise $M$'nin her elemanı $V$'nin her vektörünü sabit bırakır.
:::

Başka bir deyişle, $M$'nin en az bir elemanı bir vektörü yerinden oynatıyorsa $K$, 0'dan farklı bir vektörü sabit bırakır. İspatın planı şudur. $M$'nin sabit bıraktığı vektörleri ayırırız. Geri kalanda ne $M$ ne de $K$'nin bir eşleniği 0'dan farklı bir vektörü sabit bırakır. Sonra $U$'nun @fig:frbg-fixed-vector içindeki bölüntüsünü kullanırız.

::: proof
$K$'nin sabit bıraktığı tek vektörün 0 olduğunu varsayın. $|M|$, $F$'de 0 olmadığından şunu tanımlayabiliriz:
$$
\varepsilon : V \to V, \qquad \varepsilon(v) = \frac{1}{|M|} \sum_{m \in M} mv .
$$
$\varepsilon(v)$ vektörünü $M$ sabit bırakır ve $M$, $v$'yi sabit bırakıyorsa $\varepsilon(v) = v$'dir. Demek ki $\varepsilon$, $M$'nin sabit bıraktığı vektörlerin $C_V(M)$ uzayı üzerine bir izdüşümdür. $M$ alt grubu $U$'da normaldir. $um = (umu^{-1})u$ olduğundan bütün $u \in U$ için $u\varepsilon(v) = \varepsilon(uv)$'dir. Demek ki $V$, $C_V(M)$ ile $W = \{v \in V : \varepsilon(v) = 0\}$'ın direkt toplamıdır ve $U$ iki alt uzayı da kendisine götürür. $M$'nin sabit bıraktığı bir $w \in W$ vektörü $w = \varepsilon(w) = 0$ koşulunu sağlar.

$W = 0$ olduğunu gösterelim. $U$ grubunun, $M$'ye ve $K$'nin eşleniklerine bir bölüntüsü vardır. @prop:frbg-descriptions gereğince $|U : K| = |M|$ eşlenik vardır, dolayısıyla bölüntüde $|M| + 1$ alt grup bulunur. $M$ grubu $W$'de 0'dan farklı hiçbir vektörü sabit bırakmaz. $uKu^{-1}$, $w \in W$'yi sabit bırakıyorsa $K$, $u^{-1}w$'yi sabit bırakır. Varsayım gereğince $u^{-1}w = 0$, dolayısıyla $w = 0$'dır. Şimdi @lem:frbg-partition-sum bütün $w \in W$ için $|M|w = 0$ verir. $|M|$, $F$'de 0 olmadığından $W = 0$ elde ederiz. Demek ki $V = C_V(M)$'dir.
:::

::: figure fig:frbg-fixed-vector {fig=a15-frbg-fixed-vector width=0.85}
$M = V_4$ ve $K = \langle (1\ 2\ 3) \rangle$ olmak üzere $U = A_4$ grubu için ispatın kullandığı bölüntü. Beş alt grup yalnızca 1'de kesişir. $uv$'yi her alt grup üzerinden toplarsak her $u \ne 1$ elemanı bir kez, $v$ vektörü ise beş kez geçer. Fazlalık $4v = |M|v$'dir.
:::

::: example ex:frbg-fixed-vector (Karakteristik üzerindeki varsayım)
$U = A_4$, $M = V_4$ ve $K = \langle (1\ 2\ 3) \rangle$ olsun.

1. $U$, $\mathbb{Q}^4$ üzerinde koordinatları permüte ederek etki etsin ve $V$, koordinatlarının toplamı 0 olan vektörlerin alt uzayı olsun. $M$'nin en az bir elemanı birim dönüşümden farklı biçimde etki eder. Lemma, $K$'nin sabit bıraktığı, 0'dan farklı bir vektör vaat eder ve $(1, 1, 1, -3)$ böyle bir vektördür.
2. Karakteristiği 2 olan bir cisim üzerinde sonuç doğru olmayabilir. $\mathbb{F}_4 = \{0, 1, \omega, \omega^2\}$ olsun ve $a \ne 0$ ile $b$, $\mathbb{F}_4$'te olmak üzere $\begin{pmatrix} a & b \\ 0 & a^{-1} \end{pmatrix}$ matrislerinin grubunu alın. Mertebesi 12'dir. $a = 1$ olan matrisler mertebesi 4 olan bir $M$ normal alt grubunu, köşegen olanlar mertebesi 3 olan bir $K$ alt grubunu oluşturur. Bu bir Frobenius grubudur. $\omega \ne 1$ ve $\omega^{-1} \ne 1$ olduğundan $K$, $\mathbb{F}_4^2$'de yalnızca 0'ı sabit bırakır. Ama $M$'nin elemanları birim dönüşüm olarak etki etmez.
:::

## Thompson teoremi

::: theorem thm:frbg-thompson (Thompson) {lean="none: not in Mathlib, and neither is the normal p-complement theorem that the proof uses"}
$G$, mertebesi asal olan sabit noktasız bir otomorfizması bulunan sonlu bir grup olsun. O zaman $G$ nilpotenttir.
:::

*İspatın planı.* Mertebesi en küçük olan bir $G$ karşı örneği alın. $\alpha$'nın üzerinde etki ettiği bütün daha küçük parçalar nilpotenttir. 1 ile $G$ arasında $\alpha$'nın kendisine götürdüğü bir normal alt grup varsa $G$ çözülebilirdir. Bu durumda @lem:frbg-fixed-vector bütün Sylow alt gruplarının normal olduğunu gösterir. Böyle bir alt grup yoksa tek sayı olan bir asal için bir $P$ Sylow alt grubu alırız. O zaman Bölüm 5'teki Thompson teoremi yine de bir normal alt grup verir. @fig:frbg-thompson adımları gösterir.

::: figure fig:frbg-thompson {fig=a15-frbg-thompson width=0.95}
İspatın adımları. Değişmez sözcüğü, $\alpha$'nın alt grubu kendisine götürdüğü anlamına gelir. İki durumda da adımlar, $G$'nin seçimiyle bir çelişkide sona erer.
:::

::: proof
$\alpha$ otomorfizma ve $r$ onun asal mertebesi olsun. $\alpha(S) = S$ ise $G$'nin bir $S$ alt grubuna değişmez diyelim. Teoremin yanlış olduğunu varsayın ve $G$, mertebesi en küçük olan bir karşı örnek olsun. Özel olarak $G \ne 1$'dir.

*Adım 1: daha küçük gruplar.* $S \ne G$ değişmez bir alt grup olsun. $\alpha$'nın $S$'ye kısıtlaması sabit noktasızdır. Mertebesi $r$'dir ya da 1'dir; ikinci durumda $S = 1$'dir. $G$'nin seçimi gereğince $S$ grubu nilpotenttir. $M \ne 1$ değişmez bir normal alt grup olsun. @prop:frbg-automorphism önermesinin 3. maddesi gereğince $\alpha$, $G/M$'nin sabit noktasız bir otomorfizmasını indükler. Demek ki $G/M$ aynı nedenle nilpotenttir. $G$'nin karakteristik bir alt grubu her zaman değişmezdir. Daha genel olarak, değişmez bir alt grubun karakteristik bir alt grubu değişmezdir.

*Adım 2: $G$ çözülebilir değildir.* $G$'nin çözülebilir olduğunu varsayın. $V$, $G$'nin 1'den farklı değişmez normal alt grupları arasında en küçük bir alt grup olsun. $V'$ komütatör alt grubu $V$'de karakteristiktir, dolayısıyla $G$'nin değişmez bir normal alt grubudur (@lem:prim-characteristic). $V$ değildir, çünkü $V$ çözülebilirdir ve $V \ne 1$'dir. Demek ki $V' = 1$'dir. $p$, $|V|$'nin bir asal böleni olsun. $v^p = 1$ olan $v \in V$ elemanları 1'den farklı karakteristik bir alt grup oluşturur, dolayısıyla bu $V$'dir. Böylece $V$ elemanter değişmeli bir $p$-grubu, yani $\mathbb{F}_p$ üzerinde bir vektör uzayıdır. Adım 1 gereğince $G/V$ bölüm grubu nilpotenttir. $G$'nin her Sylow alt grubunun normal olduğunu gösterelim.

Önce $p$ asalını ele alalım. $P$, $G$'nin bir Sylow $p$-alt grubu olsun. $V$ normal $p$-alt grubunu içerir. $P/V$ grubu, nilpotent olan $G/V$ grubunun bir Sylow alt grubudur, dolayısıyla normaldir (@thm:solv-finite-nilpotent). Demek ki $P \trianglelefteq G$'dir.

Şimdi $q \ne p$, $|G|$'nin bir asal böleni olsun. @prop:frbg-automorphism önermesinin 2. maddesi gereğince $G$'nin değişmez bir $Q$ Sylow $q$-alt grubu vardır. $\alpha$'nın $Q$'ya kısıtlamasının mertebesi $r$'dir ve bu kısıtlama sabit noktasızdır. Demek ki $U = Q \rtimes \langle \alpha \rangle$, çekirdeği $Q$ ve tümleyeni $\langle \alpha \rangle$ olan bir Frobenius grubudur. Bu, $r$'nin asal olmasını kullanır. $U$ grubu $V$ üzerinde etki eder: $x \in Q$ elemanı $v$'yi $xvx^{-1}$'e, $\alpha$ ise $v$'yi $\alpha(v)$'ye gönderir. Bu dönüşümler birbiriyle uyumludur, çünkü $\alpha(xvx^{-1}) = \alpha(x)\alpha(v)\alpha(x)^{-1}$'dir. $\mathbb{F}_p$ üzerinde doğrusaldırlar ve $p$, $|Q|$'yu bölmez. Üstelik $\langle \alpha \rangle$, $V$'nin yalnızca 1 elemanını, yani sıfır vektörünü sabit bırakır. @lem:frbg-fixed-vector gereğince $Q$, $V$ üzerinde birim dönüşüm olarak etki eder. Demek ki $Q$'nun her elemanı $V$'nin her elemanıyla değişmelidir.

Bu yüzden $QV$ grubu $Q \times V$ direkt çarpımıdır ve $Q$ onun tek Sylow $q$-alt grubudur. Demek ki $Q$, $QV$'de karakteristiktir. Ama $QV/V$, nilpotent olan $G/V$ grubunun bir Sylow $q$-alt grubudur. Demek ki $QV/V$, $G/V$'de normaldir ve $QV$, $G$'de normaldir. @lem:prim-characteristic gereğince $Q \trianglelefteq G$'dir.

$G$'nin bütün Sylow alt grupları normaldir, dolayısıyla $G$, @thm:solv-finite-nilpotent gereğince nilpotenttir. Bu, $G$'nin seçimiyle çelişir.

*Adım 3: değişmez normal alt gruplar yalnızca 1 ve $G$'dir.* $M$, $1 \ne M \ne G$ olan değişmez bir normal alt grup olsun. Adım 1 gereğince $M$ de $G/M$ de nilpotenttir, dolayısıyla çözülebilirdir. Demek ki $G$ çözülebilirdir (@thm:solv-closure); bu, Adım 2 ile çelişir.

*Adım 4: bir normal $p$-tümleyeni.* Mertebesi bir asalın kuvveti olan bir grup nilpotenttir. Demek ki $|G|$'nin en az iki asal böleni vardır ve bunlardan en az biri tek sayıdır. Ona $p$ diyelim. $P$, $G$'nin değişmez Sylow $p$-alt grubu olsun. $J(P)$ ve $Z(P)$ alt grupları $P$'de karakteristiktir (@prop:pgrp-thompson), dolayısıyla değişmezdir ve 1 değildir. Değişmez bir alt grubun normalleyeni de merkezleyeni de değişmezdir. Demek ki $N_G(J(P))$ ve $C_G(Z(P))$ değişmezdir.

$N_G(J(P)) = G$ olduğunu varsayın. O zaman $J(P)$, 1'den farklı değişmez bir normal alt gruptur, dolayısıyla Adım 3 gereğince $J(P) = G$'dir. Ama $G$ bir $p$-grubu değildir. $C_G(Z(P)) = G$ olduğunu varsayın. O zaman $Z(P)$, $G$'de normaldir ve aynı çelişkiyi elde ederiz. Demek ki iki grup da $G$'den farklıdır ve Adım 1 gereğince nilpotenttir. Nilpotent bir grubun bir normal $p$-tümleyeni vardır; bu, öteki asallara ait Sylow alt gruplarının çarpımıdır.

$p$ tek sayı olduğundan Thompson'ın normal $p$-tümleyen teoremi (@thm:fusn-thompson) uygulanır: $N_G(J(P))$ ve $C_G(Z(P))$'nin normal $p$-tümleyenleri varsa $G$'nin de vardır. $K$, $G$'nin normal $p$-tümleyeni olsun. $G$'nin, mertebesi $p$ ile aralarında asal olan bütün elemanlarından oluşur. Demek ki $K$, $G$'de karakteristiktir ve değişmez bir normal alt gruptur. $p$, $|G|$'yi böldüğünden $K \ne G$'dir. $G$ bir $p$-grubu olmadığından $K \ne 1$'dir. Bu, Adım 3 ile çelişir.
:::

Thompson'ın normal $p$-tümleyen teoremi $p = 2$ için yanlıştır. $S_4$'te $P$ Sylow 2-alt grubu, mertebesi 8 olan bir dihedral gruptur. Burada $J(P) = P$'dir ve $J(P)$'nin normalleyeni de $Z(P)$'nin merkezleyeni de $P$'ye eşittir. Bunlar 2-gruplarıdır, ama $S_4$'ün normal 2-tümleyeni yoktur. Adım 4'ün tek sayı olan bir asal seçmesinin nedeni budur.

::: corollary cor:frbg-kernel (Frobenius çekirdekleri) {lean="none: Frobenius groups are not in Mathlib"}
Bir Frobenius grubunun çekirdeği nilpotenttir.
:::

::: proof
$h$, tümleyenin mertebesi asal olan bir elemanı olsun. $H \ne 1$ olduğundan böyle bir eleman vardır. @prop:frbg-descriptions gereğince $h$ ile eşleme $N$'nin sabit noktasız bir otomorfizmasıdır. $N \ne 1$ olduğundan bunun mertebesi $h$'nin mertebesidir. Şimdi @thm:frbg-thompson teoremini kullanın.
:::

Demek ki bir çekirdek, Sylow alt gruplarının direkt çarpımıdır ve $H$ bunların her biri üzerinde sabit noktasız etki eder. O zaman $|H|$, $N$'nin her $P \ne 1$ Sylow alt grubu için $|P| - 1$'i böler. Bu, olanaklı mertebeleri $|N| - 1$ üzerindeki koşuldan çok daha fazla kısıtlar. Örneğin $|N| = 12$ olsun. O zaman $|H|$, $4 - 1$'i ve $3 - 1$'i böler ve $H = 1$'dir. Demek ki hiçbir çekirdeğin mertebesi 12 değildir.

## Mertebenin asal olması gerekli mi?

Mertebesi bileşik sayı olan otomorfizmalar için teorem yanlıştır.

::: example ex:frbg-order-75 (Mertebesi dört olan sabit noktasız bir otomorfizma)
$V = \mathbb{F}_5^2$ olsun ve $\mathbb{F}_5$ üzerinde şu matrisleri alın:
$$
c = \begin{pmatrix} 0 & 4 \\ 1 & 4 \end{pmatrix}, \qquad a = \begin{pmatrix} 0 & 2 \\ 2 & 0 \end{pmatrix}
$$
O zaman $c^3 = 1$, $a^2 = -1$ ve $aca^{-1} = c^{-1}$'dir. $G = V \rtimes \langle c \rangle$ grubunun mertebesi 75'tir. Nilpotent değildir, çünkü $c$, $V$'nin elemanlarıyla değişmeli değildir. $\alpha(v, c^k) = (av, c^{-k})$ dönüşümü $G$'nin mertebesi 4 olan bir otomorfizmasıdır. $(v, c^k)$'yi sabit bıraktığını varsayın. O zaman $c^{2k} = 1$, dolayısıyla $c^k = 1$'dir. Ayrıca $av = v$, dolayısıyla $v = a^2v = -v$'dir ve bu $v = 0$ verir. Böylece $\alpha$ sabit noktasızdır. Karesi olan $(v, c^k) \mapsto (-v, c^k)$, $c$'nin üç kuvvetini sabit bırakır. Yukarıdaki ispatta Adım 2, $q = 3$ için geçerli değildir: $\langle c \rangle \rtimes \langle \alpha \rangle$ grubu bir Frobenius grubu değildir.
:::

Peki ne doğru kalır? Mertebesi ne olursa olsun, sabit noktasız bir otomorfizması olan sonlu bir grup çözülebilirdir. Rowley bunu sonlu basit grupların sınıflandırılmasından çıkardı [@rowley1995]. Asal bir $r$ mertebesi için daha fazlası vardır. Higman, $G$'nin nilpotentlik sınıfının yalnızca $r$'ye bağlı bir sayıyla sınırlı olduğunu gösterdi [@higman1957]. Bu sınır $r = 2$ için 1, $r = 3$ için 2'dir.

::: check chk:frbg-nilpotent
1. $S_3$, $\mathbb{Q}^3$ üzerinde koordinatları permüte ederek etki etsin ve $V$, koordinatlarının toplamı 0 olan alt uzay olsun. $V$'de, $\langle (1\ 2) \rangle$ tümleyeninin sabit bıraktığı, 0'dan farklı bir vektör bulun.
2. $|N| = 45$ ve $|H| > 1$ olan bir Frobenius grubu var mıdır? $H$'nin olanaklı mertebeleri nelerdir?
3. @thm:frbg-thompson teoreminin ispatı, $\alpha$'nın mertebesinin asal olmasını nerede kullanır?
:::
