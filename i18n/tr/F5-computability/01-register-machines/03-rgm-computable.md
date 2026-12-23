---
title: Kısmi fonksiyonlar ve hesaplanabilir fonksiyonlar
source: content/F5-computability/01-register-machines/03-rgm-computable.md
source_hash: "e4a4a1ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir program, çalışması durduğunda bir girdiyi bir çıktıya dönüştürür, sonsuza kadar çalıştığında ise hiçbir şeye dönüştürmez. Bu yüzden bir programın hesapladığı doğal nesne, bazı girdilerde tanımsız olabilen bir fonksiyondur. Bu kısımda bu tür fonksiyonlara ad veriyoruz, bir programın ne zaman böyle bir fonksiyonu hesapladığını tanımlıyoruz ve okul aritmetiği için programlar yazıyoruz.

## Kısmi fonksiyonlar

::: definition def:rgm-partial-function (Kısmi fonksiyon)
$A$ ve $B$ birer küme olsun. $A$'nın bir $\operatorname{dom} f$ alt kümesinden $B$'ye giden bir $f$ fonksiyonuna $A$'dan $B$'ye bir **kısmi fonksiyon** (partial function) denir ve $f \colon A \rightharpoonup B$ diye yazılır. $\operatorname{dom} f$ kümesine $f$'nin *tanım kümesi* denir. $a \in A$ için, $a \in \operatorname{dom} f$ ise $f(a) \downarrow$ yazarız ve $f(a)$'nın *tanımlı* olduğunu söyleriz. Aksi durumda $f(a) \uparrow$ yazarız ve $f(a)$'nın *tanımsız* olduğunu söyleriz. $\operatorname{dom} f = A$ ise kısmi fonksiyona *tam* denir.
:::

::: lean def:rgm-partial-function
:::

Tam bir fonksiyon, F1 anlamında bir fonksiyondur ve her fonksiyon bir kısmi fonksiyondur. Tanım kümesi boş olan boş fonksiyon da bir kısmi fonksiyondur. Kısmi fonksiyonlardan kurulmuş iki ifade için, ya ikisi de tanımsızsa ya da ikisi de tanımlı ve eşitse $e_1 \simeq e_2$ yazarız. Yani $f \simeq g$, $f$ ile $g$'nin tanım kümelerinin aynı olduğu ve bu kümede uyuştukları anlamına gelir. $f(g(a))$ gibi bir bileşke, $g(a)$ tanımlıysa ve $f$, $g(a)$'da tanımlıysa tanımlıdır. Aksi durumda tanımsızdır.

## Hesaplanabilir fonksiyonlar

Girdi sayısı olarak seçilen her $k$ için her program bir kısmi fonksiyon verir.

::: definition def:rgm-computable (Hesaplanabilir fonksiyon)
$P$ bir program ve $k \ge 0$ olsun. $P$'nin *hesapladığı* $\varphi^{(k)}_P \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ kısmi fonksiyonu, $P$'nin $x_1, \dots, x_k$ girdisi üzerindeki çalışması duruyorsa $(x_1, \dots, x_k)$ noktasında tanımlıdır. Oradaki değeri, çalışmanın sonunda $R_0$ içindeki sayıdır.

$f = \varphi^{(k)}_P$ olacak biçimde bir $P$ programı varsa, $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ kısmi fonksiyonuna **hesaplanabilir fonksiyon** (computable function) denir. O zaman $P$'nin $f$'yi *hesapladığını* söyleriz.
:::

::: lean def:rgm-computable
:::

Demek ki $P$'nin $f$'yi hesaplaması, her $x$ girdisi için iki şeyin doğru olması demektir: $x$ üzerindeki çalışma ancak ve ancak $f(x)$ tanımlıysa durur ve durduğunda $R_0$ içinde $f(x)$ bulunur. Bir tam fonksiyon, her girdide doğru değerle duran bir program varsa hesaplanabilirdir. Hesaplanabilir fonksiyonlara kısmi hesaplanabilir fonksiyonlar da denir ve bazı kitaplar, Bölüm 4'ün açıkladığı bir nedenle, onlara kısmi özyinelemeli fonksiyonlar der. $k$ belli olduğunda $\varphi^{(k)}_P$ yerine $\varphi_P$ yazarız.

Her program, her $k$ için $k$ argümanlı tek bir kısmi fonksiyon hesaplar ve birçok program aynı fonksiyonu hesaplar. @eq:rgm-add ile verilen Add, @prop:rgm-add gereğince $(x, y) \mapsto x + y$ fonksiyonunu hesaplar. Loop programı her $k$ için boş fonksiyonu hesaplar. Boş program ve $\mathrm{halt}$ programı $0$ sabit fonksiyonunu hesaplar. $\mathrm{inc}(0), \mathrm{halt}$ programı $1$ sabit fonksiyonunu hesaplar.

## Çarpma

$xy$ çarpımı, $y$'nin $x$ kez toplanmasıdır. Mult programı, $x$'in her birimi için $R_0$'a bir kez $y$ ekler. $y$'yi ekleyip saklamak için $R_2$'yi hem $R_0$'a hem $R_3$'e taşır, sonra $R_3$'ü yeniden $R_2$'ye taşır. 4. yazmaç hiçbir zaman artırılmaz, bu yüzden $\mathrm{dec}(4, k)$ “$k$'ye git” demektir.

$$ \begin{array}{llcll} 1 & \mathrm{dec}(1, 9) & \quad & 6 & \mathrm{dec}(3, 1) \\ 2 & \mathrm{dec}(2, 6) & & 7 & \mathrm{inc}(2) \\ 3 & \mathrm{inc}(0) & & 8 & \mathrm{dec}(4, 6) \\ 4 & \mathrm{inc}(3) & & 9 & \mathrm{halt} \\ 5 & \mathrm{dec}(4, 2) & & & \end{array} $$ {#eq:rgm-mult}

Atlamalı bir komut listesini okumak zordur. Akış şeması aynı programı kutular ve oklarla çizer. @fig:rgm-flowchart, Mult programının akış şemasıdır.

::: figure fig:rgm-flowchart {fig=f5-rgm-flowchart width=0.95}
Mult programının akış şeması. Bir test kutusu bir yazmacın $0$ tutup tutmadığını sorar. “Hayır” oku yazmaçtan $1$ çıkarır. Soldaki iç döngü $R_2$'yi $R_0$'a ve $R_3$'e taşır, sağdaki iç döngü $R_3$'ü yeniden $R_2$'ye taşır ve dış döngü $R_1$'in her birimi için bir kez çalışır. Küçük sayılar, her kutunun karşılık geldiği komutlardır.
:::

::: proposition prop:rgm-mult (Çarpma) {lean="none: the proof follows a run of the program step by step, and it is long"}
Her $x, y$ girdisinde, @eq:rgm-mult ile verilen Mult programı $x(7y + 3) + 1$ adım sonra, $R_0$ içinde $xy$ ile durur.
:::

::: proof
$b > 0$ olmak üzere $(1; a, b, y, 0, 0)$ konfigürasyonundan başlayan çalışmanın $7y + 3$ adım sonra $(1; a + y, b - 1, y, 0, 0)$ konfigürasyonuna ulaştığını gösteriyoruz. 1. komut $R_1$'den $1$ çıkarır, bu $1$ adımdır. 2'den 5'e kadar olan komutların döngüsü $y$ kez çalışır ve $4$ adımlık her tur $R_2$'den bir birimi $R_0$'a ve $R_3$'e taşır. Sonra 2. komut $R_2 = 0$ bulur ve 6'ya atlar, bu $1$ adımdır. Şimdi $R_0 = a + y$, $R_2 = 0$ ve $R_3 = y$ olur. 6'dan 8'e kadar olan komutların döngüsü $y$ kez çalışır ve $3$ adımlık her tur $R_3$'ten bir birimi yeniden $R_2$'ye taşır. Sonra 6. komut $R_3 = 0$ bulur ve 1'e atlar, bu $1$ adımdır. Toplam $1 + 4y + 1 + 3y + 1 = 7y + 3$ olur.

Tur sayısı üzerinden tümevarımla, çalışma $x(7y + 3)$ adım sonra $(1; xy, 0, y, 0, 0)$ konfigürasyonuna ulaşır. Sonra 1. komut $R_1 = 0$ bulur ve halt komutu olan 9'a atlar.
:::

$3, 4$ girdisinde çalışma $3 \cdot 31 + 1 = 94$ adım sürer ve $12$ verir. Adım sayısı $7xy$ gibi artar, bu da girdilerin ondalık yazılışının boyutundan çok daha hızlıdır. Hız bu bölümde rol oynamaz. Bir fonksiyonu hesaplayan program, ne kadar yavaş çalışırsa çalışsın yeterince iyidir ve Bölüm 14 hıza geri dönecektir.

Aynı fikir, $x \ge y$ olduğunda $x - y$, aksi hâlde $0$ olan $x \mathbin{\dot -} y$ kesik çıkarma fonksiyonunu verir. Paketteki Monus programı önce $R_2$'nin her birimi için $R_1$'den bir birim alır, sonra $R_1$'in kalanını $R_0$'a taşır. $5, 2$ girdisinde $17$ adım sonra $3$ ile durur.

## Kalanlı bölme

$x \in \mathbb{N}$ ve $y \ge 1$ için kalanlı bölme, $x = qy + s$ ve $s < y$ koşulunu sağlayan $q, s \in \mathbb{N}$ sayılarını verir; böyle yalnızca bir ikili vardır. Div programı $x$'in birimlerini $y$'lik turlarla sayar. Her turda $R_2$'nin birimlerini birer birer $R_3$'e taşır ve her biri için $R_1$'den bir birim alır. $R_2$ bittiğinde bir tur tamamlanmıştır: $R_0$'a $1$ ekler ve $R_3$'ü yeniden $R_2$'ye taşır. $R_1$ önce biterse, $R_3$ son, tamamlanmamış turun birimlerini tutar ve bunlar kalandır.

$$ \begin{array}{llcll} 1 & \mathrm{dec}(2, 5) & \quad & 6 & \mathrm{dec}(3, 1) \\ 2 & \mathrm{dec}(1, 9) & & 7 & \mathrm{inc}(2) \\ 3 & \mathrm{inc}(3) & & 8 & \mathrm{dec}(4, 6) \\ 4 & \mathrm{dec}(4, 1) & & 9 & \mathrm{halt} \\ 5 & \mathrm{inc}(0) & & & \end{array} $$ {#eq:rgm-div}

::: proposition prop:rgm-div (Bölme) {lean="none: the proof follows a run of the program step by step, and it is long"}
$x, y \in \mathbb{N}$ olsun. $y \ge 1$ ise, @eq:rgm-div ile verilen Div programının $x, y$ üzerindeki çalışması, $R_0$ içinde $x$'in $y$'ye bölümü $q$ ve $R_3$ içinde kalan $s$ ile durur. $y = 0$ ise çalışma hiç durmaz. Yani Div, $y = 0$ iken tanımsız olan $(x, y) \mapsto \lfloor x / y \rfloor$ kısmi fonksiyonunu hesaplar.
:::

::: proof
$y \ge 1$ olsun. Çalışma 1. komutta olduğu her seferde, $s \le y$ ve $qy + s \le x$ olan $q$ ve $s$ sayılarının bulunduğunu ve yazmaçların şunları tuttuğunu iddia ediyoruz:
$$ R_0 = q, \quad R_1 = x - (qy + s), \quad R_2 = y - s, \quad R_3 = s, \quad R_4 = 0. $$
Başlangıçta bu, $q = s = 0$ ile doğrudur. Bunun 1. komutta doğru olduğunu varsayalım. $R_2 > 0$ ise, yani $s < y$ ise, 1. komut $R_2$'den çıkarır. Şimdi $R_1 > 0$ ise, 2'den 4'e kadar olan komutlar $R_1$'den çıkarır, $R_3$'e ekler ve 1'e döner. İddia, $s$ yerine $s + 1$ ile doğrudur. $R_1 = 0$ ise 2. komut halt komutuna atlar. $R_2 = 0$ ise, yani $s = y$ ise, 1. komut $R_0$'a $1$ ekleyen 5'e atlar. 6'dan 8'e kadar olan komutlar $R_3$'ü yeniden $R_2$'ye taşır ve sonra 1'e döner. İddia, $q$ ve $s$ yerine $q + 1$ ve $0$ ile doğrudur.

2\. komuttan her geçiş $R_1$'i azaltır ve $R_1$ $0$'ın altına inemez, bu yüzden çalışma durur. Çalışma 2. komutta $R_1 = 0$ ile durur, yani $x = qy + s$ olur. 1. komuttaki çıkarmadan sonra $R_2 = y - s - 1$ olduğundan $s < y$ elde edilir. Yani $q$ bölüm, $s$ kalandır ve ikisi $R_0$ ile $R_3$ içinde durur.

$y = 0$ olsun. Başlangıçta $R_2 = R_3 = 0$ olduğundan 1. komut 5'e atlar, $R_0$ $1$ kazanır ve 6. komut yeniden $R_2 = R_3 = 0$ ile 1'e geri atlar. Çalışma bu üç komutun çevresinde sonsuza kadar döner.
:::

@fig:rgm-division, $17, 5$ girdisinde yazmaçları izliyor. Çalışma $124$ adım sürer ve $17 = 3 \cdot 5 + 2$ ile $(9; 3, 0, 2, 2, 0)$ konfigürasyonunda biter. Paketin `TestStatedRuns` testi bu çalışmanın $125$ konfigürasyonunu kontrol eder. Paketin Rem programı Div'i çalıştırır, sonra $R_3$'ü $R_0$'a taşır. Böylece $x \bmod y$ kalanını hesaplar. $17, 5$ girdisinde $138$ adım sonra $2$ ile durur.

::: figure fig:rgm-division {fig=f5-rgm-division width=1.0}
Div programının $17, 5$ girdisindeki yazmaçları, $t$ adımına karşı. $R_1$ $17$'den geriye sayar. $R_2$ ve $R_3$ $5$'i ileri geri değiş tokuş eder: $R_2$ her bittiğinde $R_0$ $1$ kazanır ve $R_3$ yeniden $R_2$'ye boşalır. $t = 124$'te çalışma, $R_0$ içinde bölüm $3$ ve $R_3$ içinde kalan $2$ ile durur.
:::

Div'in $x, 0$ üzerindeki çalışması hiç durmaz ve hiçbir konfigürasyonu da tekrarlamaz, çünkü $R_0$ her üç adımda $1$ artar. Bu, @sec:rgm-machines kısmında söz verilen örnektir: tekrarlanan konfigürasyonlar için bir test, tek başına bir çalışmanın hiç durmadığını gösteremez. Başka bir testin gösterip gösteremeyeceği, Bölüm 6'daki durma problemidir.

::: check chk:rgm-computable
1. $\mathrm{dec}(1, 3), \mathrm{dec}(2, 2)$ programı bir argümanlı hangi kısmi fonksiyonu hesaplar? İki argümanlı hangisini?
2. Mult, $0, y$ girdisinde ve $x, 0$ girdisinde kaç adım sürer?
3. $x \mapsto x \mathbin{\dot -} 1$ tam mıdır? $(x, y) \mapsto \lfloor x / y \rfloor$, $\mathbb{N}^2$ üzerinde tam mıdır? $\mathbb{N} \times \{ 1, 2, 3, \dots \}$ üzerinde?
:::
