---
title: Lean neyi kontrol eder
source: content/F1-proofs/12-lean-proofs/06-what-lean-checks.md
source_hash: "9e36d6d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean bir ispatı kabul ettiğinde, ispatın her adımı mantık kurallarından, tanımlardan ve aksiyomlardan çıkar. Hiçbir adım atlanmaz ve hiçbir durum unutulmaz. Bu, bir okuyucunun elle kontrol edebileceğinden çok daha fazladır. Ama Lean, yazdığınız önermenin ispatını kontrol eder. Önermenin sizin kastettiğinizi söyleyip söylemediğini kontrol etmez. Bu kısım Lean'in neyi kontrol ettiğini ve doğru bir ispatın yanlış şeyi ispatlamasının dört yolunu gösteriyor.

## Bir ispatın ardındaki aksiyomlar

`#print axioms` komutu, bir teoremin kullandığı aksiyomları, ispatında kullanılan bütün lemmalar üzerinden listeler. Burada komut, @exr:pc-lean-euclid alıştırmasının teoremi olan `exists_prime_gt` üzerinde uygulanıyor: her $n$ için $n < p$ olan bir asal $p$ vardır. Tam ispatı Bölüm 9'un çözümlerindedir.

```lean
#print axioms exists_prime_gt
```

```text
'exists_prime_gt' depends on axioms: [propext, Classical.choice, Quot.sound]
```

Bunlar Mathlib'in üç standart aksiyomudur. `propext` aksiyomu, denk iki önermenin eşit olduğunu söyler. `Classical.choice` seçim aksiyomudur. `Quot.sound` ise bölüm kümeleri için kuraldır ve Bölüm 6 bölüm kümelerini denklik sınıflarından kurmuştu. Mathlib bunları her yerde kullanır ve yalnızca bu üçünü kullanan bir ispat tamdır.

`sorry` kullanan bir ispat tam değildir. Lean dosyayı bir uyarıyla kabul eder ve `#print axioms` boşluğu gösterir:

```lean
theorem bad_sorry (n : ℕ) : n * n = n + n := by sorry
#print axioms bad_sorry
```

```text
'bad_sorry' depends on axioms: [sorryAx]
```

`sorryAx` aksiyomu yanlış olanlar dahil her önermeyi ispatlar: yukarıdaki önerme $n = 1$ için yanlıştır. Bu yüzden bir Lean ispatında ilk kontrol, ispatta `sorry` ve onunla ilgili bir uyarı olmamasıdır.

## Adından daha azını söyleyen bir önerme

Bir teoremin adı yalnızca bir addır. Lean onu okumaz.

```lean
theorem infinitely_many_primes : ∃ p : ℕ, p.Prime := ⟨2, Nat.prime_two⟩
```

Lean bunu kabul eder, çünkü 2 bir asaldır. Ama önerme yalnızca bir asalın var olduğunu söyler. Asalların sonsuzluğunu ifade eden bir önerme, `exists_prime_gt` gibi her $n$ için $n$'den büyük bir asal olduğunu veya asalların kümesinin sonsuz olduğunu söylemelidir. @fig:statement-intent iki önermeyi yan yana koyuyor.

::: figure fig:statement-intent {fig=f1-statement-intent width=1.0}
Lean'in kabul ettiği iki önerme. (a) `infinitely_many_primes` adlı teorem yalnızca $\exists p$, $p$ asal olduğunu söyler ve 2 asalı bir ispattır. (b) `exists_prime_gt` teoremi $\forall n \; \exists p$, $n < p$ ve $p$ asal olduğunu söyler. Sonsuz sayıda asal olduğunu yalnızca (b) söyler.
:::

## Sağlanamayan hipotezler

Çelişkili hipotezleri olan bir teorem her şeyi ispatlar.

```lean
theorem odd_bad (n : ℕ) (h1 : n < 3) (h2 : 5 < n) : n = 100 := by
  omega
```

Hiçbir doğal sayı hem 3'ten küçük hem 5'ten büyük değildir. Bu yüzden teorem, “$P$ ise $Q$” önermesinin $P$ yanlışken doğru olması gibi, her $n$ için geçerlidir (Bölüm 1). Böyle bir teorem doğrudur ama işe yaramaz. Hata çoğu zaman daha az belirgindir; örneğin bir tanımın içine gizlenmiş, `x < 0` ile birlikte duran bir `0 < x` hipotezi gibi. Zor bir önermenin ispatı şüphe uyandıracak kadar kısaysa, hipotezlerin hepsini sağlayan bir örnek vererek bunların sağlanabildiğini kontrol edin.

## Kâğıttakinden farklı işlemler

Lean'de her fonksiyon bütün girdiler için tanımlıdır. Bu yüzden $\mathbb{N}$ üzerindeki çıkarma ve bölme, kâğıdın “tanımsız” dediği durumlarda da bir değer vermek zorundadır.

```lean
#eval (2 : ℕ) - 5      -- 0
#eval (7 : ℕ) / 2      -- 3
#eval (1 : ℚ) / 0      -- 0
```

$\mathbb{N}$ üzerindeki çıkarma 0'da durur, $\mathbb{N}$ üzerindeki bölme kalanı atar ve 0'a bölme 0 verir. Bunlar hata değil, tanımdır ve birçok lemmanın ifadesini sadeleştirir. Ama bir önerme Lean'de doğru, kâğıtta yanlış olabilir veya tersi. Örneğin `a - b + b = a`, $\mathbb{N}$ içinde $a = 2$ ve $b = 5$ için yanlıştır ve `b ≤ a` hipoteziyle doğrudur:

```lean
theorem sub_add_cancel' (a b : ℕ) (h : b ≤ a) : a - b + b = a := by
  omega
```

Bir önermede çıkarma veya bölme varsa, kâğıdın izin vermeyeceği durumları kontrol edin.

## Kastedilenden farklı tanımlar

Bir tanım da bir önerme gibi yanlış olabilir. İşte “tek bölenleri 1 ve kendisidir” sözlerini kopyalayan bir asal tanımı:

```lean
def MyPrime (p : ℕ) : Prop := ∀ d, d ∣ p → d = 1 ∨ d = p

example : MyPrime 1 := by
  intro d hd
  left
  exact Nat.dvd_one.mp hd
```

1 sayısı tanımı sağlar ama 1 bir asal değildir. Sözler $p \geq 2$ koşulunu unutmuştur: asal, tek pozitif bölenleri 1 ve $p$ olan, $p \geq 2$ bir doğal sayıdır (@def:prime). `MyPrime` ile ilgili her teorem artık farklı bir sayı kümesi hakkında bir teoremdir. Bir tanımı test etmenin bir yolu, onun Mathlib'in tanımıyla uyuştuğunu ispatlamak veya küçük durumlarda kontrol etmektir: 0, 1, 2, 4.

::: check chk:lp-checks
1. `∀ n : ℕ, n - 1 < n` Lean'de doğru mu? Değilse bir karşı örnek verin ve önermeyi düzeltin.
2. Lean'in hemen ispatladığı ve adından daha azını söyleyen bir önermeyi, adıyla birlikte Lean'de yazın.
3. `MyPrime` asal olmayan hangi sayıyı kabul ediyor? 0 kabul ediliyor mu?
:::
