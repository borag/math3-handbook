---
title: Bir bölgedeki en iyi seçim
source: content/S14-linear-functions/11-half-planes/04-hpl-stories.md
source_hash: "ee74822f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir atölye masa ve sandalye yapıyor. Bir masa için 4 birim, bir sandalye için 2 birim ahşap gerekiyor. Atölyenin bir haftada 40 birim ahşabı var. Bir masa 2 saatlik iş ister, bir sandalye de 2 saatlik iş ister ve atölyenin 24 saati var. Bir masadan 30 lira, bir sandalyeden 20 lira kazanıyor. En çok kazanmak için her birinden kaç tane yapmalı?

## Bir hikâyenin bölgesi

Masa sayısına $x$, sandalye sayısına $y$ deyin. Ahşap $4x + 2y \leq 40$ verir, yani $2x + y \leq 20$. Saatler $2x + 2y \leq 24$ verir, yani $x + y \leq 12$. Sayılar negatif olamaz, bu yüzden $x \geq 0$ ve $y \geq 0$. Bu dört eşitsizliğin bölgesi bir dörtgendir. Atölye $30x + 20y$ kazanır. Bölgede bu kazancın en büyük olduğu noktayı arıyoruz.

## Bir doğru parçası boyunca değerler

Kazanç $30x + 20y$, $px + qy$ biçiminde bir ifadedir. Sonraki önerme, böyle bir ifadenin bir doğru parçası boyunca nasıl değiştiğini gösterir.

::: proposition prop:hpl-segment (Bir doğru parçası boyunca değerler)
$v = px + qy$ olsun ve $A$ ile $B$ iki nokta olsun, değerleri $v_A$ ve $v_B$ olsun. $0 \leq t \leq 1$ için, $A$'dan $B$'ye giden yolun $t$ payı kadar ilerisinde bulunan noktanın değeri $v_A + t \times (v_B - v_A)$'dır. Yani $AB$ doğru parçası üzerindeki her değer $v_A$ ile $v_B$ arasındadır ve doğru parçası üzerindeki en büyük değer $A$'dadır ya da $B$'dedir.
:::

::: proof
$A = (a_1, a_2)$ ve $B = (b_1, b_2)$ olsun. $A$'dan $B$'ye giden yolun $t$ payı kadar ilerisindeki nokta, Bölüm 4'teki gibi, $(a_1 + t(b_1 - a_1), a_2 + t(b_2 - a_2))$'dir. Değeri şudur:
$$p a_1 + pt(b_1 - a_1) + q a_2 + qt(b_2 - a_2) = v_A + t \times (v_B - v_A).$$
$t$ 0'dan 1'e giderken bu değer $v_A$'dan $v_B$'ye gider ve ikisinin arasında kalır.
:::

Bölgenin kenarları köşeler arasındaki doğru parçalarıdır. @prop:hpl-segment uyarınca her kenar üzerindeki en büyük değer bir köşededir. Bölgenin içindeki bir nokta, kenarların iki noktası arasındaki yatay bir doğru parçası üzerinde bulunur. Bu yüzden değeri, bu kenar noktalarından birindeki değerden büyük değildir. Böylece bölgenin en büyük değeri bir köşededir.

::: example ex:hpl-workshop (Masalar ve sandalyeler)
En büyük kazancı veren planı bulun.

Adım 1. Köşeleri bulun. Üçü kolaydır: $(0, 0)$; $2x + y = 20$ ile $y = 0$'ın kesiştiği $(10, 0)$; $x + y = 12$ ile $x = 0$'ın kesiştiği $(0, 12)$. Dördüncü köşe $2x + y = 20$ ve $x + y = 12$ denklemlerini sağlar. Bölüm 8'deki gibi denklemleri çıkarmak $x = 8$ verir, sonra $y = 4$ olur.

Adım 2. Köşeleri dört eşitsizliğin hepsinde kontrol edin. Örneğin $(10, 0)$ için $10 + 0 \leq 12$, $(0, 12)$ için $0 + 12 \leq 20$ olur.

Adım 3. Köşelerdeki kazancı lira olarak hesaplayın: $(0, 0)$ için 0, $(10, 0)$ için 300, $(0, 12)$ için 240 ve $(8, 4)$ için $240 + 80 = 320$.

Adım 4. En iyi plan 8 masa ve 4 sandalyedir ve kazanç 320 liradır. Bu plan $32 + 8 = 40$ birim ahşabı ve $16 + 8 = 24$ saati kullanır, yani ikisinin de hepsini.
:::

@fig:hpl-workshop bölgeyi ve köşelerindeki değerleri gösteriyor.

::: figure fig:hpl-workshop {fig=s14-hpl-workshop width=0.65}
Atölyenin planları: $2x + y \leq 20$, $x + y \leq 12$, $x \geq 0$ ve $y \geq 0$ eşitsizliklerinin bölgesi. Köşeleri $(0, 0)$, $(10, 0)$, $(8, 4)$ ve $(0, 12)$ sırasıyla 0, 300, 320 ve 240 lira kazanç taşır. En iyi plan $(8, 4)$ köşesidir.
:::

::: example ex:hpl-not-whole (Örnek olmayan bir durum: koordinatları doğal sayı olmayan bir köşe)
İkinci bir atölyenin bölgesi $3x + y \leq 20$, $x + 2y \leq 16$, $x \geq 0$, $y \geq 0$ ve o da $30x + 20y$ kazanıyor. İki eğik sınır doğrusu $\left(\frac{24}{5}, \frac{28}{5}\right)$ noktasında kesişir ve kazanç 256 liradır. Ama atölye $\frac{24}{5}$ masa yapamaz. Koordinatları doğal sayı olan noktalar arasında en iyisi, kazancı 250 lira olan $(5, 5)$'tir ve bu bir köşe değildir. Köşenin koordinatları doğal sayı değilse, yakınındaki koordinatları doğal sayı olan noktaları deneyin.
:::

::: pitfall pit:hpl-words (En fazla ve -den az)
“En fazla 40 birim”, $\leq 40$ demektir: tam 40 kullanmak serbesttir ve sınır doğrusu kesiksizdir. “40 birimden az”, $< 40$ demektir ve doğru kesikli çizilir. “En az”, $\geq$ demektir. Hikâyenin her koşulunu dikkatle okuyun ve elle kontrol edebileceğiniz bir noktayı deneyin.
:::

::: check chk:hpl-stories
1. Bir sınıf tanesi 3 liraya kalem ve tanesi 5 liraya defter alıyor ve en fazla 60 lira harcayabilir. $x$ kalem ve $y$ defter için eşitsizlikleri yazın.
2. Atölyenin $30x + 20y$ kazancını $(0, 12)$ ve $(8, 4)$ köşelerinin orta noktasında bulun ve @prop:hpl-segment ile karşılaştırın.
3. Atölye bir masadan 10 lira, bir sandalyeden 30 lira kazanıyor. Şimdi hangi köşe en iyidir?
4. Bir bölgenin köşeleri $(0, 0)$, $(6, 0)$, $(4, 3)$ ve $(0, 5)$. Bölge üzerinde $x + 2y$ ifadesinin en büyük değerini bulun.
:::
