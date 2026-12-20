---
title: Lojistik aile ve periyot ikilenmesi
source: content/N10-dynamical-systems/07-logistic-family/index.md
source_hash: "5df3ffb0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her yıl bir kez üreyen böcekler gibi, kuşakları birbirinden ayrı olan bir nüfus $x_{n+1} = \mu x_n (1 - x_n)$ kuralıyla modellenebilir. Burada $x_n$, $n$-inci kuşağın büyüklüğüdür ve mümkün olan en büyük büyüklüğün bir kesri olarak verilir. $\mu$ ise büyüme hızıdır. $x_n$ uzun vadede ne olur? $\mu < 3$ için sabit bir büyüklükte durulur. $\mu$'yu artırın: @fig:logi-opening içindeki resim cevabın nasıl değiştiğini gösteriyor. Sabit büyüklük önce dönüşümlü olarak tekrarlanan iki büyüklüğe, sonra dörde, sekize ve on altıya ayrılır. Bu ayrılmalar, birbirine sıkışan $\mu$ değerlerinde olur. Bunların ötesinde büyüklükler bütün bantları doldurur. Bu bantları, nüfusun yeniden bir çevrime döndüğü pencereler keser.

::: figure fig:logi-opening {fig=n10-logi-opening panels=1 width=1.0}
$2.8 \le \mu \le 4$ için $f_\mu(x) = \mu x (1 - x)$ lojistik ailenin çatallanma diyagramı. Her $\mu$ değerinin üstünde, $\frac12$ noktasının yörüngesinin $1000$ adım sonra ziyaret ettiği noktaları işaretler. $5000$ noktanın daha çoğu düştüğü yerde renk daha koyudur. İşaretler $\mu_1 = 3$ ve $\mu_2 = 1 + \sqrt6 = 3.4495$ değerlerindeki flipleri, çağlayanın $\mu_\infty = 3.5699$ limitini ve üç periyotlu pencerenin açıldığı $1 + \sqrt8 = 3.8284$ değerini gösterir.
:::

Bu bölüm resmi, ilk ders araçlarıyla açıklanabildiği kadar açıklar. $\mu \le 3$ olduğunda lojistik dönüşümün yörüngelerinin çoğu bir sabit noktaya yakınsar ve bunu ispatlarız. Sabit nokta sonra yerini $2$ periyotlu bir çevrime bırakır ve $2^n$ periyotlu çevrimler bir çağlayan hâlinde onu izler. Bir aralığın sürekli bir dönüşümünün periyotları rastgele olamaz. Sharkovskii teoremi pozitif tam sayıları öyle sıralar ki her periyot, sıralamada kendinden sonra gelen bütün periyotları zorunlu kılar. Sıralamada ilk gelen periyot olan üç ise hepsini zorunlu kılar. Schwarz türevi, diyagramın neden her seferinde tek bir çevrim gösterdiğini açıklar: lojistik dönüşümün en çok bir çeken çevrimi vardır ve $\frac12$ noktasının yörüngesi onu bulur. Feigenbaum, çağlayanın bu biçimdeki her pürüzsüz ailede aynı oranlara sahip olduğunu keşfetti. Bu oranlar iki evrensel sabitle ölçülür. Son kısım $\frac12$ noktasının yörüngesini harflerle kodlar. Bu, Bölüm 8'deki sembolik dinamiğe atılan ilk adımdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- lojistik dönüşümü lojistik denklemden türetmek ve $0 < \mu \le 3$ için her yörüngenin bir sabit noktaya yakınsadığını ispatlamak;
- $\mu = 3$ değerinde $2$-çevriminin doğuşunu ve periyot ikilenmesi çağlayanını izlemek, bir çatallanma diyagramı hesaplamak;
- Sharkovskii düzenini ifade etmek, birbirini örten aralıklardan oluşan bir döngüden periyodik bir yörünge bulmak ve periyot üçün bütün periyotları gerektirdiğini ispatlamak;
- üç periyotlu pencereyi ve Li ile Yorke'un karışık kümelerini betimlemek;
- Schwarz türevini hesaplamak ve lojistik dönüşümün en çok bir çeken çevrimi olduğunu göstermek için Singer teoremini kullanmak;
- çağlayanın süperkararlı parametrelerini Newton yöntemiyle hesaplamak ve bunlardan Feigenbaum'un $\delta$ ve $\alpha$ sabitlerini tahmin etmek;
- tek tepeli bir dönüşümün yoğurma dizisini hesaplamak ve güzergâhları bu dizinin düzeninde karşılaştırmak.

## Ön koşullar

Bölüm 1'den periyodik noktalara ve asal periyotlarına (@def:orb-periodic-point, @lem:orb-prime-period), çeken ve iten sabit noktalara (@def:orb-attracting-point, @thm:orb-attracting, @prop:orb-repelling) ihtiyacınız var. Ayrıca bir çevrim boyunca türeve (@prop:orb-cycle-derivative), örümcek ağı diyagramına (@alg:orb-cobweb) ve lojistik dönüşümün kendisine (@ex:orb-logistic-fixed, @ex:orb-logistic-two-cycle, @prop:orb-tent-logistic) ihtiyacınız var. N1'den ara değer teoremine (@thm:intermediate-value), ortalama değer teoremine (@thm:mean-value) ve lojistik denkleme (@eq:ode-logistic) ihtiyacınız var. Bölüm 5, periyodu ikiye katlayan çatallanmayı, yani flipi, genel aileler için ele alır. Bu bölüm yalnızca doğrudan çözdüğü lojistik dönüşüm durumunu kullanır.
