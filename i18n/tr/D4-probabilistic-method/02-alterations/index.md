---
title: "Düzeltme ve silme"
source: content/D4-probabilistic-method/02-alterations/index.md
source_hash: "748dc097"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1, $K_n$'nin ayrıtlarını rastgele boyadı. Tek renkli $K_k$ kopyalarının beklenen sayısı 1'den küçük olduğunda böyle bir kopyası olmayan bir boyama vardır, dolayısıyla $R(k, k) > n$ olur. $n$ yüzlerle ölçülürken beklenen değer 5 ya da 50 ise ne olur? O zaman yalnızca birkaç kötü kopyası olan bir boyama vardır ve @fig:altr-opening onunla ne yapabileceğimizi gösteriyor. Her kötü kopyadan bir köşe çıkarırız; geriye, daha küçük bir tam çizgenin hiç kötü kopyası olmayan bir boyaması kalır.

::: figure fig:altr-opening {fig=d4-altr-opening width=1}
(a) $K_8$'in rastgele bir 2-boyaması; kırmızı ayrıtlar düz, mavi ayrıtlar kesiklidir. Dört köşeli iki küme, kalın çizilmiş tek renkli $K_4$ kopyaları oluşturur. (b) Her kopyanın içi boş çizilmiş bir köşesi çıkarılır. Kalan $K_6$'nın boyamasında tek renkli $K_4$ yoktur.
:::

Bu onarım adımı silme yöntemidir. Her kısımda değişikliğin küçük bir bedeli vardır ve beklenen değer bu bedelin ne kadar küçük olduğunu söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- her $n$ için $R(k, k) > n - \binom{n}{k} 2^{1 - \binom{k}{2}}$ eşitsizliğini ispatlamak ve verilen bir $k$ için en iyi $n$'yi bulmak;
- bağımsız kümeleri ve baskın kümeleri rastgele bir küme ve bir onarım adımıyla bulmak ve sınırları açgözlü yöntemle karşılaştırmak;
- $G(n, p)$'deki kısa döngülerin beklenen sayısını hesaplamak ve Erdős'ün çevre üzerine teoremindeki silmeyi açıklamak;
- kesişme lemmasını rastgele bir üretilmiş alt çizgeyle ispatlamak ve onu noktalar ile doğruların gelişlerini sınırlamak için kullanmak;
- ikili bir kodun büyüklüğü için, yakın ikilileri silerek bir alt sınır ispatlamak;
- silmenin neden $R(3, k) \ge c (k / \ln k)^{3/2}$ verdiğini ve yöntemin nerede durduğunu açıklamak.

## Ön koşullar

Bölüm 1'in birinci moment yöntemi gerekir: beklenen değerin doğrusallığı (@thm:linearity-expectation-finite) ve bir rastgele değişkenin pozitif olasılıkla beklenen değerinden büyük olmayan bir değer aldığı olgusu. D1'den [[ramsey-number|Ramsey sayıları]] ve Erdős'ün sınırı (@thm:erdos-lower-bound), [[independent-set|bağımsız kümeler]], [[chromatic-number|kromatik sayı]] ve [[planar-graph|düzlemsel çizgeler]] için Euler formülü (@thm:euler-formula, @prop:planar-edge-bound) gerekir. D3'ten Caro ve Wei'nin sınırı (@thm:tur-caro-wei) ve Erdős'ün çevre üzerine teoremi (@thm:vcol-erdos-girth) gerekir. @sec:altr-codes kısmı, iki kelimenin [[hamming-distance|Hamming uzaklığı]] $d_H(u, v)$'yi kullanır.
