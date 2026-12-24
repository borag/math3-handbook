---
title: Döngüsüz bir hesap
source: content/F7-type-theory/04-cut-elimination/06-cutel-g4ip.md
source_hash: "75444560"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

LJ içindeki bir arama sonsuza kadar sürebilir ve @prop:cutel-decidable ispatı aramayı yalnızca $s \cdot 2^s$ gibi büyüyen bir sınırla durdurur. Bu kısım, Dyckhoff'un [@dyckhoff1992] G4ip hesabını verir. Aynı hesabı Hudelmaier de [@hudelmaier1993] bulmuştur. Bu hesapta her öncül, sonucundan küçüktür. G4ip içindeki bir arama her sekuentte durur; sınır ve döngü denetimi gerekmez.

## LJ nerede döngüye girer

$(p \to q) \to p \Rightarrow p$ sekuentini alın. Bu, Peirce yasasının özüdür. Bir aksiyom değildir ve uygulanabilen tek kural, $(p \to q) \to p$ üzerindeki $\mathrm{L}{\to}$ kuralıdır. Sağ öncül $p \Rightarrow p$ bir aksiyomdur, sol öncül ise şudur:
$$ (p \to q) \to p \Rightarrow p \to q. $$
Buna iki kural uygulanır. $\mathrm{R}{\to}$ kuralı $(p \to q) \to p, p \Rightarrow q$ sekuentini verir. Bunda $\mathrm{L}{\to}$ sol öncül olarak $(p \to q) \to p, p \Rightarrow p \to q$ sekuentini verir ve $\mathrm{R}{\to}$ yeniden uygulanınca aynı sekuent, bir $p$ kopyası daha ile elde edilir. $\mathrm{L}{\to}$ kuralı ise sol öncül olarak sekuentin kendisini verir. @fig:cutel-loop ikisini de çizer. Önce $\mathrm{L}{\to}$ deneyen bir arama hiç geri dönmez, önce $\mathrm{R}{\to}$ deneyen bir arama ise gitgide uzayan sekuentler üretir. İki durumda da neden, $\mathrm{L}{\to}$ kuralının, esas formülünü koruyan sol öncülüdür.

::: figure fig:cutel-loop {fig=f7-cutel-loop width=1.0}
Solda, $(p \to q) \to p \Rightarrow p$ için LJ içindeki arama, aşağıdan yukarıya. $(p \to q) \to p \Rightarrow p \to q$ üzerindeki $\mathrm{L}{\to}$ kuralının sol öncülü aynı sekuenttir ve ok bunu işaretler. $\mathrm{R}{\to}$ ise sonu gelmeden $p$ kopyaları ekler. Sağda, aynı sekuent için G4ip içindeki arama. $\mathrm{L}{\to}{\to}$ kuralı $(p \to q) \to p$ formülünün yerine $q \to p$ koyar ve üç sekuentten sonra $q \to p, p \Rightarrow q$ sekuentine hiçbir kural uygulanmaz, arama türetim bulmadan durur.
:::

Çare, $A \to E$ üzerinde $\mathrm{L}{\to}$ uygulanmadan önce $A$'nın içine bakmak ve $A$'nın her biçimi için ayrı bir kural kullanmaktır.

::: definition def:cutel-g4ip (G4ip)
G4ip hesabı; LJ'nin (@def:cutel-lj) aksiyomuna, $\mathrm{L}{\bot}$ kuralına, sağ kurallarına ve $\mathrm{L}{\wedge}$ ile $\mathrm{L}{\vee}$ kurallarına sahiptir. $\mathrm{L}{\to}$ yerine, koşullu önermenin solundaki formülün biçimine göre dört kuralı vardır; burada $p$ bir atomdur:
$$ \dfrac{\Gamma, p, E \Rightarrow C}{\Gamma, p, p \to E \Rightarrow C}\ \mathrm{L}0{\to} \qquad \dfrac{\Gamma, A \to (B \to E) \Rightarrow C}{\Gamma, (A \wedge B) \to E \Rightarrow C}\ \mathrm{L}{\wedge}{\to} $$
$$ \dfrac{\Gamma, A \to E, B \to E \Rightarrow C}{\Gamma, (A \vee B) \to E \Rightarrow C}\ \mathrm{L}{\vee}{\to} \qquad \dfrac{\Gamma, B \to E \Rightarrow A \to B \qquad \Gamma, E \Rightarrow C}{\Gamma, (A \to B) \to E \Rightarrow C}\ \mathrm{L}{\to}{\to} $$
:::

::: lean def:cutel-g4ip
:::

G4ip hesabı bir **daraltmasız sekuent hesabı**dır (contraction-free sequent calculus): hiçbir kuralın öncülünde esas formül yeniden bulunmaz, bu yüzden hiçbir kural gizli bir daraltma içermez. $\bot \to E$ formülü için kural yoktur. Bu formül $\top$'a denktir ve solda kullanılmadan kalır. Dört kuralın her biri sağlamdır: her öncülün yeni sol formülleri, LJ içinde sonucun sol tarafından çıkar, dolayısıyla sonuç öncüllerden çıkar. $\mathrm{L}0{\to}$ kuralında $p$ atomu ve $p \to E$, $E$'yi verir. $\mathrm{L}{\wedge}{\to}$ ve $\mathrm{L}{\vee}{\to}$ kurallarında yeni formüller eskisinden çıkar. $\mathrm{L}{\to}{\to}$ kuralında ise $B \to E$ formülü $(A \to B) \to E$'den çıkar ve $A \to B$ ondan çıkıyorsa $E$ de çıkar.

Döngüyü kaldıran kural $\mathrm{L}{\to}{\to}$ kuralıdır. Şöyle okunur: $(A \to B) \to E$ formülünü kullanmak için $A \to B$'yi ispatlayın, ama $(A \to B) \to E$ yerine daha zayıf olan $B \to E$ ile. Bu yeterlidir, çünkü $(A \to B) \to E$ varsayımı, $A \to B$ ispatında ancak $A$ elde olduktan sonra işe yarar. O zaman $A \to B$, $B$ ile aynıdır ve $B \to E$ aynı işi görür.

## Arama durur

Her formüle bir ağırlık veririz:
$$ \begin{gathered} w(p) = w(\bot) = 1, \quad w(A \wedge B) = w(A) + w(B) + 2, \\ w(A \vee B) = w(A) + w(B) + 1, \quad w(A \to B) = w(A) + w(B) + 1. \end{gathered} $$
Sayıların iki sonlu çoklu kümesi $M$ ve $N$ için, $N$ eğer $M$'den en az bir elemanın çıkarılması ve çıkarılan her eleman için ondan küçük sonlu sayıda eleman eklenmesiyle elde ediliyorsa $N \prec M$ yazarız. Bir $\Gamma \Rightarrow C$ sekuentinin *ağırlığı*, $\Gamma$ ve $C$ formüllerinin ağırlıklarının çoklu kümesidir.

::: theorem thm:cutel-g4ip-terminates (G4ip durur)
G4ip'in her kuralı için, her öncülün ağırlığı $\prec$ bağıntısında sonucun ağırlığından küçüktür. Böylece G4ip içindeki bir türetimin her dalı ve ona yönelik bir aramanın her dalı sonludur ve G4ip içinde bir sekuentin türetimini arama durur.
:::

::: proof
Her kural için, bir öncülün kaybettiği ve kazandığı formülleri adlandırır ve her kazancın bir kayıptan daha hafif olduğunu kontrol ederiz.

Sağ kurallar $C$'yi kaybeder ve onun parçalarını kazanır. $\mathrm{L}{\wedge}$ ve $\mathrm{L}{\vee}$ kuralları esas formülü kaybeder ve onun parçalarını kazanır. Her parça bütünden hafiftir. $\mathrm{L}0{\to}$ kuralı $p \to E$'yi kaybeder, $E$'yi kazanır. $\mathrm{L}{\wedge}{\to}$ kuralı, ağırlığı $w(A) + w(B) + w(E) + 3$ olan $(A \wedge B) \to E$'yi kaybeder ve ağırlığı $w(A) + w(B) + w(E) + 2$ olan $A \to (B \to E)$'yi kazanır. $\wedge$ ağırlığındaki $2$, işte burada gereklidir. $\mathrm{L}{\vee}{\to}$ kuralı, ağırlığı $w(A) + w(B) + w(E) + 2$ olan $(A \vee B) \to E$'yi kaybeder ve her biri daha hafif olan $A \to E$ ile $B \to E$'yi kazanır. $\mathrm{L}{\to}{\to}$ kuralının sol öncülü, ağırlığı $w(A) + w(B) + w(E) + 2$ olan $(A \to B) \to E$'yi ve $C$'yi kaybeder, $(A \to B) \to E$'den daha hafif olan $B \to E$ ile $A \to B$'yi kazanır. Sağ öncül $(A \to B) \to E$'yi kaybeder ve $E$'yi kazanır.

$\prec$ bağıntısı sekuent ağırlıkları üzerinde iyi temellidir. Bir $S$ sekuentinden başlayan bir aramadaki bütün ağırlıklar, $S$ içindeki en büyük $n$ ağırlığını aşmaz, çünkü her kazanç bir kayıptan hafiftir. $\{1, \ldots, n\}$ içindeki sayılardan oluşan bir $M$ çoklu kümesini $(c_n, c_{n-1}, \ldots, c_1)$ vektörüne eşleyin; burada $c_k$, $M$ içindeki $k$ kopyalarının sayısıdır. $N \prec M$ ise ve çıkarılan en büyük eleman $k$ ise, $N$'de $k$'nin kopya sayısı $M$'dekinden azdır ve daha büyük her elemanın sayısı aynıdır. Bu yüzden $N$'nin vektörü sözlük sıralamasında daha küçüktür. $n$ doğal sayılık vektörler üzerindeki sözlük sıralamasında sonsuz azalan zincir yoktur; bu, $n$ üzerinde tümevarımla görülür. Böyle bir zincirde ilk bileşen hiç artmaz, bu yüzden bir noktadan sonra sabit kalır. O noktadan sonra öteki bileşenler, $n - 1$ sayılık vektörlerden oluşan sonsuz bir azalan zincir oluşturur. Demek ki bir dalda ağırlıkların sonsuz azalan zinciri yoktur.

Bir sekuentin arama ağacı sonlu dallanır: her düğümde denenecek sonlu sayıda kural ve esas formül vardır. Her dal sonludur, bu yüzden König lemması (@thm:psc-konig) gereğince ağaç sonludur ve arama durur.
:::

::: lean thm:cutel-g4ip-terminates
:::

::: proposition prop:cutel-g4ip-equivalent (G4ip ve LJ) {lean="none: the proof of the equivalence of G4ip and LJ by the method of Dyckhoff is long"}
Bir sekuent ancak ve ancak LJ içinde türetilebilirse G4ip içinde türetilebilir.
:::

::: proof
Bir sekuent G4ip içinde türetilebiliyorsa, LJ kuralı olmayan her G4ip kuralını LJ + Cut içinde bir türetim parçasıyla değiştirin. $\mathrm{L}0{\to}$ kuralı, sol öncülü $\Gamma, p, p \to E \Rightarrow p$ aksiyomu olan $\mathrm{L}{\to}$ kuralıdır. Öteki üçünün her biri için LJ, yeni formülleri esas formülden türetir ve her yeni formül üzerindeki bir kesme, esas formülle zayıflatılmış G4ip öncülünü getirir. Örneğin $\mathrm{L}{\to}{\to}$ için LJ, $\Gamma, (A \to B) \to E \Rightarrow B \to E$ sekuentini türetir, çünkü $B$'den $A \to B$ çıkar. Sol öncülle $B \to E$ üzerindeki bir kesme $\Gamma, (A \to B) \to E \Rightarrow A \to B$ sekuentini verir ve sağ öncülle $\mathrm{L}{\to}$ sonucu verir. Sonra @thm:cutel-hauptsatz kesmeleri kaldırır.

Karşıt yön, [@dyckhoff1992] içindeki ana teoremdir ve burada ispatlamıyoruz. @exr:cutel-dyckhoff1992 alıştırması, daha basit çarenin, yani sol öncülünden $A \to B$'yi atan bir $\mathrm{L}{\to}$ kuralının neden türetilebilir sekuentleri kaybettiğini ve G4ip'in bunları nasıl koruduğunu gösterir.
:::

`ToLJ` fonksiyonu ispatın ilk yarısıdır ve `Eliminate` sonra LJ içinde bir türetim yapar. İkinci yarı için bir ispat değil, yalnızca deneysel destek veriyoruz. `TestG4ip` testi, $p$, $q$ ve $r$ atomlarında $3000$ rastgele formül alır. G4ip'in ispatlayıcısı bunların $674$ tanesini türetir. Öteki $2326$ formülün her biri için Bölüm 3'teki program en çok beş dünyalı bir Kripke karşı modeli bulur, bu yüzden sağlamlık gereğince (@prop:cuho-kripke-sound) LJ de onu türetmez. Test ayrıca $674$ türetimin her birini denetler, LJ'ye çevirir, kesmeleri kaldırır ve terimin tipinin o formül olduğunu kontrol eder.

## İspatlayıcı

İspatlayıcı, kuralları işi azaltan bir sırayla dener: arama, tersinir bir kuralı (@sec:cutel-structural) uygulayabilir ve bir daha geri dönmek zorunda kalmaz. G4ip'te $\mathrm{R}{\vee}_1$, $\mathrm{R}{\vee}_2$ ve $\mathrm{L}{\to}{\to}$ dışında her kural tersinirdir ve $\mathrm{L}{\to}{\to}$ kuralının sağ öncülü, sonucu türetilebilir olduğunda türetilebilirdir [@dyckhoff1992]. Yani yalnızca bu üç kural için ikinci bir deneme gerekir.

::: algorithm alg:cutel-g4ip (G4ip içinde arama) {lean="none: the search needs the list of all premises of each rule on a multiset, which is long to write in Lean"}
Girdi: bir $\Gamma \Rightarrow C$ sekuenti. Çıktı: G4ip içinde bir türetim ya da aramanın başarısız olduğu bir dal.

1. $C$, $\Gamma$ içindeki bir atomsa ya da $\Gamma$ içinde $\bot$ varsa, aksiyomu ya da $\mathrm{L}{\bot}$ kuralını döndürün.
2. $\Gamma$ içinde $\mathrm{L}{\wedge}$, $\mathrm{L}{\vee}$, $\mathrm{L}0{\to}$, $\mathrm{L}{\wedge}{\to}$ ya da $\mathrm{L}{\vee}{\to}$ kurallarından birinin uygulandığı bir formül varsa, kuralı bu tür ilk formüle uygulayın, öncüllerini arayın ve sonucu döndürün.
3. $C$, $A \wedge B$ ya da $A \to B$ ise $\mathrm{R}{\wedge}$ ya da $\mathrm{R}{\to}$ kuralını uygulayın ve öncüllerini arayın.
4. $C$, $A \vee B$ ise önce $\Gamma \Rightarrow A$, sonra $\Gamma \Rightarrow B$ sekuentini arayın ve bulunan ilk türetimi döndürün.
5. $\Gamma$ içindeki her $(A \to B) \to E$ için $\mathrm{L}{\to}{\to}$ kuralının iki öncülünü arayın ve bulunan ilk türetimi döndürün.
6. İlk başarısız dalla birlikte başarısızlık döndürün.
:::

@thm:cutel-g4ip-terminates gereğince özyineleme durur. Program, denediği sekuentleri sayar. İşte `Prove` fonksiyonunda 2'den 5'e kadar olan adımlar; burada `step` bir kuralın öncüllerini sırayla arar, `try` ise ilk başarısız dalı tutar:

```go file=examples/F7/seq/g4ip.go region=cutel-g4ip
for _, m := range g {
    rest := without(g, m)
    switch {
    case m.Kind == cuho.And:
        return step(LAnd, m, Sequent{with(rest, m.A, m.B), c})
    case m.Kind == cuho.Or:
        return step(LOr, m, Sequent{with(rest, m.A), c}, Sequent{with(rest, m.B), c})
    case m.Kind != cuho.Imp:
    case m.A.Kind == cuho.Atom && index(rest, m.A) >= 0:
        return step(L0Imp, m, Sequent{with(rest, m.B), c})
    case m.A.Kind == cuho.And:
        return step(LAndImp, m, Sequent{with(rest, cuho.Im(m.A.A, cuho.Im(m.A.B, m.B))), c})
    case m.A.Kind == cuho.Or:
        return step(LOrImp, m, Sequent{with(rest, cuho.Im(m.A.A, m.B), cuho.Im(m.A.B, m.B)), c})
    }
}
switch c.Kind {
case cuho.And:
    return step(RAnd, nil, Sequent{g, c.A}, Sequent{g, c.B})
case cuho.Imp:
    return step(RImp, nil, Sequent{with(g, c.A), c.B})
}
var first []Sequent
try := func(d *Deriv, f []Sequent) *Deriv {
    if d == nil && first == nil {
        first = f
    }
    return d
}
if c.Kind == cuho.Or {
    if d := try(step(ROr1, nil, Sequent{g, c.A})); d != nil {
        return d, nil
    }
    if d := try(step(ROr2, nil, Sequent{g, c.B})); d != nil {
        return d, nil
    }
}
for _, m := range g {
    if m.Kind == cuho.Imp && m.A.Kind == cuho.Imp {
        rest := without(g, m)
        p0 := Sequent{with(rest, cuho.Im(m.A.B, m.B)), m.A}
        if d := try(step(LImpImp, m, p0, Sequent{with(rest, m.B), c})); d != nil {
            return d, nil
        }
    }
}
```

Peirce sekuentinde `seq -prove "(p → q) → p ⇒ p"` şunu yazdırır:

```text
no derivation, 3 sequents tried; a failed branch:
0  (p → q) → p ⇒ p
1  q → p ⇒ p → q
2  q → p, p ⇒ q
```

Bu, @fig:cutel-loop içindeki sağ yarıdır. Son sekuentte $q \to p$ için $q$ gerekir ve onu veren yoktur. Türetimi olan bir formülde, `seq -prove "((p → q) → p) → (p → q) → q"` komutu $8$ sekuent denedikten sonra $8$ kurallık bir türetim bulur:

```text
R→   ⇒ ((p → q) → p) → (p → q) → q
  R→   (p → q) → p ⇒ (p → q) → q
    L→→  (p → q) → p, p → q ⇒ q
      R→   p → q, q → p ⇒ p → q
        L0→  p → q, q → p, p ⇒ q
          Ax   q → p, p, q ⇒ q
      L0→  p → q, p ⇒ q
        Ax   p, q ⇒ q
rules 8, sequents tried 8
```

`-lj` bayrağıyla komut devam eder: `ToLJ`, LJ içinde $16$ kurallı ve $q \to p$ üzerinde bir kesmeli türetimi yapar ve `Eliminate` (@alg:cutel-eliminate) kesmeyi kaldırır, geriye $10$ kural kalır. Bu kesmesiz türetimden `ToTerm` (@sec:cutel-translation) şu terimi okur:
$$ \lambda x_1{:}(p \to q) \to p.\,\lambda x_2{:}p \to q.\,x_2\,(x_1\,(\lambda x_3{:}p.\,x_2\,x_3)). $$

`seq -twenty` komutu, ispatlayıcıyı Bölüm 3'teki yirmi formül üzerinde çalıştırır ve denediği sekuent sayısını oradaki bir sakin aramasının (@alg:cuho-inhabit) düğüm sayısıyla karşılaştırır:

```text
1  p → p                                    G4ip true     2 sequents   search    2 nodes
2  p → q → p                                G4ip true     3 sequents   search    3 nodes
3  (p → q → r) → (p → q) → p → r            G4ip true     7 sequents   search    7 nodes
4  (p → q) → (q → r) → p → r                G4ip true     6 sequents   search    6 nodes
5  ((p → q) → p) → p                        G4ip false    4 sequents   search    4 nodes
6  ¬¬p → p                                  G4ip false    4 sequents   search    6 nodes
7  p → ¬¬p                                  G4ip true     4 sequents   search    5 nodes
8  ¬¬¬p → ¬p                                G4ip true     7 sequents   search    7 nodes
9  (p → q) → ¬q → ¬p                        G4ip true     6 sequents   search    7 nodes
10 (¬q → ¬p) → p → q                        G4ip false    5 sequents   search    7 nodes
11 p ∧ q → q ∧ p                            G4ip true     5 sequents   search    4 nodes
12 (p → q ∧ r) → (p → q) ∧ (p → r)          G4ip true    10 sequents   search    8 nodes
13 (p ∧ q → r) → p → q → r                  G4ip true     7 sequents   search    7 nodes
14 (p → q → r) → p ∧ q → r                  G4ip true     6 sequents   search    5 nodes
15 ¬(p ∧ ¬p)                                G4ip true     4 sequents   search    3 nodes
16 ¬¬(¬¬p → p)                              G4ip true     9 sequents   search   12 nodes
17 (¬¬p → ¬¬q) → ¬¬(p → q)                  G4ip true    17 sequents   search   15 nodes
18 ((p → q) → r) → q → r                    G4ip true     7 sequents   search    5 nodes
19 (¬p → p) → p                             G4ip false    4 sequents   search    4 nodes
20 ((p → q) → q) → (q → p) → p              G4ip false    5 sequents   search    8 nodes
```

İki yöntem her formülde aynı sonuca varır ve bu küçük girdilerde maliyetleri yakındır. Bölüm 3'teki arama durmak için tekrarlanan hedeflerin denetimine ihtiyaç duyar ve $\vee$ içeren formülleri ele almaz. G4ip ispatlayıcısı ise ne denetime ne de sınıra ihtiyaç duyar ve bütün bağlaçları ele alır.

## Lean'in itauto taktiği

Lean için matematik kütüphanesi olan Mathlib'in `itauto` taktiği, sezgici önerme mantığı için bir karar yöntemidir. Belgelendirmesi, taktiğin G4ip'i uyguladığını söyler ve [@dyckhoff1992] kaynağını anar. Bir ispat terimi döndürür ve terim hiçbir aksiyom kullanmaz, bu yüzden Bölüm 3 anlamında sezgici bir ispattır. Mathlib'in `tauto` taktiği klasik totolojileri ispatlar ve seçim aksiyomunu kullanır. Aşağıdaki dosya Lean 4 ve Mathlib ile denetlendi:

```lean
import Mathlib.Tactic.Tauto
import Mathlib.Tactic.ITauto

theorem g4ipTerm (A B : Prop) : ((A → B) → A) → (A → B) → B :=
  fun x1 x2 => x2 (x1 (fun x3 => x2 x3))
#print axioms g4ipTerm  -- does not depend on any axioms

theorem byITauto (A B : Prop) : ((A → B) → A) → (A → B) → B := by itauto
#print axioms byITauto  -- does not depend on any axioms

theorem byTauto (A B : Prop) : ((A → B) → A) → (A → B) → B := by tauto
#print axioms byTauto  -- [propext, Classical.choice, Quot.sound]

theorem nnem (A : Prop) : ¬¬(A ∨ ¬A) := by itauto
#print axioms nnem  -- does not depend on any axioms
```

İlk teorem, programımızın bulduğu terimin Lean'de yazılmış hâlidir. Peirce yasası $((A \to B) \to A) \to A$ üzerinde `itauto`, G4ip aramasının başarısız olduğu yerde `itauto failed` iletisi ve `h0 : (A → B) → A ⊢ A` hedefiyle başarısız olur. `tauto` ise onu klasik aksiyomlarla ispatlar.

::: check chk:cutel-g4ip
1. $(p \wedge q) \to r, p, q \Rightarrow r$ sekuentine G4ip'in hangi kuralı uygulanır ve öncülü nedir?
2. $(p \vee q) \to r$ formülünün ve $\mathrm{L}{\vee}{\to}$ kuralının onun yerine koyduğu formüllerin ağırlıklarını hesaplayın.
3. G4ip içindeki bir arama, bir dalda aynı sekuentle neden iki kez karşılaşmaz?
:::
