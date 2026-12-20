---
title: Özet
source: content/F4-formal-mathematics/02-terms-and-types/summary.md
source_hash: "2052849b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Lean'in her terimi bir tipe sahiptir ve `#check` bu tipi gösterir (@def:typ-typed-term). Tip bir küme değildir: `3 : ℕ` bir hükümdür, bir önerme değildir. Farklı tiplerdeki sayı terimleri farklı terimlerdir ve bir `↑` zorlaması bir terimi başka bir tipe taşır.
- `α → β` tipindeki bir fonksiyon `fun x => t` biçiminde yazılır ve argümanının önüne yazılarak uygulanır (@def:typ-function-type). İki argümanlı bir fonksiyonun tipi `α → β → γ` olur ve `α → (β → γ)` diye okunur.
- Bir bağımlı fonksiyon tipi olan `(x : α) → β x` içinde değerin tipi argümana bağlıdır (@def:typ-dependent-function-type). `∀ x, P x` değerleri ispat olan böyle bir tiptir. Süslü parantez içindeki argümanlar örtüktür ve Lean onları birleştirme ile bulur.
- Tipler evrenlerde yaşar: `Prop : Type`, `Type : Type 1` ve böyle devam eder (@def:typ-universe). Bütün tiplerin tipi yoktur, çünkü `U : U` olan bir tip teorisi tutarsızdır (@prop:typ-no-type-in-type).
- Bir önerme `Prop` içinde bir tiptir ve onun ispatı bu tipin bir terimidir (@def:typ-propositions-as-types). Koşullu önerme ve `∀` fonksiyon tipleridir, `∧` ve `∃` ikililerdir, `∨` iki kurucuya sahiptir, `False` hiç kurucuya sahip değildir ve `¬p`, `p → False` demektir. Bir önermenin herhangi iki ispatı eşittir (@prop:typ-proof-irrelevance).
- Bir ispatı kontrol etmek, her terim biçimi için bir kural kullanarak bir terimin tipini hesaplamaktır (@alg:typ-type-check).
- Bir tümevarımsal tip kurucularıyla verilir ve terimleri kurucuların sonlu ağaçlarıdır (@def:typ-inductive-type). `ℕ`, `List`, `Option`, `Or`, `And`, `False`, `Exists` ve `Eq` tümevarımsal tiplerdir. Onlardan çıkan fonksiyonlar durumlara ayırarak tanımlanır.
- Bir tümevarımsal tipin özyineleyicisi, o tip üzerindeki her yapısal özyinelemeyi verir (@def:typ-recursor). `ℕ` için bu, F1'deki özyineleme teoremidir ve verdiği fonksiyon tektir (@thm:typ-nat-rec). Tümevarım, `Prop` içine özyinelemedir. Yapısal olmayan bir özyineleme, azalan bir ölçüye ihtiyaç duyar.
- Hesaplama iki terimi aynı terime getiriyorsa bu terimler tanımsal olarak eşittir ve o zaman `rfl` onların eşitliğini ispatlar (@def:typ-definitional-equality). `n + 0 = n` hesaplamayla doğrudur, ama `0 + n = n` tümevarım ister (@prop:typ-zero-add).
