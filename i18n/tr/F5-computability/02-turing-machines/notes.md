---
title: Notlar
source: content/F5-computability/02-turing-machines/notes.md
source_hash: "f4e25487"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Turing'in “On computable numbers, with an application to the Entscheidungsproblem” başlıklı makalesi 1936 Mayıs'ında alındı, o yılın sonunda yayımlandı ve 1937'de bir düzeltme eklendi [@turing1937]. Makale makineleri tanımladı, Kısım 9'da bu makinelerin bir insanın yaptığı her hesaplamayı kapsadığını savundu, evrensel bir makine kurdu ve verilen bir makinenin $0$ simgesini hiç yazıp yazmayacağına hiçbir makinenin karar veremediğini ispatladı. Church, Hilbert'in sorusunun aynı cevabına birkaç ay önce λ-hesabı ile ulaşmıştı. Turing bir ekte bu iki kavramın örtüştüğünü ispatladı. Post'un aynı yıla ait “işçisi” kutular boyunca ilerler ve onları işaretler. Bu, adı dışında her yönüyle bir makinedir [@post1936]. Church'ün tanımını tüm algoritmaların tanımı olarak kabul etmemiş olan Gödel, Turing'in çözümlemesini kabul etti.

@sec:turm-variants kısmındaki varyantlar 1950'li ve 1960'lı yıllarda incelendi. O yıllarda birkaç şeritli makineler adım saymak için standart model oldu. Shannon 1956'da evrensel bir makine için iki simgenin ya da iki durumun yettiğini gösterdi. Minsky iki sayacın yettiğini ispatladı [@minsky1961]. Hennie tek şeritte palindromlar için kare alt sınırı ispatladı [@hennie1965]. Rabin ve Scott sonlu otomatları inceledi [@rabinscott1959]. Onlar ve Shepherdson, her iki yöne giden ama yazamayan bir kafanın hiçbir şey kazanmadığını birbirinden bağımsız olarak gösterdi [@shepherdson1959].

Radó, meşgul kunduzu 1962'de hiçbir makinenin hesaplayamadığı bir fonksiyonun basit bir örneği olarak tanımladı [@rado1962]. Lin 1963 tarihli tezinde $n = 3$ durumunu çözdü [@lin1965], Brady de $n = 4$ durumunu çözdü [@brady1983]. Marxen ve Buntrock 1989'da beş durumlu şampiyonu buldu. bbchallenge ortak çalışması 2024'te beş durumlu hiçbir makinenin daha uzun çalışmadığını ispatladı [@bbchallenge2026].

## Buradan nereye

Bölüm 4, Church-Turing tezini ifade eder ve onun ilk bulgusu olarak @thm:turm-equivalence teoremini verir. Bölüm 6 evrensel bir Turing makinesi kurar. Bu, her makineyi tablosundan çalıştıran bir makinedir. Bölüm 6 ayrıca durma probleminin karar verilemez olduğunu ispatlar ve $\Sigma$ fonksiyonunun hesaplanabilir her fonksiyondan hızlı büyüdüğünü gösterir. Bölüm 7 durma problemini başka problemlere indirger, bunu çoğunlukla @def:turm-configuration tanımındaki konfigürasyonları kodlayarak yapar. Bölüm 12 bir kelimedeki bilgiyi, onu yazdıran en kısa programın uzunluğuyla ölçer. Bölüm 14 adımları @def:turm-multitape tanımındaki makinelerle sayar ve @thm:turm-multitape teoremindeki kare, P sınıfının şerit sayısına bağlı olmamasının nedenidir. D12'deki Cook-Levin teoremi bir çalışmanın uzay-zaman diyagramını, her hücre, adım ve simge için bir değişken olacak şekilde önerme mantığının bir formülü olarak yazar.

## Başka kitaplar

[@cutland1980, Bölüm 3], Turing makinelerini ve bunların sınırsız yazmaç makinesine denkliğini @sec:turm-equivalence düzeyinde sunar. [@minsky1967], Turing makinelerini, evrensel makineleri ve iki yazmaçlı makineleri birçok diyagramla ele alır. Turing'in makalesi [@turing1937] uzundur ama okunabilir. İlk evrensel makinede, sonraki okurların düzelttiği birkaç hata vardır.

Mathlib, `Turing` ad alanında birkaç tür Turing makinesi içerir [@mathlib2026]. `Turing.TM0.Machine`, @def:turm-machine tanımına yakın, tek şeritli bir makinedir. Bir adım için `Turing.TM0.step`, bir çalışmanın çıktısı için `Turing.TM0.eval` kullanılır. Şerit `Turing.Tape` ile gösterilir, yönler `Turing.Dir` ile verilir ve @exr:turm-lean alıştırmasındaki `Turing.Tape.move_left_right` lemması bulunur. Birkaç yığınlı daha zengin makineler, @sec:turm-variants kısmındaki gibi, daha basit makinelere derlenir: `Turing.TM1to0.tr_eval` ve `Turing.TM2to1.tr_eval`, derlenen makinenin aynı çıktıya sahip olduğunu söyler. `Turing.PartrecToTM2.tr_eval`, Bölüm 4'teki kısmi özyinelemeli fonksiyonları bu tür makinelere derler. Bu, @thm:turm-simulates-regm teoreminin bir biçimidir.
