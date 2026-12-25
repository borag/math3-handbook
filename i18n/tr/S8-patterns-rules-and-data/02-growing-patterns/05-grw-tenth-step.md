---
title: Çizmeden 10. adım
source: content/S8-patterns-rules-and-data/02-growing-patterns/05-grw-tenth-step.md
source_hash: "c62549a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

10\. adımı bilmek için onu çizmeniz gerekmez. Bir tablo yardımcı olur. @fig:grw-table Eren'in kibrit çöpünden karelerinin tablosunu gösteriyor.

::: figure fig:grw-table {fig=s8-grw-table width=1}
Kibrit çöpünden karelerin tablosu. Her adımda kendinden önceki adımdan 3 çöp fazla var. 10. adımda $1 + 3 \times 10 = 31$ çöp var.
:::

10\. adımın sütununu doldurmanın iki yolu var. 3 eklemeye devam edebilirsiniz: 16, 19, 22, 25, 28, 31. Ya da örüntüyü gördüğünüz yolu kullanabilirsiniz: bir çöp ve 10 karenin her biri için 3 çöp. Adım uzaktaysa ikinci yol daha hızlıdır, örneğin 50. adım: $1 + 3 \times 50 = 151$.

::: example ex:grw-table-cross (Artılar için bir tablo)
Canan artıları için bir tablo yapıyor. 1, 2, 3, 4, 5. adımlarda 5, 9, 13, 17, 21 karo var. 10. adım için orta karoyu ve 4 kolu kullanıyor: $1 + 4 \times 10 = 41$. 50. adım için: $1 + 4 \times 50 = 201$.
:::

Eren'in 10. adım için başka bir fikri var. “5. adımda 16 çöp var. 10. adım, 5. adımın iki katı, yani $2 \times 16 = 32$ çöp var.” Tablo ise 31 diyor. @fig:grw-double fazla çöpün nereden geldiğini gösteriyor.

::: figure fig:grw-double {fig=s8-grw-double width=1}
Beşer karelik iki sırada $16 + 16 = 32$ çöp var. Onları uç uca koyun: birinci sıranın sağ çöpü aynı zamanda ikinci sıranın sol çöpüdür. Böylece 10 karelik bir sırada 31 çöp var.
:::

::: pitfall pit:grw-double (Çoğu örüntüde 10. adımdaki sayı, 5. adımdakinin iki katı değildir)
Çoğu büyüyen örüntüde 10. adımdaki sayı, 5. adımdakinin iki katı değildir. 5 karenin iki katını aldığınızda soldaki çöpün de iki katını alırsınız. Ama 10 karelik bir sırada solda yalnızca bir çöp var. İki katını almayın, örüntüyü gördüğünüz yolu kullanın.
:::

::: example ex:grw-double-squares (Kare sayıların iki katı)
5\. kare sayı 25'tir. 10. kare sayı $10 \times 10 = 100$'dür, $2 \times 25 = 50$ değil. 10 satırlı bir karenin satır sayısı 5 satırlı karenin iki katıdır ve her satırın uzunluğu da iki katıdır.
:::

## Oyun: Kurma ve tahmin

Kare karolar ya da sayma pulları ve iki oyuncu gerekir. Bir oyuncu kurucu, öbürü tahmincidir.

1. Kurucu büyüyen bir örüntü düşünür ve onun 1, 2 ve 3. adımlarını gizlice kurar.
2. Kurucu üç adımı gösterir. @fig:grw-game içinde Kim karolardan bir L kuruyor.
3. Tahminci, örüntüyü nasıl gördüğünü ve 10. adımda kaç karo olduğunu söyler.
4. Kurucu 10. adımı kurar ve iki oyuncu da karoları sayar. Doğru tahmin 1 puan kazandırır. Tahminci örüntüyü nasıl gördüğünü de söylerse 1 puan daha kazanır.
5. Yer değiştirin ve yeniden oynayın.

::: figure fig:grw-game {fig=s8-grw-game width=1}
“Kurma ve tahmin” oyununun bir turu. Kim karolardan bir L'nin 1, 2 ve 3. adımlarını kuruyor. 10. adımda kaç karo var?
:::

::: check chk:grw-tenth-step
1. @fig:grw-game içindeki oyunda 10. adımda kaç karo var? Siz bunu nasıl görüyorsunuz?
2. Kim'in L şekilleri için bu tablonun boşluklarını doldurun: 1, 2, 3, 10, 30. adımlarda 3, 5, $\square$, $\square$, $\square$ nokta var.
3. Eren “Artıların 3. adımında 13 karo var, o hâlde 6. adımda 26 karo var” diyor. Haklı mı? Açıklayın.
:::
