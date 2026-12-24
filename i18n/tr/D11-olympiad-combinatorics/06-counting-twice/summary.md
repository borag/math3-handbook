---
title: Özet
source: content/D11-olympiad-combinatorics/06-counting-twice/summary.md
source_hash: "5c6980f6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir kümeyi iki kez saymak için onu bir tablonun 1'leri olarak yazın ve satırları ile sütunları toplayın. Bir küme sisteminin geliş matrisinin satırları kümelerin büyüklüklerini, sütunları ise her noktadan geçen kümelerin sayısını verir (@eq:dbc-rows-columns). Bir satırdaki 1 ikilileri, kümelerin içindeki nokta ikililerini sayar (@eq:dbc-pairs).
- $n$ nokta üzerinde, her biri $k$ noktalı $m$ kümeden oluşan, her noktadan $r$ kümenin ve her nokta ikilisinden $\lambda$ kümenin geçtiği düzenli bir küme sisteminde $nr = mk$, $\lambda \binom{n}{2} = m \binom{k}{2}$ ve $\lambda (n - 1) = r (k - 1)$ olur (@prop:dbc-design). Bunlar kesir verirse sistem yoktur. On kişi arasından dörder kişilik komiteler bunun örneğidir (@ex:dbc-committees).
- Toplam sabitken, $x_i$ değerleri eşit olduğunda $\binom{x_i}{2}$ toplamı en küçüktür (@lem:dbc-convex). Bu, bir ikili sayımını bir sınıra çevirir. $b = 2m + 1$ jüri üyesi arasında her yarışmacı için en az $m^2$ uyuşan ikili vardır ve bundan $k/a \ge (b - 1)/(2b)$ çıkar (@prop:dbc-judges).
- Bir tablo ağırlıklar da tutabilir. Bir permütasyon ile bir sabit noktadan oluşan ikililerin sayısı $n \cdot (n - 1)! = n!$ eder, dolayısıyla $\sum_k k \, p_n(k) = n!$ olur (@prop:dbc-fixed-points) ve rastgele bir permütasyonun ortalama bir tane sabit noktası vardır. Beklenen değerin doğrusallığı da toplamların aynı yer değiştirmesidir.
- Bir çizgede, ortadaki köşeye ve uçlara göre sayılan kirazlar $\sum_v \binom{\deg(v)}{2} = \sum_{\{u, w\}} \lvert N(u) \cap N(w) \rvert$ eşitliğini verir (@eq:dbc-cherries). Üçgen yoksa her ayrıtta $\deg(u) + \deg(v) \le n$ olur ve $e \le n^2/4$ çıkar (@ex:dbc-mantel). 4 uzunluklu döngü yoksa her ikilinin en çok bir ortak komşusu vardır ve $e \le \frac{n}{4} (1 + \sqrt{4n - 3})$ olur (@prop:dbc-no-c4).
- Büyüklüğü $k$ olan bir küme, $n!$ maksimal zincirin $k! \, (n - k)!$ tanesinin üzerinde yer alır ve bir zincir bir antizincirin en çok bir kümesini içerir. Bu yüzden bir antizincir için $\sum_{A} 1/\binom{n}{\lvert A \rvert} \le 1$ olur (@thm:dbc-lym). Bu da Sperner sınırı $\binom{n}{\lfloor n/2 \rfloor}$'yi verir.
- Bir $k$-küme, $(n - 1)!$ devirli sıralamanın $k! \, (n - k)!$ tanesinde bir yaydır ve $n \ge 2k$ için kesişen bir aile, bir devirli sıralamanın en çok $k$ yayını içerir (@lem:dbc-katona). Böylece $k$-kümelerden oluşan kesişen bir ailenin en çok $\binom{n - 1}{k - 1}$ kümesi vardır (@thm:dbc-ekr).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $p_n(k)$ | $1, \dots, n$ sayılarının tam $k$ sabit noktalı permütasyonlarının sayısı | @sec:dbc-weights |
