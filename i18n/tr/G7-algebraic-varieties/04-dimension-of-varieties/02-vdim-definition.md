---
title: "Bir varyetenin boyutu"
source: content/G7-algebraic-varieties/04-dimension-of-varieties/02-vdim-definition.md
source_hash: "dfdd91d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İndirgenemez kümelerin zincirleri

Boyutu $n$ olan bir vektör uzayında alt uzayların en uzun zincirlerinden biri bir nokta, bir doğru, bir düzlem diye sürer ve bunun $n$ kesin adımı vardır. Varyeteler için alt uzayların yerine indirgenemez kapalı kümeler alırız (@fig:vdim-chain).

::: definition def:vdim-dimension (Bir varyetenin boyutu)
$X$ afin, projektif ya da kuazi projektif, boş olmayan bir varyete olsun. $X$'in indirgenemez kapalı alt kümelerinin bir
$$ Z_0 \subsetneq Z_1 \subsetneq \dots \subsetneq Z_r $$ {#eq:vdim-chain}
zincirinin bulunduğu en büyük $r$ sayısına $X$ **varyetenin boyutu** (dimension of a variety) denir. $\dim X = r$ yazarız ve $\dim \emptyset = -1$ koyarız. $X$'in bütün indirgenemez bileşenlerinin boyutu aynı $r$ sayısı ise $X$'in **saf boyut**u (pure dimension) $r$'dir.
:::

::: lean def:vdim-dimension
:::

Saf boyutu $1$ olan bir varyete bir *eğri*, saf boyutu $2$ olan bir varyete bir *yüzeydir*. İndirgenemez bir $X$ varyetesinin kapalı bir $Y$ alt kümesi için $\dim X - \dim Y$ sayısı, $Y$'nin $X$ içindeki *koboyutudur*.

::: figure fig:vdim-chain {fig=g7-vdim-chain width=0.75}
$\mathbb{A}^3$ içinde uzunluğu $3$ olan bir zincir: bir eğri üzerinde bir nokta, bir yüzey üzerinde o eğri, uzayda o yüzey. Dört kümenin dördü de indirgenemezdir.
:::

Zincirlerin uzunluklarının sınırlı olduğunu ya da inceltilemeyen bir zincirin en uzunlardan biri olduğunu henüz bilmiyoruz. Önce iki olgu gelir.

- $X$ içindeki indirgenemez bir kapalı küme, $X$'in bir bileşeninin içindedir. Demek ki $\dim X$, bileşenlerin boyutlarının en büyüğüdür.
- Noktalar kapalı olduğundan, boyutu $0$ olan indirgenemez bir varyete tek bir noktadır. Demek ki $\dim X = 0$, $X$'in sonlu olduğu ve boş olmadığı anlamına gelir.

$\mathbb{A}^1$ üzerinde kapalı kümeler doğru ve sonlu kümelerdir. Demek ki $\dim \mathbb{A}^1 = 1$'dir. Düzlem için @prop:avar-plane-closed önermesini kullanabilirdik. Daha çok değişken için cebir gerekir.

## Aşkınlık derecesi

$X$ afin ise $X$'in indirgenemez kapalı alt kümeleri $k[X]$'in asal ideallerine karşılık gelir ve sıra tersine döner (@thm:avar-dictionary). Demek ki $\dim X$, $k[X]$ halkasının [[krull-dimension|Krull boyutudur]].

::: theorem thm:vdim-trdeg (Boyut ve fonksiyon cismi) {lean="none: Mathlib has the Krull dimension and the transcendence degree, but no function field of a quasi-projective variety that would connect them, and no catenary property of these chains"}
$X$ indirgenemez bir kuazi projektif varyete olsun.

1. $X$'in boyutu, fonksiyon cisminin aşkınlık derecesidir: $\dim X = \operatorname{trdeg}_k k(X)$.
2. $X$'in indirgenemez kapalı alt kümelerinin, hiçbir küme eklenemeyen her @eq:vdim-chain zincirinin uzunluğu $\dim X$'tir.
3. $X$'in boş olmayan bir açık alt kümesinin boyutu $X$'inkiyle aynıdır. Birasyonel indirgenemez varyetelerin boyutu aynıdır.
:::

::: proof
*Afin varyeteler.* $X$ afin olsun. O zaman $k[X]$, kesirler cismi $k(X)$ olan, $k$ üzerinde sonlu üreteçli bir tamlık bölgesidir. Bunun bütün maksimal asal ideal zincirlerinin uzunluğu $\operatorname{trdeg}_k k(X)$'tir (A7, @thm:nlst-dimension). Bu, 1 ve 2'yi ispatlar.

*$X$'ten bir afin açık kümeye.* $U \subseteq X$ açık olsun. $Z \subseteq X$ kapalı ve indirgenemez ise ve $U$ ile kesişiyorsa $Z \cap U$ indirgenemezdir ve $Z$ içinde yoğundur. Demek ki $Z$, $Z \cap U$'nun $X$ içindeki kapanışıdır. Tersine, $U$'nun indirgenemez kapalı bir $W$ alt kümesinin $\overline{W}$ kapanışı indirgenemezdir ve $\overline{W} \cap U = W$ olur. Bu nedenle $Z \mapsto Z \cap U$ bir birebir eşlemedir:
$$ \{ Z \subseteq X \text{ indirgenemez, kapalı}, \ Z \cap U \ne \emptyset \} \longrightarrow \{ W \subseteq U \text{ indirgenemez, kapalı} \} , $$ {#eq:vdim-open-chains}
ve kapsamaları iki yönde de korur.

*Genel durum.* $X$ içinde bir @eq:vdim-chain zinciri ele alın ve $Z_0$'ın bir noktasını içeren bir $U$ afin açık kümesi seçin (@prop:mrat-affine-basis). Bütün $Z_i$'ler $U$ ile kesişir, dolayısıyla $Z_i \cap U$'lar $U$ içinde aynı uzunlukta bir zincir oluşturur. Birinci zincire hiçbir şey eklenemiyorsa ikincisine de hiçbir şey eklenemez. Afin durum gereğince uzunluk en çok $\operatorname{trdeg}_k k(U)$'dur ve hiçbir şey eklenemiyorsa eşitlik geçerlidir. Şimdi $k(U) = k(X)$'tir (@prop:mrat-function-field). Bu, 1 ve 2'yi ispatlar. Açık alt kümelerin ve birasyonel varyetelerin fonksiyon cismi aynı olduğundan (@cor:mrat-birational) 3. madde 1'den çıkar.
:::

Aşkınlık derecesi, cebirsel bağımsız fonksiyonların en büyük sayısıdır. Demek ki boyut, serbestçe hareket edebilen koordinatların sayısıdır.

::: example ex:vdim-first-dimensions (İlk boyutlar)
1. $k(\mathbb{A}^n) = k(\mathbb{P}^n) = k(x_1, \dots, x_n)$'dir, dolayısıyla $\mathbb{A}^n$ ve $\mathbb{P}^n$'nin boyutu $n$'dir. $\dim W = d + 1$ olan bir $\mathbb{P}(W)$ doğrusal alt uzayı $\mathbb{P}^d$'ye izomorftur ve boyutu $d$'dir.
2. Burulmuş kübik $\mathbb{P}^1$'e izomorftur (@prop:mrat-veronese), dolayısıyla bir eğridir.
3. $\mathrm{GL}_n(k)$ grubu $\mathbb{A}^{n^2}$'nin boş olmayan bir açık alt kümesidir, dolayısıyla boyutu $n^2$'dir.
4. $V(xz, yz)$ varyetesinin boyutları $2$ ve $1$ olan bileşenleri vardır. Demek ki boyutu $2$'dir ve saf boyutu yoktur. $z \ne 0$ açık alt kümesinin boyutu $1$'dir.
:::

4\. madde bir uyarıdır. $X$ indirgenebilirse bir $U \subseteq X$ açık alt kümesinin boyutu, yalnızca $U$ en büyük boyutlu bir bileşenle kesişiyorsa $X$'inkiyle aynıdır. @eq:vdim-open-chains gereğince her durumda $\dim U \le \dim X$ olur. Projektif kapanış için böyle bir sorun yoktur. $\overline{X}$'in bileşenleri, afin $X$ varyetesinin bileşenlerinin kapanışlarıdır (@exr:pvar-closure-irreducible), dolayısıyla $\dim \overline{X} = \dim X$ olur.

$X$ indirgenemez ve $Y \subsetneq X$ kapalı ise $\dim Y < \dim X$ olur (@exr:vdim-proper-subset). Bunu sık sık kullanırız: aynı boyutta kapalı bir alt küme, kümenin tamamıdır.

## Çarpımlar ve koniler

::: proposition prop:vdim-product (Bir çarpımın boyutu) {lean="none: Mathlib has no product of quasi-projective varieties with its Zariski topology, so the dimension of a product has no statement there"}
$X$ ve $Y$ boş olmayan kuazi projektif varyeteler olsun. O zaman $\dim(X \times Y) = \dim X + \dim Y$ olur. $X$ ve $Y$ indirgenemez ise $X \times Y$ indirgenemezdir.
:::

::: proof
$X$ ve $Y$ indirgenemez olsun ve $W, W' \subseteq X \times Y$ açık olsun ve boş olmasın. O zaman bazı $U, U' \subseteq X$ ve $V, V' \subseteq Y$ afin açık kümeleri için $W$, $U \times V$ ile, $W'$ de $U' \times V'$ ile kesişir. $P = (U \cap U') \times (V \cap V')$ kümesi boş değildir ve $U \times V$ ile $U' \times V'$ kümelerinin ikisi içinde de açıktır. Bunlar @thm:avar-product gereğince indirgenemezdir. Demek ki $W \cap P$ ve $W' \cap P$, indirgenemez $P$ kümesinin boş olmayan açık alt kümeleridir ve kesişirler. Bu nedenle $X \times Y$ indirgenemezdir. Boyut formülü @exr:vdim-product alıştırmasıdır.
:::

::: lemma lem:vdim-cone (Koninin boyutu) {lean="none: Mathlib does not compare the Krull dimension of the Zariski topology on P^n with that of the affine cone in k^(n + 1)"}
$X \subseteq \mathbb{P}^n$ projektif bir varyete ve $C(X) \subseteq \mathbb{A}^{n + 1}$ onun afin konisi, yani $\{ 0 \}$ ile $X$'in noktalarına ait doğruların birleşimi olsun. O zaman $\dim C(X) = \dim X + 1$ olur.
:::

::: proof
$X = \emptyset$ için koni $\{ 0 \}$'dır ve iki taraf da $0$'dır. $X \ne \emptyset$ olsun. Bir projektif varyete ancak ve ancak konisi indirgenemezse indirgenemez olduğundan (@exr:pvar-irreducible-cone) $C(X)$'in bileşenleri, $X$'in bileşenleri üzerindeki konilerdir. Demek ki $X$'in indirgenemez olduğunu varsayabiliriz. Koordinatları, $X$'in $x_0 \ne 0$ olan bir noktası bulunacak biçimde seçin ve $X_0$, $\mathbb{A}^n$'nin bir alt kümesi olarak bu noktaların kümesi olsun. Şu dönüşüm
$$ X_0 \times (\mathbb{A}^1 \setminus \{ 0 \}) \to C(X) , \qquad (a, \lambda) \mapsto (\lambda, \lambda a_1, \dots, \lambda a_n) $$
$C(X)$'in boş olmayan $x_0 \ne 0$ açık alt kümesi üzerine bir izomorfizmadır. Demek ki @thm:vdim-trdeg ve @prop:vdim-product gereğince $\dim C(X) = \dim X_0 + 1 = \dim X + 1$ olur.
:::

::: check chk:vdim-definition
1. $V(xz - y^2) \subseteq \mathbb{A}^3$ konisi içinde indirgenemez kapalı kümelerin, uzunluğu $2$ olan bir zincirini yazın. Bu zincir inceltilebilir mi?
2. $V(xy, xz) \subseteq \mathbb{A}^3$'ün ve $x \ne 0$ açık alt kümesinin boyutları nedir?
3. $f_1, \dots, f_m \in k[x_1, \dots, x_n]$ olsun. $(f_1, \dots, f_m) : \mathbb{A}^n \to \mathbb{A}^m$'nin görüntüsünün kapanışının boyutunun $\operatorname{trdeg}_k k(f_1, \dots, f_m)$ olduğunu gösterin.
:::
