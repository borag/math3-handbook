---
title: Kripke modelleri
source: content/F7-type-theory/03-curry-howard/06-cuho-kripke.md
source_hash: "fe00a5d8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Terim araması, $\vee$ içermeyen bir formülün ispatı olmadığını gösterir. Bütün formüller için işe yarayan ikinci bir yöntem vardır. Bu yöntem, sezgici mantıkta doğruluk tablolarının rolünü oynar: sezgici ispatı olmayan bir formül, yeni türden sonlu bir modelle çürütülür. Bu kısımda modelleri tanımlıyoruz, sezgici önerme mantığı için sağlam ve tam olduklarını ispatlıyoruz ve bir karşı model bulan bir program veriyoruz.

## Dünyalar ve zorlama

Bir dünyayı, araştırmanın bir aşamasındaki bir bilgi durumu olarak düşünün. Her aşamada bazı atomik olgular kesinleşmiştir ve araştırma daha çok şeyin bilindiği sonraki aşamalara sürebilir. Kesinleşmiş bir olgu kesinleşmiş kalır. Şimdi kesinleşmemiş bir olgu ise daha sonra kesinleşebilir ve farklı araştırma kolları farklı olguları kesinleştirebilir.

::: definition def:cuho-kripke (Kripke modeli)
Boş olmayan bir $W$ dünyalar kümesinden, bu küme üzerinde bir $\leq$ kısmi sıralamasından ve her $w$ dünyasına bir $V(w)$ değişkenler kümesi veren bir $V$ fonksiyonundan oluşan ve $w \leq v$ ise $V(w) \subseteq V(v)$ koşulunu sağlayan $K = (W, \leq, V)$ üçlüsüne **Kripke modeli** (Kripke model) denir. $W$ sonluysa model sonludur. $w \leq v$ ise $v$'nin $w$'nin üstünde olduğunu söyleriz.
:::

::: lean def:cuho-kripke
:::

::: definition def:cuho-forcing (Zorlama)
Bir Kripke modelinde “$w$, $A$'yı zorlar” diye okunan $w \Vdash A$ bağıntısı, $A$ üzerinde tümevarımla tanımlanır:

1. $p \in V(w)$ ise $w \Vdash p$ olur ve $w \Vdash \bot$ hiçbir zaman sağlanmaz;
2. $w \Vdash A$ ve $w \Vdash B$ ise $w \Vdash A \wedge B$;
3. $w \Vdash A$ ya da $w \Vdash B$ ise $w \Vdash A \vee B$;
4. $v \geq w$ olan ve $A$'yı zorlayan her $v$ için $v \Vdash B$ de sağlanıyorsa $w \Vdash A \to B$.

$w$, $A$'yı zorlamıyorsa $w \nVdash A$ yazarız. $w$, $\Gamma$'nın her formülünü zorluyorsa $w \Vdash \Gamma$ yazarız.
:::

::: lean def:cuho-forcing
:::

Yalnızca 4. madde başka dünyalara bakar. Bu madde, koşullu önerme için BHK maddesini bilgi diliyle okur: $A$'nın kesinleştiği her sonraki aşamada $B$ de kesinleşmişse $A \to B$, $w$'de kesinleşmiştir. Bir değilleme için, $w$'nin üstündeki hiçbir dünya $A$'yı zorlamıyorsa $w \Vdash \neg A$ olur: $\neg A$, $A$ hiçbir zaman kesinleşemiyorsa kesinleşmiştir. Tek dünyalı bir model, F2'deki bir değerlemedir ve onda zorlama doğruluktur.

::: lemma lem:cuho-persistence (Kalıcılık)
$w \Vdash A$ ve $w \leq v$ ise $v \Vdash A$ olur.
:::

::: proof
$A$ üzerinde tümevarımla. Bir değişken için bu, $V$ üzerindeki koşuldur ve $\bot$ için gösterilecek bir şey yoktur. $\wedge$ ve $\vee$ durumları tümevarım hipotezinden çıkar. $w \Vdash A \to B$ ve $w \leq v$ ise, geçişkenlik gereğince her $u \geq v$ için $u \geq w$ de sağlanır. Bu yüzden $A$'yı zorlayan her $u \geq v$, $B$'yi de zorlar.
:::

::: lean lem:cuho-persistence
:::

## Üçüncü hâlin olmazlığını çürüten bir model

$w_0 \leq w_1$ olan iki dünya alın; $V(w_0) = \emptyset$ ve $V(w_1) = \{p\}$ olsun. $w_0$'da $p$ olgusu henüz kesinleşmemiştir ama kesinleşecektir. O hâlde $w_0 \nVdash p$ olur. $w_1 \Vdash p$ olduğundan $w_0 \nVdash \neg p$ olur. Dolayısıyla $w_0 \nVdash p \vee \neg p$. Aynı modelde hiçbir dünya $\neg p$'yi zorlamaz, yani $w_0 \Vdash \neg\neg p$ olur. $w_0 \nVdash p$ olduğundan $w_0 \nVdash \neg\neg p \to p$ olur. Peirce yasası için: $w_1 \Vdash p$ ve $w_1 \nVdash q$ olduğundan $w_0 \nVdash p \to q$ olur ve $w_1 \Vdash p$ olduğundan iki dünya da $(p \to q) \to p$'yi zorlar. Ama $w_0$, $p$'yi zorlamaz. @fig:cuho-kripke bu modeli iki başka modelle birlikte çiziyor.

::: figure fig:cuho-kripke {fig=f7-cuho-kripke width=1.0}
Sıralamanın yukarı doğru çizildiği üç Kripke modeli. Her dünya kendi değişkenlerini gösterir ve her modelin altındaki formüller kökte zorlanmaz. Solda: $p$'nin $w_1$'de olduğu $w_0 \leq w_1$ modeli; $p \vee \neg p$, $\neg\neg p \to p$ ve Peirce yasasını çürütür. Ortada: üstünde iki dünya olan bir $w_0$ kökü; $p$ dünyalardan birinde, öbüründe hiçbir şey yoktur. Bu model $\neg p \vee \neg\neg p$'yi çürütür. Kök, sol dünya yüzünden $\neg p$'yi, sağ dünya yüzünden $\neg\neg p$'yi zorlamaz. Sağda: üstünde bir dünyada $p$ ve $q$, öbüründe $p$ ve $r$ bulunan bir kök; $(p \to q \vee r) \to (p \to q) \vee (p \to r)$'yi çürütür.
:::

## Sağlamlık

::: proposition prop:cuho-kripke-sound (Sağlamlık)
$\Gamma \vdash_{\mathrm{i}} A$ ise her Kripke modelinde, $w \Vdash \Gamma$ olan her $w$ dünyası $A$'yı zorlar. Özel olarak, bir modelin bir dünyası $A$'yı zorlamıyorsa $\nvdash_{\mathrm{i}} A$ olur.
:::

::: proof
$A$'nın, açık varsayımları $\Gamma$ içinde olan bir sezgici türetimi üzerinde tümevarımla, bütün $\Gamma$ ve $w$ için aynı anda. Bir varsayım $\Gamma$ içindedir, bu yüzden $w$ onu zorlar. $\wedge$ kuralları ve ${\vee}\mathrm{I}$, 2. ve 3. maddelerden çıkar. ${\to}\mathrm{E}$ için, 4. maddede $v = w$ alınırsa $w \Vdash B \to A$ ve $w \Vdash B$ koşulları $w \Vdash A$'yı verir. ${\to}\mathrm{I}$ için, sonuç $A = B \to C$ iken $C$'nin türetiminin açık varsayımları $\Gamma \cup \{B\}$ içindedir. $v \geq w$ ve $v \Vdash B$ olsun. Kalıcılık gereğince $v \Vdash \Gamma$ olur. Böylece $v$'deki tümevarım hipotezi $v \Vdash C$'yi verir, dolayısıyla $w \Vdash B \to C$ olur. ${\vee}\mathrm{E}$ için, $w \Vdash B \vee C$ koşulundan $w \Vdash B$ ya da $w \Vdash C$ çıkar. Karşılık gelen dalın türetimi için, $\Gamma \cup \{B\}$ ya da $\Gamma \cup \{C\}$ ile, tümevarım hipotezi $w \Vdash A$'yı verir. ${\bot}\mathrm{E}$ için öncül $w \Vdash \bot$ verirdi ve bu hiçbir zaman sağlanmaz, yani bu durum ortaya çıkmaz.
:::

::: lean prop:cuho-kripke-sound
:::

RAA kuralı Kripke modelleri için sağlam değildir: yukarıdaki model $w_0$'da $\neg\neg p$'yi zorlar ama $p$'yi zorlamaz. Yani ispat, olması gerektiği gibi, RAA'da bozulur.

## Karşı model araması

Program bütün küçük modelleri dener. Sıralamaları kökü $w_0$ olan ağaçlar olarak alır. @exr:cuho-unravel gereğince bu yeterlidir. $V$'yi, her değişken için yukarı doğru kapalı bir dünyalar kümesiyle verilmiş olarak alır.

::: algorithm alg:cuho-kripke (Karşı model araması) {lean="none: the algorithm lists all tree models with at most m worlds, and this enumeration is long to write in Lean"}
Girdi: bir $A$ formülü ve bir $m$ sayısı. Çıktı: sıralaması en çok $m$ dünyalı bir ağaç olan ve kökü $A$'yı zorlamayan, mümkün olan en az dünyalı bir Kripke modeli ya da böyle bir model olmadığı yanıtı.

1. $n = 1, 2, \dots, m$ için:
2. $w_0, \dots, w_{n-1}$ dünyaları üzerindeki her ağaç için; ağaç, $i \geq 1$ olan her $w_i$ için $j < i$ olan bir $w_j$ ebeveyniyle verilir:
3. $A$'nın her değişkeni için yukarı doğru kapalı bir dünyalar kümesinin her seçimi için, $V(w)$'yi kümesi $w$'yi içeren değişkenlerin kümesi olarak alın. $w_0 \nVdash A$ ise modeli döndürün.
4. Böyle bir model olmadığı yanıtını döndürün.
:::

```go file=examples/F7/cuho/kripke.go region=cuho-forces
// Forces reports whether the world w forces a: a variable by Val, never ⊥, A ∧ B and A ∨ B part by part at w, and
// A → B when every world v ≥ w that forces A forces B.
func (k *Model) Forces(w int, a *Prop) bool {
    switch a.Kind {
    case Atom:
        return k.Val[w][a.Name]
    case Bot:
        return false
    case And:
        return k.Forces(w, a.A) && k.Forces(w, a.B)
    case Or:
        return k.Forces(w, a.A) || k.Forces(w, a.B)
    }
    for v := w; v < k.N; v++ {
        if k.Le[w][v] && k.Forces(v, a.A) && !k.Forces(v, a.B) {
            return false
        }
    }
    return true
}
```

```go file=examples/F7/cuho/kripke.go region=cuho-kripke
// Countermodel searches the Kripke models whose order is a tree with at most max worlds, fewest worlds first, for
// one whose root does not force a. It gives nil if there is none of that size.
func Countermodel(a *Prop, max int) *Model {
    atoms := Atoms(a)
    for n := 1; n <= max; n++ {
        parent := make([]int, n)
        var found *Model
        var trees func(w int) bool
        trees = func(w int) bool {
            if w == n {
                k := &Model{N: n, Le: tree(parent)}
                found = valuations(k, atoms, a)
                return found != nil
            }
            for p := 0; p < w; p++ {
                parent[w] = p
                if trees(w + 1) {
                    return true
                }
            }
            return false
        }
        if trees(1) {
            return found
        }
    }
    return nil
}

// valuations tries each choice of an up-closed set of worlds for each variable.
func valuations(k *Model, atoms []string, a *Prop) *Model {
    var ups []int
    for s := 0; s < 1<<k.N; s++ {
        up := true
        for w := 0; w < k.N && up; w++ {
            for v := 0; v < k.N; v++ {
                if s>>w&1 == 1 && k.Le[w][v] && s>>v&1 == 0 {
                    up = false
                }
            }
        }
        if up {
            ups = append(ups, s)
        }
    }
    choice := make([]int, len(atoms))
    var try func(i int) bool
    try = func(i int) bool {
        if i == len(atoms) {
            k.Val = make([]map[string]bool, k.N)
            for w := 0; w < k.N; w++ {
                k.Val[w] = map[string]bool{}
                for j, x := range atoms {
                    if choice[j]>>w&1 == 1 {
                        k.Val[w][x] = true
                    }
                }
            }
            return !k.Forces(0, a)
        }
        for _, s := range ups {
            choice[i] = s
            if try(i + 1) {
                return true
            }
        }
        return false
    }
    if try(0) {
        return k
    }
    return nil
}
```

Model her dünyayı, hemen altındaki dünyalarla ve değişkenleriyle birlikte yazdırır. `ExampleCountermodel`, Peirce yasası, $\neg p \vee \neg\neg p$ ve $(p \to q \vee r) \to (p \to q) \vee (p \to r)$ için @fig:cuho-kripke içindeki üç modeli verir:

```text
w0 {}; w1 > w0 {p}
w0 {}; w1 > w0 {p}; w2 > w0 {}
w0 {}; w1 > w0 {p q}; w2 > w0 {p r}
```

## Tamlık

::: theorem thm:cuho-kripke-complete (Sonlu Kripke modelleri için tamlık)
$\nvdash_{\mathrm{i}} A$ ise bir sonlu Kripke modelinin $A$'yı zorlamayan bir dünyası vardır. Model, en çok $2^{s}$ dünyalı alınabilir; burada $s$, $\operatorname{Sub}(A)$ içindeki formüllerin sayısıdır.
:::

::: lean thm:cuho-kripke-complete
:::

İspat, $S = \operatorname{Sub}(A)$ formüllerinden tek bir model kurar. Sezgici türetimler için zayıflatma ve kesme kullanır: $\Gamma \vdash_{\mathrm{i}} B$ ve $\Gamma \subseteq \Delta$ ise $\Delta \vdash_{\mathrm{i}} B$; ve $\Gamma \vdash_{\mathrm{i}} B$ ile $\Gamma \cup \{B\} \vdash_{\mathrm{i}} C$ ise $\Gamma \vdash_{\mathrm{i}} C$. F2'deki @prop:pnd-weakening ve @prop:pnd-cut ispatları RAA kullanmaz, bu yüzden $\vdash_{\mathrm{i}}$ için de geçerlidir.

Kapalı ($B \in S$ ve $w \vdash_{\mathrm{i}} B$ ise $B \in w$), tutarlı ($w \nvdash_{\mathrm{i}} \bot$) ve asal ($B \vee C \in w$ ise $B \in w$ ya da $C \in w$) olan bir $w \subseteq S$ kümesine $S$'nin bir *asal teorisi* diyelim. $A$'nın *kanonik modeli*nin dünyaları $S$'nin asal teorileridir, sıralaması kapsama bağıntısıdır ve $V(w)$, $w$'nin değişkenleridir.

::: lemma lem:cuho-prime (Asal genişleme)
$\Delta \subseteq S$ ve $C \in S$ olsun, $\Delta \nvdash_{\mathrm{i}} C$ olsun. O zaman $\Delta \subseteq w$ ve $w \nvdash_{\mathrm{i}} C$ olan, $S$'nin bir asal teorisi $w$ vardır.
:::

::: proof
$\Delta \subseteq v \subseteq S$ ve $v \nvdash_{\mathrm{i}} C$ olan kümeler arasından, ki $\Delta$ bunlardan biridir, en büyük olanlardan birini, $w$'yi, alın. $S$ sonlu olduğundan böyle bir küme vardır. $w$ kapalıdır: $B \in S$ için $w \vdash_{\mathrm{i}} B$ ve $B \notin w$ ise, $w$ en büyük olduğundan $w \cup \{B\} \vdash_{\mathrm{i}} C$ olur ve kesme $w \vdash_{\mathrm{i}} C$'yi verir. Bu yanlıştır. $w$ tutarlıdır: $w \vdash_{\mathrm{i}} \bot$ ise ${\bot}\mathrm{E}$ ile $w \vdash_{\mathrm{i}} C$ olurdu. $w$ asaldır: $B \vee B' \in w$ iken $B \notin w$ ve $B' \notin w$ ise, $w$ en büyük olduğundan $w \cup \{B\} \vdash_{\mathrm{i}} C$ ve $w \cup \{B'\} \vdash_{\mathrm{i}} C$ olur. ${\vee}\mathrm{E}$ ise $w \vdash_{\mathrm{i}} C$'yi verir.
:::

::: lean lem:cuho-prime
:::

::: lemma lem:cuho-truth (Doğruluk lemması)
$A$'nın kanonik modelinde, her $w$ asal teorisi ve her $B \in S$ için: ancak ve ancak $B \in w$ ise $w \Vdash B$ olur.
:::

::: proof
$B$ üzerinde tümevarımla. Bir değişken için bu, $V$'nin tanımıdır. $\bot$ için: hiçbir dünya $\bot$'yi zorlamaz ve $w$ tutarlı olduğundan $\bot \notin w$. $B \wedge C$ için: $w$ kapalı olduğundan ve $B$ ile $C$, $S$ içinde olduğundan, ${\wedge}\mathrm{E}$ ve ${\wedge}\mathrm{I}$ kuralları, ancak ve ancak $B \in w$ ve $C \in w$ ise $B \wedge C \in w$ olduğunu verir ve tümevarım hipotezi uygulanır. $B \vee C$ için: $B \vee C \in w$ ise $w$ asal olduğundan $B \in w$ ya da $C \in w$ olur. $B \in w$ ise ${\vee}\mathrm{I}$ ile $w \vdash_{\mathrm{i}} B \vee C$ olur, dolayısıyla $B \vee C \in w$. $C$ için de aynısı geçerlidir.

$B \to C$ için, önce $B \to C \in w$ olsun ve $v \supseteq w$ asal teorisi $B$'yi zorlasın. O zaman tümevarım hipotezi gereğince $B \in v$ olur ve $B \to C \in v$ olduğundan ${\to}\mathrm{E}$ ile $v \vdash_{\mathrm{i}} C$ ve $C \in v$ olur. Tümevarım hipotezi gereğince $v \Vdash C$. Yani $w \Vdash B \to C$. Şimdi $B \to C \notin w$ olsun. $w$ kapalı olduğundan $w \nvdash_{\mathrm{i}} B \to C$ olur. Dolayısıyla $w \cup \{B\} \nvdash_{\mathrm{i}} C$ olur, çünkü aksi hâlde ${\to}\mathrm{I}$, $w \vdash_{\mathrm{i}} B \to C$'yi verirdi. @lem:cuho-prime gereğince $v \supseteq w \cup \{B\}$ ve $v \nvdash_{\mathrm{i}} C$ olan bir asal teori $v$ vardır, yani $C \notin v$. Tümevarım hipotezi gereğince $v \Vdash B$ ve $v \nVdash C$ olur ve $v \geq w$. Yani $w \nVdash B \to C$.
:::

::: lean lem:cuho-truth
:::

::: proof
@thm:cuho-kripke-complete teoreminin ispatı. Kanonik model bir Kripke modelidir: kapsama bir kısmi sıralamadır ve $w \subseteq v$ iken $V(w) \subseteq V(v)$ olur. Modelin en çok $2^{s}$ dünyası vardır. $\nvdash_{\mathrm{i}} A$ ise $\Delta = \emptyset$ ve $C = A$ ile @lem:cuho-prime, $A \notin w$ olan bir $w$ asal teorisi verir. @lem:cuho-truth gereğince $w \nVdash A$ olur.
:::

`Canonical` fonksiyonu, $\vee$ içermeyen bir formülün kanonik modelini kurar. Bu durumda kapalı ve tutarlı her küme asaldır. Fonksiyon $w \vdash_{\mathrm{i}} B$ sorusuna, @sec:cuho-inhabitation içindeki aramayı $w_1 \to \cdots \to w_k \to B$ formülü üzerinde uygulayarak karar verir; burada $w_1, \dots, w_k$, $w$'nin formülleridir. `ExampleCanonical`, alt formülleri $\neg\neg p \to p$, $\neg\neg p$, $\neg p$, $p$ ve $\bot$ olan $\neg\neg p \to p$ için modeli kurar. Her dünyanın $\neg\neg p \to p$'yi zorlayıp zorlamadığını yazdırır:

```text
w0 = {}  false
w1 = {¬¬p → p}  true
w2 = {¬¬p}  false
w3 = {¬¬p → p, ¬p}  true
w4 = {¬¬p → p, ¬¬p, p}  true
w0 {}; w1 > w0 {}; w2 > w0 {}; w3 > w1 {}; w4 > w1, w2 {p}
```

@fig:cuho-canonical modeli çiziyor. $w_2$ dünyası $\neg\neg p$'yi bilir ama $p$'yi bilmez. Onun üstündeki $w_4$ ise $p$'yi bilir. Bu yüzden $w_2$, $\neg\neg p \to p$'yi zorlamaz ve altındaki $w_0$ da zorlamaz. Bu, daha büyük bir modelin içinde yine iki dünyalı karşı modeldir.

::: figure fig:cuho-canonical {fig=f7-cuho-canonical width=0.8}
$\neg\neg p \to p$ formülünün kanonik modeli. Her dünya, beş alt formülün bir asal teorisidir ve formülleriyle birlikte bir kutu olarak çizilir. Alttaki dünya üsttekinin alt kümesiyse ve aralarında dünya yoksa iki dünya bir çizgiyle birleştirilir. $\neg\neg p \to p$'yi zorlamayan $w_0$ ve $w_2$ dünyaları işaretlenmiştir. Yalnızca $w_4$, $p$'yi içerir.
:::

Teorem, bütün formüller için çalışan ikinci bir karar yöntemi verir: teoremin ispatı gereğince $A$, ancak ve ancak $A$'nın kanonik modelinin her dünyası $A$'yı zorluyorsa türetilebilirdir.

@exr:cuho-glue, disjonksiyon özelliğinin kendisini modellerle ispatlar.

::: check chk:cuho-kripke
1. $p$'nin yalnızca $w_1$'de olduğu iki dünyalı modelde hangi dünyalar $\neg p$'yi, $\neg\neg p$'yi ve $p \to \neg\neg p$'yi zorlar?
2. $(\neg q \to \neg p) \to p \to q$ formülünü çürüten bir model bulun ve onu neden çürüttüğünü söyleyin.
3. Tek dünyalı bir model neden klasik bir totolojiyi hiçbir zaman çürütmez?
:::
