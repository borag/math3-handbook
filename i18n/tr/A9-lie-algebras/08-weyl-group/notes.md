---
title: "Notlar"
source: content/A9-lie-algebras/08-weyl-group/notes.md
source_hash: "b903c8ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Basit yansımaların çarpımları gruptan önce geldi. Killing ve Cartan onları 1890 dolaylarında kullandı, ama bir grubun elemanları olarak değil [@armstrong2009, Kısım 2.6]. Weyl, yarı basit grupların temsilleri üzerine 1925 ve 1926 tarihli makalelerinde grubun kendisini bir araç yaptı [@weyl1925] ve grup onun adını taşır. Hawkins bu tarihi ayrıntılı olarak izler [@hawkins2000].

Coxeter, yansımaların ürettiği bütün sonlu grupları buldu [@coxeter1934]. Bunların hepsi kök sistemlerinden gelmez; koşulu @exr:wgrp-reflection-groups verir. Coxeter sonradan $s_1s_2\cdots s_\ell$ çarpımlarının mertebelerini ve özdeğerlerini hesapladı ve $h_W$ sayısı adını bu çalışmadan alır. Bourbaki, değişim özelliğini teorinin başlangıç noktası yaptı [@bourbaki1968]. Humphreys'in kitabı [@humphreys1990], önce sonlu yansıma gruplarını, ardından genel teoriyi işleyen standart giriştir.

## Buradan nereye

Bölüm 9, indirgenemez kök sistemlerini sınıflandırır. $\Phi$'nin iki tabanının birbirinden $W$'nin bir elemanı kadar farklı olduğunu, dolayısıyla $\langle\alpha_i, \alpha_j\rangle$ tam sayılarının tabana bağlı olmadığını kullanır. Bölüm 11'de grup, bir modülün ağırlıkları üzerinde etki eder ve kapalı temel oda her yörüngeden tam olarak bir ağırlık içerir. Bölüm 12'de indirgenemez bir modülün karakteri, $W$ üzerinden, $(-1)^{\ell(w)}$ işaretleriyle alınan iki toplamın oranıdır.

Mathlib'de [@mathlib2026] bir kök eşlemesinin Weyl grubu, eşlemenin otomorfizmalarının bir alt grubu olan `RootPairing.weylGroup`'tur. Kökler üzerindeki etkisi `RootPairing.weylGroup_apply_root`'tur. @thm:wgrp-presentation teoremindeki biçimde sunumlar, bir elemanın uzunluğu ve inversiyonlarıyla birlikte, `CoxeterSystem`'dir. $E_8$'in $m_{ij}$ sayıları `CoxeterMatrix.E₈` matrisidir. $W$'nin sunumunun bu olduğu, tabanlar üzerinde serbest ve geçişli etki ettiği ve Coxeter sayıları henüz Mathlib'de yoktur.

## Başka kitaplar

[@humphreys1972, Bölüm III], Kısım 8.3-8.5'in sonuçlarını kök sistemleri için birkaç sayfada ispatlar. [@humphreys1990, Bölüm 1] bunları, sunumla birlikte, bütün sonlu yansıma grupları için ispatlar; aynı kitapta Bölüm 3, dereceleri ve basit yansımaların çarpımlarını ele alır. [@armstrong2009, Bölüm 2] birçok resimli bir derlemedir ve ücretsiz okunabilir.
