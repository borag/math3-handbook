---
title: "SL(2, Z) grubu"
source: content/G17-geometric-group-theory/06-bass-serre-theory/06-bsth-modular.md
source_hash: "8d070f87"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$SL(2, \mathbb{Z})$ içindeki matrisler $\mathbb{Z}^2$'nin tabanlarını tabanlara taşır. Tabanlardan bir ağaç kurarız ve bu ağaç, grubun iki sonlu grubun birleştirilmiş serbest çarpımı olduğunu gösterir.

## Tabanların ağacı

$\mathbb{Z}^2$'nin vektörlerine işaret farkıyla bakarız ve $\pm v$ yazarız. *Taban ikilisi*, $v, w$ vektörleri $\mathbb{Z}^2$'nin bir tabanı olacak şekilde bir $\{ \pm v, \pm w \}$ kümesidir. *Taban üçlüsü*, herhangi iki vektörü bir taban oluşturan bir $\{ \pm u, \pm v, \pm w \}$ kümesidir. $T$, köşeleri taban ikilileri ve taban üçlüleri olan çizge olsun. Her ikiliden, onu içeren her üçlüye bir ayrıt gider.

$v, w$ bir taban olsun. Bir $xv + yw$ vektörü $v$ ile ancak ve ancak $y = \pm 1$ ise, $w$ ile ancak ve ancak $x = \pm 1$ ise bir taban oluşturur. Demek ki $\{ \pm v, \pm w \}$ ikilisi tam olarak iki üçlünün içindedir ve üçüncü vektör $\pm(v + w)$ ya da $\pm(v - w)$ olur. Bir üçlü üç ikili içerir. Demek ki $T$'deki köşe dereceleri $2$ ve $3$'tür (@fig:bsth-modular).

::: figure fig:bsth-modular {fig=g17-bsth-modular width=0.95}
$\mathbb{Z}^2$'nin tabanlarının ağacı. Bir nokta bir taban üçlüsüdür, bir ayrıt üzerindeki kare ise bir taban ikilisidir. Her bölge bir vektöre aittir ve $p, q$ yazımı $\pm(p, q)$ yerine geçer. Bir noktanın çevresindeki üç bölge üçlüyü, bir karenin yanındaki iki bölge ikiliyi verir.
:::

::: theorem thm:bsth-sl2 (Birleştirilmiş serbest çarpım olarak SL(2, Z)) {lean="none: Mathlib has the generators S and T and no amalgam; the statement is new"}
$T$ bir ağaçtır. $SL(2, \mathbb{Z})$ grubu onun üzerinde ters çevirme olmadan etki eder ve bölüm çizgesi bir ayrıttır. Şu matrisleri alalım:
$$ S = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} , \qquad U = \begin{pmatrix} 0 & -1 \\ 1 & 1 \end{pmatrix} , $$
mertebeleri $4$ ve $6$ olan ve $S^2 = U^3 = -I$ eşitliğini sağlayan bu matrislerle $SL(2, \mathbb{Z}) = \langle S \rangle *_{\langle -I \rangle} \langle U \rangle \cong \mathbb{Z}/4 *_{\mathbb{Z}/2} \mathbb{Z}/6$ olur.
:::

::: proof
*Bağlantılılık.* Her $\{ \pm v, \pm w \}$ ikilisinin, $e_1, e_2$ birim vektörlerinin ikilisine bağlı olduğunu gösterelim. $|v|^2 + |w|^2$ üzerinde tümevarım kullanırız. $|v| \geq |w|$ olsun ve işaretleri $k = v \cdot w \geq 0$ olacak şekilde seçelim. $v, w$ bir taban olduğundan $|v|^2|w|^2 = \det(v, w)^2 + (v \cdot w)^2 = 1 + k^2$ olur. $k = 0$ ise her iki vektörün uzunluğu $1$'dir ve ikili $\{ \pm e_1, \pm e_2 \}$ olur. $k \geq 1$ ise $|w|^4 \leq 1 + k^2 < (k + 1)^2$, dolayısıyla $|w|^2 \leq k$ olur. Böylece $|v - w|^2 = |v|^2 - 2k + |w|^2 < |v|^2$ elde ederiz. $\{ \pm v, \pm w \}$ ve $\{ \pm(v - w), \pm w \}$ ikilileri aynı üçlünün içindedir ve ikinci ikilinin toplamı daha küçüktür.

*Devre yoktur.* Pozitif uzunluklu bir kapalı yolun ayrıtlarının birbirinden farklı olduğunu varsayalım. Bu yol bir ikiliden geçer ve onu orada başlatabiliriz. Bu ikili $\{ \pm v, \pm w \}$ olsun ve işaretleri, ilk üçlü $v + w$'yi içerecek şekilde seçelim. İddiamız şudur: sonraki bütün ikililer $\{ \pm x, \pm y \}$ biçimindedir, burada $x$ ve $y$, $v$ ile $w$'nin katsayıları $\geq 0$ olan bileşimleridir ve katsayıların toplamı büyür. Yol $\{ \pm x, \pm y \}$ ikilisinden $x + y$'yi içeren üçlüye doğru ayrılırsa, sonraki ikili $\{ \pm x, \pm(x + y) \}$ ya da $\{ \pm y, \pm(x + y) \}$ olur ve toplam büyümüştür. $\{ \pm x, \pm(x + y) \}$ ikilisindeki öbür üçlü, iki vektörün toplamı olan $2x + y$'yi içerir. Demek ki durum kendini tekrarlar. Yol ilk ikiliye hiçbir zaman dönmez.

*Etki.* Bir matris ikilileri ikililere, üçlüleri üçlülere taşır, bu yüzden ters çevirme yoktur. $v, w$ bir taban olsun. Gerekirse $w$'nin işareti değiştirildikten sonra, sütunları $v, w$ olan matrisin determinantı $1$'dir ve bu matris $e_1, e_2$ ikilisini $v, w$ ikilisine taşır. Bu ilk ikilinin sabitleyeni $\pm I$ ve $\pm S$'den, yani $S$'nin kuvvetlerinden oluşur. $Se_1 = e_2$ ve $Se_2 = -e_1$ olduğundan $S$ matrisi bu ikilideki iki üçlünün yerlerini değiştirir. Demek ki ayrıtların tek bir yörüngesi vardır ve bölüm çizgesi bir ayrıttır.

*Üçlü.* $\Delta = \{ \pm e_1, \pm e_2, \pm(e_1 - e_2) \}$ olsun. $Ue_1 = e_2$, $Ue_2 = e_2 - e_1$ ve $U(e_2 - e_1) = -e_1$ olur. Demek ki $U$, $\Delta$'nın üç elemanını döngüsel olarak permüte eder ve $U^3 = -I$ olur. $\Delta$'nın sabitleyenindeki bir matrisin $\pm(e_1 - e_2)$'yi koruduğunu ve $\pm e_1$ ile $\pm e_2$'nin yerlerini değiştirdiğini varsayalım. Bu matris $e_1$'i $\varepsilon e_2$'ye, $e_2$'yi $\delta e_1$'e gönderir ve determinant için $-\varepsilon\delta = 1$ eşitliği $\delta = -\varepsilon$ verir. Demek ki $e_1 - e_2$, $\varepsilon(e_1 + e_2)$'ye gider; bu bir çelişkidir. $U$'nun kuvvetleriyle çarptıktan sonra bu, iki elemanın bütün yer değiştirmelerini dışlar. Her elemanı koruyan bir matris $\pm I$'dır. Demek ki sabitleyenin mertebesi $6$'dır ve sabitleyen $\langle U \rangle$ olur. İkili ile $\Delta$ arasındaki ayrıtın sabitleyeni $\langle S \rangle \cap \langle U \rangle = \{ \pm I \}$ olur. Şimdi @thm:bsth-structure teoremini uygulayın.
:::

$\pm I$'ya böleriz ve $PSL(2, \mathbb{Z}) \cong \mathbb{Z}/2 * \mathbb{Z}/3$ elde ederiz. Bu, @ex:svk-modular örneğindeki iddiayı ispatlar.

::: example ex:bsth-matrix (Kelime olarak bir matris)
$R = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ve $L = \begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$ olsun. O zaman $R = S^{-1}U = -SU$ ve $L = SU^{-1} = -SU^2$ olur. Öklid algoritması, elemanları $\geq 0$ olan bir matrisi $R$ ve $L$'nin bir çarpımı olarak yazar: küçük satırı büyük satırdan çıkarın. Örneğin şu eşitlik vardır:
$$ \begin{pmatrix} 7 & 5 \\ 4 & 3 \end{pmatrix} = RLR^2L = - \, SU \cdot SU^2 \cdot SU \cdot SU \cdot SU^2 . $$
Bu, $C = \{ \pm I \}$ ile $1, S$ ve $1, U, U^2$ temsilcileri için @thm:bsth-amalgam-normal içindeki normal biçimdir.
:::

## Sonlu indeksli serbest alt gruplar

::: definition def:bsth-virtually-free (Sanal serbest grup)
Sonlu indeksli bir serbest alt grubu olan gruba **sanal serbest grup** (virtually free group) denir.
:::

::: corollary cor:bsth-sl2-free (Burulmasız alt gruplar) {lean="none: no Mathlib theorem on these subgroups"}
$SL(2, \mathbb{Z})$'nin her burulmasız $H$ alt grubu serbesttir. İndeksi $n$ sonlu ise $n$, $12$ ile bölünür ve $H$'nin rankı $1 + \frac{n}{12}$ olur. Komütatör alt grubunun indeksi $12$'dir. Bu alt grup serbesttir ve bir tabanı şudur:
$$ [S, U] = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} , \qquad [S, U^2] = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix} . $$
:::

::: proof
$T$'deki sabitleyenler sonludur, bu yüzden $H$ serbest olarak etki eder ve @thm:bsth-free uygulanır. $n$ sonlu olsun. $\langle S \rangle$, $\langle U \rangle$ ve $\langle -I \rangle$ grupları $n$ tane $Hg$ yan kümesi üzerinde sağdan etki eder. $H$ burulmasız olduğundan bu gruplar serbest olarak etki eder. Demek ki $H \backslash T$ bölüm çizgesinde $\frac{n}{4}$ ikili, $\frac{n}{6}$ üçlü ve $\frac{n}{2}$ ayrıt vardır. Demek ki $12$, $n$'yi böler ve @eq:bsth-rank eşitliğine göre rank $\frac{n}{2} - \frac{n}{4} - \frac{n}{6} + 1$ olur.

@thm:bsth-sl2 gereğince $\mathbb{Z}/12$'ye giden, $S \mapsto 3$ ve $U \mapsto 2$ olan bir homomorfizma vardır, çünkü $4 \cdot 3 = 6 \cdot 2 = 0$ ve $2 \cdot 3 = 3 \cdot 2$ olur. Bu homomorfizma örtendir ve $\langle S \rangle$ üzerinde ve $\langle U \rangle$ üzerinde birebirdir. Demek ki $K$ çekirdeği, bu grupların hiçbir eşleniğiyle $\neq 1$ olan bir elemanda kesişmez. @prop:bsth-finite gereğince $K$ burulmasızdır. İndeksi $12$'dir, bu yüzden rankı $2$'dir.

$x = [S, U]$ ve $y = [S, U^2]$ olsun. $S^2$ ve $U^3$ merkezî olduğundan hesapla $SxS^{-1} = x^{-1}$, $SyS^{-1} = y^{-1}$, $UxU^{-1} = x^{-1}y$ ve $UyU^{-1} = x^{-1}$ buluruz. Demek ki $\langle x, y \rangle$ normaldir. Bölümde $S$ ile $U$ değişmelidir ve $S^2 = U^3$ olur, bu yüzden bölümün mertebesi en çok $12$'dir. $\langle x, y \rangle \leq K$ olduğundan her iki grup da komütatör alt grubuna eşittir. $F_2$'yi üreten iki eleman bir tabandır (@thm:wmet-malcev).
:::

Demek ki $SL(2, \mathbb{Z})$ sanal olarak serbesttir ve $F_2$ ile kuazi izometriktir.

::: check chk:bsth-modular
1. Hangi iki üçlü $\{ \pm(1, 0), \pm(2, 1) \}$ ikilisini içerir?
2. $SL(2, \mathbb{Z})$'nin neden indeksi $6$ olan serbest bir alt grubu yoktur?
3. $\begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$ matrisini $S$ ve $U$ cinsinden bir kelime olarak yazın.
:::
