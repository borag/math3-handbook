---
title: "Rasyonel dönüşümler ve patlatmalar"
source: content/G7-algebraic-varieties/09-blowing-up/07-blw-maps.md
source_hash: "0cf73d5a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Cremona dönüşümü

$\mathbb{A}^2 \dashrightarrow \mathbb{P}^1$, $(x, y) \mapsto [x : y]$ rasyonel dönüşümü orijinde tanımlı değildir. $B$ patlatması üzerinde bir morfizma, $B \to \mathbb{P}^1$ ikinci izdüşümü olur. Bir patlatma aynısını yüzeylerin başka rasyonel dönüşümleri için de yapabilir. @prop:mrat-cremona önermesindeki $\kappa([x : y : z]) = [yz : xz : xy]$ kuadratik Cremona dönüşümünü anımsayın. $p_1 = [1 : 0 : 0]$, $p_2 = [0 : 1 : 0]$, $p_3 = [0 : 0 : 1]$ koordinat noktalarında tanımlı değildir ve her koordinat doğrusunu tek bir noktaya gönderir.

Bir yüzeyin birkaç noktasını birbiri ardına patlatabiliriz. Her patlatma yüzeyi yalnızca kendi noktasının üzerinde değiştirir, dolayısıyla sıra önemli değildir.

::: proposition prop:blw-cremona (Patlatmalarla Cremona dönüşümü) {lean="none: Mathlib has no blow-up of P^2 at points, so the Cremona transformation by blow-ups has no statement there"}
Şöyle olsun:
$$ G = \{ ([x : y : z], [x' : y' : z']) \in \mathbb{P}^2 \times \mathbb{P}^2 : xx' = yy' = zz' \} , $$ {#eq:blw-cremona}
ve iki izdüşümü $\sigma, \tau : G \to \mathbb{P}^2$ olsun.

1. $\sigma$, $\mathbb{P}^2$'nin $p_1, p_2, p_3$'teki patlatmasıdır ve $\tau$ da öyledir.
2. $G$, $\kappa$'nın grafiğinin kapanışıdır. $\kappa \circ \sigma$'nın tanımlı olduğu yerde $\tau = \kappa \circ \sigma$'dır.
3. $E_i = \sigma^{-1}(p_i)$ olsun ve $L_1, L_2, L_3$, $x = 0$, $y = 0$, $z = 0$ doğrularının $\sigma$ altındaki öz dönüşükleri olsun. O zaman $\tau$, $L_i$'yi $p_i$ noktasına gönderir ve $E_1, E_2, E_3$'ü $x' = 0$, $y' = 0$, $z' = 0$ doğrularının üzerine gönderir. $E_i$ ve $L_j$ eğrileri ancak ve ancak $i \ne j$ ise, tek bir noktada, kesişir.
:::

::: proof
*Madde 1.* $z = 1$ düzlemi üzerinde denklemler $xx' = yy'$ ve $z' = xx'$'tür. Demek ki $x'$ ve $y'$'nün ikisi birden $0$ değildir ve $[x' : y' : z']$'yü $x, y$ ve $[x' : y']$ belirler. $[u : v] = [y' : x']$ ile $xx' = yy'$ denklemi $xv = yu$'dur. Bu @eq:blw-plane'dir, dolayısıyla $G$ bu düzlem üzerinde $p_3$'ün patlatmasıdır. Aynı yolla $G$, $x = 1$ ve $y = 1$ düzlemleri üzerinde $p_1$'in ve $p_2$'nin patlatmasıdır. Bu üç düzlem $\mathbb{P}^2$'yi örter. İki çarpanın yerlerini değiştirdiğimizde denklemler değişmez, dolayısıyla aynısı $\tau$ için de doğrudur.

*Madde 2.* Madde 1 gereğince $G$ indirgenemezdir. Boş olmayan $xyz \ne 0$ açık alt kümesi, $[x' : y' : z'] = [1/x : 1/y : 1/z] = [yz : xz : xy]$ olan ikililerden oluşur, dolayısıyla $\kappa$'nın grafiğinin bir parçasıdır.

*Madde 3.* $p_3$'ün üzerinde denklemler $z' = 0$ der ve $E_3 = \{ p_3 \} \times \{ z' = 0 \}$'dır. $x = 0$ doğrusunun $yz \ne 0$ olan bir noktası için $y' = z' = 0$'dır, dolayısıyla $\tau$ onu ve böylece $L_1$'in tamamını $p_1$'e gönderir. Öteki indisler benzerdir. $x = 0$ doğrusu $p_2$ ve $p_3$'ü içerir, ama $p_1$'i içermez ve öz dönüşüğü $E_2$ ve $E_3$ ile, yönünün noktasında kesişir.
:::

Demek ki $\kappa$ üç noktayı patlatır ve sonra üç eğriyi noktalara büzer (@fig:blw-cremona).

::: figure fig:blw-cremona {fig=g7-blw-cremona width=0.95}
Koordinat doğrularının üçgeni, patlatılmış düzlem üzerindeki altıgen ve öteki taraftaki üçgen. Solda noktalar altıgenin $E_i$ kenarları olur. Sağda $L_i$ kenarları noktalar olur. Altıgenin her kenarındaki sayı satırı onun sınıfıdır; bunu @sec:blw-classes kısmında tanımlıyoruz. Her kenarın öz kesişim sayısı $-1$'dir.
:::

## Kuadrik ve düzlem

Pürüzsüz bir kuadriğin noktalarından birinden izdüşümü, düzleme giden birasyonel bir dönüşümdür. Koordinatları $[a : b]$ ve $[c : d]$ olan, @prop:mrat-segre önermesindeki $\mathbb{P}^1 \times \mathbb{P}^1$ modelini kullanırız.

::: proposition prop:blw-quadric (Bir kuadrik ve bir düzlem) {lean="none: Mathlib has no blow-ups of P^2 and of P^1 x P^1 at points, so this statement is not there"}
Şöyle olsun:
$$ B_2 = \{ ([X : Y : Z], [a : b], [c : d]) \in \mathbb{P}^2 \times \mathbb{P}^1 \times \mathbb{P}^1 : Xb = Za , \ Xd = Yc \} . $$ {#eq:blw-quadric}
Birinci çarpana izdüşüm, $\mathbb{P}^2$'nin $p_2 = [0 : 1 : 0]$ ve $p_3 = [0 : 0 : 1]$ noktalarındaki patlatmasıdır. Öteki iki çarpana izdüşüm, $\mathbb{P}^1 \times \mathbb{P}^1$'in $o = ([0 : 1], [0 : 1])$ noktasındaki patlatmasıdır. Onun istisnai eğrisi, $p_2$ ve $p_3$'ten geçen $X = 0$ doğrusunun öz dönüşüğüdür. Kuadriğin $o$'dan geçen $a = 0$ ve $c = 0$ iki doğrusunun öz dönüşükleri, $p_3$ ve $p_2$'nin üzerindeki istisnai eğrilerdir.
:::

İspat @exr:blw-quadric alıştırmasıdır. Kuadrikten düzleme giden dönüşüm $[ac : ad : bc]$'dir, yani Segre kuadriğinin $o$ noktasından izdüşümüdür (@fig:blw-quadric).

::: figure fig:blw-quadric {fig=g7-blw-quadric width=0.95}
Bir kuadriğin $o$ noktasından bir düzleme izdüşümü. Kuadriğin $o$'dan geçen iki doğrusu $p_2$ ve $p_3$ noktalarına büzülür. $o$ noktası patlatılır ve onun yönleri, $p_2$ ve $p_3$'ten geçen doğrunun noktaları olur.
:::

::: check chk:blw-maps
1. $\sigma$, altı $E_i, L_i$ eğrisinden hangilerini bir noktaya büzer ve $\tau$ hangilerini büzer? $G$ üzerinde, iki dönüşümün de bir doğru üzerine gönderdiği bir eğri verin.
2. $\mathbb{P}^2 \dashrightarrow \mathbb{P}^1$, $[x : y : z] \mapsto [x : y]$ dönüşümü $p_3$'te tanımlı değildir. $\mathbb{P}^2$'nin $p_3$'teki patlatması üzerinde tanımladığı morfizmanın liflerini betimleyin.
:::
