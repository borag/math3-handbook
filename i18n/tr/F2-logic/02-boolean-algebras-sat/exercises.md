---
title: Alıştırmalar
source: content/F2-logic/02-boolean-algebras-sat/exercises.md
source_hash: "d8f4463b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:bool-normal-forms {level=1}
Her formül için bir DNF ve bir CNF bulun. Bunu bir kez tablodan, bir kez de @alg:bool-cnf ile yapın.

1. $p \to (q \wedge r)$
2. $\neg (p \to q) \vee r$
3. $(p \leftrightarrow q) \wedge \neg r$
:::

::: exercise exr:bool-complete-sets {level=1}
1. Şu kümelerden hangileri fonksiyonel olarak tamdır: $\{\neg, \to\}$, $\{\vee, \to\}$, $\{\wedge, \bot, \neg\}$, $\{\leftrightarrow, \bot\}$? Sonuncusu için @exr:bool-iff-incomplete alıştırmasını kullanın.
2. $f$, sabit olmayan monoton bir Boole fonksiyonu olsun. @thm:bool-functional-completeness teoremindeki formülden negatif literalleri silerek, $f$ fonksiyonunun yalnızca $\wedge$ ve $\vee$ içeren bir formülün fonksiyonu olduğunu ispatlayın.
:::

::: exercise exr:bool-small-atoms {level=1}
1. $\mathcal{P}(\{1, 2, 3, 4\})$ cebirinin atomlarını bulun ve $\{1, 3, 4\}$ kümesini atomların birleşimi olarak yazın.
2. 30'un bölenleri, $a \vee b = \operatorname{lcm}(a, b)$, $a \wedge b = \gcd(a, b)$, $a' = 30/a$, $0 = 1$ ve $1 = 30$ ile bir Boole cebiri oluşturur. Atomlarını ve @thm:bool-finite-representation teoremindeki izomorfizmayı bulun.
3. 12'nin bölenlerinin, gcd, lcm ve $a' = 12/a$ ile neden bir Boole cebiri oluşturmadığını açıklayın.
:::

::: exercise exr:bool-cnf-blowup {level=2}
1. `product` işleminin, @prop:bool-cnf-blowup önermesindeki $\varphi_n$ için tam olarak $2^n$ tümce verdiğini gösterin.
2. $\psi_n = (p_1 \vee q_1) \wedge \dots \wedge (p_n \vee q_n)$ olsun. $\psi_n$'ye denk her DNF'nin en az $2^n$ tümel evetleme içerdiğini ispatlayın. @prop:bool-cnf-blowup ispatını ve dualiteyi kullanın.
:::

::: exercise exr:bool-iff-incomplete {level=2}
$c_i \in \{0, 1\}$ sabitleriyle, 2 modülünde $f(a) = c_0 + c_1 a_1 + \dots + c_n a_n$ biçiminde olan bir Boole fonksiyonuna afin deyin.

1. $\neg p$, $p \leftrightarrow q$ ve $\bot$ fonksiyonlarının afin olduğunu gösterin.
2. $\neg$, $\leftrightarrow$ ve $\bot$ ile kurulan her formülün afin bir fonksiyonu olduğunu tümevarımla ispatlayın.
3. $p \wedge q$ afin olmadığı için $\{\neg, \leftrightarrow, \bot\}$ kümesinin fonksiyonel olarak tam olmadığını sonuç olarak çıkarın.
:::

::: exercise exr:bool-finite-cofinite {level=2}
$B$, $\mathbb{N}$ kümesinin $A$ veya $\mathbb{N} \setminus A$ sonlu olan alt kümelerinin kümesi olsun.

1. $B$ kümesinin birleşim, kesişim ve tümleyen altında kapalı olduğunu, dolayısıyla bir Boole cebiri olduğunu ispatlayın.
2. $B$ cebirinin atomlarının $\{n\}$ kümeleri olduğunu ve sıfırdan farklı her elemanın bir atomun üstünde bulunduğunu ispatlayın.
3. $B$ kümesinin sayılabilir olduğunu, dolayısıyla hiçbir $X$ kümesi için $\mathcal{P}(X)$ ile izomorf olmadığını ispatlayın.
:::

::: exercise exr:bool-ring {level=2}
@prop:bool-ring önermesini ispatlayın. Önce $a \oplus 0 = a$, $a \oplus a = 0$ ve $a \oplus b = (a \vee b) \wedge (a \wedge b)'$ eşitliklerini gösterin. $\oplus$ işleminin birleşme özelliği için şuna dikkat edin: $a_1 \in \{a, a'\}$ vb. olmak üzere $a_1 \wedge b_1 \wedge c_1$ biçimindeki sekiz kesişimin birleşimleri, $a$, $b$ ve $c$ elemanlarını içeren sonlu bir Boole cebiri oluşturur. @thm:bool-finite-representation sayesinde bir kuvvet kümesinde hesap yapabilirsiniz.
:::

::: exercise exr:bool-dpll-hand {level=2}
@alg:bool-dpll algoritmasını $p \vee q \vee r$, $\neg p \vee q$, $\neg q \vee r$, $\neg r \vee p$, $\neg p \vee \neg q \vee \neg r$ tümceleri üzerinde elle çalıştırın. İlk tümcenin ilk literali üzerinden ayırın. Arama ağacını çizin ve cevabı verin.
:::

::: exercise exr:bool-ultrafilter-char {level=3}
1. @prop:bool-ultrafilter-char önermesinin 2. ve 3. koşullarının, öz bir filtre için denk olduğunu ispatlayın.
2. Sonlu bir Boole cebirinin her ultrafiltresinin bir atomun esas filtresi olduğunu ispatlayın.
3. Her öz filtre bir ultrafiltrenin içinde yer alıyorsa, öz bir $F$ filtresinin, onu içeren ultrafiltrelerin kesişimi olduğunu ispatlayın.
:::

::: exercise exr:bool-tseitin {level=3}
@prop:bool-tseitin önermesini ispatlayın. $\varphi$ formülünün değişkenleri üzerindeki bir $v$ ataması için, düğümlerin tümcelerini sağlayan tek bir $w$ genişlemesi olduğunu, yani $w(x_\psi) = \overline{v}(\psi)$ olduğunu alt formüller üzerinde tümevarımla gösterin. Sonra $x_\varphi$ birim tümcesine bakın.
:::

::: exercise exr:bool-atomless {level=3}
$V = \{p_0, p_1, \dots\}$ olsun. $\mathcal{L}_V$ cebirinin atomu olmadığını ispatlayın. $[\varphi] \neq 0$ verildiğinde, $\varphi$ içinde geçmeyen bir $p$ değişkeni alın ve $[\varphi \wedge p]$ ifadesini $[\varphi]$ ve 0 ile karşılaştırın.
:::

::: exercise exr:bool-2sat {level=3}
2-CNF, tümceleri en çok iki literal içeren bir CNF'dir. Köşeleri literaller olan yönlü bir çizge oluşturun. Her $\ell_1 \vee \ell_2$ tümcesi için $\overline{\ell_1} \to \ell_2$ ve $\overline{\ell_2} \to \ell_1$ ayrıtlarını ekleyin. $\ell$ tümcesini $\ell \vee \ell$ olarak ele alın.

1. $\ell$ literalinden $m$ literaline bir yol varsa, 2-CNF'yi sağlayan ve $\ell$'yi doğru yapan her atamanın $m$'yi de doğru yaptığını gösterin.
2. Bir $p$ için $p$'den $\neg p$'ye bir yol ve $\neg p$'den $p$'ye bir yol varsa 2-CNF'nin sağlanamaz olduğunu sonuç olarak çıkarın.
3. Karşıtını ispatlayın. Böyle bir $p$ yoksa değişkenleri birer birer atayın: $\ell$'den $\overline{\ell}$'ye yolu olmayan bir $\ell$ literali seçin, $\ell$'den erişilebilen her literali doğru yapın ve bunu yineleyin. Hiçbir tümcenin yanlış olmadığını kontrol edin.
4. Yöntemi $p \vee q$, $\neg p \vee q$, $p \vee \neg q$, $\neg p \vee \neg q$ üzerinde çalıştırın.
:::

::: exercise exr:bool-huntington {level=4 source=huntington1904}
E. V. Huntington'ın mantık cebiri için ilk postulat kümesi @def:bool-algebra tanımına yakındır ve birleşme özelliğini içermez. Bu alıştırma, birleşme özelliğini @def:bool-algebra tanımındaki dört çift aksiyomdan ve @prop:bool-laws önermesindeki 1-4 numaralı yasalardan ispatlar; bu yasaların ispatlarında birleşme özelliği kullanılmamıştı.

1. İspatlayın: $a \wedge x = a \wedge y$ ve $a' \wedge x = a' \wedge y$ ise $x = y$.
2. $x = a \vee (b \vee c)$ ve $y = (a \vee b) \vee c$ olsun. $a \wedge x = a = a \wedge y$ olduğunu gösterin.
3. $a' \wedge x = a' \wedge (b \vee c) = a' \wedge y$ olduğunu gösterin. $x = y$ sonucunu çıkarın ve dualite ile $\wedge$ işleminin birleşme özelliğini elde edin.
:::

::: exercise exr:bool-stone-ideals {level=4 source=stone1936}
M. H. Stone, Boole halkaları ve onların idealleriyle çalıştı. $B$, @prop:bool-ring önermesindeki gibi bir halka olarak görülen bir Boole cebiri olsun.

1. Bir $I$ alt kümesinin, ancak ve ancak $0 \in I$ ise, $a, b \in I$ için $a \vee b \in I$ ise ve $b \leq a \in I$ iken $b \in I$ ise halkanın bir ideali (yani $\oplus$ altında, $a \in I$ ve $b \in B$ için $ab \in I$ sağlayan bir alt grup) olduğunu ispatlayın.
2. $I$ kümesinin ancak ve ancak $\{a' : a \in I\}$ bir filtreyse böyle bir ideal olduğunu ve $B$'den farklı maksimal ideallerin ultrafiltrelere karşılık geldiğini ispatlayın.
3. @thm:bool-stone teoremini maksimal idealler cinsinden yeniden ifade edin.
:::

::: exercise exr:bool-shannon {level=4 source=shannon1938}
C. E. Shannon, anahtar devrelerini Boole cebiriyle tanımladı. Seri bağlı iki anahtar, ikisi de kapalıyken akımı geçirir. Paralel bağlı iki anahtar ise biri kapalıyken geçirir.

1. Kapalı $= 1$ ve açık $= 0$ değerleri üzerinde serinin $\wedge$, paralelin $\vee$ olduğunu gösterin.
2. Shannon açılımını ispatlayın: her $f$ Boole fonksiyonu için $f(x, y) = (x \wedge f(1, y)) \vee (x' \wedge f(0, y))$ olur. Burada $y$ diğer argümanların yerine geçer.
3. Bir devre $(x \wedge y) \vee (x \wedge y') \vee (x' \wedge y)$ ifadesiyle verilsin. @prop:bool-laws önermesindeki yasaları kullanarak aynı işi yapan, iki anahtarlı bir devre bulun.
:::

::: exercise exr:bool-quine {level=4 source=quine1952}
W. V. Quine, bir Boole fonksiyonunun en kısa DNF'sini inceledi. $f$ fonksiyonunun bir implikantı, $\mu \models f$ sağlayan bir $\mu$ literal tümel evetlemesidir. Literallerinin hiçbir öz alt kümesinin tümel evetlemesi bir implikant değilse, bu implikanta asal denir.

1. Toplamda en az literal içeren, $f$ fonksiyonunun en kısa DNF'sinin asal implikantların tikel evetlemesi olduğunu ispatlayın.
2. @fig:bool-dnf-from-table içindeki çoğunluk fonksiyonunun asal implikantlarını ve en kısa bir DNF'sini bulun.
3. $(p \wedge q) \vee (\neg p \wedge r)$ formülünün fonksiyonunun asal implikantlarını bulun. $q \wedge r$ ifadesinin bunlardan biri olduğunu ve en kısa bir DNF'nin ona ihtiyaç duymadığını gösterin.
:::

::: exercise exr:bool-davis-putnam {level=4 source=davis1960}
M. Davis ve H. Putnam'ın yöntemi, ayırma yapmadan bir değişkeni ortadan kaldırır. Bir $S$ tümce kümesi ve bir $p$ değişkeni için $S_p$, $p$ içeren tümceler, $S_{\neg p}$, $\neg p$ içeren tümceler ve $R$ geri kalanlar olsun. $C \in S_p$ ve $D \in S_{\neg p}$ tümcelerinin rezolventi $(C \setminus \{p\}) \cup (D \setminus \{\neg p\})$ kümesidir.

1. $S$ kümesinin ancak ve ancak $R$ ile bütün rezolventler birlikte sağlanabilirse sağlanabilir olduğunu ispatlayın.
2. Kuralı, önce $p$'yi kaldırarak @fig:bool-opening içindeki altı tümceye uygulayın.
3. Kuralın tümce sayısının karesini alabileceğini gösterin. M. Davis, G. Logemann ve D. Loveland onun yerine ayırmayı koydu [@davis1962]. Ayırmanın neden daha az bellek gerektirdiğini açıklayın.
:::

::: exercise exr:bool-compute-dpll {level=2 compute=true}
examples/F2/sat kullanın ya da kendi çözücünüzü yazın.

1. En çok 12 değişkenli 1000 rastgele formül üzerinde DPLL'nin doğruluk tablosuyla uyuştuğunu kontrol edin.
2. $n \leq 8$ için $P_n$ üzerindeki DPLL çağrılarını sayın ve @fig:bool-pigeonhole ile karşılaştırın.
3. Ayırma literalinin seçimini değiştirin. Etkisini $P_n$ üzerinde ve tümce başına 3 literal, 50 değişken ve 213 tümcelik rastgele CNF'ler üzerinde ölçün.
:::
