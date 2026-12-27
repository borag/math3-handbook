---
title: Betimsel kümeler teorisine ve belirlenmişliğe ilk bakış
source: content/F9-forcing/11-descriptive-determinacy/index.md
source_hash: "a05df804"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki oyuncu sırayla beş bit yazıyor: önce oyuncu I, sonra oyuncu II, sonra yine I ve böyle devam ediyor. Birlerin sayısı $3$ ile bölünebiliyorsa oyuncu I kazanır. I kazanmayı garantileyebilir mi? Peki oyun hiç bitmezse ne değişir?

::: figure fig:dsdt-opening {fig=f9-dsdt-opening width=0.98}
Oyuncu I'in iyi hamleleri için beş bitlik oyun. Sola giden bir ayrıt $0$ yazar, sağa giden bir ayrıt $1$ yazar. Kesikli ayrıtlar II'nin serbest hamleleridir. Her uçta birlerin sayısı $3$'tür, dolayısıyla I kazanır.
:::

Cohen'in yöntemi gerçek sayı kümelerini değiştirir. Ama hepsini aynı biçimde değiştirmez. Bazı gerçek sayı kümelerinin az niceleyicili bir tanımı vardır ve bunlar iyi davranır. Bu bölüm gerçek sayı kümelerini tanımlarının karmaşıklığına göre sıralar. Sonra iyi davranışın nereye kadar gittiğini sorar. Cevap bu kitabın iki çizgisini bir araya getirir: kötü durum olan inşa edilebilir evren ve iyi durum olan büyük kardinaller. Sonsuz oyunlar bu ikisini birbirine bağlar.

Kısım 11.1 sonlu oyunu oynar ve soruyu sonsuz oyunlar için sorar. Kısım 11.2 sınıfları tanımlar: Borel kümeleri, analitik kümeler ve projektif kümeler. Kısım 11.3 analitik kümeleri ağaçlarla betimler ve Lusin ile Suslin'in teoremlerini ve mükemmel küme teoremini ispatlar. Kısım 11.4 analitik kümelerin ölçülebilir olduğunu ve Baire özelliğini taşıdığını tek bir ispatla gösterir. Kısım 11.5 hangi önermelerin bu kitabın bütün modellerinde aynı doğruluk değerini taşıdığını gösterir. Kısım 11.6 $\mathbf{L}$ içinde ölçülebilir olmayan basit bir gerçek sayı kümesi bulur. Kısım 11.7 stratejileri tanımlar ve açık oyunların belirlenmiş olduğunu ispatlar. Kısım 11.8 gerçek sayı kümeleri hakkında teoremler ispatlamak için oyunları kullanır. Kısım 11.9 bir ölçülebilir kardinalle analitik oyunların belirlenmiş olduğunu ispatlar ve konunun haritasını çizer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir gerçek sayı kümesinin hiyerarşilerdeki yerini tanımından bulmak;
- bir analitik kümeyi bir ağacın dallarının izdüşümü olarak yazmak ve ağacı ispatlarda kullanmak;
- analitik kümelerin ölçülebilir olduğunu, Baire özelliğini taşıdığını ve mükemmel küme özelliğini taşıdığını ispatlamak;
- zorlamanın hangi önermeleri değiştiremeyeceğini söylemek ve değiştirebileceği bir önerme vermek;
- $\mathbf{L}$ içinde basit olan ve ölçülebilir olmayan bir gerçek sayı kümesi bulmak;
- açık oyunları ranklarla karara bağlamak ve sonlu bir oyunun kazananını bir programla hesaplamak;
- belirlenmişlik aksiyomunun ne verdiğini ve neye mal olduğunu açıklamak;
- bir ölçülebilir kardinalle analitik oyunların belirlenmiş olduğunu ispatlamak.

## Ön koşullar

G1'den Polonya uzayları (@def:cplt-polish) ve $\mathcal{N}$ uzayı (@def:cplt-baire-sequence-space) gerekir. N3'ten birinci kategoriden kümeler (@def:baire-meagre) ve sıfır ölçülü kümeler (@def:leb-measure-zero) gerekir. F3'ten iyi temelli bağıntılar ve Mostowski çöküşü (@thm:tfr-mostowski) gerekir. Bu kitaptan mutlaklık (@prop:absm-well-founded), $L_\alpha$ aşamaları (@thm:cstr-recognition) ve $\mathbf{L}$'nin sıralaması (@prop:gchl-order-absolute) gerekir. Bölüm 10'dan yalnızca Kısım 11.9 için bir şey gerekir: Kısım 10.1-10.3, her şeyden önce Rowbottom teoremi (@thm:msbl-rowbottom).
