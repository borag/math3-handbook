---
title: Vektör demetleri
source: content/G4-manifolds/06-vector-bundles/index.md
source_hash: "740c9ff8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gerçek doğrunun bir kopyasını bir çemberin her noktasında dik olarak durdurun. Doğrular bir silindiri doldurur, bu @fig:vbd-opening içindeki (a) panelidir. Şimdi çemberin üzerinde ilerledikçe doğruları yavaşça döndürün, öyle ki bir tur sonunda her doğru ters dönmüş olsun. Doğrular bir Möbius şeridini doldurur, bu (b) panelidir. Her noktanın yakınında iki resim birbirine benzer: çemberin kısa bir yayı ve her noktanın üstünde bir doğru, yani bir şerit. Fark globaldir. Silindirde $1$ yüksekliğindeki doğru, çembere değmeden çemberin çevresinde bir kez döner. Şeritte ise çemberin çevresinde bir kez dönen ve her doğruyu bir kez kesen her eğri, (b) panelindeki eğrinin yaptığı gibi çemberi kesmek zorundadır.

::: figure fig:vbd-opening {fig=g4-vbd-opening width=1.0}
(a) Çemberin üzerinde bir doğrular ailesi olarak $S^1 \times \mathbb{R}$ silindiri ve $1$ yüksekliğindeki, hiç sıfırı olmayan kesit. (b) Çemberin çevresinde ilerledikçe doğrunun bir kez ters döndüğü Möbius şeridi ve sıfır kesitini, yani ortadaki çemberi kesen bir kesit.
:::

Bir $M$ manifoldu üzerinde bir vektör demeti böyle bir ailedir. Her $p$ noktası için bir $E_p$ vektör uzayı vardır. Bunlar, küçük açık $U$ kümeleri üzerinde $U \times \mathbb{R}^k$ çarpımına benzeyen tek bir $E$ manifoldu olarak bir araya getirilir. Bölüm 2'deki teğet demet ilk örnektir ve $E_p = T_pM$ olur. Kotanjant demet bir başka örnektir, $\mathbb{R}^3$ içindeki bir yüzeyin normal doğrularının ailesi de öyle. $\mathbb{R}P^n$ üzerinde, bir doğru üzerindeki lifi doğrunun kendisi olan bir demet vardır.

İki yerel çarpım, geçiş fonksiyonları denen tersinir matrislerle yapıştırılır. Bu matrisler üçlü kesişimlerde koçevrim koşulu denen bir kurala uyar. Tersine, bu kurala uyan her matris ailesi bir demet yapıştırır. Bir demet, global olarak $M \times \mathbb{R}^k$ çarpımı ise aşikâr demettir. Bu, ancak ve ancak her noktada taban oluşturan $k$ kesit varsa olur. $S^1$, $T^2$ ve $S^3$ üzerindeki teğet demetler aşikârdır, $S^2$ üzerindeki teğet demet ise değildir. Bu bölümdeki ispat, $TS^2$'nin ekvator boyunca geçiş fonksiyonundan bir sayı okur: bir kez dönerken matris iki kez döner.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- yerel aşikârlaştırmalarla pürüzsüz bir vektör demetini tanımlamak ve $TM$, $T^*M$, Möbius şeridi ve totolojik demetleri örnek olarak tanımak;
- geçiş fonksiyonlarını hesaplamak, koçevrim koşulunu kontrol etmek ve bir koçevrimden demet kurmak;
- bir demetin global bir çatıyla aşikâr olup olmadığına karar vermek ve $TS^1$, $TT^2$ ve $TS^3$'ün aşikâr olduğunu ispatlamak;
- altdemetleri, Whitney toplamlarını, dualleri, tensör çarpımlarını, Hom demetlerini ve geri çekmeleri oluşturmak ve geçiş fonksiyonlarını hesaplamak;
- $\mathbb{R}^n$ içindeki bir altmanifoldun normal demetini betimlemek ve kompakt altmanifoldlar için tüp komşuluk teoremini ispatlamak;
- $S^2$ üzerinde yapıştırmayla demetler kurmak ve yapıştırma dönüşümünün dolanım sayısıyla $TS^2$'nin aşikâr olmadığını ispatlamak;
- çember üzerindeki doğru demetlerini sınıflandırmak;
- bir programla koçevrim koşulunu kontrol etmek ve bir yapıştırma derecesini hesaplamak.

## Ön koşullar

Bölüm 1'den pürüzsüz manifoldları ve harita lemmasını (@def:smf-smooth-manifold, @thm:smf-chart-lemma), $S^2$'nin stereografik haritalarını (@prop:smf-stereographic-transition), projektif uzayları ve Grassmann manifoldlarını (@def:smf-real-projective-space, @def:smf-grassmannian) bilmeniz gerekir. Bölüm 2'den pürüzsüz dönüşümleri ve difeomorfizmaları (@def:tgt-smooth-map, @def:tgt-diffeomorphism), bileşenlerin değişimini @eq:tgt-change-components, teğet ve kotanjant demetleri (@def:tgt-tangent-bundle, @def:tgt-cotangent-bundle) ve ters fonksiyon teoremini (@thm:tgt-inverse-function) bilmeniz gerekir. Bölüm 3'ten gömülü altmanifoldları ve teğet uzaylarını (@def:sie-embedded-submanifold, @prop:sie-tangent-subspace) ve regüler seviye kümelerini (@thm:sie-regular-level-set) bilmeniz gerekir. Bölüm 4'ten birimin ayrışımlarını (@thm:pou-partition-exists), Bölüm 5'ten vektör alanlarını (@def:vff-vector-field) ve bir altmanifolda teğet olan $\mathbb{R}^N$ alanlarını (@prop:vff-restriction) bilmeniz gerekir. A2'den [[dual-space|dual uzayları]] ve [[tensor-product|tensör çarpımlarını]], G1'den bölüm uzayı olarak Möbius şeridini (@fig:spq-mobius) ve N2'den kapalı bir eğrinin bir noktaya göre [[winding-number|dolanım sayısını]] bilmeniz gerekir.
