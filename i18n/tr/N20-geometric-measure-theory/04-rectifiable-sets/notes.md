---
title: Notlar
source: content/N20-geometric-measure-theory/04-rectifiable-sets/notes.md
source_hash: "5946942d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Besicovitch, düzlemdeki sonlu uzunluklu kümeleri 1928, 1938 ve 1939 tarihli üç makalede inceledi [@besicovitch1928a; @besicovitch1938; @besicovitch1939]. Farklı davranan iki parçaya ayrılış, teğetler ve izdüşümler bu makalelerde yer alır. Federer teoriyi 1947'de bütün boyutlara taşıdı [@federer1947] ve izdüşüm teoremi her iki adı da taşır.

Gołąb, limitlerin uzunluğu hakkındaki teoremini 1929'da yayımladı [@golab1929]. Eilenberg ve Harrold sonlu uzunluklu kontinuumları 1943'te inceledi [@eilenbergharrold1943]. @sec:rcfb-continua kısmındaki ispat, bu bölümün teğet doğrularını ve yoğunluklarını kullanır.

Peter Jones 1990'da bütün ölçeklerdeki düzlüğü en kısa bir eğrinin uzunluğuyla ilişkilendirdi [@jones1990], Okikiolu da 1992'de $\mathbb{R}^n$ durumunu ele aldı [@okikiolu1992]. David ve Semmes nicel teoriyi kurdu [@davidsemmes1993]. @thm:rcfb-azzam-tolsa ile verilen ölçüt 2015'te ortaya çıktı [@tolsa2015; @azzamtolsa2015].

Dört köşeli bir kümenin hemen hemen bütün izdüşümlerinin sıfır ölçülü küme olduğunun kısa ispatı, Peres, Simon ve Solomyak'ın çalışmasının ruhunu taşır [@peressimonsolomyak2003]. $|p_\theta(F_k)|$ değerinin ortalamasının $0$'a ne kadar hızlı yakınsadığı, bizim yanıtladığımızdan daha zor bir sorudur.

## Buradan nereye

Bölüm 5, yoğunluğun bir küme hakkında ne söylediğini sorar. Sonraki bölümler doğrultulabilir kümeleri akımların, varifoldların ve sonlu çevreli kümelerin sınırlarının taşıyıcıları olarak kullanır. @sec:rcfb-area kısmındaki koalan formülü orada dilimleri verir.

## Başka kitaplar

[@mattila1995, Bölüm 15-18] doğrultulabilir kümeleri, yaklaşık teğet düzlemleri, yoğunlukları ve izdüşümleri ele alır. [@simon1983a] ders notları, varifoldlar için yaklaşık teğet düzlemleri kullanır. [@delellis2008], yoğunluklar ve doğrultulabilir ölçüler üzerine bir derstir. [@ambrosiofuscopallara2000], sınırlı değişimli fonksiyonlar için doğrultulabilir kümeleri kullanır. [@federer1969] en eksiksiz başvuru kaynağıdır.

Mathlib kütüphanesinde [@mathlib2026] Hausdorff ölçüsü ve `LipschitzWith.dimH_image_le` adıyla bir Lipschitz görüntüsünün boyutu vardır. Orada doğrultulabilir kümeleri ya da yaklaşık teğet düzlemleri bulamadık.
