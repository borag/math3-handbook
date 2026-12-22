---
title: "Testin cevapları"
source: content/D5-coding-theory/99-back/01-d5-answers.md
source_hash: "7685e8d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:d5-are-you-ready sorularının cevaplarıdır. Her cevaptan sonra parantez içinde, o beceriyi öğreten A1, A2, A4, A5, D1 ya da D2 kısmı belirtilmiştir. Bir soruyu yanlış yaptıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. İlk iki satırın toplamı 1011100'dür ve bu üçüncü satırdır. İlk iki satır birbirinden ve sıfırdan farklıdır, dolayısıyla $\mathbb{F}_2$ üzerinde doğrusal bağımsızdır. Rank 2'dir. (A1, Kısım 2.3.)
2. Matrisin 7 sütunu vardır ve rankı 2'dir, dolayısıyla sıfır uzayının boyutu $7 - 2 = 5$'tir. $\mathbb{F}_2$ üzerinde boyutu 5 olan bir uzayın $2^5 = 32$ vektörü vardır. (A1, Kısım 6.3 ve 4.7.)
3. İki kelimede de 2, 4 ve 7. konumlarda 1 vardır. Demek ki çarpımların toplamı 3'tür, bu da 2 modülünde 1'dir. (A1, Kısım 4.7.)
4. $U$ üzerinde sıfır olan fonksiyoneller, boyutu $7 - 3 = 4$ olan, $U$'nun sıfırlayanını oluşturur. Demek ki bunlardan $2^4 = 16$ tane vardır. (A2, Kısım 3.4.)
5. Bölüm $x^4 + x^2 + x + 1$, kalan 0'dır. Kontrol: $(x^3 + x + 1)(x^4 + x^2 + x + 1) = x^7 + 1$, çünkü $x$'in öteki her kuvveti iki kez geçer. $\mathbb{F}_2$ üzerinde $x^7 + 1 = x^7 - 1$'dir. (A4, Kısım 5.2.)
6. Birinci bölme $a = (x + 1)b + (x^2 + x)$'tir. İkincisi $b = (x + 1)(x^2 + x) + (x + 1)$'dir. Üçüncüsü, kalanı 0 olan $x^2 + x = x(x + 1)$'dir. Demek ki en büyük ortak bölen $x + 1$'dir. Geriye doğru gidersek $x + 1 = b + (x + 1)(x^2 + x)$ ve $x^2 + x = a + (x + 1)b$ olur. Demek ki $x + 1 = (x + 1)a + (1 + (x + 1)^2)b = (x + 1)a + x^2 b$. (A4, Kısım 4.3.)
7. $\mathbb{F}_2$ üzerinde $x^3 - 1 = (x + 1)(x^2 + x + 1)$'dir ve iki çarpan indirgenemezdir ve farklıdır. Demek ki halka $\mathbb{F}_2 \times \mathbb{F}_4$'e izomorftur. Bir cisimde $e^2 = e$ yalnızca 0 ve 1 için sağlanır, dolayısıyla çarpımda böyle $2 \cdot 2 = 4$ eleman vardır. Halkada bunlar $0$, $1$, $x^2 + x$ ve $x^2 + x + 1$'dir. Bir ikili, iki bileşeni de sıfırdan farklı olduğunda tersinirdir, dolayısıyla $1 \cdot 3 = 3$ tersinir eleman vardır: $1$, $x$ ve $x^2$. (A4, Kısım 7.2.)
8. Derecesi 3 olan bir polinom, dereceleri daha küçük iki polinomun çarpımıysa derecesi 1 olan bir çarpanı, dolayısıyla bir kökü vardır. $x^3 + x + 1$'in 0 ve 1'deki değerlerinin ikisi de 1'dir, dolayısıyla kökü yoktur ve indirgenemezdir. 4. derecede bu test yetmez: $x^4 + x^2 + 1 = (x^2 + x + 1)^2$'nin kökü yoktur ama indirgenemez değildir. (A4, Kısım 6.1.)
9. $\mathbb{F}_{16}^\times$ grubu 15 elemanlı bir devirli gruptur, dolayısıyla $g$'nin mertebesi 15'tir. $k$'nin 15 ile aralarında asal olduğu $g^k$ kuvvetleri üreteçlerdir ve bunlardan $\varphi(15) = 8$ tane vardır. $g^6$'nın mertebesi $15/\gcd(15, 6) = 5$'tir. (A5, Kısım 5.3.)
10. $\mathbb{F}_{64}$ cisminin $2^6$ elemanı vardır ve 6'nın her $d$ böleni için $2^d$ elemanlı bir alt cismi vardır. Alt cisimler $\mathbb{F}_2$, $\mathbb{F}_4$, $\mathbb{F}_8$ ve $\mathbb{F}_{64}$'tür. $\mathbb{F}_{16}$ ile $\mathbb{F}_{32}$'nin bunların arasında olmadığına dikkat edin. (A5, Kısım 5.4.)
11. Karakteristik 3'te $(a + bi)^3 = a^3 + b^3 i^3 = a + b i^3$ olur, çünkü $\mathbb{F}_3$'te $a^3 = a$ ve $b^3 = b$'dir. Burada $i^3 = -i$'dir, dolayısıyla $a + bi$, $a - bi$'ye gider. Dönüşüm $a + bi$'yi $b = -b$ olduğunda, yani $b = 0$ olduğunda sabit bırakır. Sabit kalan elemanlar $\mathbb{F}_3$'ün elemanlarıdır. (A5, Kısım 5.5.)
12. İki kelime iki konumda farklıdır ve her ayrıt bir konumu değiştirir, dolayısıyla uzaklık 2'dir. İlk adım 1. konumu ya da 2. konumu değiştirir, dolayısıyla biri 100'den, öteki 010'dan geçen 2 en kısa yol vardır. En büyük uzaklık, örneğin 000'dan 111'e, 3'tür. (D1, Kısım 9.4 ve 10.3.)
13. Her ayrıtın bir sol ucu vardır, dolayısıyla $12 \cdot 3 = 36$ ayrıt vardır. Her ayrıtın bir de sağ ucu vardır, dolayısıyla $36/4 = 9$ sağ köşe vardır. (D1, Kısım 9.4.)
14. Doğrusal bağımsız iki vektörü sırayla seçin: birincisi için $15$, ikincisi için $16 - 2 = 14$ seçenek vardır. Boyutu 2 olan her alt uzayın böyle $3 \cdot 2 = 6$ sıralı tabanı vardır. Demek ki $15 \cdot 14/6 = 35$ alt uzay vardır. Bu, $\binom{4}{2}_q$ Gauss binom katsayısının $q = 2$'deki değeridir. (D2, Kısım 4.4.)
15. Bunlardan $(2^4 - 2^2)/4 = 3$ tane vardır: $x^4 + x + 1$, $x^4 + x^3 + 1$ ve $x^4 + x^3 + x^2 + x + 1$. Listeyi kontrol etmek için, kökü olmayan bir polinomun sabit teriminin 1 ve terim sayısının tek sayı olduğuna dikkat edin. Derecesi 4 olan dört polinomda bu iki özellik birden vardır ve dördüncüsü $(x^2 + x + 1)^2 = x^4 + x^2 + 1$'dir. (D2, Kısım 9.6 ve A4, Kısım 6.4.)
