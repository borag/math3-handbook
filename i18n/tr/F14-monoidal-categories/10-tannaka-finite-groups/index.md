---
title: Sonlu gruplar için Tannaka geri kurması
source: content/F14-monoidal-categories/10-tannaka-finite-groups/index.md
source_hash: "69c133fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birinin elinde sonlu bir grup var ve onu size göstermiyor. Yalnızca temsillerini alıyorsunuz: vektör uzaylarını, bunlar arasında grupla değişmeli olan doğrusal dönüşümleri ve tensör çarpımlarını. Grup elemanlarının matrisleri listede yok. Grubu bulabilir misiniz?

::: figure fig:tnfg-family {fig=f14-tnfg-family width=0.95}
Bir eleman bütün temsiller üzerinde aynı anda etki eder. Burada üçgenin bir $c$ dönmesi ile bir $t$ yansıması, $S_3$'ün $K$ aşikâr temsili, $L$ işaret temsili ve $V$ düzlemi üzerinde etki eder.
:::

Grubun bir $g$ elemanı her $V$ temsili üzerinde bir $\theta_V$ doğrusal dönüşümüyle etki eder. Bu dönüşümler temsiller arasındaki bütün dönüşümlerle değişmelidir, $V \otimes W$ üzerindeki dönüşüm $\theta_V \otimes \theta_W$'dir ve $K$ aşikâr temsili üzerindeki dönüşüm birim dönüşümdür. Bu üç özelliği olan her $\theta$ ailesi grubun bir elemanından mı gelir?

Sonlu bir grup için cevap, her cisim üzerinde, evettir ve ispat kısadır. Bu, *Tannaka geri kurması*nın ilk durumudur. Sonra hangi kategorilerin bir grubun ya da bir Hopf cebirinin temsilleri olduğunu ve temsillerin arkasındaki uzaylar verilmemişse ne olduğunu sorarız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bütün doğal $\theta_V \colon V \to V$ ailelerini düzenli temsilden hesaplamak;
- $\otimes$'i koruyan ailelerin grubun elemanları olduğunu ispatlamak;
- grup homomorfizmaları ile temsillerinin funktörlerini birbirine çevirmek ve normal alt grupları kategoride bulmak;
- sonlu boyutlu Hopf cebirlerinin modül kategorilerini tanımak;
- iki lif funktörünün izomorf olup olmadığına fonksiyonlar cebiriyle karar vermek ve izomorf olmadıkları bir örnek vermek.

## Ön koşullar

Bu ciltten monoidal funktörlere ve dönüşümlerine (@def:mnct-monoidal-transformation), Hopf cebirlerine ve grup benzeri elemanlara (@def:hpfm-grouplike), duallere (@def:rgpv-dual), projektif üreteçlere (@lem:rgpv-generator) ve Hopf cebirleri üzerindeki modüllere (@thm:rphf-bialgebra) ihtiyacınız var. A8'den grup cebiri üzerindeki modüller (@thm:rgal-modules) ve düzenli temsil (@def:rgal-regular) gerekir. Son kısım G12 okuyanlar içindir.
