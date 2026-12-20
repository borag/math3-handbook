---
title: Bir A1 bölümünü baştan sona biçimselleştirmek
source: content/F4-formal-mathematics/09-formalizing-linear-maps/index.md
source_hash: "ceb01666"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümden önceki bölümler Lean'in parçalarını birer birer öğretti. Bu bölüm onları gerçek bir matematik parçası üzerinde bir araya getirir. A1'in doğrusal dönüşümler üzerine Bölüm 6'sını alır ve onun tanımlarını, teoremlerini ve ispatlarını, denetleyicinin kabul ettiği tek bir Lean dosyasına dönüştürür. Yol boyunca her biçimselleştirmenin sorularıyla karşılaşır. Neyi kurarız, neyi kütüphaneden alırız? Bir teoremi, kitabın söylediğini söyleyecek biçimde nasıl ifade ederiz? Kâğıt üzerindeki bir ispatı, bir makinenin kontrol edebileceği bir ispata nasıl dönüştürürüz? @fig:fla-opening içindeki resim, bölümün biçimselleştirdiği A1 önermelerini ve bölümün onları hangi sırayla ele aldığını gösterir.

::: figure fig:fla-opening {fig=f4-fla-opening width=1.0}
Bu bölümün biçimselleştirdiği A1, Bölüm 6 önermeleri; her önermeden, ispatının kullandığı her önermeye bir ok gider. Bir düğümdeki küçük etiket, onu ispatlayan bu bölüm kısmını ya da alıştırma için Alş. kısaltmasını verir. İki gri düğüm A1, Bölüm 5'ten gelir ve bölüm bunları Mathlib'den alır. Rank-sıfırlık teoremi ortada durur: bütün sonuçlar ona bağlıdır.
:::

Kısım 9.1 planı yapar: önermeler, sıraları, bölümün neyi kurduğu ve neyi Mathlib'den aldığı ve dosyanın düzeni. Kısım 9.2 doğrusal dönüşümleri iki kez tanımlar, bir kez kendi yapımız olarak ve bir kez Mathlib'in dönüşümleri olarak, ve ikisinin aynı olduğunu ispatlar. Kısım 9.3 çekirdeği ve görüntüyü tanımlar ve bunların alt uzay olduğunu ve bir dönüşümün ancak ve ancak çekirdeği sıfır ise bire bir olduğunu ispatlar. Kısım 9.4, $K^n$'den $K^m$'ye giden her doğrusal dönüşümün bir matris olduğunu ispatlar. Kısım 9.5, bölümün boyut teorisini neden Mathlib'den aldığını açıklar ve bir tabanın genişletilmesini gösterir. Kısım 9.6 rank-sıfırlık teoremini iki kez ispatlar, bir kez A1'in ispatını izleyerek ve bir kez bir bölüm uzayıyla beş satırda. Kısım 9.7 sonuçları ispatlar ve dosyanın bütününe bakar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir matematik bölümünü önermelere ayırmak, bunların birbirine hangi sırayla bağlı olduğunu bulmak ve neyi kuracağınıza, neyi Mathlib'den alacağınıza karar vermek;
- bir kitabın tanımları ve teoremleri için doğru hipotezlerle biçimsel önermeler yazmak ve bunları herhangi bir ispattan önce kontrol etmek;
- cebirsel bir kavram için bir yapı tanımlamak, bunun Mathlib'deki kavramla örtüştüğünü ispatlamak ve ikisi arasında geçiş yapmak;
- önermelerde ve ispatlarda `LinearMap.ker`, `LinearMap.range`, `Submodule`, `Matrix.mulVecLin` ve `Module.finrank` kullanmak;
- kâğıt üzerindeki bir ispatı `have` ile adım adım bir Lean ispatına dönüştürmek ve ispatı kısaltan nesneler seçmek;
- kendi ispatlarınızı Mathlib'in ispatlarıyla karşılaştırmak ve bir adımın ihtiyaç duyduğu Mathlib lemmasını bulmak.

## Ön koşullar

Bu kitabın Bölüm 1 ile 8 arasına ihtiyacınız var. Özellikle Bölüm 4'ten yapılar ve sınıflar (@def:cls-subtype), Bölüm 5'ten cebirsel sınıfların hiyerarşisi, Bölüm 6'nın aramaları, Bölüm 7'nin taktikleri ve Kısım 8.6'dan bölüm tipleri gerekir. Matematikten A1'in Bölüm 4 ile 6 arası gerekir: vektör uzayları, alt uzaylar, tabanlar ve boyut (@thm:basis-exists) ve rank-sıfırlık teoremiyle birlikte doğrusal dönüşümler (@thm:rank-nullity-maps). Kısım 9.6, A2, Bölüm 2'den bölüm uzaylarını (@def:quo-quotient-space) kullanır ama ihtiyaç duyduğu şeyi açıklar.
