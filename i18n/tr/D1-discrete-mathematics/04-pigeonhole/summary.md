---
title: Özet
source: content/D1-discrete-mathematics/04-pigeonhole/summary.md
source_hash: "0b3c2039"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $n + 1$ elemanlı bir kümeden $n$ elemanlı bir kümeye giden hiçbir fonksiyon bire bir değildir (@thm:pigeonhole). İspat, liflerin eleman sayılarını toplama ilkesiyle toplar. İlke, iki nesnenin aynı kutuyu paylaştığını, hangi nesneler olduğunu söylemeden ispatlar.
- $m$ nesne $n$ kutuya girdiğinde, bir kutu bunlardan en az $\lceil m/n \rceil$ tanesini tutar (@thm:pigeonhole-general) ve bu sınır keskindir. Bu, sayılardan birinin en az ortalama kadar olduğu olgusunun (@prop:pig-average) tam sayılar için hâlidir.
- Asıl sanat kutuların seçimidir. Kalanlar, toplamı $n$'ye bölünen bir blok verir (@prop:pig-block-sum). Tek çarpanlar, $\{1, \dots, 2n\}$ kümesinden alınan $n + 1$ sayı arasında bir bölen ikilisi verir (@prop:divisor-pair). Küçük kareler birbirine yakın iki nokta verir (@ex:pig-square-points).
- Her $\alpha$ gerçek sayısı ve $n \ge 1$ için $\lvert q\alpha - p \rvert \le 1/(n + 1)$ eşitsizliğini sağlayan $1 \le q \le n$ ve $p$ vardır (@thm:dirichlet-approximation). Böylece bir irrasyonel sayıya $1/q^2$'den daha yakın sonsuz sayıda $p/q$ kesri vardır (@cor:pig-dirichlet-infinite); bir rasyonel sayı için ise böyle yalnızca sonlu sayıda kesir vardır.
- $rs + 1$ farklı sayıdan oluşan her dizi, uzunluğu $r + 1$ olan artan bir alt diziye ya da uzunluğu $s + 1$ olan azalan bir alt diziye sahiptir (@thm:erdos-szekeres). İspat her terime etiket olarak bir uzunluk ikilisi verir. Azalan dizilerden oluşan bloklar ise $rs$ terimin yetmediğini gösterir.
- Sabır sıralaması bir en uzun artan alt diziyi $O(N \log N)$ sürede bulur: deste sayısı onun uzunluğudur (@alg:patience-sorting, @prop:patience-sorting). $N$ sayının rastgele bir permütasyonunda uzunluğu yaklaşık $2\sqrt{N}$ olan bir artan alt dizi vardır; teorem ise yalnızca $\sqrt{N}$ uzunluğu güvence altına alır.
- Sonsuz sayıda nesne sonlu sayıda kutuya girerse, bir kutu sonsuz sayıda nesne tutar (@thm:pigeonhole-infinite). Bu ilke tekrar tekrar kullanılınca her gerçek sayı dizisinin monoton bir alt dizisi olduğu çıkar (@prop:pig-infinite-monotone); bu, Bölüm 14'teki sonsuz Ramsey teoreminin örüntüsüdür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lceil x \rceil$ | $x$'in tavanı, $x$'ten küçük olmayan en küçük tam sayı | @sec:general-form |
| $\lfloor x \rfloor$ | $x$'in tam değeri, $x$'ten büyük olmayan en büyük tam sayı | @sec:dirichlet-approximation |
