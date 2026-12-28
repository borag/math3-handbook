---
title: Çözümler
source: content/F14-monoidal-categories/03-string-diagrams/solutions.md
source_hash: "e5a366d2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:strd-diagrams
1. Katmanlar $((), i, a)$ ve $((), m, ())$'dir. Sözcükler $a$, sonra $a \, a$, sonra $a$'dır.
2. Birinci katmanın kaynağı $a \, a \, a \, a$'dır. Sözcükler $a^4$, $a^3$, $a^2$ ve $a$'dır, dolayısıyla kaynak $a^4$, hedef $a$'dır.
3. Üçüncü listede $k$ ikinci katman, $f$ ise son katmandır; dolayısıyla orada $k$, $f$'den daha yukarıdadır. İlk iki listede $f$ daha yukarıdadır.
:::

::: answer chk:strd-interchange
1. Diyagramlar $((), f, b), (a, g, ())$ ve $(a, g, ()), ((), f, b)$'dir. Hamlede $u = v = w = ()$ olur.
2. Hayır. Katmanların arasındaki sözcük, $t(g) = b$ ve $s(f) = a$ ile $b \, a$'dır. Hamlenin yalnızca birinci biçimi, soldaki kutu $g$ olmak üzere, uygulanabilir. Bu, $((), f, ())$, $((), g, ())$ listesini geri verir.
3. $4 \cdot 5 = 20$ hamle kullanır.
:::

::: answer chk:strd-value
1. Bir seçim $X_m \circ (1 \otimes X_i) \circ \rho^{-1} \colon X_a \to X_a \otimes I \to X_a \otimes X_a \to X_a$'dır. $\rho^{-1}$'i içerir.
2. Evet: $X_f = 1$ alın. Çıkmaz, çünkü bir hamle katman sayısını korur ve bu iki diyagramın katman sayıları iki ve birdir.
3. İspat yalnızca katı olan $\mathcal{D}(\Sigma)$ kategorisine ihtiyaç duyar. Hipotezde daha az kategori olunca sonuç daha çok şey söyler.
:::

::: answer chk:strd-calculus
1. Birinci kuralda üç yapraklı iki ağaç vardır. Öbür ikisinde, $i$'de başlayan ve $a$ ipiyle soldan ya da sağdan birleşen bir ip vardır. Bunların sağ yanı bir düz iptir.
2. Soldaki ipte iki $z$ kutusu vardır ve kural onların yerine bir tane koyar. Demek ki bileşke $z \otimes z$'dir.
3. Ayna görüntüsü ve yarım dönüşle döndürülmüş resim. Resmin kendisinde ve baş aşağı olanda skaler soldadır.
:::

::: answer chk:strd-decide
1. Sütunlarda 2, 1 ve 1 kutu vardır, dolayısıyla $4!/2! = 12$ diyagram vardır.
2. Sınıfta, her sıra için bir tane olmak üzere $3! = 6$ diyagram vardır, çünkü her komşu ikili yer değiştirebilir. Madde 2 uygulanamaz, çünkü sözcükler boştur.
:::

::: answer chk:strd-functors
1. $R$ ile $L$ arasında $\mathcal{D}$, dışarıda $\mathcal{C}$ vardır.
2. Resmin üstünde $L \, R$ ipleri vardır ve aralarında bir $\eta$ yayı açılır. $(\delta L R) \circ \delta = (L R \delta) \circ \delta$ kobirleşme yasası, $\eta$'nın iki kopyasının bir yer değiştirme hamlesidir.
:::

## Alıştırmalar

::: solution exr:strd-layers
$m \circ (m \otimes 1)$'in katmanları $((), m, a)$, $((), m, ())$'dir. $m \circ (i \otimes m)$ formülünün katmanları $((), i, a \, a)$, $(a, m, ())$, $((), m, ())$'dir. $(m \otimes 1) \circ (1 \otimes i \otimes 1)$ formülünün katmanları $(a, i, a)$, $((), m, a)$'dır. Yalnızca ikincisinin başka bir listesi vardır: $i$ ile ilk $m$ yer değiştirebilir ve bu, $((), m, ())$, $((), i, a)$, $((), m, ())$ verir. Öbür ikisinde ikinci kutu birincinin bir ipini kullanır.
:::

::: solution exr:strd-formula
1. Sözcükler $a$, $b \, b$, $b$, $a$'dır. Formül $h \circ (g \otimes 1) \circ f$'dir.
2. Sözcükler $a \, a$, $a \, b \, b$, $b \, b \, b \, b$, $b \, b \, b$'dir. Formül $(1 \otimes g \otimes 1 \otimes 1) \circ (f \otimes f)$'dir.
3. Sözcükler $b \, b$, $a \, b$, $a$, $b \, b$'dir. Formül $f \circ (h \otimes g)$'dir.
:::

::: solution exr:strd-orders
1. $5!/(2! \, 3!) = 10$ tane vardır: LLRRR, LRLRR, LRRLR, LRRRL, RLLRR, RLRLR, RLRRL, RRLLR, RRLRL, RRRLL.
2. $4!/(1! \, 1! \, 2!) = 12$ tane vardır.
:::

::: solution exr:strd-equal
1 ve 2, $u = v = w = ()$ olan bir hamleyle denktir. 5 ve 6 da denktir: 5'te $e$'nin hedefi boştur ve $u = v = w = ()$ olan hamle $(a, f, ())$, $((), e, a)$ verir. Başka ikili yoktur. 1-4 diyagramlarının hedefi $a \, a$, 5 ve 6'nınki $a$'dır. 1'in sınıfı $\{1, 2\}$'dir, çünkü bu ikisinin başka hamlesi yoktur. 3'ün sınıfında 3 ve $(a, f, ()), ((), g, a)$ vardır. 4 diyagramının hamlesi yoktur.
:::

::: solution exr:strd-floating
1. Bu, $s \colon () \to ()$ ve $f \colon p \to q$ diyagramları için @lem:strd-exchange lemmasıdır: $(1_{()} \cdot f) \circ (s \cdot p) \sim (s \cdot q) \circ f$. $s$ sağda iken lemmayı $f$ ve $s$'ye uygularız.
2. Her iki diyagramın da bir katmanı vardır, dolayısıyla hamleleri yoktur. $((), s, a)$ ve $(a, s, ())$ katmanları farklıdır.
3. $q = ()$ ise $s \cdot q = s = q \cdot s$ olur ve her iki yan aynı listedir. $p = ()$ ise madde 1 $(s \cdot q) \circ f \sim f \circ s$ verir, $s$ sağda iken de $(q \cdot s) \circ f \sim f \circ s$ verir. Demek ki bir skaler, üstünde ip olmayan bir kutunun çevresinden dolaşabilir.
:::

::: solution exr:strd-subsets
1. @eq:strd-move içinde $s(f) = s(g) = ()$ ve $t(f) = t(g) = a$'dır. $u = a^j$ ve $v = a^l$ ile $(j, j + 1 + l)$ sayılarının yerine $(j + l, j)$ konur. Demek ki kural, $j' > j$ için $(j, j') \leftrightarrow (j' - 1, j)$'dir.
2. Komşu iki $(x, y)$ sayısı için $x \ge y$ ise kural onların yerine $(y, x + 1)$ koyar ve bunlar artandır. Bütün sayıların toplamı 1 artar. Sayılar en çok $n - 1$'dir, dolayısıyla toplam sınırlıdır ve süreç sona erer. Sonunda bütün komşular artandır.
3. $j_1 < \dots < j_{n - m}$ artan sayılarına sahip $a^m \to a^n$ diyagramları, $\{0, \dots, n - 1\}$'in $n - m$ elemanlı alt kümelerine karşılık gelir. Sonra gelen her kutu öncekilerin sağında durur, dolayısıyla $j_1, \dots, j_{n - m}$, yeni iplerin hedefteki, 0'dan başlayarak sayılan yerleridir. Her alt küme ortaya çıkar: $j_i \le n - 1 - (n - m - i) = m + i - 1$'dir ve bu, $i$ numaralı katmanın üstündeki iplerin sayısıdır. Demek ki en çok $\binom{n}{n - m} = \binom{n}{m}$ sınıf vardır. Farklı iki alt küme farklı sınıflar verir. Bunun için nesneleri $0, 1, 2, \dots$, morfizmaları kesin artan $\{1, \dots, m\} \to \{1, \dots, n\}$ dönüşümleri ve çarpımı dönüşümlerin yan yana konması olan kategoriyi alın. Bu kategori katıdır. $X_i$, $\emptyset \to \{1\}$ boş dönüşümü olmak üzere $X_a = 1$ ataması, bir diyagramı, görüntüsü eski iplerin kümesi olan dönüşüme gönderir. Yerleri 1'den başlayarak sayarsak bu, alt kümenin tümleyenidir.
:::

::: solution exr:strd-discrete
1. Kutu olmayınca katman da yoktur, dolayısıyla her diyagram bir $1_p$'dir. Nesneler $a^n$ sözcükleridir ve $\mathcal{D}(\Sigma)$, yalnızca birim morfizmaları olan bir monoidal kategori olarak $(\mathbb{N}, +)$ monoididir.
2. Bir hamle katman sayısını korur, dolayısıyla bu sayı bir sınıf için tanımlıdır ve bileşke altında sayılar toplanır. $e \circ d \sim 1_p$ ise $d$ ile $e$'nin sayılarının toplamı 0'dır. Demek ki her ikisinin de katmanı yoktur ve $d$ bir birim morfizmadır.
3. $a$ ve $b$ harflerini, $f \colon a \to b$ ve $g \colon b \to a$ kutularını ve $g \circ f = 1_a$ ile $f \circ g = 1_b$ kurallarını alın.
:::

::: solution exr:strd-mirror
1. Birleşme yasasının ayna görüntüsü, yanları yer değiştirmiş aynı yasadır. İki birim kuralı birbiriyle yer değiştirir.
2. Birim kuralı ve $z$ için olan kural gereğince $z = z \circ m \circ (i \otimes 1) = m \circ (z \otimes 1) \circ (i \otimes 1) = m \circ (z i \otimes 1)$ olur. Ayna görüntüsü şunu söyler: $m \circ (1 \otimes z) = z \circ m$ ise $z = m \circ (1 \otimes z i)$.
3. $\delta \colon a \to a \, a$ ve $e \colon a \to ()$ olan bir komonoid için: $(z \otimes 1) \circ \delta = \delta \circ z$ ise $z = (e z \otimes 1) \circ \delta$.
:::

::: solution exr:strd-functor-image
1. $v = r(s(f))$ ve $w = r(t(f))$ ile $(FX)_f = \varphi_w^{-1} \circ F(X_f) \circ \varphi_v$ alın.
2. Bir parantezli bileşkeyi adım adım kontrol etmek yeterlidir. Bir $c$ formel izomorfizması için $\varphi_w \circ c(FX) = F(c(X)) \circ \varphi_v$ eşitliği @thm:mlch-iterated teoreminin bir parçasıdır. Bir $z[X_f]$ adımı için parantezli $z$ sözcüğü üzerinde tümevarım kullanırız. $z = \bullet$ için bu, madde 1'deki tanımdır. $z = z' \otimes y$ için $\varphi_z = \varphi \circ (\varphi_{z'} \otimes \varphi_y)$ olur ve iddia, $z'$ için olan iddiadan ve $\varphi$'nin doğallığından çıkar. $z = y \otimes z'$ durumu aynıdır.
3. $d_{v, w}(X) = e_{v, w}(X)$ ise madde 2 gereğince $\varphi_w \circ d_{v, w}(FX) = \varphi_w \circ e_{v, w}(FX)$ olur ve $\varphi_w$ bir izomorfizmadır.
:::

::: solution exr:strd-composite
Resim $L' \, L$ ipleriyle başlar. Onların sağında, altında $R \, L$ olmak üzere $\eta$ yayı açılır ve onun içinde $\eta'$ yayı açılır. Sonra $\varepsilon$ ilk $L$'yi $R$ ile, $\varepsilon'$ ise ilk $L'$'yü $R'$ ile birleştirir. Formüllerle katmanlar şunlardır:
$$ L' L \eta , \quad L' L R \eta' L , \quad L' \varepsilon R' L' L , \quad \varepsilon' L' L . $$
$\eta'$ ve $\varepsilon$ kutuları, $\varepsilon$ solda olmak üzere, yan yana durur. Onların yerlerini değiştiririz:
$$ L' L \eta , \quad L' \varepsilon L , \quad L' \eta' L , \quad \varepsilon' L' L . $$
İlk iki katman $L' \bigl( (\varepsilon L) \circ (L \eta) \bigr) = 1$'dir. Son ikisi $\bigl( (\varepsilon' L') \circ (L' \eta') \bigr) L = 1$'dir. Öbür zikzak denklemi de aynı biçimde çıkar.
:::

::: solution exr:strd-random
`examples/F14/strings` klasöründeki `strings` Go paketinde program vardır ve paketin testi bu iki çalıştırmayı rastgele sayıların sabit bir başlangıcıyla yapar. Üstünde ve altında ipler olan 8 kutu için en küçük sınıfta 1 diyagram vardı, ortanca 77, en büyüğü 888 idi. Bu, $8! = 40\,320$'nin çok altındadır. Aralarında $() \to a$ ve $a \to ()$ bulunan 6 kutu için sayılar 6, 211 ve 5670 oldu. Sonuncusu $6! = 720$'den büyüktür. Demek ki, @ex:strd-cup örneğindeki gibi, boş sözcükler varken kutuların bir sırası birkaç diyagrama karşılık gelebilir. Sizin sayılarınız farklı olacaktır, ama ikinci çalıştırmada büyük sınıflar ortaya çıkmalıdır.
:::

::: solution exr:strd-lean
`whisker_exchange` lemması yer değiştirme hamlesidir. Gerisi, bir yana ip eklemenin bileşkelerle uyumlu olması kuralıdır.

```lean
example {C : Type*} [Category C] [MonoidalCategory C] {A B D A' B' D' : C}
    (f : A ⟶ B) (g : B ⟶ D) (h : A' ⟶ B') (k : B' ⟶ D') :
    (f ▷ A' ≫ B ◁ h) ≫ (g ▷ B' ≫ D ◁ k) = (f ≫ g) ▷ A' ≫ D ◁ (h ≫ k) := by
  with_panel_widgets [Mathlib.Tactic.Widget.StringDiagram]
    simp only [comp_whiskerRight, MonoidalCategory.whiskerLeft_comp, Category.assoc]
    rw [← Category.assoc (B ◁ h), whisker_exchange, Category.assoc]
```
:::

::: solution exr:strd-mates
1. Resmin üstünde $R'$ ipi vardır. Onun solunda, altında $R$ ve $L$ ipleri olmak üzere $\eta$ yayı açılır. $\theta$ kutusu $L$'yi $L'$'ye çevirir ve $\varepsilon'$, $L'$ ile $R'$'yü birleştirir. $\theta = 1_L$ için bu, ikinci zikzaktır.
2. $\hat\theta \circ \hat\theta'$ resminin katmanları $\eta'$, $\theta'$, $\varepsilon''$, $\eta$, $\theta$, $\varepsilon'$'dür. $\eta$ ve $\theta$ kutuları ilk üçünün solunda durur, dolayısıyla hamleler onları en üste getirir. O zaman $\varepsilon'$, $\theta'$ ve $\varepsilon''$'nün solunda durur, dolayısıyla her ikisinin de üstüne çıkar. Yeni sıra şudur:
$$ \eta R'' , \quad R \theta R'' , \quad R L' \eta' R'' , \quad R \varepsilon' L' R'' , \quad R \theta' R'' , \quad R \varepsilon'' . $$
Üçüncü ve dördüncü katman $R \bigl( (\varepsilon' L') \circ (L' \eta') \bigr) R'' = 1$'dir. Geriye $\theta' \circ \theta$'nın eşi kalır.
3. $\sigma \colon R' \Rightarrow R$ için $\check\sigma = (\varepsilon L') \circ (L \sigma L') \circ (L \eta') \colon L \Rightarrow L'$ olsun. $\sigma = \hat\theta$ koyarsak hamleler $\varepsilon$'u $\eta$'nın dönüşüne getirir ve geriye $L$'nin bir zikzağı ile $L'$'nün bir zikzağı kalır. Demek ki $\check\sigma = \theta$ olur ve aynı biçimde $\theta = \check\sigma$ için $\hat\theta = \sigma$ olur. $R = R'$ ise ve $L$ ile $L'$ onun iki sol eşleniği ise, $1_R$'ye karşılık gelen dönüşümler, madde 1 ve 2 gereğince, birbirinin tersidir.
:::

::: solution exr:strd-trees
$r_1 = 1_a$ ve $r_{j + 1} = m \circ (r_j \otimes 1) \colon a^{j + 1} \to a$ olsun.

*Adım 1: $m \circ (r_i \otimes r_j) = r_{i + j}$.* $j = 1$ için bu, tanımdır. $j$'den $j + 1$'e geçişte
$$ m \circ (r_i \otimes r_{j + 1}) = m \circ (1 \otimes m) \circ (r_i \otimes r_j \otimes 1) = m \circ (m \otimes 1) \circ (r_i \otimes r_j \otimes 1) = m \circ (r_{i + j} \otimes 1) = r_{i + j + 1} . $$

*Adım 2: her $a^k \to a^n$ morfizması, $k_1 + \dots + k_n = k$ ve bütün $k_i \ge 1$ olmak üzere $r_{k_1} \otimes \dots \otimes r_{k_n}$'dir.* Katman sayısı üzerinde tümevarım kullanırız. Katman yoksa bütün $k_i$'ler 1'dir. Son katman $(a^j, m, a^l)$ ise onun üstündeki diyagram bu biçimde $n + 1$ çarpanlı bir çarpımdır. $m$ kutusu komşu iki çarpanı birleştirir ve adım 1 gereğince bunlar bir çarpan olur.

*Adım 3: bu morfizmalar birbirinden farklıdır.* Nesneleri $0, 1, 2, \dots$, morfizmaları azalmayan örten $\{1, \dots, k\} \to \{1, \dots, n\}$ dönüşümleri ve çarpımı dönüşümlerin yan yana konması olan kategoriyi alın. Bu kategori katı monoidaldir. $X_m$, $\{1, 2\} \to \{1\}$ dönüşümü olmak üzere $X_a = 1$ ataması birleşme yasasını sağlar. @prop:strd-presentation gereğince bu, bir funktör verir. Funktör, $r_{k_1} \otimes \dots \otimes r_{k_n}$'yi, her $i$ değerini tam olarak $k_i$ kez alan dönüşüme gönderir. Demek ki $k_i$ sayıları belirlenmiştir.

$k_i \ge 1$ olmak üzere $k = k_1 + \dots + k_n$ yazmanın yollarının sayısı $\binom{k - 1}{n - 1}$'dir: $k$ nokta arasındaki $k - 1$ boşluktan $n - 1$ tanesini seçeriz.
:::

::: solution exr:strd-cancel
1. $d \cdot a$'nın her katmanı $(u, f, v \, a)$ biçimindedir; burada son harf, eklediğimiz ipe aittir. Bir hamlenin bu biçimi koruduğunu gösteririz. @eq:strd-move içindeki birinci ikilide ikinci katman $(u \, t(f) \, v, g, w)$'dir, dolayısıyla $w = w' a$ olur. O zaman ikinci ikilinin katmanlarının sağındaki sözcükler $w' a$ ve $v \, t(g) \, w' a$'dır ve onlar da bu biçimdedir. Öbür yön aynıdır. Bütün katmanlardan son $a$'yı kaldırırsak hamle, $u, v, w'$ sözcükleriyle bir hamle olur. Demek ki $d \cdot a$'dan $e \cdot a$'ya giden bir hamle dizisi, $d$'den $e$'ye giden bir dizi verir.
2. $\times$ ile $\mathsf{Set}$'i ve $A = \emptyset$ alın. Farklı iki $h, k \colon Y \to Z$ dönüşümü için $h \times 1_\emptyset$ ve $k \times 1_\emptyset$'nin her ikisi de boş dönüşümdür.
:::

::: hint exr:strd-normal-form
Madde 1'de, hiçbir kaynak ve hiçbir hedef boş olmadığından, üst doğrudan her kutunun içinden geçip alt doğruya giden bir ip yolu vardır. Öbür kutuların her biri bu yolun üzerinde, solunda ya da sağındadır ve bir hamle bunu değiştirmez. Demek ki iki kutu en çok bir kez yer değiştirir. Sonra, bir diyagram üzerindeki farklı iki hamlenin ortak bir diyagrama kadar sürdürülebileceğini gösterin. İki katman ikilisi ya ayrıktır ya da bir ortak katmanı vardır. Madde 2 kaynağın ana teoremidir ve orada bu yollar yoktur.
:::
