---
title: Kuyruksuz bir ortalama
source: content/P7-mathematical-statistics/05-m-estimators/10-mzes-heavy-tails.md
source_hash: "1b232a94"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bazen dağılımın $\mu$ ortalaması sorunun kendisidir, örneğin bir sigortacının ortalama kaybı. Yalnızca $\sigma^2$ varyansının sonlu olduğunu bildiğimizi varsayalım. Chebyshev eşitsizliği gereğince $\bar X$'in hatası, en az $1 - \delta$ olasılıkla, en çok $\sigma / \sqrt{n \delta}$'dır. Bu dağılımlar sınıfında bu sınırın mertebesi iyileştirilemez (@exr:mzes-mean-tail). $\delta = 0.001$ için $1/\sqrt \delta$ çarpanı $32$'dir. Normal veri için yaklaşık $3.3$ olurdu.

## Ortalamaların ortancası

$n = K b$ olsun. Veriyi, değerlerine bağlı olmayan bir biçimde, büyüklüğü $b$ olan $K$ bloğa bölün. $K$ blok ortalamasının ortancasına **ortalamaların ortancası** (median of means) denir. Çift sayı olan $K$ için bu, ortadaki ikisinin ortalamasıdır.

::: theorem thm:mzes-median-of-means (Ortalamaların ortancasının hatası) {lean="none: Mathlib has Hoeffding's inequality, but not this estimator"}
$X_1, \ldots, X_n$ bağımsız ve aynı dağılımlı olsun, ortalamaları $\mu$ ve varyansları $\sigma^2 < \infty$ olsun ve $n$, $K$'nin bir katı olsun. En az $1 - e^{-K/8}$ olasılıkla, $K$ blokla alınan $\hat\mu$ ortalamaların ortancası $\lvert \hat\mu - \mu \rvert \le 2 \sigma \sqrt{K/n}$ eşitsizliğini sağlar.
:::

::: proof
Her blok ortalamasının varyansı $\sigma^2 K / n$'dir. Ortalamasının $\mu$'den farkı $2 \sigma \sqrt{K/n}$'den fazla olan bir bloğa kötü deyin. Chebyshev eşitsizliği gereğince bunun olasılığı en çok $\frac14$'tür. $\frac K2$'den az blok kötüyse, blok ortalamalarının yarıdan fazlası $\mu$ çevresindeki aralıktadır. Demek ki ortadaki de, ya da çift sayı olan $K$ için ortadaki ikisi de oradadır. Dolayısıyla bir hata için en az $\frac K2$ kötü blok gerekir. Bunların sayısı, $[0, 1]$'de değer alan $K$ bağımsız değişkenin toplamıdır ve bu toplamın ortalaması en çok $\frac K4$'tür. Hoeffding eşitsizliği (@thm:hoeffding) gereğince en az $\frac K4 + \frac K4$ olan bir değerin olasılığı en çok $\exp(-2 K (\frac14)^2) = e^{-K/8}$'dir.
:::

Verilen bir $\delta$ için $K$'yi $8 \ln \frac1\delta$ yakınında alın. O zaman sınır yaklaşık $5.7 \, \sigma \sqrt{\ln(1/\delta)/n}$'dir; normal veride olduğu gibi bir logaritmanın karekökünü içerir. Ama $\delta$'yı kestirimi hesaplamadan önce seçmeliyiz.

::: example ex:mzes-mom (0.999 olasılık)
$n = 1008$ ve $K = 56$ olsun, bir blokta $18$ değer vardır. O zaman $e^{-7} < 0.001$'dir ve hata, en az $0.999$ olasılıkla, en çok $2 \sigma \sqrt{56/1008} = 0.471 \sigma$'dır. Örneklem ortalaması için Chebyshev eşitsizliği aynı olasılıkla $0.996 \sigma$ verir. Normal veri için $0.104 \sigma$ olurdu. @fig:mzes-median-of-means bir simülasyonu gösterir.
:::

::: figure fig:mzes-median-of-means {fig=p7-mzes-median-of-means width=0.8}
$n = 1008$ olan $200\,000$ simüle edilmiş örneklemden, hatanın $t \sigma$'dan büyük olma olasılığı. Değerler, işareti rastgele ve $U$, $(0, 1)$ üzerinde düzgün olmak üzere $\pm U^{-0.4}$'tür. Varyansları $5$'tir ve dağılımlarının kuyrukları ağırdır. Düz çizgili eğri ortalama, kesikli eğri ise $56$ blok ortalamasının ortancasıdır. Nokta, @ex:mzes-mom içindeki sınırdır.
:::

## Daha iyi sabitler ve çok boyut

Bu başlık altındaki sonuçlar, kaynaklarından alınarak, ispatsız olarak ifade edilmiştir. **Catoni kestiricisi** (Catoni's estimator), $-\ln(1 - u + \frac{u^2}{2}) \le \psi(u) \le \ln(1 + u + \frac{u^2}{2})$ olan azalmayan bir $\psi$ için $\sum_i \psi(\alpha (x_i - \theta))$'nın bir sıfırıdır. Bilinen bir $\sigma^2$ varyansı, $\delta$'ya bağlı uygun bir $\alpha$ ve $n > 2 \ln \frac2\delta$ için hatası, en az $1 - \delta$ olasılıkla, en çok $\sigma \sqrt{2 \ln(2/\delta) / (n - 2 \ln(2/\delta))}$'dır [@catoni2012]. $n = 1008$ ve $\delta = 0.001$ için bu $0.124 \sigma$'dır. Jasper Lee ve Paul Valiant'ın, verilen $\delta$ ve $n$ için, varyansa ihtiyaç duymayan bir kestiricisi vardır. Hatası, en az $1 - \delta$ olasılıkla, en çok $(1 + o(1)) \, \sigma \sqrt{2 \ln(1/\delta)/n}$'dir; burada $\delta \to 0$ ve $\ln(1/\delta)/n \to 0$ iken $o(1) \to 0$'dır. $\sqrt 2$ sabiti daha küçük olamaz [@leevaliant2022]. $\sqrt 2$ yerine konan her $L$ sabiti için, $n$'ye bağlı olmayan ve şu özelliği taşıyan bir $\delta_L > 0$ vardır: hiçbir kestirici, tek başına, $\delta_L$ ile $1$ arasındaki bütün $\delta$'lar ve varyansı sonlu olan bütün dağılımlar için $L \sigma \sqrt{(1 + \ln(1/\delta))/n}$ hata sınırını sağlamaz [@devroye2016].

Çok boyutta veri, kovaryans matrisi $\Sigma$ olmak üzere $\mathbb{R}^d$'de olsun ve $\lambda$, $\Sigma$'nın en büyük özdeğeri olsun. Gábor Lugosi ve Shahar Mendelson, verilen bir $\delta$ için, blok ortalamalarından elde edilen ve hatası, en az $1 - \delta$ olasılıkla, en çok $\sqrt{\operatorname{tr} \Sigma / n} + \sqrt{\lambda \ln(2/\delta) / n}$'nin bir sabit katı olan bir kestirici anlatır [@lugosimendelson2019]. Bu, normal veri için ortalamanın hatasının mertebesidir. Verinin $\varepsilon$ kadarlık bir payı yanlışsa, ortancalar vektörünün hatası en kötü durumda $\sqrt d$ ile birlikte büyür. İki grup, hataları çok daha küçük olan hızlı algoritmalar buldu. Biri, $\mu$'sü ve $\Sigma$'sı bilinmeyen normal veriyi ele alır ve polinom zamanda bir normal dağılım bulur. Büyük $n$ için bunun gerçek dağılıma $d_{TV}$ uzaklığı, $d$ çarpanı olmadan, $\varepsilon \, (\ln \frac1\varepsilon)^{3/2}$ mertebesindedir [@diakonikolas2019]. Ötekinin yalnızca sınırlı dördüncü momentlere ihtiyacı vardır ve hatasında $\sqrt{\ln d}$ çarpanı bulunur [@lairaovempala2016].

::: check chk:mzes-heavy-tails
1. Bu sırayla $1, 3, 10, 20, 5, 7$ verileri için $K = 3$ ile ortalamaların ortancasını hesaplayın.
2. $n = 1008$ ve $\delta = 0.01$ için hangi $K$'yi alırdınız ve hata için sınır nedir?
3. Bloklar neden değerlere bağlı olmamalıdır? Sıralanmış verinin bloklarını düşünün.
:::
