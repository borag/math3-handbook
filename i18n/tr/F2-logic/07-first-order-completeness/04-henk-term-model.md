---
title: Terim modeli
source: content/F2-logic/07-first-order-completeness/04-henk-term-model.md
source_hash: "d64f1f68"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üçüncü adım, teoriden bir yapı kurar. Bir yapı için elemanlar gerekir, bir teori ise yalnızca semboller verir. Henkin'in fikri, elemanlar olarak kapalı terimlerin kendisini kullanmaktır. Teori iki kapalı terimin eşit olduğunu ispatlıyorsa bu iki terim aynı elemanı vermelidir; bu yüzden evren, kapalı terimlerin sınıflarından oluşan bir kümedir.

## Kapalı terimlerin ispatlanabilir eşitliği

Bu kısımda $T$, en az bir sabit sembolü olan bir $\mathcal{L}'$ dilinde bir teoridir. Böylece kapalı terimler vardır. $\mathcal{L}'$ dilinin kapalı terimlerinin kümesine $C$ deyin. Bir $t$ kapalı terimi ve bir $\mathfrak{A}$ yapısı için $t^{\mathfrak{A}}[s]$ değeri $s$ atamasına bağlı değildir, çünkü $t$ değişken içermez. Bu değeri $t^{\mathfrak{A}}$ ile yazarız.

::: definition def:henk-closed-term (Kapalı terimlerin ispatlanabilir eşitliği)
$\mathcal{L}'$ dilinin $t$ ve $u$ kapalı terimleri için, $T \vdash t = u$ ise $t \sim_T u$ olsun.
:::

::: lean def:henk-closed-term
:::

::: proposition prop:henk-congruence (İspatlanabilir eşitlik bir kongrüanstır)
1. $\sim_T$ bağıntısı $C$ üzerinde bir denklik bağıntısıdır (@def:equivalence-relation).
2. $f$ bir $n$-li fonksiyon sembolü olsun ve $i = 1, \dots, n$ için $t_i \sim_T u_i$ olsun. O zaman $f(t_1, \dots, t_n) \sim_T f(u_1, \dots, u_n)$.
3. $R$ bir $n$-li bağıntı sembolü olsun ve $i = 1, \dots, n$ için $t_i \sim_T u_i$ olsun. O zaman $T \vdash R(t_1, \dots, t_n)$ ancak ve ancak $T \vdash R(u_1, \dots, u_n)$ ise doğrudur.
:::

::: proof
1. Yansıma özelliği, ${=}\mathrm{I}$ kuralıdır. Simetri ve geçişkenlik @prop:fnd-equality-derived önermesinin maddeleridir: $T$'den $t = u$ ve $u = v$ türetimlerinden, $T$'den $u = t$ ve $t = v$ türetimlerini elde ederiz.
2. ve 3. Bunlar, $T$'den $t_i = u_i$ için elde edilen $n$ türetime uygulanan, @prop:fnd-equality-derived önermesinin kongrüans maddeleridir. Madde 3'te öbür yön için simetri kullanılır.
:::

::: lean prop:henk-congruence
:::

Madde 2 ve 3'ü sağlayan bir bağıntıya *kongrüans* denir: fonksiyon ve bağıntı sembollerine saygı gösterir. Bu maddeler, sonraki tanımı sınıflar için seçtiğimiz adlardan bağımsız kılar.

::: definition def:henk-term-model (Terim modeli)
Aşağıdaki parçalardan oluşan $\mathfrak{A}_T$ yapısına $T$'nin **terim modeli** (term model) denir. $t$'nin $\sim_T$ altındaki sınıfını $[t]$ ile yazın.

1. Evren, $C / {\sim_T}$ bölüm kümesidir (@def:quotient-set).
2. Bir $c$ sabit sembolü için $c^{\mathfrak{A}_T} = [c]$.
3. Bir $n$-li $f$ fonksiyon sembolü için $f^{\mathfrak{A}_T}([t_1], \dots, [t_n]) = [f(t_1, \dots, t_n)]$.
4. Bir $n$-li $R$ bağıntı sembolü için $([t_1], \dots, [t_n]) \in R^{\mathfrak{A}_T}$ ancak ve ancak $T \vdash R(t_1, \dots, t_n)$ ise.
:::

::: lean def:henk-term-model
:::

::: proposition prop:henk-well-defined (Terim modeli iyi tanımlıdır)
1. @def:henk-term-model tanımının 3. ve 4. maddeleri, $[t_i]$ sınıflarında seçtiğimiz $t_i$ terimlerine bağlı değildir.
2. Her $t$ kapalı terimi için $t^{\mathfrak{A}_T} = [t]$.
3. $t$ ve $u$ kapalı terimleri için $\mathfrak{A}_T \models t = u$ ancak ve ancak $T \vdash t = u$ ise. Bir $n$-li $R$ bağıntı sembolü ve $t_1, \dots, t_n$ kapalı terimleri için $\mathfrak{A}_T \models R(t_1, \dots, t_n)$ ancak ve ancak $T \vdash R(t_1, \dots, t_n)$ ise.
:::

::: proof
1. Her $i$ için $[t_i] = [u_i]$ olsun, yani $t_i \sim_T u_i$. @prop:henk-congruence önermesinin 2. maddesi $[f(t_1, \dots, t_n)] = [f(u_1, \dots, u_n)]$ verir, 3. maddesi ise tanımın 4. maddesindeki koşulun değişmediğini gösterir.
2. $t$ üzerinde tümevarımla. Bir sabit sembolü için tanım gereğince $c^{\mathfrak{A}_T} = [c]$ olur. $t = f(t_1, \dots, t_n)$ için değer, tümevarım hipotezi ve tanımın 3. maddesi gereğince $f^{\mathfrak{A}_T}(t_1^{\mathfrak{A}_T}, \dots, t_n^{\mathfrak{A}_T}) = f^{\mathfrak{A}_T}([t_1], \dots, [t_n]) = [f(t_1, \dots, t_n)]$ olur.
3. Madde 2 gereğince $\mathfrak{A}_T \models t = u$ ancak ve ancak $[t] = [u]$, yani $T \vdash t = u$ ise doğrudur. Yine madde 2 gereğince $\mathfrak{A}_T \models R(t_1, \dots, t_n)$ ancak ve ancak $([t_1], \dots, [t_n]) \in R^{\mathfrak{A}_T}$ ise doğrudur ve bu, $T \vdash R(t_1, \dots, t_n)$ koşuludur.
:::

::: lean prop:henk-well-defined
:::

Demek ki terim modeli bir atomik cümleyi ancak ve ancak $T$ onu türetiyorsa doğru yapar. Başka cümleler için bu genel olarak bozulur. $T = \{P(c) \vee Q(c)\}$ teorisi ne $P(c)$ ne de $Q(c)$ türetir, bu yüzden ikisi de $\mathfrak{A}_T$ içinde yanlıştır ve $\mathfrak{A}_T$, $T$'nin modeli değildir. Sonraki kısmın doğruluk lemması, maksimal tutarlı bir Henkin teorisinin terim modelinde böyle bir kusur olmadığını gösterir. Bir terim modelinin her elemanı bir kapalı terimin değeridir. @exr:henk-numerals alıştırmasında, $\{0, S\}$ dilindeki boş teorinin terim modeli $\mathbb{N}$'nin bir kopyasıdır.

## Bir örnek

::: example ex:henk-term-model (Devirli bir terim modeli)
$\mathcal{L}' = \{c, f\}$ olsun; $c$ bir sabit sembolü, $f$ bir tekli fonksiyon sembolüdür. İçinde $n$ tane $f$ bulunan terimi $f^n(c)$ ile yazın. $T = \{f^4(c) = f(c)\}$ olsun. @prop:henk-congruence önermesinin 2. maddesi gereğince iki tarafa $n$ kez $f$ uygulamak her $n$ için $T \vdash f^{n + 4}(c) = f^{n + 1}(c)$ verir. Geçişkenlikle, $m, m' \geq 1$ ve $m - m'$ sayısı $3$'e bölünüyorsa $f^m(c) \sim_T f^{m'}(c)$ olur. Böylece $\mathfrak{A}_T$ en çok dört elemana sahiptir: $[c]$, $[f(c)]$, $[f^2(c)]$ ve $[f^3(c)]$.

Bu dört sınıf birbirinden farklıdır. $\mathfrak{B}$'nin evreni $\{0, 1, 2, 3\}$ olsun; $c^{\mathfrak{B}} = 0$ ve $f^{\mathfrak{B}}$, $0 \mapsto 1$, $1 \mapsto 2$, $2 \mapsto 3$ ve $3 \mapsto 1$ ile verilsin. O zaman $(f^4(c))^{\mathfrak{B}} = 1 = (f(c))^{\mathfrak{B}}$, yani $\mathfrak{B}$, $T$'nin bir modelidir. $c$, $f(c)$, $f^2(c)$ ve $f^3(c)$ terimleri $\mathfrak{B}$ içinde $0$, $1$, $2$ ve $3$ olmak üzere dört farklı değer alır. $i \neq j$ ve $i, j \leq 3$ olan bazı $i, j$ için $T \vdash f^i(c) = f^j(c)$ olsaydı, sağlamlık $\mathfrak{B} \models f^i(c) = f^j(c)$ verirdi ve bu yanlıştır. Demek ki $\mathfrak{A}_T$ dört elemanlıdır: $f^{\mathfrak{A}_T}$, $[c]$'yi uzunluğu $3$ olan bir devreye gönderir ve $\mathfrak{A}_T$, $\mathfrak{B}$'ye izomorftur. @prop:henk-well-defined önermesinin 3. maddesi gereğince $\mathfrak{A}_T$, $T$'nin bir modelidir. @fig:henk-quotient içindeki resim sınıfları gösterir.
:::

::: figure fig:henk-quotient {fig=f2-henk-quotient width=0.9}
$\{f^4(c) = f(c)\}$ teorisinin terim modeli. Solda: bir doğru üzerindeki $c, f(c), f^2(c), \dots$ kapalı terimleri; her biri sonrakine $f$ ile bağlanır. Denklem $f^4(c)$'yi $f(c)$'ye, kongrüans da her $f^{n + 4}(c)$'yi $f^{n + 1}(c)$'ye bağlar. Sağda: $f^{\mathfrak{A}_T}$ oklarla gösterilmiş dört sınıf. $[c]$ sınıfı, uzunluğu $3$ olan bir devreye götürür.
:::

Örnekte iki terimin ispatlanabilir biçimde eşit olmadığını göstermek için sağlamlığı kullandık. Sonlu bir kapalı denklemler kümesi için bunu bir program yapabilir ve şimdi onu veriyoruz.

## Kongrüans kapanışı

$E$, sonlu bir dilde sonlu bir kapalı denklemler kümesi olsun. $E$ hangi kapalı denklemleri türetir? Bir $d$ sayısı seçin ve $S$, derinliği en çok $d$ olan kapalı terimlerin kümesi olsun. Burada bir sabit sembolün derinliği $0$'dır ve $f(t_1, \dots, t_n)$ teriminin derinliği, $t_i$ terimlerinin en büyük derinliğinden bir fazladır. $S$ kümesi sonludur ve her teriminin her alt terimini içerir. $d$'yi $E$ içindeki her terimin derinliğinden az olmayacak biçimde alırız; böylece bu terimler $S$ içinde olur. Algoritma, $S$ üzerinde $\sim_E$ sınıflarını hesaplar: $S$'nin iki terimi, ancak ve ancak $E$ onların eşitliğini türetiyorsa aynı sınıfa girer.

::: algorithm alg:henk-congruence-closure (Kongrüans kapanışı)
Girdi: sonlu bir $E$ kapalı denklemler kümesi ve derinliği en çok $d$ olan kapalı terimlerin $S$ kümesi; $E$ içindeki her terim $S$ içindedir. Çıktı: $S$'nin bir bölüntüsü.

1. $S$'nin her terimini kendi sınıfında başlatın
2. $E$'nin her $t = u$ denklemi için: $t$ ve $u$ sınıflarını birleştirin
3. tekrarlayın: $S$ içinde, her $i$ için $t_i$ ve $u_i$ aynı sınıfta olan her $f(t_1, \dots, t_n)$ ve $f(u_1, \dots, u_n)$ terim çifti için sınıflarını birleştirin. Bir tur hiçbir şeyi birleştirmediğinde durun
4. sınıfları döndürün
:::

Sınıflar bir birleştir-bul (union-find) yapısında tutulur. Her sınıf, $S$ içindeki yerlerine göre numaralanmış terimlerden oluşan bir ağaçtır ve ağacın kökü sınıfa ad verir. `Find`, ebeveynleri izleyerek köke gider, sonra yoldaki her terimi köke bağlar; böylece sonraki çağrılar kısa olur. `Union` iki ağacı birleştirir:

```go file=examples/F2/termmodel/termmodel.go region=uf
// A UF is a union-find structure on the numbers 0 to n-1. Each class is a tree, parent[i] is the parent of i, and
// the root of the tree is the representative of the class.
type UF struct{ parent []int }

func NewUF(n int) *UF {
    u := &UF{parent: make([]int, n)}
    for i := range u.parent {
        u.parent[i] = i
    }
    return u
}

// Find returns the representative of the class of i, and then points each number on the path from i at it.
func (u *UF) Find(i int) int {
    r := i
    for u.parent[r] != r {
        r = u.parent[r]
    }
    for u.parent[i] != r {
        u.parent[i], i = r, u.parent[i]
    }
    return r
}

// Union merges the classes of i and j, with the smaller representative as the new one, and reports whether the
// classes were different.
func (u *UF) Union(i, j int) bool {
    a, b := u.Find(i), u.Find(j)
    if a == b {
        return false
    }
    u.parent[max(a, b)] = min(a, b)
    return true
}
```

Adım 3 bütün terim çiftlerini karşılaştırmaz. Her $f(t_1, \dots, t_n)$ terimi için bir imza oluşturur: $f$ sembolü ve $t_i$ sınıflarının kökleri. Aynı imzaya sahip iki terim birleştirilmelidir ve bir tablo her imzaya sahip ilk terimi bulur:

```go file=examples/F2/termmodel/termmodel.go region=closure
for _, e := range eqs {
    uf.Union(index[e[0].String()], index[e[1].String()])
}
for changed := true; changed; {
    changed = false
    // sig maps a function symbol with the classes of the arguments to the first term with them
    sig := make(map[string]int)
    for i, t := range terms {
        if len(t.Args) == 0 {
            continue
        }
        key := t.Fun
        for _, a := range t.Args {
            key += " " + strconv.Itoa(uf.Find(index[a.String()]))
        }
        if j, ok := sig[key]; !ok {
            sig[key] = i
        } else if uf.Union(i, j) {
            changed = true
        }
    }
}
```

Her birleştirme sınıf sayısını bir azaltır, bu yüzden $|S|$'den az birleştirme vardır ve döngü en çok $|S|$ turdan sonra durur. Son turda hiçbir birleştirme olmaz, yani kökler o tur boyunca değişmez. O zaman aynı imzaya sahip herhangi iki terim aynı sınıftadır.

::: proposition prop:henk-closure-correct (Kongrüans kapanışı doğrudur)
$S$'nin $t$ ve $u$ terimleri için @alg:henk-congruence-closure algoritması, $t$ ve $u$'yu ancak ve ancak $E \vdash t = u$ ise aynı sınıfa koyar.
:::

::: proof
Çıktı $t$ ve $u$'yu aynı sınıfa koyuyorsa $t \approx u$ yazın.

$t \approx u$ ise $E \vdash t = u$ olur. Adım 2'deki her birleştirme, $E \vdash t = u$ olan iki terimi birleştirir. Adım 3'teki her birleştirme, argümanları aynı sınıfta olan iki terimi birleştirir. Bu argümanlar ispatlanabilir biçimde eşitse, @prop:henk-congruence önermesinin 2. maddesi gereğince iki terim de ispatlanabilir biçimde eşittir. Bir sınıfın iki terimi bir birleştirmeler zinciriyle bağlanır ve geçişkenlik, birleştirme sayısı üzerinde tümevarımla iddiayı verir.

$E \vdash t = u$ ise $t \approx u$ olur. $E$'nin bir $\mathfrak{B}$ modelini kurarız; bu modelde $t$ ve $u$ terimleri, $\approx$ sınıfları olan $[t]$ ve $[u]$ değerlerini alır. Evreni, $\approx$ sınıflarının kümesi ve bir de $\star$ elemanıdır. $c^{\mathfrak{B}} = [c]$ olsun. $S$ içindeki bir $f(t_1, \dots, t_n)$ terimi her $i$ için $[t_i] = x_i$ sağlıyorsa $f^{\mathfrak{B}}(x_1, \dots, x_n) = [f(t_1, \dots, t_n)]$, aksi hâlde $\star$ olsun. Bu, seçilen terime bağlı değildir, çünkü adım 3'ün son turu böyle bütün terimleri aynı sınıfa koymuştur. Her bağıntı boş olsun. $v$'nin alt terimleri $S$ içinde olduğundan, $S$'nin her $v$ terimi için $v^{\mathfrak{B}} = [v]$ olur; bu $v$ üzerinde tümevarımla gösterilir. $E$'nin her $t' = u'$ denklemi için adım 2 gereğince $t' \approx u'$ olur, yani $\mathfrak{B} \models E$. $E \vdash t = u$ ise sağlamlık gereğince $\mathfrak{B} \models t = u$ olur, dolayısıyla $[t] = [u]$.
:::

Demek ki çıktının sınıfları, $\sim_E$ sınıflarının $S$'ye kısıtlamasıdır ve derinliği en çok $d$ olan terimlerin adlandırdığı $\mathfrak{A}_E$ terim modeli parçasını verirler. $\mathfrak{B}$ yapısı, $E$'nin türetmediği her denklemi çürüten bir $E$ modelidir. Paketin `Structure` fonksiyonu onu kurar ve testler onun $E$'nin bir modeli olduğunu kontrol eder. $E = \{f^n(c) = c\}$ ve $d = 3n$ için testler, $i$ sayısının $n$ modülündeki değerine göre $f^i(c)$ terimlerinin $n$ sınıfını doğrular. $E = \{f^2(c) = c, f^3(c) = c\}$ için tek sınıf bulurlar, çünkü $f(c) = f^3(c) = f(f^2(c))$ ve $f^2(c) = c$ eşitlikleri $f(c) = c$ verir.

::: check chk:henk-term-model
1. @ex:henk-term-model örneğinde $f^{10}(c)$ hangi sınıfta yer alır?
2. $f$ tekli olmak üzere $\{c, d, f\}$ dilinde $T = \{c = d\}$ olsun. $\mathfrak{A}_T$ kaç elemana sahiptir? Sınıfları yazın.
3. @prop:henk-closure-correct önermesinin ispatında $\star$ elemanına neden ihtiyacımız var? $v \in S$ ve $f(v) \notin S$ olan bir $f(v)$ terimi bulun.
:::
