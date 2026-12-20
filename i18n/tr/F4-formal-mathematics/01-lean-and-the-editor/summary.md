---
title: Özet
source: content/F4-formal-mathematics/01-lean-and-the-editor/summary.md
source_hash: "0f3461e7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir ispat asistanı, biçimsel bir dilde yazılmış bir ispatın her adımını aksiyomlara kadar denetler ve ispatlanması gereken kısmı gösterir (@def:ide-proof-assistant). Lean 4 hem bir ispat asistanı hem de bir programlama dilidir. elan, Lean sürümlerini kurar, araç zinciri `lean` ve `lake` araçlarını içerir, Mathlib ise matematik kütüphanesidir.
- VS Code ve “Lean 4” eklentisini kurun, `lake new ... math` ile bir proje oluşturun, `lake exe cache get` komutunu çalıştırın ve projenin klasörünü açın. `live.lean-lang.org` adresindeki web editörü kurulum gerektirmez.
- Bir Lean dosyası baştan okunur. Önce `import` gelir. `def`, `theorem` ve `example` dosyaya bir şey ekler; `#check`, `#eval` ve `#print` soru sorar. Semboller ters eğik çizgiyle yazılır, örneğin `ℕ` için `\N`.
- Infoview, imlecin bulunduğu yerdeki hedefi gösterir: değişkenlerden ve hipotezlerden oluşan bağlamı, `⊢` işaretini ve amacı (@def:ide-goal). Her satırdan sonra onu okuyun. Bir nokta `·`, birkaç hedeften birinin ispatını başlatır.
- Dört yaygın hata şunlardır: tip uyuşmazlığı, bilinmeyen tanımlayıcı, başarısız taktik ve çözülmemiş hedefler. Bir dosyada önce ilk hatayı düzeltin ve iletideki hedefi okuyun. Başarısız bir otomatik taktik, iddianın yanlış olduğu anlamına gelmez, doğru olduğu anlamına da gelmez.
- `sorry`, her ispat yerine kabul edilir ve onu içeren bildirimde bir uyarı verilir (@def:ide-sorry). `#print axioms`, bir `sorry`'ye dayanan her bildirim için, uyarı olmasa bile, `sorryAx` aksiyomunu listeler (@prop:ide-sorry-warning).
- Bir Lake projesi sürümlerini `lean-toolchain` ve `lakefile.toml` dosyalarında belirtir, `lake-manifest.json` ise tam commit'leri kaydeder. `lake build` bütün projeyi denetler. Mathlib içindeki adlar sürümler arasında değişir, bu yüzden sürümü sabit tutun ve güncellemeyi bilerek yapın.
- Yardım için önce fareyle üzerine gelme, `#check`, `#help tactic` ve `exact?` komutlarını kullanın, sonra belgelere ve kaynak koduna bakın, ardından en küçük çalışan örnekle Zulip sohbetine başvurun.
