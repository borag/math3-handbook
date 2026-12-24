---
title: Az sayıda kesişim büyüklüğü
source: content/D7-extremal-combinatorics/08-linear-algebra-method/05-ldim-intersections.md
source_hash: "aee1536f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek ispatla iki teorem

@thm:ldim-fisher içinde iki kümenin kesişimlerinin tek bir büyüklüğü vardır. Şimdi $s$ büyüklüğe izin veriyoruz ve bütün üyelerin büyüklüğü aynı $k$ sayısıdır. Bölüm 6'daki @thm:sset-ekr bu türdendir: orada 0 büyüklüğü yasaktır ve bütün $1, \dots, k - 1$ büyüklüklerine izin verilir. Başka hiçbir şey bilmiyorsak, $s$ sayısı aile hakkında ne söyler?

::: theorem thm:ldim-ray-chaudhuri-wilson (Ray-Chaudhuri-Wilson)
$0 \le k \le n$ olsun, $L \subseteq \{0, 1, \dots, k - 1\}$ kümesi $s$ tam sayıdan oluşan bir küme olsun ve $\mathcal{F}$, $[n]$'nin $k$ elemanlı alt kümelerinden oluşan ve $\mathcal{F}$ içindeki bütün $A \ne B$ için $\lvert A \cap B \rvert \in L$ koşulunu sağlayan bir aile olsun. O zaman $\lvert \mathcal{F} \rvert \le \binom{n}{s}$ olur.
:::

Bu teoreme **Ray-Chaudhuri-Wilson teoremi** (Ray-Chaudhuri-Wilson theorem) denir [@raychaudhuri1975]. $L = \{0, \dots, k - 1\}$ için $s = k$ olur ve bütün $k$-kümelerin ailesi sınıra ulaşır. Sonraki teorem, tam sayıların yerine onların bir asal modülüne göre sınıflarını koyar. Bu teoreme **Frankl-Wilson teoremi** (Frankl-Wilson theorem) denir [@franklwilson1981].

::: theorem thm:ldim-frankl-wilson (Frankl-Wilson)
$p$ bir asal olsun, $0 \le k \le n$ olsun ve $L$, $p$ modülüne göre $s$ kalan sınıfından oluşan, $s \le k$ koşulunu sağlayan ve $k$'nin sınıfını içermeyen bir küme olsun. $\mathcal{F}$, $[n]$'nin $k$ elemanlı alt kümelerinden oluşan ve $\mathcal{F}$ içindeki bütün $A \ne B$ için $\lvert A \cap B \rvert$ sayısının sınıfı $L$'de olan bir aile olsun. O zaman $\lvert \mathcal{F} \rvert \le \binom{n}{s}$ olur.
:::

İkinci teoremde $s \le p - 1$ küçük olsa da izin verilen büyüklüklerin sayısı büyük olabilir. $p = 3$ ve $k = 8$ için $0, 1, 3, 4, 6, 7$ büyüklüklerine izin verilir ve sınır $\binom{n}{2}$'dir.

Her iki teoremin aracı, kapsamaları sayan bir matristir. $\mathcal{F}$, $[n]$'nin $k$ elemanlı alt kümelerinden oluşan bir aile olsun. $0 \le i \le k$ için $N_i$ *kapsama matrisinin* her $I \in \binom{[n]}{i}$ için bir satırı ve her $A \in \mathcal{F}$ için bir sütunu vardır. Eleman, $I \subseteq A$ ise 1, değilse 0'dır. Buna göre $N_0$ birlerden oluşan bir satırdır ve $N_1$'in sütunları üyelerin geliş vektörleridir. Bütün elemanlar tam sayıdır ve bütün rankları $\mathbb{Q}$ cismi üzerinde alırız.

::: lemma lem:ldim-inclusion (Kapsama matrisleri üzerine iki olgu)
$\mathcal{F}$, $[n]$'nin $k$ elemanlı alt kümelerinden oluşan bir aile olsun.

1. $0 \le i \le k$ için $N_i^{\mathsf T} N_i$ matrisinin $(A, B)$ konumundaki elemanı $\binom{\lvert A \cap B \rvert}{i}$'dir.
2. $0 \le i \le s \le k$ için $N_i$'nin her satırı, $\mathbb{Q}$ üzerinde, $N_s$'nin satırlarının bir doğrusal bileşimidir.
:::

::: proof
Madde 1'de $(A, B)$ konumundaki eleman, $I \subseteq A$ ve $I \subseteq B$ koşullarını sağlayan $i$ elemanlı $I$ kümelerinin sayısıdır. Bunlar $A \cap B$'nin $i$ elemanlı alt kümeleridir.

Madde 2 için $i$ elemanlı bir $I$ kümesini sabit tutalım ve $N_s$'nin, $s$ elemanlı $S \supseteq I$ kümelerine ait satırlarını toplayalım. Toplamın $A$ konumundaki elemanı, $I \subseteq S \subseteq A$ koşulunu sağlayan $s$ elemanlı $S$ kümelerinin sayısıdır. $I \not\subseteq A$ ise bu sayı 0'dır. $I \subseteq A$ ise bu sayı, $S$'nin öbür $s - i$ elemanını $A \setminus I$ içinden seçme yollarının sayısıdır ve bu $\binom{k-i}{s-i}$'dir. Demek ki toplam, $N_i$'nin $I$ satırının $\binom{k-i}{s-i}$ katıdır. $i \le s \le k$ olduğundan bu sayı en az 1'dir ve $\mathbb{Q}$ içinde ona bölebiliriz.
:::

::: proof {of=thm:ldim-ray-chaudhuri-wilson}
$f(x) = \prod_{l \in L} (x - l)$ olsun. Bu, katsayıları tam sayı olan, $s$ dereceli bir polinomdur. Onu binom katsayılarının bir bileşimi olarak şöyle yazarız:

$$ f(x) = \sum_{i=0}^{s} a_i \binom{x}{i} \quad \text{tam sayılar: } a_0, \dots, a_s . $$ {#eq:ldim-binomial-basis}

Bunun mümkün olduğu, çarpanların sayısı üzerinden tümevarımla görülür. Boş çarpım $\binom{x}{0}$'dır ve $(x - l) \binom{x}{i} = (i + 1) \binom{x}{i+1} + (i - l) \binom{x}{i}$ olur.

$M = \sum_{i=0}^{s} a_i N_i^{\mathsf T} N_i$ matrisini tanımlayalım. Bu, $\mathcal{F}$'nin her üyesi için bir satırı ve bir sütunu olan, elemanları tam sayı olan bir kare matristir. @lem:ldim-inclusion ve @eq:ldim-binomial-basis gereğince $(A, B)$ konumundaki elemanı $f(\lvert A \cap B \rvert)$'dir. $A \ne B$ için bu 0'dır, çünkü $\lvert A \cap B \rvert \in L$ olur. $A = B$ için $f(k)$'dir ve bu 0 değildir, çünkü $k \notin L$ olur. Demek ki $M$, birim matrisin sıfırdan farklı bir katıdır ve rankı $\lvert \mathcal{F} \rvert$'dir.

$M$'nin her satırı $N_0, \dots, N_s$ matrislerinin satırlarının bir bileşimidir. Burada $s \le k$ olur, çünkü $L$'nin $\{0, \dots, k - 1\}$ içinde $s$ elemanı vardır. @lem:ldim-inclusion gereğince bütün bu satırlar $N_s$'nin $\mathbb{Q}$ üzerindeki satır uzayındadır. Demek ki $\lvert \mathcal{F} \rvert = \operatorname{rank} M \le \operatorname{rank} N_s \le \binom{n}{s}$ olur.
:::

::: proof {of=thm:ldim-frankl-wilson}
$L$'deki her sınıf için $l \in \{0, \dots, p - 1\}$ temsilcisini seçelim ve $f$'yi, $a_i$ tam sayılarını ve elemanları tam sayı olan $M$ matrisini son ispattaki gibi tanımlayalım. $M$'nin $(A, B)$ konumundaki elemanı yine $f(\lvert A \cap B \rvert)$'dir. $A \ne B$ için bir çarpan $p$'ye bölünür, bu yüzden eleman $p$'ye bölünür. $A = B$ için eleman $f(k) = \prod_l (k - l)$'dir. Hiçbir çarpan $p$'ye bölünmez ve $p$ asaldır, bu yüzden $f(k)$ sayısı $p$'ye bölünmez.

Demek ki $p$ modülüne göre $M$ matrisi birim matrisin sıfırdan farklı bir katıdır ve $\det M$ sayısı $p$'ye bölünmez. O zaman bir tam sayı olarak $\det M \ne 0$ olur ve $M$'nin rankı $\mathbb{Q}$ üzerinde $\lvert \mathcal{F} \rvert$'dir. Son adım öncekiyle aynıdır, çünkü $s \le k$ verilmiştir: $M$'nin $\mathbb{Q}$ üzerindeki satır uzayı $N_s$'nin satır uzayının içindedir, bu yüzden $\lvert \mathcal{F} \rvert \le \binom{n}{s}$ olur.
:::

İkinci ispat iki cisim kullanır. $p$ asalı, determinantın 0 olmadığını gösterir. Rank ise $\binom{k-i}{s-i}$ sayısına bölebildiğimiz $\mathbb{Q}$ üzerinde alınır. Bu sayı $p$'ye bölünebilir, bu yüzden ikinci adım $\mathbb{F}_p$ üzerinde başarısız olabilir.

::: pitfall pit:ldim-rank-mod-p (Rankı $p$ modülüne göre almayın)
$\mathcal{F}$, $[5]$ içindeki 10 üçlünün tamamı olsun. $N_2$ matrisinin 10 satırı ve 10 sütunu vardır. $\mathbb{Q}$ üzerinde rankı 10'dur, ama $\mathbb{F}_2$ üzerinde rankı yalnızca 6'dır. $s \le k$ koşulu da gereklidir. $k = 1$, $p = 5$ ve $L = \{0, 2\}$ için $[2]$ içindeki $\{1\}$ ve $\{2\}$ kümelerinin ikisine de izin verilir. $s = 2$ ve $\binom{2}{2} = 1$ olur, bu yüzden sınır yanlış olurdu.
:::

@fig:ldim-intersections, aynı üçlüler ailesi için ispattaki matrisleri gösterir.

::: figure fig:ldim-intersections {fig=d7-ldim-intersections width=1}
$L = \{1, 2\}$ ile $[5]$ içindeki 10 üçlünün tamamından oluşan aile. Solda: $N_2$ kapsama matrisi. Satırları 10 ikili, sütunları 10 üçlüdür ve dolu bir hücre 1'dir. Ortada: $N_2^{\mathsf T} N_2$; elemanları köşegende 3, 2 ortak elemanı olan iki üçlü için 1 ve 1 ortak eleman için 0'dır. Sağda: $M = 2 N_2^{\mathsf T} N_2 - 2 N_1^{\mathsf T} N_1 + 2 N_0^{\mathsf T} N_0$ bileşimi birim matrisin iki katıdır, bu yüzden determinantı $2^{10} \ne 0$ olur.
:::

::: example ex:ldim-triples ($[5]$ içindeki bütün üçlüler)
$[5]$ içindeki iki farklı üçlünün 1 ya da 2 ortak elemanı vardır, bu yüzden $L = \{1, 2\}$ ve $s = 2$ olur. Sınır $\binom{5}{2} = 10$'dur ve bu sınıra ulaşılır. Burada $f(x) = (x - 1)(x - 2) = 2 \binom{x}{2} - 2 \binom{x}{1} + 2 \binom{x}{0}$ olur. $x = 3$ için değer $6 - 6 + 2 = 2$, $x = 2$ için $2 - 4 + 2 = 0$ ve $x = 1$ için $0 - 2 + 2 = 0$ olur. Bunlar @fig:ldim-intersections içindeki resmin sağ kısmındaki sayılardır.
:::

## Sınırlar ne söyler

Büyük $n$ için @thm:ldim-ray-chaudhuri-wilson ile verilen sınırın mertebesi $n^s$'dir ve bu sınır $k$'ye bağlı değildir. Basit bir aile, bu mertebenin doğru olabileceğini gösterir. $L = \{0, 1\}$ ve $k = 3$ için, en çok bir ortak noktası olan üçlülerin her biri 3 ikili kullanır ve hiçbir ikili iki kez kullanılmaz. Demek ki bunlardan en çok $\frac13 \binom{n}{2}$ tane vardır ve bu büyüklükte üçlü sistemleri sonsuz sayıda $n$ için vardır. $\binom{n}{2}$ sınırının mertebesi doğrudur, sabiti ise olması gerekenin 3 katıdır. Başka $L$ kümeleri için doğru mertebe $n^s$'den küçük olabilir.

Eşitliğin özel bir durumunda $n = 23$ ve $k = 7$'dir. $[23]$ içinde, herhangi ikisinin 1 ya da 3 ortak elemanı olan, 7 elemanlı 253 küme vardır ve $253 = \binom{23}{2}$ olur. Bu, parametreleri $(4, 7, 23)$ olan Steiner sistemidir. Bunu ispatsız ifade ediyoruz [@witt1938; @raychaudhuri1975].

Sınırlar Bölüm 6 ile karşılaştırıldığında nasıldır? $n \ge 2k$ için @thm:sset-ekr, $L = \{1, \dots, k - 1\}$ olan aileler için $\binom{n-1}{k-1}$ verir. Bu kısmın teoremi $\binom{n}{k-1}$ verir ve bu, öncekinin $\frac{n}{n-k+1}$ katıdır. Demek ki büyüklüklerin tam aralığı için eski teorem daha iyidir. Yeni sınırların gücü, her $L$ kümesini kabul etmeleri ve bir asalın birçok büyüklüğü az sayıda sınıfa koyabilmesidir.

Üyelerin büyüklükleri farklı da olabilir. O zaman sınır $\sum_{i \le s} \binom{n}{i}$ olur ve @exr:ldim-nonuniform bunu matrisler yerine polinomlarla ispatlar. Asal olmayan bir modül için, hiçbir çarpan modüle bölünmediği hâlde $\prod_l (k - l)$ çarpımı modüle bölünebilir. İspat bu noktada bozulur ve sınır da yanlıştır: @exr:ldim-mod-six alıştırmasına bakın.

::: check chk:ldim-intersections
1. @thm:ldim-ray-chaudhuri-wilson ve @thm:ldim-fisher, $[n]$ içindeki, herhangi ikisinin tam 2 ortak elemanı olan 4 elemanlı kümeler hakkında ne söyler?
2. $p = 2$ ve $k$ tek olsun. $L = \{0\}$ kesişimler için hangi kuralı verir ve sınır nedir?
3. $L = \{0, 2\}$ için $f(x) = x(x - 2)$ polinomunu @eq:ldim-binomial-basis biçiminde yazın.
:::
