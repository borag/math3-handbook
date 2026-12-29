---
title: "Kutbu bir noktada olan fonksiyonlar"
source: content/G14-cohomology-of-schemes/06-riemann-roch-curves/01-rrcv-opening.md
source_hash: "63220370"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir eğri ve fonksiyonları

$k$, karakteristiği $2$'den ve $5$'ten farklı bir cisim olsun. Denklemi $y^2 = x^5 + 1$ olan $U$ afin eğrisi pürüzsüzdür: $2y$ ve $5x^4$'ün ikisinin de $0$ olduğu bir noktada $x = y = 0$'dır ve bu nokta $U$ üzerinde değildir. Büyük $x$ için $u = 1/x$ ve $w = y/x^3$ koordinatlarını kullanırız. Denklem şu hâli alır:
$$ w^2 = u + u^6 . $$ {#eq:rrcv-second-chart}
Bu $V$ afin eğrisi de pürüzsüzdür. Çünkü $2w = 0$ ve $1 + 6u^5 = 0$ ise $u \neq 0$ olduğundan denklem gereğince $u^5 = -1$'dir ve bu, $-5 = 0$'ı verir. $U$ ve $V$'yi $x$'in $0$ olmadığı küme boyunca yapıştırır ve sonuca $C$ deriz. $C$'nin tam olarak bir noktası $U$'da değildir. Bu, $u = w = 0$ olan $P$ noktasıdır.

$x$ fonksiyonu bir $C \to \mathbb{P}^1_k$ morfizması verir. $U$ üzerindeki fonksiyonların $k[x]$ üzerindeki tabanı $1, y$, $V$ üzerindeki fonksiyonların $k[u]$ üzerindeki tabanı $1, w$'dir. Demek ki morfizma sonludur ve $C$ projektiftir (@prop:sfin-ample-finite, @thm:lbd-ample).

*$P$'deki mertebeler.* $1 + u^5$ fonksiyonu $P$'de $0$ değildir ve $u(1 + u^5) = w^2$'dir. Demek ki $w$, $\mathcal{O}_{C, P}$ yerel halkasının maksimal idealini üretir ve $u$'nun $P$'de $2$ mertebeli bir sıfırı vardır. Dolayısıyla $x = u^{-1}$'in $2$ mertebeli, $y = wu^{-3}$'ün ise $6 - 1 = 5$ mertebeli bir kutbu vardır.

$L(nP) = H^0(C, \mathcal{O}_C(nP))$ olsun. Bunlar, $U$ üzerinde düzenli olan ve $P$'deki kutbunun mertebesi en çok $n$ olan fonksiyonlardır. $U$ üzerindeki her fonksiyon, $i \geq 0$ olan $x^i$ ve $x^iy$ fonksiyonlarının tek türlü belirli bir birleşimidir. Bunların kutup mertebeleri $2i$ ve $5 + 2i$'dir ve bu sayıların hepsi farklıdır. Demek ki bir birleşimin kutup mertebesi, içinde geçen en büyük kutup mertebesidir. Artık boyutları okuyabiliriz (@fig:rrcv-gaps).

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| yeni fonksiyon | $1$ | yok | $x$ | yok | $x^2$ | $y$ | $x^3$ |
| $\dim L(nP)$ | 1 | 1 | 2 | 2 | 3 | 4 | 5 |
| $n - 1$ | $-1$ | 0 | 1 | 2 | 3 | 4 | 5 |

$P$'de $1$ mertebeli ya da $3$ mertebeli bir kutbu olan ve başka kutbu olmayan hiçbir fonksiyon yoktur. Bu iki sayı $P$'deki *boşluklardır*. $n = 3$'ten başlayarak boyut $n - 1$'dir, daha küçük $n$ için ise daha büyüktür. Fark nedir?

## Eksik olan

$U$ ve $V$ kümeleri afindir, $U \cap V$ de öyledir. @thm:cech-compare gereğince $H^1(C, \mathcal{O}_C(nP))$ grubu, $U \cap V$ üzerindeki fonksiyonların, $U$ üzerindeki ve $V$ üzerindeki kesitler modülündeki sınıflarından oluşur. $U \cap V$ üzerindeki fonksiyonların tabanı $i \in \mathbb{Z}$ ile $x^i, x^iy$'dir. $U$ üzerindeki kesitler, bunların $i \geq 0$ olanlarının birleşimleridir. $\mathcal{O}_C(nP)$'nin $V$ üzerindeki kesitleri, bunların $P$'deki kutbunun mertebesi en çok $n$ olanlarının birleşimleridir. $n \geq 0$ için her $x^i$ iki kümeden birine aittir. Hiçbirine ait olmayan $x^iy$'ler için $i < 0$ ve $5 + 2i > n$'dir. Demek ki şunların arasındadırlar:
$$ \frac{y}{x} \quad \text{kutup mertebesi: } 3 , \qquad \frac{y}{x^2} \quad \text{kutup mertebesi: } 1 . $$ {#eq:rrcv-missing}
Eksik kutup mertebeleri boşluklardır. $n \geq 0$ için $h^1(\mathcal{O}_C(nP))$ boyutu, $n$'den büyük olan boşlukların sayısıdır; bu, $n = 0, 1, 2, 3, 4, \dots$ için $2, 1, 1, 0, 0, \dots$'dır. Özel olarak $h^1(\mathcal{O}_C) = 2$'dir. Tabloyla karşılaştırın: her sütunda
$$ h^0(\mathcal{O}_C(nP)) - h^1(\mathcal{O}_C(nP)) = n + 1 - 2 . $$ {#eq:rrcv-opening-euler}
İki sayının her biri sıçrar, farkları ise sıçramaz.

*Aynı sayılar formlardan.* $U$ üzerinde $2y\,dy = 5x^4\,dx$'tir. Demek ki $\eta = dx/y$ formunun $U$ üzerinde kutbu ve sıfırı yoktur. $P$'de $x$ fonksiyonu bir tersinir eleman çarpı $w^{-2}$'dir ve $k$'de $2 \neq 0$'dır. Demek ki $dx$'in $P$'de $3$ mertebeli bir kutbu, $\eta$'nın ise $5 - 3 = 2$ mertebeli bir sıfırı vardır. $C$'nin tamamı üzerinde düzenli olan bir form $a\eta$'dır; burada $a$, $U$ üzerinde düzenlidir ve $P$'deki kutbunun mertebesi en çok $2$'dir. Demek ki bu formların tabanı şudur:
$$ \frac{dx}{y} , \qquad \frac{x\,dx}{y} , $$ {#eq:rrcv-opening-forms}
$P$'deki sıfırlarının mertebeleri $2$ ve $0$'dır. $P$'deki sıfırının mertebesi en az $n$ olan düzenli formların boyutu $n = 0, 1, 2, 3$ için $2, 1, 1, 0$'dır. Dualitenin söylediği gibi (@thm:sdua-residues) bu yine $h^1(\mathcal{O}_C(nP))$'dir.

## Tekil bir nokta

Şimdi, ikinci haritası aynı olan ve oradaki denklemi $w^2 = u$ olan $y^2 = x^5$ eğrisini alın. Afin parça üzerindeki fonksiyonlar yine $i \geq 0$ olan $x^i$ ve $x^iy$'lerin birleşimleridir ve sonsuzdaki $P$ noktasında kutup mertebeleri aynıdır. Demek ki bütün tablo aynıdır ve $h^1(\mathcal{O}) = 2$'dir.

Ama bu eğri, kılık değiştirmiş bir doğrudur. $t = y/x^2$ koyun. O zaman $x = t^2$ ve $y = t^5$'tir ve eğri, $\mathbb{P}^1$'in görüntüsüdür. $\mathbb{P}^1$ üzerinde boşluk yoktur, çünkü $t^n$'nin $n$ mertebeli bir kutbu vardır. Orijindeki tekil nokta iki fonksiyona mal olur: $t$ ve $t^3$ doğru üzerinde düzenlidir, ama $k[t^2, t^5]$'te değildirler.

Demek ki şu soruları cevaplamalıyız.

- Herhangi bir eğri üzerindeki bir doğru demeti için $n$'nin yerini hangi sayı alır (Kısım 6.2)?
- $h^0 - h^1$ farkı neden yalnızca bu sayıya bağlıdır ve $h^1$ nedir (Kısım 6.3)?
- Tekil bir nokta neye mal olur ve formlar orada nasıl görünür (Kısım 6.5)?
- $h^1$, $0$ değilken $h^0$ ne kadar büyük olabilir (Kısım 6.7)?

::: check chk:rrcv-opening

1. $y^2 = x^5 + 1$ eğrisi üzerinde $L(8P)$'nin bir tabanını verin.
2. Karakteristik $2$'den ve $7$'den farklı iken $y^2 = x^7 + 1$ olsun. Sonsuzdaki noktada boşluklar nelerdir?
3. $y^2 = x^5 + 1$ için akıl yürütme karakteristik $5$ iken nerede bozulur?
:::
