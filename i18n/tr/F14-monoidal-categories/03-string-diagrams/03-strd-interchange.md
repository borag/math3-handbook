---
title: Yer değiştirme hamlesi
source: content/F14-monoidal-categories/03-string-diagrams/03-strd-interchange.md
source_hash: "f7a023ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Komşu iki katman ne zaman yer değiştirebilir? “Kutular birbirine değmediğinde” demek, @eq:strd-three-orders formüllerinde gördüğümüz gibi, bir kutunun ipi yoksa kesin değildir. Bu yüzden sözcüklere bakarız.

$(u, f, y)$ ve $(x, g, w)$ komşu iki katman olsun. Aralarındaki sözcük $u \, t(f) \, y = x \, s(g) \, w$'dir. $s(g)$ parçası $y$'nin içinde kalıyorsa $g$, $f$'nin sağındadır ve $f$'nin oluşturduğu iplerin hiçbirini kullanmaz. Bu durumda bir $v$ sözcüğü için $y = v \, s(g) \, w$ ve $x = u \, t(f) \, v$ olur.

::: definition def:strd-interchange (Yer değiştirme hamlesi)
$f$ ve $g$ kutu, $u, v, w \in S^*$ olsun. Bir **yer değiştirme hamlesi** (interchange move), komşu iki katman olan
$$ \bigl( u, f, v \, s(g) \, w \bigr) , \ \bigl( u \, t(f) \, v, g, w \bigr) \qquad \text{yerine} \qquad \bigl( u \, s(f) \, v, g, w \bigr) , \ \bigl( u, f, v \, t(g) \, w \bigr) $$ {#eq:strd-move}
katmanlarını ya da ikinci ikilinin yerine birinciyi koyar. Öbür bütün katmanlar kalır. Hamlelerden oluşan sonlu bir dizi $d$'den $e$'ye götürüyorsa iki $d, e \colon p \to q$ diyagramı *denktir* ve $d \sim e$ yazılır.
:::

Her iki ikili de $u \, s(f) \, v \, s(g) \, w$ sözcüğünden $u \, t(f) \, v \, t(g) \, w$ sözcüğüne götürür. Demek ki bir hamle yine bir diyagram verir ve kaynak, hedef ve katman sayısı aynı kalır. Her iki ikilide de $f$, $g$'nin solundadır; birinci ikilide ise $f$ daha yukarıdadır.

::: example ex:strd-cup (Altında ip olmayan bir kutu)
$f \colon a \to ()$ ve $g \colon () \to b$ kutularını ve katmanları $((), f, ())$, $((), g, ())$ olan $a \to b$ diyagramını alın. Katmanların arasındaki sözcük boştur. Bu ikili, $u = v = w = ()$ ile @eq:strd-move içindeki birinci biçimdedir. Hamle $(a, g, ())$, $((), f, b)$ verir; burada $g$, $a$ ipinin sağındadır.

Aynı ikili, soldaki kutu $g$ ve sağdaki kutu $f$ olmak üzere, aynı zamanda ikinci biçimdedir. Bu hamle $((), g, a)$, $(b, f, ())$ verir; burada $g$, $a$'nın solundadır. Başka hiçbir hamle mümkün değildir, dolayısıyla sınıfta üç diyagram vardır. Bunlar @eq:strd-three-orders içindeki üç formüldür.
:::

## İki diyagramın yer değiştirmesi

Yan yana duran diyagramlar da, birer bütün olarak, yer değiştirebilir.

::: lemma lem:strd-exchange (Yer değiştirme lemması)
$d \colon p \to p'$ ve $e \colon q \to q'$ iki diyagram olsun. O zaman şu geçerlidir:
$$ (p' \cdot e) \circ (d \cdot q) \ \sim \ (d \cdot q') \circ (p \cdot e) . $$
:::

::: proof
$d$'nin katmanları $l_1, \dots, l_m$, sınırlarındaki sözcükler de $p = p_0, p_1, \dots, p_m = p'$ olsun. $e$'nin katmanları $k_1, \dots, k_n$, sözcükleri de $q = q_0, \dots, q_n = q'$ olsun.

*Her birinde bir katman.* $m = n = 1$, $l_1 = (u, f, v')$ ve $k_1 = (v'', g, w)$ olsun. Sol yanın katmanları $(u, f, v' \, v'' \, s(g) \, w)$ ve $(u \, t(f) \, v' \, v'', g, w)$'dir. Bu, $v = v' \, v''$ ile @eq:strd-move içindeki birinci ikilidir ve ikinci ikili sağ yandır. Demek ki, sözcüklerden bazıları boş olsa da, bir hamle yeterlidir.

*Genel durum.* @fig:strd-tensor içinde olduğu gibi, $0 \le i \le m$ ve $0 \le j \le n$ için $p_i \, q_j$ sözcüğünü $(i, j)$ noktasına koyun. $l_i \cdot q_j$ katmanı $(i - 1, j)$'den $(i, j)$'ye, $p_i \cdot k_j$ katmanı ise $(i, j - 1)$'den $(i, j)$'ye götürür. Dolayısıyla $(0, 0)$'dan $(m, n)$'ye bu adımlarla giden her rota bir $p \, q \to p' \, q'$ diyagramıdır. Birinci duruma göre, bir küçük karenin çevresindeki iki rota arasındaki fark bir hamledir. İddianın sol yanı, önce $d$'nin $m$ adımının atıldığı rotadır; sağ yanı ise önce $e$'nin $n$ adımının atıldığı rotadır. $mn$ kareyi birer birer geçerek birinden öbürüne varırız. $m = 0$ ya da $n = 0$ ise her iki yan aynı listedir.
:::

::: figure fig:strd-tensor {fig=f14-strd-tensor width=0.95}
Üç katmanlı bir $d$ diyagramı ile iki katmanlı bir $e$ diyagramı için yer değiştirme lemması. Her nokta bir sözcük, her ok bir katmandır. Üstteki rota önce $d$'yi, alttaki rota önce $e$'yi uygular. Altı karenin her biri bir yer değiştirme hamlesidir.
:::

## Diyagramlar kategorisi

Katman listeleri bir monoidal kategori oluşturmaz, çünkü yan yana duran $d$ ve $e$ için bir sıra gerekir. Hamle farkıyla oluştururlar.

$\mathcal{D}(\Sigma)$'nın nesneleri $S$ üzerindeki sözcükler, morfizmaları ise diyagramların $\sim$ altındaki sınıfları olsun. $d \colon p \to p'$ ve $e \colon q \to q'$ diyagramları için şöyle tanımlarız:
$$ p \otimes q = p \, q , \qquad d \otimes e = (p' \cdot e) \circ (d \cdot q) . $$ {#eq:strd-tensor}
Yani önce $d$'nin katmanları, sonra $e$'nin katmanları gelir. Birim, boş sözcük $()$'dir. Tek katmanı $((), f, ())$ olan $s(f) \to t(f)$ diyagramı için de $f$ yazarız.

Evrensel özellik için $\mathcal{C}$ katı bir monoidal kategori olsun. $\Sigma$'nın $\mathcal{C}$ içindeki bir $X$ *ataması*, her $a$ harfi için bir $X_a$ nesnesi ve her $f$ kutusu için bir $X_f \colon s(f)(X) \to t(f)(X)$ morfizmasıdır. Burada bir $p = a_1 \cdots a_n$ sözcüğü için $p(X) = X_{a_1} \otimes \dots \otimes X_{a_n}$ ve $()(X) = I$'dır.

::: theorem thm:strd-free (Diyagramlar serbest katı monoidal kategoriyi oluşturur)
$\Sigma$ bir monoidal imza olsun.

1. $\mathcal{D}(\Sigma)$, @eq:strd-tensor ile bir katı monoidal kategoridir.
2. $\mathcal{C}$ katı bir monoidal kategori ve $X$, $\Sigma$'nın $\mathcal{C}$ içindeki bir ataması olsun. O zaman her $a$ harfini $X_a$'ya ve her $f$ kutusunu $X_f$'ye gönderen tam olarak bir $\mathcal{D}(\Sigma) \to \mathcal{C}$ katı monoidal funktörü vardır.
:::

::: proof
Önce bütün işlemlerin hamleyle uyumlu olduğunu, sonra aksiyomları kontrol ederiz. Evrensel özellik için her katmana bir değer verir ve $\mathcal{C}$'nin yer değiştirme yasasını kullanırız.

*İşlemler sınıflar üzerinde tanımlıdır.* $d$ ya da $e$ içindeki bir hamle, $e \circ d$ içinde bir hamledir. $x \cdot (-) \cdot y$ işlemi, @eq:strd-move içindeki, $u, v, w$ sözcükleri için olan iki ikiliyi $x \, u, v, w \, y$ sözcükleri için olan iki ikiliye gönderir. Dolayısıyla $\sim$ ile uyumludur ve buna göre aynısı $\otimes$ için de geçerlidir.

*Kategori ve funktör.* Bileşke, listelerin uç uca eklenmesidir, dolayısıyla birleşmelidir ve $1_p$ listeleri birim morfizmalardır. $1_p \otimes 1_q$ çarpımının katmanı yoktur, dolayısıyla $1_{pq}$'dur. $d \colon p \to p'$, $d' \colon p' \to p''$, $e \colon q \to q'$ ve $e' \colon q' \to q''$ olsun. O zaman şu geçerlidir:
$$ (d' \otimes e') \circ (d \otimes e) = (p'' \cdot e') \circ (d' \cdot q') \circ (p' \cdot e) \circ (d \cdot q) \sim (p'' \cdot e') \circ (p'' \cdot e) \circ (d' \cdot q) \circ (d \cdot q) , $$
Buradaki $\sim$ adımı, $d'$ ve $e$ için @lem:strd-exchange lemmasıdır. Son diyagram $(p'' \cdot (e' \circ e)) \circ ((d' \circ d) \cdot q) = (d' \circ d) \otimes (e' \circ e)$'dir. Demek ki $\otimes$ bir funktördür.

*Katılık.* Sözcükler üzerinde $(p \, q) \, r = p \, (q \, r)$ ve $() \, p = p = p \, ()$'dir. $h \colon r \to r'$ üçüncü bir diyagram olsun. O zaman $(d \otimes e) \otimes h$ ve $d \otimes (e \otimes h)$'nin her ikisi de $(p' \, q' \cdot h) \circ (p' \cdot e \cdot r) \circ (d \cdot q \, r)$ listesidir ve liste olarak $1_{()} \otimes d = d = d \otimes 1_{()}$ olur. Demek ki $\alpha$, $\lambda$ ve $\rho$'nun yerinde birim morfizmalar doğal dönüşümlerdir ve beşgen ile üçgen değişmelidir. Bu, madde 1'i ispatlar.

*Varlık.* Bir $p$ sözcüğünü $p(X)$'e, bir $(u, f, v)$ katmanını $1_{u(X)} \otimes X_f \otimes 1_{v(X)}$ morfizmasına, bir diyagramı katmanlarının değerlerinin bileşkesine ve $1_p$'yi birim morfizmaya gönderin. $1_{u(X)}$ yerine $1_u$ yazalım. $\mathcal{C}$'deki yer değiştirme yasası gereğince @eq:strd-move içindeki her iki ikilinin değeri şudur:
$$ 1_u \otimes X_f \otimes 1_v \otimes X_g \otimes 1_w . $$ {#eq:strd-both}
Yasa bütün nesneler için geçerlidir, dolayısıyla bir kaynağın ya da bir hedefin $I$ olduğu durumu da kapsar. Buna göre denk diyagramların değeri aynıdır ve bir $D \colon \mathcal{D}(\Sigma) \to \mathcal{C}$ funktörü elde ederiz. Tanım gereğince $D(p \otimes q) = D(p) \otimes D(q)$ olur. $1_x \otimes (-) \otimes 1_y$ bir funktör olduğundan $D(x \cdot d \cdot y) = 1_x \otimes D(d) \otimes 1_y$ olur. Dolayısıyla
$$ D(d \otimes e) = \bigl( 1_{p'} \otimes D(e) \bigr) \circ \bigl( D(d) \otimes 1_q \bigr) = D(d) \otimes D(e) , $$
elde edilir ve $D$ katı monoidaldir.

*Biriciklik.* Katı bir monoidal $D$ funktörü için $D(()) = I$ ve $D(p \otimes q) = D(p) \otimes D(q)$'dur, dolayısıyla $X_a$ nesneleri onu sözcükler üzerinde belirler. @eq:strd-tensor gereğince $(u, f, v)$ katmanı, $\mathcal{D}(\Sigma)$'nın $1_u \otimes f \otimes 1_v$ morfizmasıdır. Demek ki değeri $1_u \otimes X_f \otimes 1_v$ olmak zorundadır. Her diyagram katmanların bir bileşkesidir, dolayısıyla $D$ bütün morfizmalar üzerinde belirlenmiştir.
:::

Bir $d$ diyagramının $D(d)$ değeri için, Bölüm 2'deki $v(X)$ gösteriminde olduğu gibi, $d(X)$ yazarız.

Hamlenin böyle seçilmesinin nedeni bu teoremdir. Daha az yer değiştirmeyle, örneğin ortadaki $v$ sözcüğü boş olanlar olmadan, $\otimes$ çarpımı bir funktör değildir. Daha fazlasıyla ise en az bir atamanın bir sınıf için iki değeri olur.

::: check chk:strd-interchange
1. $f \colon a \to a$ ve $g \colon b \to b$ alın. Her kutunun bir kez geçtiği iki $a \, b \to a \, b$ diyagramını yazın ve aralarındaki hamlenin $u, v, w$ sözcüklerini verin.
2. @ex:strd-cup örneğindeki $((), g, a)$ ve $(b, f, ())$ katmanları iki farklı biçimde yer değiştirebilir mi?
3. $(p' \cdot e) \circ (d \cdot q)$'nun katmanları, $d$'nin 4 katmanı ve $e$'nin 5 katmanıdır. @lem:strd-exchange ispatı kaç hamle kullanır?
:::
