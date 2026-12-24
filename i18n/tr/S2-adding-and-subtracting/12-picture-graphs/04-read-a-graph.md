---
title: Grafiğe sorun
source: content/S2-adding-and-subtracting/12-picture-graphs/04-read-a-graph.md
source_hash: "6c9fb7bf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir şekil grafiği birçok soruyu cevaplayabilir. Eren'in sınıfı, okuduğu her kitap için bir satıra bir kitap resmi koyuyor. @fig:pic-books bir haftayı gösteriyor. Her kitap resmi 1 kitabı gösterir.

::: figure fig:pic-books {fig=s2-graph-books width=0.9}
Eren'in sınıfının bir haftada okuduğu kitaplar. Her resim 1 kitabı gösterir.
:::

Perşembe günü sınıf en çok kitabı okuyor: 7. Çarşamba günü en az kitabı okuyor: 3. Ama “en çok” ve “en az” sorularından fazlasını sorabilirsiniz. “Hepsi kaç tane?” ve “Kaç tane fazla?” diye de sorabilirsiniz.

::: proposition prop:pic-all-or-more (Hepsi ya da kaç fazla)
Hepsinin kaç tane olduğunu bulmak için satırların sayılarını toplayın. Bir satırın başka bir satırdan kaç fazla olduğunu bulmak için büyük sayıdan küçük sayıyı çıkarın.
:::

::: proof (Neden işe yarar)
“Hepsi” parçaları bir araya getirip tek bir bütün yapar, bu yüzden bir toplamadır. “Kaç fazla” sorusu, uzun satırdaki resimlerden kısa satırda eşi olmayanları sorar. Bu, iki sayının farkıdır, bu yüzden bir çıkarmadır.
:::

::: example ex:pic-books-week (Hafta boyunca kaç kitap?)
Beş günü toplayın: $4 + 6 + 3 + 7 + 5$. Toplamı on eden çiftleri arayın: $4 + 6 = 10$ ve $3 + 7 = 10$. Sonra $10 + 10 + 5 = 25$. Sınıf hafta boyunca 25 kitap okuyor. Perşembe günü çarşamba gününden $7 - 3 = 4$ kitap fazla okuyor.
:::

::: pitfall pit:pic-add-or-subtract (Soruyu sonuna kadar okuyun)
Kim “Salı günü pazartesi gününden kaç kitap fazla okunuyor?” sorusunu okuyor. “Fazla” sözcüğünü görüp topluyor: $6 + 4 = 10$. Ama “kaç fazla” farkı sorar, bu yüzden cevap $6 - 4 = 2$'dir. Kendinize sorun: satırları bir araya mı getiriyorum, yoksa karşılaştırıyor muyum?
:::

::: check chk:pic-read
1. @fig:pic-books içinde sınıf pazartesi ve salı günleri birlikte kaç kitap okuyor?
2. Cuma günü çarşamba gününden kaç kitap fazla okunuyor?
3. Sınıf hangi iki günde birlikte 10 kitap okuyor? İki cevap bulun.
:::
