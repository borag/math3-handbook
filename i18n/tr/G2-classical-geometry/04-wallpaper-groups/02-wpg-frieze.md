---
title: Yedi friz grubu
source: content/G2-classical-geometry/04-wallpaper-groups/02-wpg-frieze.md
source_hash: "e27a0165"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir duvardaki kenar süsü, kumdaki bir sıra ayak izi ve bir Yunan tapınağının üst kısmındaki süs tek bir doğrultuda tekrar eder. @fig:wpg-friezes, her biri tek bir bayrağın kopyalarından oluşan yedi kenar süsü gösteriyor. Bazıları ters çevrilebilir, bazılarında yarım dönüş vardır, bazılarında da kayan yansıma vardır. Başka tür olmadığını göstereceğiz.

::: figure fig:wpg-friezes {fig=g2-wpg-friezes width=0.95}
Yedi friz grubu. Her satır, bir bayrağın grup altındaki yörüngesidir. Solda Conway'in adları var. Sağda uluslararası ad ve orbifold imzası var. Gri bayraklar, renkli bayrakların ayna görüntüleridir.
:::

::: definition def:wpg-frieze-group (Friz grubu)
Öteleme vektörlerinin kümesi, $\mathbf{u} \ne 0$ bir vektör olmak üzere $\Lambda = \mathbb{Z}\mathbf{u}$ olan, ayrık bir $G$ izometri grubuna **friz grubu** (frieze group) denir.
:::

::: lean def:wpg-frieze-group
:::

@fig:wpg-friezes içindeki en üst satırın grubu $\tau_{(1, 0)}$ tarafından üretilir. Bu bir friz grubudur. @ex:wpg-chessboard içindeki satranç tahtasının grubu bir friz grubu değildir, çünkü birbirinden bağımsız iki ötelemesi vardır. @thm:ipl-leonardo içindeki sonlu gruplar da friz grubu değildir.

$G$ bir friz grubu olsun. $G$'ye, $k > 0$ ve $Q$ bir dönme matrisi olmak üzere $\mathbf{u}$'yu $(1, 0)$'a götüren bir $x \mapsto kQx$ benzerlik dönüşümüyle eşleme uygularız. @prop:ipl-conjugation gereğince eşlenik grup yine bir izometri grubudur ve ötelemeleri $\tau = \tau_{(1, 0)}$'nun katlarıdır. Bu yüzden bundan sonra $\Lambda = \mathbb{Z}(1, 0)$ alırız. @prop:ipl-o2 içindeki gibi, $x$ eksenine ve $y$ eksenine göre yansıma matrislerini $S_0 = \operatorname{diag}(1, -1)$ ve $S_{\pi/2} = \operatorname{diag}(-1, 1)$ diye yazarız.

@prop:wpg-point-group-acts gereğince $G_0$ içindeki her $A$, $\Lambda$'yı $\Lambda$ üzerine götürür, dolayısıyla $A(1, 0) = (\pm 1, 0)$ olur. $O(2)$ içinde bu özelliği taşıyan matrisler $I$, $-I$, $S_0$ ve $S_{\pi/2}$'dir. Bunlar dört elemanlı bir $V$ grubu oluşturur. $G_0$, bu grubun $\{I\}$, $\{I, -I\}$, $\{I, S_0\}$, $\{I, S_{\pi/2}\}$ ve $V$ olmak üzere beş alt grubundan biridir. Şimdi her matrise sahip elemanları bulalım.

- $h(x) = -x + b$ elemanı, $b/2$ noktası etrafında yarım dönüştür.
- $r(x) = S_{\pi/2}x + b$ elemanı için $r^2 = \tau_{S_{\pi/2}b + b} = \tau_{(0, 2b_2)}$ olur. Bu yalnızca $b_2 = 0$ ise $T$ içindedir. O zaman $r$, $x = b_1/2$ düşey doğrusuna göre yansımadır.
- $s(x) = S_0 x + b$ elemanı için $s^2 = \tau_{(2b_1, 0)}$ olur, dolayısıyla $2b_1$ bir tam sayıdır. $b_1$ bir tam sayı ise $\tau^{-b_1}s$, $y = b_2/2$ yatay doğrusuna göre yansımadır. $b_1$ bir tam sayı artı $1/2$ ise $s$, bu doğru boyunca bir kayan yansımadır ve $S_0$ matrisli hiçbir eleman yansıma olmaz.

::: theorem thm:wpg-seven-friezes (Yedi friz grubu) {lean="none: the proof is long and is left to a later pass"}
Her friz grubu, bir benzerlik dönüşümüyle tablodaki yedi gruptan tek birine eşleniktir. Tablodaki her grup, $\tau = \tau_{(1, 0)}$ ve son sütundaki dönüşümler tarafından üretilir.

| Ad | Uluslararası | Orbifold | $G_0$ | $\tau$ dışındaki üreteçler |
| --- | --- | --- | --- | --- |
| sekme | p1 | $\infty\infty$ | $\{I\}$ | yok |
| adım | p11g | $\infty\times$ | $\{I, S_0\}$ | $x \mapsto S_0 x + (1/2, 0)$ |
| yan yürüyüş | p1m1 | ${*}\infty\infty$ | $\{I, S_{\pi/2}\}$ | $x \mapsto S_{\pi/2} x$ |
| dönen sekme | p2 | $22\infty$ | $\{I, -I\}$ | $x \mapsto -x$ |
| dönen yan yürüyüş | p2mg | $2{*}\infty$ | $V$ | $x \mapsto S_{\pi/2} x$, $x \mapsto S_0 x + (1/2, 0)$ |
| sıçrama | p11m | $\infty{*}$ | $\{I, S_0\}$ | $x \mapsto S_0 x$ |
| dönen sıçrama | p2mm | ${*}22\infty$ | $V$ | $x \mapsto S_{\pi/2} x$, $x \mapsto S_0 x$ |
:::

::: proof
İlk eşlemeden sonra $\Lambda = \mathbb{Z}(1, 0)$ olur ve @prop:wpg-exact-sequence gereğince $G$, $\tau$ ile $G_0$'ın her matrisi için bir elemandan üretilir. $\tau_{\mathbf{c}}$ ötelemesiyle yapılan bir eşleme daha $\tau$'yu korur ve @prop:ipl-conjugation gereğince her merkezi, ayna ve kayma eksenini $\mathbf{c}$ kadar kaydırır. Beş nokta grubunu sırayla ele alırız.

$G_0 = \{I\}$: o zaman $G = \langle \tau \rangle$ olur, yani **sekme** (hop).

$G_0 = \{I, -I\}$: $G$'de bir yarım dönüş vardır. Merkezini $O$'ya kaydırın. O zaman $G$, $\tau$ ve $x \mapsto -x$ tarafından üretilir, yani **dönen sekme** (spinning hop).

$G_0 = \{I, S_{\pi/2}\}$: $G$'de bir düşey doğruya göre yansıma vardır. Doğruyu $y$ eksenine kaydırın. Bu, **yan yürüyüş** (sidle) grubunu verir.

$G_0 = \{I, S_0\}$: $G$'de yatay eksenli bir yansıma ya da kayan yansıma vardır ve $b_1 = 0$ ya da $b_1 = 1/2$ olan bir $S_0 x + b$ elemanı bulunur. Ekseni $x$ eksenine kaydırın, böylece $b_2 = 0$ olur. $b_1 = 0$ ile bu **sıçrama** (jump), $b_1 = 1/2$ ile **adım** (step) olur.

$G_0 = V$: yukarıdaki listeye göre $G$'de bir düşey doğruya göre yansıma vardır. Onu $y$ eksenine kaydırın. Düşey bir öteleme $y$ eksenini korur, bu yüzden $S_0$ matrisli elemanların yatay eksenini de $x$ eksenine kaydırabiliriz. Daha önceki gibi $G$, $x \mapsto S_0 x$ (**dönen sıçrama**, spinning jump) ya da $x \mapsto S_0 x + (1/2, 0)$ (**dönen yan yürüyüş**, spinning sidle) elemanını içerir.

Bu yedi grup birbirine eşlenik değildir. $x \mapsto kQx + \mathbf{c}$ benzerlik dönüşümü doğrusal kısımlara $Q$ ile eşleme uygular, yansımaları yansımalara, kayan yansımaları kayan yansımalara götürür. $\Lambda$'nın doğrultusunu yeni $\Lambda$'nın doğrultusuna götürür, dolayısıyla bir ayna ya da kayma ekseni ile ötelemeler arasındaki açıyı korur. Nokta grubu, yansıma matrislerinin $\Lambda$'ya göre doğrultusuyla birlikte, adım ile sıçrama ve dönen yan yürüyüş ile dönen sıçrama çiftleri dışında bütün grupları birbirinden ayırır. Bu iki çiftin her birinde ikinci grupta yatay bir doğruya göre yansıma vardır, birincisinde yoktur.
:::

Sekme, adım, yan yürüyüş, sıçrama adları ve onların dönen biçimleri Conway, Burgiel ve Goodman-Strauss'un kitabından [@conway2008] alınmıştır. Bu adlar, kenar süsü boyunca yürüyen bir kişinin ayak izlerini anlatır. Uluslararası adlar şöyle okunur: önce p harfi, sonra kenar süsüne dik doğrultudaki simetri, sonra kenar süsü boyunca bir doğrultudaki simetri. Burada $m$ ayna, $g$ kayma ekseni, $1$ hiçbir şey ve $2$ yarım dönüştür. Orbifold imzası, @sec:wpg-recognize kısmının konusudur.

::: example ex:wpg-frieze-zigzag (Zikzak bir kenar süsü)
Bütün tam sayılar $k$ için $(k, 0)$ noktasından $(k + 1/2, 1)$ noktasına ve $(k + 1/2, 1)$ noktasından $(k + 1, 0)$ noktasına giden doğru parçalarından oluşan kenar süsünü, yani bir zikzakı alın. Ötelemeler $\tau$'nun kuvvetleridir. Tepelerden ve diplerden geçen $x = k/2$ düşey doğruları aynadır, dolayısıyla $S_{\pi/2} \in G_0$ olur. Bir doğru parçasının orta noktası $(1/4, 1/2)$ etrafındaki yarım dönüş, o parçayı kendisine ve zikzakı kendisine götürür, dolayısıyla $-I \in G_0$ olur. O zaman $G_0 = V$ olur. $(x, y) \mapsto (x + 1/2, 1 - y)$ dönüşümü her $(k, 0)$ dibini $(k + 1/2, 1)$ tepesine, her tepeyi bir dibe götürür. Dolayısıyla zikzakı kendisine götürür. Bu, $y = 1/2$ doğrusu boyunca bir kayan yansımadır. $S_0$ matrisli öteki elemanlar, bu kayan yansımanın ardından $\tau$'nun bir kuvvetinin uygulanmasıdır. Bu yüzden her biri bir tam sayı artı $1/2$ kadar kayar ve hiçbiri yansıma değildir. Dolayısıyla grup, dönen yan yürüyüş p2mg'dir.
:::

::: pitfall pit:wpg-frieze-isomorphic
Yedi friz grubu, eşleniklik farkıyla yedi gruptur, izomorfizma farkıyla değil. Soyut gruplar olarak sekme ve adım ikisi de sonsuz devirlidir: adım, $\gamma^2 = \tau$ olan kayan yansıması $\gamma$ tarafından üretilir. Yan yürüyüş, dönen sekme ve dönen yan yürüyüşün hepsi sonsuz dihedral gruba izomorftur. Sınıflandırma, bir grubun düzlemde durabileceği biçimleri sayar, soyut grupları değil.
:::

::: check chk:wpg-frieze
1. $\ldots$ D D D $\ldots$ harflerinin bir sırada dizildiği kenar süsü hangi friz grubuna sahiptir?
2. $\ldots$ N N N $\ldots$ kenar süsü hangi friz grubuna sahiptir?
3. $x \mapsto S_0 x + (1/3, 0)$, $\Lambda = \mathbb{Z}(1, 0)$ olan bir friz grubunda yer alır mı?
:::
