---
title: Domino döşemeleri
source: content/D2-combinatorics/06-transfer-matrix/04-tfm-tilings.md
source_hash: "275fe6ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün girişi, bir şeridin dominolarla döşemelerini sormuştu. Bu kısım soruyu yüksekliği 2 ve 3 olan şeritler için elle, herhangi bir $m$ yüksekliği için ise $2^m$ boyutlu bir transfer matrisiyle yanıtlar. Kısım, herhangi bir boyuttaki tahta için ispatsız verdiğimiz Kasteleyn, Temperley ve Fisher formülüyle sona erer.

## Döşemeler ve bir kesimin durumları

::: definition def:tfm-domino-tiling (Domino döşemesi)
Domino, $1 \times 2$ ya da $2 \times 1$ birim karelik bir dikdörtgendir. $m$ satır ve $n$ sütun birim kareden oluşan bir tahtanın **domino döşemesi** (domino tiling), tahtanın her karesini bir kez örten bir domino kümesidir. Her domino, tahtanın bir kenarı ortak olan iki karesi üzerinde durur.
:::

::: lean def:tfm-domino-tiling
:::

Bir döşeme, D1'in eşlemeler üzerine alıştırmalarında olduğu gibi, köşeleri kareler olan ızgara çizgesinin bir [[perfect-matching|mükemmel eşlemesidir]]. $mn$ tek sayı ise tahtanın döşemesi yoktur, çünkü her domino iki kareyi örter.

Satırları $0, 1, \dots, m - 1$ ve sütunları $1, \dots, n$ diye numaralayın. Tahtayı $j$. ve $j + 1$. sütunlar arasındaki çizgiden kesin. Yatay duran bir domino kesimi geçebilir ve kesimin durumu, kesimi bir dominonun geçtiği satırların kümesidir. Bir durumu $m$ bitlik bir kelime olarak ya da ikili basamakları bu bitler olan sayı olarak yazarız; $r$ satırı $2^r$ basamağındaki bittir. İlk sütundan önceki kesimin ve son sütundan sonraki kesimin durumu 0'dır, çünkü hiçbir domino tahtanın dışına çıkmaz.

$j + 1$. sütunun döşenmesi yalnızca ondan önceki kesimin $s$ durumuna bağlıdır. $s$ içindeki satırlar soldan örtülmüştür. Sütunun diğer her karesi, altındaki kareyle birlikte dik duran bir dominoyla ya da sonraki sütuna geçen yatay bir dominoyla örtülür. Durumlar üzerinde bir çizge yapın. $s$ durumundan bir sütunu, sütundan çıkan yatay dominolar $t$ içindeki satırlarda olacak biçimde doldurmanın her yolu için bir $s \to t$ ayrıtı koyun. O zaman tahtanın döşemeleri, 0 durumundan 0 durumuna uzunluğu $n$ olan yürüyüşlerdir.

::: proposition prop:tfm-domino-2n ($2 \times n$ şeridin döşemeleri) {lean="none: this library has only the powers of the transfer matrix, not the number of the tilings"}
$2 \times n$ bir şeridin domino döşemelerinin sayısı $F_{n+1}$ Fibonacci sayısıdır.
:::

::: proof
0 durumundan bir sütun, 0 durumuna dönen bir dik domino ya da 3 durumuna giden iki yatay dominodur. 3 durumundan sütun doludur ve sonraki durum 0'dır. 1 ve 2 durumlarına 0'dan ulaşılamaz. Yani 0 ve 3 durumları üzerindeki transfer matrisi, @sec:tfm-walks kısmındaki Fibonacci matrisidir ve orada bulduğumuz ters matris gereğince bu matrisin $n$. kuvvetinin $(0, 0)$ elemanı $F_{n+1}$'dir.
:::

Bu, @exr:rec-domino-strip alıştırmasındaki $d_n$ sayısıdır; burada yürüyüşler olarak bulundu.

## Yüksekliği 3 olan şerit

$m = 3$ için sekiz durum vardır. 0 durumundan bir sütun üç yolla doldurulabilir. Üç yatay domino 7 durumuna götürür. 0 ve 1 satırlarında bir dik domino ile 2. satırda bir yatay domino 4 durumuna götürür. 0. satırda bir yatay domino ile altında bir dik domino 1 durumuna götürür. 7'den sütun doludur ve sonraki durum 0'dır. 1'den 1 ve 2 satırları serbesttir; bunlara ya bir dik domino konur ve 0'a gidilir ya da iki yatay domino konur ve 6'ya gidilir. 6'dan yalnızca 0. satır serbesttir; ona bir yatay domino konur ve 1'e gidilir. 4 ve 3 durumları 1 ve 6'nın aynadaki karşılığıdır. @fig:tfm-domino-states içindeki resim çizgeyi gösteriyor.

::: figure fig:tfm-domino-states {fig=d2-tfm-domino-states width=0.95}
$3 \times n$ bir şeridin kesimlerinin 0 durumundan ulaşılabilen altı durumu ve aralarındaki on ayrıt. Her durum, soldan örtülen satırları renkli bir sütundur. $3 \times n$ şeridin bir döşemesi, 0 durumunda uzunluğu $n$ olan bir kapalı yürüyüştür.
:::

2 ve 5 durumları hiç görünmez, çünkü 2'den serbest kalan 0 ve 2 satırları komşu değildir ve ikisi de yatay domino ister, bu da 5'i verir; 5'ten sonraki durum ise 2'dir.

::: proposition prop:tfm-domino-3n ($3 \times n$ şeridin döşemeleri) {lean="none: needs a transfer matrix for the `3 × n` strip, long"}
$t_n$, $3 \times n$ bir şeridin domino döşemelerinin sayısı olsun. O zaman
$$ \sum_{n \ge 0} t_n x^n = \frac{1 - x^2}{1 - 4x^2 + x^4} , $$ {#eq:tfm-domino-3n}
dolayısıyla tek $n$ için $t_n = 0$, çift $n \ge 4$ için $t_n = 4 t_{n-2} - t_{n-4}$ olur; başlangıç değerleri $t_0 = 1$ ve $t_2 = 3$'tür.
:::

::: proof
$T(x)$, 0'dan 0'a yürüyüşlerin üreteç fonksiyonu, $U(x)$ ise 1'den 0'a yürüyüşlerin üreteç fonksiyonu olsun. Ayna simetrisiyle $U(x)$, 4'ten 0'a yürüyüşleri de sayar. Uzunluğu en az 1 olan 0'dan 0'a bir yürüyüş, $0 \to 7 \to 0$ ile, 1'e adımla ya da 4'e adımla başlar. 1'den 0'a bir yürüyüş, $1 \to 0$ adımıyla ya da $1 \to 6 \to 1$ ile başlar. Böylece şu denklemler elde edilir:
$$ T = 1 + x^2 T + 2x U , \qquad U = x T + x^2 U . $$
İkinci denklem $U = xT/(1 - x^2)$ verir. Bunu birinci denklemde yerine koyun ve $1 - x^2$ ile çarpın:
$$ T \bigl( (1 - x^2)^2 - 2x^2 \bigr) = 1 - x^2 , $$
ve $(1 - x^2)^2 - 2x^2 = 1 - 4x^2 + x^4$ olur. İndirgeme bağıntısı, paydanın @thm:gf-rational teoremindeki gibi okunmasıyla elde edilir.
:::

Sekiz durumun tam matrisi $\det(I - xA) = (1 - 4x^2 + x^4)(1 - x^2)^2$ verir ve fazladan çarpan, öbeklerinin uzunluğu tek sayı olan kelimelerde olduğu gibi sadeleşir. $y^2 - 4y + 1$ polinomunun kökleri $2 \pm \sqrt 3$'tür. Bu yüzden $t_{2k}$, $(2 + \sqrt 3)^k$ gibi büyür. Kesin formülü @exr:tfm-domino-three-formula alıştırmasında bulacaksınız.

## Herhangi bir yükseklikteki tahtalar

$m$ yüksekliğindeki bir tahta için $T_m$ transfer matrisinin boyutu $2^m$'dir. $s$ durumuna ait satırı, sütunu yukarıdan doldurarak buluruz. Her serbest $r$ satırında ya bir yatay domino koyarız, bu $r$'yi sonraki duruma ekler, ya da $r + 1$ satırı da serbestse $r$ ve $r + 1$ satırları üzerine bir dik domino koyarız.

::: algorithm alg:tfm-domino (Domino döşemelerinin transfer matrisi)
1. girdi: $m$ yüksekliği; çıktı: $2^m \times 2^m$ boyutlu $T_m$ matrisi
2. her $s = 0, 1, \dots, 2^m - 1$ durumu için: $\mathrm{fill}(s, 0, 0)$ çağırın
3. $\mathrm{fill}(s, r, t)$:
4. | $r = m$ ise: $(s, t)$ elemanına 1 ekleyin ve dönün
5. | $r$ satırı $s$ içindeyse: $\mathrm{fill}(s, r + 1, t)$ çağırın ve dönün
6. | $\mathrm{fill}(s, r + 1, t \cup \{r\})$
7. | $r + 1 < m$ ise ve $r + 1$ satırı $s$ içinde değilse: $\mathrm{fill}(s, r + 2, t)$
:::

`examples/D2/transfer` içindeki `DominoMatrix` fonksiyonu, durumları bit maskeleri olarak alarak bu adımları izler:

```go file=examples/D2/transfer/transfer.go region=domino
var fill func(r, next int)
fill = func(r, next int) {
    switch {
    case r == m:
        T[s][next]++
    case s&(1<<r) != 0: // covered from the left
        fill(r+1, next)
    default:
        // a horizontal domino reaches into the next column
        fill(r+1, next|1<<r)
        // a vertical domino covers the rows r and r + 1
        if r+1 < m && s&(1<<(r+1)) == 0 {
            fill(r+2, next)
        }
    }
}
fill(0, 0)
```

`Domino(m, n)` fonksiyonu 0 durumunun vektörünü $T_m$ ile $n$ kez çarpar ve 0 durumunun bileşenini okur; bu yaklaşık $4^m n$ işlem gerektirir. Satranç tahtası için $\texttt{Domino}(8, 8) = 12\,988\,816$ verir. Testler, $T_3$ matrisinin @prop:tfm-domino-3n önermesindeki sayıları verdiğini ve $T_3$ için `DetIMinusXA` sonucunun yukarıdaki polinom olduğunu kontrol eder.

Sabit bir $m$ yüksekliği için $m \times n$ tahtaların döşemelerinin üreteç fonksiyonu, @thm:tfm-transfer gereğince rasyoneldir ve paydasının derecesi en çok $2^m$'dir. Derece $m$ ile hızla büyür ve $n \times n$ kare tahtalar için transfer matrisi kapalı bir formül vermez. Kasteleyn ile Temperley ve Fisher 1961'de farklı bir yöntemle bir formül buldu. Bu yöntem sayıyı, ızgara çizgesinin işaretli bir matrisinin determinantı olarak yazar.

::: theorem thm:tfm-kasteleyn (Kasteleyn, Temperley ve Fisher) {lean="none: Kasteleyn matrices and their eigenvalues, long"}
$m$ satır ve $n$ sütunlu bir tahtanın domino döşemelerinin sayısı şudur:
$$ \prod_{j=1}^{\lceil m/2 \rceil} \prod_{k=1}^{\lceil n/2 \rceil} \Bigl( 4 \cos^2 \frac{j \pi}{m + 1} + 4 \cos^2 \frac{k \pi}{n + 1} \Bigr) . $$ {#eq:tfm-kasteleyn}
:::

Teoremi ispatlamıyoruz. $m$ ve $n$ ikisi de tek sayı olduğunda, $j = (m + 1)/2$ ve $k = (n + 1)/2$ olan çarpan 0'dır ve olması gereken de budur. $m = n = 2$ için çarpım tek çarpandan oluşur: $4 \cdot \tfrac14 + 4 \cdot \tfrac14 = 2$. $m = n = 8$ için çarpım $12\,988\,816$'dır, bu da transfer matrisinin sayısıdır. @fig:tfm-kasteleyn içindeki resim bu döşemelerden birini gösteriyor. `examples/D2/transfer` testleri, $m, n \le 8$ olan tüm değerler için @eq:tfm-kasteleyn ile `Domino` sonuçlarını karşılaştırır.

::: figure fig:tfm-kasteleyn {fig=d2-tfm-kasteleyn width=0.55}
$8 \times 8$ tahtanın 12 988 816 domino döşemesinden biri. Yatay dominolar bir renkle, dik olanlar başka bir renkle boyanmıştır.
:::

::: check chk:tfm-tilings
1. $3 \times 2$ şeridin 3 döşemesini çizin ve her biri için durum yürüyüşünü yazın.
2. $t_8$ ve $t_{10}$ değerlerini bulmak için @prop:tfm-domino-3n önermesini kullanın.
3. @eq:tfm-kasteleyn ifadesini $m = 2$ ve $n = 3$ için hesaplayın ve @prop:tfm-domino-2n önermesiyle karşılaştırın.
:::
