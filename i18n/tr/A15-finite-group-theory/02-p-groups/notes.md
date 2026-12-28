---
title: Notlar
source: content/A15-finite-group-theory/02-p-groups/notes.md
source_hash: "97f6a846"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Sylow 1872'de, mertebesi $p^n$ olan bir grubun 1'den farklı bir merkezi olduğunu ispatladı [@sylow1872]. Frattini 1885'te kendi adını taşıyan alt grubu tanımladı ve nilpotent olduğunu ispatladı [@frattini1885]. Burnside'ın 1911 tarihli kitabında, mertebesi bir asal kuvveti olan gruplar üzerine, indeksi $p$ olan devirli bir alt grubu olan grupları da içeren bir bölüm vardır [@burnside1911]. Sistemli teori, derleme formülünü ve düzenli $p$-gruplarını içeren, P. Hall'un 1934 tarihli makalesiyle başlar [@hall1934]. Gaschütz 1953'te herhangi sonlu grupların Frattini alt grubunu inceledi [@gaschutz1953].

$|P : P'| = 4$ olan 2-grupları üzerine teorem genellikle Taussky'ye, sınıf cisimleri üzerine 1937 tarihli bir makalesine atfedilir [@taussky1937]. Kaloujnine 1948'de, derecesi $p^k$ olan simetrik grupların Sylow alt gruplarını, elemanlarını polinom tabloları olarak yazan bir hesapla betimledi [@kaloujnine1948]. Baer, @exr:pgrp-baer alıştırmasındaki karşılıklılığı 1938'de buldu [@baer1938]. Thompson $J(P)$ alt grubunu 1964 tarihli kısa bir makalede tanıttı [@thompson1964]. Mertebesi tek sayı olan grupların çözülebilir olduğunun ispatında sayfaların büyük bir kısmını $p$-grupları ve otomorfizmaları doldurur [@feitthompson1963].

Higman'ın alt sınırı 1960, Sims'in sınırı 1965 tarihlidir [@higman1960; @sims1965]. 2002'de Besche, Eick ve O'Brien, mertebesi en çok 2000 olan grupların kurulmasını betimledi [@besche2002]. Yirmi yıl sonra Burrell 1024 mertebesi için sayıyı düzeltti [@burrell2022]. Leedham-Green ve Newman'ın eş sınıf sanıları 1980 tarihlidir ve @sec:pgrp-maximal-class kısmındaki ifadenin ispatları 1994'te yayımlandı [@leedhamgreennewman1980; @leedhamgreen1994; @shalev1994].

## Buradan nereye

Bölüm 3, aralarında asal mertebeli otomorfizmaları inceler ve $p$-grupları için başlangıç noktası @thm:pgrp-coprime-automorphism teoremidir. Bölüm 5, bir grubun ne zaman normal bir $p$-tümleyeni olduğuna karar vermek için Thompson alt grubunu kullanır. Bölüm 6'da @thm:pgrp-unique-subgroup, bir Frobenius tümleyeninin Sylow alt gruplarını verir. Bölüm 7, herhangi bir sonlu grubun Fitting alt grubunu kurmak için komütatörleri kullanır. A10, katmanların yapıştırılmasını $H^2$ grubuyla açıklar.

## Başka kitaplar

[@huppert1967, Bölüm III], nilpotent grupların ve $p$-gruplarının uzun ve ayrıntılı bir anlatımıdır. [@kurzweil2004, Bölüm 5] ve [@aschbacher2000, Bölüm 8] daha kısadır ve basit grupların incelenmesini hedefler. [@isaacs2008, Bölüm 4] komütatörleri büyük bir özenle ele alır. [@leedhamgreen2002], eş sınıf ve maksimal sınıf üzerine bir kitaptır. Algoritmalar için [@holt2005] kaynağına bakın.

Mathlib'de $p$-grupları `IsPGroup`, Frattini alt grubu `frattini` adıyla, `frattini_nongenerating` ve `frattini_nilpotent` teoremleriyle birlikte, dihedral gruplar `DihedralGroup`, genelleştirilmiş kuaterniyon grupları `QuaternionGroup` adıyla bulunur [@mathlib2026]. @thm:pgrp-sylow-symmetric teoreminin 1. maddesi `Sylow.mulEquivIteratedWreathProduct`'tır. Ekstra özel gruplar, Thompson alt grubu ve @thm:pgrp-cyclic-maximal orada yoktur.
