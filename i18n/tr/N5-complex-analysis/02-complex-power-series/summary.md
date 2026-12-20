---
title: Özet
source: content/N5-complex-analysis/02-complex-power-series/summary.md
source_hash: "e4b55164"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\sum a_n (z - c)^n$ kuvvet serisi, $|z - c| < R$ yakınsaklık diskinde mutlak olarak yakınsar ve $1/R = \limsup |a_n|^{1/n}$ olur (@thm:cps-cauchy-hadamard). Çember üzerinde her şey olabilir (@ex:cps-boundary).
- Bir kuvvet serisinin toplamı kendi diskinde holomorftur ve $a_n = f^{(n)}(c)/n!$ olur (@thm:cps-holomorphic, @prop:cps-coefficients).
- Üstel fonksiyon $e^{z + w} = e^z e^w$ ve $e^{x + iy} = e^x(\cos y + i \sin y)$ eşitliklerini sağlar. Periyotları $2\pi i \mathbb{Z}$ kümesidir (@thm:cps-exp-add, @prop:cps-euler-formula, @thm:cps-exp-periodic). @alg:cps-exp onu büyük $|z|$ değerleri için hesaplar.
- Karmaşık sinüs ve kosinüsün yalnızca gerçek sıfırları vardır (@prop:cps-trig-zeros).
- Bir bölgede logaritmanın iki dalı $2\pi i k$ kadar farklıdır ve $L'(z) = 1/z$ olur (@thm:cps-branches). Esas logaritma yarıklı düzlemde tanımlanır ve $\mathbb{C} \setminus \{0\}$ üzerinde hiçbir dal yoktur (@prop:cps-no-global-log).
- Kuvvetler, bir $L$ dalı için $z^a = e^{a L(z)}$ ile verilir ve $|z| < 1$ için $(1 + z)^a = \sum \binom{a}{n} z^n$ olur (@def:cps-power, @prop:cps-binomial).
- Bir kuvvet serisi kendi diskinde analitiktir (@thm:cps-recentering) ve analitik fonksiyonlar holomorftur (@cor:cps-analytic-holomorphic).
