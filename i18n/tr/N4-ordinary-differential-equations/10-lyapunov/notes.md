---
title: Notlar
source: content/N4-ordinary-differential-equations/10-lyapunov/notes.md
source_hash: "bb89d030"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Aleksandr Lyapunov, hareketin kararlılığının genel problemi üzerine doktora tezini 1892'de Rusça olarak savundu. Tezin Fransızca bir sürümü 1907'de yayımlandı. Fransızca sürümün A. T. Fuller tarafından yapılan İngilizce çevirisi 1992'de çıktı [@lyapunov1992]. Lyapunov, bir mekanik sistemin verilen bir hareketini ve ona yakın başlayan bozulmuş hareketleri, verilen hareketten sapmalar olan $x_1, \dots, x_n$ cinsinden inceler. İki yöntem verir. Birincisi çözümleri serilere açar ve Bölüm 9'daki doğrusallaştırmaya yakındır. İkincisi bu bölümün konusudur: sapmaların bir $V$ fonksiyonunu ve onun denklemler boyunca türevinin işaretini kullanır. Denklemleri çözmeden kararlılığı ispatlar. Lyapunov bu tür fonksiyonlarla kararlılık, asimptotik kararlılık ve kararsızlık üzerine teoremler ispatlar. Karakteristik köklerinin gerçek kısımları negatif olan bir doğrusal sistemin bu türden bir kuadratik fonksiyonu olduğunu da gösterir. @exr:lyap-lyapunov-paper alıştırmasında bu sonuçlar okunur.

İkinci yöntemin arkasındaki fikir daha eskidir. Sürtünmesiz bir mekanik sistemin potansiyel enerjisinin minimumu, enerji korunduğu için kararlı bir denge noktasıdır. Bu, enerjinin $H$ olduğu @prop:lyap-hamiltonian durumudur. Lyapunov enerjinin yerine, işaretleri uygun olan herhangi bir fonksiyonu koydu.

Kısım 10.7'deki teorem Nikolai Chetaev'in adını taşır. Chetaev, Lyapunov'un bütün denge noktasının yakınındaki koşulunu bir $G$ bölgesi üzerindeki bir koşulla değiştirdi. @cor:lyap-lasalle-asymptotic çoğu zaman Evgenii Barbashin ve Nikolai Krasovskii'nin adıyla anılır. Krasovskii ayrıca @exr:lyap-krasovskii içindeki $\lVert \mathbf{f} \rVert^2$ fonksiyonunu buldu.

Joseph LaSalle değişmezlik ilkesini 1960'ta yayımladı [@lasalle1960]. $V$'nin artmadığı sınırlı bir çözümün, $\dot V$'nin sıfır olduğu kümedeki en büyük değişmez kümeye yakınsadığını ispatladı ve bunu çekim bölgelerini tahmin etmek için kullandı. İlke, sönümlü sarkaçta olduğu gibi sürtünmenin yalnızca bazı değişkenlere etki ettiği mekanik ve mühendislik problemlerinin çoğunda kesin Lyapunov fonksiyonu gereksinimini ortadan kaldırdı. @exr:lyap-lasalle-paper alıştırmasında onun makalesi okunur.

## Buradan nereye

Bölüm 11 düzlemdeki sistemlerin faz portrelerini çizer ve yörüngelerin nereye gittiğini bulmak için bu bölümdeki fonksiyonları kullanır. Bölüm 12 düzlemde @lem:lyap-limit-set içindeki limit noktalarını inceler ve Poincaré-Bendixson teoremini ispatlar: limit kümesinde denge noktası bulunmayan sınırlı bir yörünge periyodik bir yörüngeye yakınsar. @ex:lyap-lasalle-circle içindeki çember ve @exr:lyap-compute içindeki havza kenarı bu tür yörüngelerdir.

N10 dinamik sistemleri genel olarak ele alır. @sec:lzn-hartman-grobman kısmında ifade edilen Hartman-Grobman teoremini tam olarak ispatlar. Kararlı manifoldları, @ex:lyap-gradient-two-wells içindeki $x_2$ ekseni gibi havzaların kenarlarını anlatır. C24, bir denge noktasını kararlı yapan geri besleme tasarlamak için Lyapunov fonksiyonlarını ve LaSalle ilkesini kullanır. Doğrusal kuadratik düzenleyicisi, Lyapunov denkleminin bir akrabası olan Riccati denklemini çözer. P4, bu bölümün ruhuna uygun olarak, bir Markov zinciri boyunca ortalamada azalan fonksiyonları kullanarak zincirin sonlu bir kümeye döndüğünü ispatlar.

## Başka kitaplar

[@hirsch2013, Bölüm 9], denge noktalarının kararlılığını Lyapunov fonksiyonları, gradyan sistemleri ve düzlemdeki Hamilton sistemleriyle ele alır. Çok sayıda resim ve sönümlü sarkaç içerir. [@teschl2012, Bölüm 6], bir akışın sabit noktalarının kararlılığını, Lyapunov yöntemini ve $\mathbb{R}^n$ içindeki sistemler için yörüngelerin limit kümelerini ele alır.

Mathlib'de denge noktalarının kararlılığı teorisi ve Lyapunov fonksiyonları yoktur. Pozitif tanımlı matrisler, yani `Matrix.PosDef`, vardır ve bu, @thm:lyap-equation için gereken ortamdır. @exr:lyap-lean çözümü `HasDerivAt.pow`, `HasDerivAt.add` ve `antitone_of_hasDerivAt_nonpos` kullanır [@mathlib2026].
