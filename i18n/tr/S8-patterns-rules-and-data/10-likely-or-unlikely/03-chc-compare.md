---
title: Hangi torba daha iyi?
source: content/S8-patterns-rules-and-data/10-likely-or-unlikely/03-chc-compare.md
source_hash: "5e9656f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim ve Eren yeni bir oyun oynuyor. Bir torbadan bakmadan bir pul çekiyorsunuz ve pul kırmızıysa kazanıyorsunuz. @fig:chc-bags iki torbayı gösteriyor. Hangi torba size daha iyi bir olabilirlik verir?

::: figure fig:chc-bags {fig=s8-chc-bags width=0.8}
İki pul torbası. (a) A torbasında 2 kırmızı ve 3 mavi pul var. (b) B torbasında 3 kırmızı ve 7 mavi pul var.
:::

Eren, daha çok kırmızı pul olduğu için B torbasını seçiyor. Ama B torbasında mavi pul de çok daha fazla. Her pul bir yoldur ve bütün yollar eş olasılıklıdır. A torbasında kırmızı çekme olabilirliği 5'te 2, B torbasında 10'da 3'tür.

$\frac{2}{5}$ ile $\frac{3}{10}$ kesirlerini karşılaştırmak için onları @sec:common-denominator kısmında yaptığımız gibi aynı paydayla yazın: $\frac{2}{5} = \frac{4}{10}$. Şimdi $\frac{4}{10}$, $\frac{3}{10}$'ten büyüktür, bu yüzden A torbası daha iyi bir olabilirlik verir.

::: pitfall pit:chc-more-red (Daha fazla kırmızı her zaman daha iyi değildir)
Kırmızı pul sayısı tek başına olabilirliği söylemez. Bütün pulların sayısını da bilmeniz gerekir. İçinde yalnızca 1 kırmızı pul olan bir torba kazancı kesin yapar. 50 kırmızı ve 50 mavi pullu bir torba ise yalnızca yarı yarıya bir olabilirlik verir.
:::

::: example ex:chc-not-red (Olayın gerçekleşmeme olabilirliği)
A torbasında kırmızı olmayan bir pul çekme olabilirliği nedir? Kırmızı olmayan pullar 3 mavi puldur, bu yüzden olabilirlik 5'te 3'tür. Kırmızı çekme olabilirliği olan 5'te 2 ile kırmızı çekmeme olabilirliği olan 5'te 3 toplanınca 5'te 5 eder, bu da 1'dir. Bir şey ya olur ya olmaz, bu yüzden iki olabilirliğin toplamı her zaman 1'dir.
:::

::: check chk:chc-compare
1. C torbasında 1 kırmızı ve 3 mavi pul var. D torbasında 2 kırmızı ve 4 mavi pul var. Hangi torba kırmızı için daha iyi bir olabilirlik verir?
2. Yarın yağmur yağma olabilirliği $\frac{3}{10}$'tür. Yağmur yağmama olabilirliği nedir?
3. Kırmızı çekme olabilirliğini yarı yarıya yapmak için 4 kırmızı pullu bir torbaya kaç mavi pul eklemelisiniz?
:::
