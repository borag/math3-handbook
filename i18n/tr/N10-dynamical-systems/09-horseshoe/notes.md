---
title: Notlar
source: content/N10-dynamical-systems/09-horseshoe/notes.md
source_hash: "e0a0283c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Cartwright ve Littlewood, büyük bir parametreli ve periyodik zorlamalı van der Pol denklemini inceledi. Bazı parametreler için denklemin, birbirinden çok farklı iki periyotlu periyodik çözümlerinin yan yana bulunduğunu buldular [@cartwright1945]. Levinson onların denklemini parçalı doğrusal bir denkleme sadeleştirdi ve sembol dizileriyle kodlanan sonsuz sayıda periyodik çözüm buldu [@levinson1949]. Smale'in at nalı, onun Levinson'un makalesini okumasından doğdu.

Smale'in 1965 tarihli makalesi [@smale1965], transversal bir homoklinik noktası olan bir difeomorfizmanın bir yinelemesinin, bir Cantor kümesi üzerindeki kaydırmaya eşlenik olduğunu ve dolayısıyla sonsuz sayıda periyodik noktası bulunduğunu ispatladı. Poincaré, üç cisim probleminde transversal bir homoklinik yörüngenin oluşturduğu yumağı görmüştü [@poincare1890], Birkhoff da böyle bir noktaya yığılan periyodik yörüngeler bulmuştu. Smale'in 1967 tarihli derlemesi [@smale1967] hiperbolik kümeler programını ortaya koydu: Aksiyom A, spektral ayrışım ve yapısal kararlılık sanısı. Anosov'un aynı yıla ait monografisi [@anosov1967], bugün onun adını taşıyan difeomorfizmaların ve negatif eğrilikli manifoldların jeodezik akışlarının yapısal kararlı olduğunu ispatladı.

Hénon, dönüşümünü 1976'da Lorenz denklemlerinin Poincaré dönüşümü için basit bir model olarak önerdi [@henon1976] ve çekicisini sayısal deneyle buldu. Devaney ve Nitecki, dönüşümün at nalına sahip olduğu parametreleri buldu [@devaney1979]. Moser'in dersleri [@moser1973], Smale ve Birkhoff teoremini diziler üzerindeki kaydırmaya bir eşleniklikle ispatladı ve onu üç cisim problemine uyguladı.

## Buradan nereye

Bölüm 10, at nalının kaosunu $\log 2$ olan topolojik entropisiyle ölçer ve Hénon çekicisine ve Lorenz çekicisine Lyapunov üsleriyle döner. Bölüm 11, fonksiyonların yörüngeler boyunca ortalamalarını inceler ve Bölüm 8'deki kaydırma onun örneklerinden biridir. Hiperbolik kümelerin yapısal kararlılığı, Aksiyom A difeomorfizmaları teorisine [@smale1967] ve Robbin, Robinson ve Mañé'nin ispatladığı kararlılık sanısına götürür; @thm:hors-persistence bu kararlılığın bir özel durumudur.

## Başka kitaplar

[@katok1995, Bölüm 6], hiperbolik kümeleri, koni alanlarını, kararlı manifoldları, lambda lemmasını ve Smale ve Birkhoff teoremini her boyutta ele alır. [@katok1995, Bölüm 18], hiperbolik kümelerin yerel çarpım yapısını ve yapısal kararlılığını ele alır. [@guckenheimer1983, Bölüm 5], at nalını ve Smale ve Birkhoff teoremini verir; [@guckenheimer1983, Bölüm 6] ise uygulamalara bakarak Shilnikov teoremini ve Lorenz denklemlerinin homoklinik patlamasını verir. [@devaney2003, İkinci Kesim], at nalını ve Hénon dönüşümünü bu bölümün düzeyinde geliştirir. [@palis1982, Bölüm 2], lambda lemmasını ve Hartman ile Grobman teoremini ispatlar. [@moser1973], dizilerle kodlamayı ve bunun gök mekaniğindeki kullanımını verir.

Mathlib'de hiperbolik küme ve kararlı manifold yoktur. Bu bölümdeki ifadelerin kullandığı parçalar vardır. Mathlib bir eşleniklik için `Function.Semiconj f ga gb` yazar; bu, $f \circ g_a = g_b \circ f$ demektir. Periyodik noktalar ve asal periyotları `Function.IsPeriodicPt f n x` ve `Function.minimalPeriod f x` ile verilir. `cantorSet`, orta üçte bir Cantor kümesi $C$'dir. Kaydırmalar, Bölüm 8'deki gibi `SymbolicDynamics.FullShift` içindedir. @exr:hors-lean, Hénon dönüşümünün tersini kontrol eder.
