---
title: Peano aksiyomları ve özyineleme teoremi
source: content/F1-proofs/11-n-to-q/01-peano-axioms.md
source_hash: "01e797e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7, doğal sayıların (@def:natural-numbers) dört özelliğini sıraladı ve sonra okul aritmetiğini kullandı. Bu kısım dört özelliği tutar, gerisini bırakır. Birinci elemanı ve bir adımı olan bir küme alırız ve yalnızca bu özelliklerden neyin çıktığını sorarız. Cevap şudur: bütün aritmetik. Özellikleri aritmetiğe çeviren araç özyineleme teoremidir ve bu kısmın asıl işi onun ispatıdır.

## Peano sistemleri

::: definition def:peano-system (Peano sistemi)
Bir $z \in P$ elemanı ve bir $s \colon P \to P$ fonksiyonu olan ve şu özellikleri sağlayan bir $P$ kümesine **Peano sistemi** (Peano system) denir:

1. $s$ birebirdir;
2. $z$, $s$'nin bir değeri değildir: her $n \in P$ için $s(n) \neq z$;
3. bir $S \subseteq P$ kümesi $z$'yi içeriyorsa ve $n$'yi içerdiğinde her seferinde $s(n)$'yi de içeriyorsa, $S = P$ olur.

$z$'ye sistemin başlangıcı, $s$'ye ardıl fonksiyonu denir. 3. özellik tümevarım aksiyomudur.
:::

::: lean def:peano-system
:::

0 başlangıcı ve $n \mapsto n + 1$ fonksiyonuyla $\mathbb{N}$ kümesi bir Peano sistemidir: üç özellik, @def:natural-numbers içindeki 3., 2. ve 4. özelliklerdir. Başka adlı başka kümeler de Peano sistemidir. 0 başlangıçlı ve $n \mapsto n + 2$ adımlı çift sayılar $\{0, 2, 4, \dots\}$ bir sistem oluşturur. 1 başlangıçlı ve $n \mapsto n + 1$ adımlı $\{1, 2, 3, \dots\}$ sayıları da öyledir. Her durumda resim, @fig:peano-chain içindeki (a) satırının zinciridir: ilk bir nokta, sonraki noktaya giden bir ok ve sonsuza dek böyle devam eden noktalar.

::: figure fig:peano-chain {fig=f1-peano-chain width=1.0}
Bir Peano sistemi ve her biri bir aksiyomu bozan üç sistem. (a) $0 \to 1 \to 2 \to \cdots$ zinciri. (b) Adım 3'ü 1'e geri gönderir, bu yüzden $s$ birebir değildir. (c) Adım 2'yi 0'a geri gönderir, bu yüzden başlangıç bir ardıldır. (d) İlk zincirin yanında yarımlardan oluşan ikinci bir zincir durur. 0'dan başlayan hiçbir adım zinciri ona ulaşmaz, bu yüzden tümevarım aksiyomu bozulur.
:::

Üç aksiyomun her biri gereklidir. @fig:peano-chain içindeki (b), (c) ve (d) satırlarının her biri bir aksiyomu bozar ve diğer ikisini korur.

::: example ex:nq-not-peano (Peano sistemi olmayan üç sistem)
1. $P = \{0, 1, 2, 3\}$ olsun, $z = 0$ ve $s(0) = 1$, $s(1) = 2$, $s(2) = 3$, $s(3) = 1$ olsun. Başlangıç 0, $s$'nin bir değeri değildir. Tümevarım aksiyomu geçerlidir: 0'ı içeren ve $s$ altında kapalı olan bir küme 1, 2 ve 3'ü de içerir. Ama $s(0) = s(3)$ olduğu için $s$ birebir değildir.
2. $P = \{0, 1, 2\}$ olsun, $z = 0$ ve $s(0) = 1$, $s(1) = 2$, $s(2) = 0$ olsun. Burada $s$ birebir örtendir ve tümevarım aksiyomu geçerlidir, ama $0 = s(2)$'dir.
3. $T$, @sec:natural-numbers içindeki küme olsun: $0, 1, 2, \dots$ sayıları ve $\frac12, \frac32, \frac52, \dots$ yarımları, $z = 0$ ve $s(x) = x + 1$ ile. O zaman $s$ birebirdir ve 0, $s$'nin bir değeri değildir. $\mathbb{N} \subseteq T$ kümesi 0'ı içerir ve $s$ altında kapalıdır, ama $\mathbb{N} \neq T$ olduğu için tümevarım aksiyomu bozulur.
:::

Bir Peano sistemi var mıdır? Bunu üç aksiyomdan ispatlayamayız, çünkü aksiyomlar bir sistemi tarif eder, onu kurmaz. Bu kitapta Bölüm 7'deki doğal sayıları verilmiş kabul ederiz, yani bir Peano sistemi vardır. Küme teorisi, sonsuzluk aksiyomundan bir sistem kurar: başlangıç boş kümedir ve adım $s(n) = n \cup \{n\}$'dir. Bölümün notları bunu daha ayrıntılı anlatır.

Bundan sonra $(\mathbb{N}, 0, s)$ bir Peano sistemidir ve $\mathbb{N}$ hakkında başka hiçbir şey kullanmayız. Elemanlara $1 = s(0)$, $2 = s(1)$, $3 = s(2)$ gibi adlar veririz. Tümevarım ilkesi (@thm:induction), aynı ispatla, $k + 1$ yerine $s(k)$ ile de geçerlidir. İşte ilk kullanımı.

::: lemma lem:nq-zero-or-successor (0'dan başka her sayı bir ardıldır)
Her $n \in \mathbb{N}$ için ya $n = 0$ ya da bir $m \in \mathbb{N}$ için $n = s(m)$ olur.
:::

::: proof
$S$, 0 olan veya $s$'nin bir değeri olan $n$ sayılarının kümesi olsun. O zaman $0 \in S$. Her $n \in S$ için $s(n)$, $s$'nin bir değeridir, bu yüzden $s(n) \in S$. Tümevarım aksiyomuna göre $S = \mathbb{N}$.
:::

::: lean lem:nq-zero-or-successor
:::

## Özyineleme teoremi

Bölüm 7, dizileri özyineleme ile tanımladı ve her özyinelemenin en çok bir çözümü olduğunu ispatladı (@prop:recursion-unique). Varlık sorusunu açık bıraktı. “$f(0)$'ı hesapla, sonra $f(1)$'i hesapla ve devam et” cevabı doğrudur, ama henüz bir ispat değildir. $\mathbb{N}$ üzerindeki bir fonksiyon, ikililerden oluşan bir kümedir (@def:function) ve hesabın her adımı yalnızca sonlu sayıda ikili verir. Bütün ikilileri aynı anda içeren tek bir kümeye ihtiyacımız var ve bu kümenin bir fonksiyonun grafiği olduğunu ispatlamalıyız. Bu kümenin var olduğunu ve tek olduğunu söyleyen teoreme **özyineleme teoremi** (recursion theorem) denir.

::: theorem thm:recursion-theorem (Özyineleme teoremi)
$(\mathbb{N}, 0, s)$ bir Peano sistemi olsun. $X$ bir küme, $a \in X$ ve $g \colon X \to X$ bir fonksiyon olsun. O zaman şu koşulu sağlayan tek bir $f \colon \mathbb{N} \to X$ fonksiyonu vardır:
$$ f(0) = a \quad \text{ve} \quad f(s(n)) = g(f(n)) \text{ şu değerlerin her biri için: } n \in \mathbb{N} . $$ {#eq:nq-recursion}
:::

::: lean thm:recursion-theorem
:::

İspatın fikri, $f$'nin grafiğini uyması gereken iki kuralla tarif etmek ve bu kurallara uyan en küçük kümeyi almaktır. Bir $R \subseteq \mathbb{N} \times X$ kümesine, şu koşullarda kapalı diyelim:

1. $(0, a) \in R$ ve
2. $(n, x) \in R$ ise $(s(n), g(x)) \in R$.

Bir $f$ çözümünün grafiği, @eq:nq-recursion gereğince kapalıdır. $\mathbb{N} \times X$ çarpımının tamamı da kapalıdır, yani kapalı kümeler vardır. En küçük kapalı küme, tam olarak iki kuralın zorladığı ikilileri içerir.

::: proof
$F$, bütün kapalı kümelerin kesişimi olsun. $(0, a)$ ikilisi her kapalı kümededir, bu yüzden $F$ içindedir. $(n, x) \in F$ ise $(n, x)$ her kapalı $R$ kümesindedir, bu yüzden $(s(n), g(x))$ her kapalı $R$ kümesindedir ve dolayısıyla $F$ içindedir. Yani $F$ kapalıdır ve her kapalı $R$ kümesi için $F \subseteq R$ olur.

Her $n \in \mathbb{N}$ için $(n, x) \in F$ olacak şekilde tek bir $x \in X$ bulunduğunu gösteririz. $S$, bunun doğru olduğu $n$ sayılarının kümesi olsun. Tümevarım aksiyomunu kullanırız.

Önce $0 \in S$. $(0, a) \in F$ olduğunu biliyoruz. $a$'dan farklı bir $b$ için $(0, b) \in F$ olduğunu varsayalım. $R = F \setminus \{(0, b)\}$ olsun. O zaman $(0, a) \in R$. $(n, x) \in R$ ise $(s(n), g(x)) \in F$ olur ve $s(n) \neq 0$ olduğu için bu ikili $(0, b)$ değildir. Yani $(s(n), g(x)) \in R$. O zaman $R$ kapalıdır, bu yüzden $F \subseteq R$ olur. Bu yanlıştır, çünkü $(0, b) \in F$ ve $(0, b) \notin R$. Demek ki $b = a$.

Sonra $n \in S$ olsun ve $x$, $(n, x) \in F$ olan tek eleman olsun. O zaman $(s(n), g(x)) \in F$. $g(x)$'ten farklı bir $y$ için $(s(n), y) \in F$ olduğunu varsayalım. $R = F \setminus \{(s(n), y)\}$ olsun. $s(n) \neq 0$ olduğu için $(0, a) \in R$. $(m, w) \in R$ olsun. O zaman $(s(m), g(w)) \in F$. Bu ikili $(s(n), y)$ olsaydı $s(m) = s(n)$ olurdu, $s$ birebir olduğundan $m = n$ çıkardı. O zaman $w = x$ olurdu, çünkü $(n, x) \in F$ olan tek eleman $x$'tir, ve böylece $g(w) = g(x) \neq y$ olurdu. Bu bir çelişkidir. Demek ki $(s(m), g(w)) \in R$. O zaman $R$ kapalıdır ve daha önceki gibi $F \subseteq R$ yanlıştır. Yani $y = g(x)$ ve $s(n) \in S$.

Tümevarım aksiyomuna göre $S = \mathbb{N}$. Yani $F$, bir $f \colon \mathbb{N} \to X$ fonksiyonunun grafiğidir. $(0, a) \in F$ olduğu için $f(0) = a$. $(n, f(n)) \in F$ ve $F$ kapalı olduğu için $(s(n), g(f(n))) \in F$ olur ve bu, $f(s(n)) = g(f(n))$ demektir. Yani $f$, @eq:nq-recursion koşulunu sağlar.

$f'$ ikinci bir çözüm ise $f'(0) = f(0)$ olur ve $f'(k) = f(k)$ eşitliği $f'(s(k)) = g(f'(k)) = g(f(k)) = f(s(k))$ verir. Tümevarımla $f' = f$.
:::

İspat her aksiyomu bir kez kullanır. Tümevarım aksiyomu iddiayı her $n$'ye taşır. $s(n) \neq 0$ olması 0'daki değeri tek tutar, $s$'nin birebir olması da $s(n)$'deki değeri tek tutar. Bunlar olmazsa teorem bozulur. @ex:nq-not-peano içindeki (2) sisteminde $X = \mathbb{N}$ alın, her zamanki sayılarla, $a = 0$ ve $g(x) = x + 1$ olsun. Bir çözümde $f(0) = 0$, $f(1) = 1$, $f(2) = 2$ olurdu ve sonra $f(0) = f(s(2)) = g(f(2)) = 3$ çıkardı. Yani çözüm yoktur.

::: example ex:nq-recursion-powers (2'nin kuvvetleri)
Şimdilik her zamanki sayıları kullanarak $X = \mathbb{N}$, $a = 1$ ve $g(x) = 2x$ alın. Özyineleme teoremi, $f(0) = 1$ ve $f(s(n)) = 2 f(n)$ koşullarını sağlayan tek bir $f$ fonksiyonu verir. Değerleri $1, 2, 4, 8, \dots$ olur, yani $f(n) = 2^n$. Sonraki kısım toplamayı aynı yolla, $X = \mathbb{N}$ ve $g = s$ ile tanımlar ve bundan sonra aritmetik aksiyomlardan gelir.
:::

Teorem, “sonraki değer, son değerden” biçimindeki kuralları kapsar. Bazı özyinelemeler, $(n + 1)! = (n + 1) \cdot n!$ gibi, $n$ konumunu da kullanır. Bazıları ise Fibonacci sayılarında olduğu gibi iki önceki değeri kullanır. Bunlar teoremden, daha büyük bir $X$ kümesiyle çıkar: faktöriyel için $X = \mathbb{N} \times \mathbb{N}$ alın ve $(n, n!)$ ikililerini birlikte hesaplayın. @exr:nq-recursion-parameter ayrıntıları ister. Böylece Bölüm 7'deki her özyinelemeli tanım tek bir dizi tanımlar.

::: check chk:nq-peano
1. 1 başlangıçlı ve $n \mapsto n + 1$ adımlı $\mathbb{N}$ bir Peano sistemi midir? Değilse hangi aksiyomlar bozulur?
2. @thm:recursion-theorem ispatında $s$'nin birebir olması nerede devreye giriyor?
3. $X = \mathbb{N}$, $a = 5$ ve $g(x) = x + 3$ alın. Özyineleme teoremi hangi $f$ fonksiyonunu verir?
:::
