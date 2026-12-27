---
title: "Yinelemeli zorlama ve Martin aksiyomu"
source: content/F9-forcing/09-martins-axiom/index.md
source_hash: "8cb85265"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek sayıların sayılabilir bir kümesi sıfır ölçülüdür. Doğrunun tamamı ise sıfır ölçülü değildir. CH yanlışsa, bu ikisinin arasında, $\aleph_1$ elemanlı gerçek sayı kümeleri vardır. Böyle bir küme sıfır ölçülü olmak zorunda mıdır? ZFC'nin bazı modellerinde cevap evet, bazılarında hayırdır. Bu bölüm, bu soruyu ve buna benzer birçok soruyu hep aynı yönde cevaplayan bir aksiyomu inceler: küçük sayılamaz kümeler, sayılabilir kümeler gibi davranır. Böyle bir aksiyom nereden gelir ve onu kullanmanın güvenli olduğunu nasıl biliriz?

::: figure fig:itma-opening {fig=f9-itma-opening width=0.95}
$\aleph_0$'dan $2^{\aleph_0}$'a kadar olan büyüklükler. Sayılabilir kümeler ve doğrunun büyüklüğündeki kümeler için cevaplar birer teoremdir. Aradaki büyüklükler için ZFC bu üç soruyu karara bağlamaz ve Martin aksiyomu sayılabilir durumun cevabını verir.
:::

@fig:itma-opening içindeki sol uç analizden bilinir. Aksiyom bu olguları sağa doğru, doğrunun büyüklüğüne kadar taşır, ama doğrunun kendisine taşımaz. Bu, kısmi sıralı kümeler üzerine bir önermedir: sayılabilir çoklukta yoğun kümeyle kesişen bir filtre her zaman vardır ve şimdi daha fazlasıyla kesişen filtreler isteriz.

Kısım 9.1, $\aleph_1$ tane gerçek sayı hakkında bir soruyla karşılaşır ve aksiyomu bu sorunun cevabında bulur. Kısım 9.2, Martin aksiyomunu, yani MA'yı ifade eder ve sınırlarını bulur. Kısım 9.3 onu küçük gerçek sayı kümelerinin birleşimlerine uygular. Kısım 9.4 onu Suslin doğrularına, kısmi sıralı kümelerin çarpımlarına ve kardinallerin kuvvetlerine uygular. Bütün bunlar, bir varsayım daha eklenmiş ZFC içinde yapılan matematiktir. Sonra bu varsayımın doğru olduğu bir model kurarız. Kısım 9.5 art arda iki kez zorlar, Kısım 9.6 ise istediğimiz kadar çok kez zorlar. Kısım 9.7'de her küçük kısmi sıralı kümeye sıra gelir ve bu, MA'yı CH'nin değillemesiyle birlikte verir. Demek ki Suslin hipotezi ZFC'den bağımsızdır. Kısım 9.8, $\aleph_0$ ile süreklilik arasındaki dört kardinali ve daha güçlü iki aksiyomu inceler. Kısım 9.9'da bir program sıraları planlar. Son kısım cebire bir bağlantıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Martin aksiyomunu ifade etmek ve onun neden yalnızca sayılabilir zincir koşulunu sağlayan kısmi sıralı kümelerden ve $2^{\aleph_0}$'dan az sayıda yoğun kümeden söz ettiğini söylemek;
- küçük gerçek sayı kümeleri hakkındaki bir soruyu yoğun kümeleri olan bir kısmi sıralı kümeye dönüştürmek ve bu kısmi sıralı kümenin sayılabilir zincir koşulunu sağladığını ispatlamak;
- küçük bir kümenin her alt kümesini bir gerçek sayıyla kodlamak ve $2^{\aleph_1} = 2^{\aleph_0}$ sonucunu çıkarmak;
- MA ve CH'nin değillemesi altında bir Suslin doğrusunun var olmadığını ispatlamak;
- bir kısmi sıralı kümenin adıyla zorlamak ve bir jenerik filtreyi iki adımına ayırmak;
- sonlu destekli bir yineleme tanımlamak ve onun sayılabilir zincir koşulunu koruduğunu ispatlamak;
- her küçük kısmi sıralı kümeyi ele alan bir yineleme planlamak ve ZFC tutarlıysa MA ile CH'nin değillemesinin birlikte tutarlı olduğunu ispatlamak;
- $\mathfrak{p}$, $\mathfrak{t}$, $\mathfrak{b}$ ve $\mathfrak{d}$ kardinallerini sıraya koymak.

## Ön koşullar

Kısım 9.2-9.4, kısmi sıralı kümeleri, yoğun kümeleri ve filtreleri (@def:fpos-poset, @def:fpos-dense, @def:fpos-generic) ve sayılabilir zincir koşulunu (@def:cnch-ccc) kullanır. Kısım 9.4 için ayrıca @sec:gchl-suslin kısmındaki ağaçlar ve kısmi sıralı kümelerin çarpımları (@def:pcar-product) gerekir. Kısım 9.5'ten itibaren adlara ve zorlama teoremine (@thm:fnam-truth, @thm:fnam-definability), güzel adlara (@prop:fnam-nice-names) ve sayılabilir zincir koşulunu sağlayan kısmi sıralı kümelerin kardinalleri koruduğunu söyleyen teoreme (@thm:cnch-ccc-cardinals) ihtiyacınız olur. Kısım 9.8, has kısmi sıralı kümeleri (@def:pcar-proper) yalnızca iki tanım için kullanır. F3'ten kardinaller ve kofinalite (@thm:crd-hessenberg, @cor:cof-cof-power) gerekir. N3'ten birinci kategoriden kümeler (@def:baire-meagre) ve sıfır ölçülü kümeler (@def:leb-measure-zero) gerekir.
