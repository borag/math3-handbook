---
title: "Tamlama ve Artin-Rees lemması"
source: content/A7-commutative-algebra/08-completion-artin-rees/index.md
source_hash: "51f07347"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$2$, $7$, $57$ ve $182$ sayıları $x^2 = -1$ denklemini $5$, $25$, $125$ ve $625$ modülünde çözer. Her biri bir öncekine kongrüenttir (@fig:acmp-opening). Hiçbir tam sayı denklemi çözmez, yine de dört sayı tek bir çözümün yaklaşımları gibi görünür. Bu çözüm hangi halkada yaşar ve bu halka $\mathbb{Z}$'den neyi hatırlar?

::: figure fig:acmp-opening {fig=a7-acmp-opening width=0.85}
$5$, $25$ ve $125$ modülündeki kalan sınıfları bir ağaç olarak. $5^n$ modülündeki bir $a$ kalan sınıfının altında, $5^{n+1}$ modülündeki beş $a + 5^ns$ kalan sınıfı vardır; bunlar yalnızca işaretli yol boyunca çizilmiştir. $2, 7, 57$ yolu $-1$'in kareköklerinden oluşur. İçi boş nokta, $5$ modülündeki öteki köktür, yani $3$ kalan sınıfıdır. Onun dalı çizilmemiştir.
:::

Çözüm, $\mathbb{Z}$'nin $(5)$ idealindeki tamlamasında, yani $5$-adik tam sayıların $\mathbb{Z}_5$ halkasında yaşar. Bu bölüm, herhangi bir $A$ halkasının herhangi bir $I$ idealindeki tamlamasını, $A/I^n$ bölüm halkalarının ters limiti olarak kurar. $k[x]$'in $(x)$ ideali için bu, kuvvet serilerinin $k[[x]]$ halkasıdır. Bir Noether halkası üzerinde tamlama iyi davranır. Artin-Rees lemması, $I$'nın kuvvetlerini bir modülde ve bir alt modülde karşılaştırır; tamlamanın tam dizileri koruması ve Krull kesişim teoremi bundan çıkar. Bir yerel halkanın tamlamasında Newton yöntemi yaklaşık kökleri köklere dönüştürür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir modülün $I$-adik topolojisini betimlemek ve ne zaman Hausdorff olduğuna karar vermek;
- $\mathbb{Z}_p$ ve $k[[x]]$ gibi tamlamaları basamaklarla ve kesilmiş kuvvet serileriyle hesaplamak;
- Artin-Rees lemmasını ifade etmek ve Rees cebiri yoluyla ispatlamak, örneklerde kaymayı bulmak;
- tamlamanın, bir Noether halkası üzerindeki sonlu üreteçli modüllerde tam dizileri koruduğunu ve $\hat{A}$ ile bir tensör çarpımı olduğunu ispatlamak;
- bir Noether halkasının tamlamasının Noether halkası olduğunu ispatlamak;
- Krull kesişim teoremini kullanmak ve her varsayımın neden orada olduğunu söylemek;
- kalan sınıfı cismindeki basit bir kökü Newton yöntemiyle bir tam yerel halkaya kaldırmak.

## Ön koşullar

A4'ten [[hilbert-basis-theorem|Hilbert taban teoremi]] ile birlikte [[noetherian-ring|Noether halkaları]] ve [[noetherian-module|modülleri]] (Bölüm 11) ve Çin kalan teoremi (Bölüm 7) gerekir. A5'ten [[inverse-limit|ters limit]] (Bölüm 12) gerekir. A6'dan modüllerin [[tensor-product-modules|tensör çarpımı]] (Bölüm 5), [[local-ring|yerel halkalar]] (Bölüm 9) ve [[jacobson-radical|Jacobson radikali]] ile birlikte [[nakayama-lemma|Nakayama lemması]] (Bölüm 12) gerekir. Bu kitaptan [[ring-localization|yerelleştirme]] (Bölüm 2) ve determinant hilesi (Bölüm 5) gerekir.
