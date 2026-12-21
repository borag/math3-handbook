---
title: "Bağımlı tipler: Π, Σ ve λ-küpü"
source: content/F7-type-theory/07-dependent-types/index.md
source_hash: "a081f921"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F sisteminde bir tip, bir tipe bağlı olabilir. Bu bölümde bir tip bir terime bağlı olur. Uzunluğu $n$ olan vektörlerin $\mathrm{Vec}\,n$ tipi $n$ ile değişir ve append işleminin tipi sonucun uzunluğunu hesaplar (@fig:dept-opening). Bu bağımlılığı iki tip kurucusu taşır: sonuç tipi argümana bağlı olan fonksiyonların Π-tipi ve ikinci tipi birinci parçaya bağlı olan ikililerin Σ-tipi.

::: figure fig:dept-opening {fig=f7-dept-opening width=1.0}
Uzunluğu $2$ olan bir vektörün uzunluğu $3$ olan bir vektöre eklenmesi. $\mathrm{append}$ işleminin tipi iki uzunluk üzerinde bir Π-tipidir ve sonuç tipi $\mathrm{Vec}\,(n + m)$ bu iki uzunluğu adlandırır. $n = 2$ ve $m = 3$ için tip $\mathrm{Vec}\,(2 + 3)$ olur ve bu tip $\mathrm{Vec}\,5$ olarak hesaplanır.
:::

Barendregt bağımlılığın üç yönünü bir küpün eksenlerine yerleştirdi. Basit tipli hesap bir köşede, yapılar hesabı ise karşı köşede durur. Bağımlı tipler için bir denetleyici hesaplama yapmalıdır, çünkü $\mathrm{Vec}\,(2 + 3)$ ile $\mathrm{Vec}\,5$ aynı tiptir. `examples/F7/dept` Go paketi böyle bir denetleyicidir. Bölüm boyunca örnek olarak Lean kullanılır, çünkü onun çekirdeği bir bağımlı tip teorisidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Π-tipleri ve Σ-tipleri için kuralları, ok ve $\forall$ Π'nin özel durumları olacak biçimde yazmak;
- Lean'deki `Exists` için neden birinci izdüşüm bulunmadığını açıklamak;
- bir saf tip sistemi tanımlamak, bir sistemi λ-küpüne yerleştirmek ve özne indirgemesini ispatlamak;
- yapılar hesabını ifade etmek, yüksek mertebeden mantığı ve Leibniz eşitliğini bu hesapta kodlamak;
- terimleri iki yönlü kurallarla ve değerlendirmeyle normalleştirme ile denetlemek;
- örtük argümanlar içeren bir Lean terimini çekirdek terimi olarak okumak.

## Ön koşullar

F4'ten: bağımlı fonksiyon tipi (@def:typ-dependent-function-type), tanımsal eşitlik (@def:typ-definitional-equality) ve tip olarak önermeler (@def:typ-propositions-as-types). F2'den: niceleyiciler için kurallar (@def:fnd-forall-rules). Bölüm 2'den: tipleme kuralları ve üretim (@def:stlc-typing, @prop:stlc-generation). Bölüm 5'ten: F sistemi (@def:sysf-typing). Bölüm 6, @sec:dept-coc kısmındaki normalleşme teoreminin arkasındaki yöntemi verir (@thm:girsn-girard).
