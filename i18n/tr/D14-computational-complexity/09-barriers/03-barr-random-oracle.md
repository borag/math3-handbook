---
title: Rastgele bir kâhin
source: content/D14-computational-complexity/09-barriers/03-barr-random-oracle.md
source_hash: "9aba7900"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kâhin $\mathrm{P}$ ile $\mathrm{NP}$'yi eşit yapar, bir başkası onları ayrı tutar. Kimsenin tasarlamadığı bir kâhin ne yapar? Bu kısımda her kelime için hilesiz bir para atarız.

::: definition def:barr-random-oracle (Rastgele kâhin) {lean="none: Mathlib has no classes defined by time"}
Her kelimenin, öbür bütün kelimelerden bağımsız olarak, $\frac12$ olasılıkla $A$ içinde olduğu rastgele bir $A \subseteq \{0, 1\}^*$ kümesine [[random-oracle-set|**rastgele kâhin**]] (random oracle) denir.
:::

Burada rastgele bir kâhin, karmaşıklık sınıflarını karşılaştırmak için bir araçtır. Kriptografinin rastgele kâhin modeli başka bir şeydir: orada bir protokolün bütün tarafları rastgele bir fonksiyonu paylaşır.

## Tahmin etmesi kolay bir küme

$n \geq 1$ olan $x \in \{0, 1\}^n$ için $W_x = \{ x \, 1^j \, 0^{n-j} : 1 \leq j \leq n \}$ olsun. Bunlar uzunluğu $2n$ olan $n$ kelimedir. $W_x \subseteq A$ ise $x$'e $A$ içinde bir *tanık* deyin ve şu tanımı yapın:
$$ L_A = \{ 1^n : n \geq 1, \text{ en az bir } x \in \{0, 1\}^n \text{ bir tanıktır, şu kâhinde: } A \} . $$
Nondeterministik bir makine $x$'i tahmin eder ve $n$ soru sorar. Demek ki her $A$ için $L_A \in \mathrm{NP}^A$ olur.

Bir $x$ kelimesi $2^{-n}$ olasılıkla bir tanıktır ve $2^n$ tane $x$ kelimesi vardır (@fig:barr-random). $W_x$ kümeleri ayrıktır, dolayısıyla bu olaylar bağımsızdır.

::: figure fig:barr-random {fig=d14-barr-random width=0.6}
$1^3 \in L_A$ olup olmadığını belirleyen, uzunluğu $6$ olan kelimeler üzerinde rastgele bir kâhin. $x$ satırı ve $j$ sütunu $x \, 1^j \, 0^{3-j}$ kelimesine aittir. Dolu bir hücre $A$ içindedir. Burada yalnızca $x = 100$ satırı bütünüyle doludur, dolayısıyla tek tanık $100$'dür.
:::

::: example ex:barr-no-witness (1024 kelime arasında tanık yok)
$n = 10$ için $1024$ tane $x$ kelimesi vardır ve her biri $\frac{1}{1024}$ olasılıkla bir tanıktır. Demek ki tanıkların ortalama sayısı $1$'dir. Hiç tanık olmaması olasılığı şudur:
$$ \left( 1 - 2^{-10} \right)^{1024} = 0.36770 \ldots , $$
bu değer, büyük $n$'ler için limit olan $\frac1e = 0.36788 \ldots$ sayısına yakındır. Demek ki $1^n$ için her iki cevap da sık görülür ve sabit bir cevap sık sık yanlıştır.
:::

$Z_n$, uzunluğu $n$ olan hiçbir tanık olmaması olayı olsun. Olasılığı, $N = 2^n$ ile, $(1 - \frac1N)^N$'dir. Bu, $N + 1$ tane $1 - \frac1N, \dots, 1 - \frac1N, 1$ sayısı için aritmetik ve geometrik ortalama arasındaki eşitsizlik gereğince $N$ ile birlikte büyür. Demek ki bütün $n \geq 1$ için $\Pr[Z_n] \geq \frac14$ olur.

İspatların fikri bir tanık gizlemektir. Uzunluğu $n$ olan tanığı bulunmayan bir kâhin alın, $x$'i rastgele seçin ve $W_x$'in tamamını $A$'ya koyun. Hızlı bir makine bunu fark etmez. Ama yeni kâhinin seyrek görülen bir kâhin olmadığını göstermemiz gerekir.

::: lemma lem:barr-plant (Bir tanığı gizlemek) {lean="none: a count of finite sets; Mathlib has no oracle machines"}
$n \geq 1$ olsun ve $|x| = n$ olmak üzere $\bigcup_x W_x$ dışındaki bütün kelimelerin $A$ içinde olup olmadığı sabitlenmiş olsun. $x$, $\{0, 1\}^n$ içinde düzgün dağılsın ve $A$'dan bağımsız olsun. Kâhinlerden oluşan her $F$ kümesi için şu geçerlidir:
$$ \Pr[ A \in Z_n \text{ ve } A \cup W_x \in F ] \leq \Pr[A \in F] . $$
:::

::: proof
Sabitlenmemiş $n 2^n$ kelime vardır, dolayısıyla her $A$ kâhininin olasılığı $q = 2^{- n 2^n}$'dir. Bir $(A, x)$ ikilisinin olasılığı $2^{-n} q$'dur. $B$ bir kâhin olsun ve $A \in Z_n$ ile $A \cup W_x = B$ koşullarını sağlayan ikilileri sayın. $B$ içinde uzunluğu $n$ olan tek tanık $x$'tir, dolayısıyla $B$, $x$'i belirler. $A$ kümesi $W_x$ dışında $B$'ye eşittir ve $W_x$'in bir öz alt kümesini içerir. Demek ki en çok $2^n - 1$ ikili vardır ve $B$, $q = \Pr[A = B]$'den küçük olasılıkla ortaya çıkar. Bütün $B \in F$ üzerinden toplam, iddiayı verir.
:::

## P ve NP

::: theorem thm:barr-random-oracle (Bennett ve Gill) {lean="none: Mathlib has no classes defined by time"}
Rastgele bir $A$ kâhini için $1$ olasılıkla $\mathrm{P}^A \neq \mathrm{NP}^A$ olur.
:::

::: proof
Her makinenin $L_A$'ya $0$ olasılıkla karar verdiğini gösteririz. @sec:phie-two-oracles kısmındaki gibi, her $A$ için $\mathrm{P}^A$'nın bütün kümelerine karar veren, saatli deterministik kâhinli makinelerin ortak bir $P_1, P_2, \dots$ listesi vardır. $\mathrm{P}^A = \mathrm{NP}^A$ ise $A$ kâhinli bir $P_i$, $L_A$'ya karar verir. Olasılığı $0$ olan olayların sayılabilir bir birleşiminin olasılığı $0$'dır, dolayısıyla bu yeterlidir.

*Bir uzunluk.* $P$, listenin polinom zaman sınırı $p$ olan bir makinesi olsun ve $2 \, p(n) \leq 2^n$ olsun. $|x| = n$ olmak üzere $\bigcup_x W_x$ dışındaki bütün kelimeler için cevapları sabitleyin. İki olay ele alın:

- $E$: uzunluğu $n$ olan hiçbir tanık yoktur ve $P$, $1^n$'yi kabul eder;
- $E'$: uzunluğu $n$ olan bir tanık vardır ve $P$, $1^n$'yi reddeder.

Her iki durumda da $P$, $1^n$ üzerinde yanılır. $A \in Z_n$ olsun ve $P$, $1^n$'yi reddetsin. Çalışma en çok $p(n)$ kelime sorar ve her kelime en çok bir $W_x$ kümesindedir. Demek ki rastgele bir $x$ için, $W_x$'in hiçbir kelimesinin sorulmaması olasılığı en az $1 - p(n) 2^{-n} \geq \frac12$'dir. Böyle bir $x$ için $A \cup W_x$ kâhiniyle çalışma aynıdır ve reddeder. Ama $x$, $A \cup W_x$ içinde bir tanıktır, dolayısıyla $A \cup W_x \in E'$ olur. @lem:barr-plant gereğince
$$ \tfrac12 \Pr[Z_n \text{ ve } P \text{ şunu reddeder: } 1^n] \leq \Pr[E'] . $$
Demek ki $\frac14 \leq \Pr[Z_n] \leq \Pr[E] + 2 \Pr[E']$ olur ve $P$, $1^n$ üzerinde $\Pr[E] + \Pr[E'] \geq \frac18$ olasılıkla yanılır.

*Birçok uzunluk.* Bütün $r$'ler için $2 \, p(n_r) \leq 2^{n_r}$ ve bütün $s < r$ için $2 n_r > p(n_s)$ olacak şekilde $n_1 < n_2 < \dots$ seçin. $C_r$, $P$'nin $1^{n_r}$ üzerinde doğru cevap vermesi olayı olsun. $s < r$ için $C_s$ olayı yalnızca uzunluğu en çok $\max(p(n_s), 2 n_s) < 2 n_r$ olan kelimelere bağlıdır. $n = n_r$ ile tek uzunluk için yapılan adımda bu kelimeler sabitlenmişti, hem de keyfî bir biçimde. Demek ki sınır $C_1 \cap \dots \cap C_{r-1}$ koşulu altında da geçerlidir: $C_r$'nin koşullu olasılığı en çok $\frac78$'dir. Çarpım, her $r$ için $\Pr[C_1 \cap \dots \cap C_r] \leq (\frac78)^r$ olduğunu gösterir. Demek ki $P$ bütün girdiler üzerinde $0$ olasılıkla doğru cevap verir.
:::

Buradaki bütün olayların bir olasılığı vardır: bir girdi üzerindeki bir çalışma sonlu sayıda kelimeye bağlıdır ve $\mathrm{P}^A = \mathrm{NP}^A$ olayı böyle olaylardan sayılabilir birleşimler ve kesişimlerle kurulur.

## NP ve coNP

::: theorem thm:barr-np-conp (Rastgele bir kâhin için NP ve coNP) {lean="none: Mathlib has no classes defined by time"}
Rastgele bir $A$ kâhini için $1$ olasılıkla $\mathrm{NP}^A \neq \mathrm{coNP}^A$ olur.
:::

::: proof
$L_A$'nın tümleyeni $\mathrm{coNP}^A$ içindedir. Polinom zaman sınırı $p$ olan nondeterministik bir $N$ kâhinli makinesinin bu tümleyene $0$ olasılıkla karar verdiğini gösteririz. Saatli böyle makineler sayılabilir çokluktadır. Demek ki bu yeterlidir.

Yalnızca bir uzunluk için yapılan adım değişir. Şimdi $N$, $1^n$'yi ancak ve ancak uzunluğu $n$ olan hiçbir tanık yok ise kabul etmelidir. $E$, $A \in Z_n$ olması ve $N$'nin $1^n$'yi reddetmesi olayı, $E'$ de bir tanık olması ve $N$'nin $1^n$'yi kabul etmesi olayı olsun. Her iki durumda da $N$ yanılır.

$A \in Z_n$ olsun ve $N$, $1^n$'yi kabul etsin. Bütün yollar birlikte üstel sayıda kelime sorabilir. Ama kabul eden bir yol yeterlidir ve seçimlerin sırasına göre birincisini alırız. Bu yol en çok $p(n)$ kelime sorar. Demek ki rastgele bir $x$ için $W_x$'in hiçbir kelimesini en az $\frac12$ olasılıkla sormaz. O zaman bu yol $A \cup W_x$ kâhini için de kabul eden bir yoldur ve $A \cup W_x \in E'$ olur. @lem:barr-plant, $\frac12 \Pr[Z_n \text{ ve } N \text{ şunu kabul eder: } 1^n] \leq \Pr[E']$ verir ve gerisi önceki gibidir.
:::

Bu ispat, bir tanık *varsa* kabul etmesi gereken bir makine için işlemez; işlememesi de gerekir, çünkü $L_A \in \mathrm{NP}^A$ olur. Reddeden bir yol cevabı belirlemez.

C. H. Bennett ve J. Gill, $1$ olasılıkla $\mathrm{P}^A = \mathrm{BPP}^A$ olduğunu da ispatladı [@bennettgill1981].

::: pitfall pit:barr-random-oracle (Rastgele bir kâhin bir ispat değildir)
Rastgele bir kâhin için $1$ olasılıkla doğru olan bir önerme kâhinsiz yanlış olabilir. “$\mathrm{PSPACE}$'in en az bir kümesi $\mathrm{TQBF}$'ye indirgenemez” önermesini alın. Kâhinsiz bu yanlıştır (@thm:spcx-tqbf). Rastgele bir kâhin için $1$ olasılıkla doğrudur. $A$ kümesi $\mathrm{PSPACE}^A$ içindedir. $\mathrm{TQBF}$'ye indirgenebilen kümeler yalnızca sayılabilir çokluktadır ve $A$ bunlardan birine $0$ olasılıkla eşittir.
:::

::: check chk:barr-random-oracle
1. $Z_1$'in ve $Z_2$'nin olasılığını hesaplayın.
2. @lem:barr-plant içinde $A$'nın neden hiç tanığı olmamalıdır? $A$'nın zaten beş tanığı varsa ne ters gidebilir?
3. @thm:barr-random-oracle ispatında neden bir uzunluk yeterli değildir?
:::
