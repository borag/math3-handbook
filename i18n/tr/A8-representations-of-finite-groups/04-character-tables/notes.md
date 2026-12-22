---
title: "Notlar"
source: content/A8-representations-of-finite-groups/04-character-tables/notes.md
source_hash: "9f2ac98e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Frobenius ilk karakter tablolarını 1896 tarihli makalesinde yazdı [@frobenius1896b]. Karakterleri, @thm:ctab-class-constants teoreminin tersten okunuşundaki gibi, $a_{ijk}$ sınıf sabitlerinden buldu ve dörtyüzlünün, sekizyüzlünün ve yirmiyüzlünün dönme gruplarının tablolarını verdi. Özünde $\omega(z_i)\omega(z_j) = \sum_k a_{ijk}\omega(z_k)$ denklemlerini çözdü; bu, @sec:ctab-dixon kısmının yöntemidir. Burnside, kitabının ikinci baskısında [@burnside1911], @sec:ctab-dixon kısmının sınıf matrisleriyle ve küçük grupların birçok tablosuyla, yöntemi standart bir araç yaptı. Dixon 1967'de onu bir programa dönüştürdü [@dixon1967]. Yuvarlama hatalarından kaçınmak için bir asal modülünde çalıştı ve @alg:ctab-dixon algoritmasındaki gibi, karmaşık değerleri $p$ modülündeki değerlerden geri elde etti. Schneider daha sonra yöntemi sınıf matrislerinin daha iyi bir seçimiyle hızlandırdı; bilgisayar cebiri sistemleri Burnside ve Dixon'ın yöntemini hâlâ kullanır.

Daha büyük grupların tabloları daha çok teori gerektirir; bunun büyük kısmı Bölüm 5-7'dedir. Conway, Curtis, Norton, Parker ve Wilson'ın 1985'te yayımladığı sonlu gruplar Atlas'ı, sporadik basit grupların ve başka birçok basit grubun tablolarını verir. Her tablonun yanına @sec:ctab-limits kısmının kuvvet dönüşümlerini basar, çünkü satırlar onları belirlemez.

## Buradan nereye

Bölüm 5 yeni karakterleri alt gruplardan indüksiyonla kurar ve bu, daha büyük grupların tablolarının satırlarının çoğunu verir. Bölüm 7, @alg:ctab-check algoritmasının test ettiği olguyu, yani $\chi(1)$'in $|G|$'yi böldüğünü ispatlar ve @sec:ctab-class-algebra kısmının sınıf sabitlerini, Burnside'ın mertebesi $p^aq^b$ olan gruplar hakkındaki teoremini ispatlamak için kullanır. Bölüm 8, sütunları devir tipleri olan $S_n$ tablosunu bulur. @sec:ctab-kernels kısmının çekirdekleri A15'in sonlu grup teorisinde, örneğin Frobenius'un çekirdek hakkındaki teoreminde geri gelir. Bu kitapta A3'ün olguları tablodan okunur: sınıf denklemi (A3, @thm:act-class-equation), $A_5$'in basitliği (A3, @thm:alt-a5-simple), $G/G'$ değişmeli grubu (A3, @thm:fab-structure) ve çözülebilirlik (A3, @prop:solv-composition).

Mathlib'de [@mathlib2026] eşlenik sınıfları `ConjClasses G`'dir ve @prop:ctab-commuting-pairs, @exr:ctab-lean-commuting alıştırmasında kullanılan `card_comm_eq_card_conjClasses_mul_card` teoremidir. Terimlerini @sec:ctab-columns kısmında sütunların verdiği sınıf denklemi `Group.nat_card_center_add_sum_card_noncenter_eq_card` teoremidir. $A_5$ grubu `alternatingGroup (Fin 5)`, basitliği ise `alternatingGroup.isSimpleGroup_five` teoremidir. @thm:ctab-a5 teoreminin tablosu Mathlib'de yoktur; @thm:ctab-column-orthogonality, @thm:ctab-normal-subgroups ve @thm:ctab-class-constants da yoktur.

## Başka kitaplar

[@serre1977, Bölüm 5] devirli ve dihedral grupların, $A_4$ ve $S_4$'ün ve küpün grubunun tablolarını kısa bir biçimde verir. [@fultonharris1991, Ders 2 ve 3] $S_4$, $A_4$, $S_5$ ve $A_5$'in tablolarını birçok resimle, simetrik ve dış karelerle bulur. [@jamesliebeck2001, Bölüm 16-18 ve 25-27] çözülmüş tabloların en çoğunu içerir; aralarında mertebesi $pq$ olan grupların, bazı $p$-gruplarının ve mertebesi $168$ olan basit grubun tabloları da vardır. Bölüm 17'si normal alt grupları ve yükseltmeleri tablodan okur. [@isaacs1976, Bölüm 2 ve 3] @sec:ctab-kernels ve @sec:ctab-class-algebra kısımlarının sonuçlarını, sınıf sabitleri ve Bölüm 7'nin tam sayı olma sonuçlarıyla birlikte, her sonlu grup için ispatlar.
