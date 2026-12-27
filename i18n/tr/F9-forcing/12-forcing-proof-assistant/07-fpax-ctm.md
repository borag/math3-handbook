---
title: Öbür yol
source: content/F9-forcing/12-forcing-proof-assistant/07-fpax-ctm.md
source_hash: "e131221e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cohen'in teoremi kaç yerine koyma aksiyomu kullanır? Kısım 5.8'de “sonlu bir liste” dedik ve saymadık. Bir ispat asistanıyla çalışan biri bu listeyi yazmak zorundadır. Gunther, Pagano, Sánchez Terraf ve Steinberg'in [@gunther2024] cevabı şudur: CH'nin sağlanmadığı bir model için 21, CH'nin sağlandığı modeli de istersek 22.

## Isabelle/ZF

Onların programı Isabelle/ZF'dir. Bu programın mantığı, ZF aksiyomlarıyla birlikte birinci mertebeden mantıktır. Bu yüzden nesneleri baştan beri kümelerdir ve sayılabilir geçişken bir $M$ modeli, herhangi bir başka küme gibi bir kümedir.

Birçok şey daha önceden vardı. Paulson [@paulson2003], $\mathbf{L}$ sınıfını Isabelle/ZF'de inşa etti. $\mathbf{L}$'nin $\mathbf{V} = \mathbf{L}$'yi sağladığını ve $\mathbf{V} = \mathbf{L}$'nin seçim aksiyomunu gerektirdiğini ispatladı. İlk parça için, Bölüm 1 ve 2'deki gibi, uzun bir kavram listesinin mutlaklığına ihtiyaç duydu. Programın iki parçayı birleştiremediğini söyler: birincisinde bütün niceleyiciler $\mathbf{L}$ üzerinde, ikincisinde ise $\mathbf{V}$ üzerinde gezinir. Kâğıt üzerinde birinden öbürüne ispatlar hakkında bir açıklamayla geçeriz ve bunun için programın, Kısım 12.3'teki gibi, nesne olarak formüllere ve ispatlara ihtiyacı vardır.

Dört yazar Bölüm 4-6'nın yolunu, yani @fig:fpax-two-roads içindeki alt yolu izler. Adları, adların değerlerini ve $\Vdash^*$ bağıntısını tanımlar ve zorlama teoremini ispatlarlar. Sonuç şudur. $M$, ZFC'nin sayılabilir geçişken bir modeli olsun. O zaman ZFC ve $\neg$CH'nin, aynı ordinallere sahip sayılabilir geçişken bir $N \supseteq M$ modeli vardır ve ZFC ve CH'nin de böyle bir modeli vardır. İspat, $M$'nin dışında hiçbir seçim aksiyomu kullanmaz.

::: figure fig:fpax-two-roads {fig=f9-fpax-two-roads width=0.95}
Bir kısmi sıralı kümeden bir teoreme iki yol. Üst yol, Kısım 12.6'nın yoludur. Alt yolun son oku kesiklidir: bu ok, ZFC'deki ispatlar hakkında bir argüman gerektirir ve Isabelle'deki proje bu argümanı içermez.
:::

Kesikli ok, Kısım 5.8'dir: CH'nin bir ispatı sonlu sayıda aksiyom kullanır ve bunlar için sayılabilir geçişken bir model vardır. Bu ok türetimlerden söz eder ve yazarlar onu biçimselleştirmediklerini söyler. Üst yol, ZFC'deki türetimler hakkında bir cümleyle biter. Ama Lean'in evrenlerini kullanır, alt yol ise ZF gibi bir teorinin içinde kalır.

## Liste

Yazarlar Zermelo'nun aksiyomlarından seçimle birlikte başlar, yani ayırma vardır ve yerine koyma yoktur. Sonra yerine koymanın, programın istediği örneklerini eklerler.

| ne için | örnek sayısı |
|---|---|
| geçişken kapanış, rank, $V_\alpha$ düzeyleri | 4 |
| sıra tipleri ve $\alpha \mapsto \aleph_\alpha$ fonksiyonu | 4 |
| aynı sekiz örnek, $M[G]$ genişlemesi için | 8 |
| kanonik adlar, atomik formüller için zorlama, $G$'nin adı | 3 |
| Δ-sistemi lemması için, seçim fonksiyonlu bir özyineleme | 2 |
| hepsi birlikte, $\neg$CH için | 21 |
| bağımlı seçim, CH için | 1 |

Üçüncü satır, Kısım 5.6'daki teoremin yakından görünüşüdür. $M[G]$'deki bir $\varphi$ örneği için $M$'deki bir $\psi$ örneği kullanılır ve $\psi$, $\varphi$'nin zorlanmasından söz eder. Zorlama teoreminin kendisi yalnızca 7 örneğe, birinci ve dördüncü satırdakilere ihtiyaç duyar. Lemmaların başka bir sırası başka bir liste verebilir ve yazarlar bazı örneklerin daha eski kütüphaneden geldiğini söyler.

Yazarlar makalede zamanın nereye gittiğini de söyler. $\neg$CH'nin matematiği 2020 Kasımının sonunda, son satır ise dokuz ay sonra tamamlandı. Bu zaman “bu inşa $M$'ye aittir” ve “bu formülün üç serbest değişkeni vardır” gibi olgulara gitti.

::: example ex:fpax-three-languages (Üç dilde bir lemma)
İşte sözcüklerle @lem:cnch-delta-system. Sonlu kümelerden oluşan her sayılamaz $F$ ailesinin sayılamaz bir $D$ alt ailesi ve bir $R$ kümesi vardır, öyle ki bütün farklı $A, B \in D$ için $A \cap B = R$ olur. Isabelle/ZF'de lemma, arşiv kaydından [@terraf2020] alınan şu metindir.

```text
lemma delta_system_uncountable:
  assumes "∀A∈F. Finite(A)" "uncountable(F)"
  shows "∃D. D ⊆ F ∧ delta_system(D) ∧ D ≈ ℵ⇘1⇙"
```

Lean 4'te ise Kısım 12.8'in ispatladığı bir teoremin ilk satırıdır.

```lean
theorem delta_system {α : Type*} [DecidableEq α] (F : Set (Finset α)) (hF : ¬ F.Countable) :
    ∃ R, ∃ D ⊆ F, ¬ D.Countable ∧ ∀ A ∈ D, ∀ B ∈ D, A ≠ B → A ∩ B = R
```

Üçü neredeyse aynı şeyi söyler. Isabelle'de $F$ bir kümeler kümesidir ve “sonlu” bir varsayımdır. Lean'de üyeler tipleri gereği sonludur ve bütün elemanlar tek bir `α` tipinden gelir. Isabelle'in $D$ kümesinin tam olarak $\aleph_1$ elemanı vardır, Lean'de ise $D$ sayılamazdır. Her sayılamaz kümenin $\aleph_1$ elemanlı bir alt kümesi vardır, bu yüzden önermeler denktir.
:::

::: check chk:fpax-ctm
1. Zorlama teoremi, sıra tipleri ve $\alpha \mapsto \aleph_\alpha$ için olan örneklere ihtiyaç duymaz. $\neg$CH'nin ispatı bunlara nerede ihtiyaç duyar?
2. Kısım 12.6'daki proje için neden böyle bir tablo yoktur?
3. “$M$'nin $\omega_2$'si” ifadesi iki yoldan hangisinde geçer ve öbüründe onun yerinde ne vardır?
:::
