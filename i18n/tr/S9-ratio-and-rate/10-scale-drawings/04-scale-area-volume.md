---
title: Ölçek, alan ve hacim
source: content/S9-ratio-and-rate/10-scale-drawings/04-scale-area-volume.md
source_hash: "67efe88e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai'nin odası 4 m'ye 3 m ve odanın $1 : 50$ ölçekli planı 8 cm'ye 6 cm. Odanın alanı planın alanının 50 katı mıdır? Planın alanı $8 \times 6 = 48$ cm²'dir. Odanın alanı $400 \times 300 = 120\,000$ cm²'dir. $120\,000 \div 48 = 2500$ eder. Demek ki odanın alanı, planın alanının 50 katı değil, $2500 = 50 \times 50$ katıdır.

## Alan

@fig:scl-area bunun nedenini gösteriyor. Kenarı 1 cm olan bir kare, 2 ve 3 ölçek çarpanıyla büyütülüyor.

::: figure fig:scl-area {fig=s9-scl-area width=1}
Kenarı 1 olan bir kare, 2 ve 3 ölçek çarpanlarıyla büyütülmüş. Kenarı 2 olan karede küçük karenin $2 \times 2 = 4$ kopyası vardır. Kenarı 3 olan karede $3 \times 3 = 9$ kopyası vardır.
:::

::: proposition prop:scl-area (Ölçekte alan)
Bir dikdörtgen $k$ ölçek çarpanıyla büyütülür ya da küçültülür. O hâlde kopyanın alanı, dikdörtgenin alanının $k \times k$ katıdır.
:::

::: proof
Dikdörtgenin uzunluğu $a$, genişliği $b$ olsun. Alanı $a \times b$'dir. Kopyanın uzunluğu $k \times a$, genişliği $k \times b$'dir. Alanı $(k \times a) \times (k \times b)$'dir. Çarpmanın özelliklerine göre bu, $(k \times k) \times (a \times b)$ eder.
:::

Aynısı her şekil için doğrudur, çünkü bir şekil küçük karelerle doldurulabilir ve her küçük karenin alanı $k \times k$ ile çarpılır. Sonraki bir cilt bunu özenle ispatlar.

::: example ex:scl-carpet (Planda bir halı)
$1 : 50$ ölçekli bir planda bir halı 12 cm² yer kaplıyor. Gerçek halının alanı kaçtır?

Plandan odaya ölçek çarpanı 50'dir. Bu yüzden gerçek alan, plandaki alanın $50 \times 50 = 2500$ katıdır: $2500 \times 12 = 30\,000$ cm². 1 m² $100 \times 100 = 10\,000$ cm² olduğundan halı 3 m² yer kaplar.
:::

## Hacim

Bir kutunun maketi de bir kutudur. @fig:scl-volume, kenarı 1 olan bir küpü ve kenarı 2 olan bir küpü gösteriyor.

::: figure fig:scl-volume {fig=s9-scl-volume width=1}
Kenarı 1 olan bir küp ve onun 2 ölçek çarpanıyla büyütülmüş kopyası. Büyük küpte küçük küpün $2 \times 2 \times 2 = 8$ kopyası vardır: dörder tane olan 2 katman.
:::

::: proposition prop:scl-volume (Ölçekte hacim)
Bir kutu $k$ ölçek çarpanıyla büyütülür ya da küçültülür. O hâlde kopyanın hacmi, kutunun hacminin $k \times k \times k$ katıdır.
:::

::: proof
Kutunun uzunluğu $a$, genişliği $b$, yüksekliği $c$ olsun. Hacmi $a \times b \times c$'dir. Kopyanın kenarları $k \times a$, $k \times b$ ve $k \times c$'dir. Hacmi $(k \times a) \times (k \times b) \times (k \times c) = (k \times k \times k) \times (a \times b \times c)$'dir.
:::

::: example ex:scl-model-tank (Bir su deposunun maketi)
Bir su deposunun maketi $1 : 10$ ölçekle yapılıyor. Maket 2 L alıyor. Gerçek depo ne kadar alır?

Maketten depoya ölçek çarpanı 10'dur. Bu yüzden gerçek hacim, maketin hacminin $10 \times 10 \times 10 = 1000$ katıdır: $1000 \times 2 = 2000$ L.
:::

Demek ki uzunluklar, alanlar ve hacimler üç farklı çarpanla değişir: $k$, $k \times k$ ve $k \times k \times k$. $1 : 100$ ölçekli bir maket gemide uzunluklar gerçek gemidekinin 100'de 1'i, güvertenin alanı $10\,000$'de 1'i, gövdenin aldığı miktar ise $1\,000\,000$'da 1'idir.

::: pitfall pit:scl-area-factor (Alan, ölçek çarpanıyla çarpılmaz)
10 cm'ye 15 cm'lik bir fotoğraf 2 ölçek çarpanıyla büyütülüyor. Leo yeni fotoğrafın iki katı kâğıt istediğini söylüyor. Ama iki kenar da iki katına çıkar, yani fotoğraf 20 cm'ye 30 cm olur ve alanı $600$ cm²'dir, bu da $150$ cm²'nin 4 katıdır.
:::

::: check chk:scl-area
1. Kenarı 3 cm olan bir kare 4 ölçek çarpanıyla büyütülüyor. Kopyanın alanını ve bunun ilk karenin alanının kaç katı olduğunu bulun.
2. Bir oda, $1 : 100$ ölçekli bir planda 24 cm² yer kaplıyor. Gerçek alan metrekare cinsinden kaçtır?
3. Kenarı 5 cm olan bir küp $\tfrac{1}{5}$ ölçek çarpanıyla küçültülüyor. Kopyanın hacmi kaçtır ve ilk küpü kaç kopya doldurur?
:::
