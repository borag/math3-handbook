---
title: Özet
source: content/F8-model-theory/01-structures-theories/summary.md
source_hash: "0f68ae93"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir elemanter alt yapı, elemanları hakkındaki her formülün doğruluğunu korur. Bir alt yapı bütün yapıya izomorf olup elemanter olmayabilir (@ex:mstr-even-integers).
- $\mathfrak{M}_A$, $A$'nın elemanları için adlarla birlikte $\mathfrak{M}$'dir (@def:mstr-expansion). Bir teori yeni bir sabit hakkında ne söylüyorsa bütün elemanlar hakkında da onu söyler (@lem:mstr-new-constants).
- İzomorfizma farkıyla, $\mathfrak{M}$'nin atomik diyagramının bir modeli $\mathfrak{M}$'nin bir genişlemesi, elemanter diyagramının bir modeli de $\mathfrak{M}$'nin bir elemanter genişlemesidir (@prop:mstr-diagram).
- Hedef yapı büyüyebiliyorsa bir kısmi elemanter dönüşüm, bütün yapının bir elemanter gömmesine genişler (@thm:mstr-extend-map). Demek ki denk yapıların ortak bir elemanter genişlemesi vardır (@cor:mstr-common-extension).
- Bir elemanter zincirin birleşimi, her üyenin bir elemanter genişlemesidir (@thm:mstr-elementary-chain).
- Bir yapının, verilen bir $X$ kümesini içeren, $\lvert X \rvert + \lvert \mathcal{L} \rvert$'den kendi büyüklüğüne kadar her büyüklükte elemanter alt yapıları vardır (@thm:mstr-downward). Sonsuz bir modeli olan bir teorinin $\lvert \mathcal{L} \rvert$'den başlayarak her büyüklükte bir modeli vardır (@cor:mstr-each-size).
- Modelleri olan, sonlu modeli olmayan ve bir $\kappa \geq \lvert \mathcal{L} \rvert$ büyüklüğünde tek bir modeli olan bir teori tamdır (@thm:mstr-vaught). Bu; sonsuz kümeleri, vektör uzaylarını, yoğun sıralamaları ve cebirsel kapalı cisimleri kapsar (@prop:mstr-spectra).
- $\operatorname{dcl}$ ve $\operatorname{acl}$ sonlu karakterli kapanış operatörleridir (@prop:mstr-closure-rules) ve bir elemanter genişlemede değişmezler (@prop:mstr-closure-extension).
- $\mathfrak{M}^{\mathrm{eq}}$'nun elemanları arasında tanımlanabilir denklik bağıntılarının sınıfları da vardır. Sınıflar hakkındaki bir formül, temsilciler hakkında bir formüldür (@prop:mstr-eq-formulas).
- Bir kod, bir sınıfın yerini alan gerçek bir sıralıdır. Bir cisimde ikililerin kodları vardır (@ex:mstr-codes-field), sonsuz bir kümede ise farklı iki elemandan oluşan ikililerin kodu yoktur (@prop:mstr-pairs).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\varphi(\mathfrak{M})$ | $\mathfrak{M}$ içinde $\varphi$'yi sağlayan sıralıların kümesi | @sec:mstr-opening |
| $\operatorname{Th}(\mathfrak{M})$ | $\mathfrak{M}$ içinde doğru olan cümlelerin kümesi | @sec:mstr-opening |
| $\lvert \mathcal{L} \rvert$ | $\mathcal{L}$'nin formüllerinin sayısı, en az $\aleph_0$ | @sec:mstr-opening |
| $\mathcal{L}(A)$ | her $a \in A$ için bir $c_a$ sabiti eklenmiş $\mathcal{L}$ | @sec:mstr-expansions |
| $\mathfrak{M}_A$ | $a \in A$ için $c_a$ adlarıyla $\mathfrak{M}$ | @sec:mstr-expansions |
| $\operatorname{Diag}(\mathfrak{M})$ | $\mathfrak{M}$'nin atomik diyagramı | @sec:mstr-diagrams |
| $\operatorname{Diag}_{\mathrm{el}}(\mathfrak{M})$ | $\mathfrak{M}$'nin elemanter diyagramı | @sec:mstr-diagrams |
| $I(T, \kappa)$ | $T$'nin $\kappa$ büyüklüğündeki modellerinin izomorfizma farkıyla sayısı | @sec:mstr-vaught |
| $\operatorname{dcl}(A)$ | $A$'nın tanımlanabilir kapanışı | @sec:mstr-closure |
| $\operatorname{acl}(A)$ | $A$'nın bir yapıdaki cebirsel kapanışı | @sec:mstr-closure |
| $\mathfrak{M}^{\mathrm{eq}}$ | sanal elemanlarıyla birlikte $\mathfrak{M}$ | @sec:mstr-imaginaries |
| $T^{\mathrm{eq}}$ | $\mathfrak{M}^{\mathrm{eq}}$ yapılarının teorisi | @sec:mstr-imaginaries |
| $\pi_E$ | bir sıralıyı $a / E$ sınıfına gönderen dönüşüm | @sec:mstr-imaginaries |
