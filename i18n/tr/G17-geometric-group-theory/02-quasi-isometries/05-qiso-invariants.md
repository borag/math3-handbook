---
title: Korunan özellikler
source: content/G17-geometric-group-theory/02-quasi-isometries/05-qiso-invariants.md
source_hash: "372ae2ee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki grubun kuazi izometrik olmadığını nasıl gösteririz? Bir kuazi izometrinin yok edemeyeceği bir özelliğe ihtiyacımız var.

::: definition def:qiso-invariant (Kuazi izometri değişmezi)
$P$, sonlu üreteçli grupların bir özelliği olsun. $P$ özelliğine sahip bir gruba kuazi izometrik olan her grup da $P$ özelliğine sahipse, $P$'ye **kuazi izometri değişmezi** (quasi-isometry invariant) denir.
:::

Sonlu olmak böyle bir özelliktir: bir grup ancak ve ancak metriği sınırlı ise sonludur. @prop:qiso-first gereğince bir değişmez, bir grup ile onun sonlu indeksli alt grupları arasında da geçer. Bu yüzden “değişmeli” ve “serbest” birer değişmez değildir. İlk ilginç değişmez ilmeklerle ilgilidir. Bunu ispatlamak için bir ilmeği bir gruptan diğerine taşırız, orada doldururuz ve dolguyu geri taşırız. $\preceq$ bağıntısı Dehn fonksiyonlarını bir sabit farkıyla karşılaştırır (@def:wmet-dehn-function).

::: theorem thm:qiso-finitely-presented (Sonlu sunumlar ve Dehn fonksiyonları)
$G$ ve $H$ kuazi izometrik olan sonlu üreteçli gruplar olsun. $H$ sonlu sunumlu ise $G$ de sonlu sunumludur. $G$'nin ve $H$'nin herhangi iki sonlu sunumunun Dehn fonksiyonları $\delta_G \preceq \delta_H$ ve $\delta_H \preceq \delta_G$ bağıntılarını sağlar.
:::

::: proof
$S$, $G$'nin sonlu bir üreteç kümesi, $\langle T \mid Q \rangle$ da $H$'nin sonlu bir sunumu olsun. $f \colon G \to H$, kuazi tersi $h$ olan bir kuazi izometri olsun. Öyle bir $K \geq 1$ tam sayısı vardır ki $f$ ve $h$, Cayley çizgelerindeki komşuları aralarındaki uzaklık en çok $K$ olan noktalara gönderir ve bütün $x \in G$ için $d(h(f(x)), x) \leq K$ olur. $\mathrm{Cay}(G, S)$ içinde $x$'ten $y$'ye giden her ayrıt için $f(x)$'ten $f(y)$'ye bir en kısa yol seçin ve $y$'den $x$'e giden ayrıt için bu yolun tersini alın. Böylece $f$, uzunluğu $n$ olan her yolu uzunluğu en çok $Kn$ olan bir yola taşır ve yollar üzerindeki bu dönüşümü $f_*$ ile gösteririz. Aynı biçimde $h$, $\mathrm{Cay}(H, T)$ içindeki yollardan $\mathrm{Cay}(G, S)$ içindeki yollara bir $h_*$ dönüşümü verir. İleri geri atılan bir adım, ileri geri giden bir yola gider.

$\rho \geq 1$, $Q$ içindeki her kelimenin uzunluğundan büyük ya da ona eşit olsun ve $M = \max(K\rho, K^2 + 2K + 1)$ olsun. $R$, $S$ üzerinde uzunluğu en çok $M$ olan ve $G$ içinde $1$ olan bütün kelimelerin sonlu kümesi olsun. İddiamız şudur: $S$ üzerinde uzunluğu $n$ olan ve $G$ içinde $w = 1$ sağlayan bir $w$ kelimesi, $S$ üzerindeki serbest grupta, $R$'nin elemanlarının ve bunların terslerinin en çok $\delta_H(Kn) + n$ eşleniğinin bir çarpımıdır.

*Doldurma.* $x_0 = 1, x_1, \dots, x_n = 1$, $w$'nin kapalı yolunun köşeleri olsun. Bu yolun $f_*$ altındaki görüntüsü, $f(1)$'de başlayan ve uzunluğu en çok $Kn$ olan bir $v$ kelimesini okuyan kapalı bir yoldur. $H$ içinde $v = 1$ olduğundan, öyle $N \leq \delta_H(Kn)$, $p_i$ kelimeleri ve $q_i \in Q \cup Q^{-1}$ vardır ki $T$ üzerindeki serbest grupta $v = \prod_{i=1}^N p_i q_i p_i^{-1}$ olur. $h_*$ dönüşümünü, $f(1)$'den başlayan ve sağ tarafı okuyan yola uygulayın. Her $q_i$ parçası, uzunluğu en çok $K\rho$ olan kapalı bir yola dönüşür, bu yüzden $R$'nin bir elemanını okur. $p_i^{-1}$ parçası, $p_i$'nin yolu üzerinde geri gider. İki taraf yalnızca ileri geri adımlarla farklılaşır, bu yüzden $h_*$ her iki taraf için $S$ üzerindeki serbest grubun aynı elemanını verir. Böylece kapalı yolun $h_* f_*$ altındaki görüntüsünün okuduğu $w'$ kelimesi, $R$'nin elemanlarının $N$ eşleniğinin bir çarpımıdır.

*Karşılaştırma.* $c_j$, $x_j$'den $h(f(x_j))$'ye giden bir en kısa yolun kelimesi olsun ve $c_n = c_0$ olsun. Uzunluğu en çok $K$'dir. $s_j$, $w$'nin $x_{j-1}$'den $x_j$'ye giden harfi, $e_j$ de bu ayrıtın $h_*f_*$ altındaki görüntüsünün kelimesi olsun. Uzunluğu en çok $K^2$'dir. O hâlde $r_j = s_j c_j e_j^{-1} c_{j-1}^{-1}$, uzunluğu en çok $1 + K + K^2 + K$ olan kapalı bir yolu okur, dolayısıyla $r_j \in R$ olur. Şunu elde ederiz:
$$ w = s_1 \cdots s_n = \prod_{j=1}^n r_j \, c_{j-1} e_j c_j^{-1} . $$ {#eq:qiso-ladder}
Bütün $r_j$'leri sola taşıyın. Bunlar eşleniklere dönüşür ve geriye $c_0 e_1 \cdots e_n c_n^{-1} = c_0 w' c_0^{-1}$ kalır. Bu, iddiayı ispatlar.

Böylece $\langle S \mid R \rangle$, $G$'nin $\delta_G(n) \leq \delta_H(Kn) + n$ sağlayan sonlu bir sunumudur ve $\delta_G \preceq \delta_H$ olur. Artık $G$ de sonlu sunumludur, bu yüzden iki grubun yerini değiştirebiliriz. Diğer sonlu sunumlar için @prop:wmet-dehn-invariant sonucunu kullanın.
:::

::: example ex:qiso-free-plane (Serbest grup ve düzlem)
$F_2 = \langle a, b \mid \varnothing \rangle$ serbest grubunun Dehn fonksiyonu $0$'dır. $\mathbb{Z}^2$ grubu için @prop:wmet-area-square gereğince $\delta(4n) \geq n^2$ olur ve bu, $\preceq 0$ değildir. Bu yüzden $\mathbb{Z}^2$ grubu $F_2$'ye kuazi izometrik değildir ve aynı biçimde $\mathbb{Z}$'ye de kuazi izometrik değildir.
:::

Tablo, bu kitaptaki değişmezleri, her birini birbirinden ayırdığı iki grupla birlikte listeler.

| Değişmez | İki grup | İspat |
| --- | --- | --- |
| sonlu sunumlu olmak | $F_2$ ve lambacı grubu | bu kısım; örnek için Bölüm 6 |
| Dehn fonksiyonunun büyümesi | $F_2$ ve $\mathbb{Z}^2$ | bu kısım |
| $\mathbb{Z}^n$ grubunun $n$ boyutu | $\mathbb{Z}^2$ ve $\mathbb{Z}^3$ | @sec:qiso-cones |
| yuvarların büyümesi | $\mathbb{Z}^3$ ve $H(\mathbb{Z})$ | Bölüm 3 |
| hiperbolik olmak | $\pi_1(M_2)$ ve $\mathbb{Z}^2$ | Bölüm 4 |
| uçların sayısı | $F_2$ ve $\pi_1(M_2)$ | Bölüm 5 |
| amenabl olmak | $F_2$ ve $BS(1, 2)$ | Bölüm 7 |

## Kuazi izometrik ama ortak ölçülebilir değil

Ortak ölçülebilir gruplar kuazi izometriktir. Karşıtı yanlıştır. Sonlu bir $F$ grubu için $F \wr \mathbb{Z}$, $(\varphi, p)$ ikililerinin kümesi olsun; burada $p \in \mathbb{Z}$'dir ve $\varphi \colon \mathbb{Z} \to F$ için yalnızca sonlu sayıda $m$ değerinde $\varphi(m) \neq 1$ olur. Çarpım şudur:
$$ (\varphi, p)(\psi, q) = (\varphi \cdot \psi_p, \; p + q) \qquad \text{burada } \psi_p(m) = \psi(m - p) . $$ {#eq:qiso-wreath}
Bu, [[wreath-product|çelenk çarpım]]dır. $F = \mathbb{Z}/2$ için lambacı grubudur (@def:wmet-lamplighter). $t = (1, 1)$ adımı ve bütün $m \neq 0$ için $\varphi(m) = 1$ olan $(\varphi, 0)$ elemanları grubu üretir.

::: proposition prop:qiso-wreath (Cayley çizgesi aynı olan iki grup)
$\mathbb{Z}/60 \wr \mathbb{Z}$ ve $A_5 \wr \mathbb{Z}$ grupları kuazi izometriktir ama ortak ölçülebilir değildir.
:::

::: proof
$F \wr \mathbb{Z}$ içinde $t^{\pm 1}$ ile sağdan çarpma, $p$'yi $p \pm 1$ yapar. Diğer üreteçlerle sağdan çarpma, $\varphi(p)$ değerini $F$'nin diğer elemanlarının her birine dönüştürür. Bu, $F$'nin çarpımını kullanmaz. $\mathbb{Z}/60$ ve $A_5$ gruplarının her ikisinin de $60$ elemanı vardır. Bunlar arasında $\beta(1) = 1$ olan birebir örten bir $\beta$ fonksiyonu, komşuluğu her iki yönde koruyan birebir örten $(\varphi, p) \mapsto (\beta \circ \varphi, p)$ fonksiyonunu verir. Bu yüzden bu fonksiyon, kelime metriklerinin bir izometrisidir.

$\mathbb{Z}/60 \wr \mathbb{Z}$ grubunun, bütün $(\varphi, 0)$ elemanlarından oluşan ve bölümü $\mathbb{Z}$ olan değişmeli bir normal alt grubu vardır, bu yüzden bu grup çözülebilirdir ve alt grupları da çözülebilirdir. $G = A_5 \wr \mathbb{Z}$ içindeki sonlu indeksli her $K$ alt grubunun, çözülebilir olmayan $A_5$ grubunun bir kopyasını içerdiğini gösterelim. $K$'yi küçülterek $K$'nin normal olduğunu varsayabiliriz. $A_m \cong A_5$, $m$ dışında $\varphi = 1$ olan bütün $(\varphi, 0)$ elemanlarının alt grubu olsun. $A_5$ basit olduğundan (@thm:alt-a5-simple), $A_m \cap K$ ya $1$ ya da $A_m$'dir. Her $m$ için $1$ olduğunu varsayalım. O zaman $G \to G/K$ her $A_m$ üzerinde birebirdir. Sonlu $G/K$ grubunun yalnızca sonlu sayıda alt grubu vardır, bu yüzden bazı $m \neq l$ için $A_m$ ve $A_l$ aynı görüntüye sahiptir. $A_m$'nin elemanları $A_l$'nin elemanları ile değişmelidir, bu yüzden bu görüntü değişmelidir ve bu bir çelişkidir.
:::

Demek ki “sonlu indeksli çözülebilir bir alt grubu olmak” bir değişmez değildir [@dyubina2000].

::: check chk:qiso-invariants
1. “Mertebesi $2$ olan bir elemanı olmak” bir kuazi izometri değişmezi midir?
2. @thm:qiso-finitely-presented ispatında, aynı üreteç kümesiyle $G = H$ ve $f = h = \operatorname{id}$ alın. Hangi $K$, $M$ ve $R$ elde edilir?
3. $A_5 \wr \mathbb{Z}$ grubunun ispatta kullanılan Cayley çizgesinde bir köşenin kaç komşusu vardır?
:::
