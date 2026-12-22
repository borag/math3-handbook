---
title: Notlar
source: content/F6-category-theory/05-limits/notes.md
source_hash: "a1ead06a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Limitler kategori teorisine topolojiden geldi. Eilenberg ve Steenrod, bir uzayın Čech homolojisini, o uzayın sonlu açık örtülerinin sinirlerinin homoloji gruplarının bir ters limiti olarak kurdular. Ayrıca grupların ve uzayların ters ve direkt limitlerini sistemli biçimde ele aldılar [@eilenbergsteenrod1952]. Bunlar kulelerin ve yönlendirilmiş sistemlerin limitleriydi, yani @sec:lim-general ve @sec:lim-filtered kısımlarındaki biçimlerdi. $\mathbb{Z}/p^n$ halkalarının ters limiti olarak $p$-adik tam sayılar, aynı fikrin daha eski bir örneğidir.

Kan, keyfî bir küçük kategoriden gelen funktörlerin limitlerini ve kolimitlerini, eşlenik funktörleri ilk kez tanıtan makalesinde tanımladı [@kan1958]. Limiti, @exr:lim-kan alıştırmasındaki gibi, köşegen funktörün sağ eşleniği olarak; kolimiti ise onun sol eşleniği olarak betimledi. Çarpımlar, eşitleyiciler, geri çekme kareleri ve bunların dualleri tek bir kavramın özel durumları oldu ve @thm:lim-products-equalizers genel bir ifade hâline geldi. Mac Lane'in kitabı, bu bölümün kullandığı koni, limit ve tam kategori dilini yerleştirdi ve kümelerin filtreli kolimitlerinin sonlu limitlerle yer değiştirdiğini ispatlar [@maclane1998].

## Buradan nereye

Bölüm 6 eşlenik funktörleri tanımlar ve bir sağ eşleniğin limitleri, bir sol eşleniğin kolimitleri koruduğunu ispatlar. Bu, @prop:lim-grp-creates önermesindeki unutkan funktörün neden limitleri koruduğunu açıklar ve @sec:lim-preservation kısmındaki başarısızlıkları da açıklar. Bölüm 7, eşlenikleri kurmak için tam kategorileri kullanır: eşlenik funktör teoremleri limitlere ihtiyaç duyar ve Freyd'in teoremi küçük bir tam kategorinin bir ön sıralama olduğunu gösterir. Bölüm 9, Abel kategorilerinde çekirdekleri ve koçekirdekleri inceler. Orada, @sec:lim-products kısmındaki gibi, sonlu bir çarpım aynı zamanda bir koçarpımdır. Bölüm 12 bir demeti bir eşitleyici koşuluyla, onun saplarını da @sec:lim-filtered kısmındaki filtreli kolimitlerle tanımlar. G5, iki açık kümenin birleşiminin temel grubunu, grupların bir ileri itmesi olarak, yani @ex:lim-pushouts örneğindeki birleştirilmiş serbest çarpım olarak hesaplar.

`finlim` paketi, sonlu kümelerin sonlu diyagramlarının limitlerini ve kolimitlerini, uyumlu aileleri arayarak ve birleştir-bul yöntemiyle hesaplar. Bir koninin evrensel özelliğini kaba kuvvetle denetler ve testleri @thm:lim-products-equalizers ile @thm:lim-filtered-commute teoremlerini küçük örneklerde test eder.

Mathlib'de [@mathlib2026] `F : J ⥤ C` üzerindeki bir koni `CategoryTheory.Limits.Cone F`, bir kokoni ise `Cocone F` ile gösterilir. Bir koninin limit olduğunun ispatı `IsLimit c` türünden bir terimdir ve `IsLimit.uniqueUpToIso` ifadesi @thm:lim-unique teoremidir. `HasLimit F` sınıfı bir limitin var olduğunu söyler ve o zaman `limit F` seçilmiş bir limittir. Özel biçimlerin kendi adları vardır: `prod X Y` ve `coprod X Y`, `equalizer f g` ve `coequalizer f g`, `pullback f g` ve `pushout f g`. `IsPullback` yüklemi bir karenin geri çekme karesi olduğunu belirtir ve `IsPullback.paste_horiz`, @prop:lim-pasting önermesinin bir yarısıdır. Bir son nesne `IsTerminal T` ile gösterilir; morfizmaları `IsTerminal.from`, teklik ifadesi ise `IsTerminal.hom_ext` ile verilir. Bir tam kategori `HasLimits C` özelliğine sahiptir ve `has_limits_of_hasEqualizers_and_products`, @thm:lim-products-equalizers teoremidir. Koruma ve yaratma, `PreservesLimit K F` ve `CreatesLimit K F` sınıflarıdır ve `CreatesLimit`, @def:lim-preserves tanımındaki gibi limitlerin yansıtılmasını genişletir. Bir filtreli kategori `IsFiltered J` ile gösterilir ve @thm:lim-filtered-commute teoremi `colimitLimitToLimitColimit_isIso` örneğidir. Uzaylar için `TopCat.limitCone`, @thm:lim-top teoremindeki limiti kurar; `TopCat.limit_topology` ve `TopCat.colimit_topology` ise topolojileri başlangıç ve varış topolojileri olarak belirler.

## Başka kitaplar

[@maclane1998, Bölüm III] limitleri ve kolimitleri tanımlar ve çarpımlarla eşitleyicilerin bütün limitleri verdiğini ispatlar; Bölüm IX ise filtreli kolimitleri ve bunların sonlu limitlerle yer değiştirmesini ele alır. [@riehl2016, Bölüm 3] limitleri, kolimitleri, korumayı ve yaratmayı çok sayıda örnekle işler ve @exr:lim-compactly-generated alıştırmasındaki uygun uzay kategorilerini tartışır. [@leinster2014, Bölüm 5], aynı örneklerin kümelerde, gruplarda ve uzaylarda verildiği temel düzeyde bir anlatımdır.
