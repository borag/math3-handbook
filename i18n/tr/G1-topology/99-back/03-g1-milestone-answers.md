---
title: Kitap sonu değerlendirmesinin cevapları
source: content/G1-topology/99-back/03-g1-milestone-answers.md
source_hash: "2a25fb37"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bunlar @sec:g1-milestone-check için cevaplardır. Her cevaptan sonra parantez içinde yeniden okumanız gereken kısımlar belirtilir. Başka bir doğru ispat da doğrudur.

## Uzaylar, dönüşümler ve yapılar

1. Evet. $\mathcal{T}$ kümeleri bir zincir oluşturur, bu yüzden bunların her birleşimi ve her kesişimi yine onlardan biridir. $\emptyset$ ve $X$ de $\mathcal{T}$ içindedir. Kapalı kümeler, tümleyenler olan $X$, $\{ b, c \}$, $\{ c \}$ ve $\emptyset$ kümeleridir. $\{ b \}$ kümesinin kapanışı, $b$'yi içeren en küçük kapalı kümedir, yani $\{ b, c \}$ kümesidir. $\{ a, c \}$ kümesinin içi, onun içinde kalan en büyük açık kümedir, yani $\{ a \}$ kümesidir. (@sec:tsp-axioms ve @sec:tsp-closed.)
2. $[x, x + 1)$ aralıkları $\mathbb{R}$'yi örter. $[a, b)$ ile $[c, d)$ aralıklarının kesişimi boştur ya da $[\max(a, c), \min(b, d))$ aralığıdır, bu yüzden taban ölçütü sağlanır. Her $(a, b)$ açık aralığı, $a < x < b$ olan $[x, b)$ aralıklarının birleşimidir, bu yüzden Sorgenfrey topolojisi daha incedir. $x \mapsto -x$ dönüşümü sürekli değildir: $[0, 1)$ açık kümesinin ters görüntüsü $(-1, 0]$'dır ve hiçbir $[0, \varepsilon)$ aralığı $(-1, 0]$ içinde kalmaz. (@sec:tsp-bases ve @sec:tmap-continuity.)
3. $f$ sürekli ve örtendir. $s \ne t$ iken $f(s) = f(t)$ eşitliği yalnızca $\{ s, t \} = \{ 0, 1 \}$ için sağlanır. $[0, 1]$ uzayı kompakttır ve $S^1$ bir Hausdorff uzayıdır, bu yüzden $f$ bir kapalı dönüşümdür ve dolayısıyla bir bölüm dönüşümüdür. Bölüm uzayının evrensel özelliği gereğince $f$, $[0, 1]/{\sim}$ uzayından $S^1$ üzerine sürekli bir birebir örten dönüşüm verir. Bölüm uzayı kompakt olduğundan bu dönüşüm bir homeomorfizmadır. (@sec:spq-quotients ve @sec:tcpt-hausdorff.)
4. Çarpım topolojisinde evet: bir dizi ancak ve ancak her koordinatı yakınsıyorsa yakınsar ve her $1/n$ koordinatı $0$'a gider. Kutu topolojisinde hayır: $\prod_k (-1/k, 1/k)$ kutusu $0$'ın bir komşuluğudur ve $x_n$ bu kutuda değildir, çünkü $x_n$'nin $n$ numaralı koordinatı $1/n$ olur. (@sec:spq-products ve @sec:tych-statement.)

## Uzayların özellikleri

5. $h \colon [0, 1) \to (0, 1)$ bir homeomorfizma olsun. $h$'nin $(0, 1)$'e kısıtlaması, $(0, 1)$'den $(0, 1) \setminus \{ h(0) \}$ üzerine bir homeomorfizmadır. İlk uzay bağlantılıdır. İkincisi, boş olmayan iki ayrık açık aralığın birleşimidir, bu yüzden bağlantılı değildir. Bu bir çelişkidir. (@sec:tcon-connected ve @sec:tcon-invariants.)
6. $f \colon X \to Y$ böyle bir birebir örten dönüşüm olsun ve $F \subseteq X$ kapalı olsun. O zaman $F$ kompakttır, $f(F)$ kompakttır ve bir Hausdorff uzayının kompakt alt kümesi kapalıdır. Böylece $f$ bir kapalı dönüşümdür ve tersi süreklidir. Olağan topolojili $[0, 1]$ uzayından aşikâr topolojili $[0, 1]$ uzayına giden birim dönüşüm süreklidir ve birebir örtendir, ama bir homeomorfizma değildir. (@sec:tcpt-hausdorff.)
7. Bu, $\mathbb{N} \cup \{ \infty \}$ uzayıdır ve $\infty$'u içeren açık kümeler tümleyeni sonlu olan kümelerdir. $n \mapsto 1/n$, $\infty \mapsto 0$ dönüşümü, $\{ 1/n : n \ge 1 \} \cup \{ 0 \}$ üzerine bir homeomorfizmadır. $\mathbb{Q}$ için, $\infty$'un bir komşuluğu $K$ kompakt olmak üzere $\mathbb{Q}^* \setminus K$ biçimindedir. $0$'ın bu komşulukla kesişmeyen bir $U$ komşuluğu $K$ içinde kalır. $\mathbb{Q}$'nun kompakt bir alt kümesinin içi boştur, bu yüzden böyle bir $U$ yoktur ve $0$ ile $\infty$'un ayrık komşulukları yoktur. (@sec:tcpt-local.)
8. Düzlem ayrılabilirdir, çünkü $\mathbb{Q}^2$ yoğundur. Düzlemin $\{ (x, -x) \}$ karşı köşegeni kapalıdır ve $\mathfrak{c}$ noktalı ayrık alt uzay topolojisine sahiptir. Jones lemması, ayrılabilir bir normal uzayda böyle bir kümenin $\mathfrak{c}$'den az noktası olduğunu söyler. Demek ki düzlem normal değildir ve iki normal uzayın çarpımının normal olması gerekmez. (@sec:sax-normal ve @sec:sax-products.)
9. Normal bir uzayda, ayrık kapalı $A$ ve $B$ kümeleri için $A$ üzerinde $f = 0$ ve $B$ üzerinde $f = 1$ olan sürekli bir $f \colon X \to [0, 1]$ vardır. $f^{-1}([0, 1/3])$ ve $f^{-1}([2/3, 1])$ kümeleri kapalı ve ayrıktır. Bunlar, sırasıyla $A$'yı ve $B$'yi içeren $f^{-1}([0, 1/3))$ ve $f^{-1}((2/3, 1])$ açık kümelerini içerir. (@sec:ury-lemma.)

## Yakınsama ve dönüm noktası

10. Sayılabilir ordinallerin bir $(\alpha_n)$ dizisinin sayılabilir bir $\alpha < \omega_1$ supremumu vardır. O zaman $(\alpha, \omega_1]$, $\omega_1$'in dizinin hiçbir terimini içermeyen bir komşuluğudur. $[0, \omega_1)$ kümesinin sıralaması onu yönlendirilmiş küme yapar ve $x_\alpha = \alpha$ ağı $\omega_1$'e yakınsar: her komşuluk bir $(\beta, \omega_1]$ aralığı içerir ve $x_\alpha$, tüm $\alpha > \beta$ için bu aralıktadır. (@sec:fil-sequences ve @sec:fil-nets.)
11. Bir uzay ancak ve ancak üzerindeki her ultrafiltre yakınsıyorsa kompakttır. Her $X_i$ kompakt olmak üzere $\mathcal{U}$, $\prod_i X_i$ üzerinde bir ultrafiltre olsun. Her $p_i(\mathcal{U})$ görüntüsü $X_i$ üzerinde bir ultrafiltredir, bu yüzden bir $x_i$'ye yakınsar. Bir çarpım üzerindeki bir filtre, ancak ve ancak her $p_i$ görüntüsü $x_i$'ye yakınsıyorsa $x$'e yakınsar. Böylece $\mathcal{U}$, $x = (x_i)$'ye yakınsar ve çarpım kompakttır. İspat, ultrafiltrelerin görüntülerini ve bir çarpımdaki yakınsamayı kullanır. (@sec:fil-ultrafilters, @sec:tych-statement ve @sec:tych-proof.)
12. Soru 11'deki ölçüt, her filtrenin bir ultrafiltre içinde yer aldığını söyleyen ultrafiltre lemmasını kullanır ve bu lemma Zorn lemmasından çıkar. İspat ayrıca her çarpanda bir $x_i$ limiti seçer. Kelley teoremi, Tychonoff teoreminden seçim aksiyomunun çıktığını söyler. Kompakt Hausdorff uzaylarında limitler tektir, bu yüzden ispat limit seçmez ve bu durum, seçim aksiyomundan daha zayıf olan ultrafiltre lemmasına denktir. (@sec:tych-choice.)

## Metrikler ve dönüşüm uzayları

13. Ayrılabilir metriklenebilir bir uzay ikinci sayılabilirdir. Sorgenfrey doğrusu ayrılabilirdir ve ikinci sayılabilir değildir, bu yüzden metriklenebilir değildir. Demek ki Urysohn metriklenebilirlik teoreminde regüler bir uzay için bile “ikinci sayılabilir” varsayımının yerine “birinci sayılabilir ve ayrılabilir” konamaz. (@sec:metz-question, @sec:metz-urysohn ve @sec:sax-countability.)
14. İrrasyonel sayılar, $q \in \mathbb{Q}$ için $\mathbb{R} \setminus \{ q \}$ açık kümelerinin kesişimidir. Bu, tam $\mathbb{R}$ uzayının bir $G_\delta$ kümesidir, bu yüzden irrasyonel sayılar tam metriklenebilirdir. $\mathbb{Q} = \bigcap_n U_n$ ve her $U_n$ açık ise her $U_n$ yoğundur. Bunlar $\mathbb{R} \setminus \{ q \}$ yoğun açık kümeleriyle birlikte, kesişimi boş olan sayılabilir bir yoğun açık küme ailesi oluşturur. Bu, Baire teoremine aykırıdır. (@sec:cplt-gdelta ve @sec:cplt-baire.)
15. $f, g \in C(X, \mathbb{R}^n)$ için $H(x, t) = (1 - t) f(x) + t g(x)$ dönüşümü bir homotopidir, bu yüzden $t \mapsto H_t$, $f$'den $g$'ye bir yoldur. Evet: aile noktasal olarak $1$ ile sınırlıdır ve $|\sin(y + c) - \sin(x + c)| \le |y - x|$ olduğundan eş süreklidir. Ascoli teoremi de kompakt bir kapanış verir. (@sec:fsp-evaluation ve @sec:fsp-ascoli.)
