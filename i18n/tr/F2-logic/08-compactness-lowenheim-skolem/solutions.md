---
title: Çözümler
source: content/F2-logic/08-compactness-lowenheim-skolem/solutions.md
source_hash: "b3d0e87f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lsk-compactness
1. Hayır. $\{ \lambda_{100}, \neg \lambda_{100} \}$ sonlu alt kümesinin modeli yoktur, bu yüzden $T$ sonlu sağlanabilir değildir ve modeli yoktur. @thm:lsk-compactness teoreminin ispatı $\bot$ için bir türetim bulur ve bu türetimin açık varsayımları böyle bir sonlu alt küme oluşturur.
2. Sonlu bir alt küme sonlu sayıda $c_i$ sabitinden söz eder. Bu sabitlere farklı değerler verilebilen, o kadar elemanlı bir yapı, alt kümenin bir modelidir. Demek ki $T$'nin bir modeli vardır. Bir model, $c_i$ sabitinin $i$ olarak yorumlandığı $\mathbb{N}$'dir.
3. $T$'nin bir modeli, $T_0$ alt kümesinin de modelidir, bu yüzden $\sigma$'yı sağlar.
:::

::: answer chk:lsk-uses
1. Sonsuz bir doğrusal sıralama verir, örneğin $(\mathbb{N}, <)$. Bunu zaten biliyorduk.
2. Evet. Karakteristiği $0$ olan bir cisimde $1 + 1 \neq 0$ elemanının tersi vardır ve $x + x = (1 + 1) \cdot x = 0$ eşitliği $x = 0$ verir. Aynısı $p > 2$ için $\mathbb{F}_p$'de de doğrudur. $\mathbb{F}_2$'de $x = 1$ elemanı $x + x = 0$ ve $x \neq 0$ koşullarını sağlar. Böylece $\sigma$, @prop:lsk-char-p önermesinin $N = 2$ ile öngördüğü gibi, her $p > 2$ için doğrudur.
3. $\forall x \, (x < x + x \vee x = x + x)$ cümlesi $\mathfrak{N}$'de doğrudur, bu yüzden $\mathfrak{M}$'de $c \leq c + c$ olur ve $c + c$ bütün sayı terimlerinin üstündedir. $\forall x \, \exists y \, (y + y = x \vee S(y + y) = x)$ cümlesi $\mathfrak{N}$'de doğrudur, bu yüzden $\mathfrak{M}$'de böyle bir $d$ vardır.
:::

::: answer chk:lsk-ultraproducts
1. $U$, $I$ üzerinde bir ultrafiltre olsun. O zaman $I = \{0\} \cup \{1\} \cup \{2\}$ kümesi $U$'dadır. Birleşim özelliği gereğince $\{i\}$ kümelerinden biri $U$'dadır ve $U$, $i$'nin esas ultrafiltresidir.
2. Ya çift numaralı sütunların kümesi ya da tek numaralı sütunların kümesi $U$'dadır. Birinci durumda eleman $\bar{0}^{\mathfrak{M}}$'a, ikinci durumda $\bar{1}^{\mathfrak{M}}$'e eşittir. $\forall x \, (x < \bar{2} \to (x = \bar{0} \vee x = \bar{1}))$ cümlesi $\mathfrak{N}$'de doğrudur ve eleman her sütunda $\bar{2}$'nin altındadır. Bu yüzden @thm:lsk-los gereğince ikisinden biridir.
3. $\Delta$'nın esas ultrafiltresiyle alınan ultraçarpım $\mathfrak{A}_\Delta$ ile izomorftur. Bu yapı $\Delta$'nın bir modelidir ama $T$'nin modeli olması gerekmez. Bu ultrafiltre, $\sigma \notin \Delta$ için $X_\sigma$'yı içermez.
:::

::: answer chk:lsk-elementary
1. Hayır. $\exists x \, \forall y \, (x = y \vee x < y)$ cümlesi $(\mathbb{N}, <)$'de doğru, $(\mathbb{Z}, <)$'de yanlıştır.
2. $A = \{ a_1, \dots, a_n \}$ olsun. $\exists y \, (\neg y = x_1 \wedge \dots \wedge \neg y = x_n)$ formülü $\mathfrak{A}$'da $a_1, \dots, a_n$ için yanlıştır, bu yüzden $\mathfrak{B}$'de de orada yanlıştır. Demek ki her $b \in B$ bir $a_i$'ye eşittir ve $B = A$ olur.
3. $(1, 2)$ aralığı. $h(x)$, $[1, 2]$ dışında $x$, $[1, \sqrt{2}]$ üzerinde $1 + \frac{x - 1}{2 (\sqrt{2} - 1)}$ ve $[\sqrt{2}, 2]$ üzerinde $\tfrac{3}{2} + \frac{x - \sqrt{2}}{2 (2 - \sqrt{2})}$ olsun.
:::

::: answer chk:lsk-downward
1. Her $a_i$ bir $A_{k_i}$ aşamasındadır. $k$, $k_i$ değerlerinin en büyüğü olsun. Aşamalar arttığı için bütün $a_i$ elemanları $A_k$'dedir.
2. Sıralamayla birlikte $\mathbb{Q} \cup \{ \sqrt{2} \}$ kümesi. Elemanlarından oluşan sonlu bir $F$ kümesi ve bir $b$ gerçek sayısı için, kırılma noktaları $F$'de olan, @ex:lsk-q-in-r örneğindeki gibi bir dönüşüm $F$'yi sabit tutar ve $b$'yi bir rasyonel sayıya gönderir. Böylece Tarski-Vaught testi, @exr:lsk-automorphisms alıştırmasındaki gibi sağlanır.
3. Yalnızca $(\mathbb{N}, <)$. $\mathfrak{A} \preccurlyeq (\mathbb{N}, <)$ olsun. $\forall z \, \neg (z < y)$ formülünün tek tanığı $0$'dır, bu yüzden test $0$'ı $A$'ya koyar. $a \in A$ için $a < y \wedge \forall z \, \neg (a < z \wedge z < y)$ formülünün tek tanığı $a + 1$'dir, bu yüzden $a + 1 \in A$ olur. Tümevarımla $A = \mathbb{N}$ bulunur.
:::

::: answer chk:lsk-upward
1. Sonlu bir alt küme çok sayıda $\neg d_k = d_l$ cümlesi içerebilir ve bunların sabitlerinin $A$'da farklı değerlere ihtiyacı vardır. $A$'nın $m$ elemanı varsa $\operatorname{Th}(\mathfrak{A}_A)$ “tam $m$ eleman var” diyen bir cümle içerir ve $m + 1$ farklı $d_k$ sabitiyle $\Sigma$'nın modeli olmaz.
2. $A$'nın $m$ elemanı varsa $\mathfrak{A}$, $\lambda_m \wedge \neg \lambda_{m + 1}$ cümlesini sağlar. O zaman $\mathfrak{B}$ de onu sağlar, $B$'nin $m$ elemanı vardır ve $A \subseteq B$ olduğundan $A = B$ olur.
3. İkisi için de evet. @thm:lsk-upward sayılamaz bir model verir. Sayılabilir bir model için $c$ ve $d$ sabitlerini ve her $n$ için $c < d$ ile “$c$ ile $d$ arasında en az $n$ eleman vardır” cümlelerini ekleyin. Her sonlu parçanın bir modeli vardır, o da $(\mathbb{Z}, <)$'dir. Bu yüzden @thm:lsk-compactness ve @cor:henk-countable-model gereğince sayılabilir bir model vardır. Bu model, iki eleman arasında yalnızca sonlu sayıda eleman bulunan $(\mathbb{Z}, <)$ ile izomorf değildir.
:::

::: answer chk:lsk-limits
1. $c_0 = 3$, $c_1 = 2$, $c_2 = 1$ ve $c_3 = 0$.
2. Evet. Doğrusal sıralamaların aksiyomlarına $\exists x \, \forall y \, (x = y \vee x < y)$ cümlesini ekleyin.
3. “Modeli yoktur” sonucundan “tutarsızdır” sonucuna geçen adım. Bu adım tamlık teoremini kullanır ve @sec:lsk-limits kısmı, ikinci mertebeden mantığın sonlu türetimli, tam bir ispat sistemi olmadığını gösterir.
:::

## Alıştırmalar

::: solution exr:lsk-small-claims
1. Öyle olmadığını varsayın. O zaman her $n$ için $T \cup \{ \neg \sigma, \lambda_n \}$ kümesinin bir modeli vardır. Böylece $T \cup \{ \neg \sigma \} \cup \{ \lambda_n : n \geq 1 \}$ kümesinin her sonlu alt kümesinin bir modeli vardır ve @thm:lsk-compactness gereğince kümenin tamamının da vardır. Bu, $T$'nin $\sigma$'nın yanlış olduğu sonsuz bir modelidir.
2. $c, c_0, c_1, \dots$ sabitlerini ve $c_i < c$ ile $i \neq j$ için $\neg c_i = c_j$ cümlelerini ekleyin. Her sonlu parça $(\mathbb{N}, <)$ içinde, $c_i$ için farklı küçük değerlerle ve $c$ için büyük bir değerle sağlanır. Kümenin tamamının bir modeli, sabitler atılınca, $\operatorname{Th}(\mathbb{N}, <)$'nin bir modelidir ve $c$'nin değerinin altında sonsuz sayıda eleman vardır.
3. $c_i$ sabitlerini ve $P(c_i)$ ile $i \neq j$ için $\neg c_i = c_j$ cümlelerini ekleyin. Sonlu bir parça $m$ sabitten söz eder ve $P$'nin $m$ elemanlı olduğu bir $T$ modelinde sağlanır. Kompaktlık gereğince kümenin tamamının bir modeli vardır ve orada $P$ sonsuzdur.
:::

::: solution exr:lsk-q-substructures
$(\mathbb{Z}, <)$ değildir: $\exists y \, (x_1 < y \wedge y < x_2)$ formülü $\mathbb{Q}$'da $0, 1$ için doğru, $\mathbb{Z}$'de yanlıştır. $\{0\}$ kümesi değildir: $\exists y \, (y < x)$ formülü $\mathbb{Q}$'da $0$ için doğrudur. Pozitif rasyonel sayılar ve $(0, 1)$ içindeki rasyonel sayılar öyledir. $F$, alt yapının elemanlarından oluşan sonlu bir küme ve $b \in \mathbb{Q}$ olsun. Sonlu sayıda aralıkta doğrusal olan, kırılma noktaları ve bu noktalardaki değerleri rasyonel olan bir dönüşüm, $(\mathbb{Q}, <)$'den kendisine bir izomorfizmadır. @ex:lsk-q-in-r örneğindeki gibi, $F$'yi sabit tutan ve $b$'yi alt yapıya gönderen böyle bir dönüşüm seçin. $F$ boşsa $x \mapsto x - b + \tfrac{1}{2}$ ötelemesi işe yarar. Sonra @exr:lsk-automorphisms alıştırmasını uygulayın.
:::

::: solution exr:lsk-finite-filters
$G$, $I$ üzerinde bir öz filtre olsun. Sonlu sayıda üyesi vardır, bu yüzden hepsinin kesişimi $X$, $G$'dedir ve $G$ öz olduğundan $X \neq \emptyset$ olur. $X$'in her üst kümesi $G$'dedir ve $G$'nin her üyesi $X$'i içerir. Demek ki $G$, $X$'in esas filtresidir. Tersine, boş olmayan her $X$ bir öz filtre verir. Böylece $2^n - 1$ öz filtre vardır ve $G$ ancak ve ancak $X$'in tek bir elemanı varsa bir ultrafiltredir, bu da $n$ ultrafiltre verir. $I = \{0, 1, 2\}$ için yedi filtre, $\{0\}$, $\{1\}$, $\{2\}$, $\{0, 1\}$, $\{0, 2\}$, $\{1, 2\}$ ve $I$ kümelerinin filtreleridir. İlk üçü ultrafiltredir.
:::

::: solution exr:lsk-finite-ultrapower
$a \colon I \to A$ fonksiyonunun değerleri $v_1, \dots, v_m$ olsun. O zaman $I$, $a^{-1}(v_j)$ kümelerinin birleşimidir; bunlardan biri $U$'dadır ve $a$, sabit $v_j$ fonksiyonuyla $\sim_U$ bağıntısındadır. Demek ki köşegen dönüşüm örtendir. Bir elemanter gömme olduğu için birebirdir (@prop:lsk-diagonal). Örten bir elemanter gömme bir izomorfizmadır.
:::

::: solution exr:lsk-finite-variants
1. Böyle bir kümenin her $m$ için $2m$ elemanlı modelleri olurdu. Bu yüzden @prop:lsk-large-finite-models gereğince sonsuz bir modeli olurdu.
2. Bir yapı, ancak ve ancak her $n$ için en az $n$ elemanı varsa bütün $\lambda_n$ cümlelerini sağlar. Sonlu sayıda cümlenin modelleri tam olarak sonsuz yapılar olsaydı, bu cümlelerin tümel evetlemesi böyle tek bir cümle olurdu; @prop:lsk-finite-not-axiomatizable önermesi bunu dışlar.
:::

::: solution exr:lsk-char-zero
Sonlu bir kümenin bunu yaptığını varsayın ve $\sigma$, kümenin üyelerinin tümel evetlemesi olsun. O zaman $\sigma$ karakteristiği $0$ olan her cisimde doğrudur. @prop:lsk-char-p gereğince her büyük asal $p$ için $\mathbb{F}_p$'de doğrudur. Ama $\mathbb{F}_p$'nin karakteristiği $0$ değildir, bu yüzden kümenin modeli değildir.
:::

::: solution exr:lsk-shifted-n
$n \mapsto n - 1$ dönüşümü $\mathbb{N} \setminus \{0\}$'dan $\mathbb{N}$'ye birebir örten bir fonksiyondur ve sıralamayı korur. Yani bir izomorfizmadır ve @thm:fol-isomorphism-invariance gereğince $\mathfrak{A} \equiv \mathfrak{B}$ olur. $\varphi(x) = \neg \exists y \, (y < x)$ ve $a = 1$ olsun. $1$, $A$'nın en küçük elemanı olduğundan $\mathfrak{A} \models \varphi[1]$ doğrudur; $0 < 1$ olduğundan $\mathfrak{B} \models \varphi[1]$ bozulur. Test, $\exists y \, (y < x)$ formülünün $1$ için tanığı olan $0$'ı kaçırır.
:::

::: solution exr:lsk-char-p-converse
$\sigma$'nın karakteristiği $0$ olan her cisimde yanlış olduğunu varsayın. O zaman $\neg \sigma$ bunların her birinde doğrudur ve @prop:lsk-char-p gereğince, karakteristiği $p > N$ olan her cisimde $\neg \sigma$ doğru olacak biçimde bir $N$ vardır. Bu, sonsuz kümedeki $p > N$ asalı için hipotezle çelişir. Örnek için $\sigma = \exists x \, (x \cdot x = 1 + 1)$ alın. $\mathbb{Q}$'da yanlış, $\mathbb{R}$'de doğrudur. $2$, $\mathbb{F}_p$'de bir kare ise, karakteristiği $p$ olan her cisimde de bir karedir, çünkü böyle bir cisim $\mathbb{F}_p$'nin bir kopyasını içerir. Böyle sonsuz sayıda $p$ vardır: $p_1, \dots, p_k$ asalları verildiğinde $P$ bunların çarpımı ve $q$, $2 P^2 - 1$ sayısının bir asal çarpanı olsun. O zaman $q$ tek sayıdır, her $p_i$'den farklıdır ve $q$ modülünde $2 \equiv (P^{-1})^2$ olur.
:::

::: solution exr:lsk-compute
$p < 200$ için $46$ asal vardır. Veriler:

- $\neg (1 + 1 = 0)$ yalnızca $p = 2$ için bozulur.
- $\exists x \, (x \cdot x = 1 + 1)$ $25$ asal için bozulur; bunlar arasında $3, 5, 11, 13$ ve $197$ vardır.
- $\exists x \, (x \cdot x + 1 = 0)$ $24$ asal için bozulur; bunlar arasında $3, 7, 11, 19$ ve $199$ vardır.
- $\exists x \, (x \cdot x + 1 + 1 = 0)$ $25$ asal için bozulur; bunlar arasında $5, 7, 13, 23$ ve $199$ vardır.
- Son üçünün tikel evetlemesi $46$ asalın hepsinde doğrudur.
- $\exists x \, \exists y \, (x \cdot x + y \cdot y + 1 = 0)$ $46$ asalın hepsinde doğrudur.
- $\forall x \, (x \cdot x \cdot x = x)$ yalnızca $2$ ve $3$ için doğrudur.
- $\forall x \, \exists y \, (y \cdot y \cdot y = x)$ $21$ asal için bozulur; bunlar tam olarak bu aralıkta $p \equiv 1 \pmod 3$ olan, $7$'den $199$'a kadarki asallardır.
- Terslerle ilgili cümle $46$ asalın hepsinde doğrudur.

Verilerde her büyük $p$ için doğru olan cümleler $\neg (1 + 1 = 0)$, tikel evetleme, $x \cdot x + y \cdot y + 1$ içeren cümle ve terslerle ilgili cümledir. Bunlardan $\neg (1 + 1 = 0)$ ve terslerle ilgili cümle $\mathbb{Q}$'da doğrudur. Tikel evetleme ve $x \cdot x + y \cdot y + 1$ içeren cümle $\mathbb{Q}$'da yanlıştır, dolayısıyla @prop:lsk-char-p önermesinin karşıtının doğru olmadığını bir kez daha gösterirler. Tikel evetleme $\mathbb{F}_p$'de doğrudur, çünkü orada kare olmayan iki elemanın çarpımı bir karedir ve $(-1) \cdot 2 = -2$ olur. $x \mapsto x^3$ küp alma dönüşümü, ancak ve ancak $3$ sayısı $p - 1$'i bölmüyorsa $\mathbb{F}_p$'den kendisine birebir örten bir dönüşümdür; bu bir cebir olgusudur ve örüntüyü açıklar.
:::

::: solution exr:lsk-ultrapower-order
$i$ sütununda $d(i) + d(i) = 2i = e(i)$ olur, bu yüzden $d + d = e$ bütün sütunlarda doğrudur. $d(i) < e(i)$ ise $i \geq 1$ için doğrudur ve bu kümenin tümleyeni sonludur, bu yüzden $U$'dadır. @thm:lsk-los gereğince $d$, $\mathfrak{M}$'de $\exists y \, (y + y = x)$ formülünü ancak ve ancak $i$ çift olan sütunların kümesi $U$'daysa sağlar. Aksi hâlde tek sayı olan $i$ değerlerinin kümesi $U$'dadır ve $d$, $\exists y \, (S(y + y) = x)$ formülünü sağlar.
:::

::: solution exr:lsk-los-forall
$X = \| \psi[\vec{a}] \|$ ve $Y = \| \chi[\vec{a}] \|$ yazın. O zaman $\| (\psi \to \chi)[\vec{a}] \| = (I \setminus X) \cup Y$ olur. Birleşim özelliği ve madde 4 gereğince bu küme ancak ve ancak $X \notin U$ ya da $Y \in U$ ise $U$'dadır; tümevarım hipotezi gereğince bu, ultraçarpımda $\psi$'nin bozulduğunu ya da $\chi$'nin doğru olduğunu söyler. $\leftrightarrow$ için küme $(X \cap Y) \cup ((I \setminus X) \cap (I \setminus Y))$ olur ve ancak ve ancak $X$ ile $Y$ ikisi de $U$'daysa ya da ikisi de değilse $U$'dadır. $\forall y \, \psi$ için, $\psi$'nin $\vec{a}(i)$ ve her $b \in A_i$ değerinde doğru olduğu $i$ değerlerinin kümesi $Z$ olsun. $Z \in U$ ise, çarpımdaki her $b$ için $\| \psi[\vec{a}, b] \| \supseteq Z$ kümesi $U$'dadır, bu yüzden $\psi$ her $[b]$ değerinde doğrudur. $Z \notin U$ ise $I \setminus Z \in U$ olur. $i \notin Z$ için $\psi$'nin $\vec{a}(i), b(i)$ değerlerinde yanlış olduğu bir $b(i) \in A_i$, $i \in Z$ için de herhangi bir $b(i)$ seçin. O zaman $\| \psi[\vec{a}, b] \|$ kümesi $I \setminus Z$ ile kesişmez, bu yüzden $U$'da değildir ve $\psi$, $[b]$ değerinde bozulur. $\neg$, $\to$, $\leftrightarrow$ ve $\forall$ durumları madde 4'ü kullanır ve ultrafiltre olmayan bir filtre için bozulurlar.
:::

::: solution exr:lsk-automorphisms
$a_i \in A$ ve $b \in B$ olmak üzere $\mathfrak{B} \models \varphi[a_1, \dots, a_n, b]$ olsun. $h$, $F = \{ a_1, \dots, a_n \}$ kümesini sabit tutan ve $h(b) \in A$ olan bir izomorfizma olsun. @thm:fol-isomorphism-invariance gereğince $\mathfrak{B} \models \varphi[a_1, \dots, a_n, h(b)]$ olur, bu yüzden Tarski-Vaught testi sağlanır. @ex:lsk-q-in-r örneği $(\mathbb{Q}, <) \subseteq (\mathbb{R}, <)$ için böyle $h$ dönüşümleri kurar; @exr:lsk-q-substructures alıştırmasının çözümü de bunu $\mathbb{Q}$'nun alt kümeleri için yapar.
:::

::: solution exr:lsk-elementary-union
$A$'nın her demeti bir $A_k$ kümesindedir, bu yüzden $\mathfrak{A}$ iyi tanımlıdır ve $\mathfrak{A}_k \subseteq \mathfrak{A}$ olur. @prop:lsk-elementary-chain gereğince $k \leq m$ için $\mathfrak{A}_k \preccurlyeq \mathfrak{A}_m$ olur. İddiayı bütün $k$ için aynı anda, $\varphi$ üzerinde tümevarımla ispatlayın. Atomik formüller @prop:fol-substructure-qf önermesinden, bağlaçlar tümevarım hipotezinden çıkar. $\varphi = \exists y \, \psi$ ve $\vec{a}$, $A_k$'de olsun. $\mathfrak{A}_k$ için $A_k$'deki bir tanık, hipotez gereğince $\mathfrak{A}$ için de bir tanıktır. $b \in A_m$ ve $m \geq k$ olmak üzere $\mathfrak{A} \models \psi[\vec{a}, b]$ ise hipotez gereğince $\mathfrak{A}_m \models \psi[\vec{a}, b]$ olur. Bu yüzden $\mathfrak{A}_m \models \varphi[\vec{a}]$ ve $\mathfrak{A}_k \preccurlyeq \mathfrak{A}_m$ olduğundan $\mathfrak{A}_k \models \varphi[\vec{a}]$ olur. $\forall$ durumu aynı biçimde $\neg \exists y \, \neg \psi$ ile çıkar.
:::

::: solution exr:lsk-finite-below
$T$'nin böyle bir küme olduğunu varsayın. O zaman $(\mathbb{N}, <)$, $T$'nin bir modelidir. $c, c_0, c_1, \dots$ sabitlerini ve $c_i < c$ ile $i \neq j$ için $\neg c_i = c_j$ cümlelerini ekleyin. Sonlu bir parçanın, $c$'nin büyük bir değerle yorumlandığı bir $(\mathbb{N}, <)$ modeli vardır. Kümenin tamamının bir modelinde altında sonsuz sayıda eleman bulunan bir eleman vardır; bu bir çelişkidir. Her elemanın altında sonlu sayıda eleman bulunan bir doğrusal sıralama bir iyi sıralamadır: boş olmayan bir alt kümeden bir $x$ elemanı alın; alt kümenin $x$'e eşit ya da $x$'in altında olan sonlu sayıdaki elemanının en küçüğü, alt kümenin en küçük elemanıdır. Karşıtı doğru değildir: bütün sayıların üstüne bir eleman eklenmiş $\mathbb{N}$ bir iyi sıralamadır ve yeni elemanın altında sonsuz sayıda eleman vardır.
:::

::: solution exr:lsk-connected
$T$'nin modellerinin bağlantılı çizgeler olduğunu varsayın. $\delta_0$, $\neg c = d$ olsun, $\delta_1$, $\neg E(c, d)$ olsun ve $n \geq 2$ için $\delta_n$ şu cümle olsun:
$$ \neg \exists x_1 \cdots \exists x_{n - 1} \, (E(c, x_1) \wedge E(x_1, x_2) \wedge \dots \wedge E(x_{n - 1}, d)) . $$
$T \cup \{ \delta_n : n \geq 0 \}$ kümesinin sonlu bir alt kümesi, bir $m$ için $\delta_n$ cümlelerini yalnızca $n \leq m$ için içerir. Köşeleri $0, 1, \dots, m + 1$ olan ve $i$ ile $i + 1$ arasında ayrıtları bulunan yol çizgesini, $c = 0$ ve $d = m + 1$ ile alın. Bu çizge bağlantılıdır ve $0$'dan başlayan $n$ uzunluğundaki bir yürüyüş en çok $n$ adım ilerler, bu yüzden $n \leq m$ için $m + 1$'e ulaşmaz. Kompaktlık gereğince kümenin tamamının bir modeli vardır. Hipotez gereğince bu model bağlantılı bir çizgedir ama $c$ ile $d$'yi birleştiren hiçbir yürüyüş yoktur; bu bir çelişkidir.
:::

::: solution exr:lsk-los
$(\psi \vee \chi)$, $(\psi \to \chi)$, $(\psi \leftrightarrow \chi)$ ve $\forall y \, \psi$ formülleri sırasıyla $\neg (\neg \psi \wedge \neg \chi)$, $\neg (\psi \wedge \neg \chi)$, iki gerektirmenin tümel evetlemesi ve $\neg \exists y \, \neg \psi$ formüllerine denktir. Denk formüllerin $\| \cdot \|$ kümeleri ve ultrakuvvetteki doğrulukları aynıdır. Bu yüzden iddiayı $\neg$, $\wedge$ ve $\exists$ ile kurulan formüller için ispatlamak yeter ve @thm:lsk-los ispatı bu üç durumu ele alır. Ultrakuvvet için her sütun $\mathfrak{B}$'dir, yani kümeler $\{ i : \mathfrak{B} \models \varphi[a_1(i), \dots, a_n(i)] \}$ kümeleridir.
:::

::: solution exr:lsk-skolem
$J_0 = \mathbb{N}$ olsun. $J_k \cap S_k$ sonsuzsa $J_{k + 1} = J_k \cap S_k$ olsun, değilse sonsuz olan $J_{k + 1} = J_k \setminus S_k$ kümesini alın. $j_k > j_{k - 1}$ olacak biçimde $j_k \in J_{k + 1}$ seçin ve $J = \{ j_0, j_1, \dots \}$ olsun. Her $k$ için $m \geq k$ olan $j_m$ elemanları $J_{k + 1}$'dedir, bu yüzden $J$'nin sonlu sayıda eleman dışında hepsi $S_k$'dedir ya da sonlu sayıda eleman dışında hepsi $S_k$'nin dışındadır. Listedeki bir küme, $J$'nin sonlu sayıda eleman dışında hepsini içeriyorsa ona büyük diyelim. Listedeki kümeler için, bir küme ile tümleyeninden tam biri büyüktür ve iki büyük kümenin kesişimi büyüktür. @thm:lsk-los ispatı bu özellikleri kullanır. Listenin, tümevarımın karşılaştığı her $\| \varphi[f_1, \dots, f_n] \|$ kümesini içermesi ve $\exists$ durumundaki tanıkların fonksiyonlar arasından seçilebilmesi gerekir. En küçük tanıklar böyle fonksiyonlar verir ve yalnızca sayılabilir çoklukta formül ve fonksiyon ortaya çıkar.
:::

::: solution exr:lsk-lowenheim
$C = \{ b_0, g(b_0), g(g(b_0)), \dots \}$ olsun. $\mathbb{N}$'nin bir görüntüsü olduğundan sayılabilirdir. Dilde yalnızca bağıntı sembolleri vardır, bu yüzden $C$, bir $\mathfrak{C}$ alt yapısının evrenidir. $c \in C$ için $g(c) \in C$ de olur ve $\mathfrak{B} \models \varphi[c, g(c)]$ doğrudur. $\varphi$ niceleyici içermediğinden @prop:fol-substructure-qf gereğince $\mathfrak{C} \models \varphi[c, g(c)]$ olur. Böylece $\mathfrak{C} \models \sigma$ olur. $\forall x \, \forall y \, \exists z \, \varphi$ için $g \colon B^2 \to B$ ve $C_0 = \{ b_0 \}$, $C_{k + 1} = C_k \cup \{ g(c, c') : c, c' \in C_k \}$ aşamalarını alın. Birleşim sayılabilirdir ve aynı akıl yürütme uygulanır. Aynı şekilde, $\varphi$ niceleyicisiz olmak üzere her $\forall x_1 \cdots \forall x_n \, \exists y \, \varphi$ cümlesinin ve böyle cümlelerin her sonlu tümel evetlemesinin, bir modeli varsa sayılabilir bir modeli de vardır.
:::
