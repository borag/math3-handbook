---
title: "Özet"
source: content/D4-probabilistic-method/11-derandomization/summary.md
source_hash: "12a03018"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Koşullu beklenen değerler yöntemi, bağımsız rastgele seçimleri, koşullu beklenen değeri düşürmeden sırayla sabitler ve $X \ge \mathbb{E} X$ olan bir noktada biter.
- $O(n + m)$ sürede en az $m/2$ ayrıtlı bir kesim ve bir $k$-SAT formülünün en az $(1 - 2^{-k}) m$ tümcesini sağlayan bir atama bulur. $K_n$'nin en çok $\binom{n}{k} 2^{1 - \binom{k}{2}}$ tek renkli $K_k$ içeren bir boyamasını bulur.
- $\sum_A 2^{-\lvert A \rvert} < 1/2$ ise Bozan, $\Phi$ potansiyelinde ağırlığı en büyük olan bir noktayı alarak Yapan-Bozan oyununu kazanır.
- Bir kötümser kestirici, kötü bir olayın koşullu olasılığını üstten sınırlar ve en az bir seçim için artmaz. Üstel momentlerle, $n$ nokta üzerindeki $m$ kümenin, bütün toplamları $\sqrt{2 n \ln(2m)}$'den küçük olan deterministik bir boyamasını verir.
- $b$ bitin pariteleri $2^b$ nokta üzerinde $2^b - 1$ ikişerli bağımsız bit verir; $\mathbb{F}_p$ üzerinde derecesi $k$'den küçük polinomlar, $p^k$ nokta üzerinde $k$'li bağımsız olan $p$ değişken verir.
- Sabit olmayan $n$ değişkenin $k$'li bağımsız bir uzayının en az $\sum_{i \le k/2} \binom{n}{i}$ noktası vardır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Phi$ | bir Yapan-Bozan oyununun bir konumunun potansiyeli; canlı kazanma kümeleri üzerinden $2^{-f(A)}$'ların toplamı | @sec:drnd-games |
| $\mathbb{F}_p$ | bir $p$ asalı modülünde tam sayıların cismi | @sec:drnd-kwise |
| $Y_S$ | $S$ içindeki bitlerin $\sum_{i \in S} B_i \bmod 2$ paritesi | @sec:drnd-kwise |
