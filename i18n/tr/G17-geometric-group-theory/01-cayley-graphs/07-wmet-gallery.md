---
title: Akılda tutulacak dört grup
source: content/G17-geometric-group-theory/01-cayley-graphs/07-wmet-gallery.md
source_hash: "b5e16b9c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitapta dört grup tekrar tekrar karşımıza çıkar: $\mathbb{Z}^n$, tam sayı Heisenberg grubu, lambacı grubu ve $BS(1, 2)$. Bunların her biri için bir normal biçim, yani her elemana bir ad, ve kelime uzunluğu için bir kestirim istiyoruz. Standart tabanla $\mathbb{Z}^n$ içinde $v$ elemanının uzunluğu $|v_1| + \dots + |v_n|$ olur. Öbür üçünün her biri bir fikir gerektirir.

## Heisenberg grubu

::: definition def:wmet-heisenberg (Heisenberg grubu)
Şu matrislerin grubuna **tam sayı Heisenberg grubu** (integer Heisenberg group) denir ve bu grup $H(\mathbb{Z})$ ile gösterilir:
$$ (p, q, r) = \begin{pmatrix} 1 & p & r \\ 0 & 1 & q \\ 0 & 0 & 1 \end{pmatrix} , \quad p, q, r \in \mathbb{Z} . $$
$x = (1, 0, 0)$, $y = (0, 1, 0)$ ve $z = (0, 0, 1)$ yazarız.
:::

Çarpım $(p, q, r)(p', q', r') = (p + p', q + q', r + r' + pq')$ ile verilir. Buna göre $z$ bütün elemanlarla değişmelidir ve $[x, y] = z$ olur, çünkü $xy = (1, 1, 1)$ ve $yx = (1, 1, 0)$. $(p, q, r) = z^r y^q x^p$ eşitliği vardır. Bu, normal biçimdir ve $x$ ile $y$, $H(\mathbb{Z})$ grubunu üretir. Merkez $\langle z \rangle$ grubudur ve ona göre bölüm $\mathbb{Z}^2$ olur. Sağdan $x^{\pm 1}$ ile çarpmak yalnızca $p$'yi, $\pm 1$ kadar değiştirir. Sağdan $y^{\pm 1}$ ile çarpmak $q$'yu $\pm 1$ kadar, köşedeki $r$'yi de $\pm p$ kadar değiştirir. Demek ki köşe, bir alan gibi, $p$ hızıyla büyür (@fig:wmet-heisenberg).

::: figure fig:wmet-heisenberg {fig=g17-wmet-heisenberg width=0.95}
$x$ ve $y$ üreteçleriyle Heisenberg grubunda $1$ merkezli $4$ yarıçaplı yuvar: uzayda $(p, q, r)$ noktalarına çizilmiş $135$ eleman; $r$ için daha kısa bir birim kullanılmıştır. Bir ayrıt $g$'den $gx$'e ya da $gy$'ye gider. $x$ ayrıtları yataydır, $y$ ayrıtları ise $p$ eğimiyle tırmanır. Kalın yol $1$'den başlayarak $xyx^{-1}y^{-1}$ diye okunur ve $z$'de biter.
:::

::: proposition prop:wmet-heisenberg-centre (Merkezdeki uzunluklar)
$H(\mathbb{Z})$ grubunun $x$ ve $y$ üreteçleri için, $n \ge 1$ olduğunda $|z^{n^2}| \le 4n$ olur ve şu geçerlidir:
$$ 2 \sqrt{k} \le |z^k| \le 4 \sqrt{k} + 4 \quad \text{şu değerler için: } k \ge 1 . $$ {#eq:wmet-heisenberg-centre}
:::

::: proof
Bir kelimede $i$ tane $x^{\pm 1}$ harfi ve $j$ tane $y^{\pm 1}$ harfi olsun. Kelimeyi okurken $|p| \le i$ olur ve $j$ tane $y^{\pm 1}$ harfinin her biri köşeyi $|p|$ kadar değiştirir. Demek ki çarpımın köşesi mutlak değerce en çok $ij \le \frac14 (i + j)^2$ olur. $z^k$ için bu, $k \le \frac14 |z^k|^2$ verir.

Üst sınır için $n = \lceil \sqrt{k} \rceil$ ve $0 \le r < n$ olmak üzere $k = nm + r$ olsun. $r = 0$ ise $x^n y^m x^{-n} y^{-m}$ kelimesini alın. Köşe yalnızca $p = n$ iken değişir, bu yüzden $nm = k$ değerinde biter. $r > 0$ ise $x^n y^m x^{-(n-r)} y x^{-r} y^{-(m+1)}$ kelimesini alın. Bir $y$ harfi $p = r$ iken okunur, bu yüzden köşe $nm + r = k$ değerinde, $p$ ve $q$ ise $0$'da biter. Kelimenin uzunluğu $2n + 2m + 2$, $r = 0$ ise $2n + 2m$ olur. $n \le \sqrt{k} + 1$ ve $m \le k/n \le \sqrt{k}$ olduğundan bu uzunluk en çok $4\sqrt{k} + 4$ olur. $k = n^2$ için uzunluk $4n$'dir.
:::

Demek ki $z^{100}$ elemanı $\langle z \rangle$ içinde $100$ adım gerektirdiği hâlde $|z^{100}| \le 40$ olur.

::: definition def:wmet-distortion (Bozulma)
$H$, $G$'nin bir alt grubu olsun; $T$ ve $S$ de sırasıyla $H$ ve $G$ için sonlu üreteç kümeleri olsun. $|h|_S \le n$ koşulunu sağlayan bir $h \in H$ elemanının en büyük $|h|_T$ uzunluğu $\Delta(n)$ olmak üzere, $\Delta$ fonksiyonuna, $H$ için, **alt grubun bozulması** (distortion of a subgroup) denir. Bir $C$ sabiti ve bütün $n$ için $\Delta(n) \le Cn$ ise alt grup *bozulmamıştır*, aksi hâlde *bozulmuştur*.
:::

@prop:wmet-change-generators gereğince başka sonlu üreteç kümeleri $\Delta$'yı, hem $n$'de hem de değerde, yalnızca sabit çarpanlarla değiştirir. @eq:wmet-heisenberg-centre gereğince Heisenberg grubunun merkezi için $\Delta(n) \le \frac14 n^2$ ve $\Delta(4n) \ge n^2$ olur. Demek ki merkezin bozulması kuadratiktir.

## Lambacı grubu

Bir sokakta her tam sayıda bir lamba vardır ve sokakta bir adam yürür. Sokağın durumu bir $(A, p)$ ikilisidir: yanan lambaların sonlu $A \subseteq \mathbb{Z}$ kümesi ve adamın $p \in \mathbb{Z}$ yeri. Adam, durduğu yerdeki lambayı yakıp söndürebilir ya da bir adım atabilir (@fig:wmet-lamplighter).

::: definition def:wmet-lamplighter (Lambacı grubu)
Bu ikililerin kümesine, $\triangle$ simetrik fark olmak üzere $(A, p)(B, q) = (A \mathbin{\triangle} (B + p), p + q)$ çarpımıyla birlikte, **lambacı grubu** (lamplighter group) denir ve bu grup $L_2$ ile gösterilir. Üreteçleri $a = (\{0\}, 0)$ ve $t = (\varnothing, 1)$ elemanlarıdır.
:::

Sağdan $a$ ile çarpmak $p$'deki lambanın durumunu değiştirir, sağdan $t$ ile çarpmak adamı $p$'den $p + 1$'e götürür. Demek ki $L_2$, $\bigoplus_{\mathbb{Z}} \mathbb{Z}/2$ ile $\mathbb{Z}$'nin bir yarı direkt çarpımıdır ve $\mathbb{Z}/2 \wr \mathbb{Z}$ diye de yazılır. $a_i = t^i a t^{-i} = (\{i\}, 0)$ elemanlarının her biri bir lambanın durumunu değiştirir. Bu elemanlar birbirleriyle değişmelidir ve mertebeleri $2$'dir. $a^2$ ve $[a_i, a_j]$ bağıntı sözcükleri $L_2$'nin bir sunumunu verir: bunlarla her kelime, farklı $a_i$'lerin bir çarpımı ile $t$'nin bir kuvveti biçiminde sıralanabilir.

::: proposition prop:wmet-lamplighter-length (Lambacı grubunda uzunluk)
$g = (A, p)$ olsun; $l \le 0$ ve $r \ge 0$ da $A \cup \{ 0, p \}$ kümesinin en küçük ve en büyük elemanı olsun. O zaman şu geçerlidir:
$$ |g| = |A| + (r - l) + \min \left( |l| + r - p , \ r + p - l \right) . $$ {#eq:wmet-lamplighter-length}
:::

::: proof
$g$ için $a$ ve $t$ ile yazılan bir kelime, adamın $0$'dan $p$'ye bir yürüyüşünü betimler. Adam $A$'daki her lambanın durumunu en az bir kez değiştirir, bu yüzden en az $|A|$ tane $a^{\pm 1}$ harfi vardır ve yürüyüş $l$ ile $r$'ye uğrar. Önce $l$'ye uğrarsa en az $|l| + (r - l) + (r - p)$ adımı, önce $r$'ye uğrarsa en az $r + (r - l) + (p - l)$ adımı vardır. Bu, $|g|$'nin en az sağ taraf kadar olduğunu ispatlar. Öbür yön için $0 \to l \to r \to p$ ve $0 \to r \to l \to p$ yürüyüşlerinden kısa olanını alın. Bu yürüyüş $A$'nın her noktasından geçer ve adam $A$'daki her lambanın durumunu oraya ilk uğrayışında değiştirir.
:::

::: figure fig:wmet-lamplighter {fig=g17-wmet-lamplighter width=0.95}
Lambacı grubunun $(\{ -2, 3 \}, 1)$ elemanı: $-2$ ve $3$'teki lambalar yanar ve adam $1$'de durur. Önce sola giden yürüyüşün $9$ adımı, önce sağa giden yürüyüşün $11$ adımı vardır. Demek ki uzunluk, @eq:wmet-lamplighter-length gereğince $2 + 5 + \min(4, 6) = 11$ olur.
:::

## İkiye katlayan bir grup

::: definition def:wmet-bs (Baumslag-Solitar grupları)
$m, n \ne 0$ tam sayıları için $\langle a, t \mid t a^m t^{-1} = a^n \rangle$ grubuna **Baumslag-Solitar grubu** (Baumslag-Solitar group) denir ve bu grup $BS(m, n)$ ile gösterilir.
:::

Burada, bağıntısı $tat^{-1} = a^2$ olan $BS(1, 2)$ grubunu alıyoruz. $t$ ile eşlenik almak $a$'nın üssünü iki katına çıkarır. Buna göre $t^nat^{-n} = a^{2^n}$ olur ve bu elemanın uzunluğu en çok $2n + 1$'dir.

::: proposition prop:wmet-bs-normal (BS(1, 2) grubunda normal biçim)
$a$'yı $u \mapsto u + 1$ dönüşümüne ve $t$'yi $u \mapsto 2u$ dönüşümüne göndermek, $BS(1, 2)$ grubundan, $\mathbb{R}$'nin $u \mapsto 2^k u + d$ dönüşümlerinin ($k \in \mathbb{Z}$ ve $d \in \mathbb{Z}[\frac12]$) grubuna bir izomorfizma verir. Dönüşümü $u \mapsto 2^k u + d$ olan eleman, $m = 2^i d \in \mathbb{Z}$ koşulunu sağlayan her $i \ge \max(0, -k)$ için $t^{-i} a^m t^{i+k}$ elemanıdır.
:::

::: proof
İki dönüşüm bağıntıyı sağlar: $2(\frac{u}{2} + 1) = u + 2$. Bu yüzden @thm:pres-dyck gereğince bir $\varphi$ homomorfizması verirler. Bağıntı $ta = a^2t$ ve $at^{-1} = t^{-1}a^2$ eşitliklerini, $a^{-1}$ için de aynılarını verir. Bu kurallarla bir kelimedeki her $t^{-1}$'i sola, her $t$'yi sağa taşıyabiliriz. Demek ki her eleman, $i, j \ge 0$ olmak üzere $t^{-i}a^mt^j$ biçimindedir. Dönüşümü $u \mapsto 2^{j-i}u + 2^{-i}m$ olur. Bu özdeşlik dönüşümüyse $m = 0$ ve $i = j$ olur, bu yüzden eleman $1$'dir ve $\varphi$ birebirdir. Verilen $k$ ve $d$ için, önermedeki gibi her $i$ bu dönüşümü verir, bu yüzden $\varphi$ örtendir.
:::

Özel olarak $a$'nın mertebesi sonsuzdur ve $\langle a \rangle$ bozulmuştur: $\Delta(2n + 1) \ge 2^n$. Bir resim için, dönüşümü $u \mapsto 2^ku + d$ olan elemanı bir doğrunun $d$ noktasının üzerinde $k$ yüksekliğine koyun. Bir $a$ ayrıtı $2^k$ kadar sağa, bir $t$ ayrıtı $1$ kadar yukarı gider. Bağıntı sözcüğü, üstünde bir, altında iki $a$ ayrıtı olan bir tuğlayı sınırlar. $d \in 2^k\mathbb{Z}$ olan elemanlar tuğlalardan bir tabaka oluşturur (@fig:wmet-bs). Cayley kompleksinin bütününde her yatay doğrudan yukarı iki tabaka çıkar ve bunların her biri köşelerden birer atlayarak geçer; bu yüzden kompleks böyle tabakalardan oluşan bir ağaçtır.

::: figure fig:wmet-bs {fig=g17-wmet-bs width=0.95}
$BS(1, 2)$ grubunun Cayley çizgesinin bir tabakasından bir parça. Ayrıtlar $g$'den $ga$'ya, sağa doğru, ve $g$'den $gt$'ye, yukarı doğru gider. $u \mapsto 2^ku + d$ elemanı $d$'nin üzerinde $k$ yüksekliğindedir. Kalın yol $t^4 a t^{-4}$ diye okunur ve $1$'den $a^{16}$'ya $9$ adımda gider. En alttaki doğru boyunca yol $16$ adımdır.
:::

::: check chk:wmet-gallery
1. Heisenberg grubunda $x^2 y x^{-2} y^{-1}$ elemanını hesaplayın.
2. Lambacı grubunun $(\{ 1, 4 \}, 0)$ elemanının uzunluğunu bulun.
3. $t^{-1}at$ elemanına $BS(1, 2)$ içinde hangi dönüşüm karşılık gelir?
4. $\langle t \rangle$, $BS(1, 2)$ içinde bozulmuş mudur?
:::
