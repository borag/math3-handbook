---
title: Çözümler
source: content/S13-data-and-chance/09-trees-tables/solutions.md
source_hash: "3c853afb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:tre-table
1. Hücreler TT, TY, YT ve YY'dir. Bir yazı ve bir tura TY ya da YT'dir, bu yüzden olasılık $\tfrac{2}{4} = \tfrac{1}{2}$'dir.
2. Y5 ve Y6 hücreleri, yani $\tfrac{2}{12} = \tfrac{1}{6}$.
3. (4, 6), (5, 5) ve (6, 4) ikilileri, yani $\tfrac{3}{36} = \tfrac{1}{12}$. @prop:tre-mirror ile $14 - 10 = 4$ toplamının olasılığı da aynıdır.
4. Tabloda 9 hücre vardır ve bunların 3'ünde, (1, 1), (2, 2) ve (3, 3) hücrelerinde, sayılar eşittir. Olasılık $\tfrac{3}{9} = \tfrac{1}{3}$'dir.
:::

::: answer chk:tre-tree
1. Yollar KK, KE, EK ve EE'dir. Bir kız ve bir erkek KE ya da EK'dir, bu yüzden olasılık $\tfrac{1}{2}$'dir.
2. İlk aşamada 4 dal, her birinden sonra 3 dal vardır: 12 yol.
3. A, 3 yolda birinci, 3 yolda ikincidir, bu yüzden olasılık $\tfrac{6}{12} = \tfrac{1}{2}$'dir.
4. Pullara K, $\text{B}_1$, $\text{B}_2$ ve $\text{B}_3$ deyin. Geri koyarak 16 yol vardır ve 9'unda iki beyaz pul çıkar: $\tfrac{9}{16}$. Geri koymadan 12 yol vardır ve $3 \times 2 = 6$ tanesinde iki beyaz pul çıkar: $\tfrac{6}{12} = \tfrac{1}{2}$.
:::

::: answer chk:tre-product
1. $4 \times 3 = 12$ seçim.
2. $\tfrac{1}{2} \times \tfrac{1}{6} = \tfrac{1}{12}$.
3. $0.3 \times 0.3 = 0.09$.
4. $\tfrac{2}{5} \times \tfrac{2}{5} = \tfrac{4}{25}$.
:::

::: answer chk:tre-three
1. $2 \times 6 \times 4 = 48$ çıktı.
2. En çok bir tura, 0 ya da 1 tura demektir: $\tfrac{1}{8} + \tfrac{3}{8} = \tfrac{1}{2}$.
3. Üç çocuğun ağaç şemasında 8 yol vardır ve bunlardan biri KKK'dir, bu yüzden olasılık $\tfrac{1}{8}$'dir.
4. Yaklaşık $\tfrac{3}{8} \times 800 = 300$ atış.
:::

::: solution exr:tre-two-coins
Hücreler TT, TY, YT ve YY'dir. $P(\text{iki tura}) = \tfrac{1}{4}$. En az bir yazı gelmesi “iki tura gelmemesi” demektir, bu yüzden olasılığı $1 - \tfrac{1}{4} = \tfrac{3}{4}$'tür.
:::

::: solution exr:tre-coin-spinner
Tablonun 2 satırı ve 4 sütunu vardır, yani 8 hücre: T1'den T4'e ve Y1'den Y4'e. $P(\text{Y3}) = \tfrac{1}{8}$. Bir tura ve bir çift sayı T2 ya da T4'tür, bu yüzden olasılığı $\tfrac{2}{8} = \tfrac{1}{4}$'dir.
:::

::: solution exr:tre-dice-same
(1, 1)'den (6, 6)'ya kadar 6 ikilide sayılar aynıdır, bu yüzden olasılık $\tfrac{6}{36} = \tfrac{1}{6}$'dir. 10 toplamı (4, 6), (5, 5) ve (6, 4) ikililerinden gelir, bu yüzden olasılığı $\tfrac{3}{36} = \tfrac{1}{12}$'dir.
:::

::: solution exr:tre-children
Ağaç şemasının yolları KK, KE, EK ve EE'dir. $P(\text{iki erkek}) = \tfrac{1}{4}$ ve $P(\text{en az bir kız}) = 1 - \tfrac{1}{4} = \tfrac{3}{4}$.
:::

::: solution exr:tre-lunch
@prop:tre-three ile $3 \times 4 \times 2 = 24$ öğle yemeği.
:::

::: solution exr:tre-pin-code
Üç rakamlı $10 \times 10 \times 10 = 1000$ kod, dört rakamlı $10 \times 10 \times 10 \times 10 = 10\,000$ kod vardır. Tek bir tahminle kilidin açılma olasılığı $\tfrac{1}{10\,000}$'dir.
:::

::: solution exr:tre-head-six
$P(\text{tura, sonra 6}) = \tfrac{1}{2} \times \tfrac{1}{6} = \tfrac{1}{12}$. $P(\text{yazı, sonra 6 değil}) = \tfrac{1}{2} \times \tfrac{5}{6} = \tfrac{5}{12}$.
:::

::: solution exr:tre-mirror
4 toplamı (1, 3), (2, 2) ve (3, 1) ikililerinden gelir. Ters çevrilince bunlar (6, 4), (5, 5) ve (4, 6) olur. Bunlar, toplamı $14 - 4 = 10$ olan üç ikilidir.
:::

::: solution exr:tre-spinner-sum
Tablonun satırlarında şu toplamlar vardır: 2, 3, 4, 5; sonra 3, 4, 5, 6; sonra 4, 5, 6, 7. 12 hücre arasında 2 ve 7 bir kez, 3 ve 6 iki kez, 4 ve 5 üç kez görünür. En olası toplamlar 4 ve 5'tir ve her birinin olasılığı $\tfrac{3}{12} = \tfrac{1}{4}$'dir.
:::

::: solution exr:tre-bag-without
@thm:tre-product ile $5 \times 4 = 20$ çıktı vardır. İki kırmızı: $3 \times 2 = 6$ çıktı, yani $\tfrac{6}{20} = \tfrac{3}{10}$. İki mavi: $2 \times 1 = 2$ çıktı, yani $\tfrac{2}{20} = \tfrac{1}{10}$. Birer tane: $1 - \tfrac{6}{20} - \tfrac{2}{20} = \tfrac{12}{20} = \tfrac{3}{5}$.
:::

::: solution exr:tre-bag-with
$5 \times 5 = 25$ çıktı vardır. İki kırmızı: $\tfrac{9}{25}$. İki mavi: $\tfrac{4}{25}$. Birer tane: $1 - \tfrac{13}{25} = \tfrac{12}{25}$. Geri koyarak çekince iki kırmızı ($\tfrac{9}{25} = 0.36 > 0.3$) ve iki mavi ($0.16 > 0.1$) daha olasıdır, birer tane ($0.48 < 0.6$) ise daha az olasıdır.
:::

::: solution exr:tre-three-children
8 yolun hepsi eş olasılıklıdır. Tam iki kız: KKE, KEK ve EKK, yani $\tfrac{3}{8}$. En az bir erkek “üç kız olmaması” demektir, yani $1 - \tfrac{1}{8} = \tfrac{7}{8}$.
:::

::: solution exr:tre-dice-max
Her iki zar da 1 ile 5 arasında geldiğinde büyük sayı en çok 5'tir ve bu $5 \times 5 = 25$ ikilide olur. Yani büyük sayı $36 - 25 = 11$ ikilide 6'dır ve olasılığı $\tfrac{11}{36}$'dir. Her iki zar da 1 ile 3 arasında geldiğinde büyük sayı 1, 2 ya da 3'tür ve bu $3 \times 3 = 9$ ikilide olur, bu yüzden olasılık $\tfrac{9}{36} = \tfrac{1}{4}$'dir.
:::

::: solution exr:tre-two-of-three
Tam iki gol GGK, GKG ya da KGG'dir. Bunların her biri, üç rakamlı 1000 bloğun $7 \times 7 \times 3 = 147$ tanesinden gelir. Bu yüzden olasılık $\tfrac{3 \times 147}{1000} = 0.441$'dir.
:::

::: solution exr:tre-check-dice
Hilesiz zarlarda yaklaşık $\tfrac{6}{36} \times 180 = 30$ tane 7 toplamı ve $\tfrac{1}{36} \times 180 = 5$ tane 12 toplamı beklenir. 33 tane 7 toplamı, 30 ile iyi uyuşur. Ama 15 tane 12 toplamı beklenenin üç katıdır: göreli sıklık yaklaşık 0.083, beklenen ise 0.028'dir. Kontrol, zarların hilesiz olduğundan şüphe etmek için bir neden verir ve Mai bunu kontrol etmek için zarları daha çok atmalıdır.
:::

::: solution exr:tre-plates
$23 \times 23 \times 10 \times 10 \times 10 = 529 \times 1000 = 529\,000$ plaka.
:::

::: solution exr:tre-at-least-six
İki atışta da 6 gelmemesi, 36 ikilinin $5 \times 5 = 25$ tanesinde olur. Yani $P(\text{en az bir 6}) = 1 - \tfrac{25}{36} = \tfrac{11}{36}$. Tabloda ikinci atışın 6 olduğu sütunda 6 hücre, birinci atışın 6 olduğu satırda 6 hücre vardır. Leo $6 + 6 = 12$ hücre saydı, ama (6, 6) hücresi ikisinde de bulunur, bu yüzden hücre sayısı yalnızca 11'dir.
:::

::: hint exr:tre-four-rolls
Dört atışta hiç 6 gelmeyen çıktıları sayın ve tümleyen olayı kullanın.
:::

::: solution exr:tre-four-rolls
Dört aşama için çarpma kuralıyla, dört atışın $6 \times 6 \times 6 \times 6 = 1296$ eş olasılıklı çıktısı vardır. Hiç 6 gelmemesi bunların $5 \times 5 \times 5 \times 5 = 625$ tanesinde olur. Yani $P(\text{en az bir 6}) = \tfrac{1296 - 625}{1296} = \tfrac{671}{1296}$. 1296'nın yarısı 648'dir ve $671 > 648$, bu yüzden olasılık $\tfrac{1}{2}$'den büyüktür.
:::

::: hint exr:tre-n-coins
Madenî paraları birer birer ekleyin ve her adımda @thm:tre-product kullanın.
:::

::: solution exr:tre-n-coins
1. Bir madenî paranın 2 çıktısı vardır. $k$ madenî paranın $2^k$ çıktısı varsa, bunların her birinden sonra bir sonraki paranın 2 sonucu vardır, bu yüzden @thm:tre-product ile $k + 1$ madenî paranın $2^k \times 2 = 2^{k + 1}$ çıktısı vardır. Adım adım, $n$ madenî paranın $2^n$ çıktısı vardır. Çıktılar eş olasılıklıdır ve yalnızca birinde hiç tura yoktur, bu yüzden $P(\text{hiç tura yok}) = \tfrac{1}{2^n}$.
2. $P(\text{en az bir tura}) = 1 - \tfrac{1}{2^n}$. Bu olasılık ancak ve ancak $\tfrac{1}{2^n} < \tfrac{1}{100}$, yani $2^n > 100$ ise 0.99'dan büyüktür. $2^6 = 64$ ve $2^7 = 128$ olduğundan en küçük $n$ 7'dir.
:::

::: hint exr:tre-without-less
İki olasılığı da çarpma kuralıyla bulun. Sonra $\tfrac{r - 1}{n - 1}$ ile $\tfrac{r}{n}$'yi içler dışlar çarpımı yaparak karşılaştırın.
:::

::: solution exr:tre-without-less
Geri koyarak çekince $n \times n$ ikili vardır ve bunların $r \times r$ tanesinde iki kırmızı pul çıkar, bu yüzden olasılık $\tfrac{r}{n} \times \tfrac{r}{n}$'dir. Geri koymadan çekince $n \times (n - 1)$ ikili vardır ve bunların $r \times (r - 1)$ tanesinde iki kırmızı pul çıkar, bu yüzden olasılık $\tfrac{r}{n} \times \tfrac{r - 1}{n - 1}$'dir.

İkisinde de pozitif $\tfrac{r}{n}$ çarpanı vardır, bu yüzden $\tfrac{r - 1}{n - 1}$ ile $\tfrac{r}{n}$'yi karşılaştırırız. İkisini de pozitif $n \times (n - 1)$ sayısıyla çarpın. Birincisi $n \times (r - 1) = n \times r - n$, ikincisi $r \times (n - 1) = n \times r - r$ verir. $r < n$ olduğundan $n \times r - n < n \times r - r$ olur. Böylece $\tfrac{r - 1}{n - 1} < \tfrac{r}{n}$ ve geri koymadan çekince iki kırmızı pul daha az olasıdır.
:::
