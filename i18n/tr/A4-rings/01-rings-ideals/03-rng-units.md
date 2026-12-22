---
title: Tersinir elemanlar ve sıfır bölenler
source: content/A4-rings/01-rings-ideals/03-rng-units.md
source_hash: "dab96735"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Q}$ içinde sıfırdan farklı her sayıya bölebiliriz. $\mathbb{Z}$ içinde yalnızca $1$ ve $-1$'e bölebiliriz. $\mathbb{Z}/12$ içinde ise sıfırdan farklı elemanlar, açılıştaki resmin gösterdiği gibi iki türe ayrılır. Bu kısım, bir halkada bulunabilecek eleman türlerine ad verir.

## Tersinir elemanlar

::: definition def:rng-unit (Tersinir eleman)
$R$ bir halka olsun. $R$'nin bir $a$ elemanı için $ab = ba = 1$ olacak biçimde $R$'de bir $b$ elemanı varsa $a$'ya **tersinir eleman** (unit) denir. $R$'nin tersinir elemanlarının kümesi $R^{\times}$ ile yazılır.
:::

::: lean def:rng-unit
:::

$b$ ve $b'$ böyle iki eleman ise $b = b(ab') = (ba)b' = b'$ olur. Yani $b$ elemanı tektir. Ona $a$'nın tersi deriz ve $a^{-1}$ yazarız.

::: proposition prop:rng-units-group (Tersinir elemanlar bir grup oluşturur)
Her $R$ halkası için, tersinir elemanların $R^{\times}$ kümesi, $R$'nin çarpmasına göre bir gruptur.
:::

::: proof
$1 \cdot 1 = 1$ olduğundan $1$ birim elemanı tersinirdir. $a$ ve $b$ tersinir ise $(ab)(b^{-1}a^{-1}) = a(bb^{-1})a^{-1} = aa^{-1} = 1$ olur ve aynı biçimde $(b^{-1}a^{-1})(ab) = 1$ bulunur. Yani $ab$ tersinirdir. Çarpma $R$'de birleşmelidir, dolayısıyla $R^{\times}$'de de birleşmelidir. Son olarak, tersinir bir elemanın tersi $a^{-1}$ de tersinirdir ve tersi $a$'dır.
:::

::: lean prop:rng-units-group
:::

$R^{\times}$ grubuna $R$'nin tersinir elemanlar grubu deriz. $R$ değişmeli ise bu grup değişmelidir.

::: example ex:rng-unit-groups (Tersinir elemanlar grupları)
1. $\mathbb{Z}^{\times} = \{1, -1\}$, çünkü $a$ ve $b$ tam sayılarıyla $ab = 1$ olması $|a| = |b| = 1$ gerektirir.
2. Bir $F$ cismi için $F^{\times} = F \setminus \{0\}$ olur. Yani $\mathbb{Q}^{\times}$, $\mathbb{R}^{\times}$ ve $\mathbb{C}^{\times}$, A3'teki gruplardır.
3. $n \geq 2$ için $(\mathbb{Z}/n)^{\times}$, A3'teki $U(n)$ grubudur (@def:grp-units-mod-n): $n$ ile aralarında asal sayıların sınıfları. @prop:grp-units-group gereğince mertebesi $\varphi(n)$'dir.
4. Bir $F$ cismi için $M_n(F)^{\times}$, [[general-linear-group|genel doğrusal grup]] $\mathrm{GL}_n(F)$'dir. $AB = I$ ise @thm:det-product gereğince $\det A \det B = 1$ olur, yani $\det A \neq 0$. Tersine, $\det A \neq 0$ olan bir matrisin A1'e göre ters matrisi vardır.
5. $\mathbb{Z}[i]$ içinde tersinir elemanlar $1, -1, i, -i$'dir. Bunlar @fig:rng-gaussian-lattice içindeki resimde daire içine alınmış dört noktadır. Başka tersinir eleman olmadığı @exr:rng-gaussian-units alıştırmasında ispatlanır.
:::

## Sıfır bölenler

::: definition def:rng-zero-divisor (Sıfır bölen)
$R$ bir halka olsun. $R$'nin bir $a$ elemanı için $a \neq 0$ ise ve $ab = 0$ ya da $ba = 0$ olacak biçimde bir $b \neq 0$ varsa $a$'ya **sıfır bölen** (zero divisor) denir.
:::

::: lean def:rng-zero-divisor
:::

@sec:rng-examples içindeki çarpımlar birçok sıfır bölen verir. $\mathbb{Z}/6$ içinde $2 \cdot 3 = 0$ olduğundan $2$ ve $3$ sıfır bölendir. $M_2(\mathbb{R})$ içinde $E_{12}E_{12} = 0$ olur. $C[0, 1]$ içinde, destekleri ayrık olan $f$ ve $g$ fonksiyonları sıfır bölendir. $\mathbb{Z} \times \mathbb{Z}$ içinde $(1, 0)(0, 1) = (0, 0)$ olur. $\mathbb{Z}$, $\mathbb{Z}[i]$ ve her cismin sıfır böleni yoktur.

Tersinir bir eleman hiçbir zaman sıfır bölen değildir. Gerçekten, $a$ tersinir ve $ab = 0$ olsun. O zaman $b = a^{-1}ab = a^{-1}0 = 0$ olur. $ba = 0$ durumu da aynıdır. Yani tersinir elemanlar ve sıfır bölenler, sıfırdan farklı elemanların iki ayrık kümesidir. $\mathbb{Z}$ içinde bunlar sıfırdan farklı bütün elemanları kapsamaz: $2$ ne tersinirdir ne de sıfır bölen. $\mathbb{Z}/n$ içinde kapsar.

::: proposition prop:rng-zn-unit-or-zero-divisor (Z/n içinde tersinir elemanlar ve sıfır bölenler)
$n \geq 2$ olsun ve $a$, $\mathbb{Z}/n$'nin sıfırdan farklı bir elemanı olsun. $\gcd(a, n) = 1$ ise $a$ tersinirdir. $\gcd(a, n) > 1$ ise $a$ bir sıfır bölendir. Yani $\mathbb{Z}/n$'nin sıfırdan farklı her elemanı ya tersinirdir ya da sıfır bölendir, ikisi birden değildir.
:::

::: proof
$\gcd(a, n) = 1$ ise Bézout teoremi (@thm:bezout) gereğince $sa + tn = 1$ olacak biçimde $s$ ve $t$ tam sayıları vardır. Yani $\mathbb{Z}/n$ içinde $sa = 1$ olur ve $a$ tersinirdir. $d = \gcd(a, n) > 1$ ise $b = n/d$ alın. O zaman $0 < b < n$ olduğundan $\mathbb{Z}/n$ içinde $b \neq 0$ olur. Ama $ab = (a/d)n$, $n$'nin bir katıdır, dolayısıyla $\mathbb{Z}/n$ içinde $ab = 0$ olur ve $a$ bir sıfır bölendir. Tersinir bir eleman sıfır bölen değildir, bunu yukarıda gördük.
:::

::: lean prop:rng-zn-unit-or-zero-divisor
:::

Böylece $\mathbb{Z}/n$ içinde $\varphi(n)$ tersinir eleman ve $n - 1 - \varphi(n)$ sıfır bölen vardır. @fig:rng-units-zn içindeki resim, $30$'a kadar her $n$ için bu iki türü gösterir. Asal sayıların satırlarında sıfır bölen yoktur: $p$ asal ise $\mathbb{Z}/p$ içindeki sıfırdan farklı her eleman tersinirdir ve $\mathbb{Z}/p$, A1'deki $\mathbb{F}_p$ cismidir. $n$ satırında $a$ sütunu, ancak ve ancak $a$, $n$ ile bir asal çarpan paylaşıyorsa sıfır bölendir. Bu yüzden $n$'nin her $p$ asal çarpanı $p, 2p, 3p, \dots$ sütunlarını işaretler.

::: figure fig:rng-units-zn {fig=a4-rng-units-zn width=0.8}
$n = 2, 3, \dots, 30$ için $\mathbb{Z}/n$'nin elemanları. Her $n$ için bir satır vardır ve $a$ elemanı $a$ sütunundadır. Tersinir elemanlar daha açık tonda, sıfır bölenler daha koyu tonda gösterilir. $0$ sütununun üçüncü bir tonu vardır. $n = 2, 3, 5, \dots, 29$ asallarının satırlarında sıfır bölen yoktur.
:::

## Z/n'nin elemanlarını sınıflandırmak

@prop:rng-zn-unit-or-zero-divisor için verilen ispat, yanıttan fazlasını verir. Eşlik eden ciltteki genişletilmiş Öklid algoritması (@thm:euclid-algorithm), $sa + tn = \gcd(a, n)$ olacak biçimde $s$ bulur. En büyük ortak bölen $1$ ise $s$, $a$'nın tersidir. Bir program, bir sonraki alt kısımdaki nilpotent ve idempotent elemanlarla birlikte $\mathbb{Z}/n$'nin bütün elemanlarını bu yolla sınıflandırabilir.

::: algorithm alg:rng-classify (Z/n elemanlarının türe göre sınıflandırılması)
1. her $a = 0, 1, \dots, n - 1$ için:
2. | genişletilmiş Öklid algoritmasıyla $g = \gcd(a, n)$ değerini ve $sa + tn = g$ olacak biçimde $s, t$ değerlerini bulun
3. | $g = 1$ ise $a$'yı, tersi $s \bmod n$ olan bir tersinir eleman olarak işaretleyin
4. | $a \neq 0$ ise ve $0 < b < n$ olan bir $b$ için $ab = 0$ ise $a$'yı sıfır bölen olarak işaretleyin
5. | $a^n = 0$ ise $a$'yı nilpotent olarak işaretleyin
6. | $a^2 = a$ ise $a$'yı idempotent olarak işaretleyin
7. işaretleri döndürün
:::

`zn` paketi, $\mathbb{Z}/n$'nin bir elemanını $0, 1, \dots, n - 1$ aralığında bir `int` olarak yazar. Ters, genişletilmiş Öklid algoritmasından gelir:

```go file=examples/A4/zn/zn.go region=inverse
g, s, _ := ExtGCD(r.Norm(a), r.N) // s*a + t*n = g
if g != 1 {
    return 0, false // a is not a unit
}
return r.Norm(s), true // s*a = 1 - t*n = 1 in Z/n
```

Elemanlar üzerindeki döngü algoritmanın adımlarını izler:

```go file=examples/A4/zn/zn.go region=classify
for a := 0; a < r.N; a++ {
    k := Kind{Elem: a}
    k.Inverse, k.Unit = r.Inverse(a)
    for b := 1; b < r.N && a != 0; b++ {
        if r.Mul(a, b) == 0 {
            k.ZeroDivisor = true // a b = 0 with a, b nonzero
            break
        }
    }
    k.Nilpotent = r.Pow(a, r.N) == 0 // a^m = 0 for some m <= n
    k.Idempotent = r.Mul(a, a) == a
    out[a] = k
}
```

Algoritmanın 4. adımı bütün $b$ değerlerini dener. Bu, her $a$ için $n$ çarpım demektir; bütün döngü yaklaşık $n^2$ çarpım tutar. @prop:rng-zn-unit-or-zero-divisor gereğince “$a \neq 0$ ve $g > 1$” testi, tek bir en büyük ortak bölen hesabıyla aynı yanıtı verir. Program yavaş testi korur; programın testleri, $n \leq 100$ olan her $n$ için iki yanıtın aynı olduğunu kontrol eder. 5. adım için yalnızca $a^n$ kuvveti gerekir: bir $m$ için $a^m = 0$ ise, @exr:rng-nilpotents-zn alıştırmasında gösterildiği gibi, $m \leq n$ olan bir $m$ için de $a^m = 0$ olur. $a^n$ kuvveti, ardışık kare almayla yaklaşık $\log_2 n$ çarpım gerektirir.

Örneğin $\mathbb{Z}/26$ içinde algoritma $a = 7$ için $s = -11$ bulur, çünkü $-11 \cdot 7 + 3 \cdot 26 = 1$. Yani $7^{-1} = -11 = 15$ olur ve gerçekten $7 \cdot 15 = 105 = 4 \cdot 26 + 1$.

## Nilpotent ve idempotent elemanlar

::: definition def:rng-nilpotent (Nilpotent eleman)
Bir $R$ halkasının bir $a$ elemanı için bir $m \geq 1$ tam sayısıyla $a^m = 0$ oluyorsa $a$'ya **nilpotent eleman** (nilpotent element) denir.
:::

::: lean def:rng-nilpotent
:::

::: definition def:rng-idempotent (Idempotent eleman)
Bir $R$ halkasının bir $e$ elemanı için $e^2 = e$ oluyorsa $e$'ye **idempotent eleman** (idempotent element) denir.
:::

::: lean def:rng-idempotent
:::

$0$ elemanı nilpotenttir ve $0$ ile $1$ her halkada idempotenttir. Sıfırdan farklı nilpotent bir $a$ elemanı bir sıfır bölendir: $a^m = 0$ olan en küçük üs $m$ ise $m \geq 2$ olur ve $a \cdot a^{m-1} = 0$ iken $a^{m-1} \neq 0$ olur. $0$ ve $1$ dışındaki bir idempotent $e$ de bir sıfır bölendir, çünkü $e(1 - e) = e - e^2 = 0$ ve $1 - e \neq 0$.

$M_2(\mathbb{R})$ içinde $E_{12}$ matrisi nilpotenttir, A1'deki köşegen elemanları sıfır olan her üst üçgen matris de öyledir. A2, matrisleri $M_n(F)$'nin nilpotent elemanları olan [[nilpotent-operator|nilpotent operatörleri]] inceledi. $E_{11}$ köşegen matrisi idempotenttir, A1'deki her izdüşüm de öyledir. Bir kümenin alt kümeleri halkasında her eleman idempotenttir.

::: example ex:rng-nilpotent-zn (Z/n içinde nilpotent ve idempotent elemanlar)
$\mathbb{Z}/12$ içinde nilpotent elemanlar $0$ ve $6$'dır. Gerçekten $6^2 = 36 = 0$. Tersine, $12$ sayısı $a^m$'yi bölüyorsa Öklid lemması (@thm:euclid-lemma) gereğince $2$ ve $3$, $a$'yı böler, yani $6$, $a$'yı böler. İdempotent elemanlar $0, 1, 4, 9$'dur, çünkü $4^2 = 16 = 4$ ve $9^2 = 81 = 9$. Genel olarak, $\mathbb{Z}/n$ içinde $a$, ancak ve ancak $n$'nin her asal çarpanı $a$'yı bölüyorsa nilpotenttir. @fig:rng-nilpotent içindeki resim, nilpotent elemanların $6$'nın katları olduğu $\mathbb{Z}/12$, $\mathbb{Z}/36$ ve $\mathbb{Z}/72$ halkalarını gösterir. Sayıları $2$, $6$ ve $12$'dir ve bu halkaların her birinde $4$ idempotent vardır.
:::

::: figure fig:rng-nilpotent {fig=a4-rng-nilpotent width=1.0}
$\mathbb{Z}/n$'nin nilpotent ve idempotent elemanları; elemanlar on ikili satırlar hâlinde dizilmiştir. Solda: $\mathbb{Z}/12$. Ortada: $\mathbb{Z}/36$. Sağda: $\mathbb{Z}/72$. Nilpotent elemanlar koyudur ve iki sütunda yer alan $6$'nın katlarıdır. İdempotent elemanlar daire içine alınmıştır: $\mathbb{Z}/12$ içinde $0, 1, 4, 9$, $\mathbb{Z}/36$ içinde $0, 1, 9, 28$ ve $\mathbb{Z}/72$ içinde $0, 1, 9, 64$.
:::

## Cisimler ve bölme halkaları

[[field|Cisim]], $1 \neq 0$ olan ve sıfırdan farklı her elemanı tersinir olan değişmeli bir halkadır. Bu, A1'deki tanımın (@def:field) halka diliyle ifadesidir. Değişmelilik koşulunu kaldırınca daha geniş bir sınıf elde ederiz.

::: definition def:rng-division-ring (Bölme halkası)
$1 \neq 0$ olan ve sıfırdan farklı her elemanı tersinir olan halkaya **bölme halkası** (division ring) denir.
:::

::: lean def:rng-division-ring
:::

Cisim, değişmeli bir bölme halkasıdır. Bir bölme halkasının sıfır böleni yoktur, çünkü sıfırdan farklı elemanları tersinirdir. $\mathbb{H}$ kuaterniyonları, @eq:rng-quaternion-norm gereğince cisim olmayan bir bölme halkasıdır. Bazı kitaplar bölme halkasına çarpık cisim der.

Her sonlu $\mathbb{F}_p$ cismi değişmelidir, her sonlu bölme halkası da öyledir. Bu, 1905 tarihli Wedderburn teoremidir ve @exr:rng-wedderburn alıştırmasında bu teorem A3'teki sınıf denklemiyle ispatlanır. Yani $\mathbb{H}$ gibi değişmeli olmayan bir bölme halkası sonsuz olmak zorundadır.

::: check chk:rng-units
1. $\mathbb{Z}/15$'in tersinir elemanlarını tersleriyle birlikte yazın ve sıfır bölenlerini listeleyin.
2. $\mathbb{Z}/17$ içinde $5$'in tersini genişletilmiş Öklid algoritmasıyla bulun.
3. $\mathbb{Z}/8$ ve $\mathbb{Z}/10$ içindeki nilpotent ve idempotent elemanları bulun.
4. $(1, 1)$, $\mathbb{Z} \times \mathbb{Z}$'nin bir tersinir elemanı mıdır? $(2, 1)$ öyle midir? $(2, 0)$ bir sıfır bölen midir?
:::

## Sayı teorisinde n modülünde tam sayılar {#sec:rng-units-link link=T1}

Sayı teorisi cildi $\mathbb{Z}/n$ halkasıyla erken, ilk bölümünde karşılaşır (@def:zn-ring). @prop:rng-zn-unit-or-zero-divisor ikiliğini iki parçada ispatlar: [[unit-mod-n|$n$ modülünde tersinir elemanlar]], $n$ ile aralarında asal olan sınıflardır (@prop:zn-unit-iff-coprime) ve [[zero-divisor-mod-n|$n$ modülünde sıfır bölenler]], sıfırdan farklı öbür sınıflardır (@prop:zn-zero-divisor-gcd). Bu cilt sonra tersinir elemanlar grubunu Fermat ve Euler teoremleri için kullanır. Burada aynı olgular, halkalardaki genel bir örüntünün ilk örneğidir.
