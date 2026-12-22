---
title: "Notlar"
source: content/C4-optimization/11-stochastic-gradient/notes.md
source_hash: "9818f445"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

H. Robbins ve S. Monro konuyu 1951'de başlattı [@robbins1951]. Yöntemlerine stokastik yaklaştırma adını verdiler. J. Kiefer ve J. Wolfowitz 1952'de yöntemi, türevlerin yerine farklar koyarak, bir regresyon fonksiyonunun maksimumunu gürültülü değerlerden bulmaya uyarladı [@kiefer1952]. J. Blum 1954'te yöntemin $1$ olasılıkla yakınsadığını ispatladı; H. Robbins ve D. Siegmund ise 1971'de, bunu bu türden birçok yöntem için ispatlayan, hemen hemen üst martingaller üzerine teoremi verdi.

1970'lerde A. Nemirovski ve D. Yudin gürültülü gradyanlı dışbükey problemlerin karmaşıklığını inceledi ve @thm:sgd-convex-rate teoremindeki $1/\sqrt{k}$ mertebesinin mümkün olan en iyisi olduğunu gösterdi [@nemirovski1983]. B. Polyak ve A. Juditsky 1992'de yinelemelerin ortalamasını almanın en iyi asimptotik kovaryansı verdiğini ispatladı [@polyak1992]; D. Ruppert aynı sonucu bağımsız olarak buldu. A. Nemirovski, A. Juditsky, G. Lan ve A. Shapiro 2009'da, ortalama alınarak kullanılan $1/\sqrt{k}$ mertebesindeki adımların, $\mu$'nün bir kestirimine bağlı olan $1/(\mu k)$ adımlarından daha güvenilir olduğunu gösterdi [@nemirovski2009].

Makine öğrenmesi yöntemi merkezî bir konuma getirdi. L. Bottou, büyük bir veri kümesinde ucuz bir adımın yüksek bir hıza üstün geldiğini savundu [@bottou2018]. N. Le Roux, M. Schmidt ve F. Bach 2012'de, SAG ile, sonlu bir toplamın ucuz adımlarla doğrusal bir hıza izin verdiğini buldu; [@schmidt2017] bunun dergi sürümüdür. R. Johnson ve T. Zhang 2013'te SVRG'yi, daha kısa bir ispatla ve gradyan tablosu olmadan verdi [@johnson2013]; A. Defazio, F. Bach ve S. Lacoste-Julien ise 2014'te SAGA'yı verdi [@defazio2014].

J. Duchi, E. Hazan ve Y. Singer AdaGrad'ı 2011'de, seyrek verilerle çevrimiçi öğrenme bağlamında yayımladı [@duchi2011]. D. Kingma ve J. Ba 2014'te Adam'ı önerdi ve bu yöntem sinir ağları için varsayılan yöntem hâline geldi [@kingma2015]. 2018'de S. Reddi, S. Kale ve S. Kumar, Adam'ın yakınsama ispatında bir hata buldu ve @sec:sgd-adaptive kısmındaki karşı örneği verdi [@reddi2018].

## Buradan nereye

Bölüm 12, sinir ağlarının kayıpları gibi dışbükey olmayan fonksiyonları ele alır. Orada SGD, $f - f^*$ üzerinde bir sınır yerine $\mathbb{E} \lVert \nabla f \rVert^2 = O(1/\sqrt{k})$ ile, gradyanı küçük olan bir nokta bulur. Her stokastik adımdan sonra atılan bir proksimal adım, Bölüm 10'daki 1-normu gibi bir cezayı ele alır. C5 Veri Analizi ve C12 Makine Öğreniminin Matematiği ciltleri modellerini bu yöntemlerle uydurur.

## Başka kitaplar

[@bottou2018] tarama makalesi SGD'yi, mini yığınları, varyans azaltmayı ve ikinci mertebeden fikirleri, makine öğrenmesi için ispatlarıyla ele alır. J. Nocedal ve S. Wright [@nocedal2006], SGD'nin yerini aldığı deterministik yöntemleri ele alır. Y. Nesterov [@nesterov2018], birinci mertebeden yöntemlerin alt sınırlarını ve hızlarını verir.
