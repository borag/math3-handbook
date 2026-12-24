---
title: Litre ve kapasite
source: content/S7-shapes-area-and-volume/10-volume-of-boxes/04-cubv-litres.md
source_hash: "02fd4d73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Su ve içecekleri zaten [[litre|litre]] ve [[millilitre|mililitre]] ile ölçüyorsunuz. Litre de bir hacimdir, bu yüzden santimetreküple uyuşması gerekir. Bu kısımda bunun nasıl olduğunu bulacaksınız.

## Bir kap ne kadar alır

Bir sürahinin, bir akvaryumun ve bir kutunun içinde boşluk vardır. Bir kabın **kapasite**si, içindeki boşluğun hacmidir: kabın ne kadar su, kum ya da hava alabileceğidir. Kapasiteyi çoğu zaman litre ya da mililitre ile veririz. Tuğla gibi katı bir cismin hacmini ise küp birimlerle veririz.

## Bir litre bir küptür

@fig:cubv-litre içindeki resme bakın. İç ayrıtları 10 cm olan içi boş bir küp yapın. Tabanında 1 cm'lik $10 \times 10 = 100$ küpten oluşan bir katman yer alır. Küp 10 cm yüksekliğinde olduğu için 10 katman alır, bu da $1000\ \text{cm}^3$ eder. Bu küpü suyla doldurursanız tam bir litre su alır.

::: figure fig:cubv-litre {fig=s7-cubv-litre width=0.7}
(a) 1 cm'lik 10 × 10 küpten oluşan bir katman: 100 cm³. (b) On katman, ayrıtları 10 cm olan bir küp oluşturur. Bu küp 1000 cm³ alır, yani 1 litre. Koyu küp 1 cm³'tür, yani 1 mililitre.
:::

::: proposition prop:cubv-litre (Litre ve santimetreküp)
$$1\ \mathrm{L} = 1000\ \mathrm{cm}^3 \qquad 1\ \mathrm{mL} = 1\ \mathrm{cm}^3 \qquad 1\ \mathrm{m}^3 = 1000\ \mathrm{L}$$
:::

::: proof (Neden işe yarar)
Bir litre, ayrıtları 10 cm olan bir küpün kapasitesidir ve bu küp $10 \times 10 \times 10 = 1000\ \text{cm}^3$ alır. Bir litre aynı zamanda 1000 mL'dir, bu yüzden 1000 mL ile $1000\ \text{cm}^3$ aynıdır ve $1\ \text{mL} = 1\ \text{cm}^3$ olur. 1 m'lik bir küpün ayrıtları 100 cm'dir ve 100 cm, 10 cm'nin 10 katıdır. Bu yüzden küpün içine ayrıtları 10 cm olan $10 \times 10 \times 10 = 1000$ küp sığar, bu da 1000 L eder.
:::

Demek ki 1 cm'lik küçük bir küp 1 mL su alır, bu da yaklaşık 20 damladır. Bir metreküp su, 1 litrelik 1000 şişeyi doldurur.

## Bir akvaryum

::: example ex:cubv-tank (Bir akvaryum)
Bir akvaryum, @fig:cubv-tank içindeki gibi 50 cm uzunluğunda, 40 cm genişliğinde ve 30 cm yüksekliğindedir. Kapasitesi şudur:
$$50 \times 40 \times 30 = 60\,000\ \text{cm}^3.$$
Her litre $1000\ \text{cm}^3$ olduğu için kapasite $60\,000 \div 1000 = 60$ L'dir. Akvaryumdaki suyun derinliği 20 cm'dir, bu yüzden su 50 cm × 40 cm × 20 cm'lik bir kutuyu doldurur: $50 \times 40 \times 20 = 40\,000\ \text{cm}^3$, yani 40 L.
:::

::: figure fig:cubv-tank {fig=s7-cubv-tank width=0.45}
50 cm uzunluğunda, 40 cm genişliğinde ve 30 cm yüksekliğinde bir akvaryum. İçindeki suyun derinliği 20 cm'dir.
:::

Tersinden de gidebilirsiniz. Kim boş akvaryuma 30 L döküyor. Suyun derinliği nedir? 30 L, $30\,000\ \text{cm}^3$ eder. Akvaryumun tabanının alanı $50 \times 40 = 2000\ \text{cm}^2$'dir. @prop:cubv-missing kuralına göre derinlik $30\,000 \div 2000 = 15$ cm'dir.

## Bir taşın hacmi

Bir taşın düz ayrıtları yoktur, bu yüzden üç uzunluğu çarpamazsınız. Su yardımcı olabilir. Taşı, içinde su olan bir kaba koyun. Taş yer kaplar, bu yüzden su yükselir. Yükselen suyun hacmi, taşın hacmiyle aynıdır.

::: example ex:cubv-stone (Kaptaki bir taş)
Cam bir kap 20 cm uzunluğunda ve 15 cm genişliğindedir. İçindeki suyun derinliği 10 cm'dir. Eren içine bir taş koyuyor ve su, @fig:cubv-stone içindeki gibi 12 cm'ye yükseliyor. Su $12 - 10 = 2$ cm yükseldi. Suyun altındaki ek boşluk 20 cm × 15 cm × 2 cm'lik bir kutudur:
$$20 \times 15 \times 2 = 600\ \text{cm}^3.$$
Demek ki taşın hacmi $600\ \text{cm}^3$'tür.
:::

::: figure fig:cubv-stone {fig=s7-cubv-stone width=0.8}
(a) 20 cm uzunluğunda ve 15 cm genişliğinde, 10 cm derinliğinde su olan bir kap. (b) İçine bir taş konunca derinlik 12 cm olur.
:::

Taşın tamamı suyun altında olmalıdır. Taşın bir kısmı suyun üstündeyse, yükselme yalnızca taşın suyun altındaki kısmının hacmini verir.

## Büyük su hacimleri

::: example ex:cubv-pool (Bir yüzme havuzu)
Bir havuz 25 m uzunluğunda ve 10 m genişliğindedir, içindeki suyun derinliği 2 m'dir. Hacmi $25 \times 10 \times 2 = 500\ \text{m}^3$'tür. Her metreküp 1000 L olduğu için havuz $500 \times 1000 = 500\,000$ L su alır.
:::

::: check chk:cubv-litres
1. $3500\ \text{cm}^3$ hacmini litre cinsinden yazın ve 2 L'yi santimetreküp cinsinden yazın.
2. Bir meyve suyu kutusunun içi 10 cm × 5 cm × 4 cm'dir. Kaç mililitre alır?
3. Bir depo 1 m uzunluğunda, 50 cm genişliğinde ve 40 cm yüksekliğindedir. Kapasitesini litre cinsinden bulun.
4. Bir kabın tabanı 30 cm × 20 cm'dir. Kaptaki bir taş suyu 1 cm yükseltiyor. Taşın hacmi nedir?
:::
