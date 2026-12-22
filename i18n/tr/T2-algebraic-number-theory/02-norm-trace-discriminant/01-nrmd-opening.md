---
title: "Bütün tam sayılar ne zaman elimizdedir?"
source: content/T2-algebraic-number-theory/02-norm-trace-discriminant/01-nrmd-opening.md
source_hash: "248a9b06"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1, derecesi $n$ olan bir $K$ sayı cisminin $\mathcal{O}_K$ halkasının $\mathbb{Z}$ üzerinde $n$ elemanlı bir tabanı olduğunu ispatlar (@thm:nfld-integral-basis). İspat, bunun nasıl bulunacağını söylemez. Uygulamada $K$'nin, $\mathbb{Q}(\theta)$ içindeki $1, \theta, \theta^2$ gibi, görebildiğimiz $n$ tam sayısıyla başlar ve bunların her şeyi verip vermediğini sorarız. Bu kısım soruyu iki cisim için, tek araç olarak izleri kullanarak elle yanıtlar.

## 2700 durumlu bir arama

$\theta = \sqrt[3]{10}$ ve $K = \mathbb{Q}(\theta)$ olsun. $\theta$'nın minimal polinomu $x^3 - 10$'dur, dolayısıyla $\operatorname{Tr}(1) = 3$ ve $\operatorname{Tr}(\theta) = \operatorname{Tr}(\theta^2) = 0$ olur. $z = r + s\theta + t\theta^2$, $\mathbb{Q}$ içindeki $r, s, t$ ile $K$'nin bir tam sayısı olsun. $z$, $z\theta$ ve $z\theta^2$ çarpımları $K$'nin tam sayılarıdır, dolayısıyla izleri $\mathbb{Z}$'nin içindedir (A7, @lem:intx-trace-integral). $\theta^3 = 10$ ve $\theta^4 = 10\theta$ olduğundan bu izler şunlardır:
$$ \operatorname{Tr}(z) = 3r , \qquad \operatorname{Tr}(z\theta) = 30t , \qquad \operatorname{Tr}(z\theta^2) = 30s . $$ {#eq:nrmd-three-traces}
Demek ki $r$, $\tfrac13$'ün bir katıdır, $s$ ve $t$ ise $\tfrac1{30}$'un katlarıdır. $1$, $\theta$ ve $\theta^2$, $K$'nin tam sayıları olduğundan $r$, $s$ ve $t$'yi tam sayılar kadar değiştirebiliriz. Geriye test edilecek $3 \cdot 30 \cdot 30 = 2700$ tane $z$ sayısı kalır.

2700 sayısı bir determinantın büyüklüğüdür. $1, \theta, \theta^2$'nin çarpımlarının izlerinin matrisi şudur:
$$ \begin{pmatrix} 3 & 0 & 0 \\ 0 & 0 & 30 \\ 0 & 30 & 0 \end{pmatrix} , \qquad \text{determinantı } -2700 = -3 \cdot 30^2 . $$ {#eq:nrmd-opening-matrix}
2700 sayıdan biri $b = (1 + \theta + \theta^2)/3$'tür. Bölüm 1, $b$'nin $x^3 - x^2 - 3x - 3$'ün bir kökü olduğunu gösterir. Demek ki $b$, $K$'nin bir tam sayısıdır ve $\mathbb{Z}[\theta]$'nın içinde değildir.

## 2'nin küpkökünün cismi

$\theta = \sqrt[3]{2}$ için aynı adımlar $3r \in \mathbb{Z}$, $6s \in \mathbb{Z}$ ve $6t \in \mathbb{Z}$ koşullarını verir. İzler matrisinin determinantı $-108$'dir, dolayısıyla test edilecek 108 sayı vardır. Her sayının testi, onun karakteristik polinomunu gerektirir. Bir program bunu hemen yapar ve yalnızca $0$ sayısını bulur. Demek ki burada $\mathcal{O}_K = \mathbb{Z}[\theta]$'dır ve $1, \theta, \theta^2$ bir tam tabandır.

::: example ex:nrmd-two-cubes (Aynı yöntemle iki cisim)
Tablo, iki aramanın ortak yanını ve nerede ayrıldıklarını gösterir.

| $K$ | adaylar | bunların arasında $K$'nin tam sayıları | $\mathcal{O}_K$ |
| --- | --- | --- | --- |
| $\mathbb{Q}(\sqrt[3]{2})$ | $108 = 2^2 \cdot 3^3$ | $0$ | $\mathbb{Z}[\theta]$ |
| $\mathbb{Q}(\sqrt[3]{10})$ | $2700 = 2^2 \cdot 3^3 \cdot 5^2$ | $0$, $b$ ve $2b$, $\mathbb{Z}[\theta]$ farkıyla | $\mathbb{Z} + \mathbb{Z}\theta + \mathbb{Z}b$ |

İkinci cisimde $\mathbb{Z}[\theta]$ farkıyla üç tam sayı vardır ve $2700 = 3^2 \cdot 300$'dür. 300'ün, $1, \theta, b$ tabanının verdiği sayı olduğunu göreceğiz.
:::

## Aramanın söylemedikleri

Üç nokta hâlâ açıktır. Birincisi, arama uzundur: derecesi 6 olan bir cisim için milyonlarca durum olabilir. İkincisi, seçilmiş bir tabanın izlerini kullanır, oysa biz $K$'ye ait bir sayı istiyoruz. Üçüncüsü, bir arama başka tam sayı olmadığını söyler, ama bir neden göstermez.

$2700 = 3^2 \cdot 300$ içindeki $3^2$ karesi üçüne de giden yoldur. @fig:nrmd-opening içinde $1, \theta, \theta^2$ kutusunun hacmi, $1, \theta, b$ kutusunun hacminin üç katıdır. İzlerin determinantı, sabit bir çarpan farkıyla bu hacmin karesidir, dolayısıyla $9$ çarpanıyla değişir. $\mathcal{O}_K$'nin bir parçasını eksik bırakan bir tam sayılar listesinin kutusu fazla büyüktür: hacmi, bir $m > 1$ tam sayısı için, olması gerekenin $m$ katıdır. O zaman $m^2$ onun determinantını böler. $-108$ ve $-2700$ için incelenecek asallar yalnızca $2$, $3$ ve $5$'tir; kare çarpanı olmayan bir determinant için ise incelenecek bir şey yoktur.

::: check chk:nrmd-opening
1. $K = \mathbb{Q}(\sqrt 5)$ olsun. $\mathbb{Z}[\sqrt 5]$ farkıyla kaç $r + s\sqrt 5$ sayısı, $1, \sqrt 5$ tabanıyla yapılan iz testini geçer? Bunların hangileri $K$'nin tam sayılarıdır?
2. $\theta = \sqrt[3]{10}$ için $2b$ ile $1 + \theta + \theta^2 - b$'nin neden aynı sayı olduğunu açıklayın.
3. Derecesi 4 olan bir cismin dört tam sayısından oluşan bir listenin izler determinantı $-283$'tür; bu, işaret farkıyla bir asaldır. Son paragraf neyi düşündürür?
:::
