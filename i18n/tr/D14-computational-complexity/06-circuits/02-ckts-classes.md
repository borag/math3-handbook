---
title: Devreler ve tavsiye
source: content/D14-computational-complexity/06-circuits/02-ckts-classes.md
source_hash: "665b2978"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Devreler

::: definition def:ckts-circuit (Boole devresi) {lean="none: Mathlib has no Boolean circuits"}
$n \geq 0$ olsun. Sonlu bir $g_1, \dots, g_s$ *kapı* dizisi ile bir *çıktı* listesinden oluşan $C$'ye $n$ girdili bir **Boole devresi** (Boolean circuit) denir. *Düğümleri* $0$ ve $1$ sabitleri, $x_1, \dots, x_n$ girdileri ve kapılardır. Her $g_i$ kapısının, $16$ tane $\{0, 1\}^2 \to \{0, 1\}$ fonksiyonundan biri olan bir *tipi* ve sabitlerden, girdilerden ya da $j < i$ olan $g_j$ kapılarından oluşan sıralı bir düğüm ikilisi vardır. İki düğüm eşit olabilir. Çıktılar düğümlerdir. Başka bir şey söylenmezse tek bir çıktı vardır.

$x \in \{0, 1\}^n$ için her düğümün bir *değeri* vardır. Bir sabitin değeri kendisidir ve $x_i$ girdisinin değeri $x$'in $i$. harfidir. Bir kapı, tipini iki düğümünün değerlerine uygular. $C(x)$ değeri, çıktının değeridir.

1. Kapılarının $s$ sayısına **devrenin büyüklüğü** (size of a circuit) denir. Bir $f \colon \{0, 1\}^n \to \{0, 1\}$ *fonksiyonunun büyüklüğü*, bütün $x$'ler için $C(x) = f(x)$ olan bir devrenin en küçük büyüklüğüdür.
2. Sabitlerin ve girdilerin derinliği $0$'dır. Düğümlerinin derinlikleri $d$ ve $d'$ olan bir kapının derinliği $1 + \max(d, d')$'dir. Düğümlerin derinliklerinin en büyüğüne **devrenin derinliği** (depth of a circuit) denir.
:::

Sabitler, girdiler ve değerlerin kopyaları bedavadır. Bir değilleme bir kapıdır ve maliyeti $1$'dir, ama sonraki kapı çoğu zaman onu içerebilir: $a \wedge \neg b$ tek bir kapıdır. Bu, @sec:ckts-opening kısmının ölçüsüdür ve bölümün bütün sınırları onu kullanır. Yalnızca $\wedge$, $\vee$ ve $\neg$ kapılarıyla büyüklük en çok $4$ katına çıkar, çünkü örneğin $a \oplus b = (a \vee b) \wedge \neg (a \wedge b)$ olur.

@sec:npcr-short kısmındaki formüller tümceleri sayar. Bir kapı, üç bit için $u = o(a, b)$ olduğunu söyler. Bu, $(a, b)$'nin her değeri için bir tane olmak üzere, üç literalli en çok dört tümcenin bir listesidir. Böylece $s$ kapılı bir devre, en çok $4s + 1$ tümceli bir formül verir. Sabit bir $x$ için bu formül ancak ve ancak $C(x) = 1$ ise sağlanabilir.

*Kodlar.* Bir devre bir kelime olarak yazılır: her kapı için tipi ve iki düğümünün ikili yazılmış numaraları, sonra çıktılar. Bu kelimeleri dolguyla öyle tamamlarız ki sabit $n$ ve $s$ için $n$ girdili, tek çıktılı ve en çok $s$ kapılı bütün devrelerin kodları aynı uzunlukta olur. Bu uzunluk $O((s + 1) \log (n + s + 2))$'dir. Bu uzunlukta olup kod olmayan bir kelime, her zaman $0$ veren devrenin yerini tutsun. Böylece “en çok $s$ kapılı bir devre vardır” ifadesi, aynı uzunluktaki bütün kelimeler üzerinde bir niceleyicidir. Bir makine, $x$'ten ve bir koddan $C(x)$'i polinom zamanda, kapı kapı hesaplar.

## Her uzunluk için bir devre

::: definition def:ckts-p-poly (P/poly sınıfı) {lean="none: Mathlib has no Boolean circuits"}
Bir *devre ailesi*, $C_n$'nin $n$ girdisi olan bir $C_0, C_1, C_2, \dots$ dizisidir. Bütün $n$'ler ve uzunluğu $n$ olan bütün $x$ kelimeleri için $C_n(x) = 1$ ancak ve ancak $x \in A$ ise doğruysa, aile $A \subseteq \{0, 1\}^*$ kümesine *karar verir*. Bütün $n$'ler için $C_n$'nin en çok $n^k + k$ kapısı olacak şekilde bir $k$ varsa ailenin *polinom büyüklüğü* vardır. Polinom büyüklükte bir ailenin karar verdiği bütün kümelerin sınıfına **P/poly sınıfı** (class P/poly) denir ve $\mathrm{P/poly}$ yazılır.
:::

Tanım, $C_n$'nin nasıl bulunacağını sormaz. Ad, bir makinenin yalnızca girdinin uzunluğuna bağlı bir yardım aldığı ikinci bir betimlemeden gelir.

::: theorem thm:ckts-advice (Devreler ve tavsiye) {lean="none: Mathlib has no Boolean circuits"}
$A \subseteq \{0, 1\}^*$ için şunlar denktir.

1. $A \in \mathrm{P/poly}$.
2. Bütün $x$ kelimeleri için $x \in A \iff \langle x, a_{|x|} \rangle \in D$ olacak şekilde bir $D \in \mathrm{P}$ kümesi, bir $q$ polinomu ve $|a_n| \leq q(n)$ olan $a_0, a_1, a_2, \dots$ kelimeleri vardır.
:::

Bu $a_n$ kelimesine $n$ uzunluğu için **tavsiye** (advice) denir. $\mathrm{P}$'nin yerindeki bir $\mathcal{C}$ sınıfı için Koşul 2, $\mathcal{C}/\mathrm{poly}$ sınıfını tanımlar. Teorem, bir makineyi simüle eden devreler ister. Makinenin çalışmasını, hepsi aynı görünen küçük bloklara böleriz.

::: lemma lem:ckts-table (Bir tablonun devresi) {lean="none: Mathlib has no Boolean circuits"}
$M$, F5'teki türden tek şeritli bir makine olsun. Öyle bir $c$ sabiti vardır ki bütün $n \geq 0$ ve $t \geq 1$ için $n$ girdili ve en çok $c \, t^2$ kapılı bir $C_{n,t}$ devresi vardır. Ancak ve ancak $M$, $x$ üzerinde en çok $t$ adımdan sonra kafasının altında bir $1$ ile duruyorsa $C_{n,t}(x) = 1$ olur. Bir makine, $1^n$ ve $1^t$'den $C_{n,t}$'nin bir kodunu $O(\log (n + t))$ alanda hesaplar.
:::

::: proof
@thm:phie-alternation teoreminin ispatındaki gibi, $R(i, j)$, $i$ adımdan sonra $j$ hücresinin sembolü, kafa bu hücredeyse durumla birlikte, olsun. Durmuş bir çalışma olduğu gibi kalır. $1 \leq i \leq t$ ve $|j| \leq t$ için şu sağlanır:
$$ R(i, j) = F \big( R(i - 1, j - 1), R(i - 1, j), R(i - 1, j + 1) \big) $$
Burada $F$, yalnızca $M$'ye bağlı bir fonksiyondur. $t$ adımda kafa $-t, \dots, t$ hücrelerinden çıkmaz, dolayısıyla dışarıdaki elemanların yerine boşluk koyabiliriz.

Her elemanı, sabit bir $w$ ile $w$ bitle kodlayın. $m$ bitlik her fonksiyonun bir devresi vardır: bitleri birbiri ardına sorun ve iki durumu $(v \wedge a) \vee (\neg v \wedge b)$ ile birleştirin. Demek ki öyle bir $b$ sabiti vardır ki $b$ kapılık bir blok $F$'yi hesaplar. Devrenin, $i \geq 1$ olan her $(i, j)$ ikilisi için bir bloğu vardır. $0$ satırında bir eleman $x$'in en çok bir harfine bağlıdır, dolayısıyla bitlerinin her biri $0$, $1$, bir girdi ya da bir girdinin değillemesidir. Sonda, $t$ satırının her elemanı için bir blok, kafanın orada, duran bir durumda, bir $1$ üzerinde olup olmadığını test eder. Sonra $2t$ tane $\vee$ kapısı $2t + 1$ sonucu birleştirir. Bütün bunların $O(t^2)$ kapısı vardır.

Blokları önce $i$'ye, sonra $j$'ye göre sıralayın ve aynı türden bütün bloklara aynı büyüklüğü verin. O zaman bir kapının numarası, $i$, $j$ ve bloktaki yeri cinsinden açık bir ifadedir. Kodu yazan bir makineye yalnızca $i$, $j$ ve yer için sayaçlar gerekir ve makine $O(\log (n + t))$ basamaklı sayılarla hesap yapar.
:::

::: proof (@thm:ckts-advice teoreminin ispatı)
*Devrelerden tavsiyeye.* $C_n$'nin en çok $n^k + k$ kapısı olsun ve $a_n$ onun kodu olsun. $D$, $a$'nın $|x|$ girdili ve $x$'teki değeri $1$ olan bir devrenin kodu olduğu bütün $\langle x, a \rangle$'ların kümesi olsun. Bu küme $\mathrm{P}$ içindedir.

*Tavsiyeden devrelere.* Önce tavsiyeyi dolguyla tamamlayın: $a_n$ yerine $a_n 1 0^{q(n) - |a_n|}$ koyun ve $D$ sondaki bu parçayı göz ardı etsin. Şimdi $a_n$'nin uzunluğu $q(n) + 1$, $\langle x, a_n \rangle$'nin uzunluğu ise yalnızca $n$'ye bağlı olan $m = 2n + q(n) + 3$'tür. Tek şeritli bir makine, bir $k \geq 1$ için, $D$'ye en çok $m^k + k$ adımda karar verir. $t = m^k + k$ ile @lem:ckts-table içindeki $C_{m,t}$'yi alın. $\langle x, a_n \rangle$'nin her harfi ya $x$'in bir harfidir ya da $x$'e bağlı değildir. Bu yüzden $C_{m,t}$'nin her girdisinin yerine bir $x_i$ girdisi ya da bir sabit koyarız. Bunun kapı maliyeti yoktur ve $c \, t^2$ büyüklüğü $n$'nin bir polinomuyla sınırlıdır.
:::

Tavsiye boş olabilir, dolayısıyla $\mathrm{P} \subseteq \mathrm{P/poly}$ olur. Karşıtı güçlü bir anlamda yanlıştır.

::: proposition prop:ckts-tally (Çetele kümeleri) {lean="none: Mathlib has no Boolean circuits"}
Her çetele kümesi $\mathrm{P/poly}$ içindedir. Özel olarak $\mathrm{P/poly}$, hiçbir makinenin karar vermediği kümeler içerir.
:::

::: proof
$U$ bir çetele kümesi olsun. $1^n \in U$ ise $C_n$ bütün girdilerin tümel evetlemesi olsun. $n \geq 1$ için bunun $n - 1$ kapısı vardır, $n = 0$ için ise $1$ sabitidir. $1^n \notin U$ ise $C_n$, $0$ sabiti olsun. Bu aile $U$'ya karar verir.

Şimdi $U$, $m$ numaralı makinenin boş kelime üzerinde durduğu bütün $1^m$'lerin kümesi olsun. Bir makine $U$'ya karar verseydi durma problemini çözerdi (@thm:halt-halting). Çünkü bir makineden ve bir $w$ kelimesinden, birinci makinenin $w$ üzerinde yaptığını boş kelime üzerinde yapan bir makine hesaplanır (@thm:halt-smn).
:::

Demek ki devreler için bir alt sınır, makineler için bir alt sınırdan daha güçlü bir önermedir: her uzunluk için yeni bir fikre karşı da geçerlidir. Sonraki kural, $\mathrm{NP}$'nin bütünü yerine $\mathrm{SAT}$'tan söz etmemizi sağlar.

::: proposition prop:ckts-closure (İndirgemeler) {lean="none: Mathlib has no Boolean circuits"}
$A \leq_p B$ ve $B \in \mathrm{P/poly}$ ise $A \in \mathrm{P/poly}$ olur. Demek ki ancak ve ancak $\mathrm{SAT} \in \mathrm{P/poly}$ ise $\mathrm{NP} \subseteq \mathrm{P/poly}$ olur.
:::

::: proof
Bir makine, $f$ indirgemesini uzunluğu $n$ olan kelimelerde, $r$ bir polinom olmak üzere, en çok $r(n)$ adımda hesaplasın. O zaman $|f(x)| \leq r(|x|)$ olur. $B$'nin @thm:ckts-advice içindeki gibi $b_0, b_1, \dots$ tavsiyesi olsun. $A$ ve $n$ uzunluğu için tavsiye, $b_0, b_1, \dots, b_{r(n)}$ listesidir. Uzunluğu $n$'ye göre polinomdur. Bir makine $f(x)$'i hesaplar, listeden $b_{|f(x)|}$ kelimesini alır ve $B$ için olan makineyi kullanır. İkinci iddia buradan çıkar, çünkü $\mathrm{SAT}$ NP-tamdır.
:::

::: check chk:ckts-classes
1. @thm:ckts-advice içindeki tavsiye neden $x$'e değil $|x|$'e bağlıdır? $x$'e bağlı olabilseydi hangi kümeleri elde ederdik?
2. Sıfırlarının sayısı birlerinin sayısına eşit olan kelimelerin kümesi için $0$, $1$ ve $2$ uzunluklarında bir devre ailesi verin.
3. @lem:ckts-table içindeki $c \, t^2$ sınırı $n$'yi içermez. $n > t + 1$ ise $x$'in harflerine ne olur?
:::
