---
title: "Bir topolojik uzay üzerinde ön demetler ve demetler"
source: content/F6-category-theory/12-sheaves/index.md
source_hash: "51acd206"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}$'nin bir açık kümesi üzerindeki sürekli bir fonksiyon, daha küçük her açık kümeye kısıtlanır. Tanım kümelerinin kesişiminde uyuşan iki sürekli fonksiyon da birleşim üzerinde tek bir sürekli fonksiyona yapışır. Sınırlı bir fonksiyon da kısıtlanır, ama sınırlı parçalar sınırlı olmayan bir fonksiyona yapışabilir.

@fig:shv-opening içindeki resim iki davranışı da gösterir.

::: figure fig:shv-opening {fig=f6-shv-opening width=0.95}
Kesişimlerde uyuşan fonksiyonlar yapışır; bir örtünün her parçasında geçerli olan bir sınır ise birleşimde geçerli olmak zorunda değildir. Solda: $(-2, 1)$ üzerinde $f(x) = x^2$ fonksiyonu ve $(-1, 2)$ üzerinde, $x < 1$ için $g(x) = x^2$ ve $x \ge 1$ için $g(x) = 2x - 1$ olan $g$ fonksiyonu. $(-1, 1)$ kesişiminde uyuşurlar, bu yüzden $(-2, 2)$ üzerinde tek bir sürekli fonksiyona yapışırlar. Sağda: $x$ fonksiyonunun $n \in \mathbb{Z}$ için $(n - 1, n + 1)$ aralıklarına kısıtlamaları; $|n| \le 2$ için çizilmiştir. Her kısıtlama $|n| + 1$ ile sınırlıdır ve bunların herhangi ikisi, ikisinin de tanımlı olduğu yerde uyuşur. Ama yapışarak verdikleri $x$ fonksiyonu $\mathbb{R}$ üzerinde sınırlı değildir.
:::

Bir $X$ uzayı üzerindeki bir ön demet, $X$'in her açık kümesine bir küme karşılık getirir ve bu kümeler arasında kısıtlama dönüşümleri verir. Demet, kesişimlerde uyuşan verilerin tek bir biçimde yapıştığı bir ön demettir. Süreklilik ve türevlenebilirlik yerel koşullardır, bu yüzden sürekli fonksiyonlar ve türevlenebilir fonksiyonlar demet oluşturur. Sınırlılık global bir koşuldur, bu yüzden sınırlı fonksiyonlar demet oluşturmaz.

Bölüm, demetleri önceki bölümlerin araçlarıyla ele alır. Bir ön demet, açık kümeler kategorisi üzerinde bir funktördür; demet koşulu bir eşitleyicidir; bir sap bir filtreli kolimittir; bir ön demetin demeti ise bir yansımadır. Her demet, $X$ üzerindeki bir uzayın, yani kendi étalé uzayının kesitlerinin demetidir. Değişmeli grup demetleri bir Abel kategorisi oluşturur ve bu kategoride bir koçekirdek, açık küme açık küme hesaplanabilir olmak zorunda değildir. Sürekli bir dönüşüm, demetleri eşlenik bir funktör çiftiyle iki yönde de taşır.

`sheaf` adlı bir Go paketi, sonlu uzaylar üzerindeki ön demetleri saklar, demet koşulunu bütün örtüler üzerinde kontrol eder, sapları ve demetleştirmeleri hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir uzay üzerindeki bir ön demeti, uzayın açık kümeler kategorisi üzerinde bir funktör olarak betimlemek ve kesitlerini ve kısıtlama dönüşümlerini vermek;
- bir örtü için demet koşulunu kontrol etmek ve onu bir eşitleyici olarak yazmak;
- fonksiyonların, sabitlerin ve kesitlerin ön demetlerinin demet olup olmadığına karar vermek;
- ayrık bir uzay, Sierpiński uzayı ve sonlu bir uzay üzerindeki demetleri betimlemek;
- sapları ve filizleri hesaplamak ve demetlerin izomorfizmalarını saplar üzerinde test etmek;
- bir ön demetin étalé uzayını kurmak ve demetler ile yerel homeomorfizmalar arasında geçiş yapmak;
- bir ön demetin demetleştirmesini, sabit demeti ve gökdelen demetlerini hesaplamak;
- demetlerin bir morfizmasının koçekirdeğinin neden demetleştirme gerektirdiğini açıklamak;
- sürekli bir dönüşüm boyunca direkt ve ters görüntüyü tanımlamak ve aralarındaki eşlenikliği kullanmak;
- sonlu uzaylar üzerinde bir programla demet koşulunu kontrol etmek ve demetleştirmeleri hesaplamak.

## Ön koşullar

Bölüm, G1'den [[topological-space|topolojik uzayları]], [[top-open-set|açık kümeleri]] ve [[top-neighbourhood|komşulukları]] (@def:tsp-topology, @def:tsp-neighbourhood) ve sonlu kümeler üzerindeki topolojileri (@alg:tsp-count) kullanır. [[continuous-map|Sürekli dönüşümleri]] kullanır (@def:tmap-continuous, @def:mcont-continuous). Bir kategori üzerindeki [[presheaf|ön demetleri]] (@def:yon-presheaf), [[equalizer|eşitleyicileri]] (@def:lim-equalizer, @prop:lim-set) ve [[filtered-colimit|filtreli kolimitleri]] (@def:lim-filtered, @prop:lim-filtered-set) kullanır. [[adjunction|Eşleniklikleri]] ve [[reflective-subcategory|yansıtıcı alt kategorileri]] (@def:adj-adjunction, @def:adj-reflective), [[abelian-category|Abel kategorilerini]] (@def:abc-abelian) ve sağ Kan genişlemelerini (@def:kan-right) kullanır.
