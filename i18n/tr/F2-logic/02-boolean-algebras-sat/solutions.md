---
title: Çözümler
source: content/F2-logic/02-boolean-algebras-sat/solutions.md
source_hash: "dcb9a6b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bool-normal-forms
1. $p \wedge \neg q$ her iki biçimdedir (her literal için bir tümce ya da tek bir tümel evetleme). $(p \vee q) \wedge \neg r$ CNF'dedir. $\neg (p \vee q)$ hiçbir biçimde değildir, çünkü $\neg$ bir tikel evetlemenin önünde durur. $(p \wedge q) \vee r$ DNF'dedir.
2. Değeri 1 olan satırlar $(p \wedge q) \vee (\neg p \wedge \neg q)$ DNF'sini verir. Değeri 0 olan satırlar $p = 1, q = 0$ ve $p = 0, q = 1$ satırlarıdır ve $(\neg p \vee q) \wedge (p \vee \neg q)$ CNF'sini verirler.
3. $3 \cdot 4 = 12$ tümce.
:::

::: answer chk:bool-complete-sets
1. $p \to q \equiv \neg p \vee q \equiv \neg (p \wedge \neg q) = p \uparrow (q \uparrow q)$.
2. Hayır. Tümevarımla, $\vee$ ve $\bot$ ile kurulan her formül, her değişken 0 değerini aldığında 0 değerini alır. Bu yüzden $\neg p$ için böyle bir formül yoktur.
3. Hayır: $0 \to 0 = 1$ ama $1 \to 0 = 0$, oysa $(0, 0) \leq (1, 0)$.
:::

::: answer chk:bool-algebras
1. $\{1, 2\} \cap \{1\} = \{1\}$ ve $\{1\} \oplus \{1, 2\} = \{2\}$.
2. $a \wedge (a' \vee b) = (a \wedge a') \vee (a \wedge b) = 0 \vee (a \wedge b) = a \wedge b$.
3. Evet, çünkü $p \wedge q \models p \vee q$. Hayır, çünkü $p = 1$, $q = 0$ ataması $p$'yi sağlar, $q$'yu sağlamaz.
:::

::: answer chk:bool-atoms
1. Yalnızca 8 ve 16, @thm:bool-finite-representation gereğince: sayı 2'nin bir kuvvetidir.
2. $\{a, c\} = \{a\} \vee \{c\}$.
3. Evet. $\cap$ işlemini korur, çünkü ancak ve ancak $a \in A$ ve $a \in C$ ise $a \in A \cap C$ olur. Tümleyenleri de korur, çünkü ancak ve ancak $a \notin A$ ise $a \in A'$ olur.
:::

::: answer chk:bool-ultrafilters
1. Üç tane: $a$'yı içeren kümeler, $b$'yi içeren kümeler ve $c$'yi içeren kümeler.
2. Bu, $\{a, b\}$ kümesinin esas filtresidir, dolayısıyla bir filtredir. Ultrafiltre değildir: ne $\{a\}$ kümesini ne de $\{b, c\}$ kümesini içerir.
3. Atamanın sağladığı formüllerin sınıfları. Bu, $[p \wedge \neg q]$ atomunu içerir.
:::

::: answer chk:bool-sat
1. $\neg p \vee q$, $\neg p \vee \neg q$ ve $r$ Horn tümcesidir. $p \vee q$ iki pozitif literal içerir.
2. Önce $p$'yi, sonra $q$'yu işaretleyin. $s$ için olan kural $r$'yi ister, ama $r$ hiçbir zaman işaretlenmez. $\neg p \vee \neg q$ hedefinde iki değişken de işaretlidir, bu yüzden cevap “sağlanamaz”dır.
3. $\neg x \vee a \vee b$, $x \vee \neg a$ ve $x \vee \neg b$.
:::

::: answer chk:bool-dpll
1. $\{r, \ \neg q \vee \neg r\}$.
2. Yalnızca $p$: yalnızca pozitif olarak geçer, $q$ ve $r$ ise her iki işaretle de geçer.
3. Birinci türden 3 tümce vardır, her güvercin için bir tane. İkinci türden, 2 yuvanın her biri için 3 güvercin çifti vardır. Böylece $3 + 6 = 9$ tümce olur.
:::

## Alıştırmalar

::: solution exr:bool-normal-forms
1. Tablonun değeri ancak ve ancak $p = 1$ ve $q \wedge r = 0$ ise 0'dır. DNF: $\neg p \vee (q \wedge r)$. Yeniden yazarak CNF: $\neg p \vee (q \wedge r)$ ifadesi dağılma ile $(\neg p \vee q) \wedge (\neg p \vee r)$ olur.
2. $\neg (p \to q)$ ifadesi $p \wedge \neg q$ olarak yeniden yazılır. Bu yüzden bir DNF $(p \wedge \neg q) \vee r$, bir CNF $(p \vee r) \wedge (\neg q \vee r)$ olur.
3. Bir CNF $(\neg p \vee q) \wedge (p \vee \neg q) \wedge \neg r$, bir DNF $(p \wedge q \wedge \neg r) \vee (\neg p \wedge \neg q \wedge \neg r)$ olur. Tablo yöntemi aynı DNF'yi verir. CNF'yi ise, değeri 0 olan her satır için bir tane olmak üzere 6 tümceyle verir. Yasalar bunu bu 3 tümceye indirger.
:::

::: solution exr:bool-complete-sets
1. $\{\neg, \to\}$ tamdır, çünkü $\psi \vee \chi \equiv \neg \psi \to \chi$ ve $\{\neg, \vee\}$ tamdır. $\{\vee, \to\}$ tam değildir, @prop:bool-monotone-incomplete gereğince. $\{\wedge, \bot, \neg\}$ tamdır, çünkü $\{\neg, \wedge\}$ kümesini içerir. $\{\leftrightarrow, \bot\}$ tam değildir: formüllerinin fonksiyonları, @exr:bool-iff-incomplete gereğince afindir.
2. $f$ sabit 1 olmadığı ve monoton olduğu için $f(0, \dots, 0) = 0$ olur. $f(a) = 1$ olan her $a$ için $\nu_a$, $a_i = 1$ olan $p_i$'lerin tümel evetlemesi olsun. $a \neq (0, \dots, 0)$ olduğundan bu boş değildir. $\delta$, $\nu_a$'ların tikel evetlemesi olsun. $f(b) = 1$ ise $b$, $\nu_b$'yi sağlar. $b$, $\nu_a$'yı sağlıyorsa $b \geq a$ olur, dolayısıyla $f(b) \geq f(a) = 1$. Böylece $\delta$'nın fonksiyonu $f$'dir.
:::

::: solution exr:bool-small-atoms
1. Atomlar $\{1\}$, $\{2\}$, $\{3\}$, $\{4\}$ kümeleridir ve $\{1, 3, 4\} = \{1\} \vee \{3\} \vee \{4\}$.
2. Sıralama bölünebilirliktir, bu yüzden atomlar 1 ve kendisinden başka böleni olmayan bölenlerdir: 2, 3 ve 5. İzomorfizma, bir $d$ bölenini, $\{2, 3, 5\}$ içinde $d$'yi bölen asalların kümesine gönderir.
3. 2 elemanının tümleyeni yoktur: $\gcd(2, b) = 1$ ve $\operatorname{lcm}(2, b) = 12$ koşulları $4 \mid b$ olmasını ve $b$'nin tek sayı olmasını gerektirir. Ayrıca 12'nin 6 böleni vardır ve bu 2'nin bir kuvveti değildir.
:::

::: solution exr:bool-cnf-blowup
1. $n$ üzerinde tümevarımla. $n = 1$ için `product` kullanılmaz ve $p_1 \wedge q_1$ 2 tümce verir. $\varphi_n$'nin CNF'si, $\varphi_{n-1}$'in $2^{n-1}$ tümceli CNF'si ile $p_n$ ve $q_n$ tümcelerinin çarpımıdır, dolayısıyla $2^n$ tümcesi vardır.
2. $\neg \psi_n$, $(\neg p_1 \wedge \neg q_1) \vee \dots \vee (\neg p_n \wedge \neg q_n)$ ifadesine denktir. Bu, her değişkenin yerine değillemesi konmuş $\varphi_n$'dir. $\delta$, $\psi_n$ için $k$ tümel evetlemeli bir DNF ise De Morgan yasaları $\neg \delta$'yı $\neg \psi_n$ için $k$ tümceli bir CNF'ye çevirir. $p_i$ yerine $\neg p_i$, $q_i$ yerine $\neg q_i$ koyup çift değillemeleri silmek, $\varphi_n$ için $k$ tümceli bir CNF verir (@prop:plf-substitution). Demek ki $k \geq 2^n$.
:::

::: solution exr:bool-iff-incomplete
1. 2 modülünde $\neg a = 1 + a$, $(a \leftrightarrow b) = 1 + a + b$ ve $\bot = 0$.
2. Değişkenler afindir. $\psi$ ve $\chi$'nin fonksiyonları $g$ ve $h$ afin ise $\neg \psi$ için $1 + g$ ve $\psi \leftrightarrow \chi$ için $1 + g + h$ elde edilir, ikisi de afindir.
3. 2 modülünde tüm $a, b$ için $ab = c_0 + c_1 a + c_2 b$ olsaydı, $a = b = 0$ için $c_0 = 0$, sonra $a = 1, b = 0$ için $c_1 = 0$, $a = 0, b = 1$ için $c_2 = 0$ çıkardı. Ama $a = b = 1$ için $1 = 0$ olurdu.
:::

::: solution exr:bool-finite-cofinite
1. $A$ ve $C$ sonluysa $A \cup C$ sonludur. $A$ sonlu tümleyenliyse $A \cup C \supseteq A$ de sonlu tümleyenlidir. Tümleyen almak sonlu ile sonlu tümleyenliyi birbirine çevirir. Kesişimler De Morgan yasalarından çıkar.
2. $\{n\}$ kümesinin altında yalnızca $\varnothing$ ve kendisi vardır. Sıfırdan farklı bir $A$ bir $n$ içerir ve bu durumda $\{n\} \leq A$ olur. Yani sıfırdan farklı her eleman bir atomun üstündedir. İki elemanlı bir küme atom değildir.
3. $\mathbb{N}$'nin sonlu alt kümeleri sayılabilir bir küme oluşturur (F1, Bölüm 10), tümleyenleri de öyle. $B$ sonsuzdur. $X$ sonluysa $\mathcal{P}(X)$ sonludur. $X$ sonsuzsa sayılabilir sonsuz bir $N$ alt kümesi içerir ve $\mathcal{P}(X) \supseteq \mathcal{P}(N)$, @thm:cantor-power-set gereğince sayılamazdır.
:::

::: solution exr:bool-ring
$a \oplus 0 = (a \wedge 1) \vee (a' \wedge 0) = a$ ve $a \oplus a = (a \wedge a') \vee (a' \wedge a) = 0$. Ayrıca dağıtıp $a \wedge a'$ ile $b \wedge b'$ terimlerini sildikten sonra $(a \vee b) \wedge (a \wedge b)' = (a \vee b) \wedge (a' \vee b') = (a \wedge b') \vee (b \wedge a')$ olur. Toplam biçiminden dolayı değişmelidir, $\cdot$ değişmeli ve birleşmelidir, $1 \cdot a = a$ ve $aa = a$ eşitliği @prop:bool-laws önermesindedir. $\oplus$ işleminin birleşme özelliği ve $a(b \oplus c) = ab \oplus ac$ dağılma özelliği için bir kuvvet kümesinde hesap yapın. Bir eleman ancak ve ancak üç kümenin tek sayıda tanesinde bulunuyorsa $A \oplus (C \oplus D)$ kümesindedir. Aynısı $(A \oplus C) \oplus D$ için de geçerlidir. Ayrıca $A \cap (C \oplus D)$ ve $(A \cap C) \oplus (A \cap D)$ kümelerinin ikisi de $A$'nın, $C$ ile $D$'den tek birinde bulunan elemanlarını içerir. $a$'nın negatifi $a$'nın kendisidir.

Tersine, $aa = a$ olan bir halkada $1 + 1 = (1 + 1)^2 = 1 + 1 + 1 + 1$ eşitliği $1 + 1 = 0$ verir ve $(a + b)^2 = a + b$ eşitliği $ab + ba = 0$ verir, yani $ab = ba$. Bundan sonra her aksiyom bir hesaptır. Örneğin $a \vee a' = a + (1 + a) + a(1 + a) = 1 + a + a = 1$ ve $a \wedge a' = a(1 + a) = a + a = 0$.
:::

::: solution exr:bool-dpll-hand
Hiçbir tümce birim değildir ve hiçbir literal saf değildir. $p$ üzerinde ayırın. $p$ doğruyken tümceler $q$, $\neg q \vee r$ ve $\neg q \vee \neg r$ olur. Birim yayılımı $q$'yu doğru yapar, sonra $r$ ve $\neg r$ birim olur ve dal kapanır. $p$ yanlışken tümceler $q \vee r$, $\neg q \vee r$ ve $\neg r$ olur. Birim yayılımı $r$'yi yanlış yapar, sonra $q$ ve $\neg q$ birim olur ve dal kapanır. Ağacın bir kökü ve ikisi de kapalı iki yaprağı vardır, dolayısıyla tümceler sağlanamazdır. Nedeni: $p \to q \to r \to p$ kuralları üç değeri eşit yapar, ilk tümce hepsinin 0 olmasını, sonuncusu hepsinin 1 olmasını dışarıda bırakır.
:::

::: solution exr:bool-ultrafilter-char
1. 2'yi varsayın ve $a \vee b \in U$, $a \notin U$ olsun. O zaman $a' \in U$ olur, dolayısıyla $a' \wedge (a \vee b) = a' \wedge b \in U$ ve $b \geq a' \wedge b$ elemanı $U$'dadır. 3'ü varsayın. $a \vee a' = 1 \in U$ olduğundan $a \in U$ ya da $a' \in U$.
2. $U$, sonlu bir $B$'nin ultrafiltresi ve $u$, $U$'nun tüm elemanlarının kesişimi olsun. O zaman $u \in U$, dolayısıyla $u \neq 0$ ve $U$, $u$'nun esas filtresidir. $0 \neq b < u$ ise $b \notin U$, dolayısıyla $b' \in U$ ve $u \leq b'$, yani $b \leq u \wedge b' = 0$. Demek ki $u$ bir atomdur.
3. $F$'yi içeren her ultrafiltre $F$'yi içerir, dolayısıyla $F$ kesişimin içindedir. $b \notin F$ ise $F$ ve $b'$ ile üretilen filtre öz filtredir: aksi hâlde bir $u \in F$ için $u \wedge b' = 0$ olur, yani $u \leq b$ ve $b \in F$ çıkar. Bu filtre bir $U$ ultrafiltresinde yer alır ve $b' \in U$ olduğundan $b \notin U$.
:::

::: solution exr:bool-tseitin
Her düğüm en çok 3 literallik en çok 4 tümce verir ve kök bir tümce daha ekler, dolayısıyla en çok $4m + 1$ tümce vardır. $v$, $\operatorname{var}(\varphi)$ üzerinde bir atama olsun. Bir $\psi$ düğümünün tümceleri, parçaları değişkenleriyle değiştirilmiş $x_\psi \leftrightarrow \psi$ ifadesini söyler. Bu yüzden $v$'yi genişleten bir $w$, ancak ve ancak $w(x_\psi)$, bağlacın doğruluk fonksiyonunun parçaların değerlerine uygulanmasıyla elde edilen değerse bunları sağlar. Alt formüller üzerinde yapraklardan yukarı doğru tümevarımla, $w$ ancak ve ancak her $\psi$ için $w(x_\psi) = \overline{v}(\psi)$ ise düğümlerin bütün tümcelerini sağlar. Yani böyle tek bir $w$ vardır ve bu $w$, ancak ve ancak $\overline{v}(\varphi) = 1$ ise $x_\varphi$ birim tümcesini sağlar. Dolayısıyla $\varphi$'yi sağlayan bir $v$, tek bir biçimde $T(\varphi)$'yi sağlayan bir atamaya genişler ve böyle bir atama, $\overline{v}(\varphi) = w(x_\varphi) = 1$ olan bir $v$'ye kısıtlanır.
:::

::: solution exr:bool-atomless
$[\varphi] \neq 0$ olsun, yani bir $v$, $\varphi$'yi sağlasın ve $p$, $\varphi$'de bulunmayan bir değişken olsun. $v$'yi $p$'de değiştirerek $v_1(p) = 1$ olan $v_1$'i ve $v_0(p) = 0$ olan $v_0$'ı elde edin. İkisi de @prop:plf-coincidence gereğince $\varphi$'yi sağlar. O zaman $[\varphi \wedge p] \leq [\varphi]$ olur. $v_1$, $\varphi \wedge p$'yi sağladığı için bu 0 değildir. $v_0$, $\varphi$'yi sağlayıp $\varphi \wedge p$'yi sağlamadığı için bu $[\varphi]$ de değildir. Demek ki $[\varphi]$ bir atom değildir.
:::

::: solution exr:bool-2sat
1. $\ell_1 \vee \ell_2$ tümcesinden $\overline{\ell_1} \to \ell_2$ ayrıtı gelir: tümceyi sağlayan ve $\overline{\ell_1}$'i doğru yapan bir atama $\ell_2$'yi de doğru yapar. Yolu ayrıt ayrıt izleyin.
2. Sağlayan bir atama $p$'yi ya da $\neg p$'yi doğru yapar ve 1. madde gereğince öbürünü de doğru yapmak zorunda kalır, bu imkânsızdır.
3. Çizgenin bir simetrisi vardır: bir $\ell \to m$ ayrıtı ile birlikte $\overline{m} \to \overline{\ell}$ ayrıtı da gelir, dolayısıyla $\ell$'den $m$'ye bir yol, $\overline{m}$'den $\overline{\ell}$'ye bir yol verir. Her $p$ için $p \leadsto \neg p$ ve $\neg p \leadsto p$ yollarından en az biri yoksa, $\overline{\ell}$'ye yolu olmayan bir $\ell$ literali seçin. $\ell$'den erişilebilen literallerin $R$ kümesi bir $m, \overline{m}$ çifti içermez: $\ell \leadsto m$ ve $\ell \leadsto \overline{m}$ yolları simetri ile $m \leadsto \overline{\ell}$ verir, dolayısıyla $\ell \leadsto \overline{\ell}$ olur. $R$'nin literallerini doğru yapın. $m_1$'in yanlış yapıldığı bir $m_1 \vee m_2$ tümcesinde $\overline{m_1} \in R$ ve $\overline{m_1} \to m_2$ ayrıtı vardır, yani $m_2 \in R$ doğrudur. Sağlanan tümceleri ve atanan değişkenleri silin. Kalan çizge aynı özelliğe sahip bir alt çizgedir ve işlemi yineleriz.
4. Ayrıtlar arasında $\neg p \to q$, $q \to p$ ($p \vee \neg q$ tümcesinden), $p \to \neg q$ ($\neg p \vee \neg q$ tümcesinden) ve $\neg q \to \neg p$ ($\neg p \vee q$ tümcesinden) vardır. Yani $p \to \neg q \to \neg p$ ve $\neg p \to q \to p$: sağlanamaz.
:::

::: solution exr:bool-huntington
1. $x = x \wedge (a \vee a') = (x \wedge a) \vee (x \wedge a') = (y \wedge a) \vee (y \wedge a') = y$.
2. $a \wedge x = a \wedge (a \vee (b \vee c)) = a$, @prop:bool-laws önermesindeki 3. yasa olan yutma yasası gereğince. Ayrıca $a \wedge y = (a \wedge (a \vee b)) \vee (a \wedge c) = a \vee (a \wedge c) = a$.
3. $a' \wedge x = (a' \wedge a) \vee (a' \wedge (b \vee c)) = a' \wedge (b \vee c)$. Ayrıca $a' \wedge (a \vee b) = (a' \wedge a) \vee (a' \wedge b) = a' \wedge b$, dolayısıyla $a' \wedge y = (a' \wedge b) \vee (a' \wedge c) = a' \wedge (b \vee c)$. 1. madde gereğince $x = y$. Dual ispat $a \wedge (b \wedge c) = (a \wedge b) \wedge c$ eşitliğini verir.
:::

::: solution exr:bool-stone-ideals
1. $aa = a$ olan bir halkada $a \vee b = a \oplus b \oplus ab$ olur ve $b \leq a$, $b = ab$ demektir. Dolayısıyla bir ideal, $a, b \in I$ için $a \vee b$'yi, $b \leq a \in I$ için $b = ba$'yı içerir. Tersine, üç özelliği taşıyan bir küme $ab \leq a$'yı, $a \oplus b \leq a \vee b$'yi ve $-a = a$'yı içerir.
2. Tümleyen almak $\leq$ ilişkisini tersine çevirir ve $\vee$ ile $\wedge$ işlemlerinin yerlerini değiştirir (@prop:bool-laws), dolayısıyla $I$'nın üç özelliği $\{a' : a \in I\}$ için bir filtrenin üç özelliği olur ve ancak ve ancak filtre öz ise $I \neq B$ olur. Eşleme $\subseteq$ ilişkisini korur, dolayısıyla maksimal öz idealler maksimal öz filtrelerle eşleşir.
3. $a$'yı, $a$'yı içermeyen maksimal ideallerin kümesine götüren eşleme, maksimal ideallerin kümesinin kuvvet kümesine birebir bir homomorfizmadır.
:::

::: solution exr:bool-shannon
1. Seri bağlantı, iki anahtar da kapalıyken geçirir: değer ancak ve ancak ikisi de 1 ise 1'dir, bu $\wedge$ tablosudur. Paralel bağlantı, anahtarlardan biri kapalıyken geçirir: bu $\vee$ tablosudur.
2. $x = 1$ için sağ taraf $f(1, y) \vee 0 = f(1, y)$, $x = 0$ için $0 \vee f(0, y)$ olur.
3. $(x \wedge y) \vee (x \wedge y') = x \wedge (y \vee y') = x$ ve $x \vee (x' \wedge y) = (x \vee x') \wedge (x \vee y) = x \vee y$: paralel bağlı iki anahtar.
:::

::: solution exr:bool-quine
1. En kısa bir DNF'deki bir $\mu$ tümel evetlemesi asal değilse, onu literallerinden bazılarından oluşan daha kısa bir $\nu$ implikantıyla değiştirin. Yeni tikel evetleme hâlâ $f$'yi gerektirir ve $\mu \models \nu$ olduğundan eskisi tarafından gerektirilir. Dolayısıyla $f$'nin daha az literalli bir DNF'sidir, bu bir çelişkidir.
2. Asal implikantlar $p \wedge q$, $p \wedge r$ ve $q \wedge r$ ifadeleridir: her biri iki tane 1 gerektirir ve hiçbir literal tek başına çoğunluk fonksiyonunu gerektirmez. En kısa DNF $(p \wedge q) \vee (p \wedge r) \vee (q \wedge r)$ ifadesidir ve üçünden hiçbiri çıkarılamaz.
3. Asal implikantlar $p \wedge q$, $\neg p \wedge r$ ve $q \wedge r$ ifadeleridir. Sonuncusu fonksiyonu gerektirir, çünkü $q = r = 1$ iken $p = 1$ için $q$, $p = 0$ için $r$ elde edilir ve $q$ ile $r$'nin hiçbiri tek başına gerektirmez. Ama gerekli değildir: $(p \wedge q) \vee (\neg p \wedge r)$ zaten fonksiyonun bir DNF'sidir.
:::

::: solution exr:bool-davis-putnam
1. $w$, $S$'yi sağlıyorsa $R$'yi sağlar ve $C$ ile $D$'nin bir rezolventi için ya $w(p) = 1$ ve $w$, $D \setminus \{\neg p\}$'yi sağlar, ya da $w(p) = 0$ ve $w$, $C \setminus \{p\}$'yi sağlar. Tersine, $w$, $R$'yi ve rezolventleri sağlasın. $w$, her $C \in S_p$ için $C \setminus \{p\}$'yi sağlıyorsa $p$'yi yanlış yapın. O zaman her $D \in S_{\neg p}$ sağlanır. Aksi hâlde bir $C \setminus \{p\}$ yanlıştır ve onunla her rezolvent, her $D \in S_{\neg p}$ için $D \setminus \{\neg p\}$'nin doğru olmasını zorunlu kılar. $p$'yi doğru yapın.
2. $S_p = \{p \vee q\}$ ve $S_{\neg p} = \{\neg p \vee r, \ \neg p \vee \neg r\}$. Rezolventler $q \vee r$ ve $q \vee \neg r$ ifadeleridir ve $R$ ile birlikte $q, r, s$ içinde beş tümce elde edilir. $q$ ile devam edin ve böyle sürdürün. Küme sağlanabilir kalır.
3. $S_p$'de $k$ ve $S_{\neg p}$'de $k$ tümce varsa kural $2k$ tümceden $k^2$ rezolvent üretir. Ayırma yalnızca o anki dalı tutar: her $S|_\ell$, $S$'den büyük değildir ve özyinelemenin derinliği en çok değişken sayısı kadardır.
:::

::: solution exr:bool-compute-dpll
1. examples/F2/sat içindeki `TestDPLLAgreesWithTable` testi bunu yapar. Test geçer.
2. Sayılar 1, 3, 11, 47, 239, 1439, 10 079 ve 80 639'dur, @fig:bool-pigeonhole içindeki gibi.
3. $P_n$ üzerinde, @sec:bool-dpll kısmında anılan Haken sonucu gereğince ayırmaların her sıralaması üstel zaman verir. 50 değişkenli 213 tümceli rastgele CNF'lerde literalin seçimi çağrı sayısını değiştirir. Yaygın bir kural, en kısa tümcelerde en sık geçen bir literali almaktır. Sayılar rastgele girdilere bağlıdır.
:::
