---
title: Bir grup elemanı 1'den ne kadar uzaktadır?
source: content/G17-geometric-group-theory/01-cayley-graphs/01-wmet-opening.md
source_hash: "a3e495bb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Adımları $\pm 1$ olan tam sayılarda $n$ sayısı $0$'dan $|n|$ adım uzaktadır. $\pm 2$ ve $\pm 3$ adımlarıyla daha hızlı gidebilirsiniz, ama ne kadar daha hızlı?

::: example ex:wmet-two-three (2 ve 3 büyüklüğünde adımlar)
$\ell(n)$, $0$'dan $n$'ye giden $\pm 2$, $\pm 3$ adımlarının en küçük sayısı olsun. O zaman $\ell(0) = 0$, $\ell(1) = 2$, $\ell(-n) = \ell(n)$ ve $n \ge 2$ için $\ell(n) = \lceil n/3 \rceil$ olur. $k$ adımın toplamı en çok $3k$'dir, bu yüzden $k = \lceil n/3 \rceil$ için $\ell(n) \ge k$ olur. Öbür yön için, $n$ sayısı $3k$, $3k - 1$ ya da $3k - 2$'dir. $k$ tane $3$ adımı alın ve bunların sıfır, bir ya da iki tanesini $2$ adımıyla değiştirin. Bu, son durumda $k \ge 2$ olmasını gerektirir ve $n \ge 2$ olduğu için bu doğrudur. $n = 1$ için bir adım yetmez ve $1 = 3 - 2$ olur.
:::

Demek ki bütün $n$ için $0$'dan olan iki uzaklık $\frac13 |n| \le \ell(n) \le 2 |n|$ eşitsizliklerini sağlar. Üreteçler uzaklığı yalnızca sabit bir çarpan farkıyla değiştirir. @prop:wmet-change-generators bunu her grup için ispatlar.

## Büyümenin iki yolu

$n$ adımda kaç grup elemanına ulaşabilirsiniz? $1$ adımıyla $\mathbb{Z}$ için $2n + 1$ eleman vardır, $2$ ve $3$ adımlarıyla ise $n \ge 2$ için $6n + 1$ eleman vardır. İki üreteç için cevap gruba bağlıdır (@fig:wmet-balls).

::: figure fig:wmet-balls {fig=g17-wmet-balls width=0.95}
İki Cayley çizgesinde $1$ merkezli, $3$ yarıçaplı yuvarlar; ayrıtlar $g$'den $gs$'ye gider. (a) Üreteçleri sağa doğru $(1, 0)$ ve yukarı doğru $(0, 1)$ olan $\mathbb{Z}^2$: $25$ eleman. (b) Üreteçleri sağa doğru $a$ ve yukarı doğru $b$ olan $F_2$ serbest grubu: $53$ eleman. Büyük nokta $1$'dir ve bir noktanın tonu onun $1$'e uzaklığını gösterir.
:::

::: example ex:wmet-first-balls (Düzlemin ve serbest grubun yuvarları)
Üreteçleri $(1, 0)$ ve $(0, 1)$ olan $\mathbb{Z}^2$'de $(p, q)$ noktası $0$'dan $|p| + |q|$ adım uzaktadır. $k \ge 1$ için $|p| + |q| = k$ olan $4k$ nokta vardır (@exr:wmet-plane-sphere). Dolayısıyla $0$'dan en çok $n$ adım uzakta $1 + 4(1 + 2 + \dots + n) = 2n^2 + 2n + 1$ nokta vardır.

$F_2$'de $1$'den $k$ adım uzaktaki elemanlar, uzunluğu $k$ olan indirgenmiş kelimelerdir. $k \ge 1$ için bunlardan $4 \cdot 3^{k-1}$ tane vardır, çünkü ilk harf için $4$ seçenek, sonraki her harf için $3$ seçenek vardır. Dolayısıyla $1$'den en çok $n$ adım uzakta $1 + 4(1 + 3 + \dots + 3^{n-1}) = 2 \cdot 3^n - 1$ eleman vardır.
:::

$n = 10$ için bu iki sayı $221$ ve $118\,097$'dir. @prop:wmet-change-generators gereğince $\mathbb{Z}^2$'nin başka hiçbir sonlu üreteç kümesi polinomu üstel bir fonksiyona dönüştürmez. Bölüm 3 yuvarların büyümesini inceler, Bölüm 2 ise çok uzaktan baktığınızda başka hangi olguların geçerli kaldığını sorar.

::: check chk:wmet-opening
1. $0$'dan $10$'a $\pm 2$ ve $\pm 3$ adımlarıyla giden bir en kısa yürüyüş bulun.
2. $F_2$'nin kaç elemanı $1$'den tam olarak $4$ adım uzaktadır?
3. $\pm 1$ ve $\pm 5$ adımlarıyla $0$'dan $13$'e gitmek için kaç adım gerekir?
:::
