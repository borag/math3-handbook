---
title: Sıfır kümeleri ve tamlama
source: content/N6-measure/02-sigma-algebras/04-salg-complete.md
source_hash: "94f44f08"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sıfır ölçülü kümeler integralleri değiştirmez ve bu kitabın birçok teoremi “sıfır ölçülü bir küme dışında” geçerlidir. Bu kısım, böyle kümeleri herhangi bir ölçü için tanımlar ve zararsız görünen bir soru sorar: sıfır ölçülü bir kümenin her alt kümesi ölçülebilir midir? Cevap hayır olabilir ve bir ölçünün tamlaması bunu düzeltir.

## Sıfır kümeleri

N3, bir gerçek sayı kümesi toplam uzunluğu istediğimiz kadar küçük olan aralıkların birleşimlerinde yer alıyorsa ona [[measure-zero|sıfır ölçülü küme]] demişti (@def:leb-measure-zero). Genel bir ölçü için ölçünün kendisini kullanırız.

::: definition def:salg-null-set (Bir ölçünün sıfır kümesi)
$(X, \mathcal{A}, \mu)$ bir ölçü uzayı olsun. $\mu(Z) = 0$ olan bir $Z \in \mathcal{A}$ kümesine $\mu$ için **ölçünün sıfır kümesi** (null set of the measure) ya da bir $\mu$-sıfır kümesi denir. $X$ noktalarının bir özelliği, geçerli olmadığı noktalar kümesi bir $\mu$-sıfır kümesinin içinde yer alıyorsa $\mu$-hemen her yerde geçerlidir ve $\mu$-h.h.y. diye yazılır.
:::

Lebesgue ölçüsünde bu, N3'teki [[almost-everywhere|hemen her yerde]] kavramıdır (@def:leb-almost-everywhere). @prop:salg-subadditive önermesinin 3. maddesine göre sıfır kümelerinin sayılabilir bir birleşimi bir sıfır kümesidir. Bu yüzden her biri h.h.y. geçerli olan sayılabilir çoklukta özellik birlikte h.h.y. geçerlidir. $\delta_a$ Dirac ölçüsünde bir küme ancak ve ancak $a$'yı içermiyorsa sıfır kümesidir ve bir özellik ancak ve ancak $a$ noktasında geçerliyse $\delta_a$-h.h.y. geçerlidir. Sayma ölçüsünde yalnızca boş küme sıfır kümesidir.

Tanım “bir sıfır kümesinin içinde yer alır” der, çünkü bir özelliğin geçerli olmadığı küme ölçülebilir olmak zorunda değildir. Sonraki örnek bunu üç nokta üzerinde gösterir.

## Tam ölçüler

::: definition def:salg-complete (Tam ölçü)
Her $\mu$-sıfır kümesinin her alt kümesi $\mathcal{A}$ içinde yer alıyorsa $(X, \mathcal{A}, \mu)$ ölçü uzayına ve $\mu$ ölçüsüne **tam ölçü** (complete measure) denir.
:::

O zaman bir $Z$ sıfır kümesinin bir $N$ alt kümesinin de ölçüsü $0$'dır, çünkü $\mu(N) \le \mu(Z) = 0$. Bir kuvvet kümesi üzerindeki her ölçü tamdır, çünkü her küme ölçülebilirdir.

::: example ex:salg-not-complete (Tam olmayan bir ölçü)
$X = \{1, 2, 3\}$ olsun. σ-cebir $\mathcal{A} = \{\emptyset, \{1\}, \{2, 3\}, X\}$ olsun, yani $\{1\}$ ve $\{2, 3\}$ hücrelerinin birleşimleri, ve $\mu = \delta_1$ olsun. $\{2, 3\}$ kümesi sıfır kümesidir ama alt kümesi $\{2\}$, $\mathcal{A}$ içinde değildir. Yani $\mu$ tam değildir. $f(1) = f(2) = 0$ ve $f(3) = 1$ olan $f$ fonksiyonu hemen her yerde $0$'dır ve yine de $\{f = 0\} = \{1, 2\}$ kümesi ölçülebilir değildir.
:::

Sorun budur. Bölüm 4'te bir fonksiyonun $\{f > t\}$ kümeleri ölçülebilirse fonksiyon ölçülebilirdir. $f$ ölçülebilirse ve $g = f$ hemen her yerde ise $g$'nin de ölçülebilir olmasını isteriz. Bu, tam bir ölçü için geçerlidir ve yukarıdaki $\mu$ için geçerli değildir.

## Tamlama

Çare, bir sıfır kümesinin her alt kümesini ve ölçülebilir bir kümeden böyle bir alt küme kadar farklı olan her kümeyi eklemektir, @fig:salg-completion içindeki gibi.

::: figure fig:salg-completion {fig=n6-salg-completion width=0.7}
Ölçülebilir bir $A$ kümesi ve ince bir eğri olarak çizilmiş bir $Z$ sıfır kümesi. Eğrinin işaretli $N$ parçası ölçülebilir olmak zorunda değildir. Tamlama $A \cup N$ kümesini ekler ve ona $\mu(A)$ ölçüsünü verir.
:::

::: theorem thm:salg-completion (Bir ölçünün tamlaması)
$(X, \mathcal{A}, \mu)$ bir ölçü uzayı olsun. $\overline{\mathcal{A}}$, $A \in \mathcal{A}$ ve bir $\mu$-sıfır kümesi $Z$ için $N \subseteq Z$ olan $A \cup N$ kümelerinin ailesi olsun. O zaman şunlar geçerlidir:

1. $\overline{\mathcal{A}}$, $\mathcal{A}$'yı içeren bir σ-cebirdir;
2. $\bar\mu(A \cup N) = \mu(A)$, $\overline{\mathcal{A}}$ üzerinde bir fonksiyon tanımlar, yani değer $A$ ve $N$ seçimine bağlı değildir;
3. $\bar\mu$, $\overline{\mathcal{A}}$ üzerinde bir tam ölçüdür ve $\mathcal{A}$ üzerinde $\mu$'ye eşittir;
4. $\nu$, $\mathcal{A}$'yı içeren bir $\mathcal{B}$ σ-cebiri üzerinde bir tam ölçü ise ve $\mathcal{A}$ üzerinde $\mu$'ye eşitse, $\overline{\mathcal{A}} \subseteq \mathcal{B}$ olur ve $\overline{\mathcal{A}}$ üzerinde $\nu = \bar\mu$ olur.
:::

::: proof
1. Her $A \in \mathcal{A}$ kümesi $A \cup \emptyset$ olduğundan $\mathcal{A} \subseteq \overline{\mathcal{A}}$ ve $X \in \overline{\mathcal{A}}$. $N \subseteq Z$ olmak üzere $E = A \cup N$ olsun. O zaman
$$ E^c = A^c \cap N^c = (A^c \cap Z^c) \cup (A^c \cap Z \cap N^c) . $$
Birinci küme $\mathcal{A}$ içindedir ve ikincisi $Z$ içinde yer alır, yani $E^c \in \overline{\mathcal{A}}$. $N_n \subseteq Z_n$ ve $\mu(Z_n) = 0$ olmak üzere $E_n = A_n \cup N_n$ olsun. O zaman $\bigcup_n E_n = \bigcup_n A_n \cup \bigcup_n N_n$ olur ve $\bigcup_n N_n$, @prop:salg-subadditive önermesinin 3. maddesine göre sıfır kümesi olan $\bigcup_n Z_n$ içinde yer alır. Yani $\bigcup_n E_n \in \overline{\mathcal{A}}$.
2. $N \subseteq Z$ ve $N' \subseteq Z'$ sıfır kümeleri için $A \cup N = A' \cup N'$ olsun. O zaman $A \subseteq A' \cup N' \subseteq A' \cup Z'$ olur, yani $\mu(A) \le \mu(A') + \mu(Z') = \mu(A')$. Aynı biçimde $\mu(A') \le \mu(A)$.
3. $\bar\mu(\emptyset) = \mu(\emptyset) = 0$ ve $\mathcal{A}$ üzerinde $\bar\mu = \mu$. $E_n = A_n \cup N_n$ ayrık olsun. O zaman $A_n$ kümeleri ayrıktır ve 2. maddeye göre şu eşitlik geçerlidir:
$$ \bar\mu\left(\bigcup_n E_n\right) = \mu\left(\bigcup_n A_n\right) = \sum_n \mu(A_n) = \sum_n \bar\mu(E_n) . $$
Yani $\bar\mu$ bir ölçüdür. Tamlık için $\bar\mu(E) = 0$ olan $E = A \cup N$ kümesinin bir $S \subseteq E$ alt kümesini ve $N \subseteq Z$ kümesini alın. O zaman $\mu(A) = 0$ olur, yani $A \cup Z$, $S$'yi içeren bir $\mu$-sıfır kümesidir. Yani $S = \emptyset \cup S$, $\overline{\mathcal{A}}$ içindedir.
4. $N \subseteq Z$ olmak üzere $A \cup N \in \overline{\mathcal{A}}$ olsun. O zaman $\nu(Z) = \mu(Z) = 0$ olur ve $\nu$ tam olduğundan $N \in \mathcal{B}$ ve $\nu(N) = 0$. Yani $A \cup N \in \mathcal{B}$ ve $\mu(A) = \nu(A) \le \nu(A \cup N) \le \nu(A) + \nu(N) = \mu(A)$.
:::

$\mu$ verildiğinde $(X, \overline{\mathcal{A}}, \bar\mu)$ ölçü uzayına ve $\bar\mu$ ölçüsüne **ölçünün tamlaması** (completion of the measure) denir. 4. maddeye göre bu, $\mu$'yü genişleten en küçük tam ölçüdür. @ex:salg-not-complete örneğinde tamlama $\{2\}$ ve $\{3\}$ kümelerini ekler, yani $\overline{\mathcal{A}}$, $\{1, 2, 3\}$ kümesinin kuvvet kümesidir ve bütün alt kümelerde $\bar\mu = \delta_1$ olur.

Tamlama, önemsediğimiz ölçüler için önemli midir? Bölüm 3, $\mathbb{R}$'nin Borel kümeleri üzerinde Lebesgue ölçüsü $m$'yi kurar ve Cantor kümesi $K$'nın ölçüsünün $0$ olduğunu ve $\mathbb{R}$ kadar noktası olduğunu gösterir. O zaman $K$'nın alt küme sayısı, $\mathbb{R}$'nin nokta sayısından fazladır (@thm:cantor-power-set), oysa @sec:salg-generated içinde belirtildiği gibi Borel kümelerinin sayısı en çok $\mathbb{R}$'nin nokta sayısı kadardır. Yani $K$'nın bazı alt kümeleri Borel kümesi değildir ve $\mathcal{B}(\mathbb{R})$ üzerinde $m$ tam değildir. Onun tamlaması, Lebesgue ölçülebilir kümeler üzerindeki Lebesgue ölçüsüdür ve Bölüm 3 onunla bu biçimde karşılaşır.

::: check chk:salg-complete
1. $\mu = \delta_0$, $\mathcal{B}(\mathbb{R})$ üzerinde olsun. Hangi Borel kümeleri sıfır kümesidir? $x^2 > 0$ özelliği $\mu$-h.h.y. geçerli midir? $x^2 \ge 0$ geçerli midir?
2. $X = \{1, 2, 3, 4\}$, $\mathcal{A} = \{\emptyset, \{1, 2\}, \{3, 4\}, X\}$ ve $\mu(\{1, 2\}) = 0$, $\mu(\{3, 4\}) = 1$ olsun. $\overline{\mathcal{A}}$ ailesinin elemanlarını yazın.
3. Bir ölçü uzayının ancak ve ancak $\overline{\mathcal{A}} = \mathcal{A}$ ise tam olduğunu gösterin.
:::
