---
title: Çözümler
source: content/A15-finite-group-theory/10-onan-scott/solutions.md
source_hash: "64f8712e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:onan-opening
1. Hayır. Beş satır bloktur, çünkü bir $(a, b)$ elemanı $i$ satırını $a(i)$ satırına gönderir.
2. Hayır, çünkü $|A_5 \times A_5| = 3600 > 1200$'dür.
3. Asal kuvvetleri: 2, 3, 4, 5, 7, 8, 9, 11, 13, 16, 17, 19, 23, 25, 27 ve 29.
:::

::: answer chk:onan-socle
1. Yalnızca $1$ ve $V_4$. $S_3$ sabitleyeni, mertebesi 2 olan üç elemanı geçişli olarak permüte eder.
2. $G_x$'i içeren her alt grup $G_x$-değişmezdir. Demek ki 2. madde $A_{n-1}$'in $A_n$'nin maksimal bir alt grubu olduğunu söyler ve bu yine @cor:prim-maximal sonucudur.
3. $|\operatorname{Aut}(A_5)|^2 \cdot 2 = 120^2 \cdot 2 = 28\,800$.
:::

::: answer chk:onan-subdirect
1. İki tane vardır. $\mathbb{Z}/4$ ile $\mathbb{Z}/6$'nın ortak bölüm grupları $1$ ve $\mathbb{Z}/2$'dir. Bunlar bütün çarpımı ve $a \equiv b \pmod 2$ olan $(a, b)$ ikililerinin grubunu verir.
2. İki blok, $\{1, 3\}$ ve $\{2, 4, 5\}$.
3. Hayır. İki grup basittir ve izomorf değildir.
:::

::: answer chk:onan-affine
1. Derecesi 13 olan 6 tane vardır, 12'nin her böleni için bir tane. Derecesi 4 olan 2 tane vardır: $A_4$ ve $S_4$, çünkü $\mathrm{GL}_2(2) \cong S_3$'ün indirgenemez alt gruplarının mertebeleri 3 ve 6'dır.
2. Mertebesi 12 olan $S_3 \times S_2$ grubu.
3. Dereceler 5, 6 ve 10'dur.
:::

::: answer chk:onan-diagonal
1. 60'tır, çünkü $|T| \ge 60$ ve $k \ge 2$'dir.
2. Üst grubu $(1\ 2\ 3\ 4)$ üretiyorsa $\{1, 3\}$, $\{2, 4\}$ bölüntüsü.
3. $360^2 \cdot 4 \cdot 2 = 1\,036\,800$.
:::

::: answer chk:onan-product
1. Derece 125'tir. $S_4 \wr S_3$ sabitleyeninin mertebesi $24^3 \cdot 6 = 82\,944$'tür.
2. $D_5$, 5 nokta üzerinde ilkeldir ve düzenli değildir, $S_2$ ise iki koordinat üzerinde geçişlidir. Dönmeler değişmeli bir $(\mathbb{Z}/5)^2$ normal alt grubu verir, bu yüzden tip afindir.
3. Afin tip. $V = \operatorname{Soc}(H)$ ise $V \times V$, ilkel $H \wr S_2$ grubunun değişmeli bir normal alt grubudur.
:::

::: answer chk:onan-twisted
1. $g \mapsto c_g$ olan $S_5 \to \operatorname{Aut}(A_5)$ homomorfizması $\varphi$'yi genişletir. @thm:onan-twisted teoreminin 2. maddesi gereğince etki ilkel değildir.
2. Hayır. Bir noktanın, $A_6$'ya izomorf olan sabitleyeninin içindedir.
3. Adım 1'de, @lem:onan-maximal-invariant yoluyla; Adım 2 de Adım 1'i kullanır. Adım 3, ilkel gruplar için ispatlanan $C_G(N) = 1$'i kullanır. İspatın ilk satırları da bunu kullanır: yalnızca bir minimal normal alt grup vardır, bu yüzden $G$ çarpanları geçişli olarak permüte eder.
:::

::: answer chk:onan-theorem
1. 60 için: hemen hemen basit ve köşegen. 49 için: afin, hemen hemen basit ve çarpım, örneğin $S_7 \wr S_2$.
2. $k = 4$ ve $|N_x| = 60^4/60^2 = 60^2$'dir. Bu ne 1 ne 60'tır, dolayısıyla tip çarpımdır. $l = 4$ için derece bir dördüncü kuvvet olurdu ve 3600 öyle değildir. Demek ki $l = 2$ ve $m = 2$'dir.
3. Yalnızca afin tip, çünkü öbür tiplerde kaide çözülebilir değildir.
:::

::: answer chk:onan-uses
1. $S_1 \times S_6$, $S_2 \times S_5$, $S_3 \times S_4$ ve $\mathrm{AGL}_1(7)$.
2. HS tipi.
3. Kuazi ilkeldir. $1$'den farklı normal alt gruplar yalnızca $A_5$ ve $S_5$'tir ve $A_5C = S_5$'tir, bu yüzden $A_5$ geçişlidir. İlkel değildir, çünkü $C < S_2 \times S_3 < S_5$'tir.
:::

## Alıştırmalar

::: solution exr:onan-natural-types
1. $n = 2, 3, 4$ için tip afindir ve kaideler $S_2$, $A_3$ ve $V_4$'tür. $n \ge 5$ için kaide $A_n$'dir ve tip hemen hemen basittir.
2. Grup @prop:prim-pgl2 gereğince 2 kat geçişlidir, dolayısıyla ilkeldir. 8 derecesi 60'tan küçüktür, bu yüzden köşegen tip ve burulmuş tip olanaksızdır. $l \ge 2$ ile $8 = |Y|^l$ ise $|Y| = 2$'dir, ama çarpım tipi $|Y| \ge 5$ gerektirir. Tipin afin olduğunu varsayalım. O zaman bir noktanın sabitleyeni $\mathbb{F}_2^3$'ün doğrusal dönüşümlerinden oluşan bir grup olarak etki eder. $x \mapsto -x$ dönüşümünün mertebesi 2'dir ve $0$ ile $\infty$ noktalarını sabit bırakır, başka hiçbir noktayı sabit bırakmaz, çünkü $2x = 0$ yalnızca $x = 0$ için geçerlidir. $A$, $\mathbb{F}_2^3$'ün $A^2 = 1$ olan bir doğrusal dönüşümü olsun. O zaman $(A - 1)^2 = 0$'dır, bu yüzden $A - 1$'in görüntüsü çekirdeğinin içindedir ve çekirdeğin boyutu en az 2'dir. Demek ki $A$ en az 4 vektörü sabit bırakır ve bu bir çelişkidir. Dolayısıyla tip hemen hemen basittir.
:::

::: solution exr:onan-two-minimal-sixty
@thm:prim-two-minimal gereğince bir $M$ minimal normal alt grubu düzenlidir ve değişmeli değildir. Demek ki @prop:syl-not-simple gereğince $|X| = |M| \ge 60$'tır. $|X| = 60$ olsun. O zaman $M$, mertebesi 60 olan bir basit gruptur ve @thm:tnsf-below-168 gereğince $M \cong A_5$'tir. @prop:onan-two-minimal ve @thm:onan-scott ispatındaki Durum C1 gereğince $G$, $T = A_5$ ile $T^2$ ve $W(T, 2)$ arasındadır. İki çarpan da $G$'de normaldir, bu yüzden üst grup $1$'dir. @ex:onan-a5-sixty içindeki tabloda, mertebeleri 3600 ve 7200 olan iki grubun bu özelliği vardır.
:::

::: solution exr:onan-cube-degree
Derece $m^3$, mertebe $6h^3$'tür ve bir nokta sabitleyeninin mertebesi $6(h/m)^3$'tür. $m = 2$ için tek geçişli grup düzenlidir. $m = 3$ için $S_3$ grubu ilkeldir ve düzenli değildir. Demek ki en küçük derece 27'dir.
:::

::: solution exr:onan-solvable
Afin tip dışındaki bütün tiplerde kaide, değişmeli olmayan bir basit grup içerir. Çözülebilir bir grubun böyle bir alt grubu yoktur (@thm:solv-closure). 4 derecesi için en büyük grup, mertebesi 24 olan $S_4$'tür. 7 derecesi için mertebesi 42 olan $\mathrm{AGL}_1(7)$'dir, çünkü derecesi 7 olan bir afin grup onun içindedir.
:::

::: solution exr:onan-goursat-count
$D$, $S_3$'ün $A$ ve $B$ alt grupları üzerine örten olsun. Lemma gereğince $D$'yi $A_0 \trianglelefteq A$, $B_0 \trianglelefteq B$ ve bir $\theta \colon A/A_0 \to B/B_0$ izomorfizması verir. $Q = A/A_0$ bölüm grubuna göre sayarız. $S_3$ grubunun altı alt grubu vardır: $1$, mertebesi 2 olan üç tane, $A_3$ ve $S_3$.

- $Q = 1$ için 6 tane $(A, A_0)$ ikilisi, dolayısıyla $6 \cdot 6 = 36$ grup vardır.
- $Q \cong \mathbb{Z}/2$ için 4 ikili vardır: $|A| = 2$ olan üç tane ve $(S_3, A_3)$. Bir izomorfizma vardır, dolayısıyla $4 \cdot 4 = 16$ grup vardır.
- $Q \cong \mathbb{Z}/3$ için 2 izomorfizmayla $(A_3, 1)$ ikilisi, dolayısıyla 2 grup vardır.
- $Q \cong S_3$ için $|\operatorname{Aut}(S_3)| = 6$ izomorfizmayla $(S_3, 1)$ ikilisi, dolayısıyla 6 grup vardır.

Toplam 60'tır. `TestGoursat` testi aynı sayıyı bulur. $S_3$ ile $S_3$'ün alt direkt çarpımlarında $A = B = S_3$'tür. Bunlardan $1 + 1 + 6 = 8$ tane vardır.
:::

::: solution exr:onan-normal-products
$R$, $N$'de normal olsun ve $I$, $R$'nin en az bir elemanının $r_i \ne 1$ koordinatı olduğu bütün $i$'lerin kümesi olsun. O zaman $R \le \prod_{i \in I} T_i$'dir. $i \in I$ olsun ve $r \in R$ için $r_i \ne 1$ olsun. $T_i$'nin merkezi $1$'dir, bu yüzden $[t, r_i] \ne 1$ olan bir $t \in T_i$ vardır. $[t, r] = (trt^{-1})r^{-1}$ elemanı $R$'dedir. $i$ yerindeki koordinatı $[t, r_i]$'dir, öbürleri $1$'dir. Demek ki $R \cap T_i \ne 1$'dir. Bu grup, $T_i$ basit grubunda normaldir, bu yüzden $T_i \le R$'dir. Dolayısıyla $R = \prod_{i \in I} T_i$'dir.

$(\mathbb{Z}/p)^2$'de bütün komütatörler $1$'dir. Köşegen, çarpanların bir çarpımı olmayan bir normal alt gruptur.
:::

::: solution exr:onan-lattice-graph
$x = (y, y)$ olsun. Sabitleyeni $S_{m-1} \wr S_2$'dir. Yörüngeler $\{x\}$, tam olarak bir koordinatı $y$ olan $2(m-1)$ nokta ve hiçbir koordinatı $y$ olmayan $(m-1)^2$ noktadır. Demek ki rank 3'tür. Birinci çizgede iki nokta, tam olarak bir koordinatta farklıysa birleştirilir. Koordinatları birbiri ardına değiştirebildiğimizden bu çizge bağlantılıdır. İkinci çizgede iki nokta, iki koordinatta da farklıysa birleştirilir. $m \ge 3$ olsun ve $(i, j)$ ile $(i', j)$, $i \ne i'$ olan iki nokta olsun. $i$ ve $i'$'den farklı bir $i''$ ve $j'' \ne j$ seçin. O zaman $(i'', j'')$ ikisiyle de birleştirilmiştir. Aynısı ikinci koordinatta farklı olan noktalar için de geçerlidir. Demek ki ikinci çizge $m \ge 3$ için bağlantılıdır ve grup ilkeldir. $m = 2$ için çizgenin, $(1, 1)$'den $(2, 2)$'ye ve $(1, 2)$'den $(2, 1)$'e iki kenarı vardır. Bağlantılı değildir ve grup ilkel değildir.
:::

::: solution exr:onan-cube-corners
Köşeleri 0 ve 1 terimleriyle $(y_1, y_2, y_3)$ olarak yazarız. $o = (0, 0, 0)$'ın sabitleyeni, koordinatları permüte eden $S_3$'tür. Yörüngelerinin eleman sayıları 1, 3, 3, 1'dir: bunlar 0, 1, 2 ve 3 terimi 1'e eşit olan köşelerdir. $o$'yu içeren bir blok, yörüngelerin bir birleşimidir ve eleman sayısı 8'i böler. Demek ki $\{o\}$'dan ve bütün kümeden farklı bir blok şu üç biçimden birindedir.

- $\{o, (1, 1, 1)\}$. Bu bir bloktur. Sistem, karşılıklı köşelerin dört çiftinden oluşur.
- $o$ ve iki terimi 1 olan köşeler. Bu bir bloktur. Sistem, toplamı çift sayı olan ve tek sayı olan köşelerin iki kümesinden oluşur.
- $o$ ve bir terimi 1 olan köşeler. Bu bir blok değildir: birinci koordinatın değiştirilmesi kümeyi, onunla kesişen ama ona eşit olmayan $\{(1,0,0), (0,0,0), (1,1,0), (1,0,1)\}$ kümesine gönderir.

Demek ki aşikâr olanlar dışında tam olarak iki blok sistemi vardır.
:::

::: solution exr:onan-two-transitive
$G$ 2 kat geçişli, dolayısıyla ilkel olsun. Üç tipi dışlarız. Her durumda $x$'ten farklı öyle iki nokta buluruz ki $G_x$'in hiçbir elemanı birincisini ikincisine göndermez.

*Çarpım tipi.* $G$, $l \ge 2$ ile $\operatorname{Sym}(Y) \wr S_l$'nin içindedir. Bu grup, $Y^l$'nin iki noktasının farklı olduğu koordinatların sayısını korur. Bu sayı 1 ya da 2 olabilir.

Öbür iki tip için $|T|$'nin iki farklı asal böleni olduğunu kullanırız, çünkü mertebesi bir asal kuvveti olan bir grup hem basit hem de değişmeli olmayan bir grup olamaz. Demek ki $T$'nin, mertebeleri iki farklı asal olan $t$ ve $u$ elemanları vardır.

*Burulmuş çelenk tipi.* $N$ kaidesi düzenlidir ve $X$'i $N$ ile, $x$'i $1$ ile özdeşleştiririz. O zaman $G_x$, $N$ üzerinde otomorfizmalarla etki eder ve bunlar elemanların mertebelerini korur.

*Köşegen tip.* $x = [1, \dots, 1]$ olsun. $(a, \sigma) \in \operatorname{Aut}(T) \times S_k$'nin $[t, 1, \dots, 1]$'i $[u, 1, \dots, 1]$'e gönderdiğini varsayalım. Birinci nokta, $j = \sigma(1)$ yerinde $a(t)$ ve başka yerlerde $1$ olan noktaya gider. Demek ki öyle bir $s \in T$ vardır ki bu terimler $us, s, \dots, s$'dir. $j = 1$ ise $s = 1$ ve $u = a(t)$'dir. $j \ne 1$ olsun. O zaman $s = a(t)$ ve $us = 1$'dir, bu yüzden $u = a(t)^{-1}$ olur. İki durumda da $t$ ile $u$'nun mertebesi aynıdır ve bu bir çelişkidir.
:::

::: solution exr:onan-squarefree
Çarpım tipinde derece $l \ge 2$ ile $|Y|^l$'dir ve karesiz değildir. Köşegen tipte ve burulmuş tipte derece $|T|$'nin bir kuvvetidir. Karesizse $|T|$ de karesizdir ve $T$'nin bütün Sylow alt grupları devirlidir. O zaman @thm:tnsf-metacyclic gereğince $T$ grubu çözülebilirdir ve bu bir çelişkidir. Afin tipte derece $p^d$'dir ve yalnızca $d = 1$ için karesizdir. Geriye hemen hemen basit tip kalır.
:::

::: solution exr:onan-degree-two-p
$2p$ sayısı karesizdir ve asal değildir. @exr:onan-squarefree gereğince tip hemen hemen basittir. Demek ki kaide, değişmeli olmayan bir basit gruptur ve $G$ çözülebilir değildir. $p = 2$ için bu yanlıştır: $S_4$ ve $A_4$, derecesi 4 olan çözülebilir ilkel gruplardır.
:::

::: solution exr:onan-diagonal-stabilizer
1. $t \in T$ noktası $[t, 1]$'dir. $(a, 1)$ elemanı onu $[a(t), 1]$'e gönderir. İki terimin yer değiştirmesiyle birlikte $[1, a(t)] = [a(t)^{-1}, 1] = [a(t^{-1}), 1]$'e gider.
2. Rank, yörüngelerin sayısıdır. $A_5$ için bunları 1, 2, 3 ve 5 mertebeleri verir. Mertebesi 5 olan elemanların iki sınıfının yerlerini $(1\ 2)$ değiştirir. Demek ki rank 4'tür. $A_6$'da elemanların mertebeleri 1, 2, 3, 4 ve 5'tir. Mertebesi 2 olanlar, mertebesi 4 olanlar ve mertebesi 5 olanlar $S_6$'nın birer sınıfını oluşturur. 3-devirlerle iki 3-devrin çarpımlarının yerlerini bir otomorfizma değiştirir (@ex:gfit-a6). Demek ki $\operatorname{Aut}(A_6)$'nın beş yörüngesi vardır ve rank 5'tir.
3. Mertebe $60^3 \cdot 2 \cdot 6 = 2\,592\,000$'dir. Bir nokta sabitleyeninin mertebesi $120 \cdot 6 = 720$'dir.
:::

::: solution exr:onan-socle-five
$T = A_5$ ve $k = 2$ ile $N = T_1 \times T_2$ olsun. @thm:onan-scott gereğince tip köşegen, çarpım ya da burulmuş çelenktir.

*Köşegen tip.* @ex:onan-a5-sixty gereğince derecesi 60 olan beş grup vardır.

*Burulmuş çelenk tipi.* Bu olanaksızdır. @prop:onan-inner ispatı sanıyı yalnızca kaidenin $T$ grubu için kullanır. $T = A_5$ için sanı doğrudur, çünkü $\operatorname{Out}(A_5)$'in mertebesi 2'dir (@thm:gfit-aut-symmetric, @exr:gfit-aut-a5). Demek ki düzenli bir kaide için $k \ge 6$ olurdu.

*Çarpım tipi.* Burada $l = 2$ ve $m = 1$'dir. $H$ grubu $A_5$ ya da $S_5$'tir ve $A_5 \not\le Q$ olan maksimal bir $Q$ alt grubunun yan kümeleri üzerinde etki eder. $S = Q \cap A_5$ gerekir. Hemen hemen basit tipli, derecesi 5 olan ilkel bir grubun en az 60 elemanı vardır, bu yüzden $A_5$'i içerir. Demek ki @cor:onan-maximal-symmetric gereğince $Q$, $H \cap S_4$, $H \cap (S_2 \times S_3)$ ya da $H \cap \mathrm{AGL}_1(5)$'in bir eşleniğidir. Dolayısıyla $S$, $A_4$, mertebesi 6 olan bir grup ya da $D_5$'tir. Demek ki $|Y|$ 5, 10 ya da 6'dır ve derece 25, 100 ya da 36'dır.

Bu üç etkiden birini sabitleyin. $T_1$ ve $T_2$ için aynı $S$ ile $N_x = S \times S$'dir. $M = S_5 \wr S_2$, $Y^2$ üzerinde etki etsin. $N$'yi normaller. $N$'nin $\operatorname{Sym}(Y^2)$ içindeki normalleyeni $\operatorname{Aut}(N) \cong S_5 \wr S_2$'ye gömülür, çünkü $N$'nin merkezleyeni $1$'dir: @thm:prim-centralizer gereğince $N_N(S \times S)/(S \times S)$'ye izomorftur ve $S$, $A_5$'te kendi normalleyenidir. Demek ki $M$ normalleyendir. Gruplarımız $G$, $M$'de eşlenik olma farkıyla, $N \le G \le M$ olan ilkel gruplardır. $M/N$ bölüm grubu $\mathbb{Z}/2 \wr S_2 \cong D_4$'tür. $G$ grubu $T_1$ ile $T_2$'nin yerlerini değiştirmelidir, bu yüzden $G/N$, $B = (\mathbb{Z}/2)^2$ taban grubunun içinde değildir. $D_4$ grubunun, eşlenik olma farkıyla, $B$'nin içinde olmayan şu alt grupları vardır: mertebesi 2 olan bir tane, mertebesi 4 olan devirli grup, mertebesi 4 olan bir tane daha ve $D_4$. Demek ki en çok dört grup vardır.

Dördü de ilkeldir. $J$, $N$'nin, $S \times S$'yi içeren ve ondan büyük olan $G_x$-değişmez bir alt grubu olsun. O zaman, diyelim ki $h_1 \notin S$ olan bir $(h_1, h_2)$ içerir. $h_1$, $S$'yi normallemediğinden $h_1uh_1^{-1} \notin S$ olan bir $u \in S$ vardır. $(h_1, h_2)$ ile $(u, 1)$'in komütatörü $J \cap T_1$'dedir, ama $S$'de değildir. $S$ grubu $A_5$'te maksimaldir, bu yüzden $T_1 \le J$'dir. $G_x$ çarpanların yerlerini değiştirdiğinden $J = N$'dir. Şimdi @lem:onan-maximal-invariant lemmasını kullanın.

Demek ki $5 + 3 \cdot 4 = 17$ grup vardır: 25, 36 ve 100 derecelerinin her biri için dört, 60 derecesi için beş. `TestProducts` testi on iki grubun ilkel olduğunu doğrular.
:::

::: solution exr:onan-cyclic-regular
1. $g = (h_1, \dots, h_l)\sigma$'nın, uzunluğu $m^l$ olan bir devir olduğunu varsayalım.

*$\sigma$ bir $l$-devirdir.* Aksi hâlde $1 \le j < l$ ve $\sigma(O) = O$ olan, $j$ yerden oluşan bir $O$ kümesi vardır. O zaman $g$, $Y^O$'nun noktaları üzerinde ve $O'$ tümleyeni için $Y^{O'}$'nün noktaları üzerinde etki eder. $\langle g \rangle$'nin iki etkisi de geçişlidir, bu yüzden $g$, uzunlukları $m^j$ ve $m^{l-j}$ olan devirler olarak etki eder. $g$'nin mertebesi bu iki sayının büyüğüdür. Bu, $m^l$'den küçüktür ve bir çelişkidir.

*$g^l$ kuvveti.* $(b_1, \dots, b_l)$ biçimindedir. $g$ ile $g^l$ değişmeli olduğundan $b_{\sigma(i)} = h_{\sigma(i)}b_ih_{\sigma(i)}^{-1}$ elde ederiz. Demek ki bütün $b_i$'lerin devir tipi aynıdır. $g$ tek bir devir olduğundan $g^l$'nin $Y^l$ üzerinde en çok $l$ yörüngesi vardır. $b_1$'in $Y$ üzerinde en az iki yörüngesi olduğunu varsayalım. O zaman her $b_i$ için böyledir ve $g^l$'nin en az $2^l > l$ yörüngesi vardır; bu bir çelişkidir. Demek ki bütün $b_i$'ler $m$-devirdir. O zaman $g^l$'nin mertebesi $m$'dir ve en az $m^l/m \ge 3^{l-1} > l$ yörüngesi vardır; bu yine bir çelişkidir.

2. Çarpım tipli bir grup, $|Y| \ge 5$ ve $l \ge 2$ ile $\operatorname{Sym}(Y) \wr S_l$'nin içindedir, bu yüzden 1. madde uygulanır. Burulmuş çelenk tipi için $X$'i, $k \ge 2$ olmak üzere düzenli $T^k$ kaidesiyle özdeşleştirin. @thm:prim-holomorph ve @thm:gfit-power gereğince $G$'nin elemanları, $a_i \in \operatorname{Aut}(T)$ olmak üzere $(t_i) \mapsto (n_ia_i(t_{\sigma^{-1}(i)}))$ biçimindedir. Demek ki $G$, çarpım etkisindeki $\operatorname{Sym}(T) \wr S_k$'nin içindedir ve 1. madde $m = |T|$ ile uygulanır.

3. Grup 2 kat geçişliyse @exr:onan-two-transitive alıştırmasını kullanın. Derece bir asalsa @exr:onan-squarefree alıştırmasını kullanın. Varsayım yalnızca köşegen tip için gerekir.
:::

::: solution exr:onan-trivial-twist
1. Aşikâr $\varphi$ için koşul, $b \in L$ için $f(ab) = f(a)$'dır. Demek ki $f$ her $r_iL$ yan kümesi üzerinde sabittir ve $f \mapsto (f(r_1), \dots, f(r_k))$ taban grubundan $T^k$'ye bir izomorfizmadır. $a \in K$ ve $ar_iL = r_jL$ olsun. O zaman $a^{-1}r_j \in r_iL$'dir, bu yüzden $(a \cdot f)(r_j) = f(a^{-1}r_j) = f(r_i)$ olur. Demek ki $a$, $i$ yerindeki terimi $j$ yerine götürür.
2. $N$ taban grubu olsun. Sabit fonksiyonlar $N$'nin bir $J \cong T$ alt grubunu oluşturur ve $K$, $J$'yi merkezler. $k \ge 2$ ise $1 \ne J \ne N$'dir ve $J$, $K$-değişmezdir. $k = 1$ ise $J = N$'nin $1$ ve $N$'den farklı bir alt grubunu alın. İki durumda da @lem:onan-maximal-invariant lemmasının 3. maddesi gereğince $G$ ilkel değildir.
:::

::: solution exr:onan-agl-maximal
*Grup $A_8$'in içindedir.* Bir $v \ne 0$ vektörüyle öteleme dört transpozisyonun çarpımıdır, bu yüzden çift permütasyondur. Satır işlemleriyle $\mathrm{GL}_3(2)$'deki her matris, bir koordinatı bir başkasına ekleyen $E$ matrislerinin bir çarpımıdır. Böyle bir $E$ dönüşümü bir koordinatı 0 olan dört vektörü sabit bırakır ve öbür dördünün yerlerini çiftler hâlinde değiştirir. Demek ki o da çift permütasyondur.

*$A_8$'de maksimaldir.* $|\mathrm{AGL}_3(2)| = 8 \cdot 168 = 1344$'tür ve $A_8$ içindeki indeks $20\,160/1344 = 15$'tir. $J$, $\mathrm{AGL}_3(2) < J < A_8$ olan bir grup olsun. $J$'nin $A_8$ içindeki indeksi 15'in $1$ ve 15'ten farklı bir bölenidir, bu yüzden 3 ya da 5'tir. $A_8$ basit grubu $J$'nin yan kümeleri üzerinde sadık olarak etki eder. Demek ki $20\,160 \le 5!$ olurdu ve bu yanlıştır.

$S_8$'de maksimal değildir, çünkü arada $A_8$ vardır.
:::

::: solution exr:onan-random-pairs
`Small` programında 5'ten 12'ye kadar olan derecelerin bütün ilkel gruplarının üreteçleri vardır. 9'dan 12'ye kadar olan dereceler için 11, 9, 8 ve 6 sayıları [@oeisa000019] ile aynıdır ve tipleri `Find` verir. Geriye kalan görev, bir $P$ grubunun bir eşleniğinin $a$ ve $b$ permütasyonlarını içerip içermediğine karar vermektir. Bu, $gag^{-1} = c$ ve $gbg^{-1} = d$ olan $c, d \in P$ ve $g \in S_n$ bulunması demektir.

Bütün $g$'leri denemek çok uzun sürer. Ama bir ikili bir normal biçime getirilebilir. Bir $x$ noktasından başlayın ve noktaları, $a$ ve $b$'nin onlara ulaştığı sırayla numaralayın. Bu numaralarla yazılan iki permütasyon yalnızca, eşleme farkıyla, ikiliye ve $x$'in seçimine bağlıdır. Bir yörüngedeki bütün $x$'ler üzerinden en küçük metin yörüngeyi betimler.

```go file=examples/A15/onan/pairs.go region=form
// follow numbers the points of the orbit of x under a and b in the order in
// which a and b reach them, and describes a and b in these numbers. It stops
// when the text differs from the start of want, if want is not empty.
func follow(a, b perm.Perm, x int, want []byte) (orbit []int, text []byte) {
    at := make([]int, len(a)) // the number of a point plus 1
    at[x] = 1
    orbit = append(orbit, x)
    for i := 0; i < len(orbit); i++ {
        for _, y := range [2]int{a[orbit[i]], b[orbit[i]]} {
            if at[y] == 0 {
                orbit = append(orbit, y)
                at[y] = len(orbit)
            }
            text = append(text, byte('A'+at[y]))
            if n := len(text); len(want) > 0 && (n > len(want) || text[n-1] != want[n-1]) {
                return orbit, nil
            }
        }
    }
    return orbit, text
}

// Form returns a text that is the same for the pairs (a, b) and (c, d) of
// permutations if and only if one g has gag^{-1} = c and gbg^{-1} = d. It
// keeps the smallest description of each orbit.
func Form(a, b perm.Perm) string {
    var orbits []string
    done := make([]bool, len(a))
    for x := range a {
        if done[x] {
            continue
        }
        orbit, best := follow(a, b, x, nil)
        for _, y := range orbit {
            done[y] = true
            if _, s := follow(a, b, y, nil); string(s) < string(best) {
                best = s
            }
        }
        orbits = append(orbits, string(best))
    }
    slices.Sort(orbits)
    return strings.Join(orbits, "|")
}
```

`Finder` tipi, $(a, b)$'nin biçimini $P$'deki $(c, d)$ ikililerinin biçimleriyle karşılaştırır. Yalnızca devir tipleri aynı olan ikililer gerekir ve $c$ yalnızca $P$'nin eşlenik sınıflarının temsilcilerini tarar. Tabloda, derecesi 8 olan 20 000 rastgele ikili için sonuç vardır.

| Grup | Tip | İkililer |
| --- | --- | --- |
| $\mathrm{AGL}_1(8)$ | afin | 9 |
| $\mathrm{A\Gamma L}_1(8)$ | afin | 69 |
| $\mathrm{AGL}_3(2)$ | afin | 572 |
| $\mathrm{PSL}_2(7)$ | hemen hemen basit | 38 |
| $\mathrm{PGL}_2(7)$ | hemen hemen basit | 168 |

Bu sayılar için bir sağlama vardır. $R$, $P$'nin $S_n$ içindeki normalleyeni olsun. $P$'nin eşleniklerinin sayısı $n!/|R|$'dir ve her biri rastgele bir ikiliyi $(|P|/n!)^2$ olasılıkla içerir. Demek ki ikiliyi içeren eşleniklerin ortalama sayısı $|P|^2/(|R| \, n!)$'dir. $\mathrm{PGL}_2(7)$ için bu $336/40\,320 = 1/120$, yani 20 000 ikiliden yaklaşık 167'sidir. $\mathrm{AGL}_3(2)$ için $1/30$, yani yaklaşık 667'dir. Burada bazı ikililer birkaç eşleniğin içindedir, bu yüzden daha az ikili bulunur.
:::

::: solution exr:onan-lean-goursat
1. @lem:onan-goursat lemmasındaki $A_0$ ve $B_0$ grupları normaldir, bu yüzden her biri ya aşikârdır ya da bütün çarpandır. $A/A_0 \cong B/B_0$ olduğundan iki durum vardır. Ya $A_0 = A$ ve $B_0 = B$'dir ve o zaman $D = A \times B$'dir. Ya da $A_0 = 1$ ve $B_0 = 1$'dir ve o zaman $D$, $\theta$'nın grafiğidir.
2. Lean'deki ispat $A_0 = A$ ve $B_0 = B$ durumlarını ayrı ayrı ele alır ve bölüm gruplarının izomorfizmasını kullanmaz.

```lean
import Mathlib

/-- A subgroup of a product of two simple groups that maps onto both factors is
the whole product or the graph of an isomorphism. -/
theorem goursat_simple {A B : Type*} [Group A] [Group B] [IsSimpleGroup A]
    [IsSimpleGroup B] (D : Subgroup (A × B))
    (hA : Function.Surjective (Prod.fst ∘ D.subtype))
    (hB : Function.Surjective (Prod.snd ∘ D.subtype)) :
    D = ⊤ ∨ ∃ e : A ≃* B, D = e.toMonoidHom.graph := by
  -- `D.goursatFst` is the group A_0 of the lemma, and `D.goursatSnd` is B_0.
  have hA₀ : D.goursatFst.Normal := Subgroup.normal_goursatFst hA
  have hB₀ : D.goursatSnd.Normal := Subgroup.normal_goursatSnd hB
  rcases hA₀.eq_bot_or_eq_top with h | h
  · rcases hB₀.eq_bot_or_eq_top with h' | h'
    · -- Both are trivial, so both projections are injective.
      right
      refine Subgroup.exists_mulEquiv_eq_graph ⟨?_, hA⟩ ⟨?_, hB⟩
      · rintro ⟨⟨a, b⟩, hx⟩ ⟨⟨a', b'⟩, hy⟩ (rfl : a = a')
        have : b⁻¹ * b' ∈ D.goursatSnd := by
          simpa [Subgroup.mem_goursatSnd] using D.mul_mem (D.inv_mem hx) hy
        rw [h', Subgroup.mem_bot, inv_mul_eq_one] at this
        simp [this]
      · rintro ⟨⟨a, b⟩, hx⟩ ⟨⟨a', b'⟩, hy⟩ (rfl : b = b')
        have : a⁻¹ * a' ∈ D.goursatFst := by
          simpa [Subgroup.mem_goursatFst] using D.mul_mem (D.inv_mem hx) hy
        rw [h, Subgroup.mem_bot, inv_mul_eq_one] at this
        simp [this]
    · -- B_0 = B, so D contains 1 × B, and D is the whole product.
      left
      refine eq_top_iff.2 fun ⟨a, b⟩ _ => ?_
      obtain ⟨⟨⟨a', b'⟩, hx⟩, (rfl : a' = a)⟩ := hA a
      have : b'⁻¹ * b ∈ D.goursatSnd := h' ▸ Subgroup.mem_top _
      simpa using D.mul_mem hx (Subgroup.mem_goursatSnd.1 this)
  · left
    refine eq_top_iff.2 fun ⟨a, b⟩ _ => ?_
    obtain ⟨⟨⟨a', b'⟩, hx⟩, (rfl : b' = b)⟩ := hB b
    have : a'⁻¹ * a ∈ D.goursatFst := h ▸ Subgroup.mem_top _
    simpa using D.mul_mem hx (Subgroup.mem_goursatFst.1 this)
```
:::
