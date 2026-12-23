---
title: "Σ-tipleri"
source: content/F7-type-theory/07-dependent-types/03-dept-sigma.md
source_hash: "b2d2d09a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uzunluğu belirtilmemiş bir vektör, bir $n$ sayısı ile $\mathrm{Vec}\,n$ tipinden bir vektörün oluşturduğu ikilidir. $A \times B$ çarpımı bunu ifade edemez, çünkü ikinci tipi sabittir. Σ-tipi, ikinci parçası bağımlı olan çarpımdır.

::: definition def:dept-sigma (Σ-tipi)
$\Gamma \vdash A : \mathrm{Type}$ ve $\Gamma, x : A \vdash B : \mathrm{Type}$ olsun. $\Sigma x{:}A.B$ **Σ-tipi** (Σ-type), $a : A$ ve $b : B[x := a]$ olacak şekilde $(a, b)$ ikililerinin tipidir. Kuralları şunlardır:
$$ \dfrac{\Gamma \vdash A : \mathrm{Type} \quad \Gamma, x : A \vdash B : \mathrm{Type}}{\Gamma \vdash \Sigma x{:}A.B : \mathrm{Type}}\ \Sigma\mathrm{F} \qquad \dfrac{\Gamma \vdash a : A \quad \Gamma \vdash b : B[x := a]}{\Gamma \vdash (a, b) : \Sigma x{:}A.B}\ \Sigma\mathrm{I} $$
$$ \dfrac{\Gamma \vdash p : \Sigma x{:}A.B}{\Gamma \vdash \mathrm{fst}\,p : A}\ \Sigma\mathrm{E}_1 \qquad \dfrac{\Gamma \vdash p : \Sigma x{:}A.B}{\Gamma \vdash \mathrm{snd}\,p : B[x := \mathrm{fst}\,p]}\ \Sigma\mathrm{E}_2 $$
Hesaplama kuralları $\mathrm{fst}\,(a, b) \to a$ ve $\mathrm{snd}\,(a, b) \to b$'dir. Bağımlı eleyici şu kuraldır:
$$ \dfrac{\Gamma, z : \Sigma x{:}A.B \vdash C : \mathrm{Type} \quad \Gamma, x : A, y : B \vdash c : C[z := (x, y)] \quad \Gamma \vdash p : \Sigma x{:}A.B}{\Gamma \vdash \mathrm{rec}_{z.C}(x.y.c,\ p) : C[z := p]}\ \Sigma\mathrm{E} $$
Hesaplama kuralı $\mathrm{rec}_{z.C}(x.y.c,\ (a, b)) \to c[x := a, y := b]$'dir. $\mathrm{rec}_{z.C}(x.y.c,\ p)$ ifadesinde $z$ değişkeni $C$ içinde bağlıdır, $x, y$ değişkenleri ise $c$ içinde bağlıdır.
:::

::: lean def:dept-sigma
:::

$x$, $B$ içinde serbest değilse Σ-tipi, $A \times B$ çarpımıdır. İkinci izdüşümün tipi birinciyi kullanır. $p : \Sigma n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$ için $\mathrm{snd}\,p : \mathrm{Vec}\,(\mathrm{fst}\,p)$ olur. @fig:dept-sigma, bir Σ-tipini bir tip ailesi olarak çiziyor.

::: figure fig:dept-sigma {fig=f7-dept-sigma width=1.0}
$(n : \mathrm{Nat}) \times \mathrm{Fin}\,(n + 1)$ Σ-tipi, $\mathrm{Nat}$ üzerinde bir lif ailesi olarak. Her $n$ üzerinde $\mathrm{Fin}\,(n + 1)$ tipi, $n + 1$ teriminden oluşan bir sütun olarak çizilmiştir. Σ-tipinin bir terimi, sütunlardan birinin bir noktasıdır: $(3, 2)$ ikilisi $3$ üzerindeki sütunda yer alır ve $\mathrm{fst}$ onun taban noktasına iner.
:::

$\Sigma\mathrm{E}$ eleyicisi, bütün ikililer üzerinde bir fonksiyonu $(x, y)$ üzerindeki değeriyle tanımlar. Bu fonksiyonun $C$ tipi ikiliye bağlı olabilir.

::: proposition prop:dept-projections (Eleyiciden izdüşümler)
$\Sigma\mathrm{F}$, $\Sigma\mathrm{I}$ ve $\Sigma\mathrm{E}$ kurallarının bulunduğu bir sistemde şunları tanımlayın:
$$ \mathrm{fst}\,p := \mathrm{rec}_{z.A}(x.y.x,\ p), \qquad \mathrm{snd}\,p := \mathrm{rec}_{z.B[x := \mathrm{fst}\,z]}(x.y.y,\ p). $$
O zaman $\Sigma\mathrm{E}_1$ ve $\Sigma\mathrm{E}_2$ kuralları geçerlidir, hesaplama kuralları da öyle.
:::

::: proof
$\mathrm{fst}$ için $C = A$ alın. $c$ için öncül $\Gamma, x : A, y : B \vdash x : A$'dır, sonuç $\mathrm{fst}\,p : A$'dır ve $\mathrm{fst}\,(a, b) = \mathrm{rec}_{z.A}(x.y.x,\ (a, b)) \to x[x := a, y := b] = a$ olur.

$\mathrm{snd}$ için $C = B[x := \mathrm{fst}\,z]$ alın. $c$ için öncül $y : B[x := \mathrm{fst}\,(x, y)]$ ister. $\mathrm{fst}\,(x, y)$, $x$'e hesaplanır, bu yüzden bu tip hesaplama farkıyla $B$'ye eşittir. Sonuç $\mathrm{snd}\,p : B[x := \mathrm{fst}\,p]$'dir ve $\mathrm{snd}\,(a, b)$ aynı biçimde $b$'ye hesaplanır.
:::

::: lean prop:dept-projections
:::

Karşıtı için η-kuralı gerekir: $p$, hesaplama farkıyla $(\mathrm{fst}\,p, \mathrm{snd}\,p)$'ye eşittir (@exr:dept-elim-from-proj). İzdüşümleri olan ya da bağımlı eleyicisi olan bir Σ-tipine güçlü toplam denir.

Tip olarak önermeler anlayışında $\Sigma x{:}A.\,P\,x$ tipinin bir terimi, $P\,x$ olacak şekilde bir $x$ bulunduğunun ispatıdır ve $\mathrm{fst}$ onun tanığını verir. Zayıf toplamın yalnızca eleyicisi vardır ve bu eleyicideki $C$ tipinde $z$ serbest değildir. $C := A$ ile yine $\mathrm{fst}$ elde edilir, ama $\mathrm{snd}$ elde edilmez.

Lean'in dört Σ-tipi vardır. Bunlar iki parçalarının sıralarıyla birbirinden ayrılır:

```lean
example : (n : Nat) × Vector Nat n := ⟨2, #v[0, 0]⟩
example : (n : Nat) ×' Vector Nat n := ⟨2, #v[0, 0]⟩
example : { n : Nat // n > 2 } := ⟨3, by decide⟩
example : ∃ n : Nat, n > 2 := ⟨3, by decide⟩
example (h : ∃ n : Nat, n > 2) : ∃ n : Nat, n > 1 :=
  h.elim fun n hn => ⟨n, by omega⟩
```

`Sigma` tipinin parçaları `Type u` ve `Type v` evrenlerindedir, `PSigma` tipinin parçaları herhangi bir sıradadır, `Subtype` bir terimi onunla ilgili bir ispatla eşler ve `Exists` kendisi bir önermedir. İlk üçü güçlü toplamdır. `Exists`, zayıf toplamdan da zayıftır: `Exists.elim` yalnızca önermelerin ispatlarını verir, yani tanık bile çıkmaz.

::: proposition prop:dept-exists (Exists tipinin birinci izdüşümü yoktur)
Lean'de `w ⟨n, trivial⟩ = n` eşitliğini her `n : Nat` için sağlayan bir `w : (∃ n : Nat, True) → Nat` fonksiyonu yoktur.
:::

::: proof
Lean'de bir önermenin herhangi iki ispatı eşittir (@prop:typ-proof-irrelevance). Bu yüzden `∃ n : Nat, True` önermesinin `⟨0, trivial⟩` ve `⟨1, trivial⟩` ispatları eşittir. `w` olsaydı `0 = w ⟨0, trivial⟩ = w ⟨1, trivial⟩ = 1` olurdu, ama `Nat` içinde `0 ≠ 1`'dir.
:::

::: lean prop:dept-exists
:::

Tanığı bir sayı olarak döndüren bir `match` başarısız olur: `Exists.casesOn` özyineleyicisi yalnızca `Prop` içine eleme yapabilir (@exr:dept-exists-snd).

::: check chk:dept-sigma
1. $\Sigma n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$ içinde $(\mathrm{zero}, \mathrm{nil})$ ikilisinin iki izdüşümünün tipleri nelerdir?
2. `Sigma`, `PSigma`, `Subtype` ve `Exists` tiplerinden hangileri birinci parçanın tipi olarak bir önermeye izin verir?
:::
