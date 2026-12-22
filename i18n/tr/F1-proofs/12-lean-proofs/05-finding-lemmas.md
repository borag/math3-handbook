---
title: Bir lemma bulmak
source: content/F1-proofs/12-lean-proofs/05-finding-lemmas.md
source_hash: "211ae7a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mathlib'de birkaç yüz bin teorem var. Lean'de on satırlık bir ispat çoğu zaman bunlardan beşini kullanır ve zor olan kısım onları bulmaktır. Bu kısım dört yol verir: adı tahmin etmek, `exact?` ve `apply?` ile Lean'e sormak, belgeleri okumak ve önermenin biçimine göre aramak. @fig:mathlib-search bir önermeden bir lemmaya giden yolu gösteriyor.

::: figure fig:mathlib-search {fig=f1-mathlib-search width=1.0}
Bir önermeden bir Mathlib lemmasına. İhtiyacınız olan önermeden başlayın. Adını adlandırma kurallarından tahmin edin ve tahmini `#check` ile test edin. Tahmin tutmazsa ispatın içinde `exact?` ile sorun. O da tutmazsa belgelerde sözcüklerle veya önermenin biçimiyle arayın, sonra bulduğunuz lemmayı test edin.
:::

## Lemmaların adları

Mathlib bir lemmayı önermesine göre adlandırır. Ad, sonucun ana sembollerini soldan sağa sözcüklerle sıralar, sonra `of` sözcüğünü ve hipotezleri yazar. Bazı semboller için sözcükler:

| Sembol | Sözcük | Sembol | Sözcük |
| --- | --- | --- | --- |
| $+$ | `add` | $\leq$ | `le` |
| $\cdot$ | `mul` | $<$ | `lt` |
| $-$ (ikili) | `sub` | $\mid$ | `dvd` |
| $-$ (tekli) | `neg` | $0$, $1$ | `zero`, `one` |
| $/$ | `div` | $x^n$ | `pow` |
| $\lvert x \rvert$ | `abs` | $\neq$ | `ne` |

Yani `Nat.le_of_dvd` şunu söyler: doğal sayılarda $\leq$, $\mid$ bağıntısından çıkar. Önermesi `0 < n → m ∣ n → m ≤ n` biçimindedir ve bu, $\mathbb{N}$ için @prop:divides-rules önermesinin 4. maddesidir. `add_comm` lemması $a + b = b + a$ der, `mul_pos` pozitif sayıların çarpımının pozitif olduğunu söyler, `Nat.Prime.two_le` ise bir asalın en az 2 olduğunu söyler. Bir adın `Nat.` veya `Int.` gibi ilk kısmı ad alanıdır: lemmanın hangi tip hakkında olduğunu gösterir. `Nat.Prime.two_le` gibi, bir tipten sonra noktası olan bir ad, nokta gösterimiyle kullanılabilir: `hp : p.Prime` ise `hp.two_le`, `2 ≤ p` önermesinin bir ispatıdır.

Adlar değişir. Mathlib daha iyi bir ad bulunca lemmaları yeniden adlandırır ve eski adı birkaç ay boyunca, bir uyarıyla birlikte, eskimiş bir takma ad olarak tutar. Bu kitaptaki bir ad böyle bir uyarı verirse uyarı yeni adı bildirir.

## Bir tahmini test etmek

`#check` komutu bir adın önermesini yazdırır. Ad yoksa Lean bunu söyler.

```lean
#check Nat.Prime.two_le
#check @Nat.le_of_dvd
#check @Nat.exists_infinite_primes
```

Lean şunu yazdırır:

```text
Nat.Prime.two_le {p : ℕ} : Nat.Prime p → 2 ≤ p
@Nat.le_of_dvd : ∀ {m n : ℕ}, 0 < n → m ∣ n → m ≤ n
Nat.exists_infinite_primes : ∀ (n : ℕ), ∃ p, n ≤ p ∧ Nat.Prime p
```

`@` işareti, lemma kullanılırken Lean'in kendisinin bulduğu süslü parantezli olanlar dahil bütün argümanları gösterir. Son satır, asalların sonsuzluğunun Mathlib'deki biçimidir: her $n$ için $n \leq p$ olan bir $p$ asalı vardır.

## exact? ve apply?

`exact?` taktiği, bağlamdaki hipotezlerle hedefi kapatan bir lemma için Mathlib'de arama yapar. Bir tane bulduğunda `Try this:` sözcüklerini ve kullanılacak satırı yazdırır.

```lean
example (p : ℕ) (hp : p.Prime) : 2 ≤ p := by exact?
example (a b : ℕ) (h : a ∣ b) (hb : 0 < b) : a ≤ b := by exact?
example (x y : ℝ) : |x + y| ≤ |x| + |y| := by exact?
```

Bu üç hedef için Lean şunu yazdırır:

```text
Try this:
  [apply] exact Nat.Prime.two_le hp
Try this:
  [apply] exact Nat.le_of_dvd hb h
Try this:
  [apply] exact abs_add_le x y
```

`[apply]` işareti düzenleyicide bir düğmedir: ona tıklamak satırı dosyaya koyar. `exact?` yerine lemmalar yazıldığında satırlar şöyle olur:

```lean
example (p : ℕ) (hp : p.Prime) : 2 ≤ p := by exact Nat.Prime.two_le hp
example (a b : ℕ) (h : a ∣ b) (hb : 0 < b) : a ≤ b := by exact Nat.le_of_dvd hb h
example (x y : ℝ) : |x + y| ≤ |x| + |y| := by exact abs_add_le x y
```

Önerilen satırı `exact?` yerine kopyalayın. Arama Mathlib'in tamamını okur, bu yüzden bir dakika veya daha uzun sürebilir, yavaş bir bilgisayarda çok daha uzun sürer. Adı bildiğinizde adla yazılan `exact` anında çalışır. `exact?` bir lemmayı ancak hedef tam olarak o lemmanın sonucunun bir örneği olduğunda bulur. Başarısız olursa hedefi değiştirin: daha genel bir önerme ispatlayın veya hedefi `constructor` veya `have` ile parçalara ayırın.

`apply?` taktiği, sonucu hedefle eşleşen lemmaları arar ve her birinin geride bıraktığı hedeflerle birlikte listeler. Hiçbir lemma hedefi bir anda kapatmadığında onu kullanın.

## Belgeler

Mathlib belgeleri, Mathlib'in her dosyası için bir sayfası ve adlar için bir arama kutusu olan bir web sitesidir [@mathlib2026]. Her sayfa dosyanın tanımlarını ve teoremlerini önermeleriyle listeler. Asal sayılar hakkında bir lemma bulmak için asallarla ilgili dosyayı açın ve ad listesini okuyun. Bu aynı zamanda Mathlib'de neler olduğunu öğretir ve bir sonraki sefere yardımcı olur.

İki arama motoru lemmaları önermenin biçimine göre bulur. Loogle, `_ ∣ _ → _ ≤ _` gibi bir örüntü alır ve önermesi onu içeren lemmaları listeler. LeanSearch, “pozitif bir sayının bir böleni en çok o sayıdır” gibi, düz İngilizce bir önerme alır. İkisi de bir ad verir ve siz o adı `#check` ile test edersiniz.

## Lemma olmadığında

Bazen ihtiyacınız olan olgu Mathlib'de yoktur veya uymayan bir biçimde vardır. O zaman onu kendiniz ispatlayın: ispatın içinde bir `have` olarak veya ondan önce ayrı bir `theorem` olarak. Olgunun kendi başına bir anlamı varsa ayrı bir teorem daha iyidir, çünkü onu yeniden kullanabilirsiniz. Bu, kâğıttaki kuralla aynıdır: uzun bir ispat lemmalara bölündüğünde daha kolay okunur.

::: check chk:lp-find
1. $a \cdot b = b \cdot a$ lemmasının adını ve “$a < b$ ise $a \leq b$” lemmasının adını tahmin edin.
2. `Nat.succ_le_of_lt` lemması ne der?
3. `exact?` hedefinizde başarısız oluyor. Sonra yapabileceğiniz üç şeyi söyleyin.
:::
