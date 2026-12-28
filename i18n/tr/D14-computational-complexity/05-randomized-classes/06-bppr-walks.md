---
title: Az bellekle rastgele bir yürüyüş
source: content/D14-computational-complexity/05-randomized-classes/06-bppr-walks.md
source_hash: "a6aa46b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çizgede $s$'den $t$'ye bir yol var mıdır? Yönlü çizgeler için bu problem $\mathrm{NL}$-tamdır (@thm:spcx-path-nl-complete) ve 25 Aralık 2026'da onu $O(\log n)$ hücreyle çözen hiçbir makine bilinmiyordu. Yönsüz bir çizgede her adım geri alınabilir ve hiçbir yürüyüş bir yerde sıkışıp kalmaz. O zaman adımlarını paralarla seçen bir yürüyüş, ulaşabildiği her köşeye gelir. Soru, bunun ne kadar sürdüğüdür.

## Yürüyüş ve matrisi

Bu bölümde buradan sonra bir *çizge* sonlu ve yönsüzdür; ilmekleri ve paralel ayrıtları olabilir. *Komşuluk matrisi* $A$'nın $A(u, v)$ elemanı, $u$ ile $v$ arasındaki ayrıtların sayısına eşittir. $v$'deki bir ilmek $A(v, v)$ içinde bir kez sayılır ve $v$'nin derecesinde de bir kez sayılır. $A$'nın her satırının toplamı $d$ ise çizge $d$-düzenlidir.

$d$-düzenli bir çizgede *yürüyüş*, her adımda bulunduğu köşedeki $d$ ayrıttan düzgün dağılımla seçilen biri boyunca gider. Bir ilmek, yerinde kalması demektir. $p$ şimdiki olasılıkların vektörüyse, sonraki adımdan sonraki vektör $\frac1d A p$'dir.

$A$ matrisi gerçek ve simetriktir. @thm:spectral-real gereğince özvektörlerden oluşan bir ortonormal tabanı vardır. Bunlardan biri, özdeğeri $d$ olan sabit vektördür. Buna *birinci* özdeğer deriz. Hiçbir özdeğer mutlak değerce daha büyük değildir: bir özvektörün mutlak değeri en büyük olan bir $f_v$ elemanında $|\mu f_v| = \bigl| \sum_u A(v, u) f_u \bigr| \leq d \, |f_v|$ olur. *Birinci dışındaki* özdeğerlerin mutlak değerlerinin en büyüğü için $\lambda(G)$ yazarız. $d$ özdeğeri iki kez geçiyorsa $\lambda(G) = d$ olur. Tek köşeli bir çizge için $\lambda(G) = 0$ koyarız.

::: lemma lem:bppr-converge (Yürüyüş başlangıcını unutur) {lean="none: the spectral bound for a walk is not in Mathlib"}
$G$, $n$ köşeli $d$-düzenli bir çizge olsun. $u$'dan başlayan bir yürüyüşün $t$ adımdan sonra $v$'de olma olasılığı $p_t(v)$ şunu sağlar:
$$ \Bigl| p_t(v) - \frac1n \Bigr| \leq \Bigl( \frac{\lambda(G)}{d} \Bigr)^t . $$
:::

::: proof
$e_v$, $v$'de $1$, başka yerlerde $0$ olan vektör ve $\mathbf{1}$, bütün elemanları $1$ olan vektör olsun. $f = e_u - \frac1n \mathbf{1}$ koyun. Bu, $\mathbf{1}$'e ortogonaldir ve $\|f\|^2 = 1 - \frac1n \leq 1$ olur. $W = \frac1d A$ olsun. O zaman $W^t e_u = \frac1n \mathbf{1} + W^t f$ olur. Özvektörlerden oluşan tabanda $f$'nin yalnızca, $W$ için özdeğeri mutlak değerce en çok $\lambda(G)/d$ olan parçaları vardır. Böylece $\| W^t f \| \leq (\lambda(G)/d)^t$ olur. $W^t f$'nin her elemanı mutlak değerce en çok bu vektörün uzunluğu kadardır.
:::

İlmeksiz bir ayrıt gibi iki parçalı bir çizgede bir yürüyüş sonsuza kadar bir yandan öbürüne gider. Orada $-d$ bir özdeğerdir ve $\lambda(G) = d$ olur. Bunu durdurmak için bir ilmek yeter.

::: lemma lem:bppr-walk-gap (Her bağlantılı çizge için bir aralık) {lean="none: Mathlib does not have this bound"}
$G$, en az bir ilmeği olan, $n$ köşeli, bağlantılı, $d$-düzenli bir çizge olsun. O zaman
$$ \frac{\lambda(G)}{d} \leq 1 - \frac{1}{d n^2} . $$
:::

Fikir: $d - \mu$ ve $d + \mu$'yü ayrıtlar üzerinden karelerin toplamı olarak yazın. Bir özvektörün bir yerde büyük bir elemanı vardır ve vektör oradan çıkan bir yol boyunca değişmek zorundadır.

::: proof
$n = 1$ için ispatlanacak bir şey yoktur. $n \geq 2$ olsun ve $f$, $A$'nın $\|f\| = 1$ olan, $\mathbf{1}$'e ortogonal ve özdeğeri $\mu$ olan bir özvektörü olsun. $a$, $|f_a|$'nın en büyük olduğu bir köşe olsun. O zaman $f_a^2 \geq \frac1n$ olur. $f_a > 0$ varsayabiliriz.

*Üst uç.* $E'$, ilmek olmayan ayrıtların kümesi olsun. $E'$ içindeki her $uv$ ayrıtı için $(f_u - f_v)^2 = f_u^2 + f_v^2 - 2 f_u f_v$ olur ve $v$'deki bir ilmek aşağıda her iki tarafa da $f_v^2 - f_v^2 = 0$ verir. Böylece
$$ d - \mu = \langle (d I - A) f, f \rangle = \sum_{uv \in E'} (f_u - f_v)^2 . $$ {#eq:bppr-dirichlet}
$f$'nin elemanlarının toplamı $0$'dır, dolayısıyla en az bir $b$ için $f_b \leq 0$ olur. $l \leq n - 1$ ayrıtlı bir $a = v_0, v_1, \dots, v_l = b$ yolu alın. Cauchy-Schwarz eşitsizliği (@thm:orth-cauchy-schwarz) gereğince
$$ \frac1n \leq (f_a - f_b)^2 = \Bigl( \sum_{i < l} (f_{v_i} - f_{v_{i+1}}) \Bigr)^2 \leq l \sum_{i < l} (f_{v_i} - f_{v_{i + 1}})^2 \leq (n - 1)(d - \mu) . $$
Demek ki $d - \mu \geq \frac{1}{n(n-1)} > \frac{1}{n^2}$ olur.

*Alt uç.* $\ell_v$, $v$'deki ilmeklerin sayısı olsun. Aynı biçimde
$$ d + \mu = \langle (d I + A) f, f \rangle = \sum_{uv \in E'} (f_u + f_v)^2 + 2 \sum_v \ell_v f_v^2 . $$
Köşelerinin sonuncusu $v_l$'de bir ilmek olan, $l \leq n - 1$ ayrıtlı bir $a = v_0, \dots, v_l$ yolu alın. O zaman
$$ f_a = \sum_{i < l} (-1)^i (f_{v_i} + f_{v_{i+1}}) + (-1)^l f_{v_l} . $$
$l + 1 \leq n$ terim vardır ve bunların karelerinin toplamı en çok $d + \mu$'dür. Böylece $\frac1n \leq f_a^2 \leq n (d + \mu)$ ve $d + \mu \geq \frac{1}{n^2}$ olur.

Birlikte, birinci dışındaki her özdeğer için $|\mu| \leq d - \frac{1}{n^2}$ olur.
:::

::: example ex:bppr-cycles (Döngüler)
$n$ köşeli döngü için yürüyüşte $d = 2$'dir ve ikinci en büyük özdeğer $\lambda_2 = 2 \cos \frac{2 \pi}{n}$'dir. $n = 16$, $64$ ve $1024$ için $2 - \lambda_2$ sayıları $0.1522$, $0.00963$ ve $0.0000376$'dır. $n$, $16$ katına çıktığında aralık $256$'da birine iner. Her köşede bir ilmek varsa derece $3$'tür, lemma uygulanır ve $3 - \lambda_2$ farkı aynı sayıdır. Öbür özdeğerler en az $-1$'dir. Demek ki lemmadaki $n$'nin $2$ üssü doğrudur ve uzun bir döngüde bir yürüyüş $n^2$ mertebesinde bir zaman ister.
:::

## Yönsüz yol problemi

::: definition def:bppr-rl (RL sınıfı ve yönsüz yollar) {lean="none: Mathlib has no such classes"}
Olasılıksal bir $M$ makinesinin $\mathrm{RP}$'nin hatasıyla karar verdiği bir $A$ kümesi, aşağıdaki özelliği taşıyan bir $c$ sabiti ile bir $p$ polinomu varsa $\mathrm{RL}$ içindedir. Uzunluğu $n \geq 2$ olan her girdide ve *her* para dizisi için $M$, $p(n)$ adım içinde durur ve çalışma şeritlerinin en çok $c \log n$ hücresini ziyaret eder.

$G$ çizgesinde $s$ ve $t$ köşeleri arasında bir yol bulunan $\langle G, s, t \rangle$ kelimelerinin $\mathrm{UPATH}$ kümesine **yönsüz yol problemi** (undirected path problem) denir. Burada $G$'nin ilmeği ve paralel ayrıtı yoktur ve $G$ komşuluk matrisiyle verilir.
:::

Zaman üzerindeki koşul önemlidir. Bu koşul olmasa bir makine art arda $n$ tura görene kadar para atabilirdi. Bunun için yalnızca bir sayaca ihtiyacı vardır, ama beklenen zaman $2^n$'den fazladır. $\mathrm{RP}$ ve $\mathrm{NP}$'de olduğu gibi $\mathrm{L} \subseteq \mathrm{RL} \subseteq \mathrm{NL}$ olur.

::: theorem thm:bppr-walk (Aleliunas, Karp, Lipton, Lovász, Rackoff) {lean="none: Mathlib has no machines with bounded space"}
$\mathrm{UPATH} \in \mathrm{RL}$.
:::

Fikir: ilmekler çizgeyi düzenli yapar ve o zaman lemmalar, çizgenin yürüyüşün ulaşabildiği parçasına uygulanır. [@aleliunas1979] kaynağının yazarları yürüyüşün zamanını başka bir yolla sınırlar; bizim ispatımız aralığı kullanır.

::: proof
*Yürüyüş.* $G$'nin köşeleri $0, \dots, n - 1$ olsun. $n = 1$ için makine kabul eder, çünkü $s = t$'dir. $n \geq 2$ olsun ve $D = 2^\tau$, ikinin $2n \leq D < 4n$ olan kuvveti olsun. Yürüyüşün $v$'deki bir adımı şudur: $\tau$ parayla bir $j \in \{ 0, \dots, D - 1 \}$ seçin. $j < n$ ise ve $j$, $v$'nin bir komşusuysa $j$'ye gidin. Bütün öbür durumlarda $v$'de kalın.

*Makine.* Önce matrisin simetrik olduğunu ve köşegeninde sıfırlar bulunduğunu denetler. $v = s$'den başlar ve yürüyüşün $2n \cdot k$ adımını yapar; burada $k = D n^2 \tau$'dur. Başlangıçta ya da herhangi bir adımdan sonra $t$'deyse kabul eder. Bu hiç olmazsa reddeder.

*Şeritler.* Bir çalışma şeridinde $v$, birinde $j$, birinde o ana kadarki adımların sayısı, birinde de matristeki konum için sayılar vardır. Bütün bu sayılar $n$'nin sabit bir kuvvetinden küçüktür. Böylece makine $O(\log n)$ hücre ziyaret eder. Her para düştüğünde $j$'ye yazılır ve eski hiçbir $j$ gerekmez. $j$'nin $v$'nin komşusu olup olmadığını görmek için makine girdi kafasını $(v, j)$ elemanına götürür. Makine, bütün para sonuçları için, yürüyüşün en çok $2nk < 8 n^4 \log(4n)$ adımını yapar ve bunların her biri polinom zaman alır.

*Hata.* Yürüyüş yalnızca $G$'nin ayrıtlarını kullanır, dolayısıyla bir yol yoksa hiçbir zaman $t$'ye gelmez. Bir yol olduğunu varsayalım. $C$, $s$'den ulaşılabilen $m$ köşenin kümesi olsun. $C$ üzerindeki yürüyüş, $D$-düzenli bir çizgedeki yürüyüştür: her $v \in C$ köşesinin $G$'deki ayrıtları ve en az $D - (n - 1) \geq 1$ ilmeği vardır. Bu çizge bağlantılıdır. @lem:bppr-walk-gap gereğince $\lambda / D$ değeri en çok $1 - \frac{1}{D m^2} \leq 1 - \frac{1}{D n^2}$ olur. @lem:bppr-converge gereğince yürüyüş, $C$'nin *her* köşesinden başlayarak, $k$ adımdan sonra en az şu olasılıkla $t$'dedir:
$$ \frac1m - \Bigl( 1 - \frac{1}{D n^2} \Bigr)^k \geq \frac1n - e^{-\tau} \geq \frac1n - 2^{-\tau} \geq \frac1n - \frac{1}{2n} = \frac{1}{2n} . $$
$2nk$ adımı, $k$ adımlık $2n$ bloğa bölün. Her blokta yürüyüş, hangi köşeden başlarsa başlasın, bloğun sonunda en çok $1 - \frac{1}{2n}$ olasılıkla $t$'de değildir. Bütün blokların sonunda $t$'yi kaçırma olasılığı en çok $\bigl( 1 - \frac{1}{2n} \bigr)^{2n} \leq \frac1e < \frac12$'dir.
:::

Paralar kaldırılabilir mi? Bu problem için kaldırılabilir.

::: theorem thm:bppr-reingold (Reingold) {lean="none: stated only; the proof is long"}
$\mathrm{UPATH} \in \mathrm{L}$.
:::

Bunu ispatlamıyoruz. O. Reingold'un algoritması [@reingold2008], her bileşen @sec:bppr-expanders kısmındaki gibi sabit dereceli bir çizge olana kadar çizgeyi $O(\log n)$ turda değiştirir. Orada bütün köşeler birbirine $O(\log n)$ uzaklıktadır ve bir makine bütün kısa yolları deneyebilir.

Genel makineler için $\mathrm{BPL}$, $\mathrm{BPP}$'nin hatasıyla $\mathrm{RL}$ gibi tanımlanan sınıf olsun. 23 Eylül 2026 tarihli bir ön baskıda OpenAI, $\mathrm{L} = \mathrm{RL} = \mathrm{BPL}$ olduğunu iddia ediyor [@openai2026am]; 25 Aralık 2026'da bu iddia hakem incelemesinden geçmemişti. Bu kitapta onu kullanmıyoruz.

::: check chk:bppr-walks
1. $G$, iki köşesi, bunlar arasında bir ayrıtı ve her köşede bir ilmeği olan çizge olsun. $\lambda(G)$ nedir?
2. @thm:bppr-walk teoreminin ispatı $G$'nin yönsüz olduğunu nerede kullanır?
3. Son formüldeki sınır neden yalnızca $s$'den değil, $C$'nin her köşesinden başlarken geçerli olmalıdır?
:::
