---
title: Rasyonel sayıların neden yetmediği
source: content/N1-calculus/01-real-numbers/01-rationals-not-enough.md
source_hash: "1f9d7b7b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rasyonel sayılar, $p$ ve $q \neq 0$ tam sayı olmak üzere $p/q$ kesirleridir. Bunlar $\mathbb{Q}$ kümesini oluşturur. Rasyonel sayıları toplayabilir, çıkarabilir, çarpabilir ve bölebilirsiniz (0'a bölmek hariç) ve herhangi ikisini karşılaştırabilirsiniz. $a < b$ olan iki rasyonel sayının arasında bir üçüncüsü, yani ortalamaları $(a + b)/2$ bulunur. Bu yüzden herhangi iki rasyonel sayının arasında sonsuz tane rasyonel sayı vardır. Çizim yapmak ve ölçmek için rasyonel sayılar yeterli görünür: bir cetvelin gösterdiği her uzunluk, milimetre cinsinden bir rasyonel sayıdır.

Ama rasyonel sayılarda, 2'nin karekökünün olması gereken yerde bir boşluk vardır. F1, Bölüm 3, karesi 2 olan hiçbir rasyonel sayının bulunmadığını ispatlar ve F1, Bölüm 11 şu kümeye bakar:
$$ A = \{ q \in \mathbb{Q} : q > 0 \text{ ve } q^2 < 2 \} . $$ {#eq:reals-set-a}
$A$ kümesi 1'i, $1.4$'ü ve $1.41$'i içerir, çünkü $1.41^2 = 1.9881$. Her elemanı 2'den küçüktür, çünkü $q \ge 2$ ise $q^2 \ge 4$ olur. Yani $A$, $\mathbb{Q}$ içinde üstten sınırlıdır. Soru, $A$'nın $\mathbb{Q}$ içinde bir en küçük üst sınırı olup olmadığıdır: $A$'nın bir üst sınırı olan ve diğer her üst sınırdan küçük olan bir rasyonel sayı. Böyle bir sayının olmadığını gösteriyoruz.

## Bir yaklaşımı iyileştiren dönüşüm

$q > 0$ olan bir rasyonel sayı alın ve şunu oluşturun:
$$ p = \frac{2q + 2}{q + 2} . $$ {#eq:reals-improve}
İki satırlık cebir şunu verir:
$$ p - q = \frac{2 - q^2}{q + 2}, \qquad p^2 - 2 = \frac{2(q^2 - 2)}{(q + 2)^2} . $$ {#eq:reals-improve-facts}
İlk özdeşlik, $q^2 < 2$ olduğunda $p$'nin $q$'nun sağında, $q^2 > 2$ olduğunda solunda yer aldığını söyler. İkincisi, $p^2 - 2$ ile $q^2 - 2$'nin aynı işaretli olduğunu söyler. Yani $q \mapsto p$ dönüşümü bir rasyonel sayıyı boşluğa doğru götürür ve onu hiçbir zaman boşluğun öbür tarafına geçirmez.

::: example ex:reals-improve-numbers (Dönüşüm iş başında)
$A$ içinde yer alan $q = 1$ ile başlayın. Dönüşüm sırasıyla $4/3$, $7/5$, $24/17$ ve $41/29$ değerlerini verir:
$$ 1 < \tfrac{4}{3} < \tfrac{7}{5} < \tfrac{24}{17} < \tfrac{41}{29} \approx 1.41379, \qquad \Bigl(\tfrac{41}{29}\Bigr)^2 - 2 = -\tfrac{1}{841} . $$
$q^2 > 2$ olan $q = 2$ ile başlayın. Dönüşüm sırasıyla $3/2$, $10/7$, $17/12$ ve $58/41$ değerlerini verir:
$$ 2 > \tfrac{3}{2} > \tfrac{10}{7} > \tfrac{17}{12} > \tfrac{58}{41} \approx 1.41463, \qquad \Bigl(\tfrac{58}{41}\Bigr)^2 - 2 = \tfrac{2}{1681} . $$
İki zincir aynı boşluğa iki yandan yaklaşır. Dört adımdan sonra aralarındaki fark $58/41 - 41/29 = 1/1189$ olur.
:::

::: proposition prop:reals-rationals-gap (Rasyonel sayılardaki boşluk)
@eq:reals-set-a ile verilen $A$ kümesinin en büyük elemanı yoktur ve $\mathbb{Q}$ içindeki üst sınırlarından oluşan kümenin en küçük elemanı yoktur. Yani $A$'nın $\mathbb{Q}$ içinde bir en küçük üst sınırı yoktur.
:::

::: proof
$q \in A$ olsun. O zaman $q^2 < 2$ olur ve @eq:reals-improve-facts, $p > q$ ve $p^2 < 2$ olan bir $p$ rasyonel sayısı verir. Yani $p \in A$ ve $q$, $A$'nın en büyük elemanı değildir.

Şimdi $b$, $A$'nın rasyonel bir üst sınırı olsun. $1 \in A$ olduğu için $b > 0$ olur. $b^2 > 2$ olduğunu iddia ediyoruz. $b^2 = 2$ durumu olanaksızdır, çünkü karesi 2 olan rasyonel sayı yoktur. $b^2 < 2$ ise $b \in A$ olur ve ispatın ilk yarısı $A$'da $b$'den büyük bir eleman verir. Bu, $b$'nin seçimiyle çelişir. Demek ki $b^2 > 2$. $p$, $b$'nin @eq:reals-improve altındaki görüntüsü olsun. @eq:reals-improve-facts gereğince $p < b$ ve $p^2 > 2$ olur. Her $q \in A$ için $q^2 < 2 < p^2$ olur ve bu yüzden $q < p$ çıkar, çünkü $0 < p \le q$ olsaydı $p^2 \le q^2$ olurdu. Yani $p$, $A$'nın $b$'den küçük bir üst sınırıdır ve $b$ en küçük üst sınır değildir.
:::

::: lean prop:reals-rationals-gap
:::

Sözle söylersek: $A$'nın elemanları $\sqrt{2}$'ye doğru tırmanır ve ona hiç ulaşmaz, üst sınırlar da $\sqrt{2}$'ye doğru iner ve ona hiç ulaşmaz. İkisinin buluşacağı nokta $\mathbb{Q}$ içinde yoktur.

## Gerçek sayılar ne yapmalı

Bir sürecin irrasyonel bir sayıda bitmesi gereken her yerde aynı boşluk ortaya çıkar. $\sqrt{2}$'nin ondalık açılımından gelen $1$, $1.4$, $1.41$, $1.414$ gibi uzunluklar rasyoneldir. Arşimet'in bir dairenin içine çizdiği çokgenlerin alanları da öyledir. Analiz bu tür süreçlerin üzerine kuruludur. Bu yüzden, böyle her sürecin bitebileceği bir yerin bulunduğu bir sayı sistemine ihtiyaç duyar. Gerçek sayılar bu sistemdir. $\mathbb{Q}$'nun aritmetik ve sıralama kurallarının hepsini korur ve bunlara bir kural ekler: üstten sınırlı ve boş olmayan her kümenin bir en küçük üst sınırı vardır. Sonraki iki kısım bu kuralları aksiyom olarak ifade eder.

::: pitfall pit:reals-decimal-is-not-a-proof
“$1.41421356\ldots$ sayısının karesi 2'dir” cümlesi, $\sqrt{2}$'nin var olduğunun henüz bir ispatı değildir. Noktalar sonsuz sayıda basamağın yerine geçer ve sonsuz bir ondalık gösterim, rasyonel sayıların bir limitidir. Tamlık aksiyomu olmadan böyle bir limitin var olduğunu ya da karesinin ne olduğunu bilmiyoruz. İspatı @sec:real-roots verir.
:::

::: check chk:rationals-not-enough
1. @eq:reals-improve dönüşümünü $q = 41/29$ için uygulayın. Sonuç $A$ içinde mi?
2. $1.415$, $A$'nın bir üst sınırı mıdır? Daha küçük bir rasyonel üst sınır bulun.
3. $\{q \in \mathbb{Q} : q^2 < 4\}$ kümesinin $\mathbb{Q}$ içinde bir en küçük üst sınırı var mıdır?
:::
