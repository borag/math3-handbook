---
title: Normal biçimlerle hesaplama
source: content/F3-set-theory/05-ordinal-arithmetic/06-oar-computing.md
source_hash: "183bf4b8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir normal biçim, ağacı sonlu olduğunda sonlu bir nesnedir. O zaman bir program iki ordinali karşılaştırabilir, toplayabilir ve çarpabilir; bunu yalnızca ağaçlar üzerinde çalışarak yapar. Bu kısım kuralları ve algoritmaları verir, sonra ağaçların sonlu olmaktan çıktığı $\varepsilon_0$ ordinalini bulur.

## Karşılaştırma

::: proposition prop:oar-normal-compare (Normal biçimleri karşılaştırmak)
$\alpha = \omega^{\beta_1} \cdot c_1 + \dots + \omega^{\beta_k} \cdot c_k$ ve $\alpha' = \omega^{\beta'_1} \cdot c'_1 + \dots + \omega^{\beta'_m} \cdot c'_m$ Cantor normal biçiminde olsun. O zaman ancak ve ancak şunlardan biri sağlanıyorsa $\alpha < \alpha'$ olur:

1. $\alpha$'nın terimleri $\alpha'$'nın ilk $k$ terimidir ve $k < m$;
2. terimlerin ilk farklı olduğu $i$ indeksinde ya $\beta_i < \beta'_i$ olur ya da $\beta_i = \beta'_i$ ve $c_i < c'_i$ olur.
:::

::: proof
$\delta$, iki biçimin başta ortak olan terimlerinin toplamı olsun; böylece $\alpha = \delta + \rho$ ve $\alpha' = \delta + \rho'$ olur. @prop:oar-add-laws içindeki madde 3 gereğince, ancak ve ancak $\rho < \rho'$ ise $\alpha < \alpha'$ olur. Durum 1'de $\rho = 0 < \rho'$ olur. Durum 2'de $\omega^\beta \cdot c$ ve $\omega^{\beta'} \cdot c'$, $\rho$ ve $\rho'$ ordinallerinin baş terimleri olsun. $\beta < \beta'$ ise @lem:oar-normal-bound, $\rho < \omega^{\beta + 1} \le \omega^{\beta'} \le \rho'$ sonucunu verir. $\beta = \beta'$ ve $c < c'$ ise $\rho < \omega^\beta \cdot (c + 1) \le \omega^\beta \cdot c' \le \rho'$ sonucunu verir. Bu iki durum ve bunların simetrikleri, $\alpha \ne \alpha'$ olan bütün çiftleri kapsar; bu yüzden karşıt da doğrudur.
:::

Yani normal biçimler, sözlükteki kelimeler gibi karşılaştırılır; üsler de ağaçta bir düzey aşağıda aynı kuralla karşılaştırılır.

::: algorithm alg:oar-compare (İki normal biçimin karşılaştırılması)
1. $\alpha$ ve $\alpha'$ ikisinin de $i$'inci terimi olduğu sürece $i = 1, 2, \dots$ için
2. | $\beta_i$ ile $\beta'_i$ üslerini bu algoritmayla karşılaştırın; farklıysa sonucu döndürün
3. | $c_i \ne c'_i$ ise: $c_i < c'_i$ olduğunda $\alpha < \alpha'$ sonucunu, aksi durumda $\alpha > \alpha'$ sonucunu döndürün
4. $\alpha'$'nın daha çok terimi varsa: $\alpha < \alpha'$ sonucunu döndürün
5. $\alpha$'nın daha çok terimi varsa: $\alpha > \alpha'$ sonucunu döndürün
6. $\alpha = \alpha'$ sonucunu döndürün
:::

`examples/F3/cnf` paketi bir ordinali terimlerinin listesi olarak saklar; her terim, yine böyle bir liste olan bir üs ile bir katsayıdan oluşur. Boş liste $0$'dır. `Compare` fonksiyonu @alg:oar-compare algoritmasıdır:

```go file=examples/F3/cnf/cnf.go region=compare
for i := 0; i < len(a) && i < len(b); i++ {
    if c := Compare(a[i].Exp, b[i].Exp); c != 0 {
        return c // the larger leading exponent wins
    }
    if a[i].Coef != b[i].Coef {
        if a[i].Coef < b[i].Coef {
            return -1
        }
        return +1
    }
}
switch {
case len(a) < len(b):
    return -1 // a is an initial part of b
case len(a) > len(b):
    return +1
}
return 0
```

Özyineleme durur, çünkü her çağrı ağaçlarda bir düzey aşağı iner ve ağaçlar sonludur.

## Toplam ve çarpım

İki normal biçimin toplamı bir olgu daha kullanır: $\omega$'nın bir kuvvetinin solundaki küçük bir ordinal yok olur.

::: lemma lem:oar-absorb (Soğurma)
$\xi < \omega^\gamma$ ise $\xi + \omega^\gamma = \omega^\gamma$ olur.
:::

::: proof
@prop:oar-add-laws içindeki madde 6 gereğince $\xi + \omega^\gamma \ge \omega^\gamma$ olur; $\le$ yönünü $\gamma$ üzerinde tümevarımla ispatlarız. $\gamma = 0$ için $\xi < 1$ olduğundan $\xi = 0$ olur. $\gamma = \delta + 1$ olsun. O zaman $\omega^\gamma = \omega^\delta \cdot \omega = \sup_n \omega^\delta \cdot n$ olur ve bir $n$ için $\xi < \omega^\delta \cdot n$ olur. @prop:oar-add-laws içindeki madde 7 gereğince

$$
\xi + \omega^\gamma = \sup_m (\xi + \omega^\delta \cdot m) \le \sup_m \omega^\delta \cdot (n + m) = \omega^\gamma .
$$

$\gamma$ bir limit olsun. O zaman bir $\delta < \gamma$ için $\xi < \omega^\delta$ olur ve hipotez, $\delta \le \eta < \gamma$ için $\xi + \omega^\eta = \omega^\eta$ sonucunu verir. Bu $\eta$'lar üzerinden supremum almak $\xi + \omega^\gamma = \omega^\gamma$ sonucunu verir.
:::

::: lean lem:oar-absorb
:::

::: lemma lem:oar-normal-arith (Normal biçimlerin toplamı ve çarpımı)
$\alpha = \omega^{\beta_1} \cdot c_1 + \rho$ Cantor normal biçiminde olsun; $\rho < \omega^{\beta_1}$, terimlerinin geri kalanıdır.

1. $\beta < \beta_1$ ve $c \ge 1$ ise $\omega^\beta \cdot c + \omega^{\beta_1} = \omega^{\beta_1}$ olur. Yani $\alpha + \alpha'$ toplamında, $\alpha$'nın üssü $\alpha'$'nın baş üssü $\beta'$'nin altında olan her terimi soğurulur; üssü $\beta'$ olan bir terim ise $\alpha'$'nın baş terimiyle kaynaşır: $\omega^{\beta'} \cdot c + \omega^{\beta'} \cdot c' = \omega^{\beta'} \cdot (c + c')$.
2. $n \ge 1$ doğal sayısı için $\alpha \cdot n = \omega^{\beta_1} \cdot (c_1 n) + \rho$ olur.
3. $\beta \ge 1$ için $\alpha \cdot \omega^\beta = \omega^{\beta_1 + \beta}$ olur.
:::

::: proof
1. $\omega^\beta \cdot c$ terimi $\omega^{\beta + 1} \le \omega^{\beta_1}$ değerinin altındadır; @lem:oar-absorb uygulanır. $\alpha$'nın üssü $\beta'$ altında olan terimlerinin toplamı, @lem:oar-normal-bound gereğince $\omega^{\beta'}$ altında bir ordinaldir; bu yüzden $\omega^{\beta'}$ tarafından, birleşme özelliğiyle de $\alpha'$'nın baş terimi tarafından soğurulur. Kaynaşma, soldan dağılma özelliğinden gelir.
2. $n$ üzerinde tümevarımla. $n = 1$ durumu açıktır. O zaman $\alpha \cdot (n + 1) = \alpha \cdot n + \alpha = \omega^{\beta_1} \cdot (c_1 n) + \rho + \omega^{\beta_1} \cdot c_1 + \rho$ olur ve madde 1 gereğince $\rho + \omega^{\beta_1} \cdot c_1 = \omega^{\beta_1} \cdot c_1$ olur. Soldan dağılma özelliği $\omega^{\beta_1} \cdot (c_1 n + c_1) + \rho$ sonucunu verir.
3. Madde 2 ve @lem:oar-normal-bound gereğince her $n \ge 1$ için $\omega^{\beta_1} \cdot n \le \alpha \cdot n < \omega^{\beta_1 + 1}$ olur. Supremum alınca $\alpha \cdot \omega = \omega^{\beta_1} \cdot \omega = \omega^{\beta_1 + 1}$ bulunur. $\beta \ge 1$ için @thm:oar-division gereğince $\beta = 1 + \beta'$ yazın. O zaman @prop:oar-exp-laws içindeki madde 2 gereğince $\alpha \cdot \omega^\beta = \alpha \cdot \omega \cdot \omega^{\beta'} = \omega^{\beta_1 + 1} \cdot \omega^{\beta'} = \omega^{\beta_1 + \beta}$ olur.
:::

::: lean lem:oar-normal-arith
:::

Madde 1 toplamı verir; madde 2 ve 3, soldan dağılma özelliğiyle birlikte çarpımı verir:

$$
\alpha \cdot (\omega^{\beta'_1} \cdot c'_1 + \dots + \omega^{\beta'_m} \cdot c'_m) = \alpha \cdot \omega^{\beta'_1} \cdot c'_1 + \dots + \alpha \cdot \omega^{\beta'_m} \cdot c'_m ,
$$

Burada her $\alpha \cdot \omega^{\beta'_i} \cdot c'_i$ terimi $\omega^{\beta_1 + \beta'_i} \cdot c'_i$ olur; yalnızca $\beta'_m = 0$ olan son terim $\alpha \cdot c'_m$ verir.

::: algorithm alg:oar-add (İki normal biçimin toplamı)
1. $\alpha' = 0$ ise: $\alpha$'yı döndürün
2. $\omega^{\beta'} \cdot c'$, $\alpha'$'nın baş terimi olsun ve $s$ boş bir liste olsun
3. $\alpha$'nın her $\omega^\beta \cdot c$ terimi için, sırayla
4. | $\beta > \beta'$ ise: $\omega^\beta \cdot c$ terimini $s$'ye ekleyin
5. | $\beta = \beta'$ ise: $\omega^{\beta'} \cdot (c + c')$ terimini ve $\alpha'$'nın öbür terimlerini $s$'ye ekleyin ve $s$'yi döndürün
6. | $\beta < \beta'$ ise: $\alpha'$'nın terimlerini $s$'ye ekleyin ve $s$'yi döndürün
7. $\alpha'$'nın terimlerini $s$'ye ekleyin ve $s$'yi döndürün
:::

::: algorithm alg:oar-mul (İki normal biçimin çarpımı)
1. $\alpha = 0$ ya da $\alpha' = 0$ ise: $0$'ı döndürün
2. $\omega^{\beta_1} \cdot c_1$, $\alpha$'nın baş terimi, $\rho$ da $\alpha$'nın geri kalanı olsun
3. $p = 0$ olsun
4. $\alpha'$'nın her $\omega^\beta \cdot c$ terimi için, sırayla
5. | $\beta = 0$ ise: @alg:oar-add algoritmasıyla $p = p + (\omega^{\beta_1} \cdot (c_1 c) + \rho)$ olsun
6. | değilse: @alg:oar-add algoritmasıyla $p = p + \omega^{\beta_1 + \beta} \cdot c$ olsun
7. $p$'yi döndürün
:::

Satır 6'daki $\beta_1 + \beta$ üssü normal biçimlerin toplamıdır; bu yüzden @alg:oar-mul algoritması @alg:oar-add algoritmasını bir düzey aşağıda çağırır. Go ile:

```go file=examples/F3/cnf/cnf.go region=add
if b.IsZero() {
    return a
}
e := b[0].Exp
var s Ord
for _, t := range a {
    switch c := Compare(t.Exp, e); {
    case c > 0:
        s = append(s, t) // a term above the head of b survives
    case c == 0:
        s = append(s, Term{Exp: e, Coef: t.Coef + b[0].Coef})
        return append(s, b[1:]...)
    default:
        return append(s, b...) // the rest of a is absorbed by b
    }
}
return append(s, b...)
```

```go file=examples/F3/cnf/cnf.go region=mul
if a.IsZero() || b.IsZero() {
    return nil
}
var p Ord
for _, t := range b { // a · (ω^β₁·c₁ + ⋯) = a·ω^β₁·c₁ + ⋯, by left distributivity
    if t.Exp.IsZero() {
        // a · c = ω^α₁·(a₁·c) + the rest of a, for a natural c > 0
        q := append(Ord{{Exp: a[0].Exp, Coef: a[0].Coef * t.Coef}}, a[1:]...)
        p = Add(p, q)
    } else {
        // a · ω^β = ω^(α₁ + β): the lower terms of a are absorbed
        p = Add(p, Ord{{Exp: Add(a[0].Exp, t.Exp), Coef: t.Coef}})
    }
}
return p
```

::: example ex:oar-computing (Bir çarpım)
$\alpha = \omega^2 + \omega$ ve $\alpha' = \omega \cdot 2 + 3$ olsun. $\alpha$'nın baş terimi $\omega^2$'dir ve $\rho = \omega$'dır. $\alpha'$'nın $\omega \cdot 2$ terimi $\omega^{2 + 1} \cdot 2 = \omega^3 \cdot 2$ verir. $3$ terimi $\omega^2 \cdot 3 + \omega$ verir. Böylece $\alpha \cdot \alpha' = \omega^3 \cdot 2 + \omega^2 \cdot 3 + \omega$ olur. Paketin testleri bu türden sonuçları yasalarla kontrol eder: rastgele normal biçimler seçer, iki işlemin birleşme özelliğini ve soldan dağılma özelliğini test eder.
:::

## $\varepsilon_0$ ordinali

Normal biçimlerin ağaçları, her üs ait olduğu ordinalden küçük olduğu sürece sonludur. Bunun bozulduğu ilk ordinal, $\beta \mapsto \omega^\beta$ dönüşümünün bir sabit noktasıdır.

::: definition def:oar-epsilon-number (Epsilon sayısı)
$\omega^\varepsilon = \varepsilon$ olan bir $\varepsilon$ ordinaline **epsilon sayısı** (epsilon number) denir.
:::

::: lean def:oar-epsilon-number
:::

@prop:oar-exp-laws içindeki madde 4 ve 7 gereğince $\beta \mapsto \omega^\beta$ dönüşümü bir normal fonksiyondur. Bu yüzden @thm:tfr-fixed-point, her ordinalin üstünde sabit noktaların bulunduğunu ve en küçüğünün dönüşümün yinelemelerinin supremumu olduğunu söyler. Kule $\omega$ ile başlar:

$$
e_0 = \omega , \qquad e_{n + 1} = \omega^{e_n} , \qquad \varepsilon_0 = \sup \{e_n : n < \omega\} .
$$ {#eq:oar-epsilon-zero}

Yani $\varepsilon_0$, $\omega, \omega^\omega, \omega^{\omega^\omega}, \dots$ dizisinin limitidir; @fig:oar-epsilon-tower içindeki resim bunu gösterir.

::: figure fig:oar-epsilon-tower {fig=f3-oar-epsilon-tower width=0.9}
$\omega$, $\omega^\omega$, $\omega^{\omega^\omega}$ ve devamı kulesi; $\varepsilon_0$'a doğru sıkışan, ordinaller doğrusu üzerindeki işaretler olarak çizilmiştir. Her işaret, $\omega$'nın üssü bir önceki işaret olan kuvvetidir. Hepsinden sonra gelen ilk ordinal $\varepsilon_0$'dır ve $\omega^{\varepsilon_0} = \varepsilon_0$ olur.
:::

::: proposition prop:oar-epsilon-zero (En küçük epsilon sayısı)
1. $\omega^{\varepsilon_0} = \varepsilon_0$ olur ve her $\varepsilon$ epsilon sayısı için $\varepsilon_0 \le \varepsilon$ olur.
2. $0 < \alpha < \varepsilon_0$ ise $\alpha$'nın Cantor normal biçimindeki üsler $\alpha$'dan küçüktür.
3. Bu yüzden $\varepsilon_0$'ın altındaki her ordinal, @fig:oar-cnf-tree içindeki gibi normal biçimlerden oluşan sonlu bir ağaçtır. Tersine, her düğümde üslerin kesin olarak azaldığı her sonlu ağaç, $\varepsilon_0$'ın altındaki bir ordinalin normal biçimidir.
:::

::: proof
1. $\varepsilon_0$ bir limittir ve $e_n$ dizisi onda kofinaldir; bu yüzden @prop:oar-exp-laws içindeki madde 7, $\omega^{\varepsilon_0} = \sup_n \omega^{e_n} = \sup_n e_{n + 1} = \varepsilon_0$ sonucunu verir. $\omega^\varepsilon = \varepsilon$ olsun. Hiçbir $n$ doğal sayısı için $\omega^n = n$ olmaz, bu yüzden $\varepsilon \ge \omega = e_0$ olur. $e_n \le \varepsilon$ ise $e_{n + 1} = \omega^{e_n} \le \omega^\varepsilon = \varepsilon$ olur. Böylece her $e_n \le \varepsilon$ olur ve $\varepsilon_0 \le \varepsilon$ çıkar.
2. $\beta_1$ baş üs olsun. O zaman $\omega^{\beta_1} \le \alpha$ olur ve @prop:oar-exp-laws içindeki madde 6 gereğince $\beta_1 \le \omega^{\beta_1}$ olur. $\beta_1 = \alpha$ ise $\omega^\alpha = \alpha$ olur; bu, $\varepsilon_0$'ın altında bir epsilon sayısıdır ve madde 1 bunu dışlar. Demek ki üsler en çok $\beta_1 < \alpha$ olur.
3. Madde 2 gereğince $\alpha$'nın her üssü $\alpha$'dan küçüktür, bu üslerin her birinin üsleri yine daha küçüktür, ve böyle sürer. Ordinallerin azalan bir dizisi sonludur (@prop:wo-basic-facts); bu yüzden ağacın her dalı biter ve ağaç, $\alpha$ üzerinde tümevarımla sonludur. Karşıtı için ağacın yüksekliği üzerinde tümevarım kullanın. Boş ağaç $0$'dır. Bir ağacın üsleri $\varepsilon_0$'ın altındaysa sonlu sayıdadırlar, dolayısıyla hepsi bir $e_n$'nin altındadır. O zaman @lem:oar-normal-bound, ağacı $\omega^{\beta_1 + 1} \le \omega^{e_n} = e_{n + 1}$ değerinin altına yerleştirir.
:::

::: lean prop:oar-epsilon-zero
:::

Bir sonraki epsilon sayısı $\varepsilon_1$, $\varepsilon_0 + 1$, $\omega^{\varepsilon_0 + 1}$, $\omega^{\omega^{\varepsilon_0 + 1}}$ ve devamının limitidir. $\varepsilon_0$'ın normal biçimi $\omega^{\varepsilon_0}$'dır; bu, hiç bitmeyen bir ağaçtır. `examples/F3/cnf` paketi yalnızca sonlu ağaçları bilir, bu yüzden $\varepsilon_0$'ın altında durur.

::: check chk:oar-computing
1. $\omega^{\omega} \cdot 2 + 1$ ile $\omega^{\omega + 1}$ değerini, $\omega^3 \cdot 5 + \omega$ ile $\omega^3 \cdot 5 + 7$ değerini karşılaştırın.
2. $(\omega^3 + \omega \cdot 2 + 1) + (\omega^2 \cdot 4 + 3)$ ve $(\omega + 1) \cdot (\omega + 1) \cdot (\omega + 1)$ değerlerini hesaplayın.
3. $\omega^{\omega^{\omega^\omega}} + 1$ ordinali $\varepsilon_0$'ın altında mıdır? $\varepsilon_0 + 1$ bir epsilon sayısı mıdır?
:::
