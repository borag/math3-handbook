---
title: Testin cevapları
source: content/D11-olympiad-combinatorics/99-back/01-d11-answers.md
source_hash: "634b62ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:d11-are-you-ready kısmındaki soruların cevaplarıdır. Her cevabın ardından parantez içinde, o beceriyi öğreten F1 ya da D1 kısmı belirtilmiştir. Bir soruyu kaçırdıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. $n = 1$ için iki taraf da 1'dir. $1 + 3 + \dots + (2n - 1) = n^2$ ise $2n + 1$ eklemek $n^2 + 2n + 1 = (n + 1)^2$ verir. Bu, $n + 1$ için olan önermedir. (F1, Kısım 7.1 ve 7.2.)
2. $12 = 4 + 4 + 4$, $13 = 4 + 4 + 5$, $14 = 4 + 5 + 5$ ve $15 = 5 + 5 + 5$ durumları geçerlidir. $n \ge 16$ olsun ve önermenin 12'den $n - 1$'e kadar bütün tam sayılar için geçerli olduğunu varsayalım. O zaman $n - 4 \ge 12$ bir dörtler ve beşler toplamıdır ve bir dört daha eklemek $n$'yi verir. (F1, Kısım 7.3.)
3. $x, y \ge 1$ için $x^2 - y^2 = 1$ olduğunu varsayalım. O zaman $(x - y)(x + y) = 1$ olur. $x + y$ çarpanı pozitif bir tam sayıdır, bu yüzden $x - y$ de pozitiftir. Böylece iki çarpan da çarpımı 1 olan pozitif tam sayılardır. Yani $x + y = 1$ olur. Ama $x + y \ge 2$, bu bir çelişkidir. (F1, Kısım 3.4.)
4. $n$'nin 1'den büyük bölenlerinin kümesi $n$'yi içerir, bu yüzden boş değildir ve iyi sıralama ilkesine göre bir en küçük elemanı $d$ vardır. $d$ asal olmasaydı $1 < a < d$ olacak biçimde $d = ab$ yazılırdı. O zaman $a$, $n$'yi böler ve $a < d$ olur, bu da $d$'nin seçimiyle çelişir. Yani $d$, $n$'nin asal bir bölenidir. (F1, Kısım 7.4 ve 9.1.)
5. $2^3 = 8 \equiv 1 \pmod 7$, bu yüzden $2^{99} = (2^3)^{33} \equiv 1$ ve $2^{100} \equiv 2$ olur. Kalan 2'dir. (F1, Kısım 9.4.)
6. $n = a_k 10^k + \dots + a_1 10 + a_0$ yazın; $a_i$ basamaklardır. $10 \equiv 1 \pmod 9$ olduğundan her $10^i \equiv 1$ olur, bu yüzden $n \equiv a_k + \dots + a_1 + a_0 \pmod 9$ bulunur. (F1, Kısım 8.6 ve 9.4.)
7. 5'e bölünce beş kalan vardır, tam sayı ise altıdır. Güvercin yuvası ilkesine göre tam sayılardan ikisinin kalanı aynıdır ve farkları 5'e bölünür. (F1, Kısım 10.2; D1, Kısım 4.1.)
8. $\binom{10}{3} = \frac{10 \cdot 9 \cdot 8}{3 \cdot 2 \cdot 1} = 120$. $n$ elemanlı bir kümenin $2^n$ alt kümesi vardır, çünkü her eleman ya alt kümededir ya da değildir. Büyüklüğe göre sayılınca $k = 0, 1, \dots, n$ için $k$ elemanlı $\binom{n}{k}$ alt küme vardır. İki sayım eşittir. (D1, Kısım 1.5, 3.1 ve 3.2.)
9. 20 kişiyle evet. Derecelerin toplamı $20 \cdot 3 = 60$'tır, bu çifttir ve böyle bir çizge vardır. İki çemberin her birine 10 kişi yerleştirin. Her kişi aynı çemberdeki iki komşusuyla ve öbür çemberde aynı yerdeki kişiyle el sıkışır. 21 kişiyle hayır. Derecelerin toplamı $63$ olurdu, ama el sıkışma lemmasına göre bu toplam el sıkışma sayısının iki katıdır, yani çifttir. (D1, Kısım 1.6 ve 9.3.)
10. Son karo bir kareyi ya da iki kareyi kaplar, bu yüzden $n \ge 3$ için $a_n = a_{n-1} + a_{n-2}$ olur ve $a_1 = 1$, $a_2 = 2$'dir. Değerler $1, 2, 3, 5, 8, 13, 21, 34, 55, 89$'dur, bu yüzden $a_{10} = 89$. Bunlar bir basamak kaydırılmış Fibonacci sayılarıdır. (D1, Kısım 6.1; F1, Kısım 7.5.)
11. Bir yolun 8 adımı vardır ve bunların 4'ü sağa gider, bu yüzden $\binom{8}{4} = 70$ yol vardır. Doğrunun üstüne hiç çıkmayan yolları $C_4 = \frac{1}{5} \binom{8}{4} = 14$ Catalan sayısı sayar. (D1, Kısım 3.5 ve 7.4.)
12. $n$ köşeli bir ağacın $n - 1$ ayrıtı vardır, bu yüzden bu ağacın 9 ayrıtı vardır ve dereceleri toplamı 18'dir. Ağaç bağlantılı olduğundan ve birden fazla köşesi olduğundan her köşenin derecesi en az 1'dir. En fazla bir köşenin derecesi 1 olsaydı dereceler toplamı en az $1 + 2 \cdot 9 = 19$ olurdu. Yani en az iki köşe yapraktır. (D1, Kısım 11.1 ve 11.2.)
13. Küp çizgesi iki parçalıdır: çift sayıda bir içeren dizgileri bir tarafa, ötekileri öbür tarafa koyun. Bir ayrıt bir biti değiştirir, bu yüzden birlerin sayısını 1 değiştirir ve iki tarafı birleştirir. $K_4$ iki parçalı değildir, çünkü bir üçgen içerir ve iki parçalı bir çizgede uzunluğu tek sayı olan döngü yoktur. (D1, Kısım 9.4 ve 10.7.)
14. Hayır. A, B ve C öğrencileri aralarında yalnızca 1 ve 2 numaralı iki işi yapabilir. Hall koşulu, her öğrenci kümesinin en az üye sayısı kadar iş yapabilmesini ister ve bu küme koşulu bozar. (D1, Kısım 12.2.)
15. Bir $p$ kişisi alın. Diğer beş kişiden en az üçü $p$'yi tanır ya da en az üçü $p$'yi tanımaz; bu, güvercin yuvası ilkesinin sonucudur. $a$, $b$ ve $c$ kişilerinin $p$'yi tanıdığını varsayalım; diğer durum, kelimelerin yerleri değiştirilince aynıdır. $a$, $b$ ve $c$'den ikisi birbirini tanıyorsa, bu ikisi $p$ ile birlikte birbirini tanıyan üç kişi olur. Tanımıyorlarsa $a$, $b$ ve $c$ kişilerinin hiçbiri diğerini tanımaz. (D1, Kısım 14.1.)
