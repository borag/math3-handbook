---
title: Notlar
source: content/A3-groups/11-free-groups/notes.md
source_hash: "4c86300e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

[William Rowan Hamilton]{.idx}, 1856'da bir grubun sunumunun ilk örneklerinden birini verdi. İkosiyan hesabı, yirmiyüzlünün dönme grubunu iki üreteç ve $a^2 = b^3 = (ab)^5 = e$ türünden bağıntılarla anlatır. Bu, @exr:pres-von-dyck alıştırmasındaki $G_5$ grubudur.

[Walther von Dyck]{.idx}, Felix Klein'ın öğrencisiydi. 1882'de üreteçler ve bağıntılarla tanımlanan grupların ilk sistematik incelemesini yaptı [@dyck1882]. Bir sunumun grubunu, bağıntısız bir grubun bölüm grubu olarak tanımladı ve adını taşıyan teoremi ispatladı.

[Max Dehn]{.idx}, 1911'de kelime problemini, eşlenik problemi ve izomorfizma problemiyle birlikte ortaya koydu. Bu problemler topolojideki yüzeylerin ve başka uzayların grupları içindi [@dehn1911]. [Emil Artin]{.idx}, 1925'te örgü gruplarını tanıttı [@artin1925].

[Jakob Nielsen]{.idx}, 1921'de bir serbest grubun her sonlu üreteçli alt grubunun serbest olduğunu ispatladı. [Otto Schreier]{.idx}, 1927'de bir serbest grubun her alt grubunun serbest olduğunu, @sec:pres-nielsen-schreier kısmındaki yöntemle ve indeks formülüyle ispatladı [@schreier1927].

[J. A. Todd]{.idx} ve [H. S. M. Coxeter]{.idx}, 1936'da yan küme sayımı yöntemlerini yayımladı [@toddcoxeter1936].

[Pyotr Novikov]{.idx} 1955'te, [William Boone]{.idx} ise ondan bağımsız olarak [@boone1959], kelime problemi çözülemeyen, sonlu sunumla verilen gruplar buldu. Sergei Adian 1955'te, Michael Rabin ise 1958'de, sonlu bir sunumun aşikâr grubu verip vermediğine karar veren bir algoritmanın olmadığını gösterdi.

## Buradan nereye

Topoloji rafı, sunumlarla temel gruplar olarak karşılaşır. Bir çizgenin temel grubu serbesttir ve Seifert-van Kampen teoremi, bir uzayın temel grubunu parçalarının sunumundan hesaplar. Orada Schreier çizgesi, çember buketinin bir örtü uzayı olur ve Nielsen-Schreier teoreminin ikinci bir ispatı ortaya çıkar. @sec:pres-word-problem kısmındaki örgü grupları, konfigürasyon uzaylarının temel grupları olarak geri döner.

Hesaplama rafı, yan küme sayımını ve hesaplamalı grup teorisinin öbür yöntemlerini geliştirir. Bölüm 12, küçük mertebeli grupları anlatmak için sunumları kullanır. Lean kütüphanesi Mathlib de serbest grupları `FreeGroup`, sunumla verilen grupları `PresentedGroup` olarak tanımlar.

## Başka kitaplar

[@dummitfoote2004, Kısım 6.3] serbest grupları ve sunumları ele alır. [@rotman1995, Bölüm 11 ve 12] serbest grupları ve serbest çarpımları, Nielsen-Schreier teoremini, ayrıca kelime problemini ve Novikov ile Boone'un teoremini ele alır.
