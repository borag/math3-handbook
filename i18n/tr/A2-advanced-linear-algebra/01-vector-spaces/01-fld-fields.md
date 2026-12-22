---
title: Cisimler
source: content/A2-advanced-linear-algebra/01-vector-spaces/01-fld-fields.md
source_hash: "65b2b072"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, Kısım 4.7'de cismi tanımladı (@def:field). Cisim, olağan kurallara uyan bir toplama ve bir çarpma ile donatılmış bir $F$ kümesidir ve sıfırdan farklı her elemanının bir tersi vardır. A1'deki cisimler $\mathbb{Q}$, $\mathbb{R}$, $\mathbb{C}$ ve $\mathbb{F}_2$ idi. Bu kısım her asal sayı için bir sonlu cisim ve $\mathbb{Q}$ ile $\mathbb{C}$ arasında bazı cisimler kurar. Sonra iki tür cismi birbirinden ayıran tek sayıya, karakteristiğe bakar.

## n modülüne göre tam sayılar

Bir $n \ge 2$ tam sayısı seçin. İki tam sayının farkı $n$'nin katıysa bu sayılar $n$ modülüne göre denktir (@def:congruence). Her tam sayı, $0, 1, \dots, n - 1$ kalanlarından tek bir kalana denktir. Bu kalanların kümesi $\mathbb{Z}/n\mathbb{Z}$ olsun. İki kalanı toplamak ya da çarpmak için onları tam sayı olarak toplayın ya da çarpın ve sonucun kalanını alın. $n = 5$ için $3 + 4 = 2$ ve $3 \cdot 4 = 2$ buluruz, çünkü $7$ ve $12$ sayılarının ikisi de 2 kalanını verir.

Tersleri içermeyen cisim kuralları $\mathbb{Z}/n\mathbb{Z}$ içinde geçerlidir. Bu kurallar $\mathbb{Z}$ içinde geçerlidir ve bir toplamın ya da çarpımın kalanı yalnızca terimlerin kalanlarına bağlıdır (F1, Bölüm 9). 0 kalanı sıfırdır, 1 birdir ve $a \neq 0$ elemanının negatifi $n - a$'dır. Yalnızca tersler bulunmayabilir ve bir sonraki teorem bunun tam olarak ne zaman olduğunu söyler.

::: theorem thm:fld-fp-field (n modülüne göre tam sayılar)
$\mathbb{Z}/n\mathbb{Z}$ kümesi, ancak ve ancak $n$ asal olduğunda bir cisimdir.
:::

::: proof
Önce $n$'nin asal olmadığını varsayalım, yani $1 < a, b < n$ için $n = ab$ olsun. O zaman $a$ ve $b$, $\mathbb{Z}/n\mathbb{Z}$ içinde sıfırdan farklı elemanlardır ve $ab = 0$ olur. $a$'nın bir $c$ tersi olsaydı $b = (ca)b = c(ab) = c \cdot 0 = 0$ olurdu, bu ise yanlıştır. Demek ki $a$'nın tersi yoktur ve $\mathbb{Z}/n\mathbb{Z}$ bir cisim değildir.

Şimdi $n = p$ asal olsun ve $a$, $1, \dots, p - 1$ sayılarından biri olsun. $p$'nin tek pozitif bölenleri 1 ve $p$'dir ve $p$, $a$'yı bölmez, dolayısıyla $\gcd(a, p) = 1$ olur. Bézout özdeşliği (@thm:bezout), $sa + tp = 1$ olacak şekilde $s$ ve $t$ tam sayılarını verir. $p$ modülüne göre bu, $sa = 1$ demektir, yani $s$'nin kalanı $a$'nın tersidir.
:::

::: lean thm:fld-fp-field
:::

Bir $p$ asalı için $\mathbb{Z}/p\mathbb{Z}$ cismini $\mathbb{F}_p$ ile yazarız. @fig:fld-f5-tables içindeki resim, $\mathbb{F}_5$'in iki tablosunu gösteriyor. Toplama tablosunun her satırında her eleman bir kez bulunur, çünkü $x \mapsto a + x$ dönüşümünün tersi $x \mapsto x - a$'dır. Aynısı çarpma tablosunun $a \neq 0$ satırları için de geçerlidir ve bu, terslerin varlığının başka bir biçimidir: 1, böyle her satırda bir kez görünür.

::: figure fig:fld-f5-tables {fig=a2-fld-f5-tables width=0.9}
$\mathbb{F}_5$ cismi. (a) $a$ satırı ve $b$ sütunundaki $a + b$ toplamı. (b) $ab$ çarpımı. Her değerin kendi rengi vardır. (b)'de 0 satırı dışındaki her satırda her değer bir kez bulunur ve (b)'de sıfırdan farklı her satırdaki daire içine alınmış 1 tersi gösterir: $2 \cdot 3 = 1$ ve $4 \cdot 4 = 1$.
:::

@thm:fld-fp-field ispatı terslerin hesabını da verir ve yöntem her $n$ modülü için çalışır. F1'deki genişletilmiş Öklid algoritması $sa + tn = \gcd(a, n)$ olacak şekilde $s$ ve $t$ değerlerini bulur ve biz yalnızca $s$'yi tutarız. $\gcd(a, n) = 1$ olduğunda $s$'nin kalanı, $a$'nın $n$ modülüne göre tersidir. Bir $n = p$ asalı için bu, 1'den $p - 1$'e kadar her $a$ için geçerlidir. Algoritma $r_0$ ve $r_1$ kalanlarını, ayrıca $r_i \equiv s_i a \pmod n$ olacak şekilde $s_0$ ve $s_1$ sayılarını tutar. Başlangıçta $r_0 = n = 0 \cdot a$ ve $r_1 = a = 1 \cdot a$ olur. Her adım ikiliyi $r_1$ ve $r_0 - qr_1$ kalanıyla değiştirir ve $s_0$ ile $s_1$'in aynı bileşimi bağıntıyı doğru tutar.

::: algorithm alg:fld-inverse-mod-p (n modülüne göre ters)
1. $(r_0, r_1) = (n, a)$ ve $(s_0, s_1) = (0, 1)$ olsun
2. $r_1 \neq 0$ iken
3. | $q$, $r_0$'ın $r_1$'e bölümü olsun
4. | $(r_0, r_1)$ ikilisini $(r_1, r_0 - qr_1)$ ile, $(s_0, s_1)$ ikilisini $(s_1, s_0 - qs_1)$ ile değiştirin
5. $r_0 \neq 1$ ise $a$'nın tersi olmadığını bildirin
6. $s_0$'ın $n$ modülüne göre kalanını döndürün
:::

::: lean alg:fld-inverse-mod-p
:::

```go file=examples/A2/field/field.go region=inverse
r0, r1 := n, ((a%n)+n)%n     // remainders
s0, s1 := int64(0), int64(1) // r_i = s_i a modulo n
for r1 != 0 {
    q := r0 / r1
    r0, r1 = r1, r0-q*r1
    s0, s1 = s1, s0-q*s1
}
if r0 != 1 { // r0 is gcd(a, n)
    return 0, ErrNotInvertible
}
return ((s0 % n) + n) % n, nil
```

::: example ex:fld-inverse-3-mod-7 (Yedi elemanlı cisimde 3'ün tersi)
$n = 7$ ve $a = 3$ alın. Kalanlar $7, 3, 1, 0$'dır ve bölümler $2$ ve $3$'tür. Katsayılar $s_0 = 0$, $s_1 = 1$, sonra $0 - 2 \cdot 1 = -2$, sonra $1 - 3 \cdot (-2) = 7$ olur. Döngü $r_0 = 1$ ve $s_0 = -2$ ile durur, bu yüzden ters $-2 \equiv 5$'tir. Kontrol edin: $3 \cdot 5 = 15 = 2 \cdot 7 + 1$.
:::

F1'deki gibi, adım sayısı en çok $n$'nin basamak sayısının sabit bir katıdır, bu yüzden yüzlerce basamaklı asallar modülüne göre bile tersleri bulmak ucuzdur.

## Karmaşık sayıların içindeki cisimler

Bir cismin, 0 ve 1'i içeren ve dört işleme göre kapalı olan bir alt kümesi kendi başına bir cisimdir, yani bir alt cisimdir. Bu bölümde yeniden kullanacağımız iki örnek şunlardır.

::: example ex:fld-q-sqrt2 (a + b√2 sayılarının cismi)
$\mathbb{Q}(\sqrt{2})$, $a$, $b$ sayıları $\mathbb{Q}$ içinde olmak üzere $a + b\sqrt{2}$ gerçek sayılarının kümesi olsun. Toplamlar ve çarpımlar kümenin içinde kalır:
$$ (a + b\sqrt{2})(c + d\sqrt{2}) = (ac + 2bd) + (ad + bc)\sqrt{2} . $$
$a + b\sqrt{2} \neq 0$ sayısının tersi için pay ve paydayı $a - b\sqrt{2}$ ile çarpın:
$$ \frac{1}{a + b\sqrt{2}} = \frac{a}{a^2 - 2b^2} - \frac{b}{a^2 - 2b^2}\sqrt{2} . $$ {#eq:fld-inverse-sqrt2}
Payda sıfır değildir. $b \neq 0$ için $a^2 = 2b^2$ olsaydı $(a/b)^2 = 2$ olurdu ve $\sqrt{2}$ rasyonel olurdu, F1 bunun yanlış olduğunu ispatladı. Demek ki $\mathbb{Q}(\sqrt{2})$, $\mathbb{R}$'nin bir alt cismidir. Örneğin $1/(1 + \sqrt{2}) = -1 + \sqrt{2}$.
:::

::: example ex:fld-rational-functions (Rasyonel fonksiyonlar)
Bir $F$ cismi için $F[x]$, katsayıları $F$ içinde olan $a_0 + a_1x + \dots + a_nx^n$ polinomlarının kümesi olsun. Bu küme bir cisim değildir, çünkü $x$'in bu kümede tersi yoktur. $q \neq 0$ olan $p/q$ polinom oranları, [rasyonel fonksiyonlar]{.idx} cismi olan $F(x)$'i oluşturur. $ps = qr$ olduğunda $p/q$ ve $r/s$ oranları eşittir ve bu oranlar kesirler gibi toplanır ve çarpılır. $F(x)$ içinde $x$'in tersi $1/x$'tir.
:::

## Karakteristik

$\mathbb{F}_2$ içinde $1 + 1 = 0$ olur, $\mathbb{F}_5$ içinde $1 + 1 + 1 + 1 + 1 = 0$ olur. $\mathbb{Q}$ içinde birlerin hiçbir toplamı sıfır değildir. Bir $m$ pozitif tam sayısı için $m \cdot 1$, $m$ tane 1'in toplamını göstersin.

::: definition def:fld-characteristic (Karakteristik)
Bir $F$ cisminin **karakteristik**i (characteristic) $\operatorname{char} F$, $m \cdot 1 = 0$ olan en küçük $m$ pozitif tam sayısıdır. Böyle bir $m$ yoksa karakteristik 0'dır.
:::

::: lean def:fld-characteristic
:::

Dolayısıyla $\operatorname{char} \mathbb{F}_p = p$ olur ve $\mathbb{Q}$, $\mathbb{R}$, $\mathbb{C}$, $\mathbb{Q}(\sqrt{2})$ ile $\mathbb{Q}(x)$ cisimlerinin karakteristiği 0'dır. $\mathbb{F}_p(x)$ cismi sonsuzdur ama karakteristiği $p$'dir.

::: proposition prop:fld-char-prime (Karakteristik 0 ya da bir asaldır)
Bir cismin karakteristiği 0 ya da bir asaldır. $\operatorname{char} F = p > 0$ ise $F$ içindeki her $a$ için $p \cdot a = 0$ olur.
:::

::: proof
$m = \operatorname{char} F > 0$ olsun. O zaman $m \ge 2$ olur, çünkü $1 \cdot 1 = 1 \neq 0$. $1 < a, b < m$ için $m = ab$ olsaydı dağılma özelliği gereğince $(a \cdot 1)(b \cdot 1) = m \cdot 1 = 0$ olurdu. Bir cismin iki elemanının çarpımı yalnızca biri sıfır olduğunda sıfırdır, çünkü öbürünün tersiyle çarpabiliriz. Demek ki $a \cdot 1 = 0$ ya da $b \cdot 1 = 0$ olur ve ikisi de $m$'nin en küçük seçilmesiyle çelişir. Bu yüzden $m$ asaldır. Son olarak $p \cdot a = (p \cdot 1)a = 0$.
:::

::: lean prop:fld-char-prime
:::

Karakteristik 2'de $1 + 1 = 0$ kuralı her $a$ için $a + a = 0$ ve $-a = a$ verir, yani çıkarma toplamadır. A1'deki kodların bitleri neden tek bir işlemle toplayıp çıkarabildiği buradan gelir. Bu kural 2'ye bölen bazı ispatları da bozar. $\mathbb{R}$ üzerinde her matris bir simetrik ve bir çarpık matrisin toplamıdır, $A = \frac12(A + A^{\mathsf T}) + \frac12(A - A^{\mathsf T})$, ama $\mathbb{F}_2$ üzerinde $\frac12$ kesri yoktur.

::: pitfall pit:fld-char-not-size (Karakteristik, büyüklük değildir)
Karakteristiği $p$ olan bir cismin $p$ elemanı olması gerekmez ve sonlu olması da gerekmez. $\mathbb{F}_2(x)$ cismi sonsuzdur ve karakteristiği 2'dir. @sec:fld-change-of-field kısmında, karakteristiği $p$ olan bir sonlu cismin bir $n$ için $p^n$ elemanı olduğu gösterilir. @exr:fld-four-elements alıştırmasında dört elemanlı bir cisim kurulur. Bu cisim $\mathbb{Z}/4\mathbb{Z}$ değildir, çünkü $\mathbb{Z}/4\mathbb{Z}$ bir cisim değildir.
:::

$m \cdot 1$ katları bir cismin en küçük parçasını oluşturur. Karakteristik $p$ iken bunlar $0, 1, \dots, (p - 1) \cdot 1$'dir ve $p$ modülüne göre kalanlar gibi toplanıp çarpılır, yani $F$ içinde $\mathbb{F}_p$'nin bir kopyasını oluştururlar. Karakteristik 0 iken $\mathbb{Z}$'nin bir kopyasını oluştururlar ve $(m \cdot 1)(k \cdot 1)^{-1}$ oranları $\mathbb{Q}$'nun bir kopyasını oluşturur.

::: definition def:fld-prime-field (Asal cisim)
Bir $F$ cisminin **asal cisim**i (prime field), $m$, $k$ tam sayıları ve $k \cdot 1 \neq 0$ olmak üzere $(m \cdot 1)(k \cdot 1)^{-1}$ oranlarının kümesidir. Bu, $F$'nin en küçük alt cismidir ve $\operatorname{char} F = p$ olduğunda $\mathbb{F}_p$'nin, $\operatorname{char} F = 0$ olduğunda $\mathbb{Q}$'nun bir kopyasıdır.
:::

::: lean def:fld-prime-field
:::

Her alt cisim 1'i ve dolayısıyla bütün bu oranları içerir. Asal cismin en küçük alt cisim olması bu yüzdendir. Böylece her cisim $\mathbb{F}_p$'nin ya da $\mathbb{Q}$'nun bir kopyasını içerir ve @sec:fld-change-of-field kısmında bu, bir sonlu cismin elemanlarını saymak için kullanılır.

::: check chk:fld-fields
1. $\mathbb{F}_7$ içinde $5 + 4$, $5 \cdot 4$, $-3$ ve $3^{-1}$ değerlerini hesaplayın.
2. $\mathbb{Q}(\sqrt{2})$ içinde $1 + \sqrt{2}$ ve $3 - 2\sqrt{2}$ sayılarının tersini bulun.
3. $\mathbb{Z}/6\mathbb{Z}$ içinde $2$'nin neden tersi yoktur? $\mathbb{Z}/6\mathbb{Z}$'nin hangi elemanlarının tersi vardır?
:::
