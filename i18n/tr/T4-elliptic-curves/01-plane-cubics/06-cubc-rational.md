---
title: Rasyonel ve rasyonel olmayan kübikler
source: content/T4-elliptic-curves/01-plane-cubics/06-cubc-rational.md
source_hash: "6e5aa1b5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

T1, çemberin bütün rasyonel noktalarını tek bir doğru ailesiyle buldu (@prop:dio-conic-line). $(-1, 0)$ noktasından geçen bir doğrunun $t$ eğimi $\left( \frac{1 - t^2}{1 + t^2}, \frac{2t}{1 + t^2} \right)$ noktasını verdi ve diğer her rasyonel nokta bu yolla elde edilir. Noktaları tek bir parametrenin rasyonel fonksiyonlarından gelen bir eğriye rasyonel denir. Düğümlü ve sivri noktalı kübikler rasyoneldir. $y^2 = x^3 - x$ ise rasyonel değildir ve bu, A5'teki bir soruyu cevaplar.

## Tekil noktadan geçen doğrularla parametrelendirme

Bir kübiğin $R$ tekil noktasından geçen bir doğru, kübiği $R$'de iki kez keser ve bir kez daha bir noktada keser. Doğru rasyonel ise bu nokta da rasyoneldir. $y^2 = x^3 + x^2$ düğümünde $y = tx$ doğrusu $t^2x^2 = x^3 + x^2$ verir, yani $x^2\bigl(x - (t^2 - 1)\bigr) = 0$ olur. Üçüncü nokta $(x, y) = (t^2 - 1,\ t^3 - t)$ noktasıdır. Bu, $t = y/x$ olmak üzere @prop:cubc-node-cusp içindeki dönüşümdür. Sivri noktada aynı doğrular $(t^2, t^3)$ verir. @fig:cubc-parametrize düğümden geçen dört doğruyu gösteriyor.

::: figure fig:cubc-parametrize {fig=t4-cubc-parametrize width=0.8}
$y^2 = x^3 + x^2$ düğümü ve içinden geçen $y = tx$ biçimindeki dört doğru. $t = 1/2$, $-1/2$, $3/2$, $2$ eğimleri $(-3/4, -3/8)$, $(-3/4, 3/8)$, $(5/4, 15/8)$ ve $(3, 6)$ noktalarını verir. $y = x$ ve $y = -x$ doğruları düğümdeki teğetlerdir ve düğümün kendisini verir.
:::

A5'in diliyle (@sec:aclo-luroth) düğümün $\mathbb{Q}(x, y)$ fonksiyon cismi, $t = y/x$ olmak üzere $\mathbb{Q}(t)$'ye eşittir. Dolayısıyla çemberin fonksiyon cismi gibi (@prop:aclo-circle) saf aşkındır (@def:aclo-pure).

## Dört rasyonel noktalı bir kübik

$y^2 = x^3 - x$ eğrisinin rasyonel noktaları azdır; bunu Fermat'nın inişi gösterir. T1 iniş yoluyla $x^4 + y^4 = z^2$ (@thm:dio-fermat-four) ve $x^4 - y^4 = z^2$ (@lem:dio-four-minus) denklemlerinin pozitif tam sayılarda çözümü olmadığını ispatladı. Bundan, kenarları rasyonel olan hiçbir dik üçgenin alanının bir rasyonel sayının karesi olmadığı çıkar (@thm:dio-right-triangle).

::: proposition prop:cubc-e3-points (Üçüncü eğrinin rasyonel noktaları)
$y^2 = x^3 - x$ eğrisinin rasyonel noktaları $O$, $(0, 0)$, $(1, 0)$ ve $(-1, 0)$ noktalarıdır.
:::

::: proof
Bu dört nokta eğri üzerindedir. $(x, y)$, $y \neq 0$ olan bir rasyonel nokta olsun. O zaman $x \neq 0$ ve $x \neq \pm 1$ olur, çünkü bu değerlerde $x^3 - x = 0$ olur. $a = (x^2 - 1)/y$, $b = 2x/y$ ve $c = (x^2 + 1)/y$ olsun. Bunlar sıfırdan farklı rasyonel sayılardır ve
$$ a^2 + b^2 = \frac{(x^2 - 1)^2 + 4x^2}{y^2} = \frac{(x^2 + 1)^2}{y^2} = c^2 . $$
Yani $|a|$, $|b|$, $|c|$ bir dik üçgenin kenarlarıdır. Alanı $\frac{|ab|}{2} = \frac{|x^3 - x|}{y^2} = 1 = 1^2$ olur, yani bir rasyonel sayının karesidir. Bu, @thm:dio-right-triangle ile çelişir. Demek ki her rasyonel noktada $y = 0$ olur ve o zaman $x^3 - x = 0$ olur.
:::

Bu dört noktanın her afin $P$ noktasında teğet düşeydir, dolayısıyla $P + P = O$ olur.

::: theorem thm:cubc-not-rational (Üçüncü eğri rasyonel değildir)
İkisi birden sabit olmayan ve $\psi^2 = \varphi^3 - \varphi$ eşitliğini sağlayan $\varphi, \psi \in \mathbb{Q}(t)$ rasyonel fonksiyonları yoktur.
:::

::: proof
$\varphi$ ve $\psi$ var olsun. $\varphi$ sabitse $\psi^2$ de sabittir, o zaman $\psi$ de sabittir, çünkü $g$, $h$ aralarında asal olmak üzere $g^2 = ch^2$ eşitliği derecenin 0 olmasını gerektirir. Demek ki $\varphi = g/h$ sabit değildir ve $g$, $h$ aralarında asaldır. Her $c \in \mathbb{Q}$ için sıfırdan farklı $g - ch$ polinomunun en çok $\max(\deg g, \deg h)$ kökü vardır. Bu yüzden sonlu sayıda kutbun dışında kalan sonsuz sayıda $t_0 \in \mathbb{Q}$, sonsuz sayıda farklı $x$-koordinatı olan $(\varphi(t_0), \psi(t_0))$ rasyonel noktalarını verir. Bu, @prop:cubc-e3-points ile çelişir.
:::

Hangi cisim alınırsa alınsın, tekil olmayan hiçbir düzlem kübiği rasyonel değildir, ancak genel ispat eğrinin cinsini gerektirir.

::: corollary cor:cubc-function-field (Saf aşkın olmayan bir fonksiyon cismi)
$\mathbb{Q}(x, y)$, $y^2 = x^3 - x$ eğrisinin fonksiyon cismi, yani $\mathbb{Q}[x, y]/(y^2 - x^3 + x)$ halkasının kesirler cismi olsun. Bu cisim $\mathbb{Q}$ üzerinde saf aşkın değildir: $\mathbb{Q}(x, y) = \mathbb{Q}(t)$ olacak şekilde bir $t$ yoktur.
:::

::: proof
$y^2 - (x^3 - x)$ polinomu indirgenemezdir ve bölüm halkasının her elemanı tek bir biçimde $u(x) + v(x)y$ olarak yazılır, bu yüzden $x$, $\mathbb{Q}$ üzerinde aşkındır. $\mathbb{Q}(x, y) = \mathbb{Q}(t)$ olsun. O zaman $t$ aşkındır ve $\psi^2 = \varphi^3 - \varphi$ olacak şekilde $\varphi$, $\psi$ rasyonel fonksiyonları için $x = \varphi(t)$, $y = \psi(t)$ olur. $x \notin \mathbb{Q}$ olduğundan $\varphi$ sabit değildir. Bu, @thm:cubc-not-rational ile çelişir.
:::

Bu, A5'in sorusunu cevaplar: cismin aşkınlık derecesi 1'dir (@def:aclo-basis) ama cisim tek bir elemanla üretilmez. Lüroth teoremi (@thm:aclo-luroth) gereğince cisim $\mathbb{Q}(t)$ içine gömülemez bile. Rasyonel bir noktada düğümü ya da sivri noktası olan indirgenemez bir kübik rasyoneldir ve noktaları tek bir parametreden gelir. Tekil olmayan bir kübik rasyonel değildir ve noktaları kiriş-teğet kuralından gelir: bunlar kitabın geri kalanındaki [[elliptic-curve|eliptik eğriler]]dir.

::: check chk:cubc-rational
1. $y^2 = x^3 + x^2$ düğümünde $(3, 6)$ noktasını hangi $t$ verir ve $t = 3$ hangi noktayı verir?
2. $(-3, 9)$ noktasının $y^2 = x^3 - 36x$ eğrisi üzerinde olduğunu ve $(x^2 - 36)/y$, $12x/y$, $(x^2 + 36)/y$ ifadelerinin, işaret farkıyla, kenarları 3, 4, 5 olan dik üçgenin kenarlarını verdiğini kontrol edin. Bu üçgenin alanı kaçtır?
3. Sabit olmayan bir $\varphi \in \mathbb{Q}(t)$ neden rasyonel $t$ değerlerinde sonsuz sayıda değer alır?
:::
