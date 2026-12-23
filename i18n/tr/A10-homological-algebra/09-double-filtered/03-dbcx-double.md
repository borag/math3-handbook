---
title: "Bir çift kompleks"
source: content/A10-homological-algebra/09-double-filtered/03-dbcx-double.md
source_hash: "922f6dc4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Toplam kompleksin iki filtrasyonu

$C$ bir çift kompleks olsun ve $\operatorname{Tot}(C)$, direkt toplamlarla $\operatorname{Tot}^{\oplus}(C)$ olsun. Köşegenler sonlu ise bu, @def:chcx-total içindeki toplam komplekstir. Alt komplekslerden oluşan iki filtrasyon vardır:
$$ {}^{I}F^p\operatorname{Tot}(C)^n = \bigoplus_{i \geq p} C^{i,\,n-i} , \qquad {}^{II}F^p\operatorname{Tot}(C)^n = \bigoplus_{j \geq p} C^{n-j,\,j} . $$ {#eq:dbcx-two-filtrations}
Birincisi $p$'den itibaren sütunları, ikincisi $p$'den itibaren satırları tutar (@fig:dbcx-two-filtrations). $D$ yalnızca sağa ve yukarı gittiğinden bunlar alt komplekstir. İkisi de tüketendir.

::: figure fig:dbcx-two-filtrations {fig=a10-dbcx-two-filtrations width=0.95}
Tek bir toplam kompleksin iki filtrasyonu. Solda ${}^{I}F^2$ alt kompleksi $p \geq 2$ sütunlarından, sağda ${}^{II}F^1$, $q \geq 1$ satırlarından oluşur. Gri köşegenler $\operatorname{Tot}(C)$'nin terimleridir.
:::

$q$ satırının $(p, q)$ konumundaki kohomolojisi için $H_I^{p,q}(C)$, $p$ sütununun bu konumdaki kohomolojisi için $H_{II}^{p,q}(C)$ yazın. Kareler değişmeli olduğundan $d_I$ morfizması $H_{II}(C)$ üzerinde, $d_{II}$ ise $H_I(C)$ üzerinde etki eder.

::: theorem thm:dbcx-double (Bir çift kompleksin iki spektral dizisi) {lean="none: Mathlib has no the two spectral sequences of a double complex"}
$C$ bir çift kompleks olsun. @eq:dbcx-two-filtrations filtrasyonları iki spektral dizi verir; bunlar **çift kompleksin spektral dizileri**dir (spectral sequences of a double complex) ve
$$ {}^{I}E_1^{p,q} = H_{II}^{p,q}(C), \qquad {}^{I}E_2^{p,q} = H^p\big(H_{II}^{\bullet,q}(C), d_I\big) , $$ {#eq:dbcx-first}
$$ {}^{II}E_1^{p,q} = H_I^{q,p}(C), \qquad {}^{II}E_2^{p,q} = H^p\big(H_I^{q,\bullet}(C), d_{II}\big) . $$ {#eq:dbcx-second}

1. Her $p + q = n$ köşegeninde yalnızca sonlu sayıda sıfırdan farklı terim varsa ikisi de, sonlu filtrasyonlarla, $H^{p+q}(\operatorname{Tot}(C))$'ye yakınsar.
2. $q < q_0$ için $C^{p,q} = 0$ olan bir $q_0$ varsa birincisi $H^{p+q}(\operatorname{Tot}^{\oplus}(C))$'ye yakınsar.
3. $p < p_0$ için $C^{p,q} = 0$ olan bir $p_0$ varsa ikincisi $H^{p+q}(\operatorname{Tot}^{\oplus}(C))$'ye yakınsar.
:::

::: proof
*İlk sayfalar.* ${}^{I}F$'nin $p + q$ toplam derecesindeki $p$ katmanı $C^{p,q}$'dur. $D$'nin katmanda kalan parçası $(-1)^pd_{II}$'dir. Demek ki ${}^{I}E_1^{p,q} = H_{II}^{p,q}(C)$'dir. $x \in C^{p,q}$, $d_{II}x = 0$ olacak biçimde olsun. O zaman $Dx = d_Ix$, ${}^{I}F^{p+1}$'dedir ve $d_1[x] = [d_Ix]$'tir. Bu, @eq:dbcx-first verir.

*İkinci dizi.* $C'$, $C'^{p,q} = C^{q,p}$ olan ve iki diferansiyeli yer değiştirmiş çift kompleks olsun. @thm:chcx-acyclic-rows teoreminin ispatındaki gibi, $C^{p,q}$ üzerindeki $(-1)^{pq}$ işareti $\operatorname{Tot}(C')$'nden $\operatorname{Tot}(C)$'ye bir izomorfizmadır. Birincinin ${}^{I}F$ filtrasyonunu ikincinin ${}^{II}F$ filtrasyonuna götürür. Demek ki @eq:dbcx-second, $C'$ için @eq:dbcx-first ifadesidir.

*Yakınsama.* 1\. madde için iki filtrasyon da sınırlıdır ve @thm:dbcx-convergence uygulanır. 2\. maddede $p > n - q_0$ için ${}^{I}F^p\operatorname{Tot}(C)^n = 0$'dır, çünkü her $i \geq p$ için $n - i < q_0$'dır. Demek ki filtrasyon alttan sınırlıdır ve @thm:dbcx-bounded-below uygulanır. 3\. madde, $C'$ için 2\. maddedir.
:::

Birinci dizide $p$ sütunları sayar. İkincide $p$ satırları sayar, dolayısıyla onun sayfasının $(p, q)$ konumu, ızgaranın $(q, p)$ konumuna aittir.

Birçok çift kompleks, $C^{-p,-q} = C_{p,q}$ ile zincir komplekslerinden gelir. O zaman $E^r_{p,q} = E_r^{-p,-q}$ yazarız ve ikinci sayfalar, $d^r$'nin çift derecesi $(-r, r - 1)$ olmak üzere, $E^2_{p,q} \Rightarrow H_{p+q}(\operatorname{Tot}(C))$'dir. $p < 0$ için ve $q < 0$ için $C_{p,q} = 0$ ise bütün köşegenler sonludur.

## Merdiven

::: proposition prop:dbcx-staircase (Bir merdivenle diferansiyeller) {lean="none: the statement uses the two spectral sequences of a double complex, which Mathlib does not have"}
$x_0 \in C^{p,q}$, $d_{II}x_0 = 0$ olacak biçimde olsun ve $r \geq 1$ olsun. $x_0$'ın ${}^{I}E_1^{p,q}$'daki sınıfı ancak ve ancak $1 \leq i \leq r - 1$ için aşağıdaki eşitlikleri sağlayan $x_i \in C^{p+i,\,q-i}$ elemanları varsa $r$. sayfaya kadar yaşar:
$$ d_Ix_{i-1} = (-1)^{p+i-1}\,d_{II}x_i \qquad (1 \leq i \leq r - 1) . $$ {#eq:dbcx-staircase}
O zaman $d_r[x_0] = [d_Ix_{r-1}]$'dir. Özel olarak $d_Ix_0 = d_{II}y$ ise $d_2[x_0] = (-1)^p[d_Iy]$'dir.
:::

::: proof
$D(x_0 + x_1 + \cdots)$'nin $p + i$ sütunundaki bileşeni $d_Ix_{i-1} + (-1)^{p+i}d_{II}x_i$'dir. Demek ki @eq:dbcx-staircase, $D(x_0 + \cdots + x_{r-1})$'in $p + r$'den önceki sütunlarda bileşeni olmadığını ve $p + r$ sütunundaki bileşeninin $d_Ix_{r-1}$ olduğunu söyler. O zaman bu eleman $Z_r^{p,q}$'dadır ve onun $D$'si $d_r$'yi temsil eder.

Tersine $x_0$'ın $E_1$'deki sınıfı bir $z \in Z_r^{p,q}$'nun sınıfı olsun. $r = 1$ için @eq:dbcx-page gereğince, $f \in {}^{I}F^{p+1}$ ve $g \in {}^{I}F^p$ olmak üzere $z = x_0 + f + Dg$'dir. Demek ki $D(x_0 + f) = Dz$, ${}^{I}F^{p+r}$'dedir. $f$'nin $p + 1, \dots, p + r - 1$ sütunlarındaki bileşenleri $x_i$'lerdir.

$r = 2$ için $x_1 = (-1)^py$ alın.
:::

@fig:dbcx-staircase, $d_2$'yi gösterir. $y$'nin seçiminin $E_2$'deki sınıfa etkisi yoktur.

::: figure fig:dbcx-staircase {fig=a10-dbcx-staircase width=0.9}
İki adımda $d_2$ diferansiyeli. $x_0$'dan $d_I$ dönüşümü sağa gider. Sonuç, alttaki satırdaki bir $y$ için $d_{II}y$'dir. O zaman $d_Iy$, $(-1)^p$ işareti farkıyla $d_2[x_0]$'ı temsil eder.
:::

::: example ex:dbcx-nine (Açılış kompleksinin bütün sayfaları)
@eq:dbcx-nine kompleksi için birinci dizide ${}^{I}E_1 = {}^{I}E_2$'dir ve $(0, 0)$, $(0, 1)$, $(0, 2)$ ve $(2, 0)$'ın her birinde tek bir sınıf vardır. $d_2$ için $x_0 = x$ ile başlayın. O zaman $d_Ix = u = d_{II}y$ ve $d_2[x] = [d_Iy] = [w]$'dur. $a$ için $d_Ia = v = d_{II}b$ ve $d_Ib = 0$'dır, dolayısıyla $d_2[a] = 0$'dır. ${}^{I}E_3 = {}^{I}E_\infty$ sayfasında $(0, 0)$'da $e$'nin ve $(0, 2)$'de $a$'nın sınıfı vardır.

İkinci dizide ${}^{II}E_1$'de $(0, 0)$'da $e$'nin ve $(1, 1)$'de $b$'nin sınıfı vardır. Diferansiyelleri $0$'dır, dolayısıyla ${}^{II}E_1 = {}^{II}E_\infty$'dur. @ex:dbcx-opening örneğindeki gibi iki limitin de $0$ ve $2$ toplam derecelerindeki boyutu $1$'dir.
:::

## Bilgisayarla iki dizi

Bir cisim üzerinde bütün sayfaların boyutları ranklardan gelir. Sonlu boyutlu, filtrelenmiş bir $C$ kompleksi için $\rho_n(p, q)$, $d$'nin indüklediği $F^pC^n \to C^{n+1}/F^qC^{n+1}$ dönüşümünün rankı olsun. O zaman $\dim Z_r^{p,n-p} = \dim F^pC^n - \rho_n(p, p + r)$'dir.

::: proposition prop:dbcx-ranks (Ranklardan sayfalar) {lean="none: the statement uses the two spectral sequences of a double complex, which Mathlib does not have"}
$z_r^p(n) = \dim Z_r^{p,\,n-p}$ yazın. $r \geq 1$ ve $n = p + q$ için
$$ \dim E_r^{p,q} = z_r^p(n) - z_{r-1}^{p+1}(n) - z_{r-1}^{p-r+1}(n - 1) + z_r^{p-r+1}(n - 1) . $$ {#eq:dbcx-ranks}
:::

::: proof
$W$, $n - 1$ derecesinde $Z_{r-1}^{p-r+1}$ olsun. @eq:dbcx-page içindeki paydanın boyutu $z_{r-1}^{p+1}(n) + \dim dW - \dim(Z_{r-1}^{p+1} \cap dW)$'dir. $dw \in F^{p+1}C$ olan $w \in W$ elemanları $Z_r^{p-r+1}$'inkilerdir ve onların $dw$'leri $Z_{r-1}^{p+1}$'dedir. Demek ki kesişim $dZ_r^{p-r+1}$'dir. $d$ dönüşümünün $W$ üzerindeki ve $Z_r^{p-r+1}$ üzerindeki çekirdeği aynıdır. Demek ki $\dim dW - \dim dZ_r^{p-r+1} = z_{r-1}^{p-r+1}(n - 1) - z_r^{p-r+1}(n - 1)$'dir.
:::

::: algorithm alg:dbcx-two (Bir çift kompleksin iki spektral dizisi)
Girdi: eleman sayısı asal olan bir cisim üzerinde, sonlu sayıda taban elemanı olan bir çift kompleks. Çıktı: her $r \geq 1$ için $\dim {}^{I}E_r^{p,q}$ ve $\dim {}^{II}E_r^{p,q}$.

1. $D$'nin matrislerini @alg:chcx-total ile kurun. $C^{p,q}$'nun her taban elemanına birinci dizi için $p$, ikinci dizi için $q$ katmanını verin.
2. $\rho_n(p, q)$ sayısı, $D$'nin, sütunları $\geq p$ katmanlarına ve satırları $< q$ katmanlarına ait olan bloğunun rankıdır.
3. $r$, katman sayısından büyük olana kadar @eq:dbcx-ranks sayılarını döndürün.
:::

```go file=examples/A10/dbcx/pages.go region=page
func (f Filtered) Page(r, p, n int) int {
    return f.z(r, p, n) - f.z(r-1, p+1, n) - f.z(r-1, p-r+1, n-1) + f.z(r, p-r+1, n-1)
}
```

::: algorithm alg:dbcx-staircase (Bir merdiven)
Girdi: önceki gibi bir çift kompleks ve $d_{II}x_0 = 0$ olan bir $x_0 \in C^{p,q}$. Çıktı: @eq:dbcx-staircase içindeki $x_i$'lerin var olduğu en büyük $r$, bu $x_i$'ler ve $d_Ix_{r-1}$, ya da $x_0$'ın bir koçevrimin bileşeni olduğu cevabı.

1. $r = 1, 2, \dots$ için @eq:dbcx-staircase denklemlerini bütün $x_1, \dots, x_{r-1}$ için birlikte çözün.
2. $r$, $r + 1$ için çözümün bulunmadığı ilk sayı olduğunda $r$ için olan çözümü döndürün.
3. $p + r$ sütunu kompleksin dışındaysa koçevrimi döndürün.
:::

Bütün $x_i$'ler için birlikte çözmek gerekir. Başka bir $x_1$ devam ettiği hâlde yanlış bir $x_1$ merdiveni durdurabilir. En büyük $r$ için $d_r[x_0]$ sınıfı $0$ değildir, çünkü aksi hâlde $x_0$, $r + 1$. sayfaya kadar yaşardı. `examples/A10/dbcx` paketinin testleri iki programı da @eq:dbcx-nine üzerinde ve $\mathbb{F}_3$ üzerinde $100$ rastgele çift kompleks üzerinde çalıştırır. Limitlerin boyutları her toplam derecede aynıdır ve $D$'nin ranklarıyla uyuşur.

::: check chk:dbcx-double
1. İkinci dizinin $(3, 1)$ konumundaki sınıf ızgarada nerededir ve onun $d_2$'si hangi konuma gider?
2. @ex:chcx-square örneğinde $\mathbb{Z}$'nin yerine $\mathbb{Q}$ konursa ${}^{I}E_1$ nedir?
3. Bir çift kompleksin yalnızca $q \in \{0, 1\}$ için sıfırdan farklı terimleri vardır. Birinci dizinin hangi diferansiyelleri sıfırdan farklı olabilir?
:::
