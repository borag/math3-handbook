---
title: "Doğrusal kodları saymak"
source: content/D5-coding-theory/02-linear-codes/06-lcod-counting.md
source_hash: "26bd96c6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Verilen bir kelimeyi kaç $[n, k]_q$ kodunun içerdiğini bilirsek, bir kodu rastgele seçebilir ve onda ağırlığı küçük bir kelime bulunması olasılığını hesaplayabiliriz. Bölüm 4, iyi doğrusal kodların var olduğunu bu yolla ispatlar.

## Kodların sayısı

Uzunluğu $n$ ve boyutu $k$ olan bir doğrusal kod bir alt uzaydır ve D2 alt uzayları saydı. D2 bu sayımı, $p$ asal olmak üzere $\mathbb{F}_p$ cismi için ifade etti (@thm:qan-subspace-count).

::: theorem thm:lcod-count (Doğrusal kodların sayısı) {lean="none: Mathlib has no Gaussian binomial coefficient and no count of the subspaces of a given dimension"}
$0 \le k \le n$ için $[n, k]_q$ kodlarının sayısı şu Gauss binom katsayısıdır:
$$ \binom{n}{k}_q = \frac{(q^n - 1)(q^n - q) \cdots (q^n - q^{k-1})}{(q^k - 1)(q^k - q) \cdots (q^k - q^{k-1})} . $$ {#eq:lcod-count}
:::

::: proof
D2'nin ispatı yalnızca cismin eleman sayısını kullanır. Onu $q$ ile yineliyoruz. $\mathbb{F}_q^n$'nin bağımsız $v_1, v_2, \dots$ vektörlerini birer birer seçin. $i$ tanesinden sonra bunların gerdiği uzayda, $\mathbb{F}_q$'daki $i$ katsayının her seçimi için bir tane olmak üzere, $q^i$ vektör vardır. Sonraki vektör bu uzayın dışında olmalıdır, dolayısıyla $q^n - q^i$ seçenek vardır. Demek ki $\mathbb{F}_q^n$'de $k$ bağımsız vektörden oluşan $N(n, k) = (q^n - 1)(q^n - q) \cdots (q^n - q^{k-1})$ dizi vardır. Her dizi, boyutu $k$ olan tek bir alt uzayın sıralı bir tabanıdır. Böyle her alt uzay $\mathbb{F}_q^k$'ye izomorftur, dolayısıyla $N(k, k)$ sıralı tabanı vardır. Alt uzayların sayısı $N(n, k)/N(k, k)$'dir. @def:qan-gaussian-binomial gereğince bu, çarpanlardaki $q^i$ ve $q - 1$'i sadeleştirdikten sonra, $\binom{n}{k}_q$'nun $q$ sayısındaki değeridir.
:::

::: example ex:lcod-1395 (İkili [6,3] kodları)
$q = 2$, $n = 6$ ve $k = 3$ için sayı $(63 \cdot 62 \cdot 60)/(7 \cdot 6 \cdot 4) = 234\,360/168 = 1395$'tir. Programımız aynı sayıyı, sıfırdan farklı kelimelerin bütün üçlüleri üzerinde bir aramayla bulur. @fig:lcod-count bütün $k$'ler için sayıları gösteriyor. Bu sayılar simetriktir, çünkü $C \mapsto C^{\perp}$, $[n, k]_q$ kodlarından $[n, n - k]_q$ kodlarına birebir örten bir dönüşümdür (@prop:lcod-double-dual).
:::

::: figure fig:lcod-count {fig=d5-lcod-count width=0.85}
Uzunluğu 6 olan ikili doğrusal kodların her $k$ boyutu için sayısı.
:::

## Rastgele bir kodun verilen bir kelimeyi içermesi

$\binom{n}{k}_q$ koddan birini, her biri aynı olasılıkla olmak üzere, rastgele alın. Bu, noktaları kodlar olan bir [[finite-probability-space|sonlu olasılık uzayıdır]].

::: proposition prop:lcod-random-contains (Rastgele bir kodda verilen bir kelime) {lean="none: rests on thm:lcod-count"}
$1 \le k \le n$ olsun ve $C$, düzgün dağılımlı rastgele bir $[n, k]_q$ kodu olsun. Sıfırdan farklı her $v \in \mathbb{F}_q^n$ için
$$ \mathbb{P}(v \in C) = \frac{q^k - 1}{q^n - 1} . $$ {#eq:lcod-random-contains}
:::

::: proof
Önce sıfırdan farklı her kelimenin aynı sayıda kodda olduğunu gösteriyoruz. $u$ ve $v$ sıfırdan farklı olsun. Her birini $\mathbb{F}_q^n$'nin bir tabanına genişletin. Birinci tabanı ikinciye gönderen $T$ doğrusal dönüşümü tersinirdir ve $T(u) = v$ olur. $C \mapsto T(C)$ dönüşümü, $[n, k]_q$ kodlarının kümesinden kendisine birebir örtendir ve tersi $C \mapsto T^{-1}(C)$'dir. $u$'yu içeren kodları $v$'yi içeren kodların üzerine gönderir. Demek ki iki kümenin büyüklüğü aynı $N$ sayısıdır.

Şimdi $v \in C$ ve $v \ne 0$ olan $(v, C)$ ikililerini iki yoldan sayın. $M = \binom{n}{k}_q$ olsun. Her kodun sıfırdan farklı $q^k - 1$ kelimesi vardır, dolayısıyla $M (q^k - 1)$ ikili vardır. Sıfırdan farklı $q^n - 1$ kelimenin her biri $N$ koddadır, dolayısıyla $(q^n - 1) N$ ikili vardır. Demek ki $\mathbb{P}(v \in C) = N/M = (q^k - 1)/(q^n - 1)$.
:::

İkili $[6, 3]$ kodları için olasılık $7/63 = 1/9$'dur, dolayısıyla sıfırdan farklı her kelime $1395/9 = 155$ koddadır.

::: example ex:lcod-random-distance (Uzunluğu 100 olan rastgele bir kod)
$C$, rastgele bir ikili $[100, 50]$ kodu olsun. 10 yarıçaplı yuvarın $V_2(100, 10) \approx 1.94 \cdot 10^{13}$ kelimesi vardır (@thm:chan-ball-volume). [[expectation-finite|Beklenen değerin]] doğrusallığı gereğince, ağırlığı en çok 10 olan sıfırdan farklı kod kelimelerinin beklenen sayısı $(V_2(100, 10) - 1)(2^{50} - 1)/(2^{100} - 1) \approx 0.017$'dir. Markov eşitsizliği (@prop:dp-markov) gereğince böyle en az bir kelime bulunması olasılığı en çok $0.017$'dir. Demek ki bu kodların $\%98$'inden fazlası için $d \ge 11$'dir ve bu kodlar 5 hatayı düzeltir.
:::

## Rastgele bir üreteç matrisi

Bir matris çekmek bir alt uzay çekmekten kolaydır: $kn$ elemanı $\mathbb{F}_q$'dan bağımsız olarak ve düzgün dağılımla seçin. Satırlar bağımlı olabilir, ama sıfırdan farklı her bir ileti düzgün dağılımlı bir kelimeye gönderilir.

::: proposition prop:lcod-random-generator (Rastgele bir üreteç matrisi)
$G$, $\mathbb{F}_q$ üzerinde düzgün dağılımlı rastgele bir $k \times n$ matris olsun ve $m \in \mathbb{F}_q^k$ sıfırdan farklı olsun. O zaman $mG$, $\mathbb{F}_q^n$ üzerinde düzgün dağılımlıdır: her $x \in \mathbb{F}_q^n$ için $\mathbb{P}(mG = x) = q^{-n}$ olur.
:::

::: proof
$m_i \ne 0$ olsun. $G$'nin $i$. satır dışındaki bütün satırlarını herhangi bir biçimde sabitleyin ve toplamın onlardan gelen parçasına $z = \sum_{l \ne i} m_l g_l$ deyin. O zaman $mG = x$ ancak ve ancak $g_i = m_i^{-1}(x - z)$ ise sağlanır. Demek ki öteki satırların her seçimi için $g_i$'nin $q^n$ değerinden tam olarak biri uyar. $mG = x$ olan matrislerin sayısı, $q^{kn}$ matris arasından $q^{(k-1)n}$'dir.
:::

::: lean prop:lcod-random-generator
:::

İki model birbirine yakındır. Rastgele matrisin rankının $k$ olması olasılığı
$$ \frac{N(n, k)}{q^{kn}} = \prod_{i=0}^{k-1} \bigl( 1 - q^{i-n} \bigr) , $$ {#eq:lcod-full-rank}
sayısıdır; $N(n, k)$, @thm:lcod-count teoreminin ispatındaki sayıdır. $k = 50$, $n = 100$ ve $q = 2$ için bu, $1 - 2^{-50}$'den büyüktür. Rankın $k$ olduğu verildiğinde kod, düzgün dağılımlı bir $[n, k]_q$ kodudur, çünkü her kodun $N(k, k)$ üreteç matrisi vardır. $k = n$ için çarpım, bir kare matrisin tersinir olması olasılığıdır. $q = 2$ için bu olasılık, $n$ büyürken $1/2$'den $0.2888$'e azalır.

::: check chk:lcod-counting
1. Kaç $[3, 1]_3$ kodu vardır? İkili $[3, 2]$ kodlarını denetim matrisleriyle listeleyin.
2. Rastgele bir ikili $[10, 5]$ kodunun $1111111111$'i içermesi olasılığı kaçtır?
3. Hangi $k$ için rastgele bir $[n, k]_q$ kodu, sıfırdan farklı verilen bir kelimeyi 1 olasılıkla içerir?
:::
