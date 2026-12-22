---
title: "Özet"
source: content/D4-probabilistic-method/01-first-moment/summary.md
source_hash: "5556c097"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Birinci moment yöntemi: olayların $X$ sayısı için, bağımsızlık olmadan $\mathbb{E} X = \sum_i \mathbb{P}(A_i)$ ve $\mathbb{P}(X > 0) \le \mathbb{E} X$ olur ve $X$, beklenen değerinin iki yanında da değerler alır.
- Erdős: $\binom{n}{k} (1 - 2^{-k})^{n-k} < 1$ olduğunda, özel olarak $n \ge 2k^2 2^k$ olduğunda, $S_k$ özelliğine sahip $n$ oyunculu bir turnuva vardır. $S_2$ özelliği 7 oyuncu gerektirir ve $Q_7$ bu özelliğe sahiptir.
- Ramsey sayıları: $k! > (k/e)^k$, Erdős'ün sınırını $R(k,k) > (1 + o(1)) k 2^{k/2}/(e\sqrt 2)$'ye keskinleştirir.
- B özelliği: ayrıt sayısı $2^{k-1}$'den küçük olan $k$-düzgün bir hiperçizgenin tek renkli ayrıtı olmayan bir boyaması vardır, dolayısıyla $m(k) \ge 2^{k-1}$. Rastgele ayrıtlar $m(k) < k^2 2^k$, Fano düzlemi de $m(3) = 7$ verir.
- Bollobás: büyüklükleri $a$ ve $b$ olan ve $A_i \cap B_j = \emptyset$ koşulunu ancak ve ancak $i = j$ ise sağlayan $(A_i, B_i)$ ikililerinin sayısı en çok $\binom{a+b}{a}$'dır; bu, rastgele bir sırayla ispatlanır ve aynı sıra Caro-Wei sınırını da ispatlar.
- Liste boyaması: $K_{n,n}$, $n < 2^{k-1}$ olduğunda $k$-seçilebilirdir, $n \ge m(k)$ olduğunda $k$-seçilebilir değildir. Demek ki $\operatorname{ch}(K_{n,n}) = (1 + o(1)) \log_2 n$.
- Erdős: sıfırdan farklı $n$ tam sayıdan oluşan her kümenin $n/3$'ten çok elemanlı bir toplamsız alt kümesi vardır; bu, bir asal modülünde rastgele bir çarpanla ispatlanır. $1/3$ sabiti olabilecek en iyi sabittir.
- Szele: en az $n!/2^{n-1}$ Hamilton yolu olan bir turnuva vardır. Bir sayımın beklenen değeri büyük olduğu hâlde sayım 1'e yakın olasılıkla sıfır olabilir; bu yüzden pozitif sayımlar ikinci momenti gerektirir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S_k$ | bir turnuvanın, her $k$ oyuncunun hepsini yenen başka bir oyuncu bulunması özelliği | @sec:fmm-opening |
| $Q_p$ | bir $p$ asalı modülündeki kalan sınıfları üzerindeki karesel kalan turnuvası | @sec:fmm-opening |
| $m(k)$ | B özelliği olmayan $k$-düzgün bir hiperçizgenin ayrıt sayısının en küçük değeri | @sec:fmm-property-b |
