---
title: İki örneklem arasındaki en büyük uzaklık
source: content/P7-mathematical-statistics/07-empirical-processes/01-dnkc-opening.md
source_hash: "e5943150"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:dnkc-two-samples içindeki iki örneklemin de aynı sürekli dağılımdan geldiğini varsayın. O zaman $1$ olasılıkla $100$ değerin hepsi farklıdır ve en büyük uzaklık yalnızca onların sırasına bağlıdır. Sıralanmış yerlerden $50$'sini birinci örnekleme vermenin $\binom{100}{50}$ yolunun her birinin olasılığı aynıdır. Demek ki en büyük uzaklığın dağılımı her sürekli dağılım için aynıdır ve bu bir sayma işidir. Kısım 7.5 sayar: en az $14/50$ olan bir uzaklığın olasılığı $0.0392$'dir. Bu seyrektir, ama bir farkın ispatı değildir.

Bir limit dağılımı neredeyse aynı sayıyı, $0.0397$'yi verir. Büyüklüğü $n$ olan iki örneklemin $k/n$ uzaklığı için yalnızca $x = \frac kn \sqrt{n/2}$ sayısını kullanır; burada $x = 1.4$'tür. Büyüklükleri farklı olan örneklemler için ve verilen bir dağılım karşısında tek bir örneklem için de işe yarar.

Bu limit dağılımı nereden gelir? Bir $t$ noktasında merkezî limit teoremi $\sqrt n \, (F_n(t) - F(t))$'ye, sonlu sayıda noktada ise vektörler için olan teorem uygulanır. Ama en büyük uzaklık için sonsuz sayıda nokta gerekir. Geriye iki soru kalır:

1. $P_n f$ ortalamaları, sonsuz bir $f$ fonksiyonları sınıfı üzerinde ne zaman düzgün olarak $P f$'ye yakınsar? Bir örnek, $\mathbf{1}_{(-\infty, t]}$'lerin sınıfıdır.
2. $f \mapsto \sqrt n \, (P_n f - P f)$ fonksiyonunun bütünü, en büyük değeri de yakınsayacak biçimde, ne zaman dağılımda yakınsar?

Kısım 7.2-7.4 bu soruları, örtme sayıları küçük olan sınıflar için cevaplar.

::: check chk:dnkc-opening
1. Bir sürekli dağılımdan alınan, büyüklüğü $2$ olan iki örneklemin altı eşit olasılıklı sırası vardır. Bunların kaçı için en büyük uzaklık $1$'dir?
2. Sıçramaları olan bir dağılım için sırayla yapılan akıl yürütme neden geçerli olmaz?
3. $n = 200$ ve $28/200$ uzaklığı için hangi $x$ elde edilir?
:::
