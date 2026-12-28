---
title: "Örneklem oranının yayılımı"
source: content/S22-statistics/08-sampling-distributions/03-sdi-proportion.md
source_hash: "106eb201"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 2'deki simülasyon, $\hat{p}$ değerinin $p$ çevresinde toplandığını ve dört kat büyük bir örneklemin yayılımı yarıya indirdiğini gösterdi. Bu kısımda bu iki sonucu ispatlıyoruz. Aracımız, bağımsız rastgele değişkenlerin toplamının varyansı için bir kuraldır.

S21'den hatırlayın: beklenen değeri $\mu = E(X)$ olan bir $X$ rastgele değişkeninin varyansı $\operatorname{Var}(X) = E\big((X - \mu)^2\big)$, standart sapması $\sqrt{\operatorname{Var}(X)}$ olur. $c$ bir sayı ise $cX$ değişkeninin beklenen değeri $c\mu$ olur, dolayısıyla $\operatorname{Var}(cX) = E\big((cX - c\mu)^2\big) = c^2\operatorname{Var}(X)$.

## Bağımsız rastgele değişkenler

::: definition def:sdi-independent (Bağımsız rastgele değişkenler)
Aynı örnek uzay üzerindeki $X_1, X_2, \ldots, X_n$ rastgele değişkenleri bütün $a_1, a_2, \ldots, a_n$ değerleri için aşağıdaki eşitliği sağlıyorsa bunlara **bağımsız rastgele değişkenler** denir:
$$ P(X_1 = a_1 \text{ ve } X_2 = a_2 \text{ ve } \ldots \text{ ve } X_n = a_n) = P(X_1 = a_1)P(X_2 = a_2) \cdots P(X_n = a_n) . $$
:::

Yerine koyarak çekilen bir örneklemde $i$. çekiliş özelliği taşıyorsa $X_i$ değişkeni 1, taşımıyorsa 0 olsun. Çekilişler bağımsız denemelerdir, dolayısıyla “$X_1 = a_1$”, ..., “$X_n = a_n$” olayları bağımsızdır ve $X_1, \ldots, X_n$ bağımsız rastgele değişkenlerdir. Aynısı her türden $n$ çekilişin değerleri için de geçerlidir. Örneğin yerine koyarak rastgele çekilen $n$ elmanın kütleleri bunun bir örneğidir.

$X_1, \ldots, X_n$ bağımsızsa bunlardan herhangi ikisi de bağımsızdır. $X_1$ ve $X_2$ için tanımdaki eşitliği bütün $a_3, \ldots, a_n$ değerleri üzerinden toplayın. Sol tarafta $P(X_1 = a_1 \text{ ve } X_2 = a_2)$ elde ederiz, çünkü $(a_3, \ldots, a_n)$ değerlerinin farklı seçimlerine ait olaylar çakışmaz ve birlikte “$X_1 = a_1$ ve $X_2 = a_2$” olayını kaplar. Sağ tarafta her $\sum_{a} P(X_i = a)$ toplamı 1'dir ve $P(X_1 = a_1)P(X_2 = a_2)$ elde ederiz.

::: lemma lem:sdi-product (Bir çarpımın beklenen değeri)
$X$ ve $Y$ sonlu sayıda değer alan bağımsız rastgele değişkenler ise $E(XY) = E(X)E(Y)$ olur.
:::

::: proof
Örnek uzayın çıktılarını $(X, Y) = (a, b)$ değer çiftine göre gruplayın. $(a, b)$ çiftinin grubunda $XY$ çarpımı $ab$ değerini alır ve grubun olasılığı $P(X = a \text{ ve } Y = b)$ olur. Böylece şu eşitlik geçerlidir:
$$ E(XY) = \sum_{a}\sum_{b} ab \, P(X = a \text{ ve } Y = b) = \sum_{a}\sum_{b} a P(X = a) \cdot b P(Y = b) . $$
Çift toplam, $\left(\sum_a aP(X = a)\right)\left(\sum_b bP(Y = b)\right) = E(X)E(Y)$ çarpımına eşittir.
:::

::: theorem thm:sdi-variance-sum (Bir toplamın varyansı)
$X_1, X_2, \ldots, X_n$ sonlu sayıda değer alan bağımsız rastgele değişkenler ise şu eşitlik geçerlidir:
$$ \operatorname{Var}(X_1 + X_2 + \cdots + X_n) = \operatorname{Var}(X_1) + \operatorname{Var}(X_2) + \cdots + \operatorname{Var}(X_n) . $$
:::

::: proof
$\mu_i = E(X_i)$ ve $D_i = X_i - \mu_i$ olsun. Böylece $E(D_i) = 0$ ve $E(D_i^2) = \operatorname{Var}(X_i)$ olur. Beklenen değerin doğrusallığı gereğince $S = X_1 + \cdots + X_n$ toplamı için $E(S) = \mu_1 + \cdots + \mu_n$ olur, dolayısıyla $S - E(S) = D_1 + \cdots + D_n$ olur. Kareyi açın:
$$ (D_1 + \cdots + D_n)^2 = \sum_{i} D_i^2 + \sum_{i \ne j} D_iD_j . $$
$i \ne j$ için $D_i$ ve $D_j$ değişkenleri bağımsızdır, çünkü ancak ve ancak $X_i = a$ ise $D_i = a - \mu_i$ olur ve $X_i$ ile $X_j$ bağımsızdır. @lem:sdi-product gereğince $E(D_iD_j) = E(D_i)E(D_j) = 0$ olur. Böylece beklenen değerin doğrusallığından şu eşitlik çıkar:
$$ \operatorname{Var}(S) = E\big((S - E(S))^2\big) = \sum_i E(D_i^2) + 0 = \sum_i \operatorname{Var}(X_i) . $$
:::

Bağımsız olmayan değişkenlerin toplamında bu kural geçersizdir. $X$, hilesiz bir madenî paranın bir atışındaki tura sayısı olsun ve $Y = X$ alalım. O zaman $\operatorname{Var}(X + Y) = \operatorname{Var}(2X) = 4\operatorname{Var}(X)$ olur, $2\operatorname{Var}(X)$ olmaz.

## Binom dağılımı ve örneklem oranı

::: corollary cor:sdi-binomial (Binom dağılımının ortalaması ve varyansı)
$X$, $n$ ve $p$ parametreli binom dağılımına uyuyorsa $E(X) = np$ ve $\operatorname{Var}(X) = np(1 - p)$ olur.
:::

::: proof
$X = X_1 + \cdots + X_n$ yazın. Burada $X_i$, $i$. deneme başarılıysa 1, başarısızsa 0 olur. Her $X_i$ için $E(X_i) = 1 \cdot p + 0 \cdot (1 - p) = p$ olur. $X_i^2 = X_i$ olduğundan $E(X_i^2) = p$ olur, dolayısıyla $\operatorname{Var}(X_i) = E(X_i^2) - E(X_i)^2 = p - p^2 = p(1 - p)$ elde edilir. Denemeler bağımsızdır, bu yüzden $X_i$ değişkenleri de bağımsızdır. Beklenen değerin doğrusallığı $E(X) = np$ sonucunu, @thm:sdi-variance-sum ise $\operatorname{Var}(X) = np(1 - p)$ sonucunu verir.
:::

::: theorem thm:sdi-proportion (Bir örneklem oranının merkezi ve yayılımı)
$\hat{p}$, oranı $p$ olan bir evrenden yerine koyarak çekilen $n$ büyüklüğündeki bir rastgele örneklemin örneklem oranı olsun. O zaman şunlar doğrudur:
$$ E(\hat{p}) = p \quad \text{ve} \quad \text{standart sapma (} \hat{p} \text{ için): } \sqrt{\frac{p(1 - p)}{n}} . $$
:::

::: proof
Kısım 1'de gördüğümüz gibi $\hat{p} = \frac{X}{n}$ olur ve $X$, $n$ ve $p$ parametreli binom dağılımına uyar. @cor:sdi-binomial gereğince $E(\hat{p}) = \frac{np}{n} = p$ olur ve şu eşitlik geçerlidir:
$$ \operatorname{Var}(\hat{p}) = \frac{1}{n^2}\operatorname{Var}(X) = \frac{np(1 - p)}{n^2} = \frac{p(1 - p)}{n} . $$
Standart sapma, varyansın karekökü olur.
:::

Teoremin ilk sonucu, $\hat{p}$ değerinin yansız olduğunu söyler: bütün örneklemler üzerinden ortalamada hedefi tutturur. İkinci sonuç, tek bir örneklemin hedeften genellikle ne kadar uzak olduğunu ölçer.

::: definition def:sdi-standard-error (Standart hata)
Bir istatistiğin **standart hata**sı, onun örnekleme dağılımının standart sapmasıdır. Bunu $\operatorname{SE}$ ile yazarız. @thm:sdi-proportion gereğince $\operatorname{SE}(\hat{p}) = \sqrt{\frac{p(1 - p)}{n}}$ olur.
:::

::: example ex:sdi-se-school (Yine okul)
$p = 0.4$ ve $n = 25$ için $\operatorname{SE}(\hat{p}) = \sqrt{\frac{0.4 \cdot 0.6}{25}} = \sqrt{0.0096} \approx 0.098$ olur. $n = 100$ için $\operatorname{SE}(\hat{p}) = \sqrt{0.0024} \approx 0.049$ olur. Kısım 2'deki simülasyonun standart sapmaları 0.095 ve 0.049'du; bunlar bu değerlere yakındır.
:::

## Karekök kuralı

::: proposition prop:sdi-square-root (Karekök kuralı)
Sabit bir $p$ için, $k^2$ kat büyük bir örneklemin standart hatası $k$ kat küçüktür. Özellikle dört kat örneklem, standart hatayı yarıya indirir.
:::

::: proof
$\sqrt{\frac{p(1 - p)}{k^2 n}} = \frac{1}{k}\sqrt{\frac{p(1 - p)}{n}}$.
:::

@fig:sdi-sqrt kuralı $p = 0.5$ için gösteriyor. Bir örneklemin ilk birkaç yüz kişisi hatayı çok küçültür. Bundan sonra her yeni adım daha pahalıdır: hatayı 0.025'ten 0.0125'e indirmek için bir anketin 1200 kişiye daha sorması gerekir.

::: figure fig:sdi-sqrt {fig=s22-sdi-sqrt width=1}
$p = 0.5$ için $\hat{p}$ değerinin standart hatası, örneklemin büyüklüğü $n$'nin fonksiyonu olarak. $n = 100$'den $n = 400$'e, oradan $n = 1600$'e giderken hata 0.05'ten 0.025'e, oradan 0.0125'e düşer.
:::

::: example ex:sdi-poll-se (Bir anketin hatası)
Bir anket $n = 1000$ seçmene soruyor ve gerçek oran 0.5'e yakın. O zaman $\operatorname{SE}(\hat{p}) \approx \sqrt{\frac{0.25}{1000}} \approx 0.0158$ olur, yani yaklaşık 1.6 yüzde puan. $p(1 - p)$ çarpanı $p = 0.5$ için en büyüktür, bu yüzden her $p$ için hata en çok yaklaşık 1.6 yüzde puandır.
:::

Formülün neyi içermediğine dikkat edin: evrenin büyüklüğünü. 1000 seçmenden oluşan bir rastgele örneklemin standart hatası, 50 000 seçmenli bir kasabada da 50 milyon seçmenli bir ülkede de aynıdır. Bu, çoğu insanı şaşırtır. Her örneklemin olasılığı $p$ oranına ve $n$'ye bağlıdır, sorulmayan insanların sayısına bağlı değildir.

::: pitfall
İki kat örneklem, hatayı yarıya indirmez. Hatayı $\sqrt{2} \approx 1.41$'e böler. Hatayı yarıya indirmek için dört kat örneklem alın.
:::

::: check chk:sdi-proportion
1. $p = 0.1$ ve $n = 400$ için $\operatorname{SE}(\hat{p})$ değerini bulun.
2. 600 kişilik bir anketin standart hatası yaklaşık 0.02'dir. Standart hatanın yaklaşık 0.01 olması için bir anket kaç kişiye sormalıdır?
3. $X$ ve $Y$ bağımsız olsun ve $\operatorname{Var}(X) = 4$, $\operatorname{Var}(Y) = 9$ olsun. $\operatorname{Var}(X + Y)$ değerini ve $X + Y$ değişkeninin standart sapmasını bulun. $X + Y$ değişkeninin standart sapması $2 + 3$'e eşit midir?
:::
