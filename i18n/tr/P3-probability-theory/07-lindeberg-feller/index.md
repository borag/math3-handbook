---
title: Lindeberg-Feller teoremi ve akrabaları
source: content/P3-probability-theory/07-lindeberg-feller/index.md
source_hash: "ae0f3e92"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$1000$ kartlık bir desteyi karıştırın ve karıştırmanın devirlerini izleyin: $1$ numaralı kart, $\pi(1)$ numaralı kartın yerine gider. O kart, $\pi(\pi(1))$ numaralı kartın yerine gider ve yol kapanana kadar böyle sürer. Rastgele bir karıştırmanın kaç devri vardır? Bu bölümün Go programı, tohum $1$ ile $20\,000$ kez karıştırır ve ortalamayı $7.4850$ bulur. Kesin ortalama $H_{1000} = 7.4855$ harmonik sayısıdır ve standart sapma $2.4169$'dur. Devir sayısı $1000$ bağımsız gösterge değişkeninin toplamıdır, ama bunların dağılımı aynı değildir: $k$. gösterge $1/k$ olasılıkla $1$ olur. Yine de @fig:lind-opening içindeki resim, devir sayısının dağılımının normal dağılıma yakın olduğunu gösteriyor.

::: figure fig:lind-opening {fig=p3-lind-opening width=1.0 panels=2}
$n$ elemanlı düzgün rastgele bir permütasyonun devir sayısı $K_n$. (a) $K_{1000}$'in kesin dağılımı (çubuklar) ve ortalaması aynı ($7.4855$), standart sapması aynı ($2.4169$) olan normal yoğunluk. (b) $\sup_x \lvert \mathbb{P}(K_n \le x) - \Phi((x - H_n)/s_n) \rvert$ uzaklığı (noktalar), $\log_{10} n$ değerine karşı, ve @sec:lind-berry-esseen içindeki $\rho_n = \sum_k \mathbb{E}\lvert I_k - 1/k \rvert^3 / s_n^3$ oranı (daireler). İkisi de $1/\sqrt{\log n}$ gibi yavaş yavaş düşer.
:::

Bölüm 6'daki merkezî limit teoremi, terimlerin aynı dağılıma sahip olmasını ister. Bu bölüm o koşulu kaldırır. Lindeberg koşulu, hiçbir terimin tek başına varyansın sabit bir payını taşımadığını söyler ve bu koşul altında standartlaştırılmış toplam normal dağılıma yakındır. Feller, her terim küçükken koşulun aynı zamanda gerekli olduğunu ispatladı. İki ispat veriyoruz: biri karakteristik fonksiyonlarla, diğeri Lindeberg'in kendi ispatı; bu ispat terimleri birer birer normal terimlerle değiştirir.

Sonra üç yöne gidiyoruz. Gauss vektörleri ve $\mathbb{R}^d$ içindeki merkezî limit teoremi, P1'in ispatsız verdiği Pearson ki-kare istatistiğinin dağılımını verir. Berry-Esseen teoremi, normal yaklaşımın hatasını $3\rho/(\sigma^3 \sqrt{n})$ ile sınırlar ve bunu bir düzleştirme eşitsizliğiyle ispatlıyoruz. Son olarak, varyans sonsuz olduğunda Pareto değişkenlerinin toplamları $n^{1/\alpha}$ ölçeğini ister ve kararlı dağılımlara yakınsar.

Go örnekleri, bağımsız gösterge değişkenlerinin toplamlarının kesin dağılımlarını, kesikli dağılımlardan oluşan üçgensel diziler için Lindeberg toplamlarını ve kafes dağılımları ile normal dağılım arasındaki kesin uzaklıkları hesaplar. Go'nun `rand.New(rand.NewPCG(s, 2026))` üreteci için bir $s$ tohumu verirler. Şekil programları numpy üretecini kullanır, bu yüzden örnekleri Go örneklerinden farklıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- farklı dağılımlara sahip bağımsız terimlerin toplamını üçgensel bir dizinin satırı olarak yazmak ve Lindeberg toplamı $L_n(\varepsilon)$'u hesaplamak;
- Lindeberg-Feller teoremini karakteristik fonksiyonlarla ispatlamak ve Lindeberg'in değiştirme ispatını vermek;
- merkezî limit teoreminin devirler, rekorlar, ağırlıklı işaretler ve tek büyük terimli diziler için geçerli olup olmadığına karar vermek;
- Gauss vektörleriyle karakteristik fonksiyonları üzerinden çalışmak ve $\mathbb{R}^d$ içindeki merkezî limit teoremini ispatlamak;
- Pearson istatistiğinin $k - 1$ serbestlik dereceli ki-kare dağılımına yakınsadığını ispatlamak;
- Berry-Esseen sınırını açık bir sabitle ispatlamak ve binom dağılımı için kesin hatayı hesaplamak;
- simetrik kararlı dağılımları tanımak ve Pareto değişkenlerinin toplamlarının bunlara yakınsadığını ispatlamak.

## Ön koşullar

P1'den merkezî limit teoremini ve Berry-Esseen sınırını önerme olarak (Bölüm 11) ve ki-kare istatistiğini (Bölüm 13) bilmeniz gerekir. D1'den bir permütasyonun devirlerini ve birinci tür Stirling sayılarını (Bölüm 8) bilmeniz gerekir. A1'den simetrik matrisleri, spektral teoremi ve ortogonal izdüşümleri (Bölüm 10 ve 12) bilmeniz gerekir. Bölüm 5'ten zayıf yakınsaklığı ve sürekli dönüşüm teoremini, Bölüm 6'dan karakteristik fonksiyonlar için bütün araçları bilmeniz gerekir.
