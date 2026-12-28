---
title: Bir diyagramın değeri
source: content/F14-monoidal-categories/03-string-diagrams/04-strd-value.md
source_hash: "0f270ed9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Vektör uzayları kategorisinde çarpım katı değildir. O hâlde @fig:strd-value içindeki, $g \colon () \to b$ kutusunun $f \colon a \, b \to c$ kutusunun üstünde durduğu ve sağda bir $c$ ipinin indiği resmin değeri nedir? İlk adım $A \otimes C$ içinde bir birim oluşturmak zorundadır ve bunun iki yolu vardır.

::: figure fig:strd-value {fig=f14-strd-value width=0.95}
Bir resim ve parantezlerin iki seçimi. Solda: üstünde ip olmayan bir $g$ kutusu, $f$ kutusu ve bir $c$ ipi. Sağda: bu resim için iki bileşke. Soldaki rota birimi $A$'nın yanına, sağdaki rota ise $C$'nin yanına koyar. $X_f$ ya da $X_g$ içermeyen oklar formel izomorfizmalardır, dolayısıyla iki rota aynı morfizmayı verir.
:::

$\mathcal{C}$ bir monoidal kategori olsun. Bu kısımda $r(p)$, bir $p$ sözcüğünün bütün parantezleri sağda olan normal biçimidir (@def:mlch-word). $X_a$ nesneleri ve parantezli bir $v$ sözcüğü için $v(X)$ nesnesi, $X_a$'ların $v$'nin parantezleri ve birimleriyle alınan çarpımıdır. $\Sigma$'nın $\mathcal{C}$ içindeki bir $X$ ataması artık her harf için bir $X_a$ nesnesinden ve her $f$ kutusu için bir $X_f \colon r(s(f))(X) \to r(t(f))(X)$ morfizmasından oluşur. $f \colon a \, b \to c$ için bu $X_a \otimes X_b \to X_c$, $g \colon () \to b$ için ise $I \to X_b$'dir.

Bir $(u, f, v)$ katmanının bir *parantezli biçimi*, $S$'nin harfleri ve yeni bir $\bullet$ harfiyle yazılmış, yalın sözcüğü $u \bullet v$ olan parantezli bir $z$ sözcüğüdür. Parantezli bir $y$ sözcüğü için $z[y]$, $\bullet$'nın yerinde $y$ bulunan $z$ olsun. Bu biçimin *adımı*, $\bullet$'nın yerinde $X_f$, öbür bütün yerlerde birim morfizma olan $z[X_f] \colon z[r(s(f))](X) \to z[r(t(f))](X)$ morfizmasıdır. $z = (a \otimes \bullet) \otimes c$ için adım $(1 \otimes X_f) \otimes 1$'dir.

::: definition def:strd-bracketed (Parantezli bileşke)
$d \colon p \to q$, katmanları $l_1, \dots, l_n$ olan bir diyagram, $v$ ve $w$ de yalın sözcükleri $p$ ve $q$ olan parantezli sözcükler olsun. $d$'nin $v$'den $w$'ye bir *parantezli bileşkesi*, şu biçimde bir $v(X) \to w(X)$ morfizmasıdır:
$$ c_n \circ z_n[X_{f_n}] \circ c_{n-1} \circ \dots \circ c_1 \circ z_1[X_{f_1}] \circ c_0 , $$
burada $z_i$, $l_i$ katmanının bir parantezli biçimidir ve her $c_i$, kendisinden önce ve sonra duran sözcükler arasında bir formel izomorfizmadır. $n = 0$ için bu, bir $c_0$ formel izomorfizmasıdır.
:::

Böyle bileşkeler vardır: herhangi $z_i$ biçimlerini ve @thm:mlch-coherence teoreminden gelen $c_i$ formel izomorfizmalarını alın.

::: theorem thm:strd-value (Bir diyagramın bir tek değeri vardır)
$X$, $\Sigma$'nın bir $\mathcal{C}$ monoidal kategorisi içindeki bir ataması olsun. $d \colon p \to q$ bir diyagram, $v$ ve $w$ de $\bar v = p$ ve $\bar w = q$ olan parantezli sözcükler olsun.

1. $d$'nin $v$'den $w$'ye bütün parantezli bileşkeleri eşittir. Bu morfizmaya $d_{v, w}(X) \colon v(X) \to w(X)$ *değeri* deriz.
2. $d \sim d'$ ise $d_{v, w}(X) = d'_{v, w}(X)$ olur.
3. $e \colon q \to q'$ ve $h \colon x \to y$ ile $q'$, $x$ ve $y$ için parantezli $w'$, $v_1$, $w_1$ sözcükleri verildiğinde şunlar geçerlidir:
$$ (e \circ d)_{v, w'}(X) = e_{w, w'}(X) \circ d_{v, w}(X) , \qquad (d \otimes h)_{v \otimes v_1, \, w \otimes w_1}(X) = d_{v, w}(X) \otimes h_{v_1, w_1}(X) . $$
:::

::: proof
$X_a$ nesnelerinden katı bir monoidal kategori kurarız. @thm:strd-free orada $d$'ye bir değer verir ve her parantezli bileşkeyi bu değerle karşılaştırırız.

*Katı bir kategori.* $\mathcal{C}_X$'in nesneleri $p \in S^*$ sözcükleri olsun. $\mathcal{C}_X$'teki bir $p \to q$ morfizması, $\mathcal{C}$'nin bir $r(p)(X) \to r(q)(X)$ morfizmasıdır ve bileşke $\mathcal{C}$'ninkidir. $c_{p, q} \colon r(p) \otimes r(q) \to r(p \, q)$, @thm:mlch-coherence gereğince tek olan formel izomorfizma olsun. Onun $\mathcal{C}$ içindeki değeri için de aynı simgeyi yazarız. $p \otimes q = p \, q$ olsun ve $\mathcal{C}_X$ içindeki $h \colon p \to p'$ ile $k \colon q \to q'$ için şöyle tanımlayalım:
$$ h \mathbin{\underline{\otimes}} k = c_{p', q'} \circ (h \otimes k) \circ c_{p, q}^{-1} . $$
Bu, $\mathcal{C}$'nin yer değiştirme yasası gereğince bir funktördür, çünkü bir bileşkenin ortasında $c_{p', q'}^{-1} \circ c_{p', q'} = 1$ olur. Katı biçimde birleşmelidir: üçüncü bir $l$ morfizması için iki çarpım, her biri iki formel izomorfizma arasında olmak üzere, $(h \otimes k) \otimes l$ ve $h \otimes (k \otimes l)$'dir. $\alpha$'nın doğallığı gereğince bu ikisi arasındaki fark yalnızca birleştiricilerdir ve aynı sözcükler arasındaki formel izomorfizmalar @thm:mlch-coherence gereğince eşittir. Aynı şekilde, $c_{p, ()} = \rho$ olduğundan, $h \mathbin{\underline{\otimes}} 1_{()} = h$ eşitliği $\rho$'nun doğallığından, $1_{()} \mathbin{\underline{\otimes}} h = h$ eşitliği de $\lambda$'nınkinden çıkar. Demek ki $\mathcal{C}_X$ katı bir monoidal kategoridir.

*Katı değer.* $\mathcal{C}_X$'in nesneleri olarak $a$ harfleri ve $\mathcal{C}_X$'in $X_f \colon s(f) \to t(f)$ morfizmaları, $\Sigma$'nın $\mathcal{C}_X$ içindeki bir atamasıdır. @thm:strd-free gereğince $D(p) = p$ ve $D(f) = X_f$ olan bir $D \colon \mathcal{D}(\Sigma) \to \mathcal{C}_X$ katı monoidal funktörü vardır. $D(d) \colon r(p)(X) \to r(q)(X)$ morfizması yalnızca $d$'nin sınıfına bağlıdır. Bir katman için $D(u, f, v) = 1_u \mathbin{\underline{\otimes}} X_f \mathbin{\underline{\otimes}} 1_v$'dir. Tanım gereğince bu, iki formel izomorfizma arasında, $r(u) \otimes (\bullet \otimes r(v))$ sözcüğü üzerindeki $1 \otimes (X_f \otimes 1)$'dir.

*Bir katman için karşılaştırma.* $z$, $(u, f, v)$'nin bir parantezli biçimi olsun. $S \cup \{\bullet\}$ harfleri üzerindeki $z$ ve $r(u) \otimes (\bullet \otimes r(v))$ sözcüklerinin yalın sözcüğü aynıdır: $u \bullet v$. Dolayısıyla aralarında bir formel izomorfizma vardır ve bu izomorfizma $\bullet$'nın yerindeki nesneye göre doğaldır (@cor:mlch-diagrams). $X_f$ morfizmasındaki doğallık, $z[X_f]$'nin iki formel izomorfizma arasındaki $1 \otimes (X_f \otimes 1)$ olduğunu söyler. $\bullet$'nın yerine $r(s(f))$ ya da $r(t(f))$ sözcüğünü koyarsak bir formel izomorfizma formel kalır. Demek ki $k$ ve $k'$ formel izomorfizmaları ile $z[X_f] = k' \circ D(u, f, v) \circ k$ olur.

*Sonuç.* Bunu her katman için @def:strd-bracketed tanımındaki bileşkede yerine koyun. Komşu iki $D(l_i)$ ve $D(l_{i+1})$ morfizması arasında, $r(p_i)$'den $r(p_i)$'ye giden formel izomorfizmaların bir bileşkesi durur; burada $p_i$ iki katman arasındaki sözcüktür. @thm:mlch-coherence gereğince bu, birim morfizmadır. Geriye şu kalır:
$$ c' \circ D(l_n) \circ \dots \circ D(l_1) \circ c = c' \circ D(d) \circ c , $$ {#eq:strd-value-formula}
burada $c \colon v \to r(p)$ ve $c' \colon r(q) \to w$ formel izomorfizmalardır. Bunlar da tektir. Demek ki @eq:strd-value-formula eşitliğinin sağ yanı yalnızca $v$'ye, $w$'ye ve $d$'nin sınıfına bağlıdır. Bu, madde 1 ve 2'yi ispatlar.

Madde 3 için: $d$'nin $v$'den $w$'ye bir parantezli bileşkesinin ardından $e$'nin $w$'den $w'$'ye bir parantezli bileşkesi gelirse $e \circ d$'nin bir parantezli bileşkesi elde edilir. $d_{v, w}(X) \otimes h_{v_1, w_1}(X)$ morfizması $(1 \otimes h_{v_1, w_1}(X)) \circ (d_{v, w}(X) \otimes 1)$'dir. Her iki çarpanı açık yazarsak her adım, sağda $v_1$ ya da solda $w$ olmak üzere bir çarpan daha alır. Demek ki bu, $d \otimes h$'nin bir parantezli bileşkesidir.
:::

Birimler sözcükler yoluyla girer. Bir kutunun kaynağı boşsa $r(s(f)) = I$ olur ve $\lambda^{-1}$ ya da $\rho^{-1}$ içeren bir formel izomorfizma bu birimi oluşturur.

::: example ex:strd-three-values (Üç kategoride bir resim)
@ex:strd-cup örneğindeki gibi $f \colon a \to ()$, $g \colon () \to b$'nin üstünde dursun. Değer $X_g \circ X_f \colon X_a \to I \to X_b$'dir.

1. $(\mathsf{Vect}_K, \otimes, K)$ içinde $f$ kutusu bir doğrusal form, $g$ ise bir $y = X_g(1)$ vektörüdür. Değer, rankı en çok 1 olan $x \mapsto X_f(x) \, y$ doğrusal dönüşümüdür.
2. $(\mathsf{Set}, \times, 1)$ içinde yalnız bir $X_a \to 1$ dönüşümü vardır ve $g$, $X_b$'nin bir $y$ elemanıdır. Değer, sabit $y$ dönüşümüdür.
3. Ayrık birleşimle $\mathsf{Set}$ içinde birim $\emptyset$'dir (@ex:mnct-union). Bir $X_a \to \emptyset$ dönüşümü yalnızca $X_a = \emptyset$ için vardır ve o zaman değer boş dönüşümdür.
:::

## Sağlamlık ve tamlık

Kaynakları aynı ve hedefleri aynı olan iki diyagrama *paralel* denir.

::: corollary cor:strd-sound (Resimler arasındaki eşitlikler doğrudur)
$X$, $\Sigma$'nın bir $\mathcal{C}$ monoidal kategorisi içindeki bir ataması olsun. $R$, $X$ altında değerleri aynı olan paralel diyagramlardan oluşan $(d_i, e_i)$ ikililerinin bir kümesi olsun. Bir $d$ diyagramından bir $d'$ diyagramına sonlu sayıda adımla vardığımızı ve her adımın ya bir yer değiştirme hamlesi olduğunu ya da komşu $x \cdot d_i \cdot y$ katmanlarının yerine $x \cdot e_i \cdot y$ koyduğunu veya bunun tersini yaptığını varsayalım. O zaman kaynağın ve hedefin bütün parantezli $v$ ve $w$ sözcükleri için $d_{v, w}(X) = d'_{v, w}(X)$ olur.
:::

::: proof
@eq:strd-value-formula gereğince, @thm:strd-value ispatındaki katı $D$ funktörü için $D(d) = D(d')$ olduğunu göstermek yeterlidir. Bir hamle $D(d)$'yi değiştirmez. Varsayım gereğince $D(d_i) = D(e_i)$'dir, dolayısıyla $D(x \cdot d_i \cdot y) = 1_x \mathbin{\underline{\otimes}} D(d_i) \mathbin{\underline{\otimes}} 1_y = D(x \cdot e_i \cdot y)$ olur. Yukarıdaki ve aşağıdaki katmanlar her iki yanda aynı çarpanları verir.
:::

::: corollary cor:strd-complete (Hamle bütün genel eşitlikleri bulur)
$d$ ve $e$, $\Sigma$ üzerinde paralel diyagramlar olsun. $\Sigma$'nın her katı monoidal kategorideki her ataması için değerleri aynıysa $d \sim e$ olur.
:::

::: proof
$\mathcal{D}(\Sigma)$ kategorisi @thm:strd-free gereğince katıdır. Onun içinde $X_a = a$ ve $X_f = f$ atamasını alın. $\mathcal{D}(\Sigma)$'nın birim funktörü katı monoidaldir, $a$'yı $X_a$'ya ve $f$'yi $X_f$'ye gönderir. @thm:strd-free içindeki biriciklik gereğince değerleri bu funktör verir, dolayısıyla $d$'nin değeri $d$'nin sınıfıdır. Eşit değerler eşit sınıflar demektir ve bu da $d \sim e$'dir.
:::

Burada tek bir kategori yetmeyebilir. $\times$ ile $\mathsf{Set}$ içinde herhangi iki $a \to ()$ kutusunun değeri aynıdır, ama iki farklı kutu denk değildir.

::: check chk:strd-value
1. Bir $a$ ipinin sağında $i \colon () \to a$, ardından $m \colon a \, a \to a$ bulunan resim için bir parantezli bileşke yazın. Bu bileşke hangi birim dönüşümünü içerir?
2. $f \colon a \to a$ olsun. $f \circ f$ ile $f$'nin değerlerinin aynı olduğu bir atama var mıdır? Bundan $f \circ f \sim f$ çıkar mı?
3. @cor:strd-complete sonucunun hipotezinde neden yalnızca katı monoidal kategorilere ihtiyaç vardır?
:::
