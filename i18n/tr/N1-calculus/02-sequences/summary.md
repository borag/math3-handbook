---
title: Özet
source: content/N1-calculus/02-sequences/summary.md
source_hash: "4045667f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir dizi, doğal sayılar üzerinde tanımlı bir fonksiyondur. Yakınsayıp yakınsamadığını kuyrukları belirler ve sonlu sayıda terim limitini değiştirmez.
- $a_n \to L$ şu demektir: her $\varepsilon > 0$ için, bütün $n \ge N$ değerlerinde $\lvert a_n - L \rvert < \varepsilon$ olmasını sağlayan bir $N$ vardır (@def:sequence-limit). $a_n \to L$ olmadığını göstermek için hiçbir $N$'nin karşılayamadığı bir $\varepsilon$ verin.
- Limit tektir (@thm:limit-unique) ve yakınsak bir dizi sınırlıdır (@prop:convergent-bounded).
- Limitler toplamlar, çarpımlar ve paydasının limiti sıfırdan farklı olan oranlarla uyumludur (@thm:limit-algebra). Kurallar, parçaların limitlerinin var olmasını ister.
- Limitler kesin olmayan eşitsizlikleri korur, kesin eşitsizlikleri korumaz (@prop:limit-preserves-le). Limitleri aynı olan iki dizinin arasına sıkışan bir dizinin limiti de odur (@thm:squeeze).
- $\lvert r \rvert < 1$ için $r^n \to 0$ (@prop:geometric-sequence-limit), $\sqrt[n]{c} \to 1$, $\sqrt[n]{n} \to 1$ ve $r > 1$ için $n^k/r^n \to 0$. Sınırları Bernoulli eşitsizliği ve binom teoremi verir.
- $a_n \to \infty$, her $M$ yüksekliğinin kalıcı olarak aşılması demektir (@def:tends-to-infinity). Sınırsız bir dizi sonsuza ıraksamak zorunda değildir ve $\infty - \infty$ ile $0 \cdot \infty$ için bir kural yoktur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lim_{n \to \infty} a_n$ | yakınsak bir dizinin limiti | @sec:seq-limit-definition |
| $(a_n) \to L$ | yakınsar; bir dizinin limitine yakınsaması | @sec:seq-limit-definition |
| $\infty$ | sonsuza ıraksayan bir dizinin limitinde sonsuz; gerçek sayı değildir | @sec:seq-infinity |
