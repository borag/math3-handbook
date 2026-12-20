---
title: Testin cevapları
source: content/T1-elementary-number-theory/99-back/01-t1-answers.md
source_hash: "297e23d0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:t1-are-you-ready kısmındaki testin cevaplarıdır. Her cevaptan sonra parantez, o beceriyi öğreten kısmın adını verir. Bir soruyu kaçırdıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. $a$ ve $b > 0$ tam sayıları ve $\gcd(a, b) = 1$ olmak üzere $\sqrt{3} = a/b$ olduğunu varsayalım. O zaman $a^2 = 3b^2$ olur, yani 3 sayısı $a^2$'yi böler ve Öklid lemması gereğince 3 sayısı $a$'yı böler. $a = 3c$ yazalım. O zaman $9c^2 = 3b^2$ olur, yani $b^2 = 3c^2$ ve aynı biçimde 3 sayısı $b$'yi böler. Demek ki 3 hem $a$'yı hem $b$'yi böler. Bu, $\gcd(a, b) = 1$ ile çelişir. (F1, Kısım 3.4 ve 9.1.)
2. $a - a = 0 = 5 \cdot 0$ olduğundan $\sim$ yansıyandır. $a - b = 5k$ ise $b - a = 5(-k)$ olur, yani $\sim$ simetriktir. $a - b = 5k$ ve $b - c = 5l$ ise $a - c = 5(k + l)$ olur, yani $\sim$ geçişkendir. Sınıflar, $r = 0, 1, 2, 3, 4$ için $[r] = \{5k + r : k \in \mathbb{Z}\}$ olan beş kümedir. (F1, Kısım 6.2 ve 6.3.)
3. $391 = 1 \cdot 299 + 92$, $299 = 3 \cdot 92 + 23$ ve $92 = 4 \cdot 23$ olduğundan $d = 23$ bulunur. Geriye doğru yerine koyma $23 = 299 - 3 \cdot 92 = 299 - 3 \cdot (391 - 299) = 4 \cdot 299 - 3 \cdot 391$ verir, yani $u = -3$ ve $v = 4$. (F1, Kısım 8.4 ve 8.5.)
4. Bézout özdeşliği gereğince $au + bv = 1$ olacak biçimde $u$ ve $v$ tam sayıları vardır. O zaman $c = acu + bcv$ olur. $a$ sayısı $acu$'yu böler. $a \mid bc$ olduğundan $bcv$'yi de böler. Demek ki $a$, toplam olan $c$'yi böler. (F1, Kısım 8.5.)
5. $1260 = 2^2 \cdot 3^2 \cdot 5 \cdot 7$. Bir bölen, $0 \le i, j \le 2$ ve $0 \le k, l \le 1$ olmak üzere $2^i 3^j 5^k 7^l$ biçimindedir. Bu yüzden $3 \cdot 3 \cdot 2 \cdot 2 = 36$ bölen vardır. (F1, Kısım 9.3.)
6. $7 \cdot 13 = 91 = 3 \cdot 30 + 1$ olduğundan 7'nin 30 modülündeki tersi 13'tür. İki tarafı 13 ile çarpın: $x \equiv 13 \cdot 4 = 52 \equiv 22 \pmod{30}$. Kontrol: $7 \cdot 22 = 154 = 5 \cdot 30 + 4$. (F1, Kısım 9.5.)
7. Fermat'nın küçük teoremi gereğince $2^{12} \equiv 1 \pmod{13}$ ve $1000 = 83 \cdot 12 + 4$ olduğundan $2^{1000} \equiv 2^4 = 16 \equiv 3 \pmod{13}$. (F1, Kısım 9.5.)
8. $100 = 2^2 \cdot 5^2$ olduğundan $\varphi(100) = 100 \cdot \tfrac{1}{2} \cdot \tfrac{4}{5} = 40$. $\gcd(3, 100) = 1$ olduğundan Euler teoremi $3^{40} \equiv 1 \pmod{100}$ verir. Ayrıca $2002 = 50 \cdot 40 + 2$ olduğundan $3^{2002} \equiv 3^2 = 9 \pmod{100}$ ve son iki basamak 09'dur. (F1, Kısım 9.5.)
9. $x \equiv 2 \pmod 5$ koşulunu sağlayan sayılar $2, 7, 12, 17, \dots$ olur. Bunlardan 4 modülünde 1'e denk olan ilki 17'dir, yani ilk iki denklik $x \equiv 17 \pmod{20}$ der. Ayrıca $17 = 2 \cdot 7 + 3$ olduğundan 17, üçüncü denkliği de sağlar. Çin kalan teoremi gereğince çözümler $x \equiv 17 \pmod{140}$ olan tam sayılardır. (F1, Kısım 9.6.)
10. $\varphi(55) = 4 \cdot 10 = 40$ ve $3 \cdot 27 = 81 = 2 \cdot 40 + 1$ olduğundan $d = 27$. Şifreli metin $c = 8^3 = 512 = 9 \cdot 55 + 17$ olduğundan $c = 17$'dir. Şifreyi çözmek için $17^{27}$ sayısını 5 modülünde ve 11 modülünde hesaplayın. 5 modülünde $17 \equiv 2$ ve $2^{27} = (2^4)^6 \cdot 2^3 \equiv 8 \equiv 3$. 11 modülünde $17 \equiv 6$ ve $6^{27} = (6^{10})^2 \cdot 6^7 \equiv 6^7$. $6^2 \equiv 3$ olduğundan $6^6 \equiv 27 \equiv 5$ ve $6^7 \equiv 30 \equiv 8$ bulunur. 55 modülünde, 5 modülünde 3'e ve 11 modülünde 8'e denk olan sayı 8'dir; bu da iletidir. (F1, Kısım 9.6 ve 9.7.)
11. $n = 1$ için iki taraf da 1'dir. $1 + 3 + \dots + (2n - 1) = n^2$ olduğunu varsayın. İki tarafa $2n + 1$ ekleyin: sol taraf $2(n + 1) - 1$'e kadar olan toplam olur, sağ taraf ise $n^2 + 2n + 1 = (n + 1)^2$ olur. (F1, Kısım 7.2.)
12. $k! \, (p - k)! \binom{p}{k} = p!$ ve $p$, $p!$'i böler. $k!$ ile $(p - k)!$'in her çarpanı $p$'den küçüktür, bu yüzden $p$ bunların hiçbirini bölmez ve Öklid lemması gereğince $p$, $k! \, (p - k)!$'i bölmez. Öklid lemması yine $p$'nin $\binom{p}{k}$'yı böldüğünü verir. (F1, Kısım 7.6 ve 9.1.)
13. 10'a bölmede 10 olası kalan ve 11 tam sayı vardır. Güvercin yuvası ilkesi gereğince bu tam sayılardan ikisinin kalanı aynıdır ve farkları 10'a bölünür. (F1, Kısım 10.2.)
14. $x = y = 1$ alınınca binom teoremi gereğince, $k = 0, \dots, 2n$ için $\binom{2n}{k}$ olan $2n + 1$ sayının toplamı $2^{2n} = 4^n$'dir. Bunların en büyüğü en az ortalamaları olan $4^n/(2n + 1)$ kadardır ve en büyükleri $\binom{2n}{n}$'dir. (F1, Kısım 7.6.)
15. Vieta formülleri gereğince $r + s = 5$ ve $rs = 3$ olduğundan $r^2 + s^2 = (r + s)^2 - 2rs = 25 - 6 = 19$. Sonra $x^2 + 6x + 2 = (x + 3)^2 - 9 + 2 = (x + 3)^2 - 7$. De Moivre formülü gereğince $\omega^3 = \cos 2\pi + i \sin 2\pi = 1$. O zaman $(\omega - 1)(1 + \omega + \omega^2) = \omega^3 - 1 = 0$ ve $\omega \ne 1$ olduğundan $1 + \omega + \omega^2 = 0$. (S15, Kısım 7.2 ve 11.1; S23, Kısım 9.1 ve 10.3.)
