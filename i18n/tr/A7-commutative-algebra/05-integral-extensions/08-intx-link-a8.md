---
title: "Bağlantı: grup teorisinde cebirsel tam sayılar"
source: content/A7-commutative-algebra/05-integral-extensions/08-intx-link-a8.md
source_hash: "bc612a2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A8, indirgenemez bir karakterin derecesinin grubun mertebesini böldüğünü ispatlamak için $\mathbb{Z}$ üzerinde tam elemanlara gereksinim duyar. Bunları elle ve yalnızca karmaşık sayılar için kurar. A8'i bilen bir okur, onun 7. bölümünü bu bölümün diliyle okuyabilir. Sonraki bölümler bu kısma bağlı değildir.

## Tam elemanlar olarak cebirsel tam sayılar {#sec:intx-link-a8-integers link=A8}

Bir [[algebraic-integer|cebirsel tam sayı]] (@def:bpq-algebraic-integer), $\mathbb{Z} \subseteq \mathbb{C}$ için @def:intx-integral anlamında $\mathbb{Z}$ üzerinde tam olan bir karmaşık sayıdır. A8, Kısım 7.2'nin sonuçları bu bölümün durumlarıdır.

- @prop:bpq-module-criterion modül testi, $A = \mathbb{Z}$ için @thm:intx-integral-criteria teoremidir. A8 onu, $\mathbb{Z}$ bir esas ideal bölgesi olduğundan $\mathbb{Z}^r$'nin bir alt modülünün serbest olduğu olgusuyla ispatlar. Determinant hilesinin böyle bir olguya gereksinimi yoktur, dolayısıyla her halka üzerinde işler.
- Cebirsel tam sayıların bir halka oluşturması (@thm:bpq-ring), @prop:intx-tower önermesinin 3. maddesidir. Bu halka, $\mathbb{Z}$'nin $\mathbb{C}$ içindeki tam kapanışıdır.
- @prop:bpq-rational önermesinin 1. maddesi, @prop:intx-ufd-normal gereğince tam kapalı olan $A = \mathbb{Z}$ için @lem:intx-minpoly lemmasıdır. 2. madde, $\mathbb{Z}$'nin tam kapalı olduğunu söyler. A8 ikisini de Gauss lemmasıyla, bu bölüm ise tek türlü çarpanlamayla ispatlar.

Merkezî karakterlerin değerleri (@prop:bpq-central-integral), @prop:intx-tower önermesinin 1. maddesinin nedeniyle tamdır. $\omega_\chi(E)$ sayılarının $\mathbb{Z}$-gergisi olan $M$ bir halkadır, çünkü sınıf toplamları tam sayı yapı sabitleriyle çarpılır. Sonlu bir $\mathbb{Z}$-cebiridir, dolayısıyla bütün elemanları tamdır. Derecelerin mertebeyi böldüğünün ispatı (@thm:bpq-degree-divides) o zaman bu bölümün tek bir satırıyla biter. $|G|/\chi(1)$ sayısı rasyoneldir ve $\mathbb{Z}$ üzerinde tamdır, dolayısıyla tam kapalı olan $\mathbb{Z}$'nin içindedir.

A8, $A_5$'in bir merkezî karakterinin, $x^2 - 4x - 16$'nın bir kökü olan $2 + 2\sqrt 5$ değerini buldu. @prop:intx-quadratic diliyle bu, izi $4$ ve normu $-16$ olmak üzere $\mathbb{Q}(\sqrt 5)$'in içindedir ve $\varphi = (1 + \sqrt 5)/2$ olmak üzere $4\varphi$'dir. Demek ki $5 \equiv 1 \pmod 4$ olduğundan, $\mathbb{Z}$'nin $\mathbb{Q}(\sqrt 5)$ içindeki tam kapanışı olan $\mathbb{Z}[\varphi]$'nin içindedir. @alg:intx-quadratic programı onun için $t = 4$ ve $n = -16$ döndürür.
