---
title: Testin cevapları
source: content/A3-groups/99-back/01-a3-answers.md
source_hash: "37aa7bc8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:a3-are-you-ready kısmının cevaplarıdır. Her cevabın ardından parantez içinde, o beceriyi öğreten F1 ya da A1 kısmı belirtilir. Bir soruyu yanlış yaptıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. $(f \circ g)(x) = f(x^2) = 2x^2 + 1$ ve $(g \circ f)(x) = (2x + 1)^2 = 4x^2 + 4x + 1$. Bunlar eşit değildir: $x = 1$ için birincisi 3, ikincisi 9 olur. $f$ fonksiyonu bire bir örtendir ve tersi $f^{-1}(y) = (y - 1)/2$ olur, çünkü bütün gerçek $x$ ve $y$ için $f(f^{-1}(y)) = y$ ve $f^{-1}(f(x)) = x$ eşitlikleri sağlanır. (F1, Kısım 5.3 ve 5.5.)
2. $f : A \to B$ ve $g : B \to C$ bire bir olsun ve $g(f(a)) = g(f(a'))$ olsun. $g$ bire bir olduğu için $f(a) = f(a')$ olur. $f$ bire bir olduğu için $a = a'$ olur. Demek ki $g \circ f$ bire birdir. (F1, Kısım 5.4.)
3. $x - x = 0$ bir tam sayıdır, bu yüzden $\sim$ yansıyandır. $x - y$ bir tam sayıysa $y - x = -(x - y)$ de bir tam sayıdır, bu yüzden $\sim$ simetriktir. $x - y$ ve $y - z$ tam sayıysa toplamları $x - z$ de tam sayıdır, bu yüzden $\sim$ geçişkendir. $x$'in sınıfı, $[0, 1)$ aralığında olan $x - \lfloor x \rfloor$ sayısını içerir. $[0, 1)$ içindeki iki sayının farkı 1'den küçüktür, bu yüzden farkları bir tam sayıysa bu sayı 0'dır. Böylece sınıfın $[0, 1)$ içinde tek bir elemanı vardır. (F1, Kısım 6.3.)
4. Birinci kural iyi tanımlıdır: $a \equiv b \pmod 6$ ise 6, $a - b$'yi böler, dolayısıyla 6, $2a - 2b$'yi böler ve $[2a] = [2b]$ olur. İkinci kural iyi tanımlı değildir: $\mathbb{Z}_6$ içinde $[0] = [6]$ olur, ama $\mathbb{Z}_4$ içinde $[0] \ne [6] = [2]$ olur. (F1, Kısım 6.5.)
5. $n = 1$ için bir tane bire bir örten fonksiyon vardır ve $1! = 1$'dir. İddianın $n$ için doğru olduğunu varsayın ve $X$ ile $Y$ kümelerinin $n + 1$ elemanı olsun. $X$ içinde bir $x$ seçin. Bire bir örten bir $X \to Y$ fonksiyonu $x$'i, $Y$'nin $n + 1$ elemanından biri olan bir $y$'ye gönderir, sonra $X \setminus \{x\}$ kümesinden $Y \setminus \{y\}$ kümesine bire bir örten bir fonksiyona kısıtlanır. Varsayıma göre her $y$ için bunlardan $n!$ tane vardır, bu yüzden toplam $(n + 1) \cdot n! = (n + 1)!$ tane bire bir örten fonksiyon vardır. (F1, Kısım 7.2 ve 7.5.)
6. $k! \, (p - k)! \binom{p}{k} = p!$ ve $p$, $p!$'i böler. $k!$ ve $(p - k)!$ içindeki her çarpan $p$'den küçüktür, bu yüzden $p$ bunların hiçbirini bölmez ve Öklid lemması gereğince $p$, $k! \, (p - k)!$'i bölmez. Öklid lemması bir kez daha uygulanınca $p$'nin $\binom{p}{k}$'yi böldüğü bulunur. Ayrıca $\binom{6}{3} = 20 \equiv 2 \pmod 3$. (F1, Kısım 7.6 ve 9.1.)
7. $252 = 1 \cdot 198 + 54$, $198 = 3 \cdot 54 + 36$, $54 = 1 \cdot 36 + 18$ ve $36 = 2 \cdot 18$, dolayısıyla $d = 18$. Geriye doğru yerine koyma ile $18 = 54 - 36 = 4 \cdot 54 - 198 = 4 \cdot 252 - 5 \cdot 198$ bulunur, yani $u = 4$ ve $v = -5$. (F1, Kısım 8.4 ve 8.5.)
8. $\operatorname{lcm}(4, 6, 10) = 60$ adım sonra. (F1, Kısım 8.5.)
9. $5 \cdot 7 = 35 = 2 \cdot 17 + 1$, dolayısıyla ters 7'dir. Bir $a$ kalan sınıfının 12 modülünde tersi ancak ve ancak $\gcd(a, 12) = 1$ ise vardır, bu yüzden kalan sınıfları 1, 5, 7 ve 11'dir. (F1, Kısım 9.5.)
10. Fermat'nın küçük teoremi gereğince $3^6 \equiv 1 \pmod 7$ ve $100 = 16 \cdot 6 + 4$, dolayısıyla $3^{100} \equiv 3^4 = 81 \equiv 4 \pmod 7$. Ayrıca $36 = 2^2 \cdot 3^2$, dolayısıyla $\varphi(36) = 36 \cdot \tfrac{1}{2} \cdot \tfrac{2}{3} = 12$. (F1, Kısım 9.5.)
11. $x = 8$ bir çözümdür, çünkü $8 = 2 \cdot 3 + 2$ ve $8 = 5 + 3$. Çin kalan teoremi gereğince çözümler, $x \equiv 8 \pmod{15}$ olan tam sayılardır. (F1, Kısım 9.6.)
12. $AB = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$ ve $BA = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$, dolayısıyla $AB \ne BA$. $A^2 = I$, dolayısıyla $A^{-1} = A$ ve $B^{-1} = \begin{bmatrix} 1 & -1 \\ 0 & 1 \end{bmatrix}$. (A1, Kısım 3.2 ve 3.3.)
13. $\det(AB) = \det A \det B = 1 \cdot 1 = 1$. Ayrıca $\det A \det A^{-1} = \det I = 1$, dolayısıyla $\det A^{-1} = 1$. (A1, Kısım 7.6.)
14. İnversiyonlar, büyük bir sayının küçük bir sayıdan önce geldiği konum ikilileridir: $(1, 2)$, $(1, 5)$, $(3, 5)$ ve $(4, 5)$. Bunlar 4 tanedir, dolayısıyla işaret $(-1)^4 = 1$ olur. İki sayı yer değiştirdikten sonra işaret $-1$ olur. (A1, Kısım 7.4.)
15. $R^{\mathsf T} R = I$, çünkü $\cos^2\theta + \sin^2\theta = 1$ ve iki sütun ortogonaldir. $P^{\mathsf T} P = I$ ve $Q^{\mathsf T} Q = I$ ise $(PQ)^{\mathsf T} PQ = Q^{\mathsf T} P^{\mathsf T} P Q = I$ olur. $90°$ dönme için $R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$, $SR = \begin{bmatrix} 0 & -1 \\ -1 & 0 \end{bmatrix}$ ve $RS = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ olur. Bunlar birbirinden farklıdır: $SR$, $y = -x$ doğrusuna göre yansımadır ve $RS$, $y = x$ doğrusuna göre yansımadır. (A1, Kısım 10.6.)
