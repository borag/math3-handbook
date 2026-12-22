---
title: Aritmetiğin maliyeti
source: content/T1-elementary-number-theory/11-primality-factoring/01-prt-cost.md
source_hash: "c5060229"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

600 basamaklı bir tam sayı için yapılan bir test, maliyetine göre değerlendirilmelidir. Basamak işlemlerini sayarız: $b$ tabanında, elde ile birlikte iki basamağın toplamı ya da çarpımı. Kâğıt üzerinde $b = 10$ olur. Bir bilgisayar 64 bitlik kelimelerle çalışır, yani $b = 2^{64}$ olur ve bir kelime yaklaşık 19 ondalık basamak taşır.

::: proposition prop:prt-power-cost (Modüler aritmetiğin maliyeti)
$n \geq 2$ sayısı $b$ tabanında $k$ basamaklı olsun. $n$'ye de $b$'ye de bağlı olmayan bir $c$ sabiti vardır ve aşağıdakiler geçerlidir.

1. $n$'nin altındaki iki sayının toplamı ya da farkı en çok $c k$ basamak işlemi tutar.
2. İki kalanın $xy \bmod n$ çarpımı en çok $c k^2$ basamak işlemi tutar.
3. $1 \leq e < n$ olmak üzere $a^e \bmod n$ kuvveti en çok $2 c k^3 \log_2 b$ basamak işlemi tutar.
:::

::: proof
Madde 1, her seferinde bir basamak ve bir elde ile yapılan okul toplamasıdır. Madde 2 için okul çarpımı, $x$'in bir basamağı ile $y$'nin bir basamağının $k^2$ çarpımını oluşturur ve $k$ kaydırılmış satırı toplar. $xy < n^2$ sayısının $n$'ye uzun bölmesi, bölümün en çok $k + 1$ basamağını bulur. Her basamak baştaki basamaklardan tahmin edilir ve $k + 1$ basamaklı bir çarpma ve bir çıkarma ile kontrol edilir; Knuth, tahminin en çok 2 kadar şaştığını gösterir [@knuth1997]. Böylece kalan da $k^2$'nin bir sabit katı kadar tutar. Madde 3 için @prop:zn-power-cost önermesi, $n$ modülünde en çok $2 \log_2 e$ çarpım kullanır ve $\log_2 e < \log_2 n \leq k \log_2 b$ olur.
:::

Demek ki basamak sayısını iki katına çıkarmak, bir modüler kuvvetin maliyetini yaklaşık sekiz katına çıkarır. Daha hızlı çarpma yöntemleri vardır. Karatsuba'nın 1962 yöntemi, $k$ basamaklı iki sayıyı yaklaşık $k^{1.585}$ basamak işlemiyle çarpar [@knuth1997] ve Go'nun `math/big` paketi uzun sayılar için bunu kullanır. Bu bölümün testleri için okul çarpımı sınırı yeterlidir.

## Deneme bölmesi

@prop:pc-trial-division gereğince bileşik bir $n$ sayısının $p \leq \sqrt n$ olan bir asal çarpanı vardır. Yani $\sqrt n$'yi aşmayan hiçbir $p$ sayısı $n$'yi bölmüyorsa $n$ asaldır. $k$ basamaklı bir $n$ için bu, $\sqrt n$'nin altındaki tek sayılara yaklaşık $10^{k/2}/2$ bölme kadar sürer. Yalnızca asallara bölmek pek yardım etmez: Bölüm 10 gereğince bunlardan yaklaşık $\sqrt n/\log \sqrt n$ tane vardır.

$k = 600$ için deneme bölmesi yaklaşık $10^{300}$ bölme ister. Bir Fermat kuvveti $a^{n-1} \bmod n$ ise $n$ modülünde yaklaşık 4000 çarpım ister ve her biri yaklaşık $(600/19)^2 \approx 1000$ kelime çarpımıdır. @fig:prt-cost içindeki resim ikisini karşılaştırıyor. Deneme bölmesi 19 basamak civarında bir saniye, 30 basamak civarında bir yıl sürer ve 53 basamak civarında evrenin yaşını aşar. $n$ modülünde yirmi kuvvet, 1000 basamağa kadar bir saniyenin altında kalır.

::: figure fig:prt-cost {fig=t1-prt-cost width=0.85}
$10 \leq k \leq 1000$ için, saniyede 19 basamaklı kelimeler üzerinde $10^9$ işlem yapan bir bilgisayarda $k$ basamaklı bir tam sayıyı test etme süresinin modeli. Deneme bölmesi yaklaşık $10^{k/2}/2$ bölme ister. 20 tabanlı Miller-Rabin testi $n$ modülünde 20 kuvvet ister. Kesikli çizgiler bir saniyeyi, bir yılı ve evrenin yaşını gösterir.
:::

Bölümün geri kalanı, bir bölen aramanın yerine her asal için geçerli olan, $n$ modülündeki kuvvetlere ilişkin olguları koyar. Böyle bir test hızlıdır ve asıl iş, bileşik sayıların bu testte başarısız olduğunu göstermektir.

::: check chk:prt-cost
1. @alg:zn-power-mod algoritması $2^{560} \bmod 561$ için kaç kare alma ve çarpma ister?
2. $10^{20}$ civarındaki bir asal için deneme bölmesi yaklaşık kaç tek sayıya bölme ister?
3. 300 basamaklı bir tam sayı modülünde bir kuvvet 1 milisaniye sürüyor. @prop:prt-power-cost önermesine göre 600 basamak için yaklaşık ne kadar sürer?
:::
