---
title: Bir Lean dosyası
source: content/F4-formal-mathematics/01-lean-and-the-editor/02-ide-file.md
source_hash: "2c002adc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean dosyası, adı `.lean` ile biten bir metin dosyasıdır. Lean onu yukarıdan aşağıya, her seferinde bir komut olarak okur. Her komut, kendisinden önceki komutların yaptıklarını kullanabilir, kendisinden sonrakileri kullanamaz. Bu kısımda kısa bir dosyayı komut komut inceleyeceğiz.

## İçe aktarmalar ve yorumlar

Dosya, içe aktarmalarla başlar. `import Mathlib` satırı Mathlib'in tamamını kullanılabilir yapar ve bu kitaptaki listeler bununla başlar. Bir içe aktarma, dosyanın diğer bütün komutlarından önce gelmelidir.

```lean
import Mathlib

-- A comment runs to the end of the line.
/- A block comment
   can take many lines. -/

/-- The sum of the first `n` odd numbers. -/
def oddSum (n : ℕ) : ℕ := ∑ i ∈ Finset.range n, (2 * i + 1)
```

Lean bir yorumu okumaz. `/--` ile başlayan yorum ise farklıdır: bu bir docstring'dir ve altındaki bildirime aittir. Dosyanın herhangi bir yerinde fareyi `oddSum` adının üzerine getirdiğinizde editör, tiple birlikte docstring'i de gösterir. Mathlib her tanıma bir docstring verir ve @sec:ide-help kısmındaki belgeler bunlardan yapılır.

`def` komutu bir tanım yapar. Burada `oddSum`, `ℕ`'den `ℕ`'ye bir fonksiyondur. Fonksiyonun `n` noktasındaki değeri, `Finset.range n` içindeki $i$ sayıları üzerinden $2i + 1$ toplamıdır. `Finset.range n` ise $\{0, 1, \dots, n - 1\}$ kümesidir. Yani `oddSum n`, $1 + 3 + \dots + (2n - 1)$ toplamıdır: ilk $n$ tek sayının toplamı.

## Lean'e soru sormak

`#` ile başlayan dört komut vardır. Bunlar dosyaya hiçbir şey eklemez. Lean'e bir soru sorarlar ve imleç satırın üzerindeyken cevap infoview içinde görünür.

- `#check e`, `e`'nin tipini yazdırır.
- `#eval e`, `e`'nin değerini hesaplar ve yazdırır.
- `#print n`, `n` adının tanımını yazdırır.
- `#print axioms n`, `n`'nin dayandığı aksiyomları yazdırır (@sec:ide-errors).

Tanımın altına aşağıdaki satırları yazın. Ardından gelen cevapları okumadan önce her birini tahmin edin.

```lean
#check oddSum
#eval oddSum 10
#check (2 : ℝ)
#check 2 + 2 = 4
#eval (7 : ℤ) - 10
#eval (7 : ℕ) - 10
```

Lean her komut için bir satırla, aşağıdaki gibi cevap verir.

```text
oddSum (n : ℕ) : ℕ
100
2 : ℝ
2 + 2 = 4 : Prop
-3
0
```

İlk satır, `oddSum`'ın bir doğal sayı `n` aldığını ve bir doğal sayı verdiğini söyler. İkincisi $1 + 3 + \dots + 19 = 100$ değeridir. Üçüncüde `(2 : ℝ)` gösterimi 2 sayısını bir gerçek sayı olarak ister ve `ℝ` tipi geri gelir. Dördüncü satırda bir sürpriz var: `2 + 2 = 4` burada doğru ya da yanlış değildir, bir tipi vardır: `Prop`. Bir önerme, Lean'de `Prop` tipinde, yani önermeler tipinde bir nesnedir. Bölüm 2 bu fikri kesinleştirir.

Son iki satır, F1, @sec:what-lean-checks kısmında karşılaştığınız bir gerçeği gösterir. `ℤ` içinde $7 - 10 = -3$ olur. `ℕ` içinde $-3$ yoktur ve Lean $7 - 10$'u $0$ olarak tanımlar. İki `7` aynı görünür ama tipleri farklıdır, bu yüzden çıkarma da farklı bir fonksiyondur. Çıkardığınız ya da böldüğünüz bir sayının tipini her zaman bilin.

## Önermeler ve ispatlar

`example` ve `theorem` komutlarının ikisi de bir olguyu söyler ve ispatlar. `theorem`'in bir adı vardır ve sonraki komutlar onu adıyla kullanabilir. `example`'ın adı yoktur. Bir fikri denemek için `example`, yeniden ihtiyaç duyacağınız bir olgu için `theorem` kullanın.

```lean
example : oddSum 4 = 16 := by decide

theorem oddSum_eq (n : ℕ) : oddSum n = n ^ 2 := by
  induction n with
  | zero => simp [oddSum]
  | succ k ih =>
    rw [oddSum, Finset.sum_range_succ, ← oddSum, ih]
    ring
```

Biçim her seferinde aynıdır: ad (varsa), parantez içinde değişkenler, iki nokta üst üste, önerme, sonra `:=` ve ispat. `by` ile başlayan bir ispat, F1'deki gibi bir taktik listesidir. İlk ispat tek bir taktiktir: iki tarafı da hesaplayan `decide`. İkinci ispat, F1, Bölüm 7'deki tümevarımla ispatıdır, satır satır. Adımda `Finset.sum_range_succ` toplamın son terimini ayırır, `← oddSum` geri kalanı yeniden `oddSum k` biçimine katlar ve `ih` onu `k ^ 2` ile değiştirir. Sonra `ring`, $k^2 + (2k + 1) = (k + 1)^2$ eşitliğini ispatlar.

Lean her ispatı okurken denetler. İspat yanlışsa `oddSum_eq` adı yine de yapılır, ama bir hatayla birlikte (@sec:ide-errors). Şimdi sonuçlar hakkında Lean'e sorun.

```lean
#check oddSum_eq
#check @Nat.add_comm
#print oddSum
```

Cevaplar aşağıdadır. İlk iki satır önermelerdir, sonuncusu ise tanımın Lean'in sakladığı biçimidir. Burada `fun n =>`, “`n`'yi şuna götüren fonksiyon” anlamına gelir.

```text
oddSum_eq (n : ℕ) : oddSum n = n ^ 2
Nat.add_comm : ∀ (n m : ℕ), n + m = m + n
def oddSum : ℕ → ℕ :=
fun n => ∑ i ∈ Finset.range n, (2 * i + 1)
```

Bir adın önündeki `@` işareti, `#check`'ten önermeyi her değişken `∀`'dan sonra gelecek biçimde tam olarak göstermesini ister. `Nat.add_comm` adı iki parçalıdır: `Nat` bir ad alanıdır ve `add_comm` onun içindeki addır. Bölüm 5, Mathlib adlarının nasıl yapıldığını anlatır.

## Sembolleri yazmak

Lean dosyaları klavyede bulunmayan birçok sembol kullanır: `ℕ`, `→`, `∀`, `≤`. VS Code'da ve web editöründe bir ters eğik çizgi ve kısa bir sözcük yazarsınız ve boşluk bıraktığınızda editör sembolü onların yerine koyar. Yani `\N`, `ℕ` verir ve `\to`, `→` verir. @fig:ide-unicode bu kitapta en çok kullanılan yirmi sembolü listeler.

::: figure fig:ide-unicode {fig=f4-ide-unicode width=1.0}
Lean'in yirmi sembolü ve onları yazan kısaltmalar, dört grupta. Ters eğik çizgiyi, harfleri ve sonra bir boşluk yazın. Bazı sembollerin birden fazla kısaltması vardır; tablo, akılda kalması kolay olanı verir.
:::

Tabloyu öğrenmek zorunda değilsiniz. Dosyada bir sembolün üzerine fareyi getirin, editör onun nasıl yazılacağını gösterir. Bazı sembollerin düz harflerle yazılan bir biçimi de vardır: `→` için `->`, `≤` için `<=` ve `fun` sonrasında `↦` için `=>`. Mathlib'in kendisi sembolleri kullanır, bu kitap da öyle.

::: example ex:ide-ascii (Aynı önerme iki biçimde)
Aşağıdaki iki satır aynı olguyu söyler: biri semboller, öbürü ok ve sıralama için düz harflerle. Lean iki satırı da aynı biçimde okur.

```lean
example (f : ℕ → ℕ) (h : ∀ n, f n ≤ f (n + 1)) : f 0 ≤ f 1 := h 0
example (f : ℕ -> ℕ) (h : ∀ n, f n <= f (n + 1)) : f 0 <= f 1 := h 0
```

`h 0` ispatı bir taktik ispatı değildir. Her `n` için geçerli olan `h` hipotezini `0` sayısına uygular. Bölüm 2, bunun neden bir ispat olduğunu açıklar.
:::

::: check chk:ide-file
1. `#eval (3 : ℕ) - 5 + 5` neyi yazdırır, `#eval (3 : ℤ) - 5 + 5` neyi yazdırır?
2. Bu kısımdaki komutlardan hangileri dosyaya bir ad ekler, hangileri yalnızca soru sorar?
3. `∀ x ∈ s, x ≤ 3` nasıl yazılır?
:::
