---
title: Terimler ve tipleri
source: content/F4-formal-mathematics/02-terms-and-types/01-typ-terms.md
source_hash: "334af8e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Küme teorisinde bir nesne birçok kümenin elemanı olabilir: 3 sayısı $\mathbb{N}$ içinde, $\mathbb{Z}$ içinde, $\mathbb{R}$ içinde ve $\{1, 2, 3\}$ içinde bulunur. Lean başka türlü çalışır. Her nesnenin tek bir tipi vardır. Bu tip nesne yazıldığında belirlenir ve Lean onu bir ispat olmadan bilir. Bu kısım bunun ne demek olduğunu ve Lean'in tipi nasıl bulduğunu anlatır.

## Terimler ve tipler

Lean'in bir ifadesi bir terimdir. Sayılar, fonksiyonlar, önermeler, ispatlar ve tipler birer terimdir.

::: definition def:typ-typed-term (Tipli terim) {lean="none: typing is a judgement of the system, not a declaration"}
Bir $t$ terimiyle onun $T$ tipinden oluşan ikiliye **tipli terim** (typed term) denir. Bu ikili $t : T$ diye yazılır ve “$t$, $T$ tipindedir” diye okunur. Lean'de her terimin tek bir tipi vardır. Lean tipi, terimden ve bağlamdan hesaplar. Tip veremediği bir terimi reddeder.
:::

`#check` komutu bir terimi ve tipini yazdırır.

```lean
#check 3
#check (3 : ℝ)
#check true
#check "three"
#check [1, 2, 3]
#check (1, true)
#check ℕ
#check 2 + 2 = 4
```

```text
3 : ℕ
3 : ℝ
Bool.true : Bool
"three" : String
[1, 2, 3] : List ℕ
(1, true) : ℕ × Bool
ℕ : Type
2 + 2 = 4 : Prop
```

Her satır bir $t : T$ hükmüdür. `List ℕ` tipi doğal sayı listelerinin tipidir. `ℕ × Bool` tipi, ilk bileşeni `ℕ` içinde ve ikinci bileşeni `Bool` içinde olan ikililerin tipidir. İki satır için açıklama gerekir. `ℕ` tipi kendisi de `Type` tipinde bir terimdir. `Type` nedir, @sec:typ-universes anlatır. `2 + 2 = 4` önermesi, önermeler tipi olan `Prop` tipinde bir terimdir. Onun terimlerinin ne olduğunu @sec:typ-propositions anlatır.

Bir tip bir küme değildir. `3` sayısının `ℝ` içinde olup olmadığını soramazsınız: `3 : ℕ` hükmü, terimin nasıl yazıldığı hakkında bir olgudur. Lean'in ispatladığı bir önerme değildir. Bu yüzden ispatlanacak bir `3 ∈ ℕ` terimi yoktur. Mathlib'deki *küme* ise başka bir şeydir: bir tip üzerinde bir yüklemdir. `{n : ℕ | n < 5}` terimi `Set ℕ` tipindedir ve `3 ∈ {n : ℕ | n < 5}` bir ispatı olan bir önermedir. Bölüm 8 kümelere geri döner.

## Sayı terimleri

Tek başına `3` terimi `ℕ` tipindedir. `(3 : ℝ)` terimi `ℝ` tipindedir. Bunlar farklı terimlerdir ve Lean onları farklı biçimlerde saklar. Lean bir sayı terimini okurken bulunduğu yerin istediği tipi arar. Böyle bir tip yoksa `ℕ` tipini alır.

```lean
#check (2 : ℕ) + 3
#check (2 : ℝ) + 3
#check 2 + (3 : ℤ)
#eval (7 : ℕ) / 2
#eval (7 : ℚ) / 2
```

```text
2 + 3 : ℕ
2 + 3 : ℝ
2 + 3 : ℤ
3
7 / 2
```

`2 + 3` toplamının tek bir tipi vardır, bu yüzden iki sayı terimi de belirlenmiş olanın tipini alır. İkinci satırda Lean `3` terimini gerçek sayı yapar. Üçüncü satırda soldaki `2` bir tam sayı olur, oysa Lean ona önce rastlar: Lean tipleri belirlemeden önce bütün terim hakkında bildiklerini toplar. Bölme, tipin neden önemli olduğunu gösterir: `ℕ` içinde $7 / 2$ sayısı $3$ olur, `ℚ` içinde ise $7/2$ kesridir. Lean `#eval` ile `ℝ` içinde hesap yapmaz, çünkü bir gerçek sayı bir bilgisayarın saklayabileceği bir veri değildir.

Sayı teriminin arkasında bir fonksiyon vardır. `α` tipinin bir `n` sayı terimi, `OfNat.ofNat n` terimidir. Bir tip bunu bir `OfNat` *tip sınıfı örneğinden* alır. Tip sınıfı örneğinin ne olduğunu Bölüm 4 anlatır. Şimdilik `ℕ`, `ℤ`, `ℚ`, `ℝ` ve `ℂ` tiplerinin her birinin kendi sayı terimleri olduğunu bilmek yeter.

## Zorlama

Lean'de bir doğal sayı bir gerçek sayı değildir, çünkü her terimin tek bir tipi vardır. Bir doğal sayı, gerçek sayı beklenen bir yerde durduğunda Lean onu `ℝ` içine gönderen bir fonksiyon koyar. Bu fonksiyon bir *zorlamadır* ve Lean onu `↑` oku olarak yazdırır.

```lean
example (n : ℕ) (x : ℝ) : ℝ := n + x
#check fun (n : ℕ) (x : ℝ) => n + x
```

```text
fun n x => ↑n + x : ℕ → ℝ → ℝ
```

`↑n` oku, `n` sayısının `ℝ` içindeki görüntüsüdür. Çoğu zaman onu görmezsiniz ama ispatları değiştirir: `ℕ` içindeki `n` hakkındaki bir olgu, bir lemma onu karşıya taşıyana kadar `ℝ` içindeki `↑n` hakkında bir olgu değildir. `push_cast` taktiği okları değişkenlere kadar aşağı taşır. `norm_cast` ise iki taraftaki olguları kullanır. Bölüm 7 ikisini de gösterir.

::: example ex:typ-sub (Aynı çıkarma iki tipte)
`ℕ` içinde $-1$ yoktur ve Lean, $a < b$ olduğunda $a - b$ ifadesini $0$ olarak tanımlar. Bu yüzden $(n - 1) + 1 = n$ iddiası `ℕ` içinde $n = 0$ için yanlıştır, her tam sayı için ise doğrudur.

```lean
example : ((0 : ℕ) - 1) + 1 = 1 := rfl
example (n : ℤ) : (n - 1) + 1 = n := by ring
```

İlk satır, `ℕ` içinde $(0 - 1) + 1 = 1$ olduğunu söyler, $0$ olmadığını. `ring` taktiği ikinci satırı bütün tam sayılar için ispatlar. İddiayı `ℕ` için ispatlamaz, çünkü orada iddia yanlıştır. `ℕ` içindeki çıkarma hakkında bir ispat, $1 \le n$ hipotezini ve `ℕ` kuralını bilen `omega` gibi bir taktiği gerektirir.

```lean
example (n : ℕ) (h : 1 ≤ n) : (n - 1) + 1 = n := by omega
```
:::

::: check chk:typ-terms
1. Lean, `#check (1 : ℚ) / 3` ve `#check [(1 : ℝ), 2]` komutlarına ne cevap verir?
2. `3 ∈ ℕ` neden Lean'de bir önerme değildir de `3 ∈ {n : ℕ | n < 5}` bir önermedir?
3. `example (a b : ℕ) (h : a < b) : (a : ℤ) - b < 0` örneğinde Lean zorlamayı nereye koyar?
:::
