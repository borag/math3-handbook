---
title: "Çözümler"
source: content/F8-model-theory/10-morley-rank/solutions.md
source_hash: "275a3f64"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:morr-opening
1. $a \in M$ için $\{a\} \times M^2$ kümelerini alın. Bunlar ayrıktır ve $(x, y) \mapsto (a, x, y)$, büyüklüğü en az $2$ olan $M^2$'den tanımlanabilir, birebir örten bir dönüşümdür.
2. Her $x \in \mathbb{C}$ için $y^2 = 1 - x^2$ denkleminin bir $y$ çözümü vardır. Demek ki çember sonsuzdur ve noktaları büyüklüğünün en az $1$ olduğunu gösterir. Birebir örten dönüşüm $(x, y) \mapsto x + iy$'dir: $(x + iy)(x - iy) = 1$'dir, dolayısıyla değer $0$ değildir. $t \neq 0$ için $x + iy = t$ olan tek noktada $x - iy = 1/t$'dir, dolayısıyla $x = (t + 1/t)/2$ ve $y = (t - 1/t)/(2i)$ olur.
3. Her sınıf, $E(x, a)$ olan $x$'lerin kümesi olarak tanımlanabilirdir. Sonsuzdur, dolayısıyla büyüklüğü en az $1$'dir. Sonsuz sayıda sınıf vardır ve bunlar ayrıktır.
:::

::: answer chk:morr-rank
1. @prop:morr-rank-rules önermesinin 3. maddesi gereğince $\operatorname{MR}(X)$ ile $\operatorname{MR}(Y \setminus X)$'in büyük olanı $\alpha$'dır. İkisi de $\alpha$ olabilir: $Y$, $\mathbb{C}^2$ içindeki $x = 0$ ve $x = 1$ doğrularının birleşimi, $X$ de bunlardan biri olsun.
2. Küme, $f = x(xy - 1)$ için $V(f)$'dir, dolayısıyla @ex:morr-plane gereğince rankı $1$'dir. Doğrudan: $xy = 1$ ile $\mathbb{C} \setminus \{0\}$ arasında, $x = 0$ ile de $\mathbb{C}$ arasında tanımlanabilir, birebir örten bir dönüşüm vardır. İkisinin de rankı $1$'dir ve kuralların 3. maddesi uygulanır.
3. $X$'in hiçbir tanımlanabilir alt kümesinin rankının $\beta$ olmadığını varsayalım. $\operatorname{MR}(Z) \geq \beta$ olan her tanımlanabilir $Z \subseteq X$ için $\operatorname{MR}(Z) \geq \gamma$ olduğunu $\gamma \geq \beta$ üzerinde tümevarımla gösteririz. $\gamma = \beta$ için ve limitler için bu doğrudan görülür. $\gamma$ için geçerli olsun. $Z$'nin rankı $\beta$ değildir, dolayısıyla en az $\beta + 1$'dir. Demek ki $Z$, rankı en az $\beta$ olan sonsuz sayıda ayrık tanımlanabilir küme içerir. Tümevarımla bunların rankları en az $\gamma$'dır ve $\operatorname{MR}(Z) \geq \gamma + 1$ olur. $Z = X$ için bu, $\operatorname{MR}(X) = \infty$ verir; bu bir çelişkidir.
:::

::: answer chk:morr-degree
1. $V(f)$, $y = x^2$ ve $y = x^2 + 1$ parabollerinin ve $y = x$ doğrusunun birleşimidir. Paraboller ayrıktır. Doğru onlarla $x^2 - x = 0$ olan ve $x^2 - x + 1 = 0$ olan yerlerde, dört noktada kesişir. Üç eğrinin her biri ile $\mathbb{C}$ arasında tanımlanabilir, birebir örten bir dönüşüm vardır, dolayısıyla rankı $1$ ve derecesi $1$'dir. Sonlu sayıda nokta bunu değiştirmez. Demek ki rank $1$, derece $3$'tür.
2. $\alpha$ ortak rank olsun. $X$'in, rankı $\alpha$ olan ayrık alt kümeleri $Y$'nin de alt kümeleridir, dolayısıyla @thm:morr-degree teoreminin 2. maddesi gereğince $\operatorname{MD}(X) \leq \operatorname{MD}(Y)$ olur. $\operatorname{MR}(Y \setminus X) = \alpha$ ise $\operatorname{MD}(Y) = \operatorname{MD}(X) + \operatorname{MD}(Y \setminus X) > \operatorname{MD}(X)$ olur. $\operatorname{MR}(Y \setminus X) < \alpha$ ise ikinci kural gereğince $\operatorname{MD}(Y) = \operatorname{MD}(X)$ olur.
3. $\sqrt[3]{2}$'nin tipini alın. $x^3 = 2$ formülü onun içindedir ve üç çözümü vardır. $\mathbb{C}$'nin otomorfizmaları üç kökün her birini öbür köklerin her birine götürür, dolayısıyla üçünün de tipi budur. Tipin her formülünün çözümleri arasında bu üçü de vardır. Demek ki en küçük rank $0$, en küçük derece $3$'tür.
:::

::: answer chk:morr-omega-stable
1. Bir elemanter genişlemede, $A$ dışındaki iki elemanın yerlerini, $A$'nın her noktasını sabit bırakan bir permütasyon değiştirir. Demek ki $A$ üzerindeki tipler, $A$'nın elemanlarının tipleri ve $A$ dışındaki bir elemanın, bir genişlemede gerçeklenen tek bir tipidir. $\lvert A \rvert + 1$ tip vardır ve $\lvert A \rvert \leq \kappa$ ve $\kappa$ sonsuzsa $\lvert A \rvert + 1 \leq \kappa$ olur.
2. $A = \emptyset$ ile @lem:morr-stable-tuples gereğince her $S_n(\emptyset)$ sayılabilirdir. Bu, küçük teorinin tanımıdır.
:::

::: answer chk:morr-strongly-minimal
1. Hayır. Birinci küme de onun birleşim içindeki tümleyeni de sonsuzdur. Rank $1$, derece $1 + 1 = 2$'dir.
2. $f(x) = y$ formülü için, @prop:morr-sm-tests önermesindeki test 3 gereğince öyle bir $k$ vardır ki her lifin ya en çok $k$ elemanı vardır ya da $D$'nin en çok $k$ elemanı onun dışındadır. Sonsuz $D$ kümesinde sonlu bir lif birinci türdendir. Demek ki bütün liflerin en çok $k$ elemanı vardır ve bu her $\mathfrak{N}$ elemanter genişlemesinde geçerlidir. Orada $X' \subseteq D'$ tanımlanabilir olsun. $f^{-1}(X')$ ve $f^{-1}(D' \setminus X')$ kümeleri $D$'yi ikiye ayırır, dolayısıyla biri sonludur; görüntüsü de sonludur. $D$ sonsuz ve lifler sonlu olduğundan $D'$ de sonsuzdur.
3. Her $5 + k$ tam sayısı $5$'ten tanımlanabilirdir, dolayısıyla $\operatorname{acl}(\{5\}) = \mathbb{Z}$ olur. Ötelemeler otomorfizmalardır, dolayısıyla boş olmayan hiçbir sonlu küme $\emptyset$ üzerinde tanımlanabilir değildir ve $\operatorname{acl}(\emptyset) = \emptyset$ olur. Demek ki $9 \in \operatorname{acl}(\{5\})$ ve $9 \notin \operatorname{acl}(\emptyset)$'dir. Değiştirme özelliği $5 \in \operatorname{acl}(\{9\})$ olmasını ister ve gerçekten de $S^4(5) = 9$, $5$'i $9$'dan tanımlar.
:::

::: answer chk:morr-pregeometry
1. $\{(1,1,0), (1,0,0)\}$. Vektörler bağımsızdır, $(0,1,0)$ onların farkıdır ve $(2,0,0)$ ikincinin iki katıdır.
2. $\operatorname{cl}(X) = X$ olduğundan 1. özellik geçerlidir. 2. ve 3. özellikler doğrudan görülür: $B$'nin en az iki elemanı varsa, iki elemanlı bir alt kümesinin kapanışı zaten $X$'tir. Değiştirme özelliği için $c \in \operatorname{cl}(B \cup \{b\})$ ve $c \notin \operatorname{cl}(B)$ olsun. O zaman $B$'nin en çok bir elemanı vardır. $B = \emptyset$ ise $c = b$ olur. $B = \{a\}$ ise $c \neq a$'dır, dolayısıyla $\operatorname{cl}(\{a, c\}) = X$, $b$'yi içerir. Farklı iki eleman bağımsızdır ve kapanışları $X$'tir. Demek ki boyut $2$'dir.
3. $\mathbb{Q}$ üzerinde sayılabilir modellerin boyutları $1, 2, 3, \dots$ ve $\aleph_0$'dır, dolayısıyla bunlardan $\aleph_0$ tane vardır. $\mathbb{F}_2$ üzerinde sonlu boyutlu bir uzay sonludur. Demek ki tek boyut $\aleph_0$'dır ve bir sayılabilir model vardır.
:::

::: answer chk:morr-rank-dimension
1. $x = y$ ve $y = z$ parçalarının her biri ile $D^2$ arasında tanımlanabilir, birebir örten bir dönüşüm vardır, dolayısıyla ikisinin de rankı $2$ ve derecesi $1$'dir. Bunlar, rankı $1$ olan $x = y = z$ kümesinde kesişir. Demek ki rank $2$, derece $2$'dir.
2. $\mathbb{Q}(\pi, \pi^2, \sqrt{2})$ cismi $\mathbb{Q}(\pi)$ üzerinde cebirseldir ve $\pi$ aşkındır. Demek ki rank $1$'dir.
3. Yalnızca $b = 0$ için. $x = c$ üzerindeki lif $\{y : b y^2 = b c\}$'dir. $\mathbb{C}$'nin bir alt kümesidir, dolayısıyla rankı hiçbir zaman $2$ değildir ve 1. koşul geçerli değildir. $b \neq 0$ ise her lifin en çok iki noktası vardır, dolayısıyla hiçbir $c$'nin lifinin rankı $1$ değildir ve 2. koşul geçerli değildir. $b = 0$ ise her lif $\mathbb{C}$'dir ve 2. koşul geçerlidir.
:::

::: answer chk:morr-groups
1. @ex:morr-sm-examples gereğince $V$ güçlü minimaldir: $0$ ve $1$ skalerleri grup diline hiçbir şey eklemez. İndeksi sonlu olan tanımlanabilir bir alt grup sonsuzdur, dolayısıyla sonlu tümleyenlidir ve ikinci bir yan kümesi yoktur. Sıfırdan farklı $V \to \mathbb{F}_2$ doğrusal formlarının çekirdeklerinin indeksi $2$'dir, ama bunlar tanımlanabilir değildir.
2. $G$, $H = \{x = y\}$ ile, $H$'nin bir yan kümesi olan $\{x = -y\}$'nin birleşimidir. $H$ grubu tanımlanabilir bir dönüşümle $\mathbb{C}^*$'a izomorftur, dolayısıyla bağlantılıdır. @ex:morr-components örneğinin 1. maddesindeki gibi $G^\circ = H$ olur. Rank $1$, derece de $2$ olan indekstir.
3. $a_i$'nin seçimi $b_j p = p$'yi, yani soldan bir ötelemeyi kullanır. $b_j$'nin seçimi $q a_i = q$'yu, yani sağdan bir ötelemeyi kullanır.
:::

::: answer chk:morr-fields
1. Adım 3 gereğince $c^3 - c = a$ olan bir $c \in K$ vardır. $e \in \mathbb{F}_3$ için $(c + e)^3 - (c + e) = c^3 - c + e^3 - e = a$ olur. Demek ki $c$, $c + 1$ ve $c + 2$ üç çözümdür.
2. $\mathbb{R}$ içinde adım 2 başarısız olur: sıfırdan farklı kareler $\mathbb{R}^\times$'ın indeksi $2$ olan tanımlanabilir bir alt grubunu oluşturur. $\overline{\mathbb{F}_p}(t)$ içinde adım 3 başarısız olur: $t$ bir $p$. kuvvet değildir.
3. Adım 6, derecesi daha küçük olan bir $(F', F(\zeta))$ ikilisi bulur ve onun $F'$ cismi, $K$'nin, $K$'den farklı olabilen sonlu bir genişlemesidir. Demek ki en küçük derece bütün ikililer üzerinde alınmalıdır.
:::

## Alıştırmalar

::: solution exr:morr-first-ranks
@prop:morr-rank-rules önermesinin 2. maddesi gereğince $5$ noktalı kümenin rankı $0$'dır ve derecesi $5$'tir. Boş kümenin rankı $-\infty$'dur ve derecesi yoktur. $M$'den $5$ nokta çıkarılınca kalan küme sonsuzdur, dolayısıyla rankı en az $1$'dir. Tanımlanabilir alt kümeleri, elemanter genişlemelerde de, sonlu ya da sonlu tümleyenlidir (@ex:morr-sm-examples). Demek ki rank $1$, derece $1$'dir.
:::

::: solution exr:morr-square
$M$ güçlü minimaldir, dolayısıyla @thm:morr-rank-dimension gereğince $\operatorname{MR}(M^2) = 2$ olur. “$\geq$”nin doğrudan bir ispatı için $\{a\} \times M$ sütunlarını alın. İkinci kısım için $a \in M$ seçin ve şu kümeyi alın:
$$ X = \{(x, y) : x = a\} \cup \{(x, y) : y = a\} \cup \{(x, y) : x = y\} . $$
Üç kümenin her biri ile $M$ arasında tanımlanabilir, birebir örten bir dönüşüm vardır, dolayısıyla rankı $1$ ve derecesi $1$'dir. Bunların herhangi ikisi yalnızca $(a, a)$'da kesişir. Demek ki $X$'in rankı $1$, derecesi $3$'tür.
:::

::: solution exr:morr-cross
$X$, tek bir noktada kesişen $x = 0$ ve $y = 0$ doğrularının birleşimidir. Her doğrunun rankı $1$ ve derecesi $1$'dir. Demek ki $\operatorname{MR}(X) = 1$ ve $\operatorname{MD}(X) = 2$ olur. $\operatorname{MR}(\mathbb{C}^2) = 2$ ve $\operatorname{MD}(\mathbb{C}^2) = 1$'dir. $X$'in rankı daha küçük olduğundan tümleyenin rankı $2$, derecesi $1$'dir.
:::

::: solution exr:morr-three-vectors
$w = u - 2v$'dir, dolayısıyla $\{u, v\}$ üç vektörün hepsini gerer. Üçünden hiçbir ikisi orantılı değildir. Demek ki boyut $2$'dir ve tabanlar $\{u, v\}$, $\{u, w\}$ ve $\{v, w\}$ kümeleridir. $\{v\}$ üzerinde $u$ vektörü, $\emptyset$'nin kapanışı olan $v$ doğrusunda değildir ve $w$, $u$'nun kapanışındadır. Demek ki $\dim(u, w / v) = 1$ olur. O zaman $\dim(u, v, w) = 2 = 1 + 1 = \dim(v) + \dim(u, w / v)$ olur.
:::

::: solution exr:morr-orders
$\varphi$ ve sonsuz $D$ kümesi, sonlu $F$ parametre kümesiyle tanımlanmış olsun. $r \in \mathbb{Q}$ için $c_r$ sabitlerini ve $M$'nin elemanları için adlar ekleyin. $\mathfrak{M}$'nin elemanter diyagramını, bütün $r$ için $c_r \in D$ ve $r < s$ için $\varphi(c_r, c_s)$ cümleleriyle birlikte ele alın. Sonlu bir parçada sonlu sayıda $c_r$ sabiti geçer. $D$'nin o kadar farklı elemanını seçin ve bunları sabitlere sıralarına göre verin. Demek ki $\mathfrak{M}$ bu parçayı sağlar. Kompaktlık gereğince bir $\mathfrak{N}$ elemanter genişlemesinin istenen $c_r$ elemanları vardır.

$A$, $F$'den ve bütün $c_r$'lerden oluşsun. Sayılabilirdir. $t \in \mathbb{R} \setminus \mathbb{Q}$ için $\Sigma_t(x)$; $x \in D$'den, bütün rasyonel $r < t$ için $\varphi(c_r, x)$'ten ve bütün rasyonel $s > t$ için $\varphi(x, c_s)$'den oluşsun. $q$, $t$'ye yeterince yakın olmak üzere bir $c_q$ elemanı verilen sonlu bir parçayı sağlar. Demek ki $\Sigma_t$ bir kısmi tiptir. $t < t'$ ve $q \in \mathbb{Q}$ olmak üzere $t < q < t'$ ise $\Sigma_t$, $\varphi(x, c_q)$'yu, $\Sigma_{t'}$ ise $\varphi(c_q, x)$'i içerir. Hiçbir eleman ikisini birden sağlamaz. Demek ki $S_1(A)$'nın en az $2^{\aleph_0}$ elemanı vardır.
:::

::: solution exr:morr-integers
1. Bir $s = s_0 \cdots s_{n-1}$ ikili kelimesi için $r_s = \sum_{i<n} s_i 2^i$ olsun ve $\varphi_s(x)$, $x = 2^n y + r_s \cdot 1$ olan bir $y$ bulunduğunu söylesin. $2^n y$ ve $r_s \cdot 1$ toplamlar olduğundan bu, parametresi $1$ olan bir formüldür. $r_s + 2^n \mathbb{Z}$ yan kümesini tanımlar; bu, $\varphi_{s0}$'ın $r_s + 2^{n+1} \mathbb{Z}$ yan kümesiyle $\varphi_{s1}$'in $r_s + 2^n + 2^{n+1} \mathbb{Z}$ yan kümesinin ayrık birleşimidir. Sonsuz bir ikili dizi için, onun boyunca olan formüllerin çözümleri vardır ve her biri öncekileri gerektirir, dolayısıyla bir kısmi tip oluştururlar. Farklı iki dizi çelişen tipler verir. Demek ki $S_1(\{1\})$'in $2^{\aleph_0}$ elemanı vardır.
2. $\mathbb{Z}$'nin $\aleph_0$-doygun bir $Z$ elemanter genişlemesinde çalışın. $\operatorname{MR}(Z)$'nin bir $\alpha$ ordinali olduğunu varsayalım ve $d$ derece olsun. $x \mapsto 2x$ dönüşümü $Z$'den $2Z$'ye tanımlanabilir, birebir örten bir dönüşümdür, dolayısıyla $2Z$'nin rankı $\alpha$, derecesi $d$'dir. Aynısı $1 + 2Z$ için de doğrudur. Ama $Z$, $2Z$ ile $1 + 2Z$'nin ayrık birleşimidir, çünkü bu $\mathbb{Z}$ içinde geçerlidir. Demek ki derecesi $2d$'dir; bu bir çelişkidir.
:::

::: solution exr:morr-predicates
Ayrık ve sonlu $I, J \subseteq \mathbb{N}$ kümeleri için $C(I, J)$, $i \in I$ için $P_i$'nin içinde olan ve $j \in J$ için $P_j$'nin içinde olmayan elemanların kümesi olsun. Varsayım $\aleph_0$-doygun bir elemanter genişlemeye geçer. Orada her $C(I, J)$'nin rankının en az $\alpha$ olduğunu $\alpha$ üzerinde tümevarımla gösteririz. $\alpha = 0$ için bu varsayımdır ve limitler doğrudan görülür. $m$, $I \cup J$'nin bütün elemanlarından büyük olsun. $n \in \mathbb{N}$ için şunu koyun:
$$ D_n = C(I \cup \{m + n\}, \ J \cup \{m, m + 1, \dots, m + n - 1\}) . $$
Bunlar $C(I, J)$'nin ayrık alt kümeleridir ve tümevarımla her birinin rankı en az $\alpha$'dır. Demek ki $\operatorname{MR}(C(I, J)) \geq \alpha + 1$ olur. $I = J = \emptyset$ için bu, iddiadır.

$X \subseteq \mathbb{N}$ için, $i \in X$ olan $P_i(x)$ ve $j \notin X$ olan $\neg P_j(x)$ formülleri $\emptyset$ üzerinde bir kısmi tip oluşturur. Farklı $X$ kümeleri çelişen tipler verir, dolayısıyla $S_1(\emptyset)$'nin en az $2^{\aleph_0}$ elemanı vardır. Formüllerin sayısı sayılabilir olduğundan daha çok eleman yoktur.
:::

::: solution exr:morr-rank-omega
1. $x$'in $E_{i+1}$ içindeki sınıfı, $j > i$ olan $x_j$ terimlerini belirler. $x_i$ terimi serbesttir ve değeri $E_i$ içindeki sınıfı verir. Demek ki $E_{i+1}$'in her sınıfında $E_i$'nin sonsuz sayıda sınıfı vardır. Bu, cümlelerle ifade edilir, dolayısıyla $\aleph_0$-doygun her $\mathfrak{N}$ elemanter genişlemesinde geçerlidir. $i$ üzerinde tümevarımla, $E_i$'nin $\mathfrak{N}$ içindeki her sınıfının rankı en az $i$'dir: $E_0$'ın bir sınıfı bir noktadır, $E_{i+1}$'in bir sınıfı ise $E_i$'nin sonsuz sayıda ayrık sınıfını içerir. Demek ki her $i$ için $\operatorname{MR}(M) \geq i$ ve $\operatorname{MR}(M) \geq \omega$ olur.
2. *Homojenlik.* $A \subseteq N$ sonlu olsun ve $X \subseteq N$, $E_0, \dots, E_k$ bağıntılarıyla ve $A$ içindeki parametrelerle tanımlanmış olsun. $1 \leq l \leq k + 1$ olsun; burada $E_{k+1}$, bütün elemanların bağıntıda olduğu anlamına gelir. $C$, $E_l$'nin bir sınıfı, $O$ da $C$'nin, $A$'nın hiçbir elemanıyla $E_{l-1}$ bağıntısında olmayan elemanlarının kümesi olsun. $X$'in $O$'yu içerdiğini ya da $O$'dan ayrık olduğunu öne sürüyoruz. $c \in O \cap X$ ve $c' \in O \setminus X$ olduğunu varsayalım. $E_0, \dots, E_k$'nin dili için, $\mathfrak{N}$'nin $A$'yı, $c$'yi ve $c'$'yü içeren sayılabilir bir $\mathfrak{N}'$ elemanter alt yapısını alın. Onda, $i \leq k$ olmak üzere $E_{i+1}$'in her sınıfı $E_i$'nin tam olarak $\aleph_0$ sınıfının birleşimidir. Demek ki $E_{l-1}$'den $E_0$'a inerek sınıfları sınıflarla eşleyebiliriz. Bu, $c$'nin $E_{l-1}$ içindeki sınıfından $c'$'nün $E_{l-1}$ içindeki sınıfına, $c$'yi $c'$'ye götüren bir izomorfizma verir. İki sınıf farklıysa bu izomorfizma ve tersiyle yerlerini değiştirin. Eşitse onu bu sınıf üzerinde kullanın. Öbür bütün elemanlar sabit kalsın. Bu, $\mathfrak{N}'$'nün, $A$'nın her noktasını sabit bırakan ve $c$'yi $c'$'ye götüren bir otomorfizmasıdır; bu bir çelişkidir.

   *Üst sınırlar.* Önce $l \geq 1$ ve $C$, $E_l$'nin bir sınıfı olsun. Rankının $l$ olduğunu $l$ üzerinde tümevarımla gösteririz. $X, Y \subseteq C$ ayrık ve tanımlanabilir olsun ve ikisi için $k \geq l$ ve $A$ seçin. İkisinden biri, diyelim $X$, $O$'dan ayrıktır. Demek ki $X$, $E_{l-1}$'in sonlu sayıda sınıfının içindedir ve rankı en çok $l - 1$'dir. O hâlde $C$, rankı en az $l$ olan ayrık iki tanımlanabilir küme içermez ve $\operatorname{MR}(C) \leq l$ olur. Şimdi $X, Y \subseteq N$ ayrık ve tanımlanabilir olsun; ikisi için $k$ ve $A$ alın. $l = k + 1$ için iddia gereğince bunlardan biri $E_k$'nin sonlu sayıda sınıfının içindedir, dolayısıyla rankı en çok $k$'dir. Demek ki rankı en az $\omega$ olan ayrık iki tanımlanabilir küme yoktur. Bu, $\operatorname{MR}(M) = \omega$ ve $\operatorname{MD}(M) = 1$ verir.
:::

::: solution exr:morr-product
$X$ ve $Y$, $A$ üzerinde tanımlı olsun. Yeterince doygun bir genişlemede @thm:morr-rank-dimension teoremini kullanırız. $a \in X$ ve $b \in Y$ için şu geçerlidir:
$$ \dim(a, b / A) = \dim(a / A) + \dim(b / A \cup a) \leq \operatorname{MR}(X) + \operatorname{MR}(Y) . $$
Gerçekten de birinci terim en çok $\operatorname{MR}(X)$'tir ve $Y$, $A \cup a$ üzerinde de tanımlı olduğundan ikincisi en çok $\operatorname{MR}(Y)$'dir. Tersine, $\dim(a/A) = \operatorname{MR}(X)$ olan bir $a \in X$ seçin. Sonra $\dim(b / A \cup a) = \operatorname{MR}(Y)$ olan bir $b \in Y$ seçin. Bu ikili için eşitlik geçerlidir. Demek ki $X \times Y$'nin bir elemanının en büyük boyutu $\operatorname{MR}(X) + \operatorname{MR}(Y)$'dir.
:::

::: solution exr:morr-separably-closed
$K$ mükemmel olsaydı $K$'nin her sonlu genişlemesi ayrılabilir olurdu, dolayısıyla has genişlemesi olmazdı ve $K$ cebirsel kapalı olurdu. Demek ki $K$ mükemmel değildir. @thm:sepn-perfect-fields gereğince karakteristiği bir $p$ asalıdır ve $f(x) = x^p$ dönüşümü örten değildir. $(K, +)$ grubunun birebir bir endomorfizmasıdır ve tanımlanabilirdir. $K$ ω-kararlı olsaydı @thm:morr-chains teoreminin 4. maddesi gereğince $f$ örten olurdu. İpucundaki zincir nedeni gösterir: birebir $f$ dönüşümünü $K \supsetneq K^p$'ye tekrar tekrar uygulayın; her $n$ için $K^{p^n} \supsetneq K^{p^{n+1}}$ elde edersiniz. Bu, tanımlanabilir alt grupların sonsuz bir azalan zinciridir.
:::

::: solution exr:morr-additive-group
$H$ tanımlanabilir bir alt grup olsun. Sonlu ya da sonlu tümleyenlidir. Sonluysa $H = 0$'dır, çünkü $h \neq 0$ için $h, 2h, 3h, \dots$ elemanları farklıdır. Sonlu tümleyenliyse ve $H \neq \mathbb{C}$ ise ikinci bir $c + H$ yan kümesi de sonlu tümleyenlidir. Ama $\mathbb{C}$'nin sonlu tümleyenli iki alt kümesi kesişir, farklı iki yan küme ise kesişmez. Demek ki $H = \mathbb{C}$ olur.

$f$ tanımlanabilir bir endomorfizma olsun. Çekirdeği ve görüntüsü tanımlanabilir alt gruplardır. Çekirdek $\mathbb{C}$ ise $f = 0$'dır. Değilse çekirdek $0$'dır. O zaman $f$ birebirdir ve görüntüsü $0$ değildir, dolayısıyla görüntü $\mathbb{C}$'dir.
:::

::: solution exr:morr-divisible
$V$ bir model olsun. $V$ bölünebilir ve burulmasız olduğundan $n \geq 1$ ve $x \in V$ için $ny = x$ olan tam olarak bir $y$ vardır. Demek ki $V$, $\mathbb{Q}$ üzerinde bir vektör uzayıdır; burada ancak ve ancak $ny = mx$ ise $y = \frac{m}{n} x$'tir. Bu formül $+$ ve $0$ içeren dildedir. Demek ki $V$'nin bir grup olarak ve bir vektör uzayı olarak tanımlanabilir kümeleri aynıdır. $\mathbb{Q}$ üzerindeki sıfırdan farklı her vektör uzayı bir modeldir. @ex:morr-sm-examples gereğince $\mathbb{Q}$ üzerindeki sıfırdan farklı vektör uzaylarının teorisi tam ve güçlü minimaldir. Demek ki $T$ tamdır ve bir modelin her tanımlanabilir alt kümesi sonlu ya da sonlu tümleyenlidir.

$A$'nın $\mathbb{Q}$ üzerindeki germesinin elemanları $A$ üzerinde tanımlanabilirdir. $W$ germesinin dışındaki bütün elemanların $A$ üzerindeki tipi aynıdır ve $V \neq W$ olan bir $V$ modelinde bunlardan sonsuz sayıda vardır. Demek ki cebirsel değildirler ve $\operatorname{acl}(A)$, $A$'nın germesidir. Sayılabilir modeller, boyutu $1, 2, 3, \dots$ ve $\aleph_0$ olan uzaylardır, dolayısıyla bunlardan $\aleph_0$ tane vardır.
:::

::: solution exr:morr-domain
$a \neq 0$ olmak üzere $a \in R$ olsun. $x \mapsto ax$ dönüşümü $(R, +)$ grubunun tanımlanabilir bir endomorfizmasıdır. $R$ sıfır bölensiz olduğundan birebirdir. @thm:morr-chains teoreminin 4. maddesi gereğince örtendir. Demek ki $ab = 1$ olan bir $b$ vardır. O hâlde sıfırdan farklı her elemanın bir tersi vardır ve $R$ bir cisimdir. @thm:morr-macintyre gereğince cebirsel kapalıdır.
:::

::: solution exr:morr-centralizers
1. $C(S)$, $s \in S$ için $C(\{s\})$ gruplarının kesişimidir. Bunların her biri $xs = sx$ formülüyle tanımlanabilirdir. @thm:morr-chains teoreminin 3. maddesi gereğince bunlardan sonlu sayıda uygun grubun kesişimi aynıdır.
2. $S$ değişmeli olduğundan $S \subseteq C(S)$ olur. Daha büyük bir kümenin merkezleyeni daha küçüktür, dolayısıyla $C(C(S)) \subseteq C(S)$ olur. $x, y \in C(C(S))$ olsun. O zaman $y \in C(S)$'dir ve $x$, $C(S)$'nin her elemanıyla değişmelidir, dolayısıyla $xy = yx$ olur. Demek ki $C(C(S))$ değişmelidir. 1. madde gereğince tanımlanabilirdir. Her $s \in S$, $C(S)$'nin her elemanıyla değişmelidir, dolayısıyla $S \subseteq C(C(S))$ olur.
:::

::: solution exr:morr-reineke
@prop:morr-connected-degree gereğince $G$'nin derecesi $1$'dir, dolayısıyla @prop:morr-sm-tests gereğince $G$ güçlü minimaldir. Demek ki $G$'nin her tanımlanabilir alt kümesi sonlu ya da sonlu tümleyenlidir. Tanımlanabilir bir has alt grup, ikinci bir yan kümesi olduğundan, sonlu tümleyenli değildir. Demek ki sonludur. $G$'nin değişmeli olmadığını varsayalım.

1. $Z$ merkezi tanımlanabilir bir has alt gruptur, dolayısıyla sonludur. $a \notin Z$ için aynısı $C(a) \neq G$ için de doğrudur.
2. $a \notin Z$ olsun. $a^G = \{g^{-1} a g : g \in G\}$ sınıfı tanımlanabilirdir ve $g \mapsto g^{-1} a g$'nin lifleri sonlu $C(a)$ grubunun yan kümeleridir. Demek ki $a^G$ sonsuzdur, dolayısıyla sonlu tümleyenlidir. Sonlu tümleyenli iki küme kesişir ve kesişen iki sınıf eşittir. Demek ki $Z$ dışındaki bütün elemanlar tek bir sınıftadır.
3. Bir $a \notin Z$ için $a^2 \in Z$ olduğunu varsayalım. 2. madde gereğince $Z$ dışındaki her elemanın karesi $Z$ içindedir; $Z$'nin her elemanının karesi de öyledir. Demek ki $G/Z$ grubunda her elemanın karesi $1$'dir ve böyle bir grup değişmelidir. O hâlde her $g \in G$ için $g^{-1} a g \in aZ$ olur. $aZ$ kümesi sonludur, ama $a$'nın sınıfı sonsuzdur; bu bir çelişkidir.
4. $a \notin Z$ olsun. O zaman $a^{-1} \notin Z$'dir, dolayısıyla 2. madde gereğince $b^{-1} a b = a^{-1}$ olan bir $b$ vardır. $b \in Z$ ise $a = a^{-1}$ ve $a^2 = 1 \in Z$ olur; bu, 3. maddeye aykırıdır. Demek ki $b \notin Z$ ve 3. madde gereğince $b^2 \notin Z$ olur. 2. madde gereğince $b$ ve $b^2$ elemanları eşleniktir, dolayısıyla sonlu $C(b)$ ve $C(b^2)$ gruplarının eleman sayısı aynıdır. $C(b) \subseteq C(b^2)$ olduğundan eşittirler. Şimdi $b^{-2} a b^2 = b^{-1} a^{-1} b = a$'dır, dolayısıyla $a \in C(b^2) = C(b)$ olur. O zaman $a^{-1} = b^{-1} a b = a$, dolayısıyla $a^2 = 1$ olur; bu, 3. maddeye aykırıdır. Demek ki $G$ değişmelidir.
:::

::: solution exr:morr-fiber-rank
$X$, $Y$ ve $f$, $A$ üzerinde tanımlı olsun. @prop:morr-rank-definable gereğince “$Y$ üzerindeki her lifin rankı $k$'dir” ifadesi birinci mertebeden bir koşuldur. Demek ki elemanter genişlemelere geçer ve yeterince doygun birinde çalışırız. $a \in X$ ve $b = f(a)$ olsun. O zaman $b \in \operatorname{acl}(A \cup a)$'dır, dolayısıyla şu geçerlidir:
$$ \dim(a / A) = \dim(a, b / A) = \dim(b / A) + \dim(a / A \cup b) . $$
Birinci terim en çok $\operatorname{MR}(Y)$'dir. $a$, $b$ üzerindeki, $A \cup b$ üzerinde tanımlı lifin içinde olduğundan ikincisi en çok $k$'dir. Demek ki @thm:morr-rank-dimension gereğince $\operatorname{MR}(X) \leq \operatorname{MR}(Y) + k$ olur. Tersine, $\dim(b/A) = \operatorname{MR}(Y)$ olan bir $b \in Y$, sonra da $b$ üzerindeki lifte $\dim(a / A \cup b) = k$ olan bir $a$ seçin. Bu, eşitliği verir.

$f$, satırları $(a, b)$ ve $(c, d)$ olan matrisi $(a, b)$'ye götürsün. Görüntü, rankı $2$ olan $\mathbb{C}^2 \setminus \{(0, 0)\}$'dır. $(a, b)$ üzerindeki lif, $(c, d)$ düzlemindeki, rankı $1$ olan $ad - bc = 1$ doğrusudur. Demek ki $\operatorname{MR}(\operatorname{SL}_2(\mathbb{C})) = 3$ olur.
:::

::: solution exr:morr-abelian-subgroup
1. Rank ve derece ikilileri önce ranka göre sıralanır ve böyle ikililerin boş olmayan her kümesinin bir en küçük elemanı vardır. Demek ki $H$ vardır. @thm:morr-chains teoreminin 1. maddesi gereğince $H$'nin tanımlanabilir bir has alt grubunun ikilisi daha küçüktür, dolayısıyla $H$'nin seçimi gereğince sonludur. Sonsuz $H$ grubunda indeksi sonlu olan tanımlanabilir bir alt grup sonsuzdur, dolayısıyla $H$'dir. Demek ki $H$ bağlantılıdır.
2. $H$ değişmeli değilse $Z$, $H$'nin tanımlanabilir bir has alt grubudur, dolayısıyla sonludur. $a \in H \setminus Z$ için $a$'nın $H$ içindeki merkezleyeni tanımlanabilir bir has alt gruptur, dolayısıyla sonludur. $H$'den $a$'nın sınıfı üzerine giden $h \mapsto h^{-1} a h$ dönüşümünün lifleri bu grubun yan kümeleridir. Demek ki @prop:morr-rank-rules önermesinin 6. maddesi gereğince sınıfın rankı $H$'nin rankıdır.
3. @prop:morr-connected-degree gereğince $H$'nin derecesi $1$'dir. Demek ki $H$, rankı $H$'nin rankı olan ayrık iki tanımlanabilir küme içermez. O hâlde $Z$ dışındaki elemanların herhangi iki sınıfı kesişir ve o zaman eşittir.
4. Artık $H$ grubu için @exr:morr-reineke alıştırmasının ilk iki maddesi elimizdedir ve $Z$ dışındaki sınıflar sonsuzdur. Onun çözümünün 3. ve 4. maddeleri yalnızca bu olguları kullanır. Demek ki bir çelişki verirler ve $H$, $G$'nin sonsuz, tanımlanabilir ve değişmeli bir alt grubudur.
:::

::: solution exr:morr-lean
Üçüncü özellikteki sonlu küme bir `Finset`'tir. Alanların hepsi (birinci özelliğin iki alanı vardır) Mathlib'in lemmalarından çıkar; toplam beş alan vardır. İspat, test makinemizde Lean ve Mathlib ile kontrol edildi.

```lean
import Mathlib.LinearAlgebra.LinearIndependent.Lemmas

structure F8.Pregeometry (X : Type*) where
  cl : Set X → Set X
  subset_cl : ∀ B, B ⊆ cl B
  cl_cl : ∀ B, cl (cl B) = cl B
  mono : ∀ B C, B ⊆ C → cl B ⊆ cl C
  finitary : ∀ B c, c ∈ cl B → ∃ B₀ : Finset X, (B₀ : Set X) ⊆ B ∧ c ∈ cl B₀
  exchange : ∀ B b c, c ∈ cl (insert b B) → c ∉ cl B → b ∈ cl (insert c B)

def F8.spanPregeometry (K V : Type*) [Field K] [AddCommGroup V] [Module K V] :
    F8.Pregeometry V where
  cl B := Submodule.span K B
  subset_cl _ := Submodule.subset_span
  cl_cl _ := congrArg _ Submodule.span_span
  mono _ _ h := Submodule.span_mono h
  finitary _ _ h := Submodule.mem_span_finite_of_mem_span h
  exchange _ _ _ h h' := mem_span_insert_exchange h h'
```
:::
