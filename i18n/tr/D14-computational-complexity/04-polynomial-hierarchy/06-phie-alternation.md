---
title: Almaşma
source: content/D14-computational-complexity/04-polynomial-hierarchy/06-phie-alternation.md
source_hash: "faa0b3c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Nondeterministik bir makine, makinenin kabul etmesini isteyen bir oyuncu adına tahminler yapar. Almaşık bir makine, makinenin reddetmesini isteyen ikinci bir oyuncu adına da tahminler yapar.

## Almaşık makineler

::: definition def:phie-alternating (Almaşık makine) {lean="none: Mathlib has no such machines"}
*Almaşık makine*, @def:tihi-ntime tanımındaki gibi, iki geçiş fonksiyonu $\delta_0$ ve $\delta_1$ olan ve $q_{\mathrm{acc}}$ ile $q_{\mathrm{rej}}$ dışındaki durumları *varlıksal* ve *evrensel* durumlara ayrılmış nondeterministik bir makinedir. Bir $x$ girdisinde bir konfigürasyonun *çocukları*, $\delta_0$ ile ve $\delta_1$ ile atılan bir adımdan sonraki konfigürasyonlardır. *Kabul eden konfigürasyonlar* kümesi, şu üç özelliği taşıyan en küçük $\mathcal{A}$ konfigürasyon kümesidir:

1. durumu $q_{\mathrm{acc}}$ olan her konfigürasyon $\mathcal{A}$ içindedir;
2. durumu varlıksal olan bir konfigürasyon, çocuklarından en az biri $\mathcal{A}$ içindeyse $\mathcal{A}$ içindedir;
3. durumu evrensel olan bir konfigürasyon, her iki çocuğu da $\mathcal{A}$ içindeyse $\mathcal{A}$ içindedir.

Başlangıç konfigürasyonu $\mathcal{A}$ içindeyse makine $x$'i *kabul eder*. Uzunluğu $n$ olan her girdide her yol en çok $T(n)$ adımda duruyorsa makine *$T$ zamanını kullanır*. Her yol duruyor ve çalışma şeritlerinin en çok $S(n)$ hücresini ziyaret ediyorsa makine *$S$ alanını kullanır*. $\mathrm{ATIME}(T)$ ve $\mathrm{ASPACE}(S)$, bir $c$ sabiti için, almaşık bir makinenin sırasıyla $c \, T$ zamanında ve $c \, S$ alanında karar verdiği kümelerin sınıflarıdır. Şu tanımları yapalım:
$$ \mathrm{AP} = \bigcup_{k \geq 1} \mathrm{ATIME}(n^k) , \qquad \mathrm{AL} = \mathrm{ASPACE}(\log n) , \qquad \mathrm{APSPACE} = \bigcup_{k \geq 1} \mathrm{ASPACE}(n^k) . $$
:::

Bu makineye [[alternating-turing-machine|**almaşık Turing makinesi**]] (alternating Turing machine) denir (@chandrakozenstockmeyer1981). En küçük küme vardır: üç özelliği taşıyan bütün kümelerin kesişimidir. Bütün durumlar varlıksalsa makine ancak ve ancak en az bir yol $q_{\mathrm{acc}}$ durumunda bitiyorsa kabul eder. Bütün yollar duruyorsa $x$ üzerindeki çalışmalar sonlu bir ağaç oluşturur ve $\mathcal{A}$ yapraklardan yukarıya doğru hesaplanır.

::: example ex:phie-mod-three (Sayısı 3 ile bölünen birler, logaritmik alanda)
$A$, içindeki birlerin sayısı $3$ ile bölünen kelimelerin kümesi olsun. Almaşık bir makine $(i, j, r)$ *iddiaları* ile çalışır: “$x_i \cdots x_{j-1}$ harfleri, $3$ modülüne göre $r$ tane bir içerir”. Makine $(1, n + 1, 0)$ iddiasıyla başlar. $j \leq i + 1$ olan bir iddia için $x_i$ harfini okur, $j = i$ ise hiçbir harf okumaz ve iddia doğruysa kabul eder. Aksi hâlde $h = \lfloor (i + j)/2 \rfloor$ olsun. Makine varlıksal bir durumda $r_1 \in \{0, 1, 2\}$ değerini tahmin eder ve evrensel bir durumda $(i, h, r_1)$ ve $(h, j, r - r_1 \bmod 3)$ iddialarından birini seçer.

Çalışma şeritleri $i$, $j$, $h$ ve $r$ değerlerini tutar, bu da $O(\log n)$ hücre eder. $j - i$ üzerinden tümevarımla, $(i, j, r)$ iddiası ancak ve ancak doğruysa kabul edilir. İddia doğruysa $r_1$'in gerçek değeri her iki yeni iddiayı da doğru yapar. İddia yanlışsa $r_1$'in her değeri en az bir yeni iddiayı yanlış yapar. @fig:phie-alternation, $x = 1011$ için ağacı gösterir.
:::

::: figure fig:phie-alternation {fig=d14-phie-alternation width=0.95}
@ex:phie-mod-three örneğinin $x = 1011$ için oyun ağacı. Ağaç yalnızca doğru tahminleri gösterir ve bütün yapraklar kabul eder, çünkü $1011$ içinde üç tane bir vardır.
:::

## Zaman ve alan

::: theorem thm:phie-alternation (Almaşma, zaman ve alan) {lean="none: Mathlib has no such machines"}
$T$ zaman kurulabilir olsun, $S$ de $S(n) \geq \log n$ koşulunu sağlayan, alanda kurulabilir bir fonksiyon olsun.

1. $\mathrm{ATIME}(T) \subseteq \mathrm{SPACE}(T)$.
2. $\mathrm{SPACE}(T) \subseteq \mathrm{ATIME}(T^2)$.
3. $\mathrm{ASPACE}(S) = \bigcup_{c \geq 1} \mathrm{DTIME}(2^{c \, S})$.
:::

@fig:phie-square, teoremi alışılmış sınıflar için gösterir. Zaman kurulabilir bir $T$ için $T(n) \geq n + 1$ olur (@def:tihi-constructible).

::: proof
*Madde 1.* $T(n)$ ve $S(n)$ yerine $T$ ve $S$ yazarız. Almaşık bir $M$ makinesi $A$'ya $c \, T$ zamanında karar versin. Deterministik bir $M'$ makinesi, $M$'nin $x$ üzerindeki ağacını yapraklardan yukarıya doğru, derinlik öncelikli olarak değerlendirir. Bir çalışma şeridi, başlangıçtan o anki düğüme kadar yapılan seçimlerin $b$ kelimesini ve $b$'nin her harfi için, işi bitmiş çocuğun değerini veren bir biti tutar. Bir düğümün konfigürasyonunu bulmak için $M'$, $M$'yi başlangıçtan itibaren $b$ seçimleriyle başka şeritlerde çalıştırır. Bu çalışma $O(T)$ hücre ziyaret eder ve $M'$ sonra bu hücreleri siler. Bir düğümün değeri bilindiğinde $M'$ düğümün ebeveynine geri döner ve değerleri varlıksal bir düğüm için “veya” ile, evrensel bir düğüm için “ve” ile birleştirir. Alan $O(T)$ olur.

*Madde 2.* Deterministik bir $M$ makinesi $A$'ya $c \, T$ alanında karar versin. $M$'nin kabul etmeden önce şeritlerini silmesini ve kafalarını $0$ hücresine götürmesini sağlayabiliriz; böylece tek bir kabul eden konfigürasyonu, $C_{\mathrm{acc}}$, olur. @thm:spcx-space-time ispatındaki gibi, $M$'nin $x$ üzerindeki bir konfigürasyonu hep aynı $m = O(T)$ uzunluğunda bir kelimedir; girdi kafasının konumu $\ell(n + 2) = O(T)$ harf gerektirir. @lem:spcx-configurations gereğince $M$, bir $i_0 = O(T)$ için en çok $2^{i_0}$ adımda durur. Almaşık $M'$ makinesi $T$, $m$ ve $i_0$ değerlerini $O(T)$ zamanında hesaplar ve @thm:spcx-savitch içindeki Reach yordamını almaşma ile çalıştırır:

Reach($C$, $D$, $i$): $i = 0$ ise, $C = D$ olduğunda ya da $C$ bir konfigürasyon olup $D$ ondan bir adımda elde edildiğinde kabul edin. $i > 0$ ise varlıksal durumlarda $m$ uzunluğunda bir $E$ kelimesi tahmin edin; sonra evrensel bir durumda $(C, E)$ ve $(E, D)$ arasında seçim yapın ve bu ikiliyle ve $i - 1$ ile devam edin.

$i$ üzerinden tümevarımla, $M'$ makinesi Reach($C$, $D$, $i$) noktasında ancak ve ancak $M$'nin $C$'den $D$'ye en çok $2^i$ adımlı bir yolu varsa kabul eder. Demek ki $M'$, Reach($C_{\mathrm{start}}$, $C_{\mathrm{acc}}$, $i_0$) noktasında ancak ve ancak $x \in A$ ise kabul eder. $i_0$ düzeyin her biri $O(m)$ zaman alır. Bir yaprakta $M'$, girdi kafasını $C$'deki konuma $O(n + m)$ zamanında götürür ve karşılaştırma yapar. Böylece her yol $O(T^2)$ adım içinde durur.

*Madde 3, $\subseteq$ kapsaması.* Almaşık bir $M$ makinesi $A$'ya $c_0 S$ alanında karar versin. $M$'nin $x$ üzerindeki konfigürasyonları hep aynı $m = O(S)$ uzunluğunda kelimelerdir; burada girdi kafasının konumu için $S \geq \log n$ kullanılır. @thm:spcx-space-time ispatındaki gibi, deterministik bir makine $M$'nin başlangıçtan ulaştığı en çok $2^m$ konfigürasyonu, her kaydın bütün çocuklarıyla birlikte listeler. $q_{\mathrm{acc}}$ durumundaki kayıtları işaretler. Sonra, bir tur yeni işaret vermeyene kadar, işaretli bir çocuğu olan her varlıksal kaydı ve iki çocuğu da işaretli olan her evrensel kaydı tekrar tekrar işaretler. Başlangıç işaretliyse kabul eder.

Üç kural gereğince işaretli kayıtlar $\mathcal{A}$ içindedir. Tersine, işaretli kayıtlar, listenin dışındaki bütün konfigürasyonlarla birlikte üç özelliği taşır, bu yüzden $\mathcal{A}$'nın her kaydı işaretlidir. En çok $2^m + 1$ tur vardır, her biri $2^{O(m)} + O(n)$ zaman alır ve $n \leq 2^{S + 1}$ olur. Demek ki zaman $2^{O(S)}$ olur.

*Madde 3, $\supseteq$ kapsaması.* Deterministik bir makine $A$'ya $2^{c S}$ zamanında karar versin. $c \geq 2$ alabiliriz. $S \geq 1$ ve $S \geq \log n$ olduğundan $c S \geq S + 1 \geq \ell(n)$ olur. Böylece $2^{c S} \geq n + 1$ olur ve @prop:tihi-one-tape, F5'teki türden, bir şeritli ve $A$'ya en çok $t_0 = 2^{2 c S + d}$ adımda karar veren bir $M$ makinesi verir; burada $d$ bir sabittir. $M$'nin çalışmasının bir *tablosu* vardır: $R(t, j)$ kaydı, $t$ adımdan sonra $j$ hücresindeki semboldür; kafa $j$ hücresindeyse kayıt durumu da içerir. Burada $0 \leq t \leq t_0$ ve $-t_0 \leq j \leq t_0$ olur ve durmuş bir çalışma olduğu gibi kalır. $0$ satırı, $0, \dots, n - 1$ hücrelerinde $x$'i tutar; kafa başlangıç durumunda $0$ hücresindedir. Her adım yalnızca kafanın altındaki hücreyi değiştirdiğinden ve kafayı bir hücre kaydırdığından, $M$'nin tablosuyla verilen ve şu eşitliği sağlayan bir $F$ fonksiyonu vardır:
$$ R(t, j) = F\big( R(t - 1, j - 1), \, R(t - 1, j), \, R(t - 1, j + 1) \big) , $$
burada aralığın dışındaki hücreler boş sayılır. Almaşık $M'$ makinesi $R(t, j) = v$ iddialarını denetler:

Check($t$, $j$, $v$): $t = 0$ ise $v$'yi $0$ satırıyla karşılaştırın, bunun için $0 \leq j < n$ olduğunda $x$'in $j$ hücresindeki harfini okuyun ve iddia doğruysa kabul edin. $t > 0$ ise varlıksal durumlarda $F(v_{-1}, v_0, v_1) = v$ olacak şekilde $v_{-1}, v_0, v_1$ kayıtlarını tahmin edin; sonra evrensel durumlarda $e \in \{-1, 0, 1\}$ seçin ve Check($t - 1$, $j + e$, $v_e$) ile devam edin.

$t$ üzerinden tümevarımla, Check($t$, $j$, $v$) ancak ve ancak $R(t, j) = v$ ise kabul edilir. İddia doğruysa gerçek kayıtlar üç yeni iddianın hepsini doğru yapar. İddia yanlışsa her tahmin gerçek kayıtlardan en az bir $e$ yerinde farklıdır, çünkü $F$'nin gerçek kayıtlardaki değeri $v$ değildir; bu $e$ için iddia yanlıştır. $M'$ önce bir $j$ hücresi ile, kafanın $M$'nin durduğu bir durumda bir $1$ üzerinde olduğu bir $v$ kaydı tahmin eder ve Check($t_0$, $j$, $v$) yordamını çalıştırır. Ancak ve ancak $M$ kafasının altında $1$ varken duruyorsa, yani $x \in A$ ise kabul eder. Çalışma şeritleri $t$ ve $j$ değerlerini ikili yazımla ve birkaç kaydı tutar, bu da $O(S)$ hücre eder. $S$ alanda kurulabilir olduğundan $M'$, $t_0$ değerini de bu alanda hesaplar. $t$ azaldığından her yol durur.
:::

::: corollary cor:phie-ap (Almaşık sınıflar) {lean="none: Mathlib has no such machines"}
$\mathrm{AP} = \mathrm{PSPACE}$, $\mathrm{AL} = \mathrm{P}$ ve $\mathrm{APSPACE} = \mathrm{EXP}$ olur.
:::

::: proof
@prop:tihi-constructible ispatındaki gibi, $T(n) = n^k + 1$ fonksiyonları zaman kurulabilirdir ve bütün $k$ değerleri için Madde 1 ve 2, $\mathrm{AP} = \mathrm{PSPACE}$ eşitliğini verir. $S(n) = \ell(n)$ ile Madde 3, $\mathrm{AL} = \bigcup_c \mathrm{DTIME}(2^{c \ell(n)})$ eşitliğini verir ve $n \geq 1$ için $n^c < 2^{c \ell(n)} \leq (2n)^c$ olur, bu yüzden bu sınıf $\mathrm{P}$'dir. $S(n) = n^k + 1$ ile Madde 3, $\mathrm{DTIME}(2^{c n^k})$ sınıflarının $c$ ve $k$ üzerinden birleşimini verir, bu da $\mathrm{EXP}$'tir (@def:tihi-exp).
:::

::: figure fig:phie-square {fig=d14-phie-square width=0.85}
Bir ok, bir sınıfın makinelerine almaşma ekler.
:::

::: remark rem:phie-blocks (Durum blokları olarak niceleyici blokları)
Bir küme ancak ve ancak almaşık bir makine ona polinom zamanda, her yol varlıksal durumlarda başlayacak ve varlıksal ile evrensel durumlar arasında en çok $k - 1$ kez geçiş yapacak şekilde karar veriyorsa $\Sigma_k^p$ içindedir. Bir yön, $y_i$ kelimelerini sırayla tahmin eder. Öteki yön için $y_i$, $i$ bloğundaki seçimlerin zaman sınırına kadar doldurulmuş kelimesidir.
:::

::: check chk:phie-alternation
1. @ex:phie-mod-three örneğinde, $x = 1101$ girdisinde, varlıksal düğüm $r_1 = 2$ tahminini yaparsa ilk evrensel düğüm neyi denetler? $(1, 5, 0)$ iddiası kabul edilir mi?
2. İspatın 2. maddesinde makinenin neden bir yığına ihtiyacı yoktur, oysa Savitch'in yordamının vardır?
3. @thm:phie-alternation teoreminin hangi maddesi $\mathrm{PSPACE} \subseteq \mathrm{AP}$ kapsamasını verir ve bunu hangi $T$ fonksiyonuyla yapar?
:::
