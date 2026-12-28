---
title: Fazla iyi görünen bir kestirici
source: content/P7-mathematical-statistics/12-convolution-theorem/01-cvlm-opening.md
source_hash: "cc19596f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Büyük $n$ için, normal bir örneklemin ortalaması $\theta$'nın en iyi kestiricisi midir? Bu soru dikkat ister.

## Hodges kestiricisi

$X_1, \ldots, X_n$ bağımsız ve dağılımları $N(\theta, 1)$ olsun. $\bar X$ ortalaması küçükse **Hodges kestiricisi** (Hodges's estimator) onu $0$'a değiştirir:
$$ T_n = \begin{cases} \bar X & \text{eğer } \lvert \bar X \rvert \ge n^{-1/4} , \\ 0 & \text{eğer } \lvert \bar X \rvert < n^{-1/4} . \end{cases} $$ {#eq:cvlm-hodges}

$\sqrt n \, (\bar X - \theta)$ sayısının dağılımı $N(0, 1)$'dir. Demek ki $n^{-1/4}$ kesim noktası olağan hatadan çok daha büyüktür.

- $\theta = 0$ ise $\lvert \bar X \rvert < n^{-1/4}$, $\lvert \sqrt n \bar X \rvert < n^{1/4}$ demektir. Bunun olasılığı $1$'e gider, dolayısıyla olasılıkta $\sqrt n \, T_n \to 0$ olur.
- $\theta \ne 0$ ise $\lvert \bar X \rvert < n^{-1/4}$ olasılığı $0$'a gider. Demek ki ortalama için olduğu gibi $\sqrt n \, (T_n - \theta) \Rightarrow N(0, 1)$ olur.

$\theta = 0$'da limit dağılımı, $0$ noktasındaki $1$ kütlesidir. $\theta$, bilgisi $I(\theta)$ olan bir parametre olsun. $\sqrt n \, (T_n - \theta_0)$'ın $\theta_0$ altında, kare ortalaması $I(\theta_0)^{-1}$'den küçük olan bir limit dağılımı varsa $T_n$'ye $\theta_0$'da bir **süper etkin kestirici** (superefficient estimator) denir. $I(\theta_0)^{-1}$, Bölüm 5'in koşulları altında [[maximum-likelihood-estimator|en çok olabilirlik kestiricisinin]] limit dağılımındaki varyanstır. Burada $I(\theta) = 1$'dir ve $T_n$, $0$'da süper etkindir.

Demek ki şu iddia yanlıştır: “$\sqrt n \, (T_n - \theta)$'nın her $\theta$ için normal bir limit dağılımı varsa varyansı her $\theta$ için en az $I(\theta)^{-1}$'dir”.

## Bedel

Şimdi $n$'yi sabitleyin ve bütün $\theta$'lara bakın. Ortalama için her yerde $n E_\theta (\bar X - \theta)^2 = 1$'dir. $T_n$ için bu sayının kesin bir formülü vardır (@prop:cvlm-hodges) ve @fig:cvlm-hodges onu gösterir. $0$'da küçük, kesim noktasının yakınında büyüktür:

| $n$ | $n^{-1/4}$ kesim noktası | $\theta = 0$'da $n E T_n^2$ | en büyük $n E_\theta (T_n - \theta)^2$ | bulunduğu $\theta$ |
| --- | --- | --- | --- | --- |
| $100$ | $0.316$ | $0.0186$ | $5.58$ | $0.297$ |
| $400$ | $0.224$ | $0.0002$ | $11.4$ | $0.199$ |
| $10\,000$ | $0.100$ | $0.0000$ | $68.9$ | $0.088$ |
| $1\,000\,000$ | $0.032$ | $0.0000$ | $858$ | $0.030$ |

$\theta$ kesim noktasından biraz küçükse kestirici sık sık $0$'dır ve o zaman $\theta$'yı neredeyse $n^{-1/4}$ kadar ıskalar. $n$ büyüdükçe kötü yer $0$'a doğru gider. Sabit tek bir $\theta$ için alınan limit onu görmez.

## Sormanın iki yolu

“Hiçbir şey ortalamadan daha iyi değildir” diyen bir teorem, kestiricileri bütün $\theta_0 + h/\sqrt n$ parametrelerinde birlikte karşılaştırmalıdır. Bunun iki yolu vardır:

- *Yasaklamak.* Yalnızca, ölçeklenmiş hatasının limit dağılımı her $h$ için aynı olan kestiricileri kabul ederiz. Hodges kestiricisi bu türden değildir. Evrişim teoremi bütün limit dağılımlarının biçimini verir.
- *En kötü durumu almak.* Bütün kestiricileri kabul ederiz ve birkaç $h$ üzerindeki en büyük riske bakarız. Yerel asimptotik minimaks teoremi onu alttan sınırlar.

@fig:cvlm-chain iki teoreme giden yolu gösterir.

::: figure fig:cvlm-chain {fig=p7-cvlm-chain width=0.95}
Kalın çerçeveler içinde duran iki ana teoremin ispatları. Bir ok, ikinci sonucun ispatının birincisini kullandığını söyler. Sayılar kısımların numaralarıdır. Bölüm 10'un sonuçları boyalıdır.
:::

::: check chk:cvlm-opening
1. $n = 100$ için ortalama $0.31$'dir. $T_n$ nedir? $\bar X = 0.32$ için nedir?
2. Kesim noktasını $n^{-1/2}$ yapın. $\theta = 0$'da olasılıkta $\sqrt n \, T_n \to 0$ olur mu?
3. Her zaman $5$ diyen kestirici bir $\theta$'da süper etkin midir?
:::
