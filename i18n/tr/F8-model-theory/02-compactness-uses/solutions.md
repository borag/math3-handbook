---
title: Çözümler
source: content/F8-model-theory/02-compactness-uses/solutions.md
source_hash: "8cd8b367"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cpct-opening
1. Üç köşe için üç cümle ve üç ayrıtın her biri için üç cümle. Bu $3 + 9 = 12$ eder.
2. Hayır. Cümleler iki renkli bir köşeye izin verir. İspat böyle bir köşeye renklerinin en küçüğünü verir.
3. @thm:cpct-de-bruijn-erdos gereğince bütün çizgenin 3 renkle bir boyaması vardır. 2 renkle boyaması yoktur, çünkü bu, sonlu alt çizge için de bir boyama verirdi. Demek ki en az renk sayısı üçtür.
:::

::: answer chk:cpct-method
1. $X$'in farklı elemanlarının modelde farklı değerleri olmasını sağlarlar. Onlar olmadan model, karşılaştırılamaz $x$ ve $y$ için $c_x$ ile $c_y$'ye aynı değeri verebilir. O zaman ne $x <' y$ ne de $y <' x$ olur ve $X$ üzerindeki sıralama doğrusal olmaz.
2. Yeni bir $(u, w)$ ikilisinde $u = w$ olsaydı $y \leq w = u \leq x$, dolayısıyla $y \leq x$ olurdu, ama $x$ ve $y$ karşılaştırılamazdır. Bağıntı geçişlidir de. $(u, w)$ yeni ve $w < w'$ ise $y \leq w'$ olur ve $(u, w')$ yenidir. $u' < u$ durumu benzerdir. Yeni $(u, w)$ ve $(w, w')$ ikilileri art arda gelemez, çünkü bu $y \leq w \leq x$ verir.
3. $A \neq B$ için $n$, iki kümeden tam olarak birinin içinde olan en küçük sayı olsun. $n \in B$ ise $A$'yı $B$'nin önüne koyun. Bu, sıfır ve birlerden oluşan dizilerin, farklı oldukları ilk yere göre sıralamasıdır, dolayısıyla doğrusaldır. $A \subseteq B$ ve $A \neq B$ ise $n \in B$ olur, demek ki $A$ $B$'den önce gelir.
:::

::: answer chk:cpct-ordered-groups
1. Hayır. $(0, 1)$ elemanı birim eleman değildir, ama bu elemanın iki katı $(0, 0)$'dır. Demek ki grup burulmasız değildir.
2. İki. Ya $1 > 0$'dır ve o zaman @lem:cpct-cone lemmasının 1. özelliği gereğince bütün $n \geq 1$ doğal sayıları pozitiftir, ya da $-1 > 0$'dır ve o zaman sıralama ters sıralamadır.
3. $n > 0$ olan bütün ikililer ve $m > 0$ olan $(m, 0)$ ikilileri. Doğru burada $n = 0$'dır. Grubun başka noktalarını da içerir ve bunların yarısı pozitiftir. Demek ki orijinden geçen bir doğru sıralamayı tam olarak betimlemez.
:::

::: answer chk:cpct-universal
1. $\{\cdot, {}^{-1}, 1\}$ dilinde evrenseldir: aksiyomlar, başlarında evrensel niceleyiciler bulunan denklemlerdir. $\{\cdot\}$ dilinde değildir. Bu dilde $\mathbb{N}$ kümesi toplamsal $\mathbb{Z}$ grubunun bir alt yapısıdır ve bir grup değildir.
2. Boş olmayan bütün kümeler. Boş olmayan her küme sonsuz bir kümenin bir alt kümesidir, dolayısıyla @thm:cpct-universal-part gereğince $T_\forall$'un bir modelidir.
3. Evet. $\mathfrak{K}$, $T_\forall$'un bir modeli olsun. $T$'nin bir $\mathfrak{N}$ modelinin bir alt yapısıdır. $T$ tam olduğundan $\mathfrak{N} \equiv \mathfrak{M}$ olur. @cor:mstr-common-extension gereğince $\mathfrak{N}$'nin, $\mathfrak{M}$'nin bir elemanter genişlemesi içine bir elemanter gömmesi vardır. Bunu $\mathfrak{K}$'ye kısıtlayın.
:::

::: answer chk:cpct-inductive
1. Birincisi, en küçük eleman için bir $c$ sabitiyle: $\forall x \, (c = x \vee c < x)$. Yalnızca $<$ bulunan dilde $\exists\forall$ biçimindedir. Üçüncüsü $\forall x \, \exists y \, (y \cdot y = x)$'tir. İkincisi hiçbir biçimde birinci mertebeden bir cümle değildir. Kompaktlık gereğince, her $n$ için en az bir elemanının en az $n$ öncülü olan modelleri bulunan bir teorinin, sonsuz sayıda öncülü olan bir elemanı bulunan bir modeli de vardır.
2. @lem:cpct-sandwich ispatının ikinci yarısında. $\forall y \, \neg \theta(m, y)$ $\mathfrak{M}$ içinde doğru olsaydı $\Sigma$ içinde olurdu ve bu yüzden $\mathfrak{N}$ içinde doğru olurdu; bu $\mathfrak{N} \models \theta(m, n)$ ile çelişir. Atomik diyagram bu cümleyi içermez.
3. Evet. Yapının $n$ elemanı olsun. $T$ teorisinin bütün modellerinin $n$ elemanı vardır. Böyle modellerden oluşan bir zincirde bütün üyelerin evreni aynıdır ve evreni aynı olan bir alt yapı aynı yapıdır. Demek ki birleşim zincirin bir üyesidir. O zaman @thm:cpct-chang-los-suszko uygulanır.
:::

::: answer chk:cpct-joint
1. $\mathcal{L}_2$ dilinde. $\mathfrak{N}_i$'lerin birleşimi $T_2$'nin bir modeli olmalıdır ve @thm:mstr-elementary-chain bunu yalnızca $T_2$'nin tam dilinde elemanter olan bir zincir için verir.
2. O zaman $T_0$, ortak dilde tam bir teoridir. $T_1$'in ve $T_2$'nin bütün cümleleri $T_0$'dan çıkar, çünkü her $T_i$'nin bir modeli vardır ve bu model $T_0$'ı sağlar. Demek ki $T_0$'ın her modeli $T_1 \cup T_2$'nin bir modelidir ve teorem yeni bir şey söylemez.
3. Evet. Ortak dil boştur. $T_0$ evrenin sonsuz olduğunu söylesin. Boş dilde bu teori tamdır, çünkü sayılabilir sonsuz herhangi iki küme izomorftur ve her sonsuz modelin sayılabilir sonsuz bir elemanter alt yapısı vardır. $T_0$'ı $T_1$'e ve $T_2$'ye ekleyin ve @thm:cpct-robinson teoremini kullanın.
:::

::: answer chk:cpct-beth
1. $\forall x \, \neg P(x)$ cümlesi, yani $\sigma$'nın kendisi. Yalnızca ortak $P$ sembolünü kullanır ve boş kümenin bir alt kümesi boştur.
2. Sol yan için $\mathcal{L} \cup \{R, c\}$ dilini, sağ yan için $\mathcal{L} \cup \{R', c\}$ dilini. Ortak kısım $\mathcal{L} \cup \{c\}$'dir.
3. $(\mathbb{N}, <)$ içinde evet: $x = 0$, $\forall y \, \neg (y < x)$'e denktir. $(\mathbb{Z}, <, 0)$ içinde hayır: $x \mapsto x + 1$, $(\mathbb{Z}, <)$'nin $0$'ı yerinden oynatan bir otomorfizmasıdır. Demek ki aynı sıralamanın teorinin modellerine, birinde sabitin değeri $0$, birinde $1$ olan iki zenginleştirmesi vardır.
:::

::: answer chk:cpct-ramsey
1. $x$ ve $y$'nin ikisi de çift ya da ikisi de tekse rakam $0$'dır. Demek ki çift sayılar $0$ rakamı için sonsuz bir homojen kümedir. $1$ rakamı için böyle bir küme yoktur: üç sayı arasından ikisinin paritesi aynıdır.
2. İki yerde: $k = 1$ için ve bir $d$ renginin sonsuz sayıda $i$ için $d_i$'ye eşit olduğu yerde. $X_i$'den $X_{i + 1}$'e geçiş adımı da onu tümevarım hipotezi aracılığıyla kullanır.
3. Noktaları bir çembere koyun. Beş komşu ikilisine bir rengi, öbür beş ikiliye ikinci rengi verin. Her renk sınıfı beş köşeli bir döngüdür ve üçgeni yoktur.
:::

::: answer chk:cpct-indiscernibles
1. $(\mathbb{Q}, <)$ içinde evet, çünkü dizi artandır. $(\mathbb{Q}, <, +)$ içinde hayır: $x_1 + x_1 = x_2$, $(1, 2)$ için doğru, $(1, 3)$ için yanlıştır.
2. Evet, çünkü her $\mathcal{L}(A')$-formülü bir $\mathcal{L}(A)$-formülüdür. Hiçbir $a_i$ üyesi $A$ içinde değildir: $x = a_i$ formülünün parametresi $A$ içinde olurdu ve formül $a_i$ için doğru olurdu. Demek ki bütün üyeler için doğru olurdu ve üyeler eşit olurdu.
3. Her $\varphi_s$ için, $k$ elemanlı bir kümenin rengi $\varphi_s$'nin kümenin ilk $n_s$ elemanı için doğruluğuna karar vermelidir. $k < n_s$ ise böyle elemanlar yoktur.
:::

## Alıştırmalar

::: solution exr:cpct-coprime
1. Asal sayılar. Farklı iki asal sayının ortak bir asal çarpanı yoktur. Bir boyamada bu sonsuz kümenin köşelerinin hepsinin rengi farklı olmak zorundadır, dolayısıyla sonlu sayıda renk yetmez.
2. İlk $k + 1$ asal sayı $2, 3, 5, \dots$ ve aralarındaki bütün ayrıtlar.
3. Her $n \geq 1$ için $n$ köşeli bir $V_n$ kümesi alın ve içindeki bütün ikilileri birleştirin. $V_n$'ler ayrık olsun ve aralarında ayrıt bulunmasın. Bütün ikilileri birleştirilmiş bir küme tek bir $V_n$'nin içindedir, dolayısıyla sonludur. $k$ renkle bir boyama $V_{k + 1}$ üzerinde olanaksızdır.
:::

::: solution exr:cpct-five-cycle
1. $i = 1, \dots, 5$ için $P_1(c_i) \vee P_2(c_i) \vee P_3(c_i)$'yi alın. Her $\{i, j\}$ ayrıtı ve her $s \leq 3$ rengi için $\neg (P_s(c_i) \wedge P_s(c_j))$'yi alın. $5 + 5 \cdot 3 = 20$ cümle vardır.
2. 30 tanedir. $a_n$, $n$ köşeli bir döngünün 3 renkle boyamalarının sayısı olsun. $n$ köşeli bir yolun $3 \cdot 2^{n - 1}$ boyaması vardır. Bunların bazılarında ilk ve son köşenin renkleri farklıdır; bunlar döngünün boyamalarıdır. Öbürlerinde iki ucun rengi aynıdır. İki ucu birbirine yapıştırırsak $n - 1$ köşeli döngünün boyamalarını elde ederiz. Demek ki $n \geq 4$ için $a_n = 3 \cdot 2^{n - 1} - a_{n - 1}$ olur. $a_3 = 6$'dan $a_4 = 24 - 6 = 18$ ve $a_5 = 48 - 18 = 30$ elde ederiz.
3. $\mathfrak{M}$ bir model olsun. $c_1$'in değeri $P_1$ ya da $P_2$ içindedir; diyelim $P_1$ içinde. O zaman $c_2$ $P_1$ içinde değildir, dolayısıyla $P_2$ içindedir. Aynı biçimde $c_3$ $P_1$, $c_4$ $P_2$ ve $c_5$ $P_1$ içindedir. Ama $\{5, 1\}$ bir ayrıttır, dolayısıyla $c_5$ ve $c_1$'in ikisi birden $P_1$ içinde değildir. Öbür durum, renkler yer değiştirerek, aynıdır.
:::

::: solution exr:cpct-two-orders
1. Sözlük sıralaması: $(-1, 2) < (0, 0) < (0, 1) < (1, -1) < (1, 0)$. $\alpha = \sqrt{2}$ için $m\sqrt{2} + n$ sayılarını karşılaştırın. Bunlar $(0, 0)$ için $0$, $(1, -1)$ için yaklaşık $0.41$, $(-1, 2)$ için yaklaşık $0.59$, $(0, 1)$ için $1$ ve $(1, 0)$ için yaklaşık $1.41$'dir. Demek ki
$$ (0, 0) < (1, -1) < (-1, 2) < (0, 1) < (1, 0) . $$

2. Sözlük sıralamasının en küçük pozitif elemanı $(0, 1)$'dir. Öbür sıralamanın yoktur. $k \geq 1$ için $(\sqrt{2} - 1)^k$ sayıları, $m, n$ tam sayı olmak üzere $m\sqrt{2} + n$ biçimindedir, pozitiftir ve $0$'a yaklaşır.
3. Her irrasyonel $\alpha$ bir $P_\alpha$ sıralaması verir. $\alpha < \beta$ irrasyonelse $\alpha < \frac{p}{q} < \beta$ ve $q \geq 1$ olan bir $\frac{p}{q}$ rasyonel sayısı vardır. $(q, -p)$ elemanı için $q\alpha - p < 0 < q\beta - p$ olur. Demek ki $P_\beta$ içindedir ve $P_\alpha$ içinde değildir. Farklı irrasyonel sayılar farklı sıralamalar verir ve irrasyonel sayılar sayılamaz sayıdadır.
:::

::: solution exr:cpct-universal-axioms
*Kısmi sıralamalar*: $\forall x \, \neg (x < x)$ ve $\forall x \, \forall y \, \forall z \, (x < y \wedge y < z \to x < z)$.

*Üçgensiz çizgeler*: $\forall x \, \neg E(x, x)$, $\forall x \, \forall y \, (E(x, y) \to E(y, x))$ ve $\forall x \, \forall y \, \forall z \, \neg (E(x, y) \wedge E(y, z) \wedge E(z, x))$.

*2 renkle bir boyaması olan çizgeler*: ilk iki çizge aksiyomu ve tek sayı olan her $n \geq 3$ için şu cümle:
$$ \gamma_n = \forall x_1 \cdots \forall x_n \, \neg \bigl( E(x_1, x_2) \wedge \dots \wedge E(x_{n - 1}, x_n) \wedge E(x_n, x_1) \bigr) . $$
Bu cümle, tek sayı olan $n$ uzunluğunda kapalı bir yürüyüş bulunmadığını söyler. Bir yürüyüş boyunca 2 renkle bir boyamanın renkleri her adımda değişir, dolayısıyla aksiyomlar 2 renkle bir boyaması olan bir çizgede doğrudur. Tersine, doğru olsunlar. Her bağlantılı parçada bir $v$ köşesi seçin ve $w$'yi $v$'ye uzaklığının paritesiyle boyayın. İki komşu $w$ ve $w'$'nün paritesi aynı olsaydı $v$'den $w$'ye ve $w'$'den $v$'ye en kısa yürüyüşler ile bu ayrıt, uzunluğu tek sayı olan kapalı bir yürüyüş verirdi. Uzunluğu en az 3'tür, çünkü bir çizgenin uzunluğu 1 olan kapalı yürüyüşü yoktur.

Yalnızca son durumda sonlu bir liste yetmez. Sonlu bir listenin modellerinin bu çizgeler olduğunu varsayalım ve $\varphi$ listenin tümel evetlemesi olsun. Kompaktlık gereğince $\varphi$, çizge aksiyomlarından ve $\gamma_n$'lerin sonlu sayıda tanesinden, diyelim $n \leq N$ olanlardan çıkar. Köşe sayısı, $m > N$ koşulunu sağlayan bir tek sayı olan bir döngü alın. Döngüyü dolaşmayan kapalı bir yürüyüş iki yönde eşit sayıda adım atar, dolayısıyla uzunluğu çift sayıdır. Demek ki uzunluğu tek sayı olan kapalı bir yürüyüş döngüyü dolaşmak zorundadır ve uzunluğu en az $m$'dir. Demek ki döngü çizge aksiyomlarını ve $n \leq N$ için $\gamma_n$'yi sağlar, dolayısıyla $\varphi$'yi de sağlar. Ama 2 renkle boyaması yoktur.
:::

::: solution exr:cpct-marriage
1. *Sonlu durum.* Erkeklerden oluşan sonlu bir $B_0$ kümesinin büyüklüğü üzerinde, bütün kız kümeleri için aynı anda, tümevarım yaparız. İddia şudur: her $k$ için $B_0$ içindeki herhangi $k$ erkek birlikte kızların en az $k$ tanesini tanıyorsa, $B_0$ üzerinde, her $b$, $f(b)$'yi tanıyacak biçimde birebir bir $f$ dönüşümü vardır. $B_0 = \emptyset$ için yapılacak bir şey yoktur.

   Önce, $1 \leq k < \lvert B_0 \rvert$ için $B_0$ içindeki herhangi $k$ erkeğin en az $k + 1$ kız tanıdığını varsayalım. Bir $b$ erkeğini tanıdığı herhangi bir $g$ kızıyla evlendirin. Öbür erkeklerin herhangi $k$ tanesi $g$'den farklı en az $k$ kız tanır. Demek ki hipotez, $g$ kızı olmadan, onlara uygulanır.

   Değilse $1 \leq s < \lvert B_0 \rvert$ olan, birlikte tam olarak $s$ kız tanıyan $s$ erkeklik bir $S$ kümesi vardır. Hipotez gereğince $S$ içindeki erkekleri evlendirebiliriz ve bu, bu $s$ kızın hepsini kullanır. $B_0 \setminus S$ içindeki erkeklerden $k$ tanesini alın. $S$ ile birlikte en az $s + k$ kız tanırlar, demek ki bu $s$ kızın dışında en az $k$ kız tanırlar. Hipotez $B_0 \setminus S$'ye ve öbür kızlara uygulanır.

   *Sonsuz durum.* $G$ kızların kümesi olsun.

   *Adım 1.* $b \in B$ için $c_b$ ve $g \in G$ için $d_g$ sabitlerini ve ikili bir $R$ yüklemini alın. $R(c_b, d_g)$'yi “$b$, $g$ ile evlenir” diye okuyun.

   *Adım 2.* $b$ tam olarak $g_1, \dots, g_r$ kızlarını tanısın; $k = 1$ durumu gereğince $r \geq 1$'dir. $\Sigma$, her $b \in B$ için $R(c_b, d_{g_1}) \vee \dots \vee R(c_b, d_{g_r})$ cümlesini içersin. $b \neq b'$ ve her $g \in G$ için $\neg (R(c_b, d_g) \wedge R(c_{b'}, d_g))$'yi içersin.

   *Adım 3.* Sonlu bir parça sonlu sayıda erkekten söz eder. $B_0$ bu erkeklerin kümesi olsun.

   *Adım 4.* $f$, $B_0$ üzerinde sonlu durumdan gelen dönüşüm olsun. $B \cup G$ evrenini (ayrık hâle getirerek) alın, her sabit kendi elemanını adlandırsın ve $R$, $b \in B_0$ olan $(b, f(b))$ ikililerinin kümesi olsun. Sonlu parça doğrudur.

   Kompaktlık gereğince $\Sigma$'nın bir $\mathfrak{M}$ modeli vardır. $b \in B$ için, $b$'nin listesinde $\mathfrak{M} \models R(c_b, d_g)$ olan ilk $g$ kızını seçin. İkinci türden cümleler gereğince iki erkek hiçbir zaman aynı kızı seçmez.
2. Herhangi $k$ erkek en az $k$ kız tanır: $b_0$ olmadan tam olarak $k$, $b_0$ ile sonsuz sayıda. Ama $i \geq 1$ olan $b_i$ erkekleri $g_i$ ile evlenmek zorundadır, dolayısıyla $b_0$'a kız kalmaz. “$b_0$, $g_1, g_2, \dots$ kızlarından biriyle evlenir” koşulu birinci mertebeden bir cümle değildir, dolayısıyla Adım 2 başarısız olur.
:::

::: solution exr:cpct-tiles
1. Karolar $t_1, \dots, t_r$ olsun. Her $(x, y) \in \mathbb{Z}^2$ hücresi için bir $c_{x, y}$ sabiti ve her karo için, “hücrede $t_j$ karosu vardır” diye okunan tekli bir $T_j$ yüklemi alın. $\Sigma$ her $(x, y)$ hücresi için şu cümleleri içersin. Birincisi $T_1(c_{x,y}) \vee \dots \vee T_r(c_{x,y})$ tikel evetlemesidir. $i \neq j$ için $\neg (T_i(c_{x,y}) \wedge T_j(c_{x,y}))$'yi alın. $t_i$'nin sağ kenarı ile $t_j$'nin sol kenarının renkleri farklıysa $\neg (T_i(c_{x,y}) \wedge T_j(c_{x+1,y}))$'yi alın. $t_i$'nin üst kenarı ile $t_j$'nin alt kenarının renkleri farklıysa $\neg (T_i(c_{x,y}) \wedge T_j(c_{x,y+1}))$'yi alın.

   Sonlu bir parça sonlu sayıda hücreden söz eder. Bunlar, bir $n$ için $n \times n$ hücrelik bir karenin içindedir. Bu karenin bir döşemesi sonlu parçanın bir modelini verir. Evren $\mathbb{Z}^2$'dir, her sabit kendi hücresini adlandırır ve $T_j$, karenin $t_j$ karosunun bulunduğu hücrelerinin kümesidir. Kompaktlık gereğince $\Sigma$'nın bir modeli vardır ve bu model düzlemin her hücresine, birbirine değen kenarlar uyuşacak biçimde, tam olarak bir karo koyar. F2 aynısını önerme değişkenleriyle ispatlar (@prop:psc-tiling).
2. Evet. Düzlemin bir çeyreği her $n$ için $n \times n$ hücrelik bir kare içerir. Demek ki her kare kaplanabilir ve madde 1 uygulanır.
3. Her $n \in \mathbb{N}$ için sol kenarında $n$ rengi, sağ kenarında $n + 1$ rengi, üstünde ve altında da sabit tek bir renk olan karoyu alın. Bir karenin satırları birbirinden bağımsızdır ve $n$ hücrelik bir satırda $0, 1, \dots, n - 1$ karoları bulunabilir. Düzlemin bir satırında sayı sola doğru her adımda 1 azalır. Bir doğal sayılar dizisi bunu sonsuza kadar sürdüremez.
:::

::: solution exr:cpct-tree-path
$L_n$, köke uzaklığı $n$ olan köşelerin sonlu kümesi olsun. $u$ ve $v$ köşeleri için, $u$ kökten $v$'ye giden yolun üzerindeyse $u \leq v$ yazın. Ağaç sonsuz ve bütün $L_n$'ler sonludur, dolayısıyla uzaklığı istenildiği kadar büyük köşeler vardır. $v \in L_n$ ise $m \leq n$ olan her $L_m$ içinde bir köşe vardır. Demek ki hiçbir $L_n$ boş değildir.

*Adım 1.* Her köşe için bir $c_v$ sabiti ve “$v$ yolun üzerindedir” diye okunan tekli bir $P$ yüklemi alın.

*Adım 2.* Her $n$ için $\Sigma$, $v \in L_n$ olan bütün $P(c_v)$'lerin tikel evetlemesini içersin. Bu sonludur. Ne $u \leq v$ ne de $v \leq u$ olan bütün $u, v$ için $\Sigma$, $\neg (P(c_u) \wedge P(c_v))$'yi içersin.

*Adım 3.* Sonlu bir parça yalnızca bir $N$'ye kadarki düzeylerin tikel evetlemelerinden söz eder.

*Adım 4.* $w \in L_N$ seçin. Evren bütün köşelerin kümesi olsun, $c_v$ $v$'yi adlandırsın ve $P$ bütün $v \leq w$'lerin kümesi olsun. $N$'ye kadar her düzeyde böyle bir köşe vardır ve bunların herhangi ikisi karşılaştırılabilir. Demek ki sonlu parça doğrudur.

Kompaktlık gereğince $\Sigma$'nın bir $\mathfrak{M}$ modeli vardır. $Q$, $\mathfrak{M} \models P(c_v)$ olan $v$'lerin kümesi olsun. Her düzeyde $Q$ içinde bir köşe vardır. Bir düzeydeki farklı iki köşe karşılaştırılamaz, dolayısıyla tam olarak bir köşe vardır; buna $v_n$ diyelim. $v_n$ ve $v_{n + 1}$ köşeleri karşılaştırılabilir, dolayısıyla $v_n$ kökten $v_{n + 1}$'e giden yolun üzerindedir ve bir ayrıtla birleştirilmişlerdir. Demek ki $v_0, v_1, v_2, \dots$ kökten başlayan sonsuz bir yoldur.

Düzeyler sonlu değilse bu yanlıştır. Kökü sonsuz sayıda $w_1, w_2, \dots$ köşesiyle birleştirin ve $w_n$'den $n$ uzunluğunda bir yol başlasın. Kökten başlayan her yol sonludur.
:::

::: solution exr:cpct-free-orderable
$F(X)$, $X$ kümesi üzerindeki serbest grup olsun. @prop:cpct-order-local gereğince $F(X)$'in her sonlu üreteçli $H$ alt grubunu sıralamak yeter. $H$'nin sonlu sayıda üreteci, sonlu sayıda harfi olan kelimelerdir. $Y \subseteq X$, bu harfleri içeren, boş olmayan sonlu bir küme olsun. ($X$ boşsa grup aşikârdır ve yapılacak bir şey yoktur.)

O zaman $H$, $F(X)$'in $Y$'nin ürettiği $F'$ alt grubunun içindedir. Bu $F'$, $Y$ üzerinde bir serbest gruptur. Gerçekten de $Y$ üzerindeki serbest grubun her elemanının, harfleri $Y$'den ve bunların terslerinden olan tek bir indirgenmiş kelimesi vardır (@thm:pres-reduced-unique). Aynı kelime $F(X)$ içinde de indirgenmiştir, dolayısıyla harfleri koruyan $F(Y) \to F(X)$ homomorfizması birebirdir ve görüntüsü $F'$'dür. Demek ki $F'$, $n = \lvert Y \rvert \geq 1$ ile $F_n$'ye izomorftur. Varsayım gereğince $F'$ sıralanabilirdir ve $H$ alt grubu aynı sıralamayla sıralanabilirdir.
:::

::: solution exr:cpct-finite-degree
$\{E\}$ dilinde bir $T$ teorisinin modellerinin tam olarak bu çizgeler olduğunu varsayalım. Yeni bir $c$ sabiti ve her $n \geq 1$ için şu cümleyi ekleyin:
$$ \delta_n = \exists y_1 \cdots \exists y_n \, \Bigl( \bigwedge_{i < j} y_i \neq y_j \wedge \bigwedge_{i} E(c, y_i) \Bigr) . $$
$T \cup \{\delta_1, \delta_2, \dots\}$'nin sonlu bir parçası, bir $N$ için yalnızca $n \leq N$ olan $\delta_n$'leri içerir. Bir merkezi ve hepsi merkeze birleştirilmiş $N$ başka köşesi olan çizgeyi alın; $c$ merkezi adlandırsın. Çizge sonludur, dolayısıyla $T$'nin bir modelidir ve sonlu parçayı sağlar. Kompaktlık gereğince bütün cümlelerin bir modeli vardır. $c$'nin değerinin her $n$ için en az $n$ komşusu, demek ki sonsuz sayıda komşusu vardır. Ama çizge $T$'nin bir modelidir; bu bir çelişkidir.

Sabit bir $d$ için aksiyomlar vardır: çizge aksiyomları ve “bütün $x, y_1, \dots, y_{d + 1}$ için: $x$ bütün $y_i$'lerle birleşikse $y_i$'lerden ikisi eşittir” cümlesi. Bunlar evrenseldir bile. $d$ sayısı cümlede sabittir ve farkı bu yaratır.
:::

::: solution exr:cpct-left-order
Çarpım $(m, n)(p, q) = (m + p, (-1)^p n + q)$'dur. İki çarpan da $P$ içinde olsun. O zaman $m, p \geq 0$ olur. $m + p > 0$ ise çarpım $P$ içindedir. $m = p = 0$ ise çarpım, $n, q > 0$ olmak üzere $(0, n + q)$'dur ve $P$ içindedir. Demek ki $P$ çarpma altında kapalıdır.

$(m, n) \neq (0, 0)$ için elemanın kendisi ve tersinden tam olarak biri $P$ içindedir. Ters $(-m, -(-1)^m n)$'dir. $m \neq 0$ ise $m$ ve $-m$'den tam olarak biri pozitiftir. $m = 0$ ise ters $(0, -n)$'dir ve $n$ ile $-n$'den tam olarak biri pozitiftir.

Demek ki $x^{-1}y \in P$ bağıntısı bir doğrusal sıralamadır. Farklı iki eleman tam olarak bir biçimde karşılaştırılabilir, çünkü $y^{-1}x$, $x^{-1}y$'nin tersidir. Bağıntı geçişlidir, çünkü $x^{-1}z = (x^{-1}y)(y^{-1}z)$. Soldan çarpma onu korur, çünkü $(ux)^{-1}(uy) = x^{-1}y$.

Son kısım için $x = 1$, $y = b$ ve $u = a$ alın. $b = (0, 1) \in P$ olduğundan $1 < b$ olur. Ama $(ba)^{-1}(1 \cdot a) = a^{-1}b^{-1}a = b = (0, 1)$ $P$ içindedir, çünkü $a^{-1}ba = b^{-1}$. Demek ki $ba < a$ olur ve bu, $yu < xu$'dur.
:::

::: solution exr:cpct-divisible
1. Aksiyomlar, $\{+, -, 0\}$ dilinde evrensel olan değişmeli grup aksiyomları ve her $n \geq 1$ için $\forall x \, \exists y \, (ny = x)$'tir. Bunlar $\forall\exists$-cümleleridir, dolayısıyla teori tümevarımsaldır. @thm:cpct-chang-los-suszko gereğince zincir birleşimleri altında kapalıdır. Evrensel değildir, çünkü bölünebilir $\mathbb{Q}$ grubunun, bölünebilir olmayan $\mathbb{Z}$ alt yapısı vardır. @thm:cpct-los-tarski teoreminin kolay yönü gereğince bu, evrensel bir teoride olamaz.
2. Burulma gruplarından oluşan bir zincirin birleşiminde her eleman bir üyenin içindedir, dolayısıyla mertebesi sonludur. Ama böyle bir teori yoktur. $T$'nin modellerinin değişmeli burulma grupları olduğunu varsayalım. Bir $c$ sabiti ve $n \geq 1$ için $nc \neq 0$ cümlelerini ekleyin. Sonlu bir parça, bir $N$ için yalnızca $n < N$ olan cümleleri içerir. $c$'nin değeri $1$ ise $\mathbb{Z}/N$ içinde doğrudur. Kompaktlık gereğince $T$'nin, mertebesi sonsuz olan bir $c$ elemanı bulunan bir modeli vardır; bu bir çelişkidir. Demek ki bir sınıf, bir teorinin modellerinin sınıfı olmadan da zincir birleşimleri altında kapalı olabilir.
:::

::: solution exr:cpct-many-colors
$x < y$ olan $\{x, y\}$ ikilisine $x$ rengini verin. Renkler bütün doğal sayılardır. $x < y < z$ için $\{x, y\}$ ve $\{y, z\}$ ikililerinin renkleri farklıdır: $x$ ve $y$. Demek ki üç elemanlı hiçbir küme homojen değildir.

@cor:cpct-finite-ramsey ispatında ikinci adım başarısız olur. “$P_1, P_2, \dots$ yüklemlerinden en az biri sıralı için doğrudur” cümlesi sonsuz sayıda formülün tikel evetlemesi olurdu. Onu çıkarırsak modelde hiçbir rengi olmayan ikililer bulunabilir. Örneğin gösterdiği gibi, ispatın dayandığı sonsuz teorem de yanlıştır.
:::

::: solution exr:cpct-integers
1. $(a_i)_{i \in I}$, $(\mathbb{Z}, +)$ içinde sonsuz bir ayırt edilemez dizi ve $n \geq 1$ olsun. $n$ ile bölmede yalnızca $n$ kalan vardır. Demek ki $I$ içinde, $a_i$ ve $a_j$ $n$ modülüne göre aynı sınıfta olacak biçimde $i < j$ vardır. $nz$, $z$'nin $n$ kopyasının toplamı olmak üzere $\exists z \, (x_1 = x_2 + nz)$ formülü $(a_i, a_j)$ için doğrudur. Demek ki bütün $i' < j'$ için $(a_{i'}, a_{j'})$ hakkında doğrudur. Dolayısıyla $a_{i'} - a_{j'}$ her $n \geq 1$ ile bölünür ve $0$'dır.
2. @thm:cpct-indiscernibles teoremini $\mathfrak{M} = (\mathbb{Z}, +)$, $b_n = n$, $A = \emptyset$ ve $I = \mathbb{N}$ ile kullanın. $x_1 \neq x_2$ formülü $(b_n)$'den alınan bütün artan ikililer için doğrudur, dolayısıyla $a_i$'ler farklıdır. $\mathfrak{N}$ elemanter genişlemesi, her elemanın $n$ modülüne göre $n$ sınıftan birinde olduğu değişmeli bir gruptur, çünkü $\mathbb{Z}$ içinde bunu bir cümle söyler. Demek ki madde 1'in akıl yürütmesi yeniden işler. $a_i - a_j$ farkları bütün $n \geq 1$ tam sayılarıyla bölünür. $\mathfrak{N}$ içinde böyle bir eleman $0$ olmak zorunda değildir.
:::

::: solution exr:cpct-no-universal
$\sigma$'nın bir modelinde $f(x)$ elemanı $\exists y \, R(x, y)$ için bir tanıktır, dolayısıyla $\sigma \models \tau$. $\sigma$'nın dili $\{R, f\}$, $\tau$'nunki $\{R\}$'dir, dolayısıyla bir ara formül $\{R\}$ dilinde bir cümledir.

$\theta$'nın evrensel bir ara formül olduğunu varsayalım. $\mathbb{N}$'yi alın; $R$, $<$ bağıntısı ve $f(x) = x + 1$ olsun. O zaman $\sigma$ doğrudur, dolayısıyla $\theta$ $(\mathbb{N}, <)$ içinde doğrudur. $\{0\}$ kümesi $\{R\}$ dilinde bir alt yapıdır ve $\theta$ evrenseldir, dolayısıyla $\theta$ onun içinde doğrudur. $\theta \models \tau$ olmasından $\tau$'nun $\{0\}$ içinde doğru olduğu çıkar. Ama $\{0\}$ içinde $0 < y$ olan bir $y$ yoktur. Bu bir çelişkidir. Demek ki $\sigma$ evrensel olduğu hâlde $\theta$'nın bir varlıksal niceleyiciye ihtiyacı vardır. $f$ fonksiyon sembolü bu niceleyiciyi gizler. Örneğin $\tau$'nun kendisi bir ara formüldür.
:::

::: solution exr:cpct-positive
1. $h \colon \mathfrak{M} \to \mathfrak{N}$ örten bir homomorfizma olsun. Her $\varphi(x)$ pozitif formülü ve $M$ içindeki her $a$ sıralısı için şunu gösteririz: $\mathfrak{M} \models \varphi(a)$ olmasından $\mathfrak{N} \models \varphi(h(a))$ çıkar. Tümevarım yaparız. Atomik formüller için bu, homomorfizmanın tanımıdır. $\wedge$ ve $\vee$ adımları doğrudandır. $\mathfrak{M} \models \exists y \, \varphi(a, y)$ ve $b$ bir tanıksa $h(b)$, $\mathfrak{N}$ içinde bir tanıktır. $\mathfrak{M} \models \forall y \, \varphi(a, y)$ ise $c \in N$ olsun. $h$ örten olduğundan bir $b \in M$ için $c = h(b)$ olur. $\mathfrak{M} \models \varphi(a, b)$ olmasından $\mathfrak{N} \models \varphi(h(a), c)$ çıkar. Cümleler boş sıralı durumudur. Birebir örten dönüşümler için @exr:fol-homomorphism-positive alıştırmasıyla karşılaştırın.
2. Pozitif aksiyomlar olsaydı madde 1 gereğince burulmasız değişmeli bir grubun örten bir homomorfizma altındaki görüntüsü burulmasız olurdu. Ama $\mathbb{Z} \to \mathbb{Z}/2$ örtendir ve $\mathbb{Z}/2$ burulmasız değildir.
3. *Adım 1.* $N$'nin elemanlarının adlarını ve her $m \in M$ için yeni bir $d_m$ sabiti alın.

   *Adım 2.* $\Sigma$, $\operatorname{Diag}_{\mathrm{el}}(\mathfrak{N})$ ile, $\theta(x)$ bir atomik formül ve $m$, $M$ içinde $\mathfrak{M} \models \theta(m)$ olan bir sıralı olmak üzere bütün $\theta(d_m)$'lerin kümesinin birleşimi olsun.

   *Adım 3.* Sonlu bir parçadaki ikinci türden sonlu sayıda cümlenin tümel evetlemesi, $m$, $M$'nin farklı elemanlarının bir sıralısı ve $\psi$ pozitif olmak üzere $\psi(d_m)$'dir.

   *Adım 4.* $\exists x \, \psi(x)$ cümlesi pozitiftir ve $\mathfrak{M}$ içinde doğrudur. Varsayım gereğince $\mathfrak{N}$ içinde doğrudur. $d_m$'ye değer olarak $N$ içinde bir tanık verin. O zaman $\mathfrak{N}_N$ sonlu parçayı sağlar.

   Kompaktlık gereğince $\Sigma$'nın bir modeli vardır. @prop:mstr-diagram gereğince onu $\mathfrak{N}$'nin bir $\mathfrak{N}'$ elemanter genişlemesi olarak alabiliriz. $h(m)$, $d_m$'nin değeri olsun. $f(x) = y$, $c = y$ ve $R(x)$ atomik formülleri $\theta$'lar arasındadır. Demek ki $h$ fonksiyonları, sabitleri ve bağıntıları korur ve $\mathfrak{M}$'den $\mathfrak{N}'$'ye bir homomorfizmadır.
:::

::: solution exr:cpct-upward
$M$ sonsuz olduğundan $M$'nin farklı elemanlarından oluşan bir $(b_n)_{n \in \mathbb{N}}$ dizisi vardır. @thm:cpct-indiscernibles teoremini $A = M$ ile ve bir ordinal olarak kendi sıralamasıyla alınan $I = \kappa$ ile kullanın. Teorem bir $\mathfrak{N} \succcurlyeq \mathfrak{M}$ ve $M$ üzerinde ayırt edilemez bir $(a_i)_{i < \kappa}$ dizisi verir. $x_1 \neq x_2$ formülü $(b_n)$'den alınan bütün artan ikililer için doğrudur. Demek ki $a_i$'ler farklıdır.

Hiçbir $a_i$ $M$ içinde değildir. $a_i = m \in M$ olduğunu varsayalım. $x_1 = m$ $\mathcal{L}(M)$-formülü $a_i$ için doğrudur, dolayısıyla dizinin bütün üyeleri için doğrudur. O zaman hepsi eşittir; bu bir çelişkidir.

Geriye modeli küçültmek kalır. $X = M \cup \{a_i : i < \kappa\}$ olsun. O zaman $\lvert X \rvert = \kappa$ olur, çünkü $\lvert M \rvert \leq \kappa$. $\lvert X \rvert + \lvert \mathcal{L} \rvert \leq \kappa \leq \lvert N \rvert$ olur. @thm:mstr-downward gereğince $X \subseteq K$ ve $\lvert K \rvert = \kappa$ olan bir $\mathfrak{K} \preccurlyeq \mathfrak{N}$ vardır. Bir $\varphi$ formülü ve $M$ içinde bir $m$ sıralısı için ancak ve ancak $\mathfrak{N} \models \varphi(m)$ ise $\mathfrak{M} \models \varphi(m)$ olur ve bu da ancak ve ancak $\mathfrak{K} \models \varphi(m)$ ise geçerlidir. Demek ki $\mathfrak{M} \preccurlyeq \mathfrak{K}$. $\mathfrak{K}$ içinde $a_i$'ler için doğru olan formüller $\mathfrak{N}$ içindekilerle aynıdır. Demek ki dizi $\mathfrak{K}$ içinde de $M$ üzerinde ayırt edilemezdir.
:::

::: solution exr:cpct-lyndon
1. Değillemeleri $\neg \neg$, $\neg (\alpha \wedge \beta)$, $\neg (\alpha \vee \beta)$, $\neg \forall$ ve $\neg \exists$ kurallarıyla içeri taşıyın. Her kural, $P$'nin her geçişinin üstündeki değilleme sayısının paritesini korur. Sonunda değillemeler yalnızca atomik formüllerin önünde durur ve bir $P(t)$ formülünün önünde değilleme yoktur. Demek ki cümle $P(t)$ formüllerinden, $P$ içermeyen atomik formüllerden ve bunların değillemelerinden $\wedge, \vee, \forall, \exists$ ile kurulmuştur. Tümevarımla şunu gösteririz: böyle bir formül bir sıralı ve $P$ kümesi için doğruysa aynı sıralı ve daha büyük bir $P$ kümesi için doğrudur. $P(t)$ için bu, küme daha büyük olduğu için geçerlidir; $P$ içermeyen formüller ise değişmez. $\wedge, \vee, \forall, \exists$ adımları bu özelliği korur, çünkü evren aynı kalır.
2. Bu maddede “pozitif”, $\{P\}$ dilinin $P$-pozitif bir cümlesi demektir. Pozitif cümlelerin tümel ve tikel evetlemesi pozitiftir. $\Theta^+$, $\sigma$'dan çıkan bütün pozitif cümlelerin kümesi olsun.

   *$\mathfrak{N}$ modeli.* $\Theta^+ \cup \{\neg \theta\}$'nın modeli olmadığını varsayalım. Kompaktlık gereğince $\theta$, $\Theta^+$ içindeki, tümel evetlemesi $\theta^+$ olan sonlu sayıda cümleden çıkar. (Boş tümel evetleme için $\forall x \, (x = x)$'i alın.) O zaman $\sigma \models \theta^+$ ve $\theta^+ \models \theta \models \tau$ olur. Demek ki $\theta^+$ pozitif bir ara formüldür; bu varsayımla çelişir. Demek ki $\Theta^+ \cup \{\neg \theta\}$'nın bir $\mathfrak{N}$ modeli vardır.

   *$\mathfrak{M}$ modeli.* $\Delta$, $\rho$ pozitif ve $\mathfrak{N}$ içinde yanlış olmak üzere $\neg \rho$ cümlelerinin kümesi olsun. $\{\sigma\} \cup \Delta$'nın modeli olmadığını varsayalım. O zaman bu türden bazı $\rho_i$'ler için $\sigma \models \rho_1 \vee \dots \vee \rho_r$ olur. ($r = 0$ için tek üyesi $\exists x \, (x \neq x)$ olan tikel evetlemeyi alın; bu cümle pozitiftir ve $\mathfrak{N}$ içinde yanlıştır.) Tikel evetleme pozitiftir, dolayısıyla $\Theta^+$ içindedir ve $\mathfrak{N}$ içinde doğrudur. Ama her $\rho_i$ $\mathfrak{N}$ içinde yanlıştır; bu bir çelişkidir. Demek ki $\{\sigma\} \cup \Delta$'nın bir $\mathfrak{M}$ modeli vardır. $\mathfrak{M}$ içinde doğru olan pozitif bir cümle $\mathfrak{N}$ içinde yanlış olamaz.

   *Sayılabilir.* $\mathcal{L}_1$'in yalnızca $P$'yi ve $\sigma$'nın sonlu sayıda sembolünü içerdiğini varsayabiliriz. @thm:mstr-downward gereğince sonsuz bir $\mathfrak{M}$'nin ve sonsuz bir $\mathfrak{N}$'nin yerine sayılabilir elemanter alt yapılar koyabiliriz. Bunlarda aynı cümleler doğrudur, dolayısıyla bütün özellikler korunur.
3. Her $n$ için “en az $n$ eleman vardır” cümlesi ve değillemesi $P$ içermez, dolayısıyla ikisi de pozitiftir. Demek ki $\mathfrak{M}$ ve $\mathfrak{N}$ bu cümlelerin aynılarını sağlar. Ya ikisi de sonludur ve eleman sayıları aynıdır ya da ikisi de sayılabilir sonsuzdur. $p$ ve $p'$, $P^{\mathfrak{M}}$'nin ve onun $M$ içindeki tümleyeninin büyüklükleri olsun. $q$ ve $q'$, $P^{\mathfrak{N}}$'nin ve onun $N$ içindeki tümleyeninin büyüklükleri olsun.

   “$P$'nin en az $n$ elemanı vardır” cümlesi pozitiftir. Demek ki $p \leq q$. “En çok $n$ eleman $P$ içinde değildir” cümlesi şöyle yazılabilir:
   $$ \exists x_1 \cdots \exists x_n \, \forall y \, (P(y) \vee y = x_1 \vee \dots \vee y = x_n) , $$
   bu biçim $n \geq 1$ içindir, $n = 0$ için de $\forall y \, P(y)$ yazılır. Bu cümle de pozitiftir. Demek ki $q' \leq p'$.

   Öyle birebir $u \colon P^{\mathfrak{M}} \to P^{\mathfrak{N}}$ ve $v \colon N \setminus P^{\mathfrak{N}} \to M \setminus P^{\mathfrak{M}}$ dönüşümleri istiyoruz ki iki artığın, yani $u$'nun görüntüsü çıkarılmış $P^{\mathfrak{N}}$ ile $v$'nin görüntüsü çıkarılmış $M \setminus P^{\mathfrak{M}}$'nin büyüklükleri aynı olsun. O zaman artıklar arasında birebir örten bir dönüşüm, $u$ ve $v$'nin tersi birlikte birebir örten bir $h \colon M \to N$ dönüşümü oluşturur. Bu dönüşüm, $u$ ile, $P^{\mathfrak{M}}$'yi $P^{\mathfrak{N}}$ içine götürür. Dört durum vardır.

   - $M$ ve $N$ sonluysa $p + p' = q + q'$ olur ve $u$ ile $v$'nin her seçiminde artıkların büyüklükleri eşittir: $q - p$ ve $p' - q'$.
   - $N$ sonsuz ve $q$ sonluysa $q'$ sonsuzdur, $p'$ de öyledir. $u$'nun artığının $q - p$ elemanı vardır. $q'$ ve $p'$'nün ikisi de sayılabilir sonsuz olduğundan $v$'yi tam olarak $q - p$ eleman kalacak biçimde seçebiliriz.
   - $M$ sonsuz ve $p'$ sonluysa $p$ ve $q$ sonsuz, $q'$ sonludur. $v$'nin artığının $p' - q'$ elemanı vardır ve $u$'yu tam olarak $p' - q'$ eleman kalacak biçimde seçeriz.
   - $q$ ve $p'$'nün ikisi de sonsuzsa $u$ ve $v$'yi iki yanda da sonsuz sayıda eleman kalacak biçimde seçeriz. Bu olanaklıdır, çünkü sayılabilir sonsuz bir kümenin, tümleyeni sonsuz olan sonsuz bir alt kümesi vardır.
4. $\mathfrak{M}$'nin yapısını birebir örten $h$ dönüşümüyle $N$ kümesine taşıyın. Sonuç, $N$ üzerinde $\mathfrak{M}$'ye izomorf olan bir $\mathfrak{M}'$ $\mathcal{L}_1$-yapısıdır, dolayısıyla $\sigma$ onun içinde doğrudur. Bu yapının $P$ yüklemi $h(P^{\mathfrak{M}})$'dir; bu $P^{\mathfrak{N}}$'nin bir alt kümesidir. Bu kümenin yerine daha büyük $P^{\mathfrak{N}}$ kümesini koyun ve bütün öbür sembolleri olduğu gibi bırakın. Madde 1 gereğince $\sigma$ hâlâ doğrudur. Demek ki $\theta$ yeni yapıda doğrudur. Ama $\theta$ yalnızca $P$ sembolünü içerir ve $\{P\}$'ye indirgeme, $\neg \theta$'nın doğru olduğu $\mathfrak{N}$'dir. Bu bir çelişkidir. Demek ki $P$-pozitif bir ara formül vardır.
:::

::: solution exr:cpct-lean-coloring
İspatta dört adım görülür: önce dil ve cümleler gelir, `W` sonlu parçadaki köşelerin kümesidir ve `V` üzerindeki yapı onun modelidir. Çizgenin köşesi yoksa boyanacak bir şey yoktur.

```lean
import Mathlib.ModelTheory.Satisfiability
import Mathlib.Combinatorics.SimpleGraph.Coloring.Vertex

open FirstOrder Language

universe u

/-- A constant for each vertex. -/
inductive ColorFun (V : Type u) : ℕ → Type u
  | vertex (v : V) : ColorFun V 0

/-- A unary relation for each color. -/
inductive ColorRel (k : ℕ) : ℕ → Type
  | color (i : Fin k) : ColorRel k 1

/-- The language with a constant for each vertex and `k` unary relations. -/
abbrev colorLang (V : Type u) (k : ℕ) : Language.{u, 0} := ⟨ColorFun V, ColorRel k⟩

/-- The sentence "the vertex `v` has the color `i`". -/
def hasColor {V : Type u} {k : ℕ} (v : V) (i : Fin k) : (colorLang V k).Sentence :=
  Relations.formula₁ (L := colorLang V k) (.color i)
    (Constants.term (L := colorLang V k) (.vertex v))

/-- One sentence for each vertex, and one for each edge and each color. -/
noncomputable def colorAxiom {V : Type u} (G : SimpleGraph V) (k : ℕ) :
    V ⊕ ({e : V × V // G.Adj e.1 e.2} × Fin k) → (colorLang V k).Sentence
  | .inl v => BoundedFormula.iSup (hasColor v)
  | .inr (e, i) => ∼(hasColor e.1.1 i ⊓ hasColor e.1.2 i)

theorem colorable_of_finite {V : Type u} (G : SimpleGraph V) (k : ℕ)
    (h : ∀ s : Finset V, (G.induce (s : Set V)).Colorable k) : G.Colorable k := by
  classical
  rcases isEmpty_or_nonempty V with hV | hV
  · exact ⟨SimpleGraph.Coloring.mk isEmptyElim (fun {v} => isEmptyElim v)⟩
  let T : (colorLang V k).Theory := Set.range (colorAxiom G k)
  have sat : T.IsSatisfiable := by
    rw [Theory.isSatisfiable_iff_isFinitelySatisfiable]
    intro T₀ hT₀
    change _ ⊆ Set.range _ at hT₀
    rw [← Set.image_univ] at hT₀
    obtain ⟨J, -, rfl⟩ := Finset.subset_set_image_iff.mp hT₀
    -- the finitely many vertices that occur in the finite part
    let W : Finset V := J.biUnion fun
      | .inl v => {v}
      | .inr (e, _) => {e.1.1, e.1.2}
    obtain ⟨C⟩ := h W
    let _ : (colorLang V k).Structure V := {
      funMap := fun | .vertex v, _ => v
      RelMap := fun | .color i, x => ∃ hv : x 0 ∈ W, C ⟨x 0, hv⟩ = i }
    have key (v : V) (i : Fin k) :
        V ⊨ (hasColor v i : (colorLang V k).Sentence) ↔ ∃ hv : v ∈ W, C ⟨v, hv⟩ = i := by
      simp only [hasColor, Sentence.Realize, Formula.realize_rel₁, Term.realize_constants]
      rfl
    have : V ⊨ (↑(J.image (colorAxiom G k)) : (colorLang V k).Theory) := by
      refine ⟨fun φ hφ => ?_⟩
      obtain ⟨j, hj, rfl⟩ := Finset.mem_image.mp (Finset.mem_coe.mp hφ)
      rcases j with v | ⟨e, i⟩
      · have hv : v ∈ W := Finset.mem_biUnion.mpr ⟨_, hj, by simp⟩
        exact BoundedFormula.realize_iSup.mpr ⟨C ⟨v, hv⟩, (key v _).mpr ⟨hv, rfl⟩⟩
      · intro hh
        obtain ⟨h1, h2⟩ := BoundedFormula.realize_inf.mp hh
        obtain ⟨hv, hv'⟩ := (key e.1.1 i).mp h1
        obtain ⟨hw, hw'⟩ := (key e.1.2 i).mp h2
        exact C.valid (v := ⟨e.1.1, hv⟩) (w := ⟨e.1.2, hw⟩) e.2 (hv'.trans hw'.symm)
    exact Theory.Model.isSatisfiable V
  obtain ⟨M⟩ := sat
  have ex (v : V) : ∃ i : Fin k, M ⊨ (hasColor v i : (colorLang V k).Sentence) :=
    BoundedFormula.realize_iSup.mp (M.is_model.realize_of_mem _ ⟨.inl v, rfl⟩)
  choose c hc using ex
  refine ⟨SimpleGraph.Coloring.mk c fun {v w} hvw heq => ?_⟩
  exact M.is_model.realize_of_mem _ ⟨.inr (⟨(v, w), hvw⟩, c v), rfl⟩
    (BoundedFormula.realize_inf.mpr ⟨hc v, heq ▸ hc w⟩)
```
:::
