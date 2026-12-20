---
title: Biraz Ramsey teorisi
source: content/D1-discrete-mathematics/14-ramsey/index.md
source_hash: "b22896b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Altı kişi bir partide buluşuyor. Aralarından herhangi iki kişi ya daha önce tanışmıştır ya da tanışmamıştır. O zaman bu kişilerden üçü birbirini tanır ya da üçü birbirine yabancıdır. Beş kişiyle bu doğru olmayabilir. Bu önerme, kişiler kim olursa olsun ve kim kimi tanırsa tanısın, altı kişilik her parti için geçerlidir. @fig:k6-coloring nedeni bir resimle gösteriyor: kişiler bir tam çizgenin köşeleridir ve her ayrıta iki renkten biri verilir.

::: figure fig:k6-coloring {fig=d1-k6-coloring width=0.9}
Parti problemi. (a) $K_6$ çizgesinin ayrıtlarının kırmızı ve mavi ile boyanması. Bu bölümün bütün resimlerinde kırmızı ayrıtlar düz, mavi ayrıtlar kesikli çizilir. (b) $v$ köşesindeki ispat: beş ayrıtından üçü aynı renktedir, burada kırmızıdır ve $a$, $b$, $c$ köşelerine gider. $abc$ üçgeninde kırmızı ayrıt yoktur, bu yüzden mavi bir üçgendir. Bu üçgende bir kırmızı ayrıt olsaydı, $v$ ile birlikte kırmızı bir üçgen verirdi.
:::

Bu, F. P. Ramsey'nin 1930 tarihli bir teoreminin ilk durumudur. Yeterince büyük bir yapıda tam düzensizlik olanaksızdır: yapının bir parçası düzenlidir. Bu bölümdeki ispatlar bir aracı tekrar tekrar kullanır: Bölüm 4'teki güvercin yuvası ilkesi. Bir köşenin çok sayıda ayrıtı vardır, bu yüzden bunların birçoğu aynı renktedir ve bu ayrıtların uç köşelerinden oluşan kümenin içine bakarız.

Kısım 1 parti problemini çözer. Kısım 2, $s$ karşılıklı arkadaşı ya da $t$ karşılıklı yabancısı olan en küçük parti büyüklüğü olan $R(s, t)$ Ramsey sayısını tanımlar. Bu sayıların var olduğunu ve $R(s, t) \le \binom{s + t - 2}{s - 1}$ olduğunu ispatlar. Kısım 3 ikiden fazla rengi ele alır. Kısım 4, P. Erdős'ün bir alt sınırını ispatlar: $R(k, k) > 2^{k/2}$. İspatı boyamaları sayar ve herhangi bir iyi boyamayı tarif etmeden çoğunun iyi olduğunu gösterir. Kısım 5 teoriyi sayılara uygular: $1, \dots, N$ tam sayılarını birkaç renkle boyarsanız ve $N$ büyükse, bazı $x$, $y$ ve $x + y$ aynı renkte olur. Kısım 6 sonsuz bir kümenin ikililerini boyar ve bütün ikilileri tek renkte olan sonsuz bir küme bulur.

Kesin Ramsey sayılarını hesaplamak zordur. $R(5, 5)$ sayısını kimse bilmez: 43 ile 46 arasındadır. Bu bölümün sınırları basittir ve aralarındaki açıklık geniştir. Bu açıklığın incelenmesi çağdaş kombinatoriğin büyük bir bölümünü oluşturur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $K_6$ çizgesinin ayrıtlarının iki renkle her boyanışında tek renkli bir üçgen bulunduğunu ispatlamak ve $K_5$ için böyle bir üçgeni olmayan bir boyama vermek;
- $R(s, t)$ Ramsey sayılarının tanımını söylemek, var olduklarını ispatlamak ve onları $R(s, t) \le R(s - 1, t) + R(s, t - 1)$ ile binom katsayılarıyla sınırlamak;
- argümanı daha fazla renge genişletmek ve $R(3, 3, 3)$ sayısını sınırlamak;
- Erdős'ün $R(k, k) > 2^{k/2}$ alt sınırını boyamaları sayarak ispatlamak;
- Schur'un $x + y = z$ denklemi üzerindeki teoremini Ramsey teoreminden ispatlamak;
- ikililer için sonsuz Ramsey teoremini ispatlamak ve onu monoton alt dizilerle ilişkilendirmek;
- geri izlemeli bir programla iyi boyamalar aramak.

## Ön koşullar

Bölüm 4'ten güvercin yuvası ilkesini genel biçimiyle (@thm:pigeonhole-general) ve sonsuz biçimiyle (@thm:pigeonhole-infinite) bilmeniz gerekir. Ayrıca Pascal kuralıyla birlikte [[binomial-coefficient|binom katsayıları]] gerekir (@def:binomial-coefficient, @thm:choose-counts-subsets). Bölüm 9'dan [[simple-graph|çizgeler]], [[complete-graph|tam çizgeler]] (@def:graph-complete-path-cycle) ve tümleyenler (@def:complement-graph) gerekir. Bölüm 13'ten [[clique|klikler]] ve [[independent-set|bağımsız kümeler]] (@def:col-clique-independent) gerekir. Kısım 4, çarpma ilkesini (@thm:product-rule) ve $\binom{n}{k} \le n^k / k!$ sınırını kullanır. Kısım 6, örnek olarak @prop:pig-infinite-monotone içindeki monoton alt dizileri kullanır.
