---
title: Cisim genişlemeleri ve derece
source: content/A5-galois-theory/01-field-extensions/index.md
source_hash: "dd1d15a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mutlak değerleri en çok 3 olan $(a, b)$ tam sayı ikililerini işaretleyin ve her ikiliyi $a + b\sqrt 2$ gerçek sayısına gönderin (@fig:fext-opening). İkililer ızgarası iki boyutludur ama sayılar tek bir doğru üzerinde durur ve hiçbir iki ikili aynı sayıya düşmez. $a$ ve $b$ rasyonel olmak üzere $a + b\sqrt 2$ sayıları bir cisim oluşturur. Bu cisim $\mathbb{R}$ içinde yer alır, ama $\mathbb{Q}$ üzerinde bir düzlemdir ve tabanı $1$ ile $\sqrt 2$'dir. Boyutu olan 2, $\sqrt 2$'nin rasyonel sayılardan ne kadar uzak olduğunun ilk ölçüsüdür.

::: figure fig:fext-opening {fig=a5-fext-opening width=0.95}
Solda: $\lvert a \rvert, \lvert b \rvert \le 3$ olan $(a, b)$ ikilileri bir ızgaranın noktaları olarak. Sağda: aynı ikililer gerçek doğru üzerinde $a + b\sqrt 2$ sayılarına gönderilmiş, üçü iki panelde de işaretli. $\sqrt 2$ irrasyonel olduğu için hiçbir iki ikili aynı sayıyı vermez. Böylece $\mathbb{Q}(\sqrt 2)$ cismi hem gerçek sayılardan oluşan bir doğru hem de $\mathbb{Q}$ üzerinde bir düzlemdir.
:::

Galois teorisi iki cisim arasında kalan cisimleri ve küçük cismi sabit bırakan simetrileri inceler. Simetrilerden önce cisimlerin kendilerine ve onları ölçmenin bir yoluna ihtiyacımız var. Bu bölüm elle hesap yapabileceğiniz dört cisimle başlar: $\mathbb{Q}(\sqrt 2, \sqrt 3)$, $\mathbb{Q}(\sqrt[3]{2})$, birim köklerin oluşturduğu $\mathbb{Q}(i)$ ve $\mathbb{Q}(\omega)$ cisimleri ve dört elemanlı $\mathbb{F}_4$ cismi. Sonra bunların ortak biçimini kesin olarak tanımlar. Bir $L/K$ cisim genişlemesi, $K$'yi içeren bir $L$ cismidir ve $[L : K]$ derecesi, $L$'nin $K$ üzerinde bir vektör uzayı olarak boyutudur. $L$'nin bir elemanı, $K$ üzerinde bir polinomun kökü ise cebirseldir ve o zaman onun ürettiği $K(\alpha)$ cismi, minimal polinomu $m$ için $K[x]/(m)$ olur. Kule yasası dereceleri çarpar ve onunla, minimal polinomunu hesaplamadan $\sqrt 2 + \sqrt[3]{3}$ sayısının derecesinin 6 olduğunu gösterebiliriz. Kısa bir Go paketi bu cisimlerde kesin rasyonel sayılarla hesap yapar: çarpımlar, tersler, normlar, izler ve minimal polinomlar. Sonraki her bölüm onu kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{Q}(\sqrt 2, \sqrt 3)$ ve $\mathbb{Q}(\sqrt[3]{2})$ gibi cisimlerde toplamları, çarpımları ve tersleri elle ve genişletilmiş Öklid algoritmasıyla hesaplamak;
- cebirsel bir elemanın minimal polinomunu ve derecesini bulmak ve bir polinomun minimal polinom olduğunu ispatlamak;
- dereceleri kule yasasıyla hesaplamak ve küçük bir genişlemenin ara cisimler kafesini çizmek;
- bir elemanın normunu ve izini, bir matrisin determinantı ve izi olarak hesaplamak;
- cebirsel elemanların toplamlarının, çarpımlarının ve terslerinin cebirsel olduğunu ispatlamak.

## Ön koşullar

A2'den [[field|cisimleri]] ve onların [[characteristic|karakteristiğini]] (Bölüm 1), [[extension-degree|cisim genişlemesinin derecesini]] ve kule yasasını (Kısım 1.7), bir operatörün [[minimal-polynomial|minimal polinomunu]] ve [[irreducible-polynomial|indirgenemez polinomları]] (Bölüm 5) ve [[companion-matrix|eşlik matrisini]] (Bölüm 7) bilmeniz gerekir. A1'den [[determinant|determinantları]] ve bir matrisin [[trace|izini]] bilmeniz gerekir. A4'ten $K[x]$ [[polynomial-ring|polinom halkasını]], bir [[adjoined-root|eklenen kökün]] $K[x]/(f)$ cismini (Bölüm 2), $\mathbb{Z}[\sqrt d]$ üzerindeki [[ring-norm|normu]] (Bölüm 3) ve [[eisenstein-criterion|Eisenstein ölçütünü]] (Bölüm 6) bilmeniz gerekir. F1'den [[extended-euclidean-algorithm|genişletilmiş Öklid algoritmasını]] bilmeniz gerekir. Okul ciltlerinden [[algebraic-number|cebirsel sayıları]] bilmeniz gerekir.
