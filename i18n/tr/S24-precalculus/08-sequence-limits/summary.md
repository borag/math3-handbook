---
title: Özet
source: content/S24-precalculus/08-sequence-limits/summary.md
source_hash: "228e7e56"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Bölümün başında, bir hesap makinesinin kosinüs tuşuna art arda basınca ekran $0.739\,085$ değerinde durdu. Bir dizi, $(n, a_n)$ noktalarıyla gösterilebilir. $x_{n+1} = g(x_n)$ indirgeme bağıntısı ise $g$ fonksiyonunun grafiği ile $y = x$ doğrusu arasında bir örümcek ağı olarak çizilebilir.
2. Heron kuralı $x_{n+1} = \frac12\left(x_n + \frac{2}{x_n}\right)$, $\sqrt2$ sayısını verir. Hatası $x_{n+1} - \sqrt2 = \frac{(x_n - \sqrt2)^2}{2x_n}$ eşitliğine uyar. Bu yüzden doğru rakam sayısı her adımda yaklaşık iki katına çıkar.
3. Her $\varepsilon > 0$ için, her $n \ge N$ olduğunda $|a_n - L| < \varepsilon$ olacak biçimde bir $N$ varsa, $L$ sayısı $a_n$ dizisinin limitidir. Bunu $a_n \to L$ ya da $\lim_{n \to \infty} a_n = L$ diye yazarız. Yaklaşmak yetmez ve terimlerin adım adım yaklaşması gerekmez.
4. Bir dizinin en fazla bir limiti vardır ve yakınsak bir dizi sınırlıdır. $(-1)^n$ dizisi sınırlıdır ama limiti yoktur.
5. $a_n \to A$ ve $b_n \to B$ ise toplamlar, farklar, çarpımlar ve bölümler ($B \ne 0$ olmak koşuluyla) limitlerin toplamına, farkına, çarpımına ve bölümüne yakınsar. Kurallar için iki limitin de var olması gerekir. $n$ cinsinden iki polinomun bölümünün limitini bulmak için paydadaki en yüksek $n$ kuvvetine bölün.
6. Sıkıştırma: $a_n \le c_n \le b_n$ ise ve $a_n$ ile $b_n$ dizileri $L$'ye yakınsıyorsa $c_n$ de $L$'ye yakınsar. Bununla $\frac{\sin n}{n} \to 0$, $|r| < 1$ için $r^n \to 0$ ve $b > 0$ için $b^{1/n} \to 1$ bulunur. Limitler $\cos$, $\sin$ ve $\sqrt{\phantom{x}}$ içine geçer. Bu yüzden $x_{n+1} = g(x_n)$ dizisinin limiti varsa ve $g$ sürekliyse $g(L) = L$ eşitliğini sağlar.
7. Her $M$ düzeyi için belli bir indisten sonraki bütün terimler $M$ değerinin üstündeyse dizi sonsuza ıraksar. Sınırsız olmak bununla aynı şey değildir. Terimleri pozitif olan bir dizide $a_n \to \infty$ olur ancak ve ancak $\frac{1}{a_n} \to 0$ ise.
8. Terimleri pozitif bir dizide $\frac{a_{n+1}}{a_n} \to \rho < 1$ ise $a_n \to 0$ olur. Bu, büyüme merdivenini sıralar: $\log_2 n$, $n^k$, $b^n$ ($b > 1$), $n!$, $n^n$. Her biri öncekinden daha hızlı büyür. İlk terimlerin tablosu yanıltabilir.
9. Üstten sınırlı artan bir dizinin ve alttan sınırlı azalan bir dizinin limiti vardır. İspat aralıkları ikiye böler ve gerçek sayıların tamlığını kullanır. Bu teorem, kosinüs tuşunun her başlangıçtan $\cos L = L$ denkleminin tek çözümüne yakınsadığını ispatlar.
10. $\left(1 + \frac1n\right)^n \to e$ olur ve hata yaklaşık $\frac{e}{2n}$ kadardır. $\left(1 - \frac1n\right)^n \to \frac1e$ olur. $s_n = \sum_{k=0}^{n} \frac{1}{k!}$ toplamları $e$ sayısına çok daha hızlı yakınsar ve hata en fazla $\frac{1}{n! \cdot n}$ kadardır. Bu küçük hata, $e$ sayısının irrasyonel olduğunu ispatlar.
11. Birim çemberin içindeki düzgün çokgenlerin yarım çevre uzunlukları olan $n\sin\frac{\pi}{n}$ değerleri $\pi$'ye yakınsar ve hata en fazla $\frac{\pi^3}{2n^2}$ kadardır.

## Semboller

$\lim_{n \to \infty} a_n = L$ ve $a_n \to L$, $a_n$ dizisinin limitinin $L$ olduğunu söyler. $a_n \to \infty$, dizinin sonsuza ıraksadığını söyler ve $\infty$ bir sayı değildir. Yunanca $\varepsilon$ harfi bir toleranstır, $N$ ise terimlerin bu toleransın içinde kaldığı indistir. Bir kuralın örümcek ağı, $g$ fonksiyonunun grafiği ve $y = x$ doğrusuyla çizilir. $\lfloor x \rfloor$, $x$ sayısından büyük olmayan en büyük tam sayıdır. $p_n = n\sin\frac{\pi}{n}$, birim çemberin içindeki $n$ kenarlı düzgün çokgenin çevre uzunluğunun yarısıdır.
