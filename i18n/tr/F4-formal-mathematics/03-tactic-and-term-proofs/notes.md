---
title: Notlar
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/notes.md
source_hash: "2bf68cdc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Taktikler, 1970'lerde Milner ve Edinburgh'daki meslektaşlarının geliştirdiği LCF sisteminden gelir [@gordon1979]. LCF'de bir teorem, soyut bir tipin değeridir ve bu tipin değerlerini yalnızca çıkarım kuralları üretebilir. Bir taktik, bir hedeften geriye doğru çalışan bir programdır: hedefi alt hedeflere indirger ve alt hedeflerin ispatlarını hedefin ispatına dönüştüren bir fonksiyon döndürür. *Taktik birleştiriciler* taktikleri birleştirir, Lean'deki `<;>` ve `all_goals` gibi. ML dili, LCF'de taktik yazmak için yapıldı ve tip sistemi teoremlerin soyut tipini korur. HOL, Isabelle ve HOL Light bu tasarımı izler, Rocq ve Lean de taktikleri ondan almıştır.

Öbür çizgi de Bruijn ile başlar. 1960'ların sonundan itibaren Automath'ta bir ispat bir terimdir ve küçük bir program, terimin önermesinin tipine sahip olduğunu denetler [@debruijn1970]. Taktik yoktur ve ispat terimleri elle yazılır. Lean bu iki çizgiyi birleştirir: ispatları Automath tarzında terimlerdir, taktikleri ise onları LCF tarzında kurar. Barendregt ve Wiedijk, küçük ve bağımsız bir programın ispatları denetleyebilmesi özelliğine “de Bruijn ölçütü” adını verdi. 2005 tarihli derlemeleri, o zamanın ispat asistanlarını bu ölçüte göre karşılaştırır [@barendregt2005].

Seçimden üçüncü hâlin olmazlığının çıktığı sonucu birden çok kez bulundu. Bishop, bunun bir biçimini 1967 tarihli yapıcı analiz kitabında bir problem olarak koydu. Diaconescu 1975'te bunu toposlar için ispatladı: seçim aksiyomunun geçerli olduğu bir toposta mantık klasiktir [@diaconescu1975]. Goodman ve Myhill 1978'de yapıcı küme teorisi için kısa bir ispat verdi [@goodman1978]. Lean'in temel kütüphanesindeki `Classical.em` ispatı, kümelerin genişlemesi yerine `propext` ve `funext` ile aynı argümanı izler.

Lean 4'ün taktik çerçevesi Lean'in kendisiyle yazılmıştır, bu yüzden kullanıcılar yeni taktikleri kendi ispatlarının diliyle yazabilir [@demoura2021]. Bu bölümdeki `use`, `push`, `gcongr` ve `positivity` gibi birkaç taktik temel kütüphanenin değil, Mathlib'in parçasıdır [@mathlib2020].

## Buradan nereye

Bölüm 4 yapıları ve tip sınıflarını ekler, onlarla birlikte de ayrıntılandırıcının @fig:tac-pipeline içinde yaptığı örnek aramayı ekler. Bölüm 6 lemma bulmayı anlatır ve `exact?` birkaç araçtan yalnızca biridir. Bölüm 7, `simp`, `omega`, `linarith` ve `positivity` gibi arama yapan taktikleri açar ve terimlerinin neye benzediğini gösterir. Bu kitabın dışında, F2 Mantık bir ispat sisteminin sağlamlığını ispatlar. Bu, bir çekirdeğe duyulan güvenin dayandığı teoremdir. F7 Tip Teorisi, çekirdeğin denetlediği kuralları, Diaconescu teoreminin ispatını ve üç aksiyomun teoriyle tutarlılığını verir.

## Başka kitaplar

*Theorem Proving in Lean 4* [@avigad2024tpil], taktikler üzerine seçenekleriyle birlikte daha ayrıntılı bir bölüm ve `propext`, `Quot.sound` ile `Classical.choice` konularını daha derinlemesine ele alan, aksiyomlar ve hesaplama üzerine bir bölüm içerir. *The Mechanics of Proof* [@macbeth2023], ilk dersin ispatlarını küçük bir taktik kümesiyle öğretir ve @sec:tac-basic kısmındaki taktikleri alıştırmak için iyi bir yerdir. Natural Number Game [@buzzard2023], doğal sayılar üzerinde `rw`, `induction` ve `intro` taktiklerini her seferinde bir seviye olarak alıştırır. İspat asistanlarının tarihi ve tasarımı için Barendregt ve Wiedijk'in derlemesi [@barendregt2005] kısa ve açıktır.
