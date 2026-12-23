---
title: Sonlu izometri grupları
source: content/G2-classical-geometry/03-space-isometries/06-isp-finite-o3.md
source_hash: "606a4435"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir küpün tam simetri grubunun $48$ elemanı vardır. Bu, $24$ dönmenin iki katıdır ve grup yansımaları ile noktaya göre yansıma $-I$ elemanını içerir. Bu kısımda $O(3)$ grubunun bütün sonlu alt gruplarını buluyoruz. Her biri, @thm:isp-finite-so3 içindeki dönme gruplarının birinden ya da ikisinden kurulur.

Uzayın izometrilerinden oluşan sonlu bir $G$ grubu bir noktayı sabit tutar. $\{g(x) : g \in G\}$ yörüngesinin ağırlık merkezi sabittir, çünkü her $g$ yörüngeyi permüte eder ve bir izometri afindir. Bu noktayı $0$'a taşıyın. O zaman $G$, $O(3)$ grubunun bir alt grubudur.

::: lemma lem:isp-index-two (Yön koruyan kısım)
$G$, $O(3)$ grubunun bir alt grubu olsun ve $H = G \cap SO(3)$ olsun. O zaman $H = G$ olur ya da $H$, $G$ içinde $2$ indeksli bir alt gruptur.
:::

::: proof
Determinant, çekirdeği $H$ olan bir $G \to \{1, -1\}$ homomorfizmasıdır. Görüntüsünün bir ya da iki elemanı vardır, bu yüzden $[G : H]$ değeri $1$ ya da $2$'dir.
:::

::: lean lem:isp-index-two
:::

Noktaya göre yansıma $-I$ her matrisle değişmelidir ve determinantı $-1$'dir. $G$ grubunun yapısını o belirler.

::: theorem thm:isp-finite-o3 (O(3) grubunun sonlu alt grupları) {lean="none: the proof is long and is left to a later pass"}
$G$, $O(3)$ grubunun sonlu bir alt grubu olsun ve $H = G \cap SO(3)$ olsun. O zaman şunlardan tam olarak biri geçerlidir.

1. $G = H$ olur, yani $G$, $SO(3)$ grubunun sonlu bir alt grubudur.
2. $-I$ elemanı $G$ içindedir ve $G = H \cup (-H)$ olur. Bu grup $H \times \{\pm 1\}$ ile izomorftur.
3. $-I$ elemanı $G$ içinde değildir ve $G \ne H$ olur. O zaman $K = H \cup (-(G \setminus H))$, $SO(3)$ grubunun sonlu bir alt grubudur, $H$ bu grupta $2$ indeksli bir alt gruptur ve $G = H \cup (-(K \setminus H))$ olur.

Tersine, $SO(3)$ içindeki her sonlu $H$ için ve $H$ alt grubunu $2$ indeksli olarak içeren $SO(3)$ içindeki her sonlu $K$ için, 2. ve 3. maddelerdeki kümeler gruptur.
:::

::: proof
$G \ne H$ olsun. $-I$ elemanı $G$ içindeyse $G$ grubunun yön değiştiren elemanları $H$ içindeki $h$ için $-h$ biçimindedir, çünkü yön değiştiren her $g$ için $-g$ yön korur. Yani $G = H \cup (-H)$ olur. $H \times \{\pm 1\}$ kümesinden giden $(h, \varepsilon) \mapsto \varepsilon h$ dönüşümü bir homomorfizmadır, çünkü $-I$ her matrisle değişmelidir. Bu dönüşüm aynı zamanda birebir örtendir.

$-I$ elemanı $G$ içinde değilse $\pi(g) = (\det g)\, g$ olsun. Bu dönüşüm bir $G \to SO(3)$ homomorfizmasıdır, çünkü $\det(gh) = \det g \det h$ eşitliği geçerlidir ve skalerler matrislerle değişmelidir. Çekirdeği, $(\det g) g = I$ koşulunu sağlayan $g$ elemanlarından oluşur. Bunlar $g = I$ ya da $g = -I$ olanlardır ve $-I$ elemanı $G$ içinde değildir. Böylece $\pi$ birebirdir ve görüntüsü $K$ olur. O zaman $K \cong G$ olur ve $H = \pi(H)$, $K$ içinde $2$ indeksli bir alt gruptur. $G$ içinde yön değiştiren bir $g$, $K \setminus H$ içindeki $\pi(g)$ ile $-\pi(g)$ biçimindedir.

Karşıtı için $H \cup (-H)$ çarpma altında kapalıdır, çünkü $-I$ her matrisle değişmelidir. Madde 3 durumunda, $H$ üzerinde $k \mapsto k$ ve $K \setminus H$ üzerinde $k \mapsto -k$ olan dönüşüm, $\chi$ bir $K \to K/H \cong \{\pm 1\}$ homomorfizması olmak üzere $k \mapsto \chi(k)\, k$ homomorfizmasıdır. Görüntüsü $H \cup (-(K \setminus H))$ olduğundan bu küme bir gruptur.
:::

Madde 3'teki grubu $M(K, H)$ ile gösteririz; buna $K$ içinde $H$ ile kurulan **karma grup** (mixed group) denir. $2$ indeksli $H$ ile $(K, H)$ ikilileri @thm:isp-finite-so3 teoreminden gelir. $C_{2n}$, $D_n$ ve $D_{2n}$ gruplarının $2$ indeksli alt grupları sırasıyla $C_n$, $C_n$ ve $D_n$'dir. $\mathcal{O} \cong S_4$ sekizyüzlü grubunun $\mathcal{T} \cong A_4$ alt grubu vardır. $\mathcal{T}$ ve $\mathcal{I}$ gruplarının $2$ indeksli alt grubu yoktur. $A_4$ içinde $2$ indeksli bir alt grubun mertebesi $6$ olurdu ve $A_4$ grubunda böyle bir alt grup yoktur. $A_5$ grubu basittir. Böylece $O(3)$ grubunun sonlu alt grupları, eşleniklik farkıyla şu tiplere ayrılır.

| Tür | Tipler |
|---|---|
| dönmeler | $C_n$, $D_n$, $\mathcal{T}$, $\mathcal{O}$, $\mathcal{I}$ |
| $-I$ ile | $C_n \times \{\pm I\}$, $D_n \times \{\pm I\}$, $\mathcal{T} \times \{\pm I\}$, $\mathcal{O} \times \{\pm I\}$, $\mathcal{I} \times \{\pm I\}$ |
| karma | $M(C_{2n}, C_n)$, $M(D_n, C_n)$, $M(D_{2n}, D_n)$, $M(\mathcal{O}, \mathcal{T})$ |

Bu, $n$ parametreli $7$ aile ve $7$ grup daha verir. Küçük $n$ için bazı tipler birbirine eşit olur. Kimyacılar ve kristalograflar bu gruplara nokta grupları der. Bir kristalde yalnızca $n = 1, 2, 3, 4, 6$ olabilir. Bölüm 4 bunu düzlem için gösterir ve Hermann Weyl bu grupların kristallerde nasıl ortaya çıktığını açıklar [@weyl1952].

::: example ex:isp-full-tetrahedral
$\mathcal{T}_d$, @thm:isp-tetrahedral içindeki $v_1, \ldots, v_4$ köşeli dörtyüzlünün tam simetri grubu olsun. Dörtyüzlü $-I$ ile kendisine gönderilmez, çünkü $-v_1 = (-1, -1, -1)$ bir köşe değildir. $x = y$ düzlemine göre $\sigma$ yansıması $v_1$ ve $v_4$ köşelerini sabit tutar, $v_2$ ve $v_3$ köşelerinin ise yerini değiştirir. Bu yüzden $\mathcal{T}_d \ne \mathcal{T}$ olur ve $\mathcal{T}_d$ karma türdendir. Koordinatlarda $\sigma(x, y, z) = (y, x, z)$ olduğundan $-\sigma(x, y, z) = (-y, -x, -z)$ olur. Bu, $(1, -1, 0)$ noktasından geçen doğru etrafındaki yarım dönüştür ve $\mathcal{O} \setminus \mathcal{T}$ kümesinin bir elemanıdır. Dolayısıyla $K = \mathcal{O}$ olur ve $\mathcal{T}_d = M(\mathcal{O}, \mathcal{T})$ grubunun $24$ elemanı vardır.

$\mathcal{T}_d$ grubu dört köşe üzerinde, daha önceki gibi sadık biçimde etki eder. Bir ayrıtı ve karşıdaki ayrıtın orta noktasını içeren altı düzleme göre yansımalar altı transpozisyonu verir ve bunlar $S_4$ grubunu üretir. Yani $\mathcal{T}_d \cong S_4$ olur. Soyut $S_4$ grubu nokta grupları arasında iki kez görünür: $\mathcal{O}$ olarak ve $\mathcal{T}_d$ olarak. İkisi uzay üzerinde farklı biçimlerde etki eder. $\mathcal{O}$ içinde mertebesi $2$ olan hiçbir eleman bir düzlemi sabit tutmaz, $\mathcal{T}_d$ içinde ise altı eleman tutar.
:::

::: check chk:isp-finite-o3
1. $\{I, -I\}$ grubu hangi tiptedir?
2. Üç farklı ayrıtı olan bir kutunun grubu $-I$ elemanını içerir. Tipi ve mertebesi nedir?
3. $\mathcal{I} \times \{\pm I\}$ grubu neden $S_5$ ile izomorf değildir? (İpucu: merkezini bulun.)
:::
