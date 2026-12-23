---
title: "Mutlak değerler ve Ostrowski teoremi"
source: content/T5-local-fields/01-absolute-values/index.md
source_hash: "7d769b44"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f = \frac{t^2 - 1}{t^3}$ rasyonel fonksiyonunu alın. $1$'de ve $-1$'de basit bir sıfırı, $0$'da ise $3$. mertebeden bir kutbu vardır. Demek ki bir kutup fazladır. Büyük $t$ için ne olur? Orada $f$, $\frac 1t$'ye yakındır, dolayısıyla sonsuzda basit bir sıfırı vardır. Şimdi toplam doğrudur: $1 + 1 + 1 - 3 = 0$. @fig:labs-opening dört mertebeyi gösterir.

::: figure fig:labs-opening {fig=t5-labs-opening width=0.95}
$\frac{t^2 - 1}{t^3}$'ün, doğrunun noktalarındaki mertebeleri; sonsuzdaki nokta sağdadır. Mertebesi $1$ olan üç sıfır doğrunun üstünde durur, mertebesi $3$ olan kutup ise altına sarkar. Başka her noktada mertebe $0$'dır.
:::

$\frac23$ sayısının da böyle bir listesi vardır. $2$'ye bir kez, $3$'e ise eksi bir kez bölünür. Burada denge büyüklükler üzerinedir: $\lvert \frac23 \rvert_2 = \frac12$, $\lvert \frac23 \rvert_3 = 3$, alışılmış büyüklük $\frac23$'tür ve üçünün çarpımı $1$'dir.

Böyle bir listenin elemanları yerlere aittir. T2, $\mathbb{Q}$'nun ve bir sayı cisminin yerlerini tanımladı. Bu bölüm onları her cisim için tanımlar, $k(t)$'nin $k$ üzerinde aşikâr olan yerlerini bulur ve sonlu sayıda yerin bağımsız olduğunu gösterir. Sonunda, Arşimetçi bir mutlak değerle yalnızca $\mathbb{R}$ ve $\mathbb{C}$'nin tam olduğunu gösterir. Bu kitaptaki öteki bütün tam cisimler güçlü üçgen eşitsizliğine uyar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir mutlak değerin Arşimetçi olmayan türden olup olmadığına tek satırda karar vermek ve disklerini bir ağacın düğümleri olarak çizmek;
- bir mutlak değer, bir değerleme ve bir değerleme halkası arasında geçiş yapmak ve bunlardan ikisinin ne zaman aynı yeri verdiğini söylemek;
- birkaç asalda ve gerçek sayı doğrusunda verilen sayılara yakın olan bir rasyonel sayı bulmak ve böyle bir sayının her zaman var olduğunu ispatlamak;
- $k(t)$'nin $k$ üzerinde aşikâr olan yerlerini listelemek ve bir rasyonel fonksiyon için çarpım formülünü kontrol etmek;
- bir polinomun Gauss normunu her yarıçap için hesaplamak ve onu Gauss lemmasını tek satırda ispatlamak için kullanmak;
- Arşimetçi bir mutlak değeri olan bir tam cismin $\mathbb{R}$ ya da $\mathbb{C}$ olduğunu ispatlamak.

## Ön koşullar

T2, Bölüm 11'den, tam sayılar üzerindeki testle (@prop:padl-nonarchimedean) birlikte bir [[absolute-value-on-field|cisim üzerindeki mutlak değerler]], $\mathbb{Q}$ için [[ostrowski-theorem|Ostrowski teoremi]] (@thm:padl-ostrowski), [[product-formula|çarpım formülü]] (@prop:padl-product) ve bir cismin tamlaması (@lem:padl-completion) gerekir. A7, Bölüm 10'dan [[valuation-ring|değerleme halkaları]] ve [[discrete-valuation-ring|ayrık değerleme halkaları]] gerekir. A4'ten $k[t]$'deki tek türlü çarpanlama gerekir. @sec:labs-archimedean kısmındaki ispat iki olguyu daha kullanır: [[compact-set|kompakt bir küme]] üzerindeki sürekli bir gerçek fonksiyonun bir en küçük değeri vardır ve $\mathbb{R}$'nin cebirsel bir genişlemesi $\mathbb{C}$'nin içine gömülür (A5, @thm:aclo-uniqueness).

Bu bölümde $K$ bir cisimdir ve $\lvert x \rvert$ onun üzerinde bir mutlak değerdir. $\mathbb{Q}$, $\mathbb{R}$ ve $\mathbb{C}$ üzerindeki alışılmış mutlak değer, yanında bir başkası durduğunda $\lvert x \rvert_\infty$ ile yazılır; $\lvert x \rvert_p$ ise $\lvert p \rvert_p = \frac 1p$ olan [[p-adic-absolute-value|$p$-adik mutlak değerdir]]. $k$ harfi, $k(t)$'deki sabitler cismi ya da $K$'nin kalan sınıfı cismidir.
