---
title: Yapısal kurallar
source: content/F7-type-theory/04-cut-elimination/02-cutel-structural.md
source_hash: "296e410a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gentzen'in hesabında bir bağlaçtan söz etmeyen üç kural vardı: *yapısal kurallar*. Yer değiştirme, soldaki formüllerin sırasını değiştirir. LJ'nin sol tarafları çoklu küme olduğundan LJ buna ihtiyaç duymaz. Diğer ikisi zayıflatma ve daraltmadır:
$$ \dfrac{\Gamma \Rightarrow C}{\Gamma, A \Rightarrow C}\ \mathrm{W} \qquad\qquad \dfrac{\Gamma, A, A \Rightarrow C}{\Gamma, A \Rightarrow C}\ \mathrm{C} $$
Zayıflatma kullanılmayan bir varsayım ekler, daraltma ise bir varsayımı iki kez kullanır. Bu kısım, LJ'nin bunlara kural olarak ihtiyaç duymadığını gösterir: öncül LJ'de türetilebiliyorsa sonuç da türetilebilir ve türetimin yüksekliği artmaz. Sonra bölümün geri kalanının konusu olan kuralı, kesmeyi ekler.

Öncülleri türetilebildiğinde sonucu da her zaman türetilebilen bir kurala LJ'de *kabul edilebilir* denir. Ayrıca yüksekliği $h$ olan bir öncül türetimi, yüksekliği en çok $h$ olan bir sonuç türetimi veriyorsa kurala *yükseklik koruyan biçimde kabul edilebilir* denir.

## Zayıflatma

::: lemma lem:cutel-weaken (Zayıflatma)
$\Gamma \Rightarrow C$ sekuentinin yüksekliği $h$ olan bir türetimi varsa, her $A$ formülü için $\Gamma, A \Rightarrow C$ sekuentinin de yüksekliği $h$ olan bir türetimi vardır.
:::

::: proof
Türetimdeki her sekuentin sol tarafına $A$ ekleyin. LJ'nin her kuralı herhangi bir bağlama izin verdiğinden her adım kendi kuralının bir örneği olarak kalır: $\Gamma, p \Rightarrow p$ aksiyomu $\Gamma, A, p \Rightarrow p$ aksiyomuna dönüşür ve diğer her kuralda $A$, sonucun ve her öncülün bağlamına girer. Ağacın biçimi aynı kalır, dolayısıyla yüksekliği de aynı kalır.
:::

```go file=examples/F7/seq/admissible.go region=cutel-weaken
// Weaken adds a to the left side of every sequent of d: a derivation of Γ ⇒ C becomes one of Γ, a ⇒ C with the
// same height (lem:cutel-weaken).
func Weaken(d *Deriv, a *P) *Deriv {
    return down(d, func(g []*P) []*P { return with(g, a) }, func(p *Deriv) *Deriv { return Weaken(p, a) })
}
```

`down` yardımcı fonksiyonu, bir türetimin son adımını yeni bir sol taraf ve yeni öncüllerle yeniden kurar. `with` ise bir sol tarafa formül ekler.

## Terslenme

Öncülleri, sonucu türetilebildiğinde her zaman türetilebilen kurala *tersinir* kural denir. LJ'nin kurallarının çoğu böyledir ve bir arama bu sayede onları seçim yapmadan uygulayabilir.

::: proposition prop:cutel-inversion (Terslenme)
Soldaki sekuentin bir türetiminin yüksekliği $h$ olsun. Sağdaki her sekuentin yüksekliği en çok $h$ olan bir türetimi vardır.

1. $\Gamma, A \wedge B \Rightarrow C$ sekuentinden $\Gamma, A, B \Rightarrow C$ sekuenti.
2. $\Gamma, A \vee B \Rightarrow C$ sekuentinden $\Gamma, A \Rightarrow C$ ve $\Gamma, B \Rightarrow C$ sekuentleri.
3. $\Gamma, A \to B \Rightarrow C$ sekuentinden $\Gamma, B \Rightarrow C$ sekuenti.
4. $\Gamma \Rightarrow A \to B$ sekuentinden $\Gamma, A \Rightarrow B$ sekuenti.
5. $\Gamma \Rightarrow A \wedge B$ sekuentinden $\Gamma \Rightarrow A$ ve $\Gamma \Rightarrow B$ sekuentleri.
:::

::: proof
Madde 1'i $h$ üzerinde tümevarımla ispatlarız. Diğer maddelerin ispatları aynı türdendir ve @exr:cutel-admissible-proof alıştırmasında istenir. $d$, $\Gamma, A \wedge B \Rightarrow C$ sekuentinin yüksekliği $h$ olan bir türetimi olsun ve son kuralına bakalım.

Son kural $A \wedge B$ üzerinde işleyen $\mathrm{L}{\wedge}$ ise öncülü $\Gamma, A, B \Rightarrow C$ olur ve bunun yüksekliği $h - 1$ olan bir türetimi vardır. Son kural $\mathrm{Ax}$ ise $C$, sol tarafın bir atomudur. Bu atom $A \wedge B$ olmadığından $C$, $\Gamma$ içindedir ve $\Gamma, A, B \Rightarrow C$ de bir aksiyomdur. Son kural $\mathrm{L}{\bot}$ ise $\bot$, $\Gamma$ içindedir ve aynı sonuç geçerlidir. Diğer her durumda kural sağ tarafta ya da $\Gamma$'nın bir formülü üzerinde işler ve öncüllerinin her birinin solunda $A \wedge B$ bulunur: bir sol kural yalnızca esas formülünü kaldırır ve $\mathrm{L}{\to}$ kuralının sol öncülü hiçbir şey kaldırmaz. Öncüllerin yükseklikleri $h$'den küçüktür. Bu yüzden tümevarım hipotezi, her birinde $A \wedge B$ yerine $A, B$ koyar ve yükseklik artmaz. Aynı kural da yüksekliği en çok $h$ olan $\Gamma, A, B \Rightarrow C$ sekuentini verir.
:::

Madde 2 ve 3 için `InvOr` ve `InvImpL` fonksiyonları, madde 1 için `InvAnd` ile aynı biçimdedir. Aşağıda `InvAnd` ile, zayıflatma yapması gereken madde 4 için `InvImpR` fonksiyonu verilmiştir:

```go file=examples/F7/seq/admissible.go region=cutel-invert
// InvAnd turns a derivation of Γ, A ∧ B ⇒ C into one of Γ, A, B ⇒ C, no higher (prop:cutel-inversion).
func InvAnd(d *Deriv, ab *P) *Deriv {
    if acts(d, ab) {
        return d.Prem[0]
    }
    edit := func(g []*P) []*P { return with(without(g, ab), ab.A, ab.B) }
    return down(d, edit, func(p *Deriv) *Deriv { return InvAnd(p, ab) })
}

// InvImpR turns a derivation of Γ ⇒ A → B into one of Γ, A ⇒ B. Every premise of a left rule has A → B on the
// right, except the left premise of L→, which gets A by weakening.
func InvImpR(d *Deriv) *Deriv {
    ab := d.Seq.C
    if d.Rule == RImp {
        return d.Prem[0]
    }
    prem := make([]*Deriv, len(d.Prem))
    for i, p := range d.Prem {
        if d.Rule == LImp && i == 0 {
            prem[i] = Weaken(p, ab.A)
        } else {
            prem[i] = InvImpR(p)
        }
    }
    return mk(with(d.Seq.Gamma, ab.A), ab.B, d.Rule, d.Main, prem...)
}
```

`acts` fonksiyonu, son kuralın verilen bir formül üzerinde işleyen bir sol kural olup olmadığını söyler. Aksiyomlarda `InvAnd`, `down` fonksiyonuna düşer. Bu fonksiyon bir aksiyomu yeni sol tarafla yine aksiyom bırakır. İspatın argümanı budur.

Listede bazı kurallar yoktur. $\mathrm{R}{\vee}_1$ ve $\mathrm{R}{\vee}_2$ kuralları tersinir değildir: $p \vee q \Rightarrow p \vee q$ sekuenti @lem:cutel-identity gereğince türetilebilir, ama $p \vee q \Rightarrow p$ ve $p \vee q \Rightarrow q$ sekuentlerinin hiçbiri türetilemez. $\mathrm{L}{\to}$ kuralının sol öncülü de sonuç tarafından belirlenmez: $p \to q \Rightarrow p \to q$ türetilebilir, ama $p \to q \Rightarrow p$ türetilemez. $p \vee q \Rightarrow p$ için hiçbir aksiyom uygulanmaz ve uygulanabilen tek diğer kural $\mathrm{L}{\vee}$ kuralıdır. Bu kuralın öncülü $q \Rightarrow p$ ise hiçbir kuralın sonucu değildir. $p \to q \Rightarrow p$ için uygulanan tek kural $\mathrm{L}{\to}$ kuralıdır ve sol öncülü yine $p \to q \Rightarrow p$ olur. Bu durumda yüksekliği en küçük olan bir türetim, aynı sekuentin daha alçak bir türetimini içerirdi. Bu mümkün değildir. Bir arama bu kuralları geri izleyerek denemek zorundadır ve @sec:cutel-g4ip bunun üzerine kurulur.

## Daraltma

::: theorem thm:cutel-admissible (Zayıflatma ve daraltma kabul edilebilirdir)
Zayıflatma ve daraltma LJ'de yükseklik koruyan biçimde kabul edilebilirdir: $\Gamma \Rightarrow C$ sekuentinin yüksekliği $h$ olan bir türetimi, $\Gamma, A \Rightarrow C$ sekuentinin yüksekliği $h$ olan bir türetimini verir. $\Gamma, A, A \Rightarrow C$ sekuentinin yüksekliği $h$ olan bir türetimi de $\Gamma, A \Rightarrow C$ sekuentinin yüksekliği en çok $h$ olan bir türetimini verir.
:::

::: proof
Zayıflatma, @lem:cutel-weaken lemmasıdır. Daraltma için bütün $\Gamma$, $A$ ve $C$ için aynı anda $h$ üzerinde tümevarım kullanırız. $d$, $\Gamma, A, A \Rightarrow C$ sekuentini yüksekliği $h$ olan bir türetimle türetsin.

$d$'nin son kuralı $A$'nın bir kopyası üzerinde işlemiyorsa, @prop:cutel-inversion ispatındaki gibi, bir aksiyom bir $A$ kopyası eksik hâliyle yine aksiyom olarak kalır. Diğer her kuralda $A$'nın iki kopyası her öncülün sol tarafındadır. Tümevarım hipotezi her öncülden bir kopyayı kaldırır ve aynı kural $\Gamma, A \Rightarrow C$ sekuentini verir.

Son kural $A$'nın bir kopyası üzerinde işliyorsa $A$'nın biçimine bakarız.

$A = B \wedge D$ ise öncül, yüksekliği $h - 1$ olan $\Gamma, A, B, D \Rightarrow C$ sekuentidir. Terslenme (@prop:cutel-inversion, madde 1), yüksekliği en çok $h - 1$ olan $\Gamma, B, D, B, D \Rightarrow C$ sekuentini verir. Tümevarım hipotezi iki kez uygulanınca yüksekliği en çok $h - 1$ olan $\Gamma, B, D \Rightarrow C$ sekuenti elde edilir. $\mathrm{L}{\wedge}$ kuralı da $\Gamma, A \Rightarrow C$ sekuentini verir.

$A = B \vee D$ ise öncüller $\Gamma, A, B \Rightarrow C$ ve $\Gamma, A, D \Rightarrow C$ sekuentleridir. Terslenme (madde 2) birincisini $\Gamma, B, B \Rightarrow C$ sekuentine, ikincisini $\Gamma, D, D \Rightarrow C$ sekuentine çevirir. Tümevarım hipotezi bunları daraltır ve $\mathrm{L}{\vee}$ kuralı $\Gamma, A \Rightarrow C$ sekuentini verir.

$A = B \to D$ ise öncüller $\Gamma, A, A \Rightarrow B$ ve $\Gamma, A, D \Rightarrow C$ sekuentleridir. Birincisi böyledir, çünkü $\mathrm{L}{\to}$ kuralının sol öncülü iki kopyayı da korur. Tümevarım hipotezi birinciyi $\Gamma, A \Rightarrow B$ sekuentine çevirir. Terslenme (madde 3) ikinciyi $\Gamma, D, D \Rightarrow C$ sekuentine, tümevarım hipotezi de $\Gamma, D \Rightarrow C$ sekuentine çevirir. Sonra $\mathrm{L}{\to}$ kuralı $\Gamma, A \Rightarrow C$ sekuentini verir.

$A$ bir atom ya da $\bot$ ise durum burada ortaya çıkamaz, çünkü hiçbir kural solda bir atom ya da $\bot$ üzerinde işlemez. Her durumda yeni türetimin yüksekliği en çok $h$'dir.
:::

İspat bir programdır. `Contract` fonksiyonu onu durum durum izler.

```go file=examples/F7/seq/admissible.go region=cutel-contract
// Contract turns a derivation of Γ, A, A ⇒ C into one of Γ, A ⇒ C, no higher (thm:cutel-admissible). If the last
// rule acts on one copy of A, the other copy is taken apart by an inversion, and the parts are contracted.
func Contract(d *Deriv, a *P) *Deriv {
    g, c := without(d.Seq.Gamma, a), d.Seq.C
    if !acts(d, a) {
        return down(d, func(h []*P) []*P { return without(h, a) }, func(p *Deriv) *Deriv { return Contract(p, a) })
    }
    switch a.Kind {
    case cuho.And:
        p := InvAnd(d.Prem[0], a) // Γ', A, B, A, B ⇒ C
        return mk(g, c, LAnd, a, Contract(Contract(p, a.A), a.B))
    case cuho.Or:
        p0 := Contract(InvOr(d.Prem[0], a, 0), a.A)
        p1 := Contract(InvOr(d.Prem[1], a, 1), a.B)
        return mk(g, c, LOr, a, p0, p1)
    }
    p0 := Contract(d.Prem[0], a)               // Γ', A → B ⇒ A
    p1 := Contract(InvImpL(d.Prem[1], a), a.B) // Γ', B ⇒ C
    return mk(g, c, LImp, a, p0, p1)
}
```

Daraltmanın ispatı, terslenmelerin yükseklik koruyan olmasına ihtiyaç duyar: tümevarım hipotezi terslenmiş türetime ancak bu türetim öncülden daha yüksek olmadığı için uygulanır. Aynısı Hauptsatz'ın ispatında da geçerli olacaktır.

## Kesme kuralı

::: definition def:cutel-cut (Kesme)
Şu kurala **kesme kuralı** (cut rule) denir:
$$ \dfrac{\Gamma \Rightarrow D \qquad \Gamma, D \Rightarrow C}{\Gamma \Rightarrow C}\ \mathrm{Cut} $$
Burada $\Gamma$ herhangi bir çoklu küme, $D$ ve $C$ herhangi birer formüldür. $D$ formülüne *kesme formülü* denir. Kesme kuralı eklenmiş LJ'ye LJ + Cut hesabı denir.
:::

Kesme, bir matematikçinin bir lemmayı kullanma biçimidir: $D$'yi $\Gamma$'dan ispatlayın, sonra $C$'yi ispatlamak için $D$'yi $\Gamma$ ile birlikte kullanın. Sekuentlerin okunuşu bakımından sağlamdır ve türetimleri kısaltan kuraldır. Aynı zamanda alt formül özelliğini bozan tek kuraldır: kesme formülü $D$ sonuçta yer almaz. Bu yüzden kesmeyi aşağıdan yukarı okuyan bir arama, onu sonsuz sayıda formül arasından tahmin etmek zorunda kalırdı. @sec:cutel-hauptsatz kısmındaki Gentzen'in Hauptsatz'ı, kesme kuralının LJ'de kabul edilebilir olduğunu söyler. Önce @sec:cutel-translation kısmı, doğal çıkarımın eleme kurallarının kesmelere dönüştüğünü gösterir.

::: check chk:cutel-structural
1. @sec:cutel-sequents kısmındaki $p \wedge q \Rightarrow q \wedge p$ türetimine $r$ ile zayıflatma uygulayın. Ne değişir?
2. $p \to q, p \Rightarrow q$ için bir türetim bulun ve onu @prop:cutel-inversion önermesinin 3. maddesiyle tersleyin. Hangi sekuenti elde edersiniz?
3. @thm:cutel-admissible ispatı neden @prop:cutel-inversion önermesinin 3. maddesine ihtiyaç duyar da $\mathrm{L}{\to}$ kuralının sol öncülü için bir biçimine ihtiyaç duymaz?
:::
