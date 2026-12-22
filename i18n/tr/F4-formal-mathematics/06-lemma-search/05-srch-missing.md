---
title: Lemma kütüphanede olmadığında
source: content/F4-formal-mathematics/06-lemma-search/05-srch-missing.md
source_hash: "f0899050"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mathlib büyüktür ama her olguyu içermez. Başarısız bir arama, lemmanın orada başka bir biçimde bulunduğu ya da hiç bulunmadığı anlamına gelebilir. Bu kısım ikinci durumu bir örnekle ele alır: olguyu ispatlayın, genelleştirin, ona bir ad verin ve ait olduğu yere koyun.

## Eksik bir olgu

$x^2 - x + 1$ polinomu hakkındaki bir ispat, bu polinomun her gerçek $x$ için pozitif olduğu olgusuna ihtiyaç duyar. Önceki kısımlardaki aramaların hepsi başarısız olur.

```text
example (x : ℝ) : 0 < x ^ 2 - x + 1 := by exact?
```

```text
error: `exact?` could not close the goal. Try `apply?` to see partial suggestions.
```

Loogle'da `⊢ 0 < _ ^ 2 - _ + 1` sorgusu, bu sabitleri kullanan 143 bildirimin hiçbirini bulamadı. `⊢ 0 < ?x * ?x - ?x + 1` sorgusu da 200 bildirimin hiçbirini bulamadı. Olgu, Mathlib'in bir lemması olamayacak kadar özeldir. Mathlib'de bu olgunun çıktığı genel olgular vardır ve Mathlib onları sizin bir araya getirmenizi bekler.

## İspatlayın

Önce kâğıt üzerinde bir ispat bulun. Polinom, kareler toplamı artı pozitif bir sayıdır:
$$
2(x^2 - x + 1) = (x - 1)^2 + x^2 + 1 .
$$
Her iki kare de negatif değildir, bu yüzden sağ taraf en az $1$'dir. Lean'de, Bölüm 7'deki `nlinarith` taktiği böyle bir toplamı bulmak için hipotezleri çarpar ve toplar. Köşeli parantezlerin içindeki ipuçları iki karedir:

```lean
example (x : ℝ) : 0 < x ^ 2 - x + 1 := by
  nlinarith [sq_nonneg (x - 1), sq_nonneg x]
```

Bu, hedefi kapatır. Olguya yalnızca bir kez ihtiyaç varsa, F1'in önerdiği gibi ispat daha büyük ispatın içinde bir `have` olarak kalabilir. Yine gerekecekse onu bir lemma yapın.

## Genelleştirin

Lemmayı yazmadan önce, ispatın $\mathbb{R}$'nin hangi özelliklerini kullandığını sorun. Özdeşlik her değişmeli halkada doğrudur. Geri kalanı, karelerin negatif olmadığı ve $0 < 1$ olduğu bir sıralama ister. Yani olgu, işlemlerle uyumlu kesin bir sıralaması olan her değişmeli halkada geçerlidir; Mathlib'de bu, `CommRing` ve `LinearOrder` üzerine eklenen `IsStrictOrderedRing` sınıfıdır (Bölüm 4). @fig:srch-generalize içindeki resim özel olguyu ve genel olguyu gösterir.

```lean
theorem F4.sq_sub_self_add_one_pos {α : Type*} [CommRing α] [LinearOrder α]
    [IsStrictOrderedRing α] (x : α) : 0 < x ^ 2 - x + 1 := by
  nlinarith [sq_nonneg (x - 1), sq_nonneg x]

example (x : ℝ) : 0 < x ^ 2 - x + 1 := F4.sq_sub_self_add_one_pos x
example (n : ℤ) : 0 < n ^ 2 - n + 1 := F4.sq_sub_self_add_one_pos n
example (q : ℚ) : 0 < q ^ 2 - q + 1 := F4.sq_sub_self_add_one_pos q
```

::: figure fig:srch-generalize {fig=f4-srch-generalize width=0.9}
Özel bir olgu ve onu veren genel lemma. Özel olgunun ispatı yalnızca değişmeli halkanın kurallarını ve karelerin negatif olmadığı bir sıralamayı kullanır, bu yüzden lemma bu sınıfların örneği olan her $\alpha$ tipi için ifade edilir. Sonra $\mathbb{Z}$, $\mathbb{Q}$ ve $\mathbb{R}$ için tip sınıfı örnekleri, olguyu her biri için ek bir maliyet olmadan verir.
:::

Genel lemmayı ispatlamak fazladan hiçbir şeye mal olmaz ve olguyu tam sayılar ile rasyonel sayılar için de verir. Bu, Kısım 5.6'nın kuralıdır: her olguyu bir kez, en genel biçiminde ifade edin. İspatın izin verdiğinden öteye gitmeyin. Olgu $\mathbb{Z}/3$ içinde yanlıştır: $x = 2$ için $4 - 2 + 1 = 3 = 0$ olur ve bu halkanın bu sınıfa uyan bir sıralaması yoktur.

## Ona bir ad verin

Lemmaya Kısım 5.5'in kurallarına göre ad verin. Sonuç `0 < x ^ 2 - x + 1`'dir. `0 < a` biçimindeki bir sonuç, `add_pos` ve `Real.exp_pos` örneklerindeki gibi sonda `pos` sözcüğünü verir. Terim `sq`, `sub`, `self` (yine aynı değişken), `add` ve `one` olarak okunur. Yani ad `sq_sub_self_add_one_pos`'tur. Kendi projenizde lemma kendi ad alanınıza, burada `F4` ad alanına girer; böylece Mathlib'in sonradan ekleyeceği bir adla çakışamaz.

Sonra adla bir kez daha arayın. Kurallara uyan bir ad, Mathlib'in vereceği addır, bu yüzden `#check sq_sub_self_add_one_pos` daha yeni bir Mathlib'in bunu ekleyip eklemediğini söyler. Sabitlenmiş sürümde `Unknown constant` bildirir.

## Ait olduğu yere koyun

Kendi projenizde lemmayı, ana dosyanın içe aktardığı bir lemma dosyasına ya da onu kullanan ispatın üstüne koyun. Ona, neyi ifade ettiğini söyleyen bir docstring yazın.

Lemmayı Mathlib'e eklemek için, Kısım 5.6'ya göre, anlamlı olduğu en alttaki dosyayı bulun. `sq_nonneg` lemması `Mathlib.Algebra.Order.Ring.Unbundled.Basic` içindedir, bu yüzden yeri ona yakın bir dosyadır. O kadar alttaki bir dosya `nlinarith`'i içe aktarmaz. Dolayısıyla oradaki ispat lemmaların kendilerini kullanmalıdır ve gözden geçirenler olgunun bir lemmaya değip değmediğini de soracaktır. Bu kadar özel bir olgu için cevap çoğu zaman hayırdır ve ispat sizin projenizde kalır. @exr:srch-missing-style sizden böyle bir lemmayı tam olarak yazmanızı ister.

::: check chk:srch-missing
1. Lemma neden `[Ring α]` ile değil de `[CommRing α]` ile yazıldı? Özdeşlik değişme kuralına ihtiyaç duyar mı?
2. $0 < x^2 + 1$ olgusunun adını kurallara göre verin ve Mathlib'de olup olmadığını kontrol edin.
3. Mathlib'in alttaki bir dosyasındaki lemma neden `nlinarith` olmadan ispatlanmalıdır?
:::
