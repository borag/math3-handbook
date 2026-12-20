---
title: Özet
source: content/F1-proofs/07-induction/summary.md
source_hash: "362d35b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Doğal sayılar $\mathbb{N} = \{0, 1, 2, \dots\}$ bu kitapta 0'dan başlar. Son özellikleri olan tümevarım aksiyomu şunu söyler: $\mathbb{N}$'nin 0'ı içeren ve $n \mapsto n + 1$ ardılı altında kapalı olan bir alt kümesi $\mathbb{N}$'nin tamamıdır (@def:natural-numbers).
- Bir tümevarımla ispat, başlangıç adımı olan $P(0)$'ı ve tümevarım adımı olan, her $k$ için $P(k) \Rightarrow P(k + 1)$ önermesini ispatlar; o zaman $P(n)$ her $n$ için doğrudur (@thm:induction). Başlangıç 0 yerine herhangi bir $m$ olabilir (@cor:ind-start-at-m).
- Tümevarım, $1 + 2 + \dots + n = n(n + 1)/2$ gibi toplamları (@prop:gauss-sum) ve geometrik toplamı (@prop:finite-geometric-sum), Bernoulli eşitsizliği gibi eşitsizlikleri (@prop:bernoulli-inequality), bölünebilme olgularını ve tromino döşemelerini ispatlar. Daha güçlü bir önermeyi ispatlamak daha kolay olabilir, çünkü daha güçlü bir tümevarım hipotezi verir.
- Yanlış bir tümevarımla ispat çoğu zaman, @pit:ind-horses uyarısındaki atlarda olduğu gibi, akıl yürütmenin kullanıldığı ilk adımda bozulur ya da bir başlangıç adımını atlar.
- Güçlü tümevarım, $P(k + 1)$'i ispatlamak için $P(0), \dots, P(k)$'yi varsayar (@thm:strong-induction). Sıradan tümevarımdan çıkar ve her $n \geq 2$ sayısının asalların çarpımı olduğunu ispatlar. Başlangıç adımlarının sayısını, adımın ne kadar geriye uzandığı belirler.
- $\mathbb{N}$'nin boş olmayan her alt kümesinin bir en küçük elemanı vardır (@thm:well-ordering) ve bu ilke tümevarımı geri verir. En küçük karşı örnek yönteminin temeli budur; $\sqrt{2}$'nin irrasyonel olduğunun en küçük payda ile ispatı buna örnektir.
- Özyinelemeli bir tanım bir başlangıç değeri ve sonraki değeri öncekilerden veren bir kural verir; en çok bir dizi tanımlar (@prop:recursion-unique). Toplam ve çarpım gösterimi, kuvvetler, faktöriyel ve Fibonacci sayıları bu türden tanımlarla verilir; boş toplam 0, boş çarpım 1'dir.
- $F_n$ için özyineleme, yazıldığı gibi çalıştırılınca $2F_{n+1} - 1$ çağrı yapar; @alg:fib-iter algoritmasındaki yineleme $n$ toplama yapar. Tümevarım bir döngü değişmezini ispatlar.
- Pascal kuralı binom katsayılarını tanımlar (@def:binomial-coefficient). Bu katsayılar $n!/(k!(n - k)!)$'ye eşittir, $k$ elemanlı alt kümeleri sayar ve $(a + b)^n = \sum_{k} \binom{n}{k} a^k b^{n-k}$ içindeki sayılardır (@thm:binomial-theorem).
- Lean'de `induction n with | zero => ... | succ k ih => ...` başlangıç adımını ve `ih` hipotezli tümevarım adımını verir; `Finset.sum_range_succ` toplamın özyinelemeli kuralıdır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{N}$ | 0, 1, 2 diye devam eden doğal sayıların kümesi | @sec:natural-numbers |
| $\sum_{i=1}^{n} a_i$ | $i$ 1'den $n$'ye kadar giderken $a_i$ terimlerinin toplamı; boş toplam 0'dır | @sec:recursive-definitions |
| $\prod_{i=1}^{n} a_i$ | $i$ 1'den $n$'ye kadar giderken $a_i$ terimlerinin çarpımı; boş çarpım 1'dir | @sec:recursive-definitions |
| $n!$ | $n$'nin faktöriyeli, 1'den $n$'ye kadar sayıların çarpımı; $0! = 1$ | @sec:recursive-definitions |
| $F_n$ | indisi $n$ olan Fibonacci sayısı | @sec:recursive-definitions |
| $\binom{n}{k}$ | binom katsayısı, $n$'nin $k$'lı kombinasyonu | @sec:binomial-theorem |
