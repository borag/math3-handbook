---
title: "Norm, iz ve diskriminant"
source: content/T2-algebraic-number-theory/02-norm-trace-discriminant/index.md
source_hash: "9dd82515"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\theta = \sqrt[3]{10}$ olmak üzere $1$, $\theta$ ve $\theta^2$ sayıları $\mathbb{Q}(\theta)$ cisminin tam sayılarıdır. Bu cismin her tam sayısı, $\mathbb{Z}$ içindeki $r, s, t$ ile bir $r + s\theta + t\theta^2$ bileşimi midir? Cevap hayırdır. $(1 + \theta + \theta^2)/3$ sayısı da cismin bir tam sayısıdır ve ayrıtları $1$, $\theta$ ve $\theta^2$ olan kutunun içindedir (@fig:nrmd-opening). $\sqrt[3]{2}$ için aynı sorunun cevabı evettir. Bir tam sayının eksik olduğunu nasıl bulabiliriz ve hiçbirinin eksik olmadığını nasıl ispatlayabiliriz?

::: figure fig:nrmd-opening {fig=t2-nrmd-opening width=0.32}
$\theta = \sqrt[3]{10}$ olmak üzere $\mathbb{Q}(\theta)$ cismi, gerçek gömmesi ve karmaşık gömmesiyle uzayda çizilmiş. Büyük kutunun ayrıtları $1$, $\theta$ ve $\theta^2$'dir. Boyalı kutunun ayrıtları $1$, $\theta$ ve $b = (1 + \theta + \theta^2)/3$'tür. Tabanı aynıdır, yüksekliği üçte biridir, dolayısıyla hacmi de üçte biridir.
:::

Bu bölümün cevabı bir tam sayıdır: diskriminant. Sabit bir çarpan farkıyla bir hacmin karesidir ve çarpımların izlerinden, yalnızca tam sayılarla hesaplanabilir. Bir tam sayılar listesi $\mathcal{O}_K$ halkasının bir parçasını eksik bırakırsa $1$'den büyük bir kare listenin diskriminantını böler. Demek ki diskriminant nerede arayacağımızı söyler ve arama sonludur. Sonunda elimizde $\mathcal{O}_K$'nin bir tabanı ve tabana değil cisme ait olan bir $d_K$ sayısı olur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sayı cisminin normunu ve izini gömmeleriyle yazmak ve $\mathcal{O}_K$'nin birimlerini normlarından bulmak;
- bir tabanın diskriminantını üç yolla hesaplamak: izlerden, gömmelerden ve bir polinomun türevinden;
- bir düzenin diskriminantı, indeksi ve cismin $d_K$ diskriminantı arasındaki bağıntıyı ifade etmek ve onu $\mathbb{Z}[a]$'nın tam sayılar halkasının tamamı olduğunu ispatlamak için kullanmak;
- verilen bir sayı cisminin bir tam tabanını, küçük cisimlerde elle, ötekilerde bir programla bulmak;
- her $\mathbb{Q}(\sqrt[3]{m})$ cisminin ve $p$-inci birim köklerin cisminin tam sayılar halkasını vermek;
- $d_K$'nin işaretinin $(-1)^{r_2}$ olduğunu ve $d_K$'nin $4$ modülünde $0$ ya da $1$ olduğunu ispatlamak;
- diskriminantları aralarında asal olan iki cismin bileşiğinin tam sayılarını bulmak.

## Ön koşullar

Bölüm 1'den [[number-field|sayı cisimleri]] ve onların [[ring-of-integers|tam sayılar halkaları]], derecesi $n$ olan bir cismin $\mathbb{C}$'nin içine $n$ gömmesi ve $r_1$ ile $r_2$ sayıları gerekir. $\mathcal{O}_K$'nin $n$ elemanlı bir [[integral-basis|tam tabanı]] olduğu teoremi (@thm:nfld-integral-basis) de gerekir. A5'ten bir cisim genişlemesinin [[field-norm|normu]] ve [[field-trace|izi]] (A5, @def:fext-norm-trace) ve [[polynomial-discriminant|bir polinomun diskriminantı]] (A5, @def:cgal-discriminant) gerekir. @sec:nrmd-stickelberger, @sec:nrmd-composite ve bir alıştırma [[galois-extension|Galois genişlemelerini]] kullanır.

A7'nin yalnızca Bölüm 5'i kullanılır: [[integral-element|tam elemanlar]], iz formu ve kuadratik cisimlerin tam sayılar halkaları (A7, @prop:intx-quadratic). A4'ten [[eisenstein-criterion|Eisenstein polinomları]] (A4, @thm:irrt-eisenstein) ve $\mathbb{Z}^n$'nin bir alt grubunun uyumlu tabanları (A4, @prop:snf-stacked) gerekir. Bir [[determinant|determinantın]] mutlak değeri olarak bir kutunun hacmi A1'den gelir.
