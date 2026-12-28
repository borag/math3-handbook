---
title: "Bayraklar ve Bruhat ayrışımı"
source: content/A15-finite-group-theory/08-projective-special-linear/05-pslq-flags.md
source_hash: "24c3fe8b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Sylow $p$-alt grubu genellikle bir sayma argümanıyla bulunur. $q$'nun, $p$'nin bir kuvveti olduğu $\mathrm{GL}_n(q)$'da hepsini görebiliriz. Alt uzayların geometrisi bize bunların grupta nasıl yer aldığını söyler.

## Bayraklar

::: definition def:pslq-flag (Alt uzayların bayrakları ve U, T, B grupları) {lean="none: Mathlib has flags of partial orders, and the tie is not made yet"}
$V = \mathbb{F}_q^n$'nin, $0$'dan, $V$'den ve birbirinden farklı alt uzaylarından oluşan bir $W_1 \subset W_2 \subset \cdots \subset W_k$ zincirine **alt uzayların bayrağı** (flag of subspaces) denir. $k = n - 1$ ise bayrağa *tam* denir. O zaman $\dim W_i = i$'dir. *Standart bayrak*, $1 \le i \le n - 1$ için $V_i = \langle e_1, \dots, e_i \rangle$ uzaylarından oluşur. Ayrıca $V_0 = 0$ ve $V_n = V$ alıyoruz.

$B$, tersinir üst üçgensel matrislerin grubu ve $T$, tersinir köşegen matrislerin grubu olsun. $U$, köşegeninde birler olan üst üçgensel matrislerin grubu olsun.
:::

A2'de bir [[flag|bayrak]], $0$ ile $V$'yi de içeren bir tam zincirdir ve tek bir operatörü üçgensel yapmak için kullanılır. Burada her uzunlukta zincire gerek duyuyoruz ve grupların bunlar üzerinde etki etmesini sağlıyoruz. $n = 3$ için bir tam bayrak, bir nokta ile ondan geçen bir doğrudur, bkz. @fig:pslq-flags.

::: theorem thm:pslq-flags (Bayraklar ve Sylow alt grupları) {lean="none: not in Mathlib"}
$q$, $p$ asalının bir kuvveti olsun.

1. $\mathrm{SL}_n(q)$, tam bayraklar üzerinde geçişlidir. Standart bayrağın $\mathrm{GL}_n(q)$'daki sabitleyeni $B = UT$'dir ve $|B| = q^{n(n-1)/2}(q - 1)^n$'dir.
2. $U$, $\mathrm{GL}_n(q)$'nun ve $\mathrm{SL}_n(q)$'nun bir Sylow $p$-alt grubudur.
3. $\mathrm{GL}_n(q)$'nun her $p$-alt grubu bir tam bayrağı sabit bırakır.
:::

::: proof
1\. madde için, $W_1 \subset \cdots \subset W_{n-1}$ bir tam bayrak olsun. Önce $b_1 \in W_1$, sonra $b_2 \in W_2 \setminus W_1$ seçin, böyle sürdürün ve $b_n \in V \setminus W_{n-1}$ alın. Bu, $W_i = \langle b_1, \dots, b_i \rangle$ olan bir tabandır. $b_n$'yi, sütunları bunlar olan matrisin determinantına bölün. Yeni matrisin determinantı 1'dir ve bu matris bütün $i$'ler için $V_i$'yi $W_i$'ye gönderir. Bir $g$ matrisi ancak ve ancak bütün $i$'ler için $ge_i \in V_i$ ise, yani üst üçgensel ise standart bayrağı sabit bırakır. Köşegen elemanları 0 değildir ve sütunları bunlara bölmek $B = UT$ verir. Köşegenin üstündeki elemanlar serbesttir, köşegendeki sıfırdan farklı $n$ eleman da öyledir.

2\. madde için, $|U| = q^{n(n-1)/2}$'dir ve @thm:pslq-orders gereğince bu, $p$'nin iki mertebeyi de bölen en büyük kuvvetidir.

3\. madde için, @thm:syl-second gereğince bir $p$-alt grubu bir $gUg^{-1}$ eşleniğinin içindedir. Bu grup, uzayları $gV_i$ olan bayrağı sabit bırakır.
:::

Öteki bayrakların sabitleyenlerinin de basit bir biçimi vardır. $V_i$'nin sabitleyeni, sol alt köşesinde $(n - i) \times i$ boyutunda bir sıfır bloku olan matrislerden oluşur. Genel olarak matris grupları için $B$'ye Borel alt grubu, bayrakların sabitleyenlerine parabolik alt gruplar denir.

::: example ex:pslq-point-stabilizer (Bir noktanın sabitleyeni)
$\mathrm{GL}_3(2)$'de $V_1$'in sabitleyeni, birinci sütunu $e_1$ olan matrislerden oluşur. 1. satırın öteki iki elemanı serbesttir ve sağ alt blok $\mathrm{GL}_2(2)$'nin herhangi bir elemanıdır. Demek ki $4 \cdot 6 = 24$ matris vardır. Bunlar $V_1$'i içermeyen dört düzlemi permüte eder. Bu düzlemler, $f(e_1) = 1$ olan dört $f$ doğrusal formunun çekirdekleridir ve bu formlar bütün doğrusal formların uzayını gerer. Demek ki dört düzlem üzerindeki etki sadıktır ve sabitleyen $S_4$'e izomorftur. Bunun mertebesi 4 olan normal alt grubu, sağ alt bloku 1 olan matrislerden oluşur. Bu, $x = V_1$ noktası için @eq:pslq-root-group içindeki $A_x$ grubudur.
:::

::: figure fig:pslq-flags {fig=a15-pslq-flags width=0.72}
$\mathbb{F}_2^3$'ün $21$ tam bayrağı. Dış çemberde Fano düzleminin 7 noktası ve 7 doğrusu, dolu ve boş olarak sırayla yer alır. Her ayrıt bir noktayı ondan geçen bir doğruyla birleştirir, dolayısıyla her ayrıt bir bayraktır. İşaretli ayrıt standart bayraktır.
:::

## Hücreler

İki bayrağın kaç farklı göreli konumu olabilir? Grup, tam bayrak ikilileri üzerinde etki eder ve birincisini standart bayrağa taşıyabiliriz. Demek ki soru $B$'nin $gV_1 \subset gV_2 \subset \cdots$ bayrakları üzerindeki yörüngeleri, yani $BgB$ [[double-coset|çift yan kümeleri]] üzerinedir. $n = 2$ için bunlardan iki tane vardır (@prop:mck-bruhat).

Bir $w \in S_n$ permütasyonu için $w$, $we_j = e_{w(j)}$ olan matrisi de göstersin. Bu matrisin birleri $(w(j), j)$ yerlerindedir. $\ell(w)$, inversiyonların, yani $w(i) > w(j)$ olan $i < j$ ikililerinin sayısı olsun.

::: theorem thm:pslq-bruhat (Bruhat ayrışımı) {lean="none: not in Mathlib"}
Her $g \in \mathrm{GL}_n(q)$ için $g \in BwB$ olan tam olarak bir $w \in S_n$ vardır. Demek ki
$$
\mathrm{GL}_n(q) = \bigsqcup_{w \in S_n} BwB , \qquad |BwB| = |B|\, q^{\ell(w)} .
$$ {#eq:pslq-bruhat}
:::

Buna **$\mathrm{GL}_n(q)$ grubunun Bruhat ayrışımı** (Bruhat decomposition) denir ve $BwB$ kümelerine bu ayrışımın hücreleri denir.

::: proof
*İspatın planı.* $U$'nun elemanlarıyla yapılan satır ve sütun işlemleri, $g$'yi $t \in T$ olmak üzere $wt$ biçimine getirir. Demek ki $BwB$ kümeleri grubu örter. Sonra $BgB$'nin bazı kesişimlerin boyutlarını belirlediğini ve bu sayıların $w$'yi belirlediğini gösteriyoruz. Son olarak büyüklükleri hesaplıyoruz.

*Adım 1: kümeler grubu örter.* Bir satırın bir katını onun üstündeki bir satıra, bir sütunun bir katını da daha sonraki bir sütuna ekleyebiliriz. Bunlar $U$'nun elemanlarıyla soldan ve sağdan çarpmalardır. 1. sütunda $w(1)$, elemanı 0'dan farklı olan en alttaki satır olsun. Bu elemanı, 1. sütunda onun üstündeki elemanları ve $w(1)$ numaralı satırdaki öteki elemanları sıfırlamak için kullanın. Şimdi 2. sütunla devam edin. Onun $w(1)$ numaralı satırdaki elemanı 0'dır. $w(2) \ne w(1)$, elemanı 0'dan farklı olan en alttaki satır olsun; bu elemanın üstündeki ve sağındaki elemanları sıfırlayın. Bu, 1. sütunu değiştirmez, çünkü orada $w(2)$ numaralı satırda bir 0 vardır. Böyle devam edin. Sonunda her satırda ve her sütunda 0'dan farklı tam olarak bir eleman vardır ve bunlar $(w(j), j)$ yerlerindedir. Bu matris, $t \in T$ olmak üzere $wt$'dir, dolayısıyla $g \in UwtU \subseteq BwB$'dir.

*Adım 2: kümeler ayrıktır.* $g \in \mathrm{GL}_n(q)$ ve $0 \le i, j \le n$ için $r_{ij}(g) = \dim(V_i \cap gV_j)$ olsun. $b, b' \in B$ ise
$$
V_i \cap bgb'V_j = V_i \cap bgV_j = b(V_i \cap gV_j) ,
$$
dolayısıyla $r_{ij}$, $BgB$ üzerinde sabittir. $g = w$ için $wV_j$ uzayının tabanı $e_{w(1)}, \dots, e_{w(j)}$'dir. Demek ki $r_{ij}(w)$, $w(k) \le i$ olan $k \le j$ sayılarının sayısıdır. Böylece $r_{ij}(w) - r_{i,j-1}(w)$ farkı $w(j) \le i$ ise 1, değilse 0'dır. Demek ki $r_{ij}$ sayıları her $j$ için $w(j)$'yi belirler. $w \ne w'$ ise $BwB$ ve $Bw'B$ farklı çift yan kümelerdir ve farklı çift yan kümeler ayrıktır.

*Adım 3: büyüklükler.* @prop:mck-double-coset-size gereğince $|BwB| = |B|^2/|B \cap wBw^{-1}|$'dir. $wE_{ij}w^{-1} = E_{w(i)w(j)}$'dir. Demek ki $wBw^{-1}$'in elemanları, elemanları yalnızca $i \le j$ olan $(w(i), w(j))$ yerlerinde bulunan tersinir matrislerdir. Böyle bir matris, $w(i) > w(j)$ olan elemanları 0 ise $B$'dedir. Demek ki köşegende sıfırdan farklı $n$ elemanı ve $w(i) < w(j)$ olan her $i < j$ ikilisi için herhangi bir elemanı seçebiliriz. Bu ikililerin sayısı $n(n-1)/2 - \ell(w)$'dir. Bu yüzden $|B \cap wBw^{-1}| = |B|\,q^{-\ell(w)}$'dir.
:::

::: corollary cor:pslq-flag-count (Tam bayrakların sayısı) {lean="none: not in Mathlib"}
$\mathbb{F}_q^n$'nin tam bayraklarının sayısı şudur:
$$
\prod_{i=1}^{n} \frac{q^i - 1}{q - 1} = \sum_{w \in S_n} q^{\ell(w)} .
$$ {#eq:pslq-flag-count}
:::

::: proof
@thm:pslq-flags gereğince bu sayı $|\mathrm{GL}_n(q)|/|B|$'dir. @thm:pslq-orders içindeki $|\mathrm{GL}_n(q)|$ formülü sol yanı verir. @eq:pslq-bruhat içindeki büyüklüklerin toplamının $|B|$'ye bölümü sağ yanı verir.
:::

Eşitlik her $q$ asal kuvveti için, dolayısıyla sonsuz sayıda sayı için geçerlidir. Demek ki bu, $q$ değişkenli polinomların bir özdeşliğidir. $q = 1$ için $n! = |S_n|$ der. Bu, $\mathrm{GL}_n(q)$'nun, $S_n$'nin $q$ parametreli bir akrabası olduğuna dair ilk ipucudur.

::: example ex:pslq-six-cells (Altı hücre ve 168 matris)
$q = 2$ için $T = 1$ ve $B = U$, mertebesi 8 olan bir gruptur. Altı permütasyonun $0, 1, 1, 2, 2, 3$ inversiyonu vardır. Demek ki hücrelerin $8, 16, 16, 32, 32, 64$ elemanı vardır ve toplam 168'dir. Bayrakların sayısı $1 + 2 + 2 + 4 + 4 + 8 = 21 = 1 \cdot 3 \cdot 7$'dir. @fig:pslq-bruhat hücreleri gösterir. İspatın 1. adımı, bir matrisin hücresini bulur. Örneğin
$$
g = \begin{pmatrix} 1 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix}
$$
için $w(1) = 2$'dir. 2. satırı 1. satıra eklemek $(0, 1, 1)$ birinci satırını verir, sonra 2. satırı sıfırlarız. 2. sütunda en alttaki eleman 3. satırdadır, dolayısıyla $w(2) = 3$ ve $w(3) = 1$'dir. Demek ki $\ell(w) = 2$'dir ve $g$, 32 elemanlı bir hücrededir.
:::

::: figure fig:pslq-bruhat {fig=a15-pslq-bruhat width=0.95}
$\mathrm{GL}_3(q)$'nun altı hücresi. $BwB$'nin her elemanı, gösterilen biçimde bir eleman ile $B$'nin bir elemanının çarpımı olarak tam olarak bir yolla yazılır. 1 olan elemanlar $w$'nin birleridir. Yıldız, $\mathbb{F}_q$'nun herhangi bir elemanıdır ve $\ell(w)$ yıldız vardır.
:::

::: check chk:pslq-flags
1. $\mathbb{F}_3^3$'ün kaç tam bayrağı vardır? Standart bayrağın $\mathrm{GL}_3(3)$'teki sabitleyeninin kaç Sylow 3-alt grubu vardır?
2. $\mathbb{F}_2$ üzerinde satırları $(0, 1, 0)$, $(1, 1, 1)$, $(0, 0, 1)$ olan matris hangi hücrededir?
3. Hangi $w$ için $BwB$ hücresi $\mathrm{GL}_3(q)$'nun bir alt grubudur?
:::
