---
title: "Grassmann varyetesi"
source: content/G7-algebraic-varieties/10-grassmannians/02-grsm-variety.md
source_hash: "6e868917"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir alt uzaydan bir noktaya

$0 < r < n$ ve $e_0, \dots, e_{n - 1}$, $k^n$'nin standart tabanı olsun. Numaralamaya $0$'dan başlıyoruz; böylece $\mathbb{P}^{n - 1}$'in $[x_0 : \dots : x_{n - 1}]$ noktaları $k^n$'nin bir boyutlu alt uzaylarıdır. A2'deki gibi $\mathrm{Gr}(r, n)$, $k^n$'nin $r$ boyutlu alt uzaylarının kümesidir. Böyle bir alt uzay, $\mathbb{P}^{n - 1}$'in $r - 1$ boyutlu bir doğrusal alt uzayıyla aynı şeydir. Demek ki $\mathrm{Gr}(1, n) = \mathbb{P}^{n - 1}$'dir ve $\mathrm{Gr}(2, 4)$, $\mathbb{P}^3$'ün doğrularının kümesidir. $r = 0$ ve $r = n$ için kümenin yalnız bir elemanı vardır ve bu durumları dışarıda bırakırız.

Bir $W$ alt uzayını, satırları $W$'nin bir tabanı olan $r \times n$ bir $M$ matrisiyle betimleriz. Başka bir taban, $g \in \mathrm{GL}_r(k)$ olmak üzere, $gM$ matrisini verir. $r$ tane sütun numarasından oluşan bir $I$ kümesi için $p_I(M)$, $M$'nin, $I$ içindeki sütunları artan sırada alınarak elde edilen minörü olsun. O zaman $p_I(gM) = \det(g) \, p_I(M)$ olur. Bunlar $W$'nin [[plucker-coordinates|Plücker koordinatlarıdır]] (@def:wedge-decomposable; orada taban vektörleri sütunlardır). İki $u$ ve $v$ satırı için $p_{ij} = u_iv_j - u_jv_i$ yazarız. Bunun bütün $i$ ve $j$'ler için bir anlamı vardır ve $p_{ji} = -p_{ij}$ olur.

::: example ex:grsm-line (Bir doğrunun koordinatları)
$L$, $\mathbb{P}^3$ içinde $[1 : 0 : 2 : 3]$ ve $[0 : 1 : 4 : 5]$ noktalarından geçen doğru olsun. Matris şudur:
$$ M = \begin{pmatrix} 1 & 0 & 2 & 3 \\ 0 & 1 & 4 & 5 \end{pmatrix} , \qquad (p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}) = (1, 4, 5, -2, -3, -2) . $$
Altı sayı bağımsız değildir: $p_{01}p_{23} - p_{02}p_{13} + p_{03}p_{12} = -2 + 12 - 10 = 0$. $L$'nin başka iki noktası olan $[1 : 1 : 6 : 8]$ ve $[1 : -1 : -2 : -2]$ bu sayıların $-2$ katını verir, çünkü taban değişikliğinin determinantı $-2$'dir.
:::

@prop:wedge-subspace gereğince $[p_I(W)]$ noktası $W$'yi belirler. $r = 2$ için @thm:wedge-decomposable, ortaya çıkan noktaları kuadratik denklemlerle betimler. Sonraki ispat her $r$ için daha yüksek dereceli denklemler bulur.

::: theorem thm:grsm-embedding (Alt uzaylar bir projektif varyete oluşturur) {lean="none: this library has only the Plücker relations for r = 2, not the injectivity and the closed image"}
$0 < r < n$ ve $N = \binom{n}{r} - 1$ olsun. Şu dönüşüm
$$ \mathrm{Gr}(r, n) \to \mathbb{P}^N , \qquad W \mapsto [p_I(W)]_I , $$ {#eq:grsm-embedding}
birebirdir ve görüntüsü $\mathbb{P}^N$ içinde kapalıdır. $r = 2$ için görüntü, $a < b < c < d$ olmak üzere $p_{ab}p_{cd} - p_{ac}p_{bd} + p_{ad}p_{bc}$ formlarının sıfır kümesidir.
:::

::: proof
$V = k^n$ olsun. $w_1, \dots, w_r$, $W$'nin bir tabanı olmak üzere $p_I$ sayıları, $\Lambda^r V$'nin $w_1 \wedge \dots \wedge w_r$ vektörünün, $e_I$ kama çarpımlarından oluşan tabandaki koordinatlarıdır (@eq:wedge-coords). Dönüşüm @prop:wedge-subspace gereğince birebirdir. Görüntü, $\omega \ne 0$'ın [[decomposable-k-vector|ayrışabilir]] olduğu $[\omega]$ noktalarından oluşur. Son ifade @thm:wedge-decomposable teoremidir. $r = 2$ ve $n = 3$ için böyle form yoktur ve $\mathbb{P}^2$'nin her noktası görüntüdedir.

Görüntünün kapalı olduğunu göstermek için $\omega$'nın ne zaman ayrışabilir olduğunu bulalım. $\omega \in \Lambda^r V$ ve $\omega \ne 0$ olsun ve şu doğrusal dönüşümü ele alalım:
$$ \mu_\omega : V \to \Lambda^{r + 1}V , \qquad v \mapsto v \wedge \omega . $$
$V$'nin, ilk $m$ vektörü $\ker \mu_\omega$'nın bir tabanı olan bir $v_1, \dots, v_n$ tabanını seçin. $\omega = \sum_J c_J v_J$ yazın; burada $v_J$'ler taban vektörlerinin kama çarpımlarıdır. $i \le m$ olsun. $i \notin J$ olan $v_i \wedge v_J$ çarpımları, işaret farkıyla, $\Lambda^{r + 1}V$'nin birbirinden farklı taban vektörleridir. Demek ki $v_i \wedge \omega = 0$, $i$'yi içermeyen her $J$ için $c_J = 0$ verir. Bu nedenle $\omega$ içinde yalnızca $\{ 1, \dots, m \} \subseteq J$ olan $J$ kümeleri bulunur. $\omega \ne 0$ olduğundan $m \le r$ elde ederiz. $m = r$ ise $\omega = c \, v_1 \wedge \dots \wedge v_r$ olur, dolayısıyla $\omega$ ayrışabilirdir. Tersine, $\omega = w_1 \wedge \dots \wedge w_r \ne 0$ ise bağımsız $r$ tane $w_i$ vektörü çekirdektedir, dolayısıyla $m = r$'dir.

Demek ki $\omega$ ancak ve ancak $\dim \ker \mu_\omega \ge r$ ise, yani ancak ve ancak $\mu_\omega$'nın rankı en çok $n - r$ ise ayrışabilirdir. $\mu_\omega$'nın matrisinin elemanları $0$'dır ya da, işaret farkıyla, $\omega$'nın koordinatlarıdır. Rank üzerindeki koşul, bu matrisin $n - r + 1$ boyutundaki bütün minörlerinin $0$ olduğunu söyler. Bu minörler $\omega$'nın koordinatlarında formlardır, dolayısıyla görüntü bir projektif varyetedir.
:::

::: definition def:grsm-variety (Grassmann varyetesi)
$0 < r < n$ olsun. @eq:grsm-embedding dönüşümünün görüntüsüne, yani $\mathbb{P}^N$ içindeki $\mathrm{Gr}(r, n)$ projektif varyetesine **Grassmann varyetesi** (Grassmannian variety) denir. Dönüşümün kendisine **Plücker gömmesi** (Plücker embedding) denir.
:::

::: lean def:grsm-variety
:::

Bundan sonra bir $W$ alt uzayı ile onun $[p_I(W)]$ noktasını ayırt etmeyiz. $k^n$'nin başka bir tabanı, $p_I$ koordinatlarını $\Lambda^r k^n$'nin tersinir bir doğrusal dönüşümüyle değiştirir. Demek ki varyeteyi yalnızca $\mathbb{P}^N$'nin bir projektif dönüşümüyle değiştirir ve her $g \in \mathrm{GL}_n(k)$ matrisi $\mathrm{Gr}(r, n)$ varyetesinin bir $W \mapsto g(W)$ otomorfizmasını verir. Bunu sık sık, bir alt uzayı iyi bir konuma getirmek için kullanırız.

## Haritalar

$\mathbb{P}^{n - 1}$'in bir noktasının yakınında, $0$ olmayan bir koordinata böleriz. $\mathrm{Gr}(r, n)$ için ise tersinir olan $r \times r$ bir bloğun tersiyle çarparız.

::: example ex:grsm-chart ($p_{01} \ne 0$ olan doğrular)
$W \in \mathrm{Gr}(2, 4)$ ve $p_{01}(W) \ne 0$ olsun. $W$'nin bir $M$ matrisinin ilk iki sütunu tersinir bir $g$ matrisi oluşturur ve $g^{-1}M$, $W$'nin şu biçimdeki biricik matrisidir:
$$ \begin{pmatrix} 1 & 0 & a & b \\ 0 & 1 & c & d \end{pmatrix} , \qquad (p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}) = (1, c, d, -a, -b, ad - bc) . $$ {#eq:grsm-chart}
Demek ki $a, b, c, d$, $p_{01} \ne 0$ kümesi üzerinde koordinatlardır ve $\mathbb{A}^4$'ün her noktası ortaya çıkar. Bu dört sayı da, işaret farkıyla, Plücker koordinatlarıdır ve son koordinat olan $p_{23} = ad - bc$ ötekilerden çıkar. @fig:grsm-chart bu haritayı ve bir başkasını gösterir.
:::

::: figure fig:grsm-chart {fig=g7-grsm-chart width=0.9}
$\mathrm{Gr}(2, 4)$'ün $p_{01} \ne 0$ ve $p_{13} \ne 0$ haritaları. Boyalı sütunlarda birim matris vardır, öteki dört eleman ise serbesttir. $p_{01}$ ve $p_{13}$ minörlerinin ikisi de $0$'dan farklı olan bir doğrunun her iki biçimde de bir matrisi vardır.
:::

::: proposition prop:grsm-charts (Grassmann varyetesinin haritaları) {lean="none: Mathlib has no Grassmannian as a projective variety with its charts, so the isomorphism of G_I with affine space has no statement there"}
$0 < r < n$ olsun. $r$ elemanlı bir $I \subset \{ 0, \dots, n - 1 \}$ kümesi için $G_I$, $p_I(W) \ne 0$ olan bütün $W \in \mathrm{Gr}(r, n)$'lerin kümesi olsun.

1. $G_I$ kümeleri açıktır ve $\mathrm{Gr}(r, n)$'yi örter ve her $G_I$, $\mathbb{A}^{r(n - r)}$'ye izomorftur.
2. $\mathrm{Gr}(r, n)$, boyutu $r(n - r)$ olan indirgenemez, pürüzsüz bir varyetedir. Bir rasyonel varyetedir.
:::

::: proof
1. $G_I$ kümesi, $\mathrm{Gr}(r, n)$'nin $\mathbb{P}^N$'nin bir standart afin parçasındaki kısmıdır, dolayısıyla açıktır. $W$'nin bir minörü $0$'dan farklıdır, dolayısıyla kümeler örter.

   $i_1 < \dots < i_r$, $I$'nin elemanları olsun. Örnekteki gibi, her $W \in G_I$'nın, $I$ içindeki sütunları birim matrisi oluşturan tek bir $X$ matrisi vardır. Tersine, böyle her matrisin rankı $r$'dir ve $G_I$'nın bir noktasını verir. $1 \le l \le r$ ve $j \notin I$ olmak üzere öteki $x_{lj}$ elemanları keyfîdir. Bu, $G_I$ ile $\mathbb{A}^{r(n - r)}$ arasında birebir örten bir eşlemedir. Bunun iki yönde de bir morfizma olduğunu @prop:mrat-to-affine ile gösterelim.

   $X$'ten $W$'ye: $p_I = 1$'dir ve öteki $p_J/p_I$ koordinatları $X$'in minörleridir, dolayısıyla $x_{lj}$'lerin polinomlarıdır. $W$'den $X$'e: $J$, $I$ kümesinde $i_l$'nin yerine $j \notin I$ konarak elde edilen küme olsun. $I$ sütunlarındaki birim matrisi alın ve $l$ yerine $j$ sütununu koyun. Yeni matrisin determinantı $x_{lj}$'dir. Sütunları, belki başka bir sırada, $J$'nin sütunlarıdır, dolayısıyla $x_{lj} = \pm p_J/p_I$ olur. Bu, $G_I$ üzerinde regüler bir fonksiyondur.

2. *Herhangi iki harita kesişir.* $I \ne J$ olsun ve birebir örten bir $\sigma : I \setminus J \to J \setminus I$ eşlemesi seçin. $W$, $i \in I \cap J$ olan $e_i$ vektörleri ile $i \in I \setminus J$ olan $e_i + e_{\sigma(i)}$ vektörlerinin gerdiği alt uzay olsun. Bu vektörler $I$ sütunlarında, $J$ sütunlarında da, sütunların sırası farkıyla, bir birim matris oluşturur. Demek ki $p_I(W) \ne 0$ ve $p_J(W) \ne 0$'dır.

   *İndirgenemezlik.* $O$ ve $O'$, $\mathrm{Gr}(r, n)$'nin boş olmayan açık alt kümeleri olsun. O zaman $O$ bir $G_I$ ile, $O'$ de bir $G_J$ ile kesişir. $G_I \cap G_J$ kümesi açıktır ve boş değildir. $G_I$ haritası indirgenemezdir, dolayısıyla $O$, $G_I \cap G_J$ ile kesişir. Aynı biçimde $O'$ de $G_I \cap G_J$ ile kesişir. Bu küme $G_I$ içinde açıktır, dolayısıyla indirgenemezdir ve boş olmayan iki açık alt kümesi kesişir. Demek ki $O \cap O' \ne \emptyset$ olur.

   *Geri kalanı.* İndirgenemez bir varyetenin boş olmayan açık bir alt kümesinin boyutu varyeteninkiyle aynıdır (@thm:vdim-trdeg), dolayısıyla boyut $r(n - r)$'dir. Her noktanın bir afin uzaya izomorf olan bir komşuluğu vardır, dolayısıyla her nokta pürüzsüz bir noktadır (@def:tspc-smooth). $G_I$ haritası, $\mathbb{P}^{r(n - r)}$'nin açık bir alt kümesine de izomorftur. Demek ki $\mathrm{Gr}(r, n)$ bu projektif uzaya birasyoneldir.
:::

$r = 1$ için haritalar $\mathbb{P}^{n - 1}$'in standart afin parçalarıdır. $\mathbb{P}^3$'ün doğrularının boyutu, @sec:grsm-opening kısmında tahmin ettiğimiz gibi, $2 \cdot 2 = 4$'tür.

::: pitfall pit:grsm-charts (Tek bir harita bütün doğruları göstermez)
$x_0 = 0$ düzleminde ya da $x_1 = 0$ düzleminde bulunan ya da $x_0 = x_1 = 0$ doğrusunu kesen bir doğru @eq:grsm-chart haritasında görünmez. Bu doğruların hepsi için $p_{01} = 0$'dır. Bunlar haritanın sonsuzundadır. Tek bir haritada yapılan bir boyut sayımı güvenlidir, çünkü harita yoğundur. Özel doğruların bir listesi ise güvenli değildir.
:::

## Doğrular ile koordinatlar arasında

@prop:grsm-charts önermesinin ispatı, alt uzayı bulmak için bir yöntem de verir.

::: algorithm alg:grsm-plucker (Plücker koordinatları ve geri dönüş)
*Girdi:* bir cismin, hepsi birden $0$ olmayan altı elemanı: $p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}$. *Çıktı:* Plücker koordinatları bunlar olan doğruyu geren iki nokta ya da böyle bir doğru olmadığı yanıtı.

1. $p_{01}p_{23} - p_{02}p_{13} + p_{03}p_{12} \ne 0$ ise “doğru yok” yanıtını verin ve durun.
2. $p_{ab} \ne 0$ olan $a < b$ seçin. $p_{ii} = 0$ ve $p_{ji} = -p_{ij}$ koyun.
3. $[p_{a0} : p_{a1} : p_{a2} : p_{a3}]$ ve $[p_{b0} : p_{b1} : p_{b2} : p_{b3}]$ noktalarını döndürün.
:::

İki satırda, $a$ ve $b$ sütunlarında, $p_{ab}$ çarpanı ile satırların sırası ve işareti farkıyla, birim matris vardır. Demek ki bu, $p_{ab} \ne 0$ haritasının matrisidir. @ex:grsm-line örneğindeki sayılar ve $a = 0$, $b = 1$ için $(0, 1, 4, 5)$ ve $(-1, 0, -2, -3)$ elde ederiz. Bu satırlar örnekteki doğruyu gerer. `examples/G7/grassmannian` içindeki `Line` fonksiyonu bunu $\mathbb{F}_p$ üzerinde yapar.

```go file=examples/G7/grassmannian/grassmannian.go region=line
if Q(q, p) != 0 {
    return u, v, false
}
for n, ab := range pairs {
    if q[n] == 0 {
        continue
    }
    for i := range 4 {
        u[i] = mod(at(q, ab[0], i), p)
        v[i] = mod(at(q, ab[1], i), p)
    }
    return u, v, true
}
return u, v, false // all six numbers are 0
```

::: check chk:grsm-variety
1. $\mathbb{P}^3$ içinde, altı $p_{ij}$ koordinatından yalnız biri $0$'dan farklı olan bir doğru bulun. Böyle kaç doğru vardır?
2. Hangi doğrunun koordinatları $(p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}) = (0, 1, 1, 1, 1, 0)$'dır?
:::
