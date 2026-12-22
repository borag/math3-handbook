---
title: Eş süreklilik ve Arzelà-Ascoli teoremi
source: content/N3-real-analysis/10-arzela-ascoli/index.md
source_hash: "0c9ee3ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gerçek sayıların sınırlı bir dizisinin yakınsak bir alt dizisi vardır. Sürekli fonksiyonların sınırlı bir dizisinin düzgün yakınsak bir alt dizisi olmayabilir. @fig:asc-opening, değerleri $[-1, 1]$ içinde olan iki fonksiyon dizisini gösteriyor. $\sin nx$ fonksiyonları giderek dikleşir ve hiçbir alt dizi düzgün yakınsamaz. $\sin(x + n)$ fonksiyonlarının hepsinin eğimi en çok $1$'dir ve bazıları $\sin x$'e yakın durur. Bir alt dizi düzgün yakınsar. Aradaki fark, eğimler üzerindeki bir sınırdır ya da daha genel olarak ortak bir süreklilik modülüdür.

::: figure fig:asc-opening {fig=n3-asc-opening width=1}
Değerleri $[-1, 1]$ içinde olan iki fonksiyon dizisi. (a) $[0, \pi]$ üzerinde $n = 1, 2, 4, 8$ için $\sin nx$ fonksiyonları. $n$ ile birlikte dikleşirler ve hiçbir alt dizi düzgün yakınsamaz. (b) $[0, 2\pi]$ üzerinde $n = 6, 19, 25, 44$ için $\sin(x + n)$ fonksiyonları, $\sin x$ kesikli çizgiyle gösterilmiştir. Hepsinin eğimi en çok $1$'dir. $0$'a en yakın $n - 2\pi k$ sayıları $-0.283$, $0.150$, $-0.133$ ve $0.018$'dir, bu yüzden bu dört fonksiyon $\sin x$'e yakın durur.
:::

Verilen bir $\varepsilon$ için ailenin her fonksiyonuna ortak bir $\delta$ yetiyorsa, bir fonksiyon ailesi eş süreklidir. Arzelà ve Ascoli teoremi, kompakt bir $K$ uzayı için $C(K)$ içindeki bir kümenin, ancak ve ancak kapalı, sınırlı ve eş sürekli ise kompakt olduğunu söyler. Böylece teorem, sonsuz boyutlu bir uzayın kompakt kümelerini tarif eder. Bölüm 7'de gördüğümüz gibi, bu uzayda kapalı ve sınırlı olmak yetmez.

Teorem yaklaşık çözümleri tam çözümlere dönüştürür. Adımları giderek küçülen Euler çokgenleri eş sürekli bir aile oluşturur ve düzgün yakınsak bir alt dizi, her sürekli $f$ için $y' = f(t, y)$ denkleminin bir çözümünü verir. Bu, Lipschitz koşulu gerektirmeyen ve tekliği sağlamayan Peano varlık teoremidir. Sürekli çekirdekli integral operatörleri, $C[a, b]$ uzayının birim yuvarını eş sürekli bir kümeye gönderir, bu yüzden kompakt operatörlerdir. Son kısım $c_0$ uzayının kompakt kümelerini ve uzunluğu en küçük olan bir eğriyi bulur, ayrıca karmaşık analizin normal ailelerine işaret eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyon ailesinin bir noktada eş sürekli mi, eş sürekli mi, yoksa düzgün eş sürekli mi olduğuna karar vermek ve kompakt bir uzayda eş sürekliliğin düzgün olduğunu göstermek;
- kompakt bir uzayda, her noktada sınırlı olan eş sürekli bir ailenin düzgün sınırlı olduğunu göstermek;
- Arzelà-Ascoli teoremini köşegen yöntemiyle ispatlamak ve sürekli fonksiyonlardan oluşan bir kümenin kompakt olup olmadığına karar vermek için kullanmak;
- Peano varlık teoremini Euler çokgenleriyle ispatlamak ve $y' = \sqrt{|y|}$ denkleminin $0$ noktasından geçen çok sayıdaki çözümünü bulmak;
- eğimlerinin sınırını kontrol eden bir programla Euler çokgenlerini hesaplamak;
- sürekli çekirdekli integral operatörlerinin kompakt olduğunu ve kompakt operatörlerin norm limitlerinin kompakt olduğunu göstermek;
- $c_0$ uzayının kompakt kümelerini bulmak ve kompakt bir kümedeki Lipschitz eğrileri arasında uzunluğu en küçük olan bir eğrinin var olduğunu ispatlamak.

## Ön koşullar

Bölüm 4'ten kompaktlığın üç biçimini, tümüyle sınırlılığı ve sayılabilir çarpımlar için köşegen yöntemini bilmeniz gerekir (@thm:cpt-sequential-equivalence, @def:cpt-epsilon-net, @cor:cpt-closed-totally-bounded, @thm:cpt-countable-product). Bölüm 5'ten düzgün sürekliliği ve süreklilik modülünü bilmeniz gerekir (@thm:mcont-heine-cantor, @def:mcont-modulus). Bölüm 7 ve 8'den $C(K)$ ve $c_0$ Banach uzaylarını, sınırlı doğrusal dönüşümleri, kompakt birim yuvarı ve integral denklemleri bilmeniz gerekir (@thm:nsp-ck-banach, @def:nsp-operator-norm, @cor:nsp-compact-ball, @def:cmap-integral-equation, @thm:cmap-picard-local). N1'den Bolzano-Weierstrass teoremini, Euler yöntemini ve bir başlangıç değer probleminin integral biçimini bilmeniz gerekir (@thm:bolzano-weierstrass, @def:euler-method, @lem:ode-integral-equation).
