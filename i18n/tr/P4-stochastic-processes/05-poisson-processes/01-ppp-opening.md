---
title: "Londra'ya düşen bombalar ve depremler"
source: content/P4-stochastic-processes/05-poisson-processes/01-ppp-opening.md
source_hash: "957c0932"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$537$ bombanın, her biri Clarke'ın bölgesi üzerinde düzgün dağılımlı, bağımsız noktalara düştüğünü varsayın. O zaman sabit tutulan bir karedeki isabetlerin sayısı $\operatorname{Bin}(537, 1/576)$'dır ve bu $\operatorname{Poisson}(0.9323)$'e yakındır (@thm:poisson-limit). Bu, tabloyu açıklar, ama modelin bir kusuru vardır. İki ayrık bölgedeki sayılar bağımsız değildir: $537$ bombanın hepsi batıya düşerse doğuya hiç düşmez. Alandaki payları $p$ ve $q$ olan bölgeler için iki sayının kovaryansı $-537 pq$'dur.

Bağımlılık sabit toplamdan gelir. Toplam da rastgele olsun ve dağılımı Poisson olsun. Go fonksiyonu `Sample`, $\operatorname{Poisson}(50)$'den nokta sayısı olarak bir $\kappa$ çeker ve birim kareye $\kappa$ bağımsız düzgün nokta koyar. $1$ tohumuyla $10^4$ çalıştırmada noktaların sayısının ortalaması $49.96$, varyansı $49.58$'dir. $x < 0.3$ şeridindeki ve geri kalandaki sayıların kovaryansı $0.06$'dır. Tam $50$ noktayla $-50 \cdot 0.3 \cdot 0.7 = -10.5$ olurdu. Demek ki Poisson dağılımlı bir toplam, sayıları bağımsız kılıyor gibi görünür. @sec:ppp-poisson bunu ispatlar ve @fig:ppp-plane tek bir çalıştırmayı gösterir.

## Zamandaki noktalar

Amerika Birleşik Devletleri Jeoloji Araştırmaları Kurumu'nun kataloğunda, $1990$'dan $2019$'a kadar olan yıllarda, büyüklüğü $7$ ya da daha fazla olan $457$ deprem vardır [@usgs2026]. Bu, yılda $457/30 \approx 15.23$ demektir. @fig:ppp-earthquakes onları bir zaman çizgisi üzerinde, $2017$'deki $7$'den $2010$'daki $24$'e kadar değişen yıllık sayılarla birlikte gösterir.

::: figure fig:ppp-earthquakes {fig=p4-ppp-earthquakes width=1.0 panels=2}
$1990$'dan $2019$'a kadar olan yıllarda, büyüklüğü $7$ ya da daha fazla olan $457$ deprem. (a) Her deprem, kendi anında bir çentiktir. (b) Her yıldaki sayı; $15.23$ ortalaması kesiklidir.
:::

::: example ex:ppp-quiet-months (Büyük bir depremin olmadığı aylar)
Zamanları, hızı yılda $15.23$ olan bir Poisson süreci olarak modelleyin (@def:mkv-poisson-process). Bir ay yılın on ikide biridir, dolayısıyla içindeki depremlerin sayısının ortalaması $457/360 \approx 1.269$'dur. Sakin bir ayın olasılığı $e^{-1.269} = 0.2810$'dur. $360$ ay arasında $360 \cdot 0.2810 = 101.2$ sakin ay bekleriz ve katalogda $108$ tane vardır.

Modeldeki sakin ayların sayısı binom dağılımlıdır ve standart sapması $\sqrt{360 \cdot 0.281 \cdot 0.719} = 8.5$'tir; bu, $6.8$ olan farktan büyüktür. Hız aynı veriden geldi, dolayısıyla bu uyum zayıf bir kanıttır. Son kısım biçimsel bir test verir.
:::

Bombalar düzlemde noktalar, depremler zamanda noktalardır. Bir depremin ayrıca küre üzerinde bir yeri ve bir büyüklüğü vardır, dolayısıyla daha büyük bir uzayın bir noktasıdır. Bütün bu durumları tek bir tanım kapsamalıdır. @fig:ppp-map bölümün planını gösterir.

::: figure fig:ppp-map {fig=p4-ppp-map width=1.0}
Bölümün kısımları. Bir ok, bir kısmın bir başkasındaki ana kullanımını gösterir; kullanımların hepsi gösterilmemiştir.
:::

::: check chk:ppp-opening
1. $n$ bağımsız düzgün nokta için $N(A)$ ve $N(B)$, payları $p$ ve $q$ olan iki ayrık bölgedeki sayılar olsun. $\operatorname{Cov}(N(A), N(B)) = -npq$ olduğunu gösterin.
2. @ex:ppp-quiet-months örneğinin modelinde, bir ayda en az iki deprem olması olasılığı nedir?
3. Clarke'ın $576$ karesindeki ortalama sayı $0.9323$'tür. Model, bir kilometrekarelik bir bölgedeki isabetler için hangi ortalamayı verir?
:::
