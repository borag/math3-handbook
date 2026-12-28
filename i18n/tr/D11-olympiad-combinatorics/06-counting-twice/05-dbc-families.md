---
title: Kümelerin aileleri
source: content/D11-olympiad-combinatorics/06-counting-twice/05-dbc-families.md
source_hash: "5d0d6c32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Son iki sayım, $\{1, \dots, n\}$ kümesinin alt kümelerinden oluşan ailelere, yani [[power-set|kuvvet kümesinin]] noktalarından oluşan kümelere bakar. Her durumda, ailenin bir kümesinden ve bir yardımcı nesneden, yani bir zincirden ya da bir çemberden oluşan ikilileri sayarız. Her yardımcı nesne ailenin yalnızca birkaç kümesini tutabilir ve her küme çok sayıda yardımcı nesnenin içinde yer alır. Bu iki teorem burada problem olarak ele alınır. Asıl yerleri D7 Bölüm 6'dadır, kümelerin ailelerinin ekstremal teorisinde.

## Zincirler ve Sperner sınırı

$\{1, \dots, n\}$ kümesinin alt kümelerinden oluşan bir aile, ailenin hiçbir kümesi bir başkasının öz alt kümesi değilse antizincir adını alır. Büyüklüğü $k$ olan $\binom{n}{k}$ alt küme bir antizincir oluşturur, çünkü aynı büyüklükteki iki farklı küme birbirini içeremez. Bir antizincir ne kadar büyük olabilir? Cevap en büyük binom katsayısıdır, $\binom{n}{\lfloor n/2 \rfloor}$. Aşağıdaki ispat zincirleri sayar.

Maksimal zincir, şu biçimde bir kümeler dizisidir:
$$ \varnothing = C_0 \subset C_1 \subset C_2 \subset \dots \subset C_n = \{1, \dots, n\} , $$
Burada her $C_i$ kümesinin $i$ elemanı vardır. Her adım bir eleman ekler, bu yüzden maksimal bir zincir, $n$ elemanın bir sıralamasıyla aynı şeydir: önce eklenen eleman, sonra ikinci eleman ve böyle devam eder. Demek ki $n!$ maksimal zincir vardır. @fig:dbc-chains, $\{1, 2, 3, 4\}$ kümesinin 16 alt kümesini ve bunlardan birinden geçen zincirleri çiziyor.

::: figure fig:dbc-chains {fig=d11-dbc-chains}
$\{1, 2, 3, 4\}$ kümesinin alt kümeleri, büyüklüklerine göre beş düzeyde gösterilmiştir. Bir küme, ötekinin bir eleman eklenmiş hâliyse iki küme arasına bir çizgi çekilmiştir. Maksimal bir zincir, çizgiler boyunca $\varnothing$ kümesinden $\{1, 2, 3, 4\}$ kümesine tırmanır. Bunlardan $4! = 24$ tane vardır. $\{1, 2\}$ kümesinden geçen dört zincir kalın çizilmiştir: ilk iki adım 1 ile 2'yi bir sırayla ekler, son iki adım 3 ile 4'ü bir sırayla ekler, yani $2! \cdot 2! = 4$.
:::

$k$ elemanlı bir $A$ kümesi, tam $k! \, (n - k)!$ maksimal zincirin içinde yer alır. $A$'nın altında zincir, $A$'nın elemanlarını bir sırayla ekler ve bu $k!$ yolla olur. $A$'nın üstünde zincir, öteki $n - k$ elemanı bir sırayla ekler ve bu $(n - k)!$ yolla olur.

::: theorem thm:dbc-lym (LYM eşitsizliği)
$\mathcal{F}$, $\{1, \dots, n\}$ kümesinin alt kümelerinden oluşan bir antizincir olsun. O zaman
$$ \sum_{A \in \mathcal{F}} \frac{1}{\binom{n}{\lvert A \rvert}} \le 1 . $$
:::

::: proof
$\mathcal{C}$ maksimal bir zincir ve $A \in \mathcal{F}$, $\mathcal{C}$ zincirinin bir kümesi olmak üzere $(\mathcal{C}, A)$ ikililerini sayın.

Zincirlere göre: bir zincirin iki kümesi karşılaştırılabilir, çünkü biri ötekini içerir. Bu yüzden bir zincir, $\mathcal{F}$ antizincirinin en çok bir kümesini tutar ve ikililerin sayısı en çok $n!$ olur.

Kümelere göre: büyüklüğü $k$ olan bir $A$ kümesi $k! \, (n - k)!$ zincirin içinde yer alır. Bu yüzden ikililerin sayısı $\sum_{A \in \mathcal{F}} \lvert A \rvert! \, (n - \lvert A \rvert)!$ olur. İkisini birleştirince şu eşitsizlik bulunur:
$$ \sum_{A \in \mathcal{F}} \lvert A \rvert! \, (n - \lvert A \rvert)! \le n! . $$
$n!$ ile bölün ve $\frac{k! \, (n - k)!}{n!} = 1 / \binom{n}{k}$ eşitliğini kullanın.
:::

::: lean thm:dbc-lym
:::

Soldaki her terim en az $1 / \binom{n}{\lfloor n/2 \rfloor}$ kadardır, çünkü ortadaki binom katsayısı en büyüğüdür. Böylece teorem Sperner sınırını verir: $\{1, \dots, n\}$ kümesinin alt kümelerinden oluşan bir antizincirin en çok $\binom{n}{\lfloor n/2 \rfloor}$ kümesi vardır. @exr:dbc-sperner ayrıntıları ve eşitlik durumunu işler.

İspat, kılık değiştirmiş bir ağırlıklı sayım yapar. Bunu bir beklenen değer olarak okuyun: rastgele bir maksimal zincir seçin ve $X$, bu zincirin üzerindeki $\mathcal{F}$ kümelerinin sayısı olsun. O zaman $X \le 1$ olur ve doğrusallık gereğince $\mathbb{E}[X]$, zincirin $A$'dan geçme olasılığının, yani $1 / \binom{n}{\lvert A \rvert}$ değerinin $A \in \mathcal{F}$ üzerinden toplamıdır. Böylece teoremin sol tarafı $\mathbb{E}[X] \le 1$ olur.

## Katona çemberi

Bir $\mathcal{F}$ küme ailesinde herhangi iki kümenin ortak bir elemanı varsa aileye kesişen aile denir. $\{1, \dots, n\}$ kümesinin 1 elemanını içeren bütün $k$ elemanlı alt kümeleri kesişen bir aile oluşturur. Bu, 1'in yıldızıdır ve $\binom{n - 1}{k - 1}$ kümesi vardır. $n < 2k$ olduğunda herhangi iki $k$-kümesi kesişir, bu yüzden yıldız en büyük aile değildir. $n \ge 2k$ olduğunda en büyüğüdür ve aşağıdaki ispat bir çember üzerindeki yayları sayar.

$1, \dots, n$ elemanlarını bir sırayla bir çemberin etrafına yerleştirin. Böyle bir yerleştirmenin dönme farkıyla alınan hâline devirli sıralama denir. Bunlardan $(n - 1)!$ tane vardır. Bir devirli sıralamada çemberde yan yana duran $k$ elemanlık bir kümeye o sıralamanın yayı denir. Her devirli sıralamanın tam $n$ yayı vardır, her yerden başlayan birer tane. @fig:dbc-katona, $n = 7$ ve $k = 3$ durumunu gösteriyor.

::: figure fig:dbc-katona {fig=d11-dbc-katona}
$n = 7$ ve $k = 3$ için Katona çemberi; yerler $0, 1, \dots, 6$'dır. Kalın yay $A = \{0, 1, 2\}$ yayıdır. $A$ ile kesişen her öteki yay 1 ya da 2'de başlar ya da 0 ya da 1'de biter. Bunlar iki ayrık yay ikilisi oluşturur: her rengin düz yayı ve kesikli yayı. $A$'yı tutan kesişen bir yay ailesi her ikiliden bir yay tutabilir, bu yüzden en çok $1 + 2 = 3$ yayı vardır.
:::

::: lemma lem:dbc-katona (Bir çemberin yayları)
$n \ge 2k$ olsun ve $\{1, \dots, n\}$ kümesinin bir devirli sıralamasını sabitleyin. Kesişen bir aile, bu sıralamanın yaylarından en çok $k$ tanesini tutar.
:::

::: proof
Ailenin bir $A$ yayını tuttuğunu varsayın; tutmuyorsa ispatlanacak bir şey yoktur. Çemberin yerlerini $0, 1, \dots, n - 1$ diye numaralandırın, öyle ki $A$ yayı $0, 1, \dots, k - 1$ yerlerini alsın. Ailenin başka her yayı $A$ ile kesişir, bu yüzden @fig:dbc-katona içindeki gibi $1, \dots, k - 1$ yerlerinden birinde başlar ya da $0, \dots, k - 2$ yerlerinden birinde biter. $i = 1, \dots, k - 1$ için $i$ yerinde başlayan yayı, $i - 1$ yerinde biten yayla eşleyin. Birincisi çember boyunca $i, \dots, i + k - 1$ yerlerini, ikincisi $i - k, \dots, i - 1$ yerlerini alır. Bu iki yay ayrıktır, çünkü $n \ge 2k$ olduğundan $2k$ farklı yere yer vardır. Bu yüzden aile, $k - 1$ ikilinin her birinden en çok bir yay tutar ve toplamda en çok $1 + (k - 1) = k$ yay tutar.
:::

::: theorem thm:dbc-ekr (Erdős-Ko-Rado teoremi)
$n \ge 2k$ olsun ve $\mathcal{F}$, $\{1, \dots, n\}$ kümesinin $k$ elemanlı alt kümelerinden oluşan kesişen bir aile olsun. O zaman $\lvert \mathcal{F} \rvert \le \binom{n - 1}{k - 1}$.
:::

::: proof
$\pi$ bir devirli sıralama ve $A \in \mathcal{F}$, $\pi$'nin bir yayı olmak üzere $(\pi, A)$ ikililerini sayın.

Devirli sıralamalara göre: bunlardan $(n - 1)!$ tane vardır ve @lem:dbc-katona gereğince her birinin $\mathcal{F}$ içinde en çok $k$ yayı vardır. Bu yüzden ikililerin sayısı en çok $k \, (n - 1)!$ olur.

Kümelere göre: $k$ elemanlı bir $A$ kümesinin elemanları yan yana duruyorsa $A$, bir devirli sıralamanın yayıdır. Elemanlarını birbirine yapıştırıp tek bir blok yapın. Blok ve öteki $n - k$ eleman, toplam $n - k + 1$ nesne, $(n - k)!$ devirli sıralamaya sahiptir ve bloğun içinde $A$'nın elemanları $k!$ sıraya sahiptir. Böylece $A$, tam $k! \, (n - k)!$ devirli sıralamanın yayıdır. İkisini birleştirince şu bulunur:
$$ \lvert \mathcal{F} \rvert \, k! \, (n - k)! \le k \, (n - 1)! , \qquad \text{yani} \qquad \lvert \mathcal{F} \rvert \le \frac{k \, (n - 1)!}{k! \, (n - k)!} = \frac{(n - 1)!}{(k - 1)! \, (n - k)!} = \binom{n - 1}{k - 1} . $$
:::

::: lean thm:dbc-ekr
:::

Bu ispat, @thm:dbc-lym ispatıyla aynı biçime sahiptir. Orada yardımcı nesneler $n!$ sıralama ve onların zincirleriydi, burada ise $(n - 1)!$ devirli sıralama ve onların yaylarıdır. Her iki durumda da simetrik bir nesneler ailesi aynı büyüklükteki her kümeyi eşit sıklıkta kapsar ve bir nesne ailenin yalnızca birkaç kümesini tutabilir. 1'in yıldızı sınırın keskin olduğunu gösterir ve @exr:dbc-ekr-star, $n \ge 2k$ koşulunun gerekli olduğunu gösterir.

::: check chk:dbc-families
1. @fig:dbc-chains içinde her düzeyin, toplam 24 zincirin üzerinde yer alan kümeler tuttuğunu kontrol edin, böylece her düzeyin ispattaki sınırı eşitlikle sağladığını görün.
2. $\{1, 2, 3, 4\}$ kümesinin $(4 - 1)! = 6$ devirli sıralamasını listeleyin ve $k = 2$ için $\{1, 2\}$ kümesinin yay olduğu devirli sıralamaları bulun. Sonucu $k! \, (n - k)!$ ile karşılaştırın.
3. $n = 4$ ve $k = 2$ için, yıldız olmayan, üç tane 2 elemanlı kümeden oluşan kesişen bir aile bulun.
:::
