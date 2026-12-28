---
title: PCP teoremi
source: content/D14-computational-complexity/11-pcp-theorem/09-pcpg-proof.md
source_hash: "cdd1ebfa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün parçalar hazır. Bir tur çizgeyi düzenli ve genişletici yapar, aralığı yürüyüşlerle büyütür ve alfabeyi geri getirir.

## Bir tur

::: theorem thm:pcpg-round (Bir tur aralığı iki katına çıkarır) {lean="none: rests on constraint graphs and expanders, which are not in Mathlib"}
$\Sigma_0 = \{0, 1\}^{10}$ olsun. Şu özellikleri olan $0 < \gamma < 1$ ve $K \geq 1$ sabitleri ve polinom zamanlı bir algoritma vardır. Algoritma, $\Sigma_0$ üzerinde en az bir ayrıtı olan ve ilmeği olmayan her $G$ kısıt çizgesini aynı türden bir $G'$ kısıt çizgesine dönüştürür.

1. $|E'| \leq K |E|$.
2. $\mathrm{UNSAT}(G) = 0$ ise $\mathrm{UNSAT}(G') = 0$ olur.
3. $\mathrm{UNSAT}(G') \geq \min \bigl( 2 \, \mathrm{UNSAT}(G), \, \gamma \bigr)$.
:::

::: proof
$G$'ye @lem:pcpg-degree ve @lem:pcpg-expanderize lemmalarını uygulayın. Sonuç olan $G_1$, $d = 130$ ile $d$-düzenlidir, her köşesinde, hepsi her harf tarafından sağlanan $\ell = 65$ ilmek vardır ve $\lambda(G_1) \leq \lambda = 122 + 5\sqrt 2$ olur. Alfabesi $1024$ harfli $\Sigma_0$'dır ve
$$ |E_1| \leq 455 \, |E| , \qquad \mathrm{UNSAT}(G_1) \geq \frac{1}{4200} \mathrm{UNSAT}(G) . $$
olur. @thm:pcpg-powering, bu dört $d, \ell, 1024, \lambda$ sayısıyla bir $\beta > 0$ sabiti verir. Şimdi $t$'yi şu koşulu sağlayan en küçük tam sayı olarak seçin:
$$ \beta \sqrt t \geq 2 \cdot 1600 \cdot 4200 = 13\,440\,000 . $$ {#eq:pcpg-t}
$G_1^t$ çizgesinin en çok $2 \cdot 130^{t-1} |E_1|$ ayrıtı vardır ve
$$ \mathrm{UNSAT}(G_1^t) \geq \beta \sqrt t \, \min \Bigl( \frac{\mathrm{UNSAT}(G)}{4200} , \frac1t \Bigr) \geq 2 \cdot 1600 \, \min \Bigl( \mathrm{UNSAT}(G), \frac1t \Bigr) . $$
olur. Alfabesi, $b = 1 + 130 + \dots + 130^t$ ile $\Sigma_0^b$'dir, dolayısıyla $h = 10 b$ için $2^h$ harfi vardır. $t$ bir sabit olduğundan $G_1^t$ polinom zamanda hesaplanır. @thm:pcpg-composition içindeki bileşim bu $h$ ile, $\Sigma_0$ üzerinde ilmeksiz bir $G'$ verir ve
$$ \mathrm{UNSAT}(G') \geq \frac{1}{1600} \mathrm{UNSAT}(G_1^t) \geq \min \Bigl( 2 \, \mathrm{UNSAT}(G), \frac2t \Bigr) . $$
olur. Bu, $\gamma = \frac2t$ ile Madde 3'tür; $\beta < 1$ ve dolayısıyla $t$ büyük olduğundan $\gamma < 1$'dir. Madde 1, $K = 455 \cdot 2 \cdot 130^{t-1} \cdot K_h$ ile geçerlidir. Dört adımın her biri $0$ olan sağlanmama değerini korur.
:::

Seçimlerin sırası önemlidir, çünkü her sabit yalnızca kendisinden öncekilere bağlı olabilir.

| adım | sabit | değer | neye bağlı |
| --- | --- | --- | --- |
| 1 | $\Sigma_0$ alfabesi, $10$ bitli sınayıcı, $1600$ kayıp | $1024$ harf | hiçbir şeye |
| 2 | $d$, $\ell$, $\lambda$, $4200$ kayıp | $130$, $65$, $122 + 5 \sqrt 2$ | genişleticiye |
| 3 | @eq:pcpg-beta içindeki $\kappa$ ve $\beta$ | yaklaşık $10^{-46.1}$ ve $10^{-187.1}$ | adım 1, 2 |
| 4 | @eq:pcpg-t içindeki $t$ | $389$ basamaklı bir sayı | adım 1-3 |
| 5 | $\gamma = \frac2t$ ve $h = 10 (1 + d + \dots + d^t)$ | | adım 1, 2, 4 |
| 6 | $K_h$ ve $K$ | | adım 1, 2, 4, 5 |

Adım 1'deki kayıp $t$'ye bağlı değildir. Bağlı olsaydı adım 4'teki $t$ seçimi bir kısır döngüye girerdi. Büyüklükleri hakkında bir satır: $h$, $10^{388}$'den fazla basamağı olan bir sayıdır ve $K > 2^{2^h}$'dir. Demek ki bu ispat sabitlerin var olduğunu gösterir ve hiçbir gerçek girdi onunla ele alınamaz.

## Ana teorem

::: theorem thm:pcpg-main (PCP teoremi) {lean="none: rests on constraint graphs and probabilistic verifiers, which are not in Mathlib"}
Aşağıdaki önermeler geçerlidir.

1. $\mathrm{NP} = \mathrm{PCP}(O(\log n), O(1))$.
2. $\gamma$, @thm:pcpg-round içindeki sabit olsun. Her $A \in \mathrm{NP}$ için, değerleri $\Sigma_0$ üzerinde ilmeksiz kısıt çizgeleri olan, polinom zamanda hesaplanan ve $x \in A$ için $\mathrm{UNSAT}(G_x) = 0$, $x \notin A$ için $\mathrm{UNSAT}(G_x) \geq \gamma$ koşullarını sağlayan bir $x \mapsto G_x$ fonksiyonu vardır.
:::

İspatın dört adımı vardır.

1. $A$'yı çizgelerin boyanmasına indirgeyin. O zaman yanlış bir iddia ihlal edilen en az bir ayrıt verir.
2. @thm:pcpg-round içindeki turu logaritmik sayıda kez uygulayın. Aralık, $\gamma$'ya ulaşana kadar her seferinde en az iki katına çıkar.
3. Her tur büyüklüğü en çok $K$ ile çarpar, dolayısıyla büyüklük polinom kalır.
4. Aralığı @thm:pcpg-equivalence ile bir doğrulayıcıya çevirin.

::: proof
*Adım 1.* @thm:ckl-colouring gereğince $A$'dan 3-COLOURING problemine polinom zamanlı bir indirgeme vardır. $x$ bu indirgemeyle $H$ çizgesine gitsin. $H$'nin ayrıtı yoksa $G_x$, $\Sigma_0 \times \Sigma_0$ kısıtlı bir ayrıt olsun. Aksi hâlde $\Sigma_0$'ın üç harfini renk olarak alın ve $G_0$, $H$ üzerindeki, ayrıtları bu üç harf arasından iki farklı harf isteyen kısıt çizgesi olsun. @ex:pcpg-colouring içindeki gibi, $x \in A$ ise $\mathrm{UNSAT}(G_0) = 0$, $x \notin A$ ise $\mathrm{UNSAT}(G_0) \geq \frac{1}{|E_0|}$ olur.

*Adım 2.* $G_{i+1}$, turun $G_i$ için verdiği sonuç ve $r = \lceil \log_2 |E_0| \rceil$ olsun. $G_x = G_r$ koyun. $x \in A$ ise bütün sağlanmama değerleri $0$'dır. $x \notin A$ ise, $\min(2 \min(a, \gamma), \gamma) = \min(2a, \gamma)$ olduğundan, tümevarımla
$$ \mathrm{UNSAT}(G_i) \geq \min \Bigl( \frac{2^i}{|E_0|}, \, \gamma \Bigr) , $$
olur. $i = r$ için bu en az $\gamma$'dır.

*Adım 3.* Her $i \leq r$ için
$$ |E_i| \leq K^r |E_0| \leq K \cdot K^{\log_2 |E_0|} \, |E_0| = K |E_0|^{1 + \log_2 K} . $$ {#eq:pcpg-size}
olur. $K$ bir sabit olduğundan bu, $|E_0|$'ın bir polinomudur. Bir bileşimden sonraki her çizgede her köşenin bir ayrıtı vardır, dolayısıyla en çok $2|E_i|$ köşe vardır. $r$ turun her biri, çizgesinin büyüklüğüne göre polinom zaman alır ve bütün çizgelerin büyüklüğü polinomdur. Demek ki fonksiyonun tamamı polinom zamanda hesaplanır. Bu, 2. önermeyi ispatlar.

*Adım 4.* $\Sigma_0$'ın her harfini on bit olarak yazın. O zaman $G_x$, her kısıtında $20$ bit olan bir $I_x$ örneğidir ve $\mathrm{val}(I_x) = 1 - \mathrm{UNSAT}(G_x)$ olur. Demek ki $20$ bitli ve $\gamma$ aralıklı aralık problemi $\mathrm{NP}$-zordur ve @thm:pcpg-equivalence, $\mathrm{NP} \subseteq \mathrm{PCP}(O(\log n), O(1))$ verir. Öbür kapsama @prop:pcpg-in-np önermesidir.
:::

@fig:pcpg-rounds üç niceliği izler. Alfabe ve büyüklük bir turun içinde büyür. Turun sonunda alfabe eski büyüklüğündedir ve çizgenin büyüklüğü en çok sabit bir çarpanla büyümüştür. Aralık en az iki katına çıkmış ya da $\gamma$'ya ulaşmıştır.

::: figure fig:pcpg-rounds {fig=d14-pcpg-rounds width=0.95}
Turlar boyunca aralık, büyüklük ve alfabe. Aralık milyonda birden başlar ve $\gamma$'ya ulaşana kadar her turda en az iki katına çıkar. Büyüklük her turda en çok $K$ çarpanıyla büyür. Alfabe yalnızca bir turun içinde büyüktür.
:::

Bir milyon ayrıtı ve ihlal edilen bir ayrıtı olan bir çizge için, @sec:pcpg-opening kısmında saydığımız gibi, on kez iki katına çıkarmak binde birin ötesine götürür. İspat $\lceil \log_2 10^6 \rceil = 20$ tur kullanır ve o zaman her durumda $\gamma$'ya ulaşılır.

## Sağlanabilir ya da bundan uzak

Teoremin son biçimi formüllerden söz eder. Sonraki bölüm buradan başlar.

::: corollary cor:pcpg-max-three-sat ($3$-CNF formülleri için bir aralık) {lean="none: rests on the PCP theorem, which is not in Mathlib"}
Öyle bir $0 < \varepsilon < 1$ koşullu $\varepsilon$ vardır ki her $A \in \mathrm{NP}$ için, polinom zamanda hesaplanan ve şu özellikleri olan bir $x \mapsto \varphi_x$ fonksiyonu vardır. Her $\varphi_x$ en az bir tümcesi olan bir $3$-CNF formülüdür ve her tümcenin üç farklı değişken üzerinde tam olarak üç literali vardır.

1. $x \in A$ ise $\varphi_x$ sağlanabilirdir.
2. $x \notin A$ ise her atama, $\varphi_x$'in tümcelerinin en az $\varepsilon$ oranını ihlal eder.

@thm:pcpg-round içindeki $\gamma$ ile $\varepsilon = \dfrac{\gamma}{18 \cdot 2^{20}}$ alınabilir.
:::

::: proof
$G_x$'i @thm:pcpg-main teoreminden alın. Her köşe için on Boole değişkeni, yani harfinin bitlerini kullanın. $G_x$'in hiçbir $e$ ayrıtı ilmek değildir, dolayısıyla kısıtı $20$ farklı değişken hakkındadır. Kısıt $2^{20}$ kelimeden bazılarını reddeder. Reddedilen her kelime için, bu değişkenler üzerinde $20$ literalli tam olarak bir tümce vardır ki onu bu kelime ihlal eder ve öbür bütün kelimeler sağlar.

Böyle her $\lambda_1 \vee \dots \vee \lambda_{20}$ tümcesinin yerine, $17$ yeni değişkenle, şu $18$ tümceyi koyun:
$$ \lambda_1 \vee \lambda_2 \vee y_1 , \quad \neg y_1 \vee \lambda_3 \vee y_2 , \quad \dots , \quad \neg y_{16} \vee \lambda_{18} \vee y_{17} , \quad \neg y_{17} \vee \lambda_{19} \vee \lambda_{20} $$
Bir $\lambda_j$ doğruysa $18$ tümcenin hepsi sağlanabilir: $y_i$ ancak ve ancak $\lambda_1, \dots, \lambda_{i+1}$'in hepsi yanlış ise doğru olsun. Bütün $\lambda_j$'ler yanlışsa $18$ tümceden biri ihlal edilir. Çünkü ilk $17$ tümce $y_1, y_2, \dots, y_{17}$'yi birbiri ardına doğru olmaya zorlar ve o zaman son tümce sağlanmaz. $\varphi_x$ formülünün tümceleri bütün bu tümcelerdir. Hiçbir kısıt bir kelimeyi reddetmediği için böyle tümce yoksa $\varphi_x = x_1 \vee x_2 \vee x_3$ koyun.

*Madde 1.* $G_x$'in, ihlal edilen ayrıtı olmayan bir ataması $20$ literalli bütün tümceleri sağlar ve yeni değişkenler seçilebilir.

*Madde 2.* Şimdi $\mathrm{UNSAT}(G_x) \geq \gamma > 0$'dır, dolayısıyla $\varphi_x$'in $G_x$'ten gelen tümceleri vardır. Bütün değişkenlerin bir ataması her köşeye bir harf verir. En az $\gamma |E|$ ayrıt ihlal edilir ve bunların her birinin $20$ literalli, ihlal edilen bir tümcesi, dolayısıyla $\varphi_x$'in ihlal edilen bir tümcesi vardır. Toplamda en çok $18 \cdot 2^{20} |E|$ tümce vardır.
:::

Demek ki “sağlanabilir ya da tümcelerin en çok $1 - \varepsilon$ oranı sağlanabilir” vaat problemi bu biçimdeki formüller için $\mathrm{NP}$-zordur. Bu, yaklaşım hakkında bir önermedir. Polinom zamanlı bir algoritmanın, her tümcesinde üç farklı değişken olan her sağlanabilir formül için, tümcelerin $1 - \varepsilon$'dan büyük bir oranını sağlayan bir atama bulduğunu varsayalım. Onu $\varphi_x$ üzerinde çalıştırın ve sayın. O zaman $A$'ya karar verebiliriz ve $\mathrm{P} = \mathrm{NP}$ olur. Öte yandan @thm:drnd-max-sat, sağlanabilir olsun olmasın, tümcelerin en az $\frac78$ oranını sağlayan bir atama bulur. Bizim $\varepsilon$'umuz $\frac18$'in çok altındadır.

::: check chk:pcpg-proof
1. $|E_0| = 1000$ ayrıtlı bir çizge için ispat kaç tur kullanır?
2. $K$ neden çizgeye bağlı olmamalıdır?
3. Kısıtı “iki harf eşittir” olan bir ayrıttan üç literalli kaç tümce gelir?
:::
