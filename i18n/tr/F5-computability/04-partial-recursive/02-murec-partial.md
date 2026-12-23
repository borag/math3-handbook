---
title: "Kısmi özyinelemeli fonksiyonlar"
source: content/F5-computability/04-partial-recursive/02-murec-partial.md
source_hash: "afe8ccac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3'ün kuralları, sonuçların nerede tanımlı olduğunu söylediğimizde, kısmi fonksiyonlara olduğu gibi uygulanır. @def:rgm-partial-function içindeki $\simeq$ gösterimiyle bileşke ve ilkel özyineleme şöyle yazılır:
$$ h(x) \simeq g(f_1(x), \dots, f_l(x)), \qquad h(x, 0) \simeq f(x), \quad h(x, y + 1) \simeq g(x, y, h(x, y)). $$ {#eq:murec-rules}

::: proposition prop:murec-composition-partial (Kuralların tanım kümeleri)
$f$, $g$, $f_1, \dots, f_l$ uygun sayıda argümanlı kısmi fonksiyonlar olsun.

1. $h = g \circ (f_1, \dots, f_l)$ bileşkesi, ancak ve ancak her $f_i(x)$ tanımlıysa ve $g$, $(f_1(x), \dots, f_l(x))$'te tanımlıysa $x$'te tanımlıdır.
2. $h = \operatorname{Rec}(f, g)$ özyinelemesi, ancak ve ancak $f(x)$ tanımlıysa ve her $z < y$ için $g(x, z, h(x, z))$ tanımlıysa $(x, y)$'de tanımlıdır. O zaman her $z \le y$ için $h(x, z)$ tanımlıdır: $h(x, \cdot)$ fonksiyonunun tanım kümesi $\mathbb{N}$'nin bir başlangıç dilimidir.
3. $h(x) = \mu y \, [\, f(x, y) = 0 \,]$ minimizasyonu, ancak ve ancak $f(x, y) = 0$ olan ve her $z < y$ için $f(x, z)$ tanımlı olan bir $y$ varsa $x$'te tanımlıdır.
:::

::: proof
Bileşke için 1. madde, $\simeq$ işaretinin anlamıdır. 2. madde için $y$ üzerinde tümevarım uygulayalım: $f(x)$ tanımlı olduğunda $h(x, 0) \simeq f(x)$ tanımlıdır. $h(x, y)$ tanımlı olduğunda ve $g$, $(x, y, h(x, y))$'te tanımlı olduğunda $h(x, y + 1)$ tanımlıdır. 3. madde @def:murec-minimization tanımıdır.
:::

::: lean prop:murec-composition-partial
:::

Önermenin 1. maddesinde, bir $f_i(x)$ tanımsız olduğunda, $g$ o argümanı kullanmasa bile bileşke tanımsızdır: $\operatorname{zero}(f(x))$, $f$'nin tanımsız olduğu yerde tanımsızdır. Bir programın izlediği kural budur. Program, @prop:rgm-macro içindeki makronun yaptığı gibi, $g$'yi çağırmadan önce her argümanı hesaplar.

::: definition def:murec-partial-recursive (Kısmi özyinelemeli fonksiyon)
$k \ge 1$ için $\mathbb{N}^k \rightharpoonup \mathbb{N}$ kısmi fonksiyonları arasında, @def:prec-initial içindeki $\operatorname{zero}$, $\operatorname{succ}$ ve $\operatorname{proj}^k_i$ başlangıç fonksiyonlarını içeren ve bileşke, ilkel özyineleme ve minimizasyon altında kapalı olan en küçük sınıfın elemanlarına **kısmi özyinelemeli fonksiyonlar** (partial recursive functions) denir. Burada tanım kümeleri @prop:murec-composition-partial ile verilir.
:::

::: lean def:murec-partial-recursive
:::

Bölüm 3'te olduğu gibi, bir fonksiyon ancak ve ancak onu gösteren bir terim varsa kısmi özyinelemelidir. Terimler Bölüm 3'teki terimlerdir ve bir kural daha eklenir: $\mu y \, [\, f(x, y) = 0 \,]$ için $\operatorname{Mu}(f)$. Burada $f$ fonksiyonunun $k + 1 \ge 2$ argümanı vardır. Bölüm 3'teki $\operatorname{Rec}(a, g)$ sabit özyinelemesine gerek yoktur. $\operatorname{zero}$ ve izdüşümler en az bir argüman aldığı için, tek argümanlı bir özyineleme, `mu` paketindeki $\operatorname{pred}$ terimindeki gibi, sahte bir ilk argüman taşıyabilir.

::: definition def:murec-total-recursive (Tam özyinelemeli fonksiyon)
Tam olan bir kısmi özyinelemeli fonksiyona **tam özyinelemeli fonksiyon** (total recursive function) denir. Gösterge fonksiyonu tam özyinelemeli olan bir yükleme *özyinelemeli* denir.
:::

::: lean def:murec-total-recursive
:::

Birçok kitap tam özyinelemeli fonksiyona *özyinelemeli fonksiyon*, gösterge fonksiyonu özyinelemeli olan bir kümeye de *özyinelemeli küme* der. Bölüm 3'ün kuralları buradaki kuralların arasında olduğu için her ilkel özyinelemeli fonksiyon tam özyinelemelidir. Ackermann-Péter fonksiyonu, @sec:murec-minimization sonundaki arama ile tam özyinelemelidir ve ilkel özyinelemeli değildir. Demek ki tam özyinelemeli fonksiyonlar daha büyük bir sınıftır.

## Örnekler

::: proposition prop:murec-inverse (Artan bir fonksiyonun tersi)
$f \colon \mathbb{N} \to \mathbb{N}$ tam özyinelemeli ve kesin olarak artan olsun.

1. $f^{-1}(y) = \mu x \, [\, f(x) = y \,]$ kısmi fonksiyonu kısmi özyinelemelidir. Tanım kümesi tam olarak $f$'nin görüntü kümesidir ve orada $f(f^{-1}(y)) = y$ olur.
2. $f$'nin görüntü kümesi özyinelemeli bir kümedir. $f$ ilkel özyinelemeli ise görüntü kümesi ilkel özyinelemeli bir kümedir.
:::

::: proof
1. $(y, x) \mapsto |f(x) - y|$ fonksiyonu tam özyinelemelidir ve $f^{-1}$ onun minimizasyonudur. Kesin artan bir $f$ birebirdir. Bu yüzden $f^{-1}(y)$, varsa $f(x) = y$ olan tek $x$'tir, yoksa tanımsızdır.
2. Kesin artan bir $f$, $x$ üzerinde tümevarımla $f(x) \ge x$ sağlar. Yani $x = y$ için $f(x) \ge y$ olur ve $g(y) = \mu x \, [\, f(x) \ge y \,]$ araması bir $x \le y$ değerinde durur. O zaman $y$, ancak ve ancak $f(g(y)) = y$ ise $f$'nin görüntü kümesindedir, çünkü $x < g(y)$ için $f(x) < y$ ve $x > g(y)$ için $f(x) > f(g(y))$ olur. Arama $y$ ile sınırlıdır. İlkel özyinelemeli bir $f$ için bu arama @def:prec-bounded-minimization içindeki sınırlı minimizasyondur ve test ilkel özyinelemelidir.
:::

::: lean prop:murec-inverse
:::

$f(x) = x^2$ için bu, karelerin üzerinde tam karekökü verir. @prop:prec-nth-prime içindeki $n$. asal olan $f(n) = p_n$ için ise bir asalın indisini, yani asallar üzerinde tanımlı olan $\mu n \, [\, p_n = y \,]$ fonksiyonunu verir.

Sıradaki örnek, henüz kimsenin elle hesaplayamadığı bir kısmi özyinelemeli fonksiyonu gösterir. Goldbach sanısı, $2n \ge 4$ olan her çift sayının iki asalın toplamı olduğunu söyler. Şunu tanımlayalım:
$$ \gamma(x) = \mu n \, [\, n \ge 2 \text{ ve } 2n \text{ iki asalın toplamı değil} \,]. $$ {#eq:murec-goldbach}
Parantez içindeki yüklem ilkel özyinelemelidir ve niceleyicileri $2n$ ile sınırlıdır. Bu yüzden $\gamma$ kısmi özyinelemelidir. $x$'e bağlı değildir: ya değeri $n$ olan sabit fonksiyondur ($2n$ en küçük karşı örnektir) ya da sanının iddia ettiği gibi boş fonksiyondur. İkisi de kısmi özyinelemelidir ve $\gamma$'nın hangisi olduğunu kimse bilmiyor. Bir arama ile verilen tanım, fonksiyonun kısmi özyinelemeli olduğunu söyler. Tanım kümesini söylemez.

## Bütçeyle değerlendirme

@alg:prec-eval özyinelemesi, $\mu$ içeren bir terimi tek başına değerlendiremez, çünkü değerlendirme sonsuza kadar sürebilir. Paketin değerlendiricisi bir çağrı bütçesi taşır. Bütçe tükendiğinde “şimdilik tanımsız” der: değer tanımsız olabilir ya da daha büyük bir bütçe gerektirebilir ve hiçbir bütçe ikisini ayırt edemez.

::: algorithm alg:murec-eval (Bir kısmi özyinelemeli terimi bütçeyle değerlendirin)
Girdi: $k$ argümanlı bir $t$ terimi, $x \in \mathbb{N}^k$ ve bir $b$ bütçesi. Çıktı: $t(x)$ ya da “şimdilik tanımsız”.

1. $b = 0$ ise “şimdilik tanımsız” bildirin; değilse $b$'den $1$ çıkarın
2. bir başlangıç fonksiyonu, bir bileşke ya da bir özyineleme için @alg:prec-eval gibi yapın ve bir parça “şimdilik tanımsız” bildirir bildirmez bunu yukarı iletin
3. $\operatorname{Mu}(f)$ için: $y = 0, 1, 2, \dots$ değerleri için $f(x, y)$'yi $b$'den kalanla değerlendirin; “şimdilik tanımsız” sonucunu yukarı iletin ve değeri $0$ olan ilk $y$'yi döndürün
:::

```go file=examples/F5/mu/mu.go region=eval
// Eval returns t(x) when the evaluation needs at most *budget calls, one
// for each application of an initial function or a rule, and takes the calls
// from *budget. It returns ok = false, "undefined so far", when the budget
// runs out; the value is then undefined or needs a larger budget.
func (t *Term) Eval(budget *int, x ...int) (v int, ok bool) {
    if *budget == 0 {
        return 0, false
    }
    *budget--
    switch t.Kind {
    case KZero:
        return 0, true
    case KSucc:
        return x[0] + 1, true
    case KProj:
        return x[t.I-1], true
    case KComp:
        ys := make([]int, len(t.Sub)-1)
        for j, f := range t.Sub[1:] {
            if ys[j], ok = f.Eval(budget, x...); !ok {
                return 0, false
            }
        }
        return t.Sub[0].Eval(budget, ys...)
    case KRec:
        k := len(x) - 1
        h, ok := t.Sub[0].Eval(budget, x[:k]...)
        for y := 0; ok && y < x[k]; y++ {
            h, ok = t.Sub[1].Eval(budget, append(append([]int{}, x[:k]...), y, h)...)
        }
        return h, ok
    default: // KMu: try y = 0, 1, 2, ... in turn
        for y := 0; ; y++ {
            v, ok := t.Sub[0].Eval(budget, append(append([]int{}, x...), y)...)
            if !ok {
                return 0, false
            }
            if v == 0 {
                return y, true
            }
        }
    }
}
```

Her çağrı bütçeden bir birim alır, bu yüzden 3. adımdaki döngü sona erer: ya bir $f(x, y)$ değeri $0$ olur ya da bütçe tükenir. $t(x)$ tanımlıysa yeterince büyük bir bütçe vardır: değerlendirmenin yaptığı çağrı sayısı. $t(x)$ tanımsızsa her bütçe tükenir. Bu yüzden değerlendiricinin bir değer döndürdüğü $(x, b)$ kümesi karar verilebilir bir kümedir ve $t(x)$ ancak ve ancak bu kümede bir $b$ varsa tanımlıdır. Bölüm 8, “bir arama başarılı olduğunda tanımlı” olan bu biçimi bir küme sınıfı yapar.

@fig:murec-search içindeki tam sayı karekökü, yani toplama, çarpma ve $\mathbin{\dot -}$ ile kurulan $\operatorname{sq}(x, y) = (x + 1) \mathbin{\dot -} (y + 1)^2$ için $\operatorname{Mu}(\operatorname{sq})$, $x = 10$'da $604$ çağrılık bütçeyle $3$ verir ve $603$ ile “şimdilik tanımsız” bildirir. $\mu y \, [\, x + 1 = 0 \,]$ için $\operatorname{Mu}(\operatorname{succ} \circ \operatorname{proj}^2_1)$ terimi her bütçe için “şimdilik tanımsız” bildirir.

::: check chk:murec-partial
1. $f$ her yerde tanımsız olsun. $\operatorname{proj}^2_1(x, f(x))$ ve $\operatorname{Rec}(\operatorname{proj}^1_1, f')(x, y)$ nerede tanımlıdır? Burada $f'(x, z, w) \simeq f(w)$.
2. @prop:murec-inverse ile $50$'nin $x \mapsto x^2 + 1$ fonksiyonunun bir değeri olup olmadığına karar verin.
3. Hiçbir bütçe “tanımsız” ile “daha çok çağrı gerekiyor” durumunu neden ayırt edemez?
:::
