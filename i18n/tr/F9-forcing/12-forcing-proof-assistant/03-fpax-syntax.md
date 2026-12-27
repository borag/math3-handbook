---
title: Veri olarak formüller ve ispatlar
source: content/F9-forcing/12-forcing-proof-assistant/03-fpax-syntax.md
source_hash: "6ed967be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çiftleme aksiyomunu, yani $\forall x\, \forall y\, \exists z\, \forall w\, (w \in z \leftrightarrow w = x \vee w = y)$ formülünü alın ve onu harfsiz yazın. Niceleyicileri dıştan başlayarak numaralandırırız: birincisi $0$ değişkenini, sonraki $1$ değişkenini bağlar. O zaman aksiyom $\forall\, \forall\, \exists\, \forall\, (3 \in 2 \leftrightarrow 3 = 0 \vee 3 = 1)$ olur. Hiçbir şey kaybolmaz. Formül artık yapraklarında sayılar bulunan sonlu bir ağaçtır ve bir program onu saklayabilir, karşılaştırabilir ve işaretlerini sayabilir.

## Formül bir terimdir

Lean'e çiftlemeyi anlatmanın iki yolu vardır. Birinci yolda programın bir cümlesini yazarız: `ZFSet` tipindeki bütün $x$ ve $y$ için bu özelliği taşıyan bir $z$ vardır. Bu ispatlanabilir ama program “kaç niceleyicisi var?” diye soramaz.

İkinci yolda bir *formüller tipi* tanımlarız ve $2$ nasıl $\mathbb{N}$ tipinin bir terimiyse, çiftleme aksiyomu da bu tipin bir terimi olur. Buna mantığın bir **derin gömme**si (deep embedding) denir. Buna ihtiyacımız var, çünkü “CH'nin ispatı yoktur” cümlesi nesneler olarak formüllerden ve ispatlardan söz eder.

Mathlib'de her birinci mertebeden dil için bir formüller tipi vardır. Çiftleme aksiyomu orada şöyledir.

```lean
open FirstOrder Language

inductive MemRel : ℕ → Type
  | mem : MemRel 2

def setLang : Language := ⟨fun _ => Empty, MemRel⟩

abbrev F (n : ℕ) := setLang.BoundedFormula Empty n

def v {n : ℕ} (i : Fin n) : setLang.Term (Empty ⊕ Fin n) := .var (.inr i)

def mem {n : ℕ} (i j : Fin n) : F n :=
  Relations.boundedFormula₂ (L := setLang) MemRel.mem (v i) (v j)

def pairing : setLang.Sentence :=
  ∀' ∀' ∃' ∀' (mem 3 2 ⇔ ((v 3 =' v 0) ⊔ (v 3 =' v 1)) : F 4)
```

`setLang` dilinin hiç fonksiyon işareti yoktur, iki yerli bir bağıntı işareti vardır. `F n`, içinde $0, \dots, n-1$ değişkenlerinin serbest olabildiği formüllerin tipidir. `∀'` gibi küçük bir çizgi taşıyan işaretler formül kurar. Doğruluk hakkında hiçbir şey söylemezler.

Doğruluğun kendi tanımı vardır. Mathlib'de `M ⊨ φ`, `M` yapısının `φ` formülünü sağladığını, @def:fol-satisfaction içindeki özyineleme ile söyler. `ZFSet ⊨ pairing` önermesini ispatlamak için bu tanımı açın ve `ZFSet` içindeki çiftler hakkındaki teoremi kullanın.

## İspat da bir terimdir

Mathlib'de olmayan şey, bir türetimler tipidir. Kaynağının 4.36.0 sürümünde 25 Aralık 2026'da arama yaptık. Formüller, doğruluk, teoriler ve kompaktlık teoremi var, kalkülüs ise yok. Bu yüzden bir tane yazıyoruz. Kısa tutmak için yalnızca $\bot$, $\in$, $=$, $\to$ ve $\forall$ işaretlerini alıyoruz. Diğerleri kısaltmadır: $\neg \varphi$, $\varphi \to \bot$ demektir; $\exists x\, \varphi$, $\neg \forall x\, \neg \varphi$ demektir; $\varphi \wedge \psi$ de $\neg(\varphi \to \neg \psi)$ demektir.

```lean
inductive Fml : ℕ → Type
  | fls {n} : Fml n
  | mem {n} (i j : Fin n) : Fml n
  | eq {n} (i j : Fin n) : Fml n
  | imp {n} (φ ψ : Fml n) : Fml n
  | all {n} (φ : Fml (n + 1)) : Fml n
```

Burada değişkenleri, Lean 3'teki projenin yaptığı gibi, *içten* başlayarak sayıyoruz: bir niceleyicinin arkasında yeni değişkenin numarası $0$'dır ve eskilerin numaraları birer artar.

Formüllerden oluşan bir $\Gamma$ kümesinden türetim sekiz kural kullanır. $\Gamma \vdash \varphi$ yazarız ve $\Gamma \cup \{\varphi\}$ yerine $\Gamma, \varphi$ yazarız; yani $\Gamma, \varphi$ bu birleşimi gösterir.

| kural | eğer | o zaman |
|---|---|---|
| ax | $\varphi \in \Gamma$ | $\Gamma \vdash \varphi$ |
| impI | $\Gamma, \varphi \vdash \psi$ | $\Gamma \vdash \varphi \to \psi$ |
| impE | $\Gamma \vdash \varphi \to \psi$ ve $\Gamma \vdash \varphi$ | $\Gamma \vdash \psi$ |
| raa | $\Gamma, \neg \varphi \vdash \bot$ | $\Gamma \vdash \varphi$ |
| allI | $\Gamma \vdash \varphi(x)$, yeni bir $x$ değişkeni için | $\Gamma \vdash \forall x\, \varphi(x)$ |
| allE | $\Gamma \vdash \forall x\, \varphi(x)$ | $\Gamma \vdash \varphi(y)$ |
| eqI | | $\Gamma \vdash x = x$ |
| eqE | $\Gamma \vdash x = y$ ve $\Gamma \vdash \varphi(x)$ | $\Gamma \vdash \varphi(y)$ |

Dilin değişkenlerden başka terimi yoktur, bu yüzden allE, $\varphi$ içine bir $y$ değişkeni koyar. Lean'de tablo, sekiz satırlı tek bir tanımdır. $\to$ ve $\forall$ içeren dört satır aşağıdadır; tam metin, çözümlerde, aşağıdaki son sorunun cevabıyla birliktedir.

```lean
  | impI {n} {Γ : Set (Fml n)} {φ ψ} : Prf (insert φ Γ) ψ → Prf Γ (imp φ ψ)
  | impE {n} {Γ : Set (Fml n)} {φ ψ} : Prf Γ (imp φ ψ) → Prf Γ φ → Prf Γ ψ
  | allI {n} {Γ : Set (Fml n)} {φ} : Prf (map Fin.succ '' Γ) φ → Prf Γ (all φ)
  | allE {n} {Γ : Set (Fml n)} {φ} (i) : Prf Γ (all φ) → Prf Γ (inst φ i)
```

`allI` satırında $\Gamma$ kümesi bir numara yukarı kaydırılır, bu yüzden $0$ değişkeni onun hiçbir formülünde geçmez. Bu, kitaplardaki “$x$ yenidir” koşulunun, yani @def:fnd-eigenvariable içindeki koşulun, aritmetik olarak yazılmış hâlidir. `allE` satırında `inst φ i`, $0$ yerine $i$ değişkeni konmuş $\varphi$ formülüdür. F2'deki kalkülüsün daha çok kuralı vardır, çünkü daha çok işareti vardır. Yukarıdaki kısaltmalar için bu kurallar sekiz kuraldan türetilebilir. Bir fark vardır: serbest değişken olmadan bizim kurallarımız bir şeyin var olduğunu ispatlamaz. ZFC'nin aksiyomları bunu söyler, bu yüzden ZFC için hiçbir şey değişmez.

::: example ex:fpax-derivation (Hiçbir küme bütün kümeleri içermez)
Hiçbir kümenin kendisinin elemanı olmadığını varsayalım. O zaman hiçbir küme bütün kümeleri içermez: $\forall x\, \neg\, x \in x \ \vdash\ \forall x\, \neg \forall y\; y \in x$. @fig:fpax-syntax türetimi bir ağaç olarak gösterir. $x$'i sabit tutalım ve $\forall y\; y \in x$ olduğunu varsayalım. Bunda $y = x$ alın ve $x \in x$ elde edin. Aksiyom $\neg\, x \in x$ verir, bu bir çelişkidir. Lean'de ispat, ağacın biçimini taşıyan tek bir terimdir. `mem 0 1` içinde $0$ sayısı $y$'dir, $1$ ise $x$'tir.

```lean
theorem no_universal_set :
    Prf (n := 0) {all (neg (mem 0 0))} (all (neg (all (mem 0 1)))) :=
  .allI (.impI (.impE
    (.allE (φ := neg (mem 0 0)) 0 (.ax (.inr ⟨_, rfl, rfl⟩)))
    (.allE (φ := mem 0 1) 0 (.ax (.inl rfl)))))
```
:::

::: figure fig:fpax-syntax {fig=f9-fpax-syntax width=0.9}
@ex:fpax-derivation içindeki türetim. Yapraklar üstte, sonuç alttadır. Her kutunun kuralı sağındadır. Boyalı formüller, hipotez olarak kullandığımız iki formüldür: aksiyom ve impI kuralının kaldırdığı formül.
:::

## Bağımsızlığın ifadesi

::: definition def:fpax-independence-statement (Bağımsız cümle)
$T$ bir cümleler kümesi ve $\varphi$ bir cümle olsun. $T$'den $\varphi$'nin bir türetimi yoksa ve $T$'den $\neg \varphi$'nin bir türetimi yoksa, $\varphi$ cümlesi $T$'den *bağımsızdır*.
:::

```lean
def Independent (T : Set (Fml 0)) (φ : Fml 0) : Prop :=
  ¬ Prf T φ ∧ ¬ Prf T (neg φ)
```

İspat asistanının göstermesi gereken teorem `Independent ZFC CH` teoremidir. Tam bir ifade için iki tanım daha gerekir: `ZFC : Set (Fml 0)` kümesi ve `CH : Fml 0` cümlesi. Küme sonsuzdur ama tanımı kısadır. Ayırma şeması, bir formül alıp bir cümle veren bir *fonksiyondur* ve küme onun bütün değerlerini içerir. Lean 3'te bu satır `theorem independence_of_CH : independent ZFC CH_f` biçimindedir ve bu iki tanım `zfc.lean` ve `zfc_expanded.lean` dosyalarındadır.

Mathlib'de bulunan parçalarla başka bir teorem ifade edebilirdik: CH, ZFC'nin bazı modellerinde doğrudur, bazılarında ise yanlıştır. Tamlık teoremi (@thm:henk-completeness) gereğince bu aynı şeyi söyler ama bunun için bu teoremi bilmeniz gerekir.

Bir türetimin olmadığı nasıl ispatlanır? Sağlamlık ile. Her kural doğru formüllerden doğru formüllere götürüyorsa, $T$'den bir türetim, $T$'nin doğru olduğu her yerde doğru olan bir formül verir (@thm:fnd-soundness). Bu yüzden $T$'nin doğru ve $\varphi$'nin yanlış olduğu bir yapı yeterlidir (@cor:fnd-countermodel). Kısım 12.5 sağlamlığı yeniden, bu kez “doğru” ve “yanlış” yerine bir Boole cebirindeki değerlerle ispatlar.

::: check chk:fpax-syntax
1. $\exists x\, \forall y\, \neg\, y \in x$ formülünü sayılarla, bir kez dıştan, bir kez de içten sayarak yazın.
2. `Fml`, ZFC'nin formüllerini betimleyecekse, neden “formüllerin her sonsuz listesi için bir formül” diye bir kuralı olamaz?
3. allI kuralının, $x$'in yeni olması koşulunu unuttuğunu varsayın. O zaman $\{x \in x\}$ kümesinden hangi formül türetilebilir ve bu neden yanlıştır?
4. Kuralların tam Lean metnini çözümlerde bulun. Hangi satır, bir formülün kendisinden türetilebildiğini söyler?
:::
