---
title: ZFC içinde bağıntılar, fonksiyonlar ve doğal sayılar
source: content/F3-set-theory/02-relations-naturals/index.md
source_hash: "20255677"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, ZFC'nin aksiyomlarını verdi ve teorinin her nesnesi bir kümedir. Ama F1 kümelerden fazlasını kullandı. Sıralı ikilileri, fonksiyonları, bağıntıları ve doğal sayıları kullandı ve her birini kendi kurallarına sahip yeni bir tür nesne olarak aldı. Bu bölüm bunların her birini bir küme yapar. Bir ikili $\{\{a\}, \{a, b\}\}$ kümesi olur, bir fonksiyon ikililerden oluşan bir küme olur ve doğal sayılar @fig:zrel-opening içindeki kümeler olur: $0 = \emptyset$ ve her sayı, kendinden küçük sayıların kümesidir.

::: figure fig:zrel-opening {fig=f3-zrel-opening width=0.85}
4 doğal sayısı bir küme olarak. Her kutu bir kümedir ve içindeki kutular onun elemanlarıdır. 4 kutusu 0, 1, 2 ve 3 kutularını tutar, 3 kutusu 0, 1 ve 2'yi tutar ve bu böyle boş olan 0 kutusuna kadar iner. Yani $4 = \{0, 1, 2, 3\}$ ve her doğal sayı, kendinden küçük doğal sayıların kümesidir.
:::

Bu iş neden yapılıyor? İki nedeni var. Birincisi, aksiyomların yeterli olduğunu gösterir: F1'in her nesnesi ZFC'de vardır, dolayısıyla F1'in her teoremi ZFC'nin bir teoremidir. İkincisi, bu bölümdeki kurulumlar kitabın geri kalanı için örnek oluşturur. Kısım 2.4'teki doğal sayılar Bölüm 3'ün ilk ordinalleridir ve Kısım 2.5'teki özyineleme teoremi Bölüm 4'teki sonlu ötesi özyinelemeye dönüşür.

Bölüm, ikililerden bağıntılara ve fonksiyonlara gider, sonra tümevarım, özyineleme ve aritmetikle birlikte doğal sayılara geçer. Her biri bir küme olarak kurulan tam sayılarla, rasyonel sayılarla ve gerçek sayılarla biter ve aynı nesneleri Lean'de de gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sıralı ikiliyi bir küme olarak tanımlamak ve temel özelliğini ispatlamak;
- ZFC aksiyomlarıyla çarpımları, bağıntıları, fonksiyonları ve $A$'dan $B$'ye bütün fonksiyonların $B^A$ kümesini kurmak;
- geçişken kümeleri geçişken olmayan kümelerden ayırmak;
- $\omega$'yı ve von Neumann doğal sayılarını tanımlamak ve onlar hakkındaki önermeleri tümevarımla ispatlamak;
- özyineleme teoremini ZF'de ispatlamak, toplamayı ve çarpmayı özyinelemeyle tanımlamak;
- doğal sayıların sıralamasının $\in$ bağıntısı olduğunu ispatlamak;
- $\mathbb{Z}$, $\mathbb{Q}$ ve $\mathbb{R}$'nin küme olarak nasıl kurulduğunu anlatmak;
- ikilileri, çarpımları, fonksiyonları ve doğal sayıları Mathlib'de okumak.

## Ön koşullar

Bölüm 1'i bilmeniz gerekir, özellikle Kısım 1.3 ile 1.6 arasındaki aksiyomları. F1'den sıralı ikilileri ve çarpımları (@def:sets-ordered-pair, @def:cartesian-product), fonksiyonları ve bağıntıları (F1, Bölüm 5 ve 6) ve tümevarımı (F1, Bölüm 7) bilmeniz gerekir. Ayrıca F1, Bölüm 11'deki Peano sistemlerini ve özyineleme teoremini (@def:peano-system, @thm:recursion-theorem) bilmeniz gerekir. Kısım 2.8, Kısım 1.8'deki Lean'i kullanır.
