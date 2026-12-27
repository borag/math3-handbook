---
title: Alan sınıfları
source: content/D14-computational-complexity/03-space-complexity/02-spcx-classes.md
source_hash: "679fc84c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@def:tihi-machine ile tanımlanan bir makine, girdisini ayrı bir şeritten okur. Bu yüzden çalışmasında kullandığı hücreleri girdiyi katmadan sayabiliriz.

::: definition def:spcx-space (Alan) {lean="none: Mathlib does not count the cells of such machines"}
$S \colon \mathbb{N} \to \mathbb{N}$, $S(n) \geq 1$ koşulunu sağlayan bir fonksiyon olsun. Tahminli ya da tahminsiz bir makine, her $n$ uzunluğundaki her girdi için her yolu duruyorsa ve her yolu çalışma şeritlerinde, bütün şeritler birlikte sayıldığında, en çok $S(n)$ hücreyi ziyaret ediyorsa *$S$ alanı kullanır*. Girdi şeridinin hücreleri sayılmaz. Makinenin bir çıktı şeridi varsa onun hücreleri de sayılmaz, çünkü makine onları yeniden okuyamaz.

$\mathrm{SPACE}(S)$ [[space-class|**alan sınıfı**]] (space class), deterministik bir makinenin bir $c$ sabiti için $c \, S$ alanında karar verdiği bütün kümelerin sınıfıdır. Nondeterministik makineler için bu sınıf $\mathrm{NSPACE}(S)$ olur.
:::

Nondeterministik bir makine, yollarından en az biri kabul ediyorsa kabul eder (@def:tihi-ntime).

Bir sınır $n$'den küçük olabilir. O zaman makine girdisini kopyalayamaz, ama yine de tamamını istediği kadar sık okuyabilir. Bir sınırda $\log n$, Bölüm 1'deki gibi, en az $1$ demektir.

::: example ex:spcx-two-blocks (Aynı uzunlukta iki blok)
$A = \{ 0^a 1^a : a \geq 0 \}$ olsun. $R$ makinesi girdiyi bir kez okur. Çalışma şeridine her $0$ için bir işaret yazar ve her $1$'de bir işaret geri gider. Girdi doğru biçimdeyse ve işaretler tam sonda tükeniyorsa kabul eder. $0^a 1^a$ üzerinde $a + 1$ hücre kullanır.

İkinci bir $R'$ makinesi sıfırların sayısını ikili tabanda tutar. Her $0$ için $1$ ekler ve her $1$ için $1$ çıkarır. Böylece en çok $\ell(n) + 2$ hücre ziyaret eder: basamaklar ve her iki uçta birer boşluk. Burada $\ell(n)$, $n$'nin ikili basamaklarının sayısıdır (@sec:tihi-clocks) ve $\ell(0) = 1$'dir. Demek ki $A \in \mathrm{SPACE}(\log n)$ olur ve $n = 10^6$ için $22$ hücre yeterlidir.
:::

## Konfigürasyonlar

Bir makine belli bir anda ne bilir? Bunun tamamı bir *konfigürasyon* içindedir: durum, çalışma şeritlerinin içerikleri ve bütün kafaların konumları. Girdi bunun bir parçası değildir, çünkü değişmez. Makinenin bir çıktı şeridi varsa onun içeriği ve kafası da bunun parçası değildir, çünkü makine onları okuyamaz. Bir $x$ girdisi için konfigürasyonlar bir yönlü çizgenin köşeleridir. Bu çizgeye makinenin $x$ üzerindeki [[configuration-graph|**konfigürasyon çizgesi**]] (graph of configurations) denir. Bir adım $C$'den $D$'ye götürüyorsa $C$'den $D$'ye bir ayrıt gider. Bir makine $x$'i ancak ve ancak bu çizgede başlangıç konfigürasyonundan kabul eden bir konfigürasyona bir yol varsa kabul eder. @fig:spcx-configurations böyle bir çizgenin bir parçasını gösterir.

::: figure fig:spcx-configurations {fig=d14-spcx-configurations width=0.95}
@ex:spcx-two-blocks içindeki $R$ makinesinin $0011$ girdisi üzerindeki konfigürasyon çizgesi. Her kutuda durum, girdi kafasının konumu ve kafasının bulunduğu hücre çerçeve içine alınmış çalışma şeridi vardır. Son konfigürasyon kabul eder. Gri kutular, $R$'nin başlangıcından hiçbir zaman ulaşmadığı konfigürasyonlardır.
:::

::: lemma lem:spcx-configurations (Konfigürasyonların sayısı) {lean="none: Mathlib has no such machines"}
Her $M$ makinesi için aşağıdaki özellikleri taşıyan bir $c$ sabiti vardır. $x$, uzunluğu $n$ olan bir girdi ve $s \geq 1$ olsun.

1. $M$'nin $x$ üzerindeki, çalışma şeritlerinde en çok $s$ hücre ziyaret eden yollarında en çok $(n + 2) \, 2^{cs}$ konfigürasyon ortaya çıkar.
2. $M$ deterministik ise, $M$'nin $x$ üzerinde duran ve en çok $s$ hücre ziyaret eden bir yolu hiçbir konfigürasyonu tekrarlamaz. Bu yüzden adım sayısı $(n + 2) \, 2^{cs}$'den azdır.
3. Nondeterministik bir $M$'nin $x$ üzerinde en çok $s$ hücre ziyaret eden kabul eden bir yolu varsa, aynı zamanda adım sayısı $(n + 2) \, 2^{cs}$'den az olan böyle bir yolu da vardır.
:::

::: proof
1. $M$'nin $q$ durumu, $k$ çalışma şeridi ve $g$ sembollü bir alfabesi olsun. Girdi kafası $0, \dots, n + 1$ hücrelerinden, yani $n + 2$ hücreden birinin üzerindedir. Bir çalışma şeridinde ziyaret edilen bütün hücrelerin kafanın başlangıcına uzaklığı $s$'den küçüktür. Bunlar $2s$'den az hücredir. Bu yüzden şeridin en çok $g^{2s}$ içeriği vardır ve kafasının bulunabileceği yerlerin sayısı $2s \leq 2^{2s}$'den azdır. Konfigürasyonların sayısı en çok şudur:
$$ q \, (n + 2) \, \bigl( 2^{2s} g^{2s} \bigr)^k \leq (n + 2) \, 2^{cs} \qquad \text{burada } c \geq \log q + 2k (1 + \log g) . $$

2. Deterministik bir makinede bir konfigürasyon, sonraki bütün konfigürasyonları belirler. Bir konfigürasyon iki kez ortaya çıkarsa makine aynı konfigürasyonlardan tekrar tekrar geçer ve hiçbir zaman durmaz.

3. Kabul eden bir yolda bir konfigürasyon iki kez ortaya çıkarsa, iki yer arasındaki parçayı kesip atarız. Geriye kalan yine kabul eden bir yoldur. Yeni hücre ziyaret etmez ve daha kısadır. Sonlu sayıda kesmeden sonra hiçbir konfigürasyon tekrarlanmaz.
:::

$S(n) \geq \log n$ için $n + 2$ çarpanı en çok $2^{2 S(n) + 1}$'dir ve o zaman bütün konfigürasyonların toplam sayısı en çok $2^{O(S(n))}$ olur.

## Bir makineyi durdurmak

Bölüm 1, bir makineyi zamanında durdurmak için bir saat kullandı. Alan için makinenin kaç hücre kullanabileceğini bilmesi gerekir.

::: definition def:spcx-constructible (Alanda kurulabilir fonksiyon) {lean="none: Mathlib has no such bounds"}
$S(n) \geq 1$ koşulunu sağlayan bir $S \colon \mathbb{N} \to \mathbb{N}$ fonksiyonu verilsin. Deterministik bir makine her $x$ girdisi üzerinde aşağıdakini yapıyorsa $S$'ye [[space-constructible-function|**alanda kurulabilir fonksiyon**]] (space-constructible function) denir. Makine birinci çalışma şeridine $1^{S(|x|)}$ kelimesini yazar, bir $c$ sabiti için en çok $c \, S(|x|)$ hücre ziyaret eder ve durur.
:::

$\operatorname{bin}(S(n))$'yi $O(S(n))$ alanında hesaplamak yeterlidir. Sonra makine bu ikili yazılıştan, $0$ olana kadar $1$ çıkarır ve her seferinde bir $1$ yazar. Örneğin bir sayaç, makine girdiyi okurken $\ell(n)$ basamaklı $\operatorname{bin}(n)$'yi bulur. Demek ki $\ell(n)$ alanda kurulabilir. Aynısı, $0$ yerine $1$ alınarak, $n^k$, $\ell(n)^k$ ve $\lceil \sqrt n \, \rceil$ için de geçerlidir, çünkü $\operatorname{bin}(n)$ ile yapılan kısa hesaplar bunların ikili yazılışlarını verir. $\log n$'ye de alanda kurulabilir deriz ve bununla aynı mertebeden olan $\ell(n)$'yi kastederiz.

Küçük bellekli bir makine, bir konfigürasyonu tekrarladığında yine de sonsuza kadar çalışabilir. Onu, adımlarını sayarak durdururuz; bu sayının ikili yazılışı kısadır.

::: lemma lem:spcx-stop (Alanla durdurma) {lean="none: Mathlib does not count the cells of such machines"}
$S(n) \geq \log n$ alanda kurulabilir olsun ve $M$, tahminli ya da tahminsiz, herhangi bir makine olsun. Aynı türden, $O(S(n))$ alanı kullanan, dolayısıyla bütün yolları duran ve aşağıdaki özellikleri taşıyan bir $M^S$ makinesi vardır. $M$, $x$'i en çok $S(|x|)$ hücre ziyaret eden bir yolda kabul ediyorsa $M^S$ de $x$'i kabul eder. $M$'nin hiçbir yolu $x$'i kabul etmiyorsa $M^S$'nin de hiçbir yolu kabul etmez.
:::

::: proof
*Şeritler.* $M^S$'nin, $M$'nin her çalışma şeridi için bir şeridi ve bir sayaç için bir şeridi vardır. Önce $M$ için ayrılan her şeritte, başlangıca uzaklığı $S(n)$'den küçük olan hücreleri ayrı bir iz üzerinde işaretler. Son şeride $2^{\ell(n + 2) + c S(n)}$ sayısının ikili yazılışını, yani bir $1$ ve ardından $\ell(n + 2) + c \, S(n)$ sıfır yazar. Burada $c$, @lem:spcx-configurations içindeki sabittir. Bütün bunlar $O(S(n))$ hücre gerektirir.

*Çalışma.* $M^S$ iki işi tekrarlar: sayaçtan $1$ çıkarır ve $M$'nin bir adımını yapar. $M$ durursa aynı cevabı verir. Bir kafa işaretli hücrelerin dışına çıkarsa ya da sayaç $0$ ise reddeder. Böylece her yol durur ve yalnızca $M$'nin bir yolu kabul ediyorsa kabul eder.

*Kısa yolları bulur.* $M$, $x$'i en çok $S(n)$ hücreli bir yolda kabul ediyorsa, @lem:spcx-configurations gereğince bunu aynı zamanda adım sayısı $(n + 2) \, 2^{c S(n)}$'den az olan bir yolda da yapar. Bu yol işaretli hücrelerde kalır ve sayaç $0$'a ulaşmaz.
:::

Demek ki böyle $S$ sınırları için, @def:spcx-space içindeki her yolun durması koşulu hiçbir şeye mal olmaz. Deterministik makineler için bu, bütün $S$'ler için doğrudur [@sipser1980].

## Zaman ve alan

::: theorem thm:spcx-space-time (Zaman ve alan) {lean="none: Mathlib has no space classes"}
$S$ alanda kurulabilir olsun.

1. $S(n) \geq n + 1$ ise $\mathrm{NTIME}(S) \subseteq \mathrm{SPACE}(S)$ olur.
2. $S(n) \geq \log n$ ise $\mathrm{SPACE}(S) \subseteq \mathrm{NSPACE}(S) \subseteq \bigcup_{c \geq 1} \mathrm{DTIME}(2^{c \, S})$ olur.
:::

::: proof
1. $k$ çalışma şeritli $N$, $A$'ya $c \, S(n)$ zamanında karar versin. Deterministik bir makine $c \, S(n)$ hücre işaretler ve bunları bir seçimler kelimesi için kullanır. $\{0, 1\}$ üzerindeki bütün $b_1 \dots b_{c S(n)}$ kelimelerinden bir ikili sayacın sırasıyla geçer. Her kelime için $N$'yi bu seçimlerle baştan çalıştırır ve sonra $N$'nin şeritlerini siler. Bu çalışmalardan biri kabul ederse kabul eder. $N$, $c \, S(n)$ adımda en çok $k (c \, S(n) + 1)$ hücre ziyaret eder ve her çalışma aynı hücreleri yeniden kullanır. Bu yüzden alan $O(S(n))$ olur.

2. Birinci kapsama geçerlidir, çünkü deterministik bir makine, iki geçiş fonksiyonu eşit olan nondeterministik bir makinedir. İkincisi için $N$, $A$'ya $c_0 \, S(n)$ alanında karar versin. $N$'nin bir konfigürasyonunu $\{0, 1\}$ üzerinde, sabit bir $m = O(S(n))$ uzunluğunda bir kelime olarak yazarız. Kelime durumu, girdi kafasının konumunun ikili yazılışını ve kafaların yerleriyle birlikte şeritlerin işaretli hücrelerini tutar. Bu mümkündür, çünkü $S(n) \geq \log n$'dir. Deterministik bir makine $m$ hücre işaretler. @lem:spcx-configurations gereğince bunun için kullanılan makine $2^{O(S(n))}$ adımdan sonra durur.

Şimdi makine, $N$'nin $x$ üzerinde ulaşabildiği bütün konfigürasyonların bir listesini yapar. Liste başlangıç konfigürasyonuyla başlar. Her kaydın, ardıllarının listede zaten bulunup bulunmadığını söyleyen bir işareti vardır. Makine bu işareti taşımayan ilk kaydı alır, $x$'in bu konfigürasyonun gördüğü harfini okur ve bir ya da iki ardılı hesaplar. Henüz listede olmayan her birini ekler. Bütün kayıtlar işareti taşıdığında, listede kabul eden bir konfigürasyon varsa kabul eder.

Listede, uzunluğu $m + 1$ olan en çok $2^m$ kayıt vardır. Makine her kayıt için listenin ve $x$'in üzerinden sabit sayıda kez geçer. Bu yüzden zaman $O(2^m (2^m \, m + n + 2)) = 2^{O(S(n))}$ olur, çünkü $n \leq 2^{S(n) + 1}$'dir.
:::

::: definition def:spcx-classes (L, NL ve PSPACE sınıfları) {lean="none: Mathlib has no space classes"}
[[complexity-class-l|**L sınıfı**]] (class L) $\mathrm{L} = \mathrm{SPACE}(\log n)$ sınıfıdır ve [[complexity-class-nl|**NL sınıfı**]] (class NL) $\mathrm{NL} = \mathrm{NSPACE}(\log n)$ sınıfıdır. [[complexity-class-pspace|**PSPACE sınıfı**]] (class PSPACE) şudur:
$$ \mathrm{PSPACE} = \bigcup_{k \geq 1} \mathrm{SPACE}(n^k) , \qquad \text{ve} \quad \mathrm{NPSPACE} = \bigcup_{k \geq 1} \mathrm{NSPACE}(n^k) . $$
:::

$\mathrm{L}$ ve $\mathrm{NL}$ için, teorem $S(n) = \ell(n)$ ile $2^{O(\log n)} = n^{O(1)}$ zamanını verir. $\mathrm{PSPACE}$ için $2^{O(n^k)}$ zamanını verir. Böylece bir zincir elde ederiz:
$$ \mathrm{L} \subseteq \mathrm{NL} \subseteq \mathrm{P} \subseteq \mathrm{NP} \subseteq \mathrm{PSPACE} \subseteq \mathrm{EXP} . $$ {#eq:spcx-chain}

## Alan hiyerarşisi teoremi

::: theorem thm:spcx-hierarchy (Alan hiyerarşisi) {lean="none: Mathlib has no space classes"}
$g$, $g(n) \geq \log n$ koşulunu sağlayan alanda kurulabilir bir fonksiyon olsun ve $f \colon \mathbb{N} \to \mathbb{N}$, $f(n) \geq 1$ ve $f(n) = o(g(n))$ koşullarını sağlasın. O zaman $\mathrm{SPACE}(f) \subsetneq \mathrm{SPACE}(g)$ olur.
:::

::: proof
Kapsama geçerlidir, çünkü $f(n) = O(g(n))$'dir. $O(g(n))$ alanı kullanan ve bir $B \notin \mathrm{SPACE}(f)$ kümesine karar veren bir $D$ makinesi kurarız.

*Makine.* Girdi, uzunluğu $n$ olan bir $w$ kelimesidir. $D$, birinci çalışma şeridinin $g(n)$ hücresini işaretler. Orada $M_w$ makinesini $w$ girdisi üzerinde benzetir. İşaretli hücreler $M_w$'nin durumunu ve çalışma şeritlerinin kullanılan parçalarını, kafaların yerleriyle birlikte, art arda tutar. Durumlar ve semboller sabit bir alfabe üzerinde kelimeler olarak yazılır. Kullanılan bir parça uzadığında $D$ ondan sonraki parçaları kaydırır. $M_w$'nin tablosu kopyalanmaz, çünkü girdi şeridinde $w$'nin başında durur. Bu yüzden $D$'nin girdi kafası, tablo ile $M_w$'nin okuduğu harf arasında gidip gelir. Bunun için $D$, $M_w$'nin girdi kafasının konumunu ikili yazılışıyla tutar. Bir başka şerit, benzetilen adımları ikili tabanda sayar.

1. $M_w$ durursa $D$ karşıt cevabı verir.
2. Benzetim $g(n)$ işaretli hücreden fazlasını gerektirirse $D$ reddeder.
3. Sayaç $(n + 2) \, 2^{g(n)}$'ye ulaşırsa $D$ reddeder.

İki sayaç en çok $\ell(n + 2) + \ell(n + 2) + g(n) + 1$ hücre gerektirir. Demek ki $D$ her girdi üzerinde durur ve $O(g(n))$ alanı kullanır; ayrıca $B \in \mathrm{SPACE}(g)$ olur.

*Daha az alanlı hiçbir makine $B$'ye karar vermez.* $M$'nin $B$'ye $c_0 \, f(n)$ alanında karar verdiğini varsayalım. $u$ onun betimlemesi olsun. Her $j \geq 0$ için $w = u10^j$ kelimesi, $M$'nin $n = |u| + 1 + j$ uzunluğunda bir kodudur. Benzetim, $M$'nin her hücresi için aynı sayıda sembol kullanır ve bu sayı yalnızca $u$'ya bağlıdır. Bu yüzden en çok $c_u \, (f(n) + 1)$ hücre gerektirir; burada $c_u$, $j$'ye bağlı değildir. Ayrıca @lem:spcx-configurations gereğince $M$, $w$ üzerinde $(n + 2) \, 2^{c c_0 f(n)}$'den az adımdan sonra durur. $f(n) = o(g(n))$ ve $g(n) \to \infty$ olduğundan, en az bir $j$ için hem $c_u (f(n) + 1)$ hem de $c \, c_0 \, f(n)$, $g(n)$'den küçüktür. Bu $j$ için 2 ve 3 numaralı durumlar ortaya çıkmaz, bu yüzden $D$, $w$'yi ancak ve ancak $M$, $w$'yi reddediyorsa kabul eder. Ama $D$ ve $M$ aynı kümeye karar verir, bu bir çelişkidir.
:::

::: corollary cor:spcx-l-pspace (L, PSPACE değildir) {lean="none: Mathlib has no space classes"}
$\mathrm{L} \subsetneq \mathrm{PSPACE}$. Ayrıca bütün $1 \leq a < b$ tam sayıları için $\mathrm{SPACE}(n^a) \subsetneq \mathrm{SPACE}(n^b)$ olur.
:::

::: proof
$\log n = o(n)$ ve $n^a = o(n^b)$'dir; $n$ ve $n^b$ de, $0$ yerine $1$ alınarak, alanda kurulabilir. Demek ki $\mathrm{L} \subsetneq \mathrm{SPACE}(n) \subseteq \mathrm{PSPACE}$ olur.
:::

Demek ki @eq:spcx-chain zincirinde $\mathrm{L}$ ile $\mathrm{PSPACE}$ arasındaki kapsamalardan en az biri kesin kapsamadır. Hangisi olduğu bilinmiyor (@fig:spcx-classes).

Bu kısmın ispatları ile @thm:spcx-savitch ve @thm:spcx-immerman-szelepcsenyi ispatları, bir makineyi yalnızca adımları ve konfigürasyonları aracılığıyla kullanır. Sorular için kullanılan şeridin hücreleri alandan sayıldığında, bütün makineler aynı kâhini alırsa bu ispatlar doğru kalır. Böyle bir ispatın *görelileştiği* söylenir. @thm:spcx-tqbf ve @thm:spcx-williams ispatları ise bu hâlleriyle görelileşmez. Orada bir adım yalnızca birkaç hücreye bağlı olmalıdır, ama bir kâhine sorulan soru uzun olabilir. Aynı nedenle kâhinleri yalnızca polinom alanla ya da daha fazlasıyla kullanırız.

::: check chk:spcx-classes
1. Bir makine her girdi üzerinde en çok $10$ hücre kullanıyor ve her girdi üzerinde duruyor. Zamanının $O(n)$ olduğunu gösterin.
2. @thm:spcx-hierarchy ispatında $D$ neden $M_w$'nin adımlarını saymak zorundadır?
3. $\mathrm{SPACE}(n) \neq \mathrm{SPACE}(n^2)$ olduğunu biliyoruz. Bu neden $\mathrm{P} \neq \mathrm{PSPACE}$ olduğunu göstermez?
:::
