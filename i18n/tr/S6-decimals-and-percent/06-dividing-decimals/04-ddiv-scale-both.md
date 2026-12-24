---
title: Ondalık gösterimle bölmek
source: content/S6-decimals-and-percent/06-dividing-decimals/04-ddiv-scale-both.md
source_hash: "ffd41672"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sayı doğrusu üzerindeki sıçramalar kolay sayılarda iyi işler. Peki $4.2 \div 0.06$ işlemini nasıl bulacağız? Bu kısımda ondalık gösterimle bölmeyi, doğal sayıyla bölmeye çevirmeyi öğreneceksiniz.

## Birimi değiştirin

Canan'ın 1.2 m uzunluğunda bir kurdelesi var. Kurdeleyi 0.3 m'lik parçalara kesiyor. Kaç parça elde eder? @fig:ddiv-units içindeki resme bakın. Kurdelenin üstündeki ölçek metre cinsindendir. Kurdelenin altındaki ölçek santimetre cinsindendir.

::: figure fig:ddiv-units {fig=s6-ddiv-units width=1}
1.2 m'lik bir kurdele, 0.3 m'lik parçalara kesiliyor. Üstündeki ölçek metre, altındaki ölçek santimetre cinsindendir.
:::

Metre cinsinden soru $1.2 \div 0.3$ olur. Santimetre cinsinden kurdele 120 cm, her parça 30 cm olur. Bu durumda soru $120 \div 30$ olur. Kurdele ve parçalar değişmez, bu yüzden iki sorunun cevabı aynıdır: 4 parça.

Metreyi santimetreye çevirmek için 100 ile çarparız. İki sayıyı da 100 ile çarptık ve cevap değişmedi.

::: proposition prop:ddiv-scale-both (İki sayıyı da çarpın)
Bir bölmedeki iki sayıyı da sıfırdan farklı aynı sayıyla çarparsak cevap değişmez. Sembollerle, $b$ sıfırdan farklı olmak üzere $a$ ve $b$ sayıları ve sıfırdan farklı $k$ için:
$$(a \times k) \div (b \times k) = a \div b.$$
:::

::: proof (Neden işe yarar)
$a \div b$ işlemi, $a$ içine kaç tane $b$ sığdığını sorar. Hem $a$'yı hem $b$'yi, $k$ kat daha küçük yeni bir birimle ölçün. Her uzunluk artık $k$ kat fazla birimden oluşur; @fig:ddiv-units içinde 1.2 m'nin 120 cm olması gibi. Ama uzunlukların kendisi değişmez, bu yüzden $a$ içine aynı sayıda $b$ uzunluğunda parça sığar. Bir çarpmayla da kontrol edebilirsiniz. $a \div b = q$ ise $q \times b = a$ olur. İki tarafı $k$ ile çarpın: $q \times (b \times k) = a \times k$. Demek ki $(a \times k) \div (b \times k) = q$ olur.
:::

## Böleni doğal sayı yapın

Artık her ondalık gösterimle bölebiliriz. İki sayıyı da 10, 100 ya da 1000 ile çarpın, böylece böldüğümüz sayı bir doğal sayı olsun. Bölüm 2'de bunun her rakamı 1, 2 ya da 3 basamak sola kaydırdığını öğrendiniz. @fig:ddiv-scale-chain içindeki resme bakın.

::: figure fig:ddiv-scale-chain {fig=s6-ddiv-scale-chain width=1}
$4.2 \div 0.06$ işlemi iki adımda. İki sayıyı da 10 ile çarpıp $42 \div 0.6$ elde edin. İkisini yine 10 ile çarpıp $420 \div 6 = 70$ elde edin.
:::

Böylece $4.2 \div 0.06 = 420 \div 6 = 70$ olur. Kontrol edin: $70 \times 0.06 = 4.2$.

Ondalık gösterimle bölmek için şu adımları izleyin.

1. Böldüğünüz sayının ondalık basamaklarını sayın. 0.06'nın 2 basamağı var.
2. Her basamak için iki sayıyı da 10 ile çarpın: burada 100 ile.
3. Elde ettiğiniz doğal sayıya bölün.
4. Bir çarpmayla kontrol edin.

::: example ex:ddiv-tenths-divisor (Onda birlerle bölün)
$7.5 \div 1.5$ işlemini bulun. Bölenin 1 ondalık basamağı var, bu yüzden iki sayıyı da 10 ile çarpın: $75 \div 15 = 5$. Kontrol edin: $5 \times 1.5 = 7.5$.
:::

::: example ex:ddiv-long-scaled (Daha uzun bir bölme)
$9.36 \div 0.4$ işlemini bulun. İki sayıyı da 10 ile çarpın: $93.6 \div 4$. Yazılı bölme 23.4 verir. Kontrol edin: $23.4 \times 0.4 = 9.36$.
:::

::: example ex:ddiv-whole-by-decimal (Ondalık gösterimle bölünen bir doğal sayı)
$3 \div 0.25$ işlemini bulun. İki sayıyı da 100 ile çarpın: $300 \div 25 = 12$. Demek ki 3 L'nin içine 12 tane dörtte bir litre sığar. Bu, S5 ile uyumludur: 1'in içinde 4 tane dörtte bir vardır, o hâlde 3'ün içinde 12 tane vardır.
:::

::: pitfall pit:ddiv-scale-one (İki sayıyı da çarpın)
Eren $4.2 \div 0.06$ işlemini şöyle buluyor: “0.06 çarpı 100 eşittir 6 ve $4.2 \div 6 = 0.7$.” Yalnızca bir sayıyı çarptı. O zaman soru değişir: 0.06'dan 100 kat büyük olan 6'ya böldü, bu yüzden cevabı olması gerekenden 100 kat küçük çıktı. Kontrol edin: $0.7 \times 0.06 = 0.042$, 4.2 değil. İki sayıyı da her zaman aynı sayıyla çarpın.
:::

::: check chk:ddiv-scale-both
1. $2.4 \div 0.6$ ve $0.56 \div 0.08$ işlemlerini bulun.
2. $5 \div 0.02$ işlemini bulun. İki sayıyı neyle çarptığınızı söyleyin.
3. $13.5 \div 0.9$ işlemini bulun. Bir çarpmayla kontrol edin.
:::
