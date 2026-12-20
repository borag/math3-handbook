---
title: Özet
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/summary.md
source_hash: "d76b4e5e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Kayan noktalı sayılarla yapılan her gerçek işlem, en çok $u = \varepsilon_{\mathrm{mach}} / 2$ bağıl hata farkıyla kesindir (@def:nla-machine-epsilon, @eq:nla-model). Bu türden $n$ çarpanın çarpımı $\gamma_n = nu / (1 - nu)$ sabitini verir (@lem:nla-gamma) ve bir iç çarpımın hatası $\gamma_n \sum \lvert x_i y_i \rvert$ olur (@prop:nla-dot).
- Bir algoritmanın cevabı, gerçek verilere bağıl olarak küçük bir uzaklıktaki veriler için kesin cevap ise algoritma geriye doğru kararlıdır (@def:nla-backward-stable). O zaman ileri hata en çok yaklaşık $\kappa$ çarpı geri hata kadardır (@eq:nla-rule).
- Householder QR geriye doğru kararlıdır (@prop:nla-householder-stable). Kısmi pivotlamalı yok etme, uygulamada küçük olan $\rho_n \le 2^{n - 1}$ büyüme çarpanı payıyla geriye doğru kararlıdır (@prop:nla-growth).
- Her kare matris, bir üst Hessenberg matrisine ortogonal olarak benzerdir (@thm:nla-hessenberg) ve kaydırmalı bir QR adımı bu biçimi ve özdeğerleri korur (@thm:nla-qr-step).
- QR algoritması aynı anda hem kuvvet yöntemi hem ters yinelemedir. Wilkinson kaydırmasıyla son alt köşegen elemanı hızla 0'a yakınsar ve her özdeğer için yaklaşık iki adım yeter (@alg:nla-qr).
- Arnoldi yöntemi, $\mathcal{K}_k(A, b)$ Krylov alt uzayının ortonormal bir tabanını ve $H_k = Q_k^{\mathsf T} A Q_k$ Hessenberg matrisini kurar (@def:nla-krylov-subspace, @prop:nla-arnoldi). Simetrik bir $A$ için bu yöntem üç terimli Lanczos indirgeme bağıntısına dönüşür (@eq:nla-lanczos) ve bunun Ritz değerleri önce uçtaki özdeğerleri bulur.
- Eşlenik gradyan yöntemi, hatanın $A$-normunu $\mathcal{K}_k(A, b)$ üzerinde en küçük yapar (@thm:nla-cg-optimal) ve hata en az $\bigl((\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)\bigr)^k$ gibi azalır (@eq:nla-cg-bound).
- $\ell \ge \operatorname{rank} A$ vektörden oluşan rastgele bir örneklem, 1 olasılıkla $A$'nın görüntüsünü gerer (@prop:nla-range-exact). Birkaç ek örnekle hata $\sigma_{k + 1}$'e yakın olur (@eq:nla-halko) ve kuvvet adımları onu daha da yaklaştırır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\varepsilon_{\mathrm{mach}}$ | makine epsilonu, 1'den bir sonraki kayan noktalı sayıya olan uzaklık | @sec:nla-floating-point |
| $\mathcal{K}_{k}(A, b)$ | $b, Ab, \dots, A^{k - 1} b$ ile gerilen Krylov alt uzayı | @sec:nla-krylov |
