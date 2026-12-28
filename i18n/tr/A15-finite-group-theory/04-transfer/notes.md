---
title: Notlar
source: content/A15-finite-group-theory/04-transfer/notes.md
source_hash: "8788dcd8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Transfer, Schur'un 1902 tarihli kısa bir makalesinde ortaya çıkar [@schur1902]. Makale, Frobenius'un bir teoremini karakterler olmadan ispatlar. Mertebesi indeksiyle aralarında asal olan merkezî bir alt grubun bir direkt çarpan olduğunun doğrudan bir ispatını, yani bizim @cor:tnsf-central-factor sonucumuzu da içerir. Onun adını taşıyan çarpan, projektif temsiller üzerine 1904 tarihli makalesinden gelir [@schur1904].

Burnside 1900'de, mertebesi tek sayı olan bir grubun, en küçük $p$ asalı için indeksi $p$ olan bir normal alt grubu olmasını sağlayan, grubun mertebesi üzerine koşullar verdi [@burnside1900]. Kitabının ikinci baskısında normal tümleyen teoremi Kısım 243'tedir. Oradaki ispat, her satırında ve her sütununda 0'dan farklı tam olarak bir elemanı olan matrisleri ve bu elemanların bir çarpımını kullanır [@burnside1911]. Aynı yerde, mertebesi ne 12'ye ne de bir asalın küpüne bölünen bir grubun çözülebilir olduğu sonucu da vardır. Bu, bizim @cor:tnsf-eight-or-twelve sonucumuzdan çıkar.

Basit grupların mertebelerinin aranması daha eskidir. Hölder 1892'de 200'e kadar yalnızca 60 ve 168'in böyle olduğunu gösterdi [@holder1892]. Cole 500'e, sonra 660'a kadar devam etti. Oradaki basit mertebeler 360, 504 ve 660'tır ve mertebesi 504 olan grup yeniydi [@cole1892; @cole1893]. Burnside 1092'ye kadar sürdürdü [@burnside1895]. Hölder'in mertebesi karesiz olan grupları sayması 1895 tarihlidir [@holder1895].

Artin 1929'da, sayı cisimlerindeki idealler üzerine bir soruyu, sonlu bir grubun transferi üzerine bir soruya dönüştürdü [@artin1929].

## Buradan nereye

Bölüm 5, @thm:tnsf-burnside teoreminin dışarıda bıraktığı durumu, değişmeli olmayan ya da normalleyeninin merkezinde olmayan bir Sylow alt grubunu ele alır. $P \cap G'$'yi bütün $P$'ler için hesaplar ve Frobenius'un normal bir $p$-tümleyeni için bir ölçütünü verir. Bölüm 7, merkezleri farkıyla basit olan mükemmel grupları inceler. Kendisi basit olmayan en küçüğü $\mathrm{SL}_2(5)$'tir. Bölüm 8, beşi elekte ortaya çıkan $\mathrm{PSL}_n(q)$ gruplarının basitliğini ispatlar. A8'de Burnside'ın iki asal üzerine teoremi karakterlerle ispatlanır (@thm:bpq-burnside). A10, Schur çarpanını bir homoloji grubu olarak açıklar (@eq:grss-hopf).

## Başka kitaplar

[@isaacs2008, Bölüm 5], normal tümleyenler üzerine daha fazla teoremle, Kısım 4.2-4.6'ya yakındır. [@kurzweil2004, Bölüm 7] transferi, $p$-grubu olan bölüm gruplarıyla birleştirir. En çok malzeme [@huppert1967, Bölüm IV] içindedir. [@rotman1995, Bölüm 7] genişlemeleri, transferi ve Schur çarpanını bir bölümde ele alır. [@aschbacher2000, Kısım 33 ve 37] özlüdür ve mükemmel grupların merkezî genişlemelerini içerir.

Mathlib'de transfer `MonoidHom.transfer`, normal tümleyen teoremi `MonoidHom.ker_transferSylow_isComplement'` ve Sylow alt grupları devirli olan grupların yapısı `isZGroup_iff_exists_mulEquiv` olarak vardır [@mathlib2026]. Mükemmel gruplar da oradadır; odak alt grubu teoremi, `Subgroup.commutator_inf_eq_focalSubgroup`, de öyledir. Hölder formülü, $V(G)$'nin @thm:tnsf-abelian-sylow teoremindeki betimlemesi ve grupların evrensel merkezî genişlemeleri orada yoktur.
