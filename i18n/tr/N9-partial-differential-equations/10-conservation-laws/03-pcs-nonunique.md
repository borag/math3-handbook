---
title: "Çok fazla çözüm"
source: content/N9-partial-differential-equations/10-conservation-laws/03-pcs-nonunique.md
source_hash: "04ca0091"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Burgers denklemini $x < 0$ için $0$ ve $x > 0$ için $1$ verileriyle alın. $\frac12$ hızlı sıçrama bir integral çözümüdür. Daha iyi bir çözüm vardır. $\xi < 0$ noktalarından çıkan $x = \xi + tg(\xi)$ doğruları düşeydir, $\xi > 0$'dan çıkanların hızı ise $1$'dir. $0 < x < t$ kamasını boş bırakırlar. Onu, $0 < c < 1$ olmak üzere, orijinden çıkan $x = ct$ doğrularıyla doldururuz ve böyle bir doğru üzerine, hızı $c$ olan değeri, yani $u = c = \frac xt$'yi koyarız. Bu, kamada bir çözümdür, çünkü $-\frac{x}{t^2} + \frac xt \cdot \frac1t = 0$'dır.

Bunu her *kesin dışbükey* akı için yaparız. Burada bu, $f \in C^1(\mathbb{R})$ ve $f'$'nün kesin artan olması demektir. O zaman her hız en çok bir değere aittir.

::: proposition prop:pcs-fan (Bir yelpaze) {lean="none: needs the inverse of f' and integration by parts on a fan in the plane, which Mathlib does not have"}
$f$ kesin dışbükey ve $u_- < u_+$ olsun. $\varphi(\xi)$, $\xi \le f'(u_-)$ için $u_-$, $\xi \ge f'(u_+)$ için $u_+$, arada ise $f'(p) = \xi$ olan $p$ sayısı olsun. O zaman $u(x, t) = \varphi\big( \frac xt \big)$, $t > 0$ için süreklidir ve $x < 0$ için $u_-$, $x > 0$ için $u_+$ verileriyle @eq:pcs-law denkleminin bir integral çözümüdür.
:::

::: proof
Artan ve sürekli $f'$ fonksiyonunun $[u_-, u_+]$ üzerindeki tersi sürekli ve artandır, dolayısıyla $\varphi$ sürekli ve azalmayandır.

$m(\xi) = \xi\varphi(\xi) - f(\varphi(\xi))$ olsun. $m$'nin $m' = \varphi$ ile türevlenebilir olduğunu gösteririz. $\xi \ne \eta$ için $p = \varphi(\xi)$ ve $r = \varphi(\eta)$ olsun. $p \ne r$ ise, $p$ ile $r$ arasındaki bir $w$ için $c = f'(w)$ ile $f(r) - f(p) = c(r - p)$'dir ve şu elde edilir:
$$ m(\eta) - m(\xi) = \eta r - \xi p - c(r - p) = (\eta - \xi)p + (\eta - c)(r - p) . $$
$f'(u_-) \le \xi, \eta \le f'(u_+)$ için $c$ sayısı $\xi$ ile $\eta$ arasındadır. Demek ki son terim en çok $|\eta - \xi||r - p|$'dir ve $\eta \to \xi$ iken $\frac{m(\eta) - m(\xi)}{\eta - \xi} \to p$ olur. $\xi \le f'(u_-)$ için fonksiyon, türevi $u_-$ olan $m = \xi u_- - f(u_-)$'dir; $\xi \ge f'(u_+)$ için de durum benzerdir. Tek yanlı türevler iki kenarda uyuşur.

$t > 0$ için $U(x, t) = t \, m\big( \frac xt \big)$ olsun. Bu fonksiyon $C^1$ sınıfındandır ve şunları sağlar:
$$ U_x = \varphi\Big( \frac xt \Big) = u , \qquad U_t = m\Big( \frac xt \Big) - \frac xt \varphi\Big( \frac xt \Big) = -f(u) . $$
Bir $\psi \in C^2$ test fonksiyonu için iki kez kısmi integrasyon yaparız:
$$ \iint \big( u\psi_t + f(u)\psi_x \big) = \iint \big( U_x\psi_t - U_t\psi_x \big) = \iint U(-\psi_{tx} + \psi_{xt}) = 0 . $$
Bir $\psi \in C^1$ test fonksiyonu, türevleri düzgün yakınsayan yumuşatılmış $\psi * \zeta_\varepsilon$ fonksiyonlarının bir limitidir, dolayısıyla denklem onun için de sağlanır. Bir $C$ sabitiyle $|x| \ge Ct$ için $u = g$ olduğundan veriler @eq:pcs-data içindeki gibi alınır. Demek ki @lem:pcs-start uygulanır.
:::

Bu fonksiyona **seyrelme dalgası** (rarefaction wave) ya da yelpaze denir. Böyle bir dalgada bir gaz seyrelir. @fig:pcs-fan içindeki resim onu sıçramayla karşılaştırıyor.

::: figure fig:pcs-fan {fig=n9-pcs-fan width=0.95}
$x < 0$ için $0$ ve $x > 0$ için $1$ verileriyle $u_t + uu_x = 0$'ın iki integral çözümü, $(x, t)$ düzleminde, ince karakteristik doğrularla. (a) Yelpaze: boyalı $0 < x < t$ kamasında $u = \frac xt$. (b) $x = \frac t2$ boyunca sıçrama (kalın). Doğrular sıçramada başlar. (c), (d) İki çözümün $t = 2$ anındaki grafikleri.
:::

Daha pek çoğu vardır. Her $0 < c < 1$ için $0$'dan $c$'ye yelpaze, sonra $c$'den $1$'e, $c$'den büyük olan $\frac{1 + c}{2}$ hızıyla bir sıçrama alınabilir. $g = 0$ verilerinin bile sonsuz sayıda integral çözümü vardır (@exr:pcs-four-pieces). Bunlardan biri, @ex:phj-two-solutions örneğindeki $v = \min(0, |x| - \frac t2)$ fonksiyonunun $v_x$ eğimidir.

## Hangi sıçramalara izin verilir

Karakteristiklere bakın. @ex:pcs-speeds örneğinin $1$'den $0$'a inen sıçramasının yanındaki bir $(x, t)$ noktasından, $t = 0$'a kadar geriye izleyebileceğimiz bir doğru geçer. Demek ki $(x, t)$'deki değer verilerden gelir. Yukarı sıçramanın yanında ise doğru, geriye doğru, bir $t > 0$ zamanında sıçramanın kendisine götürür. Oradaki değer hiçbir yerden gelmez. @fig:pcs-entropy içindeki resimde iki durum da çizilmiştir.

::: figure fig:pcs-entropy {fig=n9-pcs-entropy width=0.95}
Burgers denkleminin, hızı $\frac12$ olan bir sıçramadaki (kalın) karakteristikleri. (a) $u_- = 1$'den aşağıya, $u_+ = 0$'a: karakteristikler iki yandan sıçramanın içine girer. (b) $u_- = 0$'dan yukarıya, $u_+ = 1$'e: iki yanda da sıçramadan çıkarlar.
:::

Bu yüzden karakteristiklerin iki yandan sıçramanın içine girmesini isteriz: soldaki değerler sıçramadan daha hızlı, sağdakiler daha yavaştır:
$$ f'(u_-) \ge s \ge f'(u_+) . $$ {#eq:pcs-lax-condition}
Kesin dışbükey $f$ ve $u_- \ne u_+$ için, birinci ve son terim $u_- > u_+$ der. Tersine, $u_- > u_+$ olsun. O zaman $u_- > w > u_+$ ile $s = f'(w)$'dir, dolayısıyla @eq:pcs-lax-condition sağlanır. Kesin dışbükey $f$ için **entropi koşulu**nu (entropy condition) elde ederiz:
$$ u_- > u_+ \qquad \text{her sıçramada: bir sıçrama aşağı doğru olmalıdır.} $$ {#eq:pcs-down}
$f$ kesin içbükeyse, yani $-f$ kesin dışbükeyse, aynı akıl yürütme $u_- < u_+$ verir. Trafikte bir sıçrama yukarı doğru olmalıdır: bir sürücü ani bir kuyrukla karşılaşabilir, ama bir kuyruk bir anda dağılmaz. Yeşil ışıkta $1$'den $0$'a sıçrama bir yelpazeye dönüşür (@exr:pcs-green-light).

Rankine-Hugoniot koşulunu ve entropi koşulunu sağlayan bir sıçramaya **şok** (shock) denir.

Koşulun adı gaz dinamiğinden gelir. Bir şoktan geçen bir gazın entropisi büyür. Koşul zamana bir yön verir. $u(x, t)$ Burgers denklemini çözerse $u(-x, T - t)$ de çözer, ama $x$ ve $t$'deki bu yansıma aşağı bir sıçramayı yukarı bir sıçramaya dönüştürür. Bir şoktan sonra geçmiş geri kazanılamaz: @ex:pcs-merge, $1$ zamanından itibaren çözümü aynı olan iki farklı veri içerir.

::: check chk:pcs-nonunique
1. $u_- = 0$ ve $u_+ = 1$ ile $f(u) = e^u$ için yelpazeyi yazın.
2. @eq:pcs-lax-condition, doğrusal bir $f(u) = bu$ akısı için hangi sıçramalara izin verir?
3. $0$'dan $c$'ye yelpazenin, $c$'den $1$'e bir sıçramayla birlikte, Burgers denkleminin bir integral çözümü olduğunu kontrol edin.
:::
