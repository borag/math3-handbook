---
title: Mutlaka duran süreçler
source: content/D11-olympiad-combinatorics/03-monovariants/02-mono-must-stop.md
source_hash: "b6797d0b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Olimpiyat problemlerindeki çoğu sürecin sonsuz sayıda durumu vardır. @fig:mono-opening içindeki beşgen, toplamı pozitif olan herhangi beş tam sayıyı tutabilir. O zaman kesin bir monovaryant tek başına yetmez, çünkü bir nicelik sonsuza kadar azalabilir: $1, \frac12, \frac14, \frac18, \dots$ sayıları her adımda azalır ve hiç durmaz. İhtiyacımız olan, değerleri sonsuza kadar azalamayan bir monovaryanttır.

## Doğal sayılar sonsuza kadar azalamaz

::: theorem thm:mono-stops (Doğal bir monovaryant süreci durdurur)
$f$, bir sürecin durumlarından doğal sayılara $\{0, 1, 2, \dots\}$ giden bir fonksiyon olsun ve her hamle $f$'yi küçültsün: $s$ durumundan $t$ durumuna giden her hamle için $f(t) < f(s)$ olsun. O zaman $s$ durumundan başlayan her hamle dizisi sonludur ve en çok $f(s)$ hamle içerir.
:::

::: proof
Bir $s = s_0, s_1, s_2, \dots$ hamle dizisinin hiç durmadığını varsayalım. $\{f(s_0), f(s_1), f(s_2), \dots\}$ kümesi doğal sayılardan oluşan boş olmayan bir kümedir. Bu yüzden [[well-ordering-principle|iyi sıralama ilkesi]] gereğince bir [[least-element|en küçük elemanı]] vardır, diyelim $f(s_m)$. Ama bir hamle $s_m$'yi $s_{m+1}$'e götürür, yani $f(s_{m+1}) < f(s_m)$ olur ve $f(s_m)$ en küçük değildir. Bu çelişki, her hamle dizisinin durduğunu gösterir.

Sınır için şuna bakalım: azalan bir doğal sayı en az 1 azalır. $m$ hamleden sonra $f(s_m) \le f(s) - m$ ve $f(s_m) \ge 0$ olur, dolayısıyla $m \le f(s)$ bulunur.
:::

::: lean thm:mono-stops
:::

Bu teorem, D1 Bölüm 16'daki gibi, bir programdaki döngünün bitmesinin nedenidir. Listenin okunmayı bekleyen kısmının uzunluğu gibi bir doğal sayı, döngünün her turunda azalır. @fig:mono-stop bir monovaryantı merdiven olarak çiziyor. Her adımda aşağı inmelidir ve 0 tabanı onu durdurur.

::: figure fig:mono-stop {fig=d11-mono-stop}
$3, 1, -5, 2, 0$ durumundan başlayan beşgen sürecinin bir koşusu boyunca $f$'nin değerleri. Her adım $f$'yi en az 2 azaltır. $f$ başlangıçta 92'dir, 21 adım sonra 2 olur ve 0 tabanının altına asla inemez.
:::

@thm:mono-stops teoreminin ispatı yalnızca iki olguyu kullandı: hamleler $f$'yi küçültür ve $f$'nin değerlerinin sonsuz azalan bir dizisi yoktur. Bu yüzden teorem daha fazla durumda geçerlidir.

- $f$ tam sayı değerleri alıyorsa ve sabit bir $c$ tam sayısı için $f \ge c$ ise, teoremi $f - c$ fonksiyonuna uygulayın.
- $f$ gerçek değerler alıyorsa, $f \ge c$ ise ve her hamle $f$'yi sabit bir $\delta > 0$ kadar ya da daha fazla azaltıyorsa, $(f - c)/\delta$ her hamlede en az 1 azalır. En çok $(f(s) - c)/\delta$ hamle mümkündür.
- $f$, içinde sonsuz azalan dizi bulunmayan tam sıralı bir kümeden değer alıyorsa, ispatın ilk yarısı hiçbir değişiklik olmadan işler. Kısım 4 bunu sayı listeleriyle kullanır.

İkinci durum sabit bir $\delta$ adımı ister. $1, \frac12, \frac14, \dots$ gibi giderek küçülen miktarlarla azalan gerçek değerli bir monovaryant hiçbir şey ispatlamaz.

## IMO 1986 beşgeni

::: example ex:mono-pentagon (IMO 1986, Problem 3)
Düzgün bir beşgenin her köşesine bir tam sayı atanmıştır ve beş tam sayının toplamı pozitiftir. Birbirine komşu üç köşe bu sırayla $x$, $y$, $z$ sayılarını taşıyorsa ve $y < 0$ ise, bir adım bunları $x + y$, $-y$ ve $z + y$ ile değiştirir. Beş sayıdan en az biri negatif olduğu sürece adımlar yapılır. Süreç sonlu sayıda adımdan sonra durmak zorunda mıdır?
:::

Problem Varşova'da yapılan olimpiyattandır [@imo1986]. Cevap evet. Köşeleri beşgenin çevresinde $0, 1, 2, 3, 4$ diye numaralandırın ve numaraları 5 modülünde okuyun, böylece 4 numaralı köşe 0 numaralı köşeye komşu olur. $i$ köşesindeki sayıya $x_i$, beş sayının toplamına $S$ deyin.

İlk gözlem: bir adım $y$'yi iki kez ekler ve $y$'yi $-y$'ye çevirir, bu yüzden toplam $2y - 2y = 0$ kadar değişir. $S$ toplamı bir değişmezdir ve pozitif kalır. Negatif sayıların toplamı bir monovaryant değildir, mutlak değerlerin toplamı da değildir. $-1, 0, 0, 2, 0$ durumundan 0 numaralı köşede yapılan bir adım $1, -1, 0, 2, -1$ verir ve mutlak değerlerin toplamı 3'ten 5'e çıkar.

İşe yarayan monovaryant, her köşenin iki komşusunu karşılaştırır. Şunu tanımlayın:
$$ f = \sum_{i=0}^{4} (x_{i+1} - x_{i-1})^2 . $$
Bu, tam sayıların karelerinin toplamıdır, dolayısıyla bir doğal sayıdır.

::: proposition prop:mono-pentagon (Beşgen durmak zorundadır)
$y < 0$ sayısına sahip bir köşede yapılan bir adım $f$'yi tam olarak $2yS$ kadar değiştirir. $S \ge 1$ ve $y \le -1$ olduğundan her adım $f$'yi en az 2 azaltır ve süreç, başlangıçtaki değeri $f$ olmak üzere, en çok $f/2$ adım sonra durur.
:::

::: proof
Beşgenin çevresindeki sayılara $v, x, y, z, w$ deyin. Adım $y$'de yapılsın ve $w$, $v$'ye komşu olsun. Köşeler ve komşu çiftleri şöyledir:

| köşe | iki komşusu | $f$'nin önceki terimi | $f$'nin sonraki terimi |
| --- | --- | --- | --- |
| $v$ | $w$, $x$ | $(x - w)^2$ | $(x + y - w)^2$ |
| $x$ | $v$, $y$ | $(y - v)^2$ | $(-y - v)^2$ |
| $y$ | $x$, $z$ | $(z - x)^2$ | $(z + y - x - y)^2$ |
| $z$ | $y$, $w$ | $(w - y)^2$ | $(w + y)^2$ |
| $w$ | $z$, $v$ | $(v - z)^2$ | $(v - z - y)^2$ |

$y$ köşesindeki terim değişmez. Diğer dört terim şu kadar değişir:
$$ 2y(x - w) + y^2 , \quad 4yv , \quad 4yw , \quad -2y(v - z) + y^2 , $$
ve bunların toplamı $2y^2 + 2y(x + v + w + z) = 2y(v + x + y + z + w) = 2yS$ eder. $y \le -1$ ve $S \ge 1$ olduğundan $2yS$ değişimi en çok $-2$'dir. @thm:mono-stops teoremini $f/2$ fonksiyonuna uygularsak süreç en çok $f/2$ adım sonra durur.
:::

::: lean prop:mono-pentagon
:::

İspat, her adımda hangi negatif sayıyı seçtiğimizi önemsemez. Her seçim $f$'yi küçültür, bu yüzden her koşu durur. Sınır aslında $f/(2S)$'dir, çünkü her adım $f$'yi $2 \lvert y \rvert S \ge 2S$ kadar azaltır. @fig:mono-opening içinde $S = 3$'tür ve $f$ 42'den başlayarak ilk adımda $2 \cdot 3 \cdot 3 = 18$, diğer üç adımın her birinde 6 azalır.

İnsan $f$'yi nasıl bulabilir? İşte bir yol. Bir adım üç sayıyı değiştirir ve $y$ yalnızca işaret değiştirir, bu yüzden $y^2$ önce ve sonra aynıdır. Tek tek sayıların kareleri işe yaramaz, o zaman farkların karelerini deneriz. $y$'nin iki komşusunun farkı $z - x$ değerini korur, diğer farklar $\pm y$ kadar kayar. Karelerinin toplamı da $2y(\dots) + y^2$ biçimindeki terimlerle değişir ve şansımız varsa parantez içindeki terimler, pozitif olduğunu bildiğimiz $S$ toplamını verir. Burada verir. Bir monovaryant bulmak çoğu zaman bu tür bir araştırmadır: doğal bir tahminin değişimini yazın ve değişimin işareti açıkça görülene kadar tahmini düzeltin.

## Program olarak süreç

::: algorithm alg:mono-pentagon (Beşgen süreci)
1. hiçbir sayı negatif değilse durun
2. değilse $x_i < 0$ olan ilk köşe $i$ ve $y = x_i$ olsun
3. $y$'yi $x_{i-1}$'e ve $x_{i+1}$'e ekleyin ve $x_i$'yi $-y$ ile değiştirin
4. 1\. adıma gidin
:::

examples/D11/process programı bu süreci çalıştırır. Adım sayısına konan bir sınır, yanlış bir programın sonsuza kadar çalışmasını engeller. @prop:mono-pentagon gereğince $f/2$ sınırı her zaman yeterlidir.

```go file=examples/D11/process/process.go region=pentagon
states := [][5]int{x}
for step := 0; step < limit; step++ {
    i := 0
    for i < 5 && x[i] >= 0 {
        i++
    }
    if i == 5 {
        return states, true // no negative number: the process stops
    }
    y := x[i]
    x[(i+4)%5] += y
    x[i] = -y
    x[(i+1)%5] += y
    states = append(states, x)
}
return states, false
```

Testler, bileşenleri $-4$'ten $4$'e kadar olan ve toplamı pozitif olan her başlangıcı çalıştırır. Her biri için sürecin durduğunu, $f$'nin her adımda en az $2S$ azaldığını ve adım sayısının en çok $f/(2S)$ olduğunu kontrol ederler. @fig:mono-stop içindeki, $3, 1, -5, 2, 0$ durumundan başlayan koşuda $S = 1$'dir ve $f$ 92'den 2'ye düşerken 21 adım sürer.

::: check chk:mono-must-stop
1. Beşgen sürecini $1, 1, 1, 1, -3$ durumundan, her zaman ilk negatif sayıda çalıştırın. Kaç adım sürer? $f$'yi başlangıçta ve sonda hesaplayın.
2. Durumları gerçek sayılar olan, kesin bir monovaryantı bulunan ve hiç durmayan bir süreç bulun.
3. $n$ taşlık bir yığın, yığınlara bölünüyor. Bir hamle, en az 2 taşlık bir yığını alır ve onu daha küçük iki yığına böler. Sürecin durduğunu gösterin ve hamle sayısını bulun.
:::
