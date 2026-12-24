---
title: Özet
source: content/S4-big-numbers/07-which-comes-first/summary.md
source_hash: "1d5cedaa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bölümün başında Eren 5 tek çıkartma ve 4'lü 3 paket aldı. Toplam $5 + 3 \times 4 = 5 + 12 = 17$ olur, 32 değil.
- Bir ifadenin tek bir değeri olmalıdır. Bir çarpım tek bir miktardır, bu yüzden toplamadan ya da çıkarmadan önce çarpın (@prop:ord-times-first).
- Parantez, önce gelen adımı gösterir: $(5 + 3) \times 4 = 32$ ve $3 \times (4 + 5) = 27$.
- İşlem önceliği: önce parantezler, sonra soldan sağa çarpma ve bölme, sonra soldan sağa toplama ve çıkarma.
- İki sayıyı art arda çıkarmak, onların toplamını çıkarmakla aynıdır: $a - b - c = a - (b + c)$ (@prop:ord-take-two). Bu yüzden $20 - 5 - 3 = 12$ olur, 18 değil.
- İki adımlı bir hikâyede önce gelen adımı, işlem önceliği onu zaten öne almıyorsa parantez içine alın.
- Basit bir hesap makinesi soldan sağa doğru çalışır. Bir hesap makinesini $2 + 3 \times 4$ ile deneyin: değer 14'tür.
