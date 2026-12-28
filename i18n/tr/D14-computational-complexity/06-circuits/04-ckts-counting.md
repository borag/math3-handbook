---
title: Devreleri saymak
source: content/D14-computational-complexity/06-circuits/04-ckts-counting.md
source_hash: "11c92d53"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n$ değişkenli $2^{2^n}$ Boole fonksiyonu vardır. Az kapılı bir devrenin kısa bir betimlemesi vardır, dolayısıyla böyle devreler çok daha azdır. C. E. Shannon sonucu 1949'da çıkardı [@shannon1949a]: fonksiyonların çoğuna çok sayıda kapı gerekir.

## Fonksiyonların çoğu zordur

::: theorem thm:ckts-shannon (Shannon) {lean="none: Mathlib has no Boolean circuits; @exr:ckts-lean proves the abstract count"}
$n \geq 6$ olsun. $n$ değişkenli bütün Boole fonksiyonlarının yarısından fazlasının büyüklüğü $\dfrac{2^n}{2n}$'den büyüktür.
:::

::: proof
$S = \lfloor 2^n / (2n) \rfloor$ olsun, dolayısıyla $S \geq 5$ olur. Büyüklüğü en çok $S$ olan bir fonksiyonun, tam olarak $S$ kapılı ve çıktısı son kapı olan bir devresi de vardır. Bunu görmek için çıktı kapısından sonraki bütün kapıları silin ve sonra öne kullanılmayan kapılar koyun. Çıktı bir sabit ya da bir girdiyse son kapı onu kopyalasın.

$i$. kapının $16$ olası tipi vardır ve iki düğümünün her biri $2 + n + (i - 1) = n + 1 + i$ düğümden biridir. Demek ki büyüklüğü en çok $S$ olan fonksiyonların sayısı en çok şudur:
$$ N(n, S) = \prod_{i=1}^{S} 16 \, (n + 1 + i)^2 . $$ {#eq:ckts-count}
$n \geq 6$ için $n + 1 \leq \frac{7}{64} 2^n$ ve $S \leq \frac{1}{12} 2^n$ olur, dolayısıyla $n + 1 + S < \frac15 2^n$ olur. @eq:ckts-count içindeki her çarpan $16 \cdot 2^{2n} / 25 < 2^{2n - 0.6}$'dan küçüktür. Böylece
$$ \log N(n, S) \leq \frac{2^n}{2n} (2n - 0.6) = 2^n - 0.3 \cdot \frac{2^n}{n} \leq 2^n - 3.2 , $$
çünkü $2^n / n \geq 64 / 6$'dır. Demek ki $N(n, S)$, $2^{2^n}$'nin yarısından küçüktür.
:::

::: example ex:ckts-count (Altı değişken ve yüz değişken)
$n = 6$ için teoremin sınırı $64 / 12$'dir, dolayısıyla $S = 5$ olur. O zaman $N(6, 5) = 9\,471\,369\,255\,321\,600 \approx 9.5 \cdot 10^{15}$ olur. Bu, $8, 9, 10, 11, 12$ sayılarının kareleri ile $16^5$'in çarpımıdır. $2^{64} \approx 1.8 \cdot 10^{19}$ fonksiyon vardır. Demek ki her $1900$ fonksiyonda birden daha azının beş kapılı bir devresi vardır. Altı kapıyla sayım hiçbir şey vermez, çünkü $N(6, 6) \approx 2.6 \cdot 10^{19}$ sayısı $2^{64}$'ten büyüktür.

$n = 100$ için fonksiyonların çoğuna $2^{100} / 200 > 6 \cdot 10^{27}$'den fazla kapı gerekir. Bütün değerlerin bir tablosunun eleman sayısı bunun yalnızca $200$ katıdır. @fig:ckts-count, $n = 10$ için iki sayıyı gösterir.
:::

::: figure fig:ckts-count {fig=d14-ckts-count width=0.8}
$\log 2^{2^{10}} = 1024$ ile karşılaştırmalı olarak, $s$ kapı için $\log N(10, s)$ sayısı. $s = \lfloor 2^{10} / 20 \rfloor = 51$ için sayım çizginin çok altındadır. $s = 70$'ten başlayarak sayım, fonksiyonların sayısından büyüktür.
:::

## Her fonksiyonun yaklaşık bu büyüklükte bir devresi vardır

Bir fonksiyon, $f(x) = 1$ olan her $x$ için bir tane olmak üzere, en çok $2^n$ terimin tikel evetlemesidir. Bu devrenin yaklaşık $n 2^n$'ye kadar kapısı vardır. Buradan bir $n^2$ çarpanı tasarruf edilebilir.

::: proposition prop:ckts-upper (Bütün fonksiyonlar için bir üst sınır) {lean="none: Mathlib has no Boolean circuits"}
$n \geq 1$ değişkenli her Boole fonksiyonunun büyüklüğü en çok $13 \cdot 2^n / n$'dir.
:::

::: proof
Fikir, birkaç değişkenin bütün fonksiyonlarını bir kez hesaplamak ve onları birçok kez kullanmaktır.

$n = 1$ için bir kapı yeter, $n = 3$ için ise dört kapı yeter (@sec:ckts-opening). $n = 2$ ya da $n \geq 4$ olsun ve $k \geq 0$, $\frac n4 < 2^k \leq \frac n2$ olan tam sayı olsun.

*$x_1, \dots, x_k$'nin bütün fonksiyonları.* Sabitler ve değişkenlerle başlayın ve $x_1, \dots, x_k$'nin yeni bir fonksiyonunu verdiği sürece bir kapı ekleyin. Her fonksiyonun bir devresi vardır, dolayısıyla süreç ancak $2^{2^k}$ fonksiyonun hepsi elde edildiğinde durur. Bu, $2^{2^k} \leq 2^{n/2}$'den az kapı alır.

*Seçim.* $(x_{k+1}, \dots, x_n)$'nin $2^{n-k}$ değerinin her biri için $f$ fonksiyonu, $x_1, \dots, x_k$'nin zaten elde edilmiş bir fonksiyonu olur. $x_n$ değişkeni iki değer, $a$ ve $b$, arasında $(x_n \wedge a) \vee (\neg x_n \wedge b)$ ile seçim yapar; bunun üç kapısı vardır. Böyle $2^{n-k} - 1$ seçimli bir tam ikili ağaç $f(x)$'i verir. Bu, $3 \cdot 2^{n-k} < 12 \cdot 2^n / n$'den az kapı alır.

$n = 2$ için ve $n \geq 4$ için $n \leq 2^{n/2}$, dolayısıyla $2^{n/2} \leq 2^n / n$ olur. Toplam $13 \cdot 2^n / n$'den küçüktür.
:::

O. B. Lupanov en iyi sabiti buldu [@lupanov1958].

::: theorem thm:ckts-lupanov (Lupanov) {lean="none: stated only; Mathlib has no Boolean circuits"}
$\varepsilon_n \to 0$ olan öyle $\varepsilon_n$ sayıları vardır ki $n \geq 1$ değişkenli her Boole fonksiyonunun büyüklüğü en çok $(1 + \varepsilon_n) \, 2^n / n$'dir.
:::

Yalnızca fikri betimliyoruz. $f$'nin değerlerini, $k = \lceil 3 \log n \rceil$ olmak üzere, $(x_1, \dots, x_k)$ için $2^k$ satırlı ve öbür değişkenler için $2^{n-k}$ sütunlu bir tablo olarak yazın. Satırları $s = \lceil n - 5 \log n \rceil$ satırlık şeritlere kesin. Bir şeritte bir sütun yalnızca $2^s$ desenden birini taşır. Bu yüzden her şerit ve her desen için, $x_1, \dots, x_k$ üzerinde bir devre bu desendeki bütün sütunlar için yeter. Kalan kapılar hangi sütunların hangi deseni taşıdığını söyler. Bu, her şerit ve her sütun için bir $\vee$ kapısı, toplam yaklaşık $\frac{2^k}{s} \cdot 2^{n-k} \approx \frac{2^n}{n}$ kapıdır. Bütün öbür parçalara yalnızca $O(2^n / n^2)$ kapı gerekir.

::: example ex:ckts-lupanov (Dört değişken için şeritler)
$(2x_1 + x_2) + (2x_3 + x_4)$ bir asal sayıysa $f(x) = 1$ olsun. Tablonun satırları $0011$, $0110$, $1101$ ve $1010$'dur (@fig:ckts-lupanov). İki satırlık şeritler alın. Alttaki şeritte $01$ ve $11$ sütunlarının deseni aynıdır: üstte $1$, altta $0$. Bu desen $x_1 = 1$, $x_2 = 0$ satırının yerini tutar ve iki sütun birlikte $x_4 = 1$ koşuludur. Demek ki $f$'nin bu parçası $(x_1 \wedge \neg x_2) \wedge x_4$'tür ve iki sütun için bir kez öderiz.
:::

::: figure fig:ckts-lupanov {fig=d14-ckts-lupanov width=0.7}
@ex:ckts-lupanov içindeki fonksiyonun iki şeride kesilmiş tablosu. Alttaki şeritte iki sütunun deseni aynıdır.
:::

## Bütün büyüklükler ortaya çıkar

::: theorem thm:ckts-size-hierarchy (Büyüklük hiyerarşisi) {lean="none: Mathlib has no Boolean circuits"}
$n \geq 1$ olsun ve $S_n$, $n$ değişkenli bir Boole fonksiyonunun en büyük büyüklüğü olsun. $0 \leq s < S_n$ olan her $s$ tam sayısı için, büyüklüğü $s$'den büyük ve en çok $s + n$ olan, $n$ değişkenli bir $f$ fonksiyonu vardır.
:::

::: proof
$h$, büyüklüğü $S_n$ olan bir fonksiyon olsun. Büyüklüğü $0$ olan $0$ sabitiyle başlayın ve $h$'yi elde edene kadar değerleri birbiri ardına $0$'dan $1$'e değiştirin. $f$, $a$ noktasında değişirse yeni fonksiyon $f \vee m$'dir; burada $m$ yalnızca $a$'da $1$'dir. $m$ fonksiyonu, $n$ değişkenin ya da değillemenin tümel evetlemesidir. Değillemeler sonraki kapıların parçasıdır. Demek ki $m$ ile son $\vee$ birlikte, $f$'ninkilere ek olarak en çok $n$ kapı ister.

Böylece büyüklük her adımda en çok $n$ büyür. Bu dizide büyüklüğü $s$'den büyük olan ilk fonksiyonu alın. Bir öncekinin büyüklüğü en çok $s$'dir, dolayısıyla bu fonksiyonun büyüklüğü en çok $s + n$'dir.
:::

## Adını verebileceğimiz bir fonksiyon

@thm:ckts-shannon gereğince zor fonksiyonlar her yerdedir, ama sayım bir tanesini göstermez. $n$ değişkeninin hepsine bağlı olan bir fonksiyon için $n - 1$ kapı zorunludur (@exr:ckts-all-variables). @cor:ckts-lower-bound yoluyla $\mathrm{P} \neq \mathrm{NP}$'nin bir ispatı, $\mathrm{NP}$ içinde büyüklüğü her polinomdan daha hızlı büyüyen bir küme ister.

J. Li ve T. Yang 2022'de, polinom zamanda hesaplanabilen belirli bir fonksiyonun $3.1 \, n - o(n)$ kapı gerektirdiğini ispatladı [@liyang2022]. Bu, bir sabit çarpı $n$'dir, oysa yukarıdaki sonuç her polinomdan fazlasını ister. 25 Ekim 2026 tarihli ve 25 Aralık 2026'da hakem incelemesinden geçmemiş bir ön baskıda OpenAI, $n$ değişkenli $\mathrm{3SAT}$ için $2^{o(n)}$ zamanda çalışan bir algoritma iddia ediyor [@openai2026an]. Bunun, $\mathrm{NP}$'den bir kâhinle $\mathrm{E}$ içinde olan ve her $c$ sabiti ve sonsuz sayıda $n$ için $c \, n$'den fazla kapı gerektiren bir küme verdiği söyleniyor.

::: check chk:ckts-counting
1. @thm:ckts-shannon teoreminin ispatı, çıktının son kapı olduğunu nerede kullanır?
2. @prop:ckts-upper önermesinin ispatı $n = 20$ için hangi $k$ tam sayısını alır? $2^{2^k}$ ile $2^{n-k}$'yi karşılaştırın.
3. @sec:ckts-opening gereğince $S_3 = 4$'tür. $n = 3$ ve $s = 3$ için @thm:ckts-size-hierarchy ne söyler?
:::
