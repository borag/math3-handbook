---
title: "Hensel lemması"
source: content/T5-local-fields/03-hensels-lemma/index.md
source_hash: "a875deb1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$2$ modülünde $P(x) = x^3 + x^2 - 2x + 8$ polinomu $x^2(x + 1)$'e eşittir. Demek ki orada $1$ basit köktür ve $0$ çift katlı köktür. $\mathbb{Z}_2$'de ise polinomun üç farklı kökü vardır. @fig:lhen-opening onları $2$'nin kuvvetleri boyunca izler: ikisi $2$ modülünde eşittir ve $4$ modülünde ayrılır.

::: figure fig:lhen-opening {fig=t5-lhen-opening width=0.95}
$P(x) = x^3 + x^2 - 2x + 8$'in $\mathbb{Z}_2$'deki bir kökünü içeren, $2, 4, 8, \dots, 256$ modüllerindeki kalan sınıfları. Tek sayı olan kökün baştan beri kendi sınıfı vardır. Çift sayı olan iki kök $2$ modülünde aynı sınıfta, $4$ modülünde farklı sınıflardadır.
:::

$\mathbb{Z}_p$ üzerindeki bir polinom denkleminin sonlu bir gölgesi vardır: $p$ modülündeki aynı denklem. Birçok durumda sonucu gölge belirler. Bir polinomun $p$ modülünde basit bir kökü varsa $\mathbb{Z}_p$'de bir kökü vardır. İspat basamakları birbiri ardına düzeltir ve her düzeltme bir doğrusal denklemdir.

Bu bölüm bu düşünceyi gidebildiği yere kadar götürür. Arşimetçi olmayan bir mutlak değeri olan her tam cisim üzerinde, yalnızca kökleri değil, çarpanlara ayrılışları da yükseltiyoruz. Birkaç bilinmeyenli birkaç denklemi çözüyoruz. İndirgemenin çok katlı bir kökü olduğunda ne kaybedildiğini ölçüyoruz. Sonunda, tam olsun ya da olmasın, hangi halkalarda bütün bunları mümkün kılan özelliğin bulunduğunu soruyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\pi$ modülünde aralarında asal çarpanlara bir ayrılışı $\mathcal{O}_K$ halkasına yükseltmek ve indirgenemez bir polinomun katsayılarının tam olup olmadığını ilk ve son katsayıdan okumak;
- $1$'e yakın hangi elemanların $m$-inci kuvvet olduğuna karar vermek ve bir yerel cisimde mertebesi $p$ ile aralarında asal olan bütün birim kökleri bulmak;
- bir denklem sistemini Newton yöntemiyle çözmek ve $\pi$ modülünde aralarında asal olmayan çarpanları bulmak;
- bir denklemin, $\pi$ modülündeki pürüzsüz çözümlerin üstünde bulunan, $\pi^m$ modülündeki çözümlerini saymak;
- bir Hensel halkasının ne olduğunu söylemek ve tam olmayan bir tanesini vermek;
- $\mathbb{Z}$ üzerindeki bir polinomu, tek bir asal modülünde yapılan bir hesapla çarpanlarına ayırmak.

## Ön koşullar

Bölüm 1'den [[valuation-ring|değerleme halkası]] $\mathcal{O}_K$, onun $\mathfrak{m}_K$ maksimal ideali, $k$ kalan sınıfı cismi (@sec:labs-valuation) ve Gauss normu (@thm:labs-gauss-norm) gerekir. Bölüm 2'den [[local-field|yerel cisimler]] ve $\mathcal{O}_K$'nin kompaktlığı (@thm:lcmp-locally-compact) gerekir. T2'den [[hensel-lemma-p-adic|p-adik tam sayılar için Hensel lemması]], @thm:padl-hensel teoremindeki biçimiyle gerekir. A5'ten [[resultant|resültant]] (@def:splf-resultant) ve simetrik polinomlar gerekir.

Bu bölümde $K$, Arşimetçi olmayan bir $\lvert x \rvert$ mutlak değeri olan bir cisimdir; bu mutlak değer aşikâr olabilir. $\mathcal{O}_K$ yerine $\mathcal{O}$ ve $\mathfrak{m}_K$ yerine $\mathfrak{m}$ yazıyoruz. Üst çizgi $\mathfrak{m}$ modülünde indirgeme demektir, dolayısıyla $\bar f \in k[x]$, $f \in \mathcal{O}[x]$'in indirgemesidir. $\lVert f \rVert$ Gauss normu, $f$'nin katsayılarının mutlak değerlerinin en büyüğüdür. $f$ harfi burada bir polinomdur; kalan sınıfı dereceleri ancak Bölüm 5'te gelir.
