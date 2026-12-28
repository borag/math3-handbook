---
title: Sıfır bilgi ispatları
source: content/C9-cryptography/09-zero-knowledge/index.md
source_hash: "c0ab3b1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birini bir önermenin doğru olduğuna ikna edip ona başka hiçbir şey söylememek mümkün müdür? Aynı köşeler üzerinde iki $G_0$ ve $G_1$ çizgesi alın ve köşelerin, $G_0$'ı $G_1$'e dönüştüren bir $\sigma$ yeniden etiketlemesini bildiğinizi varsayın. $\sigma$'yı gösterirseniz karşı taraf ikna olur ve $\sigma$'ya da sahip olur. Bunun yerine $G_0$'ı rastgele yeniden etiketleyin ve @fig:zkpf-isomorphism içindeki gibi yalnızca $H$ sonucunu gösterin. O zaman karşı taraf, kendi seçimine göre, $G_0$'dan ya da $G_1$'den $H$'ye bir yeniden etiketleme ister ve siz istediğini gösterirsiniz. $\sigma$'yı biliyorsanız iki soruyu da cevaplayabilirsiniz. Çizgeler izomorf değilse bunlardan en çok birini cevaplayabilirsiniz. Her cevap da karşı tarafın kendisinin çekebileceği, düzgün dağılımlı rastgele bir yeniden etiketlemedir.

::: figure fig:zkpf-isomorphism {fig=c9-zkpf-isomorphism width=1.0}
0'dan 4'e kadarki köşeler üzerinde $G_0$ ve $G_1 = \sigma(G_0)$ çizgeleri; burada $\sigma = (2, 4, 1, 0, 3)$, $i$ köşesini 0'dan başlayarak sayılan $i$ yerindeki sayıya gönderir. İspatlayıcı, $\pi = (2, 4, 0, 1, 3)$ için $H = \pi(G_0)$ kopyasını gönderir. $\pi$ yeniden etiketlemesi $G_0$'ı $H$'ye, $\pi \circ \sigma^{-1} = (1, 0, 2, 3, 4)$ ise $G_1$'i $H$'ye gönderir. Her cevap tek başına düzgün dağılımlı rastgele bir yeniden etiketlemedir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- etkileşimli bir ispatı tamlığı ve sağlamlık hatasıyla tanımlamak ve hatayı tekrarla düşürmek;
- sıfır bilgi ispatını bir simülatörle tanımlamak ve çizge izomorfizması için verilen ispatın mükemmel sıfır bilgili olduğunu ispatlamak;
- bir taahhüt şemasını tanımlamak, Pedersen taahhüdünün mükemmel gizleyici ve logaritmalar zor olduğunda bağlayıcı olduğunu ispatlamak ve hiçbir taahhüdün ikisini de mükemmel biçimde yapmadığını ispatlamak;
- 3 renkle boyama hakkında bir önermeyi sıfır bilgiyle ispatlamak ve verilen bir hata için tur sayısını hesaplamak;
- bir Sigma protokolü yazmak, iki cevaptan sırrı çıkarmak ve iki önermeden birini ispatlamak;
- bir Sigma protokolünü bir özet yardımıyla konuşmasız bir ispata dönüştürmek ve özete neyin girdiğini söylemek;
- $n$ uzunluğunda bir iç çarpımı $2\log_2 n$ grup elemanıyla ispatlamak ve bir polinom için tek bir grup elemanıyla taahhütte bulunmak.

## Ön koşullar

D1'den çizgelerin [[graph-isomorphism|izomorfizmaları]] (@def:graph-isomorphism), [[coloring|boyamalar]] (@def:coloring) ve [[petersen-graph|Petersen çizgesi]] (@def:graph-petersen) gerekir. P1'den birleşim sınırı (@thm:union-bound), Jensen eşitsizliği (@thm:jensen) ve [[total-variation-distance|toplam varyasyon uzaklığı]] (@def:total-variation) gerekir. A4'ten bir polinomun köklerinin sayısı için sınır (@prop:idom-roots) gerekir. Bölüm 1'den oyunlar, avantaj, verimli saldırganlar ve ihmal edilebilir fonksiyonlar (@def:secd-game, @def:secd-advantage, @def:secd-efficient, @def:secd-negligible) ve hibrit argüman (@thm:secd-hybrid) gerekir. Bölüm 6'dan 1019 mertebeli örnek grup, ayrık logaritma problemi, karar Diffie-Hellman problemi (@def:dlgc-ddh) ve ElGamal şifrelemesi (@def:dlgc-elgamal) gerekir. Kısım 9.3, Bölüm 2'deki gibi güvenli bir sözde rastgele üreteç (@def:owfn-prg) kullanır. Kısım 9.5, Schnorr'un kimlik doğrulamasından (@def:dsig-identification) başlar, Kısım 9.6 rastgele kâhin modelini (@def:hmsg-random-oracle), Kısım 9.8 ise 17 mertebeli grup üzerindeki eşleşmeyi (@prop:eccp-modified-pairing) gerektirir.
