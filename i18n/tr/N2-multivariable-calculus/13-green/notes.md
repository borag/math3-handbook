---
title: Notlar
source: content/N2-multivariable-calculus/13-green/notes.md
source_hash: "5466531d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bu bölümün teoremi George Green'in adını taşır ama 1828 tarihli denemesi onu içermez [@green1828]. Green, $u$ ve $v$ iki fonksiyonu ile bunların Laplace operatörleri için uzayda bir özdeşlik ispatladı. Bu özdeşlik @exr:green-identities ile verilen alıştırmanın uzaydaki biçimidir. Green onu elektrik ve manyetik potansiyelleri incelemek için kullandı. Deneme Nottingham'da özel olarak basıldı ve William Thomson onu 1845'te bulana kadar neredeyse hiç bilinmedi. Düzlem teoremi ilk olarak Cauchy'nin 1846 tarihli kısa bir notunda, ispatsız olarak ortaya çıkar. Cauchy onu, karmaşık fonksiyonların kapalı eğriler boyunca integralleri hakkındaki teoremi için bir araç olarak kullandı [@cauchy1846]. Riemann teoremi 1851 tarihli doktora tezinde, bu bölümün yöntemiyle ispatladı: analizin temel teoremini kullanarak bir eksene paralel doğrular boyunca integral aldı [@riemann1851]. Katz bu tarihi ve Bölüm 15'teki Gauss ve Stokes teoremlerinin tarihini anlatır [@katz1979].

Jordan eğri teoremini 1887 tarihli analiz dersinde ifade etti ve ispatladı [@jordan1887]. Uzun süre ispatında boşluklar olduğu düşünüldü ve Veblen'in 1905 tarihli ispatı ilk tam ispat sayıldı [@veblen1905]. 2005'te Hales, tam bir ispatı HOL Light ispat asistanında bilgisayarla denetledi [@hales2007]. Pick, @exr:green-pick ile verilen alıştırmadaki formülü 1899'da buldu [@pick1899].

## Buradan nereye

Bölüm 14 yüzeyleri ve yüzeyler üzerindeki integralleri tanımlar. Bölüm 15, Green teoreminin uzaydaki iki biçimini ispatlar: dolaşım biçimi Stokes teoremine, akı biçimi Gauss teoremine dönüşür. Bölüm 16 bunların hepsini diferansiyel formlar için tek bir ifade olarak yazar: $\int_{\partial M} \omega = \int_M d\omega$. Karmaşık analizde Green teoremi Cauchy teoremini verir: holomorf bir fonksiyonun kapalı bir eğri boyunca integrali 0'dır. @exr:green-identities ile verilen alıştırmadaki Green özdeşlikleri, Laplace denklemi teorisinin başlangıcıdır.

## Başka kitaplar

[@spivak1965, Bölüm 4], küp zincirleri için Stokes teoremini ispatlar. Bu teorem, bir dikdörtgen için ve dikdörtgenlerin görüntüsü olan bölgeler için Green teoremini içerir. [@hubbard2015, Bölüm 6], manifoldların sınırı olan parçaları için genel bir Stokes teoremi ispatlar ve bu, @thm:green-general içindeki bölgeleri de kapsar. Mathlib'de düzlemde bir dikdörtgen üzerinde diverjans teoremi `MeasureTheory.integral2_divergence_prod_of_hasFDerivAt` ile verilir [@mathlib2026]. Bu, @thm:green-rectangle içindeki eşitliğin akı biçimidir. Mathlib'de henüz Jordan eğri teoremi yoktur.
