---
title: "İlkel özyineleme"
source: content/F5-computability/03-primitive-recursion/02-prec-recursion.md
source_hash: "59edc9a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, dizileri bir başlangıç değeri ve her değeri bir öncekinden veren bir kuralla tanımlamıştı (@prop:recursion-unique). İlkel özyineleme, bu tanımın $x$ parametresi taşıyan hâlidir. Başlangıç ve kural da sınıfın içinden alınır.

::: definition def:prec-primitive-recursion (İlkel özyineleme)
$k \ge 1$, $f \colon \mathbb{N}^k \to \mathbb{N}$ ve $g \colon \mathbb{N}^{k + 2} \to \mathbb{N}$ olsun. $f$ ve $g$'den **ilkel özyineleme** (primitive recursion) ile tanımlanan $h = \operatorname{Rec}(f, g) \colon \mathbb{N}^{k + 1} \to \mathbb{N}$ fonksiyonu şöyle verilir:
$$ h(x, 0) = f(x), \qquad h(x, y + 1) = g(x, y, h(x, y)). $$ {#eq:prec-schema}
Bir $a$ sayısı ve $g \colon \mathbb{N}^2 \to \mathbb{N}$ için $h = \operatorname{Rec}(a, g) \colon \mathbb{N} \to \mathbb{N}$ fonksiyonu $h(0) = a$ ve $h(y + 1) = g(y, h(y))$ ile verilir.
:::

::: lean def:prec-primitive-recursion
:::

Sabit her $x$ için $y \mapsto h(x, y)$ dizisi bir başlangıç değeri ve bir kuralla tanımlanır. Bu yüzden @prop:recursion-unique, @eq:prec-schema denklemini sağlayan en çok bir fonksiyon olduğunu gösterir. Böyle bir fonksiyon vardır: önce $h(x, 0)$'ı, sonra $h(x, 1)$'i hesaplayın ve böyle devam ederek $h(x, y)$'ye kadar gidin, son değeri $h(x, y)$ olarak alın. Bu döngü, şemanın algoritmasıdır. @fig:prec-schema, bu döngüyü aşağıda tanımlanan çarpma için çalıştırır.

::: figure fig:prec-schema {fig=f5-prec-schema width=1.0}
@eq:prec-schema şemasının, $h = \operatorname{mult}$ ve $x = 3$ için bir döngü olarak gösterimi. $f(x) = 0$ başlangıcı $h(3, 0)$'ı verir ve her ok $g(x, y, \cdot)$ adımını bir kez uygular, yani $x$ ekler. $y = 4$ oktan sonra döngü $h(3, 4) = 12$ değerini tutar. Okların sayısı son argümandır ve döngü başlamadan önce bilinir.
:::

::: definition def:prec-primitive-recursive (İlkel özyinelemeli fonksiyon)
@def:prec-initial içindeki başlangıç fonksiyonlarını içeren, bileşke altında ve @def:prec-primitive-recursion içindeki iki biçimiyle ilkel özyineleme altında kapalı olan en küçük fonksiyon sınıfının elemanlarına **ilkel özyinelemeli fonksiyonlar** (primitive recursive functions) denir.
:::

::: lean def:prec-primitive-recursive
:::

“En küçük” şu demektir: bir fonksiyon, ancak ve ancak $\operatorname{zero}$, $\operatorname{succ}$, izdüşümler, bileşke ve $\operatorname{Rec}$'in iki biçiminden kurulan bir terim onu gösteriyorsa ilkel özyinelemelidir. Terimlerin gösterdiği fonksiyonlar kümesi başlangıç fonksiyonlarını içerir ve kurallar altında kapalıdır. Bu özelliklere sahip her sınıf da onu içerir. Her ilkel özyinelemeli fonksiyonun bir özelliğe sahip olduğunu ispatlamak için başlangıç fonksiyonlarının bu özelliğe sahip olduğunu ve kuralların onu koruduğunu göstermek yeterlidir. Bu, *terimler üzerinde tümevarımdır* ve bu bölümdeki ispatların çoğu onu kullanır.

## Aritmetik

::: proposition prop:prec-arithmetic (Aritmetik ilkel özyinelemelidir)
$x + y$, $x \cdot y$, $x^0 = 1$ olmak üzere $x^y$ ve $x!$ fonksiyonları ilkel özyinelemelidir. Öncül $\operatorname{pred}(x) = x \mathbin{\dot -} 1$ ile $x \ge y$ ise $x - y$, aksi hâlde $0$ olan kesik çıkarma $x \mathbin{\dot -} y$ de ilkel özyinelemelidir. $x = 0$ için $0$, aksi hâlde $1$ olan işaret $\operatorname{sg}(x)$ ile $\overline{\operatorname{sg}}(x) = 1 \mathbin{\dot -} \operatorname{sg}(x)$, $|x - y|$, $\min(x, y)$ ve $\max(x, y)$ fonksiyonları da öyledir.
:::

::: proof
Her biri için, adımı daha önce ele alınmış fonksiyonlarla ifade eden bir özyineleme veriyoruz. Argümanları seçen izdüşümler, @sec:prec-initial içinde kararlaştırıldığı gibi açıkça yazılmaz.

- $\operatorname{add}(x, 0) = x$ ve $\operatorname{add}(x, y + 1) = \operatorname{succ}(\operatorname{add}(x, y))$. Terim olarak $\operatorname{add} = \operatorname{Rec}(\operatorname{proj}^1_1, \operatorname{succ} \circ \operatorname{proj}^3_3)$.
- $\operatorname{mult}(x, 0) = 0$ ve $\operatorname{mult}(x, y + 1) = \operatorname{add}(\operatorname{mult}(x, y), x)$, yani $\operatorname{mult} = \operatorname{Rec}(\operatorname{zero}, \operatorname{add} \circ (\operatorname{proj}^3_3, \operatorname{proj}^3_1))$.
- $\operatorname{pow}(x, 0) = 1$ ve $\operatorname{pow}(x, y + 1) = \operatorname{mult}(\operatorname{pow}(x, y), x)$.
- $0! = 1$ ve $(y + 1)! = \operatorname{mult}(y + 1, y!)$, yani $y \mapsto y! = \operatorname{Rec}(1, \operatorname{mult} \circ (\operatorname{succ} \circ \operatorname{proj}^2_1, \operatorname{proj}^2_2))$.
- $\operatorname{pred}(0) = 0$ ve $\operatorname{pred}(y + 1) = y$, yani $\operatorname{pred} = \operatorname{Rec}(0, \operatorname{proj}^2_1)$.
- $x \mathbin{\dot -} 0 = x$ ve $x \mathbin{\dot -} (y + 1) = \operatorname{pred}(x \mathbin{\dot -} y)$.
- $\operatorname{sg}(0) = 0$ ve $\operatorname{sg}(y + 1) = 1$. Bu, adımı $1$ sabiti olan bir özyinelemedir. O zaman $\overline{\operatorname{sg}}(x) = 1 \mathbin{\dot -} \operatorname{sg}(x)$ bir bileşkedir.
- $|x - y| = (x \mathbin{\dot -} y) + (y \mathbin{\dot -} x)$, $\min(x, y) = x \mathbin{\dot -} (x \mathbin{\dot -} y)$ ve $\max(x, y) = x + (y \mathbin{\dot -} x)$ birer bileşkedir.

Her denklem, soldaki fonksiyonun tanımı gereğince geçerlidir. Örneğin $x \mathbin{\dot -} (y + 1) = (x \mathbin{\dot -} y) \mathbin{\dot -} 1$. @prop:recursion-unique gereğince özyineleme o fonksiyonu tanımlar.
:::

::: lean prop:prec-arithmetic
:::

Bir terim bir ağaçtır ve @fig:prec-tree, $\operatorname{mult}$ terimini çizer. İç düğümleri kurallardır, yaprakları başlangıç fonksiyonlarıdır. Aynı fonksiyonun başka terimleri de vardır. Örneğin $\operatorname{mult} \circ (\operatorname{proj}^2_2, \operatorname{proj}^2_1)$ da değişme özelliği gereğince $x \cdot y$'yi gösterir ama onu başka bir yolla hesaplar.

::: figure fig:prec-tree {fig=f5-prec-tree width=1.0}
$\operatorname{mult} = \operatorname{Rec}(\operatorname{zero}, \operatorname{add} \circ (\operatorname{proj}^3_3, \operatorname{proj}^3_1))$ terimi bir ağaç olarak. Her kural düğümünün aritesi parantez içinde gösterilmiştir. $\operatorname{add} = \operatorname{Rec}(\operatorname{proj}^1_1, \operatorname{succ} \circ \operatorname{proj}^3_3)$ alt ağacı $5$ düğümlüdür, ağacın tamamı $10$ düğümlüdür. Bir bileşke düğümü önce $g$'yi, sonra $f_1, \dots, f_l$'yi listeler.
:::

## Değerlendirme

Bir terim bir programdır ve değerlendirilmesi ağaç üzerinde özyinelemeli bir gezintidir.

::: algorithm alg:prec-eval (Bir terimi değerlendirin)
Girdi: $k$ aritesinde, iyi kurulmuş bir $t$ terimi ve $x \in \mathbb{N}^k$. Çıktı: $t(x)$ değeri.

1. $t = \operatorname{zero}$ ise $0$ döndürün; $t = \operatorname{succ}$ ise $x_1 + 1$ döndürün; $t = \operatorname{proj}^k_i$ ise $x_i$ döndürün
2. $t = g \circ (f_1, \dots, f_l)$ ise: $j = 1, \dots, l$ için $y_j \leftarrow \operatorname{Eval}(f_j, x)$ olsun; $\operatorname{Eval}(g, y_1, \dots, y_l)$ döndürün
3. $t = \operatorname{Rec}(f, g)$ ve $x = (x', y)$ ise: $v \leftarrow \operatorname{Eval}(f, x')$ olsun; $i = 0, 1, \dots, y - 1$ için $v \leftarrow \operatorname{Eval}(g, x', i, v)$ olsun; $v$ döndürün
4. $t = \operatorname{Rec}(a, g)$ ve $x = (y)$ ise: $v \leftarrow a$ olsun; $i = 0, 1, \dots, y - 1$ için $v \leftarrow \operatorname{Eval}(g, i, v)$ olsun; $v$ döndürün
:::

Paketin `Eval` metodu bunu yapar. Bir terimin maliyeti ölçülebilsin diye kendi çağrılarını, ziyaret ettiği her düğüm için bir tane olmak üzere sayar:

```go file=examples/F5/prec/prec.go region=eval
// Eval returns t(x) and adds to *calls the number of applications of
// initial functions and of rules that the evaluation makes, one for each
// call of eval. The recursion runs as a loop that counts y up from 0.
func (t *Term) Eval(calls *int, x ...int) int {
    *calls++
    switch t.Kind {
    case KZero:
        return 0
    case KSucc:
        return x[0] + 1
    case KProj:
        return x[t.I-1]
    case KComp:
        ys := make([]int, len(t.Sub)-1)
        for j, f := range t.Sub[1:] {
            ys[j] = f.Eval(calls, x...)
        }
        return t.Sub[0].Eval(calls, ys...)
    case KRec:
        k := len(x) - 1
        h := t.Sub[0].Eval(calls, x[:k]...)
        for y := 0; y < x[k]; y++ {
            h = t.Sub[1].Eval(calls, append(append([]int{}, x[:k]...), y, h)...)
        }
        return h
    default: // KRec0
        h := t.A
        for y := 0; y < x[0]; y++ {
            h = t.Sub[0].Eval(calls, y, h)
        }
        return h
    }
}
```

$\operatorname{add}(x, y)$ üzerinde gezinti $3y + 2$ çağrı yapar: biri kök için, biri $\operatorname{proj}^1_1$ için ve döngünün her turunda bileşke, izdüşüm ve ardıl için üç çağrı. $\operatorname{mult}(x, y)$ üzerinde $2 + y(3x + 5)$ çağrı yapar, çünkü $i$. tur üç çağrıya mal olur ve ardından son argümanı $x$ olan bir toplama gelir. Yani $\operatorname{mult}(3, 4)$ için $58$, $\operatorname{mult}(2, 3)$ için $35$ çağrı yapılır. $4! = 24$ faktöriyeli $178$ çağrı alır. Bu kısmın terimleri, yazmaç programlarının yaptığı gibi birim birim sayarak hesaplar ve maliyetler değerlerle birlikte büyür.

::: theorem thm:prec-computable (İlkel özyinelemeli fonksiyonlar hesaplanabilirdir) {lean="none: the proof needs register programs for the basic functions and the rules, which this library has not stated yet"}
Her ilkel özyinelemeli fonksiyon tamdır ve bir yazmaç programıyla hesaplanabilir.
:::

::: proof
Terimler üzerinde tümevarımla. Başlangıç fonksiyonları tamdır ve her biri kısa bir yazmaç programıyla hesaplanır. $\operatorname{zero}$ için olan program hemen durur, $\operatorname{succ}$ için olan $R_1$'i $R_0$'a taşıyıp $1$ ekler, $\operatorname{proj}^k_i$ için olan ise $R_i$'yi $R_0$'a taşır.

Tam ve hesaplanabilir fonksiyonların bir $g \circ (f_1, \dots, f_l)$ bileşkesi tamdır ve @prop:rgm-macro gereğince hesaplanabilirdir.

$f$ ve $g$ tam olsun ve $F$ ile $G$ programlarıyla hesaplansın. $h = \operatorname{Rec}(f, g)$ olsun. $h$ tamdır: her $x$ için $y$ üzerinde tümevarım, $h(x, y)$'nin tanımlı olduğunu gösterir. Üç yeni yazmaç alın: $c$, $d$ ve $e$. Makro program önce $R_c \leftarrow F(R_1, \dots, R_k)$, $R_d \leftarrow 0$ ve $R_e \leftarrow R_{k + 1}$ atamalarını yapar. Sonra bir döngü çalıştırır: $R_e = 0$ ise döngüden çıkar; aksi hâlde $R_e$'den $1$ çıkarır, $R_c \leftarrow G(R_1, \dots, R_k, R_d, R_c)$ yapar, $R_d$'ye $1$ ekler ve başa döner. Döngüden sonra $R_0 \leftarrow R_c$ yapar ve durur. Test ve çıkarma tek bir $\mathrm{dec}(e, \cdot)$ komutudur. Turlar üzerinde tümevarımla, $i$. turdan sonra $R_c$ yazmacı $h(x, i)$'yi, $R_d$ ise $i$'yi tutar ve döngü $y$ tur yapar. Böylece program, $R_0$ içinde $h(x, y)$ ile durur ve @prop:rgm-macro onu bir yazmaç programına çevirir. $\operatorname{Rec}(a, g)$ biçimi de başlangıçta $R_c \leftarrow a$ ile aynıdır.
:::

Her ilkel özyinelemeli fonksiyon tamdır, çünkü bir özyinelemenin döngüsünün tur sayısı başlarken bellidir. Bölüm 1'in yazmaç programlarında olmayan özellik budur: $\mathrm{dec}$ ve bir atlamayla kurulan bir döngü sonsuza kadar çalışabilir.

::: check chk:prec-recursion
1. $\operatorname{pow}$ fonksiyonunu, $\operatorname{mult}$ teriminin biçiminde bir terim olarak yazın.
2. $h = \operatorname{Rec}(\operatorname{proj}^1_1, \operatorname{mult} \circ (\operatorname{proj}^3_3, \operatorname{proj}^3_3))$ olsun. $h(2, 0)$, $h(2, 1)$, $h(2, 2)$ ve $h(2, 3)$ değerlerini hesaplayın ve $h(x, y)$ için bir formül verin.
3. @alg:prec-eval, $\operatorname{add}(5, 4)$ üzerinde ve $\operatorname{add}(4, 5)$ üzerinde kaç çağrı yapar?
:::
