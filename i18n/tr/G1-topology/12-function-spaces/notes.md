---
title: Notlar
source: content/G1-topology/12-function-spaces/notes.md
source_hash: "c7a72ac7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Giulio Ascoli 1884'te, Cesare Arzelà ise 1895'te bir aralık üzerindeki eğri ailelerini inceledi ve daha sonra eş süreklilik adını alan koşulu buldu [@ascoli1884; @arzela1895]. Onların teoremi dizilerle ilgili bir ifadeydi. Bu bölümdeki topolojiler daha sonra geldi. René Baire'in 1899 tarihli tezi sürekli fonksiyonların noktasal limitlerini inceledi [@baire1899]. Bu, noktasal yakınsaklığın dizilerden fazlasını gerektirdiğine dair ilk ipucuydu.

Ralph Fox, kompakt-açık topolojiyi 1945 tarihli kısa bir makalede tanıttı [@fox1945]. Bir dönüşümler uzayı üzerinde, @prop:fsp-homotopy-paths önermesindeki gibi homotopilerin yollarla aynı şey olduğu bir topoloji aradı. Kompakt-açık topoloji yerel kompakt bir tanım kümesi için işe yarar ve Witold Hurewicz ona başka tanım kümelerini sormuştu. Fox, ayrılabilir bir metrik tanım kümesi için, tanım kümesi yerel kompakt olmadıkça hiçbir topolojinin işe yaramadığını gösterdi. Richard Arens aynı topolojiyi 1946'da $k$-topolojisi adıyla inceledi [@arens1946]. Yerel kompakt bir uzay için bunun, değerlendirmenin sürekli olduğu en kaba topoloji olduğunu ispatladı (@exr:fsp-arens-paper). “Curry” sözcüğü, kombinatör mantığında her seferinde tek değişkenli dönüşümler kullanan mantıkçı Haskell Curry'den gelir.

## Buradan nereye

G5, temel grubu ilmeklerin homotopi sınıflarından kurar ve @prop:fsp-homotopy-paths, ilmeklerin bir homotopisini ilmekler uzayında bir yol olarak okumasını sağlar. Üstel yasa, yerel kompakt olmayan bazı uzaylar için geçersizdir. Bu yüzden cebirsel topoloji çoğu zaman kompakt üretilmiş uzaylarla çalışır. Bu uzaylarda değiştirilmiş bir çarpım ve değiştirilmiş bir kompakt-açık topoloji, yasanın bütün uzaylar için geçerli olmasını sağlar. N7, sup normlu $C(K)$ uzayını Banach uzayının ilk örneği olarak kullanır. Ascoli teoremi onun kompakt kümelerini ve integral denklemlerinin kompakt operatörlerini verir. F6, $C(X \times Y, Z) \cong C(X, C(Y, Z))$ üstel yasasını bir eşleniklik olarak okur. Bu yasanın bütün nesneler için geçerli olduğu bir kategori kartezyen kapalıdır.

## Başka kitaplar

Munkres, noktasal ve kompakt yakınsamayı, kompakt-açık topolojiyi ve Ascoli teoremini Bölüm 7'de, Kısım 45 ile 47'de ele alır [@munkres2000]. Engelking, noktasal yakınsama topolojisini Kısım 2.6'da, kompakt-açık topolojiyi Kısım 3.4'te, üstel yasa ve Ascoli teoremiyle birlikte ele alır [@engelking1989]. Mathlib'de `C(X, Y)` tipi `ContinuousMap.compactOpen` kompakt-açık topolojisine sahiptir. Metrik bir hedef için kompakt yakınsama topolojisi `ContinuousMap.compactConvergenceUniformSpace` ile verilir [@mathlib2026]. Değerlendirme `continuous_eval` ile, üstel yasanın iki yarısı `ContinuousMap.curry` ve `ContinuousMap.uncurry` ile verilir. $X$ ve $Y$ ikisi de yerel kompakt olduğunda yasanın homeomorfizması `Homeomorph.curry`'dir. Homotopiler `ContinuousMap.Homotopy` ile verilir ve Kısım 5'teki teorem `ArzelaAscoli.isCompact_closure_of_isClosedEmbedding` ve `BoundedContinuousFunction.arzela_ascoli` olarak görünür.
