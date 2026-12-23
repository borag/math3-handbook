---
title: Temel teorem
source: content/G2-classical-geometry/05-affine-geometry/04-afg-fundamental.md
source_hash: "e8ac314d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir afin birebir örten dönüşüm doğruları doğruların üzerine taşır. $\mathbb{R}$ üzerinde, boyut en az $2$ ise bunun karşıtı da doğrudur.

::: theorem thm:afg-fundamental (Afin geometrinin temel teoremi) {lean="none: the proof is long and is left to a later pass"}
$n \ge 2$ olsun ve $f \colon \mathbb{R}^n \to \mathbb{R}^n$, her doğruyu bir doğrunun üzerine taşıyan birebir örten bir dönüşüm olsun. O zaman $f$ afindir.
:::

Bu, **afin geometrinin temel teoremi** (fundamental theorem of affine geometry) olarak bilinir. İspat beş adımdan oluşur.

## Adım 1: alt uzaylar ve paraleller

$f^{-1}$ de doğruları doğruların üzerine taşır: $P'$, $Q'$ bir $m$ doğrusu üzerindeyse ve $P$, $Q$ bunların ters görüntüleriyse $f(PQ) = m$ olur.

Şimdi $S \subseteq \mathbb{R}^n$, herhangi iki noktasından geçen doğruyu içeren boş olmayan bir küme olsun. O zaman $S$ bir afin alt uzaydır. $P \in S$ seçin ve $W = \{ Q - P : Q \in S \}$ olsun. $w \in W$ ise $P + tw$ noktası $P$ ile $P + w$ noktalarından geçen doğru üzerindedir, dolayısıyla $tw \in W$ olur. $u, w \in W$ ise $P + 2u$ ve $P + 2w$ noktaları $S$ içindedir ve orta noktaları $P + u + w$ da öyledir. Yani $W$ bir alt uzaydır ve $S = P + W$ olur.

$S$ bir afin alt uzay ise $f(S)$ kümesi, $X, Y \in S$ için $f(X)$ ve $f(Y)$ noktalarından geçen doğruyu içerir, çünkü bu doğru $XY$ doğrusunun görüntüsüdür. Yani $f(S)$ bir afin alt uzaydır. $\dim S_i = i$ olan $S_0 \subset S_1 \subset \dots \subset S_k = S$ afin alt uzay zincirini alın. Görüntüler birbirinden farklı afin alt uzaylardan oluşan bir zincir oluşturur ve $f(S_0)$ bir noktadır, dolayısıyla $\dim f(S) \ge k$ olur. Aynısı $f^{-1}$ için de geçerlidir, bu yüzden $\dim f(S) = \dim S$ olur. Özellikle $f$ düzlemleri düzlemlerin üzerine taşır.

@cor:afg-lines-planes gereğince, birbirinden farklı iki doğru ancak ve ancak aynı düzlemde bulunuyor ve kesişmiyorsa paraleldir. $f$ bu iki özelliği de korur, dolayısıyla paralel doğruları paralel doğruların üzerine taşır.

## Adım 2: dönüşüm toplamsaldır

$\tau$, $-f(0)$ vektörüyle öteleme olmak üzere $g = \tau \circ f$ olsun. O zaman $g$ doğruları doğruların üzerine taşır ve $g(0) = 0$ olur, dolayısıyla $g$'nin doğrusal olduğunu göstermek yeter. Önce $g(u + v) = g(u) + g(v)$ olduğunu gösterelim.

$u$ ve $v$ doğrusal bağımsız olsun. O zaman $0$, $u$, $u + v$, $v$ bir paralelkenarın köşeleridir: $u + v$, $u$ noktasından geçip $0v$ doğrusuna paralel olan doğru ile $v$ noktasından geçip $0u$ doğrusuna paralel olan doğrunun kesiştiği noktadır. $g^{-1}$ doğruları doğrulara taşıdığı için $0$, $g(u)$, $g(v)$ noktaları aynı doğru üzerinde değildir. $g$ doğruları ve paralelleri koruduğundan $g(u + v)$, $g(u)$ noktasından geçip $0\,g(v)$ doğrusuna paralel olan doğru ile $g(v)$ noktasından geçip $0\,g(u)$ doğrusuna paralel olan doğrunun kesiştiği noktadır. Bu nokta $g(u) + g(v)$'dir.

Şimdi $u$ ve $v$ doğrusal bağımlı olsun. $u = 0$ ya da $v = 0$ ise gösterilecek bir şey yoktur. Değilse $\mathbb{R} u$ doğrusunun dışında bir $w$ seçin; $n \ge 2$ olduğundan böyle bir $w$ vardır. $u$, $v + w$ ikilisi ve $v$, $w$ ikilisi bağımsızdır, dolayısıyla
$$ g(u + v + w) = g(u) + g(v + w) = g(u) + g(v) + g(w) . $$
$u + v = 0$ olmadıkça $u + v$, $w$ ikilisi de bağımsızdır, yani $g(u + v + w) = g(u + v) + g(w)$ olur. $g(0) = 0$ olduğundan bu, $u + v = 0$ olduğunda da geçerlidir. İkisini karşılaştırınca $g(u + v) = g(u) + g(v)$ bulunur.

## Adım 3: skalerlerin tek bir fonksiyonu

$v \ne 0$ olsun. $g$, $0$'dan geçen $\mathbb{R} v$ doğrusunu $0$ ile $g(v)$ noktalarından geçen doğrunun üzerine taşır, dolayısıyla $\varphi_v(0) = 0$ ve $\varphi_v(1) = 1$ olan bir $\varphi_v \colon \mathbb{R} \to \mathbb{R}$ birebir örten fonksiyonu için $g(tv) = \varphi_v(t) \, g(v)$ olur.

$v$ ve $w$ bağımsız olsun ve $t \ne 0$ alın. $tv$ ile $tw$ noktalarından geçen doğru, $v$ ile $w$ noktalarından geçen doğruya paraleldir ya da $t = 1$ ise ona eşittir. Yani $g(tv) - g(tw) = \varphi_v(t) g(v) - \varphi_w(t) g(w)$, $g(v) - g(w)$ vektörünün bir katıdır. $g(v)$ ve $g(w)$ vektörleri bağımsızdır, dolayısıyla $\varphi_v(t) = \varphi_w(t)$ olur. $v$ ve $w$ bağımlı ise ikisini de bunlardan bağımsız üçüncü bir vektörle karşılaştırın. Böylece bütün $\varphi_v$ fonksiyonları tek bir $\varphi$ fonksiyonudur.

Adım 2'ye göre $\varphi(s + t) g(v) = g(sv + tv) = \bigl(\varphi(s) + \varphi(t)\bigr) g(v)$ olur. $t \ne 0$ için $g(stv) = \varphi(s) g(tv) = \varphi(s) \varphi(t) g(v)$ ve ayrıca $g(stv) = \varphi(st) g(v)$ olur. Yani $\varphi$ şu koşulları sağlayan birebir örten bir fonksiyondur:
$$ \varphi(s + t) = \varphi(s) + \varphi(t) , \qquad \varphi(st) = \varphi(s) \varphi(t) , $$
yani $\mathbb{R}$ cisminin bir [[automorphism]]sıdır.

## Adım 4: gerçek sayıların cisim otomorfizmaları

::: lemma lem:afg-real-automorphism (Gerçek sayıların otomorfizmaları)
$\mathbb{R}$ cisminin tek otomorfizması birim dönüşümdür.
:::

::: proof
$\varphi$ bir otomorfizma olsun. O zaman $\varphi(1) = 1$ olur ve toplamsallık her $k$ tam sayısı için $\varphi(k) = k$, her rasyonel sayı için $\varphi(p/q) = p/q$ verir. $s \ge 0$ ise bir $r$ gerçek sayısı için $s = r^2$ olur ve $\varphi(s) = \varphi(r)^2 \ge 0$ bulunur. Yani $s \le t$ ise $\varphi(s) \le \varphi(t)$ olur. Bir $x$ gerçek sayısı ve $a < x < b$ olan rasyonel sayılar için bu, $a \le \varphi(x) \le b$ verir. $a$ ve $b$ istenildiği kadar $x$'e yakın olabildiğinden $\varphi(x) = x$ olur.
:::

::: lean lem:afg-real-automorphism
:::

## Adım 5: ispatın sonu

Adım 3 ve 4'e göre her $t$ ve $v$ için $g(tv) = t g(v)$ olur ve Adım 2'ye göre $g$ toplamsaldır. Yani $g$ doğrusaldır ve $f$ afindir. Böylece @thm:afg-fundamental ispatlanmış olur.

## Teoremin geçersiz olduğu durumlar

$n = 1$ için her birebir örten dönüşüm tek doğruyu kendisinin üzerine taşır ve $x \mapsto x^3$ afin değildir. $\mathbb{C}$ üzerinde $(z_1, z_2) \mapsto (\bar z_1, \bar z_2)$ dönüşümü doğruları doğruların üzerine taşır, çünkü $\overline{P + t v} = \bar P + \bar t \bar v$ olur, ama $\mathbb{C}$-doğrusal değildir. Burada Adım 4 bozulur: karmaşık eşlenik alma, $\mathbb{C}$ cisminin birim dönüşümden farklı bir cisim otomorfizmasıdır.

$F$ en az üç elemanlı bir cisim ve $n \ge 2$ olsun. Aynı plan, doğruları doğruların üzerine taşıyan $F^n$ üzerindeki birebir örten bir dönüşümün $x \mapsto M \varphi(x) + t$ biçiminde olduğunu ispatlar [@berger1987, Bölüm 2]. Burada $\varphi$, $F$ cisminin her koordinata uygulanan bir otomorfizmasıdır. Böyle bir dönüşüme [yarı afin]{.idx} denir. $\mathbb{F}_2$ cismi için teorem geçersizdir: her doğrunun iki noktası vardır, dolayısıyla her birebir örten dönüşüm doğruları doğruların üzerine taşır. $\mathbb{F}_2^2$ üzerindeki $24$ birebir örten dönüşümün hepsi afindir, ama $\mathbb{F}_2^3$ üzerindeki $8! = 40320$ birebir örten dönüşümün yalnızca $8 \cdot 168 = 1344$ tanesi afindir. İspatın nerede bozulduğu @exr:afg-f2-bijections alıştırmasında bulunur.

::: check chk:afg-fundamental
1. $\mathbb{R}^2$ üzerindeki $(x, y) \mapsto (x^3, y)$ dönüşümü doğruları doğruların üzerine taşır mı?
2. Adım 1'de $f(S_0) \subset f(S_1) \subset \dots$ neden $\dim f(S) \ge k$ verir?
3. $0$'dan geçen her doğruyu $0$'dan geçen bir doğrunun üzerine taşıyan ama afin olmayan, $\mathbb{R}^2$ üzerinde bir birebir örten dönüşüm söyleyin.
:::
