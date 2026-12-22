---
title: Sağlanabilirlik problemi
source: content/F2-logic/02-boolean-algebras-sat/07-bool-sat.md
source_hash: "1c5c14bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi yapıdan hesaplamaya geçiyoruz. Mantığın birçok sorusu tek bir soruya dönüşür: verilen bir tümce kümesi sağlanabilir mi? @prop:plf-consequence-unsat gereğince, ancak ve ancak $\Gamma \cup \{\neg \varphi\}$ kümesi sağlanamazsa $\Gamma \models \varphi$ olur; bir formül de ancak ve ancak değillemesi sağlanamazsa totolojidir.

::: definition def:bool-sat (Sağlanabilirlik problemi)
Şu soruya **sağlanabilirlik problemi** (satisfiability problem), kısaca SAT denir: sonlu bir $S$ tümce kümesi verildiğinde, $S$ içindeki her tümceyi sağlayan bir doğruluk ataması var mıdır?
:::

::: lean def:bool-sat
:::

Doğruluk tablosu bu soruyu $n$ değişken ve toplam $\ell$ uzunluğu için $2^n \ell$ mertebesinde bir sürede yanıtlar. $\ell$ cinsinden bir polinomla sınırlı sürede yanıtlayan bir algoritma bilinmiyor. Bu kısım, hızlı bir algoritması olan bir girdi sınıfını ve her formülü @prop:bool-cnf-blowup önermesindeki patlama olmadan SAT'a indirgemenin bir yolunu ele alıyor.

## Horn formülleri

::: definition def:bool-horn (Horn formülü)
Her tümcesinde en çok bir pozitif literal bulunan bir CNF'ye **Horn formülü** (Horn formula) denir.
:::

::: lean def:bool-horn
:::

Bir Horn tümcesi bir kural gibi okunur. $\neg p_1 \vee \dots \vee \neg p_k \vee q$ tümcesi $p_1 \wedge \dots \wedge p_k \to q$ ile denktir: $p_1, \dots, p_k$ değişkenlerinin hepsi doğruysa $q$ doğrudur. $k = 0$ olduğunda tümce $q$ olgusudur. Pozitif literali olmayan bir tümce, $\neg p_1 \vee \dots \vee \neg p_k$, $p_1, \dots, p_k$ değişkenlerinin hepsinin birden doğru olmadığını söyler; buna hedef diyeceğiz. Algoritma, sağlayan her atamanın doğru yapmak zorunda olduğu değişkenleri işaretler.

::: algorithm alg:bool-horn (İşaretleme algoritması)
1. her olgunun değişkenini işaretleyin
2. bir $p_1 \wedge \dots \wedge p_k \to q$ kuralında $p_1, \dots, p_k$ işaretli ve $q$ işaretsiz olduğu sürece: $q$'yu işaretleyin
3. bir hedefin bütün değişkenleri işaretliyse: “sağlanamaz” döndürün
4. değilse: işaretli değişkenlere 1, ötekilere 0 veren atamayı döndürün
:::

::: theorem thm:bool-horn-sat (Horn sağlanabilirliği)
@alg:bool-horn doğrudur. $H$ sağlanabilirse, algoritmanın döndürdüğü $v_M$ ataması $H$'yi sağlar ve $H$'yi sağlayan her atama, $v_M$'nin doğru yaptığı her değişkene 1 verir. Her tümce için bir sayaç tutulursa algoritma, $H$'nin uzunluğuna göre doğrusal bir sürede çalışır.
:::

::: proof
$w$, $H$'yi sağlasın. İşaretleme sırası boyunca tümevarımla $w$'nin işaretli her değişkene 1 verdiğini gösterelim. Bir $q$ değişkeni, öteki değişkenleri daha önce işaretlenmiş bir kuralla işaretlenir. $w$ onlara 1 verir ve kuralı sağlar, dolayısıyla $w(q) = 1$ olur. Bu yüzden bir hedefin bütün değişkenleri işaretliyse $w$ onu sağlamaz ve $H$'yi sağlayan hiçbir atama yoktur.

Hiçbir hedefin bütün değişkenlerinin işaretli olmadığını varsayalım. O zaman her hedefte işaretsiz bir $p$ değişkeni vardır ve $\neg p$, $v_M$ altında 1 değerini alır. Başı $q$ olan bir kural, $q$ işaretliyse sağlanır. $q$ işaretli değilse bir $p_i$ işaretli değildir, çünkü aksi hâlde 2. adım $q$'yu işaretlerdi. O zaman $\neg p_i$ 1 değerini alır. Böylece $v_M$, $H$'yi sağlar.

Süre için her tümce başına, değişkeni işaretli olmayan negatif literallerinin sayısını, her değişken için de negatif göründüğü tümcelerin listesini tutun. Bir değişkeni işaretlemek bu sayaçları azaltır ve bir kural, sayacı 0'a ulaştığında çalışır. Her literal bir kez işlenir.
:::

@fig:bool-horn-marking içindeki resim, algoritmayı beş tümce üzerinde çalıştırıyor. examples/F2/sat/horn.go programı, ispattaki sayaçlarla bunu uygular.

::: figure fig:bool-horn-marking {fig=f2-bool-horn-marking width=0.9}
İşaretleme algoritması, $p$, $p \to q$, $p \wedge q \to r$, $r \wedge s \to t$ tümceleri ve $\neg t$ hedefiyle verilen Horn formülü üzerinde. 1. adım $p$'yi, 2. adım önce $q$'yu sonra $r$'yi işaretler. $s$ işaretli olmadığı için $t$ kuralı hiç çalışmaz. Hedef sağlanır ve cevap $p = q = r = 1$, $s = t = 0$'dır.
:::

## Tseitin dönüşümü

Bir $\varphi$ formülünün sağlanabilir olup olmadığına karar vermek için onu CNF'ye koyabiliriz, ama @prop:bool-cnf-blowup gereğince CNF üstel uzunlukta olabilir. Çıkış yolu, denklikten daha azını istemektir. $\varphi$'nin değişken olmayan her $\psi$ alt formülüne yeni bir $x_\psi$ değişkeni verin ve bir $p$ değişkeni için $x_p = p$ yazın. Böyle her $\psi$ için, $x_\psi \leftrightarrow \psi$ önermesini parçalarının yeni değişkenleri cinsinden söyleyen tümceler yazın. Örneğin $\psi = \alpha \wedge \beta$ için $x_\psi \leftrightarrow (x_\alpha \wedge x_\beta)$ formülü şu üç tümceyle denktir:
$$ \neg x_\psi \vee x_\alpha, \quad \neg x_\psi \vee x_\beta, \quad x_\psi \vee \neg x_\alpha \vee \neg x_\beta. $$
$\varphi$'nin **Tseitin dönüşümü** (Tseitin transformation) $T(\varphi)$, bütün bu tümcelerle birlikte $\varphi$'nin doğru olduğunu söyleyen $x_\varphi$ tümcesinden oluşan kümedir (@fig:bool-tseitin).

::: figure fig:bool-tseitin {fig=f2-bool-tseitin width=0.9}
$(p \wedge q) \vee \neg r$ formülünün Tseitin dönüşümü. Ağacın her iç düğümü yeni bir değişken alır: kök için $x_1$, $p \wedge q$ için $x_2$, $\neg r$ için $x_3$. Her düğümün yanındaki tümceler, değişkeninin düğümün değerini taşıdığını söyler. $x_1$ birim tümcesi kökün doğru olmasını ister. Toplam 9 tümce vardır.
:::

::: algorithm alg:bool-tseitin (Tseitin dönüşümü)
1. $\varphi$'nin oluşum ağacında yapraklardan yukarı doğru yürüyün
2. | bir $p$ değişkeninde: literali $p$'dir
3. | parçalarının literalleri $a$ (ve $b$) olan bir $\psi$ düğümünde: yeni bir $x$ değişkeni alın ve $x \leftrightarrow \psi$ önermesinin $a$ ve $b$ cinsinden tümcelerini ekleyin; $\psi$'nin literali $x$'tir
4. kökün literalinden oluşan birim tümceyi ekleyin
:::

Aşağıda, bir düğümün literalini döndüren, examples/F2/sat içindeki `tseitin` fonksiyonunun gövdesi var. Literaller tam sayıdır ve `-x`, $\neg x$ demektir.

```go file=examples/F2/sat/tseitin.go region=tseitin
if f.Kind == formula.Var {
    return vs.Lit(f.Name, false)
}
x := vs.Fresh()
add := func(cs ...Clause) { *out = append(*out, cs...) }
switch f.Kind {
case formula.Bot: // x ↔ ⊥
    add(Clause{-x})
    return x
case formula.Not: // x ↔ ¬a
    a := tseitin(f.A, vs, out)
    add(Clause{-x, -a}, Clause{x, a})
    return x
}
a, b := tseitin(f.A, vs, out), tseitin(f.B, vs, out)
switch f.Kind {
case formula.And: // x ↔ (a ∧ b)
    add(Clause{-x, a}, Clause{-x, b}, Clause{x, -a, -b})
case formula.Or: // x ↔ (a ∨ b)
    add(Clause{-x, a, b}, Clause{x, -a}, Clause{x, -b})
case formula.Imp: // x ↔ (a → b)
    add(Clause{-x, -a, b}, Clause{x, a}, Clause{x, -b})
case formula.Iff: // x ↔ (a ↔ b)
    add(Clause{-x, -a, b}, Clause{-x, a, -b}, Clause{x, a, b}, Clause{x, -a, -b})
}
return x
```

::: proposition prop:bool-tseitin (Tseitin dönüşümü)
$\varphi$'nin oluşum ağacında $m$ düğüm olsun. O zaman $T(\varphi)$ en çok $4m + 1$ tümce içerir ve her tümcede en çok 3 literal vardır. $T(\varphi)$, ancak ve ancak $\varphi$ sağlanabilirse sağlanabilirdir. Daha kesin olarak, $\varphi$'yi sağlayan her atama tek bir biçimde $T(\varphi)$'yi sağlayan bir atamaya genişler ve $T(\varphi)$'yi sağlayan her atama $\varphi$'yi sağlar.
:::

İspat @exr:bool-tseitin alıştırmasındadır. $T(\varphi)$ daha çok değişkeni olduğu için $\varphi$'ye denk değildir ama ancak ve ancak $\varphi$ sağlanabilirse sağlanabilirdir. SAT'ın ihtiyacı olan da budur. Böylece CNF'ler için SAT, doğrusal bir maliyet farkıyla, bütün formüller için sağlanabilirlik kadar zordur. Aynı fikirle her tümce 3 literallik tümcelere bölünebilir. Bu yüzden en çok 3 literallik tümceler için SAT, yani 3-SAT, SAT kadar zordur. En çok 2 literallik tümceler için doğrusal bir algoritma vardır (@exr:bool-2sat).

## Cook teoremi

1971'de S. Cook, SAT'ın geniş bir sınıftaki her problem kadar zor olduğunu ispatladı [@cook1971]. Önerilen bir cevap, örneğin sağlayan bir atama, polinom zamanda kontrol edilebiliyorsa bu problem NP sınıfındadır. Cook, NP içindeki her problemin SAT'a indirgendiğini gösterdi: polinom zamanda çalışan bir program, problemin her girdisini, ancak ve ancak cevap evet ise sağlanabilir olan bir CNF'ye çevirir. Bu yüzden SAT için bir polinom algoritma, NP içindeki her problem için bir polinom algoritma verirdi. Böyle bir algoritma bilinmiyor ve var olup olmadığı sorusu P-NP problemidir. F5, makineleri ve zamanı tanımlar ve Cook teoremini ispatlar.

::: check chk:bool-sat
1. Hangi tümceler Horn tümcesidir: $\neg p \vee q$, $p \vee q$, $\neg p \vee \neg q$, $r$?
2. İşaretleme algoritmasını $p$, $p \to q$, $q \wedge r \to s$, $\neg p \vee \neg q$ üzerinde çalıştırın.
3. $x \leftrightarrow (a \vee b)$ önermesinin tümcelerini yazın.
:::
