---
title: "Yerel cisimlerin genişlemeleri"
source: content/T5-local-fields/05-extensions/index.md
source_hash: "0bb200e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sqrt2$, $2$-adik mutlak değere göre ne kadar büyüktür? $\sqrt2 \cdot \sqrt2 = 2$ olduğundan yalnız bir olanaklı cevap vardır: $\lvert \sqrt2 \rvert = \lvert 2 \rvert^{1/2} = 2^{-1/2}$. Demek ki $\sqrt2$, $\mathbb{Q}_2$'nin düzeylerinin arasındadır. @fig:lext-opening, $\mathbb{Q}_2$'nin ve $\mathbb{Q}_2(\sqrt2)$'nin düzeylerini gösterir.

::: figure fig:lext-opening {fig=t5-lext-opening width=0.95}
$\mathbb{Q}_2$'nin $v = 0, 1, 2, 3$ düzeyleri ve $\mathbb{Q}_2(\sqrt2)$'nin $v = 0, \frac12, 1, \dots, 3$ düzeyleri; burada $\lvert x \rvert = 2^{-v(x)}$'tir. Büyük cismin her düzeyi, o düzeyde bulunan birkaç elemanla işaretlenmiştir. $1 + \sqrt2$ elemanının düzeyi $0$, $2 + \sqrt2$'ninki ise $\frac12$'dir.
:::

Bu bölüm bir mutlak değeri bir $K$ cisminden sonlu bir $L$ genişlemesine genişletir. $K$ tam ise bunu yapmanın yalnız bir yolu vardır ve cevabı bir formül verir: $\lvert a \rvert = \lvert N_{L/K}(a) \rvert^{1/n}$. O zaman genişlemeyi iki sayı betimler. Birincisi yeni düzeyleri, ikincisi yeni kalan sınıflarını sayar. Ayrık bir değerleme için bunların çarpımı derecedir.

$K$ tam değilse birden çok genişleme olabilir. Bunların her biri $L$'nin bir tamlamasını verir ve bu tamlama, $K$'nin tamlamasının bir genişlemesidir. Demek ki yerel teori global bir soruyu cevaplar: $L$'nin hangi yerleri $K$'nin bir yerinin üstündedir?

Sonunda $\mathbb{Q}_p$'nin cebirsel kapanışına geçiyoruz. Bu cisim tam değildir. Onun $\mathbb{C}_p$ tamlaması cebirsel kapalıdır ve $\mathbb{C}$'nin $p$-adik karşılığıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- cebirsel bir elemanın mutlak değerini minimal polinomundan hesaplamak ve neden yalnız bir genişleme olduğunu söylemek;
- dallanma indeksini, kalan sınıfı derecesini ve $\mathcal{O}_L$ halkasının bir tabanını bulmak;
- bir polinomun köklerinin değerlemelerini Newton çokgeninden okumak ve polinomu $K$ üzerinde çarpanlara ayırmak;
- iki polinomun aynı cismi verdiğine Krasner lemmasıyla karar vermek;
- sonlu ayrılabilir bir genişlemenin, verilmiş bir yerin üstündeki bütün yerlerini, bunların derecelerini ve bir Galois grubunun bunlar üzerindeki etkisini bulmak;
- $\bar{\mathbb{Q}}_p$'nin neden tam olmadığını ve $\mathbb{C}_p$'nin neden cebirsel kapalı olduğunu söylemek.

## Ön koşullar

Bölüm 1'den yerler ve zayıf yaklaşım (@thm:labs-weak-approximation) gerekir. Bölüm 2'den, değer grubu ve kalan sınıfı cismiyle birlikte tamlama (@prop:lcmp-invariants) ve $ef \leq n$ sınırı (@lem:lcmp-ef-bound) gerekir. Bölüm 3'ten Hensel lemmasının indirgenemez polinomlar üzerine sonucu (@cor:lhen-ends) gerekir. Bölüm 4'ten daha büyük bir halkanın tabanı (@prop:lcdv-larger-ring) gerekir. A5'ten sonlu bir genişlemenin [[field-norm|normu]] ve [[field-trace|izi]] (@def:fext-norm-trace), ayrılabilir genişlemeler ve Galois teorisinin temel teoremi gerekir.

Değerlemeli bir $K$ cisminin bir genişlemesi, $K$'yi içeren ve üzerinde, $K$'de verilmiş değerleri alan bir mutlak değer bulunan bir $L$ cismidir. $L$'nin mutlak değerinin $K$'ninkini *genişlettiğini* söyleriz. Mutlak değerler Arşimetçi değilse $k$ ve $\ell$, $K$ ve $L$'nin kalan sınıfı cisimleridir. Sabit tutulan bir $c > 1$ ile $v(x) = -\log_c\lvert x \rvert$ ve $v(0) = \infty$ yazıyoruz. $K$'nin değerlemesi ayrık ise $c$'yi, $K$ üzerinde $v = v_K$ olacak biçimde seçiyoruz.
