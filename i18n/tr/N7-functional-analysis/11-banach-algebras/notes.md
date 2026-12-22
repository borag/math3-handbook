---
title: "Notlar"
source: content/N7-functional-analysis/11-banach-algebras/notes.md
source_hash: "2df30f1f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Wiener, Kısım 11.1'in lemmasını Tauber türü teoremler üzerine incelemesinde, yerel terslerle ve birimin bir ayrışımıyla ispatladı [@wiener1932]. Aynı inceleme onun $L^1(\mathbb{R})$ için Tauber türü teoremini ispatladı ve asal sayı teoremini bundan çıkardı. Stone, sürekli fonksiyonların yoğun cebirleri üzerine teoremi 1937'de ispatlamıştı [@stone1937]. Bölüm 7, de Branges'ın uç noktalarla verdiği ispatı kullandı [@debranges1959].

Gelfand'ın 1941 tarihli makalesi normlu halkaların teorisini kurdu [@gelfand1941]. Her spektrumun boş olmadığını, spektral yarıçapın formülünü ve değişmeli bir halkanın kendi maksimal idealleri üzerindeki fonksiyonlarla temsilini ispatladı. Gelfand aynı yıl bu teoriyi Wiener lemmasının kısa ispatı için kullandı. @exr:gelf-gelfand1941 alıştırması, makalenin radikali incelemesini izler. Gelfand ve Naimark 1943'te değişmeli bir C\*-cebirinin bir $C(K)$ olduğunu ispatladı ve C\*-cebirlerini, ek koşullar altında, $B(H)$ içine gömdü [@gelfandnaimark1943]. @exr:gelf-gelfandnaimark1943 alıştırması onların gömmesini izler. Rickart sonradan Gelfand formülünü karmaşık fonksiyonlar teorisi olmadan ispatladı [@rickart1958].

## Buradan nereye

N12, spektral teoremi önce sınırlı, sonra sınırsız öz-eşlenik operatörler için ispatlar. Sınırlı bir operatör için Kısım 11.6'nın fonksiyonel hesabını sınırlı Borel fonksiyonlarına genişletir. N8, $L^1(\mathbb{R})$ üzerinde Fourier dönüşümünü inceler ve Kısım 11.7'nin başlattığı, yerel kompakt değişmeli grupların Pontryagin dualitesini kurar.

## Başka kitaplar

Mathlib'de bir Banach cebirinin tersinir elemanları, `NormedRing.inverse_one_sub` serisiyle birlikte, `Units.isOpen` açık kümesi olarak vardır [@mathlib2026]. Spektrum `spectrum`'dur; `spectrum.nonempty`, `spectrum.isCompact` ve Gelfand formülü olan `spectrum.pow_nnNorm_pow_one_div_tendsto_nhds_spectralRadius` da vardır. Gelfand-Mazur teoremi `NormedRing.algEquivComplexOfComplete`'tir. Karakter uzayı, bir `CompactSpace` örneğiyle birlikte `WeakDual.characterSpace`, dönüşüm ise `WeakDual.gelfandTransform`'dur. C\*-cebirleri `CStarRing`'dir; `CStarRing.norm_star_mul_self` de vardır. Değişmeli bir C\*-cebiri için `gelfandTransform_isometry` ve `gelfandTransform_bijective`, @thm:gelf-naimark teoremini verir ve `gelfandStarTransform` izomorfizmadır. `IsSelfAdjoint.mem_spectrum_eq_re` ve `IsStarNormal.spectralRadius_eq_nnNorm`, @prop:gelf-self-adjoint-real önermesidir. Sürekli fonksiyonel hesap `cfc`'dir; `cfc_map_spectrum` spektral dönüşüm teoremidir. Mathlib'de Wiener lemmasının (@thm:gelf-wiener) hiçbir biçimi yoktur.
