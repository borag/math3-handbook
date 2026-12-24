---
title: Dört manifold
source: content/G9-differential-topology/06-morse-theory/07-mrse-examples.md
source_hash: "bda5c6b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısa bir formülü olan bir fonksiyon, yüksek boyutlu bir manifoldun homolojisini verebilir. Projektif uzaylar üzerinde kuadratik fonksiyonlarla, $SO(3)$ üzerinde bir izle ve küre demetleri üzerinde bir yükseklikle hesap yapıyoruz.

## Projektif uzaylar

::: example ex:mrse-cpn (Karmaşık projektif uzay)
$\mathbb{C}P^n$ üzerinde $\sum |z_j|^2 = 1$ koşulunu sağlayan $z = (z_0, \dots, z_n)$ temsilcilerini kullanın. Şu fonksiyon
$$ f([z]) = \sum_{j=0}^{n} j \, |z_j|^2 $$ {#eq:mrse-cpn}
temsilciye bağlı değildir. $z_k \neq 0$ olan yerde temsilciyi $z_k > 0$ olacak şekilde seçebiliriz. O zaman $j \neq k$ olan $z_j$'ler, $z_k \neq 0$ açık kümesi üzerinde, değerleri açık birim yuvarda olan $n$ karmaşık koordinattır. $|z_k|^2 = 1 - \sum_{j \neq k} |z_j|^2$ eşitliğinden şunu elde ederiz:
$$ f = k + \sum_{j \neq k} (j - k) \, |z_j|^2 . $$ {#eq:mrse-cpn-chart}
Bu haritada tek kritik nokta orijindir, yani $z_k = 1$ olan $p_k$ noktasıdır. Bu nokta yozlaşmamıştır ve $j < k$ olan $k$ koordinat $2k$ negatif yön verir. Haritalar $\mathbb{C}P^n$'yi örter. Demek ki $f$, indeksleri $0, 2, \dots, 2n$ olan $n + 1$ kritik noktalı bir Morse fonksiyonudur. @cor:mrse-lacunary gereğince
$$ H_{2k}(\mathbb{C}P^n; \mathbb{Z}) \cong \mathbb{Z} \quad \text{şu değerler için: } 0 \leq k \leq n , $$
ve diğer bütün homoloji $0$'dır. Bu, @prop:cell-cpn ile uyuşur, ama burada hiçbir yapıştırma dönüşümüne bakmadık. @fig:mrse-cp2, $n = 2$ durumunu gösteriyor.
:::

::: figure fig:mrse-cp2 {fig=g9-mrse-cp2 width=0.62}
$\mathbb{C}P^2$'nin $(|z_0|^2, |z_1|^2, |z_2|^2)$ altındaki görüntüsü bir üçgendir ve $f = |z_1|^2 + 2|z_2|^2$ bu üçgen üzerinde afin bir fonksiyondur. Noktalı çizgiler onun seviyeleridir. Bir köşedeki indeks, o köşeden aşağı inen kenarların sayısının iki katıdır.
:::

::: example ex:mrse-rpn (Gerçek projektif uzay)
$z_j$ yerine gerçek $x_j$ konduğunda aynı formüller $\mathbb{R}P^n$ üzerinde bir Morse fonksiyonu verir. Şimdi $j < k$ olan koordinatlar $k$ negatif yön verir. Demek ki $0, 1, \dots, n$ indekslerinin her birinden tek bir kritik nokta vardır ve boşluk ilkesi hiçbir şey söylemez. Bütün $c_k$'ler $1$'dir.

$n = 2$ alın. $\mathbb{Z}/2$ üzerinde $\mathbb{R}P^2$'nin Betti sayıları $1, 1, 1$'dir (@prop:coh-rp2), dolayısıyla $f$ mükemmeldir. $\mathbb{Q}$ üzerinde ise @prop:cell-rpn gereğince $1, 0, 0$'dır ve
$$ (1 + t + t^2) - 1 = (1 + t) \, t . $$
Demek ki $2$-hücrenin sınırı $2$ modülünde $0$'dır ama $\mathbb{Q}$ üzerinde $0$ değildir: $1$-hücreden iki kez geçer. $\mathbb{R}P^2$ üzerindeki hiçbir Morse fonksiyonu $\mathbb{Q}$ üzerinde mükemmel değildir, çünkü her birinin en az üç kritik noktası vardır.
:::

Her iki örnekte de $0, 1, \dots, n$ katsayılarının yerine birbirinden farklı herhangi $a_0, \dots, a_n$ gerçek sayılarını koyabiliriz. O zaman $p_k$'nin indeksi, $a_j < a_k$ olan $j$'lerin sayısıdır; karmaşık durumda bu sayının iki katıdır.

## Dönme grubu

::: example ex:mrse-so3 (SO(3) üzerinde bir iz)
$D = \operatorname{diag}(1, 2, 3)$ matrisinin elemanları $d_1, d_2, d_3$ olsun ve $SO(3)$ üzerinde $f(X) = \operatorname{tr}(DX)$ olsun. Ters simetrik bir $A$ matrisi için $X\exp(tA)$ eğrisi $SO(3)$ içinde ilerler ve $X$'teki her teğet vektör böyle bir eğrinin $XA$ hızıdır.

*Kritik noktalar.* $\operatorname{tr}(DXA)$ türevi bütün ters simetrik $A$'lar için ancak ve ancak $S = DX$ simetrik ise $0$'dır. O zaman $S^2 = SS^T = DXX^TD = D^2$. Demek ki $S$, $D^2 = \operatorname{diag}(1, 4, 9)$ ile değişmelidir ve bu nedenle $S$ köşegendir. Dolayısıyla $e_i = \pm 1$ ve $e_1e_2e_3 = 1$ olmak üzere $X = D^{-1}S = \operatorname{diag}(e_1, e_2, e_3)$. Böyle dört matris vardır.

*İndeksler.* Böyle bir $X$'te, $A = (a_{ij})$ olmak üzere $X\exp(tA)$ eğrisi için @eq:mrse-second-derivative gereğince şu geçerlidir:
$$ \operatorname{Hess}_X f(XA, XA) = \operatorname{tr}(DXA^2) = -\sum_{i < j} (d_ie_i + d_je_j) \, a_{ij}^2 . $$ {#eq:mrse-so3}
$i < j$ için $d_ie_i + d_je_j$ toplamının işareti $e_j$'dir, çünkü $d_j > d_i$. Demek ki indeks, $e_j = 1$ olan $i < j$ ikililerinin sayısıdır.

| $(e_1, e_2, e_3)$ | $(1, -1, -1)$ | $(-1, 1, -1)$ | $(-1, -1, 1)$ | $(1, 1, 1)$ |
| --- | --- | --- | --- | --- |
| Değer | $-4$ | $-2$ | $0$ | $6$ |
| İndeks | $0$ | $1$ | $2$ | $3$ |

Demek ki $SO(3)$, $0, 1, 2, 3$ boyutlarının her birinde tek bir hücresi olan bir komplekse homotopi denktir.

*Yine aynı fonksiyon.* @thm:lgp-su2-so3 gereğince $q = q_0 + q_1i + q_2j + q_3k$ birim kuaterniyonları $SO(3)$ üzerine örten olarak gider ve $q$ ile $-q$'nun görüntüsü aynıdır. Dönme matrisinin köşegen elemanları $q_0^2 + q_1^2 - q_2^2 - q_3^2$ ve buna benzeyen iki terimdir. Demek ki
$$ f = 6q_0^2 - 4q_1^2 - 2q_2^2 + 0 \cdot q_3^2 . $$
Bu, $\mathbb{R}P^3 = SO(3)$ üzerinde, dört farklı katsayıyla @ex:mrse-rpn içindeki fonksiyondur. $0$ ile $3$ arasındaki derecelerde homoloji, @prop:cell-rpn gereğince $\mathbb{Z}$, $\mathbb{Z}/2$, $0$, $\mathbb{Z}$'dir.
:::

## 4-küre üzerinde küre demetleri

$\mathbb{H}$ kuaterniyonlar, $S^3 \subset \mathbb{H}$ de birim kuaterniyonlar olsun. $h$ ve $j$ tam sayıları için $\mathbb{H} \times S^3$'ün iki kopyasını alın ve bunları $u \neq 0$ için şöyle yapıştırın:
$$ (u, v) \sim (u', v') = \left( \frac{u}{|u|^2} , \ \frac{u^h v u^j}{|u|^{h+j}} \right) . $$ {#eq:mrse-milnor-bundle}
Birinci koordinatlar $S^4$'ü verir: koordinat değişimi $u \mapsto u/|u|^2$ olan iki $\mathbb{R}^4$ kopyası. Demek ki elde edilen $M_{h,j}$, $S^4$ üzerinde lifi $S^3$ olan bir demettir ve $7$ boyutlu kapalı bir manifolddur. Bölüm 10, $h + j = 1$ durumunu inceler.

::: example ex:mrse-s3-bundles ($h + j = 0$ durumu)
Şimdi $v' = u^hvu^{-h}$'nin gerçek kısmı $v$'ninkiyle aynıdır. Demek ki
$$ f = 2\operatorname{Re}(v) + \frac{1 - |u|^2}{1 + |u|^2} = 2\operatorname{Re}(v') - \frac{1 - |u'|^2}{1 + |u'|^2} $$ {#eq:mrse-bundle-function}
$M_{h,-h}$ üzerinde pürüzsüz bir fonksiyondur. Her kopyada bu fonksiyon, $u$'nun bir fonksiyonu ile $v$'nin bir fonksiyonunun toplamıdır. $S^3$ üzerindeki $\operatorname{Re}(v)$ yüksekliğinin kritik noktaları, indeksi $0$ olan $-1$ ve indeksi $3$ olan $1$'dir. İkinci terimin her kopyada tek kritik noktası orijindir; bu nokta birinci kopyada yozlaşmamış bir maksimum, ikinci kopyada ise bir minimumdur. Demek ki dört kritik nokta vardır.

| Nokta | $u' = 0$, $v' = -1$ | $u = 0$, $v = -1$ | $u' = 0$, $v' = 1$ | $u = 0$, $v = 1$ |
| --- | --- | --- | --- | --- |
| Değer | $-3$ | $-1$ | $1$ | $3$ |
| İndeks | $0$ | $4$ | $3$ | $7$ |

$3$ ve $4$ indeksleri arasındaki fark $1$'dir, bu yüzden $\partial_4 \colon \mathbb{Z} \to \mathbb{Z}$ sınır dönüşümünü bulmamız gerekir. İndeksi $4$ olan noktanın değeri daha küçüktür. Demek ki onun hücresi, ortada yalnızca $0$-hücre varken yapıştırılır ve $\partial_4 = 0$. Demet ikinci bir ispat verir. $v = 1$ ve $v' = 1$ olan noktalar $S^4$'ün bir kopyasını, yani demetin bir kesitini oluşturur. Demek ki $M_{h,-h} \to S^4$ izdüşümünün bir sağ tersi vardır ve $H_4(M_{h,-h}) \to H_4(S^4) = \mathbb{Z}$ örtendir. Dolayısıyla $\partial_4$ birebir değildir, bu yüzden $0$'dır. Buradan $H_k(M_{h,-h}; \mathbb{Z})$ grubunun $k = 0, 3, 4, 7$ için $\mathbb{Z}$, diğer bütün $k$'ler için $0$ olduğu çıkar; bunlar $S^3 \times S^4$'ün gruplarıyla aynıdır. Fonksiyon her cisim üzerinde mükemmeldir.
:::

$h + j \neq 0$ için $v$ ve $v'$'nün gerçek kısımları farklıdır ve @eq:mrse-bundle-function eşitliğinin bir anlamı yoktur. Kısım 10.3'te $h + j = 1$ için yalnızca iki kritik noktası olan başka bir fonksiyon vardır. @thm:mrse-reeb gereğince bu manifoldlar $S^7$'ye homeomorftur ve Kısım 10.4 bunların bazılarının ona difeomorf olmadığını gösterir.

## Sonsuz boyutlu bir manifold

Morse'un kendi konusu bir yüzey üzerindeki yükseklik değildi. Morse, tam bir $M$ Riemann manifoldunun iki noktası $p$ ve $q$ arasındaki yolları, fonksiyon olarak $|\gamma'(t)|^2$'nin integralini alarak inceledi. Bu fonksiyonun kritik noktaları $p$'den $q$'ya giden jeodeziklerdir. Bir jeodeziğin indeksi sonludur. Bu indeks, jeodeziğin iç noktalarından jeodezik boyunca $p$'ye eşlenik olanların, katlılıklarıyla sayılan sayısıdır. $q$, hiçbir jeodezik boyunca $p$'ye eşlenik olmayan bir nokta olsun. O zaman yollar uzayı, indeksi $\lambda$ olan her jeodezik için $\lambda$ boyutlu bir hücresi olan bir CW kompleksinin homotopi tipindedir [@milnor1963, Kesim III]. Bunu ispatsız ifade ediyoruz ve kullanmıyoruz.

Bott teoriyi $SU(2m)$ grubunda $I$'dan $-I$'ya giden yollara uyguladı. En kısa jeodezikler bir Grassmann manifoldu oluşturur ve diğer bütün jeodeziklerin indeksi büyüktür. Sonuç, üniter gruplar için bir periyodiklik teoremidir: $i$'ye kıyasla büyük $n$ için $\pi_i(U(n))$ grubu yalnızca $i$'nin tek ya da çift olmasına bağlıdır. Bu grup çift $i$ için $0$, tek $i$ için $\mathbb{Z}$'dir [@bott1959]. Bunu ispatlamıyoruz.

::: check chk:mrse-examples
1. $\mathbb{C}P^2$ üzerindeki $5|z_0|^2 - |z_1|^2 + 2|z_2|^2$ fonksiyonunun üç kritik noktasının indeksleri nedir?
2. $SO(3)$ üzerinde $\operatorname{tr} X$'in kritik noktalarını bulun. Bu bir Morse fonksiyonu mudur?
3. İndeks tablosundan $\chi(M_{h,-h})$'yi hesaplayın. Bölüm 4'ün hangi teoremi $7$ boyutlu her kapalı manifold için aynı sayıyı verir?
:::
