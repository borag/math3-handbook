---
title: Notlar
source: content/A6-modules/02-exact-sequences/notes.md
source_hash: "e136072e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Tam diziler topolojiden doğdu. Hurewicz, 1940'ların başında her görüntünün bir sonraki çekirdek olduğu homoloji ve homotopi grupları dizilerini kullandı. Kelley ve Pitcher bu dizilere 1947'de *tam* adını verdi. Eilenberg ve Steenrod, 1952 tarihli kitaplarında bir çiftin uzun tam dizisini homolojinin aksiyomlarından biri yaptı. Beş lemması ve diyagram kovalama, cebirsel topolojinin gündelik araçları oldu. Cartan ve Eilenberg sonra her halka üzerindeki modüller için homolojik cebiri kurdu [@cartaneilenberg1956]. Kitapları bağlantı homomorfizmasını, @thm:exsq-long-exact ile verilen uzun tam diziyi ve A10'un geliştirdiği türetilmiş funktörler teorisini verir.

Genişlemeler daha eskidir. Baer 1934'te grupların genişlemelerini inceledi ve değişmeli grupların iki genişlemesinin, bugün kendi adını taşıyan toplamını tanımladı [@baer1934]. Mac Lane'in *Homology* kitabı [@maclane1963], modül genişlemelerinin sınıflarının grubunu verir ve bunun birinci Ext grubu olduğunu ispatlar. Kitap, bu bölümün lemmalarını her değişmeli kategoride işleyen bir biçimde de ifade eder. Bunların arasında @exr:exsq-three-by-three ile verilen $3 \times 3$ lemması vardır.

## Buradan nereye

Bölüm 3, projektif modülleri betimlemek için parçalanma lemmasını kullanır. Bölüm 5 ile Bölüm 6, hangi tam dizilerin bir tensör çarpımından sonra ya da $\operatorname{Hom}$ işleminden sonra tam kaldığını sorar. Bölüm 9, bir modülün uzunluğunu tanımlamak için kısa tam dizileri kullanır. Uzunluk bu dizilerde toplanır, mertebe ise @lem:exsq-alternating-product içinde bu dizilerde çarpılır. A10, @prop:exsq-zp-extensions içindeki sınıfları $\operatorname{Ext}^1$ grubuna dönüştürür. G5 ise @alg:exsq-homology ile uzayların homolojisini hesaplar.

Mathlib'de [@mathlib2026], `Function.Exact f g`, `f` fonksiyonunun görüntü kümesinin `g` fonksiyonunun çekirdeği olduğunu söyler. `LinearMap.exact_iff` bunu doğrusal dönüşümler için `LinearMap.ker g = LinearMap.range f` biçimine çevirir. `LinearMap.exact_subtype_mkQ`, $0 \to N \to M \to M/N \to 0$ tam dizisidir. Yılan lemması, her değişmeli kategoride ifade edilmiş olarak `CategoryTheory.ShortComplex.SnakeInput` adını taşır ve bağlantı dönüşümü `SnakeInput.δ` ile verilir. Beş lemması `CategoryTheory.Abelian.isIso_of_epi_of_isIso_of_isIso_of_mono` adını taşır ve dört lemmasının ilk yarısı `CategoryTheory.Abelian.mono_of_epi_of_mono_of_mono` adını taşır. Mathlib'de @def:exsq-index anlamında bir dönüşümün indeksi yoktur.

## Başka kitaplar

[@maclane1963, Bölüm I ile III arası], tam dizileri, genişlemeleri ve Baer toplamını tam ispatlarla ele alır. [@cartaneilenberg1956, Bölüm III ile V arası], her halka üzerindeki modüller için bağlantı homomorfizmasını ve uzun tam diziyi verir.
