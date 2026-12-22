---
title: Geriye bakış
source: content/G1-topology/12-function-spaces/06-fsp-looking-back.md
source_hash: "7b865003"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu cilt bir küme ve açık kümelerden oluşan bir ailenin tanımıyla başladı ve noktaları dönüşümler olan uzaylarla sona eriyor. @fig:fsp-volume-map içindeki resim cildin dört kesimini ve onları kullanan ciltleri gösteriyor.

Kesim I dili kurdu: açık kümeler, tabanlar, sürekli dönüşümler ve homeomorfizmalar ile yeni uzaylar yapmanın üç yolu, yani alt uzaylar, çarpımlar ve bölüm uzayları. Kesim II homeomorfizmaların koruduğu özellikleri inceledi: bağlantılılık, kompaktlık, sayılabilirlik ve ayırma. Urysohn lemması ve Tietze teoremi, bir normal uzayın çok sayıda sürekli fonksiyonu olduğunu gösterdi. Kesim III dizilerin yerine her uzayda işleyen ağları ve filtreleri koydu ve Tychonoff teoremini ispatlamak için ultrafiltreleri kullandı. Kesim IV metriklere döndü. Hangi uzayların bir metriği olduğunu, hangilerinin tam bir metriği olduğunu ve bir dönüşümler kümesine nasıl topoloji verileceğini sordu.

Bir kesimin teoremleri sonraki kesimin teoremlerini ispatlar. Tychonoff teoremi Bölüm 9'da Stone-Čech kompaktlaştırmasını verdi, bu bölümde ise Ascoli teoreminin kompakt kümelerini verdi. Bölüm 5'teki tüp lemması üstel yasayı verdi, yerel kompaktlık ise hem Bölüm 11'deki Baire teoremini hem de değerlendirme dönüşümünün sürekliliğini verdi.

::: figure fig:fsp-volume-map {fig=g1-fsp-volume-map width=0.95}
Cildin haritası. G1'in dört kesimi sırasıyla, her birinin bölümleriyle ve onları kullanan ciltlere giden oklarla gösteriliyor. Manifoldlar (G4) ve cebirsel topoloji (G5) Kesim I ve II'yi ve bu bölümdeki homotopileri kullanır. Ölçü (N6), fonksiyonel analiz (N7) ve dinamik sistemler (N10) Kesim II ve IV'ü kullanır. Kategori teorisi (F6) ve zorlama (F9) Kesim I ve III'ü kullanır.
:::

Sonraki ciltler bu uzayları daha ileri götürür. G4, yerel olarak $\mathbb{R}^n$ gibi görünen uzayları, yani manifoldları inceler. Bölüm 6'daki Hausdorff ve ikinci sayılabilirlik koşulları onların tanımının parçasıdır, Bölüm 7 ve 10'daki birimin ayrışımları ise yerel yapıları birbirine yapıştırır. G5 uzayları cebire dönüştürür: ilmeklerin homotopi sınıfları temel grubu oluşturur ve örtü uzayları Bölüm 3'teki yörünge uzaylarını kullanır. N6 topolojik uzayların Borel kümeleri üzerinde ölçüler kurar, N7 ise $C(K)$ uzayını ve onun kompakt kümelerini Banach uzaylarının temel örnekleri yapar; ana teoremlerinin arkasında Baire teoremi vardır. F6 üstel yasayı, yani $C(X \times Y, Z) = C(X, C(Y, Z))$ eşitliğini, bir eşleniklik olarak okur. F9 ise, dili yoğun kümelerin ve filtrelerin dili olan zorlama yöntemiyle küme teorisinin modellerini kurar.

::: check chk:fsp-looking-back
1. Bu bölümde Tychonoff teoremini kullanan bir teoremin adını ve tüp lemmasını kullanan bir teoremin adını söyleyin.
2. Bu bölümün kullandığı yerel kompakt Hausdorff uzayları bilgilerini cildin hangi bölümleri verdi?
:::
