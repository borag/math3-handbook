---
title: Çarpma kuralı
source: content/S13-data-and-chance/09-trees-tables/03-tre-product.md
source_hash: "72ed3298"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

2 ilk dalı ve her birinden sonra 3 dalı olan bir ağacın $2 \times 3 = 6$ yolu vardır. 6 satırı ve 6 sütunu olan bir tabloda $6 \times 6 = 36$ hücre vardır. Her yolu çizmeden aşamaların çıktılarını sayabiliriz.

## İki aşamanın çıktılarını saymak

::: theorem thm:tre-product (Sayma için çarpma kuralı)
Bir deneyin ilk aşamasının $m$ sonucu olsun ve bunların her birinden sonra ikinci aşamanın $n$ sonucu olsun. O zaman deneyin $m \times n$ çıktısı vardır.
:::

::: proof
Ağaç şemasını çizin. $m$ ilk dal vardır. Her ilk daldan sonra $n$ ikinci dal gelir ve bunların her biri bir yolu bitirir. Böylece yollar, her ilk dal için bir tane olmak üzere $m$ gruba ayrılır ve her grupta $n$ yol vardır. Her yol bir çıktıdır ve yolların sayısı $m$ terimli $n + n + \ldots + n$ toplamıdır, yani $m \times n$.
:::

$n$ sayısı her ilk sonuçtan sonra aynı olmalıdır, ama sonuçların kendisi değişebilir. 3 pullu bir torbadan geri koymadan çekilirse 3 ilk sonuç vardır ve her birinden sonra 2 ikinci sonuç vardır. Böylece @fig:tre-bag içindeki gibi $3 \times 2 = 6$ çıktı elde edilir.

::: example ex:tre-lock (Bir harf ve bir rakamdan oluşan kilit)
Bir kilit bir kodla açılır: A, B ve C harflerinden biri, sonra 0 ile 9 arasındaki rakamlardan biri. Kaç kod vardır? Leo kodu unutur ve rastgele bir kod dener. Kilidin açılma olasılığını bulun.

Adım 1. İlk aşamanın $m = 3$ sonucu vardır ve her birinden sonra ikinci aşamanın $n = 10$ sonucu vardır.

Adım 2. @thm:tre-product ile $3 \times 10 = 30$ kod vardır.

Adım 3. Eş olasılıklı 30 koddan biri kilidi açar, bu yüzden olasılık $\tfrac{1}{30}$'dir.
:::

::: pitfall pit:tre-add-counts (Toplamak mı, çarpmak mı?)
Mai, kilidin $3 + 10 = 13$ kodu olduğunu söylüyor. Ama her harf her rakamla birlikte kullanılır: A0, A1, ..., A9 zaten 10 koddur ve B ile C de ayrı ayrı 10 kod daha verir. Aşamaların sayıları, satır çarpı sütun gibi, çarpılır.
:::

## Olasılıkları çarpmak

İki aşamalı bir deneyin ikilileri eş olasılıklı olduğunda, çarpma kuralı “birinci aşamada A, sonra ikinci aşamada B” olasılığını da verir.

::: proposition prop:tre-multiply (İki aşamanın olasılıkları çarpılır)
Birinci aşamada $m$, ikinci aşamada $n$ sonucu olan iki aşamalı bir deney alın ve $m \times n$ ikilinin hepsinin eş olasılıklı olduğunu varsayın. A birinci aşamanın bir olayı, B ikinci aşamanın bir olayı olsun. O zaman
$$P(\text{A, sonra B}) = P(\text{A}) \times P(\text{B}).$$
:::

::: proof
A, $m$ ilk sonuçtan $a$ tanesini içersin ve B, $n$ ikinci sonuçtan $b$ tanesini içersin. İlk sonucu A'da, ikinci sonucu B'de olan ikililer, önce $a$ sonuçlu, sonra $b$ sonuçlu iki aşamalı bir deney oluşturur. @thm:tre-product ile, $m \times n$ eş olasılıklı ikili arasında bunlardan $a \times b$ tane vardır. Böylece $P(\text{A, sonra B}) = \tfrac{a \times b}{m \times n} = \tfrac{a}{m} \times \tfrac{b}{n} = P(\text{A}) \times P(\text{B})$.
:::

Okul şenliğinde, @fig:tre-opening içindeki tablonun gösterdiği gibi, $P(\text{tura, sonra kırmızı}) = \tfrac{1}{2} \times \tfrac{1}{3} = \tfrac{1}{6}$ olur. İki zarla $P(\text{iki 6}) = \tfrac{1}{6} \times \tfrac{1}{6} = \tfrac{1}{36}$ ve $P(\text{iki çift sayı}) = \tfrac{1}{2} \times \tfrac{1}{2} = \tfrac{1}{4}$ olur.

Kural, Bölüm 8'deki Leo'nun penaltılarının simülasyonunu da açıklar. @fig:tre-penalties iki penaltının ağacını ve her yolu veren 00 ile 99 arasındaki rakam ikililerini gösteriyor.

::: figure fig:tre-penalties {fig=s13-tre-penalties width=0.9}
İki penaltı. Her biri 0.7 olasılıkla bir gol G, 0.3 olasılıkla bir kaçırma M olur. Gol, 0 ile 6 arasındaki 7 rakamdan biridir. Yapraklar rakam ikililerini sayar: GG için 49, GM için 21, MG için 21 ve MM için 9, toplam 100.
:::

::: example ex:tre-two-goals (İki gol)
100 rakam ikilisinin hepsi eş olasılıklıdır. Gol 7 rakamdan biridir, bu yüzden GG, $7 \times 7 = 49$ ikiliden biridir ve $P(\text{GG}) = \tfrac{49}{100} = 0.7 \times 0.7 = 0.49$ olur. Tam olarak bir gol, GM ya da MG'dir ve $21 + 21 = 42$ ikilisi vardır, bu yüzden olasılığı 0.42'dir. Kontrol edin: $0.49 + 0.42 + 0.09 = 1$.
:::

::: example ex:tre-no-multiply (Örnek olmayan bir durum: geri koymadan)
Bir torbada 2 kırmızı ve 1 mavi pul var ve Mai geri koymadan iki pul çekiyor. Leo çarpıyor: $P(\text{kırmızı}) \times P(\text{kırmızı}) = \tfrac{2}{3} \times \tfrac{2}{3} = \tfrac{4}{9}$. Ama @ex:tre-bag $\tfrac{1}{3}$ bulmuştu. @prop:tre-multiply burada geçerli değildir, çünkü ikinci aşama birinciye bağlıdır. Kırmızı bir pulun ardından kalan 2 pulun yalnızca 1'i kırmızıdır.
:::

::: check chk:tre-product
1. Bir kafe 4 sandviç ve 3 içecek sunuyor. Bir sandviç ve bir içecek için kaç seçim vardır?
2. Bir madenî para ve bir zarla, tura ve sonra 5 gelme olasılığını bulun.
3. Leo bir penaltıyı 0.7 olasılıkla gole çeviriyor. İki penaltıyı da kaçırma olasılığını bulun.
4. Bir çarkın 5 eşit parçası var ve bunlardan 2'si kırmızı. Çark iki kez çevriliyor. Her iki seferde de kırmızı gelme olasılığını bulun.
:::
