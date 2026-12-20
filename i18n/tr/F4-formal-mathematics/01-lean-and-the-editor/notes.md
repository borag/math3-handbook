---
title: Notlar
source: content/F4-formal-mathematics/01-lean-and-the-editor/notes.md
source_hash: "ab1c8924"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Matematiği satır satır denetlemek için kurulan ilk program Automath'tı. N. G. de Bruijn onu 1967'de Eindhoven'da başlattı ve basılı ilk tanıtım 1970 tarihlidir [@debruijn1970]. Kullanıcıları tanımları, önermeleri ve ispatları biçimsel bir dille yazıyordu ve bir program her satırı bu dilin kurallarına göre denetliyordu. Erken dönemin en büyük metni, L. S. van Benthem Jutting'in 1977'de tamamlanan tezidir [@vanbenthemjutting1977]. Bu tez, Landau'nun *Grundlagen der Analysis* kitabının tamamını, yani doğal sayılardan karmaşık sayılara kadar sayı sistemlerinin kuruluşunu, Automath'a aktardı ve bilgisayar onu denetledi. Bölüm 2, Lean'de yaşamaya devam eden Automath fikirlerine geri döner.

Leonardo de Moura, Lean'i 2013'te Microsoft Research'te başlattı. Lean'in büyük bölümünün Lean ile yazıldığı yeni bir sürüm olan Lean 4, 2021'de anlatıldı [@demoura2021]. Mathlib, 2017'de Lean 3'ün kütüphanesi olarak başladı ve matematikçilerden ve bilgisayar bilimcilerinden oluşan bir topluluk tarafından yazıldı [@mathlib2020]. Lean 4'e geçişinin tamamlandığı 16 Temmuz 2023'te ilan edildi. O günden beri Mathlib her hafta büyüdü ve sürümü, @sec:ide-project kısmındaki gibi, ihtiyaç duyduğu Lean sürümünün adını taşır.

@sec:ide-help kısmındaki alışkanlıklar, yani sohbet, en küçük çalışan örnek ve ücretsiz belgeler, Mathlib çevresindeki topluluktan gelir [@leancommunity2026].

## Buradan nereye

Bölüm 2, bu bölümün bir araç olarak kullandığı kutuyu açar. Bir terimin ve bir tipin ne olduğunu, `2 + 2 = 4` ifadesinin neden `Prop` tipinde olduğunu ve bir ispatın neden bir terim olduğunu anlatır. Bölüm 3, bir taktiğin ne inşa ettiğini ve Lean'in çekirdeğinin bir ispatı kabul ederken neyi denetlediğini anlatır. Orada `propext` ile `#print axioms` komutunun gösterdiği öbür aksiyomlarla yeniden karşılaşırsınız. Bölüm 6, @sec:ide-help kısmındaki yardımı Mathlib'deki her lemmayı bulmanın bir yöntemine dönüştürür. Bölüm 11, büyük bir Lake projesini, yani bu serinin Lean kütüphanesini ve sürümlerinin kitaplarla nasıl uyumlu tutulduğunu gösterir. Bu kitabın dışında, F7 Tip Teorisi Lean'in denetlediği kuralları verir.

## Başka kitaplar

*Theorem Proving in Lean 4* [@avigad2024tpil], dilin standart rehberidir ve bu kitabın 2 ile 4. bölümlerinin eşlikçisidir. *Mathematics in Lean* [@avigad2020mil], eşitsizliklerden topolojiye kadar Mathlib ile ispat yapmayı, bir alıştırma projesiyle birlikte öğretir. İkisi de ücretsizdir ve ikisi de bu bölümdeki kurulumla başlar. Topluluğun web sitesi [@leancommunity2026] daha fazla ders listeler ve `lean-lang.org` adresindeki dil başvurusu dili tüm ayrıntısıyla anlatır. Heather Macbeth'in *The Mechanics of Proof* [@macbeth2023] kitabı, F1 düzeyinde, Lean ile ispatlara ilk derstir. Natural Number Game [@buzzard2023] web tarayıcısında çalışır ve kurulum gerektirmez; infoview'u okumayı alıştırmak için iyi bir yerdir. Kullandığınız Mathlib sürümü için belgeler [@mathlib2026], adlar ve önermeler konusunda başvuru kaynağıdır.
