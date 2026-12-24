---
title: Hangi gruplar amenabldır?
source: content/G17-geometric-group-theory/07-amenability/05-amen-closure.md
source_hash: "29a191aa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir grubu sonlu kümelerle test etmek için grubun iyi bir resmine ihtiyacımız vardır. Ölçülerle ise eski amenabl gruplardan yenilerini hiçbir resim olmadan kurabiliriz.

::: theorem thm:amen-closure (Kapanış özellikleri)
$G$ bir grup olsun.

1. $G$ amenabl ise $G$'nin her $H$ alt grubu amenabldır.
2. $G$ amenabl ve $N$ bir normal alt grup ise $G/N$ amenabldır.
3. $N$ bir normal alt grup ise ve $N$ ile $G/N$ amenabl ise $G$ amenabldır.
4. $G$, herhangi ikisi bir üçüncüsünün içinde kalan amenabl alt grupların birleşimi olsun. O zaman $G$ amenabldır.
:::

::: proof
Madde 1 ve 2'de $\mu$, $G$ üzerinde değişmez bir ölçü olsun.

*1.* Her $Hx$ yan kümesinde bir elemanı olan bir $R$ kümesi seçin. Böylece $G$'nin her elemanı $yr$ biçimindedir ve buradaki $y \in H$ ile $r \in R$ biriciktir. $A \subseteq H$ için $\nu(A) = \mu(AR)$ koyun. Ayrık $A, A' \subseteq H$ kümeleri için $AR$ ve $A'R$ kümeleri de ayrıktır. Ayrıca $HR = G$ ve $(hA)R = h(AR)$ olur. Demek ki $\nu$, $H$ üzerinde değişmez bir ölçüdür.

*2.* $\pi \colon G \to G/N$ izdüşüm olsun. O zaman $\nu(B) = \mu(\pi^{-1}(B))$, $G/N$ üzerinde değişmez bir ölçüdür, çünkü $\pi^{-1}(\pi(g)B) = g\pi^{-1}(B)$ olur.

*3.* $\nu$ ve $\lambda$, sırasıyla $N$ ve $G/N$ üzerinde değişmez ölçüler olsun. $A \subseteq G$ ve $g \in G$ için $f_A(g) = \nu(g^{-1}A \cap N)$ koyun. Bu, $gN$ yan kümesinin $A$ tarafından doldurulan kısmıdır. $n \in N$ için $(gn)^{-1}A \cap N = n^{-1}(g^{-1}A \cap N)$ olur, bu yüzden $f_A(gn) = f_A(g)$ olur. Dolayısıyla $f_A$, $G/N$ üzerinde sınırlı bir fonksiyondur ve şunu tanımlarız:
$$ \mu(A) = \int_{G/N} f_A \, d\lambda . $$ {#eq:amen-extension}
$A$ ve $A'$ ayrık ise $f_{A \cup A'} = f_A + f_{A'}$ olur, bu yüzden $\mu$ toplamsaldır. $f_G = 1$ eşitliği de $\mu(G) = 1$ verir. $u \in G$ için $f_{uA}(g) = \nu(g^{-1}uA \cap N) = f_A(u^{-1}g)$ olur. @lem:amen-integral gereğince bu fonksiyonun $G/N$ üzerindeki integrali $f_A$'nın integraliyle aynıdır. Demek ki $\mu(uA) = \mu(A)$ olur.

*4.* $K$, $G$'nin sonlu üreteçli bir alt grubu olsun. Üreteçlerinin her biri verilen alt gruplardan birinin içindedir, bu yüzden hepsi ortak bir alt grubun içindedir. Madde 1 gereğince $K$ grubu amenabldır. Şimdi @prop:amen-local sonucunu kullanın.
:::

::: corollary cor:amen-solvable (Çözülebilir gruplar)
Her çözülebilir grup amenabldır. Daha genel olarak, sonlu indeksli çözülebilir bir alt grubu olan bir grup amenabldır.
:::

::: proof
Sonlu üreteçli değişmeli bir grubun büyümesi polinom büyümedir, bu yüzden bu grup amenabldır (@prop:amen-growth). @prop:amen-local gereğince her değişmeli grup amenabldır. Çözülebilir bir grubun öyle bir $G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = 1$ serisi vardır ki her $G_{i+1}$, $G_i$ içinde normaldir ve bölüm değişmelidir (@def:solv-solvable). @thm:amen-closure içindeki madde 3 ile $G_n$'den $G_0$'a kadar çıkın.

$H$, $G$'nin sonlu indeksli çözülebilir bir alt grubu olsun. $gHg^{-1}$ eşleniklerinin $N$ kesişimi normaldir ve sonlu sayıda eşlenik olduğu için indeksi sonludur. $H$'nin bir alt grubu olarak çözülebilirdir (@thm:solv-closure). Sonlu $G/N$ grubu amenabldır, bu yüzden $G$ de amenabldır.
:::

::: corollary cor:amen-free-subgroup (Serbest alt gruplar)
Rankı $2$ olan serbest bir alt grubu bulunan bir grup amenabl değildir.
:::

::: proof
Aksi hâlde @thm:amen-closure içindeki madde 1 gereğince $F_2$ amenabl olurdu, ama $F_2$ için $h = 2$ olur (@ex:amen-first).
:::

::: example ex:amen-list (Bildiğimiz gruplar)
$L_2$ lambacı grubu ve $BS(1, 2)$ çözülebilirdir, bu yüzden amenabldır. $L_2$ için kümeleri gördük, $BS(1, 2)$ için kümeleri @exr:amen-solvable-sets alıştırmasında bulursunuz. Bu grupların büyümesi üsteldir. $SL(2, \mathbb{Z})$ grubunun rankı $2$ olan serbest bir alt grubu vardır (@ex:hypg-sanov), bu yüzden bu grup amenabl değildir. Aynısı, sonsuz olan ve $\mathbb{Z}$'yi sonlu indeksli bir alt grup olarak içermeyen her hiperbolik grup için geçerlidir (@thm:hypg-free-subgroup). Bir örnek, cinsi en az $2$ olan kapalı bir yüzeyin temel grubudur.
:::

## Elemanter gruplar

En basit amenabl gruplardan başlar ve yalnızca bu dört işlemi kullanırsak hangi grupları elde ederiz?

::: definition def:amen-elementary (Elemanter amenabl grup)
Bir gruplar sınıfı, üyeleriyle birlikte onlara izomorf bütün grupları, üyelerin bütün alt gruplarını, bölümlerini ve genişlemelerini ve üyelerin @thm:amen-closure içindeki madde 4'teki gibi bütün birleşimlerini içeriyorsa bu sınıfa kapalı deyin. Bütün sonlu grupları ve bütün değişmeli grupları içeren her kapalı sınıfa ait olan bir gruba **elemanter amenabl grup** (elementary amenable group) denir.
:::

Amenabl gruplar böyle bir sınıf oluşturur, bu yüzden her elemanter amenabl grup amenabldır. Çözülebilir gruplar elemanter amenabldır. Her amenabl grup elemanter amenabl mıdır? Day 1957'de bunun bilinmediğini belirtti [@day1957]. Cevap hayırdır: Grigorchuk grubu $\mathfrak{G}$, büyümesi nedeniyle amenabldır. Ama her elemanının mertebesi sonlu olan sonlu üreteçli bir elemanter amenabl grup sonludur ve $\mathfrak{G}$ bu türden sonsuz bir gruptur (@thm:grow-grigorchuk). İspat @exr:amen-chou alıştırmasındadır. @fig:amen-map sınıfları sıraya koyar.

::: figure fig:amen-map {fig=g17-amen-map width=1.0}
Sonlu üreteçli grupların sınıfları. Her biri bir sonrakinin içindedir ve her biri için bir önceki sınıfta olmayan bir örnek verilmiştir. Çizginin sağındaki gruplar amenabl değildir. Bunlardan bildiklerimizin çoğunun rankı $2$ olan serbest bir alt grubu vardır ve Kısım 7.8'de böyle bir alt grubu olmayan bazıları yer alır. $A_5 \wr \mathbb{Z}$ grubu, lambaları $\mathbb{Z}/2$ yerine $A_5$ içinde olan lambacı grubudur. $B(2, 665)$ ise Kısım 7.8'deki bir Adian grubudur.
:::

::: check chk:amen-closure
1. $\mathbb{N}$'nin yalnızca sonlu sayıda sayıyı hareket ettiren bütün permütasyonlarının grubu amenabl mıdır? Sonlu üreteçli midir?
2. $G$, hiçbiri amenabl olmayan grupların artan bir dizisinin birleşimi olsun. $G$ her zaman amenabl olmayan bir grup mudur?
3. Teoremin 3. maddesinde $G = \mathbb{Z}$ ve $N = 2\mathbb{Z}$ olsun. @eq:amen-extension, $4$'ün katları kümesi için hangi ölçüyü verir?
:::
