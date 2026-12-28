---
title: Uçlar, kouçlar, profunktörler ve Day evrişimi
source: content/F14-monoidal-categories/08-coends-day-convolution/index.md
source_hash: "7fe47e03"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dört noktanın bir permütasyonu, sabit noktalarının bir seçimi ile öbür noktaların, hiçbirini sabit bırakmayan bir permütasyonudur. İki tarafı sayınca $24 = 1 \cdot 9 + 4 \cdot 2 + 6 \cdot 1 + 4 \cdot 0 + 1 \cdot 1$ elde edilir ve @fig:cody-species bu 24 durumu gösterir. Bu, iki kuvvet serisinin çarpımının kuralına benziyor. Arkasında funktörlerin bir çarpımı mı var?

::: figure fig:cody-species {fig=f14-cody-species width=0.95}
Dört noktanın 24 permütasyonu, sabit noktalarının kümesine göre sıralanmış olarak. Bir satırda $k$ sabit noktası olanlar bulunur; sabit noktalar dolu noktalardır. Soldaki çarpım, $k$ noktalı kümelerin sayısı ile öbür noktaların hepsini yerinden oynatmanın yollarının sayısının çarpımıdır.
:::

Vardır: kümeyi iki parçaya ayırın ve her parçaya bir yapı koyun. Böyle bir monoidal çarpım, her küçük monoidal kategori üzerindeki funktörler için vardır. Ona Day evrişimi denir. Formülü bir kouçtur; kouç, F6'dan bildiğimiz, kümeleri bir etki boyunca yapıştıran bir inşadır. Bu yüzden önce uçlarla ve kouçlarla hesap yapmayı öğreniriz. Son iki kısım Day evrişimini kurar ve evrensel özelliğini gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonlu kümelerin bir koucunu yapıştırarak, bir ucu ise bir aileler kümesi olarak hesaplamak;
- Fubini teoremiyle ve ko-Yoneda lemmasıyla izomorfizmalar ispatlamak;
- profunktörlerin bileşkesini almak ve bir funktörün eşlenik profunktör çiftini bulmak;
- bir kategorinin idempotentlerini onun Karoubi zarfında parçalamak;
- bir Day evrişimini hesaplamak ve gevşek monoidal funktörleri onun monoidleri olarak tanımak;
- bir monoidal funktörü ön demetlere genişletmek.

## Ön koşullar

F6'dan [[yoneda-lemma|Yoneda lemmasına]] (@thm:yon-lemma), [[coend|kouçlara]] ve uçlara (@def:kan-coend), [[left-kan-extension|sol Kan genişlemelerine]] ve [[adjunction|eşlenikliklere]] ihtiyacınız var. Bölüm 1'den @eq:mnct-lax-assoc ve @eq:mnct-lax-unit eşitlikleriyle birlikte gevşek ve güçlü monoidal funktörlere ve monoidal dönüşümlere (@def:mnct-monoidal-transformation) ihtiyacınız var. İspatlar tutarlılık teoremini kullanmaz. @sec:cody-universal içindeki bir örnek kullanır (@cor:mlch-diagrams). Modüller A6'dakilerdir.
