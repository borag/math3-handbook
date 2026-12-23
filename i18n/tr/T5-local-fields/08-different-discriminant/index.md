---
title: "Diferent ve diskriminant"
source: content/T5-local-fields/08-different-discriminant/index.md
source_hash: "38fc448e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sayı cisminin diskriminantı tek bir tam sayıdır. Hangi asalların dallandığını söyler ve tam sayılar halkasının ne kadar büyük olduğunu ölçer. $\mathbb{Q}(\sqrt[3]{10})$ cismi için bu, $-300 = -2^2 \cdot 3 \cdot 5^2$'dir. Bu sayıdaki üç asal kuvveti, @fig:ldif-opening ile gösterildiği gibi, üç yerel cisimden gelir. $\mathbb{Q}_2$, $\mathbb{Q}_3$ ve $\mathbb{Q}_5$'in bu cisme ait olan genişlemelerini biliyorsak sayıyı biliriz ve bir tam tabana ihtiyacımız olmaz.

::: figure fig:ldif-opening {fig=t5-ldif-opening width=0.95}
$x^3 - 10$ polinomunun $-2700$ diskriminantı ve $\mathbb{Q}(\sqrt[3]{10})$ cisminin $-300$ diskriminantı. Her kutu bir asal çarpandır. Cisimde eksik olan iki $3$ çarpanı, $x^3 - 10$'un $\mathbb{Q}_3$ üzerinde indirgenebilir olmasından gelir.
:::

Her asal kuvvetinin arkasındaki yerel sayı, diferentin üssüdür. Diferent, büyük cismin bir idealidir ve bütün izleri tam olan bir kümenin ne kadar büyük olabileceğini sorar. T2'de sayı cisimleri için tanımlandı. Burada onu bir tam cisim için hesaplıyoruz ve orada hesap kolaydır: tek bir türev yeter. Bir Galois genişlemesi için üs, Bölüm 7'nin dallanma grupları üzerinden bir toplamdır. Bu, Hilbert'in bir formülüdür.

Son iki kısım sayı cisimlerine döner. 2'den farklı her $p$ asalı için $\mathbb{Q}(\sqrt[p]m)$'nin diskriminantını buluyoruz. Sonra, verilen sonlu bir asallar kümesinin dışında dallanmayan, derecesi verilen yalnızca sonlu sayıda sayı cismi olduğunu gösteriyoruz ve $\{2, 3\}$ kümesi için kübik cisimleri listeliyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir yerel cismin bir genişlemesinin diferentini ve diskriminantını bir türevden hesaplamak;
- Hilbert formülünü, Galois olmayan bir cisim için de kullanmak;
- verilen $e$ ve $p$ için hangi üslerin olabileceğini söylemek;
- bir sayı cisminin diskriminantını asal asal bulmak;
- derecesi asal olan bir saf cismin diskriminantını, tam sayıların bir listesi olmadan hesaplamak;
- bir dallanma koşulunun her derecede sonlu sayıda cisim bıraktığını ispatlamak.

## Ön koşullar

T2'den bir sayı cisminin diferenti ve normu (@def:ramk-different, @thm:ramk-different-norm) ve Hermite teoremi (@thm:geon-hermite) gerekir. Bölüm 5'ten $\mathcal{O}_L$'nin tabanı (@thm:lext-ef) ve bir sayı cisminin $p$'nin üstündeki yerleri (@thm:lext-tensor, @cor:lext-local-norm) gerekir. Bölüm 6'dan Eisenstein polinomları (@thm:lunr-eisenstein) ve bir genişlemenin en büyük dallanmamış kısmı (@cor:lunr-inertia-field) gerekir. Kısım 4, Bölüm 7'nin dallanma gruplarını ve üst numaralamasını kullanır.

Kısım 2-5'te $K$, ayrık değerlemeli bir tam cisimdir, $\pi$ bir yerel üreteç ve $k$ kalan sınıfı cismidir. $L/K$, derecesi $n$, kalan sınıfı cismi $\ell$ ve bir yerel üreteci $\Pi$ olan sonlu ayrılabilir bir genişlemedir. $e = e(L/K)$ ve $f = f(L/K)$ yazıyoruz. $v_K$ ve $v_L$ değerlemelerinin değer grubu $\mathbb{Z}$'dir ve $v_L$'yi $\bar K$'nin elemanları için de kullanıyoruz.
