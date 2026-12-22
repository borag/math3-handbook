---
title: Büyük kromatik sayılı üçgensiz çizgeler
source: content/D3-graph-theory/05-vertex-coloring/03-vcol-mycielski.md
source_hash: "f85bee98"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Klik sınırı $\chi(G) \ge \omega(G)$ birçok çizge için kesindir ve $\chi(G)$ değerinin her zaman $\omega(G)$ değerine yakın olup olmadığını sormak doğaldır. Uzunluğu tek sayı olan $C_5, C_7, \dots$ döngüleri, $\omega = 2$ iken $\chi = 3$ olabileceğini zaten gösterir. Bu kısım, $\chi(G) \le f(\omega(G))$ biçiminde hiçbir sınırın geçerli olmadığını gösterir: üçgeni olmayan ve kromatik sayısı istenen kadar büyük olan çizgeler vardır. Döngülerin uzunlukları, bu tür çizgeler için uygun bir ölçek sağlar.

::: definition def:vcol-girth (Çevre)
Bir döngü içeren $G$ çizgesinin **çevre** (girth) değeri $g(G)$, $G$ içindeki en kısa döngünün uzunluğudur. Bir ormanın çevresi $\infty$ olarak alınır.
:::

::: lean def:vcol-girth
:::

Buna göre bir çizge ancak ve ancak çevresi en az 4 ise üçgensizdir. Petersen çizgesinin çevresi 5'tir, $Q_3$ küpünün ve $K_{3,3}$ çizgesinin çevresi 4'tür, $n \ge 3$ için $K_n$ çizgesinin çevresi 3'tür. `examples/D3/coloring` içindeki `Girth` programı her $s$ köşesinden bir genişlik öncelikli arama yapar. Ağaca ait olmayan bir $vw$ ayrıtı, uzunluğu en çok $\operatorname{dist}(s, v) + \operatorname{dist}(s, w) + 1$ olan bir döngü kapatır. Bu değerlerin bütün $s$ ve $vw$ üzerindeki en küçüğü çevredir.

## Mycielski yapısı

J. Mycielski 1955'te, kromatik sayıyı bir artıran ve çizgeyi üçgensiz tutan bir yapı buldu [@mycielski1955]. D1 bunu @exr:col-mycielski olarak verdi. Şimdi özelliklerini ispatlıyoruz.

::: definition def:vcol-mycielskian (Mycielski çizgesi)
$G$, köşeleri $v_1, \dots, v_n$ olan bir çizge olsun. **Mycielski çizgesi** (Mycielski graph) $M(G)$'nin köşeleri $v_1, \dots, v_n$, yeni köşeler $u_1, \dots, u_n$ ve bir köşe daha olan $w$'dir. Ayrıtları, $G$'nin ayrıtları, $G$'nin her $v_i v_j$ ayrıtı için bir $u_i v_j$ ayrıtı ve bütün $i$ için $u_i w$ ayrıtlarıdır.
:::

::: lean def:vcol-mycielskian
:::

$u_i$ köşesi $v_i$'nin bir kopyasıdır: $v_1, \dots, v_n$ arasında $v_i$ ile aynı komşulara sahiptir. Kopyalar ikişer ikişer komşu değildir ve merkez $w$ hepsine komşudur. Böylece $M(G)$'nin $2n + 1$ köşesi ve $3m + n$ ayrıtı vardır. @fig:vcol-mycielski, $M(C_5)$ çizgesini üç katmanda çizer.

::: figure fig:vcol-mycielski {fig=d3-vcol-mycielski width=0.6}
$M(C_5)$ Mycielski çizgesi. Alt sıra $C_5$ döngüsüdür, orta sıra $u_i$ kopyalarını içerir ve her biri $v_i$'nin iki komşusuna bağlıdır, üstteki $w$ köşesi bütün kopyalara bağlıdır. Renkler @thm:vcol-mycielski ispatının ilk kısmındakilerdir: her $u_i$, $v_i$'nin rengini taşır ve $w$ yeni bir renk taşır.
:::

::: theorem thm:vcol-mycielski (Mycielski teoremi) {lean="none: Mathlib has no Mycielski graph; the proof for the chromatic number is long"}
$G$, en az bir ayrıtı olan bir çizge olsun. O zaman $\chi(M(G)) = \chi(G) + 1$ ve $\omega(M(G)) = \omega(G)$ olur. Özellikle $G$ üçgensizse $M(G)$ de üçgensizdir.
:::

::: proof
$k = \chi(G)$ olsun ve $c$, $G$'nin $1, \dots, k$ renkleriyle uygun bir boyaması olsun. $v_i$ ve $u_i$ köşelerine $c(v_i)$ rengini, $w$ köşesine $k + 1$ rengini verin. Bir $u_i v_j$ ayrıtı bir $v_i v_j$ ayrıtından gelir, bu yüzden $c(v_i) \ne c(v_j)$ olur. Kopyalar birbirine komşu değildir ve $w$'nin kendine ait bir rengi vardır. Demek ki bu, $k + 1$ renkli uygun bir boyamadır ve $\chi(M(G)) \le k + 1$ olur.

$M(G)$'nin $k$ renkli uygun bir $c'$ boyaması olduğunu varsayın. Renkleri, $c'(w) = k$ olacak biçimde yeniden adlandırın. Bütün kopyalar $w$'ye komşu olduğundan hiçbir $u_i$ kopyası $k$ rengini taşımaz. $G$ için bir $c''$ boyaması tanımlayın: $c'(v_i) = k$ ise $c''(v_i) = c'(u_i)$, değilse $c''(v_i) = c'(v_i)$ olsun. O zaman $c''$ yalnızca $1, \dots, k - 1$ renklerini kullanır. $c''$ boyamasının uygun olduğunu gösterelim. $v_i v_j$, $G$'nin bir ayrıtı olsun. $c'$ altında uçlardan hiçbiri $k$ rengini taşımıyorsa $c''$ her iki uçta $c'$ ile aynıdır. $c'$ uygun olduğundan iki uç da $k$ rengini taşıyamaz. $c'(v_i) = k$ ve $c'(v_j) \ne k$ ise $c''(v_i) = c'(u_i)$ ve $c''(v_j) = c'(v_j)$ olur ve $u_i v_j$, $M(G)$'nin bir ayrıtı olduğundan bunlar farklıdır. Böylece $G$'nin $k - 1$ renkli uygun bir boyaması vardır ve bu, $k = \chi(G)$ ile çelişir. O hâlde $\chi(M(G)) = k + 1$ olur.

Kliklere gelince, $M(G)$ çizgesi $G$'yi içerir, bu yüzden $\omega(M(G)) \ge \omega(G)$ olur. $K$, $M(G)$'nin bir kliği olsun. $w \in K$ ise $K$'nin diğer köşeleri ikişer ikişer komşu olmayan kopyalardır, dolayısıyla $\lvert K \rvert \le 2 \le \omega(G)$ olur. $w \notin K$ ise $K$ en çok bir $u_i$ kopyası içerir. Bir tane içeriyorsa $u_i v_i$ bir ayrıt olmadığından $v_i \notin K$ olur ve $K$'nin diğer köşeleri $v_i$'nin komşularıdır. $u_i$ yerine $v_i$ koyun. Sonuç, $G$'nin aynı büyüklükte bir kliğidir. Her durumda $\lvert K \rvert \le \omega(G)$ olur.
:::

::: corollary cor:vcol-triangle-free (Çok renkli üçgensiz çizgeler) {lean="none: rests on Mycielski's theorem"}
Her $k \ge 2$ için kromatik sayısı $k$ olan üçgensiz bir çizge vardır.
:::

::: proof
$\chi = 2$ olan ve üçgeni bulunmayan $K_2$ ile başlayın ve $M$ işlemini tekrar tekrar uygulayın. @thm:vcol-mycielski gereğince $k - 2$ adım, $\chi = k$ olan üçgensiz bir çizge verir.
:::

İlk adım $M(K_2) = C_5$ verir. İkinci adım $M(C_5)$ verir. Bu, @fig:vcol-opening içindeki 11 köşeli ve 20 ayrıtlı **Grötzsch çizgesi** (Grötzsch graph) olur. Bu çizge, $\chi = 4$ olan en küçük üçgensiz çizgedir, ama bu olguyu ispatlamıyoruz. Genel olarak yapı, $\chi = k$ için $3 \cdot 2^{k-2} - 1$ köşe verir. `examples/D3/coloring` içindeki testler @thm:vcol-mycielski teoremini rastgele küçük çizgeler üzerinde ve Grötzsch çizgesi üzerinde kontrol eder.

$M(C_5)$ ile başlayan Mycielski çizgelerinin çevresi 4'tür. $M(C_5)$ içinde $v_1, v_2, v_3, u_2$ köşeleri uzunluğu 4 olan bir döngü oluşturur, çünkü $u_2$ köşesi $v_1$ ve $v_3$ köşelerine komşudur ve sonraki her çizge bir öncekini içerir. Yapı üçgenleri uzak tutar, 4-döngüleri uzak tutmaz. A. A. Zykov altı yıl önce başka bir yapı bulmuştu [@zykov1949].

::: theorem thm:vcol-zykov (Zykov yapısı) {lean="none: the proof for the chromatic number of the construction is long"}
$H_1, \dots, H_k$, $\chi(H_i) = i$ olan ayrık üçgensiz çizgeler olsun. $x_1 \in H_1, \dots, x_k \in H_k$ köşelerinin her seçimi için $x_1, \dots, x_k$ köşelerine komşu yeni bir köşe ekleyin. Sonuç, kromatik sayısı $k + 1$ olan üçgensiz bir çizgedir.
:::

İspat @exr:vcol-zykov alıştırmasındadır. İki yapı da uzunluğu 4 olan kısa döngüler verir. Bütün kısa döngülerden bir kerede kurtulmak için sonraki kısım, bir yapı yerine şansı kullanır.

::: check chk:vcol-mycielski
1. $M(K_2)$ çizgesini çizin ve $C_5$ olduğunu kontrol edin.
2. $M(K_1)$ nedir? @thm:vcol-mycielski teoremi neden $G$'nin bir ayrıtı olduğunu varsayar?
3. $M(M(C_5))$ çizgesinin kaç köşesi ve kaç ayrıtı vardır?
:::
