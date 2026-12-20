---
title: Hangi kümeler ölçülecek
source: content/N6-measure/02-sigma-algebras/01-salg-algebras.md
source_hash: "1f4306f8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, $\mathbb{R}$'nin bütün alt kümeleri üzerinde Lebesgue'in üç kuralına uyan hiçbir uzunluğun olmadığını gösterdi. Bu yüzden bir ölçü yalnızca bazı kümelere bir büyüklük verir. Bu kısım hangi küme ailelerinin yeterince iyi olduğunu soruyor: bazı kümeleri ölçebiliyorsak, başka hangi kümeleri de ölçebilmeliyiz?

## Çözümlü bir örnek

@fig:salg-opening içindeki $X = \{1, 2, \dots, 8\}$ kümesine yeniden bakın. Bu küme $A = \{1, 2, 3\}$, $B = \{4, 5\}$ ve $C = \{6, 7, 8\}$ olmak üzere üç hücreye bölünmüştür. Bir gözlemci bir noktanın yalnızca hücresini görür, noktayı görmez. Bir noktanın $\{1, 2, 3, 4, 5\}$ kümesinde olup olmadığını söyleyebilir: hücre $A$ ya da $B$ ise nokta bu kümededir. Ama $\{1, 2\}$ kümesinde olup olmadığını söyleyemez, çünkü $2$ ve $3$ noktaları aynı hücrededir. Gözlemcinin karara bağlayabildiği kümeler hücrelerin birleşimleridir. Bunlardan $2^3 = 8$ tane vardır, hücrelerin her seçimi için bir tane:
$$ \emptyset, \quad A, \quad B, \quad C, \quad A \cup B, \quad A \cup C, \quad B \cup C, \quad X . $$
@fig:salg-opening içindeki resmin sağ paneli bunları çizer. Her kümeden, ondan bir hücre fazla olan her kümeye bir çizgi çekilmiştir.

Bu aile $X$'i içerir. Hücrelerin bir birleşiminin tümleyeni, öbür hücrelerin birleşimidir. Hücrelerin birleşimlerinin birleşimi de hücrelerin bir birleşimidir. Sözle söylersek: gözlemci $E$ ve $F$ kümelerini karara bağlayabiliyorsa $E^c$ ve $E \cup F$ kümelerini de karara bağlayabilir. Bunlar bir sonraki tanımın kurallarıdır.

## Cebirler ve σ-cebirler

$X$ bir küme olsun. $E \subseteq X$ için, $E$'nin $X$ içindeki tümleyenini $E^c = X \setminus E$ ile yazarız.

::: definition def:salg-algebra (Küme cebiri)
$X$ kümesinin alt kümelerinden oluşan bir $\mathcal{A}$ ailesi, aşağıdaki koşulları sağlıyorsa $X$ üzerinde bir **küme cebiri** (algebra of sets) olur:

1. $X \in \mathcal{A}$;
2. $E \in \mathcal{A}$ olduğunda $E^c \in \mathcal{A}$;
3. $E, F \in \mathcal{A}$ olduğunda $E \cup F \in \mathcal{A}$.
:::

Bu üç kuraldan başkaları çıkar. Boş küme $\emptyset = X^c$, $\mathcal{A}$ içindedir. Tümevarımla, üyelerin sonlu bir birleşimi $E_1 \cup \dots \cup E_n$ bir üyedir. De Morgan yasalarına göre $E \cap F = (E^c \cup F^c)^c$ olduğundan sonlu kesişimler üyedir, $E \setminus F = E \cap F^c$ de üyedir.

Bölüm 1'deki limitler daha fazlasını ister. $f = \lim f_n$ limitinin $\{f > 0\}$ kümesi, sayılabilir çoklukta $\{f_n > t\}$ kümesinden kurulur. Bir fonksiyonun Lebesgue toplamları da sayılabilir çoklukta düzey için düzey kümelerini ister. Bu yüzden sayılabilir birleşimleri isteriz.

::: definition def:salg-sigma-algebra (σ-cebir)
$X$ kümesinin alt kümelerinden oluşan bir $\mathcal{A}$ ailesi, aşağıdaki koşulları sağlıyorsa $X$ üzerinde bir **σ-cebir** (σ-algebra) olur:

1. $X \in \mathcal{A}$;
2. $E \in \mathcal{A}$ olduğunda $E^c \in \mathcal{A}$;
3. $E_1, E_2, \dots \in \mathcal{A}$ olduğunda $\bigcup_{n=1}^\infty E_n \in \mathcal{A}$.

O zaman $(X, \mathcal{A})$ ikilisi bir **ölçülebilir uzay** (measurable space) olur ve $\mathcal{A}$'nın üyeleri $(X, \mathcal{A})$'nın **ölçülebilir küme**leridir (measurable set).
:::

σ harfi, $\sum$ simgesindeki $\sigma$ gibi, birleşim için eski sözcük olan “toplam”ı (İngilizce “sum”) simgeler. Bir σ-cebir bir cebirdir: $E_1 = E$, $E_2 = F$ ve $n \ge 3$ için $E_n = \emptyset$ alın. Sayılabilir bir kesişim de üyedir, çünkü $\bigcap_n E_n = \left(\bigcup_n E_n^c\right)^c$. Sonlu bir cebir bir σ-cebirdir, çünkü üyelerinin bir dizisi yalnızca sonlu sayıda değer alır ve birleşimi sonlu bir birleşimdir.

Sayılabilir birleşimler ve kesişimler, limitlerin ihtiyaç duyduğu kümeleri verir. Sonraki bölümlerin kullandığı bir tanesi şudur. $E_1, E_2, \dots$ ölçülebilir olsun. Bir $x$ noktası, ancak ve ancak her $n$ için $x \in E_k$ olacak biçimde bir $k \ge n$ varsa, sonsuz çoklukta $E_n$ içinde yer alır. Bu yüzden şu eşitlik geçerlidir:
$$ \{x : x \in E_k \text{ şu değerlerin sonsuz çokluğu için: } k\} = \bigcap_{n=1}^\infty \bigcup_{k=n}^\infty E_k , $$
Bu küme ölçülebilirdir. Bir indisten itibaren bütün $E_k$ kümelerinde bulunan noktaların kümesi $\bigcup_n \bigcap_{k \ge n} E_k$ de ölçülebilirdir.

## Örnekler

::: example ex:salg-examples (Dört σ-cebir)
$X$ bir küme olsun.

1. [[power-set|Kuvvet kümesi]] $\mathcal{P}(X)$, yani $X$'in bütün alt kümelerinin ailesi, bir σ-cebirdir. $X$ üzerindeki en büyük σ-cebirdir.
2. $\{\emptyset, X\}$ ailesi bir σ-cebirdir. $X$ üzerindeki en küçük σ-cebirdir.
3. $X$, sayılabilir çoklukta $P_1, P_2, \dots$ hücresinin ayrık birleşimi olsun. Her $I$ indis kümesi için bir tane olmak üzere $\bigcup_{i \in I} P_i$ birleşimleri bir σ-cebir oluşturur. Böyle bir birleşimin tümleyeni, öbür indisler üzerindeki birleşimdir. Böyle birleşimlerin birleşimi de indis kümelerinin birleşimi üzerindeki birleşimdir. @fig:salg-opening içindeki aile, üç hücreli durumdur.
4. $E$ ya da $E^c$ [[countable-set|sayılabilir]] olacak biçimdeki $E \subseteq X$ kümelerinin ailesi bir σ-cebirdir. Tümleyeni $\emptyset$ sayılabilir olduğundan $X$'i içerir. Kural $E$ ve $E^c$ için aynı olduğundan tümleyen almak altında kapalıdır. $E_1, E_2, \dots$ üyeler olsun. Hepsi sayılabilirse birleşimleri de sayılabilirdir (@prop:card-countable-union). Bir $E_m^c$ sayılabilirse $\left(\bigcup_n E_n\right)^c \subseteq E_m^c$ sayılabilirdir.
:::

$X$ sayılabilir olduğunda dördüncü aile kuvvet kümesidir. $X = \mathbb{R}$ olduğunda ise çok daha küçüktür: $[0, 1]$ aralığı bu ailede değildir, çünkü $[0, 1]$ ve tümleyeni sayılamazdır.

Şimdi σ-cebir olmayan bir cebir verelim. $X = (0, 1]$ olsun. $\mathcal{E}$, $0 \le a \le b \le 1$ için $(a, b]$ aralıklarının sonlu birleşimlerinin ailesi olsun. Burada $(a, a] = \emptyset$ alınır.

::: proposition prop:salg-intervals-algebra (Aralıkların sonlu birleşimleri)
$\mathcal{E}$ ailesi $(0, 1]$ üzerinde bir cebirdir. σ-cebir değildir.
:::

::: proof
$(0, 1]$ kümesi $\mathcal{E}$ içindedir ve üyelerin sonlu birleşimleri aralıkların sonlu birleşimleridir. $(a, b]$ ve $(c, d]$ iki aralığının kesişimi $(\max(a, c), \min(b, d)]$ aralığıdır ya da boştur. Bu yüzden $\mathcal{E}$'nin iki üyesinin kesişimi yine aralıkların sonlu bir birleşimidir. $(a, b]$ aralığının tümleyeni $(0, a] \cup (b, 1]$ olup bir üyedir. Bu yüzden $(a_1, b_1] \cup \dots \cup (a_n, b_n]$ kümesinin tümleyeni $n$ üyenin kesişimidir ve bir üyedir. Demek ki $\mathcal{E}$ bir cebirdir.

$k \ge 1$ için $E_k = \left(\frac1{2k+1}, \frac1{2k}\right]$ olsun. Bu aralıklar ayrıktır ve @fig:salg-not-sigma içindeki gibi $E_{k+1}$ ile $E_k$ arasında $\left(\frac1{2k+2}, \frac1{2k+1}\right]$ boşluğu yer alır. $U = \bigcup_k E_k$ kümesinin $n$ tane $I_1, \dots, I_n$ aralığının birleşimi olduğunu varsayalım. Her $I_j$ aralığı $U$ içindedir ve bu yüzden hiçbir boşlukla kesişmez. Dolayısıyla her $I_j$ aralığı tek bir $E_k$ içinde yer alır. O zaman bu $n$ aralık en çok $n$ tane $E_k$ kümesiyle kesişir ve $U$'yu örtmez. Demek ki $U \notin \mathcal{E}$.
:::

::: figure fig:salg-not-sigma {fig=n6-salg-not-sigma width=0.9}
$E_k = \left(\frac1{2k+1}, \frac1{2k}\right]$ aralıklarının $n = 1, 2, 3, 6$ için $E_1 \cup \dots \cup E_n$ birleşimleri ve en altta hepsinin birleşimi. Her sonlu birleşim $\mathcal{E}$ cebirinin bir üyesidir. Tam birleşimin $0$'da yığılan sonsuz çoklukta parçası vardır ve aralıkların hiçbir sonlu listesi onu vermez.
:::

Yani limitlerin ihtiyaç duyduğu kural olan sayılabilir toplamsallık, $\mathcal{E}$ içindeki bütün diziler için ifade bile edilemez. Bölüm 3, uzunluğu $\mathcal{E}$'den bir σ-cebire genişletir. Bir sonraki kısım, $\mathcal{E}$ gibi verilen bir aileyi içeren en küçük σ-cebiri bulur.

::: check chk:salg-algebras
1. $X = \{1, 2, 3, 4\}$ olsun. $\{\emptyset, \{1\}, \{2, 3, 4\}, X\}$ bir cebir midir? $\{\emptyset, \{1\}, \{2\}, X\}$ bir cebir midir?
2. Bir $\mathcal{A}$ cebiri, $E_1 \subseteq E_2 \subseteq \dots$ artan dizilerinin birleşimleri altında kapalıysa bir σ-cebir olduğunu gösterin.
3. $X = \mathbb{N}$ olsun. Sonlu kümelerin ve onların tümleyenlerinin ailesi bir cebir midir? Bir σ-cebir midir?
:::
