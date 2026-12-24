---
title: Üç uzaklık
source: content/T8-diophantine-approximation/02-continued-fractions-revisited/07-dcfr-three-distances.md
source_hash: "3913be25"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$[0, 1)$ aralığını, uzunluğu $1$ olan bir çember olacak şekilde bükün. Üzerinde $1$ modülüne göre $0, \xi, 2\xi, \dots, (N-1)\xi$ noktalarını işaretleyin. Bu noktalar çemberi $N$ yaya ayırır. Altın oranın on tane katı için uzunluğu $0.0902$ olan beş yay, uzunluğu $0.1459$ olan üç yay ve uzunluğu $0.0557$ olan iki yay buluruz (@fig:dcfr-three-distances). Bunlar yalnızca üç uzunluktur ve $0.1459 = 0.0902 + 0.0557$ olur.

::: figure fig:dcfr-three-distances {fig=t8-dcfr-three-distances width=0.95}
Uzunluğu $1$ olan çember üzerinde $0 \leq k \leq 9$ için $k\xi$ noktaları: altın oran için (solda) ve $e$ için (sağda). Üç çizgi türü üç uzunluğu gösterir. Yay sayıları, sonraki teoremdeki sırayla, solda $5, 2, 3$ ve sağda $3, 6, 1$'dir.
:::

$\{x\} = x - \lfloor x\rfloor$ yazarız. Çember üzerindeki $k\xi$ noktası $\{k\xi\}$'dir ve çemberin çevresini artan sayılar yönünde dolanırız.

::: theorem thm:dcfr-three-distances (Üç uzaklık teoremi) {lean="none: Mathlib has no three-distance theorem"}
$\xi$ irrasyonel ve $N \geq 2$ olsun. $\{\xi\}, \{2\xi\}, \dots, \{(N-1)\xi\}$ sayılarının en küçüğü $\{r\xi\}$ ve en büyüğü $\{s\xi\}$ olsun; $\alpha = \{r\xi\}$ ve $\beta = 1 - \{s\xi\}$ diyelim. O zaman $r + s \geq N$ olur ve $k\xi$'den sonraki nokta aşağıdaki gibidir.

| İndis $k$ | Sonraki nokta | Yayın uzunluğu | Yay sayısı |
| --- | --- | --- | --- |
| $0 \leq k < N - r$ | $(k + r)\xi$ | $\alpha$ | $N - r$ |
| $s \leq k < N$ | $(k - s)\xi$ | $\beta$ | $N - s$ |
| $N - r \leq k < s$ | $(k + r - s)\xi$ | $\alpha + \beta$ | $r + s - N$ |

Böylece **üç uzaklık teoremi** (three-distance theorem) geçerlidir: yayların en çok üç uzunluğu vardır ve üç uzunluk varsa en büyüğü öbür ikisinin toplamıdır. Ancak ve ancak $N = r + s$ ise tam olarak iki uzunluk vardır.
:::

$N = 1$ için uzunluğu $1$ olan tek bir yay vardır. İspatın planı şudur: $0$'ın iki komşusu bütün yayları belirler, çünkü iki indisin farkı, işaret farkıyla, yine bir indistir. Bir yayın içindeki bir nokta, $m\xi$'nin $0$'a $r\xi$'den ya da $s\xi$'den daha yakın olduğu bir $m < N$ indisi verirdi.

::: proof
$\xi$ irrasyonel olduğu için noktalar birbirinden farklıdır. $1 \leq m \leq N - 1$ için şu geçerlidir:
$$ \alpha \leq \{m\xi\} \leq 1 - \beta . $$ {#eq:dcfr-neighbors}
$i\xi$ başka bir nokta olsun ve $\delta \in (0, 1)$, $k\xi$'den $i\xi$'ye giden yolun uzunluğu olsun. Yani $\delta = \{(i-k)\xi\}$ olur.

*Birinci durum, $k < N - r$.* $(k+r)\xi$ noktası $k\xi$'den $\alpha$ uzaklığı kadar sonradır. $\delta < \alpha$ olduğunu varsayalım. $i > k$ ise $\{(i-k)\xi\} = \delta < \alpha$ olması, $m = i - k$ için @eq:dcfr-neighbors ile çelişir. $i < k$ ise $m = k + r - i$ sayısı $r < m \leq k + r \leq N - 1$ ve $\{m\xi\} = \alpha - \delta < \alpha$ koşullarını sağlar; bu yine bir çelişkidir.

*İkinci durum, $k \geq s$.* $\xi$'nin yerine $-\xi$ koyalım. Bu, çemberin yönünü ters çevirir ve $r$ ile $s$'yi, $\alpha$ ile $\beta$'yı birbiriyle değiştirir. Birinci durum gereğince $0 \leq h < N - s$ için $h\xi$'den önceki nokta, $\beta$ uzaklığındaki $(h+s)\xi$ noktasıdır. $h = k - s$ alınırsa iddia elde edilir.

$r + s < N$ olsaydı $k = s$ her iki durumda da yer alırdı ve $k + r = k - s$ olurdu. Bu yanlıştır, dolayısıyla $r + s \geq N$ olur. Geriye kalan indisler $N - r \leq k < s$ koşulunu sağlayanlardır.

*Üçüncü durum, $N - r \leq k < s$.* $k + r - s$ indisi $0$ ile $N - 1$ arasındadır ve noktası $k\xi$'den $\alpha + \beta$ uzaklığı kadar sonradır. $r = s$ ise en küçük ve en büyük sayı aynıdır, dolayısıyla $N = 2$ olur ve böyle bir $k$ yoktur. Demek ki $r \neq s$ ve $\alpha + \beta < 1$ olur. $0 < \delta < \alpha + \beta$ olduğunu varsayalım.

- $i > k$ ise @eq:dcfr-neighbors gereğince $\delta \geq \alpha$ olur. Burada $i \neq k + r$ olur, çünkü $k + r \geq N$. Dolayısıyla $0 < \delta - \alpha < \beta$ olur. $m = k + r - i$ için $1 \leq m < r$ ve $\{m\xi\} = 1 - (\delta - \alpha) > 1 - \beta$ elde ederiz; bu bir çelişkidir.
- $i < k$ ise $\{(k-i)\xi\} = 1 - \delta$, dolayısıyla $\delta \geq \beta$ olur. Burada $i \neq k - s$ olur, çünkü $k < s$. Dolayısıyla $0 < \delta - \beta < \alpha$ olur. $m = i - k + s$ için $1 \leq m < s$ ve $\{m\xi\} = \delta - \beta < \alpha$ elde ederiz; bu bir çelişkidir.

Yay sayıları, üç durumdaki indislerin sayılarıdır. İlk ikisi en az $1$'dir. Burada $\alpha \neq \beta$ olur, çünkü aksi hâlde $\{r\xi\} + \{s\xi\} = 1$ olur ve $(r+s)\xi$ bir tam sayıdır. Demek ki $r + s = N$ için iki, $r + s > N$ için üç uzunluk vardır.
:::

## Uzunluklar ve yakınsayanlar

$r\xi$ ve $s\xi$ noktaları $0$'ın iki yanındaki komşularıdır, bu yüzden $r$ ve $s$ iyi yaklaşımların paydalarıdır. $i \geq -1$ için $\delta_i = \lvert q_i\xi - p_i\rvert$ olsun; buna göre $\delta_{-1} = 1$ ve $\delta_{i-1} = a_{i+1}\delta_i + \delta_{i+1}$ olur.

::: proposition prop:dcfr-arcs-convergents (0'ın iki komşusu) {lean="none: Mathlib has no three-distance theorem"}
$N \geq 2$ olsun. Şu koşulları sağlayan tek bir $(n, j)$ ikilisi vardır: $n \geq 0$, $0 \leq j < a_{n+1}$, $(n, j) \neq (0, 0)$ ve
$$ \max(q_n,\ q_{n-1} + jq_n) < N \leq q_{n-1} + (j+1)q_n . $$
O zaman $\{r, s\} = \{q_n,\ q_{n-1} + jq_n\}$ olur. İki küçük yayın uzunlukları $\delta_n$ ve $\delta_{n-1} - j\delta_n$'dir. Çift $n$ için $r = q_n$, tek $n$ için $s = q_n$ olur.
:::

::: proof
$n = 0$ için önermedeki aralıklar, $1 \leq j < a_1$ olmak üzere $j < N \leq j + 1$ aralıklarıdır. $n \geq 1$ için bu aralıklar $q_n$'den başlar, $q_{n-1} + jq_n$ sayılarından geçer ve $q_{n-1} + a_{n+1}q_n = q_{n+1}$ sayısına kadar gider. Hepsi birlikte her $N \geq 2$ sayısını bir kez örter.

$u = q_n$, $v = q_{n-1} + jq_n$ ve $u' = p_n$, $v' = p_{n-1} + jp_n$ diyelim. O zaman $uv' - u'v = \pm1$ olur (@prop:cfr-determinant). $u\xi - u'$ sayısının işareti $(-1)^n$, mutlak değeri $\delta_n$'dir. $v\xi - v'$ sayısının işareti öbür işarettir, mutlak değeri $\delta_{n-1} - j\delta_n > 0$'dır.

$1 \leq k < N$ ve $h$ herhangi bir tam sayı olsun. Determinant $\pm1$ olduğu için $k = au + bv$ ve $h = au' + bv'$ olacak şekilde $a, b$ tam sayıları vardır. $1 \leq k < u + v$ olduğundan $a, b$ sayılarının ikisi birden pozitif olamaz, ikisi birden $\leq 0$ da olamaz. $a \geq 1$ ve $b \leq 0$ ise şu sayıya bakalım:
$$ k\xi - h = a(u\xi - u') + b(v\xi - v') $$
Bu sayının işareti $(-1)^n$, mutlak değeri en az $\delta_n$'dir ve $k = u$ için eşitlik vardır. $a \leq 0$ ve $b \geq 1$ ise sayının işareti öbür işarettir, mutlak değeri en az $\delta_{n-1} - j\delta_n$'dir ve $k = v$ için eşitlik vardır. $u$ ve $v$ sayılarının her ikisi de $N$'den küçüktür. Demek ki bunların noktaları $0$'ın iki yanındaki komşularıdır.
:::

Altın oran ve $N = 10$ için $n = 5$, $j = 0$ olur ve paydalar $q_5 = 8$ ile $q_4 = 5$'tir. Demek ki uzunluğu $\delta_4 = 0.0902$ olan $10 - 5 = 5$ yay, uzunluğu $\delta_5 = 0.0557$ olan $10 - 8 = 2$ yay ve uzunluğu $\delta_4 + \delta_5$ olan $8 + 5 - 10 = 3$ yay vardır. Teorem gereğince iki uzunluk, ancak ve ancak $N = q_{n-1} + (j+1)q_n$ ise ortaya çıkar. Özel olarak her $N = q_n \geq 2$ için ortaya çıkar.

$\xi$'nin bütün kısmi bölümleri en çok $A$ ise yaylar aynı büyüklük mertebesindedir. En küçük yay $\delta_n > \frac{1}{2q_{n+1}} \geq \frac{1}{2(A+1)q_n} > \frac{1}{2(A+1)N}$ olur ve en büyük yay en çok $\delta_{n-1} + \delta_n < \frac{2}{q_n} \leq \frac{2(A+1)}{N}$ olur, çünkü $q_n < N \leq q_{n+1} \leq (A+1)q_n$. Demek ki $k\xi$ noktaları bütün $N$ sayıları için düzgün biçimde yayılmıştır. Büyük bir kısmi bölüm, birçok $N$ için farklı büyüklük mertebelerinde yaylar oluşturur.

::: check chk:dcfr-three-distances
1. Altın oran ve $N = 5$ için yayları listeleyin.
2. $N = 10$ olan örnekte $k = 6$'dan sonra hangi indis gelir?
3. $N = 10$ ve $\xi = \sqrt2 - 1$ için hangi $n$ ve $j$ geçerlidir? Paydalar $1, 2, 5, 12, \dots$ sayılarıdır.
:::
