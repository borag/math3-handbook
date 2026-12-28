---
title: Özet
source: content/S22-statistics/11-mistakes/summary.md
source_hash: "bfaa356b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Kesik eksen, $v$ değerini $v - c$ uzunluğu olarak çizer. $0 < c < a < b$ için çizilen $\frac{b - c}{a - c}$ oranı $\frac{b}{a}$ oranından büyüktür (@prop:mis-truncated). Her yönde $k$ katına büyütülen bir resmin alanı $k^2$ katına çıkar (@prop:mis-area).
2. Toplam oran, grupların oranlarının ağırlıklı ortalamasıdır ve ağırlıklar grupların paylarıdır (@prop:mis-rate-weights). Farklı ağırlıklar, her grupta geçerli olan bir karşılaştırmayı tersine çevirebilir. Eşit ağırlıklar bunu yapamaz (@prop:mis-equal-weights).
3. 1973'te Berkeley'de erkeklerin toplam kabul oranı daha yüksekti, ama eşit ağırlıklarla kadınların oranı en az onunki kadar yüksekti (@ex:mis-standard).
4. Zaman içindeki sıra, neden-sonuç ilişkisini göstermez. Uç bir değer nedeniyle seçilen bir grup, yeniden ölçüldüğünde ortalamaya doğru kayar (@prop:mis-regression). Bu yüzden böyle bir gruba yapılan bir eylemin etkisini görmek için rastgele oluşturulmuş bir kontrol grubu gerekir.
5. p-değeri, $H_0$'ın doğru olma olasılığı değildir. Anlamlı çıkan sonuçlardan doğru bir $H_0$'dan gelenlerin oranı $\frac{(1 - f)\alpha}{(1 - f)\alpha + f w}$ olur (@prop:mis-false-share).
6. $k$ hipotezin her birini $\frac{\alpha}{k}$ düzeyinde test etmek, herhangi bir yanlış anlamlı sonuç çıkma olasılığını en çok $\alpha$ tutar (@prop:mis-bonferroni).
7. $\%p_1$ değerinden $\%p_2$ değerine geçiş $p_2 - p_1$ yüzde puandır. Art arda gelen yüzde değişimleri çarpılır (@prop:mis-successive). $p$ kadar bir artış ve ardından eşit bir azalış geriye $1 - p^2$ bırakır (@cor:mis-up-down).
