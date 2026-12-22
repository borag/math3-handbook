---
title: Çözümler
source: content/F4-formal-mathematics/11-math3-lean/solutions.md
source_hash: "124ede39"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kontrollerin cevapları

::: answer chk:m3l-layout
1. N1 kütüphanesinin `Math3/N1/Ch03Completeness.lean` dosyasında, `Math3.N1` ad alanında.
2. Evet. N2, N1'i gerektirir; N1 de F1'i gerektirir. Bu yüzden F1, N2'nin ön koşullarının kapanışındadır. @fig:m3l-libraries içindeki resimde N2'den F1'e giden bir ok yolu vardır.
3. Ana kütüphaneler kitabın ispatlanmış matematiğidir. `Exercises`, `sorry` içeren taslaklar barındırır ve onu içe aktaran bir ana kütüphane kimsenin ispatlamadığı bir önermeyi kullanabilirdi. Alıştırmalar da metinden sonra gelir, bu yüzden metin onlara bağlı olmamalıdır.
:::

::: answer chk:m3l-attribute
1. Yalnızca `exr:2x2-inverse`. `rmk` türü tür listesinde yoktur ve `def:dot-product-` etiketinin slug'ı tire ile biter.
2. `sorry`. `sorryAx` kuralı diğer aksiyomların kuralından önce gelir ve `Classical.choice` zaten standart bir aksiyomdur.
3. Markdown yalnızca etiketi anar, Lean adını hiçbir zaman anmaz. Yeniden adlandırma `book.json` içindeki kaydın `name` alanını değiştirir, metin aynı kalır.
:::

::: answer chk:m3l-checks
1. İlk adım, yani metnin taranması, bir ana kütüphanede `native_decide` bulur ve betiği durdurur. Bu adım olmasaydı `checkaxioms` teoremi reddederdi, çünkü `native_decide` üç standart aksiyomun ötesinde bir aksiyom ekler.
2. Denetimin kendisini test etmek için. Bir değişiklik `checkaxioms` programını bozup bütün bildirimleri kabul ettirse bile ana kütüphaneler üzerindeki çalıştırma yine geçerdi. Üç rapor vererek başarısız olması gereken test modülündeki çalıştırma, programın hâlâ `sorry` ve fazladan aksiyomları bulduğunu gösterir.
3. Zaman damgasıyla, aynı girdi üzerindeki iki çalıştırma farklı dosyalar verir. O zaman altın test her çalıştırmada başarısız olurdu ve el kitabındaki `book.json` kopyası aynı commit'in yeni bir derlemesiyle karşılaştırılamazdı.
:::

::: answer chk:m3l-pin
1. `lean-toolchain`, `elan`'a hangi Lean'i çalıştıracağını söyler. `lake-manifest.json` Mathlib'in commit'ini tutar.
2. Aynı yılın 1 Eylül'ünden itibaren, kullanımdan kaldırmadan altı ay sonra.
3. Kullanımdan kaldırılmış bir ad yalnızca takma ad silinene kadar çalışır. `--wfail` ile uyarı, yeniden adlandırmadan sonraki ilk yükseltmede derlemeyi durdurur. Takma ad henüz yeni adı gösterdiği için düzeltmeyi bulmak kolaydır.
:::

::: answer chk:m3l-book
1. `Math3.A1.finrank_eq_finrank_ker_add_finrank_range`, `Math3/A1/Ch06LinearMaps.lean` dosyasında, 164-172 numaralı satırlarda.
2. Taslağın etiketi yoktur ve `Exercises` içinde etiketsiz bir bildirim `sorryAx` kullanabilir. Çözüm `Solutions` içindedir; orada yalnızca üç standart aksiyoma izin verilir ve çözüm bir etiket de taşır.
3. A2, N2, D1 ve P1. A2'de 4 önerme dışındaki bütün önermelerin, N2'de ve D1'de bütün önermelerin, P1'de ise Bölüm 8'den sonraki 90 önermenin ne bağı ne de gerekçesi vardır.
:::

## Alıştırmaların çözümleri

::: solution exr:m3l-find-ties
- `thm:cauchy-schwarz`, `Math3.A1.cauchy_schwarz` adlı bildirimdir; `Math3/A1/Ch01Vectors.lean` dosyasında, 181-214 numaralı satırlardadır, durumu `proved`'dur.
- `thm:rank-nullity`, `Math3.A1.rank_add_finrank_ker` adlı bildirimdir; `Math3/A1/Ch02Systems.lean` dosyasında, 744-753 numaralı satırlardadır, durumu `proved`'dur.
- `def:orthogonal`, `Math3.A1.Orthogonal` adlı bildirimdir; `Math3/A1/Ch01Vectors.lean` dosyasında, 166-169 numaralı satırlardadır, durumu `stated`'dir.
:::

::: solution exr:m3l-read-entry
Aksiyomları arasında standart olmayan `Math3Test.fixtureAxiom` vardır ve `sorryAx` yoktur. Kısım 11.2'deki kurallara göre durum `axiom`'dur. A1'de buna izin verilmez: `checkaxioms`, üç standart aksiyomun ötesinde bir aksiyom içeren ana kütüphane bildirimini reddeder ve `scripts/ci.sh` içindeki metin taraması `axiom` satırının kendisini reddeder.
:::

::: solution exr:m3l-labels
- `thm:cauchy-schwarz` bir etikettir.
- `thm:Cauchy-Schwarz` etiket değildir: slug büyük harf içerir.
- `exr:2x2` bir etikettir. Rakamlara, slug'ın başında da olsa, izin verilir.
- `alg:-euclid` etiket değildir: slug tire ile başlar.
- `ex:sum` etiket değildir: `ex` bir tür değildir. Alıştırmanın türü `exr`'dir.
- `lem:a--b`, tanımın anlamında bir etikettir; tanım tireyi yalnızca uçlarda yasaklar. Art arda iki tireli bir slug yasal ama kötü bir stildir.
- `def:` etiket değildir: slug boştur.
:::

::: solution exr:m3l-extra-axiom
Açık ad alanı, çözümlerin adlarını birbirinden ayrı tutar.

```lean
namespace F4.Sol

axiom two_pow_ten_ax : (2 : ℕ) ^ 10 = 1024

theorem by_axiom : (2 : ℕ) ^ 10 = 1024 := two_pow_ten_ax

theorem by_native : (2 : ℕ) ^ 10 = 1024 := by
  native_decide

theorem by_decide : (2 : ℕ) ^ 10 = 1024 := by
  decide

#print axioms by_axiom
#print axioms by_native
#print axioms by_decide
```

Lean şunu yazdırır. Ad alanının içinde aksiyomların adlarını `F4.Sol` öneki olmadan yazar.

```text
'F4.Sol.by_axiom' depends on axioms: [propext, two_pow_ten_ax]
'F4.Sol.by_native' depends on axioms: [propext, by_native._native.native_decide.ax_1_1]
'F4.Sol.by_decide' depends on axioms: [propext]
```

`checkaxioms`, hem `by_axiom` hem de `by_native` bildirimini reddederdi, çünkü her biri üç standart aksiyomun ötesinde bir aksiyom kullanır. Metin taraması betiği daha da erken, `axiom` satırında ve `native_decide` yerinde durdururdu. `decide` ile yazılan ispat geçer: çekirdek $2^{10}$ değerini kendisi hesaplar.
:::

::: solution exr:m3l-stub
math3-lean içinde önerme, `Math3/Exercises/F1/Ch01Statements.lean` dosyasında, `Math3.Exercises.F1` ad alanında, alıştırmanın etiketini taşıyan `@[book "exr:..."]` özniteliğiyle `Prop` tipinde bir `def` olarak bulunur. Taslak, aynı dosyada, öznitelik olmadan onu izler:

```text
theorem productEven : ProductEven := by
  sorry
```

Çözüm `Math3/Solutions/F1/Ch01Statements.lean` dosyasında, `Math3.Solutions.F1` ad alanındadır ve aynı özniteliği taşır. Burada iki parça bu kitabın çözümlerinin ad alanındadır; bu ad alanı `Math3` dışındadır, bu yüzden öznitelik taşıyamazlar.

```lean
def ProductEven : Prop :=
  ∀ n : ℕ, 2 ∣ n * (n + 1)

theorem productEven : ProductEven :=
  fun n => (Nat.even_mul_succ_self n).two_dvd

#print axioms productEven
```

`#print axioms`, üç standart aksiyomu, yani `propext`, `Classical.choice` ve `Quot.sound` aksiyomlarını listeler. Bu yüzden `checkaxioms` çözümü kabul eder.
:::

::: solution exr:m3l-imports
1. Başarısız olur: P1, F1'i gerektiren N1 ve D1'i gerektirir. A1 bu kapanışta yoktur.
2. Geçer: N2, F1'i gerektiren N1'i gerektirir.
3. Başarısız olur: bir ana kütüphane `Exercises` ya da `Solutions` içe aktarmaz.
4. Geçer: bir cildin çözümleri aynı cildin alıştırmalarının önermelerini ispatlar, bu yüzden onları içe aktarırlar.
5. Geçer: Core kütüphanesi Lean'i, Std'yi, Batteries'i ve Mathlib'i içe aktarabilir ve `Mathlib.Order.Basic` dar bir modüldür, bütün `Mathlib` değildir.
:::

::: solution exr:m3l-stated-predicate
`Math3.A1.Orthogonal`, tipi `Prop` ile biten bir tanımdır: iki vektör için bir önerme verir. Kısım 11.2'deki kurallara göre bir önermedir ve `sorry` ya da başka bir aksiyom kullanmayan bir önerme `stated` durumundadır. `Math3.A1.dot` bir sayı verir, bu yüzden `defined` durumundadır. `stated` durumundaki bir kayıt bir eksiklik değildir. Ortogonal vektörlerin tanımı bir yüklemdir ve kendi başına onun hakkında ispatlanacak bir şey yoktur. Eksiklik, `sorry` içeren bir teorem olurdu ve o `sorry` durumunu alırdı.
:::

::: solution exr:m3l-solution-form
Önerme, `Exercises` içinde `Prop` tipinde bir `def`'tir ve çözüm, `Solutions` içinde o tipte bir teoremdir. math3-lean içinde ikisi de alıştırmanın etiketiyle öznitelik taşır.

```lean
def TraceComm : Prop :=
  ∀ A B : Matrix (Fin 2) (Fin 2) ℝ, (A * B).trace = (B * A).trace

theorem traceComm : TraceComm :=
  fun A B => Matrix.trace_mul_comm A B
```

`book.json` etiket için iki kayıt alır. Önerme, `Exercises` içinde `Prop` tipinde bir `def` olduğu için `exercise` türünü ve `stated` durumunu taşır. Çözüm `solution` türünü ve `proved` durumunu taşır ve `proves` alanı önermeyi adlandırır. Taslağın etiketi yoktur, bu yüzden kaydı da yoktur.
:::

::: solution exr:m3l-renamed
Uyarılar yeni lemmaların adlarını verir. Sabitlenmiş sürümde `Finset.prod_le_prod`, eski `Finset.prod_le_prod'` lemmasının hipotezine ve sonucuna sahiptir.

```lean
example : ¬ BddAbove {p | Nat.Prime p} := Nat.not_bddAbove_setOfPred_prime

example (s : Finset ℕ) (f g : ℕ → ℕ) (h : ∀ i ∈ s, f i ≤ g i) :
    ∏ i ∈ s, f i ≤ ∏ i ∈ s, g i :=
  Finset.prod_le_prod h

end F4.Sol
```

İkisi de uyarısız derlenir. `#print axioms` kullanmak için her örneğe `theorem` ile bir ad verin.
:::

::: solution exr:m3l-golden
Altın test başarısız olur: test modülünün yeni `book.json` dosyasında `tests/golden/fixture.json` dosyasında bulunmayan bir tarih vardır, bu yüzden `diff` bir değişiklik bildirir. Yazar tarihi altın dosyaya yazarsa test o gün geçer, ertesi gün başarısız olur. El kitabı daha fazlasını kaybeder. Aynı commit'in iki derlemesi artık aynı dosyayı vermezdi. Bu yüzden `lean/` içindeki kopyanın sabitlenmiş commit'ten geldiğini karşılaştırmayla kimse denetleyemezdi. Commit sürümü zaten adlandırır, bu yüzden tarih hiçbir şey eklemez.
:::

::: solution exr:m3l-axioms-exercises
Benzer önerme şudur: $d$, `Exercises` içindeki bir bildirim olsun. O zaman `checkaxioms`, $d$ bildirimini ancak ve ancak `#print axioms d` içindeki her aksiyom üç standart aksiyomdan biriyse ya da `sorryAx` ise ve $d$ etiket taşımıyorsa kabul eder.

İspat @prop:m3l-axioms-check önermesinin ispatıdır. İki program da aynı listeyi `collectAxioms` ile hesaplar ve `Exercises` içinde program bir $a$ aksiyomuna ancak ve ancak $a$ standartsa ya da $a$, `sorryAx` ise ve $d$ bir bağa sahip değilse izin verir.

`collectAxioms` fonksiyonu bir bildirimden başlar, kullandığı bütün sabitlerin içinde dolaşır ve aksiyom olanları tutar. Bir aksiyomdan başlatılınca o aksiyomu hemen tutar, bu yüzden `Math3Test.fixtureAxiom` üzerinde `#print axioms` aksiyomun kendisini listeler. Program paketin aksiyomlar dahil bütün bildirimlerini denetler, bu yüzden aksiyom kendi satırını alır.
:::

::: solution exr:m3l-design
Bir tasarım şudur: öznitelik adımların etiketlerinin bir listesini alır, örneğin `@[book "thm:x" step "lem:x-1"]`; ya da bir ispatın her lemması kendi etiketini alır, örneğin `thm:x/step-2`. Öznitelik teoremin etiketini ve adımın etiketini saklar. O zaman `book.json`, her teorem için adımlarının listesini Lean adları, satırları ve durumlarıyla ve aralarındaki kenarları, bir blueprint'in yaptığı gibi tutar (Bölüm 10). `mhb check` o zaman kitaptaki bir ispatın her adımının bir bağı olup olmadığını denetleyebilir. Ayrıca metnin ve Lean'in adımlarının aynı çizgeyi oluşturup oluşturmadığını ve PDF'nin her adımda bir işaret basıp basmadığını da denetleyebilir.

Maliyet yükseltmededir. Bir teoremin tek bir Lean adı vardır ve yeniden adlandırma bunu tek yerde değiştirir. Bir ispat lemmalara çok daha sık değişen bir biçimde bölünür: Mathlib'de yeni bir taktik ya da lemma bazı adımları kısaltır, bazılarını birleştirir ya da ortadan kaldırır. Böyle her değişiklik, önerme aynı kalırken adım düzeyindeki bağları bozar. Bu yüzden daha ince bir bağ, maliyetine yalnızca birkaç merkezî ispat için değer.
:::
