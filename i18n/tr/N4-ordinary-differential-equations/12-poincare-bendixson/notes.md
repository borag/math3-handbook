---
title: Notlar
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/notes.md
source_hash: "6f5c4ae9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Poincaré limit çevrimlerini, bir diferansiyel denklemle tanımlanan eğriler üzerine yazdığı ve 1881'den 1886'ya kadar dört bölüm hâlinde yayımlanan makalesinde ortaya koydu [@poincare1881a]. Bunlara cycles limites adını verdi: öteki eğrilerin spiraller çizerek yaklaştığı kapalı integral eğrileri. Alanın eğrilerinin tek yönde geçtiği, iki temassız kapalı eğri arasındaki bir halkada kalan bir eğrinin, halkadaki bir kapalı eğriye yaklaştığını gösterdi. Bu, @thm:pbt-trapping teoreminin dairesel halka biçimidir. Tekil noktaların sayısı sonlu olan polinom alanlarla çalıştı.

Ivar Bendixson genel teoremi 1901'de ispatladı [@bendixson1901]. Sınırlı bir bölgedeki yarım bir integral eğrisinin limit noktalarını inceledi. Aralarında tekil noktalar bulunmadıkça bu noktaların kapalı bir integral eğrisi oluşturduğunu gösterdi ve tekil nokta içeren limit kümelerini betimledi. Argümanı, düzlemin bir kapalı eğriyle ayrılmasından yararlanır. Bu, Jordan'ın 1887'de ifade ettiği [@jordan1887] ve Veblen'in 1905'te titizlikle ispatladığı [@veblen1905] bir sonuçtur. Aynı makale, Bölüm 11'deki Bendixson ölçütünü de içerir.

Balthasar van der Pol, 1926'da triyot osilatörünü inceledi [@vanderpol1926]. Denkleminin integral eğrilerini izoklinlerle çizdi ve parametrenin her değeri için tek bir kapalı eğri buldu. Bu eğrinin, çembere yakın bir biçimden, kendisinin gevşeme salınımları dediği yavaş evrelere ve sıçramalara doğru değişimini izledi. Bu tür salınımları kalp atışının modeli olarak da önerdi. Alfred Liénard iki yıl sonra, bugün onun adını taşıyan denklem sınıfı için kapalı eğrinin var olduğunu ve tek olduğunu ispatladı [@lienard1928]. @sec:pbt-trapping kısmında kullanılan $x$ ve $y = x' + F(x)$ düzleminde çalıştı.

E. E. Sel'kov, maya özütlerinde gözlenen ara ürün derişimlerinin salınımlarını açıklamak için 1968'de glikoliz modelini önerdi [@selkov1968]. Edward Lorenz 1963'te, bir konveksiyon modelinden çıkan üç denkleminin çözümlerinin ne periyodik ne de yakınsak olduğunu ve başlangıç durumundaki küçük farkların büyüdüğünü buldu [@lorenz1963]. Warwick Tucker 2002'de, bir bilgisayarın yardımıyla Lorenz çekicisinin var olduğunu ispatladı.

## Buradan nereye

Poincaré dönüşümü, akışlardan dönüşümlere geçişin köprüsüdür. N10 bunu her boyutta inceler. Orada, birim çember üzerinde $1$ dışında hiçbir Floquet çarpanı yoksa periyodik yörünge hiperboliktir ve kararlı manifold teoremi onun yakınındaki çözümleri betimler. Aynı cilt, düzlemsel akışların yapısal kararlılığını, @sec:pbt-next kısmındaki simit üzerindeki akışları ve Hopf çatallanmasını ele alır. Bu çatallanmada, Jacobi matrisinin izi işaret değiştirirken bir odaktan bir limit çevrim doğar. Hilbert'in on altıncı problemi, belli bir dereceden bir polinom sistemin limit çevrimlerinin sayısı için bir sınır ister. Tek bir polinom sistemin çevrim sayısının sonlu olduğu ancak 1990 dolaylarında ispatlanmıştır. $2$. derece için bile, bütün sistemler için bir sınırın hakem değerlendirmesinden geçmiş bir ispatı Aralık 2026 itibarıyla bilinmemektedir. OpenAI'ın 24 Eylül 2026 tarihli bir ön baskısı, her derece için böyle bir sınırın var olduğunu öne sürüyor [@openai2026ac] ve bu bölüm onu kullanmaz. Periyodik yörüngelerin atış ve kolokasyon yöntemleriyle hesaplanması C1'e aittir.

## Başka kitaplar

[@strogatz2018, Bölüm 7], limit çevrimleri bu bölümün düzeyinde ele alır. Kapalı yörüngeleri dışlar, glikoliz modeli için tuzak bölgeleriyle varlıklarını ispatlar, Liénard teoremini ifade eder ve gevşeme salınımlarını hesaplar. Kitabın Bölüm 8'inde Poincaré dönüşümleri vardır. [@hirsch2013, Bölüm 10] Poincaré-Bendixson teoremini yerel kesitler ve akış kutularıyla ispatlar, Bölüm 12 ise van der Pol çevriminin varlığını ve tekliğini ispatlar. [@teschl2012, Bölüm 7] teoremi düzlemsel akışlar için ispatlar, Bölüm 12 ise Poincaré dönüşümünü ve periyodik çözümlerin kararlılığını ele alır.

Mathlib'de, bir monoidin bir filtreli her etkisi için $\omega$-limit kümeleri vardır: `omegaLimit`, yanında `isClosed_omegaLimit`, akışlar için `Flow.isInvariant_omegaLimit` ve `nonempty_omegaLimit_of_isCompact_absorbing` [@mathlib2026]. Bir dönüşümün periyodik noktaları `Function.IsPeriodicPt` ile verilir. Mathlib'de ne Jordan eğri teoremi ne de transversallar vardır, dolayısıyla Poincaré-Bendixson teoremi de yoktur. @exr:pbt-lean alıştırması `mem_omegaLimit_iff_frequently` ve `hasDerivAt_const` ifadelerini kullanır.
