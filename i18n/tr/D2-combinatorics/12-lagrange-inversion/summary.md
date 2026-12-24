---
title: Özet
source: content/D2-combinatorics/12-lagrange-inversion/summary.md
source_hash: "f9a40d46"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\phi(0) \ne 0$ ise $T = x \, \phi(T)$ denkleminin $T(0) = 0$ olan tek bir $T$ çözümü vardır ve $T_{j+1} = x \, \phi(T_j)$ yinelemesi her adımda bir katsayıyı daha sabitler. $F(0) = 0$ ve $F'(0) \ne 0$ olan bir $F$ serisinin bileşke tersi vardır. Bu ters, $\phi = w/F(w)$ için $T = x \, \phi(T)$ denkleminin çözümüdür.
- Lagrange ters çevirme formülü: $[x^n] \, T = \frac{1}{n} [w^{n-1}] \, \phi(w)^n$ ve $[x^n] \, T^k = \frac{k}{n} [w^{n-k}] \, \phi(w)^n$. Bir ispat formal Laurent serilerini kullanır: bir türevin rezidüsü 0'dır ve $F'/F$ ifadesinin rezidüsü $F$'nin mertebesidir.
- Bir düzlem ormanının Łukasiewicz kelimesi, çocuk sayılarını önsırayla listeler. Devir lemmasına göre, $c_i \ge 0$ harflerinden oluşan ve toplamı $n - k$ olan bir kelimenin, $k$ ağaçlı ormanların kelimesi olan tam olarak $k$ döndürmesi vardır. Böylece $i$ çocuklu $n_i$ düğümü olan ormanların sayısı $\frac{k}{N}\binom{N}{n_0, n_1, \dots}$ olur ve bu, Lagrange formülünü bir kez daha ispatlar.
- $n$ iç düğümü olan $m$-li ağaçların sayısı $C^{(m)}_n = \frac{1}{(m - 1)n + 1}\binom{mn}{n}$ ile verilir; bunlar Fuss-Catalan sayılarıdır. Düzgün rastgele bir düzlem ağacı, düzgün bir kelimeden ve onun iyi döndürmesinden elde edilir.
- $T = x \, e^T$ denkleminden şunlar çıkar: $[n]$ üzerinde $n^{n-1}$ köklü etiketli ağaç, $n^{n-2}$ ağaç, kökleri $1, \dots, k$ olan $k \, n^{n-k-1}$ orman ve dereceleri $d_i$ olan $\binom{n-2}{d_1 - 1, \dots, d_n - 1}$ ağaç vardır.
- Lagrange-Bürmann formülü: $[x^n] \, H(T) = \frac{1}{n}[w^{n-1}] \, H'(w)\phi(w)^n$ ve $[x^n] \, H(T)/(1 - x\phi'(T)) = [w^n] \, H(w)\phi(w)^n$. Bu formül $n^n$ dönüşümü, bağlantılı dönüşümleri, Abel özdeşliğini ve Lambert W fonksiyonunun $W(x) = \sum_n (-n)^{n-1} x^n/n!$ serisini verir.
- Bir Galton-Watson ağacının $N$ büyüklüğünün olasılık üreten fonksiyonu $T = x \, \phi(T)$ denklemini sağlar ve Dwass formülü $\mathbb{P}(N = n) = \frac{k}{n}\mathbb{P}(S_n = n - k)$, Lagrange formülünün kendisidir. Sonlu bir $\sigma^2 > 0$ varyansı olan ve $d > 1$ olmak üzere bir $d\mathbb{Z}$ kafesi üzerinde yoğunlaşmamış kritik bir dağılım için $\mathbb{P}(N = n) \sim n^{-3/2}/(\sigma\sqrt{2\pi})$ olur. $N = n$ koşulu altında geometrik dağılım düzgün bir düzlem ağacı verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $[w^{-1}]$ | formal rezidü, bir formal Laurent serisinde $w^{-1}$ teriminin katsayısı | @sec:lgi-formula |
| $W(x)$ | Lambert $W$ fonksiyonu, $w e^w$ fonksiyonunun tersi | @sec:lgi-burmann |
