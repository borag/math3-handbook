---
title: Sıfır ve birlerden oluşan ağaçlar
source: content/F13-proof-theory/10-second-order-arithmetic/05-soar-wkl.md
source_hash: "a4a362ab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hesaplanabilir kümeler ile Turing sıçraması arasında yer vardır. Bu yerdeki bir aksiyom, sıfır ve birlerden oluşan ağaçlar için König lemmasıdır. F2'deki ispat her düğümde, hangi tarafın yukarısında sonsuz sayıda düğüm olduğunu sorar ve hiçbir program bunu cevaplamaz. Ama böyle olmak zorunda mıdır? Başka bir ispat, bir programın hesapladığı bir yol verebilir mi?

Hiçbir ispat bunu yapamaz. Bir programın karar verdiği ve hesaplanabilir yolu olmayan sonsuz bir ağaç vardır. Şimdi onu kuruyoruz.

## Hesaplanabilir yolu olmayan bir ağaç

Sonsuz sayıda sorusu olan bir test düşünün; her cevap 0 ya da 1'dir. $e$ numaralı soru $P_e$ programına aittir. $P_e$, $e$ girdisinde 0 çıktısıyla duruyorsa yalnızca 1 cevabı doğrudur. 1 çıktısıyla duruyorsa yalnızca 0 doğrudur. Bütün öbür durumlarda iki cevap da doğrudur. Demek ki kusursuz bir cevap listesi, değerleri 0 ve 1 olan her programın fonksiyonundan farklıdır. Bu yüzden hiçbir program kusursuz bir liste yazmaz. Ama bir program, ilk cevapların, *şimdilik görülebildiği kadarıyla*, doğru olup olmadığını kontrol edebilir.

::: theorem thm:soar-kleene-tree (Kleene ağacı) {lean="none: planned for the Lean module of this chapter, and not yet done"}
Sıfır ve birlerden oluşan sonlu dizilerin, hesaplanabilir yolu olmayan, hesaplanabilir ve sonsuz bir ağacı vardır.
:::

::: proof
Bu, $\mathbb{N}$ hakkında bir önermedir ve teorilerin dışında akıl yürütüyoruz. F5'ten şu kümeleri hatırlayın:
$$ A = \{ e : P_e \text{ programı } e \text{ girdisinde şu çıktıyla durur: } 0 \} , \qquad B = \{ e : P_e \text{ programı } e \text{ girdisinde şu çıktıyla durur: } 1 \} . $$
$A_s$ ve $B_s$, bunun en çok $s$ adımda olduğu $e$'lerin kümeleri olsun. $T$, sıfır ve birlerden oluşan ve, $n$ uzunluğu olmak üzere, bütün $e < n$'ler için aşağıdakini sağlayan bütün $\sigma$ dizilerinin kümesi olsun:
$$ e \in A_n \rightarrow \sigma(e) = 1 \qquad \text{ve} \qquad e \in B_n \rightarrow \sigma(e) = 0 . $$ {#eq:soar-kleene-tree}

1. *$T$ bir ağaçtır ve bir program ona karar verir.* Program, $n$ programı $n$ adım çalıştırır. $\sigma \in T$'nin uzunluğu $n$ ise ve $\rho$ onun $m$ uzunluğundaki başlangıç dilimiyse, $A_m \subseteq A_n$ ve $B_m \subseteq B_n$'dir. Demek ki $\rho$'nun koşulları $\sigma$'nınkilerden azdır ve $\rho \in T$'dir.
2. *$T$ sonsuzdur.* $A$ ile $B$'nin ortak elemanı yoktur. Her $n$ için, $e \in A$ için $\sigma(e) = 1$, bütün öbür $e < n$'ler için $\sigma(e) = 0$ olan dizi bir düğümdür.
3. *Hiçbir yol hesaplanabilir değildir.* $P$ bir yol ve $C = \{ e : P(e) = 1 \}$ olsun. $e \in A$ ise bir $n > e$ için $e \in A_n$'dir, dolayısıyla $P(e) = 1$'dir. $e \in B$ ise aynı biçimde $P(e) = 0$'dır. Demek ki $A \subseteq C$'dir ve $C$'de $B$'nin hiçbir elemanı yoktur. @thm:cenum-inseparable gereğince karar verilebilir hiçbir kümenin bu özelliği yoktur. Demek ki $P$ hesaplanabilir değildir.
:::

::: example ex:soar-level-five (5. düzeyde sekiz düğüm)
@ex:soar-eight-programs içindeki programları alın. Program 2, 2 adımdan sonra 0 çıktısıyla, program 0 ise 3 adımdan sonra 1 çıktısıyla durur. Demek ki $n = 5$ olan 5. düzeyde 0 numaralı basamak 0, 2 numaralı basamak 1 olmalıdır. Program 1, 3 ve 4, 5 adım içinde durmamıştır ve basamakları serbesttir. Bu, sekiz düğüm verir:

$$ 00100 , \quad 00101 , \quad 00110 , \quad 00111 , \quad 01100 , \quad 01101 , \quad 01110 , \quad 01111 . $$

Bunlardan hangileri bir yolun üzerindedir? 7 adımdan sonra program 3, 0 çıktısıyla durur, dolayısıyla 3 numaralı basamak 1 olmalıdır. $\sigma(3) = 0$ olan dört düğümün 6. düzeyde çocukları vardır, 7. düzeyde ise hiçbir şeyleri yoktur. Bunlar çıkmazdır. Ama 5. düzeyde bunu hiçbir şey göstermez, 6. düzey de göstermez. Program 5, 4 çıktısıyla durur. Basamağına hiçbir koşul koymaz.

7 numaralı programdan sonraki hiçbir program 0 ya da 1 çıktısıyla durmuyorsa öbür dört düğüm yollar üzerindedir. 0'dan 8'e kadar olan düzeylerde 1, 2, 4, 2, 4, 8, 16, 16 ve 32 düğüm vardır. 0 ya da 1 çıktılı bir programın durup bir basamağı belirlediği yerler dışında, sayı bir düzeyden sonrakine iki katına çıkar. Bu, 3. düzeyde program 0 ve 2 için, 7. düzeyde program 3 için olur (@fig:soar-kleene-tree).
:::

::: figure fig:soar-kleene-tree {fig=f13-soar-kleene-tree width=1.0}
Sekiz programın ağacı, 7. düzeye kadar. 3. düzeye giderken iki program durur ve 2. düzeyin dört düğümünden ikisi bütün çocuklarını kaybeder. 7. düzeyde program 3'ün basamağı belirlenir ve öbür basamağı taşıyan her düğümün bir çıkmaz olduğu görülür.
:::

Bir çıkmaz ancak daha yüksek bir düzeyden görülür ve hiçbir program ne kadar yüksekten görüleceğini önceden söylemez. “Hesaplanabilir ağaç” ile “hesaplanabilir yol” arasındaki fark budur.

## Zayıf König lemması

::: definition def:soar-wkl (WKL₀ teorisi) {lean="none: Mathlib has no theories of numbers and sets in two sorts"}
Sıfır ve birlerden oluşan sonlu dizilerin ağacına *0-1 ağacı* denir. Şu cümleye **zayıf König lemması** (weak König's lemma) denir: Her sonsuz 0-1 ağacının bir yolu vardır. $\mathsf{WKL}_0$, bu aksiyomla birlikte $\mathsf{RCA}_0$'dır.
:::

Bir 0-1 ağacı ancak ve ancak her düzeyde bir düğümü varsa sonsuzdur, çünkü her düzeyde en çok $2^n$ düğüm vardır. $\mathsf{RCA}_0$ bunu ispatlar. “$n$. düzeyde bir düğüm vardır” formülü $n$ ve $2^n$ ile sınırlıdır, dolayısıyla “$T$ sonsuzdur” $\Pi^0_1$, “$T$ sonludur” $\Sigma^0_1$'dir.

Zayıf König lemması, @thm:soar-aca içindeki dördüncü önermenin özel bir durumudur. Demek ki $\mathsf{ACA}_0$, $\mathsf{WKL}_0$'ın her teoremini ispatlar. @thm:soar-kleene-tree gereğince $\mathrm{REC}$ ailesi $\mathsf{WKL}_0$'ın bir modeli değildir: Ağacı içerir, hiçbir yolunu içermez. Demek ki $\mathsf{RCA}_0$ zayıf König lemmasını ispatlamaz. Sonraki kısım, $\mathsf{WKL}_0$'ın $\mathsf{ACA}_0$'dan daha zayıf olduğunu gösterir.

## Bir aralığı örtmek

Analizin hangi teoremi bu aksiyomu gerektirir? $[0, 1]$ aralığını ve birlikte onu örten sonsuz sayıda açık aralığı düşünün. Heine-Borel teoremi bunlardan sonlu sayıda aralığın yettiğini söyler. $\mathcal{L}_2$'de bir *örtü*, $0 \le x \le 1$ olan her $x$ gerçek sayısı için $a_i < x < b_i$ olan bir $i$ bulunacak biçimde, uçları rasyonel olan bir $(a_i, b_i)$ açık aralıkları dizisidir.

::: theorem thm:soar-heine-borel (Heine-Borel) {lean="none: Mathlib has the theorem itself, but no theories of numbers and sets in two sorts"}
$\mathsf{RCA}_0$ üzerinde aşağıdakiler denktir.

1. Zayıf König lemması.
2. $[0, 1]$'in her örtüsü için, ilk $n$ aralığı $[0, 1]$'i örtecek biçimde bir $n$ vardır.
:::

*Ağaçlardan örtülere.* $[0, 1]$'i tekrar tekrar ikiye böleriz. Sıfır ve birlerden oluşan, $k$ uzunluğundaki bir $\sigma$ dizisi, $2^{-k}$ uzunluğundaki bir kapalı $I_\sigma$ aralığına aittir: 0 basamağı sol yarıyı, 1 sağ yarıyı alır. Örneğin $I_{01} = [\frac{1}{4}, \frac{1}{2}]$'dir.

::: proof {of=thm:soar-heine-borel}
*1'den 2'ye.* $\mathsf{WKL}_0$'da çalışıyoruz. Bir $(a_0, b_0), (a_1, b_1), \dots$ örtüsü verilsin. $T$, $I_\sigma$'nın, $i$, $\sigma$'nın uzunluğunun altında olmak üzere $(a_i, b_i)$ aralıklarından hiçbirinin içinde *olmadığı* bütün $\sigma$'ların kümesi olsun. Bu, sonlu sayıda kesrin karşılaştırılmasıdır, dolayısıyla $T$ vardır. $\rho$, $\sigma \in T$'nin bir başlangıç dilimiyse $I_\sigma \subseteq I_\rho$'dur ve $\rho$'nun test edeceği aralık daha azdır. Demek ki $\rho \in T$'dir ve $T$ bir ağaçtır.

$T$'nin sonsuz olduğunu varsayalım. O zaman bir $P$ yolu vardır. $k = 0, 1, 2, \dots$ için $I_{P(0) \dots P(k - 1)}$ aralıklarının sol uçları, bütün bu aralıklarda bulunan bir $x$ gerçek sayısı oluşturur. Elimizde bir örtü olduğundan bir $i$ için $a_i < x < b_i$'dir. Eşitsizlikler kesindir, dolayısıyla $(a_i, b_i)$, elemanı $x$ olan ve yeterince kısa olan her kapalı aralığı içerir. Demek ki bir $k > i$ için $I_{P(0) \dots P(k - 1)}$'i içerir. Bu, $P(0) \dots P(k - 1)$'in $T$'de olmasıyla çelişir.

Demek ki $T$ sonludur ve $T$'nin bir $n$ düzeyi boştur. O zaman, $n$ uzunluğundaki her $\sigma$ için $I_\sigma$, örtünün ilk $n$ aralığından birinin içindedir. $n$. düzeyin $I_\sigma$ aralıkları $[0, 1]$'i doldurur, dolayısıyla ilk $n$ aralık onu örter.
:::

*Örtülerden ağaçlara.* Şimdi tersini istiyoruz. Yolu olmayan bir $T$ 0-1 ağacı verildiğinde, onun sonlu olduğunu göstermeliyiz. Bu yüzden $T$'den, sonlu bir parçası ancak sonlu bir ağaca yetebilecek biçimde, $[0, 1]$'in bir örtüsünü yaparız.

Yarılar buna uygun değildir, çünkü $\frac{1}{2}$ noktası hem $I_0$'a hem $I_1$'e aittir. Bu yüzden üçe böler ve dıştaki iki parçayı kullanırız. $k$ uzunluğundaki bir $\sigma$ dizisi için $J_\sigma$, 0'ın sol üçte biri, 1'in sağ üçte biri aldığı, $3^{-k}$ uzunluğundaki kapalı aralık olsun. Demek ki $J_0 = [0, \frac{1}{3}]$, $J_1 = [\frac{2}{3}, 1]$ ve $J_{10} = [\frac{2}{3}, \frac{7}{9}]$'dur. $J_\sigma$'nın ortadaki açık üçte biri $\sigma$'nın *boşluğudur*. Aynı $3^{-k}$ uzunluğundaki farklı iki $J_\sigma$, $J_\rho$ aralığının uzaklığı en az $3^{-k}$'dir, çünkü aralarında bir boşluk vardır.

Elemanları şunlar olan bir dizi alırız.

- *Boşluklar*: ne olursa olsun her $\sigma$ için $\sigma$'nın boşluğu.
- *Dış aralıklar*: $T$'de olmayan, ama daha kısa her başlangıç dilimi $T$'de olan her $\tau$ için $U_\tau$ açık aralığı. Bu, her yanda uzunluğunun üçte biri kadar genişletilmiş $J_\tau$'dur.

::: example ex:soar-small-cover (Küçük bir ağacın örtüsü)
$T$'nin iki düğümü $\emptyset$ (boş dizi) ve $1$ olsun. Sonludur, dolayısıyla yolu yoktur. Hemen dışındaki diziler 0, 10 ve 11'dir. $\emptyset$ ve $1$ dışındaki bütün dizilerin boşlukları da örtüdedir, ama onlara ihtiyacımız yoktur. Öbür beş eleman, 27'de birler cinsinden şunlardır:

| kaynağı | $\emptyset$'nin boşluğu | $1$'in boşluğu | $U_0$ | $U_{10}$ | $U_{11}$ |
| --- | --- | --- | --- | --- | --- |
| aralık | $\left( \frac{9}{27}, \frac{18}{27} \right)$ | $\left( \frac{21}{27}, \frac{24}{27} \right)$ | $\left( -\frac{3}{27}, \frac{12}{27} \right)$ | $\left( \frac{17}{27}, \frac{22}{27} \right)$ | $\left( \frac{23}{27}, \frac{28}{27} \right)$ |

Bu beş aralık $[0, 1]$'i örter (@fig:soar-heine-borel). $J_1$'in sol ucu $\frac{18}{27}$'dir. Onu yalnızca $U_{10}$ içerir. Uzunluğu 1'den büyük bütün dizilerin aralıklarını atarsak $\frac{18}{27}$ noktası örtülmez ve bu, $T$'nin 1 uzunluğunda bir düğümü olduğunu gösterir.
:::

::: figure fig:soar-heine-borel {fig=f13-soar-heine-borel width=0.95}
Küçük ağacın örtüsü. Yukarıda düğümlerin $J_\sigma$ aralıkları vardır. Aşağıda iki boşluk ve üçte birlerinin uçlarını biraz aşan üç dış aralık vardır. Bütün sayılar $\frac{1}{27}$'lik parçaları sayar.
:::

::: proof {of=thm:soar-heine-borel}
*2'den 1'e.* 2. önermeyle birlikte $\mathsf{RCA}_0$'da çalışıyoruz. $T$, yolu olmayan bir 0-1 ağacı olsun. $T$'nin sonlu olduğunu gösteriyoruz.

*Adım 1: boşluklar ve dış aralıklar $[0, 1]$'i örter.* $x$, $[0, 1]$'de, $q_0, q_1, \dots$ kesirleriyle verilen bir gerçek sayı olsun. $x$'in hiçbir boşlukta olmadığını varsayalım. $x$'i üçte birler boyunca izler ve $P(0), P(1), \dots$'i özyinelemeyle tanımlarız. $\sigma = P(0) \dots P(k - 1)$ ve $z$, $J_\sigma$'nın orta noktası olsun. $x$'in, hatası en çok $3^{-k - 2}$ olan $q$ kesrini alın. $q < z$ ise $P(k) = 0$, değilse $P(k) = 1$ olsun. Bu yalnızca kesirlerin karşılaştırılmasını ister, dolayısıyla $P$'yi @lem:soar-recursion verir.

Her $k$ için $x \in J_{P(0) \dots P(k - 1)}$ olduğunu iddia ediyoruz. İddia bir $\Pi^0_1$ formülüdür ve @thm:frag-induction-least onun için tümevarıma izin verir. $k = 0$ için $0 \le x \le 1$ der. $\sigma$ yukarıdaki gibi olmak üzere $x \in J_\sigma$ ve $q < z$ olsun. Boşluğun uzunluğu $3^{-k - 1}$'dir, dolayısıyla sağ ucunun $z$'ye uzaklığı $3^{-k - 2}$'den büyüktür. Demek ki $x$, boşluğun sağ ucunun solundadır. $x$ boşlukta olmadığından soldaki üçte birdedir ve bu, $J_{\sigma 0}$'dır. $q \ge z$ durumu, sol ile sağın yerleri değiştirilerek aynıdır.

$T$'nin yolu olmadığından, $\tau = P(0) \dots P(k - 1)$ $T$'de olmayacak biçimde bir ilk $k$ vardır. O zaman $U_\tau$ bir dış aralıktır ve $x \in J_\tau \subseteq U_\tau$'dur.

*Adım 2: sonlu bir parça örter.* 2. önerme gereğince bu aralıklardan sonlu sayıda aralık $[0, 1]$'i örter. $m$, geldikleri bütün $\sigma$ ve $\tau$'ların uzunluklarından büyük olsun.

*Adım 3: $T$'nin $m$. düzeyde düğümü yoktur.* $\sigma \in T$'nin uzunluğunun $m$ olduğunu varsayalım. $l$, $J_\sigma$'nın sol ucu olsun. Sonlu sayıdaki bu aralıkların hiçbirinin $l$'yi içermediğini gösteriyoruz.

- $k < m$ uzunluğundaki bir $\rho$'nun boşluğunu alın. $\sigma$, $\rho$ ile başlıyorsa $J_\sigma$, $J_\rho$'nun dıştaki bir üçte birindedir. Başlamıyorsa $J_\sigma$, $k$. düzeyin başka bir aralığındadır ve bu aralık $J_\rho$'dan ayrıktır. İki durumda da $l$ boşlukta değildir.
- $U_\tau$, $\tau$'nun uzunluğu $k < m$ olmak üzere bir dış aralık olsun. $\sigma$'nın $k$ uzunluğundaki $\rho$ başlangıç dilimi $T$'dedir, $\tau$ değildir. Demek ki $\rho \ne \tau$'dur ve $J_\rho$'nun $J_\tau$'ya uzaklığı en az $3^{-k}$'dir. Ama $U_\tau$, $J_\tau$'yu yalnızca $3^{-k - 1}$ kadar aşar. Demek ki $l \in J_\rho$, $U_\tau$'da değildir.

Bu bir çelişkidir. Demek ki $T$'nin $m$. düzeyde düğümü yoktur ve $T$ sonludur.
:::

Adım 1'de bir tuzaktan kaçındık. Bir program $x \le \frac{1}{2}$ olup olmadığına karar veremez, çünkü bu bir $\Pi^0_1$ sorusudur. Ama örtüşen iki önermeden birine her zaman karar verebilir; burada bunlar “$x$, boşluğun sağ ucunun solundadır” ve “$x$, sol ucunun sağındadır” önermeleridir. Bu püf noktası $\mathsf{RCA}_0$'daki ispatlarda tekrar tekrar karşımıza çıkar.

Birçok teorem zayıf König lemmasına denktir. Bunlardan biri, $[0, 1]$ üzerinde sürekli bir fonksiyonun bir maksimumu olduğunu söyleyen teoremdir. İki yön de @exr:soar-maximum içindedir. Bu teoremlerin ortak yanı, iki taraf arasında sonsuz kez seçim yapmak gerekmesi ve her yanlış seçimin sonlu bir süre sonra kendini göstermesidir, ama ne zaman göstereceği bilinmez.

::: check chk:soar-wkl

1. Program 8, 4 adımdan sonra 1 çıktısıyla duruyorsa, @ex:soar-level-five içindeki ağacın 9. düzeyde kaç düğümü vardır?
2. @thm:soar-heine-borel teoreminin ispatının ilk yarısında $k > i$'ye neden ihtiyacımız vardı?
3. Düğümleri $\emptyset$, 0 ve 1 olan ağaç için hangi dış aralıklar vardır?
4. Heine-Borel teoremi $[0, 1]$'deki *rasyonel* sayılar için yanlıştır. Hangi gerçek sayıları örtmeden bırakırdınız?
:::
