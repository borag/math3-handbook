---
title: Kuvvetler ve mertebeler
source: content/A3-groups/01-symmetries/06-grp-order.md
source_hash: "7ecc420b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kareyi $90$ derece dört kez döndürürseniz başladığı yere döner. İki kez yansıtırsanız yine döner. Geri dönmek için gereken adım sayısı, o hareketin mertebesidir. Bu kısımda herhangi bir grupta kuvvetleri tanımlıyoruz, üs kurallarını ispatlıyoruz ve mertebeleri hesaplıyoruz.

## Kuvvetler

$g$, bir $G$ grubunun elemanı olsun. $g^0 = e$, $n \geq 1$ için $g^n = g\,g^{n-1}$ ve $n \geq 1$ için $g^{-n} = (g^{-1})^n$ olarak tanımlayın. Yani $g^n$, $g$'nin $n$ kopyasının çarpımıdır, $g^{-n}$ ise $g^{-1}$'in $n$ kopyasının çarpımıdır. @prop:grp-general-associativity gereğince parantezlerin önemi yoktur. $+$ ile yazılan bir grupta $g^n$ kuvveti $ng$ [kat]{.idx}ı olur: yani $3g = g + g + g$ ve $(-2)g = -g - g$. $\mathbb{Z}$ içinde $ng$ katı, $n$ ve $g$ tam sayılarının çarpımıdır.

::: proposition prop:grp-exponent-laws (Üs kuralları)
$g$ bir grubun elemanı, $m$ ve $n$ tam sayılar olsun. O zaman
$$ g^m g^n = g^{m+n}, \qquad (g^m)^n = g^{mn}, \qquad (g^n)^{-1} = g^{-n} . $$
$gh = hg$ ise $(gh)^n = g^n h^n$ olur.
:::

::: proof
Önce her $n$ tam sayısı için $g\,g^n = g^{n+1}$ olduğunu gösterelim. $n \geq 0$ için bu tanımın kendisidir. $k \geq 1$ olmak üzere $n = -k$ için $g^{-k} = g^{-1} (g^{-1})^{k-1} = g^{-1} g^{-k+1}$ olur ve soldan $g$ ile çarpmak $g\,g^{-k} = g^{-k+1}$ verir. $g\,g^{n-1} = g^n$ eşitliğini soldan $g^{-1}$ ile çarpmak her $n$ için $g^{-1} g^n = g^{n-1}$ verir.

Şimdi $n$'yi sabitleyin ve $g^m g^n = g^{m+n}$ eşitliğini $m$ üzerinde tümevarımla, $0$'dan yukarı ve $0$'dan aşağı doğru ispatlayın. $m = 0$ için iki taraf da $g^n$'dir. Eşitlik $m$ için doğruysa $g^{m+1} g^n = g\,g^m g^n = g\,g^{m+n} = g^{m+n+1}$ ve $g^{m-1} g^n = g^{-1} g^m g^n = g^{-1} g^{m+n} = g^{m+n-1}$ olur. Burada $g^{m+1} = g\,g^m$ ve $g^{m-1} = g^{-1} g^m$ eşitlikleri, $m$'ye uygulanan ilk adımdır.

$m = -n$ ile birinci kural $g^n g^{-n} = g^0 = e$ verir, bu da üçüncü kuraldır. İkinci kural için $n \geq 0$ durumu, birinci kuraldan $n$ üzerinde tümevarımla çıkar: $(g^m)^{n+1} = g^m (g^m)^n = g^m g^{mn} = g^{m(n+1)}$. $n = -k < 0$ için $(g^m)^{-k} = ((g^m)^{-1})^k = (g^{-m})^k = g^{-mk}$ olur.

$gh = hg$ ise $(gh)(gh) \cdots (gh)$ çarpımının çarpanları birbirinin yanından geçirilebilir ve $n \geq 0$ için çarpım $g^n h^n$ olur. $n < 0$ için bunu $g^{-1}$ ve $h^{-1}$'e uygulayın; bunlar da birbiriyle değişmelidir.
:::

::: lean prop:grp-exponent-laws
:::

::: pitfall pit:grp-power-of-product
Değişmeli olmayan bir grupta $(gh)^2 = ghgh$, $g^2 h^2 = gghh$'ye eşit olmak zorunda değildir. $D_3$ içinde $rs$ bir yansıma olduğundan $(rs)^2 = e$ olur, ama $r^2 s^2 = r^2 \neq e$'dir. @exr:grp-square-of-product, her $g$ ve $h$ için $(gh)^2 = g^2 h^2$ olmasının yalnızca grup değişmeli olduğunda mümkün olduğunu gösterir.
:::

## Bir elemanın mertebesi

::: definition def:grp-order-of-element (Elemanın mertebesi)
$g$ bir grubun elemanı olsun. Bir $n \geq 1$ tam sayısı için $g^n = e$ ise, böyle $n$'lerin en küçüğüne $g$'nin **mertebe**si (order) denir ve bu sayı $\operatorname{ord}(g)$ ile yazılır. Böyle bir $n$ yoksa $g$'nin mertebesi sonsuzdur.
:::

::: lean def:grp-order-of-element
:::

Bazı kitaplar mertebe için $|g|$ ya da $o(g)$ yazar. Mertebesi $1$ olan tek eleman birim elemandır. $D_n$ içinde $r$ dönmesinin mertebesi $n$'dir ve her yansımanın mertebesi $2$'dir. Toplama altında $\mathbb{Z}$ içinde, $n \geq 1$ için $ng \neq 0$ olduğundan sıfırdan farklı her elemanın mertebesi sonsuzdur. $\mathbb{Z}/12$ içinde $8$ elemanının mertebesi $3$'tür, çünkü $8 + 8 = 4$ ve $8 + 8 + 8 = 0$. $\mathbb{C}^\times$ içinde $i$ sayısının mertebesi $4$'tür ve $\zeta = \cos(2\pi/n) + i\sin(2\pi/n)$ sayısının mertebesi $n$'dir.

::: proposition prop:grp-order-divides (Birime eşit olan kuvvetler)
$g$'nin mertebesi $n$ olsun. O zaman ancak ve ancak $n$, $k$'yi bölüyorsa $g^k = e$ olur. Daha genel olarak ancak ve ancak $a \equiv b \pmod{n}$ ise $g^a = g^b$ olur; bu yüzden $e, g, \dots, g^{n-1}$ kuvvetleri birbirinden farklıdır ve $g$'nin her kuvveti bunlardan biridir.
:::

::: proof
$k$'yi $n$'ye bölün (@thm:division-algorithm): $0 \leq t < n$ olmak üzere $k = qn + t$. O zaman @prop:grp-exponent-laws gereğince $g^k = (g^n)^q g^t = g^t$ olur. $n \mid k$ ise $t = 0$ ve $g^k = e$ olur. $g^k = e$ ise $0 \leq t < n$ için $g^t = e$ olur ve $n$, $g^n = e$ olan en küçük pozitif üs olduğundan $t = 0$ buluruz. İkinci iddia için: ancak ve ancak $g^{a-b} = e$ ise, yani $n \mid a - b$ ise $g^a = g^b$ olur.
:::

::: lean prop:grp-order-divides
:::

$g$'nin mertebesi sonsuzsa aynı akıl yürütme, $g^a$ kuvvetlerinin hepsinin farklı olduğunu gösterir: $a \neq b$ için $g^a = g^b$ olsaydı $g^{a-b} = e$ olurdu ve o zaman $g$ ya da $g^{-1}$ sonlu mertebeli olurdu.

::: proposition prop:grp-finite-order (Sonlu grupların elemanları)
Sonlu bir grupta her elemanın mertebesi sonludur ve mertebe en çok $|G|$'dir.
:::

::: proof
$g^0, g^1, \dots, g^{|G|}$ olan $|G| + 1$ kuvvet $G$ içindedir, bu yüzden bunlardan ikisi eşittir: $0 \leq a < b \leq |G|$ için $g^a = g^b$. O zaman $1 \leq b - a \leq |G|$ için $g^{b-a} = e$ olur.
:::

::: lean prop:grp-finite-order
:::

Bölüm 2 çok daha fazlasını ispatlar: bir elemanın mertebesi, grubun mertebesini böler.

## Bir kuvvetin mertebesi

::: proposition prop:grp-order-of-power (Bir kuvvetin mertebesi)
$g$'nin mertebesi $n$ olsun ve $k$ bir tam sayı olsun. O zaman
$$ \operatorname{ord}(g^k) = \frac{n}{\gcd(n, k)} . $$
Özellikle ancak ve ancak $\gcd(n, k) = 1$ ise $g^k$'nin mertebesi $n$'dir.
:::

::: proof
$d = \gcd(n, k)$ olsun ve $n = d n'$ ile $k = d k'$ yazın. O zaman $\gcd(n', k') = 1$ olur. @prop:grp-order-divides gereğince ancak ve ancak $n \mid km$ ise, yani $d n' \mid d k' m$ ise, yani $n' \mid k' m$ ise $(g^k)^m = g^{km} = e$ olur. $n'$ ve $k'$ aralarında asal olduğundan bu, ancak ve ancak $n' \mid m$ ise doğrudur (@lem:div-coprime-divides). Böylece $(g^k)^m = e$ olan en küçük $m \geq 1$ sayısı $n' = n/d$'dir.
:::

::: lean prop:grp-order-of-power
:::

$\mathbb{Z}/12$ içinde $1$ elemanının mertebesi $12$'dir. Bu yüzden $1$'in $k$ katı olan $k$ elemanının mertebesi $12/\gcd(12, k)$'dir:

| $k$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mertebe | 1 | 12 | 6 | 4 | 3 | 12 | 2 | 12 | 3 | 4 | 6 | 12 |

Mertebesi 12 olan elemanlar $1, 5, 7, 11$'dir, yani 12 modülündeki tersinir elemanlar. Görülen her mertebe 12'yi böler. $U(15)$ için @fig:grp-units-table içindeki resim her elemanı mertebesine göre renklendirir: $1$'in mertebesi $1$, $4, 11, 14$ elemanlarının mertebesi $2$, $2, 7, 8, 13$ elemanlarının mertebesi $4$'tür. Örneğin $2^2 = 4$, $2^3 = 8$ ve $2^4 = 16 = 1$.

## Bir permütasyonun mertebesi

Uzunluğu $l$ olan bir devrin mertebesi $l$'dir: devirdeki her sayının geri dönmesi için $l$ adım gerekir. Ayrık iki $c$ ve $d$ devri birbiriyle değişmelidir. $c$'nin oynattığı bir sayıyı $d$ sabit tutar ve $c$ onu, $d$'nin de sabit tuttuğu bir sayıya götürür. Bu yüzden $cd$ ve $dc$ ikisi de onu $c(x)$'e gönderir. $c$ ve $d$ yer değiştirince de aynısı geçerlidir ve ikisinin de oynatmadığı sayıları iki çarpım da sabit tutar.

::: proposition prop:grp-permutation-order (Bir permütasyonun mertebesi)
$\sigma$, uzunlukları $l_1, \dots, l_m$ olan ayrık devirlerin çarpımı olsun. O zaman $\operatorname{ord}(\sigma) = \operatorname{lcm}(l_1, \dots, l_m)$.
:::

::: proof
$\sigma = c_1 c_2 \cdots c_m$ yazın. Devirler birbiriyle değişmelidir, bu yüzden @prop:grp-exponent-laws gereğince $\sigma^k = c_1^k c_2^k \cdots c_m^k$ olur. $c_i^k$ kuvveti yalnızca $c_i$ devrinin sayılarını oynatır, bu yüzden $\sigma^k$ bu sayılarda $c_i^k$ ile aynıdır. Dolayısıyla ancak ve ancak her $i$ için $c_i^k = e$ ise, yani her $l_i$, $k$'yi bölüyorsa $\sigma^k = e$ olur. Böyle $k \geq 1$ sayılarının en küçüğü en küçük ortak kattır (@prop:div-lcm-divides).
:::

::: lean prop:grp-permutation-order
:::

::: algorithm alg:grp-order (Bir permütasyonun mertebesi)
1. $k = 1$ olsun; hiçbir nokta görülmüş olarak işaretli olmasın
2. henüz görülmemiş her $i$ noktası için
3. | $i, \sigma(i), \sigma^2(i), \dots$ dizisini $i$'ye dönene kadar izleyin ve her noktayı görülmüş olarak işaretleyin; $l$ adım sayısı olsun
4. | $k$ yerine $\operatorname{lcm}(k, l) = k l / \gcd(k, l)$ yazın
5. $k$ değerini döndürün
:::

```go file=examples/A3/perm/perm.go region=order
k := 1
for _, c := range p.Cycles() {
    l := len(c)
    k = k / gcd(k, l) * l // lcm(k, l)
}
return k
```

Maliyet, devirleri bulmak için $O(n)$ adım ve her devir için bir gcd hesabıdır. $\sigma$'yı $e$'ye dönene kadar kendisiyle çarpmak, her biri $n$ adım olan $\operatorname{ord}(\sigma)$ çarpım gerektirirdi ve mertebe çok büyük olabilir. $S_{30}$ içinde, uzunlukları $2, 3, 5, 7$ ve $13$ olan ayrık devirlerden oluşan permütasyon 30 noktanın hepsini kullanır ve mertebesi $2 \cdot 3 \cdot 5 \cdot 7 \cdot 13 = 2730$'dur.

::: example ex:grp-order-of-permutation ($S_5$ içinde mertebeler)
@fig:grp-permutation-arrows içindeki $\sigma = (1\ 3\ 5)(2\ 4)$ permütasyonunun mertebesi $\operatorname{lcm}(3, 2) = 6$'dır. Karesi $\sigma^2 = (1\ 5\ 3)$'ün mertebesi $3$, küpü $\sigma^3 = (2\ 4)$'ün mertebesi $2$'dir. @prop:grp-order-of-power da bunu öngörür: $6/\gcd(6, 2) = 3$ ve $6/\gcd(6, 3) = 2$. Ayrık devirlerin uzunluklarının toplamı en çok 5'tir, bu yüzden $S_5$ içinde hiçbir elemanın mertebesi 6'dan büyük değildir.
:::

::: check chk:grp-order
1. $\mathbb{Z}/10$ içinde $3$ ve $4$ elemanlarının mertebelerini bulun.
2. $S_6$ içinde $(1\ 2\ 3\ 4)(5\ 6)$ elemanının mertebesini bulun.
3. $g$'nin mertebesi 10 ise $g^4$'ün mertebesi nedir? $g^5$'in mertebesi nedir?
:::
