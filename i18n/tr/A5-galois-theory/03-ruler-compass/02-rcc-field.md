---
title: Çizilebilir sayılar bir cisim oluşturur
source: content/A5-galois-theory/03-ruler-compass/02-rcc-field.md
source_hash: "bfc76b9c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S16, dört işlemin ve karekökün çizilebilir uzunlukları yine çizilebilir uzunluklara dönüştürdüğünü gösterdi (@thm:cns-field). Önce bunu karmaşık sayılara genişletiriz. Sonra karşıtını ispatlarız: cetvel ve pergelle atılan bir adım, bir karekök almaktan fazlasını yapmaz.

## Toplamlar, çarpımlar ve karekökler

::: proposition prop:rcc-field (Çizilebilir sayılar bir cisim oluşturur) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
Çizilebilir sayılar $\mathbb{C}$'nin bir alt cismini oluşturur. $z$ çizilebilirse $z$'nin her iki karekökü ve $\bar z$ karmaşık eşleniği de çizilebilirdir.
:::

::: proof
Önce $a$ ve $b$ çizilebilir gerçek sayılar olsun. İkisi de pozitifse @thm:cns-field gereğince $a + b$, $ab$, $a/b$ ve $\sqrt a$ çizilebilir uzunluklardır, $\lvert a - b\rvert$ de öyledir. $-a$ noktası, merkezi 0 olan ve $a$'dan geçen çemberin gerçek eksenle kesiştiği ikinci noktadır. Yani işaretler sorun çıkarmaz ve çizilebilir gerçek sayılar, $\mathbb{R}$'nin, her pozitif elemanının çizilebilir bir karekökü bulunan bir alt cismini oluşturur.

Şimdi $z = a + bi$ ve $w = c + di$ çizilebilir olsun; $a, b, c, d$ gerçek sayılar. @prop:rcc-coordinates gereğince $a, b, c, d$ çizilebilirdir. Şu sayıların
$$ z \pm w = (a \pm c) + (b \pm d)i, \qquad zw = (ac - bd) + (ad + bc)i, \qquad \frac1z = \frac{a}{a^2 + b^2} - \frac{b}{a^2 + b^2}\,i $$
koordinatları çizilebilirdir, bu yüzden kendileri de çizilebilirdir. $\bar z = a - bi$ de öyledir. Karekök için, çizilebilir bir gerçek sayı olan $r = \sqrt{a^2 + b^2}$ sayısını alalım. Şunları tanımlayalım:
$$ x = \sqrt{\frac{r + a}{2}}, \qquad y = \pm\sqrt{\frac{r - a}{2}} , $$
burada $y$'nin işareti $b$'nin işaretine eşittir ($b = 0$ ise işaret önemli değildir). $r \geq \lvert a\rvert$ olduğundan iki kök içi de 0'dan küçük değildir, bu yüzden $x$ ve $y$ çizilebilirdir. O zaman $x^2 - y^2 = a$ ve $(2xy)^2 = r^2 - a^2 = b^2$ olur, $2xy$ de $b$ ile aynı işaretlidir. Dolayısıyla $(x + iy)^2 = a + bi$. Öbür karekök $-(x + iy)$'dir.
:::

@fig:rcc-square-root içindeki resim iki karekökü düzlemde gösterir. Gerçek olan, eksenlere yerleştirilmiş S16'daki çizimdir (@prop:cns-root). Karmaşık olan açıyı ikiye böler ve uzunluğun karekökünü alır; bu, yukarıdaki formülün kutupsal biçimidir.

::: figure fig:rcc-square-root {fig=a5-rcc-square-root width=0.95}
Solda: çapı $-a$'dan 1'e uzanan çember, sanal eksenle $i\sqrt a$ noktasında kesişir; burada $a = 2.5$. Bu, @prop:cns-root içindeki dik üçgendir. Sağda: $z = re^{i\varphi}$ sayısının bir karekökü $\sqrt r\,e^{i\varphi/2}$'dir; bu karekök, açı ikiye bölünerek ve uzunluğun karekökü alınarak çizilir.
:::

$\mathbb{Q}$, $\mathbb{C}$'nin en küçük alt cismi olduğundan her rasyonel sayı çizilebilirdir. $\sqrt{2 + \sqrt 3}$, $\sqrt[4]{5} = \sqrt{\sqrt 5}$ ve $\sqrt{1 + i}$ gibi sayılar da çizilebilirdir.

## Bir adım en çok bir karekök ekler

Karşıtı için koordinatları kaydeden bir cisim gerekir. $\mathbb{R}$'nin bir $F$ alt cismi için, bir noktanın iki koordinatı da $F$'de ise o noktaya $F$ üzerinde bir nokta deriz.

::: proposition prop:rcc-new-point-degree (Yeni bir noktanın derecesi 1 ya da 2'dir) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
$F$, $\mathbb{R}$'nin bir alt cismi olsun ve elimizdeki her nokta $F$ üzerinde olsun. O zaman bir adım daha atılarak elde edilen nokta, $d \geq 0$ olan bir $d \in F$ için $F(\sqrt d)$ üzerindedir. Özellikle $[F(\sqrt d) : F]$, 1 ya da 2'dir.
:::

::: proof
$F$ üzerindeki $(x_1, y_1)$ ve $(x_2, y_2)$ noktalarından geçen doğrunun denklemi şudur:
$$ (y_2 - y_1)(x - x_1) - (x_2 - x_1)(y - y_1) = 0 , $$
bu denklem $a, b, c \in F$ olmak üzere $ax + by = c$ biçimindedir. Merkezi $F$ üzerindeki bir $(p, q)$ noktası olan ve yarıçapı $F$ üzerindeki iki nokta arasındaki uzaklık olan bir çemberde $r^2 \in F$ olur. Onun $x^2 + y^2 - 2px - 2qy + (p^2 + q^2 - r^2) = 0$ denkleminin katsayıları $F$'dedir. Şimdi @fig:rcc-moves içindeki üç durumu ele alalım.

Tek bir noktada kesişen iki doğru, katsayıları $F$'de olan iki doğrusal denklem verir. Cramer kuralı bunları $F$ içinde çözer, bu yüzden nokta $F$ üzerindedir ve $d = 1$ yeter.

$ax + by = c$ doğrusu ve bir çember. $b \neq 0$ olsun; $a \neq 0$ durumu, $x$ ile $y$ yer değiştirince aynıdır. $y = (c - ax)/b$ ifadesini çemberin denkleminde yerine koyun. Bu, $A, B, C \in F$ ve $A = 1 + a^2/b^2 \neq 0$ olmak üzere $Ax^2 + Bx + C = 0$ verir. Gerçek bir çözüm şudur:
$$ x = \frac{-B \pm \sqrt d}{2A}, \qquad d = B^2 - 4AC \geq 0 , $$
bu yüzden $x$ ve sonra $y$, $F(\sqrt d)$ içindedir.

İki çember. Denklemlerini birbirinden çıkarın. $x^2 + y^2$ terimleri sadeleşir ve $F$ üzerinde bir doğrusal denklem kalır. Çemberlerin merkezleri farklıdır, çünkü merkezi aynı olan çemberler ya çakışır ya da hiç kesişmez. Bu yüzden doğrusal denklem sıfır denklem değildir ve ortak noktalardan geçen doğrunun denklemidir. Bu noktalar, bu doğrunun çemberlerden biriyle kesişim noktalarıdır; bu da önceki durumdur.

Son olarak $\sqrt d$, $x^2 - d \in F[x]$ polinomunun bir köküdür. Dolayısıyla $[F(\sqrt d) : F] \leq 2$ olur ve eşitlik ancak ve ancak $\sqrt d \notin F$ ise gerçekleşir.
:::

## İkinci dereceden genişlemeler kuleleri

Bir çizim bir adımlar zinciridir ve her adım derecesi 1 ya da 2 olan bir genişleme yapar. Derecesi 1 olan adımlar hiçbir şeyi değiştirmez, geri kalanlar derecesi 2 olan genişlemelerden bir zincir oluşturur.

::: definition def:rcc-quadratic-tower (İkinci dereceden genişlemeler kulesi)
$\mathbb{C}$'nin alt cisimlerinden oluşan ve $i = 1, \dots, n$ için $[K_i : K_{i-1}] = 2$ koşulunu sağlayan
$$ \mathbb{Q} = K_0 \subset K_1 \subset \dots \subset K_n $$
biçimindeki bir zincire **ikinci dereceden genişlemeler kulesi** (tower of quadratic extensions) denir. Kule yasası gereğince $[K_n : \mathbb{Q}] = 2^n$ olur.
:::

::: lean def:rcc-quadratic-tower
:::

Cisimde $2 \neq 0$ olduğu sürece, derecesi 2 olan bir genişleme her zaman bir karekökle yapılır. $[L : K] = 2$ olsun ve $\alpha \in L \setminus K$ alalım. O zaman $L = K(\alpha)$ olur ve $\alpha$'nın $K$ üzerinde bir minimal polinomu $x^2 + bx + c$ vardır. Tam kareye tamamlarsak $(\alpha + b/2)^2 = b^2/4 - c$ elde ederiz. Yani $L = K(\sqrt d)$ olur; burada $d = b^2/4 - c \in K$ ve $\sqrt d$, $\alpha + b/2$ anlamına gelir.

::: theorem thm:rcc-tower (Çizilebilir olmak, bir karekökler kulesi demektir) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
Bir $z$ karmaşık sayısı, ancak ve ancak $z \in K_n$ olacak biçimde bir $\mathbb{Q} = K_0 \subset \dots \subset K_n$ ikinci dereceden genişlemeler kulesi varsa çizilebilirdir.
:::

::: proof
$z = x + iy$ çizilebilir olsun ve yeni noktaları sırayla $P_1, \dots, P_m$ ve $P_m = z$ olan bir çizimle elde edilmiş olsun. $F_0 = \mathbb{Q}$ olsun ve $F_j$, $F_{j-1}$ üzerinde $P_j$'nin koordinatlarıyla üretilen cisim olsun. Her $F_j$, $\mathbb{R}$'nin bir alt cismidir. $0, 1, P_1, \dots, P_{j-1}$ noktaları $F_{j-1}$ üzerinde olduğundan @prop:rcc-new-point-degree gereğince $[F_j : F_{j-1}]$ 1 ya da 2'dir. Derecesi 1 olan adımları çıkarın. Geriye kalan, tepesi $F_m \subset \mathbb{R}$ olan ikinci dereceden genişlemeler kulesidir ve $x, y \in F_m$. $F_m \subset \mathbb{R}$ olduğundan $F_m(i)$ cismi $F_m$ üzerinde 2. derecedendir. Bu cisim $z$'yi içerir, yani kuleyi tepesinde $z$ olan bir kuleye genişletir.

Tersine, $K_i$'nin her elemanının çizilebilir olduğunu $i$ üzerinden tümevarımla gösterelim. $i = 0$ için $K_0 = \mathbb{Q}$ olduğundan bu, @prop:rcc-field gereğince doğrudur. $i \geq 1$ olsun. Teoremden önceki açıklama gereğince $d \in K_{i-1}$ için $K_i = K_{i-1}(\sqrt d)$ olur. Tümevarımla $d$ çizilebilirdir, @prop:rcc-field gereğince $\sqrt d$ de çizilebilirdir. $K_i$'nin her elemanı $a, b \in K_{i-1}$ için $a + b\sqrt d$ biçimindedir, bu yüzden @prop:rcc-field gereğince çizilebilirdir.
:::

Demek ki çizilebilir sayılar, $\mathbb{C}$'nin karekökler altında kapalı olan en küçük alt cismini oluşturur. @fig:rcc-tower içindeki resim, bir kuleyi her düzeyde yeni bir noktayla üç düzey boyunca izler.

::: figure fig:rcc-tower {fig=a5-rcc-tower width=0.95}
Solda: her adımda derecesi 2 olan $\mathbb{Q} \subset \mathbb{Q}(\sqrt 3) \subset \mathbb{Q}(\sqrt 3, \sqrt{2 + \sqrt 3}) \subset \mathbb{Q}(\sqrt 3, \sqrt{2 + \sqrt 3}, i)$ kulesi. Sağda: her düzeyde yeni olan bir nokta: $\sqrt 3$, sonra $\sqrt{2 + \sqrt 3} = 2\cos 15^\circ$, sonra birim çember üzerinde $e^{i\pi/12}$.
:::

::: example ex:rcc-tower-15 (15 derecelik açı)
Yarım açı formülüne göre $\cos^2 15^\circ = \frac{1 + \cos 30^\circ}{2} = \frac{2 + \sqrt 3}{4}$. Yani $2\cos 15^\circ = \sqrt{2 + \sqrt 3}$ ve iki kök içinin çarpımı 1 olduğundan $2\sin 15^\circ = \sqrt{2 - \sqrt 3} = 1/\sqrt{2 + \sqrt 3}$ olur. $K_1 = \mathbb{Q}(\sqrt 3)$ ve $K_2 = K_1(\sqrt{2 + \sqrt 3})$ alın. $\sqrt{2 + \sqrt 3} = (\sqrt 6 + \sqrt 2)/2$ olduğundan $K_2$ cismi $\mathbb{Q}(\sqrt 2, \sqrt 3)$'tür ve $\mathbb{Q}$ üzerinde 4. derecedendir (@ex:fext-degrees). Yani $[K_2 : K_1] = 2$. O zaman $K_3 = K_2(i)$, $e^{i\pi/12} = \cos 15^\circ + i\sin 15^\circ$ sayısını içerir ve $15^\circ$'lik açı çizilebilirdir.
:::

## Bir formülden kule okumak

İç içe karekökler içeren bir formül bir kule verir: karekökleri içten dışa doğru sıralayın. Her biri, kendinden öncekilerin ürettiği cisimdedir, bu yüzden her adımın derecesi 1 ya da 2'dir. `construct` paketi bunu yapar.

::: algorithm alg:rcc-tower-check (İç içe bir karekökün kulesi)
1. ifadeyi içten dışa doğru dolaşın
2. | her $\sqrt r$ karekökünde, $r$ bir rasyonel sayının karesiyse ya da daha önce görüldüyse onu atlayın
3. | aksi hâlde $r$'yi listeye ekleyin
4. $r_1, \dots, r_k$ listesini ve $2^k$ sınırını döndürün
:::

```go file=examples/A5/construct/construct.go region=tower
// Tower lists the radicands of the square roots that e needs, inner ones
// first, so that the i-th square root lies in the field generated over Q by
// the ones before it. A radicand that is the square of a rational number
// needs no step, and a radicand met twice is listed once. The degree of e
// over Q divides 2^k, where k is the length of the list.
func Tower(e Expr) []string {
    var out []string
    seen := map[string]bool{}
    var walk func(Expr)
    walk = func(e Expr) {
        switch x := e.(type) {
        case Bin:
            walk(x.L)
            walk(x.R)
        case Sqrt:
            walk(x.X)
            if n, ok := x.X.(Num); ok && rationalSquareRoot(n.R) {
                return
            }
            if s := x.X.String(); !seen[s] {
                seen[s] = true
                out = append(out, s)
            }
        }
    }
    walk(e)
    return out
}

// DegreeBound returns 2^k for the k steps of Tower(e).
func DegreeBound(e Expr) int { return 1 << len(Tower(e)) }

```

Bu sırayla kurulan $\mathbb{Q}(\sqrt{r_1}, \dots, \sqrt{r_k})$ cismi, her adımının derecesi 1 ya da 2 olan bir zincirin tepesidir. Dolayısıyla sayının $\mathbb{Q}$ üzerindeki derecesi $2^k$'yi böler. Daha küçük de olabilir, çünkü listedeki bir karekök kendinden önceki cisimde zaten bulunabilir.

::: example ex:rcc-gauss-17 (17 kenarlı çokgen için Gauss formülü)
Gauss 1796'da şunu buldu:
$$ 16\cos\frac{2\pi}{17} = -1 + \sqrt{17} + \sqrt{34 - 2\sqrt{17}} + 2\sqrt{17 + 3\sqrt{17} - \sqrt{34 - 2\sqrt{17}} - 2\sqrt{34 + 2\sqrt{17}}} . $$
@alg:rcc-tower-check dört kök içi listeler: $17$, $34 - 2\sqrt{17}$, $34 + 2\sqrt{17}$ ve uzun olan. Böylece sınır $2^4 = 16$ olur ve `TestTowerHeptadecagon` testi değeri dokuz ondalık basamağa kadar kontrol eder. Gerçek derece 8'dir. İkinci ve üçüncü karekökün çarpımı $\sqrt{34^2 - 4 \cdot 17} = 8\sqrt{17}$'dir, bu yüzden üçüncüsü ilk ikisinin cismindedir. Formülün nereden geldiğini Bölüm 7 açıklar.
:::

::: check chk:rcc-field
1. @prop:rcc-field içindeki formülle $\sqrt{i}$ ve $\sqrt{-3 + 4i}$ sayılarını $x + iy$ biçiminde yazın.
2. $F$ üzerindeki iki noktadan geçen bir doğru ile $x^2 + y^2 = 2$ çemberi kesişiyor. $y = x$ doğrusu ile bu çemberin kesişim noktaları hangi cisim üzerindedir?
3. Tepesi $\sqrt{1 + \sqrt 2}$ sayısını içeren bir ikinci dereceden genişlemeler kulesi verin.
:::
