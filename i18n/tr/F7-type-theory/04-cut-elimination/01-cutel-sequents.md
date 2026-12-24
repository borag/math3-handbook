---
title: Sekuentler
source: content/F7-type-theory/04-cut-elimination/01-cutel-sequents.md
source_hash: "8906e8e0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğal çıkarımda bir eleme bir formülü yukarıdan parçalar: ${\wedge}\mathrm{E}$ kuralı, büyük olabilen bir $A \wedge B$ türetiminden $A$'yı türetir. Gentzen, her kuralın bir formül kurduğu bir hesap istedi. Girişleri tuttu ve elemeleri, bir varsayımda bir bağlaç getiren kurallara dönüştürdü. Bu yüzden bir türetim satırının varsayımlarını listelemesi gerekir ve böyle bir satır bir sekuenttir.

## Sekuentler ve LJ kuralları

Formüller Bölüm 3'tekilerdir: $p$, $q$, $r$, ... atomları, $\bot$ formülü ve $A \wedge B$, $A \vee B$, $A \to B$ formülleri. $\neg A$, $A \to \bot$ için kısa yazımdır.

::: definition def:cutel-sequent (Sekuent)
Formüllerden oluşan sonlu bir $\Gamma$ çoklu kümesi (*sol tarafı*) ile bir $C$ formülünün (*sağ tarafı*) oluşturduğu $\Gamma \Rightarrow C$ ikilisine **sekuent** (sequent) denir. Bunu “$\Gamma$'nın formülleri $C$'yi verir” diye okuruz. $A$'nın bir kopyası daha eklenmiş $\Gamma$ için $\Gamma, A$ yazarız. İki çoklu kümenin kopyaları toplanmış birleşimi için $\Gamma, \Delta$ yazarız. Sol tarafı boş olan bir sekuent için $\Rightarrow C$ yazarız.
:::

::: lean def:cutel-sequent
:::

Çoklu küme, bir elemanın birden fazla kez bulunabildiği bir kümedir: $p, q, p$ içindeki sıra sayılmaz ama $p$'nin iki kopyası sayılır. Bu yüzden $p, q, p \Rightarrow r$ ile $q, p, p \Rightarrow r$ aynı sekuenttir, $p, q \Rightarrow r$ ise başka bir sekuenttir.

::: definition def:cutel-lj (LJ hesabı)
LJ **sekuent hesabı**nın (sequent calculus) kuralları şunlardır. Burada $p$ bir atom, $\Gamma$ herhangi bir çoklu küme ve $A$, $B$, $C$ herhangi formüllerdir:
$$ \dfrac{}{\Gamma, p \Rightarrow p}\ \mathrm{Ax} \qquad \dfrac{}{\Gamma, \bot \Rightarrow C}\ \mathrm{L}{\bot} $$
$$ \dfrac{\Gamma \Rightarrow A \quad \Gamma \Rightarrow B}{\Gamma \Rightarrow A \wedge B}\ \mathrm{R}{\wedge} \qquad \dfrac{\Gamma, A, B \Rightarrow C}{\Gamma, A \wedge B \Rightarrow C}\ \mathrm{L}{\wedge} $$
$$ \dfrac{\Gamma \Rightarrow A}{\Gamma \Rightarrow A \vee B}\ \mathrm{R}{\vee}_1 \qquad \dfrac{\Gamma \Rightarrow B}{\Gamma \Rightarrow A \vee B}\ \mathrm{R}{\vee}_2 \qquad \dfrac{\Gamma, A \Rightarrow C \quad \Gamma, B \Rightarrow C}{\Gamma, A \vee B \Rightarrow C}\ \mathrm{L}{\vee} $$
$$ \dfrac{\Gamma, A \Rightarrow B}{\Gamma \Rightarrow A \to B}\ \mathrm{R}{\to} \qquad \dfrac{\Gamma, A \to B \Rightarrow A \quad \Gamma, B \Rightarrow C}{\Gamma, A \to B \Rightarrow C}\ \mathrm{L}{\to} $$
Çizginin üstündeki sekuentler *öncüller*, altındaki ise *sonuçtur*. Bir sol kuralda sonuçtaki $A \wedge B$, $A \vee B$ ya da $A \to B$ formülü *esas formüldür* ve kural onun *üzerinde işler*. Bir sağ kuralda sonucun sağ tarafı esastır. $\Gamma$ çoklu kümesi *bağlamdır*. *Türetim*, her sekuentin ve onun hemen üstündeki sekuentlerin bir kuralın örneği olduğu sonlu bir sekuent ağacıdır. Türetim, kökündeki sekuentin, yani *son sekuentin* türetimidir. Bir sekuentin bir türetimi varsa sekuent *LJ'de türetilebilirdir*.
:::

::: lean def:cutel-lj
:::

Sağ kurallar, varsayımları sola yazılmış olarak doğal çıkarımın giriş kurallarıdır. Sol kurallar elemelerin işini yapar. $\mathrm{L}{\wedge}$ kuralı, $A$ ve $B$'den çıkan her şeyin $A \wedge B$'den de çıktığını söyler. $\mathrm{L}{\to}$ ise $\Gamma$, $A$'yı veriyorsa $A \to B$'nin yerine $B$ konabileceğini söyler. $\mathrm{L}{\to}$'nun sol öncülü $A \to B$'yi tutar ve başka hiçbir öncül esas formülünü tutmaz. Bunun bir arama için neden önemli olduğunu @sec:cutel-g4ip gösterir.

Gentzen'in kendi LJ'sinde sol tarafa bir formül ekleyen, onun ikinci kopyasını çıkaran ya da formüllerin sırasını değiştiren kurallar da vardı [@gentzen1935]. Burada sıra ortadan kalkmıştır, çünkü $\Gamma$ bir çoklu kümedir. Diğer ikisinin kural olmadan yapılabileceğini @sec:cutel-structural gösterir. Hesabın bu biçimi Kleene'nin G3 hesabına dayanır [@kleene1952] ve [@troelstra2000] içinde G3ip diye adlandırılır. Biz ona LJ adını veriyoruz.

İşte $p \wedge q \Rightarrow q \wedge p$ sekuentinin bir türetimi:
$$ \dfrac{\dfrac{\dfrac{}{p, q \Rightarrow q}\ \mathrm{Ax} \qquad \dfrac{}{p, q \Rightarrow p}\ \mathrm{Ax}}{p, q \Rightarrow q \wedge p}\ \mathrm{R}{\wedge}}{p \wedge q \Rightarrow q \wedge p}\ \mathrm{L}{\wedge} $$
Aşağıdan yukarıya okunduğunda bu bir aramadır. $p \wedge q \Rightarrow q \wedge p$ sekuenti yalnızca $p \wedge q$ üzerindeki $\mathrm{L}{\wedge}$ ile ya da $\mathrm{R}{\wedge}$ ile bitebilir ve her iki kural da hangi öncüllerin aranacağını söyler. LJ'nin bir kuralının öncülündeki her formül, sonucunun bir formülünün alt formülüdür, bu yüzden arama hiçbir zaman bir formül tahmin etmek zorunda kalmaz. Bunun sonuçlarını @sec:cutel-consequences çıkarır.

::: definition def:cutel-height (Yükseklik ve boyut)
Bir türetimin *yüksekliği*, en uzun dalındaki kural sayısıdır; *boyutu* ise kurallarının sayısıdır. Tek başına bir $\mathrm{Ax}$ ya da $\mathrm{L}{\bot}$ aksiyomunun yüksekliği $1$, boyutu $1$'dir.
:::

::: lean def:cutel-height
:::

Yukarıdaki türetimin yüksekliği $3$, boyutu $4$'tür. Bu bölümün ispatları yükseklik üzerinde tümevarımla yapılır. Bir kuralın öncülünün türetimi sonucunkinden daha küçük yükseklikli olduğundan bu, F2'deki türetimler üzerinde tümevarımın (@lem:pnd-induction-derivations) başka bir biçimidir.

Aksiyom bir atom ister. Bileşik bir $A$ ile $\Gamma, A \Rightarrow A$ sekuenti yine de türetilebilirdir ve türetim $A$'yı iki tarafta da parçalar.

::: lemma lem:cutel-identity (Özdeşlik)
Her $\Gamma$ çoklu kümesi ve $A$ formülü için $\Gamma, A \Rightarrow A$ sekuenti LJ'de türetilebilirdir.
:::

::: proof
$A$ üzerinde tümevarımla. $A$ bir atomsa $\mathrm{Ax}$, $A = \bot$ ise $\mathrm{L}{\bot}$ kullanılır. $A = B \wedge C$ ise tümevarım hipotezi $\Gamma, C, B \Rightarrow B$ ve $\Gamma, B, C \Rightarrow C$ verir. $\mathrm{R}{\wedge}$, $\Gamma, B, C \Rightarrow B \wedge C$ verir ve $\mathrm{L}{\wedge}$, $\Gamma, B \wedge C \Rightarrow B \wedge C$ verir. $A = B \vee C$ ise tümevarım hipotezi $\Gamma, B \Rightarrow B$ ve $\Gamma, C \Rightarrow C$ verir. $\mathrm{R}{\vee}_1$, $\mathrm{R}{\vee}_2$ ve sonra $\mathrm{L}{\vee}$, $\Gamma, B \vee C \Rightarrow B \vee C$ verir. $A = B \to C$ ise tümevarım hipotezi $\Gamma, B \to C, B \Rightarrow B$ ve $\Gamma, B, C \Rightarrow C$ verir. Bunlar, sonucu $\Gamma, B \to C, B \Rightarrow C$ olan $\mathrm{L}{\to}$ kuralının öncülleridir. $\mathrm{R}{\to}$ ise $\Gamma, B \to C \Rightarrow B \to C$ verir.
:::

::: lean lem:cutel-identity
:::

Paketin `Id` fonksiyonu bu türetimi kurar.

## Türetimler için bir denetleyici

`examples/F7/seq` paketi, `examples/F7/cuho` içindeki formülleri kullanır. Bir `Sequent` çoklu küme olarak ele aldığı bir `Gamma` dilimine ve bir `C` formülüne sahiptir. Bir `Deriv` ise son sekuentine, son kuralının adına, esas formüle (@sec:cutel-structural içindeki kesme için kesme formülü) ve öncüllerinin türetimlerine sahiptir.

::: algorithm alg:cutel-lj (LJ'de bir türetimi denetleme) {lean="none: Lean checks derivations by their types, so a checker for raw derivation trees is not written"}
Girdi: bir $d$ türetimi. Çıktı: $d$'nin her adımı LJ'nin bir kuralının örneğiyse hiçbir şey, değilse nedeniyle birlikte örnek olmayan bir adım. Bir kuralın öncülleri kuraldan önce denetlenir, bu yüzden bildirilen adımın üstündeki adımlar doğrudur.

1. $d$'nin öncüllerinin türetimlerini denetleyin. Biri başarısız olursa onun başarısızlığını döndürün.
2. $d$'nin son kuralının öncül sayısının doğru olduğunu denetleyin.
3. $\mathrm{Ax}$ için sağ tarafın sol tarafın bir atomu olduğunu, $\mathrm{L}{\bot}$ için $\bot$'nin solda olduğunu denetleyin. Bir sağ kural için sağ tarafın kuralın bağlacına sahip olduğunu ve her öncülün kuralın istediği sekuent olduğunu denetleyin. Sol taraflar çoklu küme olarak karşılaştırılır. Bir sol kural için esas formülün solda ve kuralın bağlacıyla bulunduğunu denetleyin, bir kopyasını çıkarın ve öncülleri aynı biçimde karşılaştırın.
:::

`Check` fonksiyonu, her adımın öncüllerinden sonra `checkStep` fonksiyonunu uygular. İşte sol kuralların ve kesmenin durumları. Burada `left` esas formülü denetler ve sol taraftan çıkarır, `prem` bir öncülü bir sekuentle karşılaştırır ve `bad` hatayı verir:

```go file=examples/F7/seq/seq.go region=cutel-check
case LAnd:
    rest, ok := left(cuho.And)
    if !ok || !prem(0, with(rest, d.Main.A, d.Main.B), c) {
        return bad("the premise is not Γ, A, B ⇒ C")
    }
case LOr:
    rest, ok := left(cuho.Or)
    if !ok || !prem(0, with(rest, d.Main.A), c) || !prem(1, with(rest, d.Main.B), c) {
        return bad("the premises are not Γ, A ⇒ C and Γ, B ⇒ C")
    }
case LImp:
    rest, ok := left(cuho.Imp)
    if !ok || !prem(0, g, d.Main.A) || !prem(1, with(rest, d.Main.B), c) {
        return bad("the premises are not Γ, A → B ⇒ A and Γ, B ⇒ C")
    }
case Cut:
    if d.Main == nil || !prem(0, g, d.Main) || !prem(1, with(g, d.Main), c) {
        return bad("the premises are not Γ ⇒ D and Γ, D ⇒ C")
    }
```

`Show` fonksiyonu bir türetimi son sekuentten yukarı doğru, her satırda bir kural olacak biçimde ve bir kuralın öncüllerini altında girintili olarak yazdırır. Paketin `ExampleCheck` örneği yukarıdaki türetimi kurar, denetler, sonra sağdaki aksiyomu $q \Rightarrow p$ olduğunu ileri süren bir adımla değiştirir:

```text
L∧   p ∧ q ⇒ q ∧ p
  R∧   p, q ⇒ q ∧ p
    Ax   p, q ⇒ q
    Ax   p, q ⇒ p
<nil>
Ax at q ⇒ p: the right side is not an atom of the left side
```

İlk denetim hata döndürmez ve Go bunu `<nil>` olarak yazdırır. İkincisi en üstte başarısız olur, çünkü denetleyici önce öncülleri sınar.

::: check chk:cutel-sequents
1. LJ'de $\Rightarrow p \to (q \to p)$ için bir türetim verin.
2. $p \vee q \Rightarrow q \vee p$ türetimini LJ'nin hangi kuralları bitirebilir? Bunlardan hangileri bir türetime götürür?
3. $p, p \Rightarrow q \wedge p$ ile $p \Rightarrow q \wedge p$ aynı sekuent midir? Bunlardan herhangi biri türetilebilir mi?
:::
