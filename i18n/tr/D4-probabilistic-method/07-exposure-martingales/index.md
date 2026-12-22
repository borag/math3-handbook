---
title: "Açığa çıkarma martingalleri ve sınırlı farklar eşitsizliği"
source: content/D4-probabilistic-method/07-exposure-martingales/index.md
source_hash: "9aa35291"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$p = n^{-0.9}$ ile rastgele bir $G(n, p)$ çizgesi çekin ve onu olabildiğince az renkle boyayın. $n = 400$ için derecenin beklenen değeri 2'den küçüktür ve her örnek 2 ya da 3 renk gerektirir. $n$ büyürken kromatik sayı kaç değer alır? P3, onun beklenen değerine yaklaşık $\sqrt{n}$ kadar yakın kaldığını ispatladı, ama bu burada hiçbir şey söylemez. Bu bölüm, kromatik sayının yüksek olasılıkla dört değerden birini aldığını gösterir.

::: figure fig:expo-opening {fig=d4-expo-opening width=1}
$n = 50, 100, 200, 400$ için $G(n, n^{-0.9})$'un kromatik sayısı $\chi$'nin, her $n$ için 1000 örnekten elde edilen dağılımı (tohum 7). Her örnekte $\chi = 2$ ya da $\chi = 3$'tür. $\chi = 3$ olan örneklerin oranı sırasıyla 0.629, 0.892, 0.992 ve 1.000'dır.
:::

Araç, çizgeyi her adımda bir ayrıt ya da her adımda bir köşe olmak üzere açığa çıkaran bir martingaldir. Bir ayrıtın ya da bir köşenin değişmesi fonksiyonu az değiştirdiğinde martingalin adımları sınırlıdır. O zaman Azuma ve Hoeffding eşitsizliği $e^{-c t^2}$ biçiminde bir kuyruk verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $G(n, p)$'nin bir fonksiyonunun ayrıt ve köşe açığa çıkarma martingallerini kurmak ve adımlarını sınırlamak;
- sınırlı farklar eşitsizliğini ispatlamak ve rastgele çizgelerin fonksiyonları için kullanmak;
- $\alpha > 5/6$ olduğunda $G(n, n^{-\alpha})$'nın kromatik sayısının yüksek olasılıkla dört değerden birini aldığını ispatlamak;
- $G(n, 1/2)$'nin bağımsızlık sayısını ve küpteki büyük kümelerin komşuluklarını sınırlamak;
- Talagrand eşitsizliğini sonlu çarpım uzaylarında ispatlamak ve sertifikalanabilir fonksiyonlar için kullanmak;
- rastgele bir permütasyonun en uzun artan alt dizisinin uzunluğunun, ortancasına $O(n^{1/4})$ kadar yakın olduğunu göstermek.

## Ön koşullar

P1'den: [[conditional-expectation|koşullu beklenen değer]] (@def:conditional-expectation), [[independent-random-variables|bağımsız rastgele değişkenler]] (@def:independent-random-variables), [[median|ortancalar]] ve Markov eşitsizliği (@thm:markov-inequality). Yine P1'den: birleşim sınırı (@thm:union-bound), Hoeffding lemması (@lem:lln-hoeffding-lemma) ve Hoeffding eşitsizliği (@thm:hoeffding). P3'ten: [[filtration|filtrasyonlar]] (@def:mart-filtration), [[martingale|martingaller]] (@def:mart-martingale), @prop:mart-examples önermesindeki Doob martingali ve [[azuma-hoeffding-inequality|Azuma-Hoeffding eşitsizliği]] (@prop:mart-azuma). N3'ten: [[hamming-distance|Hamming uzaklığı]] (@def:ms-hamming-distance). N6'dan: [[product-measure|çarpım ölçüsü]] (@def:fub-product-measure) ve [[holder-inequality|Hölder eşitsizliği]] (@thm:lsp-holder). D1'den: [[chromatic-number|kromatik sayılar]] (@def:chromatic-number), [[independent-set|bağımsız kümeler]] ve [[clique|klikler]] (@def:col-clique-independent), [[longest-increasing-subsequence|en uzun artan alt dizi]], @thm:erdos-szekeres ve @alg:patience-sorting. Bölüm 3'ten: @thm:smm-clique-two-point. Bölüm 4'ten: [[binomial-random-graph|binom rastgele çizge]] (@def:gnp-model).
