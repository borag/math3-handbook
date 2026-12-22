---
title: Özet
source: content/F4-formal-mathematics/07-automation/summary.md
source_hash: "cd3b588a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Hedefin biçimine göre bir taktik seçin, @fig:auto-opening içindeki gibi. Bazı taktikler sabit bir hedef sınıfına yöneliktir, bazıları ise arama yapar.
- `simp`, simp kümesiyle (@def:auto-simp-set) yeniden yazar ve normal biçime (@def:auto-normal-form) ulaşana kadar sürdürür. `simp?` kullanın ve bir dalın sonu dışında, yazdırdığı `simp only` satırını tutun. Simp lemmalarını karmaşıktan basite doğru yönlendirin ve iki yönü asla birden etiketlemeyin.
- `norm_num` sayı terimleriyle hesap yapar ve asallığı ispatlar. `decide`, çekirdekte bir karar yöntemi (@def:auto-decision-procedure) çalıştırır ve serbest değişkeni olmayan bir hedef ister. `omega`, `ℕ` ve `ℤ` üzerinde doğrusal aritmetiği, `ℕ` çıkarmasını ve sabitlere göre `/` ile `%` işlemlerini ele alır. `push_cast`, `norm_cast` ve `exact_mod_cast` zorlamaları taşır.
- `ring`, normal biçimleri karşılaştırarak değişmeli bir halkada bir denklemi ispatlar (@prop:auto-ring-normal-form). `field_simp`, hipotezlerin sıfırdan farklı olduğunu gösterdiği paydalardan kurtulur, `linear_combination` bir denklemi hipotezlerin bir bileşiminden ispatlar, `abel` ve `group` ise gruplarda çalışır.
- `linarith` bir sertifika (@def:auto-certificate) bulur: hipotezleri $0 < 0$ durumuna getiren negatif olmayan katsayılar. Farkas lemmasına (@thm:auto-farkas) göre, sıralı bir cisim üzerinde bir doğrusal sistemin çözümü olmadığında bu tür katsayılar her zaman vardır ve Fourier ile Motzkin'in yok etme yöntemi onları bulur.
- `nlinarith` önce hipotezleri ve ipuçlarını çarpar, `positivity` sözdizimi ağacının her düğümüne bir işaret verir, `gcongr` aynı biçimdeki iki ifadeyi karşılaştırır, `bound` ise bunları birleştirir.
- `tauto` önermeler mantığına karar verir. `aesop`, güvenli ve güvenli olmayan kurallarla bir hedef ağacında arama yapar, `grind` kongrüans kapanışını çözücülerle birleştirir, `fun_prop` ise sürekliliği ve benzer özellikleri bir fonksiyonun yapısından ispatlar.
- Hiçbir taktik her şeye karar vermez ve bazıları kendi sınıfları içinde bile tam değildir: `omega`, `grind`'ın ispatladığı bir sistemde başarısız olur. Hata iletisindeki atomları okuyun, taktiğe eksik olan lemmayı verin, yavaş bir hedefi daha küçük adımlara bölün ve Mathlib'deki bir değişikliğin bozabileceği adımları açık tutun.
