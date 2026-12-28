---
title: Kitap sonu değerlendirmesinin cevapları
source: content/S20-sequences-and-series/99-back/02-s20-answers.md
source_hash: "9c5f17fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bunlar @sec:s20-milestone-check sorularının cevaplarıdır. @sec:s20-are-you-ready sorularının cevapları, soruların bulunduğu sayfadadır. Her cevaptan sonra parantez içinde, bu kitapta yeniden okumanız gereken bölüm ve kısım yazılıdır.

1. Farklar 4, 6, 8, 10'dur ve ikinci farklar hep 2'dir. Genel terim $n(n + 1)$'dir ve 20. terim $20 \cdot 21 = 420$'dir. (Bölüm 1, @sec:npt-differences.)
2. Ortak fark $\frac{39 - 11}{10 - 3} = 4$'tür ve $a_1 = 11 - 2 \cdot 4 = 3$ olur, yani $a_n = 3 + 4(n - 1) = 4n - 1$. Sonra $4n - 1 = 2026$ denkleminden $n = 506.75$ çıkar. Bu bir doğal sayı değildir, bu yüzden 2026 bir terim değildir. 100 ile 1000 arasındaki terimler $a_{26} = 103$'ten $a_{250} = 999$'a kadardır ve bunlardan $250 - 26 + 1 = 225$ tane vardır. (Bölüm 2, @sec:ari-nth-term.)
3. $\frac{200 \cdot 201}{2} = 20\,100$. İkinci toplamın terimleri $k = 1$'den $99$'a kadar $4k + 3$ sayılarıdır, yani 99 terimi vardır ve değeri $\frac{99 \cdot (7 + 399)}{2} = 20\,097$'dir. (Bölüm 3, @sec:gau-arith-series.)
4. İlk $n$ terimin toplamı $\frac{n(n + 1)}{2}$'dir. $n = 44$ için toplam 990, $n = 45$ için 1035'tir. Yani 45 terime ihtiyacınız vardır. (Bölüm 3, @sec:gau-backwards.)
5. Ortak oran $-2$'dir, bu yüzden $a_n = 3 \cdot (-2)^{n - 1}$ ve $a_{10} = 3 \cdot (-2)^9 = -1536$ olur. $4, b, 25$ için $b^2 = 4 \cdot 25 = 100$ olmalıdır, yani $b = 10$. (Bölüm 4, @sec:gsq-nth-term ve @sec:gsq-middle.)
6. $\frac{3^{11} - 1}{3 - 1} = \frac{177\,147 - 1}{2} = 88\,573$. (Bölüm 5, @sec:gsm-formula.)
7. $\displaystyle\sum_{k=1}^{20} (3k - 1) = 3 \cdot \frac{20 \cdot 21}{2} - 20 = 610$. Sonra $\frac{1}{k(k + 1)} = \frac{1}{k} - \frac{1}{k + 1}$ olduğu için ara terimler birbirini götürür ve $1 - \frac{1}{100} = \frac{99}{100}$ bulunur. (Bölüm 6, @sec:sig-rules ve @sec:sig-telescoping.)
8. Terimler 1, 3, 7, 15, 31, 63'tür ve tahmin $a_n = 2^n - 1$'dir. Fibonacci sayıları 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144'tür. (Bölüm 7, @sec:rcs-rules ve @sec:rcs-rabbits.)
9. Başlangıç adımı: $a_1 = 1 = 2^1 - 1$. Tümevarım adımı: bir $n \ge 1$ için $a_n = 2^n - 1$ olduğunu varsayın. O zaman $a_{n+1} = 2(2^n - 1) + 1 = 2^{n+1} - 1$ olur. (Bölüm 8, @sec:dmn-principle.)
10. $n = 1$ için iki taraf da 2'dir. Formül $n$ için doğruysa $(n + 1)(n + 2)$ eklemek $\frac{n(n + 1)(n + 2)}{3} + (n + 1)(n + 2) = \frac{(n + 1)(n + 2)(n + 3)}{3}$ verir. İkinci önerme için $5 - 1 = 4$'tür ve $5^{n+1} - 1 = 5(5^n - 1) + 4$ olur. Bu sayı, $5^n - 1$ sayısı 4'e bölünüyorsa 4'e bölünür. (Bölüm 8, @sec:dmn-sums ve @sec:dmn-divisibility.)
11. $\frac{20 \cdot 21 \cdot 41}{6} = 2870$ ve $\left(\frac{10 \cdot 11}{2}\right)^2 = 55^2 = 3025$. (Bölüm 9, @sec:sqc-squares-proof ve @sec:sqc-cubes.)
12. Terimleri gruplayın: $\frac13 + \frac14 > \frac12$, sonra $\frac15 + \dots + \frac18 > \frac12$ ve böyle devam eder. Her grup $\frac12$'den fazla ekler, bu yüzden kısmi toplamlar her sayıyı aşar. $1 - 1 + 1 - 1 + \dots$ serisinin kısmi toplamları $1, 0, 1, 0, \dots$ olur ve tek bir sayıya yaklaşmaz, bu yüzden serinin toplamı yoktur. (Bölüm 10, @sec:inf-without-bound ve @sec:inf-no-sum.)
13. $200 \cdot \frac{1.005^{60} - 1}{0.005} \approx 13\,954.01$. (Bölüm 5, @sec:gsm-savings.)
14. $P$ taksiti $10\,000 = P \cdot \frac{1 - 1.01^{-12}}{0.01}$ denklemini sağlar, bu yüzden $P \approx 888.49$ lira olur. Toplam faiz $12 \cdot 888.49 - 10\,000 = 661.88$ liradır. (Bölüm 5, @sec:gsm-loans.)
15. $\frac{8}{1 - \frac12} = 16$ ve $0.\overline{45} = \frac{45}{99} = \frac{5}{11}$. Top 2 m düşer, sonra $2 \cdot \left(1.5 + 1.5 \cdot \frac34 + \dots\right) = 2 \cdot \frac{1.5}{1 - \frac34} = 12$ m yukarı ve aşağı gider, yani toplam 14 m yol alır. (Bölüm 11, @sec:igs-formula, @sec:igs-decimals ve @sec:igs-bounce.)
