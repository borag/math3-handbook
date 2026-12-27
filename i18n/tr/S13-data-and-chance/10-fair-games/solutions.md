---
title: Çözümler
source: content/S13-data-and-chance/10-fair-games/solutions.md
source_hash: "54839e8b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:fair-game
1. Her oyuncu $\tfrac{3}{6} = \tfrac{1}{2}$ olasılıkla kazanır, bu yüzden oyun adildir.
2. Mai $\tfrac{2}{6}$ ile, Leo $\tfrac{1}{6}$ ile kazanır, bu yüzden oyun adil değildir.
3. Daha çok tura demek 2 ya da 3 tura demektir: $\tfrac{3}{8} + \tfrac{1}{8} = \tfrac{1}{2}$. Daha çok yazının olasılığı da $\tfrac{1}{2}$'dir, bu yüzden oyun adildir.
4. (1, 1)'den (6, 6)'ya kadar 6 ikili var, bu yüzden Mai $\tfrac{6}{36} = \tfrac{1}{6}$ ile kazanır. Leo $\tfrac{5}{6}$ ile kazanır, bu yüzden oyun adil değildir.
:::

::: answer chk:fair-expected
1. $\tfrac{1}{5} \times 10 + \tfrac{4}{5} \times 0 = 2$.
2. $\tfrac{1}{2} \times 4 + \tfrac{1}{2} \times 1 = 2.5$.
3. $\tfrac{1}{3} \times 3 + \tfrac{1}{3} \times 6 + \tfrac{1}{3} \times 0 = 3$.
4. Oyun başına ortalama kazanç $120 \div 50 = 2.4$'tür, bu yüzden beklenen değer yaklaşık 2.4'tür.
:::

::: answer chk:fair-price
1. $\tfrac{1}{4} \times 10 = 2.5$.
2. Adil fiyat 3.5'tir ve bu, 2 olan fiyattan fazladır. Oyuncular oyun başına yaklaşık $3.5 - 2 = 1.5$ kâr eder.
3. $q : p = \tfrac{1}{3} : \tfrac{2}{3}$ olur, bu da $1 : 2$'ye denktir, bu yüzden Leo 2 puan almalıdır.
4. Oyuncular oyun başına yaklaşık $3 - 2 = 1$ zarar eder, bu yüzden sınıfa yaklaşık $400 \times 1 = 400$ kalır.
:::

::: answer chk:fair-memory
1. $\tfrac{1}{6}$. Zarın hafızası yoktur.
2. İkisinin de olasılığı $\tfrac{1}{16}$'dir.
3. YY, T, YYY ve TT. Listede 3 değişim var.
4. 20 komşu ikili var, bu yüzden yaklaşık $20 \div 2 = 10$ değişim olur.
:::

::: solution exr:fair-die-high
Mai $\tfrac{2}{6} = \tfrac{1}{3}$ ile, Leo $\tfrac{4}{6} = \tfrac{2}{3}$ ile kazanır, bu yüzden oyun adil değildir. Mai 4, 5 ya da 6 gelince kazanırsa her oyuncu $\tfrac{1}{2}$ ile kazanır ve @prop:fair-half uyarınca oyun adildir.
:::

::: solution exr:fair-two-heads
TT, TY, YT ve YY eş olasılıklıdır. Mai TT ile, Leo YY ile kazanır ve her birinin olasılığı $\tfrac{1}{4}$'dir. Oyunların yarısı berabere bitse de oyun adildir.
:::

::: solution exr:fair-coin-win
$E = \tfrac{1}{2} \times 5 + \tfrac{1}{2} \times 1 = 3$.
:::

::: solution exr:fair-spinner-win
$E = \tfrac{1}{2} \times 0 + \tfrac{1}{4} \times 4 + \tfrac{1}{4} \times 8 = 0 + 1 + 2 = 3$.
:::

::: solution exr:fair-mean-games
Kazançların toplamı $10 \times 6 + 12 \times 2 + 18 \times 0 = 84$'tür, bu yüzden oyun başına ortalama kazanç $84 \div 40 = 2.1$'dir. @prop:fair-mean uyarınca bu, $\tfrac{10}{40} \times 6 + \tfrac{12}{40} \times 2 + \tfrac{18}{40} \times 0 = 1.5 + 0.6 = 2.1$ değerine de eşittir.
:::

::: solution exr:fair-price-die
Adil fiyat $E = 3.5$'tir ve 4 olan fiyat bundan fazladır. Bu yüzden oyun adil değildir. Tezgâh uzun vadede oyun başına yaklaşık $4 - 3.5 = 0.5$ kâr eder.
:::

::: solution exr:fair-next-toss
@prop:fair-memory uyarınca $\tfrac{1}{2}$. Para, 8 yazıyı hatırlamaz.
:::

::: solution exr:fair-sum-seven
7 toplamının 6 ikilisi vardır, bu yüzden Mai $\tfrac{6}{36}$ ile kazanır. 2, 3 ve 12 toplamlarının $1 + 2 + 1 = 4$ ikilisi vardır, bu yüzden Leo $\tfrac{4}{36}$ ile kazanır. Oyun adil değildir. 11 toplamının 2 ikilisi vardır: (5, 6) ve (6, 5). 2, 3, 11 ve 12 ile Leo'nun 6 ikilisi olur ve oyun adildir.
:::

::: solution exr:fair-six-low
Hiç 6 gelmemesi $5 \times 5 = 25$ ikilide olur, bu yüzden en az bir 6 gelmesi $36 - 25 = 11$ ikilide olur ve $p = \tfrac{11}{36}$'dir. İki zar da 3 ya da daha az gösterir: $3 \times 3 = 9$ ikilide, bu yüzden $q = \tfrac{9}{36}$'dur. Oyun adil değildir. $q : p$ oranı $9 : 11$'dir, bu yüzden Mai kazanınca 9 puan, Leo 11 puan alır. O zaman iki beklenen değer de $\tfrac{11 \times 9}{36} = \tfrac{9 \times 11}{36} = \tfrac{99}{36}$ olur.
:::

::: solution exr:fair-three-coins
8 çıktıdan TTT ve YYY aynı yüzü gösterir, bu yüzden Mai $\tfrac{2}{8}$ ile kazanır. TTY, TYT ve YTT tam iki tura içerir, bu yüzden Leo $\tfrac{3}{8}$ ile kazanır. $q : p$ oranı $3 : 2$'dir, bu yüzden Mai 3 puan, Leo 2 puan alır. İki beklenen değer de $\tfrac{2}{8} \times 3 = \tfrac{3}{8} \times 2 = \tfrac{6}{8}$ olur.
:::

::: solution exr:fair-raffle-two
$E = \tfrac{1}{200} \times 100 + \tfrac{10}{200} \times 5 = 0.5 + 0.25 = 0.75$, bu yüzden adil fiyat 0.75'tir. 200 bilet $200 \times 1.5 = 300$ getirir, ödüller $100 + 50 = 150$ tutar ve çekilişten okula 150 kalır.
:::

::: solution exr:fair-find-win
Oyun, $E = 3$ olduğunda adildir, yani $\tfrac{1}{4} \times (8 + x) = 3$. Buradan $8 + x = 12$ ve $x = 4$ bulunur.
:::

::: solution exr:fair-same-points
Mai $p = \tfrac{1}{6}$ ile, Leo $q = \tfrac{5}{6}$ ile kazanır. $q : p$ oranı $5 : 1$'dir, bu yüzden Leo 1 puan alırken Mai 5 puan almalıdır. İki beklenen değer de $\tfrac{1}{6} \times 5 = \tfrac{5}{6} \times 1 = \tfrac{5}{6}$ olur.
:::

::: solution exr:fair-digits
$E = \tfrac{2}{10} \times 3 + \tfrac{3}{10} \times 1 + \tfrac{5}{10} \times 0 = 0.6 + 0.3 = 0.9$. 20 rakam arasında 0 ya da 1 dört kez, 2, 3 ya da 4 yedi kez gelir. Toplam kazanç $4 \times 3 + 7 \times 1 = 19$'dur, bu yüzden oyun başına ortalama kazanç $19 \div 20 = 0.95$'tir ve 0.9'a yakındır.
:::

::: solution exr:fair-streak-list
Seriler TT, YYY, T, Y, TTTT ve Y'dir ve uzunlukları 2, 3, 1, 1, 4 ve 1'dir. Listede 5 değişim ve 6 seri vardır ve $6 = 5 + 1$.
:::

::: solution exr:fair-hot-coin
@prop:fair-memory uyarınca hilesiz bir para, beş turadan sonra da diğer her listeden sonra olduğu gibi $\tfrac{1}{2}$ olasılıkla tura verir. Paranın hafızası yoktur, bu yüzden “sıcak” olamaz. Paranın kendisinin hilesiz olup olmadığı ise başka bir sorudur. Mai parayı çok kez atıp turaların göreli sıklığını $\tfrac{1}{2}$ ile karşılaştırabilir.
:::

::: solution exr:fair-bag-game
Pulları $\text{K}_1$, $\text{K}_2$ ve M diye adlandırın. Geri koymadan $3 \times 2 = 6$ yol vardır ve bunların 2'sinde iki pul da kırmızıdır: $\text{K}_1\text{K}_2$ ve $\text{K}_2\text{K}_1$. İki mavi pul gelemez. Bu yüzden Mai $\tfrac{2}{6} = \tfrac{1}{3}$ ile, Leo $\tfrac{2}{3}$ ile kazanır ve oyun adil değildir. $q : p$ oranı $2 : 1$'dir, bu yüzden Mai kazanınca 2 puan, Leo 1 puan alır.
:::

::: hint exr:fair-spinner-n
$1 + 2 + \ldots + n$ toplamını iki kez yazın: bir kez ileri, bir kez geri doğru. Sonra iki satırı terim terim toplayın.
:::

::: solution exr:fair-spinner-n
Her sayının olasılığı $\tfrac{1}{n}$'dir, bu yüzden $E = \tfrac{1}{n} \times (1 + 2 + \ldots + n)$. $S = 1 + 2 + \ldots + n$ olsun. $S$'yi ileri ve geri doğru yazın:
$$S = 1 + 2 + \ldots + n, \qquad S = n + (n - 1) + \ldots + 1.$$
Aynı yerdeki terimlerin toplamı $n + 1$'dir ve $n$ yer vardır. Böylece $2 \times S = n \times (n + 1)$ ve $S = \tfrac{n \times (n + 1)}{2}$ olur. Sonra $E = \tfrac{1}{n} \times \tfrac{n \times (n + 1)}{2} = \tfrac{n + 1}{2}$. Bir zar için $n = 6$ ve $E = 3.5$'tir, @ex:fair-die içindeki gibi.
:::

::: hint exr:fair-shift
Beklenen değerin tanımını ve $p_1 + p_2 + \ldots + p_k = 1$ olduğunu kullanın.
:::

::: solution exr:fair-shift
1. Yeni kazançlar aynı olasılıklarla $w_1 + d, \ldots, w_k + d$'dir. Bu yüzden yeni beklenen değer $p_1 \times (w_1 + d) + \ldots + p_k \times (w_k + d)$'dir. Bu, $p_1 \times w_1 + \ldots + p_k \times w_k$ ile $(p_1 + \ldots + p_k) \times d$'nin toplamıdır, yani $E + 1 \times d = E + d$.
2. Yeni beklenen değer $p_1 \times (k \times w_1) + \ldots + p_k \times (k \times w_k) = k \times (p_1 \times w_1 + \ldots + p_k \times w_k) = k \times E$'dir.
:::

::: hint exr:fair-streak-count
Listeyi soldan sağa okuyun. Her seri nerede başlıyor?
:::

::: solution exr:fair-streak-count
Her seri ya listenin ilk sonucunda ya da kendinden önceki sonuçtan farklı bir sonuçta, yani bir değişimde başlar. İlk seri ilk sonuçta başlar. Her değişim tam bir yeni seri başlatır ve ilk seri dışındaki her seri tam bir değişimde başlar. Bu yüzden listenin başı için bir seri ve her değişim için bir seri vardır: toplam $c + 1$ seri.
:::
