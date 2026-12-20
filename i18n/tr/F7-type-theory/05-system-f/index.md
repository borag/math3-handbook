---
title: "F sistemi ve parametriklik"
source: content/F7-type-theory/05-system-f/index.md
source_hash: "fa301b4b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2'deki basit tipli λ-hesabında Boolean değerler üzerindeki birim fonksiyon ile sayılar üzerindeki birim fonksiyon iki ayrı terimdir ve listeleri ters çeviren bir program her eleman tipi için yeniden yazılmak zorundadır. F sistemi böyle bir programı bir kez yazar. Tipler üzerinde değişkenler, bunlar için bir λ ve bir terimin bir tipe uygulanmasını ekler. Birim fonksiyon, $\forall X.X \to X$ tipinde tek bir terim olur. Bu terimi her tipte kullanabiliriz, kendi tipi de buna dahildir (@fig:sysf-opening).

::: figure fig:sysf-opening {fig=f7-sysf-opening width=1.0}
Üç tipte tek bir çok biçimli birim fonksiyon. $\forall X.X \to X$ tipindeki $\mathrm{id} = \Lambda X.\lambda x{:}X.x$ terimi $\mathrm{Nat}$, $\mathrm{Bool}$ ve $\forall X.X \to X$ tiplerine uygulanır. Her uygulama o tipin birim fonksiyonunu verir ve üçüncüsü $\mathrm{id}$'in kendisini argüman olarak alır.
:::

Boolean değerler, sayılar, ikililer, toplamlar ve listeler $\to$ ve $\forall$ ile kurulan tipler olur. Bölüm 2'de ulaşılamaz olduğu ispatlanan öncelin ise kısa bir tanımı vardır. Mantık olarak okunduğunda F sistemi, $\wedge$, $\vee$, $\bot$ ve $\exists$ bağlaçlarının $\to$ ve $\forall$ ile tanımlandığı ikinci mertebeden önerme mantığı olur. $\forall X.A$ tipi, kendisi de dahil olmak üzere bütün tipler üzerinden niceleme yapar. Bu yüzden hesap güçlüdür ve kümelerde bir modeli yoktur. Son fikir Reynolds'ın parametriklik kavramıdır. Çok biçimli bir tipteki terim, kullanıldığı tipe bakamaz. Bu yüzden tipi o terim hakkında teoremler verir. Örneğin $\forall X.X \to X$ tipindeki her kapalı terim birim fonksiyondur. `examples/F7/sysf` Go paketi F sisteminin terimlerini denetler, türetimlerini yazdırır, adım sayısıyla normalleştirir ve listelerin bedava teoremini test eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- F sisteminin terimlerini yazmak ve tiplerini denetlemek, $\forall$ kuralının neden bir yan koşulu olduğunu söylemek;
- F sistemi için özne indirgemesini ispatlamak ve onu Curry biçiminin silinmiş terimleriyle ilişkilendirmek;
- Boolean değerleri, sayıları, çarpımları, toplamları ve listeleri F sisteminde kodlamak, öncel dahil bunlarla hesap yapmak;
- F sistemini ikinci mertebeden önerme mantığı olarak okumak ve bağlaçları $\to$ ve $\forall$ ile tanımlamak;
- impredikatifliği, hem F sisteminde hem Lean'in `Prop` evreninde açıklamak;
- Reynolds'ın soyutlama teoremini ifade etmek ve ispatlamak, tiplerden bedava teoremler türetmek.

## Ön koşullar

Bölüm 2'yi bilmeniz gerekir: tipleme kuralları (@def:stlc-typing), yerine koyma lemması (@prop:stlc-substitution), özne indirgemesi (@thm:stlc-subject-reduction) ve tek bir tipteki sayı terimlerinin sınırları (@prop:stlc-no-predecessor). Bölüm 3'ten ispat terimlerini (@def:cuho-proof-term) ve Curry-Howard eşlemesini (@thm:cuho-curry-howard) bilmeniz gerekir. Bölüm 1'den yerine koymayı (@def:ulc-substitution) ve Church-Rosser teoremini (@thm:ulc-church-rosser) bilmeniz gerekir. F4'ten tip olarak önermeleri (@def:typ-propositions-as-types) ve evrenleri (@def:typ-universe) bilmeniz gerekir. F1'den ise [[relation|bağıntıları]] bilmeniz gerekir. Bağlantı kısmı F6'daki doğal dönüşümleri kullanır.
