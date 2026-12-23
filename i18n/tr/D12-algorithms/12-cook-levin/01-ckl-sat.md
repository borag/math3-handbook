---
title: Sağlanabilirlik
source: content/D12-algorithms/12-cook-levin/01-ckl-sat.md
source_hash: "3563976e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Konjonktif normal biçimdeki formüller

Bir Boole değişkeni doğru ya da yanlış değerini alır. Bir literal ya bir $x_i$ değişkenidir ya da onun değillemesi $\neg x_i$'dir. Bir tümce, $(x_1 \vee \neg x_2 \vee x_3)$ gibi literallerin “veya”sıdır. Konjonktif normal biçimdeki bir formül, yani bir CNF formülü, tümcelerin “ve”sidir. Bir atama her değişkene bir değer verir. Bir atama, bir tümcenin en az bir literalini doğru yapıyorsa o tümceyi sağlar. Her tümceyi sağlıyorsa formülü sağlar.

::: definition def:ckl-cnf-sat (CNF-SAT)
Şu karar problemine **CNF-SAT** denir: konjonktif normal biçimde bir $\varphi$ formülü verildiğinde, $\varphi$'yi sağlayan bir atama var mıdır? Böyle bir ataması olan formüle sağlanabilir denir.
:::

::: lean def:ckl-cnf-sat
:::

$\varphi$'nin büyüklüğü, bütün tümcelerde sayılan literallerinin sayısıdır. Bu büyüklük ile kodun bit sayısı arasındaki çarpan en çok $O(\log n)$'dir. Burada $n$ değişken sayısıdır. Boş tümcede doğru yapılacak bir literal yoktur, bu yüzden hiçbir atama onu sağlamaz. Boş formülde tümce yoktur ve her atama onu sağlar.

::: example ex:ckl-running (Üç tümceli bir formül)
Bölümün çalışılan örneği, şu tümcelerden oluşan $\varphi = C_1 \wedge C_2 \wedge C_3$ formülüdür:
$$
C_1 = (x_1 \vee \neg x_2 \vee x_3), \quad C_2 = (\neg x_1 \vee x_2 \vee x_3), \quad C_3 = (\neg x_1 \vee \neg x_2 \vee \neg x_3).
$$
$x_1 = x_2 = 1$, $x_3 = 0$ ataması formülü sağlar: $C_1$'de $x_1$, $C_2$'de $x_2$, $C_3$'te $\neg x_3$ doğrudur. $x_1 = 1$, $x_2 = x_3 = 0$ ataması sağlamaz, çünkü $C_2$'nin her literali yanlıştır.
:::

$n$ değişkenli her Boole fonksiyonunun bir CNF formülü vardır: fonksiyonun yanlış olduğu her atama için bir tümce alın ve bu tümcenin literallerini, o atamanın yanlış yaptığı literaller olarak seçin. Bu formül $2^n$ tümce içerebilir. Küçük formüller yine de pek çok koşulu ifade eder ve sağlanabilirliğin yararlı bir ilk problem olmasının nedeni budur.

::: proposition prop:ckl-sat-in-np (CNF-SAT, NP içindedir) {lean="none: the proof needs a verifier for CNF formulas as a machine with several stacks, and it is long"}
CNF-SAT, NP içindedir.
:::

::: proof
Sertifika bir atamadır, yani $n$ bitlik bir dizgidir ve $n$, $\varphi$'nin büyüklüğünü aşmaz. Doğrulayıcı tümceleri tek tek okur ve her literalin değerine bakar. Bu, $O(|\varphi|)$ bakış demektir, dolayısıyla süre polinomdur. $\varphi$ sağlanabilirse, onu sağlayan bir atama bir sertifikadır. Sağlanabilir değilse, $n$ bitlik hiçbir dizgi testi geçemez.
:::

Go'da bir literal bir sayıdır: değişkenler 0'dan numaralanmak üzere $2i$, $x_i$'yi ve $2i + 1$, $\neg x_i$'yi gösterir. Bu, Bölüm 6'daki `TwoSAT` fonksiyonunun kodudur. `Eval` metodu, ispattaki doğrulayıcıdır.

```go file=examples/D12/sat/sat.go region=cnf-type
// CNF is a formula in conjunctive normal form over the variables 0, ..., N-1.
// Each clause is a list of literals, and the formula is the conjunction of its clauses.
type CNF struct {
    N       int
    Clauses [][]int
}

// Pos and Neg return the two literals of the variable i.
func Pos(i int) int { return 2 * i }
func Neg(i int) int { return 2*i + 1 }

// Eval reports whether the assignment x makes every clause of f true.
func (f CNF) Eval(x []bool) bool {
    for _, c := range f.Clauses {
        ok := false
        for _, l := range c {
            if x[l>>1] != (l&1 == 1) { // the literal 2i is true when x[i] is true
                ok = true
                break
            }
        }
        if !ok {
            return false
        }
    }
    return true
}
```

## İki algoritma

Doğrudan algoritma $2^n$ atamanın hepsini dener ve her birini $O(|\varphi|)$ adımda test eder, dolayısıyla süresi $O(2^n |\varphi|)$'dir.

```go file=examples/D12/sat/sat.go region=brute-sat
x := make([]bool, f.N)
for mask := 0; mask < 1<<f.N; mask++ {
    for i := range x {
        x[i] = mask>>i&1 == 1
    }
    if f.Eval(x) {
        return x, true
    }
}
return nil, false
```

Geri izleme çoğu formülde daha iyi sonuç verir. Değişkenlere değerleri birer birer verir ve bir tümcenin bütün literalleri yanlış olur olmaz o daldan vazgeçer. Ayrıca zorunlu bir seçimden yararlanır: bir tümcenin biri dışındaki bütün literalleri yanlışsa, son literal doğru olmak zorundadır. Bu kurala birim yayılımı denir. Yöntem M. Davis ve H. Putnam'a [@davis1960], geri izlemeli biçimi ise M. Davis, G. Logemann ve D. Loveland'a [@davis1962] dayanır ve dört yazarın adından DPLL diye anılır.

::: algorithm alg:ckl-dpll (Birim yayılımlı geri izleme)
Girdi: bir CNF formülü $\varphi$ ve kısmi bir $a$ ataması.

1. hiçbir tümce değişmeyene kadar tekrarlayın: bir tümcenin bütün literalleri $a$ altında yanlışsa yanlış döndürün; biri dışındaki bütün literaller yanlışsa ve o literal serbestse, onu $a$ içinde doğru yapın
2. bütün değişkenlerin değeri varsa: doğru döndürün
3. serbest bir $x$ değişkeni seçin
4. sırayla 1 ve 0 olan her $v$ için: $\varphi$ ve $x = v$ eklenmiş $a$ üzerindeki çağrı doğru döndürürse doğru döndürün
5. bu çağrıda verilen değerleri geri alın ve yanlış döndürün
:::

Paketteki `DPLL` fonksiyonu bu adımları izler. Değer verdiği değişkenlerin bir izini tutar, böylece 5. adım onları sırayla geri alır.

Çalışılan örnekte çağrı önce $x_1 = 1$ yapar. Henüz hiçbir tümce bir seçimi zorlamaz. Sonra $x_2 = 1$ yapar ve $C_3$'te tek bir serbest literal kalır, bu yüzden birim yayılımı $x_3 = 0$ yapar. Bütün değişkenlerin değeri vardır ve hiçbir tümce yanlış değildir, dolayısıyla çağrı iki seçimden sonra doğru döndürür.

En kötü durumda algoritma yine $2^n$ yapraklı bir ağacı dolaşır. Testler `DPLL` ile `BruteSAT` fonksiyonlarını binlerce rastgele formül üzerinde karşılaştırır ve ikisi her zaman aynı sonucu verir. Tümceler uzun olabildiğinde, $c < 2$ olan bir $c$ için her formüle $O(c^n)$ sürede karar veren bilinen bir algoritma yoktur. Sonraki kısım, neden polinom zamanlı bir algoritma beklenmediğini açıklar.

::: check chk:ckl-sat
1. $(x_1 \vee x_2) \wedge (\neg x_1 \vee x_2) \wedge (x_1 \vee \neg x_2) \wedge (\neg x_1 \vee \neg x_2)$ sağlanabilir mi?
2. $x_1, x_2, x_3$ değişkenlerinden ancak ve ancak en çok biri doğruysa doğru olan bir CNF formülü yazın.
3. @alg:ckl-dpll algoritmasını $(x_1 \vee x_2) \wedge (\neg x_1) \wedge (\neg x_2 \vee x_3)$ üzerinde elle çalıştırın.
:::
