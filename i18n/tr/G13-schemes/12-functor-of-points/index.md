---
title: "Noktalar funktörü"
source: content/G13-schemes/12-functor-of-points/index.md
source_hash: "8c713d81"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x^2 + y^2 = 1$ denkleminin her halkada çözümleri vardır. $\mathbb{R}$ üzerinde bunlar bir çember oluşturur. $\mathbb{F}_{13}$ üzerinde $12$, $\mathbb{Z}/8$ üzerinde ise $16$ çözüm vardır (@fig:fop-opening). Toplamlardan ve çarpımlardan oluşan bir formül, gerçek çember üzerinde iki açıyı toplar. Aynı formül öteki her halkada iki çözümü birleştirir. Hangi halkada olduğumuzu hiç sormaz.

::: figure fig:fop-opening {fig=g13-fop-opening width=0.95}
$x^2 + y^2 = 1$ denkleminin üç halkadaki çözümleri: gerçek sayılar, $13$ elemanlı cisim ve $\mathbb{Z}/8$. $12$ ve $16$ noktayı bir program buldu.
:::

O hâlde “çember” nedir? Bölüm 3 bir yanıt verdi: halkaların spektrumlarından yapıştırılan, üzerinde bir fonksiyonlar demeti olan bir uzay. Bu bölüm ikinci bir yanıt verir. Çember, her halkayı kendi çözümler kümesine gönderen kuraldır. Bu kuralın şema hakkında her şeyi bildiğini ve şemaların bir morfizmasının, çözüm kümeleri arasındaki bir dönüşümler ailesiyle aynı şey olduğunu ispatlıyoruz.

Sonra soruyu tersine çeviriyoruz. Önce bir kural gelir ve biz bir şema ararız. Noktaları $4$ boyutlu bir uzaydaki düzlemler olan şema hangisidir? Noktaları tersinir matrisler olan hangisidir, noktaları bir doğru üzerindeki $n$ noktalı kümeler olan hangisidir? Bir kuralın bir şemadan geldiğini gösteren bir teste ihtiyacımız vardır. Test şunu söyler: kuralın elemanları yapışır ve kural, şemalardan gelen parçalarla örtülür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir şemayı ve bir morfizmayı, değerleri halkalarda olan noktalarla betimlemek;
- halkalar ya da şemalar üzerindeki bir kuralın bir Zariski demeti olup olmadığına karar vermek ve kuralın bir şemadan geldiğini ispatlamak;
- projektif uzayları, Grassmann şemalarını ve projektif lif demetlerini, temsil ettikleri kuraldan kurmak;
- denklemler, matris grupları ve Grassmann şemaları için teğet uzayları dual sayılarla hesaplamak;
- $\operatorname{GL}_n$, birim kökler ve Frobenius dönüşümünün çekirdeği gibi grup şemalarıyla çalışmak;
- bir doğru üzerindeki nokta ailelerini polinomlarla betimlemek ve Hilbert şemasının ne olduğunu söylemek;
- doğru demetlerini ve otomorfizmaları olan nesneleri sınıflandıran bir uzayın çoğu zaman neden bulunmadığını açıklamak.

## Ön koşullar

[[yoneda-lemma|Yoneda lemması]] ve [[representable-functor|temsil edilebilir funktörler]] (F6, Bölüm 4) gerekir. @sec:fop-opening, @sec:fop-yoneda ve @sec:fop-zariski bu kitabın Bölüm 1-4'ünü kullanır. Sonraki kısımlar has morfizmaları (Bölüm 6), doğru demetlerini ve projektif uzaya dönüşümleri (Bölüm 9), pürüzsüz morfizmaları (Bölüm 10) ve düz aileleri (Bölüm 11) kullanır. G7'nin Bölüm 10'undaki Grassmann varyeteleri @sec:fop-grassmannian için iyi bir hazırlıktır.
