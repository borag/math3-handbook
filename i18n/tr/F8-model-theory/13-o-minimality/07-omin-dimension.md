---
title: "Boyut ve Euler karakteristiği"
source: content/F8-model-theory/13-o-minimality/07-omin-dimension.md
source_hash: "1c4f35ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tanımlanabilir birebir örten bir dönüşüm bir kareyi bir doğru parçasına götürebilir mi? Açık bir aralığı kapalı bir aralığa götürebilir mi? Kümeler teorisi anlamındaki birebir örten dönüşümler ikisini de yapabilir. Bu kısım tanımlanabilir bir kümeye, sürekli olsun olmasın her tanımlanabilir birebir örten dönüşümün koruduğu iki sayı bağlar. İkisi de hücrelere bir ayrışımdan okunur.

::: definition def:omin-dimension (Boyut)
$X \neq \emptyset$ olmak üzere $X \subseteq M^n$ için **tanımlanabilir kümenin boyutu** (dimension of a definable set), $X$'in, boyutu $d$ olan bir hücre içerdiği en büyük $d$'dir. $\dim X$ ile gösterilir. Boş küme için $\dim \emptyset = -\infty$ deriz.
:::

## Boyut

Ana nokta, bir kutunun daha düşük boyutlu bir uzaya sığmamasıdır.

::: lemma lem:omin-injection (Kutular ve birebir dönüşümler)
$d \geq 1$ olsun.

1. ($\mathrm{a}_d$) $M^d$ içindeki hiçbir kutudan $M^{d-1}$'e tanımlanabilir birebir bir dönüşüm yoktur.
2. ($\mathrm{b}_d$) $f$, $M^d$ içindeki bir kutudan $M^d$'ye tanımlanabilir birebir bir dönüşümse görüntüsü bir kutu içerir.
:::

::: proof
$M^1$ içindeki kutu sonsuzdur ve $M^0$ tek noktalıdır, dolayısıyla ($\mathrm{a}_1$) geçerlidir.

($\mathrm{a}_d$), ($\mathrm{b}_d$)'yi gerektirir: $f \colon B \to M^d$ birebir olsun ve $f(B)$'yi $D_1, \dots, D_r$ hücrelerinin birleşimi olarak yazın. @lem:omin-boxes gereğince $f^{-1}(D_i)$ kümelerinden en az biri bir $B_1$ kutusu içerir. $D_i$'nin boyutunun $e < d$ olduğunu varsayalım. O zaman $p_{D_i} \circ f \colon B_1 \to M^e$ birebirdir. $d - 1 - e$ sabit koordinatla birebir bir $B_1 \to M^{d-1}$ dönüşümü elde ederiz; bu, ($\mathrm{a}_d$) ile çelişir. Demek ki $D_i$ açıktır ve bir kutu içerir.

($\mathrm{b}_d$), ($\mathrm{a}_{d+1}$)'i gerektirir: $B \subseteq M^d$ bir kutu ve $J$ bir aralık olmak üzere $f \colon B \times J \to M^d$'nin birebir olduğunu varsayalım. $t \in J$ için $P_t = f(B \times \{t\})$ olsun. Bu kümeler ayrıktır ve ($\mathrm{b}_d$) gereğince her biri bir kutu içerir. $P$ bunların birleşimi olsun ve $q \in P$ için $h(q)$, $q \in P_t$ olan $t$ olsun. $H$, $q$'nun çevresindeki bir kutunun üzerinde $h$'nin tanımlı ve sabit olduğu bütün $q \in P$'lerin kümesi olsun. Tanımlanabilirdir ve $h(H) = J$'dir. $h$ fonksiyonu $H$ üzerinde yerel sabittir, dolayısıyla $H$'nin her tanımlanabilir anlamda bağlantılı bileşeni üzerinde sabittir. @cor:omin-components gereğince sonlu sayıda bileşen vardır, dolayısıyla $h(H)$ sonludur; bu bir çelişkidir.
:::

::: theorem thm:omin-dimension (Boyut için kurallar)
$\mathfrak{M}$ o-minimal, $X, Y \subseteq M^n$ ve $Z \subseteq M^{m+n}$ tanımlanabilir olsun.

1. $X \subseteq Y$ ise $\dim X \leq \dim Y \leq n$'dir. $\dim X = n$, ancak ve ancak $X$ bir kutu içeriyorsa geçerlidir.
2. $\dim (X \cup Y) = \max(\dim X, \dim Y)$'dir. Bir ayrışım $X$ ile uyumluysa $\dim X$, onun $X$ içindeki hücrelerinin en büyük boyutudur.
3. $f \colon X \to M^k$ tanımlanabilirse $\dim f(X) \leq \dim X$'tir. $f$ birebirse ikisi eşittir.
4. Her $d$ için $Z(d) = \{x \in M^m : \dim Z_x = d\}$ kümesi tanımlanabilirdir. Boş değilse $Z$'nin $Z(d)$ üzerindeki kısmının boyutu $\dim Z(d) + d$'dir.
:::

::: proof
*Madde 1* tanımdan çıkar, çünkü boyutu $n$ olan hücreler açık olanlardır ve her biri bir kutu içerir.

*Bir iddia.* $g \colon B \to X$, bir $B \subseteq M^d$ kutusundan tanımlanabilir birebir bir dönüşüm ve $X$, hücrelerin sonlu bir birleşimi olsun. O zaman bu hücrelerden en az birinin boyutu $\geq d$'dir. Gerçekten de @lem:omin-boxes gereğince hücrelerden biri olan bir $C$ için $g^{-1}(C)$ kümesi bir kutu içerir. $e = \dim C$ olsun. $p_C \circ g$ dönüşümü bu kutudan $M^e$'ye birebirdir. $e < d$ ise sabit koordinatlar ($\mathrm{a}_d$) ile bir çelişki verir.

*Madde 2.* $X$ içinde boyutu $d$ olan bir $C$ hücresi, $d$ için böyle bir dönüşüm verir: $p_C(C)$ içindeki bir kutu üzerinde $p_C^{-1}$. Demek ki hücrelerin $X$'e eşit olan her sonlu birleşiminde, boyutu $\dim X$ olan bir hücre vardır. $X \cup Y$ için $X$ ve $Y$ ile uyumlu bir ayrışım alın.

*Madde 3.* $f$ birebir olsun. Boyutu $d$ olan bir $C \subseteq X$ hücresi, $M^d$ içindeki bir kutudan $f(X)$'e birebir $f \circ p_C^{-1}$ dönüşümünü verir, dolayısıyla iddia gereğince $\dim f(X) \geq d$'dir. $f^{-1}$ için öbür eşitsizliği elde ederiz. Öteki $f$'ler için 4'ü kullanırız. $Z = \{(f(x), x) : x \in X\}$ olsun. $x \mapsto (f(x), x)$ dönüşümü birebirdir, dolayısıyla $\dim Z = \dim X$'tir. $f(X)$ kümesi, $0 \leq d \leq n$ olan $Z(d)$ kümelerinin birleşimidir. 4 gereğince bunların her birinin boyutu en çok $\dim Z$'dir.

*Madde 4.* $M^{m+n}$'nin $Z$ ile uyumlu bir ayrışımını alın. $C$ onun hücrelerinden biri, $D$ de $C$'nin $M^m$'ye izdüşümü olsun; $D$ bir hücredir. $n$ üzerinde tümevarımla, hücrenin tanımı bütün $x \in D$ için şunu verir:
$$ \dim C = \dim D + \dim C_x . \qquad (1) $$
@cor:omin-uniform gereğince $C_x$ kümeleri $M^n$'nin $Z_x$ ile uyumlu bir ayrışımının hücreleridir. Demek ki 2 gereğince $\dim Z_x$ sayısı bütün $x \in D$ için aynıdır. O hâlde $Z(d)$, $D$ hücrelerinin bir birleşimidir ve (1) ve 2 gereğince $Z$'nin $D$ üzerindeki kısmının boyutu $\dim D + d$'dir. $Z(d)$ içindeki $D$ hücreleri üzerinden maksimumu alın.
:::

Demek ki tanımlanabilir hiçbir birebir örten dönüşüm bir kareyi bir doğru parçasına götürmez, çünkü boyutlar $2$ ve $1$'dir. İspat hiç süreklilik kullanmaz. Açık bir aralık ile kapalı bir aralık için boyutlar aynıdır ve daha ince bir sayı gerekir.

## Euler karakteristiği

::: theorem thm:omin-euler (Euler karakteristiği)
$\mathfrak{M}$ o-minimal ve $X \subseteq M^n$ tanımlanabilir olsun.

1. $\mathcal{D}$, $M^n$'nin $X$ ile uyumlu bir ayrışımı olsun. $C$, $\mathcal{D}$'nin $X$ içindeki hücrelerini dolaşmak üzere $E(X) = \sum_C (-1)^{\dim C}$ sayısı $\mathcal{D}$'nin seçimine bağlı değildir.
2. Tanımlanabilir $X, Y \subseteq M^n$ için $E(X \cup Y) = E(X) + E(Y) - E(X \cap Y)$'dir.
3. $A \subseteq M^m$ ve $Z \subseteq A \times M^n$ tanımlanabilir olsun. O zaman $E(Z_x)$ sonlu sayıda değer alır ve her birini tanımlanabilir bir küme üzerinde alır. Bütün $x \in A$ için $E(Z_x) = e$ ise $E(Z) = e \cdot E(A)$'dır. Özel olarak $E(A \times X) = E(A) E(X)$'tir.
4. $Y \subseteq M^k$ olmak üzere tanımlanabilir birebir örten bir $X \to Y$ dönüşümü varsa $E(X) = E(Y)$'dir.
:::

$X$ için $E(X)$ sayısına **tanımlanabilir kümenin Euler karakteristiği** (Euler characteristic of a definable set) denir. Boş küme için $0$'dır, sonlu bir küme için nokta sayısıdır.

::: proof
*Madde 1.* $\mathrm{I}_n$ gereğince iki ayrışımın bir ortak inceltmesi, yani ikisinin de bütün hücreleriyle uyumlu bir ayrışım vardır. O hâlde $\mathcal{D}'$, $\mathcal{D}$'nin bir inceltmesi ve $C \in \mathcal{D}$ olsun. $n$ üzerinde tümevarımla, $C$ içindeki bütün $C' \in \mathcal{D}'$ üzerinden $(-1)^{\dim C'}$ toplamının $(-1)^{\dim C}$ olduğunu gösteririz. $C$, $M^{n-1}$ içindeki $D$ hücresi üzerinde dursun. $\mathcal{D}'$'nün $C$ içindeki hücreleri, $\mathcal{D}'$'nün altındaki ayrışımın $D' \subseteq D$ hücreleri üzerinde durur ve tümevarım gereğince $\sum_{D'} (-1)^{\dim D'} = (-1)^{\dim D}$'dir.

$C$ bir grafikse her $D'$ üzerinde, $C$ içinde tam olarak bir hücre durur; bu, boyutu $D'$'nün boyutu olan bir grafiktir. Demek ki $C$ için toplam $(-1)^{\dim D} = (-1)^{\dim C}$'dir. $C$ bir bantsa $D'$ üzerinde, $C$ içinde, bir $k \geq 0$ için $k$ grafik ve $k + 1$ bant durur. Bunlar birlikte $(k - (k + 1)) (-1)^{\dim D'}$ verir. Demek ki $C$ için toplam $-(-1)^{\dim D} = (-1)^{\dim C}$'dir.

*Madde 2.* $X$ ve $Y$ ile uyumlu bir ayrışım alın ve sayın.

*Madde 3.* $M^{m+n}$'nin $Z$ ve $A \times M^n$ ile uyumlu bir ayrışımını alın. $D$, $M^m$'nin ayrışımının bir hücresi olsun. (1) ve @cor:omin-uniform gereğince $x \in D$ için şunlar geçerlidir:
$$ E(Z_x) = \sum_{C} (-1)^{\dim C_x} , \qquad \sum_{C} (-1)^{\dim C} = (-1)^{\dim D} E(Z_x) , $$
burada $C$, $Z$ içinde $D$ üzerinde duran hücreleri dolaşır. Demek ki $E(Z_x)$, $D$ üzerinde sabittir. Bütün $x \in A$ için $e$ ise bütün $D \subseteq A$'lar üzerinden toplam $E(Z) = e \cdot E(A)$'dır. $Z = A \times X$ için bütün lifler $X$'tir.

*Madde 4, bir koordinat değişimine indirgeme.* $f \colon X \to Y$ birebir örten dönüşüm olsun. $G \subseteq M^{n+k}$ bütün $(x, f(x))$'lerin, $G' \subseteq M^{k+n}$ de bütün $(f(x), x)$'lerin kümesi olsun. $G$'nin $X$ üzerindeki ve $G'$'nün $Y$ üzerindeki lifleri noktadır, dolayısıyla 3, $E(G) = E(X)$ ve $E(G') = E(Y)$ verir. $G'$ kümesi $G$'den koordinatların bir permütasyonuyla elde edilir. Demek ki tanımlanabilir bir $S \subseteq M^l$ kümesinin $i$ ve $i + 1$ numaralı iki komşu koordinatının yerleri değiştirildiğinde $E(S)$'nin değişmediğini göstermek yeterlidir.

*Madde 4, düzleme indirgeme.* İlk koordinatların $M^{i-1}$ uzayını, üzerlerinde $E(S_x)$'in sabit olduğu kümelere ayırın. 2 ve 3 gereğince $E(S)$ sayısını bu kümeler ve $E(S_x)$ sayıları belirler. Demek ki $S_x$ kümelerini ele almak yeterlidir ve $i = 1$ olduğunu varsayabiliriz. Şimdi ilk iki koordinatın düzlemini $A_e = \{w \in M^2 : E(S_w) = e\}$ kümelerine ayırın. 2 ve 3 gereğince $E(S) = \sum_e e \cdot E(A_e)$'dir. $\sigma(u, v) = (v, u)$ olsun. Yer değiştirmeden sonra toplam $\sum_e e \cdot E(\sigma(A_e))$'dir. Demek ki tanımlanabilir $A \subseteq M^2$ için $E(\sigma(A)) = E(A)$ olduğunu, 2 gereğince de bunu yalnızca bir ayrışımın $A$ hücreleri için göstermek yeterlidir. Hücreleri daha da bölebiliriz.

*Madde 4, düzlem.* Bir nokta için gösterilecek bir şey yoktur. $J$ bir aralık olmak üzere $\{a\} \times J$ kümesi, $J$ üzerinde sabit bir fonksiyonun grafiğine gider. İkisinin de sayısı $-1$'dir. $A$, bir $I$ aralığı üzerinde sürekli bir $f$'nin grafiği olsun. @thm:omin-monotonicity gereğince $I$'yı, $f$ her aralıkta sabit ya da kesin monoton olacak biçimde noktalara ve aralıklara ayırabiliriz. $f$ sabitse az önceki durumdayız. $f$ kesin monotonsa $f(I)$, en küçük ve en büyük elemanı olmayan tanımlanabilir anlamda bağlantılı bir kümedir, dolayısıyla bir aralıktır. $\sigma(A)$ kümesi onun üzerindeki sürekli $f^{-1}$ fonksiyonunun grafiğidir. İki sayı da $-1$'dir.

$A = (f, g)_I$ bir bant olsun. O zaman $E(A) = 1$'dir. $I$'yı daha da bölerek $f$ ve $g$'nin her birinin sonsuz, sabit ya da kesin monoton olduğunu varsayabiliriz. $y \in M$ için $A^y = \{x \in I : f(x) < y < g(x)\}$ olsun; bu, $\sigma(A)$'nın $y$ üzerindeki lifidir. $\{x \in I : f(x) < y\}$ ve $\{x \in I : y < g(x)\}$ kümeleri açıktır ve iki noktayla birlikte bunların arasındaki bütün noktaları da içerirler. Demek ki $A^y$ de aynı özellikleri taşır ve boştur ya da bir aralıktır. $P$, $A^y \neq \emptyset$ olan bütün $y$'lerin kümesi olsun. Bu, açık ve tanımlanabilir anlamda bağlantılı $A$ kümesinin izdüşümüdür, dolayısıyla bir aralıktır. 3 gereğince $E(\sigma(A)) = (-1) \cdot E(P) = (-1)(-1) = 1$ elde ederiz.
:::

::: example ex:omin-euler-numbers (Bazı sayılar)

1. Açık bir aralık için $E = -1$, kapalı bir $[a, b]$ aralığı için $1 - 1 + 1 = 1$, yarı açık bir aralık için ise $0$'dır. Demek ki bu üç kümeden herhangi ikisi arasında tanımlanabilir birebir örten bir dönüşüm yoktur. Doğrunun tamamı için sayı $-1$'dir ve $E(M^n) = (-1)^n$'dir.
2. Birim çember iki noktadan ve iki yaydan oluşur, dolayısıyla $E = 2 - 2 = 0$'dır. İçerideki açık bölgeyle birlikte kapalı disk için $E = 2 - 2 + 1 = 1$'dir.
3. $y^2 = x^3 - x$ eğrisinin $(-1, 0)$, $(0, 0)$ ve $(1, 0)$ olmak üzere üç noktası ve dört yayı vardır. Demek ki $E = 3 - 4 = -1$'dir.
4. $x \mapsto x + 1$ dönüşümü $[0, \infty)$'u birebir olarak kendi içine gönderir. Ulaşılmayan kısım $[0, 1)$'dir ve olması gerektiği gibi $E([0, 1)) = 0$'dır.
:::

@fig:omin-euler, diskin daha ince bir ayrışımının aynı sayıyı verdiğini gösterir.

::: figure fig:omin-euler {fig=f8-omin-euler width=0.85}
İki ayrışımda kapalı birim disk. Solda: $2$ nokta, $2$ yay ve $1$ açık bölge $2 - 2 + 1 = 1$ verir. Sağda, $x = 0$'da bir kesim noktası daha varken: $4$ nokta, boyutu $1$ olan $5$ hücre ve $2$ açık bölge $4 - 5 + 2 = 1$ verir. Resim diskin dışındaki hücreleri göstermez.
:::

::: pitfall
Topolojide açık bir aralığın Euler karakteristiği sık sık, bir noktanınki gibi, $1$ alınır, çünkü aralık bir noktaya büzülebilir. $E$ sayısı farklı bir sayıdır: açık bir aralığa $-1$ verir. Toplamsaldır ve sürekli deformasyon onu korumaz.
:::

Bir karşıtı vardır. Yapı gerçek kapalı bir cismi zenginleştiriyorsa boyutu $1$ olan ve Euler karakteristikleri aynı olan iki tanımlanabilir küme arasında tanımlanabilir birebir örten bir dönüşüm vardır (@exr:omin-same-numbers).

::: check chk:omin-dimension

1. $xy = 0$ olan bütün $(x, y) \in \mathbb{R}^2$'lerin $X$ kümesi için $\dim X$ ve $E(X)$'i hesaplayın.
2. Boyut ve Euler karakteristiği, çember ile yarı açık $[0, 1)$ aralığı arasında tanımlanabilir birebir örten bir dönüşümü olanaksız kılar mı? Böyle bir dönüşüm var mıdır?
3. Her $a \in X$ için $E(X \setminus \{a\}) = E(X) - 1$ olduğunu gösterin ve iki noktası çıkarılmış düzlem için $E$'yi hesaplayın.
:::
