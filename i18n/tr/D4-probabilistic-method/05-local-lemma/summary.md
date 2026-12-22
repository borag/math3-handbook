---
title: "Özet"
source: content/D4-probabilistic-method/05-local-lemma/summary.md
source_hash: "a0912af1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Olayların bir bağımlılık çizgesi, her olayı bağlı olabileceği olaylarla birleştirir; her olay, komşusu olmayan olaylardan karşılıklı bağımsızdır. Bağımsız değişkenlere bağlı olaylar böyle bir çizge verir: ortak bir değişkeni olan iki olayı birleştirin.
- Yerel lemma: $x_i \in [0, 1)$ ağırlıkları için $\mathbb{P}(A_i) \le x_i \prod_{j \in \Gamma(i)} (1 - x_j)$ ise, en az $\prod_i (1 - x_i) > 0$ olasılıkla hiçbir olay gerçekleşmez. Simetrik biçim $e \, p \, (d + 1) \le 1$ olmasını ister.
- Her ayrıtı en çok $d$ başka ayrıtla kesişen $k$-düzgün bir hiperçizgenin, $e (d + 1) \le 2^{k - 1}$ olduğunda B özelliği vardır. Her tümcesi en çok $d$ başka tümceyle kesişen bir $k$-SAT formülü, $e (d + 1) \le 2^k$ olduğunda sağlanabilirdir.
- Lemma $R(k, k) \ge (\sqrt{2}/e + o(1)) \, k \, 2^{k/2}$, $R(3, k)$ için $(k/\ln k)^2$ mertebesinde bir sınır ve $W(k) > \lfloor 2^{k - 1} (k - 1)/(e k^2) \rfloor$ verir.
- $2ed$ renkli listeler, her renk en çok $d$ komşuyla çatıştığında bir uygun boyama verir. $e (\Delta \delta + 1) 2^{-\delta} \le 1$ olan yönlü bir çizgenin uzunluğu çift sayı olan bir döngüsü vardır.
- Yeniden örnekleme algoritması, hiçbir kötü olay kalmayana kadar, gerçekleşen bir kötü olayın değişkenlerini yeniden çeker. Lemmanın koşulu altında, yaptığı yeniden örneklemelerin beklenen sayısı en çok $\sum_i x_i/(1 - x_i)$'dir. İspat tanık ağaçlarını sayar.
- Dengesiz biçim yalnızca, komşusu olmayan olaylardan kaçınıldığında olayların olasılıklarının azalmasını gerektirir. Latin transversaller verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Gamma(i)$ | olayların bir bağımlılık çizgesinde $i$'nin komşularının kümesi | @sec:lll-opening |
| $W(k)$ | $W(2, k)$ van der Waerden sayısı | @sec:lll-ramsey |
| $N^+(v)$ | $v$'nin çıkış komşularının kümesi | @sec:lll-colorings |
| $C(t)$ | $t$ adımında yeniden örneklenen olay | @sec:lll-moser-tardos |
| $\tau(t)$ | $t$ adımının tanık ağacı | @sec:lll-moser-tardos |
