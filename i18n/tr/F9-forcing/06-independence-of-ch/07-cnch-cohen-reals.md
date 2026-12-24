---
title: Cohen gerçek sayıları
source: content/F9-forcing/06-independence-of-ch/07-cnch-cohen-reals.md
source_hash: "045fe571"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tablonun bir satırı yeni bir $c$ gerçek sayısıdır. Bu sayının hangi özellikleri vardır? Bir yerden sonra hep sıfır değildir ve $\pi$'nin ikilik basamaklarının dizisi de değildir, çünkü bunlar $M$'dedir. $0110$ bloğunu sonsuz kez içerir. Her durumda $M$'de “ince” olan bir kapalı küme vardır ve $c$ ondan kaçınır. Bu kısım, ince kümelerin listesini kesin hâle getirir. Sonra yeni gerçek sayının eski gerçek sayılara ne yaptığını sorar: bunlar sıfır ölçülü bir küme olur.

## Tanım

Kısım 4.5'te bir $x \in 2^\omega$ noktasının filtresi için $G_x = \{p \in \operatorname{Fn}(\omega, 2) : p \subseteq x\}$ yazdık.

::: definition def:cnch-cohen-real (Cohen gerçek sayısı)
$\operatorname{Fn}(\omega, 2)$ kısmi sıralı kümesine **Cohen zorlaması** (Cohen forcing) denir. Bir $x \in 2^\omega$ noktası için $G_x$, $\operatorname{Fn}(\omega, 2)$ üzerinde $M$'ye göre jenerik ise $x$'e $M$ üzerinde bir **Cohen gerçek sayısı** (Cohen real) denir. O zaman $M[G_x]$ yerine $M[x]$ yazarız.
:::

$M[x]$ modeli, @thm:fnam-extension gereğince, ZF'nin $M$'yi ve $x$ elemanını içeren en küçük geçişken modelidir, çünkü $x$ ve $G_x$ birbirinden tanımlanabilir. $G$, $\operatorname{Fn}(\omega, 2)$ üzerinde jenerik ve $c = \bigcup G$ ise @prop:fpos-generic-function gereğince $G = G_c$ olur. Demek ki $c$ bir Cohen gerçek sayısıdır ve $M[c] = M[G]$ olur.

## Kodu modelde olan kapalı kümeler

$2^{< \omega}$, sıfırlardan ve birlerden oluşan sonlu dizilerin kümesi olsun. Burada *ağaç*, her diziyle birlikte onun bütün başlangıç parçalarını da içeren bir $T \subseteq 2^{< \omega}$ kümesidir. Dallarının kümesi şudur:
$$ [T] = \{x \in 2^\omega : x \restriction n \in T \text{ her sayı için: } n\} . $$
Bir $C \subseteq 2^\omega$ kümesi, ancak ve ancak elemanlarının bütün başlangıç parçalarından oluşan $T$ ağacı için $C = [T]$ ise kapalıdır. Demek ki bir ağaç, bir kapalı kümenin *kodudur*. Ağaç, sonlu nesnelerden oluşan bir kümedir ve $M$'de olabilir. O zaman $M$ ve $M[c]$ modellerinin her ikisinde de $[T]$ kapalı kümesi vardır, her birinde kendi noktalarıyla: $M$, $[T] \cap M$ içindeki noktaları görür.

Bir kümenin kapanışı boş olmayan hiçbir açık küme içermiyorsa bu küme hiçbir yerde yoğun değildir. Kapalı bir küme için bunu kodda görebiliriz.

::: lemma lem:cnch-nowhere-dense (İnce ağaçlar)
$T \subseteq 2^{< \omega}$ bir ağaç olsun. $[T]$ kümesi, ancak ve ancak her $s \in 2^{< \omega}$ dizisinin $t \notin T$ olan bir $t \supseteq s$ genişlemesi varsa $2^\omega$ içinde hiçbir yerde yoğun değildir. $T$ üzerindeki bu koşul $\Delta_0$'dır. Bu yüzden ZFC'nin $T$'yi içeren bütün geçişken modellerinde aynı doğruluk değerini alır.
:::

::: proof
$s \in 2^{< \omega}$ için $N_s = \{x \in 2^\omega : s \subseteq x\}$ olsun. Bu kümeler açık kümelerin bir tabanıdır. $s$'nin bütün genişlemeleri $T$'de ise $N_s \subseteq [T]$ olur ve $[T]$, hiçbir yerde yoğun olmayan bir küme değildir. Şimdi her $s$'nin bir $t \notin T$ genişlemesi olduğunu varsayalım. O zaman $N_t \subseteq N_s$ olur ve $N_t$'nin hiçbir noktası $[T]$'de değildir. Demek ki $[T]$ kapalı kümesi hiçbir $N_s$'yi içermez.

Niceleyiciler $2^{< \omega}$ ve $T$ üzerinde değişir ve $2^{< \omega}$, ZFC'nin bütün geçişken modellerinde aynı kümedir.
:::

Bir $T$ ağacı bu koşulu sağlıyorsa ona *ince ağaç* deriz. Örneğin $T$, $0110$ bloğunu içermeyen bütün dizilerin ağacı olsun. Bu ağaç incedir: $s$'ye $0110$ ekleyin. Bir nokta, ancak ve ancak bu bloğu içeriyorsa $[T]$'den kaçınır.

::: theorem thm:cnch-cohen-real (Hangi gerçek sayılar Cohen gerçek sayısıdır)
$x \in 2^\omega$ için aşağıdakiler denktir.

1. $x$, $M$ üzerinde bir Cohen gerçek sayısıdır.
2. Her $T \in M$ ince ağacı için $x \notin [T]$ olur.
3. İnce ağaçlardan oluşan her $(T_n)_{n \in \omega} \in M$ dizisi için $x \notin \bigcup_n [T_n]$ olur.
:::

::: proof
*1'den 2'ye.* $T \in M$ ince olsun ve $D$ şu küme olsun:
$$ D = \{p \in \operatorname{Fn}(\omega, 2) : \text{öyle bir } t \in 2^{< \omega} \text{ vardır ki } t \notin T \text{ ve } t \subseteq p\} . $$
Bu küme $M$'dedir. Yoğundur: $p$ bir koşul olsun. Boşluklarını sıfırlarla doldurun, böylece $p$ sonlu bir $s \supseteq p$ dizisine dönüşür. Bir $t \supseteq s$ dizisi $T$'de değildir ve $t \in D$ olur. Demek ki $G_x$, $D$ ile kesişir ve $t \subseteq x$ olan bir $t \notin T$ vardır. Dolayısıyla $x \notin [T]$ olur.

*2'den 1'e.* $G_x$ kümesi bir filtredir. $D \in M$, $\operatorname{Fn}(\omega, 2)$ içinde yoğun olsun ve $T$ şu küme olsun:
$$ T = \{s \in 2^{< \omega} : \text{hiçbir } p \in D \text{ için şu doğru değildir: } p \subseteq s\} . $$
Bu, $M$'de bir ağaçtır. İncedir: bir $s$ dizisi bir koşuldur, bu yüzden $p \supseteq s$ olan bir $p \in D$ vardır. $p$'nin boşluklarını doldurarak bir $t \supseteq p$ dizisi elde edin. O zaman $t \supseteq s$ ve $t \notin T$ olur. Madde 2 gereğince $x \notin [T]$ olur. Demek ki en az bir $n$ için $x \restriction n \notin T$ olur ve $p \subseteq x \restriction n$ olan bir $p \in D$ vardır. Bu $p$, $G_x \cap D$ içindedir.

*2 ile 3.* Dizinin her üyesi $M$'dedir. Tersine, sabit diziyi alın.
:::

Sözle söylersek: bir Cohen gerçek sayısı, kodu $M$'de olan birinci kategoriden hiçbir kümede bulunmayan bir noktadır. Bu, Kısım 4.5'teki jenerikliğin analizcilerin kullandığı biçimidir. @fig:cnch-nowhere-dense içindeki resmin gösterdiği gibi, verilen bir ince kümeden çıkmak için $c$'nin sonlu bir parçası yeter.

::: figure fig:cnch-nowhere-dense {fig=f9-cnch-nowhere-dense width=0.85}
Bütün sonlu dizilerin ağacı içinde bir $T$ ince ağacı (kalın çizgiler). $c$ Cohen gerçek sayısı renkli yolu izler. Yol, sonlu bir adımda $T$'den çıkar. Bu adımdan sonra hiçbir genişleme geri dönmez ve $c$, $[T]$ kapalı kümesinde değildir.
:::

::: example ex:cnch-rows-are-cohen (Her satır bir Cohen gerçek sayısıdır)
$G$, $\operatorname{Fn}(\kappa \times \omega, 2)$ üzerinde $M$'ye göre jenerik olsun. O zaman her $g_\alpha$ satırı $M$ üzerinde bir Cohen gerçek sayısıdır. $T \in M$ bir ince ağaç olsun. Bir $p$ koşulu için $p_\alpha$, onun $\alpha$ satırındaki parçası olsun. Yukarıdaki ispatta olduğu gibi, $p_\alpha$'yı bir $t \notin T$ dizisine genişletebilir ve $p$'nin öbür satırlarını olduğu gibi bırakabiliriz. Demek ki $G$'nin, $\alpha$ satırı bir $t \notin T$ dizisini içeren bir üyesi vardır ve $g_\alpha \notin [T]$ olur. Şimdi @thm:cnch-cohen-real sonucunu kullanın.

Demek ki son kısımlardaki Cohen modeli, $M$ üzerinde $\kappa$ tane farklı Cohen gerçek sayısı içerir.
:::

## Eski gerçek sayıların ölçüsü sıfırdır

$N_s$ kümesinin ölçüsü $2^{-|s|}$'dir: bu, bir madenî paranın $|s|$ kez atılmasının $s$'yi verme olasılığıdır. Her $\varepsilon > 0$ için $X \subseteq \bigcup_i N_{s_i}$ ve $\sum_i 2^{-|s_i|} < \varepsilon$ olacak şekilde $s_0, s_1, \dots$ sonlu dizileri varsa $X \subseteq 2^\omega$ kümesi *sıfır ölçülüdür* deriz. $x \mapsto \sum_n x(n) 2^{-n-1}$ dönüşümü $N_s$'yi, uzunluğu $2^{-|s|}$ olan bir kapalı aralığın üzerine örten olarak gönderir. Bu yüzden sıfır ölçülü kümeleri, $[0, 1]$'in @def:leb-measure-zero anlamında sıfır ölçülü olan alt kümelerine gönderir.

::: proposition prop:cnch-ground-null (Eski gerçek sayılar küçülür)
$c$, $M$ üzerinde bir Cohen gerçek sayısı olsun. $M[c]$'de $2^\omega \cap M$ kümesi sıfır ölçülüdür.
:::

::: proof
$\omega$'yı, birbiri ardına gelen $I_0, I_1, I_2, \dots$ bloklarına, $I_n$'nin $n + 1$ elemanı olacak şekilde kesin. Demek ki $I_0 = \{0\}$, $I_1 = \{1, 2\}$ ve $I_2 = \{3, 4, 5\}$ olur. $M[c]$'de şunları tanımlayalım:
$$ E_n = \{x \in 2^\omega : x \restriction I_n = c \restriction I_n\} , \qquad H_m = \bigcup_{n \ge m} E_n . $$
$k$, $I_n$'den önceki yerlerin sayısı olsun. $E_n$ kümesi, $|s| = k + n + 1$ olan $2^k$ tane $N_s$ kümesinin birleşimidir: $I_n$'den önceki yerler serbesttir ve $I_n$'deki yerler $c$ ile verilir. Ölçülerinin toplamı $2^k \cdot 2^{-(k + n + 1)} = 2^{-(n + 1)}$ eder. Demek ki $H_m$, ölçülerinin toplamı aşağıdaki gibi olan sayılabilir sayıda $N_s$ kümesiyle örtülür:
$$ \sum_{n \ge m} 2^{-(n + 1)} = 2^{-m} . $$
Her $m$ için $2^\omega \cap M \subseteq H_m$ olduğunu gösterelim. O zaman iddia çıkar, çünkü $2^{-m}$ istediğimiz kadar küçüktür.

$x \in 2^\omega \cap M$ olsun. $I_n \subseteq \operatorname{dom}(p)$ ve $p \restriction I_n = x \restriction I_n$ olacak şekilde bir $n \ge m$ bulunan $p$ koşullarının kümesi $M$'dedir. Bu küme yoğundur: bir koşul sonludur, bu yüzden $n \ge m$ olan bir $I_n$ bloğunda hiçbir şeye karar vermez ve orada $x$'i kopyalarız. Demek ki $G_c$ bu kümeyle kesişir ve en az bir $n \ge m$ için $x \in E_n$ olur.
:::

::: example ex:cnch-block ($E_2$ kümesi)
$c$, $1, 0, 1, 1, 0, 0$ ile başlasın. O zaman $c \restriction I_2$, $1, 0, 0$ değerlerini $3, 4, 5$ yerlerinde alır. $E_2$ kümesi, $x(3) = 1$ ve $x(4) = x(5) = 0$ olan $x$'lerden oluşur. $0, 1, 2$ yerleri serbesttir, bu yüzden $E_2$, $8$ tane $N_s$ kümesinin birleşimidir ve bunlarda $|s| = 6$ olur. Ölçü $8 / 64 = 1 / 8$'dir. Önerme şunu söyler: her eski gerçek sayı, sonsuz sayıda blokta $c$ ile aynıdır.
:::

$M$'de CH doğruysa eski gerçek sayılar $\aleph_1$ tane noktadır ve $\aleph_2$ satırla birlikte $M[G]$'nin gerçek sayılarının küçük bir parçasıdır. CH yanlış olduğunda, $\aleph_1$ tane gerçek sayıdan oluşan *her* küme sıfır ölçülü olmak zorunda mıdır? Bölüm 9 böyle sorulara geri döner.

## Büyüme

$f, h: \omega \to \omega$ fonksiyonları için, sonlu sayıda $n$ dışında bütün $n$'ler için $f(n) \le h(n)$ ise $h$, $f$'yi *baskılar* deriz. Bir Cohen gerçek sayısı, hiçbir eski fonksiyonun baskılamadığı bir fonksiyon verir. Ama bütün eski fonksiyonları baskılayan bir fonksiyon vermez.

::: proposition prop:cnch-no-dominating (Sınırsız ama baskılamayan)
$c$, $M$ üzerinde bir Cohen gerçek sayısı olsun.

1. $M[c]$'de, hiçbir $f \in M$ tarafından baskılanmayan bir $d: \omega \to \omega$ fonksiyonu vardır.
2. $M[c]$'de, $M$'deki bütün $f: \omega \to \omega$ fonksiyonlarını baskılayan hiçbir $h: \omega \to \omega$ fonksiyonu yoktur.
:::

::: proof
*Madde 1.* $c$ gerçek sayısında sonsuz sayıda bir vardır, çünkü $c$, en çok $k$ tane bir içeren dizilerin $T$ ince ağacı için hiçbir $[T]$ kümesinde değildir. Demek ki $c$'yi şöyle okuyabiliriz:
$$ c = 0^{d(0)}\, 1\, 0^{d(1)}\, 1\, 0^{d(2)}\, 1 \dots , $$
burada $0^{j}$, $j$ tane sıfırdan oluşan bir bloktur. Bu, $d \in M[c]$ fonksiyonunu tanımlar. $f \in M$ ve $m \in \omega$ olsun. Bir koşulu, $1$ ile biten ve $n \ge m$ tane bir içeren sonlu bir $s$ dizisine genişletiriz. Sonra $f(n) + 1$ tane sıfır ve bir $1$ ekleriz. Yeni koşul $G_c$'de ise $d(n) = f(n) + 1$ olur. Demek ki yoğunluk gereğince $d(n) > f(n)$ olan bir $n \ge m$ vardır. Bu, her $m$ için doğrudur ve $f$, $d$'yi baskılamaz.

*Madde 2.* $G = G_c$ olmak üzere $h = \dot{h}_G$ olsun ve $p \in G$, $\dot{h}$'nin $\check{\omega}$'dan $\check{\omega}$'ya bir fonksiyon olduğunu zorlasın. $M$'de yalnızca sayılabilir sayıda koşul vardır. $(p_i)_{i \in \omega}$, $p$'nin altındaki koşulların $M$'deki bir listesi olsun. $i, n \in \omega$ için $v(i, n)$, bir $q \le p_i$ koşulunun $\dot{h}(\check{n}) = \check{v}$ önermesini zorladığı en küçük $v$ sayısı olsun. @thm:fnam-definability gereğince $v$ fonksiyonu $M$'dedir. Demek ki $M$ şu fonksiyonu içerir:
$$ f(n) = 1 + \max \{v(i, n) : i \le n\} . $$ {#eq:cnch-escape}
$m \in \omega$ olsun ve $D$, en az bir $n \ge m$ için $\dot{h}(\check{n}) < \check{f}(\check{n})$ önermesini zorlayan $q \le p$ koşullarının kümesi olsun. $D$'nin $p$'nin altında yoğun olduğunu gösterelim. $p$'nin altındaki bir koşul, bir $i$ için $p_i$'dir. $n$, $i$ ile $m$'nin büyük olanı olsun. Bir $q \le p_i$ koşulu, $v = v(i, n) < f(n)$ olmak üzere $\dot{h}(\check{n}) = \check{v}$ önermesini zorlar ve $q \in D$ olur. Demek ki $G$, $D$ ile kesişir. Dolayısıyla her $m$ için $h(n) < f(n)$ olan bir $n \ge m$ vardır ve $h$, $f$'yi baskılamaz.
:::

Madde 2'nin ispatı, Cohen zorlamasının sayılabilir olmasını kullanır. $f$ fonksiyonu, $f(n)$'yi seçerken $p_0, \dots, p_n$ koşullarına bakar. Böylece her koşul için, $\dot{h}$'yi $f$'nin altında tutabildiği yerler hemen hemen bütün yerlerdir.

::: pitfall
“$c$ bir Cohen gerçek sayısıdır” ifadesi, $c$ ile bir model arasındaki bir bağıntıdır. Aynı $c$, $M[c]$ üzerinde bir Cohen gerçek sayısı değildir, çünkü $M[c]$'nin bir elemanıdır. $\mathbf{V}$'de, hiçbir yerde yoğun olmayan kapalı kümelerin *hepsinden* kaçınan bir gerçek sayı yoktur, çünkü $\{x\}$ bunlardan biridir.
:::

::: check chk:cnch-cohen-reals
1. Üç dizi kümesi veriliyor. Birincisinde en çok üç tane bir içeren diziler vardır. İkincisinde $0$ ile başlayan diziler ve boş dizi vardır. Üçüncüsünde, sondaki dışında her $1$'den sonra bir $0$ gelen diziler vardır. Bunlardan hangileri ince ağaçtır?
2. $c$, $M$ üzerinde bir Cohen gerçek sayısı olsun. $c'(n) = c(2n)$ ile verilen $c'$, $M$ üzerinde bir Cohen gerçek sayısı mıdır? Peki $c''(2n) = c(n)$ ve $c''(2n + 1) = 0$ ile verilen $c''$?
3. @prop:cnch-ground-null için verilen ispatta $E_5$ kümesinin ölçüsü nedir ve ispat bu küme için kaç tane $N_s$ kümesi kullanır?
4. $h_1, h_2 \in M[c]$, $\omega \to \omega$ fonksiyonları olsun. Öyle bir $f \in M$ olduğunu gösterin ki sonsuz sayıda $n$ için hem $f(n) > h_1(n)$ hem de $f(n) > h_2(n)$ olsun.
:::
