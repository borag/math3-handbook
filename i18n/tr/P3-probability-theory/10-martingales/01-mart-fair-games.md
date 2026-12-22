---
title: Adil oyunlar ve bahis stratejileri
source: content/P3-probability-theory/10-martingales/01-mart-fair-games.md
source_hash: "e0cb7c40"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X_1, X_2, \ldots$ bağımsız hilesiz işaretler olsun: $\mathbb{P}(X_k = 1) = \mathbb{P}(X_k = -1) = \frac12$. Ayrıca $S_n = X_1 + \cdots + X_n$ ve $S_0 = 0$ olsun. Her atışa $1$ yatıran bir oyuncunun $n$ atıştan sonraki serveti $S_n$'dir. Açılış tablosundaki her kural, o ana kadar görülen atışlara bakarak karar verir.

## İki katına çıkarma stratejisi

Oyuncu $1$ yatırır, her kayıptan sonra bahsi iki katına çıkarır ve ilk kazançtan sonra durur. İlk kazanç $k$. atışta gelirse, $1 + 2 + \cdots + 2^{k-2} = 2^{k-1} - 1$ kaybetmiş olur ve $2^{k-1}$ kazanır. Böylece kazancı $1$ olur. İlk kazanç olasılık $1$ ile gelir, bu yüzden kazanç hemen hemen kesin olarak $1$'dir.

Asıl sorun, yol boyunca ihtiyaç duyulan paradır. En çok $m$ bahisle oyuncu $1 - 2^{-m}$ olasılıkla $1$ kazanır ve $2^{-m}$ olasılıkla $2^m - 1$ kaybeder. Ortalama kazanç $(1 - 2^{-m}) - (2^m - 1) 2^{-m} = 0$ olur. @fig:mart-doubling, bu oyunu $m = 10$ ile tekrarlayan bir oyuncuyu gösteriyor. Bahislere bir sınır konmazsa son bahis $2^{k-1}$'in beklenen değeri $\sum_{k \ge 1} 2^{k-1} 2^{-k} = \infty$ olur.

::: figure fig:mart-doubling {fig=p3-mart-doubling width=1.0}
En çok on bahisle iki katına çıkarma stratejisini $3000$ turda oynayan bir oyuncunun toplam kazancı (numpy tohumu $4$). Her tur $1 - 2^{-10}$ olasılıkla $1$ kazandırır ve $2^{-10}$ olasılıkla $1023$ kaybettirir. Üç düşüş, kaybedilen üç turdur ve $3000$ turdan sonraki toplam $-72$'dir.
:::

## Öndeyken durmak

İkinci kural, servet ilk kez $1$'e ulaşana kadar $1$ yatırır. $\tau = \min\{n : S_n = 1\}$ olsun. $p = \frac12$ için P1, @prop:gamblers-ruin gereğince $0$'dan başlayan yürüyüş $-N$'den önce $1$'e $\frac{N}{N + 1}$ olasılıkla ulaşır ve $(-N, 1)$ aralığından çıkmak için geçen ortalama süre $N$'dir. $N \to \infty$ alalım: hemen hemen kesin olarak $\tau < \infty$ ve $S_\tau = 1$ olur, ama $\mathbb{E}[\tau] = \infty$'dur. Burada da ortalama, yalnızca sınırsız bir şey yüzünden değişir: $\tau$'dan önce yürüyüş $0$'ın çok altına inebilir. Sonraki üç kısım adil oyunları (@sec:mart-martingales), stratejileri (@sec:mart-transforms) ve durma zamanlarını (@sec:mart-stopping) kesin biçimde tanımlar.

::: check chk:mart-fair-games
1. En çok $m = 3$ bahisli iki katına çıkarma stratejisinde sonuçları, olasılıklarını ve kazançları listeleyin ve ortalama kazancın $0$ olduğunu kontrol edin.
2. $\tau = \min\{n : S_n = 1\}$ için her $n$ değerinde $\mathbb{E}[S_{\tau \wedge n}] = 0$ olduğunu, buna karşılık $S_{\tau \wedge n} \to 1$ olduğunu göreceğiz. $S_{\tau \wedge n}$'nin hangi değerleri ortalamayı $0$'da tutar?
:::
