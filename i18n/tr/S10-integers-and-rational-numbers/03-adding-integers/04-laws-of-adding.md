---
title: Toplama işleminin özellikleri
source: content/S10-integers-and-rational-numbers/03-adding-integers/04-laws-of-adding.md
source_hash: "edcc102f"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Leo bir haftalık banka hesabı hareketlerine bakıyor. Pazartesi günü bir komşusuna yardım ettiği için 12 lira alıyor. Salı günü bir kitap için 5 lira, çarşamba günü bir bilet için 8 lira ödüyor. Perşembe günü bir arkadaşından 3 lira geri alıyor, cuma günü de öğle yemeği için 6 lira ödüyor. Haftaya 0 lira ile başlamıştı. Hesabında şimdi ne kadar var? Sayıları tek tek toplayabilir. Daha hızlı bir yol var mı?

## Sıra ve gruplama önemli değildir

0 ya da daha büyük sayılar için toplamanın iki özelliğini biliyorsunuz. Değişme özelliği $a + b = b + a$ der: sıra önemli değildir. Birleşme özelliği $(a + b) + c = a + (b + c)$ der: gruplama önemli değildir. Sayılardan bazıları negatif olduğunda bu özellikler hâlâ geçerli mi? @fig:iad-swap ilk özelliği $-2 + 5$ ve $5 + (-2)$ ile dener.

::: figure fig:iad-swap {fig=s10-iad-swap width=1}
Toplama sırası. (a) 0'dan başlayıp önce $-2$, sonra $+5$ hareketi yapınca 3'e ulaşılır. (b) 0'dan başlayıp önce $+5$, sonra $-2$ hareketi yapınca da 3'e ulaşılır. Böylece $-2 + 5 = 5 + (-2)$.
:::

::: proposition prop:iad-laws (Bütün sayılar için toplamanın özellikleri)
Pozitif, negatif ya da 0 olabilen bütün $a$, $b$ ve $c$ sayıları için:

1. $a + b = b + a$ (değişme özelliği);
2. $(a + b) + c = a + (b + c)$ (birleşme özelliği);
3. $a + 0 = a$.
:::

::: proof
Tam sayıları pul grupları olarak düşünün. $a + b$ toplamı, $a$'nın pullarıyla $b$'nin pullarını bir araya getirdiğinizde elde ettiğiniz gruptur. $b$'nin pullarını $a$'nınkilerle birleştirmek, $a$'nın pullarını $b$'ninkilerle birleştirmekle aynı yığını verir. Böylece $a + b = b + a$. Üç sayıda üç grubu bir araya getirirsiniz. Önce hangi ikisini birleştirdiğiniz önemli değildir, çünkü son yığında aynı pullar olur. Böylece $(a + b) + c = a + (b + c)$. 0 eklemek hiç pul eklememek demektir, bu yüzden $a + 0 = a$. Kesirler ve ondalık gösterimler için hareketleri kullanın: bir hareket zincirinin bittiği nokta yalnızca toplamda ne kadar sağa ve ne kadar sola gittiğinize bağlıdır.
:::

Bu özellikler, birçok sayının toplamının sıra ve gruplama ne olursa olsun tek bir değeri olduğunu söyler. Bu yüzden $-2 + 5 + (-4)$ ifadesini gruplama için parantez kullanmadan yazabiliriz ve sayılarını istediğimiz sırayla toplayabiliriz.

::: example ex:iad-laws (Özellikleri kullanarak hızlı toplama)
1. $-37 + 59 + 37$. Toplamaya göre birbirinin tersi olan sayıları bir araya getirin: $-37 + 37 = 0$. Böylece toplam $0 + 59 = 59$ olur.
2. $-6 + 13 + (-4)$. Negatif sayıları bir araya getirin: $-6 + (-4) = -10$. Sonra $-10 + 13 = 3$.
3. $2.5 + (-7) + 7.5$. $2.5$ ve $7.5$'i toplayın: $10$. Sonra $10 + (-7) = 3$.
:::

::: example ex:iad-laws-non (Örnek olmayan bir durum)
Leo, $8 + (-3)$ toplamındaki sayıların yerini değiştirir ve $3 + (-8)$ yazar. Bu aynı toplam değildir: $8 + (-3) = 5$, ama $3 + (-8) = -5$. Eksi işaretini bir sayıdan öbürüne taşımıştır. İşaret, ait olduğu sayıyla birlikte kalır. Sırayı değiştirdiğinizde her sayı kendi işaretini korur: $8 + (-3) = -3 + 8$.
:::

## Pozitif ve negatif sayıları gruplamak

Bu özellikler, uzun bir toplam için hızlı bir yöntem sağlar. Bütün pozitif sayıları bir gruba, bütün negatif sayıları başka bir gruba alın. Her grubu kendi içinde toplayın, sonra iki sonucu toplayın. @fig:iad-chain, Leo'nun haftasını 0'dan başlayan bir hareket zinciri olarak gösterir.

::: figure fig:iad-chain {fig=s10-iad-chain width=1}
Leo'nun bir haftalık hesabı, 0'dan başlayan ve alttan yukarıya doğru dizilen hareketlerle: $+12$, $-5$, $-8$, $+3$ ve $-6$. Son hareket $-4$'te biter.
:::

::: example ex:iad-collect (Bir haftalık para hesabı)
$12 + (-5) + (-8) + 3 + (-6)$ toplamını bulun.

Adım 1. Pozitif sayıları bir araya getirin. $12 + 3 = 15$.

Adım 2. Negatif sayıları bir araya getirin. Aynı işaretli sayılar için kuralı kullanarak $-5 + (-8) + (-6) = -19$.

Adım 3. İki sonucu toplayın. $15 + (-19)$ toplamındaki sayılar farklı işaretlidir. $19 - 15 = 4$ ve $-19$'un mutlak değeri daha büyüktür. Bu yüzden toplam $-4$'tür.

Adım 4. Soruyu cevaplayın. Leo'nun hesabında $-4$ lira vardır, yani 4 lira borcu vardır. @fig:iad-chain aynı bitiş noktasını gösterir.
:::

Bu yöntemde farklı işaretli sayılar için kural yalnızca bir adımda gerekir. Her grupta aynı işaretli sayılar vardır ve bunları toplamak kolaydır.

::: example ex:iad-scores (Bilgi yarışmasındaki puanlar)
Bir bilgi yarışmasında doğru cevap $+4$, yanlış cevap $-1$ puan getirir, cevap vermemek de 0 puan getirir. Mai'nin cevaplarının puanları $4$, $-1$, $4$, $0$, $-1$, $-1$, $4$, $-1$ şeklindedir. Pozitif puanlarının toplamı $4 + 4 + 4 = 12$ olur. Negatif puanlarının toplamı $-1 + (-1) + (-1) + (-1) = -4$ olur. Toplam puanı $12 + (-4) = 8$'dir.
:::

::: pitfall pit:iad-lose-sign (Her sayı kendi işaretini korur)
Uzun bir toplamı yeniden düzenlerken her sayıyı kendi işaretiyle birlikte yazın. Önce negatif sayıları daire içine almak, sonra her sayıyı bir gruba koyduğunuzda üzerini çizmek işinizi kolaylaştırır. Sonunda gruplarınızdaki sayıları sayın: bu sayı, toplamdaki sayıların adedine eşit olmalıdır.
:::

::: check chk:iad-laws-of-adding
1. $-45 + 18 + 45$ toplamını zihninizden bulun.
2. $-3 + 8 + (-7) + 2 + (-5)$ toplamını pozitif ve negatif sayıları gruplayarak bulun.
3. Bir asansör 0. kattan hareket eder. Sırasıyla $+6$, $-4$, $-5$, $+2$ ve $-3$ kat hareket eder. Sonunda hangi katta olur?
4. $-9 + 4$ ile $4 + (-9)$ aynı toplam mıdır? $9 + (-4)$ ile de aynı mıdır? Açıklayın.
:::
