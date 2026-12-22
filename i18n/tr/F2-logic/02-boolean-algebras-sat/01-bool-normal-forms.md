---
title: Normal biçimler
source: content/F2-logic/02-boolean-algebras-sat/01-bool-normal-forms.md
source_hash: "26fecb8c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1'de bir formülü doğruluk tablosundan okudunuz: değeri D olan her satır için bir terim yazdınız (@exr:stmt-dnf). Bu kısım, yöntemin her zaman işe yaradığını ispatlar ve mantık yasalarıyla formülü yeniden yazan ikinci bir yöntem verir. Ayrıca iki normal biçimden birinin formülden üstel olarak daha uzun olabileceğini gösterir.

## Literaller ve tümceler

Uzun bir $\psi_1 \vee \psi_2 \vee \psi_3$ tikel evetlemesi $((\psi_1 \vee \psi_2) \vee \psi_3)$ anlamına gelir ve aynısı $\wedge$ için de geçerlidir. @prop:stmt-laws önermesindeki birleşme ve değişme yasalarına göre değer, parçaların gruplanışına ya da sırasına bağlı değildir. Hiç formülü olmayan tikel evetleme $\bot$'dur, hiç formülü olmayan tümel evetleme ise $\neg \bot$'dur. Böylece aşağıdaki kurallar $k = 0$ için de geçerli olur.

::: definition def:bool-literal (Literal ve tümce)
Bir $p$ değişkenine ya da bir değişkenin $\neg p$ değillemesine **literal** denir. $p$ ve $\neg p$ literalleri birbirinin tamamlayıcısıdır ve $\ell$ literalinin tamamlayıcısı olan literal için $\overline{\ell}$ yazarız. Literallerin $\ell_1 \vee \dots \vee \ell_k$ tikel evetlemesine **tümce** (clause) denir. $k = 0$ olan tümce, boş tümce $\bot$'dur.
:::

::: lean def:bool-literal
:::

::: definition def:bool-cnf (Konjonktif normal biçim)
Bir formül tümcelerin bir $C_1 \wedge \dots \wedge C_m$ tümel evetlemesiyse bu formülün **konjonktif normal biçim**de (conjunctive normal form), kısaca CNF'de olduğu söylenir.
:::

::: lean def:bool-cnf
:::

::: definition def:bool-dnf (Disjonktif normal biçim)
Bir formül, her $D_i$ literallerin bir tümel evetlemesi olmak üzere bir $D_1 \vee \dots \vee D_m$ tikel evetlemesiyse bu formülün **disjonktif normal biçim**de (disjunctive normal form), kısaca DNF'de olduğu söylenir.
:::

::: lean def:bool-dnf
:::

Örneğin $(p \vee \neg q) \wedge \neg r$ iki tümceli bir CNF'dir, $(p \wedge \neg q) \vee (\neg p \wedge q)$ ise bir DNF'dir. Tek bir literal her iki biçimdedir.

Bir doğruluk ataması, bir tümcenin en az bir literaline 1 değeri verdiğinde o tümceyi sağlar. Bir CNF'yi ise her tümceyi sağladığında sağlar. Bu yüzden bir tümcedeki literallerin sırası ve tekrarlar önemli değildir, bir CNF'nin tümceleri için de aynısı geçerlidir. Programlar bir tümceyi literaller kümesi, bir CNF'yi de tümceler kümesi olarak saklar. Bu bakışla boş tümcenin hiç literali yoktur ve hiçbir atama onu sağlamaz. Hiç tümcesi olmayan CNF'yi ise her atama sağlar.

## Her formülün iki normal biçimi de vardır

::: theorem thm:bool-normal-form (Normal biçimler)
Her $\varphi$ formülü, değişkenleri $\operatorname{var}(\varphi)$ içinde olan bir DNF'ye ve bir CNF'ye mantıksal olarak denktir.
:::

::: proof
$\operatorname{var}(\varphi) = \{p_1, \dots, p_n\}$ olsun. Bu değişkenler üzerinde bir $v$ ataması için $\mu_v = \ell_1 \wedge \dots \wedge \ell_n$ olsun. Burada $v(p_i) = 1$ ise $\ell_i = p_i$, $v(p_i) = 0$ ise $\ell_i = \neg p_i$ olur. Bir $w$ ataması, ancak ve ancak $p_1, \dots, p_n$ üzerinde $v$ ile aynı değerleri veriyorsa $\mu_v$'yi sağlar. $\delta$, $\overline{v}(\varphi) = 1$ olan $v$ atamaları üzerinden $\mu_v$'lerin tikel evetlemesi olsun. O zaman $w$, ancak ve ancak $\operatorname{var}(\varphi)$ üzerinde $\varphi$'yi sağlayan bir atamayla aynı değerleri veriyorsa $\delta$'yı sağlar. @prop:plf-coincidence gereğince bu, ancak ve ancak $w$, $\varphi$'yi sağlıyorsa olur. Demek ki $\delta$, $\varphi$'ye denk bir DNF'dir. Hiçbir $v$, $\varphi$'yi sağlamıyorsa $\delta = \bot$ olur. $\varphi$'nin değişkenlerini korumak için bunun yerine $p_1 \wedge \neg p_1$ kullanabiliriz.

CNF için ilk kısmı $\neg \varphi$'ye uygulayın: $\neg \varphi$'ye denk bir $\mu_1 \vee \dots \vee \mu_m$ DNF'si elde edilir. O zaman $\varphi$, $\neg(\mu_1 \vee \dots \vee \mu_m)$'ye denktir. De Morgan yasaları (@prop:de-morgan-logic) ve değiştirme (@prop:plf-replacement) gereğince bu, $\neg \mu_1 \wedge \dots \wedge \neg \mu_m$'ye de denktir. Yine De Morgan yasaları gereğince $\neg(\ell_1 \wedge \dots \wedge \ell_n)$, $\overline{\ell_1} \vee \dots \vee \overline{\ell_n}$ tümcesine denktir, çünkü $\neg \neg p$, $p$'ye denktir.
:::

::: lean thm:bool-normal-form
:::

İspat, DNF'yi F1'deki gibi tablodan okur: değeri 1 olan her satır için bir tümel evetleme (@fig:bool-dnf-from-table). CNF'nin ise değeri 0 olan her satır için bir tümcesi vardır ve bu tümce o satırı dışarıda bırakır.

::: figure fig:bool-dnf-from-table {fig=f2-bool-dnf-from-table width=0.8}
Üç değişkenli çoğunluk fonksiyonunun tablosu. Değişkenlerden en az ikisi 1 olduğunda değer 1'dir. Değeri 1 olan her satır bir literal tümel evetlemesi verir ve dört tümel evetlemenin tikel evetlemesi tablo için bir DNF'dir. Değeri 0 olan her satır bir CNF'nin bir tümcesini verir.
:::

## Yeniden yazarak normal biçimler

Bir tablonun $2^n$ satırı vardır, bu yüzden ilk ispat çok değişkenli bir formül için yavaştır. İkinci bir yöntem formülü adım adım değiştirir. Her adım bir alt formülü denk bir formülle değiştirir, bu yüzden @prop:plf-replacement gereğince sonuç $\varphi$'ye denktir.

::: algorithm alg:bool-cnf (Yeniden yazarak CNF)
1. her $\psi \leftrightarrow \chi$ yerine $(\neg \psi \vee \chi) \wedge (\psi \vee \neg \chi)$, her $\psi \to \chi$ yerine $\neg \psi \vee \chi$ yazın
2. $\neg(\psi \wedge \chi) \equiv \neg \psi \vee \neg \chi$, $\neg(\psi \vee \chi) \equiv \neg \psi \wedge \neg \chi$ ve $\neg \neg \psi \equiv \psi$ ile her $\neg$'yi, yalnızca değişkenlerin ve $\bot$'un önünde kalana kadar içeri taşıyın
3. $\neg \bot$ ve $\bot$ yerine sırasıyla boş CNF'yi ve boş tümceyi yazın
4. dağıtın: $\psi \vee (\chi_1 \wedge \chi_2)$ yerine $(\psi \vee \chi_1) \wedge (\psi \vee \chi_2)$, ayna durumda da aynısını yazın; hiçbir $\wedge$ bir $\vee$ içinde kalmayana kadar sürdürün
:::

examples/F2/sat programı dört adımı tek bir özyinelemeyle yapar. `cnf(f, pos, vs)` fonksiyonu, `pos` doğruysa $f$'nin bir CNF'sini, yanlışsa $\neg f$'nin bir CNF'sini döndürür. Böylece 2. adım aşağı inerken gerçekleşir. 4. adım `product` fonksiyonudur. İki CNF'nin tikel evetlemesini tek bir CNF'ye çevirir. Bu CNF'nin tümceleri, birincinin bir $C$ tümcesi ile ikincinin bir $D$ tümcesinin $C \cup D$ birleşimleridir.

```go file=examples/F2/sat/cnf.go region=cnf
switch f.Kind {
case formula.Var:
    return CNF{{vs.Lit(f.Name, !pos)}}
case formula.Bot:
    if pos {
        return CNF{{}} // the empty clause: value 0
    }
    return CNF{} // no clause: value 1
case formula.Not:
    return cnf(f.A, !pos, vs)
}
A := func(p bool) CNF { return cnf(f.A, p, vs) } // A(true) is a CNF of A, A(false) of ¬A
B := func(p bool) CNF { return cnf(f.B, p, vs) }
switch {
case f.Kind == formula.And && pos: // A ∧ B
    return append(A(true), B(true)...)
case f.Kind == formula.And: // ¬A ∨ ¬B
    return product(A(false), B(false))
case f.Kind == formula.Or && pos: // A ∨ B
    return product(A(true), B(true))
case f.Kind == formula.Or: // ¬A ∧ ¬B
    return append(A(false), B(false)...)
case f.Kind == formula.Imp && pos: // ¬A ∨ B
    return product(A(false), B(true))
case f.Kind == formula.Imp: // A ∧ ¬B
    return append(A(true), B(false)...)
case pos: // (¬A ∨ B) ∧ (A ∨ ¬B)
    return append(product(A(false), B(true)), product(A(true), B(false))...)
}
// ¬(A ↔ B) is (A ∨ B) ∧ (¬A ∨ ¬B)
return append(product(A(true), B(true)), product(A(false), B(false))...)
```

## Dağıtmanın maliyeti

4\. adım boyutu çarpabilir. $a$ tümceli bir CNF ile $b$ tümceli bir CNF'nin çarpımının $ab$ tümcesi vardır. Sonraki önerme, bazı formüllerde başka hiçbir yöntemin daha iyisini yapamadığını gösterir.

::: proposition prop:bool-cnf-blowup (CNF üstel olarak uzun olabilir)
$\varphi_n = (p_1 \wedge q_1) \vee \dots \vee (p_n \wedge q_n)$ olsun. Bu, $2n$ literalli bir DNF'dir. $\varphi_n$'ye denk her CNF'nin en az $2^n$ tümcesi vardır.
:::

::: proof
$\psi$, $\varphi_n$'ye denk bir CNF olsun. Her $i$ için $x_i \in \{p_i, q_i\}$ olmak üzere, her $x = (x_1, \dots, x_n)$ seçimi için $v_x$ ataması $x_1, \dots, x_n$'ye 0, diğer $n$ değişkene 1 değerini versin. O zaman $v_x$ her $p_i \wedge q_i$'yi yanlış yapar, dolayısıyla $\overline{v_x}(\psi) = 0$ olur ve $\psi$'nin bir $C_x$ tümcesinin $v_x$ altında değeri 0'dır.

$C_x$ tümcesinin her $i$ için $x_i$ literalini içerdiğini iddia ediyoruz. İçermiyorsa $w$, $v_x$'te $x_i$'nin değeri 1'e çevrilerek elde edilen atama olsun. O zaman $w$, $p_i \wedge q_i$'yi doğru yapar, bu yüzden $w$ hem $\psi$'yi hem de $C_x$'i sağlar. Ama $w$ ile $v_x$ yalnızca $x_i$'de farklıdır ve $C_x$ ne $x_i$'yi (varsayıma göre) ne de $\neg x_i$'yi içerir ($v_x$ altında değeri 1 olurdu). Bu yüzden $C_x$'in $w$ altında da değeri aynı 0'dır ve bu bir çelişkidir. Ayrıca $C_x$, $v_x(y) = 1$ olan hiçbir $y$ literalini içermez, çünkü $C_x$ $v_x$ altında yanlıştır. Demek ki $C_x$'te pozitif literal olarak bulunan değişkenler tam olarak $x_1, \dots, x_n$'dir. Farklı $x$ seçimleri farklı $C_x$ tümceleri verir ve $2^n$ seçim vardır.
:::

`product` yöntemi $\varphi_n$ için tam olarak $2^n$ tümce verir, bu yüzden sınır keskindir. @fig:bool-cnf-blowup içindeki resim iki boyutu karşılaştırır. CNF, @sec:bool-sat ve @sec:bool-dpll kısmındaki sağlanabilirlik algoritmalarının gerektirdiği biçimdir. @sec:bool-sat ise denklikten daha azını istersek patlamadan nasıl kaçınılacağını gösterir.

::: figure fig:bool-cnf-blowup {fig=f2-bool-cnf-blowup width=0.5}
$\varphi_n = (p_1 \wedge q_1) \vee \dots \vee (p_n \wedge q_n)$ formülünün boyutu ile en kısa CNF'sinin tümce sayısı, $n$ 1'den 10'a kadar, logaritmik ölçekte. Formülün $2n$ literali, CNF'nin $2^n$ tümcesi vardır.
:::

::: check chk:bool-normal-forms
1. Şunlardan hangileri CNF'de, hangileri DNF'dedir: $p \wedge \neg q$, $(p \vee q) \wedge \neg r$, $\neg(p \vee q)$, $(p \wedge q) \vee r$?
2. $p \leftrightarrow q$ için bir DNF'yi ve bir CNF'yi tablosundan okuyun.
3. 3 tümceli bir CNF ile 4 tümceli bir CNF'nin tikel evetlemesi için `product` fonksiyonu kaç tümce verir?
:::
