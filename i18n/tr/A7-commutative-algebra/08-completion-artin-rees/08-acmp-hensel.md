---
title: "Kökleri kaldırmak"
source: content/A7-commutative-algebra/08-completion-artin-rees/08-acmp-hensel.md
source_hash: "cbb6a8e5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açılış kısmı, $\mathbb{Z}_5$ içinde $x^2 = -1$'i basamak basamak çözdü. Bir tam yerel halkada bu, her basit kök için işler. Hatta $a \mapsto a - f(a)/f'(a)$ Newton yöntemi her adımda doğru basamakların sayısını ikiye katlar.

$f = \sum c_jx^j$ bir $A$ halkası üzerinde bir polinom, $f' = \sum jc_jx^{j-1}$ ise türevi olsun. Binom teoremi şunu verir:
$$ f(a + h) = f(a) + f'(a)h + g\,h^2 \qquad \text{şu elemanların her biri için: } a, h \in A , $$ {#eq:acmp-taylor}
burada $g \in A$, $a$ ve $h$'ye bağlı bir elemandır. $2$ ile bölme gerekmez.

::: proposition prop:acmp-hensel (Tam yerel halkalar için Hensel lemması)
$A$, maksimal ideali $\mathfrak{m}$ olan bir tam yerel halka, $f \in A[x]$ olsun ve $a \in A$ şu koşulları sağlasın:
$$ f(a) \in \mathfrak{m} \qquad \text{ve} \qquad f'(a) \notin \mathfrak{m} . $$
O zaman $f(b) = 0$ ve $b \equiv a \pmod{\mathfrak{m}}$ olan tek bir $b \in A$ vardır.
:::

::: proof
$a_0 = a$ ve $a_{n+1} = a_n - f(a_n)/f'(a_n)$ koyun. $a_n \equiv a \pmod{\mathfrak{m}}$ ve $f(a_n) \in \mathfrak{m}^{2^n}$ olduğunu tümevarımla gösteririz. Bu, $n = 0$ için geçerlidir. $n$ için geçerli olsun. O zaman $f'(a_n) \equiv f'(a) \not\equiv 0 \pmod{\mathfrak{m}}$, dolayısıyla $f'(a_n)$ tersinirdir ve $a_{n+1}$ tanımlıdır. $h = -f(a_n)/f'(a_n)$ adımı $\mathfrak{m}^{2^n}$ içindedir. Demek ki $a_{n+1} \equiv a \pmod{\mathfrak{m}}$ olur ve @eq:acmp-taylor gereğince
$$ f(a_{n+1}) = f(a_n) + f'(a_n)h + gh^2 = gh^2 \in \mathfrak{m}^{2^{n+1}} . $$
$a_{n+1} - a_n \in \mathfrak{m}^{2^n}$ ve $A$ tam olduğundan öyle bir $b \in A$ vardır ki her $n$ için $b \equiv a_n \pmod{\mathfrak{m}^{2^n}}$ olur. O zaman her $n$ için $f(b) \equiv f(a_n) \equiv 0 \pmod{\mathfrak{m}^{2^n}}$, dolayısıyla $f(b) \in \bigcap \mathfrak{m}^n = 0$ olur.

Biriciklik için $b \equiv b' \equiv a \pmod{\mathfrak{m}}$ ile $f(b) = f(b') = 0$ olsun ve $h = b' - b \in \mathfrak{m}$ koyun. @eq:acmp-taylor gereğince $0 = h(f'(b) + gh)$ olur. İkinci çarpan $\mathfrak{m}$ içinde değildir, dolayısıyla tersinirdir ve $h = 0$ olur.
:::

::: lean prop:acmp-hensel
:::

Burada $\mathfrak{m}$ modülünde $a$, $f$'nin kalan sınıfı cismi üzerindeki basit bir köküdür. Birçok kitap lemmayı monik $f$ için ifade eder, ama ispat bunu kullanmaz. $\mathbb{Z}_p$ için bu, Hensel'in klasik lemmasıdır. $f'(a) \notin \mathfrak{m}$ koşulu önemlidir: $x^2 - 5$'in $5$ modülünde $0$ kökü vardır, $\mathbb{Z}_5$ içinde ise kökü yoktur. Lemma, bir halka ile tamlaması arasındaki bir farkı da gösterir. $\mathbb{Z}_{(5)}$ içinde $x^2 + 1$ polinomunun $5$ modülünde $2$ basit kökü vardır, ama kökü yoktur.

::: algorithm alg:acmp-newton ($p^n$ modülünde Newton yöntemi)
Girdi: $\mathbb{Z}$ üzerinde bir $f$ polinomu, bir $p$ asalı, $f(a) \equiv 0$ ve $f'(a) \not\equiv 0 \pmod p$ olan bir $a$ tam sayısı ve $n \ge 1$. Çıktı: $f$'nin $p^n$ modülünde, $b \equiv a \pmod p$ olan $b$ kökü.

1. Doğru basamakların sayısı olarak $e = 1$ koyun.
2. $e < n$ olduğu sürece $e$'nin yerine $\min(2e, n)$, $a$'nın yerine $a - f(a)f'(a)^{-1} \bmod p^e$ koyun.
3. $a \bmod p^n$'yi döndürün.
:::

```go file=examples/A7/completion/completion.go region=newton
for e := 1; e < n; { // a is a root modulo p^e
    e = min(2*e, n)
    q := new(big.Int).Exp(p, big.NewInt(int64(e)), nil)
    y, d := Eval(f, a, q)
    d.ModInverse(d, q)              // f'(a) is a unit modulo p, so modulo q as well
    a.Sub(a, y.Mul(y, d)).Mod(a, q) // the Newton step a - f(a)/f'(a)
}
```

::: example ex:acmp-newton (İki karekök)
$f = x^2 + 1$ ve $p = 5$ için $a = 2$ ile başlayın. Birinci adım $25$ modülünde çalışır: $4 \cdot 19 = 76 \equiv 1$ olmak üzere $f(2) = 5$ ve $f'(2) = 4$'tür, dolayısıyla $a = 2 - 5 \cdot 19 = -93 \equiv 7$ olur. İkinci adım $625$ modülünde çalışır: $f(7) = 50$ ve $14^{-1} \equiv 134$'tür, dolayısıyla $a = 7 - 50 \cdot 134 = -6693 \equiv 182$ olur. İki adım dört basamak, üçüncüsü sekiz basamak verir (@fig:acmp-newton). $f = x^2 - 2$ ve $p = 7$ için $3$ kökü $7^2$ modülünde $10$'a, $7^3$ modülünde $108$'e kaldırılır, çünkü $108^2 - 2 = 34 \cdot 7^3$'tür.
:::

::: figure fig:acmp-newton {fig=a7-acmp-newton width=0.85}
$5$ modülündeki $2$ kökünden başlayarak $x^2 + 1$ için Newton yöntemi. Her satır $a_n$'nin 5 tabanındaki basamaklarını, en düşük basamak sağda olmak üzere gösterir. Doğru basamaklar gölgelidir. Sayıları her adımda ikiye katlanır: $1$, $2$, $4$, $8$.
:::

Lemma, tam halkaların yeni elemanlarını verir. $k$ içinde $2 \neq 0$ iken $k[[x]]$ içinde $T^2 - (1 + x)$ polinomunun $(x)$ modülünde $1$ basit kökü vardır. Demek ki @ex:acmp-quotient örneğinin gerektirdiği gibi, $1 + x$'in $k[[x]]$ içinde bir karekökü vardır. $\mathbb{Z}_p$ içinde $x^{p-1} - 1$ polinomunun $p$ modülünde $p - 1$ basit kökü vardır. Demek ki $\mathbb{Z}_p$, sıfırdan farklı her kalan sınıfı için bir tane olmak üzere, $x^{p-1} - 1$'in $p - 1$ farklı kökünü içerir.

## Cohen yapı teoremi

Kaç tane tam yerel halka vardır? Cohen, kuvvet serisi halkalarının, Noether halkası olanların hepsini bölüm halkası olarak verdiğini gösterdi [@cohen1946]. $A$, maksimal ideali $\mathfrak{m}$ ve kalan sınıfı cismi $k$ olan bir tam yerel Noether halkası olsun ve $\mathfrak{m}$, $n$ elemanla üretilsin.

1. $A$ bir cisim içeriyorsa $A$, $k$ üzerine izomorf olarak giden bir cisim içerir ve bir $J$ ideali için $A \cong k[[x_1, \dots, x_n]]/J$ olur.
2. $A$ bir cisim içermiyorsa $k$'nin karakteristiği $p > 0$'dır. Maksimal ideali $(p)$ ve kalan sınıfı cismi $k$ olan, tam bir $W$ ayrık değerleme halkası vardır ve bir $J$ ideali için $A \cong W[[x_1, \dots, x_n]]/J$ olur.

Tam olan bir ayrık değerleme halkası, cisim olmayan ve maksimal ideali esas ideal olan bir tam yerel tamlık bölgesidir. $k = \mathbb{F}_p$ için $W = \mathbb{Z}_p$ olur. Bölüm 10 ayrık değerleme halkalarını, Bölüm 11 ise düzenli yerel halkaları inceler. $A$, boyutu $n$ olan bir düzenli halka ise ve bir cisim içeriyorsa ve $n$ üreteç seçilmişse $J = 0$ ve $A \cong k[[x_1, \dots, x_n]]$ olur. @exr:acmp-cohen, $k$'nin karakteristiği $0$ olduğunda 1. maddeyi ispatlar. Orada Hensel lemması $A$'nın içindeki cismi bulur. Genel durum daha fazlasını gerektirir ve bu kitapta ispatlanmaz.

::: check chk:acmp-hensel
1. $2$, $6$ ve $11$'den hangileri $\mathbb{Z}_5$ içinde bir karedir?
2. $x^3 - 6$'nın $5$ modülündeki $1$ kökünü $25$ modülünde bir köke kaldırın.
3. $x^4 - 1$'in $\mathbb{Z}_5$ içinde kaç kökü vardır ve bunlar $5$ modülünde nelerdir?
:::
