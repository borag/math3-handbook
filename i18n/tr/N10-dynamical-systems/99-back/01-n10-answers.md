---
title: Testin cevapları
source: content/N10-dynamical-systems/99-back/01-n10-answers.md
source_hash: "a8fedd21"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:n10-are-you-ready testinin cevaplarıdır. Her cevabın ardından parantez içinde, o beceriyi öğreten N1, N2, N3, N4, G1, A1 ya da A2 kısmının adı verilir. Bir soruyu kaçırdıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. $x_1 = \frac{1}{2}(1 + 2) = \frac{3}{2}$ ve $x_2 = \frac{1}{2}\left(\frac{3}{2} + \frac{4}{3}\right) = \frac{17}{12}$. $x_n \to L > 0$ ise kuralda $n \to \infty$ alın: $L = \frac{1}{2}(L + 2/L)$, yani $L^2 = 2$ ve $L = \sqrt{2}$. Bu, $x^2 - 2$ için Newton yöntemidir. (N1, Kısım 13.4.)
2. $[0, 1]$ üzerinde kosinüs $1$'den $\cos 1 > 0$'a azalır, bu yüzden $[0, 1]$ aralığını kendi içine dönüştürür. Türevi $-\sin x$'tir ve burada $0 \le \sin x \le \sin 1 < 1$ olur. Ortalama değer teoremine göre $g$, tam $[0, 1]$ uzayının $\sin 1$ sabitli bir büzülme dönüşümüdür. Yani $\cos x = x$ denkleminin $[0, 1]$ içinde tek bir çözümü vardır (yaklaşık $0.739085$) ve $[0, 1]$ içinde başlayan her $x, \cos x, \cos(\cos x), \ldots$ yörüngesi ona yakınsar. (N3, Kısım 8.1 ve N1, Kısım 13.3.)
3. Burada $f'(x) = 3x^2 - 1$ olur ve $x \in [-1, 1]$ için bu değer $[-1, 2]$ içinde kalır. Yani aralıkta $|f'| \le 2$ olur ve ortalama değer teoremi $|f(x) - f(y)| = |f'(c)| \, |x - y| \le 2|x - y|$ verir. (N1, Kısım 8.3.)
4. $F$'nin Jacobi matrisi $\begin{pmatrix} 1 & 2y \\ 2x & 1 \end{pmatrix}$'dir ve $(0, 0)$ noktasında birim matristir. Kısmi türevleri süreklidir ve birim matris tersinirdir, bu yüzden ters fonksiyon teoremi, $F(0, 0) = (0, 0)$ noktasının bir komşuluğunda türevlenebilir bir ters verir. (N2, Kısım 8.3.)
5. Evet. 3 tabanında $\frac{1}{4} = 0.020202\ldots$ olur, çünkü $\sum_{k \ge 1} 2 \cdot 9^{-k} = \frac{2}{9} \cdot \frac{9}{8} = \frac{1}{4}$. Açılım yalnızca 0 ve 2 basamaklarını kullanır, bu yüzden $\frac{1}{4}$ hiç çıkarılmaz. Çıkarılan hiçbir aralığın uç noktası da değildir. (N3, Kısım 4.7.)
6. $(V_i)$, $f(X)$ için bir açık örtü olsun. $f^{-1}(V_i)$ kümeleri açıktır ve $X$'i örter, bu yüzden bunların sonlu tanesi $X$'i örter ve karşılık gelen $V_i$ kümeleri $f(X)$'i örter. $x \mapsto d(x, f(x))$ fonksiyonu süreklidir ve sabit noktalar kümesi onun sıfır kümesidir, yani $\{0\}$ kapalı kümesinin ters görüntüsüdür. Dolayısıyla kapalıdır. (N3, Kısım 5.4.)
7. İkisi de. Küme $\pi_0^{-1}(\{0\})$'dır. Burada $\pi_0(s) = s_0$ çarpım topolojisinde süreklidir ve $\{0\}$, ayrık $\{0, 1\}$ uzayında açıktır. Yani küme açıktır. Tümleyeni $\pi_0^{-1}(\{1\})$ aynı nedenle açıktır, bu yüzden küme kapalıdır da. (G1, Kısım 3.2.)
8. Karakteristik polinom $(2 - \lambda)(1 - \lambda) - 1 = \lambda^2 - 3\lambda + 1$'dir ve kökleri $\frac{3 \pm \sqrt{5}}{2}$, yani yaklaşık $2.618$ ve $0.382$'dir. Çarpımları $\det A = 1$'dir, bu yüzden 1'den büyük bir kök, diğerini $(0, 1)$ aralığına zorlar. (A1, Kısım 8.1.)
9. Tümevarımla $J^n = \begin{pmatrix} 1 & n \\ 0 & 1 \end{pmatrix}$: $J^{n+1} = J^n J = \begin{pmatrix} 1 & n + 1 \\ 0 & 1 \end{pmatrix}$. İki özdeğer de 1 olduğu hâlde $n$ elemanı sınırsız büyür. (A2, Kısım 6.7.)
10. Karakteristik polinom $\lambda^2 - \lambda - 1$'dir ve kökleri $\frac{1 \pm \sqrt{5}}{2}$'dir. Spektral yarıçap altın oran $\frac{1 + \sqrt{5}}{2} \approx 1.618$'dir. Gelfand formülüne göre, her matris normu için $\|A^n\|^{1/n}$ spektral yarıçapa yakınsar. (A2, Kısım 13.2.)
11. $B^2 = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ ve bütün elemanları pozitiftir, bu yüzden $B$ negatif olmayan ilkel bir matristir. Perron-Frobenius teoremine göre $B$'nin, diğer her özdeğerin modülünden büyük, basit ve pozitif bir özdeğeri vardır ve bu özdeğerin elemanları pozitif bir özvektörü vardır. Burada bu özdeğer altın orandır ve özvektör $\left(\frac{1 + \sqrt{5}}{2}, 1\right)$'dir. (A2, Kısım 13.6.)
12. $(a, b) = x(0)$ olmak üzere $x(t) = (a e^{-t}, \, b e^{2t})$. Çözüm ancak ve ancak $b = 0$ ise, yani birinci eksen üzerinde başlıyorsa $0$'a yakınsar. Orijin bir eyerdir. (N4, Kısım 2.4.)
13. Denge noktaları $(0, 0)$, $(1, 0)$ ve $(-1, 0)$'dır. Jacobi matrisi $\begin{pmatrix} 0 & 1 \\ 1 - 3x^2 & 0 \end{pmatrix}$'dir. $(0, 0)$'da özdeğerler $\pm 1$'dir, bu yüzden orijin hiperbolik bir eyerdir. $(1, 0)$'da özdeğerler $\pm i\sqrt{2}$'dir, bu yüzden doğrusallaştırma hiçbir şeye karar vermez. $H = \frac{1}{2}y^2 - \frac{1}{2}x^2 + \frac{1}{4}x^4$ fonksiyonu, $(1, 0)$'da kesin bir yerel minimumu olan bir ilk integraldir. Bu yüzden $(1, 0)$ yakınındaki yörüngeler kapalı eğrilerdir ve $(1, 0)$ bir merkezdir. (N4, Kısım 9.2 ve 11.3.)
14. Çözümler boyunca $\dot V = 2x(-x + y) + 2y(-x - y^3) = -2x^2 - 2y^4$ olur. Bu, orijin dışında negatiftir ve $V$ orijin dışında pozitiftir. Yani $V$ kesin bir Lyapunov fonksiyonudur ve orijin asimptotik kararlıdır. $|(x, y)| \to \infty$ iken $V \to \infty$ olduğu için her çözüm orijine yakınsar. (N4, Kısım 10.3.)
15. $r = 1$ çemberi $2\pi$ periyotlu bir periyodik yörüngedir. $u = r^{-2}$ alın. O zaman $u' = -2(u - 1)$ olur, yani $u(t) = 1 + (u(0) - 1)e^{-2t}$. Bir tur sonra, $t = 2\pi$ için, $P(r) = \left(1 + (r^{-2} - 1)e^{-4\pi}\right)^{-1/2}$ bulunur. Sonra $P(1) = 1$ ve $P'(1) = e^{-4\pi} < 1$ olur, bu yüzden $P$'nin $1$ sabit noktası çeker ve periyodik yörünge kararlıdır. Orijindeki denge noktası dışında her yörüngeyi çeker. (N4, Kısım 12.6.)
