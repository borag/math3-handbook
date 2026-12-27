---
title: "Çarpımsal grup"
source: content/T5-local-fields/02-completions/07-lcmp-units.md
source_hash: "f111f3d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir yerel üretecin kuvvetleri ve birimler

$K$'nin bir ayrık değerlemesi olsun ve $U_K = \mathcal{O}_K^\times$ birimler grubu, yani $\lvert x \rvert = 1$ olan $x$'ler olsun. $n \geq 1$ için şunu koyun:
$$ U_K^{(n)} = 1 + \pi^n\mathcal{O}_K , \qquad U_K^{(0)} = U_K . $$ {#eq:lcmp-unit-groups}
Bu kümeler $U_K$'nin alt gruplarıdır: $\lvert x - 1 \rvert \leq \lvert \pi \rvert^n$ ve $\lvert y - 1 \rvert \leq \lvert \pi \rvert^n$ ise $xy - 1 = x(y - 1) + (x - 1)$ ve $x^{-1} - 1 = -x^{-1}(x - 1)$ için aynı sınır geçerlidir. $K^\times$ bir topolojik gruptur, çünkü
$$ \bigl\lvert x^{-1} - y^{-1} \bigr\rvert = \frac{\lvert x - y \rvert}{\lvert x \rvert \lvert y \rvert} $$ {#eq:lcmp-inverse-distance}
eşitliği tersin sürekli olduğunu gösterir. $U_K^{(n)}$ diskleri, 1'in komşuluklarının bir tabanıdır.

::: proposition prop:lcmp-units ($K^\times$'in yapısı) {lean="none: the proof is long and is left to a later pass"}
$K$'nin, yerel üreteci $\pi$ olan bir ayrık değerlemesi olsun.

1. $\mathbb{Z} \times U_K \to K^\times$, $(n, u) \mapsto \pi^nu$ dönüşümü, $\mathbb{Z}$ ayrık olmak üzere, topolojik grupların bir izomorfizmasıdır.
2. $U_K$, $K$'de açık ve kapalıdır, her $U_K^{(n)}$ de öyledir.
3. $K$ bir yerel cisimse $U_K$ ve bütün $U_K^{(n)}$'ler kompakttır, $U_K^{(n)}$'nin $U_K$'deki indeksi sonludur ve $K^\times$ yerel kompakttır.
:::

::: proof
1. Her $x \in K^\times$, $n = v_K(x)$ ve $u = x\pi^{-n} \in U_K$ ile $\pi^nu$'dur ve $n$ ile $u$, $x$ tarafından belirlenir. Dönüşüm sürekli bir homomorfizmadır. Tersi süreklidir, çünkü $v_K$, $\lvert y - x \rvert < \lvert x \rvert$ olan $y$'lerin diski üzerinde sabittir.

2. $U_K$, $a \notin \mathfrak{m}_K$ olan açık $a + \mathfrak{m}_K$ sınıflarının birleşimidir ve kapalı olan $\lvert x \rvert = 1$ kümesidir. $n \geq 1$ için $U_K^{(n)}$ kümesi bir disktir.

3. Bu kümeler $\mathcal{O}_K$ kompakt uzayında kapalıdır. $U_K^{(n)}$'nin yan kümeleri, $U_K$'nin ayrık kümelerden oluşan açık bir örtüsüdür, dolayısıyla sonlu sayıdadırlar. $\pi^nU_K$ kümeleri açık ve kompakttır ve $K^\times$'i örter.
:::

@fig:lcmp-units, $K^\times$'i dairesel halkaların bir dizisi olarak çizer. Her dairesel halka $U_K$'nin bir kopyasıdır ve $U_K$'nin $\pi$ modülünde $q - 1$ sınıfı vardır. İzomorfizma $\pi$'nin seçimine bağlıdır ve hiçbir seçim ötekilerden daha iyi değildir.

::: figure fig:lcmp-units {fig=t5-lcmp-units width=0.95}
(a) $K = \mathbb{Q}_5$ için $K^\times$ grubu, $n = -1, 0, 1, 2$ için $v_K(x) = n$ dairesel halkalarının birleşimi olarak. Dairesel halkalar içeride ve dışarıda sürer. (b) $v_K(x) = 0$ dairesel halkası $U_K$'dir. 5 modülünde 1, 2, 3, 4 olmak üzere dört sınıfı vardır. 1'in sınıfı $U_K^{(1)}$'dir ve 25 modülünde 1, 6, 11, 16, 21 olmak üzere beş sınıfı vardır.
:::

::: example ex:lcmp-unit-index ($\mathbb{Q}_5$'in 25 modülünde birimleri)
50 sayısı $5^2 \cdot 2$'dir ve $-\frac{3}{10} = 5^{-1} \cdot (-\frac32)$'dir. Birimlerin 25 modülündeki sınıfları, 5 ile aralarında asal olan tam sayıların $25 - 5 = 20$ sınıfıdır. Demek ki $U_K^{(2)}$'nin $U_K$'deki indeksi 20'dir. $-\frac32$ birimi 11'in sınıfındadır, çünkü $2 \cdot 11 = 22 \equiv -3 \pmod{25}$'tir.
:::

## Açık ve kapalı alt gruplar

Sınıf cismi teorisi, $K^\times$'in sonlu indeksli alt gruplarını soracaktır. Topoloji onları ayırır.

::: lemma lem:lcmp-open-subgroups (Açık alt gruplar ve kapalı alt gruplar)
$G$ bir topolojik grup ve $H$ bir alt grup olsun.

1. $H$ açıksa $H$ kapalıdır. Ayrıca $G$ kompaktsa $H$'nin indeksi sonludur.
2. $H$ kapalıysa ve indeksi sonluysa $H$ açıktır.
:::

::: proof
$gH$ yan kümeleri, $g$ ile çarpma yoluyla $H$'ye homeomorftur. $H$'nin tümleyeni öteki yan kümelerin birleşimidir. $H$ açıksa bu birleşim açıktır, dolayısıyla $H$ kapalıdır. $G$ kompaktsa yan kümelerden oluşan açık örtünün yalnızca sonlu sayıda üyesi vardır. $H$ kapalı ve indeksi sonluysa tümleyen, kapalı kümelerin sonlu bir birleşimidir, dolayısıyla kapalıdır.
:::

::: lean lem:lcmp-open-subgroups
:::

Demek ki $K^\times$'in açık bir $H$ alt grubu bir $U_K^{(n)}$ içerir ve $\pi^n$ modülünde bir hesap, bir birimin $H$'de olup olmadığına karar verir. Örneğin $\mathbb{Q}_2^\times$'teki karelerin indeksi 8'dir ve bunlar $U_K^{(3)}$'ü, yani 8 modülünde 1 olan birimleri içerir (@prop:padl-squares).

::: example ex:lcmp-squares-char-two (Karakteristik 2'de kareler)
$K = \mathbb{F}_2((t))$ olsun. Karakteristik 2'de $(\sum a_it^i)^2 = \sum a_it^{2i}$'dir. Demek ki kareler, yalnızca $t$'nin çift kuvvetlerinin geçtiği serilerdir. Bunların kümesi kapalıdır. $1 + t^{2n + 1}$ birimi bir kare değildir ve $n \to \infty$ için 1'e gider. Demek ki $K^\times$'teki karelerin grubu açık değildir. Lemma gereğince indeksi sonsuzdur. $\mathbb{Q}_2$'de indeks 8'dir.
:::

::: pitfall pit:lcmp-finite-index (Açık olmayan, sonlu indeksli bir alt grup)
@lem:lcmp-open-subgroups lemmasının 2. maddesinde “kapalı” sözü gereklidir. $K = \mathbb{F}_2((t))$ ve $V$, sonlu sayıda terimi olan serilerin kümesi, yani $\mathbb{F}_2$ üzerindeki $K$ vektör uzayının bir alt uzayı olsun. $V \neq K$ olduğundan $V$ üzerinde 0 olan ve $K$ üzerinde özdeş olarak 0 olmayan bir $\lambda \colon K \to \mathbb{F}_2$ doğrusal dönüşümü vardır: $V$'nin bir tabanını $K$'nin bir tabanına genişletin. $\lambda$'nın çekirdeği, $K$'nin toplamsal grubunun indeksi 2 olan bir alt grubudur. Yoğun $V$ kümesini içerir, dolayısıyla kapalı değildir.
:::

::: check chk:lcmp-units
1. $\mathbb{Q}_3$'te $\frac{18}{25}$'i $\pi = 3$ için ve $\pi = -3$ için $\pi^nu$ olarak yazın.
2. Kalan sınıfı cisminde $q$ eleman olan bir yerel cisim için $U_K^{(1)}$'in $U_K$'deki indeksi nedir?
3. $\mathbb{Q}_5^\times$'in $\{5^n : n \in \mathbb{Z}\}$ alt grubu kapalı mıdır? Açık mıdır?
:::
