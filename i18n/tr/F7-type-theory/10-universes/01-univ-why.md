---
title: "Neden tek bir tipler tipi fazla gelir"
source: content/F7-type-theory/10-universes/01-univ-why.md
source_hash: "1438aaea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tip teorisinin tiplerin tiplerine ihtiyacı vardır. Her tip üzerindeki özdeşlik fonksiyonunun tipi olan $\Pi A{:}*.\,A \to A$, tipler üzerinde niceleme yaptığı için tiplerin topluluğuna bir $*$ adı gerektirir. `List` bir tip alır ve bir tip verir, bu yüzden $* \to *$ tipinin bir terimidir. Bu kısım $*$ sırasının kendisinin nerede yaşadığını ve ilk cevabın neden bozulduğunu soruyor.

## Her tip için bir tip

Bölüm 7'deki λ-küpünde cevap ikinci bir sıradır: $* : \square$ ve $\square$ sırasının tipi yoktur (@def:dept-pts). Yapılar hesabı $\square$ sırasındaki $* \to *$ türünü oluşturabilir ama türler üzerinde niceleme yapamaz, çünkü $\Pi K{:}\square.\,K$ için $\square$ hakkında bir aksiyom gerekir. Bu sınırı kaldırmanın en kısa yolu, $* : *$ aksiyomuyla tek bir sıra kullanmaktır. O zaman her tip, her tür ve sıranın kendisi tek bir evrenin terimleri olur ve her niceleyiciye izin verilir.

Martin-Löf'ün 1971'deki ilk tip teorisi bu yolu izledi: bir $V$ evreni ve $V \in V$ kuralı vardı [@martinlof1971]. Kural doğaldır, çünkü evren her tipi içerir, o hâlde kendisini de içermelidir. Bu, aynı zamanda naif küme teorisinin tüm kümelerin kümesini oluştururken attığı adımdır.

## Paradoksların dersi

Russell, kendi elemanı olmayan tüm kümelerin kümesini buldu. Bu küme kendi elemanıysa değildir, değilse elemanıdır. Onun çıkış yolu bir hiyerarşiydi: bireylerin tipi 0, bireylerin sınıflarının tipi 1, bunların sınıflarının tipi 2 olur ve bir sınıf yalnızca daha düşük tipten nesneler içerebilir [@russell1908]. “$x$, $x$'in elemanı mıdır?” sorusu o zaman anlamsızdır, çünkü $\in$ işaretinin iki yanındakilerin tipleri farklı olmalıdır.

Girard 1972'de $* : *$ kuralının aynı biçimde tutarsız olduğunu gösterdi. Bunu, tüm ordinallerin sıralaması hakkındaki Burali-Forti paradoksunun tip teorik bir biçimiyle yaptı [@girard1972]. $\Pi q{:}*.\,q$ tipinde kapalı bir terim vardır, yani her tipin bir terimi ve her önermenin bir ispatı vardır. @sec:univ-girard-paradox ispatı Hurkens'in kısa biçimiyle veriyor.

## Lean'in planı

Lean, Russell'ı izler. `Sort 0`, `Sort 1`, `Sort 2` ve devamından oluşan bir evrenler kulesi vardır ve `Sort u : Sort (u + 1)` geçerlidir (@def:typ-universe). `Sort 0`, `Prop`'tur ve `Sort (u + 1)`, `Type u`'dur. Hiçbir evren kendi terimi değildir, bu yüzden paradoksun başlayacağı yer yoktur. `Type u` üzerinde niceleme yapan bir tip `Type (u + 1)` içinde yaşar ve aynı kural her niceleyiciyi bir düzey yukarı taşır.

Kule dört soru doğurur. `Type` içindeki bir tip `Type 1` içinde de midir (@sec:univ-hierarchy)? Bir tanım aynı anda her düzeyde nasıl çalışır (@sec:univ-levels)? `Prop` üzerindeki bir niceleyici yukarı taşınmak zorunda mıdır (@sec:univ-prop)? Hangi ispatlar veri vermek için parçalanabilir (@sec:univ-irrelevance)?

::: check chk:univ-why
1. Yapılar hesabında $* \to *$, $\square \to *$ ve $\Pi A{:}*.\,A$ ifadelerinden hangilerinin tipi vardır?
2. `Type → Type` Lean'in hangi evrenindedir?
:::
