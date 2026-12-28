---
title: 32 bitlik tam sayılar
source: content/P5-information-theory/05-source-coding/08-srcd-precision.md
source_hash: "a73c3123"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir işlemci 32 ya da 64 bitlik sayılarla çalışır. Aralığın kesin genişliğini tutamayız, ama onu her harften sonra $w$ bite aşağı yuvarlayabiliriz. Metnin geri okunabilmesi için harflerin yuvarlanmış aralıklarının ortak noktası olmamalıdır. Sol uç kesin olmalıdır ve bunun neredeyse hiç bellek gerektirmediğini göreceğiz.

## İki yazmaç

Şimdiye kadarki metnin aralığı $[S, S + A \, 2^{-s})$'dir. $A$ genişlik yazmacı
$$ 2^{w-1} \le A < 2^w , $$ {#eq:srcd-register}
koşulunu sağlayan bir tam sayıdır ve $S$, $2^{-s}$'nin bir katıdır. $S = 0$, $s = w - 1$ ve $A = 2^{w-1}$ ile başlarız. Bu, birim aralığın tamamıdır.

Model, olasılıkların yerine sayımlar verir. Her harften önce, alfabenin her $a$ harfine, toplamları $T \le 2^{w-2}$ olmak üzere bir $c_a \ge 1$ tam sayısı verir. Sayımlar önceki harflere bağlı olabilir. $C_a$, $a$'dan önceki harflerin sayımlarının toplamı olsun. O zaman sonraki $a$ harfi şu parçayı alır:
$$ \text{sol uç } \; S + \Big\lfloor \frac{A \, C_a}T \Big\rfloor 2^{-s} , \qquad \text{genişlik } \; A_a \, 2^{-s} , \qquad A_a = \Big\lfloor \frac{A (C_a + c_a)}T \Big\rfloor - \Big\lfloor \frac{A \, C_a}T \Big\rfloor . $$ {#eq:srcd-integer-piece}
Her parçanın sonu, sonrakinin başıdır. İlk parça $S$'de başlar ve sonuncusu $\lfloor AT/T \rfloor = A$'da biter. Demek ki parçaların arasında boşluk ve parçaların ortak noktası yoktur.

Harften sonra $A$'nın yeni değeri $A_a$'dır. $A < 2^{w-1}$ olduğu sürece $A$'nın yerine $2A$, $s$'nin yerine $s + 1$ koyun. Bu iki katına çıkarma yalnızca aralığı yazma biçimimizi değiştirir. Adımın sonunda @eq:srcd-register yine geçerlidir.

::: example ex:srcd-register (Beş bit)
$w = 5$, yani $16 \le A < 32$ olsun. $a, b, c$'nin sayımları, $T = 8 = 2^{w-2}$ olmak üzere 5, 2, 1 ve $A = 23$ olsun. Kesin genişlikler 14.375, 5.75 ve 2.875 olurdu. Parçaların uçları $\lfloor \frac{23 \cdot 5}8 \rfloor = 14$, $\lfloor \frac{23 \cdot 7}8 \rfloor = 20$ ve 23'tür. Demek ki genişlikler 14, 6 ve 3'tür. Harf $b$ ise $A$, 6 olur. İki kez iki katına çıkarma 12 ve 24 verir. @fig:srcd-register bu adımı gösteriyor.
:::

::: figure fig:srcd-register {fig=p5-srcd-register width=1.0}
$w = 5$ için yazmaç. Birinci satır: $A = 23$ ve $a$, $b$, $c$'nin parçaları. İkinci satır: $b$ harfi $A = 6$ bırakır. Üçüncü ve dördüncü satırlar: iki kez iki katına çıkarma 12 ve 24 verir ve her biri sol ucun bir basamağını dışarı taşır. İzin verilen değerler, kesikli çizginin sağındaki 16 ile 31 arasındaki değerlerdir.
:::

## Yuvarlamanın maliyeti

::: theorem thm:srcd-finite-precision (Tam sayılı aritmetik kod) {lean="none: not in Mathlib"}
$w \ge 2$ olsun ve sayımlar her harften önce $c_a \ge 1$ ve $T \le T_0 \le 2^{w-2}$ koşullarını sağlasın. $p(x^n)$, harflerin $c_{x_i}/T$ bölümlerinin çarpımı, yani sayımların dağılımı olsun. Her $x^n$ metni için yazmaçlar, bit sayısı
$$ \ell(x^n) \le \log \frac1{p(x^n)} + 2 + n \log \frac1{1 - T_0 \, 2^{1-w}} $$
eşitsizliğini sağlayan bir kelime verir. Sabit $n$ için bu kelimeler bir önek kodu oluşturur. Bitlerin sayısı, iki katına çıkarmaların sayısının 1 fazlasıdır.
:::

::: proof
*Bir harf.* $\lfloor u \rfloor - \lfloor v \rfloor > u - v - 1$ olduğundan $A_a > \frac{A c_a}T - 1$'dir. Şimdi $A c_a \ge 2^{w-1}$'dir, bu yüzden
$$ A_a > \frac{A c_a}T \Big( 1 - \frac T{A c_a} \Big) \ge \frac{A c_a}T \big( 1 - T \, 2^{1-w} \big) . $$ {#eq:srcd-one-letter}
olur. Ayrıca $\frac{A c_a}T \ge \frac{2^{w-1}}{2^{w-2}} = 2$'dir, bu yüzden $A_a > 1$ olur. Her parçanın genişliği pozitiftir ve iki katına çıkarmalar sona erer.

*Bütün metin.* $\delta$, $x^n$'nin aralığının genişliği olsun. Genişlik başta 1'dir ve her harf onu $A_a/A$ ile çarpar. @eq:srcd-one-letter gereğince
$$ \delta \ge \prod_{i=1}^{n} \frac{c_{x_i}}T \big( 1 - T \, 2^{1-w} \big) \ge p(x^n) \big( 1 - T_0 \, 2^{1-w} \big)^n , $$
olur; burada $T$, $i$ numaralı harften önceki toplamdır. Kod kelimesi, bu aralık için @lem:srcd-dyadic lemmasındaki kelimedir, bu yüzden $\log \frac1\delta + 2$'den az biti vardır. İddia budur. $n$ uzunluğundaki farklı metinlerin aralıklarının ortak noktası yoktur, bu yüzden kod, @thm:srcd-arithmetic teoremindeki gibi, bir önek kodudur.

*İki katına çıkarmalar.* $d$ kez iki katına çıkarmadan sonra $s = w - 1 + d$ ve $\delta = A \, 2^{-(w-1)-d}$ olur. @eq:srcd-register gereğince $2^{-d} \le \delta < 2 \cdot 2^{-d}$'dir. Demek ki $\lceil \log \frac1\delta \rceil = d$'dir ve kelimenin $d + 1$ biti vardır.
:::

::: example ex:srcd-loss (İki yazmaç)
$w = 32$ ve $T_0 = 2^{16}$ için harf başına kayıp en çok $\log \frac1{1 - 2^{-15}} = 0.0000440$ bittir. Bir milyon harf için bu en çok 44.03 bittir, yani 6 bayttan azdır. $w = 16$ ve $T_0 = 2^8$ için harf başına $\log \frac1{1 - 2^{-7}} = 0.0113$ bit, dolayısıyla bir milyon harf için 11 315 bittir.
:::

İki maliyet toplanır ve teoremde bunlardan yalnızca biri vardır. $p$ dağılımı sayımların dağılımıdır. Harfler bağımsız ve dağılımları $q$ ise ve sayımlar sabitse $\log(1/p(X^n))$'nin beklenen değeri $n H(q) + n D(q \,\Vert\, p)$'dir. Demek ki kaynağa kötü uyan sayımların harf başına maliyeti, yazmaçların büyüklüğü ne olursa olsun, $D(q \,\Vert\, p)$ bittir.

## Elde

$S$ sayısının çıktı kadar basamağı vardır. Ama yalnızca son basamakları çok değişebilir. $S$'ye $2^{-s}$ birimiyle bakın. Bir harf $\lfloor A C_a/T \rfloor < 2^w$ sayısını ekler. Bu yüzden $S$'nin son $w$ basamağı ikinci bir yazmaca gider ve onlardan önceki bütün basamaklar çıktıya yazılır. $2^w$'nin altındaki iki sayının toplamı $2^{w+1}$'den küçüktür. Demek ki yazmaçtan önündeki basamaklara en çok 1 eldesi gider.

Bir elde, önündeki basamakları sondan başlayarak değiştirir: her 1, 0 olur; ta ki bir 0, 1 olana kadar. Örneğin 0110111 çıktısı 0111000 olur. Demek ki bir elde uzun bir birler dizisi boyunca ilerleyebilir. Her zaman sona erer: her an $S + A \, 2^{-s} \le 1$'dir, çünkü her yeni aralık eskisinin içindedir. Eldeden sonra $S$ hâlâ 1'den küçüktür. Demek ki noktadan önceki 0 basamağı hiçbir zaman değişmez ve eldenin durabileceği bir 0 basamağı vardır.

```go file=examples/P5/coding/arithmetic.go region=encode
// Encoder keeps the interval of the letters so far in registers of w bits.
type Encoder struct {
    w          uint
    low, width uint64 // the last w digits of the left end, and A
    out        []byte // the digits before them; out[0] is the 0 before the point
}

// NewEncoder starts with the whole unit interval, for 2 <= w <= 32.
func NewEncoder(w uint) *Encoder {
    return &Encoder{w: w, width: 1 << (w - 1)}
}

// Add codes a letter with the count c. The counts of the letters before it in
// the alphabet have the sum s, and all counts have the sum t <= 2^(w-2).
func (e *Encoder) Add(s, c, t uint64) {
    from, to := e.width*s/t, e.width*(s+c)/t
    e.raise(from)
    for e.width = to - from; e.width < 1<<(e.w-1); e.width *= 2 {
        e.shift()
    }
}

// raise adds x to the left end and moves the carry through the ones.
func (e *Encoder) raise(x uint64) {
    e.low += x
    if e.low>>e.w == 0 {
        return
    }
    e.low -= 1 << e.w
    i := len(e.out) - 1
    for ; e.out[i] == 1; i-- {
        e.out[i] = 0
    }
    e.out[i] = 1
}

// shift moves the first digit of the register to the output.
func (e *Encoder) shift() {
    e.out = append(e.out, byte(e.low>>(e.w-1)))
    e.low = e.low << 1 & (1<<e.w - 1)
}

// Finish rounds the left end up and returns the digits of the code word.
func (e *Encoder) Finish() []byte {
    e.raise(1<<(e.w-2) - 1)
    e.shift()
    e.shift()
    return e.out[1:]
}
```

`raise` metodu toplar ve eldeyi aktarır, `shift` ise $s$ büyüyünce yer açar. Yazmaç, noktadan önceki 0 ile başlar. Son adım için @lem:srcd-dyadic lemmasındaki kelimeye ihtiyacımız vardır. Orada $\ell = d + 1 = s - (w - 2)$'dir, bu yüzden $S$'yi $2^{w-2}$ birimin bir katına yukarı yuvarlamalıyız. `Finish` metodu $2^{w-2} - 1$ ekler ve iki basamak daha tutar. Lemma gereğince yuvarlanmış sayı 1'den küçüktür, bu yüzden bu elde de sona erer.

Her harf için $2^{2w}$'nin altındaki sayılarla iki çarpma ve iki bölme ile birkaç toplama yapılır. $T$, 2'nin bir kuvvetiyse bölmenin yerini bir kaydırma alır. Bütün metindeki iki katına çıkarmaların sayısı, bitlerin sayısından bir eksiktir. Eldeler de ucuzdur. Bir eldenin son adımı dışındaki her adımı, çıktıdaki bir 1'i 0 yapar. Her 1 basamağı, `shift`'in bir çağrısından ya da bir eldenin sonundan gelir. Demek ki bütün eldelerin adımları, en çok yazılan basamakların sayısı ile eldelerin sayısının iki katının toplamı kadardır. Demek ki yazmaçlarla yapılan işlemlerin sayısı en çok $n$ ile bitlerin sayısının toplamı gibi büyür.

Bir eldenin önündeki basamaklar hâlâ değişebilir, bu yüzden çıktı bellekte bekler. Gerçek bir program yalnızca son 0'ı ve ondan sonraki birlerin sayısını tutar. Bir eldenin bütün ihtiyacı bu sayıdır.

## Okuyucu

Okuyucu aynı $A$ ve $s$'yi tutar. $t$, basamakları önce kod kelimesi, sonra sıfırlar olan sayı olsun. Okuyucu $S$'nin yerine $V = \lfloor (t - S) \, 2^s \rfloor$'yi, yani $2^{-s}$ birimiyle sol uçtan uzaklığı tutar. Başta $V$, ilk $w - 1$ basamaktan oluşur.

@lem:srcd-dyadic gereğince $t$ metnin aralığındadır, dolayısıyla metnin her önekinin aralığındadır da. Demek ki her an $0 \le V < A$'dır. Parçaların uçları birimin tam sayı katlarıdır. Demek ki $t$, ancak ve ancak
$$ \Big\lfloor \frac{A \, C_a}T \Big\rfloor \le V < \Big\lfloor \frac{A (C_a + c_a)}T \Big\rfloor . $$ {#eq:srcd-find}
ise $a$ harfinin parçasındadır. Okuyucu bu $a$'yı bulur, yazar ve sol tarafı $V$'den çıkarır. İki katına çıkarma $V$'nin yerine $2V$ ile $t$'nin sonraki basamağının toplamını koyar: $S \, 2^s$ bir tam sayı olduğundan $t \, 2^s$ ile $(t - S) \, 2^s$'nin noktadan sonraki basamakları aynıdır. Demek ki okuyucunun yazmaçları kodlayıcınınkileri izler ve metin hatasız geri gelir. Sayımlar önceki harflere bağlıysa okuyucu bu harfleri zaten bilir ve aynı sayımları hesaplar.

```go file=examples/P5/coding/arithmetic.go region=decode
// Decoder reads the digits of a code word.
type Decoder struct {
    w            uint
    value, width uint64 // the distance to the left end, and A
    in           []byte // the digits that are not yet read
}

func NewDecoder(w uint, digits []byte) *Decoder {
    d := &Decoder{w: w, width: 1 << (w - 1), in: digits}
    for range w - 1 {
        d.read()
    }
    return d
}

func (d *Decoder) read() {
    d.value *= 2
    if len(d.in) > 0 { // after the end the digits are 0
        d.value += uint64(d.in[0])
        d.in = d.in[1:]
    }
}

// Next returns the next letter. The number sums[a] is the sum of the counts
// of the letters before a, and the last entry is the sum of all counts.
func (d *Decoder) Next(sums []uint64) int {
    a, t := 0, sums[len(sums)-1]
    for d.width*sums[a+1]/t <= d.value {
        a++
    }
    from, to := d.width*sums[a]/t, d.width*sums[a+1]/t
    d.value -= from
    for d.width = to - from; d.width < 1<<(d.w-1); d.width *= 2 {
        d.read()
    }
    return a
}
```

Paketin testleri 10 000 rastgele metni 8, 16 ve 32 bitlik yazmaçlarla kodlar ve geri okur. Bunların beşte birinde metin $0.0111\ldots1$ sayısını izler ve bir eldenin karşılaştığı en uzun birler dizisinin 397 basamağı vardır.

::: check chk:srcd-precision
1. @ex:srcd-register içinde harf $c$ olsun. $A$'nın ve iki katına çıkarmaların sayısının yeni değerleri nedir?
2. Bir sayım 0 ise ispat nerede bozulur? $T \le 2^{w-2}$ olması nerede kullanılır?
3. Çıktı 0101111'dir ve yazmaç bir elde gönderiyor. Yeni çıktı nedir?
:::
