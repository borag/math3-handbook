---
title: Notlar
source: content/N3-real-analysis/10-arzela-ascoli/notes.md
source_hash: "599ade95"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Giulio Ascoli, Lincei Akademisi'nin 1883-84 tarihli bir tebliğinde eğri ailelerinin limitlerini inceledi. Bir ailenin eşit sürekliliğini, yani bizim düzgün eş sürekliliğimizi tanımladı ve bu özelliği taşıyan sınırlı bir ailenin düzgün yakınsayan bir dizi içerdiğini ispatladı [@ascoli1884]. Bu, @thm:asc-arzela-ascoli içindeki (2)'den (1)'e geçiştir. Cesare Arzelà, 16 Aralık 1894'te Bologna Akademisi'nde bir makale okudu. Makale 1895'te basıldı. Arzelà koşulun gerekli de olduğunu ispatladı ve böylece teoremi bir aralıktaki fonksiyonlar için tam biçimiyle buldu [@arzela1895]. İki yazar da metrik uzay dilinin var olmadığı bir dönemde çalıştı. Eğrilerden ve çizgilerin fonksiyonlarından söz ettiler; bu sonuncusu, Volterra'nın fonksiyonların fonksiyonları için kullandığı addı.

$f$ sürekli olduğunda $y' = f(t, y)$ için varlık teoremi Giuseppe Peano'ya aittir. Peano 1890'da bunu denklem sistemleri için ispatladı ve çözümün tek olmak zorunda olmadığını belirtti [@peano1890]. Arzelà, 24 Mart 1895'te Bologna'da ikinci bir makale okudu. Bu makale @thm:asc-peano ispatını verdi: yaklaşık çözümler eş sürekli bir aile oluşturur ve düzgün yakınsayan bir alt dizi bir çözüm verir [@arzela1895b]. @exr:asc-tonelli, genellikle Leonida Tonelli'ye atfedilen sonraki bir çeşidi izler. Bu çeşidin yaklaşımları bir adım geriye bakar.

Maurice Fréchet bu sonuçları, metrik uzayları ve genel olarak kompakt kümeleri tanımlayan 1906 tarihli tezine yerleştirdi. Orada Ascoli ve Arzelà'nın ardından, düzgün yakınsaklık uzaklığıyla sürekli fonksiyonların kompakt kümelerini tanımladı [@frechet1906]. Ivar Fredholm 1903'te sürekli çekirdekli ikinci türden integral denklemlerini çözdü [@fredholm1903]. Ardından Frigyes Riesz, bu ispatların gerek duyduğu integral operatörü özelliğini ayırdı. 1918 tarihli bir makalesinde, maksimum normlu sürekli fonksiyonlar uzayının kompakt bir $K$ doğrusal dönüşümü için $x - Kx = y$ denklemlerini inceledi. Ayrıca sonsuz boyutlu bir uzayın kapalı birim yuvarının kompakt olmadığını ispatladı [@riesz1918]. Jean Dieudonné 1950'de, @sec:asc-peano kısmındaki Dikkat kutusunda olan türden bir denklemle Peano teoreminin $c_0$ içinde geçersiz olduğunu gösterdi [@dieudonne1950].

## Buradan nereye

Bölüm 14, Stone-Weierstrass teoremini ispatlar. Arzelà-Ascoli teoremiyle birlikte $C(K)$ içindeki yoğun kümeleri ve kompakt kümeleri betimler. N4, diferansiyel denklemlerin çözümlerinin varlığını ve tekliğini, Bölüm 8'deki Picard-Lindelöf teoremiyle ve bu bölümdeki Peano teoremiyle ispatlar. N5, normal aileler üzerine Montel teoremini Arzelà-Ascoli teoremiyle ispatlar ve onu Riemann dönüşüm teoremi için kullanır. N6, $L^p$ uzaylarının kompakt kümelerini aynı türden bir koşulla, eş sürekliliğin yerine ötelemelerin düzgün kontrolüyle betimler. N7, Banach ve Hilbert uzaylarında kompakt operatörleri, Fredholm alternatifini ve kompakt öz-eşlenik operatörler için spektral teoremi geliştirir. Varyasyon hesabı olan N17, @sec:asc-uses kısmındaki doğrudan yöntemden başlar.

## Başka kitaplar

[@rudin1976, Bölüm 7], eş sürekli aileleri tanımlar ve kompakt bir metrik uzayda noktasal sınırlı eş sürekli bir dizinin düzgün yakınsayan bir alt dizisi olduğunu ispatlar. [@pugh2015, Bölüm 4], teoremi fonksiyon uzayları üzerine bir bölümde, Weierstrass ve Picard teoremlerinin yanında ispatlar. [@teschl2012, Bölüm 2], Peano teoremini $\mathbb{R}^n$ içinde Euler çokgenleriyle ve Arzelà-Ascoli teoremiyle ispatlar. [@dieudonne1960], teoremi kompakt bir metrik uzaydan bir Banach uzayına giden dönüşümler için ispatlar ve @exr:asc-compact-range, kompakt bir uzaya giden dönüşümleri aynı biçimde ele alır. Mathlib'de bir noktada eş süreklilik, eş süreklilik ve düzgün eş süreklilik sırasıyla `EquicontinuousAt`, `Equicontinuous` ve `UniformEquicontinuous` adlarını taşır. `Metric.equicontinuousAt_iff` ve `Metric.uniformEquicontinuous_iff`, bunların $\varepsilon$ ve $\delta$ ile yazılmış biçimlerini verir. @thm:asc-uniform-equicontinuity, `CompactSpace.uniformEquicontinuous_of_equicontinuous` teoremidir ve @prop:asc-lipschitz-family, `LipschitzWith.uniformEquicontinuous` teoremidir. Arzelà-Ascoli teoremi `ArzelaAscoli.isCompact_of_equicontinuous` ve `BoundedContinuousFunction.arzela_ascoli` teoremleridir. Çeşitleri `arzela_ascoli₁` ve `arzela_ascoli₂` teoremleridir. Kompakt operatörler `IsCompactOperator` ile gösterilir. Mathlib'de Peano teoreminin hiçbir biçimi yoktur [@mathlib2026].
