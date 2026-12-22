---
title: İspatları Lean ile okumak ve yazmak
source: content/F1-proofs/12-lean-proofs/index.md
source_hash: "a4629988"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık birçok ispat okudunuz ve yazdınız: doğrudan ispatlar, çelişkiyle ispat ve durumlara ayırarak ispat, tümevarımla ispat, kümeler, fonksiyonlar ve büyüklükler hakkında ispatlar. Bu son bölüm ispatların kendisine bakıyor. Kendi yazmadığınız bir ispatı nasıl okursunuz? Bir sayfa notu, bir arkadaşınızın kontrol edebileceği bir ispata nasıl dönüştürürsünüz? Hangi hatalar yaygındır ve onları nasıl bulursunuz? Bir bilgisayar bir ispatın doğru olduğunu söylediğinde bu ne anlama gelir? @fig:two-checks bu bölümün cevabını tek bir resimde gösteriyor.

::: figure fig:two-checks {fig=f1-two-checks width=1.0}
Kim neyi kontrol ediyor. Bir okuyucu bir ispatın her adımını biraz güvenle kontrol eder, Lean ise her adımı hiç güvenmeden kontrol eder. İkisi de ispatın önermeyi ispatladığını kontrol eder. Ne demek istediğinizden yazdığınız önermeye giden kesik çizgili adımın sizden başka kontrol edeni yoktur.
:::

Bölümün iki yarısı var. İlk üç kısım kâğıt üzerindeki ispatlarla ilgilidir. Bir ispatı okumak için bir yöntem ve iyi yazılmış bir ispatın parçalarını ve sözcüklerini verirler. Sonra başkalarının işinde ve kendi işinizde tekrar tekrar karşılaşacağınız beş hatayı sıralarlar. Son üç kısım Lean hakkındadır. Önceki bölümlerin her biri Lean'de bir ispat yaptı ve her seferinde birkaç taktik kullandı. Burada taktikler tek bir tabloda bir araya geliyor ve her birinin kâğıt üzerindeki bir ispatın hangi adımını yaptığı gösteriliyor. Sonra Mathlib'de bir lemmanın nasıl bulunacağını ve Lean'in neyi kontrol edip neyi kontrol etmediğini görürüz.

İki yarı tek bir fikirde buluşur. İspat, her biri bir kuralla kendinden öncekilerden çıkan adımların bir listesidir. Okuyucu adımları özenle ve biraz güvenle kontrol eder. Lean onları hiç güvenmeden kontrol eder. İkisi de önermenin sizin kastettiğinizi söyleyip söylemediğini kontrol etmez ve bu kısım sizin işiniz olarak kalır.

Bu bölümün alıştırmalarının çoğu Lean alıştırmasıdır. Lean'i çalıştırırsanız onlardan daha çok şey öğrenirsiniz ama ilk alıştırmalar kâğıt üzerinde yapılabilir. Alıştırmaları bir arkadaşınızla yapın: biriniz yazsın, öbürünüz şüpheci olarak okusun, sonra yer değiştirin.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir ispatı dört adımla okumak: hedefi bulmak, planı bulmak, her adımı kontrol etmek, bir örnek üzerinde test etmek;
- bir ispatı iyi bir sırayla, her zamanki sözcüklerle, açık bir gösterimle ve doğru ayrıntı düzeyiyle yazmak;
- bir ispattaki beş yaygın hatayı bulmak: karşıt, eksik bir durum, yanlış sıradaki niceleyiciler, sıfıra bölme ve döngüsel akıl yürütme;
- kâğıt üzerindeki kısa bir ispatı `intro`, `apply`, `exact`, `rw`, `simp`, `induction`, `rcases`, `use`, `constructor`, `omega` ve `decide` taktikleriyle bir Lean ispatına dönüştürmek;
- Mathlib'de bir lemmayı adıyla, `exact?` ve `apply?` ile ve belgelerle bulmak;
- bir Lean ispatının neyi garanti ettiğini söylemek ve bir Lean önermesinin söylemesi gerekeni söyleyip söylemediğini kontrol etmek.

## Ön koşullar

Bu bölüm kitabın tamamını kullanır ama yeni bir şey kullanmaz. Bölüm 1 ve 2'nin mantığına, Bölüm 3'ün ispat yöntemlerine ve Bölüm 7'nin tümevarımına ihtiyacınız var. Örnekler kümeleri (Bölüm 4), fonksiyonları (@prop:comp-surjective), bölünebilmeyi (@prop:divides-rules) ve Bölüm 11'in doğal sayılarını kullanır. Lean kısımları için, @sec:proofs-in-lean gibi önceki bir bölümün en az bir Lean kısmını okumuş olmanız gerekir.
