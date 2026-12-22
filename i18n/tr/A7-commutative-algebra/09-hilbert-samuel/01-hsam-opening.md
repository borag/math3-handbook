---
title: "Bir koni üzerinde tek terimlileri saymak"
source: content/A7-commutative-algebra/09-hilbert-samuel/01-hsam-opening.md
source_hash: "45cd49e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$k$ bir cisim olsun. Derecesi $n$ olan bir form, bütün terimlerinin derecesi $n$ olan bir polinomdur. $k[x, y]$ içinde derecesi $n$ olan formların tabanı $x^n, x^{n - 1}y, \dots, y^n$'dir, dolayısıyla bunlar boyutu $n + 1$ olan bir uzay oluşturur. $r$ değişkende boyut $\binom{n + r - 1}{r - 1}$'dir. A6, @prop:talg-hilbert-series bu sayıları tek bir seride toplar:
$$ \sum_{n \ge 0} \binom{n + r - 1}{r - 1} t^n = \frac{1}{(1 - t)^r} . $$ {#eq:hsam-free-series}
$r$ sayısı iki yerde okunabilir. Serinin $t = 1$'de $r$. mertebeden bir kutbu vardır ve katsayılar, derecesi $r - 1$ olan bir polinom gibi büyür.

## Koni üzerindeki formlar

Şimdi $x, y, z$'deki formları @fig:hsam-opening içindeki $xz = y^2$ konisine kısıtlayın. İki form, farkları $xz - y^2$'nin bir katı olduğunda orada, yani $S = k[x, y, z]/(xz - y^2)$ halkasının elemanları olarak, çakışır. Geriye derecesi $n$ olan kaç bağımsız form kalır?

$y^2 = xz$ bağıntısı $y$'nin her karesini kaldırır. Demek ki derecesi $n$ olan her sınıf, sayıları $n + 1$ ve $n$ olan şu tek terimlilerin bir bileşimidir:
$$ x^a z^b \ (a + b = n), \qquad x^a y z^b \ (a + b = n - 1) , $$ {#eq:hsam-cone-basis}
Bunların bağımsız olduğunu görmek için $x \mapsto u^2$, $y \mapsto uv$, $z \mapsto v^2$ gönderin. Bu, bağıntıya uyar, dolayısıyla bir $S \to k[u, v]$ halka homomorfizması tanımlar. @eq:hsam-cone-basis ile verilen tek terimliler $u^{2a}v^{2b}$ ve $u^{2a + 1}v^{2b + 1}$'e gider; bunlar $u, v$'nin derecesi $2n$ olan $2n + 1$ farklı tek terimlisidir. Demek ki her $n \ge 0$ için koni üzerinde derecesi $n$ olan formların boyutu tam olarak $2n + 1$'dir.

Büyüme, düzlemdeki gibi doğrusaldır; ama her $n \ge 1$ derecesinde koninin düzlemden daha çok formu vardır. Büyümenin derecesi, yüzeyin $2$ boyutunu görür. $2$ katsayısı ise başka bir şey görür: denklemin derecesi $2$'dir ve cebirsel kapalı bir cisim üzerinde uzayın genel bir doğrusu koniyi iki noktada keser.

## Plan

@sec:hsam-graded kısmı dereceli halkaları kurar ve her yerel halkaya bir dereceli halka bağlar. @sec:hsam-hilbert kısmı bu sayıların büyük $n$ için polinom olduğunu ispatlar. @sec:hsam-samuel kısmı sonucu, $A/\mathfrak{m}^n$ bölüm halkalarının uzunlukları aracılığıyla bir $A$ yerel Noether halkasına taşır. @sec:hsam-three ve @sec:hsam-dimension kısımları büyümenin derecesini asal zincirleriyle karşılaştırır. Son iki kısım, kapalı noktayı belirleyen elemanları ve baş katsayıyı inceler.

Bütün halkalar değişmelidir ve $1$ elemanları vardır. Bir modülün uzunluğunu $\ell(M)$ ile, $A$ halkasını belirtmek gerektiğinde ise $\ell_A(M)$ ile gösteriyoruz.

::: check chk:hsam-opening
1. $n = 2$ için @eq:hsam-cone-basis ile verilen tek terimlileri, $k[u, v]$ içindeki görüntüleriyle birlikte listeleyin.
2. Uzayda $z = 0$ düzlemi üzerinde ve $y = z = 0$ doğrusu üzerinde derecesi $n$ olan kaç bağımsız form vardır?
3. Düzlemde iki doğrunun birleşimi olan $xy = 0$'ın halkası $k[x, y]/(xy)$'dir. Derecesi $n$ olan formlarını sayın.
:::
