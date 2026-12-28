---
title: "Bombieri-Vinogradov teoremi"
source: content/T3-analytic-number-theory/11-bombieri-vinogradov/index.md
source_hash: "d126efd4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x = 10^6$'ya kadar 78 498 asal vardır. Bir $q$ modülü için bunlar $\varphi(q)$ sınıf arasında paylaşılır ve her sınıfa yaklaşık $\frac{\operatorname{li}(x)}{\varphi(q)}$ tanesi düşmelidir. Sınıflardan biri en kötüsüdür. @fig:anbv-opening, her $q \le 300$ için bu sınıfın hatasını gösteriyor.

::: figure fig:anbv-opening {fig=t3-anbv-opening width=0.98}
Noktalar: $x = 10^6$ ve her $q \le 300$ için, $q$ ile aralarında asal $a$ sınıfları üzerinden en büyük $|\pi(x; q, a) - \frac{\operatorname{li}(x)}{\varphi(q)}|$ hatası. Küçük çizgiler: 180'in altındaki $\frac{\sqrt x}{\varphi(q)}$ işaretleri.
:::

Bu hataların hepsi küçüktür ve genelleştirilmiş Riemann hipotezi hep böyle olduklarını söyler. Hipotezin, Aralık 2026 itibarıyla, bir tane modül için bile hakem değerlendirmesinden geçmiş bir ispatı yoktur. OpenAI'ın 11 Aralık 2026 tarihli bir ön baskısı, onu bütün modüller için öne sürüyor [@openai2026da]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz. Bu bölüm, hataların modüller üzerinden ortalama olarak küçük olduğunu ispatlar. Neredeyse $\sqrt x$'e kadar olan bütün $q$'ler için en büyük hataların toplamı, $x$'ten, $\log x$'in sabit tutulan herhangi bir kuvveti kadar bir çarpanla küçüktür. Birçok uygulamada bu, hipotezin işini görür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sınıftaki hatayı ilkel karakterlere taşımak ve her adımın neye mal olduğunu söylemek;
- $\psi(y, \chi)$ için ortalama değer teoremini Vaughan özdeşliğinden ve büyük elekten ispatlamak;
- Bombieri-Vinogradov teoremini ispatlamak ve ispatı sabiti hesaplamanın bir yolunu vermeyen biricik adımı adıyla söylemek;
- $x$'e kadar olan modüller için hataların kareler ortalamasını ve $p - 1$'in bölenlerinin ortalama sayısını bulmak;
- dağılım düzeyinin ne olduğunu söylemek ve $Q$'ya kadar bütün modüller için hataları hesaplamak.

## Ön koşullar

Bölüm üç aracı birleştirir: Vaughan özdeşliği (@thm:anex-vaughan), maksimumlu çift doğrusal büyük elek (@thm:anls-bilinear) ve Siegel-Walfisz teoremi (@thm:ansg-siegel-walfisz). Ayrıca ilkel karakterleri (@thm:anch-primitive), Pólya-Vinogradov eşitsizliğini (@thm:anch-polya-vinogradov) ve Brun-Titchmarsh eşitsizliğini (@thm:anls-brun-titchmarsh) kullanırız.

Bölüm 8'deki gibi $\operatorname{li}(x) = \int_2^x \frac{dt}{\log t}$'dir. $\sum^*_{\chi \bmod q}$ toplamı $q$ modülündeki ilkel karakterler üzerinden alınır. Bu bölümde indissiz $C$, @lem:anbv-phi-sum içindeki $\frac{\zeta(2)\zeta(3)}{\zeta(6)} = 1.9436\ldots$ sayısıdır.
