---
title: "Akışlar ve dönüşümler: yörüngeler, sabit noktalar ve periyodik noktalar"
source: content/N10-dynamical-systems/01-orbits/index.md
source_hash: "5bee4422"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yılda bir kez üreyen bir böcek topluluğunu düşünün ve $x_n$, topluluğun $n$-inci yıldaki büyüklüğü olsun; büyüklük, yaşam alanının izin verdiği en büyük büyüklüğün bir kesri olarak ölçülür. Basit bir model, $\mu$ bir büyüme hızı olmak üzere $x_{n+1} = \mu x_n (1 - x_n)$ olduğunu söyler. @fig:orb-opening içindeki resimde $2.8$ hızı yerleşip durulan bir topluluk verir, $3.3$ hızı ise iyi bir yıl ile kötü bir yıl arasında gidip gelen bir topluluk verir. $3.9$ hızı hiç durulmayan ve uzun vadede öngörülemeyen bir topluluk verir, oysa kuralda hiçbir rastlantı yoktur. Tek bir formül bu üçünü birden nasıl yapabilir?

::: figure fig:orb-opening {fig=n10-orb-opening panels=3 width=1.0}
$f_\mu(x) = \mu x (1 - x)$ lojistik dönüşümünün $x_0 = 0.2$ noktasından başlayan yörüngeleri, $0 \le n \le 40$ için $(n, x_n)$ noktaları olarak çizilmiştir. (a) $\mu = 2.8$ için yörünge $9/14 = 0.6429$ sabit noktasına yakınsar. (b) $\mu = 3.3$ için $\{0.4794, 0.8236\}$ $2$-çevrimine yakınsar. (c) $\mu = 3.9$ için hiçbir örüntü göstermez ve $0.2 + 10^{-10}$ noktasının yörüngesi, bir $n \le 40$ adımında ondan $0.3$'ten fazla uzaklaşır.
:::

Bu bölüm, sorunun sorulabileceği dili kurar. Bir $f$ dönüşümü tekrar tekrar uygulanır ve bir noktanın yörüngesi, görüntülerinin dizisidir. Sabit noktaları ve periyodik noktaları buluruz, yakındaki yörüngelerin bunlara yaklaşıp yaklaşmadığına türevden karar veririz ve yörüngeleri dönüşümün grafiği üzerinde çizeriz. Bir koordinat değişikliğiyle birbirinden ayrılan iki dönüşüm eşleniktir ve aynı yörüngelere sahiptir; bu yüzden çadır dönüşümü, $\mu = 4$ için lojistik dönüşüm ve ikiye katlama dönüşümü periyodik noktalarını paylaşır. Çember üzerinde dönmeler ilk yoğun yörüngeleri gösterir. Son kısım, dönüşümleri Poincaré dönüşümü aracılığıyla N4'teki akışlara bağlar ve kitabın planını ortaya koyar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dönüşümü yinelemek; ileri ve geri yörüngelerini, değişmez kümelerini ve $\omega$-limit kümelerini betimlemek;
- bir dönüşümün periyodik noktalarını ve bunların asal periyotlarını bulmak, ikiye katlama dönüşümünün ve çadır dönüşümünün periyodik noktalarını grafiklerinden saymak;
- örümcek ağı diyagramları çizmek ve bir sabit noktanın ya da bir çevrimin çekip çekmediğine ya da itip itmediğine $|f'(p)|$ değerinden, ispatlarıyla birlikte karar vermek;
- nötr sabit noktaları, $x + x^2$ ve $\sin x$ örneklerindeki gibi, Taylor açılımıyla ele almak;
- bir eşlenikliğin yörüngeleri, periyotları, limit kümelerini ve çeken noktaları koruduğunu ispatlamak ve çadır dönüşümü ile lojistik dönüşümün eşlenikliğini kullanmak;
- bir çember dönüşümünü yükseltmek, derecesini hesaplamak ve irrasyonel bir dönmenin her yörüngesinin yoğun olduğunu ispatlamak;
- $\mathbb{R}^n$ içindeki bir periyodik yörüngenin Poincaré dönüşümünü ve bir homeomorfizmanın süspansiyonunu kurmak.

## Ön koşullar

N1'den bir yinelemenin sabit noktalarını (@cor:num-local-fixed-point) ve Newton yöntemini bilmeniz gerekir. N4'ten akışları, yörüngeleri ve değişmez kümeleri (@def:exu-flow, @def:exu-orbit, @def:exu-invariant), akışın türevlenebilirliğini (@thm:dep-differentiable), sürekli açıyı (@lem:phpl-lift), limit kümelerini (@def:pbt-omega-limit, @thm:pbt-limit-set) ve düzlemdeki Poincaré dönüşümünü (@def:pbt-poincare-map) bilmeniz gerekir. N3'ten metrik uzayları ve kapalı fonksiyon teoremini (@thm:bder-implicit-function) bilmeniz gerekir. Bir fonksiyonun yinelemeleri S17'deki gibidir.
