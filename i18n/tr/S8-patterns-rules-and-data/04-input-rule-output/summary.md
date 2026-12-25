---
title: Özet
source: content/S8-patterns-rules-and-data/04-input-rule-output/summary.md
source_hash: "1dc0319c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bölümün başında Eren'in kutu makinesi 3'ü 7'ye, 10'u 21'e çevirdi. Kuralı “$\times 2$, sonra $+ 1$”, yani $2n + 1$'dir ve her sütuna uyar.
- Bir sayı makinesinin bir kuralı vardır. Girdi içeri girer, çıktı dışarı çıkar. Aynı girdi her zaman aynı çıktıyı verir.
- İki adımlı bir makinede ilk adımın çıktısı ikinci adıma girer. Adımların sırası önemlidir.
- Girdi-çıktı tablosunda girdiler üst satırdadır, çıktıları da onların altındadır.
- Bir tablonun kuralını bulmak için bir kural tahmin edin ve onu her sütunda deneyin. Girdi 1 arttığında çıktı $d$ artıyorsa kural “$\times d$” ile başlar (@prop:iro-goes-up).
- Bir makineyi tersten çalıştırmak için her adımı geri alın ve son adımı ilk önce geri alın (@prop:iro-undo).
