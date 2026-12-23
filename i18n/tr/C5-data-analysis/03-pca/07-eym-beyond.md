---
title: "Temel bileşenlerin ötesi"
source: content/C5-data-analysis/03-pca/07-eym-beyond.md
source_hash: "984d3588"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, yöntemin üç kullanımını ve sınırını gösterir. Biplot, satırları ve değişkenleri tek bir resimde çizer. Olasılıksal model, temel bileşenleri olabilirliği olan istatistiksel bir modele dönüştürür. Bir aykırı değer ise tek bir kötü satırın bileşenleri ne kadar uzağa taşıyabildiğini gösterir.

## Biplot

$Z$, bu ciltteki Bölüm 1'in standartlaştırılmış penguenleri olsun; bu, sütunlarının ortalaması 0 ve varyansı 1 olan $342 \times 4$ boyutlu bir matristir. $Z = U \Sigma V^{\mathsf T}$ onun indirgenmiş tekil değer ayrışımı ve $\lambda_j = \sigma_j^2 / 341$ olsun. @thm:eym-mirsky-approximation gereğince rankı 2 olan en iyi yaklaşım $U_2 \Sigma_2 V_2^{\mathsf T}$'dir ve onu iki çarpana ayırırız:
$$ Z \approx G H^{\mathsf T} , \qquad G = \sqrt{n - 1} \, U_2 , \qquad H = V_2 \Lambda_2^{1/2} , $$ {#eq:eym-biplot}
burada $\Lambda_2 = \operatorname{diag}(\lambda_1, \lambda_2)$'dir. $G$'nin $i$. satırı $g_i = (z_{i1} / \sqrt{\lambda_1}, z_{i2} / \sqrt{\lambda_2})$, yani varyansı 1 olacak biçimde ölçeklenmiş iki skordur. $H$'nin $j$. satırı $h_j = (\sqrt{\lambda_1} v_{j1}, \sqrt{\lambda_2} v_{j2})$, yani ölçeklenmiş yüklerdir.

Bir **biplot**, $n$ tane $g_i$ noktasını ve $p$ tane $h_j$ okunu tek bir düzlemde çizer. K. Gabriel onu 1971'de tanıttı [@gabriel1971]. $g_i^{\mathsf T} h_j$ iç çarpımı, $j$ değişkeninin $i$. satırdaki standartlaştırılmış $z_{ij}$ değerine yaklaşır. @eq:eym-reconstruction-error gereğince bütün resmin karesel hatası
$$ \lVert Z - G H^{\mathsf T} \rVert_F^2 = (n - 1)(\lambda_3 + \lambda_4) = 161.54 , $$
olur; bu, $\lVert Z \rVert_F^2 = 341 \cdot 4$'ün $\%11.84$'üdür.

$Z^{\mathsf T} Z / (n - 1)$ korelasyon matrisi $R$ olduğundan $H H^{\mathsf T} \approx R$'dir. Her $h_j$'nin uzunluğu en çok 1'dir ve $h_j$, $j$ değişkeninin iki skorla korelasyonlarını tutar. @fig:eym-penguins içinde yüzgeç uzunluğunun ve vücut kütlesinin okları neredeyse çakışır. Bunların 0.870 olan iç çarpımı, 0.871 olan korelasyona yakındır. Gaga ölçümlerinde resim daha kötüdür: iç çarpım $-0.134$, korelasyon ise $-0.235$'tir, çünkü bunların değişiminin büyük bir bölümü atılan bileşenlerdedir.

::: figure fig:eym-penguins {fig=c5-eym-penguins width=0.85}
Standartlaştırılmış 342 penguenin biplotu: her kuş $g_i$'dedir ve her tür için bir işaret vardır; her değişken bir $h_j$ okudur. Yükler, gaga uzunluğu, gaga derinliği, yüzgeç uzunluğu ve vücut kütlesi için $v_1 = (0.455, -0.400, 0.576, 0.548)$ ve $v_2 = (0.597, 0.798, 0.002, 0.084)$'tür. Oklar $(0.755, 0.525)$, $(-0.664, 0.701)$, $(0.956, 0.002)$ ve $(0.910, 0.074)$'tür. İki bileşen varyansın $\%88.16$'sını tutar.
:::

Birinci eksen büyüklüktür: yüzgeç, kütle ve gaga uzunluğu sağı gösterir ve büyük Gentoo kuşları oradadır. İkinci eksen gagadır. Gaga uzunluğu da derinliği de yukarıyı gösterir ve gagaları uzun ve derin olan Chinstrap kuşları üsttedir. Demek ki Kaiser kuralının ve paralel analizin attığı ikinci bileşen bir türü ayırır. $k$ için bir kural bir soruyu cevaplar, bir biplot ise başka bir soruyu cevaplayabilir.

## Olasılıksal temel bileşenler

Temel bileşenler bir modelle değil geometriyle tanımlanır. M. Tipping ve C. Bishop, en çok olabilirlik kestirimi tekil değer ayrışımı olan bir model verdi [@tipping1999].

::: definition def:eym-ppca (Olasılıksal temel bileşenler)
$1 \le q < p$ olsun. $q$ faktörlü **olasılıksal temel bileşenler analizi** (probabilistic principal component analysis) modeli, bir satırın şöyle olduğunu söyler:
$$ x = \mu + W y + \varepsilon , $$ {#eq:eym-ppca}
burada $\mu \in \mathbb{R}^p$, $W \in \mathbb{R}^{p \times q}$, $y \sim N(0, I_q)$ ve $\varepsilon \sim N(0, \sigma^2 I_p)$ bağımsız ve $\sigma^2 > 0$'dır.
:::

::: lean def:eym-ppca
:::

Bu ad çoğu zaman olasılıksal PCA olarak kısaltılır. Modelde $x$, $C = W W^{\mathsf T} + \sigma^2 I_p$ ile $N(\mu, C)$ [[multivariate-normal-distribution|çok değişkenli normal dağılımına]] sahiptir. Burada $C$, P2'deki gibi, satırların dağılımının kovaryans matrisidir. $y$ vektörü $q$ gizli faktörü tutar ve $\varepsilon$ gürültüsünün varyansı her doğrultuda aynıdır. Ortogonal bir $R$ için $W$'nin yerine $W R$ koymak $C$'yi değiştirmez, dolayısıyla yalnızca $W$'nin sütun uzayı kestirilebilir.

::: theorem thm:eym-ppca (Tipping ve Bishop) {lean="none: Mathlib has no maximum likelihood theory for the normal model with the covariance W W^T + sigma^2 I"}
$x_1, \dots, x_n$, @eq:eym-ppca modelinden bağımsız çekilmiş olsun. $S_n = X_c^{\mathsf T} X_c / n$'nin özdeğerleri $\lambda_1 \ge \dots \ge \lambda_p$, ortonormal özvektörleri $v_1, \dots, v_p$ olsun; $\lambda_q > \lambda_{q+1}$ ve $\lambda_{q+1} + \dots + \lambda_p > 0$ olsun, böylece aşağıda $\hat \sigma^2 > 0$ olur. O zaman $(\mu, W, \sigma^2)$'nin bir [[maximum-likelihood-estimator|en çok olabilirlik kestirimi]] şudur:
$$ \hat \mu = \bar x , \qquad \hat \sigma^2 = \frac{\lambda_{q+1} + \dots + \lambda_p}{p - q} , \qquad \hat W = V_q \bigl( \Lambda_q - \hat \sigma^2 I_q \bigr)^{1/2} R , $$ {#eq:eym-ppca-mle}
burada $\Lambda_q = \operatorname{diag}(\lambda_1, \dots, \lambda_q)$'dur ve $R \in \mathbb{R}^{q \times q}$ herhangi bir ortogonal matristir. Her en çok olabilirlik kestirimi bu biçimdedir.
:::

Teoremi ispatsız ifade ediyoruz; @exr:eym-ppca onu türetir. Kestirim, en çok olabilirliğin $n$ bölenini kullanır, dolayısıyla özdeğerleri $S$'ninkilerin $(n - 1)/n$ katıdır. $\hat \sigma^2$ gürültü varyansı, atılan doğrultulardaki varyansın ortalamasıdır. $\hat W$'nin $j$. sütunu, gürültünün üstündeki $\lambda_j - \hat \sigma^2$ varyansıyla ölçeklenmiş $v_j$ yüküdür. $q = 2$ ile standartlaştırılmış penguenler için $\hat \sigma^2 = 0.2362$'dir.

Model, istatistiğin araçlarını getirir. $q$'nun iki değeri olabilirlikleriyle karşılaştırılabilir. Model, geri kalanı verildiğinde eksik parçanın dağılımını verdiğinden, eksik elemanlar EM algoritmasıyla ele alınabilir. $\sigma^2 \to 0$ iken, $x$ verildiğinde $y$'nin beklenen değeri, her biri $\sqrt{\lambda_j}$'ye bölünmüş ilk $q$ skora yakınsar.

## Bir aykırı değer

@thm:eym-mirsky-approximation, hatayı bir kareler toplamıyla ya da tekil değerlerin başka bir normuyla ölçer. Ötekilerden uzak bir noktanın uzaklığının karesi büyüktür, bu yüzden bileşenleri kendine doğru çeker. @fig:eym-outlier bunu simüle veri üzerinde gösterir.

::: figure fig:eym-outlier {fig=c5-eym-outlier width=0.75}
30 ve 120 derecedeki doğrultular boyunca standart sapmaları 2 ve 0.6 olan bir normal dağılımdan elli simüle nokta (gri, tohum 20260304) ve $(2, -12)$'ye eklenen bir nokta (vurgulu). 50 noktanın birinci temel doğrultusu 32.8 derecededir (düz çizgi). Aykırı değerle birlikte 22.8 derece dönerek 55.6 dereceye gelir (kesikli çizgi).
:::

51 noktadan biri, birinci doğrultuyu 22.8 derece döndürür. İkinci varyans 0.28'den 2.31'e büyür, yani aykırı değer ayrıca ikinci bir boyut uydurur. Tek bir satır bileşenleri istediği kadar uzağa taşıyabilir, bu yüzden yöntemin çöküş noktası $1/n$'dir ve bu 0'a yakınsar.

İki yöntem ailesi bununla ilgilenir. Birincisi dayanıklı temel bileşenler analizidir. $S$'nin yerine, aykırı değerlerin az oynattığı bir kovaryans kestirimi koyar ya da veri matrisini düşük ranklı bir parça ile kaba hatalardan oluşan seyrek bir parçaya ayırır. Bu ayırma, rankın dışbükey vekili olarak @cor:eym-nuclear sonucundaki nükleer normu kullanır ve bu ciltteki Bölüm 12 onu ifade eder. İkincisi olan bağımsız bileşenler analizi, korelasyonsuz skorlardan daha fazlasını ister. Skorların bağımsız ve normalden uzak olduğu doğrultuları arar ve çoğu zaman beyazlatılmış temel skorlardan başlar.

C12 Makine Öğreniminin Matematiği cildi bu fikirleri daha ileri götürür, örneğin @prop:eym-gram-trick önermesindeki iç çarpımların yerine çekirdekler koyar. C30 Topolojik Veri Analizi cildi, biçimi koordinatlarından daha önemli olan verileri çizerken klasik ölçeklemeyle yeniden karşılaşır.

::: check chk:eym-beyond
1. Standartlaştırılmış verinin bir biplotunda her $h_j$ okunun uzunluğu neden en çok 1'dir?
2. $p = 5$ ve $q = 2$ ile @eq:eym-ppca modelinde $S_n$'nin özdeğerleri 6, 3, 1, 1 ve 1'dir. $\hat \sigma^2$'yi ve $\hat W$'nin sütunlarının uzunluklarının karelerini bulun.
3. Bir aykırı değer bileşenleri neden küçük hatalı bir satırdan daha çok oynatır?
:::
