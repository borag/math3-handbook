---
title: Çözümler
source: content/G17-geometric-group-theory/07-amenability/solutions.md
source_hash: "21611328"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:amen-opening
1. Üç. @prop:amen-tree-boundary gereğince $16 = 2 \cdot 5 + 2c$, dolayısıyla $c = 3$.
2. $\pm 1$ için kümeden iki ayrıt çıkar. $\pm 1$ ve $\pm 2$ için kümeden altı ayrıt çıkar. Sağda bunlar $n - 1 \to n$, $n - 1 \to n + 1$ ve $n - 2 \to n$ ayrıtlarıdır, solda da üç ayrıt daha vardır.
3. Her noktanın en az iki madenî para aldığını varsayalım. O zaman $n^2$ noktalı $F$ karesi $2n^2$ madenî para alır ve bunlar, onu çevreleyen $(n + 2k)^2$ noktalı karenin noktalarından gelir. Büyük $n$ için $(n + 2k)^2 < 2n^2$ olur, bu bir çelişkidir.
:::

::: answer chk:amen-isoperimetric
1. Eşittirler, çünkü $s = 1$ bir kümeden çıkan hiçbir ayrıt vermez. Yalnızca $|S|$ sayısı değişir, dolayısıyla $h(G, S)/|S|$ küçülür.
2. $F = \{ 0, 1, \dots, 2n - 1 \} \times \mathbb{Z}/2$ kümesinin $4n$ elemanı vardır ve ondan dört ayrıt çıkar, her uçta iki tane.
3. $f^{-1}(F)$ kümesi boş ya da küçük olabilir, çünkü $f$'nin $F$'nin noktalarına ulaşması gerekmez. $E$ kümesinin en az $|F| / b_H(C)$ elemanı vardır.
:::

::: answer chk:amen-measures
1. $\frac13$, çünkü $3$'ün katlarının kümesinin üç ötelemesi $\mathbb{Z}$'yi böler. Pozitif ve negatif sayılar birlikte $0$ dışındaki bütün sayılardır ve $\{ 0 \}$ kümesinin ölçüsü $0$'dır. Dolayısıyla cevap $1$'dir.
2. Yalnız bir tane. Bütün elemanların ölçüsü aynıdır, dolayısıyla $\mu(A) = |A| / |G|$.
3. İspat $|\partial F| \leq \frac1n|F|$ koşulunu gerektirir. $F_2$'nin yuvarları için $|\partial B(n)| > 2|B(n)|$ olur, dolayısıyla ortalamaların limitinin değişmez olması gerekmez. @ex:amen-first gereğince başka hiçbir küme işe yaramaz.
:::

::: answer chk:amen-tarski
1. Her değerin en az iki kez alındığını varsayalım. O zaman $0, \dots, n - 1$ biçimindeki $n$ değer $2n$ ya da daha fazla noktada alınır ve bütün bu noktalar $-k$ ile $n - 1 + k$ arasındadır. Dolayısıyla $2n \leq n + 2k$ olur, bu da $n > 2k$ için yanlıştır.
2. $N(1)$ kümesi sonlu değildir. Sonuç geçerli olmaz: $x \geq 2$ için $N(x)$ ikilileri $Y$'nin bütün noktalarını kullanır, dolayısıyla $1$ için hiçbir şey kalmaz. $|N(K)| \geq 2|K|$ koşulu her sonlu $K$ için sağlanır.
3. Her $w \in B(k)$ için bir $A_w$ kümesi ve bir $B_w$ kümesi vardır. Dolayısıyla en çok $2b(k)$ parça vardır.
:::

::: answer chk:amen-closure
1. Amenabldır. $\{ 1, \dots, n \}$ kümesinin permütasyonlarının oluşturduğu sonlu grupların birleşimidir, dolayısıyla @thm:amen-closure içindeki madde 4 uygulanır. Sonlu üreteçli değildir, çünkü sonlu sayıda eleman bu sonlu gruplardan birinin içinde kalır.
2. Evet. $G$ amenabl olsaydı madde 1 gereğince bütün alt grupları da amenabl olurdu.
3. $\frac14$. $A = 4\mathbb{Z}$ olsun. $g = 0$ için $A \cap N$ kümesi $N$'nin yarısıdır, dolayısıyla $f_A = \frac12$. $g = 1$ için $(A - 1) \cap N$ kümesi boştur, dolayısıyla $f_A = 0$. İki yan küme üzerindeki ortalama $\frac14$'tür.
:::

::: answer chk:amen-kesten
1. Burada $h = 0$ olur, çünkü $F = G$ kümesinin sınırı yoktur. Dolayısıyla $\kappa = 0$ ve her iki durumda da $\|A\| = 1$. @eq:amen-cheeger içindeki bütün sayılar $0$'dır. $S = \{ s \}$ için $A$ operatörü $f$'nin iki değerini birbiriyle değiştirir, dolayısıyla spektrumu $\{ 1, -1 \}$ olur ve $-1$ bu spektruma aittir. $S = \{ 1, s \}$ için spektrum $\{ 1, 0 \}$ olur.
2. $c$ parçalı sonlu bir kümeden $2m|F| - 2(|F| - c)$ ayrıt çıkar, dolayısıyla $h = 2m - 2$ ve $\kappa = 1 - \frac1m$. Sınır $\sqrt{1 - \kappa^2} = \frac{\sqrt{2m - 1}}{m}$ olur.
3. $1_G$ fonksiyonu $\ell^2(G)$ içinde değildir. Değerleri, amenabl olsun ya da olmasın, her grupta $A1_G = 1_G$ eşitliğini sağlar.
:::

::: answer chk:amen-walks
1. Değeri $1$ olan $ss'$ kelimeleri, $s' = s^{-1}$ olanlardır. Bunlardan $|S|$ tane vardır, dolayısıyla $p_2(1) = 1/|S|$.
2. Her adımdan sonra konum $G$ üzerinde düzgün dağılır, çünkü düzgün dağılmış bir $s$ ile $x \mapsto xs$ her elemanı bir kez verir. Dolayısıyla $n \geq 1$ için $p_n(1) = 1/|G|$. $|G|^{-1/2n}$ kökleri $1$'e gider ve sonlu bir grup için $\|A\| = 1$ olur.
3. Bunlar alt sınırlardır: $\|A\| \geq 0.6197$. Sonlu sayıda kök $\|A\| < 1$ olduğunu ispatlayamaz, çünkü sonraki kökler daha büyük olabilir.
:::

::: answer chk:amen-beyond
1. Hayır. Amenabl bir grubun alt grubu amenabldır.
2. Durum 1. Grup çözülebilirdir; unipotent matrisler bir normal alt grup oluşturur ve bölüm değişmelidir.
3. Uzunluğu $n$ olan $4 \cdot 3^{n-1}$ tane $w$ kelimesi için $w0$ noktalarının hepsi birbirinden farklıdır. Her üreteç her noktayı en çok $k$ kadar hareket ettiriyorsa bu noktalar $-kn$ ile $kn$ arasındadır. Dolayısıyla bütün $n$ için $4 \cdot 3^{n-1} \leq 2kn + 1$ olur, bu da yanlıştır.
:::

::: answer chk:amen-computing
1. $\|A\| \leq \sqrt{1 - \kappa^2}$ eşitsizliğinden $\kappa \leq \sqrt{1 - 0.9604^2} = 0.2786\dots$ elde ederiz, dolayısıyla $h = 4\kappa \leq 1.115$. Kutu $h \leq 4810/10000 = 0.481$ verir, bu daha iyidir.
2. $w_1$, $1$'de ve $-1$'de $1$ değerini alır, dolayısıyla $c_2 = 2$. $w_2$'nin değerleri $1, 2, 1$'dir ve bunları $-2, 0, 2$ noktalarında alır, dolayısıyla $c_4 = 1 + 4 + 1 = 6$.
3. Evet. Bu sayı $\|A\| \geq 0.97$ olduğunu söyler ve norm $0.98$ olabilir.
:::

## Alıştırmalar

::: solution exr:amen-cube
Küpün altı yüzünün her birini, yüzün her noktası için bir tane olmak üzere, $n^2$ ayrıt keser. Dolayısıyla $|\partial F| = 6n^2$ ve $|\partial F| / |F| = \frac6n$.
:::

::: solution exr:amen-product
Grubun $F_2 \times \{ 0 \}$ alt grubu vardır ve bu alt grup, rankı $2$ olan bir serbest gruptur. @cor:amen-free-subgroup gereğince grup amenabl değildir. @thm:amen-closure içindeki madde 3'te bölümün de amenabl olması gerekir ve burada bölüm $F_2$'dir.
:::

::: solution exr:amen-tree-balls
Uzunluğu $k \geq 1$ olan $4 \cdot 3^{k-1}$ kelime vardır. Dolayısıyla şu elde edilir:
$$ |B(r)| = 1 + 4 \cdot \frac{3^r - 1}{2} = 2 \cdot 3^r - 1 . $$
Yuvar bağlantılıdır, dolayısıyla @prop:amen-tree-boundary gereğince $|\partial B(r)| = 2|B(r)| + 2 = 4 \cdot 3^r$. Oran şudur:
$$ \frac{4 \cdot 3^r}{2 \cdot 3^r - 1} = 2 + \frac{2}{2 \cdot 3^r - 1} , $$
ve bu oran $2$'ye gider. Yuvardan çıkan ayrıtlar, uzunluğu $r$ olan $4 \cdot 3^{r-1}$ kelimeden daha uzun kelimelere gider, her birinden üç tane. Bu, $r \geq 1$ için yine $4 \cdot 3^r$ verir.
:::

::: solution exr:amen-squares
$k \neq 0$ olsun. $x, y \geq 0$ olmak üzere $x^2 = y^2 + k$ ise $(x - y)(x + y) = k$ olur. $k$'yi bir çarpım olarak yazmanın sonlu sayıda yolu vardır, dolayısıyla $Q \cap (Q + k)$ sonludur. @ex:amen-integers gereğince sonlu kümelerin ölçüsü $0$'dır.

$Q, Q + 1, \dots, Q + n - 1$ biçimindeki $n$ ötelemeyi alalım. Bunların herhangi ikisi sonlu bir kümede kesişir. Her birinden, bir başkasının içinde de bulunan sonlu sayıda noktayı çıkaralım. Kalan kümeler ayrıktır ve ölçüleri hâlâ $\mu(Q)$'dur. Dolayısıyla her $n$ için $n\mu(Q) \leq 1$ ve $\mu(Q) = 0$ olur.
:::

::: solution exr:amen-two-normal
$N$ normal olduğundan $MN$ çarpımı bir alt gruptur ve $N$ onun içinde normaldir. $M \to MN/N$, $m \mapsto mN$ dönüşümü örtendir ve çekirdeği $M \cap N$'dir. Dolayısıyla $MN/N \cong M/(M \cap N)$, amenabl $M$ grubunun bir bölümüdür ve @thm:amen-closure içindeki madde 2 gereğince amenabldır. $N$ amenabl olduğundan madde 3 gereğince $MN$ amenabldır. Yalnızca $N$'nin normal olduğunu kullandık.
:::

::: solution exr:amen-return-integers
$1$ ve $-1$ harflerinden oluşan, uzunluğu $2n$ olan bir kelimenin değeri ancak ve ancak $n$ harfi $1$ ise $0$ olur. Dolayısıyla $p_{2n}(1) = \binom{2n}{n} 4^{-n}$. @thm:stirling gereğince $n!$ sayısının $\sqrt{2\pi n} \, (n/e)^n$ ile bölümü $1$'e gider. Dolayısıyla şu sayı da $1$'e gider:
$$ \binom{2n}{n} 4^{-n} = \frac{(2n)!}{(n!)^2 \, 4^n} \quad \text{bölü} \quad \frac{\sqrt{4\pi n} \, (2n/e)^{2n}}{2\pi n \, (n/e)^{2n} \, 4^n} = \frac{1}{\sqrt{\pi n}} $$
İddia budur.

@thm:amen-return gereğince $\|A\| = \lim p_{2n}(1)^{1/2n}$. $1/\sqrt{\pi n}$ sayısının $2n$. dereceden kökü $1$'e gider, dolayısıyla $\|A\| = 1$. $\mathbb{Z}$ amenabl olduğundan bu, @thm:amen-kesten ile uyumludur.
:::

::: solution exr:amen-sl2
*Birinci ispat.* @ex:hypg-sanov içindeki matrisler $SL(2, \mathbb{Z})$ içindedir ve rankı $2$ olan bir serbest grup üretir. @cor:amen-free-subgroup sonucunu kullanın.

*İkinci ispat.* $G = SL(2, \mathbb{Z})$ olsun ve $\mu$'nün $G$ üzerinde değişmez bir ölçü olduğunu varsayalım. $v = (1, 0)$ olsun ve $X = Gv$ onun yörüngesi olsun. $E \subseteq X$ için şunu tanımlayalım:
$$ \nu(E) = \mu(\{ g \in G : gv \in E \}) . $$
Bu, $X$ üzerinde $\nu(X) = 1$ olan sonlu toplamsal bir ölçüdür. $u \in G$ için $\{ g : gv \in uE \}$ kümesi $u\{ g : gv \in E \}$ kümesidir, dolayısıyla $\nu(uE) = \nu(E)$.

$U$, $(x, y) \in X$ noktalarından $|x| > |y|$ olanların kümesi, $V$ ise $|x| < |y|$ olanların kümesi olsun. $a^n(x, y) = (x + 2ny, y)$ ve $b^n(x, y) = (x, y + 2nx)$ olsun. $(x, y) \in V$ ve $n \neq 0$ için $|x + 2ny| \geq 2|y| - |x| > |y|$ olur, dolayısıyla $a^nV \subseteq U$. Özel olarak $a^nV$ ile $V$ ayrıktır. Dolayısıyla $a^nV$ kümeleri, $n \in \mathbb{Z}$ olmak üzere, ikişer ikişer ayrıktır: $a^mV$ ile $a^nV$'nin ortak bir noktası, $V$ ile $a^{n-m}V$'nin ortak bir noktasını verir. Bütün bu kümelerin ölçüsü $\nu(V)$'dir. Buradan her $n$ için $n\nu(V) \leq 1$ ve $\nu(V) = 0$ elde edilir. Aynı şekilde $b^nU$ kümeleri $\nu(U) = 0$ olduğunu gösterir.

$X$'in kalan noktalarında $|x| = |y|$ olur. $X$ içindeki bir vektör, determinantı $1$ olan bir matrisin ilk sütunudur, dolayısıyla $x$ ile $y$'nin ortak böleni yoktur. Dolayısıyla böyle en çok dört nokta vardır: $(\pm 1, \pm 1)$. $X$ yörüngesi sonsuzdur, çünkü bütün $(1, 2n)$ noktalarını içerir. $G$, $X$'in her noktasını diğer her noktasına taşır, dolayısıyla bütün noktaların ölçüsü aynıdır ve bu ölçü $0$'dır. Hepsi birlikte $\nu(X) = 0$ verir, bu bir çelişkidir.
:::

::: solution exr:amen-finite-normal
$G$ amenabl ise @thm:amen-closure içindeki madde 2 gereğince $G/N$ de amenabldır. Sonlu bir $N$ grubu $|A| / |N|$ ölçüsüyle amenabldır. Dolayısıyla $G/N$ amenabl ise madde 3 gereğince $G$ de amenabldır.
:::

::: solution exr:amen-solvable-sets
$g(u) = 2^ku + d$ olsun. O zaman $ga(u) = 2^ku + d + 2^k$ ve $gt(u) = 2^{k+1}u + d$ olur. Dolayısıyla $a^{\pm 1}$ ile sağdan çarpma $d$'yi $\pm 2^k$ kadar değiştirir ve $t^{\pm 1}$ ile sağdan çarpma $k$'yi $\pm 1$ kadar değiştirir. $F_n$ şu ikililerin kümesi olsun:
$$ (k, d) , \qquad 0 \leq k < n , \qquad d \in \mathbb{Z} , \ 0 \leq d < 2^n . $$
Bu kümenin $n2^n$ elemanı vardır. $t$ üreteci $F_n$'den yalnızca $k = n - 1$ olduğunda, $t^{-1}$ ise yalnızca $k = 0$ olduğunda çıkar. Bunlar $2 \cdot 2^n$ ayrıttır. $k$'yi sabit tutalım. $a$ üreteci $F_n$'den tam olarak $2^n - 2^k \leq d < 2^n$ koşulunu sağlayan $2^k$ tane $d$ sayısından, $a^{-1}$ ise $0 \leq d < 2^k$ koşulunu sağlayan $2^k$ sayıdan çıkar. Bunlar $2 \sum_{k=0}^{n-1} 2^k = 2(2^n - 1)$ ayrıttır. Dolayısıyla şu elde edilir:
$$ \frac{|\partial F_n|}{|F_n|} = \frac{4 \cdot 2^n - 2}{n2^n} = \frac{4 - 2^{1-n}}{n} \leq \frac4n . $$
:::

::: solution exr:amen-compact
*Ölçü.* $\mu$, $G$ üzerinde değişmez sonlu toplamsal bir ölçü olsun ve $x_0 \in X$ seçelim. Sürekli bir $f \colon X \to \mathbb{R}$ için $g \mapsto f(gx_0)$ fonksiyonu sınırlıdır, çünkü $X$ kompakttır. Şunu tanımlayalım:
$$ \Lambda(f) = \int_G f(gx_0) \, d\mu(g) , $$
burada integral @lem:amen-integral içindeki integraldir. O zaman $\Lambda$ doğrusaldır, $\Lambda(1) = 1$ olur ve $f \geq 0$ ise $\Lambda(f) \geq 0$ olur, çünkü $\Lambda(-f) \leq \sup(-f) \leq 0$. @thm:rmk-riesz gereğince $X$ üzerinde, bütün sürekli $f$ için $\Lambda(f) = \int f \, d\nu$ eşitliğini sağlayan yalnız bir $\nu$ Radon ölçüsü vardır ve $\nu(X) = \Lambda(1) = 1$ olur.

$u \in G$ için $f_u(x) = f(ux)$ olsun. @lem:amen-integral gereğince $g \mapsto f_u(gx_0) = f(ugx_0)$ fonksiyonunun integrali, $g \mapsto f(gx_0)$ fonksiyonunun integraliyle aynıdır. Dolayısıyla $\Lambda(f_u) = \Lambda(f)$. $\nu_u(E) = \nu(u^{-1}E)$ olsun. $u$ bir homeomorfizma olduğundan bu da bir Radon ölçüsüdür ve $\int f \, d\nu_u = \int f_u \, d\nu = \Lambda(f)$ olur. Biriciklik gereğince bütün $u$ için $\nu_u = \nu$. Dolayısıyla bütün $u \in G$ ve bütün $E$ Borel kümeleri için $\nu(u^{-1}E) = \nu(E)$.

*Serbest grup.* $X$, $x = s_1s_2s_3 \cdots$ biçimindeki, harfleri $a^{\pm 1}, b^{\pm 1}$ olan sonsuz indirgenmiş kelimelerin kümesi olsun. Bu, bütün harf dizilerinin kompakt uzayının kapalı bir alt kümesidir ve bu uzayın bir metriği vardır. İndirgenmiş bir kelime, soldan çarpma ve sadeleştirme ile etki eder. Bir üreteç baştaki sonlu sayıda harfi değiştirir, dolayısıyla sürekli olarak etki eder, tersi de öyledir. $C(s)$, $s$ ile başlayan kelimelerin kümesi olsun. Bu kümeler açık ve kapalıdır ve dördü $X$'i böler.

$\nu$'nün $X$ üzerinde $F_2$'nin koruduğu bir olasılık ölçüsü olduğunu varsayalım. $aC(a^{-1})$ kümesi tam olarak $a$ ile başlamayan kelimeleri içerir. Dolayısıyla $\nu(C(a^{-1})) = 1 - \nu(C(a))$. Aynı şekilde $\nu(C(b^{-1})) = 1 - \nu(C(b))$. O zaman dört sayının toplamı $2$ olur, ama bu toplam $1$ olmalıdır. Bu bir çelişkidir.
:::

::: solution exr:amen-four-pieces
*En az dört.* Ayrık parçalarla $G = g_1A_1 \cup \dots \cup g_mA_m = h_1B_1 \cup \dots \cup h_nB_n$ olsun. $m = 1$ ise $A_1 = g_1^{-1}G = G$ olur, dolayısıyla bütün $B_j$ kümeleri boştur ve $G$'yi örtemez. Dolayısıyla $m \geq 2$ ve aynı şekilde $n \geq 2$.

*Tam dört.* Şimdi $m = n = 2$. Birinci eşitliği soldan $g_1^{-1}$ ile, ikincisini $h_1^{-1}$ ile çarpalım. $a = g_1^{-1}g_2$ ve $b = h_1^{-1}h_2$ ile şunu elde ederiz:
$$ G = A_1 \cup aA_2 = B_1 \cup bB_2 . $$
$x \notin A_1$ olsun. O zaman $x \in aA_2$, dolayısıyla $a^{-1}x \in A_2$. $x \notin A_2$ olsun. O zaman $ax \notin aA_2$, dolayısıyla $ax \in A_1$. Böylece şu elde edilir:
$$ a(G \setminus A_2) \subseteq A_1 , \qquad a^{-1}(G \setminus A_1) \subseteq A_2 . $$
$A = A_1 \cup A_2$ ve $B = B_1 \cup B_2$ olsun. Bu kümeler ayrıktır ve boş değildir. $B \subseteq G \setminus A_2$ olduğundan $a(B) \subseteq A_1$. $A_1$ kümesi de $G \setminus A_2$ içindedir, dolayısıyla $a(A_1) \subseteq A_1$. Tümevarımla, bütün $n \geq 1$ için $a^n(B) \subseteq A_1$ olur. Aynı şekilde $a^{-n}(B) \subseteq A_2$ olur, burada $n \geq 1$. Dolayısıyla $a^n(B) \subseteq A$ kapsaması bütün $n \neq 0$ için geçerlidir. $b$, $B_1$ ve $B_2$ ile de $b^n(A) \subseteq B$ kapsamasını bütün $n \neq 0$ için elde ederiz. $G$'nin kendi üzerindeki soldan etkisi için @lem:hypg-ping-pong gereğince $a$ ve $b$, rankı $2$ olan bir serbest grubun tabanıdır.
:::

::: solution exr:amen-chou
Bir $G$ grubunun *kesiti*, $G$'nin bir $K$ alt grubunun bir $K/L$ bölümüdür. $G$'nin bir kesitinin kesiti, $G$'nin bir kesitine izomorftur. $\mathcal{C}$, şu özelliği taşıyan bütün $G$ gruplarının sınıfı olsun: $G$'nin sonlu üreteçli olan ve her elemanı sonlu mertebeli olan her kesiti sonludur. $\mathcal{C}$'nin @def:amen-elementary anlamında kapalı olduğunu ve sonlu gruplarla değişmeli grupları içerdiğini gösterelim. O zaman bütün elemanter amenabl gruplar $\mathcal{C}$ içindedir. Alıştırmadaki $G$ grubu kendisinin bir kesitidir, dolayısıyla sonludur.

*Sonlu ve değişmeli gruplar.* Sonlu bir grubun kesiti sonludur. Değişmeli bir grubun kesiti değişmelidir. Bu kesitin sonlu mertebeli sonlu sayıda üreteci varsa kesit sonludur.

*Alt gruplar ve bölümler.* Bunların kesitleri grubun kesitleridir.

*Birleşimler.* $G$, $\mathcal{C}$ içindeki bazı grupların birleşimi olsun ve bu grupların herhangi ikisi bir üçüncüsünün içinde bulunsun. $K/L$, her elemanı sonlu mertebeli olan sonlu üreteçli bir kesit olsun. $K$'nin, sınıfları $K/L$'yi üreten sonlu sayıda elemanını seçelim ve $K_0$ bunların ürettiği alt grup olsun. O zaman $K_0$ birleşimdeki bir grubun içindedir ve $K_0/(K_0 \cap L) \cong K_0L/L = K/L$ olur. Dolayısıyla $K/L$, $\mathcal{C}$ içindeki bir grubun kesitidir ve sonludur.

*Genişlemeler.* $N$, $G$'nin bir normal alt grubu olsun ve $N$ ile $G/N$, $\mathcal{C}$ içinde olsun. $Q = K/L$, $G$'nin her elemanı sonlu mertebeli olan sonlu üreteçli bir kesiti olsun. $M$, $K \cap N$'nin $Q$ içindeki görüntüsü olsun. Bu, $Q$'nun bir normal alt grubudur.

- $Q/M$ bölümü $K/((K \cap N)L)$'dir. Bu, $K/(K \cap N) \cong KN/N$ grubunun bir bölümüdür ve bu grup $G/N$'nin bir alt grubudur. Dolayısıyla $Q/M$, $G/N$'nin bir kesitidir. Sonlu üreteçlidir ve her elemanı sonlu mertebelidir. Dolayısıyla sonludur.
- Buradan $M$'nin, sonlu üreteçli $Q$ grubunda sonlu indeksli olduğu çıkar. @prop:qiso-first gereğince sonlu indeksli bir alt grup sonlu üreteçlidir, dolayısıyla $M$ de öyledir.
- $M \cong (K \cap N)/(L \cap N)$, $N$'nin bir kesitidir ve her elemanı sonlu mertebelidir. Dolayısıyla sonludur.

Bu nedenle $Q$ sonludur ve $G$, $\mathcal{C}$ içindedir.

*Grigorchuk grubu.* @thm:grow-grigorchuk gereğince $\mathfrak{G}$ sonsuzdur ve her elemanı sonlu mertebelidir. $a, b, c, d$ tarafından üretilir. Dolayısıyla elemanter amenabl değildir. @thm:grow-intermediate gereğince büyümesi üstel altıdır, dolayısıyla @prop:amen-growth gereğince amenabldır.
:::

::: solution exr:amen-ball-norms
`examples/G17/amenable` paketindeki `BallNorm` fonksiyonu $B(R)$'nin elemanlarının listesini yapar ve sabit bir fonksiyondan başlayarak yuvar üzerinde $f \mapsto \frac12(f + Af)$ dönüşümünü yineler. Bu dönüşümün matrisi simetriktir ve özdeğerleri $[0, 1]$ içindedir. Bütün elemanları en az $0$'dır ve yuvar bağlantılıdır. Dolayısıyla en büyük özdeğeri basittir ve pozitif bir özvektörü vardır; $\langle Af, f \rangle / \langle f, f \rangle$ oranı da $\lambda_R$'ye gider. Bu oran her adımda $\lambda_R$ için bir alt sınırdır.

$F_2$ için, ağacın $1$'i sabit tutan bütün dönmeleri $A$'yı ve yuvarı korur. Pozitif özvektör bir çarpan farkıyla biriciktir, dolayısıyla yalnızca $|x|$'e bağlıdır. $f(x) = \phi_j$ olsun, burada $|x| = j$. O zaman şunlar elde edilir:
$$ (Af)_0 = \phi_1 , \qquad (Af)_j = \tfrac14 \phi_{j-1} + \tfrac34 \phi_{j+1} \quad (1 \leq j < R) , \qquad (Af)_R = \tfrac14 \phi_{R-1} . $$
Bu, $R + 1$ satırlı bir matristir. Sonuçlar şunlardır:

| $R$ | Heisenberg | $F_2$ |
| --- | --- | --- |
| 1 | 0.5000 | 0.5000 |
| 2 | 0.6614 | 0.6614 |
| 3 | 0.7334 | 0.7334 |
| 4 | 0.8197 | 0.7722 |
| 5 | 0.8623 | 0.7958 |
| 6 | 0.9001 | 0.8114 |
| 7 | 0.9219 | 0.8222 |
| 8 | 0.9405 | 0.8300 |
| 9 | 0.9511 | 0.8359 |
| 10 | 0.9604 | 0.8404 |

$R \leq 3$ için her iki sütun eşittir, çünkü Heisenberg grubunun en kısa bağıntısının uzunluğu $8$'dir. $R^2(\|A\| - \lambda_R)$ sayıları, $R = 5$ ve $R = 10$ için, Heisenberg grubunda $3.44$ ve $3.96$, $F_2$'de ise $1.76$ ve $2.56$'dır. Dolayısıyla $\|A\|$'ya olan uzaklık her iki grupta yaklaşık $1/R^2$ gibi azalır; bu, Heisenberg grubu için bu sayılardan, $F_2$ için sonraki satırlardan görülür. Yalnızca limit farklıdır. $F_2$ için $\phi_j = 3^{-j/2}\psi_j$ koyalım. $1 \leq j < R$ için denklem $\frac{\sqrt3}{4}(\psi_{j-1} + \psi_{j+1}) = \lambda\psi_j$ olur. Son satır, $j = R$ için $\psi_{R+1} = 0$ ile aynı denklemdir. O zaman $\lambda = \frac{\sqrt3}{2}\cos\theta$ olan çözümler, bir çarpan farkıyla, $\psi_j = \sin(\theta(R + 1 - j))$ olur. En büyük $\lambda$ için $\theta$, $\pi/R$ büyüklüğündedir ve $\frac{\sqrt3}{2}(1 - \cos\theta)$, $1/R^2$ büyüklüğündedir.
:::

::: solution exr:amen-lean-gap
Eşitsizlik $\sqrt3 \leq \frac74$ eşitsizliğine denktir ve bu da $(\frac74)^2 = \frac{49}{16} > 3$ olduğundan sağlanır.

```lean
theorem free_group_gap : (1 : ℝ) / 8 ≤ 1 - √3 / 2 := by
  have h : √3 ≤ 7 / 4 := Real.sqrt_le_iff.mpr ⟨by norm_num, by norm_num⟩
  linarith
```
:::
