---
title: Ölçülebilir kardinaller ve Scott teoremi
source: content/F9-forcing/10-measurable-cardinals/index.md
source_hash: "8f28c832"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kümenin bütün alt kümelerini ölçebilir miyiz? Lebesgue ölçüsü gerçek sayı kümelerinin hepsini ölçmez. Ama belki başka bir $S$ kümesi o kadar büyüktür ki alt kümelerinin her biri, sayılabilir birleşimler için bilinen kuralla birlikte, bir ölçü alır. Ölçü teorisinin bu sorusu yeni bir kardinal türüne, sonra da $\mathbf{V} = \mathbf{L}$ aksiyomunun sonuna götürür.

Birinden öbürüne geçiş adımı, model teorisinden gelen bir inşadır. Bir ultrakuvvet alırız, ama bir grubun ya da bir cismin ultrakuvvetini değil. Bütün kümeler evreninin ultrakuvvetini alırız. Sonuç, geçişken bir $M$ sınıfı ile $\mathbf{V}$'den $M$'ye giden bir $j$ dönüşümüdür. Bu dönüşüm her doğru önermeyi doğru tutar ve yine de bir ordinali hareket ettirir.

@fig:msbl-opening, bütün bunların kaynağı olan ölçü türünü gösteriyor.

::: figure fig:msbl-opening {fig=f9-msbl-opening width=0.95}
Değerleri $0$ ve $1$ olan bir ölçü. $\kappa$ kümesini $\kappa$'dan az sayıda parçaya nasıl kesersek keselim, parçalardan tek birinin ölçüsü $1$'dir. Solda: birkaç parçaya bir kesim. Sağda: büyük parçayı yeniden, sonra yine yeniden keseriz ve her seferinde yine bir parça büyüktür.
:::

Kısım 10.1, Ulam'ın sorusunu ifade eder ve $\omega$'nın neden çok küçük olduğunu gösterir. Kısım 10.2, ölçülebilir kardinalleri tanımlar ve onların erişilemez olduğunu ispatlar. Kısım 10.3, ultrafiltreyi iyileştirir: normal bir ultrafiltre, sonlu kümelerin her boyamasını büyük bir küme üzerinde sabit yapar. Kısım 10.4, evrenin ultrakuvvetini kurar. Kısım 10.5, ultrafiltreleri $j : \mathbf{V} \to M$ gömmelerine, gömmeleri de ultrafiltrelere dönüştürür. Kısım 10.6, Scott teoremini ispatlamak için böyle bir gömme kullanır. Kısım 10.7, ölçülebilir bir kardinal varsa $\mathbf{L}$'nin $\mathbf{V}$'nin yanında ne kadar küçük olduğunu gösterir. Kısım 10.8, ölçülebilir kardinallerin CH hakkında ne söylediğini sorar ve onların üstündeki kardinallere bakar. Kısım 10.9'da bir program, sonlu kümelerde tek renkli kümeler bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ölçülebilir kardinalin ne olduğunu söylemek ve erişilemez olduğunu ispatlamak;
- $\kappa$-tam bir ultrafiltrenin yerine normal bir ultrafiltre koymak ve onu homojen kümeler bulmak için kullanmak;
- $\mathbf{V}$'nin ultrakuvvetini bir sınıf olarak kurmak ve onun için Łoś teoremini ispatlamak;
- elemanter bir $j : \mathbf{V} \to M$ gömmesiyle çalışmak ve hareket ettirdiği ordinalleri bulmak;
- ölçülebilir bir kardinal varsa $\mathbf{V} \ne \mathbf{L}$ olduğunu ispatlamak;
- bu durumda yalnızca sayılabilir sayıda gerçek sayının $\mathbf{L}$'de olduğunu ispatlamak;
- ölçülebilir kardinallerin CH'yi neden karara bağlamadığını açıklamak.

## Ön koşullar

F3'ten ultrafiltrelere (@def:club-ultrafilter), köşegen kesişimlere (@def:club-diagonal-intersection), club kümelerine ve erişilemez kardinallere (@def:cum-inaccessible) ihtiyacınız var. F2'den kümeler için Łoś teoremine (@thm:lsk-los) ve Tarski-Vaught testine (@thm:lsk-tarski-vaught) ihtiyacınız var. Bu kitaptan iç modellere (@def:absm-inner-model), $\mathbf{L}$ sınıfına (@thm:cstr-minimal) ve yoğunlaşma lemmasına (@thm:gchl-condensation) ihtiyacınız var. Kısım 10.8 için zorlama da gerekir, özellikle Bölüm 5 ve Bölüm 6'daki iki kısmi sıralı küme (@thm:cnch-not-ch, @thm:cnch-force-ch). Bölümün tamamında temel teori ZFC'dir.
