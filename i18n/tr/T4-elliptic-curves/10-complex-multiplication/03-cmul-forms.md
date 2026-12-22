---
title: İkili kuadratik formlar
source: content/T4-elliptic-curves/10-complex-multiplication/03-cmul-forms.md
source_hash: "36e43470"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gauss, kafeslere bir ad verilmeden önce onları $ax^2 + bxy + cy^2$ formları aracılığıyla sınıflandırdı [@gauss1801]. Bunlar, A1'deki [[quadratic-form|kuadratik formların]] tam sayı katsayılı ve iki değişkenli hâlidir.

::: definition def:cmul-form (İkili kuadratik form)
$a, b, c \in \mathbb{Z}$ olmak üzere $[a, b, c]$ diye yazılan bir $f(x, y) = ax^2 + bxy + cy^2$ polinomuna **ikili kuadratik form** (binary quadratic form) denir. *Diskriminantı* $D = b^2 - 4ac$ sayısıdır. $\gcd(a, b, c) = 1$ ise form *ilkeldir*, $a > 0$ ve $D < 0$ ise form *pozitif tanımlıdır*.
:::

Diskriminant $D \equiv b^2 \equiv 0$ ya da $1 \pmod 4$ koşulunu sağlar. $4af(x, y) = (2ax + by)^2 - Dy^2$ olduğundan pozitif tanımlı bir form, $(x, y) \neq (0, 0)$ noktalarında yalnızca pozitif değerler alır. Bundan sonra her form ilkel ve pozitif tanımlıdır. Böyle bir formun kökü şudur:
$$ \tau_f = \frac{-b + \sqrt{D}}{2a} \in \mathbb{H} , \qquad f(x, y) = a(x - \tau_f y)(x - \bar\tau_f y) = a|x - \tau_f y|^2 $$ {#eq:cmul-tau-f}
Bu eşitlik gerçek $x$ ve $y$ için geçerlidir. $\operatorname{Im}\tau_f = \sqrt{|D|}/(2a)$ ve $\operatorname{Re}\tau_f = -b/(2a)$ olduğundan form, $D$ ve $\tau_f$ ile belirlenir. Tersine, $\mathbb{H}$ içindeki sanal kuadratik bir $\tau$ için $a > 0$ ve $\gcd(a, b, c) = 1$ olan tek bir $a\tau^2 + b\tau + c = 0$ denklemi vardır. Yani $\tau = \tau_f$ eşitliğini sağlayan tek bir form vardır.

## Denk formlar

$\mathrm{SL}_2(\mathbb{Z})$ [[modular-group|modüler grubundan]] (@def:ell-modular-group) bir $g = \begin{pmatrix} p & q \\ r & s \end{pmatrix}$ için şunu tanımlayın:
$$ (f \circ g)(x, y) = f(px + qy, \ rx + sy) . $$
$\det g = 1$ olduğundan $f \circ g$ formunun diskriminantı aynıdır. $f = (f \circ g) \circ g^{-1}$ olduğundan form ilkeldir. Bir $g$ için $f' = f \circ g$ ise iki forma *denk* denir. $(f \circ g) \circ h = f \circ (gh)$ olduğundan bu bir denklik bağıntısıdır. @eq:cmul-tau-f gereğince
$$ (f \circ g)(x, y) = a|(p - \tau_f r)x - (\tau_f s - q)y|^2 , \qquad \tau_{f \circ g} = \frac{s\tau_f - q}{-r\tau_f + p} = g^{-1}\tau_f . $$ {#eq:cmul-tau-action}
Aşağıdaki indirgeme iki hamleyle yapılır. $S$ ve $T$, N5'teki gibi olmak üzere
$$ f \circ S = [c, -b, a] , \quad \tau \mapsto -1/\tau ; \qquad f \circ T^k = [a, \ b + 2ak, \ ak^2 + bk + c] , \quad \tau \mapsto \tau - k . $$ {#eq:cmul-moves}

::: definition def:cmul-reduced (İndirgenmiş form)
İlkel pozitif tanımlı bir $[a, b, c]$ formu, $|b| \le a \le c$ ise ve $|b| = a$ ya da $a = c$ durumunda $b \ge 0$ ise bu forma **indirgenmiş ikili kuadratik form** (reduced binary quadratic form) denir.
:::

$|\tau_f|^2 = c/a$ olduğundan $|b| \le a$ eşitsizliği $|\operatorname{Re}\tau_f| \le 1/2$ demektir, $a \le c$ eşitsizliği ise $|\tau_f| \ge 1$ demektir. Dolayısıyla $f$ ancak ve ancak $\tau_f$, @prop:ell-fundamental-domain içindeki $F$ temel bölgesinde, sağ kenarı $\operatorname{Re}\tau = 1/2$ dışında ve yayının sağ yarısı dışında kalıyorsa indirgenmiştir. Bu kümeye $F'$ diyelim.

::: theorem thm:cmul-reduced-unique (İndirgenmiş formlar)
Her ilkel pozitif tanımlı form, tek bir indirgenmiş forma denktir.
:::

::: proof
Varlık. N5'te ispatlanan @prop:ell-fundamental-domain önermesinin ilk iddiası gereğince $g\tau_f \in F$ olacak şekilde bir $g \in \mathrm{SL}_2(\mathbb{Z})$ vardır. @eq:cmul-tau-action gereğince $f \circ g^{-1}$ formunun kökü $g\tau_f$'dir. Bu kökün gerçek kısmı $1/2$ ise $\tau \mapsto \tau - 1$ hamlesi onu sol kenara götürür. Kök yay üzerindeyse ve gerçek kısmı pozitifse $\tau \mapsto -1/\tau = -\bar\tau$ hamlesi onu yayın sol yarısına götürür. Sonuç, kökü $F'$ içinde olan bir formdur, yani indirgenmiş bir formdur.

Teklik. $f$ ve $f'$ indirgenmiş ve denk olsun. O zaman $\tau_f$ ve $\tau_{f'}$ noktaları $F'$ içindedir ve denktir. N5'in [@serre1973, Bölüm VII] kaynağından aldığı @prop:ell-fundamental-domain önermesinin ikinci iddiası gereğince, $F$ içindeki birbirinden farklı denk noktalar sınırdadır ve biri ötekinden $T^{\pm1}$ ya da $S$ ile elde edilir. $T^{\pm1}$ iki kenarı birleştirir, $S$ ise yay üzerinde $\tau$ ile $-\bar\tau$ noktalarını birleştirir. Her durumda, iki nokta çakışmıyorsa biri $F'$ dışında kalır. Yani $\tau_f = \tau_{f'}$ olur ve ikisinin de diskriminantı $D$ olduğundan $f = f'$ olur.
:::

@exr:cmul-reduced-unique-proof alıştırması, tekliği alıntılanan iddia olmadan ispatlar.

## İndirgeme

Varlık ispatı, @eq:cmul-moves içindeki iki hamleyle bir algoritmaya dönüşür.

::: algorithm alg:cmul-reduce (Bir formun indirgenmesi)
Girdi: pozitif tanımlı bir $[a, b, c]$ formu.
1. döngü:
2. | $k \gets \lfloor (a - b)/(2a) \rfloor$; $(b, c) \gets (b + 2ak, \ ak^2 + bk + c)$
3. | $a > c$ ise: $(a, b, c) \gets (c, -b, a)$ olsun ve döngüyü yineleyin
4. | $a = c$ ve $b < 0$ ise: $b \gets -b$ olsun
5. | $[a, b, c]$ döndürün
:::

2\. adım $T^k$ hamlesidir ve $k$ seçimi $b$'yi $(-a, a]$ aralığına koyar. 3. adım $S$ hamlesidir, 4. adım ise $a = c$ olan bir formda $S$ hamlesidir. 3. adımdaki her değiş tokuş $a$'yı daha küçük bir pozitif $c$ tam sayısıyla değiştirir, bu yüzden döngü biter. Sonunda $-a < b \le a \le c$ olur ve $a = c$ ise $b \ge 0$ olur, yani form indirgenmiştir. `examples/T4/cm` paketi bunu uygular.

```go file=examples/T4/cm/forms.go region=reduce
// Reduce returns the reduced form equivalent to a positive definite form f.
func Reduce(f Form) Form {
    a, b, c := f.A, f.B, f.C
    for {
        k := floorDiv(a-b, 2*a) // b + 2ak lies in (-a, a]
        b, c = b+2*a*k, c+b*k+a*k*k
        if a > c {
            a, b, c = c, -b, a
            continue
        }
        if a == c && b < 0 {
            b = -b
        }
        return Form{a, b, c}
    }
}

```

Diskriminantı $34^2 - 4 \cdot 21 \cdot 14 = 1156 - 1176 = -20$ olan $[21, 34, 14]$ formunu alın.

1. Burada $k = \lfloor -13/42 \rfloor = -1$ olur, yani $b = 34 - 42 = -8$ ve $c = 21 - 34 + 14 = 1$. $[21, -8, 1]$ formunda $a > c$ olduğundan değiş tokuş $[1, 8, 21]$ verir.
2. Şimdi $k = \lfloor -7/2 \rfloor = -4$ olur, yani $b = 8 - 8 = 0$ ve $c = 16 - 32 + 21 = 5$. $[1, 0, 5]$ formu indirgenmiştir.

Kökler @fig:cmul-reduction içindeki gibi hareket eder. Aynı biçimde $[3, 4, 3]$ formu $[3, -2, 2]$ formuna, oradan da indirgenmiş olan $[2, 2, 3]$ formuna gider.

::: figure fig:cmul-reduction {fig=t4-cmul-reduction width=0.85}
İkisinin de diskriminantı $-20$ olan $[21, 34, 14]$ (düz çizgi) ve $[3, 4, 3]$ (kesik çizgi) formlarının indirgenmesi, köklerinin izlediği yollar olarak. Düz çizgili yol $-0.810 + 0.106i$ noktasından başlar, $0.190 + 0.106i$ ve $-4 + 2.236i$ noktalarından geçerek $\sqrt{-5}$ noktasına gider. Kesik çizgili yol $-0.667 + 0.745i$ noktasından başlar, $0.333 + 0.745i$ noktasından geçerek $(-1 + \sqrt{-5})/2$ noktasına gider. İkisi de $F$ içinde (boyalı) biter.
:::

## Sınıf sayısı

::: proposition prop:cmul-h-small (Az sayıda indirgenmiş form)
$D < 0$ olsun. Diskriminantı $D$ olan indirgenmiş bir $[a, b, c]$ formunda $3a^2 \le |D|$ olur, dolayısıyla bu tür formların sayısı sonludur. Diskriminantı $-3$ olan tek indirgenmiş form $[1, 1, 1]$, diskriminantı $-4$ olan tek indirgenmiş form $[1, 0, 1]$'dir. Diskriminantı $-20$ olan indirgenmiş formlar $[1, 0, 5]$ ve $[2, 2, 3]$'tür.
:::

::: proof
$|b| \le a \le c$ eşitsizliğinden $|D| = 4ac - b^2 \ge 4a^2 - a^2 = 3a^2$ bulunur. Her $a$ için en çok $2a$ tane $b$ değeri vardır ve $c = (b^2 - D)/(4a)$ olur. Burada $b \equiv D \pmod 2$ geçerlidir. $D = -3$ ve $D = -4$ için $a = 1$ ve $b \in \{0, 1\}$ gerekir. Bu, $[1, 1, 1]$ ve $[1, 0, 1]$ formlarını verir. $D = -20$ için $a \le 2$ ve $b$ çift sayıdır. $a = 1$ için $b = 0$ ve $c = 5$ olur. $a = 2$ için $b \in \{0, 2\}$ olur. $b = 0$ iken $c = 20/8$ tam sayı değildir, $b = 2$ iken $c = 3$ olur.
:::

::: definition def:cmul-class-number (Sınıf sayısı)
$D < 0$ ve $D \equiv 0, 1 \pmod 4$ olsun. Diskriminantı $D$ olan ilkel indirgenmiş formların sayısına bu **diskriminantın sınıf sayısı** (class number of a discriminant) denir ve bu sayı $h(D)$ diye yazılır.
:::

@thm:cmul-reduced-unique gereğince $h(D)$, diskriminantı $D$ olan ilkel pozitif tanımlı formların sınıflarının sayısıdır. Yani $h(-3) = h(-4) = 1$ ve $h(-20) = 2$.

@fig:cmul-fundamental-domain, $-100 \le D \le -3$ için bütün indirgenmiş formların köklerini gösterir.

::: figure fig:cmul-fundamental-domain {fig=t4-cmul-fundamental-domain width=0.8}
$-100 \le D \le -3$ aralığındaki 50 diskriminantın 132 ilkel indirgenmiş formunun $\tau_f$ kökleri, $F$ temel bölgesinde (boyalı). İşaret, 1'den 5'e kadar $a$ değerini gösterir. 38 kök sol kenarda, 11 kök yay üzerindedir.
:::

@fig:cmul-class-numbers, $-2000 \le D \le -3$ için $h(D)$ değerlerini çizer. Bu diskriminantlardan tam 13 tanesinin sınıf sayısı 1'dir:
$$ D = -3, -4, -7, -8, -11, -12, -16, -19, -27, -28, -43, -67, -163 . $$ {#eq:cmul-class-one-list}
Şekil ve $|D| = 5000$'e kadar yapılan bir arama başka diskriminant bulmaz. Kısım 10.4, hiç başkasının olmadığını belirtir.

::: figure fig:cmul-class-numbers {fig=t4-cmul-class-numbers width=0.95}
$-2000 \le D \le -3$ aralığındaki 1000 diskriminant için $|D|$'ye karşı çizilen $h(D)$ sınıf sayısı. $h(D) = 1$ olan 13 diskriminant çember içine alınmıştır ve sonuncusu $|D| = 163$'tedir. En büyük değer $h(-1991) = 56$'dır.
:::

::: check chk:cmul-forms
1. $[5, 8, 4]$ formunu @alg:cmul-reduce ile indirgeyin.
2. $[2, -2, 3]$ formu indirgenmiş midir? Ona denk olan indirgenmiş formu bulun.
3. $h(-8)$ değerini bulun.
:::
