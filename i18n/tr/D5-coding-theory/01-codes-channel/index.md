---
title: "Kodlar, uzaklık ve gürültülü kanal"
source: content/D5-coding-theory/01-codes-channel/index.md
source_hash: "339b690d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bazen bir biti çeviren bir hat üzerinden 4 bit göndermek istiyorsunuz ve alıcının, bir bit yanlış ulaştığında bile bu bitleri geri elde etmesi gerekiyor. Her biti üç kez göndermek 12 bit tutar. A1'in Hamming kodu aynı işi 7 bitle yapar (@fig:chan-opening).

::: figure fig:chan-opening {fig=d5-chan-opening width=1}
1011 veri kelimesi, 4 veri bitini 7 bite yerleştiren A1'in Hamming koduyla (@alg:hamming) 0110011 kod kelimesine kodlanır. Hat 5. biti çevirir, bu yüzden alıcı 0110111 alır. Alınan kelimenin sendromu 101'dir, bu da ikilik tabanda 5'tir. Bu yüzden alıcı 5. biti geri çevirir ve veriyi 3, 5, 6 ve 7. yerlerden okur. Bu, @ex:hamming-run örneğindeki çalışmadır.
:::

Bunu 6 bit yapabilir mi? Bilgisayarla yapılan bir arama hayır der ve @sec:chan-codes nedenini verir: kodun her kod kelimesinin etrafında yere ihtiyacı vardır ve 6 uzunluğunda bu yer yoktur. Bu bölüm “yer” ve “etrafında” sözlerini Hamming uzaklığıyla kesinleştirir, sonra olasılığı ekler. Her bit $p$ olasılıkla çevriliyorsa, her kelimenin ne kadarı denetimlere harcanmalıdır? Shannon teoremi yanıtlar: $h$ ikili entropi fonksiyonu olmak üzere, $1 - h(p)$'nin altındaki her orana, istediğiniz kadar küçük bir başarısızlıkla ulaşılır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- uzaklıkları, ağırlıkları, en küçük uzaklıkları ve bir Hamming yuvarının hacmini hesaplamak;
- en küçük uzaklığı $d$ olan bir kodun kaç hatayı ve kaç silintiyi saptadığını ve düzelttiğini söylemek;
- ikili simetrik kanalı ve ikili silinti kanalını çarpım uzayları olarak modellemek ve bir kodun ne sıklıkta başarısız olduğunu hesaplamak;
- ikili simetrik kanalda en çok olabilirlikle çözmenin en yakın kod kelimesine çözme olduğunu ispatlamak;
- bir Hamming yuvarının hacmini $q$'lu entropi fonksiyonuyla sınırlamak;
- ikili simetrik kanal için Shannon teoremini rastgele kodlarla ispatlamak;
- `examples/D5/channel` içindeki programları çalıştırmak ve onları formüllerle karşılaştırmak.

## Ön koşullar

D1'den bir alfabe üzerindeki [[word|kelimeler]] (@def:word), [[hypercube-graph|hiperküp]] ve bir çizgedeki [[graph-distance|uzaklık]], ayrıca çarpımlarla birlikte [[finite-probability-space|sonlu olasılık uzayları]] (@def:dp-product-space) gerekir. Binom dağılımı (@prop:dp-binomial), doğrusallığıyla birlikte [[expectation-finite|beklenen değer]] (@thm:linearity-expectation-finite) ve Markov (@prop:dp-markov) ve Chebyshev (@thm:chebyshev-finite) eşitsizlikleri de gerekir. F1'den [[binomial-coefficient|binom katsayıları]] ve binom teoremi gerekir. N1'den limitler, süreklilik ve bir türevin işareti, S18'den logaritma kuralları gerekir. A1'den $\mathbb{F}_2$ cismi ve Kısım 4.7'nin Hamming kodu (@eq:hamming-matrix, @alg:hamming) gerekir.
