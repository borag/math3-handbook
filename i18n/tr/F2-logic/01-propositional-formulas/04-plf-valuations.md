---
title: Doğruluk atamaları
source: content/F2-logic/01-propositional-formulas/04-plf-valuations.md
source_hash: "665848c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadar bir formül, anlamı olmayan bir dizgiydi. Anlam, her değişkene bir doğruluk değeri verdiğimizde devreye girer. O zaman her formül de, parçalarının değerlerinden F1'deki doğruluk tablolarındaki gibi hesaplanan bir doğruluk değeri alır. Bu kitapta doğruluk değerleri, F1'deki D ve Y yerine 1 (doğru) ve 0 (yanlış) sayılarıdır; sayılar kuralları kısaltır.

## Atamalar ve genişletilmeleri

::: definition def:plf-truth-assignment (Doğruluk ataması)
Bir önerme değişkenleri kümesinden $\{0, 1\}$ kümesine giden bir $v$ fonksiyonuna **doğruluk ataması** (truth assignment) denir. $v$'nin tanım kümesi $\operatorname{var}(\varphi)$ kümesini içeriyorsa, $v$'nin $\varphi$ için bir atama olduğunu söyleriz.
:::

::: lean def:plf-truth-assignment
:::

Bağlaçların kuralları, F1, Bölüm 1'deki doğruluk tablolarıdır ve $\{0, 1\}$ üzerinde fonksiyonlar olarak yazılmıştır:
$$ \neg a = 1 - a, \quad a \wedge b = \min(a, b), \quad a \vee b = \max(a, b), \quad (a \to b) = \max(1 - a, b), \quad (a \leftrightarrow b) = \begin{cases} 1 & a = b \\ 0 & a \neq b. \end{cases} $$ {#eq:plf-truth-functions}
Örneğin $a \to b$, F1'deki gibi yalnızca $a = 1$ ve $b = 0$ olduğunda 0'dır.

::: theorem thm:plf-valuation-extension (Bir atamanın genişletilmesi)
$v$, bütün değişkenler kümesi üzerinde bir doğruluk ataması olsun. Formüllerden $\{0, 1\}$ kümesine giden ve şu koşulları sağlayan tek bir $\overline{v}$ fonksiyonu vardır: her $p$ değişkeni için $\overline{v}(p) = v(p)$, $\overline{v}(\bot) = 0$, $\overline{v}(\neg \psi) = 1 - \overline{v}(\psi)$ ve $\overline{v}((\psi \circ \chi)) = \overline{v}(\psi) \circ \overline{v}(\chi)$. Buradaki $\circ$ için @eq:plf-truth-functions içindeki fonksiyonlar kullanılır.
:::

::: proof
Bu, @thm:plf-recursion-formulas teoreminin $X = \{0, 1\}$, $a(p) = v(p)$, $a(\bot) = 0$, $g_\neg(x) = 1 - x$ ve $g_\circ$ için @eq:plf-truth-functions içindeki $\circ$ fonksiyonu alınmış hâlidir.
:::

::: lean thm:plf-valuation-extension
:::

$\overline{v}(\varphi)$ sayısı, $\varphi$'nin $v$ altındaki *değeri*dir. $\overline{v}(\varphi) = 1$ ise $v$'nin $\varphi$'yi sağladığını söyleriz. Değer, @fig:plf-valuation-flow ile gösterildiği gibi yapraklardan ağaç boyunca yukarı doğru akar.

::: figure fig:plf-valuation-flow {fig=f2-plf-valuation-flow width=0.5}
$p = q = r = 1$ altında $((p \wedge q) \to \neg r)$ ağacının düğümlerinin değerleri. Değerler yapraklardan yukarı doğru ilerler. Kök $1 \to 0 = 0$ değerini alır.
:::

## Değer, formülün değişkenlerine bağlıdır

Bir doğruluk ataması her değişkene bir değer verir, ama $\varphi$'nin değeri yalnızca $\varphi$'de geçen değişkenleri kullanır. Doğruluk tablosunun yalnızca bu değişkenleri listelemesinin nedeni budur.

::: proposition prop:plf-coincidence (Çakışma)
$v$ ve $w$, $\operatorname{var}(\varphi)$ üzerinde aynı değerleri veren doğruluk atamaları olsun. O zaman $\overline{v}(\varphi) = \overline{w}(\varphi)$ olur.
:::

::: proof
$\varphi$ üzerinde tümevarımla, iddiayı bütün $v$ ve $w$ için aynı anda ispatlarız. $\varphi$ bir $p$ değişkeniyse $p \in \operatorname{var}(\varphi)$ olduğundan $\overline{v}(p) = v(p) = w(p) = \overline{w}(p)$ olur. $\varphi = \bot$ ise iki değer de 0'dır. $\varphi = \neg \psi$ ise $\operatorname{var}(\psi) = \operatorname{var}(\varphi)$ olduğundan $v$ ve $w$, $\operatorname{var}(\psi)$ üzerinde aynı değerleri verir ve tümevarım hipotezi gereğince $\overline{v}(\psi) = \overline{w}(\psi)$ olur. Dolayısıyla $\overline{v}(\varphi) = 1 - \overline{v}(\psi) = \overline{w}(\varphi)$ elde ederiz. $\varphi = (\psi \circ \chi)$ ise, $\operatorname{var}(\psi)$ ve $\operatorname{var}(\chi)$ kümelerinin ikisi de $\operatorname{var}(\varphi)$ kümesinin alt kümesi olduğundan $v$ ve $w$ bu iki küme üzerinde de aynı değerleri verir. Tümevarım hipotezi, $\psi$ ve $\chi$ için eşit değerler verir, dolayısıyla $\varphi$ için de eşit değer verir.
:::

::: lean prop:plf-coincidence
:::

Bu yüzden, tanım kümesi $\operatorname{var}(\varphi)$ kümesini içeren herhangi bir küme olan bir atama altında $\varphi$'nin değerinden söz edebiliriz. Atamayı istediğiniz biçimde bütün değişkenlere genişletin. @prop:plf-coincidence gereğince değer, bu seçime bağlı değildir.

## Değerleri ve tabloları hesaplamak

$\overline{v}$ tanımı bir özyinelemedir, hesaplanması da öyledir.

::: algorithm alg:plf-eval (Bir formülün değeri)
1. $\varphi$ ağacıyla verilmiş bir formül, $v$ de $\varphi$ için bir atama olsun
2. $\varphi$ bir $p$ değişkeniyse: $v(p)$ değerini döndürün
3. $\varphi$, $\bot$ ise: 0 döndürün
4. $\varphi$, $\neg \psi$ ise: $\psi$'nin değeri olan $a$'yı hesaplayın ve $1 - a$ döndürün
5. $\varphi$, $(\psi \circ \chi)$ ise: $\psi$'nin değeri $a$'yı ve $\chi$'nin değeri $b$'yi hesaplayın, @eq:plf-truth-functions ile $a \circ b$ değerini döndürün
:::

Ağacın her düğümü bir kez ziyaret edilir, bu yüzden süre $\varphi$'nin uzunluğuyla doğrusal artar. İşte examples/F2/formula paketindeki `Eval` yöntemi. `Assignment` tipi, bir değişkenin adını 0 ya da 1'e eşler.

```go file=examples/F2/formula/eval.go region=eval
switch f.Kind {
case Var:
    return v[f.Name]
case Bot:
    return 0
case Not:
    return 1 - f.A.Eval(v)
}
a, b := f.A.Eval(v), f.B.Eval(v)
switch f.Kind {
case And:
    return min(a, b)
case Or:
    return max(a, b)
case Imp:
    return max(1-a, b)
}
if a == b { // Iff
    return 1
}
return 0
```

F1'deki doğruluk tablosu (@alg:truth-table) artık, $\operatorname{var}(\varphi)$ üzerindeki bütün atamalar için $\overline{v}(\varphi)$ değerlerinin listesidir.

::: algorithm alg:plf-truth-table (Bir formülün doğruluk tablosu)
1. $p_1, \dots, p_n$, $\varphi$'nin değişkenleri olsun ve ilk bulunuşlarının sırasına göre dizilsin
2. $r = 0, 1, \dots, 2^n - 1$ için
3. | $i = 1, \dots, n$ için: $r$'nin, $n$ bit içinde soldan sayılan $i$. biti 1 ise $v(p_i) = 0$, 0 ise $v(p_i) = 1$ olsun
4. | $\overline{v}(\varphi)$ değerini @alg:plf-eval ile hesaplayın ve $v(p_1), \dots, v(p_n), \overline{v}(\varphi)$ satırını yazdırın
:::

İlk satır, F1'deki tablolarda olduğu gibi her değişkene 1 değerini verir. Go paketinde döngü şöyledir:

```go file=examples/F2/formula/eval.go region=table
for r := 0; r < 1<<n; r++ {
    v := Assignment{}
    row := make([]int, 0, n+1)
    for i, x := range vars {
        v[x] = 1 - (r>>(n-1-i))&1
        row = append(row, v[x])
    }
    t.Rows = append(t.Rows, append(row, f.Eval(v)))
}
```

Tabloda $2^n$ satır vardır ve her satır, $\varphi$'nin $\ell$ uzunluğuna göre doğrusal bir sürede hesaplanır. Dolayısıyla bütün tablonun süresi $2^n \ell$ mertebesindedir. @sec:plf-counting bu maliyete geri dönüyor.

::: example ex:plf-table (Ağaçtan okunan bir tablo)
$\varphi = ((p \wedge q) \to \neg r)$ için değişkenler $p$, $q$ ve $r$'dir ve tablo @fig:plf-opening içindeki tablodur. Değer, ancak ve ancak $p \wedge q$ değeri 1 ve $\neg r$ değeri 0 ise, yani $p = q = r = 1$ ise 0'dır. Bu yüzden tablonun ilk satırında 0, diğer yedi satırında 1 vardır.
:::

::: check chk:plf-valuations
1. $v(p) = 1$, $v(q) = 0$ ve $v(r) = 0$ olsun. $\varphi = ((p \to q) \to (\neg p \vee r))$ için $\overline{v}(\varphi)$ değerini düğüm düğüm hesaplayın.
2. $(p_1 \wedge p_2) \vee (p_3 \to p_1)$ formülünün doğruluk tablosunda kaç satır vardır?
3. $v(p) = 1$ ve $w(p) = 0$ olsun, ikisi de $q$ değişkenine 1 değerini versin. $\overline{v}(\varphi) \neq \overline{w}(\varphi)$ olan bir $\varphi$ formülü bulun. Ayrıca $p$'yi içeren ve $\overline{v}(\varphi) = \overline{w}(\varphi)$ olan bir formül bulun.
:::
