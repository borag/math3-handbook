---
title: Makineyi tersten çalıştırın
source: content/S8-patterns-rules-and-data/04-input-rule-output/04-iro-backwards.md
source_hash: "2e248b6c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim, “$\times 3$, sonra $+ 1$” makinesine gizli bir sayı koyuyor ve makineden 31 çıkıyor. Makineye hangi sayıyı koymuş? Bunu bulmak için makineyi tersten çalıştırın. Her adım geri alınmalıdır ve son adım ilk önce geri alınır, @fig:iro-back içindeki gibi.

::: figure fig:iro-back {fig=s8-iro-back width=1}
Üstte: makine ileri doğru, $10 \to 30 \to 31$. Altta: makine sağdan sola, tersten. “$+ 1$” adımını 1 çıkararak geri alın, sonra “$\times 3$” adımını 3'e bölerek geri alın: $31 \to 30 \to 10$.
:::

Son adım “$+ 1$” idi, bu yüzden önce 1 çıkarın: $31 - 1 = 30$. Ondan önceki adım “$\times 3$” idi, bu yüzden sonra 3'e bölün: $30 \div 3 = 10$. Kim makineye 10 koymuş. Kontrol: $10 \times 3 + 1 = 31$.

::: proposition prop:iro-undo (Bir makineyi geri almak)
“$\times d$, sonra $+ c$” makinesini geri almak için önce $c$ çıkarın, sonra $d$'ye bölün. Genel olarak her adımı geri alın ve son adımı ilk önce geri alın.
:::

::: proof (Neden işe yarar)
Önce çorap, sonra ayakkabı giydiğinizi düşünün. Çıkarırken önce ayakkabıyı, sonra çorabı çıkarırsınız. Makinede “$+ c$” en son yapılmıştı, yani en üsttedir: $c$ çıkarın, böylece ilk adımdan çıkan sayıyı bulursunuz. Bu sayı, girdinin $d$ katıdır, bu yüzden onu $d$'ye bölün.
:::

::: example ex:iro-back-two (Girdiyi bulun)
Makine “$\times 4$, sonra $+ 2$” ve çıktı 42. 2 çıkarın: 40. 4'e bölün: 10. Girdi 10'du. Kontrol: $10 \times 4 + 2 = 42$.
:::

::: example ex:iro-back-step (Hangi adım?)
Eren'in kibrit çöpleri $3n + 1$ kuralına uyuyor. Hangi kare sırası için 61 çöp gerekir? Makineyi tersten çalıştırın: $61 - 1 = 60$ ve $60 \div 3 = 20$. 20 karelik sıra için 61 çöp gerekir.
:::

::: pitfall pit:iro-wrong-order (Yanlış sırayla geri almak)
Eren, “$\times 3$, sonra $+ 1$” makinesinin 31 çıktısı için önce bölüyor: $31 \div 3 = 10$ kalan 1 oluyor ve Eren takılıp kalıyor. “$+ 1$” son adımdı, bu yüzden onu ilk önce geri alın.
:::

::: check chk:iro-backwards
1. Makine “$\times 5$, sonra $+ 3$”. Çıktı 48. Girdi neydi?
2. Makine “$+ 6$, sonra $\times 2$”. Çıktı 30. Girdi neydi?
3. “$\times 3$, sonra $+ 1$” makinesine bir doğal sayı koyunca 20 çıkabilir mi? Açıklayın.
:::
