---
title: Testin cevapları
source: content/N3-real-analysis/99-back/01-n3-answers.md
source_hash: "c064db74"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:n3-are-you-ready kısmındaki soruların cevaplarıdır. Her cevaptan sonra parantez içinde, o beceriyi öğreten N1 ya da F1 kısmının adı verilir. Bir soruyu yapamadıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. Her $1 - 1/n$ elemanı 1'den küçüktür, bu yüzden 1, $A$ için bir üst sınırdır. $b < 1$ olsun. Arşimet özelliği gereğince $1/n < 1 - b$ olacak şekilde bir $n$ vardır ve o zaman $1 - 1/n > b$ olur. Yani $b$ bir üst sınır değildir ve $\sup A = 1$ olur. 1 sayısı $A$ içinde değildir, bu yüzden $A$'nın en büyük elemanı yoktur. En küçük eleman $n = 1$ için $0$'dır, dolayısıyla $\inf A = 0$ olur. (N1, Kısım 1.3 ve 1.4.)
2. Limite olan uzaklık $\left|\frac{2n + 1}{n + 3} - 2\right| = \frac{5}{n + 3} < \frac{5}{n}$ olur. $\varepsilon > 0$ olsun ve $N > 5/\varepsilon$ olan bir tam sayı alın. $n \ge N$ için uzaklık $5/N < \varepsilon$ değerinden küçüktür. (N1, Kısım 2.2.)
3. $\varepsilon = 1$ alın. Her $n \ge N$ için $|x_n - x_N| < 1$ olacak şekilde bir $N$ vardır, bu yüzden bu $n$ değerleri için $|x_n| < |x_N| + 1$ olur. $|x_1|, \dots, |x_{N-1}|$ ve $|x_N| + 1$ sayılarının en büyüğü bütün dizi için bir sınırdır. $s_n$ dizisi bir Cauchy dizisi değildir. $s_{2n} - s_n = \frac{1}{n + 1} + \dots + \frac{1}{2n}$ farkı $n$ terimden oluşur ve her terim en az $\frac{1}{2n}$ olduğu için fark her $n$ için en az $\frac{1}{2}$ olur. (N1, Kısım 3.4.)
4. Gerçek sayıların her sınırlı dizisinin yakınsak bir alt dizisi vardır. Çift indisli terimler $x_{2k} = 1 + \frac{1}{2k}$ olup 1'e yakınsar. Tek indisli terimler $-1$'e yakınsar. (N1, Kısım 3.3.)
5. $f(x) = x^3 + x - 1$ fonksiyonu süreklidir ve $f(0) = -1 < 0$, $f(1) = 1 > 0$ olur. Ara değer teoremi $(0, 1)$ aralığında bir çözüm verir. $x < y$ ise $x^3 < y^3$ olur, bu yüzden $f(x) < f(y)$ çıkar. Böylece $f$ kesin artandır ve en çok bir sıfırı vardır. (N1, Kısım 6.1.)
6. $[0, 1]$ üzerinde fonksiyon düzgün süreklidir: $|x^2 - y^2| = |x + y| \, |x - y| \le 2|x - y|$ olduğundan $\delta = \varepsilon/2$ işe yarar. $\mathbb{R}$ üzerinde düzgün sürekli değildir. $\varepsilon = 1$, $x = n + \frac{1}{n}$ ve $y = n$ alın. O zaman $|x - y| = \frac{1}{n}$ istediğiniz kadar küçüktür ama $x^2 - y^2 = 2 + \frac{1}{n^2} > 1$ olur. (N1, Kısım 6.4.)
7. $x = y$ için ispatlanacak bir şey yoktur. $x \ne y$ için ortalama değer teoremi, $x$ ile $y$ arasında $\sin x - \sin y = \cos c \, (x - y)$ olacak şekilde bir $c$ verir. $|\cos c| \le 1$ olduğundan eşitsizlik çıkar. (N1, Kısım 8.3.)
8. $[\frac{k-1}{n}, \frac{k}{n}]$ aralığında $f$'nin en küçük değeri $\frac{k-1}{n}$, en büyük değeri $\frac{k}{n}$ olur. Alt toplam $L_n = \sum_{k=1}^n \frac{k - 1}{n^2} = \frac{n - 1}{2n}$, üst toplam $U_n = \sum_{k=1}^n \frac{k}{n^2} = \frac{n + 1}{2n}$ olur. $U_n - L_n = \frac{1}{n}$ farkı 0'a yakınsar, bu yüzden Riemann ölçütü gereğince $f$ integrallenebilirdir. İntegral her $n$ için $L_n$ ile $U_n$ arasında yer alır, dolayısıyla $\frac{1}{2}$ olur. (N1, Kısım 10.2 ve 10.3.)
9. $0 \le x < 1$ için $x^n$ kuvvetleri 0'a yakınsar, $x = 1$ noktasında hepsi 1'dir. Limit fonksiyon 1'de sürekli değildir ama her $x^n$ süreklidir. Sürekli fonksiyonların düzgün limiti süreklidir, bu yüzden yakınsaklık düzgün değildir. Seri için, her $x$ için $\left|\frac{\sin nx}{n^2}\right| \le \frac{1}{n^2}$ olur ve $\sum \frac{1}{n^2}$ yakınsar. Weierstrass M-testi $\mathbb{R}$ üzerinde düzgün yakınsaklık verir. (N1, Kısım 14.1, 14.3 ve 14.5.)
10. Birinci seride iki terimin oranı $\frac{|x|}{2}$ olduğundan yarıçap 2'dir. İkinci seride oran $(n + 1)|x|$ olur ve her $x \ne 0$ için sonsuza ıraksar. Bu yüzden yarıçap 0'dır ve seri yalnızca $x = 0$ noktasında yakınsar. (N1, Kısım 15.1.)
11. Öyle bir $\varepsilon > 0$ vardır ki her $\delta > 0$ için $|x - a| < \delta$ ve $|f(x) - f(a)| \ge \varepsilon$ olan bir $x$ bulunur. (F1, Kısım 2.3 ve 2.4.)
12. Görüntü $f([-1, 2]) = [0, 4]$ olur. Ters görüntüler $f^{-1}([1, 4]) = [-2, -1] \cup [1, 2]$ ve $f^{-1}((-\infty, 0)) = \emptyset$ olur. Genel olarak $f(f^{-1}(B)) = B \cap [0, \infty)$ olur. $B$ negatif bir sayı içeriyorsa, örneğin $B = (-\infty, 0)$ ise bu $B$ değildir. (F1, Kısım 5.2.)
13. Her dizi için $a_n - a_n = 0 \to 0$ olur, bu yüzden $\sim$ yansıyandır. $a_n - b_n \to 0$ ise $b_n - a_n = -(a_n - b_n) \to 0$ olur, bu yüzden $\sim$ simetriktir. $a_n - b_n \to 0$ ve $b_n - c_n \to 0$ ise ikisinin toplamı olan $a_n - c_n$ de 0'a yakınsar, bu yüzden $\sim$ geçişkendir. (F1, Kısım 6.3 ve N1, Kısım 2.4.)
14. Her rasyonel sayıyı $q \ge 1$ olmak üzere en sade biçimde $p/q$ diye yazın. $\mathbb{Q}$ kümesinden $\mathbb{Z} \times \mathbb{N}$ kümesine giden $p/q \mapsto (p, q)$ dönüşümü bire birdir. İki sayılabilir kümenin çarpımı sayılabilirdir ve sayılabilir bir kümenin alt kümesi sayılabilirdir. Böylece $\mathbb{Q}$ sayılabilirdir. (F1, Kısım 10.3 ve 10.4.)
15. $s_1, s_2, s_3, \dots$ dizilerinin, değerleri $\{0, 1\}$ içinde olan bütün diziler olduğunu varsayın. Yeni bir $t$ dizisini $t(n) = 1 - s_n(n)$ ile tanımlayın. Her $n$ için $t$ dizisi $s_n$ dizisinden $n$ numaralı yerde farklıdır, bu yüzden $t$ listede yoktur. Bu çelişki, kümenin sayılabilir olmadığını gösterir. (F1, Kısım 10.5.)
