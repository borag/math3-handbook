---
title: "Bir çemberin rasyonel noktaları"
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/01-mrat-opening.md
source_hash: "4482f73c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir nokta ötekilerin hepsini verir

$\operatorname{char} k \ne 2$ ve $C$, $x^2 + y^2 = 1$ çemberi olsun. $P = (-1, 0)$ noktası $C$ üzerindedir. $P$'den geçen, eğimi $t$ olan doğru $y = t(x + 1)$'dir. $C$ ile ortak bir noktada şu geçerlidir:
$$ 0 = x^2 + t^2(x + 1)^2 - 1 = (x + 1)\bigl( (1 + t^2)x - (1 - t^2) \bigr) . $$
Birinci çarpan $P$'dir. $t^2 \ne -1$ ise ikinci çarpan bir nokta daha verir:
$$ (x, y) = \left( \frac{1 - t^2}{1 + t^2} , \ \frac{2t}{1 + t^2} \right) , \qquad t = \frac{y}{x + 1} . $$ {#eq:mrat-circle}
İki formül birbirinin tersidir. Birinci nokta için $x + 1 = \frac{2}{1 + t^2}$, dolayısıyla $\frac{y}{x + 1} = t$ olur. Tersine, $C$'nin $P$ dışındaki her noktası, $P$'den geçen kendi doğrusunun ikinci noktasıdır. İki formül de yalnızca bir cismin işlemlerini kullanır. Demek ki rasyonel bir $t$ rasyonel bir nokta verir ve $C$'nin $P$ dışındaki her rasyonel noktası rasyonel bir $t$'den gelir.

::: example ex:mrat-triples (Kenarları tam sayı olan dik üçgenler)
$t = m/n$ için nokta $\left( \frac{n^2 - m^2}{n^2 + m^2}, \frac{2mn}{n^2 + m^2} \right)$'dir. Paydayı kaldırınca $(n^2 - m^2)^2 + (2mn)^2 = (n^2 + m^2)^2$ elde ederiz. $t = \tfrac12$ ve $t = \tfrac23$ değerleri $(3, 4, 5)$ ve $(5, 12, 13)$ üçlülerini verir.
:::

## İki formüllü bir dönüşüm

$t$'nin $P$'nin kendisindeki değeri nedir? $y/(x + 1)$ formülü $0/0$ verir. Çemberin denklemi yardım eder. Bu denklem $y \cdot y = (1 - x)(x + 1)$ der, dolayısıyla $y \ne 0$ olan noktalar için şu geçerlidir:
$$ \frac{y}{x + 1} = \frac{1 - x}{y} . $$ {#eq:mrat-two-formulas}
$P$'de yeni formül $2/0$'dır. Bu, $k$'nin bir elemanı değildir, ama projektif doğrunun bir noktasıdır. Eğimi, homojen koordinatlarla $\mathbb{P}^1$'in bir noktası olarak yazın. O zaman şu olur:
$$ \varphi(x, y) = [x + 1 : y] = [y : 1 - x] . $$ {#eq:mrat-circle-map}
$C$'nin her noktasında iki ifadeden en az biri $[0 : 0]$ değildir ve ikisi de anlamlıysa çakışırlar. Demek ki $\varphi$, $C$'nin tamamında tanımlıdır ve $\varphi(P) = [0 : 1]$ olur. Bu, $P$'deki teğet olan düşey doğrunun eğimidir. Lambanın gölgesi, duvarın sonsuzdaki noktasıdır.

Öbür yönde de bir sorun vardır. $t = i$, $-1$'in bir karekökü ise @eq:mrat-circle formülünün paydası $0$ olur. Homojen koordinatlarda dönüşüm $[s : t] \mapsto [s^2 - t^2 : 2st : s^2 + t^2]$'dir ve $[1 : \pm i]$ noktaları $[2 : \pm 2i : 0] = [1 : \pm i : 0]$ noktalarına gider. Bunlar $C$'nin sonsuzdaki iki noktasıdır. Demek ki çemberin projektif kapanışı ile projektif doğru, hiçbir istisna olmadan, nokta nokta birbirine karşılık gelir.

Örnek, bir dönüşüm tanımının nelere izin vermesi gerektiğini gösterir.

- Bir dönüşüm, onun hiçbir formülü her noktada tanımlı olmasa da her noktada tanımlı olabilir.
- Bir dönüşüm her noktanın yakınında polinomların oranlarıyla verilmelidir ve bu oranlar noktadan noktaya değişebilir.
- Projektif varyetelerle, sonsuz gibi görünen değerler bütün ötekiler gibi noktalar olur.

Sonraki kısım fonksiyonlarla, yani $k$'ye giden dönüşümlerle başlar.

::: check chk:mrat-opening
1. Çemberin hangi noktası $t = \tfrac34$'e aittir ve hangi tam sayı üçlüsü?
2. $\varphi(1, 0)$ ve $\varphi(0, 1)$'i, @eq:mrat-circle-map içindeki iki ifadeyle, anlamlı oldukları yerde hesaplayın.
3. $\mathbb{C}$ üzerinde hangi $t$'ler için $y = t(x + 1)$ doğrusu çemberle yalnızca $P$'de buluşur?
:::
