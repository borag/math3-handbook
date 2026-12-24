---
title: "Gödel'in T sistemi"
source: content/F7-type-theory/08-inductive-types/01-indt-system-t.md
source_hash: "525e5434"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, basit tipli λ-hesabına doğal sayıları ve bir özyineleyici ekleyen bir hesapla sona erdi (@sec:stlc-expressive). Gödel bu hesabı 1958'de aritmetiği yorumlamak için kullandı [@godel1958]. Hesabın özyineleyicisi, @sec:indt-recursor kısmındaki şemanın ℕ durumudur ve motifi sayıya bağlı değildir.

::: definition def:indt-system-t (T sistemi)
Şu sisteme **T sistemi** (System T) denir: tipleri $\mathbb{N}$ ve $A$ ile $B$ tipleri için $A \to B$ tipleridir. Terimleri, Church tarzındaki basit tipli λ-hesabının terimleridir; buna $0$ ve $S$ sabitleri ile her $A$ tipi için bir $R_A$ özyineleyicisi eklenir. Yeni kurallar şunlardır:
$$ \frac{}{\Gamma \vdash 0 : \mathbb{N}} \qquad \frac{\Gamma \vdash n : \mathbb{N}}{\Gamma \vdash S\,n : \mathbb{N}} \qquad \frac{\Gamma \vdash a : A \quad \Gamma \vdash g : \mathbb{N} \to A \to A \quad \Gamma \vdash n : \mathbb{N}}{\Gamma \vdash R_A\,a\,g\,n : A} $$
$S$ ve $R_A$ sabitleri her zaman bütün argümanlarıyla yazılır. β-adımının yanında özyineleyici için iki adım daha vardır:
$$ R_A\,a\,g\,0 \to a, \qquad R_A\,a\,g\,(S\,n) \to g\,n\,(R_A\,a\,g\,n). $$
$\underline{k}$ sayı terimi, $k$ tane $S$ simgesiyle $S(S(\cdots(S\,0)))$ terimidir.
:::

::: lean def:indt-system-t
:::

Özyineleyici, her tipte ilkel özyinelemedir. Bir sayı teriminde her $S$ için bir kez açılır ve sonuç, $g$'nin o kadar çok kez uygulanmasıdır (@fig:indt-system-t). Öncel $\mathit{pred} = \lambda n{:}\mathbb{N}.R_{\mathbb{N}}\,0\,(\lambda k{:}\mathbb{N}.\lambda r{:}\mathbb{N}.k)\,n$ ile verilir; toplama ve çarpma @exr:indt-add-mul alıştırmasındadır. $\mathbb{N} \to \mathbb{N}$ tipindeki bir özyineleyici, ilkel özyinelemeli olmayan Ackermann fonksiyonunu tanımlar, çünkü $m + 1$ numaralı satır, $m$ numaralı satırın yinelenmesidir:
$$ \mathit{ack} = \lambda m{:}\mathbb{N}.R_{\mathbb{N} \to \mathbb{N}}\,(\lambda n{:}\mathbb{N}.S\,n)\,(\lambda k{:}\mathbb{N}.\lambda f{:}\mathbb{N} \to \mathbb{N}.\lambda n{:}\mathbb{N}.R_{\mathbb{N}}\,(f\,\underline{1})\,(\lambda j{:}\mathbb{N}.\lambda r{:}\mathbb{N}.f\,r)\,n)\,m. $$

::: figure fig:indt-system-t {fig=f7-indt-system-t width=1.0}
T sisteminin özyineleyicisinin 3 sayı terimi üzerinde, $a$ ve $g$ serbest değişkenleriyle işleyişi. İlk üç adımın her biri $R$'nin argümanından bir $S$ siler ve bir $g$ ekler. Dördüncü adım $R\,a\,g\,\underline{0}$ terimini $a$ ile değiştirir ve `ExampleNormalize` çıktısındaki gibi $g\,\underline{2}\,(g\,\underline{1}\,(g\,\underline{0}\,a))$ elde edilir.
:::

`examples/F7/indt` içindeki değerlendirici bu terimleri okur, tiplerini denetler ve indirger. Kökteki adımı, hesabın tanımının aynısıdır:

```go file=examples/F7/indt/systemt.go region=indt-system-t
// Contract does the step at the root of m, if m is a redex, and names it.
func Contract(m *Term) (*Term, string, bool) {
    switch {
    case m.Kind == TApp && m.M.Kind == TLam: // (λx:A.b) n → b[x := n]
        return subst(m.M.Name, m.N, m.M.M), "β", true
    case m.Kind == TRec && m.K.Kind == TZero: // R a g 0 → a
        return m.M, "ι", true
    case m.Kind == TRec && m.K.Kind == TSucc: // R a g (S n) → g n (R a g n)
        n := m.K.M
        r := &Term{Kind: TRec, M: m.M, N: m.N, K: n}
        return &Term{Kind: TApp, M: &Term{Kind: TApp, M: m.N, N: n}, N: r}, "ι", true
    }
    return nil, "", false
}
```

`Step`, kökte bir redeks varsa onu daraltır; yoksa içeride adım atar ve $R_A\,a\,g\,n$ teriminde önce $n$ içinde ilerler. `ExampleNormalize_counts` her terimin tipini, değerini ve adımlarını verir:

```text
pred 3   : N = 2     3 β   1 ι
ack 2 2  : N = 7    47 β  31 ι
ack 3 1  : N = 13  176 β 117 ι
```

Lean'de $R_A$ özyineleyicisi, `fun _ => A` motifiyle `Nat.rec`'tir ve çekirdek onunla hesap yapar:

```lean
def predT (n : Nat) : Nat := Nat.rec (motive := fun _ => Nat) 0 (fun k _ => k) n
def ackT (m : Nat) : Nat → Nat :=
  Nat.rec (motive := fun _ => Nat → Nat) (fun n => n + 1)
    (fun _ f n => Nat.rec (motive := fun _ => Nat) (f 1) (fun _ r => f r) n) m
example : predT 3 = 2 := rfl
example : ackT 2 2 = 7 := rfl
```

## Normalleşme

Tait, Bölüm 2'deki yöntemini bu hesap için ortaya koydu [@tait1967]. İspat için özyineleyiciyle ilgili tek bir yeni olgu gerekir; @thm:stlc-tait ispatının geri kalanı olduğu gibi kalır.

::: theorem thm:indt-system-t-sn (T sisteminin güçlü normalleşmesi) {lean="none: the proof by reducibility for the recursor of System T is long"}
T sisteminin her tipli terimi güçlü normalleşendir.
:::

::: proof
$\mathrm{Red}_{\mathbb{N}} = \mathrm{SN}$ alın ve $\mathrm{Red}_{A \to B}$ kümesini @def:stlc-reducible tanımındaki gibi alın. Bir terim soyutlama, $0$ ya da $S\,n$ değilse ona nötr terim deyin. Bir nötr terim bir argümana uygulandığında yeni bir redeks oluşmaz, çünkü $R_A$ her zaman üç argümanıyla birlikte yazılır. Bu yüzden CR1, CR2 ve CR3 @prop:stlc-reducible-sn ispatıyla geçerlidir.

König lemması gereğince $n \in \mathrm{SN}$ olan bir terimin sonlu sayıda indirgenmiş terimi vardır, çünkü indirgeme ağacı sonlu dallanır ve sonsuz yolu yoktur. $\ell(n)$, $n$'nin bir indirgenmişinin başında bulunan $S$ simgelerinin en büyük sayısı olsun. $n \to n'$ ise $\ell(n') \le \ell(n)$ olur ve $\ell(m) < \ell(S\,m)$ olur.

Yeni olgu şudur: $a \in \mathrm{Red}_A$, $g \in \mathrm{Red}_{\mathbb{N} \to A \to A}$ ve $n \in \mathrm{SN}$ için $R_A\,a\,g\,n \in \mathrm{Red}_A$. $(\ell(n), \nu(a) + \nu(g) + \nu(n))$ ikilisi üzerinde sözlük sırasıyla tümevarım kullanın; burada $\nu(M)$, Bölüm 2'deki gibi $M$'nin en uzun indirgemesinin uzunluğudur. Terim nötrdür, bu yüzden CR3 gereğince her tek adımlık indirgenmişinin $\mathrm{Red}_A$ içinde olması yeter. $a$, $g$ ya da $n$ içindeki bir adım, CR2 gereğince onları indirgenebilir tutar, $\ell(n)$'yi yükseltmez ve toplamı düşürür. $n = 0$ ise kökteki adım $a \in \mathrm{Red}_A$ sonucunu verir. $n = S\,m$ ise $g\,m\,(R_A\,a\,g\,m)$ sonucunu verir. Burada $m \in \mathrm{SN}$ ve $\ell(m) < \ell(n)$ olduğundan tümevarım hipotezi gereğince $R_A\,a\,g\,m \in \mathrm{Red}_A$ olur. Sonra oklarda $\mathrm{Red}$ tanımı gereğince $g\,m\,(R_A\,a\,g\,m) \in \mathrm{Red}_A$ olur. Bu durumda ilk bileşen gerekir, çünkü $\nu(m) = \nu(S\,m)$.

@thm:stlc-tait ispatı bundan sonra, tipli $M : A$ ve indirgenebilir $\vec{N}$ için $M[\vec{x} := \vec{N}] \in \mathrm{Red}_A$ olduğunu gösterir. $0$, $S\,n$ ve $R_A\,a\,g\,n$ yeni durumları, yukarıdaki olgudan ve $n \in \mathrm{SN}$ için $0, S\,n \in \mathrm{SN}$ olmasından gelir. Sonra $\vec{N} = \vec{x}$ ile CR1 teoremi verir.
:::

Aynı argüman @exr:stlc-tait1967 alıştırması olarak da yer alır. İspat, her tip için bir tane olmak üzere $\mathrm{Red}_A$ kümeleri hakkında formüller üzerinde tümevarım kullanır ve birinci mertebeden aritmetiğin hiçbir tümevarımı bütün tipleri kapsamaz. T sisteminin tanımladığı fonksiyonlar bu bedelle uyuşur.

::: theorem thm:indt-system-t-pa (Gödel) {lean="none: the statement needs Peano arithmetic and provable totality, which are not defined in Lean"}
Bir $f : \mathbb{N}^k \to \mathbb{N}$ fonksiyonu ancak ve ancak Peano aritmetiğinde ispatlanabilir biçimde tam ise $\mathbb{N} \to \cdots \to \mathbb{N} \to \mathbb{N}$ tipindeki kapalı bir T sistemi terimiyle tanımlanır. Bu, grafiğini tanımlayan ve Peano aritmetiğinin $\forall \vec{x}\,\exists y\,\varphi(\vec{x}, y)$ önermesini ispatladığı bir $\Sigma_1$ formülü $\varphi(\vec{x}, y)$ bulunması demektir.
:::

Teorem ispatsız verilmiştir [@godel1958; @girard1989]. Bir yön, $\forall \vec{x}\,\exists y\,\varphi$ ispatını $y$'yi hesaplayan bir terime çeviren Gödel'in Dialectica yorumudur. Öbür yön, her terimin normalleşmesini ayrı ayrı biçimselleştirir. $\mathbb{N} \to \mathbb{N}$ tipindeki her kapalı terimi kendi indisinde değerlendiren fonksiyon tamdır ama bir terimle tanımlanmaz; bu, @sec:stlc-expressive kısmındaki köşegen yönteminden çıkar. Bu yüzden Peano aritmetiği onun tam olduğunu ispatlayamaz. Bölüm 6, F sistemi ve ikinci mertebeden aritmetik için aynı örüntüyü bulmuştu.
