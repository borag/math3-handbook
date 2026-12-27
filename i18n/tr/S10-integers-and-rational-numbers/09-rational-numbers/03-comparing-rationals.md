---
title: Rasyonel sayıları karşılaştırmak
source: content/S10-integers-and-rational-numbers/09-rational-numbers/03-comparing-rationals.md
source_hash: "8791328d"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Salı günü gölün seviyesi $-\tfrac{2}{3}$ metredir. Pazartesi günü ise $-\tfrac{3}{4}$ metreydi. Su hangi gün daha alçaktaydı? Her iki sayı da $-1$ ile 0 arasındadır, bu yüzden daha yakından bakarız. İkisini de paydası 12 olacak biçimde yazın: $-\tfrac{3}{4} = -\tfrac{9}{12}$ ve $-\tfrac{2}{3} = -\tfrac{8}{12}$. On ikide birliklerle bölünmüş bir doğru üzerinde $-\tfrac{9}{12}$, $-\tfrac{8}{12}$'den bir adım daha soldadır; @fig:rq-compare bunu gösterir. Böylece $-\tfrac{3}{4} < -\tfrac{2}{3}$ olur ve su pazartesi günü daha alçaktaydı.

::: figure fig:rq-compare {fig=s10-rq-compare width=0.9}
On ikide birliklerle $-1$ ile 0 arasındaki sayı doğrusu. $-\tfrac{3}{4} = -\tfrac{9}{12}$ sayısı $-\tfrac{2}{3} = -\tfrac{8}{12}$ sayısının solundadır, bu yüzden daha küçük sayıdır.
:::

Rasyonel sayıların sıralaması, Bölüm 1'deki tam sayılarda olduğu gibi sayı doğrusundaki sıralamadır: soldaki sayı daha küçüktür. İki kural bu sıralamayı kullanmayı kolaylaştırır.

::: proposition prop:rq-same-denominator (Aynı pozitif payda)
$a$ ve $c$ tam sayıları ile 0'dan büyük bir $d$ doğal sayısı için $\tfrac{a}{d} < \tfrac{c}{d}$ olması için gerekli ve yeterli koşul $a < c$ olmasıdır.
:::

::: proof
$\tfrac{a}{d}$ sayısına 0'dan $\tfrac{1}{d}$'lik $a$ adımla ulaşılır: $a$ pozitifse sağa, $a$ negatifse sola gidilir. Aynı şekilde $\tfrac{c}{d}$ sayısına da $\tfrac{1}{d}$'lik $c$ adımla ulaşılır. Böylece $\tfrac{1}{d}$'lik adımlarla bölünmüş doğru üzerinde bu iki sayı, 1'lik adımlarla bölünmüş doğru üzerindeki $a$ ve $c$ tam sayılarıyla aynı yerlerdedir. Adımların büyüklüğünü değiştirdiğimizde noktaların sırası değişmez. Bu yüzden $\tfrac{a}{d}$ sayısı, $a$ sayısı $c$'nin solunda olduğunda ve yalnızca bu durumda $\tfrac{c}{d}$'nin solundadır.
:::

::: proposition prop:rq-mirror-order (Ters işaretli sayılar sıralamayı tersine çevirir)
Bütün $p$ ve $q$ rasyonel sayıları için: $p < q$ ise $-q < -p$ olur.
:::

::: proof
Ters işaretli sayı, sayının 0'a göre simetriğidir ve simetri solu sağa çevirir. $p$ sayısı $q$ sayısının solundaysa $p$'nin simetriği, $q$'nün simetriğinin sağındadır. Böylece $-p$, $-q$'nün sağındadır; bu da $-q < -p$ demektir.
:::

Bu yüzden iki negatif sayıyı karşılaştırmak için mutlak değerlerini karşılaştırın ve cevabı tersine çevirin. Bu, Bölüm 2'deki kuraldır: iki negatif sayıdan [[absolute-value-as-distance|mutlak değeri]] daha büyük olan daha küçüktür.

::: example ex:rq-compare (Rasyonel sayıları karşılaştırma)
1. $-\tfrac{3}{4} < -\tfrac{2}{3}$, çünkü $\tfrac{3}{4} > \tfrac{2}{3}$.
2. $-\tfrac{5}{8} > -\tfrac{7}{8}$, çünkü $-5 > -7$.
3. $-0.3 > -0.35$, çünkü $0.3 < 0.35$.
4. $-\tfrac{1}{100} < \tfrac{1}{1000}$: her negatif sayı her pozitif sayıdan küçüktür.
5. Sırayla: $-5 < -1.5 < -\tfrac{1}{2} < 0 < 2$. Bunlar Bölüm 1'deki sayılardır, şimdi rasyonel sayılar olarak verilmiştir.
:::

::: example ex:rq-compare-non (Örnek olmayan bir durum)
Leo, $-\tfrac{3}{4} > -\tfrac{2}{3}$ olduğunu söylüyor, çünkü $\tfrac{3}{4} > \tfrac{2}{3}$. Mutlak değerleri karşılaştırıyor ve cevabı tersine çevirmeyi unutuyor. $-\tfrac{3}{4}$ sayısı 0'ın solunda ve 0'a daha uzaktır, bu yüzden daha küçüktür.
:::

## Bir listeyi sıralama yöntemi

::: example ex:rq-method-order (Rasyonel sayıları sıralama)
Gölün dört seviyesi $-0.7$, $-\tfrac{2}{3}$, $-\tfrac{3}{4}$ ve $-\tfrac{5}{8}$ metredir. Bunları en alçak olandan başlayarak sıralayın.

Adım 1. Her sayıyı ondalık gösterimle yazın: $-\tfrac{2}{3} = -0.666\ldots$, $-\tfrac{3}{4} = -0.75$ ve $-\tfrac{5}{8} = -0.625$.

Adım 2. Dört sayı da negatiftir. Mutlak değerleri sıralayın: $0.625 < 0.666\ldots < 0.7 < 0.75$.

Adım 3. Negatif sayılar için sıralamayı tersine çevirin: $-0.75 < -0.7 < -0.666\ldots < -0.625$.

Adım 4. Böylece en alçak olandan başlayan sıralama $-\tfrac{3}{4}$, $-0.7$, $-\tfrac{2}{3}$, $-\tfrac{5}{8}$ biçimindedir.
:::

Ortak payda da işe yarar. Payda 120 olduğunda dört sayı $-\tfrac{84}{120}$, $-\tfrac{80}{120}$, $-\tfrac{90}{120}$ ve $-\tfrac{75}{120}$ olur. @prop:rq-same-denominator gereğince sıralama $-90 < -84 < -80 < -75$ eşitsizliğinden çıkar. 120 sayısı 10, 3, 4 ve 8'in [[lcm-of-numbers|en küçük ortak katıdır]].

::: pitfall pit:rq-digits (Rakamlar büyük, sayı küçük)
Ondalık gösterimle yazılmış pozitif sayılarda $0.75 > 0.7$ olur. Ondalık gösterimle yazılmış negatif sayılarda sıralama tersine döner: $-0.75 < -0.7$. Negatif sayıları rakamlarına bakarak sıralamayın. Hangi sayının doğru üzerinde daha solda olduğunu sorun.
:::

::: check chk:rq-comparing-rationals
1. Hangisi daha küçüktür: $-\tfrac{4}{5}$ mü, $-\tfrac{5}{6}$ mi?
2. En küçükten başlayarak sıralayın: $-1.2$, $-\tfrac{5}{4}$, $-1\tfrac{1}{10}$, $-0.9$.
3. $-\tfrac{1}{2}$ ile $-\tfrac{1}{3}$ arasında bir rasyonel sayı bulun.
4. Şafakta sıcaklık $-2.5$ derece, gece ise $-3.2$ derecedir. Hava ne zaman daha soğuktur?
:::
