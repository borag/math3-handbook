---
title: Kuralı bulun
source: content/S8-patterns-rules-and-data/04-input-rule-output/03-iro-find-rule.md
source_hash: "97673855"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi Eren'in kutu makinesine geri dönün. Canan üç girdinin çıktısını biliyor: 3 girince 7, 10 girince 21, 4 girince 9 çıkıyor. Canan bir kural tahmin ediyor ve onu bildiği bütün girdilerde deniyor.

::: example ex:iro-guess (Tahmin edin ve deneyin)
Canan'ın ilk tahmini “$+ 4$”, çünkü $3 + 4 = 7$. Sonraki girdide deneyin: $10 + 4 = 14$ ama çıktı 21. Demek ki “$+ 4$” yanlış. Sonraki tahmini “$\times 2$, sonra $+ 1$”. Deneme: $3 \times 2 + 1 = 7$, $10 \times 2 + 1 = 21$ ve $4 \times 2 + 1 = 9$. Üçüne de uyuyor.
:::

Tek bir girdi ve çıktısı birçok kurala uyabilir. 3 ve 7 için “$+ 4$”, “$\times 2$, sonra $+ 1$” ve “$\times 3$, sonra $- 2$” kuralları uyar. Bu yüzden bir kuralı her zaman tablonun her sütununda deneyin.

Girdiler 1, 2, 3, 4 diye gittiğinde daha hızlı bir yol var. Çıktının her seferinde ne kadar arttığına bakın. @fig:iro-find çıktıları dörder dörder artan bir tabloyu gösteriyor.

::: figure fig:iro-find {fig=s8-iro-find width=1}
Girdi 1 artınca çıktı 4 artar. Demek ki makine 4 ile çarpar. O zaman $1 \times 4 = 4$ ve çıktı olan 5, 1 fazladır: kural “$\times 4$, sonra $+ 1$”dir.
:::

::: proposition prop:iro-goes-up (Çıktı, çarpan sayı kadar artar)
“$\times d$, sonra $+ c$” makinesini alın. Girdi 1 artınca çıktı $d$ kadar artar.
:::

::: proof (Neden işe yarar)
Girdi 1 artınca ilk adım bir $d$ daha verir: örneğin $4 \times d$ yerine $5 \times d$. İkinci adım ikisine de aynı $c$'yi ekler. Bu yüzden çıktı $d$ kadar fazladır.
:::

Çıktılar her seferinde 4 artıyorsa önce 4 ile çarpın. Sonra karşılaştırın: $1 \times 4 = 4$ ve 1 için çıktı 5, o hâlde 1 ekleyin. Kural “$\times 4$, sonra $+ 1$”dir, yani $4n + 1$.

::: example ex:iro-find-two (Bir kural bulun)
Bir tabloda girdiler 1, 2, 3, 4 ve çıktılar 8, 11, 14, 17. Çıktılar üçer üçer artıyor, o hâlde 3 ile çarpın. Sonra $1 \times 3 = 3$ ve çıktı 8, o hâlde 5 ekleyin. Kural “$\times 3$, sonra $+ 5$”tir. Girdi 4 ile deneyin: $12 + 5 = 17$. Uyuyor.
:::

::: example ex:iro-find-gaps (Aralıklı girdiler)
Bir tabloda girdiler 2, 4, 6 ve çıktılar 7, 13, 19. Girdiler ikişer ikişer, çıktılar altışar altışar artıyor. Yani girdi 1 artınca çıktı 3 artar: 3 ile çarpın. Sonra $2 \times 3 = 6$ ve çıktı 7, o hâlde 1 ekleyin. Kural “$\times 3$, sonra $+ 1$”dir.
:::

::: pitfall pit:iro-one-pair (Tek bir sütuna uyan kural)
@fig:iro-find içindeki tablo için Eren “1 girince 5 çıkıyor, o hâlde kural $+ 4$” diyor. Girdi 2'de deneyin: $2 + 4 = 6$ ama çıktı 9. Bir kural tablonun her sütununa uymalıdır.
:::

::: check chk:iro-find-rule
1. Kuralı bulun: girdiler 1, 2, 3, 4 ve çıktılar 6, 11, 16, 21.
2. Kuralı bulun: girdiler 1, 2, 3, 4 ve çıktılar 1, 3, 5, 7.
3. 2'yi 10'a çeviren iki farklı kural bulun. Sonra yalnızca birine uyan ikinci bir girdi ve çıktı bulun.
:::
