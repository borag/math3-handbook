---
title: "İdealler ve formlar"
source: content/T2-algebraic-number-theory/08-quadratic-fields/04-qfld-forms.md
source_hash: "722e991e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{p}_2$ ideali üzerindeki norm, @sec:qfld-opening kısmında $2x^2 + 2xy + 3y^2$ formunu verdi. Bu kısımda her ideal bir form verir ve her form bir idealden gelir. Sonra formları sayarız.

## Formlar ve sınıfları

$a, b, c \in \mathbb{Z}$ olan bir $f(x, y) = ax^2 + bxy + cy^2$ polinomuna *form* deriz. Onu $[a, b, c]$ diye yazarız. Diskriminantı $b^2 - 4ac$'dir. $\gcd(a, b, c) = 1$ ise form *ilkeldir*. Şu eşitlikten,
$$ 4a f(x, y) = (2ax + by)^2 - (b^2 - 4ac)y^2 $$ {#eq:qfld-complete-square}
diskriminantı negatif olan bir formun değerlerinin hep aynı işaretli olduğunu görürüz. Bu işaret pozitifse, yani $a > 0$ ise form *pozitif tanımlıdır*. Diskriminantı pozitif olan bir form pozitif ve negatif değerler alır.

$d$ temel diskriminantsa, diskriminantı $d$ olan her form ilkeldir. Bir $p$ asalı $a$, $b$ ve $c$'yi bölseydi $d/p^2 = (b/p)^2 - 4(a/p)(c/p)$, $4$ modülünde $0$ ya da $1$ olurdu. Tek sayı olan $p$ için bu, $p^2 \nmid d$ olmasıyla çelişir. $p = 2$ için ise $d/4 = m \equiv 2, 3 \pmod 4$ olmasıyla çelişir.

Değişkenleri, determinantı $1$ olan bir tam sayı matrisiyle değiştirebiliriz. Şu koşul sağlanıyorsa iki $f$ ve $g$ formu *öz denktir*, $f \sim g$:
$$ g(x, y) = f(px + qy, rx + sy), \qquad p, q, r, s \in \mathbb{Z}, \quad ps - qr = 1 . $$ {#eq:qfld-equivalence}
Bu matrisler $\mathrm{SL}_2(\mathbb{Z})$ grubunu oluşturur, dolayısıyla bu bir denklik bağıntısıdır. Bir *form sınıfı*, öz denkliğin bir sınıfıdır. Diskriminant $(ps - qr)^2 = 1$ ile çarpılır ve denk formların değerleri aynıdır. İki adım her zaman kullanılır:
$$ [a, b, c] \sim [a, b + 2ak, ak^2 + bk + c], \qquad [a, b, c] \sim [c, -b, a] . $$ {#eq:qfld-steps}
Birincisi $x$'in yerine $x + ky$'yi, ikincisi $(x, y)$'nin yerine $(-y, x)$'i koyar. $-1$ determinantına da izin verilseydi $[a, b, c]$ ve $[a, -b, c]$ her zaman denk olurdu. Aşağıdaki grup yapısı kaybolurdu.

## İdeallerden formlara

$\mathfrak{a}$, $\mathcal{O}_K$'nin sıfırdan farklı bir kesirli ideali olsun. $n$, $n\mathfrak{a} \subseteq \mathcal{O}_K$ olan bir pozitif tam sayı olmak üzere $\operatorname{N}\mathfrak{a} = \operatorname{N}(n\mathfrak{a})/n^2$ koyarız. @thm:idfn-norm-multiplicative gereğince bu $n$'ye bağlı değildir ve norm çarpımsal kalır. @prop:idfn-norm-principal gereğince $\operatorname{N}(\lambda\mathcal{O}_K) = \lvert \operatorname{N}(\lambda) \rvert$'dır.

$\alpha, \beta$, $\mathfrak{a}$'nın $\mathbb{Z}$ üzerinde bir tabanı olsun. @prop:nrmd-change ve @prop:idfn-norm-determinant gereğince, $n$ ile çarptıktan sonra, $(\alpha\beta' - \alpha'\beta)^2 = \operatorname{disc}(\alpha, \beta) = (\operatorname{N}\mathfrak{a})^2 d$'dir. Demek ki $\alpha'\beta - \alpha\beta' = \pm\operatorname{N}\mathfrak{a}\sqrt d$ olur. İşaret $+$ ise tabana *yönlü* deriz. $d < 0$ için bu, $\beta/\alpha$'nın üst yarı düzlemde olduğu anlamına gelir. $(\alpha, \beta)$ ve $(\alpha, -\beta)$'dan yalnız biri yönlüdür ve iki yönlü tabandan biri ötekine $\mathrm{SL}_2(\mathbb{Z})$'nin bir matrisiyle dönüşür. Yönlü bir tabanın formu şudur:
$$ f_{\mathfrak{a}}(x, y) = \frac{\operatorname{N}(\alpha x + \beta y)}{\operatorname{N}\mathfrak{a}} . $$ {#eq:qfld-form-of-ideal}

::: example ex:qfld-form-of-ideal (Bir taban elemanı rasyonel tam sayı olan idealler)
@prop:idfn-quadratic-ideals gereğince $\mathcal{O}_K$'nin her ideali şu idealin rasyonel bir katıdır:
$$ \mathfrak{a} = \mathbb{Z}a + \mathbb{Z}\frac{b + \sqrt d}{2}, \qquad a \geq 1, \quad b^2 - d = 4ac \text{ ve } c \in \mathbb{Z} , $$ {#eq:qfld-standard-ideal}
burada $b$, $2a$ modülünde bir sayıdır ve $\operatorname{N}\mathfrak{a} = a$'dır. Taban yönlüdür, çünkü $\alpha'\beta - \alpha\beta' = a\sqrt d$'dir. Formu şudur:
$$ \frac1a\Bigl(a^2x^2 + abxy + \frac{b^2 - d}{4}y^2\Bigr) = ax^2 + bxy + cy^2 . $$
Demek ki $[a, b, c]$ ile @eq:qfld-standard-ideal ideali birbirine aittir. $\mathcal{O}_K$ için $a = 1$ ve $b = 0$ ya da $1$ alırız. Form, $x^2 - \frac d4y^2$ ya da $x^2 + xy + \frac{1 - d}{4}y^2$ *esas formudur*.
:::

Hangi idealler denk formlar verir? Normu negatif olan bir $\lambda$ elemanı @eq:qfld-form-of-ideal içindeki işareti değiştirir, dolayısıyla alışılmış sınıflar fazla büyüktür. $\operatorname{N}(\lambda) > 0$ ile $\mathfrak{a} = \lambda\mathfrak{b}$ ise iki ideal aynı *dar sınıftadır*. $\mathfrak{a}$'nın dar sınıfı için $[\mathfrak{a}]^+$ yazarız.

::: definition def:qfld-narrow (Dar sınıf grubu)
$\operatorname{Cl}^+(K)$ **dar sınıf grubu** (narrow class group), $\mathcal{O}_K$'nin sıfırdan farklı kesirli ideallerinin grubunun, $\operatorname{N}(\lambda) > 0$ olan $\lambda\mathcal{O}_K$ esas ideallerinin grubuna bölümüdür. Mertebesi $h^+(d)$'dir; $\operatorname{Cl}(K)$'nin mertebesi ise $h(d)$ sınıf sayısıdır.
:::

::: lean def:qfld-narrow
:::

$d < 0$ için sıfırdan farklı bir elemanın her normu pozitiftir, dolayısıyla $\operatorname{Cl}^+(K) = \operatorname{Cl}(K)$'dir. $d > 0$ için $\operatorname{Cl}(K)$ grubu $\operatorname{Cl}^+(K)$'nin bir bölümüdür. Bunları @prop:qfld-narrow önermesinde karşılaştırırız. Her iki durumda da $[\mathfrak{a}']^+$, $[\mathfrak{a}]^+$'nın tersidir, çünkü $\mathfrak{a}\mathfrak{a}' = (\operatorname{N}\mathfrak{a})$ (@lem:idfn-conjugate) ve $\operatorname{N}(\operatorname{N}\mathfrak{a}) > 0$'dır.

::: theorem thm:qfld-forms (İdeallerin dar sınıfları form sınıflarıdır) {lean="none: Mathlib has no binary quadratic forms with their classes under the changes of variables of determinant 1"}
$d$ bir temel diskriminant olsun. $\mathfrak{a} \mapsto f_{\mathfrak{a}}$ dönüşümü, $\operatorname{Cl}^+(K)$'den diskriminantı $d$ olan formların sınıflarına bir birebir örten dönüşüm verir; burada $d < 0$ için yalnızca pozitif tanımlı formlar alınır.
:::

::: proof
*Formun katsayıları tam sayı ve diskriminantı $d$'dir.* Katsayılar, $\operatorname{N}\mathfrak{a}$'ya bölünmüş olarak $\alpha\alpha'$, $\alpha\beta' + \alpha'\beta$ ve $\beta\beta'$'dür. Bu üç sayı rasyoneldir ve $\mathfrak{a}\mathfrak{a}' = \operatorname{N}\mathfrak{a} \cdot \mathcal{O}_K$'dedir, dolayısıyla bölümler tam sayıdır. Diskriminant $(\alpha\beta' - \alpha'\beta)^2/(\operatorname{N}\mathfrak{a})^2 = d$'dir. $d < 0$ için değerler pozitiftir.

*Sınıf iyi tanımlıdır.* Başka bir yönlü taban öz denk bir form verir. $\operatorname{N}(\lambda) > 0$ ise $\lambda\alpha, \lambda\beta$, $\lambda\mathfrak{a}$'nın bir tabanıdır. Yönlüdür, çünkü $\alpha'\beta - \alpha\beta'$, $\operatorname{N}(\lambda)$ ile çarpılır. @eq:qfld-form-of-ideal içindeki payın ve paydanın ikisi de $\operatorname{N}(\lambda)$ ile çarpılır, dolayısıyla form aynıdır.

*Örten.* $f = [a, b, c]$'nin diskriminantı $d$ olsun. $d > 0$ ve $a < 0$ ise $f(p, r) > 0$ olan, aralarında asal $p, r$ tam sayılarını seçin ve bunları determinantı $1$ olan bir matrise tamamlayın. Yeni ilk katsayı $f(p, r)$'dir. Demek ki $a > 0$ varsayabiliriz ve @ex:qfld-form-of-ideal, formu $f$ olan bir ideal verir.

*Birebir.* $\mathfrak{a}$ ve $\mathfrak{b}$'nin formları denk olsun. Bir taban değişikliğinden sonra ikisinin de, $\alpha, \beta$ ve $\gamma, \delta$ yönlü tabanları için aynı $[a, b, c]$ formu vardır. $\theta = \beta/\alpha$ koyun. $\operatorname{N}(\alpha x + \beta y) = \operatorname{N}(\alpha)(x + \theta y)(x + \theta'y)$ ve $\operatorname{N}(\alpha) = a\operatorname{N}\mathfrak{a}$'dan $\theta + \theta' = b/a$ elde ederiz. Yön $\theta - \theta' = \operatorname{N}\mathfrak{a}\sqrt d/\operatorname{N}(\alpha) = \sqrt d/a$ verir. Demek ki şu geçerlidir:
$$ \frac\beta\alpha = \theta = \frac{b + \sqrt d}{2a} , $$ {#eq:qfld-root}
ve $\delta/\gamma$ aynı sayıdır. Buradan $\lambda = \gamma/\alpha$ ile $\mathfrak{b} = \gamma(\mathbb{Z} + \mathbb{Z}\theta) = \lambda\mathfrak{a}$ olur. Normu $\operatorname{N}(\gamma)/\operatorname{N}(\alpha) = \operatorname{N}\mathfrak{b}/\operatorname{N}\mathfrak{a} > 0$'dır.
:::

$\mathfrak{a}'$'nün sınıfı $[a, -b, c]$'ye aittir, çünkü $\alpha', -\beta'$, $\mathfrak{a}'$'nün yönlü bir tabanıdır. Bu form $[a, b, c]$'nin *karşıtıdır* ve aynı değerleri alır. Bir sonraki lemma değerlerin ne anlama geldiğini söyler.

::: lemma lem:qfld-values (Bir formun değerleri ideallerin normlarıdır) {lean="none: the lemma uses the binary quadratic forms attached to ideals, which Mathlib does not have"}
$n$ bir pozitif tam sayı olsun. $f_{\mathfrak{a}}$ formu ancak ve ancak $\mathfrak{a}$'nın dar sınıfı $\mathcal{O}_K$'nin normu $n$ olan bir idealini içeriyorsa $n$ değerini alır.
:::

::: proof
$f_{\mathfrak{a}}$ ve $f_{\mathfrak{a}'}$'nün değerleri aynı olduğundan $\mathfrak{a}'$'nün sınıfında bir $\mathfrak{c}$ ideali arayabiliriz. $n = f_{\mathfrak{a}}(x, y)$ ise $\xi = \alpha x + \beta y$ koyun. O zaman $\xi \in \mathfrak{a}$'dır, dolayısıyla $\mathcal{O}_K$'nin bir $\mathfrak{c}$ ideali ile $\xi\mathcal{O}_K = \mathfrak{a}\mathfrak{c}$ olur. Burada $\operatorname{N}(\xi) = n\operatorname{N}\mathfrak{a} > 0$'dır, dolayısıyla $\operatorname{N}\mathfrak{c} = n$'dir ve $\mathfrak{c}$ ters sınıftadır. Tersine, $\operatorname{N}(\xi) > 0$ ve $\operatorname{N}\mathfrak{c} = n$ ile $\mathfrak{a}\mathfrak{c} = \xi\mathcal{O}_K$ ise $\xi \in \mathfrak{a}$'dır ve $f_{\mathfrak{a}}$, $\operatorname{N}(\xi)/\operatorname{N}\mathfrak{a} = n$ değerini alır.
:::

Bir $p$ asalı için bu kesindir. $p$ atıl ise diskriminantı $d$ olan hiçbir form $p$ değerini almaz. İdealler olarak $p = \mathfrak{p}\mathfrak{p}'$ ya da $p = \mathfrak{p}^2$ ise $p$ değerini alan formlar $\mathfrak{p}$ ve $\mathfrak{p}'$'nün sınıflarındakilerdir. Bu iki sınıf birbirinin tersidir.

## İndirgenmiş formlar

$d < 0$ olsun. Şimdi her sınıfta tek bir form seçiyoruz.

::: theorem thm:qfld-reduced (Negatif diskriminantlı indirgenmiş formlar) {lean="none: Mathlib has no reduction theory of positive definite binary quadratic forms"}
$d < 0$ bir temel diskriminant olsun. Diskriminantı $d$ olan pozitif tanımlı formların her sınıfı, şu koşulları sağlayan tam olarak bir $[a, b, c]$ formu içerir:
$$ \lvert b \rvert \leq a \leq c, \qquad \text{ve } b \geq 0 \text{; bu sonuncusu şu durumda: } \lvert b \rvert = a \text{ ya da } a = c . $$ {#eq:qfld-reduced}
Bu form $a \leq \sqrt{\lvert d \rvert/3}$'ü sağlar. Demek ki $h(d)$ sınıf sayısı sonludur ve bu *indirgenmiş formların* sayısıdır.
:::

::: proof
*Varlık.* Sınıfta $a$'sı olabildiğince küçük olan bir $[a, b, c]$ formu alın. @eq:qfld-steps içindeki birinci adımla, $a$'yı değiştirmeden $-a < b \leq a$'ya ulaşabiliriz. İkinci adım gereğince $c$ de bir ilk katsayıdır, dolayısıyla $c \geq a$'dır. $a = c$ ve $b < 0$ ise ikinci adım $[a, -b, a]$ verir. Demek ki bütün koşullar sağlanır.

*Sınır.* $\lvert d \rvert = 4ac - b^2 \geq 4a^2 - a^2 = 3a^2$'dir. Her $a$ için sonlu sayıda $b$ vardır ve $c$, $a$ ve $b$ tarafından belirlenir.

*Teklik.* $f = [a, b, c]$, @eq:qfld-reduced koşullarını sağlasın. İkisi de $0$'dan farklı olan $x, y$ için $\mu = \min(\lvert x \rvert, \lvert y \rvert)$ olsun. O zaman şu geçerlidir:
$$ f(x, y) \geq a x^2 - \lvert b \rvert\lvert xy \rvert + cy^2 \geq (a - \lvert b \rvert + c)\mu^2 \geq c . $$ {#eq:qfld-minima}
İkinci adımı görmek için $\lvert x \rvert \geq \lvert y \rvert$ olsun. O zaman $ax^2 - \lvert b \rvert\lvert xy \rvert \geq (a - \lvert b \rvert)x^2 \geq (a - \lvert b \rvert)y^2$ olur. Öteki durum, $a$ yerine $c$ ile aynıdır. Demek ki $a$, $f$'nin sıfırdan farklı bir vektördeki en küçük değeridir ve $y = 0$ ekseni üzerinde olmayan vektörlerdeki değerler, $f(0, 1) = c$ olmak üzere, en az $c$'dir.

$g = [a_1, b_1, c_1]$, sınıfta @eq:qfld-reduced koşullarını sağlayan ikinci bir form olsun. En küçük değer aynıdır, dolayısıyla $a_1 = a$'dır. $a < c$ ise değeri $a$ olan vektörler yalnızca $\pm(1, 0)$'dır. Demek ki $g$'nin de $a$ değerini aldığı yalnızca iki vektör vardır, buradan $c_1 > a$ olur. @eq:qfld-equivalence içindeki matris $(1, 0)$'ı $\pm(1, 0)$'a gönderir, dolayısıyla bir $k$ için $g(x, y) = f(x + ky, y)$ ve $b_1 = b + 2ak$ olur. $b$ ve $b_1$'in ikisi de $-a < b \leq a$ aralığındadır, dolayısıyla $b_1 = b$ ve $g = f$'dir. $a = c$ ise $c_1 = a$ da olur, çünkü öyle olmasaydı, $f$ ve $g$'nin yerleri değiştirilmiş olarak birinci durum $c > a$ verirdi. O zaman $b_1^2 = d + 4a^2 = b^2$'dir ve ikisi de $\geq 0$'dır. Demek ki $g = f$'dir.
:::

Bir form bir değeri kaç kez alır? $\mathrm{SL}_2(\mathbb{Z})$'nin $f_{\mathfrak{a}}$'yı değiştirmeyen matrisleri, $\mathfrak{a}$'nın yönlü bir tabanını, formu aynı olan başka bir tabana götürür. @eq:qfld-root gereğince iki taban birbirinden, $\lambda\mathfrak{a} = \mathfrak{a}$ ve $\operatorname{N}(\lambda) = 1$ olan bir $\lambda$ çarpanıyla ayrılır. Demek ki bu matrisler normu $1$ olan birimlere karşılık gelir. $d < 0$ için bunlardan $w = 2$ tane vardır, ama $d = -4$ için $w = 4$ ve $d = -3$ için $w = 6$'dır. @lem:qfld-values lemmasının ispatı gereğince $f_{\mathfrak{a}}(x, y) = p$'nin çözümleri $\mathfrak{p}$ ve $\mathfrak{p}'$'nden gelir. Demek ki parçalanan bir $p$ asalı, iki karşıt sınıfın her biri tarafından $w$ kez ya da mertebesi en çok $2$ olan bir sınıf tarafından $2w$ kez alınır. Örneğin $29 = x^2 + 5y^2$'nin, $(\pm 3, \pm 2)$ olmak üzere dört çözümü, $3 = 2x^2 + xy + 3y^2$'nin ise, $(0, \pm 1)$ olmak üzere iki çözümü vardır.

Varlık ispatı bir algoritmadır. $b$'yi $-a < b \leq a$'ya kaydırın, $c < a$ ise $a$ ve $c$'nin yerlerini değiştirin ve yineleyin. İlk katsayı her seferinde azalır, dolayısıyla bu biter. @fig:qfld-reduction, diskriminantı $-83$ olan $[31, 45, 17]$ formunu izler.

::: figure fig:qfld-reduction {fig=t2-qfld-reduction width=0.95}
$[31, 45, 17]$'den $[3, -1, 7]$'ye giden yoldaki formların $\tau = (-b + \sqrt d)/(2a)$ kökleri. Bir kaydırma $\tau$'yu $\lvert \operatorname{Re}\tau \rvert \leq \frac12$ şeridine taşır; bir yer değiştirme ise, birim çemberin altındaki bir noktayı yukarı kaldıran $\tau \mapsto -1/\tau$ dönüşümüdür. Süreç boyalı bölgede durur.
:::

::: algorithm alg:qfld-class-number (Negatif bir diskriminantın sınıf sayısı) {lean="none: the algorithm counts reduced forms, and Mathlib has no reduction theory of binary quadratic forms"}
Girdi: bir $d < 0$ temel diskriminantı ya da birinci fonksiyon için pozitif tanımlı bir form. Çıktı: verilen formun sınıfındaki indirgenmiş form; bütün indirgenmiş formların, uzunluğu $h(d)$ olan listesi.

```go file=examples/T2/quadratic/quadratic.go region=classnumber
// Reduce returns the reduced form that is properly equivalent to the positive
// definite form f.
func Reduce(f Form) Form {
    a, b, c := f.A, f.B, f.C
    for {
        k := floorDiv(a-b, 2*a) // now -a < b + 2ak <= a
        b, c = b+2*a*k, c+k*b+a*k*k
        if a <= c {
            break
        }
        a, b, c = c, -b, a
    }
    if a == c {
        b = abs(b)
    }
    return Form{a, b, c}
}

// Reduced returns the reduced forms of the fundamental discriminant d < 0.
// Their number is the class number.
func Reduced(d int64) []Form {
    var fs []Form
    for a := int64(1); 3*a*a <= -d; a++ {
        for b := -a + 1; b <= a; b++ {
            if (b*b-d)%(4*a) != 0 {
                continue
            }
            c := (b*b - d) / (4 * a)
            if a < c || a == c && b >= 0 {
                fs = append(fs, Form{a, b, c})
            }
        }
    }
    return fs
}
```
:::

::: example ex:qfld-class-numbers (Küçük sınıf sayıları)
$d = -20$ için $a \leq \sqrt{20/3} < 3$ olması ve $b$'nin çift sayı olması gerekir. $[1, 0, 5]$ ve $[2, 2, 3]$ formları indirgenmiştir. $a = 2$, $b = 0$ için $c = 20/8$ sayısı bir tam sayı değildir. Demek ki $h(-20) = 2$'dir.

$d = -23$ için $a \leq 2$ olması ve $b$'nin tek sayı olması gerekir. $a = 1$ için $[1, 1, 6]$ vardır. $a = 2$ için $[2, 1, 3]$ ve $[2, -1, 3]$ vardır. Demek ki $h(-23) = 3$'tür. Son iki form karşıttır ve öz denk değildir (@fig:qfld-shapes).

$d = -163$ için $a \leq 7$ olması ve $\lvert b \rvert \leq a$ olmak üzere $b$'nin tek sayı olması gerekir. $b = \pm 1, \pm 3, \pm 5, \pm 7$ için $ac = (b^2 + 163)/4$ çarpımı $41$, $43$, $47$ ya da $53$'tür. Bunlar asaldır, dolayısıyla $a = 1$'dir ve biricik form $[1, 1, 41]$'dir. Demek ki $h(-163) = 1$'dir. Aynı biçimde $h(-19) = 1$'dir, çünkü $a \leq 2$'dir ve $b = \pm 1$ için $ac = 5$'tir.

Program $h(-47) = 5$, $h(-56) = 4$, $h(-71) = 7$ ve $h(-104) = 6$ bulur. Son sayı @prop:idfn-class-26 önermesiyle uyuşur.
:::

::: figure fig:qfld-shapes {fig=t2-qfld-shapes width=0.95}
$d = -23$ için üç sınıf. Solda, indirgenmiş formların, indirgenmiş formlar bölgesindeki $\tau$ kökleri, kafeslerinin resimlerinin harfleriyle. Sağda, $[1, 1, 6]$, $[2, 1, 3]$ ve $[2, -1, 3]$ için $\mathbb{Z} + \mathbb{Z}\tau$ kafesleri. İkincisi ve üçüncüsü birbirinin ayna görüntüsüdür.
:::

::: pitfall pit:qfld-proper (Yönü hesaba katmadan saymak)
$[2, 1, 3]$ ve $[2, -1, 3]$ formları aynı değerleri alır ve $y \mapsto -y$ değişikliği birini ötekine götürür. Bunları bir sayarsanız $h(-23) = 3$ yerine $2$ elde edersiniz. $2$ sayısı burada bir grubun mertebesi değildir. Ama $[2, 2, 3]$ ve $[2, -2, 3]$, $x \mapsto x - y$ kaydırmasıyla öz denktir. Demek ki bunlardan yalnız biri indirgenmiş formların listesindedir.
:::

::: check chk:qfld-forms
1. $\mathbb{Z}3 + \mathbb{Z}(1 + \sqrt{-26})$ idealinin formunu bulun. İndirgenmiş midir?
2. $[3, 4, 6]$ ve $[3, -4, 6]$'nın aynı sınıfta olmadığını, $[5, 4, 5]$ ve $[5, -4, 5]$'in ise aynı sınıfta olduğunu gösterin.
3. Hangi $n \leq 10$ pozitif tam sayıları $[2, 1, 3]$'ün değeridir? $n = 4$ için onun sınıfında, normu $4$ olan bir ideal bulun.
:::
