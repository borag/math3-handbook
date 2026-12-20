---
title: Sayı serileri
source: content/N1-calculus/04-series/index.md
source_hash: "ec98195d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\tfrac12$, sonra $\tfrac14$, sonra $\tfrac18$ toplayın ve böyle sürdürün. On terimden sonra toplam $0.9990234375$ olur ve kaç terim alırsanız alın toplam 1'i geçmez. Şimdi $1$, sonra $\tfrac12$, sonra $\tfrac13$, sonra $\tfrac14$ toplayın. Bu terimler de küçülür, ama toplam dört terimden sonra 2'yi, on bir terimden sonra 3'ü, 12 367 terimden sonra 10'u geçer. @fig:ser-partial-sums içindeki resim, iki ara toplamı birer merdiven olarak çiziyor. Birinci merdiven 1 yüksekliğindeki doğrunun altında düzleşir. İkinci merdiven, basamakları gitgide küçülse de tırmanmayı sürdürür ve her yüksekliği aşar.

::: figure fig:ser-partial-sums {fig=n1-partial-sums width=1}
Merdiven olarak iki serinin $s_n$ kısmi toplamları: $n$ konumundaki basamağın yüksekliği $s_n$'dir ve bir sonraki basamağa çıkış bir sonraki terimdir. (a) $\tfrac12 + \tfrac14 + \tfrac18 + \dots$ için her çıkış, 1'e kalan farkın yarısıdır ve merdiven 1'de düzleşir. (b) $1 + \tfrac12 + \tfrac13 + \dots$ için çıkışlar 0'a küçülür, ama merdiven her yüksekliği aşar.
:::

Sonsuz bir toplamın, biz ona bir anlam vermedikçe anlamı yoktur. Bu bölüm ona resimlerin düşündürdüğü anlamı verir: bir serinin toplamı, eğer varsa, kısmi toplamlarından oluşan merdivenin limitidir. Yani bir seri, kılık değiştirmiş bir dizidir ve Bölüm 2 ile 3'ün araçları ona uygulanır. Bu araçlarla, toplamı hesaplamadan bir serinin yakınsayıp yakınsamadığına karar veren testleri ispatlarız: bildiğimiz bir seriyle karşılaştırma, bir terimin sonrakine oranı ve terimlerin işaretleri. Bir bilgisayarın toplamı verilen bir doğrulukla bulmak için kaç terim toplaması gerektiğini de buluruz. Son iki kısım sıranın önemli olduğunu gösterir. Bazı seriler aynı terimler başka bir sırayla toplandığında farklı bir toplam verir. Hangi serilerin terimlerinin güvenle yeniden sıralanabileceğini ve hangi serilerin güvenle çarpılabileceğini de buluruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir geometrik serinin ve bir teleskopik serinin toplamını hesaplamak, bir serinin yakınsadığını ya da ıraksadığını tanımdan ispatlamak;
- harmonik serinin ıraksadığını ispatlamak ve $\sum 1/n^p$ serisinin hangi $p$ için yakınsadığına karar vermek;
- karşılaştırma, limit karşılaştırma, yoğunlaştırma, oran ve kök testlerini seçmek ve uygulamak;
- alterne seri testini ispatlamak ve bir seriyi verilen doğrulukla toplamak için testin sınırını kullanmak;
- mutlak yakınsaklık ile koşullu yakınsaklık arasındaki farkı açıklamak ve koşullu yakınsak bir seriyi yeniden düzenleyerek başka bir toplam elde etmek;
- iki mutlak yakınsak seriyi Cauchy çarpımıyla çarpmak.

## Ön koşullar

Bölüm 2'den $\varepsilon$ ve $N$ ile bir dizinin limitini (@def:sequence-limit), toplamların ve çarpımların limitleri için kuralları (@thm:limit-algebra) ve $|r| < 1$ için $r^n \to 0$ limitini (@prop:geometric-sequence-limit) bilmeniz gerekir. Bölüm 3'ten tamlık hakkında iki olgu gerekir: sınırlı monoton bir dizi yakınsar (@thm:monotone-convergence) ve bir dizi ancak ve ancak bir Cauchy dizisi ise yakınsar (@thm:cauchy-criterion). Bölüm 1'deki $|x + y| \le |x| + |y|$ üçgen eşitsizliği (@thm:reals-triangle) birçok ispatta kullanılır. $\ln$, $\exp$ ve $\sin$ fonksiyonları yalnızca örneklerde geçer ve her biri işaretlenmiştir; bunları Bölüm 16 tanımlar.
