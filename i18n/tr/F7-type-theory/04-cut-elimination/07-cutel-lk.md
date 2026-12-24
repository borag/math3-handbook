---
title: Klasik sekuentler
source: content/F7-type-theory/04-cut-elimination/07-cutel-lk.md
source_hash: "ab24750b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gentzen [@gentzen1935] içinde iki hesap verdi: sezgici mantık için LJ ve klasik mantık için LK. LK'de bir sekuentin sağ tarafında da formüllerden oluşan bir çoklu küme vardır ve kurallar, sağ tarafı serbest olan LJ kurallarıdır. Bu kısım LK'yi Kleene'nin biçiminde verir. [@troelstra2000] bu biçime G3cp der. Kısım, LK'de yapılan bir aramanın klasik doğruluğa karar verdiğini gösterir ve bundan LK için kesme elemesinin kısa bir ispatını çıkarır.

## LK hesabı

LK'nin bir sekuenti $\Gamma \Rightarrow \Delta$ biçimindedir. Burada $\Gamma$ ve $\Delta$ formüllerden oluşan çoklu kümelerdir. Sekuent, bir doğruluk ataması (@def:plf-truth-assignment) altında şu durumda sağlanır: $\Gamma$'nın bir formülü yanlışsa ya da $\Delta$'nın bir formülü doğruysa. Yani sol tarafın tümel evetlemesi, sağ tarafın tikel evetlemesini gerektirir. Kurallar şunlardır:
$$ \Gamma, p \Rightarrow \Delta, p\ \mathrm{Ax} \qquad \Gamma, \bot \Rightarrow \Delta\ \mathrm{L}{\bot} $$
$$ \dfrac{\Gamma, A, B \Rightarrow \Delta}{\Gamma, A \wedge B \Rightarrow \Delta}\ \mathrm{L}{\wedge} \qquad \dfrac{\Gamma \Rightarrow \Delta, A \qquad \Gamma \Rightarrow \Delta, B}{\Gamma \Rightarrow \Delta, A \wedge B}\ \mathrm{R}{\wedge} $$
$$ \dfrac{\Gamma, A \Rightarrow \Delta \qquad \Gamma, B \Rightarrow \Delta}{\Gamma, A \vee B \Rightarrow \Delta}\ \mathrm{L}{\vee} \qquad \dfrac{\Gamma \Rightarrow \Delta, A, B}{\Gamma \Rightarrow \Delta, A \vee B}\ \mathrm{R}{\vee} $$
$$ \dfrac{\Gamma \Rightarrow \Delta, A \qquad \Gamma, B \Rightarrow \Delta}{\Gamma, A \to B \Rightarrow \Delta}\ \mathrm{L}{\to} \qquad \dfrac{\Gamma, A \Rightarrow \Delta, B}{\Gamma \Rightarrow \Delta, A \to B}\ \mathrm{R}{\to} $$
Burada $p$ bir atomdur. Her iki parçayı da koruyan tek bir $\mathrm{R}{\vee}$ kuralı vardır ve $\mathrm{L}{\to}$ kuralının sol öncülü $A \to B$'yi korumaz. Gentzen'in LJ'si, her sekuentin sağında en çok bir formül bulunan LK'dir [@gentzen1935]. LJ'yi sezgici yapan da bu kısıtlamadır. Bu kısıtlama altında $\mathrm{R}{\vee}$ kuralı, $\mathrm{R}{\vee}_1$ ile $\mathrm{R}{\vee}_2$'nin yaptığı gibi, bir parça seçmek zorundadır. $\mathrm{L}{\to}$ kuralının sağında $A$ bulunan sol öncülü de sonucun sağındaki formülü kaybeder.

Peirce yasası LK'de şöyledir. `seq -lk "((p → q) → p) → p"` komutu bunu şöyle yazdırır:

```text
R→   ⇒ ((p → q) → p) → p
  L→   (p → q) → p ⇒ p
    R→   ⇒ p, p → q
      Ax   p ⇒ p, q
    Ax   p ⇒ p
```

LJ'nin yapamadığı adım üçüncü satırdadır: $\Rightarrow p, p \to q$ sekuenti, $p \to q$'yu ispatlarken $p$'yi sağda tutar ve üstündeki aksiyom bu $p$'yi kullanır. LJ'de $\mathrm{L}{\to}$ kuralının sol öncülünün sağ tarafı yalnızca $p \to q$ olmak zorunda kalırdı ve $p \Rightarrow q$ türetilemez. $\neg\neg p \to p$ yasası da aynı yoldan gider:

```text
R→   ⇒ ¬¬p → p
  L→   ¬¬p ⇒ p
    R→   ⇒ p, ¬p
      Ax   p ⇒ p, ⊥
    L⊥   ⊥ ⇒ p
```

## Arama klasik doğruluğa karar verir

LK'nin her kuralı, LJ'de bulunmayan bir özelliğe sahiptir: bir doğruluk ataması ancak ve ancak öncüllerden birini çürütüyorsa sonucu çürütür. $\mathrm{L}{\to}$ için: $\Gamma$'nın bütün formülleri ve $A \to B$ doğru, $\Delta$'nın bütün formülleri yanlışsa sonuç $v$ altında başarısız olur. O zaman $A$ yanlıştır ya da $B$ doğrudur, dolayısıyla sol öncül ya da sağ öncül başarısız olur. Öbür kurallar da aynı biçimde kontrol edilir. Böylece kuralların sırası önemli değildir ve bir arama hiçbir zaman geri dönmek zorunda kalmaz.

::: algorithm alg:cutel-lk (LK'de arama) {lean="none: the classical calculus LK is not yet defined in Lean"}
Girdi: bir $\Gamma \Rightarrow \Delta$ sekuenti. Çıktı: LK'de bir türetim ya da sekuenti çürüten bir doğruluk ataması.

1. $\Delta$'nın bir atomu $\Gamma$'da varsa ya da $\bot$ $\Gamma$'da varsa, aksiyomu ya da $\mathrm{L}{\bot}$'yi döndürün.
2. $\Gamma$ ya da $\Delta$ içinde atom ya da $\bot$ olmayan bir formül varsa, onun kuralını uygulayın, önce sol taraftan başlayın ve her öncül için arama yapın. Bir öncül bir atama verirse onu döndürün. Vermezse, öncüllerin türetimleri üzerinde kuralı döndürün.
3. Aksi hâlde her formül bir atom ya da $\bot$'dir, hiçbir atom iki tarafta birden yoktur ve $\bot$ solda değildir. $\Gamma$'nın atomlarını doğru, diğerlerini yanlış yapan atamayı döndürün.
:::

İşte 2. adım `ProveLK` fonksiyonunda. Burada `step`, öncülleri sırayla arar:

```go file=examples/F7/seq/lk.go region=cutel-lk
for _, m := range g {
    rest := without(g, m)
    switch m.Kind {
    case cuho.And:
        return step(LAnd, m, [2][]*P{with(rest, m.A, m.B), delta})
    case cuho.Or:
        return step(LOr, m, [2][]*P{with(rest, m.A), delta}, [2][]*P{with(rest, m.B), delta})
    case cuho.Imp:
        return step(LImp, m, [2][]*P{rest, with(delta, m.A)}, [2][]*P{with(rest, m.B), delta})
    }
}
for _, m := range delta {
    rest := without(delta, m)
    switch m.Kind {
    case cuho.And:
        return step(RAnd, m, [2][]*P{g, with(rest, m.A)}, [2][]*P{g, with(rest, m.B)})
    case cuho.Or:
        return step("R∨", m, [2][]*P{g, with(rest, m.A, m.B)})
    case cuho.Imp:
        return step(RImp, m, [2][]*P{with(g, m.A), with(rest, m.B)})
    }
}
```

::: theorem thm:cutel-lk (LK'nin kesmesiz tamlığı) {lean="none: the classical calculus LK and its invertible rules are not yet defined in Lean"}
Bir $\Gamma \Rightarrow \Delta$ sekuenti ancak ve ancak her doğruluk ataması altında sağlanıyorsa LK'de türetilebilirdir. @alg:cutel-lk her sekuentte durur. Sekuent her atama altında sağlanıyorsa bir türetim, sağlanmıyorsa çürüten bir atama döndürür.
:::

::: proof
Bir kuralın her öncülünde sonucundakinden bir bağlaç eksiktir, bu yüzden arama durur. Her kural sağlamdır, çünkü sonucun bir çürütmesi bir öncülü çürütür. Bu yüzden türetilebilir bir sekuent her atama altında sağlanır. Arama 3. adımda atomlardan oluşan bir sekuentte biterse, atama o sekuenti çürütür. Atama soldaki her atomu doğru, sağdaki her atomu yanlış yapar ve $\bot$ solda değildir. Bir öncülün çürütmesi, sonucun da çürütmesidir. Böylece atama dalda aşağı doğru $\Gamma \Rightarrow \Delta$'ya iner. Dolayısıyla sekuent her atama altında sağlanıyorsa arama hiçbir atama döndüremez ve bir türetim döndürür.
:::

`TestLK` testi, aramayı $2000$ rastgele formül üzerinde çalıştırır ve aramanın türettiği formüllerin tam olarak doğruluk tablosunun totolojileri olduğunu kontrol eder. $p \to q$ üzerinde `no derivation; refuted by p = 1, q = 0` yazdırır.

Teorem, LK için kesme elemesini hemen verir. LK'ye şu kesme kuralını ekleyin:
$$ \dfrac{\Gamma \Rightarrow \Delta, D \qquad \Gamma, D \Rightarrow \Delta}{\Gamma \Rightarrow \Delta}\ \mathrm{Cut}. $$
Bu kural sağlamdır: bir atama sonucu çürütürse, $D$'nin değerine göre sol öncülü ya da sağ öncülü çürütür. Böylece LK + Cut'ta türetilebilir bir sekuent her atama altında sağlanır ve @thm:cutel-lk gereğince LK'de türetilebilir. Bu ispat kısadır ama kesmeli bir türetimi dönüştürecek bir yöntem vermez ve sonucun boyutu için bir sınır da vermez. Ayrıca tamlık teoremine dayanır ve bu teoremin yüklem mantığı için kendi ispatı gerekir. Gentzen'in LK için ispatı [@gentzen1935], @lem:cutel-cut içindeki durumlara sahiptir ve yüklem mantığı için de işler. Bu çerçevede kesmeleri kaldırmanın maliyeti, @prop:cutel-growth içindekinden çok daha büyüktür. F13, İspat Teorisi bunu ele alır.

::: check chk:cutel-lk
1. @alg:cutel-lk algoritmasını $\Rightarrow p \vee \neg p$ üzerinde kullanın. Hangi kuralları kullanır?
2. @alg:cutel-lk, $(p \to q) \to p \Rightarrow q$ için hangi atamayı döndürür?
3. @thm:cutel-lk teoreminin ispatı LJ için neden işlemez?
:::
