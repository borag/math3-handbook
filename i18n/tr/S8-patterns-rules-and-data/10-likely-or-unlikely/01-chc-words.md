---
title: Ne kadar olası?
source: content/S8-patterns-rules-and-data/10-likely-or-unlikely/01-chc-words.md
source_hash: "d3288f1b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı şeylerin olması kesindir, bazıları ise hiçbir zaman olamaz. Çoğu şey ikisinin arasındadır. Bir olayın ne kadar olası olduğuna **olasılık** denir. Bir olasılığı beş sözcükle anlatırız.

- *imkânsız*: Hiçbir zaman olamaz. Bir zar atılınca 7 gelmesi.
- *az olası*: Olabilir ama olmamasından daha seyrek olur. Bir zar atılınca 6 gelmesi.
- *yarı yarıya*: Olması da olmaması da aynı derecede olasıdır. Bir madenî para atılınca tura gelmesi.
- *çok olası*: Olmamasından daha sık olur. Bir zar atılınca 6'dan küçük bir sayı gelmesi.
- *kesin*: Her zaman olur. Bir zar atılınca 1'den 6'ya kadar bir sayı gelmesi.

Beş sözcüğü, @fig:chc-line içindeki gibi bir olasılık çizgisinin üzerine koyabiliriz. İmkânsız bir uçtadır, kesin öbür uçtadır, yarı yarıya ise ortadadır.

::: figure fig:chc-line {fig=s8-chc-line width=1}
Olasılık çizgisi. A: bir zar atılınca 7 gelmesi. B: bir zar atılınca 6 gelmesi. C: bir madenî para atılınca tura gelmesi. D: bir zar atılınca 6'dan küçük bir sayı gelmesi. E: bir zar atılınca 1'den 6'ya kadar bir sayı gelmesi.
:::

::: example ex:chc-place (Çizgiye yerleştirin)
Mai'nin sınıfında 28 öğrenci var. “Öğretmen bir şapkadan bir ad çeker ve bu bir kız adıdır.” Sınıfta 14 kız ve 14 erkek varsa bu yarı yarıyadır. Sınıfta 20 kız varsa çok olasıdır. Sınıfta hiç kız yoksa imkânsızdır.
:::

::: pitfall pit:chc-unlikely (Az olası, imkânsız demek değildir)
Eren art arda iki kez 6 atar ve “Bu imkânsızdı!” der. Bu az olasıydı ama olabilirdi ve oldu. İmkânsız, ne yaparsanız yapın hiçbir zaman olamaz demektir.
:::

::: check chk:chc-words
Her biri için hangi sözcük uygundur: imkânsız, az olası, yarı yarıya, çok olası ya da kesin?

1. Bir madenî para atılınca yazı gelmesi.
2. 9 kırmızı ve 1 mavi pul bulunan bir torbadan kırmızı bir pul çekmek.
3. Haftanın bir gününün Z harfiyle başlaması.
4. Bir zar atılınca 1 gelmesi.
:::
