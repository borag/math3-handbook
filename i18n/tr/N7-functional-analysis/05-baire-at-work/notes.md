---
title: "Notlar"
source: content/N7-functional-analysis/05-baire-at-work/notes.md
source_hash: "06c79fdc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Baire teoremini 1899 tarihli tezinde, sürekli fonksiyonların limitlerinin sınıflandırılması için ispatladı [@baire1899]. Banach ve Steinhaus düzgün sınırlılık ilkesini 1927'de ispatladı [@banachsteinhaus1927]. Başlıkları, @exr:omap-condensation-1927 alıştırmasının sonucu olan tekilliklerin yoğunlaşmasıydı ve ana örnekleri Fourier serilerinin ıraksamasıydı. Hellinger ve Toeplitz, Kısım 5.5'teki teoremi, Banach'ın Baire teoremini fonksiyonel analizde kullanmasından çok önce, 1910'da sonsuz matrisler için bulmuştu [@hellingertoeplitz1910].

Banach sınırlı ters teoremini 1929'da, doğrusal fonksiyoneller üzerine makalesinin ikinci kısmında ispatladı [@banach1929b]. Schauder açık dönüşüm teoremini 1930'da, 2. adımdaki ardışık yaklaşımla ispatladı [@schauder1930c]. Banach'ın 1932 tarihli kitabı bu sonuçları kapalı grafik teoremiyle bir araya getirdi ve Baire teoremini ortak araç yaptı [@banach1932].

Pólya, @prop:omap-quadrature önermesindeki ölçütü 1933'te ispatladı ve Newton-Cotes kurallarının bazı sürekli fonksiyonlar için başarısız olduğunu gösterdi [@polya1933]. Phillips 1940'ta $c_0$'ın $\ell^\infty$ içinde tümlenmiş olmadığını ispatladı [@phillips1940].

## Buradan nereye

Kısım 7.2, zayıf yakınsak dizilerin sınırlı olduğunu göstermek için @prop:omap-weakly-bounded önermesini kullanır. Kısım 8.3, bir operatörün spektrumunu üç parçaya ayırır ve sınırlı ters teoremi, üç parçanın onu örttüğünü gösterir. Kısım 12.3, açık dönüşüm teoremini ve düzgün sınırlılık ilkesini, Baire'in aynı kullanımıyla, Fréchet uzayları için ifade eder.

N12, türev ve Kısım 5.5'teki konum operatörü gibi, tanım kümesi yoğun olan kapalı operatörleri inceler ve onlar için spektral teoremi ispatlar. G1, Bölüm 11'deki Baire teoreminin ispatı her tam metrik uzayda geçerlidir ve N3, Bölüm 9 onu gerçek fonksiyonlara uygular. Sayısal analiz cildi C1, Gauss kurallarını inceler ve ağırlıklarının pozitif olduğunu ispatlar.

## Başka kitaplar

[@brezis2011, Bölüm 2] düzgün sınırlılık ilkesini, açık dönüşüm ve kapalı grafik teoremlerini ispatlar ve tümlenmiş alt uzayları ve sınırsız operatörleri ele alır. [@folland1999, Kısım 5.3] Baire kategorisinin üç teoremini Banach uzayları için ispatlar. [@albiackalton2016, Bölüm 2] $c_0$'ın $\ell^\infty$ içinde tümlenmiş olmadığını ve her ayrılabilir Banach uzayının $\ell^1$'in bir bölüm uzayı olduğunu ispatlar.

Mathlib'de Banach-Steinhaus teoremi `banach_steinhaus`, normlar üzerindeki sınırla birlikte `banach_steinhaus_iSup_nnNorm`, açık dönüşüm teoremi ise `ContinuousLinearMap.isOpenMap`'tir [@mathlib2026]. Sınırlı ters teoremi `ContinuousLinearEquiv.ofBijective`, kapalı grafik teoremi `LinearMap.continuous_of_isClosed_graph`'tır. Tanım kümesi olan kapalı operatörler `LinearPMap.IsClosed`, Hellinger-Toeplitz teoremi `LinearMap.IsSymmetric.continuous`, tümlenmiş bir alt uzay ise `Submodule.ClosedComplemented`'dır. `ContinuousLinearMap.closed_complemented_range_of_isCompl_of_ker_eq_bot` lemması sınırlı ters teoremini kullanır. Birebir bir operatörün görüntü kümesinin, kapalı bir cebirsel tümleyeni varsa kapalı olduğunu gösterir.
