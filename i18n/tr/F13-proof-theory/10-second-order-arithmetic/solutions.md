---
title: Çözümler
source: content/F13-proof-theory/10-second-order-arithmetic/solutions.md
source_hash: "24cb5681"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:soar-opening

1. $c_9 = \frac{45}{64} + 2^{-7} = \frac{90}{128} + \frac{1}{128} = \frac{91}{128}$.
2. Eksik parça $\frac{45}{64} - \frac{41}{64} = \frac{1}{16}$'dır. Program 0, 2 ve 5 zaten durmuştur. Program 1, $\frac{1}{4}$ getirirdi ve bu fazladır. Program 3, $\frac{1}{16}$ getirirdi ve bu tam olarak eksik olandır. Program 4, $\frac{1}{32}$ getirirdi. O zaman $\frac{1}{32}$ daha eksik kalırdı, ama 5 numaralı programdan sonrakilerin hepsi birlikte en çok $2^{-7} + 2^{-8} + \dots = \frac{1}{64}$ getirir. Demek ki 0'dan 5'e kadar olan programlardan yalnızca program 3 daha durabilir ve iddia doğruysa durur.
3. $c_s$ toplamı $e$ programını yalnızca $e \le s$ ise sayar. $s \ge e$ olmasaydı $e$ programı en çok $s$ adımda durmuş olabilir ve terimi $c_s$'de yine de eksik olabilirdi.
:::

::: answer chk:soar-language

1. $\exists n \, \bigl( n \in X \wedge \forall m \, ( m \in X \rightarrow m \le n ) \bigr)$. Hiçbir küme nicelenmez, dolayısıyla aritmetiktir. $\exists n$'den sonra sınırsız bir $\forall m$ vardır. Demek ki biçim $\Sigma^0_2$'dir, $\Sigma^0_1$ değildir.
2. $\mathsf{RCA}_0$'daki kavrama, $\Sigma^0_1$ formülüne denk bir $\Pi^0_1$ formülü gerektirir ve böyle bir formül yoktur. Lemma her $k$ için bir küme, $k$'nin altındaki parçayı verir. Bütün parçaları içeren tek bir küme vermez.
3. Bir program sonlu sayıda sorudan sonra durur. Gördüğü bütün farklar en çok $2^{-k + 1}$ ise daha sonraki bir fark yine de daha büyük olabilir. Demek ki $x \ne y$ olduğunu bulabilir, ama $x = y$ olduğunu hiçbir zaman bulamaz.
:::

::: answer chk:soar-omega-models

1. Hayır. $\emptyset$'yi içerir ve $\mathbb{N}$ hesaplanabilirdir. Demek ki bir Turing ideali, sonlu olmayan $\mathbb{N}$'yi içerir.
2. Birinci ailede doğrudur, çünkü $K$ onun içindedir. $\mathrm{REC}$'te yanlıştır.
3. İkinci yarıda. $\mathcal{S}$'nin *bütün* $Y \le_T X$'leri içermesi $X$ küme parametreli kavramadan gelir, $\oplus$ birleşimi de iki küme parametresi gerektirir. Birinci yarıda böyle parametreleri ele almamız gerekir ve orada 2. özellik onları tek bir kâhinde birleştirir.
:::

::: answer chk:soar-aca

1. $c - c_k < 2^{-7} = \frac{1}{128}$ olmalıdır ve böyle ilk $k$, $k = 3$'tür. 6 sayısı 2, 0, 5, 3 arasında değildir.
2. Toplamların sınırı için: $j + 1$ değeri en çok bir yeni terim getirir. $f$ bir değeri sonsuz kez alsaydı toplamların sınırı olmazdı.
3. $E$ kümesi, biçimine göre ne $\Sigma^0_1$ ne $\Pi^0_1$ olan aritmetik bir formülle tanımlanır, dolayısıyla varlığı $\mathsf{ACA}_0$'ı gerektirir. $\sigma \in E$'nin $E$'de bir çocuğu olduğunun ispatı da $\Sigma^0_1$ formüllerinden fazlası için koleksiyon kullanır.
4. Tek bir cümle yeter: $\mathsf{RCA}_0$ ve “birebir her fonksiyonun bir görüntü kümesi vardır” şemanın bütün aksiyomlarını ispatlar.
:::

::: answer chk:soar-wkl

1. 9. düzeyde program 8'in basamağı 0 olmalıdır. Demek ki 8. düzeydeki 32 düğümün her birinin bir çocuğu vardır ve 32 düğüm vardır.
2. $k$ uzunluğundaki düğümler yalnızca $i < k$ numaralı aralıklarla karşılaştırılır. $k \le i$ için $(a_i, b_i)$ aralığı henüz test edilmemiştir.
3. Hemen dışındaki diziler 00, 01, 10 ve 11'dir, dolayısıyla dört aralık vardır: $U_{00}$, $U_{01}$, $U_{10}$ ve $U_{11}$.
4. Örneğin irrasyonel $z = \frac{1}{\sqrt{2}}$ sayısını. Rasyonel $a < z$ için $(-1, a)$ ve rasyonel $b > z$ için $(b, 2)$ aralıkları $[0, 1]$'deki bütün rasyonel sayıları örter. Bunlardan sonlu sayıda aralık, $z$'ye yeterince yakın bütün rasyonel sayıları dışarıda bırakır.
:::

::: answer chk:soar-low-basis

1. Hayır. 3. yerden sonra her yerde 1 basamağına izin vardır, çünkü program 3 bir 1 ister ve daha sonraki hiçbir program koşul koymaz. Demek ki daha küçük ağacın her düzeyde düğümleri vardır.
2. Adım 4'te. “$T_e \cap U_e$ sonlu mudur?” soruları $X'$ kâhinine sorulardır. $X' \le_T \emptyset'$ olduğundan onları $\emptyset'$ kâhini cevaplar.
3. Bir adımdan sonra ailede, bir $P$ yolundan hesaplanabilen ve hesaplanabilir olmayan ağaçlar vardır. Onların da yollara ihtiyacı vardır. Ayrıca yeni yol, zaten orada olan her şeyle *birlikte* düşük olmalıdır, çünkü aile $\oplus$ birleşimi altında kapalıdır.
:::

::: answer chk:soar-conservation

1. Hayır, küme değişkenleri vardır. ($\mathsf{RCA}_0$'da ispatlanabilir, ama bunu teorem söylemez.)
2. Hiçbir yerde. Bu maddelerde bütün tanımlanabilir kümeler eklenir, dolayısıyla yerine koymadan sonra formülün hangi sınıfta olduğu önemli değildir.
3. Evet. “Program her girdide durur”, sayılar hakkında, küme değişkeni içermeyen bir $\forall x \, \exists y \, \theta$ cümlesidir. Demek ki @thm:soar-aca-conservative teoreminin 1. maddesi uygulanır.
:::

::: answer chk:soar-five

1. $Y$, $\emptyset''''$ kümesini hesaplar ve @thm:ahier-jump gereğince bu küme $\emptyset'''$ kümesinden hesaplanabilir değildir.
2. Hayır. “Her ağaç için bir yol *vardır*” der, dolayısıyla kümeler üzerindeki evrensel niceleyicinin arkasında bir varlıksal niceleyici durur. $\mathsf{RCA}_0$'da bir $\Pi^1_1$ cümlesine denk olsaydı, @thm:soar-harrington gereğince $\mathsf{RCA}_0$ onu ispatlardı.
3. İlkel özyinelemeli bir fonksiyon. İspat $\mathsf{WKL}_0$'da bir ispattır. Demek ki $\mathsf{PRA}$, programın her girdide durduğunu ispatlar (@cor:soar-friedman) ve @cor:frag-primitive-recursive uygulanır. Bu, Harrington teoremine dayanır.
:::

::: answer chk:soar-computing

1. $c$ limitine yakın, her $e$ için hatası en çok $2^{-e - 3}$ olan bir rasyonel sayı.
2. Yalnızca, programın 1000 adım içinde durmadığını.
3. Bu bilinmez. Belki bütün uzantıları 101. düzeyde biter.
:::

## Alıştırmalar

::: solution exr:soar-five-sums
$c_0 = 0$, $c_1 = \frac{1}{4}$, $c_2 = \frac{1}{4}$, $c_3 = \frac{1}{4} + \frac{1}{16} = \frac{5}{16}$ ve $c_4 = \frac{5}{16} + \frac{1}{2} + \frac{1}{32} = \frac{27}{32}$. Program 3, 3. aşamada girer. 2 adımdan sonra durmuştur, ama 2. aşamada yalnızca 0, 1 ve 2 numaralı programlar çalıştırılır.
:::

::: solution exr:soar-primes
$2 \le n \wedge \forall a \le n \, \forall b \le n \, ( n = a \cdot b \rightarrow a = 1 \vee b = 1 )$ formülü sınırlıdır, dolayısıyla $\Sigma^0_1$ ve $\Pi^0_1$'dir ve özyinelemeli kavrama kümeyi verir. Ek koşul olarak $n \in Y$ alınınca formül yine sınırlıdır. Demek ki birinci küme aynı biçimde vardır.

$\exists p \, ( p > n \wedge p \in Y \wedge p \text{ asaldır} )$ formülü biçimine göre yalnızca $\Sigma^0_1$'dir, dolayısıyla aynı yol yürümez. (Küme başka bir nedenle vardır. $Y$'deki asalların bir sınırı yoksa bu, bütün sayıların kümesidir. Bir sınırı varsa $\emptyset$'dir ya da $Y$'deki en büyük asalın altındaki bütün sayıların kümesidir.)
:::

::: solution exr:soar-four-families

1. Hayır. Aile $\emptyset$'yi içerir ve çift sayılar kümesi hesaplanabilirdir, ama ne bu küme ne de tümleyeni sonludur.
2. Hayır. $K$ ailededir ve $\overline{K} \le_T K$'dır, dolayısıyla $K \oplus \overline{K} \le_T K$'dır. $K \oplus \overline{K}$ hesaplanabilir sayılabilir olsaydı $\overline{K}$ da olurdu. Tümleyeni öyle olsaydı birinci parçanın tümleyeni de olurdu ve bu yine $\overline{K}$'dır. Ama $\overline{K}$ hesaplanabilir sayılabilir değildir (@thm:cenum-complement).
3. Evet, bu, $X = \emptyset'$ için @ex:soar-three-ideals içindeki ikinci ailedir.
4. Hayır. $A$ ve $B$ ailededir. $A \oplus B \le_T A$ ise $B \le_T A$'dır ve bu yanlıştır. Aynı biçimde $A \oplus B \not\le_T B$'dir.
:::

::: solution exr:soar-total
$D$ bu küme olsun. “Her girdi için bitmiş bir çalışma vardır” ile, aritmetik bir formülle tanımlanır. Demek ki $\mathsf{ACA}_0$ onun var olduğunu ispatlar ve elemanları her ω-modelinde aynıdır.

$K \le_T D$ olduğunu gösteriyoruz. $e$'den, girdisini unutan ve $P_e$'yi $e$ girdisinde çalıştıran bir program yazılabilir (@thm:halt-smn). Bu program ancak ve ancak $e \in K$ ise her girdide durur. Demek ki $D$, $e \in K$ olup olmadığını cevaplar. $D$, @cor:soar-wkl-not-aca içindeki ω-modelinde olsaydı $K$ ve $\emptyset'$ kümeleri de olurdu, ama onun bütün kümeleri düşüktür.
:::

::: solution exr:soar-chain
$X$ birleşimdeyse ve $Y \le_T X$ ise bir $i$ için $X \in \mathcal{S}_i$'dir, dolayısıyla $Y \in \mathcal{S}_i$'dir. $i \le j$ olmak üzere $X \in \mathcal{S}_i$ ve $Y \in \mathcal{S}_j$ ise ikisi de $\mathcal{S}_j$'dedir, $X \oplus Y$ de öyle. Sorunun cevabı evettir. Birleşimdeki sonsuz bir 0-1 ağacı bir $\mathcal{S}_i$'ye aittir ve bu aile zaten bir yol içerir.
:::

::: solution exr:soar-composition
Aşağıdakini sağlayan bütün $(n, k)$ ikililerinin kümesini alın:
$$ \exists m \, \bigl( f(n) = m \wedge g(m) = k \bigr) , \qquad \text{ya da} \qquad \forall m \, \bigl( f(n) = m \rightarrow g(m) = k \bigr) . $$
Birinci formül $\Sigma^0_1$, ikincisi $\Pi^0_1$'dir. Denktirler, çünkü $f(n) = m$ olan tam olarak bir $m$ vardır. Demek ki küme vardır. Her $n$ için tam olarak bir $(n, k)$ ikilisi içerir, dolayısıyla bir fonksiyondur.
:::

::: solution exr:soar-intermediate-value
$\mathsf{RCA}_0$'da çalışıyoruz. Bir rasyonel $a$ için $F(a) = 0$ ise bitmiştir. Böyle olmadığını varsayalım. O zaman her rasyonel $a$ için $F(a) < 0$ ve $F(a) > 0$'dan tam olarak biri sağlanır. İki formül de $\Sigma^0_1$'dir, dolayısıyla $F(a) < 0$ olan bütün $a$'ların kümesi vardır.

$a_0 = 0$ ve $b_0 = 1$ olsun. $a_k$ ve $b_k$'den $c$ orta noktasını alın. $F(c) < 0$ ise $a_{k + 1} = c$ ve $b_{k + 1} = b_k$ olsun. $F(c) > 0$ ise $a_{k + 1} = a_k$ ve $b_{k + 1} = c$ olsun. @lem:soar-recursion gereğince bu diziler vardır. $b_k - a_k = 2^{-k}$ ve $F(a_k) < 0 < F(b_k)$'dir. $k \le i$ için $a_k$ ve $a_i$'nin ikisi de $[a_k, b_k]$'dedir, dolayısıyla $a_0, a_1, \dots$ bir $x$ gerçek sayısıdır ve bütün $k$'ler için $x \in [a_k, b_k]$'dir.

$j \ge \mu(k)$ olsun. O zaman $|x - a_j| \le 2^{-\mu(k)}$'dir, dolayısıyla $F(x) \le F(a_j) + 2^{-k} < 2^{-k}$'dir. $b_j$ ile $F(x) > -2^{-k}$ elde ederiz. Bu, bütün $k$'ler için sağlanır, dolayısıyla $F(x) = 0$'dır.
:::

::: solution exr:soar-pigeonhole
$\mathsf{RCA}_0$'da çalışıyoruz. $H_0 = \{ n : f(n) = 0 \}$ ve $H_1 = \{ n : f(n) = 1 \}$ kümeleri vardır. İkisi de boş olsaydı ya da en büyük bir elemanı olsaydı, ikisinin bütün elemanlarından büyük bir $w$ sayısı olurdu. Ama $f(w)$ 0 ya da 1'dir ve bu bir çelişkidir. Demek ki iki kümeden biri boş değildir ve en büyük elemanı yoktur.

3 renk için üç küme ve üç sınır vardır ve aynı akıl yürütme yürür. Sabit her renk sayısı için böyle bir ispat yazılabilir. $k$ bir değişkense, $k$'nin altındaki her renk için bir sınırımız vardır ve hepsi için ortak bir sınıra ihtiyacımız vardır. Bu, “$y$'den başlayarak hiçbir sayının rengi $i$ değildir” $\Pi^0_1$ formülü için koleksiyondur. Onu @ex:frag-pigeonhole içinde kullandık ve $\mathsf{RCA}_0$'ın aksiyomları arasında değildir.
:::

::: solution exr:soar-arithmetical-sets
@lem:soar-definable-sets lemmasının 2. maddesini $M = \mathbb{N}$ ile kullanın. Bir sayı bir terimle tanımlanır, dolayısıyla $\mathbb{N}$'den parametreler yeni küme vermez. Demek ki lemmanın ailesi aritmetik kümeler ailesidir ve $\mathsf{ACA}_0$'ın bir modelidir. Şimdi $\mathcal{S}$, $\mathsf{ACA}_0$'ın herhangi bir ω-modeli olsun ve $\mathcal{L}_A$'nın $D(n)$ formülü bir küme tanımlasın. $D(n)$ aritmetik bir formüldür. Demek ki onun için kavrama $\mathcal{S}$'de doğrudur ve küme $\mathcal{S}$'dedir.
:::

::: solution exr:soar-separation
$\mathsf{WKL}_0$'da çalışıyoruz. $T$, $\sigma$'nın uzunluğunun altındaki bütün $i$ ve $n$'ler için şunu sağlayan bütün $\sigma$ 0-1 dizilerinin kümesi olsun: $f(i) = n$ ise $\sigma(n) = 1$'dir, $g(i) = n$ ise $\sigma(n) = 0$'dır. Bu sınırlı bir koşuldur ve bir düğümün her başlangıç dilimi bir düğümdür. Her $k$ için, $f$'nin değeri olan bütün $n < k$'lerin kümesi @lem:soar-bounded-sets gereğince vardır. Tam olarak bu küme üzerinde 1 olan, $k$ uzunluğundaki dizi bir düğümdür, çünkü bu kümede $g$'nin hiçbir değeri yoktur. Demek ki $T$ sonsuzdur ve bir $P$ yolu vardır. $X = \{ n : P(n) = 1 \}$ olsun. $n = f(i)$ ise $P$'nin, $i$ ve $n$'den uzun bir başlangıç dilimine bakın: $P(n) = 1$ der. Aynı biçimde $n = g(i)$ için $P(n) = 0$'dır.

$\mathsf{RCA}_0$ bunu ispatlamaz. @thm:soar-kleene-tree teoreminin ispatındaki $A$ ve $B$ kümeleri, hesaplanabilir iki fonksiyonun değer kümeleridir ve hesaplanabilir hiçbir küme onları ayırmaz. Demek ki önerme $\mathrm{REC}$ modelinde yanlıştır.
:::

::: solution exr:soar-one-path
$P$ bu yol olsun. Programın, $P$'nin ilk $k$ basamağı olan $\sigma$'yı bildiğini varsayalım. $\sigma 0$ ve $\sigma 1$'den biri $P$ üzerindedir. Öbürünün $T$'de yalnızca sonlu sayıda uzantısı vardır. Böyle olmasaydı König lemması ondan geçen bir yol verirdi ve $T$'nin iki yolu olurdu. Demek ki program, bir düzeyde $\sigma 0$ ve $\sigma 1$'den birinin uzantısı kalmayıncaya kadar $k + 1, k + 2, \dots$ düzeylerini listeler. O zaman sonraki basamağı öbürü verir.

Kleene ağacında iki çocuğun da sonsuz sayıda uzantısı olabilir. O zaman program sonsuza kadar arar.
:::

::: solution exr:soar-least-upper-bound
Önce $\mathsf{ACA}_0$'da çalışıyoruz. $x_0, x_1, \dots$ üst sınırı olan bir dizi olsun. İki gerçek sayının maksimumu, kesirlerinin maksimumlarıyla verilir. Demek ki $y_k = \max(x_0, \dots, x_k)$ sayılarının dizisi özyineleme gereğince vardır. Dizi artar ve sınırlıdır, @thm:soar-aca gereğince de bir $c$ limiti vardır. O zaman bütün $k$'ler için $x_k \le y_k \le c$'dir. $d < c$ ise bir $y_k > d$ vardır ve $y_k$, $x_0, \dots, x_k$'den biridir. Demek ki $d$ bir üst sınır değildir ve $c$ en küçük üst sınırdır.

Şimdi en küçük üst sınırlar hakkındaki önermeyle birlikte $\mathsf{RCA}_0$'da çalışıyoruz. $x_0 \le x_1 \le \dots$ sınırlı, $c$ de en küçük üst sınırı olsun. Her $k$ için $c - 2^{-k}$ sayısı bir üst sınır değildir, dolayısıyla bir $n$ için ve ondan sonra daha büyük bütün $n$'ler için $x_n > c - 2^{-k}$'dir. Demek ki $c$ limittir. @thm:soar-aca gereğince bu, $\mathsf{ACA}_0$'ı verir.
:::

::: solution exr:soar-low-sets

1. $B$, $X$'e göre hesaplanabilir sayılabilir olsun. @thm:ahier-jump gereğince $B \le_1 X'$, dolayısıyla $B \le_T X' \le_T \emptyset'$'tür.
2. Yine @thm:ahier-jump gereğince $\emptyset''$ kümesi $\emptyset'$ kümesine göre hesaplanabilir sayılabilirdir ve $\emptyset'$ kümesinden hesaplanabilir değildir. $\emptyset' \le_T X$ sağlansaydı $\emptyset''$ kümesi $X$'e göre hesaplanabilir sayılabilir olurdu. 1. madde gereğince $\emptyset'$ kümesinden hesaplanabilir olurdu ve bu bir çelişkidir.
3. $Y \le_T X$ ise $X \oplus Y \le_T X$, dolayısıyla $\emptyset' \le_T X$'tir. Bu, 2. maddeyle çelişir.
:::

::: solution exr:soar-avoid
$\mathbb{N}$ hakkında akıl yürütüyoruz. $T_0 = T$ olsun. Hesaplanabilir ve sonsuz $T_e$ ağacının verildiğini varsayalım. Her $n$ için $V_n$, $\sigma$ kâhinli $e$ programının $n$ girdisinde en çok $|\sigma|$ adımda $C(n)$ çıktısıyla *durmadığı* bütün $\sigma$'ların kümesi olsun. Burada $C(n)$, $n \in C$ için 1, $n \notin C$ için 0'dır. @thm:soar-low-basis içindeki gibi, $V_n$'nin elemanlarının başlangıç dilimleri de elemandır.

*İddia: bir $n$ için $T_e \cap V_n$ ağacı sonsuzdur.* Böyle olmadığını varsayalım. O zaman her $n$ için öyle bir $m$ düzeyi vardır ki $T_e$'nin bu düzeydeki her düğümü, $e$ programını $n$ girdisinde en çok $m$ adımda $C(n)$ çıktısıyla durdurur. Öbür basamak için böyle bir düzey yoktur: $T_e$'nin iki düzeyin de yukarısındaki bir düğümü iki çıktı verirdi. Demek ki bir program $C(n)$'yi bulur: Birinde bütün düğümler aynı basamağı verinceye kadar $m$ düzeylerini dolaşır. O zaman $C$ hesaplanabilir olurdu ve bu bir çelişkidir.

Böyle bir $n$ için $T_{e + 1} = T_e \cap V_n$ olsun. Hesaplanabilirdir, çünkü $C(n)$ tek bir basamaktır. Hangisi olduğunu bilmemiz gerekmez ve ağaçlar dizisinin hesaplanabilir olduğunu iddia etmiyoruz. @thm:soar-low-basis teoreminin ispatının 2. adımındaki gibi, bütün $T_e$'lerin ortak bir $P$ yolu vardır. $e$ programı $C$'yi $P$'den hesaplasaydı, $e$ adımının $n$ sayısında $C(n)$'yi verirdi. $P$'nin uzun bir başlangıç dilimi bunu gösterirdi ve $V_n$'de olmazdı. Demek ki $C \not\le_T P$'dir.
:::

::: solution exr:soar-quarters
Heine-Borel teoremiyle birlikte $\mathsf{RCA}_0$'da çalışıyoruz. $T$, yolu olmayan bir 0-1 ağacı ve $Q_\sigma$, $\sigma$'nın, $k$ uzunluğundaki $\sigma$ için uzunluğu $4^{-k}$ olan kapalı aralığı olsun.

*Aralıklar örter.* $x$, $[0, 1]$'de bir gerçek sayı olsun. Her rasyonel $a$ için $x \le a$ olup olmadığını söyleyen bir küme vardır. Çünkü $x$ bir rasyonel sayıya eşitse rasyonel sayıları karşılaştırırız. Değilse $x < a$ ve $a < x$ iki $\Sigma^0_1$ formülüdür ve tam olarak biri sağlanır. (Hangi durumda olduğumuza hiçbir program karar vermez.) Şimdi $x$'i izleyin. $x \in Q_\sigma$ olsun. $\sigma$, $T$'de değilse durun. $\sigma$'nın daha kısa bütün başlangıç dilimleri $T$'dedir, dolayısıyla $\sigma$'nın örtüde bir aralığı vardır ve bu aralık $x$'i içerir. Şimdi $\sigma \in T$ olsun. $x$, kapalı ilk ya da son çeyrekteyse durun. Bu çeyreğin aralığı $x$'i içerir. Değilse, $x$ en çok orta nokta kadarsa 0, değilse 1 basamağını alın ve daha uzun diziyle devam edin. Bu hiç bitmezse bütün bu diziler $T$'dedir ve $T$'nin bir yolunu elde ederiz. Ama $T$'nin yolu yoktur. Demek ki dururuz ve $x$ örtülür.

*Sonlu bir parça $T$'yi sınırlar.* Sonlu sayıda aralık $[0, 1]$'i örter. $m$, bunların bütün dizilerinin uzunluklarından büyük olsun. $T$'nin $m$ uzunluğunda bir $\sigma$ düğümü olduğunu varsayalım. $Q_\sigma$'nın $z$ orta noktasının örtülmediğini gösteriyoruz. $k < m$ alın ve $\rho$, $\sigma$'nın ilk $k$ basamağı olsun. Bir an için $Q_\rho$'nun uzunluğu 1, sol ucu 0 olsun.

- $Q_\sigma$ aralığı $Q_\rho$'nun ikinci ya da üçüncü çeyreğindedir. $m = k + 1$ ise $z$, $\frac{3}{8}$ ya da $\frac{5}{8}$'dir. $m > k + 1$ ise $z$, bu çeyreğin ortadaki yarısının içindedir. İki durumda da $\frac{5}{16} < z < \frac{11}{16}$'dır. Demek ki $z$, $\rho$'nun $\frac{1}{16}$ kadar genişletilmiş ilk ya da son çeyreğinde değildir.
- $k$. düzeyin öbür aralıkları $\rho$'dan farklı dizilerden gelir. $Q_\rho$'nun dışındadırlar ve eklenen parçayla onun içine en çok $\frac{1}{4}$ kadar girerler. Demek ki $z$'yi içermezler. $T$'nin dışındaki diziler için tek durum budur, çünkü $\rho \in T$'dir.

Bu bir çelişkidir. Demek ki $T$'nin $m$. düzeyde düğümü yoktur.
:::

::: solution exr:soar-maximum

1. Sonlu sayıda gerçek sayının maksimumu, kesirlerinin maksimumlarıyla verilir, dolayısıyla $m_k$'lerin dizisi vardır. $[0, 1]$'deki her rasyonel $b$'nin bir $i \cdot 2^{-\mu(k)}$'ye uzaklığı en çok $2^{-\mu(k)}$'dir. Demek ki $F(b) \le m_k + 2^{-k}$'dir. Özellikle bütün $j$'ler için $m_j \le m_k + 2^{-k}$, dolayısıyla $k \le j$ için $|m_j - m_k| \le 2^{-k}$'dir. $M$, $k$ numaralı kesri $m_{k + 2}$'nin $k + 2$ numaralı kesri olan gerçek sayı olsun. O zaman $|M - m_k| \le 2^{-k}$'dir. Bütün $k$'ler için $F(b) \le m_k + 2^{-k} \le M + 2 \cdot 2^{-k}$ olmasından, rasyonel $b$ için $F(b) \le M$ elde ederiz. Bir $y$ gerçek sayısı için $y$'ye yakın rasyonel $b$ alın.

2. $\sigma$'nın bir başlangıç dilimi üzerindeki koşullar, $\sigma$ üzerindeki koşullar arasındadır. Demek ki $T$ bir ağaçtır ve kesirleri karşılaştırdığımız için vardır. Verilen bir $n$ için, bir rasyonel $b = i \cdot 2^{-\mu(n)}$, $F(b) = m_n \ge M - 2^{-n}$'yi sağlar. $n$ uzunluğunda, $b \in I_\sigma$ olan bir $\sigma$ alın. $j \le n$ ve $\mu(j) \le n$ olsun ve $a = a_j$, $I_\rho$ aralığıyla, koşuldaki gibi olsun. $a$ ve $b$'nin ikisi de $I_\rho$'dadır, dolayısıyla $|a - b| \le 2^{-\mu(j)}$'dir. Demek ki $F(a) \ge F(b) - 2^{-j} \ge M - 2 \cdot 2^{-j}$'dir. $F(a)_j$ ve $M_j$ kesirlerinin her birinin hatası en çok $2^{-j}$'dir. Demek ki $F(a)_j \ge M_j - 4 \cdot 2^{-j}$ ve $\sigma \in T$'dir.

3. $P$ bir yol ve $x$, bütün $I_{P(0) \dots P(k - 1)}$ aralıklarındaki gerçek sayı olsun. Her $j$ için $P$'nin, uzunluğu en az $j$ ve en az $\mu(j)$ olan bir başlangıç dilimine bakın. Bu, $|x - a| \le 2^{-\mu(j)}$ ve $F(a)_j \ge M_j - 4 \cdot 2^{-j}$ olan bir rasyonel $a$ verir. Demek ki $F(x) \ge F(a) - 2^{-j} \ge M - 7 \cdot 2^{-j}$'dir. Bu, bütün $j$'ler için sağlanır, dolayısıyla $F(x) \ge M$'dir. 1. maddeyle birlikte, bütün $y$'ler için $F(x) = M \ge F(y)$'dir.

4. $t_i(x) = \max(0, \min(x - a_i, b_i - x))$ olsun. Bu, tam olarak $(a_i, b_i)$'nin içinde pozitiftir; aralıkların uzunluğu en çok $\frac{5}{3}$ olduğundan en çok 1'dir ve $|t_i(x) - t_i(y)| \le |x - y|$'dir. Demek ki $G = \sum_i 2^{-i} t_i$, $\mu(k) = k + 1$ ile sürekli bir fonksiyondur. @thm:soar-heine-borel teoreminin 2'den 1'e ispatının 1. adımı gereğince, $T$'nin yolu olmadığından, aralıklar $[0, 1]$'i örter. Demek ki her $x$ için $G(x) > 0$'dır. $-G$'nin maksimumu $x$'te olsun ve $G(x) > 2^{-n}$ olan bir $n$ alın. $T$'nin sonsuz olduğunu varsayalım. İlk $n + 1$ aralığın geldiği bütün dizilerden uzun bir $\sigma$ düğümü alın. O ispatın 3. adımı gereğince $J_\sigma$'nın $l$ sol ucu bu aralıkların hiçbirinde değildir. Demek ki $G(l) \le 2^{-n - 1} + 2^{-n - 2} + \dots = 2^{-n} < G(x)$'tir ve bu bir çelişkidir. Demek ki $T$ sonludur.
:::

::: solution exr:soar-register-tree
0'dan 9'a kadar olan düzeylerin her birinde bir, 10, 11 ve 12. düzeylerde iki düğüm vardır. 12. düzeyin düğümleri 110110111011 ve 110110111111'dir. 9 numaralı basamak serbesttir, çünkü program 9, 2 çıktısıyla durur.

Numarası 10'dan 21'e kadar olan bütün programlar, 0 ya da 1 çıktısıyla, en çok 3 adımda durur. Demek ki basamaklarını belirlerler. Program 22 hiç durmaz ve basamağı serbesttir. 23. düzeyde 0'dan 22'ye kadar olan basamaklar vardır, dolayısıyla 4 düğümü vardır.
:::

::: solution exr:soar-lean-konig
$n$. düzeyde `T`'nin $n$ uzunluğundaki listeleri vardır. Bunlar sonlu sayıdadır ve en az bir tane vardır. $j$. düzeyden $i$. düzeye izdüşüm `take i`'dir. König lemmasının böyle diziler için olan biçimi her düzeyde bir liste verir ve listeler birbirine uyar. `P`'nin $n$ numaralı basamağı, $n + 1$. düzeydeki listenin son basamağıdır.

```lean
import Mathlib

theorem weak_konig (T : Set (List Bool)) (closed : ∀ l ∈ T, ∀ n, l.take n ∈ T)
    (level : ∀ n, ∃ l ∈ T, l.length = n) :
    ∃ P : ℕ → Bool, ∀ n, List.ofFn (fun i : Fin n => P i) ∈ T := by
  let Node (n : ℕ) := {l : List Bool // l ∈ T ∧ l.length = n}
  have (n : ℕ) : Nonempty (Node n) := by
    obtain ⟨l, hl, hn⟩ := level n
    exact ⟨⟨l, hl, hn⟩⟩
  have (n : ℕ) : Finite (Node n) :=
    Set.Finite.to_subtype (s := {l | l ∈ T ∧ l.length = n})
      ((List.finite_length_eq Bool n).subset fun _ h => h.2)
  obtain ⟨f, hf⟩ := exists_seq_forall_proj_of_forall_finite (α := Node)
    (fun {i _} hij l => ⟨l.1.take i, closed _ l.2.1 _, by simp [l.2.2, hij]⟩)
    (fun _ l => Subtype.ext (List.take_of_length_le l.2.2.le))
    (fun _ _ _ hij _ l => Subtype.ext (by simp [List.take_take, hij]))
    (fun _ _ => Set.toFinite _)
  refine ⟨fun n => (f (n + 1)).1.getD n false, fun n => ?_⟩
  convert (f n).2.1
  refine List.ext_getElem (by simp [(f n).2.2]) fun i hi hi' => ?_
  have hin : i + 1 ≤ n := by simpa using hi
  have h := congrArg (fun l => l.1.getD i false) (hf hin)
  simp only [List.getElem_ofFn]
  rw [← h]
  simp [List.getD_eq_getElem?_getD, hi']
```
:::
