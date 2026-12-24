---
title: Dizilimi çevirin
source: content/S3-multiplying-and-dividing/04-turn-around/01-turn-the-array.md
source_hash: "8200f211"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

21 sayma pulunu @fig:trn-turn (a) içindeki gibi yedişerli 3 satır hâlinde dizin. Şimdi kâğıdı çeyrek tur çevirin. Pullar kâğıdın üzerinde yer değiştirmez ama şimdi (b) içindeki gibi üçerli 7 satır oluşturur. Hiçbir pul eklenmedi ve hiçbir pul çıkarılmadı.

::: figure fig:trn-turn {fig=s3-trn-turn width=1}
(a) yedişerli 3 satır. (b) Çeyrek turdan sonra aynı dizilim: üçerli 7 satır.
:::

Demek ki iki dizilimde de pul sayısı aynıdır: $3 \times 7 = 7 \times 3$. İkisi de 21'dir.

::: proposition prop:trn-any-order (Herhangi bir sırayla çarpın)
İki sayıyı çarptığınızda iki sırada da aynı çarpımı bulursunuz. Örneğin $3 \times 7 = 7 \times 3 = 21$. Buna yer değiştirme kuralı diyoruz.
:::

::: proof (Neden işe yarar)
Yedişerli 3 satırdan bir dizilim yapın. Bu dizilimde $3 \times 7$ nesne vardır. Onu çeyrek tur çevirin. Satırlar sütun, sütunlar satır olur. Böylece üçerli 7 satır elde edersiniz: $7 \times 3$ nesne. Çevirmek hiçbir nesne eklemez ve hiçbir nesne çıkarmaz, bu yüzden iki çarpım aynıdır. Bu her dizilim için geçerlidir. Bu yüzden hangi iki sayıyı çarparsanız çarpın, sonuç aynı kalır.
:::

::: example ex:trn-big-small (Kısa yoldan sayın)
$2 \times 9$ kaçtır? Dokuzar dokuzar 2 adım mı sayacaksınız? Bu zor. Yerlerini değiştirin: $9 \times 2$, 9'un iki katıdır, yani 18'dir. Demek ki $2 \times 9 = 18$.
:::

::: pitfall pit:trn-not-for-minus (Yalnızca çarpma ve toplama için)
Eren şöyle diyor: “Her işlemin sırasını değiştirebilirim.” $+$ ve $\times$ için sıra cevabı değiştirmez. Ama $7 - 3 = 4$, $3 - 7$ ise 4 değildir: 3 puldan 7 pul çıkaramazsınız. Yer değiştirme kuralı çarpma ve toplama içindir.
:::

::: check chk:trn-turn
1. $4 \times 6 = 24$. $6 \times 4$ kaçtır?
2. Beşerli 2 satırdan bir dizilim çizin. Onu çevirin. Şimdi kaç satırı var?
3. Hangisini saymak daha kolaydır: $3 \times 10$ mu, $10 \times 3$ mü?
:::
