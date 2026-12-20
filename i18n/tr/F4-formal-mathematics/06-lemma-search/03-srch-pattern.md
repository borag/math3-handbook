---
title: Kalıpla arama
source: content/F4-formal-mathematics/06-lemma-search/03-srch-pattern.md
source_hash: "cd155d4f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

`exact?` taktiği bir hedef ister ve yalnızca o hedefi kapatan lemmaları bulur. Çoğu zaman başka bir şey istersiniz: `Real.log` ve çıkarma hakkındaki bütün lemmalar ya da biçimini yazabildiğiniz ama hipotezlerini bilmediğiniz bir lemma. Bunun için önermenin biçimine göre arayın.

::: definition def:srch-type-search (Kalıpla arama) {lean="none: a service and a command, not a declaration"}
Boşluklar içeren bir terim alan ve tipi bu terimin özel bir hâlini içeren bildirimleri döndüren aramaya **kalıpla arama** (search by pattern) denir. `_` boşluğu her terimle eşleşir. `?a` adlı bir boşluk da her terimle eşleşir, ama kalıptaki `?a` kopyalarının hepsi aynı terimle eşleşmelidir.
:::

## Loogle

Loogle, Joachim Breitner'in yaptığı ve Mathlib'de kalıpla arama yapan bir web hizmetidir [@breitner2026loogle]. Bir sorgu, virgüllerle ayrılmış süzgeçlerin listesidir ve bir bildirim hepsinden geçmelidir. Dört çeşit süzgeç vardır.

| Süzgeç | Örnek | Şu bildirimleri tutar |
| ------------------- | ------------------------------- | -------------------------------------------- |
| bir sabit | `Real.log` | önermesi `Real.log` kullanan |
| bir ad parçası | `"sub_one"` | adı `sub_one` içeren |
| bir kalıp | `Real.log ?x ≤ ?x - 1` | önermesi kalıbı içeren |
| bir sonuç | `⊢ Real.log _ < _ - 1` | sonucu kalıpla eşleşen |

Son çeşitte `⊢` işareti `|-` olarak yazılabilir. Aşağıda hizmetin bu kitabın yazıldığı tarihteki cevapları, yazdırdığı sayılarla birlikte verilmiştir.

| Sorgu | Cevaplar |
| --------------------------------- | ----------------------------------------------------- |
| `Real.log` | 710 bildirim |
| `Real.log, "sub_one"` | 7, `Real.log_le_sub_one_of_pos` ile başlayan |
| `Real.log ?x ≤ ?x - 1` | 34 içinden 1: `Real.log_le_sub_one_of_pos` |
| `⊢ Real.log _ < _ - 1` | 32 içinden 1: `Real.log_lt_sub_one_of_pos` |
| `Nat.Prime ?p → 2 ≤ ?p` | 94 içinden 1: `Nat.Prime.two_le` |
| `_ ∣ _ → _ ≤ _` | 354 içinden 58, `Nat.le_of_dvd` ile başlayan |

“34 içinden 1” biçimi aramanın nasıl çalıştığını gösterir. İlk adımda arama, kalıbın bütün sabitlerini kullanan bildirimleri bulur: `Real.log ?x ≤ ?x - 1` için bunlar `Real.log`, `≤`, çıkarma ve `ℝ` üzerindeki `1`'dir ve 34 bildirim hepsini kullanır. Bu adım hızlıdır, çünkü Loogle her sabit için onu kullanan bildirimlerin listesini tutar. İkinci adımda 34 bildirimin her birini, `exact?` gibi, birleştirmeyle kalıba karşı test eder. @fig:srch-loogle-pattern içindeki resim iki adımı gösteriyor.

::: figure fig:srch-loogle-pattern {fig=f4-srch-loogle-pattern width=1.0}
`Real.log ?x ≤ ?x - 1` kalıbı için bir Loogle aramasının iki adımı, boşluklar renkli. `Real.log` kullanan 710 bildirimin 34'ü kalıbın bütün sabitlerini kullanır. Bunlardan yalnızca `Real.log_le_sub_one_of_pos` kalıbı içerir. `Real.one_sub_inv_le_log_of_pos` aynı sabitleri kullanır ama başka bir biçimde, bu yüzden eşleşmez.
:::

## İyi bir sorgu yazmak

İyi bir sorguda ilk adımı küçültecek kadar sabit vardır ve kalıbı, Mathlib'in olguyu ifade ettiği biçimi yakalayacak kadar gevşektir.

- **Yerleri birbirine bağlamak için `?a` kullanın.** `Real.log ?x ≤ ?x - 1` kalıbı iki tarafta da aynı terimi ister. `?x` yerine `_` ile kalıp $\ln x \le y - 1$ ile de eşleşirdi.
- **Sonucu `⊢` işaretinden sonra yazın.** `⊢` olmayan bir kalıp önermenin herhangi bir parçasıyla eşleşebilir. `_ ∣ _ → _ ≤ _` sorgusu 58 bildirim buldu. `⊢ _ ∣ _ → _ ≤ _` sorgusu bir `_ ∣ _` hipotezi ve `_ ≤ _` sonucunu ister ve 53 bildirim buldu.
- **Mathlib'in biçimini yazın.** Mathlib `b > a` değil `a < b` yazar ve olguları en genel tip için söyler. `>` içeren ya da değişken bir tipin yerine `ℝ` yazılmış bir kalıp lemmayı kaçırabilir.
- **Bir sabit verin.** Yalnızca genel semboller içeren bir kalıbın çok fazla adayı olur. `?a * ?b = ?b * ?a` sorgusu yalnızca çarpma ve eşitlik kullanır ve hizmet onu süre sınırında, cevap vermeden durdurdu.

Hiçbir şey bulmayan bir kalıp da size bir şey söyler: olgu Mathlib'de bu biçimde yoktur. Kısım 6.5 böyle bir sorgudan başlar.

## Lean içinde arama

Mathlib'de `LeanSearchClient` kütüphanesi vardır [@gadgil2024leansearchclient]. Bu kütüphane dosyadan Loogle'a bir sorgu gönderir ve cevapları infoview içinde gösterir. `#loogle` komutu aynı sorguları alır. Aşağıda komutun ilk üç cevabı var; her birinin yanında dosyaya `#check` satırını koyan bir düğme bulunur:

```text
#loogle Real.log, "sub_one"
```

```text
Loogle Search Results
  [apply] #check Real.log_le_sub_one_of_pos --  {x : ℝ} (hx : 0 < x) : Real.log x ≤ x - 1
  [apply] #check Real.log_lt_sub_one_of_pos --  {x : ℝ} (hx1 : 0 < x) (hx2 : x ≠ 1) : Real.log x < x - 1
  [apply] #check Real.self_sub_one_le_mul_log --  {x : ℝ} (h0 : 0 ≤ x) : x - 1 ≤ x * Real.log x
```

Komut sorguyu aynı web hizmetine gönderir ve ilk 6 cevabı gösterir; web sayfası 7 göstermişti. Yani `#loogle` da hizmetin çalıştırdığı Mathlib sürümünde arar ve bu sürüm, bu kitabın sabitlediği sürümden yenidir. Bu genel bir uyarıdır: bir web hizmeti kendi Mathlib sürümünü gösterir. Verdiği bir ad sizin sabitlediğiniz sürümde olmayabilir ya da yeniden adlandırılmış olabilir. Örneğin hizmet, $x > -1$ için $\ln(1 + x) \le x$ olan `Real.log_one_add_le_self` adını listeler, ama sabitlenmiş sürümde `#check` `Unknown constant` bildirir. Her adı kullanmadan önce kendi projenizde kontrol edin.

Mathlib'in `#find` komutu Lean içinde, içe aktardıklarınızın bildirimleri arasında kalıpla arar, bu yüzden her zaman sizin sürümünüzü gösterir. Maliyeti içe aktarmalarla artar. İki küçük içe aktarmayla hemen cevap verdi:

```text
import Mathlib.Tactic.Find
import Mathlib.Data.Nat.Prime.Defs

#find Nat.Prime _ → 2 ≤ _
```

```text
Nat.Prime.two_le: ∀ {p : ℕ}, Nat.Prime p → 2 ≤ p
```

`import Mathlib` ile aynı komut sunucuda 25 dakika cevapsız çalıştı ve sonunda bir süre sınırı onu durdurdu. Bu yüzden `#find` komutunu olgunun ihtiyaç duyduğu içe aktarmaları içeren küçük bir dosyada kullanın, Mathlib'in tamamında aramak için de Loogle'ı.

::: check chk:srch-pattern
1. Bir karenin karekökünün mutlak değer olduğunu söyleyen lemmalar için bir Loogle sorgusu yazın.
2. `Real.log _ ≤ _ - 1` kalıbı `Real.log ?x ≤ ?x - 1` kalıbından daha fazla bildirimle eşleşebilir mi? Neden?
3. Loogle bir ad veriyor ve projenizde `#check` `Unknown constant` bildiriyor. İki neden söyleyin.
:::
