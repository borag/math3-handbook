---
title: "Füzyon sistemleri"
source: content/A15-finite-group-theory/05-fusion/08-fusn-systems.md
source_hash: "4e856fa7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_4$ ve $S_5$ gruplarının $D_4$'teki füzyonu aynıdır. $\mathrm{GL}_3(2)$ ile $A_6$'nınki de aynıdır. Bu bölümün bütün teoremlerinde yalnızca $P$'nin alt grupları ve bunların arasındaki dönüşümler önemliydi. Şimdi bunları kendi başına bir nesne yapacağız. O zaman hangi dönüşüm sistemlerinin bir gruptan geldiği sorulabilir.

## Kategori

::: definition def:fusn-system (Füzyon sistemi) {lean="none: not in Mathlib"}
$P$ sonlu bir $p$-grubu olsun. $P$ üzerinde bir $\mathcal{F}$ **füzyon sistemi** (fusion system) şöyle bir kategoridir. Nesneleri $P$'nin alt gruplarıdır, $\operatorname{Hom}_{\mathcal{F}}(A, B)$ morfizmaları ise dönüşüm olarak bileştirilen birebir $A \to B$ homomorfizmalarıdır. İki koşul geçerlidir.

1. $u \in P$ ve $uAu^{-1} \le B$ ise $c_u : A \to B$, $\operatorname{Hom}_{\mathcal{F}}(A, B)$'nin içindedir.
2. $\varphi \in \operatorname{Hom}_{\mathcal{F}}(A, B)$ ise $A \to \varphi(A)$ birebir eşlemesi ve tersi $\mathcal{F}$'nin morfizmalarıdır.

İki alt grup arasında $\mathcal{F}$'de bir izomorfizma varsa bunlar *$\mathcal{F}$-eşleniktir*.
:::

$u = 1$ ile 1 gereğince bütün içermeler morfizmadır. Demek ki bir morfizma daha küçük bir alt gruba kısıtlanabilir.

$G$, Sylow $p$-alt grubu $P$ olan sonlu bir grup olsun. $\mathcal{F}_P(G)$ füzyon sisteminin $A \to B$ morfizmaları, $g \in G$ ve $gAg^{-1} \le B$ olan bütün $c_g$ dönüşümleridir. Bu, artık bileşke işlemiyle birlikte, @eq:fusn-maps içindeki topluluktur. $\operatorname{Hom}_{\mathcal{F}}(A, A)$ grubu için $\operatorname{Aut}_{\mathcal{F}}(A)$ yazarız. $\mathcal{F} = \mathcal{F}_P(G)$ için bu, $N_G(A)/C_G(A)$'ya izomorftur. $\operatorname{Aut}_P(A)$, $u \in N_P(A)$ olmak üzere $A$ üzerindeki $c_u$ dönüşümlerinin grubu olsun. @fig:fusn-category bir örnek gösterir.

::: figure fig:fusn-category {fig=a15-fusn-category width=0.9}
$S_4$'ün $P = D_4$ üzerindeki füzyon sistemi. Her kutu, $\mathcal{F}$-eşlenik $A$ alt gruplarının bir sınıfıdır; sağında $\operatorname{Aut}_{\mathcal{F}}(A)$'nın mertebesi yazılıdır. Çizgiler, eşlenik olma farkıyla içermelerdir. 3 sayısı yalnızca $V$'deki mertebeyi böler.
:::

::: example ex:fusn-system-s4 ($S_4$'ün füzyon sistemi)
$D_4$ grubunun on alt grubu vardır. Bunlar $\mathcal{F}_P(S_4)$'te yedi sınıf oluşturur, bkz. @fig:fusn-category. Mertebesi 2 olan üç alt grup, $\langle r^2 \rangle, \langle rs \rangle, \langle r^3s \rangle$, bir sınıftır; $\langle s \rangle, \langle r^2s \rangle$ ise bir başkasıdır. Öteki beş alt grup $1$, $V$, $U$, $\langle r \rangle$ ve $P$'dir. $\operatorname{Aut}_{\mathcal{F}}(A)$ gruplarının mertebesi $|A| \le 2$ için 1, $V$ için 6, $U$ ve $\langle r \rangle$ için 2, $P$ için 4'tür. Alperin teoremi gereğince bütün morfizmalar, $V$'nin ve $P$'nin otomorfizmalarının kısıtlamalarının çarpımlarıdır.
:::

## Doygunluk

Bir füzyon sistemi bir gruptan gelmek zorunda değildir. $P = V_4$ üzerinde $P$'nin altı otomorfizmasının bütün kısıtlamalarını alabiliriz. Sylow 2-alt grubu $P$ olan hiçbir sonlu $G$ grubu bu sistemi vermez. Gerçekten de $P$ değişmelidir ve $C_G(P)$'nin içindedir, dolayısıyla $N_G(P)/C_G(P)$'nin mertebesi tek sayıdır. Aşağıdaki tanımın iki koşulu vardır. Bunlar, Sylow teoreminin $G$ olmadan söylenebilen parçalarıdır.

::: definition def:fusn-saturated (Doygun füzyon sistemi) {lean="none: not in Mathlib"}
$P$'nin her alt grubu, şu özellikleri olan bir $B$ alt grubuyla $\mathcal{F}$-eşlenik ise $P$ üzerindeki $\mathcal{F}$ füzyon sistemi *doygundur*.

1. $\operatorname{Aut}_P(B)$, $\operatorname{Aut}_{\mathcal{F}}(B)$'nin bir Sylow $p$-alt grubudur.
2. $\varphi : A \to B$, $\mathcal{F}$'de bir izomorfizma olsun ve şunu alın:
$$
N_\varphi = \{ u \in N_P(A) : \varphi c_u \varphi^{-1} \in \operatorname{Aut}_P(B) \} .
$$ {#eq:fusn-extension}
O zaman $\varphi$, $\mathcal{F}$'nin bir $N_\varphi \to P$ morfizmasının kısıtlamasıdır.
:::

$N_\varphi$ grubu $A$'yı içerir. $N_P(A)$'nın, $\varphi$'nin genişleyebileceği en büyük alt grubudur. Çünkü $\psi : D \to P$, $\varphi$'yi genişletiyorsa ve $u \in D \cap N_P(A)$ ise $\varphi c_u\varphi^{-1}$, $\psi(u)$ ile eşlemedir. Demek ki 2, bu nedenle dışlanmayan her genişlemenin var olduğunu söyler. Broto, Levi ve Oliver daha uzun bir tanım kullanır [@broto2003] ve ikisi denktir [@aschbacher2011, Kesim I].

::: theorem thm:fusn-saturated (Gruplar doygun sistemler verir) {lean="none: not in Mathlib"}
$P$, sonlu bir $G$ grubunun bir Sylow $p$-alt grubu ise $\mathcal{F}_P(G)$ doygundur.
:::

::: proof
$\mathcal{F} = \mathcal{F}_P(G)$ olsun. @lem:fusn-fully-normalized gereğince $P$'nin her alt grubu, tam normallenmiş bir $B$ alt grubuyla $\mathcal{F}$-eşleniktir. $B$'nin iki özelliği de olduğunu gösterelim. $N = N_G(B)$ ve $C = C_G(B)$ alın. O zaman $N_P(B)$, $N$'nin bir Sylow $p$-alt grubudur.

1. $\operatorname{Aut}_{\mathcal{F}}(B)$ grubu $N$'nin $g \mapsto c_g$ altındaki görüntüsüdür, $\operatorname{Aut}_P(B)$ ise $N_P(B)$'nin görüntüsüdür. Bir Sylow alt grubunun örten bir homomorfizma altındaki görüntüsü bir Sylow alt grubudur.

2. $gAg^{-1} = B$ olmak üzere $\varphi = c_g : A \to B$ olsun. $u \in N_\varphi$ olsun. O zaman $gug^{-1} \in N$'dir ve $B$ üzerinde $\varphi c_u\varphi^{-1}$ gibi etki eder. $N_\varphi$'nin tanımı gereğince $B$ üzerindeki etkisi aynı olan bir $t \in N_P(B)$ vardır, dolayısıyla $gug^{-1} \in tC$'dir. Demek ki $gN_\varphi g^{-1}$, $N$'nin $M = N_P(B)C$ alt grubunun içindedir. $N_P(B)$ grubu $M$'nin bir Sylow $p$-alt grubudur. Demek ki $m(gN_\varphi g^{-1})m^{-1} \le N_P(B)$ olan bir $m \in M$ vardır. $t \in N_P(B)$ ve $c \in C$ ile $m = tc$ yazın. $t^{-1}$ ile eşleme $N_P(B)$'yi kendisine götürür, dolayısıyla $c(gN_\varphi g^{-1})c^{-1} \le N_P(B)$ olur. $c_{cg} : N_\varphi \to P$ dönüşümü $\mathcal{F}$'nin bir morfizmasıdır. $A$ üzerinde $c_g = \varphi$'ye eşittir, çünkü $c$, $B$'yi merkezler.
:::

Birçok teorem, doygun sistemler için bir grup olmadan da geçerlidir. Tam normallenmiş ve esas alt grupların tanımları $N_G/C_G$ yerine $\operatorname{Aut}_{\mathcal{F}}$ ile verilebilir ve Alperin teoremi doğru kalır [@aschbacher2011, Kesim I]. $P = D_4$ için bu, izomorfizma farkıyla üç doygun sistem verir ve @cor:fusn-dihedral her biri için bir grup gösterir. Demek ki $D_4$ üzerinde her doygun sistem sonlu bir gruptan gelir.

## Grubu olmayan sistemler

Doygun bir füzyon sistemi, Sylow $p$-alt grubu $P$ olan hiçbir sonlu $G$ grubu için $\mathcal{F}_P(G)$ değilse ona *egzotik* denir. Egzotik sistemler vardır. Bazı sonuçları ifade ediyoruz ve hiçbirini ispatlamıyoruz.

1974'te Solomon, Sylow 2-alt grubu $\mathrm{Co}_3$ Conway grubununki olan grupları inceledi. Bir füzyon örüntüsü olanaklı görünüyordu; Solomon hiçbir sonlu grubun bu örüntüyü vermediğini gösterdi [@solomon1974]. 2002'de Levi ve Oliver, tek sayı olan her $q$ asal kuvveti için, $\mathrm{Spin}_7(q)$'nun bir Sylow 2-alt grubu üzerinde bu türden doygun bir füzyon sistemi kurdu [@levioliver2002]. Bunlara Benson-Solomon sistemleri denir. $p = 7$ için Ruiz ve Viruel, mertebesi $7^3$ ve üssü 7 olan, değişmeli olmayan grup üzerinde üç egzotik sistem buldu [@ruizviruel2004].

Tek sayı olan $p$ için birçok aile bilinir. $p = 2$ için bilinen basit egzotik sistemler yalnızca Benson-Solomon sistemleridir. Solomon başkasının olmadığını sanı olarak öne sürdü; Henke ve Lynd'in 2022 tarihli bir makalesi bunu destekleyen kanıtlar verir [@henkelynd2022]. Burrell, Gautam, Lynd ve van Beek'in 8 Aralık 2026 tarihli bir ön baskısı şunu öne sürer: mertebesi en çok $2^{10}$ olan 2-gruplar üzerinde yalnızca bir egzotik sistem vardır: Benson-Solomon sistemlerinin en küçüğü [@burrell2026].

Topologlar bu nesneleri neden inceler? Sonlu bir $G$ grubunun bir sınıflandırma uzayı vardır ve bunun $p$-parçası, füzyon sisteminden ve ek bir yapıdan, bir *merkezcil bağlantı sisteminden*, kurulabilir. Broto, Levi ve Oliver 2003'te bunu, soyut bir sisteme bir uzay bağlamak için kullandı [@broto2003]. Chermak, her doygun füzyon sisteminin izomorfizma farkıyla tek bir merkezcil bağlantı sistemi olduğunu ispatladı [@chermak2013]. Demek ki egzotik olsun olmasın her doygun sistemin bir sınıflandırma uzayı vardır.

## Glauberman'ın iki teoremi

İki teorem de sonlu basit grupların sınıflandırılmasında kullanılır. Onları ispatsız ifade ediyoruz; sonraki bölümler, kullandıklarında bunu söyler.

*Tek bir normalleyenle denetim.* Thompson teoremi $J(P)$'yi ve $Z(P)$'yi kullanır. Glauberman 1968'de, tek sayı olan $p$ için bir karakteristik alt grubun, $J(P)$'nin merkezinin, sık sık yettiğini gösterdi. $G$'nin hiçbir alt grubunun $\mathbb{F}_p^2 \rtimes \mathrm{SL}_2(p)$'ye izomorf bir bölüm grubu olmasın. O zaman $N_G(Z(J(P)))$, $P$'de füzyonu denetler [@glauberman1968]. Dışlanan grubun kendisi bir karşı örnektir. $p = 3$ için $G = \mathbb{F}_3^2 \rtimes \mathrm{SL}_2(3)$ olsun; mertebesi 216'dır. Burada $P$'nin mertebesi 27'dir, $J(P) = P$'dir ve $Z(P)$'nin mertebesi 3'tür. $\mathbb{F}_3^2$ normal alt grubu esastır ve mertebesi 3 olan sekiz elemanı kaynaşıktır. Bunların yalnızca ikisi $Z(P)$'nin içindedir. $N_G(Z(P))$ grubu $Z(P)$'yi kendisine götürür, dolayısıyla füzyonu denetlemez.

*Merkezî bir involüsyon.* Mertebesi 2 olan bir elemana involüsyon denir. $p = 2$ olmak üzere $z \in P$, $P$'nin başka hiçbir elemanıyla kaynaşık olmayan bir involüsyon olsun. Glauberman 1966'da $z$'nin o zaman, mertebesi tek sayı olan en büyük $O(G)$ normal alt grubu modülünde merkezî olduğunu ispatladı: $zO(G) \in Z(G/O(G))$ [@glauberman1966]. Özel olarak, değişmeli olmayan basit bir grubun böyle bir involüsyonu yoktur. İspat modüler karakterleri (A8, Bölüm 11) ve A26'nın bir konusu olan bloklarını kullanır. Devirli bir $P$ için ifade, normal 2-tümleyeninden (@cor:tnsf-smallest-prime) çıkar.

::: check chk:fusn-systems
1. $P$, mertebesi 4 olan devirli bir grup olsun. $P$ üzerinde kaç doygun füzyon sistemi vardır?
2. Altı otomorfizmanın hepsiyle $V_4$ için @def:fusn-saturated tanımının hangi koşulu bozulur?
3. $K$, $G$'nin mertebesi $p$ ile aralarında asal olan bir normal alt grubu olsun. $\mathcal{F}_P(G)$ ile $G/K$'nin füzyon sistemini karşılaştırın.
:::
