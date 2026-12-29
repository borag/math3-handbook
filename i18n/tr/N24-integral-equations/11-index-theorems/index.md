---
title: "Fredholm indeksi: Noether ile Gohberg-Krein teoremleri"
source: content/N24-integral-equations/11-index-theorems/index.md
source_hash: "ad6c44b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Duvardaki bir çivinin çevresine bir lastik bant geçirin. Bandı uzatabilir ve bükebilirsiniz, ama çiviyi aşmadığı sürece çivinin çevresini aynı sayıda dolanır. Şimdi sonsuz çoklukta bilinmeyenli bir $Au = g$ doğrusal denklemini alın. Çözümünde serbest sabitler, sağ taraf üzerinde de koşullar olabilir. Bu bölüm, üç integral denklemi ailesi için sabitlerin sayısı eksi koşulların sayısının, işaret farkıyla, bir eğrinin 0 noktasının çevresindeki tur sayısı olduğunu gösterir.

Böyle sayımlarla üç kez karşılaştık. Bölüm 8'de bir Riemann-Hilbert probleminin ve bir tekil integral denkleminin çözümlerinin sayısı, katsayının dolanım sayısıydı. Bölüm 9'da yarı doğru üzerindeki Wiener-Hopf denkleminin sıfır uzayı vektörleri ya da koşulları vardı ve bunların sayısı yine bir dolanım sayısıydı. Bölüm 10'da sağa kaydırma birebirdi ama örten değildi ve sembolü olan $z$, 0'ın çevresini bir kez dolanır. Her seferinde sembolün çarpanlara ayrılması denklemi çözdü ve sayım bir yan üründü.

Burada öteki yoldan gidiyoruz. Denklemleri çözmüyoruz. Sembol deforme edildiğinde ya da kompakt bir operatör eklendiğinde sayımın değişmediğini gösteriyoruz. Sonra sembolü, sayımın bilindiği bir $z$ kuvvetine deforme ediyoruz. Bunun için sembolün yalnızca sürekli olması gerekir. Bedeli, çözümleri değil, sayıyı elde etmemizdir.

Bölüm, @fig:gkrn-regions içindeki eğriyle ve bir programın yaptığı bir tabloyla başlar. Sonra iki olguyu birleştirir. Bir operatörün ancak ve ancak kompakt operatörler farkıyla tersinirse bir indeksi vardır ve Toeplitz operatörleri, kompakt operatörler farkıyla, sembolleri gibi çarpılır. Sonuç Gohberg ve Krein teoremidir. Spektrumu ve indeks için iz biçiminde bir formülü verir. Tekil denklemler için Noether teoremi ve yarı doğru için teorem ondan çıkar. Sonda semboller matris olur ya da sıçramalar kazanır.

::: figure fig:gkrn-regions {fig=n24-gkrn-regions width=0.62}
$z$ birim çemberi bir kez dolanırken $a(z) = z^2 + \frac12 z$'nin çizdiği eğri. Büyük 2, 1 ve 0 sayıları, eğrinin bir bölgenin noktalarının çevresini kaç kez dolandığını söyler. Beş nokta, @ex:gkrn-opening örneğindeki $\lambda$ değerleridir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kompakt operatörler farkıyla bir tersle, bir operatörün Fredholm operatörü olup olmadığına karar vermek;
- bir Toeplitz operatörünün indeksini sembol eğrisinin bir çiziminden bulmak;
- sembolü sürekli olan bir Toeplitz operatörünün spektrumunu betimlemek ve sonlu köşelerinin özdeğerlerinin neden spektrumun çoğunu kaçırabileceğini söylemek;
- bir indeksi iki izin farkı olarak hesaplamak;
- kapalı bir eğri üzerinde $aI + bS$'nin indeksini doğru işaretle bulmak;
- bir Wiener-Hopf operatörünü bir Toeplitz operatörüne taşımak ve yalnızca sürekli olan bir sembol için indeksini bulmak;
- matris değerli bir sembol için indeksi determinantından bulmak ve indeksi 0 olup tersinir olmayan bir örnek vermek;
- sıçramaları olan bir sembolün eğrisini kapatmak.

## Ön koşullar

N7'den Fredholm operatörleri ve onların indeksi (@def:fred-operator, @def:fred-index, @prop:fred-index-product, @prop:fred-open, @thm:fred-index-stable), kompakt operatörler (@prop:fred-ideal, @prop:fred-weak-to-norm, @thm:fred-riesz, @prop:fred-solvability, @thm:fred-schauder), Hilbert-Schmidt operatörleri (@def:cst-hilbert-schmidt, @thm:cst-hilbert-schmidt-kernel), spektrum (@def:sptr-spectrum) ve sınırlı ters teoremi (@thm:omap-bounded-inverse) gerekir.

Bu ciltten Bölüm 10'un 2-4. kısımları, yani Hardy uzayı, Toeplitz ve Hankel operatörleri gerekir (@sec:tplz-hardy, @sec:tplz-toeplitz, @sec:tplz-hankel). Sürekli bir fonksiyonun dolanım sayısı @sec:rhpr-index kısmındadır. @sec:gkrn-trace kısmı, iki Hilbert-Schmidt operatörünün çarpımının izini kullanır (@prop:fdet-trace). @sec:gkrn-noether kısmı $L^2(\Gamma)$ üzerindeki $S$ operatörünü (@sec:plem-circle, @prop:siec-regularity), @sec:gkrn-half-line kısmı ise Wiener-Hopf operatörünü (@sec:whop-symbol) kullanır. Bu bölümün 1-6. kısımlarını Bölüm 10'dan ve @sec:rhpr-index kısmından sonra okuyabilirsiniz.

N8'den Fejér teoremi (@thm:fejr-fejer), Parseval özdeşliği (@prop:ltwo-polarized), Fourier katsayılarının tekliği (@thm:fser-uniqueness) ve Plancherel teoremi (@thm:plch-plancherel) gerekir. N3'ten Neumann serisi (@prop:cmap-neumann) gerekir.

Uzlaşımlar Bölüm 10'unkilerdir. Çemberin ölçüsü 1'dir, iç çarpımlar ikinci yerde doğrusaldır ve satırlar ile sütunlar 0 numarasıyla başlar. Bir operatörün indeksi, sıfır uzayının boyutu eksi görüntüsünün koboyutudur. $S$ harfi tekil Cauchy operatörü, sağa kaydırma ise $T(z)$'dir.
