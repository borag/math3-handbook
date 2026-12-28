---
title: "Klein kuadriği"
source: content/G7-algebraic-varieties/10-grassmannians/03-grsm-klein.md
source_hash: "c1b010d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{P}^3$'ün doğruları için altı koordinat ve tek bir denklem vardır. Demek ki uzaydaki doğruların geometrisi, $\mathbb{P}^5$ içindeki tek bir kuadriğin üzerindeki noktaların geometrisidir.

## İki doğru ne zaman kesişir?

$L$, $[u]$ ve $[v]$'den geçen doğru, $L'$ de $[u']$ ve $[v']$'den geçen doğru olsun. Bunların ancak ve ancak $k^4$'teki dört vektör doğrusal bağımlı ise bir ortak noktası vardır. Bu yüzden satırları $u, v, u', v'$ olan determinantı ilk iki satırına göre açalım. $L$'nin Plücker koordinatları $p$, $L'$'nünkiler $p'$ olmak üzere şunu elde ederiz:
$$ \det(u, v, u', v') = p_{01}p'_{23} - p_{02}p'_{13} + p_{03}p'_{12} + p_{12}p'_{03} - p_{13}p'_{02} + p_{23}p'_{01} . $$ {#eq:grsm-bilinear}
Herhangi iki $p, p' \in k^6$ vektörü için sağ tarafı $B(p, p')$ ile gösterelim. $Q(p) = p_{01}p_{23} - p_{02}p_{13} + p_{03}p_{12}$, Plücker bağıntısının formu olsun. İkisi arasındaki bağıntılar şunlardır:
$$ B(p, p') = Q(p + p') - Q(p) - Q(p') , \qquad B(p, p) = 2Q(p) . $$ {#eq:grsm-polar}
Demek ki $B$, $Q$'ya ait olan simetrik çift doğrusal formdur. Karakteristik $2$ ise her $p$ için $B(p, p) = 0$'dır. Bu nedenle $2$'ye bölmeyiz ve $Q$ ile $B$'yi birbirinden ayrı tutarız.

::: proposition prop:grsm-klein (Klein kuadriği) {lean="none: this library has only one inclusion of part 1, not the equality and the other parts"}
1. $\mathrm{Gr}(2, 4) = V(Q) \subset \mathbb{P}^5$'tir ve $V(Q)$, her karakteristikte, boyutu $4$ olan pürüzsüz bir hiperyüzeydir.
2. $\mathbb{P}^3$ içinde, Plücker koordinatları $p$ ve $p'$ olan $L$ ve $L'$ doğruları ancak ve ancak $B(p, p') = 0$ ise kesişir ya da eşittir.
3. $\mathbb{P}^3$'ün bir $a$ noktası ve bir $h$ düzlemi için $\Pi_a$, $a$'dan geçen doğruların kümesi, $\Pi_h$ de $h$ içindeki doğruların kümesi olsun. Bu kümeler $\mathbb{P}^5$ içinde, $V(Q)$ içinde bulunan düzlemlerdir ve $V(Q)$ içinde bulunan her düzlem bunlardan biridir.
:::

$V(Q)$ hiperyüzeyine **Klein kuadriği** (Klein quadric) denir. 3. maddenin ispatı, $\mathbb{P}^5$'in hangi doğrularının onun içinde bulunduğunu da gösterir. Bir $h$ düzlemindeki bir $a$ noktası için *$(a, h)$ doğru demeti*, $a$'dan geçen ve $h$ içinde bulunan doğruların $\Pi_a \cap \Pi_h$ kümesidir. @fig:grsm-klein bir doğru demetini, @fig:grsm-planes ise iki tür düzlemi gösterir.

::: figure fig:grsm-klein {fig=g7-grsm-klein width=0.92}
Solda bir yüzey olarak çizilen Klein kuadriğinin noktaları, sağda uzayın doğrularıdır. $p$ ve $q$ noktaları kuadriğin içindeki bir doğru üzerindedir, dolayısıyla uzayın $p$ ve $q$ doğruları kesişir. Aralarındaki doğru parçasının noktaları, aynı doğru demetinin doğrularıdır. $p$ ve $r$ noktaları kuadriğin içinde birleştirilmemiştir ve doğrular aykırıdır. Kuadriğin gerçek bir resminin boyutu $4$ olurdu; çizim bunun yerine bir yüzey gösterir.
:::

::: proof
1. Denklem @thm:grsm-embedding teoremidir. $Q$'nun kısmi türevleri, işaret ve sıra farkıyla, altı koordinattır; örneğin $\partial Q/\partial p_{02} = -p_{13}$'tür. Bunların $\mathbb{P}^5$ içinde ortak sıfırı yoktur. Demek ki $Q$ pürüzsüz bir formdur ve $V(Q)$, saf boyutu $4$ olan pürüzsüz bir varyetedir (@prop:tspc-smooth-form).
2. Bu, @eq:grsm-bilinear eşitliğidir: determinant ancak ve ancak $k^4$'ün $\langle u, v \rangle$ ve $\langle u', v' \rangle$ düzlemlerinin $0$ olmayan bir ortak vektörü varsa $0$'dır.
3. *Bunlar düzlemdir.* $a = [w]$ olsun. $k^4 \to \Lambda^2 k^4$, $x \mapsto w \wedge x$ doğrusal dönüşümünün çekirdeği $\langle w \rangle$'dir, dolayısıyla görüntüsünün boyutu $3$'tür. Görüntünün noktaları $a$'dan geçen doğrulardır. $\dim H = 3$ olmak üzere $h = \mathbb{P}(H)$ için $\Lambda^2 H$ uzayının boyutu $3$'tür ve @thm:wedge-decomposable gereğince bütün vektörleri ayrışabilirdir. Demek ki noktaları $h$ içindeki doğrulardır.

   *Başkası yoktur.* $E \subset V(Q)$ bir düzlem ve $p, q$, $E$'nin iki farklı noktası olsun. O zaman $Q$; $p$'de, $q$'da ve $p + q$'da $0$'dır, dolayısıyla @eq:grsm-polar gereğince $B(p, q) = 0$ olur. Demek ki $E$ ailesinin herhangi iki doğrusu kesişir. $E$'nin iki farklı $p$ ve $q$ doğrusunu sabit tutalım. $a = [w]$, $p = w \wedge x$ ve $q = w \wedge y$ olmak üzere, $a$ bunların ortak noktası, $h$ de ikisini de içeren düzlem olsun. $sp + tq = w \wedge (sx + ty)$ noktaları $(a, h)$ doğru demetinin doğrularıdır. Demek ki $\mathbb{P}^5$'in $p$ ve $q$'dan geçen doğrusu bir doğru demetidir.

   Şimdi $l \in E$, bu doğru demetinin dışında bir doğru olsun. $p$ ile de $q$ ile de kesişir. Ya $a$'dan geçer ya da $p$ ve $q$'yu iki farklı noktada keser ve $h$ içinde bulunur. Birinci durumda $p, q, l$, $\Pi_a$ düzlemindedir. Bunlar $E$ düzlemini gerer, dolayısıyla $E = \Pi_a$ olur. İkinci durumda aynı biçimde $E = \Pi_h$ olur.
:::

::: figure fig:grsm-planes {fig=g7-grsm-planes width=0.9}
Klein kuadriğindeki iki tür düzlem. Solda bir $a$ noktasından geçen doğrular. Sağda bir $h$ düzlemindeki doğrular. Her ailede herhangi iki doğru kesişir ve her aile, doğruların bir projektif düzlemidir.
:::

Demek ki Klein kuadriği iki düzlem ailesi içerir; biri $\mathbb{P}^3$'ün noktaları, öteki düzlemleri içindir. Aynı ailenin iki farklı düzleminin tek bir ortak noktası vardır: iki farklı $a \ne b$ noktasından yalnız bir doğru geçer ve iki $h \ne h'$ düzlemi yalnız bir doğruda kesişir. Farklı ailelerden iki $\Pi_a$ ve $\Pi_h$ düzlemi, $a \notin h$ ise ayrıktır. $a \in h$ ise kesişimleri bir doğru demetidir, yani $\mathbb{P}^5$'in bir doğrusudur.

## Verilen bir doğruyu kesen doğrular

::: example ex:grsm-four-equations (Dört doğru yeniden)
@ex:grsm-golden örneğini bu dile çevirelim. $\mathbb{P}^3$'ün koordinatları $x_0 = u_0$, $x_1 = u_1$, $x_2 = v_0$, $x_3 = v_1$'dir. $A$ matrisinin satırları $(a, b)$ ve $(c, d)$ olsun. $L_4 : u = Av$ doğrusu $[a : c : 1 : 0]$ ve $[b : d : 0 : 1]$'den geçer. Plücker koordinatları $p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}$ sırasıyla şunlardır:
$$ L_1 : (0, 0, 0, 0, 0, 1) , \quad L_2 : (1, 0, 0, 0, 0, 0) , \quad L_3 : (1, 0, 1, -1, 0, 1) , \quad L_4 : (ad - bc, -b, a, -d, c, 1) . $$
@prop:grsm-klein gereğince bir $p$ doğrusu $L_1$'i ancak ve ancak $p_{01} = 0$ ise, $L_2$'yi ancak ve ancak $p_{23} = 0$ ise keser; o zaman da $L_3$'ü ancak ve ancak $p_{03} = p_{12}$ ise keser. Demek ki ilk üç doğrunun transversalleri şu koniğin noktalarıdır:
$$ p_{01} = p_{23} = 0 , \qquad p_{03} = p_{12} , \qquad p_{02}p_{13} = p_{03}^2 . $$
@eq:grsm-transversal ile verilen $T_{(s, t)}$ doğrusu, bu koniğin $p_{02} = s^2$, $p_{03} = p_{12} = st$, $p_{13} = t^2$ noktasıdır. $L_4$ için koşul şuna dönüşür:
$$ -c\,s^2 + (a - d)\,st + b\,t^2 = 0 . $$
Bu, $s$ ve $t$'de $2$ dereceli bir formdur. Altın oran matrisi için form $-s^2 + st + t^2$'dir ve sıfırları yine $s/t = \varphi$ ve $s/t = 1 - \varphi$'dir.
:::

Koordinatları $p$ olan, sabit tutulan bir $L$ doğrusu için $B(p, x) = 0$ koşulu $x$'e göre tek bir doğrusal denklemdir ve bu denklem $0$ değildir. Demek ki $L$'yi kesen doğrular, Klein kuadriğinin $\mathbb{P}^5$'in bir hiperdüzlemiyle kesişimini oluşturur. Bu hiperdüzlem $p$ noktasının kendisini içerir. $Q$'nun $p$'deki türevleri $B(p, x)$ doğrusal formunun katsayılarıdır. Demek ki bu hiperdüzlem, kuadriğin $p$'deki projektif teğet uzayıdır (@def:tspc-projective). @exr:grsm-cone kesişimin yalnız bir tekil noktası olduğunu, bunun da $p$ olduğunu gösterir.

::: check chk:grsm-klein
1. Koordinatları, @ex:grsm-four-equations örneğindeki sırayla, $(1, 0, 0, 0, 1, 0)$ ve $(0, 0, 1, 0, 1, 0)$ olan doğrular var mıdır? Bunlar kesişir mi?
2. $\mathbb{P}^3$ içindeki üç doğrunun herhangi ikisi kesişiyor. Bunların aynı noktadan geçtiğini ya da aynı düzlemde bulunduğunu gösterin.
3. Klein kuadriğinin kaç düzlemi onun verilen bir noktasını içerir ve bunlar uzaydaki doğru için ne anlama gelir?
:::
