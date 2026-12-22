---
title: Çözümler
source: content/F1-proofs/06-relations/solutions.md
source_hash: "a9116392"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rel-pairs
1. $R = \{(1, 2), (1, 3), (2, 3)\}$. $A \times A$ çarpımında 9 ikili vardır ve bunların 3'ü $R$ içindedir.
2. $A \times A$ kümesinde 4 ikili vardır ve bir bağıntı bu kümenin herhangi bir alt kümesidir, bu yüzden $2^4 = 16$ bağıntı vardır.
3. $R^{-1} = \{(2, 1), (2, 2), (1, 3)\}$. 1, 2 ve 3'ün her biri tek bir ikilinin birinci bileşeni olduğu için $R$, bir fonksiyonun grafiğidir. $R^{-1}$ değildir: 2 iki ikilinin birinci bileşenidir, 3 ise hiçbirinin değildir.
:::

::: answer chk:rel-properties
1. Yansıyan, simetrik ve geçişkendir ama ters simetrik değildir, çünkü $(1, 2)$ ve $(2, 1)$ ikisi de içindedir. Sınıfları $\{1, 2\}$ ve $\{3\}$'tür.
2. Yansıyan: $a + a = 2a$ çifttir. Simetrik: $b + a = a + b$. Geçişken: $a + b$ ve $b + c$ çiftse $a + c = (a + b) + (b + c) - 2b$ çifttir.
3. Yansıyan değildir, çünkü $A$'nın bir $a$ elemanı vardır ve $(a, a)$ eksiktir. Koşullu önermelerin hipotezleri hiçbir zaman doğru olmadığı için simetrik ve geçişkendir.
:::

::: answer chk:rel-equivalence
1. $\{0\}$, $\{-1, 1\}$ ve $\{-2, 2\}$.
2. $17 - 5 = 12$, $-3 - 5 = -8$, $29 - 5 = 24$ ve $100 - 5 = 95$. Yani 17 ve 29, $[5]$ içindedir; $-3$ ve 100 değildir.
3. İki sınıf vardır: çift tam sayılar $[0]$ ve tek tam sayılar $[1]$.
:::

::: answer chk:rel-partitions
1. Birincisi bir bölüntüdür. İkincisi değildir, çünkü $\{1, 4\}$ ve $\{3, 4, 5\}$ blokları 4'ü paylaşır.
2. $\{(a, a), (b, b), (b, c), (c, b), (c, c)\}$.
3. Tam sayıların çift tam sayılar ve tek tam sayılar diye iki bloğa bölüntüsü.
:::

::: answer chk:rel-quotients
1. $[5] + [9] = [14] = [2]$ ve $[5] \cdot [9] = [45] = [9]$, çünkü $45 = 3 \cdot 12 + 9$.
2. Birincisi iyi tanımlıdır: $a - a' = 6k$ ise $2a - 2a' = 6 \cdot 2k$. İkincisi değildir: $\mathbb{Z}_6$ içinde $[0] = [6]$ ama $\mathbb{Z}_4$ içinde $[0] \neq [6] = [2]$.
3. $(0, 5)$, çünkü $2 + 5 = 7 + 0$. Sınıf, $-5$ tam sayısıdır.
:::

::: answer chk:rel-orders
1. Evet. “$a = b$” sayesinde yansıyandır. Ters simetriktir, çünkü $a < b - 1$ ve $b < a - 1$ birlikte doğru olamaz. Geçişkendir: $a < b - 1$ ve $b < c - 1$ ise $a < c - 2 < c - 1$ olur; eşitlik içeren durumlar hemen görülür. Tam değildir, çünkü 1 ve 2 karşılaştırılamaz.
2. Bölenler $1, 2, 3, 6, 9, 18$'dir. En altta 1; onun üstünde 2 ve 3; 3'ün üstünde 9, 2 ile 3'ün üstünde 6; en üstte 18, 6 ve 9'a bağlanmış. Doğru parçaları $(1, 2)$, $(1, 3)$, $(2, 6)$, $(3, 6)$, $(3, 9)$, $(6, 18)$ ve $(9, 18)$'dir.
3. $\varnothing$, $\{1\}$, $\{1, 2\}$, $\{1, 3\}$ ve $\{1, 2, 3\}$.
:::

::: answer chk:rel-bounds
1. Üst sınırlar $u \geq 1$ sayılarıdır ve en küçük üst sınır 1'dir. Her $n$ için $1 - \frac{1}{n} < 1 - \frac{1}{n + 1}$ olduğundan kümenin en büyük elemanı yoktur.
2. En küçük üst sınır 6, en büyük alt sınır 1'dir.
3. $[0, 1]$ kümesinin en küçük üst sınırı 1'dir ve 1 kümenin içindedir. $[0, 1)$ kümesinin en küçük üst sınırı 1'dir ve 1 kümenin içinde değildir.
:::

## Alıştırmalar

::: solution exr:rel-test-properties
1. Yansıyan, çünkü $a \leq a + 1$. Simetrik değil: $0 \leq 5 + 1$ ama $5 \leq 0 + 1$ değil. Ters simetrik değil: $0 \leq 1 + 1$ ve $1 \leq 0 + 1$ ama $0 \neq 1$. Geçişken değil: $2 \leq 1 + 1$ ve $1 \leq 0 + 1$ ama $2 \leq 0 + 1$ değil.
2. Yansıyan değil, çünkü $0 \cdot 0 = 0$. Simetrik. Ters simetrik değil: $1 \cdot 2 > 0$ ve $2 \cdot 1 > 0$. Geçişken: $xy > 0$, $x$ ve $y$'nin sıfırdan farklı ve aynı işaretli olduğu anlamına gelir; bu yüzden $xy > 0$ ve $yz > 0$ olunca $x$, $y$ ve $z$ aynı işaretlidir ve $xz > 0$ olur.
3. Yansıyan, çünkü $x^2 \geq 0$. Simetrik. Ters simetrik değil, madde 2'deki gibi. Geçişken değil: $1 \cdot 0 \geq 0$ ve $0 \cdot (-1) \geq 0$ ama $1 \cdot (-1) < 0$.
4. Bu, 5 modülünde denkliktir: @ex:rel-congruence örneği gereğince yansıyan, simetrik ve geçişkendir. Ters simetrik değil: $0$ ve $5$ iki yönde de ilişkilidir.
5. Yansıyan, simetrik değil ($(3, 1)$ eksik), ters simetrik ve geçişkendir. Farklı elemanlar arasında iki oklu tek yol $1 \to 3 \to 4$'tür ve $(1, 4)$ vardır. Demek ki $R$ bir kısmi sıralamadır: $1, 3, 4$ zinciri ve ayrı duran 2 elemanı. Tam değildir, çünkü 2, 1 ile karşılaştırılamaz.
6. Yansıyan, simetrik ve geçişkendir, çünkü her kişinin tek bir sokağı vardır. İki kişi bir sokağı paylaşırsa ters simetrik değildir.
:::

::: solution exr:rel-tables-graphs
1. Tabloda $(1, 2)$, $(2, 2)$, $(2, 3)$, $(3, 4)$ ve $(4, 1)$ yerlerinde bir, başka yerlerde sıfır vardır. Çizge, 2'de bir ilmek bulunan $1 \to 2 \to 3 \to 4 \to 1$ devridir.
2. $R^{-1} = \{(2, 1), (3, 2), (4, 3), (1, 4), (2, 2)\}$; aynı devir ters yönde, ilmek 2'de.
3. Yansıyan için $(1, 1)$, $(3, 3)$ ve $(4, 4)$ ekleyin. Simetrik için $(2, 1)$, $(3, 2)$, $(4, 3)$ ve $(1, 4)$ ekleyin.
4. Hayır: 2 iki ikilinin birinci bileşenidir. $R^{-1}$ de değildir: 2, $(2, 1)$ ve $(2, 2)$ ikililerinin birinci bileşenidir.
:::

::: solution exr:rel-classes-compute
1. $[0] = \{\dots, -5, 0, 5, 10, \dots\}$, $[1] = \{\dots, -4, 1, 6, 11, \dots\}$ ve aynı biçimde $[2]$, $[3]$ ve $[4]$.
2. $[0] = \mathbb{Z}$, $[\frac12] = \{n + \frac12 : n \in \mathbb{Z}\}$ ve $[\pi] = \{n + \pi : n \in \mathbb{Z}\}$. $[x]$ sınıfının $[0, 1)$ içindeki temsilcisi $x - \lfloor x \rfloor$ olduğundan bunlar $0$, $\frac12$ ve $\pi - 3$'tür.
3. Sınıflar, merkezi orijin olan çemberler ve yalnızca orijini içeren $\{(0, 0)\}$ kümesidir.
4. $(0, 2)$, $(1, 3)$, $(2, 4)$ ve $(3, 5)$.
:::

::: solution exr:rel-hasse-draw
1. Bölenler $1, 2, 3, 5, 6, 10, 15, 30$'dur. Diyagram bir küptür: altta 1, sonra 2, 3, 5, sonra 6, 10, 15, sonra 30. @fig:hasse-subsets içindeki resmin biçimindedir, çünkü $30 = 2 \cdot 3 \cdot 5$ sayısının bir böleni, $\{2, 3, 5\}$ kümesinin bir alt kümesinin çarpımıdır ve $d \mid d'$ ancak ve ancak $d$ sayısının alt kümesi $d'$ sayısının alt kümesinin içindeyse sağlanır.
2. Örtme ikilileri $(1, 2)$, $(1, 3)$, $(1, 5)$, $(1, 7)$, $(2, 4)$, $(2, 6)$, $(3, 6)$ ve $(4, 8)$'dir. Maksimal elemanlar 5, 6, 7 ve 8'dir; tek minimal eleman 1'dir ve bu en küçük elemandır. En büyük eleman yoktur.
3. Düşey bir $1, 2, 3, 4$ zinciri.
:::

::: solution exr:rel-bounds-compute
1. Üst sınırlar $u \geq 1$, alt sınırlar $\ell \leq 0$; $\sup = 1$ en büyük elemandır; $\inf = 0$ ve en küçük eleman yoktur.
2. Üst sınırlar $u \geq 1$, alt sınırlar $\ell \leq 0$; $\sup = 1$, en büyük eleman; $\inf = 0$ ve $\frac{1}{n + 1} < \frac{1}{n}$ olduğundan en küçük eleman yoktur.
3. Küme $(-2, 2)$'dir: $\sup = 2$ ve $\inf = -2$; en büyük ve en küçük eleman yoktur.
4. Küme $\{-1, 1\}$'dir: $\sup = 1$ ve $\inf = -1$; bunlar kümenin en büyük ve en küçük elemanlarıdır.
5. $\mathbb{Z}$'nin üst ve alt sınırı yoktur, bu yüzden supremum ve infimumu da yoktur.
:::

::: solution exr:rel-five-equivalences
1. Her bağıntı üç $(a, a)$ ikilisini içerir. $\{\{1\}, \{2\}, \{3\}\}$ bölüntüsü yalnızca bunları verir. $\{\{1, 2\}, \{3\}\}$ bölüntüsü $(1, 2), (2, 1)$ ekler; $\{\{1, 3\}, \{2\}\}$ bölüntüsü $(1, 3), (3, 1)$ ekler; $\{\{2, 3\}, \{1\}\}$ bölüntüsü $(2, 3), (3, 2)$ ekler; $\{\{1, 2, 3\}\}$ bölüntüsü 9 ikilinin hepsini verir.
2. Büyüklükler $4$: bir bölüntü. $3 + 1$: dört, tek başına kalan elemanın her seçimi için bir tane. $2 + 2$: üç, çünkü 1'in bloğunda 1'in yanında öbür üç elemandan biri vardır ve kalanlar öbür bloğu oluşturur. $2 + 1 + 1$: altı, her ikili için bir tane. $1 + 1 + 1 + 1$: bir. Toplam $1 + 4 + 3 + 6 + 1 = 15$.
3. Yansıyan bir bağıntı 3 tane $(a, a)$ ikilisini ve diğer 6 ikilinin herhangi bir alt kümesini içerir: $2^6 = 64$ bağıntı. Yansıyan ve simetrik için diğer ikililer 3 ayna çiftinden oluşur ve her ayna çiftini seçersiniz ya da seçmezsiniz: $2^3 = 8$ bağıntı.
:::

::: solution exr:rel-congruence-classes
1. $a = qn + r$ ve $b = q'n + r'$ yazın; $0 \leq r, r' < n$. O zaman $a - b = (q - q')n + (r - r')$. $r = r'$ ise $n \mid a - b$. Tersine, $n \mid a - b$ ise $n \mid r - r'$. Ama $-n < r - r' < n$ ve bu aralıkta $n$'nin tek katı 0'dır, yani $r = r'$.
2. $[0], [1], [2], [3]$ satırları şöyledir: $[0], [0], [0], [0]$; sonra $[0], [1], [2], [3]$; sonra $[0], [2], [0], [2]$; sonra $[0], [3], [2], [1]$.
3. Tabloya göre dört sınıfın her biri için $[a]^2$, $[0]$ ya da $[1]$'dir; yani $a^2 \equiv 0$ ya da $1 \pmod{4}$. O zaman iki karenin toplamı 4 modülünde $0$, $1$ ya da $2$'ye denktir, hiçbir zaman 3'e değil.
:::

::: solution exr:rel-kernel-equivalence
1. $B$ içinde eşitlik yansıyan, simetrik ve geçişkendir, bu yüzden aynısı $f(a) = f(a')$ için de geçerlidir.
2. $x \in [a]$ demek $f(x) = f(a)$ demektir, yani $f(x) \in \{f(a)\}$, yani $x \in f^{-1}(\{f(a)\})$.
3. @prop:well-defined-quotient-map önermesinin hipotezi $\sim$ bağıntısının tanımıdır, bu yüzden $\bar f$ bir fonksiyondur. $\bar f([a]) = \bar f([a'])$ ise $f(a) = f(a')$, yani $a \sim a'$ ve $[a] = [a']$.
4. $\bar f$ fonksiyonunun görüntü kümesi $f(a)$ değerlerinin kümesidir, yani $f(A)$. Bu yüzden değer kümesi $f(A)$ olan $\bar f$ birebir ve örtendir.
:::

::: solution exr:rel-intersection-union
1. Her özellik $R$ için ve $S$ için geçerlidir, bu yüzden $R \cap S$ için de geçerlidir. Örneğin $(a, b)$ ve $(b, c)$, $R \cap S$ içindeyse $(a, c)$ hem $R$ hem $S$ içindedir. $a$'nın $R \cap S$ altındaki sınıfı, $R$ altındaki sınıfı ile $S$ altındaki sınıfının kesişimidir.
2. $R$'nin sınıfları $\{1, 2\}, \{3\}$ ve $S$'nin sınıfları $\{1\}, \{2, 3\}$ olsun. O zaman $(1, 2)$ ve $(2, 3)$, $R \cup S$ içindedir ama $(1, 3)$ değildir. Geçişkenlik bozulur; yansıma ve simetri ise birleşim için her zaman geçerlidir.
3. Evet. Yansıma ve geçişkenlik madde 1'deki gibi taşınır; ters simetri ise $R \cap S \subseteq R$ olduğu için taşınır.
:::

::: solution exr:rel-well-defined
1. İyi tanımlı: $6 \mid a - a'$ ise $3 \mid a - a'$.
2. İyi tanımlı değil: $\mathbb{Z}_3$ içinde $[0] = [3]$ ama $\mathbb{Z}_6$ içinde $[0] \neq [3]$.
3. İyi tanımlı: $a - a' = 6k$ ise $3a - 3a' = 6 \cdot 3k$.
4. İyi tanımlı, @ex:rel-addition-mod-n örneğindeki kurallar gereğince: $a^3 + 2a$, $a$'dan toplamlar ve çarpımlarla kurulur.
5. İyi tanımlı değil: $\mathbb{Z}_4$ içinde $[0] = [4]$ ama $2^0 = 1$ ve $2^4 = 16$ ve $[1] \neq [16] = [0]$.
:::

::: solution exr:rel-lean-equivalence
Eksik satır `exact hab.trans hbc` satırıdır. Burada `hab : a % 3 = b % 3` ve `hbc : b % 3 = c % 3` olur ve `hab.trans hbc` bunları `a % 3 = c % 3` biçiminde zincirler. 7'ye bölümden kalan için ilk satırda `3` yerine `7` yazın; ispatın geri kalanı değişmez, çünkü sayıyı hiç kullanmaz.
:::

## İpuçları

::: hint exr:rel-rationals-quotient
1. Yansıma ve simetri hemen görülür. Geçişkenlik için $ad = bc$ ve $cf = de$ olsun. O zaman $adf = bcf = bde$, yani $d(af - be) = 0$ olur ve $d \neq 0$ olduğundan $af = be$ çıkar.
2. $b \neq 0$ ve $d \neq 0$ olduğundan $bd \neq 0$. Bir ikiliyi değiştirin: $ab' = a'b$ olsun. Çarpımları açarak $(ad + bc)b'd = (a'd + b'c)bd$ eşitliğini gösterin.
3. $ab' = a'b$ ise $(ac)(b'd) = (a'c)(bd)$.
4. $(1, 2) \sim (2, 4)$ ama değerler 1 ve 2'dir.
:::

::: hint exr:rel-maximal-finite
1. Her adım kesin olarak daha büyük bir elemana gider. Geçişkenlik ve ters simetri gereğince hiçbir eleman yürüyüşte iki kez görünmez, bu yüzden yürüyüş en çok $\lvert S \rvert$ adımdan sonra bir maksimal elemanda durur.
2. $m$ tek maksimal eleman ve $x \in A$ olsun. $x$'ten madde 1'deki gibi yukarı doğru yürüyün. Yürüyüş bir maksimal elemanda biter ve bu eleman $m$'dir, bu yüzden geçişkenlikle $x \preceq m$ olur.
3. Her $n \in \mathbb{N}$ için $n < n + 1$ olduğundan $n$ maksimal değildir. $m$'nin üstünde hiçbir şey yoktur, bu yüzden $m$ maksimaldir. $m$ elemanı en büyük değildir, çünkü $0 \not\preceq m$.
:::

::: hint exr:rel-int-pairs-multiplication
1. $(a - b)(c - d) = (ac + bd) - (ad + bc)$, yani $(e, f) = (ac + bd, ad + bc)$.
2. $(a, b) \sim (a', b')$ olsun, yani $a + b' = b + a'$. Bu eşitliği $c$ ile ve $d$ ile çarpın ve sonuçları iki yolla toplayarak $(ac + bd) + (a'd + b'c) = (ad + bc) + (a'c + b'd)$ elde edin. Sonra ikinci ikiliyi de aynı biçimde değiştirin.
3. $(e, f) = (0 \cdot 0 + 1 \cdot 1, 0 \cdot 1 + 1 \cdot 0) = (1, 0)$.
:::

::: hint exr:rel-lub-lcm
1. $m$, en küçük ortak kat olsun. $m$, $\{a, b\}$ kümesinin bir üst sınırıdır. Her üst sınır bir ortak kattır, dolayısıyla $m$'nin katıdır, yani $m$ onu böler.
2. Bir üst sınır, her pozitif tam sayıya, özellikle kendisinin bir fazlasına bölünen pozitif bir tam sayı olurdu. Böyle bir sayı yoktur, bu yüzden en küçük üst sınır yoktur.
3. Pozitif tam sayılardan oluşan sonlu ve boş olmayan bir kümenin en küçük üst sınırı, en küçük ortak katıdır. 0'ı içeren bir kümenin ve sonsuz bir kümenin tek üst sınırı 0'dır. Boş kümenin en küçük üst sınırı 1'dir.
:::

::: hint exr:rel-lean-dvd-trans
`obtain ⟨l, hl⟩ := h2` yazın, böylece `hl : c = b * l` olur. Hedefin çarpanı `k * l`'dir: `exact ⟨k * l, by rw [hl, hk, Nat.mul_assoc]⟩`. Yeniden yazmalar `c = a * (k * l)` hedefini `a * k * l = a * (k * l)` hâline getirir ve bu `Nat.mul_assoc`'dur. Tek satırlık ispat `dvd_trans h1 h2`'dir.
:::

::: hint exr:rel-szpilrajn
1. Sıralama ters çevrilince @exr:rel-maximal-finite alıştırması gereğince boş olmayan her sonlu kümenin bir minimal elemanı vardır, bu yüzden $a_1, \dots, a_n$ listesi vardır. $i > j$ iken $a_i \preceq a_j$ ise $a_i$, $A \setminus \{a_1, \dots, a_{j - 1}\}$ içindedir ve $a_i \prec a_j$ olur, yani $a_j$ orada minimal değildi. Demek ki $a_i \preceq a_j$ olması $i \leq j$ olmasını gerektirir.
2. Her sıralama 1 ile başlar ve 12 ile biter. Arada 2 sayısı 4'ten ve 6'dan önce, 3 sayısı ise 6'dan önce gelir. Beş sıralama vardır: $2, 3, 4, 6$; $2, 3, 6, 4$; $2, 4, 3, 6$; $3, 2, 4, 6$; $3, 2, 6, 4$.
3. $S \neq T$ ve $(S \setminus T) \cup (T \setminus S)$ kümesinin en büyük elemanı $T$ içinde ise $S$, $T$'den önce gelsin. Bu, $\sum_{i \in S} 2^i$ ve $\sum_{i \in T} 2^i$ ikili sayılarını karşılaştırır. $S \subsetneq T$ ise farkın bütün elemanları $T$ içindedir. Szpilrajn teoreminin tamamı, Zorn lemması biçiminde seçim aksiyomunu gerektirir.
:::
