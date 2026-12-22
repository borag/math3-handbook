---
title: Hazır mısınız?
source: content/D1-discrete-mathematics/00-front/02-d1-are-you-ready.md
source_hash: "6c3c907a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın F1 İspatlar'dan ve okul cebirinden kullandığı becerileri kontrol eder. 15 soru içerir. Soruları bilgisayar kullanmadan, kurşun kalemle çözün. Çoğu kişinin yaklaşık 40 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:d1-answers kısmındadır ve her cevap, o beceriyi öğreten F1 kısmının adını verir.

12 ya da daha fazla soruya doğru cevap verirseniz Bölüm 1'den başlayın. Bir soruyu yapamazsanız, bu kitabın o soruyu gerektiren bölümüne gelmeden önce cevabında adı geçen kısmı okuyun. 1 ile 4 arası sorular Bölüm 1'den başlayarak, soru 5 ise Bölüm 8, 9 ve 10'da gerekir. 6 ile 9 arası sorular hemen her bölümde, en çok da Bölüm 3, 6 ve 7'de gerekir. Soru 10, Bölüm 4 ve 5 için; soru 11, Kısım 3.6 ve 5.5 için gerekir. Soru 12 ve 13, Bölüm 1 ve 4 için gerekir. Soru 14, Bölüm 6 için; soru 15, Bölüm 7 için gerekir.

## Kümeler, fonksiyonlar ve bağıntılar

1. $A = \{1, 2, 3\}$ ve $B = \{x, y\}$ olsun. $A \times B$ kümesinin elemanlarını listeleyin. $A \times B$ kümesinin ve $\mathcal{P}(A)$ kuvvet kümesinin kaçar elemanı vardır?
2. $\{1, 2, \dots, 20\}$ içinde $A$, 2'nin katlarının kümesi, $B$ de 3'ün katlarının kümesi olsun. $A \cap B$ kümesini listeleyin. $A$, $B$ ve $A \cup B$ kümelerinin kaçar elemanı vardır?
3. Bu fonksiyonların hangileri birebir, hangileri örten, hangileri birebir örtendir? $f(n) = 2n$ ile $f \colon \mathbb{Z} \to \mathbb{Z}$; $g(n) = n + 3$ ile $g \colon \mathbb{Z} \to \mathbb{Z}$; $h(x) = x^2$ ile $h \colon \mathbb{R} \to \mathbb{R}$. Birebir örten olanların her birinin tersini verin.
4. $\{1, 2, 3\}$ kümesinden $\{x, y\}$ kümesine kaç fonksiyon vardır? Bunların kaçı birebir, kaçı örtendir?
5. $\mathbb{Z}$ üzerinde, $3$ sayısı $a - b$'yi böldüğünde $a \sim b$ olsun. $\sim$ bağıntısının bir denklik bağıntısı olduğunu ispatlayın. Denklik sınıfları nelerdir ve $\mathbb{Z}$'nin hangi bölüntüsünü oluştururlar?

## Tümevarım ve özyineleme

6. Her $n \ge 1$ için $1 \cdot 2 + 2 \cdot 3 + \dots + n(n + 1) = \frac{n(n + 1)(n + 2)}{3}$ olduğunu tümevarımla ispatlayın.
7. $a_0 = 1$ ve $n \ge 1$ için $a_n = 2a_{n-1} + 1$ olsun. $a_1, \dots, a_4$ değerlerini hesaplayın, $a_n$ için bir formül tahmin edin ve onu tümevarımla ispatlayın.
8. Fibonacci sayıları $F_0 = 0$, $F_1 = 1$ ve $F_{n+2} = F_{n+1} + F_n$ ile verilir. $F_2, \dots, F_{10}$ sayılarını hesaplayın. Sonra her $n \ge 1$ için $F_n \le 2^{n-1}$ olduğunu güçlü tümevarımla ispatlayın.
9. Pascal üçgeninin $n = 6$ satırını, $1, 5, 10, 10, 5, 1$ olan $n = 5$ satırından hesaplayın. $(x + y)^4$ ifadesini binom teoremiyle açın ve $\sum_{k=0}^{5} \binom{5}{k}$ ile $\sum_{k=0}^{5} (-1)^k \binom{5}{k}$ toplamlarını hesaplayın.

## Tam sayılar ve denklikler

10. $-17$ sayısı $5$'e bölündüğünde bölümü ve kalanı bulun. $\gcd(84, 36)$ değerini Öklid algoritmasıyla bulun, ayrıca $84s + 36t = \gcd(84, 36)$ olacak şekilde $s$ ve $t$ tam sayılarını bulun.
11. $2^{10} \bmod 11$ ve $3^{100} \bmod 7$ değerlerini hesaplayın. $\varphi$, Euler fonksiyonu olmak üzere $\varphi(12)$ ve $\varphi(7)$ değerlerini hesaplayın.

## Sonlu ve sonsuz kümeler

12. Güvercin yuvası ilkesini ifade edin. Herhangi 5 tam sayı arasında, 4'e bölündüğünde aynı kalanı veren iki tanesinin bulunduğunu ispatlayın. $\lfloor 17/5 \rfloor$ ve $\lfloor -17/5 \rfloor$ değerlerini hesaplayın.
13. $\mathbb{N} = \{0, 1, 2, \dots\}$ kümesinden tek sayı olan doğal sayıların $\{1, 3, 5, \dots\}$ kümesine birebir örten bir fonksiyon verin. $\{1, \dots, 5\}$ kümesinden $\{1, \dots, 4\}$ kümesine neden birebir bir fonksiyon yoktur?

## Okul cebiri

14. $x^2 - 5x + 6 = 0$ ve $x^2 - x - 1 = 0$ denklemlerini çözün. İkinci denklemin $r$ ve $s$ köklerinin $r + s = 1$ ve $rs = -1$ eşitliklerini sağladığını kontrol edin.
15. $x^3 - 2x + 1$ polinomunu $x - 1$'e bölün. Sonra $\frac{1}{(1 - x)(1 - 2x)} = \frac{A}{1 - x} + \frac{B}{1 - 2x}$ olacak şekilde $A$ ve $B$ sayılarını bulun.
