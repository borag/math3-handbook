---
title: "Dört doğru"
source: content/G7-algebraic-varieties/10-grassmannians/07-grsm-four-lines.md
source_hash: "c10ded82"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teorem

@sec:grsm-opening kısmındaki soruya geri dönüyoruz. $L_1, \dots, L_4$, $\mathbb{P}^3$ içinde, Plücker koordinatları $p_1, \dots, p_4 \in k^6$ olan doğrular olsun. Bir $p$ doğrusu ancak ve ancak şu koşul sağlanırsa dördünü de keser:
$$ Q(p) = 0 \quad \text{ve} \quad B(p_1, p) = B(p_2, p) = B(p_3, p) = B(p_4, p) = 0 . $$ {#eq:grsm-system}
$b_{ij} = B(p_i, p_j)$ sayıları, dört doğrudan hangilerinin birbiriyle kesiştiğini söyler. Bunlardan şunları oluşturalım:
$$ x = b_{12}b_{34} , \quad y = b_{13}b_{24} , \quad z = b_{14}b_{23} , \qquad \Delta = x^2 + y^2 + z^2 - 2xy - 2yz - 2zx . $$ {#eq:grsm-delta}
$p_i$ vektörlerinden birini $c \in k^*$ ile çarparsak $x$, $y$ ve $z$, $c$ ile, $\Delta$ ise $c^2$ ile çarpılır. Demek ki $\Delta \ne 0$ koşulu yalnızca doğrulara bağlıdır.

::: theorem thm:grsm-four-lines (Dört doğru) {lean="none: Mathlib has no Grassmannian G(2, 4) as a variety, so the two lines that meet four general lines have no statement there"}
$k$, karakteristiği ne olursa olsun, cebirsel kapalı bir cisim olsun.

1. $\Delta \ne 0$ ise $L_1, \dots, L_4$ doğrularının dördünü de $\mathbb{P}^3$ içinde tam iki doğru keser. $\Delta \ne 0$ koşulu, indirgenemez $\mathrm{Gr}(2, 4)^4$ varyetesinin boş olmayan açık bir alt kümesi üzerinde sağlanır.
2. $L_1, L_2, L_3$'ün herhangi ikisi aykırı olsun ve $L_4$, $L_2$'ye aykırı olsun. O zaman, $A$, $2 \times 2$ bir matris olmak üzere, doğruların $u = 0$, $v = 0$, $u = v$ ve $u = Av$ olduğu $(u, v)$ koordinatları vardır. Ortak transversaller $A$'nın özdoğrularına karşılık gelir. $A$'nın iki farklı özdeğeri varsa bunlardan iki tane, $A$'nın yalnız bir özdeğeri varsa ve $A$ skaler matris değilse yalnız bir tane vardır. $A$ skaler bir matris ise sonsuz çoklukta transversal vardır. @ex:grsm-four-equations örneğindeki Plücker koordinatlarıyla $\Delta = (\operatorname{tr} A)^2 - 4 \det A$ olur.
:::

::: proof
1. *İki transversal.* $b_{ii} = 2Q(p_i) = 0$'dır. Demek ki simetrik $(b_{ij})$ matrisinin köşegeninde sıfırlar vardır ve determinantının açılımı $\det (b_{ij}) = \Delta$ verir. $\Delta \ne 0$ olsun. O zaman $p_1, \dots, p_4$ doğrusal bağımsızdır, çünkü aralarındaki bir bağıntı $(b_{ij})$'nin satırları arasında bir bağıntı olurdu. $M$, bunların $k^6$ içindeki germesi, $M^\perp$ de bütün $i$'ler için $B(p_i, p) = 0$ olan bütün $p$'lerin uzayı olsun. $B$ formu $k^6$ üzerinde [[nondegenerate-form|dejenere olmayan]] bir formdur, dolayısıyla $\dim M^\perp = 6 - 4 = 2$'dir. $\Delta \ne 0$ olduğundan $M$ üzerinde de dejenere değildir, dolayısıyla $M \cap M^\perp = 0$ ve $k^6 = M \oplus M^\perp$ olur. Demek ki $B$, $M^\perp$ üzerinde de dejenere değildir.

   $m, n$, $M^\perp$'in bir tabanı olsun. @eq:grsm-system gereğince transversaller, şu formun $[s : t] \in \mathbb{P}^1$ sıfırlarıdır:
$$ Q(sm + tn) = Q(m)s^2 + B(m, n)st + Q(n)t^2 . $$ {#eq:grsm-pencil-form}
   $B$'nin $m, n$ tabanındaki matrisinin determinantı $4Q(m)Q(n) - B(m, n)^2 \ne 0$'dır. Demek ki @eq:grsm-pencil-form formunun diskriminantı $0$ değildir. Form $0$ değildir ve iki doğrusal formun çarpımıdır (@prop:pvar-line-hypersurface). Bunlar orantılı olsaydı form, diskriminantı $(2c\alpha\beta)^2 - 4c^2\alpha^2\beta^2 = 0$ olan $c(\alpha s + \beta t)^2$ olurdu. Demek ki tam iki sıfır vardır. Bu, karakteristik $2$'de de geçerlidir.

   *Açık bir küme.* $\mathrm{Gr}(2, 4)^4$ varyetesi @prop:vdim-product gereğince indirgenemezdir. Dört haritanın her çarpımı üzerinde $\Delta$, haritaların koordinatlarında bir polinomdur. Demek ki $\Delta \ne 0$ açık bir koşuldur. 1. maddeyi kullanmayan 2. madde gereğince, köşegen elemanları $0$ ve $1$ olan $A$ köşegen matrisi, $\Delta = 1$ olan dört doğru verir. Demek ki açık küme boş değildir.
2. *Koordinatlar.* $U_i \subset k^4$ düzlemleriyle $L_i = \mathbb{P}(U_i)$ olsun. $U_1 \cap U_2 = 0$ olduğundan $k^4 = U_2 \oplus U_1$'dir ve vektörleri, $u \in U_2$ ve $v \in U_1$ olmak üzere, $(u, v)$ olarak yazarız. Demek ki $L_1$, $u = 0$'dır ve $L_2$, $v = 0$'dır. $U_3$ düzlemi $U_1$ ve $U_2$ ile yalnızca $0$'da kesişir, dolayısıyla $U_3 \to U_2$ ve $U_3 \to U_1$ izdüşümlerinin ikisi de izomorfizmadır. Demek ki $U_3$, bir $U_1 \to U_2$ izomorfizmasının grafiğidir. $U_1$'in bir tabanını seçer ve görüntüsünü $U_2$'nin tabanı olarak alırız. O zaman $L_3$, $u = v$'dir. $U_4$ düzlemi $U_2$ ile yalnızca $0$'da kesişir. Demek ki bir $U_1 \to U_2$ doğrusal dönüşümünün grafiğidir, yani $L_4$, $u = Av$'dir.

   *Transversaller.* Akıl yürütmesi her $A$ matrisi için geçerli olan @ex:grsm-golden gereğince transversaller, $A$'nın $a$ özvektörleri için $T_a$ doğrularıdır. Orantılı vektörler aynı doğruyu verir. Farklı özdoğrular farklı doğrular verir, çünkü $T_a$, $L_2$'yi $[a : 0]$'da keser. $k$ üzerinde $2 \times 2$ bir matrisin özdeğerleri farklıysa iki özdoğrusu vardır. Yalnız bir özdeğeri varsa ve bu $\lambda$ ise özdoğrular $\ker(A - \lambda)$'nınkilerdir. Bu çekirdeğin boyutu $1$'dir ya da çekirdek $k^2$'dir ve $A = \lambda$ olur.

   *$\Delta$ sayısı.* @ex:grsm-four-equations örneğindeki koordinatlarla $b_{12} = b_{13} = b_{23} = b_{24} = 1$, $b_{14} = \det A$ ve $b_{34} = 1 - \operatorname{tr} A + \det A$ elde ederiz. Demek ki $y = 1$, $z = \det A$ ve $x = y + z - \operatorname{tr} A$ olur. $\Delta = (x - y - z)^2 - 4yz$ olduğundan $\Delta = (\operatorname{tr} A)^2 - 4\det A$ elde ederiz.
:::

2\. maddede ancak ve ancak $\Delta \ne 0$ ise tam iki transversal vardır, çünkü $\Delta$, $A$'nın karakteristik polinomunun diskriminantıdır.

İlk üç doğrunun $T_a$ transversalleri, $u$ ile $v$'nin orantılı olduğu $[u : v]$ noktalarını, yani $u_0v_1 = u_1v_0$ kuadriğini örter (@fig:grsm-ruling). $L_4$ doğrusu bunu ya iki noktada ya tek bir noktada keser ya da onun içinde bulunur.

::: figure fig:grsm-ruling {fig=g7-grsm-ruling width=0.7}
Herhangi ikisi aykırı olan üç doğru tek bir kuadrik yüzeyin üzerindedir ve bunların transversalleri öteki ailenin doğrularıdır. Dördüncü bir doğru yüzeyi iki noktada keser. Bu noktaların her birinden, dört doğrunun hepsini kesen bir doğru geçer.
:::

## Transversaller nasıl hesaplanır?

::: algorithm alg:grsm-transversals (Dört doğrunun ortak transversalleri)
*Girdi:* bir $K$ cismi üzerinde dört doğrunun $p_1, \dots, p_4$ Plücker koordinatları. *Çıktı:* $K$ üzerinde, dördünü de kesen doğrular ya da “$K$'nin bir cebirsel kapanışı üzerinde sonsuz çoklukta” yanıtı.

1. $i = 1, 2, 3, 4$ için $B(p_i, p) = 0$ olan bütün $p \in K^6$'ların uzayının bir tabanını bulun.
2. Boyut en az $3$ ise “sonsuz çoklukta” yanıtını verin ve durun.
3. $m, n$ taban olsun. @eq:grsm-pencil-form formunu hesaplayın. Bütün katsayıları $0$ ise “sonsuz çoklukta” yanıtını verin ve durun.
4. Formun $\mathbb{P}^1(K)$ içindeki $[s : t]$ sıfırlarını bulun. $sm + tn$ doğrularını döndürün.
:::

2\. adımdaki yanıt doğrudur: boyutu en az $3$ olan bir uzay, boyutu en az $2$ olan bir projektif uzay verir. Bunun $Q = 0$ hiperyüzeyiyle kesişiminin boyutu en az $1$'dir (@cor:vdim-many-equations). `examples/G7/grassmannian` içindeki `Transversals` fonksiyonu $\mathbb{F}_p$ üzerinde çalışır. Altın oran matrisi için $\mathbb{F}_{11}$ üzerinde iki doğru, $\mathbb{F}_5$ üzerinde yalnız bir doğru bulur, $\mathbb{F}_2$ ve $\mathbb{F}_3$ üzerinde ise hiç doğru bulmaz.

## Özel konumlar için kurallar

İki sayısını bulmanın daha eski bir yolu vardır: doğruları, yanıtı görebileceğimiz özel bir konuma taşımak.

::: proposition prop:grsm-rules (Uzaydaki doğrular üzerindeki koşullar) {lean="none: Mathlib has no lines and planes of P^3 with the incidence of lines, so these conditions on lines in space have no statement there"}
$\mathbb{P}^3$ içinde $M, M'$ doğrular, $P, P'$ noktalar ve $H, H'$ düzlemler olsun.

1. $M$ ve $M'$ yalnız bir $P$ noktasında kesişiyorsa ve $H$ düzleminde bulunuyorsa, ikisini de kesen doğrular $P$'den geçen doğrular ile $H$ içindeki doğrulardır.
2. $P \notin M$ ise $P$'den geçen ve $M$'yi kesen doğrular, $P$'nin, $P$ ile $M$'nin düzlemindeki doğru demetini oluşturur. $M \not\subset H$ ise $H$ içinde bulunan ve $M$'yi kesen doğrular, $M \cap H$ noktasının $H$ içindeki doğru demetini oluşturur.
3. $P \in H$, $P \notin M$ ve $M \not\subset H$ ise $(P, H)$ doğru demetinin tam olarak bir doğrusu $M$'yi keser.
4. $P \ne P'$ ise yalnız bir doğru $P$ ve $P'$ noktalarını içerir. $H \ne H'$ ise yalnız bir doğru hem $H$ hem $H'$ içinde bulunur. $P \notin H$ ise hiçbir doğru hem $P$'yi içerip hem $H$ içinde bulunmaz.
:::

::: proof
1. $L$ iki doğruyu da kessin. $P \notin L$ ise $L$, $M$ ve $M'$'yü $H$'nin iki farklı noktasında keser, dolayısıyla $L \subset H$ olur. Tersine, $P$'den geçen bir doğru ikisini de keser; $H$ içindeki bir doğru da keser, çünkü bir düzlemdeki iki doğru kesişir.
2. $P$'den ve $M$'nin bir noktasından geçen bir doğru, $P$ ile $M$'nin düzlemindedir ve bu düzlemdeki her doğru $M$'yi keser. $H$ içindeki bir doğru $M$'yi $M \cap H$'nin bir noktasında keser; bu da tek bir noktadır.
3. Doğrunun $M$ ile ortak noktası $M \cap H$ noktası olmalıdır. Bu, $P$'den farklıdır, dolayısıyla tam olarak bir doğru vardır.
4. Bu, doğrusal cebirdir.
:::

On dokuzuncu yüzyılda bu kurallar çarpımlar ve toplamlar olarak yazılıyordu. Bir $P \in M \subset H$ bayrağı için $\sigma_1$ “$M$'yi keser” koşulunu, $\sigma_2$ “$P$'yi içerir” koşulunu, $\sigma_{11}$ ise “$H$ içinde bulunur” koşulunu temsil etsin. $\sigma_{21}$ “$P$'yi içerir ve $H$ içinde bulunur” koşulunu, $\sigma_{22}$ ise “$M$'dir” koşulunu temsil etsin. Bir çarpım, her biri kendi bayrağı için olmak üzere iki koşulun da sağlandığı anlamına gelir. Bir toplam, bunlardan birinin sağlandığı anlamına gelir. O zaman kurallar şunlardır:
$$ \sigma_1^2 = \sigma_2 + \sigma_{11} , \quad \sigma_1\sigma_2 = \sigma_1\sigma_{11} = \sigma_{21} , \quad \sigma_1\sigma_{21} = \sigma_2^2 = \sigma_{11}^2 = \sigma_{22} , \quad \sigma_2\sigma_{11} = 0 . $$ {#eq:grsm-rules}
Şimdi bir halkadaki gibi hesap yapabiliriz:
$$ \sigma_1^4 = (\sigma_2 + \sigma_{11})^2 = \sigma_2^2 + 2\sigma_2\sigma_{11} + \sigma_{11}^2 = 2\sigma_{22} . $$ {#eq:grsm-sigma-four}
Koşullarla hesap yapmanın bu yoluna **Schubert hesabı** (Schubert calculus) denir. Sonuç, verilen dört doğruyu iki doğrunun kestiğini söyler.

::: example ex:grsm-special (Hesap neyi gösterir?)
$L_1$ ve $L_2$, $P$ noktasında kesişsin ve $H$ düzlemini gersin. $P \notin H'$ ve $P' \notin H$ olmak üzere, $L_3$ ve $L_4$, $P'$ noktasında kesişsin ve $H'$'yü gersin. 1. kural gereğince ortak bir transversal $P$'yi içerir ya da $H$ içinde bulunur, ayrıca $P'$'yü içerir ya da $H'$ içinde bulunur. 4. kural gereğince böyle tam iki doğru vardır: $PP'$ doğrusu ve $H \cap H'$ doğrusu. $P \notin H'$ olduğundan bunlar farklıdır.

Demek ki @eq:grsm-sigma-four, bu özel konumdaki dört doğru hakkında doğru bir ifadedir. Başka konumlar hakkında bir şey söyler mi? Sayının aynı kaldığının bir ispatı olmadan söylemez. Bizim problemimiz için bir ispatımız vardır. Burada $b_{12} = b_{34} = 0$'dır, dolayısıyla $x = 0$ ve $\Delta = (y - z)^2$ olur. Bu $0$ değildir. $\Delta = 0$ olduğunu varsayalım. Dört $p_i$ noktası doğrusal bağımlı ise dört doğrunun hepsini sonsuz çoklukta doğru keser. Bağımsız iseler $B$ bunların germesi üzerinde dejeneredir, dolayısıyla dik uzay üzerinde de dejeneredir. O zaman @eq:grsm-pencil-form formunun diskriminantı $0$'dır ve formun sıfırlarının sayısı tam iki değildir. Ama burada tam iki transversal vardır. @thm:grsm-four-lines teoremindeki iki sayısı, $\Delta \ne 0$ olan bütün doğrular için, özel olanlar için de genel olanlar için de geçerlidir.
:::

Başka problemler için bu adım daha zordur. Schubert'in zamanında, sonlu kaldığı sürece sayının aynı kaldığı varsayılıyordu. Hilbert'in on beşinci problemi bir ispat ister [@hilbert1902b]. Aşağıdaki teorem yanıtın bir biçimidir. Onu ispatsız ifade ediyoruz. $k^n$ içinde bir *tam bayrak* $E$, @eq:grsm-flag içindeki gibi bir alt uzay zinciridir ve $X_I(E)$, standart bayrağın yerine $E$ bayrağı için Schubert varyetesidir. Bunun $\mathrm{Gr}(r, n)$ içindeki koboyutu $r(n - r) - d(I)$'dır.

::: theorem thm:grsm-schubert (Schubert hesabı, ispatsız) {lean="none: Mathlib has no Schubert varieties with their intersections and no cohomology of Grassmannians, so Schubert calculus has no statement there"}
$k$, karakteristiği $0$ olan cebirsel kapalı bir cisim ve $0 < r < n$ olsun.

1. $X_{I_1}, \dots, X_{I_m}$'nin koboyutlarının toplamı $r(n - r)$ olsun. Tam bayrakların $(E^1, \dots, E^m)$ listelerinin, içindeki listeler için $X_{I_1}(E^1) \cap \dots \cap X_{I_m}(E^m)$'nin sonlu bir küme olduğu, boş olmayan açık bir kümesi vardır. Bunun noktalarının $N(I_1, \dots, I_m)$ sayısı bu açık kümedeki bütün listeler için aynıdır.
2. Toplamsal grubunun, her Schubert hücresi için bir tane olmak üzere, $\sigma_I$ elemanlarından oluşan bir tabanı olan ve $N(I_1, \dots, I_m)$'nin, $\sigma_{I_1} \cdots \sigma_{I_m}$ çarpımında bir noktanın sınıfının katsayısı olduğu değişmeli bir halka vardır.
:::

1\. madde, Kleiman'ın genel ötelemeler üzerine teoreminden çıkar [@kleiman1974]. 2. madde için [@kleimanlaksov1972] makalesine ve [@eisenbudharris2016] kitabının Bölüm 3 ve 4'üne bakın. $\mathrm{Gr}(2, 4)$ için halkanın altı taban elemanı vardır: $1$ ile $\sigma_1, \sigma_2, \sigma_{11}, \sigma_{21}, \sigma_{22}$; çarpımları @eq:grsm-rules ile verilir. @exr:grsm-catalan ve @exr:grsm-quintic teoremi başka Grassmann varyetelerinde kullanır.

::: check chk:grsm-four-lines
1. $L_1, L_2, L_3$ doğrularının herhangi ikisi aykırıdır ve $L_4$, bunların transversallerinin kuadriği üzerinde, $L_1$'in ailesindedir. Kaç ortak transversal vardır? $A$ nedir?
2. $L_1$ hem $L_2$'yi hem $L_3$'ü kesiyorsa $\Delta$'yı hesaplayın. Teorem bu durumda ne söyler?
3. @eq:grsm-rules ile $\sigma_1^3$'ü bulun ve sonucun ne anlama geldiğini söyleyin.
:::
