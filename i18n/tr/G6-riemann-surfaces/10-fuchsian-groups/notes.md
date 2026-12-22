---
title: "Notlar"
source: content/G6-riemann-surfaces/10-fuchsian-groups/notes.md
source_hash: "baedc5c6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Poincaré, Fuchs gruplarına, diferansiyel denklemler üzerine çalışması kendisini onlara götürmüş olan Lazarus Fuchs'un adını verdi. 1882 tarihli uzun makalesi [@poincare1882] onları hiperbolik düzlemin hareket grupları olarak inceler ve çokgenler üzerine teoremi içerir. Klein böyle bir grupla daha önce karşılaşmıştı. Yedinci mertebeden dönüşüm üzerine makalesi [@klein1879], $168$ otomorfizması olan, cinsi $3$ olan yüzeyi $336$ üçgenden çizer. Fricke ve Klein konu üzerine iki ciltlik bir inceleme yazdılar. Birincisi [@frickeklein1897] grupların geometrisini, kanonik çokgenleri ve bunların parametrelerini içerir.

Siegel [@siegel1945], $\frac{\pi}{21}$'in en küçük alan olduğunu 1945'te ispatladı. Kısım 10.5'teki gibi, hesabının Hurwitz sınırı için olana benzediğini belirtti.

$3g - 3$ sayımı Riemann'a aittir. Teichmüller [@teichmuller1940] bunu, işaretli yüzeylerin bir uzayı üzerine bir teorem yaptı. [@acampo2016] derleme makalesi bu tarihi izler. Fenchel ve Nielsen'in metni [@fenchelnielsen2003], 2003'te basılmadan önce onlarca yıl boyunca kaynak gösterildi.

## Buradan nereye

T7, bütün ağırlıklardaki modüler formları ve onların Hecke operatörlerini Kısım 10.6'nın eğrileri üzerinde inceler. G31, yarı düzlemin yerine, ayrık grupları Kleinian (Klein) grupları olan $3$ boyutlu hiperbolik uzayı koyar. G15 daha yüksek boyutlu karmaşık manifoldları inceler.

Bu bölümdeki iki ispat üzerine birer söz söylemeye değer. Poincaré teoreminin ispatı çokgenin kopyalarını soyut bir grupla yapıştırır, dolayısıyla aynı anda grubun bağıntılarını da verir. Sonsuzda köşeleri olan çokgenler için bir koşul daha gerekir ve o durumu yalnızca ifade ettik. $j$'nin yörüngeleri ayırdığının ispatı, bir kontur integrali yerine $\wp$'nin diferansiyel denklemini kullanır.

Mathlib'de [@mathlib2026] `ModularGroup.fd` modüler bölgesini `ModularGroup.exists_smul_mem_fd` teoremiyle birlikte, `CongruenceSubgroup.Gamma0` ve `CongruenceSubgroup.Gamma` gruplarını, genel bir temel bölge kavramı olan `MeasureTheory.IsFundamentalDomain`'i ve `ModularForm` ile `CuspForm`'u bulduk. Dirichlet bölgelerini, Poincaré çokgen teoremini, alan formülünü ve cins formülünü orada bulamadık.

## Başka kitaplar

Katok [@katok1992] Fuchs grupları üzerine kısa bir derstir, Beardon [@beardon1983] ise Möbius dönüşümlerinin ayrık grupları üzerine daha uzun bir derstir. Diamond ve Shurman [@diamond2005] modüler eğrileri ve modüler formları ele alır. [@levy1999] derlemesi Klein kuartiği üzerinedir.
