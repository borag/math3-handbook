---
title: Doğrusal indirgeme bağıntıları
source: content/A1-linear-algebra/08-eigenvalues/07-recurrences.md
source_hash: "59d41c52"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fibonacci sayıları $F_0 = 0$ ve $F_1 = 1$ ile başlar ve her sonraki sayı, kendinden önceki iki sayının toplamıdır:
$$ F_{k+2} = F_{k+1} + F_k , \qquad 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, \dots $$ {#eq:eig-fibonacci}
$F_{100}$'ü bu kuraldan bulmak için ondan önceki bütün sayıları hesaplamanız gerekir. Özdeğerler, döngüsüz bir $F_k$ formülü verir ve $F_{k+1}/F_k$ oranının neden $1.618\ldots$ sayısına yaklaştığını açıklar.

## İndirgeme bağıntısından matrise

Kural her adımda iki sayı kullanır, bu yüzden iki sayıyı tek bir vektöre koyun. $\mathbf{u}_k = (F_{k+1}, F_k)$ olsun. O zaman
$$ \mathbf{u}_{k+1} = \begin{bmatrix} F_{k+2} \\ F_{k+1} \end{bmatrix} = \begin{bmatrix} F_{k+1} + F_k \\ F_{k+1} \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}\begin{bmatrix} F_{k+1} \\ F_k \end{bmatrix} = F\mathbf{u}_k , $$
olur. Burada matris $F = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$ ve başlangıç $\mathbf{u}_0 = (1, 0)$'dır. Böylece $\mathbf{u}_k = F^k\mathbf{u}_0$ olur ve soru $F$'nin kuvvetleri hakkındadır. $\mathbf{u}_{k+1} = A\mathbf{u}_k$ biçimindeki bir kurala [doğrusal indirgeme bağıntısı]{.idx} ya da [fark denklemi]{.idx} denir. @sec:diagonalization bunu köşegenleştirilebilir $A$ için çözmüştü. Sonucu, kullanacağımız biçimde bir kez daha yazıyoruz.

::: proposition prop:eig-recurrence ($\mathbf{u}_{k+1} = A\mathbf{u}_k$ denkleminin çözümü)
$A$, özvektör tabanı $\mathbf{v}_1, \dots, \mathbf{v}_n$ ve özdeğerleri $\lambda_1, \dots, \lambda_n$ olan $n \times n$ bir matris olsun. Başlangıcı $\mathbf{u}_0 = c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$ diye yazın. O zaman $\mathbf{u}_{k+1} = A\mathbf{u}_k$ denkleminin çözümü
$$ \mathbf{u}_k = A^k\mathbf{u}_0 = c_1\lambda_1^k\mathbf{v}_1 + c_2\lambda_2^k\mathbf{v}_2 + \dots + c_n\lambda_n^k\mathbf{v}_n . $$ {#eq:eig-recurrence}
:::

::: proof
@prop:eig-powers gereğince $A^k\mathbf{v}_i = \lambda_i^k\mathbf{v}_i$ olur. $\mathbf{u}_0$ için yazılan toplama $A^k$'yi uygulayın ve doğrusallığı kullanın. Tümevarımla, $A^k\mathbf{u}_0$ dizisi, başlangıcı $\mathbf{u}_0$ olan ve kurala uyan tek dizidir.
:::

::: lean prop:eig-recurrence
:::

$c_i$ katsayıları, $\mathbf{u}_0$'ın özvektör tabanındaki koordinatlarıdır: $\mathbf{c} = P^{-1}\mathbf{u}_0$, burada $P = [\mathbf{v}_1 \cdots \mathbf{v}_n]$. Uygulamada bunları $P\mathbf{c} = \mathbf{u}_0$ denklemini çözerek bulursunuz.

## Fibonacci sayıları

::: example ex:eig-fibonacci ($F_k$ için bir formül)
$F$ matrisinin izi 1, determinantı $-1$'dir, bu yüzden $p_F(\lambda) = \lambda^2 - \lambda - 1$ olur. Kökler şunlardır:
$$ \varphi = \frac{1 + \sqrt{5}}{2} \approx 1.618 \qquad\text{ve}\qquad \psi = \frac{1 - \sqrt{5}}{2} \approx -0.618 . $$
$p_F$'nin bir $r$ kökü için $(r, 1)$ vektörü bir özvektördür, çünkü $F(r, 1) = (r + 1, r)$ ve $r + 1 = r^2$. Böylece $\mathbf{v}_1 = (\varphi, 1)$ ve $\mathbf{v}_2 = (\psi, 1)$ olur. $\varphi - \psi = \sqrt{5}$ olduğundan
$$ \mathbf{u}_0 = \begin{bmatrix} 1 \\ 0 \end{bmatrix} = \frac{1}{\sqrt{5}}\left( \begin{bmatrix} \varphi \\ 1 \end{bmatrix} - \begin{bmatrix} \psi \\ 1 \end{bmatrix} \right) . $$
@prop:eig-recurrence gereğince $\mathbf{u}_k = \frac{1}{\sqrt{5}}(\varphi^k\mathbf{v}_1 - \psi^k\mathbf{v}_2)$ olur. $\mathbf{u}_k$'nin ikinci elemanı $F_k$'dir:
$$ F_k = \frac{\varphi^k - \psi^k}{\sqrt{5}} . $$ {#eq:eig-binet}
$k = 10$ için: $\varphi^{10} \approx 122.992$ ve $\psi^{10} \approx 0.008$, dolayısıyla $F_{10} = (122.992 - 0.008)/2.236 \approx 55.000$.
:::

@eq:eig-binet formülü [Binet formülü]{.idx}dür. Bütün $F_k$ sayıları tam sayıdır ama formül onları $\sqrt{5}$ ile yazar. $|\psi| < 1$ olduğundan, her $k \ge 0$ için $\psi^k/\sqrt{5}$ terimi büyüklükçe $1/2$'den küçüktür. Bu yüzden $F_k$, $\varphi^k/\sqrt{5}$'e en yakın tam sayıdır.

Formül büyümeyi de açıklar. $\varphi$ özdeğeri $|\psi|$'den büyüktür, bu yüzden $\varphi^k$ içeren terim ağır basar. $\mathbf{u}_k$ vektörleri $\mathbf{v}_1 = (\varphi, 1)$ vektöründen geçen doğruya doğru döner ve $k \to \infty$ iken
$$ \frac{F_{k+1}}{F_k} = \frac{\varphi^{k+1} - \psi^{k+1}}{\varphi^k - \psi^k} \longrightarrow \varphi $$
olur. $\psi$ negatif olduğundan oran dönüşümlü olarak $\varphi$'nin üstünde ve altında kalır. @fig:fibonacci-growth iki olguyu da gösteriyor.

::: figure fig:fibonacci-growth {fig=a1-fibonacci-growth}
(a) $k = 0, \dots, 7$ için $\mathbf{u}_k = (F_{k+1}, F_k)$ vektörleri; $\varphi$'nin özdoğrusu vurgu renginde çizilmiştir. Noktalar özdoğruya dönüşümlü olarak iki yandan yaklaşır. (b) $k = 1, \dots, 12$ için $F_{k+1}/F_k$ oranları. Bunlar $\varphi \approx 1.618$ çevresinde salınır ve uzaklık her adımda $|\psi/\varphi| \approx 0.38$ çarpanıyla küçülür.
:::

## İkinci mertebeden indirgeme bağıntıları

Aynı yöntem, $p$ ve $q$ sabit sayılar olmak üzere her $a_{k+2} = p\,a_{k+1} + q\,a_k$ bağıntısını çözer. $\mathbf{u}_k = (a_{k+1}, a_k)$ vektörü, [eşlik matrisi]{.idx} ile $\mathbf{u}_{k+1} = A\mathbf{u}_k$ kuralına uyar:
$$ A = \begin{bmatrix} p & q \\ 1 & 0 \end{bmatrix} , \qquad p_A(\lambda) = \lambda^2 - p\lambda - q . $$ {#eq:eig-companion}
$\lambda^2 = p\lambda + q$ karakteristik denklemi, bağıntıda $a_k$ yerine $\lambda^k$ yazıp $\lambda^k$'ye bölmekle elde edilir. Bir $r$ kökü için $(r, 1)$ vektörü bir özvektördür, çünkü $A(r, 1) = (pr + q, r) = (r^2, r)$.

::: corollary cor:eig-two-term (İki farklı kök)
$\lambda^2 - p\lambda - q$ polinomunun iki farklı kökü $r_1$ ve $r_2$ ise, $a_{k+2} = p\,a_{k+1} + q\,a_k$ bağıntısının her çözümü şu biçimdedir:
$$ a_k = c_1 r_1^k + c_2 r_2^k , $$
burada $c_1, c_2$ sayıları $a_0$ ve $a_1$ ile belirlenir.
:::

::: proof
$r_1 \neq r_2$ özdeğerleri farklıdır, bu yüzden @cor:distinct-eigenvalues gereğince $(r_1, 1)$ ve $(r_2, 1)$ bir özvektör tabanı oluşturur. @prop:eig-recurrence gereğince bazı $c_1, c_2$ için $\mathbf{u}_k = c_1 r_1^k(r_1, 1) + c_2 r_2^k(r_2, 1)$ olur. İkinci eleman $a_k$'dir. $k = 0$ ve $k = 1$ için formül $c_1 + c_2 = a_0$ ve $c_1 r_1 + c_2 r_2 = a_1$ verir. $r_1 \neq r_2$ olduğundan bu sistemin tek bir çözümü vardır.
:::

::: lean cor:eig-two-term
:::

Kökler karmaşıksa formül karmaşık $c_1, c_2$ ile geçerlidir ve @sec:complex-eigenvalues onu sinüs ve kosinüslü gerçek bir formüle dönüştürür.

::: example ex:eig-two-term (Başka bir indirgeme bağıntısı)
$a_0 = 0$ ve $a_1 = 1$ ile $a_{k+2} = a_{k+1} + 2a_k$ bağıntısını çözün. $\lambda^2 - \lambda - 2 = (\lambda - 2)(\lambda + 1) = 0$ denkleminin kökleri 2 ve $-1$'dir. Böylece $a_k = c_1 2^k + c_2(-1)^k$ olur. Başlangıç $c_1 + c_2 = 0$ ve $2c_1 - c_2 = 1$ verir, yani $c_1 = 1/3$ ve $c_2 = -1/3$:
$$ a_k = \frac{2^k - (-1)^k}{3} : \quad 0, 1, 1, 3, 5, 11, 21, 43, \dots $$
Kuralla kontrol edin: $a_4 = a_3 + 2a_2 = 3 + 2 = 5$ ve formül $(16 - 1)/3 = 5$ verir.
:::

::: example ex:eig-repeated-root (Bir karşı örnek)
$a_{k+2} = 4a_{k+1} - 4a_k$ bağıntısında $\lambda^2 - 4\lambda + 4 = (\lambda - 2)^2$ olur ve katlı kök 2'dir. Eşlik matrisi $\begin{bmatrix} 4 & -4 \\ 1 & 0 \end{bmatrix}$ köşegenleştirilebilir değildir: $A - 2I = \begin{bmatrix} 2 & -4 \\ 1 & -2 \end{bmatrix}$ matrisinin rankı 1'dir. Sonuç uygulanamaz ve $c_1 2^k + c_2 2^k$ biçimi fazla dardır, çünkü hem $a_0 = 0$ hem $a_1 = 1$ değerini veremez. Bu başlangıçla çözümün $a_k = k\,2^{k-1}$ olduğunu kontrol edebilirsiniz. Genel olarak çift katlı bir $r$ kökü, @exr:eig-double-root alıştırmasının gösterdiği gibi $(c_1 + c_2 k)r^k$ çözümlerini verir.
:::

::: pitfall pit:eig-recurrence-index
Vektör $\mathbf{u}_k = (a_{k+1}, a_k)$'dır, yani $a_k$ onun birinci değil ikinci elemanıdır. Binet formülündeki hataların çoğu yanlış elemanı okumaktan ya da $\mathbf{u}_0$ yerine $\mathbf{u}_1$'den başlamaktan gelir.
:::

::: pitfall pit:eig-floating-binet
Bilgisayarda @eq:eig-binet formülü büyük $k$ için yanlış basamaklar verir. Bir double (çift duyarlıklı sayı) yaklaşık 16 anlamlı basamak taşır ve $\varphi^k$'nin yuvarlama hatası $k$ ile büyür. Çift duyarlıkta yuvarlanmış formül, $k = 70$'e kadar tam döngüyle uyuşur. Bundan sonra ilk yanlış değer, kütüphanenin $\varphi^k$'yi nasıl hesapladığına bağlıdır: Python'un kuvvet fonksiyonuyla $k = 71$'de, Go'nunkiyle $k = 76$'da gelir. Tam değerler için indirgeme bağıntısını ya da $F$'nin kuvvetlerini tam sayılarla kullanın.
:::

::: check chk:eig-recurrences
1. $a_{k+2} = 3a_{k+1} - 2a_k$ bağıntısını $\mathbf{u}_{k+1} = A\mathbf{u}_k$ biçiminde yazın ve $A$'nın özdeğerlerini bulun.
2. 1\. sorudaki bağıntıyı $a_0 = 1$ ve $a_1 = 3$ ile çözün.
3. $L_{k+2} = L_{k+1} + L_k$, $L_0 = 2$, $L_1 = 1$ olan Lucas sayılarının büyümesini hangi özdeğer belirler?
:::
