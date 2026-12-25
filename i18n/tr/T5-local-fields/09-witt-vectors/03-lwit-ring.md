---
title: "W(A) halkası"
source: content/T5-local-fields/09-witt-vectors/03-lwit-ring.md
source_hash: "da9b6f7c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $A$ herhangi bir halkadır. $A$'daki $p$ üzerine hiçbir koşul yoktur.

::: definition def:lwit-witt-vector (Witt vektörleri)
$A$ üzerinde bir **Witt vektörü** (Witt vector), $A$'nın elemanlarından, yani *bileşenlerinden* oluşan bir $x = (x_0, x_1, x_2, \ldots)$ dizisidir. $A$ üzerindeki bütün Witt vektörlerinin kümesi $W(A)$'dır. $x, y \in W(A)$ için şunları tanımlıyoruz:
$$ x + y = (S_n(x, y))_{n \geq 0} , \qquad xy = (P_n(x, y))_{n \geq 0} , \qquad -x = (I_n(x))_{n \geq 0} , $$ {#eq:lwit-operations}
burada $S_n(x, y)$, $S_n$'nin $X_i = x_i$ ve $Y_i = y_i$ için değeridir ve $P_n$ ile $I_n$ için de durum aynıdır. $0 = (0, 0, 0, \ldots)$ ve $1 = (1, 0, 0, \ldots)$ koyuyoruz.

$w_n(x) = w_n(x_0, \dots, x_n) \in A$ elemanına $x$'in $n$-inci **hayalet bileşen**i (ghost component) denir. $w(x) = (w_0(x), w_1(x), \ldots)$ olan $w: W(A) \to A^{\mathbb{N}}$ dönüşümü *hayalet dönüşümdür*.
:::

::: lean def:lwit-witt-vector
:::

Polinomlar, bütün $x, y \in W(A)$ ve bütün $n$'ler için şunlar geçerli olsun diye yapıldı:
$$ w_n(x + y) = w_n(x) + w_n(y) , \qquad w_n(xy) = w_n(x)w_n(y) , \qquad w_n(-x) = -w_n(x) $$ {#eq:lwit-ghost-rules}
Ayrıca $w_n(0) = 0$ ve $w_n(1) = 1$'dir. $A^{\mathbb{N}}$'de her konumda ayrı ayrı toplar ve çarparız. Demek ki toplam iki yolla oluşturulabilir ve @fig:lwit-ghost ikisini de $A = \mathbb{Z}$ için gösterir.

::: figure fig:lwit-ghost {fig=t5-lwit-ghost width=0.95}
$p = 2$ için $W(\mathbb{Z})$'de toplamanın iki yolu. Solda: $x = (1, 1, 0)$'ın, $y = (1, 0, 1)$'in ve $x + y = (2, 0, -2)$'nin ilk üç bileşeni. Sağda: $(1, 3, 3)$, $(1, 1, 5)$ ve $(2, 4, 8)$ hayalet bileşenleri. Oklar hayalet dönüşümdür. Sağda toplam her konumda ayrı ayrı, solda $S_0, S_1, S_2$ ile oluşturulur.
:::

Bir $h: A \to B$ halka homomorfizması bir $W(h): W(A) \to W(B)$, $(x_0, x_1, \ldots) \mapsto (h(x_0), h(x_1), \ldots)$ dönüşümü verir. Bu dönüşüm toplamı, çarpımı ve toplamaya göre tersi korur, çünkü $S_n$, $P_n$, $I_n$ polinomlarının katsayıları tam sayıdır. @thm:lwit-integral teoreminin gerektiği yer burasıdır.

::: theorem thm:lwit-ring (Witt vektörleri bir halka oluşturur)
1. Her $A$ halkası için $W(A)$ kümesi, @eq:lwit-operations işlemleriyle, sıfırı $0$ ve birimi $1$ olan değişmeli bir halkadır. $w_n: W(A) \to A$ dönüşümleri halka homomorfizmalarıdır.
2. Her $h: A \to B$ halka homomorfizması için $W(h)$ dönüşümü bir halka homomorfizmasıdır. $W(\operatorname{id}) = \operatorname{id}$ ve $W(h \circ g) = W(h) \circ W(g)$'dir.
3. $p$, $A$'da bir sıfır bölen değilse $w: W(A) \to A^{\mathbb{N}}$ hayalet dönüşümü birebirdir.
:::

::: proof
Plan, halka yasalarını önce hayalet dönüşümün birebir olduğu yerde ispatlamak ve sonra onları $W(h)$ ile her halkaya taşımaktır.

*Madde 3.* $w(x) = w(y)$ olsun ve $i < n$ için $x_i = y_i$ olduğunu varsayın. O zaman $w_n(x) = w_n(y)$, $p^nx_n = p^ny_n$ verir, dolayısıyla $x_n = y_n$'dir. Tümevarımla $x = y$ olur.

*$p$, $A$'da bir sıfır bölen değilse madde 1.* @eq:lwit-ghost-rules gereğince birebir olan $w$ dönüşümü üç işlemi, $0$'ı ve $1$'i korur. Halka yasaları $A^{\mathbb{N}}$'de geçerlidir. Örneğin $w((x + y)z) = w(xz + yz)$'dir ve buradan $(x + y)z = xz + yz$ çıkar. Öteki yasalar aynı biçimde çıkar.

*Genel durumda madde 1.* Her halka yasası en çok üç $x, y, z \in W(A)$ elemanı içerir. $R = \mathbb{Z}[X_i, Y_i, Z_i : i \geq 0]$ ve $h: R \to A$, $h(X_i) = x_i$, $h(Y_i) = y_i$, $h(Z_i) = z_i$ olan homomorfizma olsun. O zaman $W(h)$, $W(R)$'nin $(X_i)$, $(Y_i)$, $(Z_i)$ vektörlerini $x, y, z$'ye götürür. Yasa $W(R)$'de geçerlidir, çünkü $p$, $R$'de bir sıfır bölen değildir. $W(h)$ dönüşümü işlemleri korur, dolayısıyla yasa $x, y, z$ için geçerlidir. @eq:lwit-ghost-rules gereğince $w_n$ dönüşümleri homomorfizmadır.

*Madde 2.* $W(h)$'nin işlemleri koruduğunu teoremden önce gördük. Bileşkeler için iki kural $W(h)$'nin tanımından çıkar.
:::

::: lean thm:lwit-ring
:::

2\. madde $W$'nin bir *funktör* olduğunu söyler: halkalar için, her homomorfizma için de bir değeri olan ve bileşkeleri koruyan bir kural. Bu, biçimsel bir açıklamadan fazlasıdır. İspatın aracıdır ve onu sıradaki üç kısmın her birinde yeniden kullanıyoruz. Bileşenleri evrensel polinomlarla verilen Witt vektörleri arasındaki bir özdeşlik, $\mathbb{Z}$ üzerindeki polinom halkaları için geçerliyse bütün halkalar için geçerlidir. Orada hayalet bileşenlerle hesap yapabiliriz.

::: remark rem:lwit-one-structure (Seçim yoktur)
Her $W(A)$ kümesinin, bütün $w_n$'ler ve bütün $W(h)$'ler homomorfizma olacak biçimde ikinci bir halka yapısı olduğunu varsayın. İspattaki $R$ için $w$ birebirdir, dolayısıyla iki yapı $W(R)$ üzerinde aynıdır. $W(h)$ ile, her $W(A)$ üzerinde aynıdırlar. Demek ki @eq:lwit-operations işlemlerini hayalet bileşenler zorunlu kılar.
:::

::: pitfall pit:lwit-ghost (Hayaletler p karakteristiğinde az şey görür)
$pA = 0$ ise $w_n(x) = x_0^{p^n}$'dir. Bütün hayalet bileşenler yalnızca $x_0$'a bağlıdır ve hayalet dönüşüm birebir olmaktan çok uzaktır. Demek ki $W(\mathbb{F}_p)$'deki bir eşitlik hayalet bileşenleriyle kontrol edilemez. Onu önce, yukarıdaki ispatta olduğu gibi, $p$'nin bir sıfır bölen olmadığı bir halkaya yükseltmeliyiz.
:::

## Sonlu uzunlukta vektörler

$x + y$ ve $xy$'nin indisi $n$'den küçük olan bileşenleri, yalnızca $x$ ve $y$'nin indisi $n$'den küçük olan bileşenlerine bağlıdır. Demek ki bütün vektörleri aynı konumda kesebiliriz.

::: definition def:lwit-truncated (Kesilmiş Witt vektörleri)
$A$ üzerinde, uzunluğu $n \geq 1$ olan bir **kesilmiş Witt vektörü** (truncated Witt vector), $A^n$'nin bir $(x_0, \dots, x_{n - 1})$ elemanıdır. Bunlar, $i < n$ için $S_i, P_i, I_i$ ile verilen işlemlerle $W_n(A)$ halkasını oluşturur.
:::

::: lean def:lwit-truncated
:::

$x_n, x_{n + 1}, \ldots$ bileşenlerini unutan $W(A) \to W_n(A)$ dönüşümü örten bir halka homomorfizmasıdır ve bu, $W_n(A)$'daki halka yasalarını da ispatlar. $W_1(A) = A$'dır. Bir Witt vektörü, birbirine uyan kesilmiş vektörlerin bir dizisiyle aynı şeydir, dolayısıyla $W(A)$, $W_n(A)$ halkalarının [[inverse-limit|ters limitidir]].

::: example ex:lwit-w2-f4 (16 elemanlı bir halka)
$p = 2$ ve $\omega^2 = \omega + 1$ ile $\mathbb{F}_4 = \{0, 1, \omega, \omega^2\}$ olsun. $W_2(\mathbb{F}_4)$ halkasının elemanları $(a, b)$'lerdir ve işlemleri şunlardır:
$$ (a, b) + (a', b') = (a + a', \, b + b' + aa') , \qquad (a, b)(a', b') = (aa', \, a^2b' + a'^2b) . $$ {#eq:lwit-w2}
Birinci kural @ex:lwit-s-one örneğindeki $S_1$'dir. İkincisi için $w_1(x)w_1(y) = (X_0^2 + 2X_1)(Y_0^2 + 2Y_1)$, $X_0^2Y_0^2 + 2P_1$'dir, dolayısıyla $2$ modülünde $P_1 \equiv X_0^2Y_1 + X_1Y_0^2$'dir.

$2(a, b) = (a, b) + (a, b) = (0, a^2)$ ve $4(a, b) = (0, 0)$'dır. Demek ki $W_2(\mathbb{F}_4)$, $\mathbb{Z}/16$ değildir. Hangi halkadır? $\theta = (\omega, 0)$ olsun. O zaman şu geçerlidir:
$$ \theta^2 + \theta = (\omega^2, 0) + (\omega, 0) = (1, \omega^3) = (1, 1) , \qquad \theta^2 + \theta + 1 = (1, 1) + (1, 0) = (0, 0) . $$
Demek ki $x \mapsto \theta$ olan bir $(\mathbb{Z}/4)[x]/(x^2 + x + 1) \to W_2(\mathbb{F}_4)$ homomorfizması vardır. $r, s \in \mathbb{Z}/4$ ile $r + s\theta = 0$ olsun. Birinci bileşen $\mathbb{F}_4$'te $r + s\omega = 0$ verir, dolayısıyla $r = 2r'$ ve $s = 2s'$'dür. O zaman $2(r' + s'\theta) = (0, (r' + s'\omega)^2)$, $0$'dır, dolayısıyla $r'$ ve $s'$ çift sayıdır ve $r = s = 0$'dır. Dönüşüm birebirdir ve iki halkanın da $16$ elemanı vardır. Buradan $W_2(\mathbb{F}_4) \cong (\mathbb{Z}/4)[x]/(x^2 + x + 1)$ çıkar.
:::

::: check chk:lwit-ring
1. $p = 2$ için $(1, 1) + (1, 1)$ ve $(1, 1) \cdot (1, 1)$'i $W_2(\mathbb{F}_4)$'te ve $W_2(\mathbb{Z})$'de hesaplayın.
2. $1 = (1, 0, 0, \ldots)$ için neden $w_n(1) = 1$'dir? $\mathbb{Z}$ üzerindeki hangi vektörün hayalet bileşenleri $(0, p, p, p, \ldots)$'dir?
3. $A = 0$ sıfır halkası olsun. $W(A)$ nedir?
:::
