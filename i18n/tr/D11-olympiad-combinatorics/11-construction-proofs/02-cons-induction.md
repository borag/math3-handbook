---
title: Tümevarımsal yapılar
source: content/D11-olympiad-combinatorics/11-construction-proofs/02-cons-induction.md
source_hash: "7a58f6ee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tümevarımsal bir yapı, $n + 1$ için nesneyi $n$ için nesneden kurar. Nesnenin doğru olduğunun ispatı da aynı tümevarımı izler. Bu kısımda iki ikili kelime listesini bu yolla kuracağız. $d$ uzunluğunda bir ikili kelime, her biri 0 ya da 1 olan $d$ bitten oluşan bir dizgidir ve bunlardan $2^d$ tane vardır.

## Gray kodu

$d$ uzunluğundaki bütün ikili kelimeleri, her kelime bir sonrakinden tam olarak bir yerde farklı olacak biçimde sıralayabilir miyiz? D1'de bu, $Q_d$ hiperküpünde bir Hamilton döngüsüdür ve @exr:conn-gray-code bir tane ister. İşte yansıtmayla kurulan yapı.

::: definition def:cons-gray (Yansıtılmış Gray kodu)
Yansıtılmış Gray kodu $G_d$, $d$ uzunluğundaki ikili kelimelerin bir listesidir. $G_1$ listesi $0, 1$'dir. $d \ge 1$ için $G_{d+1}$ listesi, $G_d$ listesinin her kelimesinin önüne 0 konmuş hâlinin ardından, $G_d$ listesinin ters sırayla ve her kelimesinin önüne 1 konmuş hâlinin gelmesiyle oluşur.
:::

Böylece $G_2$ listesi $00, 01, 11, 10$, $G_3$ listesi $000, 001, 011, 010, 110, 111, 101, 100$ olur. @fig:cons-gray listeleri ve $G_3$'ün küp üzerinde oluşturduğu döngüyü gösteriyor.

::: figure fig:cons-gray {fig=d11-cons-gray}
Solda: $G_1$, $G_2$ ve $G_3$ kodları. Her kod, bir öncekinin ardından önüne 1 konmuş ayna görüntüsünün gelmesiyle oluşur. Kesik çizgiler aynayı işaretler. Sağda: her köşesinde 3 bitlik bir kelime bulunan $Q_3$ küpü. $G_3$ kodu, sekiz köşenin hepsinden geçen bir döngüdür ve kalın ayrıtlarla çizilmiştir.
:::

::: proposition prop:cons-gray (Gray kodu işe yarar)
Her $d \ge 1$ için $G_d$ listesi, $d$ uzunluğundaki her ikili kelimeyi tam olarak bir kez içerir. $G_d$'nin her kelimesi bir sonrakinden tam olarak bir yerde farklıdır ve son kelime ilk kelimeden tam olarak bir yerde farklıdır.
:::

::: proof
$d$ üzerinden [[proof-by-induction|tümevarım]] kullanırız. $d = 1$ için liste $0, 1$'dir ve iddialar doğrudur. İddiaları $G_d$ için varsayalım. $G_{d+1}$'in ilk yarısı 0 ile başlayan her kelimeyi bir kez, ikinci yarısı 1 ile başlayan her kelimeyi bir kez içerir. Her yarının içinde iki komşunun ilk biti aynıdır ve kelimelerin geri kalanı $G_d$'de komşudur, dolayısıyla bir yerde farklıdırlar. Yarıların buluştuğu yerde kelimeler $0w$ ve $1w$'dir. Burada $w$, $G_d$'nin son kelimesidir. Bunlar yalnızca ilk yerde farklıdır. $G_{d+1}$'in son kelimesi $1u$, ilk kelimesi $0u$'dur. Burada $u$, $G_d$'nin ilk kelimesidir ve yine yalnızca ilk yerde farklıdırlar.
:::

::: lean prop:cons-gray
:::

examples/D11/debruijn içindeki program kodu, bitleri bir tam sayı olarak saklayarak kurar. Yeni bit, değeri $2^i$ olan bittir ve ayna görüntüsü listenin geriye doğru okunmasıdır.

```go file=examples/D11/debruijn/debruijn.go region=reflect
code := []uint64{0}
for i := 0; i < d; i++ {
    top := uint64(1) << i
    for j := len(code) - 1; j >= 0; j-- {
        code = append(code, code[j]|top)
    }
}
```

Kodun kısa bir formülü vardır ve @exr:cons-gray-formula bunu ispatlar. $t$'nin ikili yazılışını ve aynı yazılışın bir yer kaydırılmış hâlini alın ve bunları bit bit birleştirin: iki eşit bit 0, iki farklı bit 1 verir. Sonuç, $G_d$'de 0'dan sayarak $t$ sırasındaki kelimedir. Bell Telephone Laboratories'ten F. Gray bu kod için 1947'de darbe kodlu haberleşme amacıyla patent başvurusu yaptı ve patenti 1953'te aldı. Fikir daha eskidir.

## Çemberdeki kelimeler

İkinci liste daha fazlasını ister. Bir çemberin çevresine $2^k$ bit yazın. $2^k$ yerin her birinden başlayıp saat yönünde $k$ bit okumak, $k$ uzunluğunda $2^k$ kelime verir. Bitleri, bu kelimelerin hepsi farklı olacak biçimde, yani $k$ uzunluğundaki her kelime tam olarak bir kez görünecek biçimde seçebilir miyiz? $k = 2$ için $0011$ çemberi $00, 01, 11, 10$ kelimelerini verir. $k = 3$ için $00010111$ çemberi işe yarar. @fig:cons-de-bruijn içindeki sağ taraf bunu gösteriyor.

::: definition def:cons-de-bruijn (De Bruijn dizisi)
$k \ge 1$ olsun. $k$ mertebeden bir de Bruijn dizisi, $i = 1, \dots, 2^k$ için $b_i b_{i+1} \dots b_{i+k-1}$ biçimindeki $2^k$ kelimenin hepsi farklı olacak biçimde seçilmiş $b_1, b_2, \dots, b_{2^k}$ bit dizisidir. İndisler $2^k$ modülünde alınır, yani dizi bir çember çevresinde okunur.
:::

Bitleri tek tek denemek yavaştır ve erken yapılan bir seçim sonu tıkayabilir. Yöntem, soruyu çizgeler hakkında bir soruya çevirmektir. Çizgede $k$ uzunluğundaki her kelime için bir ok vardır ve bir Euler devresi her oku bir kez kullanır.

Okları olan çizgelere ihtiyacımız var. Yönlü çoklu çizge köşelerden ve oklardan oluşur. Her ok bir köşeden bir köşeye gider, bu köşe aynı köşe de olabilir ve iki ok aynı köşe çiftini bağlayabilir. Bir köşenin çıkış derecesi ondan çıkan okların sayısı, giriş derecesi ona giren okların sayısıdır. Bir ilmek her birine bir ekler. Euler devresi, okları yönlerinde izleyen ve her oku tam olarak bir kez kullanan kapalı bir yürüyüştür. Yönleri unuttuğumuzda çoklu çizge bağlantılıysa ona bağlantılı diyoruz.

::: lemma lem:cons-directed-euler (Oklarla Euler teoremi)
Yönlü bir çoklu çizge bağlantılı olsun ve en az bir oku bulunsun. Her köşenin giriş derecesi çıkış derecesine eşitse, çoklu çizgenin bir Euler devresi vardır.
:::

::: proof
@thm:euler-trail ispatı tek bir değişiklikle işler. Okların sayısı üzerinde güçlü tümevarım kullanırız. Oku olan bir $v$ köşesinden başlayın ve bulunulan köşeden çıkan kullanılmamış ok kalmayana kadar, kullanılmamış okları yönlerinde izleyerek yürüyün. Yürüyüşün $w \ne v$ köşesinde durduğunu varsayalım. $w$'nin daha önceki her ziyareti $w$'ye giren bir ok ve ondan çıkan bir ok kullanmıştır. Son varış ise $w$'ye giren bir ok daha kullanmıştır. Yani yürüyüş $w$'ye girerken çıkarken kullandığından bir ok fazla kullanmıştır. Giriş derecesi çıkış derecesine eşit olduğundan $w$'den çıkan kullanılmamış bir ok vardır. Bu bir çelişkidir, dolayısıyla yürüyüş $v$'de durur ve bir kapalı yürüyüş $C$ olur.

$C$'nin oklarını kaldırın. $C$ her köşede girdiği kadar çıkan ok kullandı, bu yüzden giriş derecesi hâlâ çıkış derecesine eşittir. Oku olan her bileşenin tümevarımla bir Euler devresi vardır ve bu devre, @thm:euler-trail ispatındaki gibi $C$ ile bir köşeyi paylaşır. Bu devrelerin her birini $C$'nin içine, ortak bir köşede yerleştirin.
:::

Şimdi kelimeler için çizge. $k \ge 2$ için de Bruijn çizgesi $D_k$'nin köşeleri, $k - 1$ uzunluğundaki $2^{k-1}$ kelimedir. $k$ uzunluğundaki her $x = x_1 x_2 \dots x_k$ kelimesi, $x_1 \dots x_{k-1}$ köşesinden $x_2 \dots x_k$ köşesine giden bir oktur. Sözle: bir ok, köşenin ilk bitini atar ve sona bir bit ekler. @fig:cons-de-bruijn içindeki sol taraf $D_3$'ü gösteriyor.

::: figure fig:cons-de-bruijn {fig=d11-cons-de-bruijn}
Solda: $D_3$ de Bruijn çizgesi. Köşeleri 2 bitlik dört kelimedir ve 3 bitlik her kelime, ilk iki bitinden son iki bitine giden bir oktur. Her köşeden iki ok çıkar ve her köşeye iki ok girer. Sağda: $00010111$ çemberi. Sekiz yerden başlayıp saat yönünde okunan 3 bitlik kelimeler dışarıya yazılmıştır ve bunlar 3 bitlik sekiz kelimedir.
:::

::: theorem thm:cons-de-bruijn (De Bruijn dizileri vardır)
Her $k \ge 1$ için $k$ mertebeden bir de Bruijn dizisi vardır.
:::

::: proof
$k = 1$ için $0, 1$ dizisi işe yarar. $k \ge 2$ olsun. $D_k$ içinde bir $w$ köşesinden çıkan oklar $w0$ ve $w1$, $w$'ye giren oklar $0w$ ve $1w$'dir. Böylece her köşenin çıkış derecesi 2, giriş derecesi 2'dir. Çizge bağlantılıdır: bir $u$ köşesinden bir $v$ köşesine gitmek için $v$'nin $k - 1$ bitini tek tek ekleyin. $k - 1$ okun ardından yürüyüş $v$'dedir. @lem:cons-directed-euler gereğince $D_k$'nin $N = 2^k$ olmak üzere bir $e_1, e_2, \dots, e_N$ Euler devresi vardır. $b_i$, $e_i$ kelimesinin son biti olsun.

$e_i$ kelimesinin, indisler $N$ modülünde olmak üzere, $b_{i-k+1} \dots b_{i-1} b_i$ olduğunu iddia ediyoruz. $e_{i+1}$ oku, $e_i$'nin bittiği yerden, yani $e_i$'nin son $k - 1$ bitinden başlar. Dolayısıyla $e_{i+1}$'in ilk $k - 1$ biti, $e_i$'nin son $k - 1$ bitidir. Başka bir deyişle, $e_{i+1}$'in sondan $j$. yerindeki bit, $e_i$'nin sondan $j - 1$. yerindeki bitidir. $j$ adım geri giderek, $e_i$'nin sondan $j$. yerindeki bit $e_{i-j}$'nin son bitidir ve bu $b_{i-j}$'dir. Bu, iddiayı ispatlar.

$k$ uzunluğundaki her kelime tam olarak bir oktur ve devre her oku bir kez kullanır. Bu yüzden $i = 1, \dots, N$ için $b_{i-k+1} \dots b_i$ kelimeleri, $k$ uzunluğundaki $2^k$ kelimenin her biridir ve her biri bir kez görünür. Yani $b_1, \dots, b_N$ bir de Bruijn dizisidir.
:::

İspat bir algoritmadır. Hierholzer algoritması (@alg:hierholzer) Euler devresini bir yığıtla bulur ve okların son bitleri diziyi verir.

::: algorithm alg:cons-de-bruijn (Bir de Bruijn dizisi)
1. $k = 1$ ise $0, 1$ döndürün
2. $D_k$'yi kurun: köşeler $k - 1$ uzunluğundaki kelimelerdir ve $w$ kelimesinin okları $w0$ ve $w1$'dir
3. @alg:hierholzer ile $D_k$'nin bir $e_1, \dots, e_{2^k}$ Euler devresini bulun, oklar yönlerinde izlenir
4. $e_1, \dots, e_{2^k}$ oklarının son bitlerini döndürün
:::

Programda bir köşe, $2^{k-1}$'den küçük bir tam sayıdır ve $b$ bitli oku, en üst biti atılmış $2w + b$ köşesine gider. `used` dizisi, yürüyüşün her köşeden aldığı okların sayısını tutar ve önce 0 bitli ok alınır. İki oku da kullanılmış bir köşe yığıttan çıkar ve ona götüren okun biti çıktıya gider.

```go file=examples/D11/debruijn/debruijn.go region=circuit
used := make([]int, mask+1) // used[v] is the number of arrows out of v already walked: 0, 1 or 2
type step struct {
    v   uint64
    bit byte
}
stack := []step{{0, 0}}
var out []byte
for len(stack) > 0 {
    top := stack[len(stack)-1]
    if b := used[top.v]; b < 2 {
        used[top.v]++
        w := (top.v<<1 | uint64(b)) & mask
        stack = append(stack, step{w, byte(b)})
    } else {
        stack = stack[:len(stack)-1]
        if len(stack) > 0 {
            out = append(out, top.bit)
        }
    }
}
```

Çıktı D1'deki gibi tersten çıkar ve program onu ters çevirir. $k = 3$ için $01011100$ döndürür. @fig:cons-de-bruijn içindeki çember $00010111$ diye okunur ve bu, başka bir başlangıç yerinden aynı çemberdir. Testler, 16'ya kadar her $k$ için $2^k$ pencerenin hepsinin farklı olduğunu kontrol eder.

$D_k$ çizgesinin birçok Euler devresi vardır, dolayısıyla birçok de Bruijn dizisi vardır. $k = 3$ için $000$ ile başlayan iki dizi vardır: $00010111$ ve $00011101$. N. G. de Bruijn bunları 1946'da saydı [@debruijn1946] ve @exr:cons-de-bruijn-count onun sayısını ister.

::: check chk:cons-induction
1. $G_4$'ü yazın ve ilk kelimesiyle son kelimesinin bir yerde farklı olduğunu kontrol edin.
2. $110$ kelimesinin $G_3$ içindeki yerini, 0'dan sayarak bulun.
3. $D_2$'yi çizin. Kaç köşesi ve kaç oku var, hangi oklar ilmektir?
4. $0011$'in 2. mertebeden bir de Bruijn dizisi olduğunu ve $0101$'in olmadığını kontrol edin.
5. @lem:cons-directed-euler ispatında ilk yürüyüş neden $w \ne v$ köşesinde duramaz?
:::
