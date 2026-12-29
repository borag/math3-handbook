---
title: "Abel denklemi ve Radon dönüşümü"
source: content/N24-integral-equations/04-abel-radon/index.md
source_hash: "55b5b45b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir boncuk, bükülmüş bir tel boyunca sürtünmesiz kayıyor. Her yükseklikten yere inmesi için gereken süre verilsin. Telin biçimini bulabilir miyiz? Niels Henrik Abel bu soruyu 1820'lerde cevapladı ve cevabı, çekirdeği köşegende sınırlı olmayan bir integral denklemini çözer.

::: figure fig:abeq-cycloid {fig=n24-abeq-cycloid width=0.95}
Bir sikloit yayı üzerinde üç boncuk, farklı yüksekliklerde durgun hâlden başlar. Dört resim onları başlangıçta ve iniş süresinin $\frac13$'ünden, $\frac23$'ünden ve tamamından sonra gösterir. Yere birlikte ulaşırlar.
:::

Aynı denklem başka bir sorunun arkasında da vardır. Bir X ışını, bir yoğunluğun bir doğru üzerinden integralini ölçer. Bu integrallerden yoğunluğu nasıl buluruz? Yoğunluk yalnızca bir noktaya olan uzaklığa bağlıysa bu yine Abel denklemidir. Johann Radon 1917'de genel durumu bu duruma indirgedi ve bugün hastanelerdeki tarayıcılar böyle verilerden resimler hesaplar.

Bu bölüm denklemi telden tarayıcıya kadar izler. Önce onu bir formülle çözer ve çözümün pürüzsüzlükten ne kadar yitirdiğini görürüz. Genel bir çekirdek için bir formülümüz yoktur, ama varlık ve teklik üzerine yine bir teoremimiz vardır. Sonra düzlemdeki fonksiyonlara geçeriz. Radon formülünü ispatlar ve bir daireye değmeyen doğruların, fonksiyonu dairenin dışında belirlediğini gösteririz. Son kısım verideki hataların nasıl büyüdüğünü ölçer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen veri için Abel denklemini çözmek ve bir çözümün var olup olmadığına karar vermek;
- $\beta$ mertebeli bir integralin tekil değerlerinin ne kadar hızlı azaldığını ve bunun hatalı veri için ne anlama geldiğini söylemek;
- çekirdeği yalnızca köşegenin yakınında Abel'inkine benzeyen bir denklemi ele almak;
- bir kaydırağın verilen bir iniş süresine sahip olduğu eğriyi bulmak ve sikloitte sürenin neden her yükseklikten aynı olduğunu açıklamak;
- radyal bir fonksiyonu doğrular üzerinden integrallerinden, bir formülle ve bir programla, yeniden bulmak;
- bir fonksiyonun bir noktadaki değerini, doğru integrallerinin ortalamalarından hesaplamak;
- bir daireye değmeyen doğruların neyi belirlediğine karar vermek için açıya göre Fourier serilerini kullanmak;
- verilen bir verinin, bir fonksiyonun doğru integralleri olup olamayacağını test etmek.

## Ön koşullar

Bölüm 1'den zayıf tekilliği olan çekirdekler ve birinci tür denklemler gerekir (@def:volt-weak, @lem:volt-weak-composition, @thm:volt-first-kind). Bölüm 3'ten tekil değerler üzerine iki olgu gerekir (@lem:hske-approximation-numbers).

N6'dan Fubini teoremi (@thm:fub-tonelli, @thm:fub-fubini), baskın yakınsaklık ve parametreli integraller için kuralları (@thm:mct-dominated, @thm:mct-parameter-continuity, @thm:mct-parameter-derivative), mutlak sürekli fonksiyonlar (@thm:ldiff-ftc) ve kutupsal koordinatlar (@thm:cvar-polar) gerekir. Bir alıştırma yumuşatıcıları kullanır (@prop:lsp-mollify). N3'ten Chebyshev polinomları gerekir (@def:sw-chebyshev-polynomial).

N5'ten $\Gamma$ ve $B$ fonksiyonları gerekir (@def:gz-beta, @prop:gz-beta-gamma, @thm:gz-reflection). Bazı alıştırmalar rezidüleri kullanır (@thm:res-residue-theorem). N7'den kompakt bir operatörün tekil değerleri gerekir (@def:cst-singular-values). N8'den Fourier serileri için Fejér teoremi (@thm:fejr-fejer) ve Fourier dönüşümü ile onun ters çevrilmesi ve Plancherel teoremi gerekir (@thm:ftr-inversion, @thm:plch-plancherel).

Fonksiyonlar karmaşık değerlidir. $L^1$'deki iki fonksiyon, hemen her yerde eşitse eşittir. N6'nın gerçek fonksiyonlar için olan teoremleri gerçek ve sanal kısım için kullanılır.
