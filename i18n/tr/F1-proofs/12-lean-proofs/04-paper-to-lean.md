---
title: Kâğıttan Lean'e
source: content/F1-proofs/12-lean-proofs/04-paper-to-lean.md
source_hash: "b2dec4ba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, 2, 3, 5, 7, 10 ve 11'in her biri Lean ile bir ispat yaptı. Bu kısım parçaları bir araya getiriyor. Kısa bir ispatın ihtiyaç duyduğu taktikleri sıralıyor ve kâğıt üzerindeki bir ispatın her adımının nasıl bir taktiğe dönüştüğünü gösteriyor.

::: definition def:tactic (Taktik) {lean="none: a tactic is not a declaration"}
Bir Lean ispatında hedefi değiştiren komuta **taktik** (tactic) denir. Hedefi kapatır veya hedefi, ispatı daha kolay bir ya da birkaç yeni hedefle değiştirir. Taktik kipindeki bir ispat, `by` sözcüğü ve ardından gelen bir taktik listesidir. Hiç hedef kalmadığında ispat tamamlanmıştır.
:::

Bir taktik bir teorem değildir ve Lean onu ispattan sonra saklamaz. Taktik yalnızca bir ispat terimi kurar, Lean de bu terimi kontrol eder. Bu yüzden iki farklı taktik listesi aynı ispatı kurabilir.

## Infoview

Lean ile bir düzenleyicide ispat yazarken kodun yanındaki bir panel, imlecin bulunduğu konumdaki bağlamı ve hedefi gösterir. Bu panel infoview'dur. @fig:lean-infoview onu bir ispatın üç noktasında gösteriyor. İmleci her seferinde bir satır ilerletin ve her seferinde infoview'u okuyun. Bir Lean ispatını okumanın en iyi yolu budur, yazmanın da en iyi yolu budur.

::: figure fig:lean-infoview {fig=f1-lean-infoview width=1.0}
$a \mid b$ ve $b \mid c$ olduğunda $a \mid c$ sonucunu veren ispatın üç noktasında infoview. (a) Başlangıçta: üç sayı, iki hipotez ve hedef. (b) İki hipotez üzerinde `rcases` kullanıldıktan sonra: $k$ ve $l$ tanıkları ile iki denklem. (c) `use k * l` sonrasında: hedef bir denklemdir ve `rw` ile `ring` onu ispatlar.
:::

## Başlıca taktikler

Aşağıdaki tablodaki her taktik, kâğıt üzerindeki bir ispatın bir adımını yapar. Orta sütun o adımın sözlerini verir.

| Taktik | Kâğıt üzerinde | Hedefe ne yapar |
| --- | --- | --- |
| `intro x h` | “$x$ ... olsun; ... olduğunu varsayalım.” | bir $\forall$'yi veya bir $\Rightarrow$'nin hipotezini bağlama taşır |
| `apply t` | “$t$ teoremine göre ... ispatlamak yeter.” | hedefi $t$'nin hipotezleriyle değiştirir |
| `exact e` | “Bu, $e$'dir.” | hedefi $e$ ispatıyla kapatır |
| `rw [h]` | “$h$'nin sağ tarafını sol tarafın yerine koyalım.” | hedefi $h$ denklemiyle yeniden yazar |
| `simp` | “Sadeleştirince ...” | hedefi sadeleştirmek için bilinen birçok denklemi kullanır |
| `induction n with` | “$n$ üzerinden tümevarımla.” | hedefi başlangıç adımına ve tümevarım adımına ayırır |
| `rcases h with ...` | “$k$ öyle olsun ki ...”, “İlk durumda ...” | bir hipotezdeki $\exists$, $\wedge$ veya $\vee$ ifadesini parçalar |
| `use a` | “$a$'yı alalım.” | hedefteki bir $\exists$ için tanığı verir |
| `constructor` | “İki parçayı da ispatlarız.” | hedefteki bir $\wedge$ veya $\Leftrightarrow$ ifadesini ayırır |
| `left`, `right` | “‘Veya’nın birinci (ikinci) parçasını ispatlarız.” | hedefteki bir $\vee$ ifadesinin bir yanını seçer |
| `omega` | “Aritmetikle.” | $\mathbb{N}$ ve $\mathbb{Z}$ üzerindeki doğrusal denklemleri ve eşitsizlikleri ispatlar |
| `decide` | “Bütün durumları kontrol ederek.” | sonlu sayıda durumu olan bir önermenin doğruluğunu hesaplar |

Önceki bölümlerdeki `ring`, `norm_num` ve `by_contra` taktikleri de kullanımda kalır. `ring` taktiği cebir kurallarıyla denklemleri ispatlar, `norm_num` verilen sayılar hakkındaki olguları ispatlar, `by_contra h` ise çelişkiyle ispatı başlatır.

@fig:tactic-goals bu taktiklerden üçünün hedefi nasıl değiştirdiğini gösteriyor. `intro` taktiği hedefin bir parçasını bağlama taşır. `apply` taktiği geriye doğru, hedeften yeni hedeflere çalışır. `rcases` taktiği ileriye doğru, bir hipotezden yeni hipotezlere çalışır.

::: figure fig:tactic-goals {fig=f1-tactic-goals width=1.0}
Üç taktiğin bağlamı (çizginin üstü) ve hedefi (çizginin altı) nasıl değiştirdiği. (a) `intro`, bir koşullu önermenin hipotezini bağlama taşır. (b) `apply`, hedefi bir teoremin hipotezleriyle değiştirir. (c) `rcases`, “veya” içeren bir hipotezi, her biri kendi hedefine sahip iki durumla değiştirir.
:::

## Dört çeviri

Aşağıdaki her örnek kâğıt üzerindeki bir ispattan başlar ve aynı adımlara sahip Lean ispatını verir.

::: example ex:lp-set-distributive (Kümeler)
*İddia.* $A \cap (B \cup C) \subseteq (A \cap B) \cup (A \cap C)$.

*İspat.* $x \in A \cap (B \cup C)$ olsun. O zaman $x \in A$ olur, ayrıca $x \in B$ veya $x \in C$ olur. $x \in B$ ise $x \in A \cap B$ olur. $x \in C$ ise $x \in A \cap C$ olur. Her iki durumda da $x$ birleşimdedir.

```lean
example {α : Type} (A B C : Set α) :
    A ∩ (B ∪ C) ⊆ (A ∩ B) ∪ (A ∩ C) := by
  intro x hx
  rcases hx with ⟨hA, hB | hC⟩
  · left
    exact ⟨hA, hB⟩
  · right
    exact ⟨hA, hC⟩
```

İlk satır “$x \in A \cap (B \cup C)$ olsun” demektir. `⟨hA, hB | hC⟩` örüntüsü “ve”yi, sonra “veya”yı tek adımda parçalar. Bu yüzden ikinci satır “O zaman $x \in A$ olur, ayrıca $x \in B$ veya $x \in C$ olur” demektir. İki nokta, iki durumdur. Her durumda `left` veya `right` birleşimin yanını seçer, `exact` de kesişimin iki olgusunu verir.
:::

::: example ex:lp-dvd-trans (Bölünebilirlik)
*İddia.* $a \mid b$ ve $b \mid c$ ise $a \mid c$ olur. Bu, @prop:divides-rules önermesinin 2. maddesidir.

*İspat.* $b = ak$ ve $c = bl$ olsun. O zaman $c = (ak)l = a(kl)$ olur, yani $a \mid c$ ve tanık $kl$'dir.

```lean
theorem dvd_trans' (a b c : ℕ) (h1 : a ∣ b) (h2 : b ∣ c) : a ∣ c := by
  rcases h1 with ⟨k, hk⟩
  rcases h2 with ⟨l, hl⟩
  use k * l
  rw [hl, hk]
  ring
```

Lean'de `a ∣ b`, `b = a * k` olacak şekilde bir `k` olduğu anlamına gelir. Bu yüzden `rcases`, `hk : b = a * k` ve `hl : c = b * l` verir. `use k * l` sonrasında hedef `c = a * (k * l)` olur. Yeniden yazmalar önce `c`'nin yerine `b * l`'yi, sonra `b`'nin yerine `a * k`'yi koyar ve `ring`, `a * k * l = a * (k * l)` eşitliğini ispatlar. `∣` işareti `\mid` ile yazılır ve klavyedeki `|` çubuğu değildir. Mathlib'de `dvd_trans` zaten var olduğu için ad bir kesme işaretiyle (') biter.
:::

::: example ex:lp-two-pow (Tümevarım)
*İddia.* Her $n$ doğal sayısı için $n + 1 \leq 2^n$ olur.

*İspat.* $n$ üzerinden tümevarımla. $n = 0$ için: $1 \leq 1$. Adım: $k + 1 \leq 2^k$ olduğunu varsayalım. O zaman $2^{k+1} = 2^k \cdot 2 \geq 2(k + 1) \geq k + 2$ olur.

```lean
theorem two_pow_ge (n : ℕ) : n + 1 ≤ 2 ^ n := by
  induction n with
  | zero => norm_num
  | succ k ih =>
    rw [pow_succ]
    omega
```

`pow_succ` yeniden yazması $2^{k+1}$'i $2^k \cdot 2$ yapar. Sonra `omega` adımın geri kalanını yapar. $2^k$'yi bilinmeyen bir $t$ sayısı gibi ele alır ve $k + 1 \leq t$ eşitsizliğinden $k + 2 \leq t \cdot 2$ eşitsizliğini ispatlar. Kâğıt üzerindeki ispat da aynı olguyu kullanır.
:::

::: example ex:lp-decide (Sonlu kontroller)
Bazı iddialar sonlu sayıda durum hakkındadır ve Lean her durumu hesaplayarak kontrol edebilir.

```lean
example : 2 ∣ 10 ∧ 3 ∣ 12 := by
  constructor
  · decide
  · decide

example : ∀ n < 20, n * n % 4 = 0 ∨ n * n % 4 = 1 := by
  decide

example (n : ℕ) (h : n % 4 = 3) : n % 2 = 1 := by
  omega
```

İlk örnek “ve”yi `constructor` ile ayırır ve `decide` her parçayı kontrol eder. İkincisi 20 durumu kontrol eder. İddiayı bütün $n$ için ispatlamaz. Bunun için, @thm:division-algorithm teoreminde olduğu gibi, bölme algoritması ve dört durum gerekir. Üçüncüsü bütün $n$ hakkındadır ve `omega` onu ispatlar, çünkü bu, kalanlı doğrusal aritmetiğin bir olgusudur.
:::

## Bir Lean ispatı yazmak

Bir Lean ispatı yazmak için önce ispatı kâğıt üzerinde yazın. Sonra adım adım ilerleyin:

1. Önermeyi yazın ve `:= by sorry` ile bitirin. `sorry` sözcüğü eksik bir ispatın yerini tutar. Lean dosyayı bir uyarıyla kabul eder, böylece önermenin geçerli bir Lean ifadesi olduğunu bilirsiniz.
2. İlk taktiği `sorry`'den önce koyun ve yeni hedefi infoview'da okuyun.
3. Hedef kapanana kadar tekrarlayın, sonra `sorry`'yi silin.

Bir taktik başarısız olduğunda Lean onun altını kırmızıyla çizer ve bir ileti verir. En sık görülen ileti “type mismatch”tir: `exact`'a başka bir önermenin ispatı verilmiştir. Bir diğeri “did not find instance of the pattern” iletisidir: `rw` yeniden yazılacak bir şey bulamamıştır. Her iki durumda da hedefi yeniden okuyun: çoğu zaman aklınızdaki hedef değildir.

::: check chk:lp-lean
1. @ex:lp-set-distributive örneğinde `left` satırından sonra hedef nedir?
2. @ex:lp-dvd-trans örneğinde `rw [hk, hl]` sırası başarısız olur. Neden?
3. Kâğıt üzerindeki bir ispatın “$x = 3$ alalım” adımını bu kısmın tablosundaki hangi taktik yapar?
:::
